# 03. Plugins y Extensiones Markdown

El portal utiliza un conjunto avanzado de plugins de Python y extensiones de Markdown para ofrecer una experiencia interactiva y rica visualmente para el estudiante.

---

## 🧩 Plugins de MkDocs

En `mkdocs.yml`, la directiva `plugins` activa:

```yaml
plugins:
  - mkdocs_quiz
  - search
```

### 1. `mkdocs_quiz` (Cuestionarios Interactivos)

Permite embeber preguntas de opción múltiple tipo test con validación instantánea y retroalimentación explicativa directa en la web.

#### Sintaxis de uso

```html
<quiz>
¿Cuál es la diferencia principal entre una Región y una Zona de Disponibilidad (AZ)?

- [x] Una Región está compuesta por múltiples Zonas de Disponibilidad geográficamente aisladas.
- [ ] Una Zona de Disponibilidad engloba varias Regiones de AWS.
- [ ] Son términos sinónimos en la infraestructura de AWS.
- [ ] Una Región siempre consta de un único centro de datos físico.

*Una Región de AWS es una localización geográfica en el mundo que contiene 3 o más Zonas de Disponibilidad conectadas por redes privadas de baja latencia.*
</quiz>
```

* `- [x]`: Marca la opción correcta.
* `- [ ]`: Marca opciones incorrectas.
* `*Texto en cursiva al final*`: Proporciona la justificación teórica que se revela al responder.

### 2. `search` (Buscador Instantáneo)

Genera un índice invertido durante la fase de compilación que permite a los usuarios buscar términos técnicos, conceptos o comandos en todo el temario en milisegundos sin llamadas a servidor.

---

## ✒️ Extensiones Markdown (`markdown_extensions`)

Configuradas en `mkdocs.yml`:

```yaml
markdown_extensions:
  - admonition
  - attr_list
  - md_in_html
  - pymdownx.details
  - pymdownx.highlight:
      pygments_lang_class: true
  - pymdownx.inlinehilite
  - pymdownx.snippets
  - pymdownx.emoji:
      emoji_index: !!python/name:material.extensions.emoji.twemoji
      emoji_generator: !!python/name:material.extensions.emoji.to_svg
  - pymdownx.superfences:
      custom_fences:
        - name: mermaid
          class: mermaid
          format: !!python/name:pymdownx.superfences.fence_code_format
  - pymdownx.tabbed:
      alternate_style: true
```

---

## 📋 Ejemplos de Sintaxis Soportada

### Admonitions y Cajas Desplegables (`admonition` & `pymdownx.details`)

Permiten destacar notas importantes, advertencias, advertencias de examen o pistas colapsables:

```markdown
!!! tip "Consejo para el Examen DVA-C02"
    Recuerda que DynamoDB Streams retiene los registros de modificaciones durante exactamente 24 horas.

??? example "Ver solución del laboratorio"
    Para crear la política de IAM mediante CLI:
    ```bash
    aws iam create-policy --policy-name S3ReadOnly ...
    ```
```

### Pestañas Agrupadas (`pymdownx.tabbed`)

Ideal para alternar entre diferentes métodos (AWS CLI, SDK de Python/Boto3, Terraform, Consola):

```markdown
=== "AWS CLI"
    ```bash
    aws s3 ls
    ```

=== "Python (Boto3)"
    ```python
    import boto3
    s3 = boto3.client('s3')
    response = s3.list_buckets()
    ```
```

### Diagramas Mermaid con Superfences (`pymdownx.superfences`)

Permite definir diagramas de arquitectura sin necesidad de exportar imágenes manuales:

````markdown
```mermaid
graph TD
    User([Usuario]) --> CF[Amazon CloudFront]
    CF --> S3[(Bucket S3 - Web Estática)]
    CF --> ALB[Application Load Balancer]
    ALB --> ECS[Amazon ECS / Fargate]
```
````

Gracias a la configuración de `custom_fences`, estos bloques son interceptados y renderizados en el navegador por nuestro script [`mermaid-modal.js`](05-javascript-y-mermaid-interactivo).
