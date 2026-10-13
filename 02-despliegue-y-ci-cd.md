# 02. Despliegue y Pipeline CI/CD

El despliegue del portal se realiza de forma 100% automatizada mediante **GitHub Actions** cada vez que se envía un cambio (`push`) a la rama `main`. El workflow se encarga de compilar los archivos Markdown, validar dependencias y publicar el artefacto resultante directamente en **GitHub Pages**.

---

## 🔄 Flujo del Pipeline (Diagrama)

```mermaid
flowchart LR
    A[Push a rama main] --> B[Job: Build]
    subgraph Build [Fase de Compilación]
        B1[actions/checkout@v4]
        B2[actions/setup-python@v5]
        B3[pip install -r requirements.txt]
        B4[mkdocs build]
        B5[actions/upload-pages-artifact@v3]
        B1 --> B2 --> B3 --> B4 --> B5
    end
    B --> C[Job: Deploy]
    subgraph Deploy [Fase de Publicación]
        C1[Entorno: github-pages]
        C2[actions/deploy-pages@v4]
        C1 --> C2
    end
    C --> D[🌐 Sitio en vivo en GitHub Pages]
```

---

## 📜 Archivo de Workflow: `.github/workflows/deploy.yml`

El workflow utiliza la integración moderna y oficial de GitHub Pages basada en artefactos (evitando ramas intermedias heredadas como `gh-pages`):

```yaml
name: Deploy MkDocs

on:
  push:
    branches:
      - main

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.x"

      - name: Install dependencies
        run: |
          pip install -r requirements.txt

      - name: Build MkDocs
        run: |
          mkdocs build

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: site

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    permissions:
      pages: write
      id-token: write
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

---

## 🔍 Análisis de Directivas Clave

### 1. Gestión de Permisos OIDC y Pages

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

* `pages: write`: Otorga permiso al token efímero `GITHUB_TOKEN` para publicar en la infraestructura de Pages.
* `id-token: write`: Habilita la autenticación por token OpenID Connect (OIDC) requerida por la API de despliegue de GitHub Pages.

### 2. Control de Concurrencia

```yaml
concurrency:
  group: pages
  cancel-in-progress: true
```

Si se realizan dos `push` consecutivos a la rama `main` en poco tiempo, el segundo despliegue cancela automáticamente la ejecución del anterior que aún esté en progreso. Esto previene condiciones de carrera (*race conditions*) y ahorra minutos de computación en los runners.

### 3. Generación y Carga del Artefacto

El comando `mkdocs build` genera el sitio web estático optimizado en la carpeta `site/`. A continuación, `upload-pages-artifact@v3` empaqueta dicho directorio en un archivo `tar.gz` interno reconocido por el backend de GitHub Pages.

### 4. Despliegue con `deploy-pages@v4`

El segundo trabajo (`deploy`) se ejecuta en el entorno `github-pages`, toma el artefacto generado en el job previo y actualiza los servidores perimetrales (CDN) del dominio del proyecto en segundos.

---

## ⚙️ Configuración Requerida en GitHub

Para que este pipeline funcione correctamente, el repositorio en GitHub debe tener configurado:

1. Navegar a **Settings** > **Pages** en el repositorio.
2. En la sección **Build and deployment**:
   * **Source:** Seleccionar **GitHub Actions** (en lugar de *"Deploy from a branch"*).
3. No se requiere configurar ninguna clave secreta manual, ya que GitHub proporciona los permisos nativamente a través del bloque `permissions` del workflow.
