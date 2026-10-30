# 04. Personalizaciones de Estilos (CSS)

El archivo [`docs/stylesheets/extra.css`](https://github.com/seguidodoblado/AWS-DVA-C02_AWS-DOP-C01/blob/main/docs/stylesheets/extra.css) amplía y refina el tema base Material for MkDocs con elementos de diseño modernos y estilizado avanzado de bloques de código y modales interactivos.

---

## 🎨 Cabeceras de bloques de código

Los bloques de código muestran una cabecera similar a la de un editor con el lenguaje, un título opcional, el control para copiar y el botón para plegar o desplegar el código. Los logotipos SVG se sirven localmente desde `docs/assets/code-icons/`, y el título se obtiene del atributo `title` de PyMdown:

````markdown
```python title="API de bajo nivel: listar objetos de un bucket"
def list_client():
    ...
```
````

| Lenguaje | Borde lateral | Identificador |
| :--- | :--- | :--- |
| **Python** | Azul (`#3776ab`) | Logotipo Python |
| **JSON** | Azul (`#42a5f5`) | Logotipo JSON |
| **YAML** | Dorado (`#cb8b27`) | Logotipo YAML |
| **TOML** | Púrpura (`#9c6ade`) | Logotipo TOML |
| **C#** | Púrpura (`#68217a`) | Logotipo C# |
| **Java** | Naranja (`#f89820`) | Logotipo Java |
| **Shell / Bash** | Acento del tema | Logotipo Bash |
| **Texto y otros** | Color neutro o acento del tema | Icono genérico, no un logotipo de lenguaje |

Los logotipos proceden de [Devicon](https://github.com/devicons/devicon) y se distribuyen bajo licencia MIT, incluida en `docs/assets/code-icons/LICENSE`. Shell utiliza el logotipo Bash por ser la shell empleada en los laboratorios. Los bloques de texto y los lenguajes sin logotipo disponible muestran un icono genérico; no se presenta como marca oficial. Mermaid conserva su renderizado independiente.

El diseño adaptable y los colores para los temas claro y oscuro se definen en [`docs/stylesheets/extra.css`](https://github.com/seguidodoblado/AWS-DVA-C02_AWS-DOP-C01/blob/main/docs/stylesheets/extra.css). El comportamiento de las cabeceras está en [`docs/javascripts/code-blocks.js`](https://github.com/seguidodoblado/AWS-DVA-C02_AWS-DOP-C01/blob/main/docs/javascripts/code-blocks.js).

---

## 🖼️ Estilizado del Modal de Diagramas (`#mermaid-modal`)

Para visualizar arquitecturas complejas a pantalla completa, el modal HTML5 (`<dialog>`) está personalizado con técnicas CSS de última generación:

### 1. Animaciones Fluidas con `@starting-style`

Permite transicionar diálogos modales nativos desde su estado cerrado a abierto sin necesidad de frameworks externos de JavaScript:

```css
#mermaid-modal {
  width: min(94vw, 1500px);
  height: min(90vh, 1000px);
  border-radius: 1.25rem;
  background: var(--md-default-bg-color);
  opacity: 0;
  transform: scale(0.82) translateY(2rem) rotateX(5deg);
  transition:
    opacity 420ms cubic-bezier(0.2, 0.8, 0.2, 1),
    transform 420ms cubic-bezier(0.2, 0.8, 0.2, 1),
    display 420ms allow-discrete,
    overlay 420ms allow-discrete;
}

#mermaid-modal[open] {
  opacity: 1;
  transform: scale(1) translateY(0) rotateX(0);
}

@starting-style {
  #mermaid-modal[open] {
    opacity: 0;
    transform: scale(0.82) translateY(2rem) rotateX(5deg);
  }
}
```

### 2. Fondo Translúcido (*Glassmorphism* & *Backdrop*)

El telón de fondo desenfoca suavemente el contenido de la página para centrar la atención en el diagrama arquitectónico:

```css
#mermaid-modal[open]::backdrop {
  background: rgb(0 0 0 / 80%);
  backdrop-filter: blur(5px);
}
```

### 3. Lienzo Técnico con Retícula Radial

El contenedor interior del diagrama incluye un patrón punteado que simula una mesa de diseño de arquitectura técnica:

```css
.mermaid-modal-content {
  background:
    radial-gradient(circle, color-mix(in srgb, var(--md-default-fg-color) 10%, transparent) 1px, transparent 1px)
    0 0 / 18px 18px,
    color-mix(in srgb, var(--md-default-bg-color) 94%, var(--md-default-fg-color));
}
```

### 4. Accesibilidad y Movimiento Reducido

Se respeta la preferencia de los usuarios con sensibilidad visual desactivando animaciones bruscas:

```css
@media (prefers-reduced-motion: reduce) {
  #mermaid-modal,
  #mermaid-modal::backdrop {
    transition-duration: 0.01ms !important;
  }
}
```
