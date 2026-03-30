# RosiTask - Sistema de Gestión para Papelería

API REST backend desarrollada como proyecto académico, orientada a la gestión operativa de una papelería de barrio.

## Tecnologías utilizadas

- **Java 21**
- **Spring Boot 3.2**
- **Spring Data JPA / Hibernate**
- **MySQL 8**
- **Maven**
- **Swagger / OpenAPI 3** (documentación de endpoints)
- **Apache POI** (generación de archivos Excel)
- **iTextPDF** (generación de PDFs)
- **Spring Mail** (envío de correos)

## Módulos desarrollados

- Gestión de Productos
- Gestión de Proveedores
- Gestión de Usuarios
- Ventas y Pedidos
- Nómina y Egresos
- Descuentos y Promociones

## Cómo ejecutar el proyecto

1. Clonar el repositorio
2. Crear la base de datos: `CREATE DATABASE papeleria_db;`
3. Configurar credenciales en `src/main/resources/application.properties`
4. Ejecutar con Maven o desde un IDE como Eclipse o VS Code
5. Acceder a la documentación en: `http://localhost:8282/swagger-ui/index.html`

## Estado del proyecto

Proyecto en desarrollo — entregado parcialmente por limitaciones de tiempo.
La arquitectura base, los modelos de datos y los endpoints REST principales están implementados y funcionales.
