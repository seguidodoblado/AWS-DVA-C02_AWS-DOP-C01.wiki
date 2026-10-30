# 05. JavaScript y Mermaid Interactivo

El archivo [`docs/javascripts/mermaid-modal.js`](https://github.com/seguidodoblado/AWS-DVA-C02_AWS-DOP-C01/blob/main/docs/javascripts/mermaid-modal.js) implementa la interactividad avanzada para diagramas técnicos de Mermaid, integrándose de forma limpia con el ciclo de vida SPA de MkDocs Material.

---

## ⚡ Ciclo de Vida: Integración con `navigation.instant`

Dado que el portal tiene activada la funcionalidad `navigation.instant` en `mkdocs.yml`, la navegación entre páginas se realiza mediante peticiones asíncronas tipo SPA (Single Page Application) sin recargar el documento completo.

Por ello, un listener tradicional como `window.addEventListener("DOMContentLoaded", ...)` no se ejecutaría al navegar entre enlaces internos.

### Solución con el Stream RxJS `document$`

El script se suscribe al observable oficial expuesto por Material for MkDocs:

```javascript
document$.subscribe(() => {
  renderMermaid().catch((error) => {
    console.error("Mermaid failed to render diagrams.", error);
  });
});
```

Cada vez que el usuario cambia de página o sección, la función:

1. Localiza todos los elementos `<pre class="mermaid">`.
2. Los transforma dinámicamente en contenedores `<div class="mermaid">`.
3. Invoca la API de Mermaid v11: `window.mermaid.run({ querySelector: ".mermaid" })`.
4. Asocia eventos de clic a los diagramas generados para abrir el visor ampliado.

---

## 🧩 Cabeceras interactivas para bloques de código

El archivo [`docs/javascripts/code-blocks.js`](https://github.com/seguidodoblado/AWS-DVA-C02_AWS-DOP-C01/blob/main/docs/javascripts/code-blocks.js) también se suscribe a `document$`, por lo que prepara los bloques tanto al cargar una página como al navegar con `navigation.instant`.

Para cada bloque resaltado con un lenguaje, el script añade una cabecera con su nombre y, si el bloque incluye `title`, muestra ese título. El botón nativo de Material para copiar el código se integra en la cabecera y un botón adicional pliega o despliega el bloque. Los controles incluyen etiquetas accesibles.

Los logotipos SVG de Python, Bash, JSON, YAML, TOML, C# y Java se sirven desde `docs/assets/code-icons/`. Proceden de Devicon y se distribuyen bajo licencia MIT, incluida junto a los recursos. Shell usa el logotipo Bash por ser la shell empleada en los laboratorios; texto sin lenguaje y otros formatos sin logo disponible muestran un icono genérico, no una marca oficial. Mermaid conserva su renderizado independiente.

---

## 🔍 Funcionalidades del Visor Modal (`<dialog>`)

Al hacer clic en cualquier diagrama dentro de un tema de estudio, se abre una ventana modal interactiva creada con la etiqueta HTML5 nativa `<dialog id="mermaid-modal">`.

### 1. Controles Disponibles en la Barra Flotante

El visor cuenta con una botonera de herramientas integrada:

* ➕ **Aumentar Zoom (`data-zoom="0.1"`):** Incrementa la escala del diagrama.
* ➖ **Reducir Zoom (`data-zoom="-0.1"`):** Disminuye la escala hasta un límite mínimo de seguridad (`scale = 0.3`).
* 🔄 **Restablecer (`data-reset`):** Ajusta automáticamente el diagrama al tamaño del visor para visualizarlo completo (*fit to container*).
* ✋ **Modo Desplazamiento / Pan (`data-pan`):** Activa el modo de arrastre manual mediante puntero o dedo en pantallas táctiles.

### 2. Zoom Dinámico con Rueda del Ratón

El script intercepta el evento de scroll (`wheel`) dentro del modal y calcula el punto exacto del cursor para que el acercamiento o alejamiento se realice centrado en el punto focal del usuario:

```javascript
content.addEventListener("wheel", (event) => {
  event.preventDefault();
  const delta = event.deltaY < 0 ? 0.12 : -0.12;
  zoomAt(scale + delta, event.clientX, event.clientY);
}, { passive: false });
```

### 3. Arrastre Panorámico con Pointer Events

En lugar de depender únicamente de eventos de ratón (`mousedown`/`mousemove`), se utiliza la API estándar **Pointer Events** (`pointerdown`, `pointermove`, `pointerup`). Esto asegura funcionamiento idéntico en:

* Ratones convencionales
* Trackpads
* Pantallas táctiles de tabletas o móviles (con captura de puntero `setPointerCapture`).

---

## ♿ Accesibilidad y Buenas Prácticas

1. **Uso del elemento nativo `<dialog>`:** Soporta el cierre estándar mediante la tecla `Escape` sin necesidad de código adicional.
2. **Atributos ARIA:** Los botones incluyen `aria-label`, `aria-pressed` para alternar estados y `title` explicativo para lectores de pantalla.
3. **Aislamiento de Clics:** Al hacer clic en el fondo translúcido (*backdrop*) exterior, el modal se cierra automáticamente.
