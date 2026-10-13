# Laboratorios: Descripción general del curso

<!-- markdownlint-disable MD033 -->
<p align="center">
  <img src="assets/AWS%20DVA-C02.webp" alt="Logotipo de AWS DVA-C02" width="128">
  <img src="assets/AWS%20DOP-C01.png" alt="Logotipo de AWS DOP-C01" width="128">
</p>
<!-- markdownlint-enable MD033 -->

## Mapa del curso

**AWS Technical Essentials** contiene 4 laboratorios progresivos. En conjunto presentan los fundamentos de identidad, redes, cómputo, almacenamiento, bases de datos, balanceo de carga y escalado automático.

La progresión general es:

1. Controlar el acceso mediante IAM.
2. Crear la red y desplegar una aplicación en EC2.
3. Integrar la aplicación con S3 y DynamoDB.
4. Convertir la aplicación en una arquitectura de alta disponibilidad y escalable.

---

## [Lab 1: Introduction to AWS Identity and Access Management](01-1-lab-introduccion-a-aws-identity-and-access-management)

Este laboratorio introduce IAM mediante un escenario de empleados con diferentes responsabilidades.

### Objetivos del laboratorio 1

- Explorar usuarios, grupos y políticas IAM.
- Examinar las políticas asociadas a los grupos.
- Añadir usuarios a grupos.
- Comprender cómo se heredan permisos desde los grupos.
- Localizar la URL de inicio de sesión de usuarios IAM.
- Probar permisos diferentes sobre S3 y EC2.

### Recursos utilizados del laboratorio 1

- Tres usuarios IAM:
  - `user-1`
  - `user-2`
  - `user-3`
- Tres grupos IAM:
  - `S3-Support`
  - `EC2-Support`
  - `EC2-Admin`
- Amazon S3.
- Amazon EC2.
- Políticas administradas y una política inline.
- Una instancia EC2 previamente disponible.

### Escenario de permisos del laboratorio 1

| Usuario | Grupo | Permisos |
| :--- | :--- | :--- |
| `user-1` | `S3-Support` | Acceso de solo lectura a S3 |
| `user-2` | `EC2-Support` | Acceso de solo lectura a EC2 |
| `user-3` | `EC2-Admin` | Consultar, iniciar y detener instancias EC2 |

### Flujo principal del laboratorio 1

