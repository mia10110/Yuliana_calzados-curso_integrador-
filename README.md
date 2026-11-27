# Yuliana Calzados

## Descripción del proyecto

Yuliana Calzados es un sistema web orientado a la venta de calzado femenino. Su objetivo es facilitar la gestión comercial y el proceso de compra mediante una aplicación web.

## Tecnologías utilizadas

- Java
- Spring Boot
- Spring MVC y Thymeleaf
- Spring Data JPA / Hibernate
- MySQL
- Maven
- HTML, CSS y JavaScript
- Bootstrap

## Funcionalidades

- Visualización de productos de calzado.
- Carrito de compras.
- Proceso de compra.
- Registro de ventas.
- Actualización del stock de productos.
- Gestión de productos y otras funcionalidades según los módulos implementados.

## Requisitos previos

- JDK compatible con el proyecto.
- MySQL Server.
- Git.
- Visual Studio Code u otro IDE compatible con Java.

## Instalación y ejecución

1. Clonar el repositorio desde GitHub.
2. Crear en MySQL la base de datos indicada en `spring.datasource.url` dentro de
   `src/main/resources/application.properties` (actualmente, `yuliana_calzados3`).
3. Seleccionar esa base de datos e importar `schema_yuliana_calzados.sql`.
4. Configurar las credenciales de MySQL en `src/main/resources/application.properties`.
5. Abrir una terminal en la carpeta del proyecto.
6. Ejecutar la aplicación en Windows:

   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

7. Abrir `http://localhost:8080/` en el navegador (no abrir los archivos de
   `src/main/resources/templates` directamente; Thymeleaf debe procesarlos).

## Control de versiones

El proyecto utiliza Git para registrar los cambios mediante commits y GitHub para alojar el repositorio remoto y mantener un historial de versiones.

## Estado del proyecto

Proyecto académico en desarrollo. La documentación y las funcionalidades se actualizarán conforme avance su implementación.