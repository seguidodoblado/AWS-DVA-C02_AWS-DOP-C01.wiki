# Documentación Técnica del Proyecto

<!-- markdownlint-disable MD033 -->
<p align="center">
  <img src="assets/AWS%20DVA-C02.webp" alt="Logotipo de AWS DVA-C02" width="110">
  <img src="assets/AWS%20DOP-C01.png" alt="Logotipo de AWS DOP-C01" width="110">
</p>
<!-- markdownlint-enable MD033 -->

Bienvenido a la **Wiki Técnica** del portal formativo para las certificaciones **AWS Certified Developer - Associate (DVA-C02)** y **AWS Certified DevOps Engineer - Professional (DOP-C01)**.

A diferencia del portal de lectura alojado en GitHub Pages, esta wiki funciona como el **manual de ingeniería y arquitectura** detrás del sitio web: cómo está orquestado el pipeline CI/CD, cómo funciona el motor estático, las optimizaciones de CSS personalizadas, los módulos JavaScript interactivos y las extensiones markdown utilizadas.

---

## Enlaces Rápidos

* 🌐 **Sitio Web en Producción:** [https://seguidodoblado.github.io/AWS-DVA-C02_AWS-DOP-C01/](https://seguidodoblado.github.io/AWS-DVA-C02_AWS-DOP-C01/)
* 💻 **Repositorio de Código:** [seguidodoblado/AWS-DVA-C02_AWS-DOP-C01](https://github.com/seguidodoblado/AWS-DVA-C02_AWS-DOP-C01)
* 🚀 **Pipeline de Despliegue:** [GitHub Actions Workflow](https://github.com/seguidodoblado/AWS-DVA-C02_AWS-DOP-C01/actions/workflows/deploy.yml)

---

## Estructura de la Documentación Técnica

La documentación está organizada en las siguientes secciones clave:

1. 🏛️ **[Arquitectura y Stack Tecnológico](01-arquitectura-y-stack)**  
   Detalles del motor estático basado en **Python**, **MkDocs** y el tema **Material for MkDocs**, junto con el árbol de directorios del proyecto y el archivo central `mkdocs.yml`.

2. 🚀 **[Despliegue y Pipeline CI/CD](02-despliegue-y-ci-cd)**  
   Flujo automatizado con **GitHub Actions**, gestión de permisos OIDC/Pages, estrategia de concurrencia y artefactos de despliegue a GitHub Pages.

3. 🧩 **[Plugins y Extensiones Markdown](03-plugins-y-extensiones-markdown)**  
   Configuración y uso del plugin de cuestionarios interactivos (`mkdocs-quiz`), motor de búsqueda instantánea y extensiones PyMdown (`superfences`, pestañas de código, snippets y avisos admonition).

4. 🎨 **[Personalizaciones de Estilos (CSS)](04-personalizaciones-css)**  
   Diseño de `docs/stylesheets/extra.css`: encabezados temáticos para bloques de código (`bash`, `json`, `yaml`, `toml`), paletas de color para modo claro/oscuro y diseño del modal flotante.

5. ⚡ **[JavaScript y Mermaid Interactivo](05-javascript-y-mermaid-interactivo)**  
   Funcionamiento del visor dinámico `mermaid-modal.js`: integración con la navegación instantánea por eventos de MkDocs, controles de zoom, arrastre panorámico (*pan*) y accesibilidad.

6. 💻 **[Guía de Entorno y Desarrollo Local](06-guia-de-desarrollo-local)**  
   Instrucciones para clonar el repositorio, configurar el entorno virtual de Python, instalar dependencias y ejecutar el servidor de desarrollo local con recarga en caliente (*hot-reloading*).

---

> [!NOTE]
> **Separación de Contenidos**
> 
> * **Contenido Formativo (Estudiante & Labs):** Se mantiene íntegramente en el repositorio principal dentro del directorio `docs/` y se publica en el portal GitHub Pages.
> * **Manual Técnico de Operación y Arquitectura:** Se centraliza en esta Wiki de GitHub para consulta de mantenedores, colaboradores y auditoría técnica.