1. [Explorar los usuarios y grupos IAM](01-1-lab-introduccion-a-aws-identity-and-access-management#31-crear-user-1).
2. [Revisar las políticas `AmazonS3ReadOnlyAccess` y `AmazonEC2ReadOnlyAccess`](01-1-lab-introduccion-a-aws-identity-and-access-management#51-crear-la-política-de-lectura-de-s3).
3. [Revisar la política inline del grupo `EC2-Admin`](01-1-lab-introduccion-a-aws-identity-and-access-management#55-crear-la-política-inline-de-administración-de-ec2).
4. [Añadir cada usuario a su grupo correspondiente](01-1-lab-introduccion-a-aws-identity-and-access-management#61-asociar-user-1-a-s3-support).
5. [Comprobar qué servicios puede consultar cada uno](01-1-lab-introduccion-a-aws-identity-and-access-management#74-configurar-perfiles-aws-cli).
6. Verificar que:
   - [`user-1` puede consultar S3, pero no EC2](01-1-lab-introduccion-a-aws-identity-and-access-management#83-probar-user-1).
   - [`user-2` puede consultar EC2, pero no modificar instancias](01-1-lab-introduccion-a-aws-identity-and-access-management#84-probar-user-2).
   - [`user-3` puede detener una instancia EC2](01-1-lab-introduccion-a-aws-identity-and-access-management#85-probar-user-3).

Este laboratorio se centra principalmente en IAM y en la evaluación de permisos.

---

## Lab 2: Creating a VPC and Launching a Web Application in an EC2 Instance

Este laboratorio crea la infraestructura de red necesaria para alojar una aplicación web en EC2.

### Objetivos del laboratorio 2

- Crear una VPC.
- Crear dos subredes públicas.
- Crear y asociar un Internet Gateway.
- Crear una tabla de rutas pública.
- Crear un grupo de seguridad.
- Lanzar una instancia EC2.
- Configurar una aplicación web mediante User Data.
- Comprobar el acceso a la aplicación desde un navegador.

---

## Lab 3: Configure a Web Application to use an Amazon S3 Bucket and DynamoDB Table

Este laboratorio amplía la aplicación web del laboratorio anterior para utilizar almacenamiento de objetos y una base de datos NoSQL. La aplicación es un directorio de empleados que almacena información e imágenes.

### Objetivos del laboratorio 3

- Crear un bucket S3.
- Crear una política para el bucket.
- Subir objetos a S3.
- Configurar la aplicación para usar imágenes almacenadas en S3.
- Crear una tabla DynamoDB.
- Probar la aplicación desde su interfaz web.
- Gestionar elementos de DynamoDB desde la consola.
- Crear elementos directamente en DynamoDB.

---

## Lab 4: Configure High Availability for Your Application

Este laboratorio mejora la arquitectura anterior para proporcionar alta disponibilidad y escalado horizontal.

### Objetivos del laboratorio 4

- Revisar la instancia EC2 y la aplicación existente.
- Crear un Application Load Balancer.
- Crear un grupo de destino.
- Crear una plantilla de lanzamiento.
- Crear un Auto Scaling Group.
- Distribuir instancias entre zonas de disponibilidad.
- Probar el balanceo de carga.
- Provocar una situación de carga para observar el escalado automático.

---

## Relación entre los laboratorios

| Laboratorio | Tema principal | Resultado |
| :--- | :--- | :--- |
| **Lab 1** | IAM | Usuarios, grupos y permisos diferenciados |
| **Lab 2** | VPC y EC2 | Aplicación web desplegada en una red pública |
| **Lab 3** | S3 y DynamoDB | Aplicación integrada con almacenamiento y base de datos |
| **Lab 4** | ALB y Auto Scaling | Aplicación balanceada, redundante y escalable |

---

## Visión global

Al finalizar los laboratorios de esta guía, se habrá construido progresivamente una aplicación web con esta arquitectura:

```mermaid
%%{init: {
  "flowchart": {
    "curve": "monotoneX"
  }
}}%%
flowchart TD
    U[Usuarios] --> ALB[Application Load Balancer]

    ALB --> EC2A[Instancia EC2<br/>Zona de disponibilidad A]
    ALB --> EC2B[Instancia EC2<br/>Zona de disponibilidad B]

    EC2A --> S3[Amazon S3<br/>Imágenes de empleados]
    EC2B --> S3

    EC2A --> DDB[Amazon DynamoDB<br/>Tabla Employees]
    EC2B --> DDB

    ASG[Auto Scaling Group] -.-> EC2A
    ASG -.-> EC2B

    IAM[IAM<br/>Usuarios, grupos,<br/>roles y políticas] -.-> ALB
    IAM -.-> EC2A
    IAM -.-> EC2B
    IAM -.-> S3
    IAM -.-> DDB

    VPC[VPC<br/>Subredes públicas,<br/>rutas y grupos de seguridad] -.-> ALB
    VPC -.-> EC2A
    VPC -.-> EC2B
```

IAM controla qué usuarios y componentes pueden acceder a cada servicio. VPC proporciona la red, EC2 ejecuta la aplicación, S3 almacena imágenes, DynamoDB conserva los datos y el balanceador junto con Auto Scaling proporcionan disponibilidad y capacidad de crecimiento.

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
> - Para los laboratorios posteriores en el entorno local, esta guía servirá como referencia funcional.
> - Cada laboratorio se adaptará manteniendo sus objetivos, aunque algunos elementos gestionados de AWS podrán representarse mediante recursos simulados o equivalentes locales.
