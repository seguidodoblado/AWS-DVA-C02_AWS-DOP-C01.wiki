# Labs Training Hub

<!-- markdownlint-disable MD033 -->
<p align="center">
  <img src="assets/AWS%20DVA-C02.webp" alt="Logotipo de AWS DVA-C02" width="128">
  <img src="assets/AWS%20DOP-C01.png" alt="Logotipo de AWS DOP-C01" width="128">
</p>
<!-- markdownlint-enable MD033 -->

Bienvenido a la sección práctica de los cursos de AWS.

Aquí se recogen las adaptaciones de los laboratorios oficiales para ejecutarlos en entornos locales mediante **Floci** o **LocalStack**.

---

## 🛠️ [Configuración inicial de emuladores](labs-configuracion-inicial)

Guía completa para instalar, configurar y alternar entre los emuladores locales Floci y LocalStack con evaluación de políticas IAM activada.

---

## Laboratorios disponibles

- ☁️ **AWS Technical Essentials**
  - Laboratorios sobre IAM, VPC, EC2, S3, DynamoDB y alta disponibilidad.
  - [➡️ Descripción general de los laboratorios](01-0-lab-inicio)
  - [🧪 Lab 1: Introducción a AWS Identity and Access Management](01-1-lab-introduccion-a-aws-identity-and-access-management)

- 🟨 **Developing on AWS**
  - Laboratorios relacionados con el desarrollo de aplicaciones mediante servicios de AWS.
  - *(Próximamente)*

- ⚙️ **Advanced Developing on AWS**
  - Laboratorios de desarrollo avanzado y diseño de aplicaciones en AWS.
  - *(Próximamente)*

- ⚡ **Developing Serverless Solutions on AWS**
  - Laboratorios sobre arquitecturas y aplicaciones sin servidor.
  - *(Próximamente)*

- 🔁 **DevOps Engineering on AWS**
  - Laboratorios de automatización, integración continua, entrega continua y operaciones.
  - *(Próximamente)*

- ☸️ **Running Containers on Amazon EKS**
  - Laboratorios sobre contenedores, Kubernetes y Amazon EKS.
  - *(Próximamente)*

- ✨ **Generative AI Essentials on AWS**
  - Laboratorios introductorios sobre inteligencia artificial generativa en AWS.
  - *(Próximamente)*

- 🧠 **Developing Generative AI Applications on AWS**
  - Laboratorios para desarrollar aplicaciones de inteligencia artificial generativa.
  - *(Próximamente)*

---

## Entornos locales

Los laboratorios se podrán ejecutar utilizando:

- **Floci**, como emulador local principal.
- **LocalStack**, cuando sea necesario comparar comportamientos o utilizar servicios no disponibles en Floci.
- **AWS CLI**, para interactuar con los servicios simulados.
- **AWS SDKs**, cuando el laboratorio original utilice código.

---

## Estructura de cada laboratorio

Cada laboratorio adaptado incluirá:

1. Objetivos originales.
2. Servicios utilizados.
3. Requisitos del entorno local.
4. Preparación del simulador.
5. Tareas adaptadas.
6. Comandos para Floci o LocalStack.
7. Comprobaciones de resultados.
8. Diferencias respecto al laboratorio real de AWS.
9. Limpieza del entorno.

---

> [!NOTE]
> **Acerca de este proyecto**
>
> - Esta documentación ha sido elaborada de forma independiente por **José Antonio Seguido Doblado** como material de estudio.
> - No constituye documentación oficial de Amazon Web Services (AWS).

<!-- -->

> [!WARNING]
> **Advertencia**
>
> - Estos laboratorios no reproducen necesariamente todos los pasos de la consola real de AWS.
> - Las instrucciones se adaptarán al simulador local utilizado, manteniendo los objetivos y conceptos de la guía del laboratorio original.
