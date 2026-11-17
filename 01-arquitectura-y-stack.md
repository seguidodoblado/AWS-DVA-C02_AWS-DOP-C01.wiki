# 01. Arquitectura y Stack Tecnológico

El portal de documentación está construido sobre una arquitectura estática moderna (*Jamstack*), optimizada para velocidad de carga, indexación para búsqueda en cliente, estética visual técnica y despliegue sin servidor (*serverless*) a través de GitHub Pages.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología | Propósito |
| :--- | :--- | :--- |
| **Generador Estático** | [MkDocs](https://www.mkdocs.org/) (v1.6.1) | Motor principal de compilación de Markdown a HTML/JS/CSS. |
| **Tema Base** | [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) (v9.7.6) | Sistema de diseño responsivo, temas claro/oscuro y componentes accesibles. |
| **Diagramación** | [Mermaid.js](https://mermaid.js.org/) (v11) | Representación declarativa de diagramas de arquitectura AWS mediante código. |
| **Cuestionarios** | [mkdocs-quiz](https://github.com/flywire/mkdocs-quiz) (v1.7.1) | Componente interactivo para auto-evaluaciones tipo test en el navegador. |
| **Pipeline CI/CD** | [GitHub Actions](https://github.com/features/actions) | Automatización del ciclo de vida de compilación y publicación a GitHub Pages. |
| **Alojamiento** | [GitHub Pages](https://pages.github.com/) | Infraestructura global de entrega de contenidos estáticos HTTPS. |

---

## 📂 Estructura del Repositorio Principal

La estructura del repositorio [`AWS-DVA-C02_AWS-DOP-C01`](https://github.com/seguidodoblado/AWS-DVA-C02_AWS-DOP-C01) sigue la convención estándar de proyectos MkDocs:

```text
AWS-DVA-C02_AWS-DOP-C01/
├── .github/
│   └── workflows/
│       └── deploy.yml              # Definición del flujo de CI/CD para GitHub Pages
├── docs/                           # Contenido fuente de la documentación
│   ├── assets/                     # Imágenes, logotipos y recursos estáticos
│   │   └── code-icons/             # Logotipos SVG (Devicon, MIT) de las cabeceras de código
│   ├── guia-del-estudiante/        # Contenido teórico organizado por certificaciones y cursos
│   ├── laboratorios/               # Guías prácticas paso a paso (Floci / LocalStack)
│   ├── javascripts/
│   │   ├── code-blocks.js          # Cabeceras de bloques de código (lenguaje, título, plegado)
│   │   └── mermaid-modal.js        # Script propio para visor modal y zoom de diagramas
│   ├── stylesheets/
│   │   └── extra.css               # Estilos CSS personalizados (bloques de código, modal)
│   └── index.md                    # Portada del portal formativo
├── mkdocs.yml                      # Configuración central del generador y plugins
├── requirements.txt                # Dependencias exactas de Python fijadas (pinned)
└── README.md                       # Resumen del proyecto en GitHub
```

---

## ⚙️ Desglose de Configuración: `mkdocs.yml`

El archivo `mkdocs.yml` actúa como el centro de mando del proyecto. A continuación se detallan sus bloques principales:

### 1. Metadatos del Sitio y Repositorio

```yaml
site_name: AWS DVA-C02 / AWS DOP-C01
site_description: Manual de estudio en español para las certificaciones...
site_author: José Antonio Seguido Doblado
site_url: https://seguidodoblado.github.io/AWS-DVA-C02_AWS-DOP-C01/
repo_name: GitHub
repo_url: https://github.com/seguidodoblado/AWS-DVA-C02_AWS-DOP-C01
```

### 2. Tema Material y Funcionalidades Activas

```yaml
theme:
  name: material
  font:
    text: Ubuntu Sans
    code: Ubuntu Sans Mono
  logo: assets/logo.png
  favicon: assets/favicon.png
  features:
    - navigation.tabs      # Menú superior en pestañas principales
    - navigation.instant   # Navegación SPA por fetch sin recarga de página completa
    - navigation.top       # Botón flotante para volver arriba
    - content.code.copy    # Botón interactivo para copiar bloques de código
```

### 3. Doble Paleta de Colores (Modo Oscuro / Modo Claro)

El tema soporta alternancia de color adaptativa persistente en `localStorage`:

```yaml
  palette:
    # Modo Oscuro (Predeterminado)
    - scheme: slate
      primary: black
      accent: orange
      toggle:
        icon: material/weather-sunny
        name: Cambiar a modo claro
    # Modo Claro
    - scheme: default
      primary: black
      accent: orange
      toggle:
        icon: material/weather-night
        name: Cambiar a modo oscuro
```

### 4. Inyección de Recursos Frontend Personalizados

```yaml
extra_css:
  - stylesheets/extra.css

extra_javascript:
  - https://unpkg.com/mermaid@11/dist/mermaid.min.js
  - javascripts/mermaid-modal.js
  - javascripts/code-blocks.js
```

---

## 🐍 Dependencias de Python (`requirements.txt`)

Para garantizar reproducibilidad determinista tanto en el entorno local como en los runners de GitHub Actions, las versiones de los paquetes están estrictamente bloqueadas:

```text
mkdocs==1.6.1
mkdocs-material==9.7.6
mkdocs-material-extensions==1.3.1
mkdocs-quiz==1.7.1
pymdown-extensions==11.0.1
Pygments==2.20.0
```

Las dependencias secundarias y de soporte (`jinja2`, `markdown`, `pyyaml`, `watchdog`) se resuelven en concordancia sin generar conflictos de compatibilidad.
