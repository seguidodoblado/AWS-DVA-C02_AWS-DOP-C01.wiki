# 06. Guía de Entorno y Desarrollo Local

Esta guía detalla los pasos para clonar el proyecto, preparar el entorno de ejecución en local y previsualizar los cambios en tiempo real con recarga automática antes de enviarlos a producción.

---

## 📋 Requisitos Previos

* **Git** instalado en el sistema.
* **Python 3.10 o superior** (se recomienda Python 3.11 o 3.12).
* Gestor de paquetes `pip` y soporte de entornos virtuales `venv`.

---

## 🚀 Puesta en Marcha Paso a Paso

### 1. Clonar el Repositorio

```bash
git clone https://github.com/seguidodoblado/AWS-DVA-C02_AWS-DOP-C01.git
cd AWS-DVA-C02_AWS-DOP-C01
```

### 2. Crear y Activar el Entorno Virtual

Es fundamental utilizar un entorno virtual aislado para evitar colisiones con librerías globales del sistema:

=== "Linux / macOS"
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```

=== "Windows (PowerShell)"
    ```powershell
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    ```

### 3. Instalar Dependencias

Instala las versiones exactas definidas en `requirements.txt`:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## 💻 Comandos de Trabajo

### Iniciar el Servidor de Desarrollo con Hot-Reloading

```bash
mkdocs serve
```

El servidor arrancará habitualmente en:  
👉 **`http://127.0.0.1:8000/`**

Cualquier modificación guardada en archivos dentro de `docs/` o en `mkdocs.yml` refrescará automáticamente la pestaña del navegador.

> [!TIP]
> **Modo Dirty Reload para velocidad extrema**  
> Si estás redactando un módulo extenso o un laboratorio y quieres recargas instantáneas sin recompilar todo el árbol de navegación, ejecuta:
>
> ```bash
> mkdocs serve --dirtyreload
> ```

### Validación y Compilación Estricta de Producción

Antes de hacer commit o abrir una pull request, se recomienda verificar que no existan enlaces rotos o configuraciones inválidas:

```bash
mkdocs build --strict
```

Si el comando finaliza sin errores, el directorio `site/` estará generado y listo para ser desplegado.

---

## 📝 Convenciones para Nuevos Temas o Laboratorios

1. **Ubicación de archivos:**
   * Temario teórico: Guardar en `docs/guia-del-estudiante/<curso>/modulos/`.
   * Prácticas y laboratorios: Guardar en `docs/laboratorios/<curso>/`.
2. **Actualización del Menú (`mkdocs.yml`):**
   * Añadir la ruta correspondiente bajo el bloque `nav:`. Las rutas deben ser relativas al directorio `docs/`.
3. **Enlaces internos:**
   * Utilizar siempre enlaces relativos a archivos `.md` (ejemplo: `[IAM](./01-introduccion-a-iam.md)`). MkDocs los transformará automáticamente en URLs finales limpias con `/`.
