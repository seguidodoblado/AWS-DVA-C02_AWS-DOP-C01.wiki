# 04. Personalizaciones de Estilos (CSS)

El archivo [`docs/stylesheets/extra.css`](https://github.com/seguidodoblado/AWS-DVA-C02_AWS-DOP-C01/blob/main/docs/stylesheets/extra.css) amplía y refina el tema base Material for MkDocs con elementos de diseño modernos y estilizado avanzado de bloques de código y modales interactivos.

---

## 🎨 Encabezados Temáticos en Bloques de Código

Una de las características visuales distintivas del portal es la identificación inmediata del formato del bloque de código mediante una barra superior estilizada y bordes identificativos:

| Lenguaje | Clase CSS | Borde Lateral | Etiqueta Superior |
| :--- | :--- | :--- | :--- |
| **Shell / Bash** | `.highlight.language-bash, .language-sh, .language-shell` | Naranja (Acento AWS) | `>_ Shell` |
| **JSON** | `.highlight.language-json, .language-jsonc` | Azul (`#42a5f5`) | `{ } JSON` |
| **YAML** | `.highlight.language-yaml` | Dorado (`#cb8b27`) | `--- YAML` |
| **TOML** | `.highlight.language-toml` | Púrpura (`#9c6ade`) | `[ ] TOML` |

### Implementación Técnica (`CSS Moderno`)

Se utilizan pseudoelementos `::before` combinados con la función `color-mix()` para adaptar dinámicamente el fondo según el modo claro u oscuro activo:

```css
.md-typeset .highlight.language-bash {
  position: relative;
  overflow: hidden;
  border-left: 0.35rem solid var(--md-accent-fg-color);
  border-radius: 0.35rem;
  background: color-mix(in srgb, var(--md-code-bg-color) 88%, var(--md-default-fg-color));
}

.md-typeset .highlight.language-bash::before {
  display: flex;
  min-height: 2.8rem;
  align-items: center;
  padding: 0 1rem;
  border-bottom: 1px solid color-mix(in srgb, var(--md-default-fg-color) 10%, transparent);
  color: var(--md-default-fg-color--light);
  content: ">_    Shell";
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.02em;
}
```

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
