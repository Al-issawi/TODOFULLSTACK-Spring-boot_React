# TODOFULLSTACK-Spring-boot_React

# TODO Project

Proyecto de práctica para la gestión de productos.

La idea de este proyecto es tener un pequeño CRUD de productos usando Spring Boot en el backend y React en el frontend.

Por ahora el backend solo tiene la configuración inicial del proyecto, la entidad `Product` y su repositorio. La API y el resto de funcionalidades se irán añadiendo poco a poco.

## Tecnologías

### Backend
- Java 17
- Spring Boot
- Spring Data JPA
- MySQL
- Maven

### Frontend
- React + Vite

--------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Cómo levantar el proyecto

## 1. Clonar el repositorio

```bash
git clone <url-del-repositorio>
```

Abrir el proyecto con IntelliJ IDEA y dejar que Maven descargue las dependencias.

---

## 2. Crear la base de datos

Crear una base de datos en MySQL:

```sql
CREATE DATABASE db_backend_products;
```

---

## 3. Configurar `application.properties`

Modificar el usuario y la contraseña según vuestra instalación de MySQL:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/db_backend_products
spring.datasource.username=root
spring.datasource.password=TU_PASSWORD
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=update
```

Con `ddl-auto=update`, Hibernate creará las tablas automáticamente si no existen.

---

## 4. Ejecutar el backend

Desde IntelliJ, ejecutar la clase principal de Spring Boot.

El servidor arrancará en:

```text
http://localhost:8080
```

---

# Frontend

Entrar en la carpeta del frontend:

```bash
cd react-app
```

Instalar las dependencias:

```bash
npm install
```

Ejecutar la aplicación:

```bash
npm run dev
```

La aplicación estará disponible en:

```text
http://localhost:5173
```

---

# Estructura del frontend

```text
src
│
├── assets
├── components
│   ├── ProductApp.jsx
│   ├── ProductDetail.jsx
│   ├── ProductForm.jsx
│   └── ProductGrid.jsx
│
├── services
│   └── ProductService.js
│
├── App.jsx
├── App.css
├── index.css
└── main.jsx
```

---

# Estado actual

✅ Configuración inicial de Spring Boot.

✅ Entidad `Product`.

✅ Repositorio `ProductRepository`.

✅ Frontend en React.

🚧 Pendiente:
- Crear los servicios.
- Crear los controladores.
- Añadir las operaciones CRUD completas.
- Mejorar las validaciones.
- login-logout con con los requiesitos de Auth.

Si tienes cualquier problema al levantar el proyecto, revisa primero la conexión con MySQL y que tanto el backend como el frontend estén ejecutándose.


<img width="1920" height="872" alt="image" src="https://github.com/user-attachments/assets/6bc13ddd-9ee4-41d5-b2db-91e65b33c4ef" />
