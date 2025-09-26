# 🎬 Bienvenidos al Almacén de películas!

## MVP completo con React + Spring Boot

Un sistema completo de tienda de películas online con autenticación, carrito de compras, gestión de stock y panel administrativo.

![Homepage](https://github.com/user-attachments/assets/1eb7dec4-d8f7-45c7-b8e8-8c999f9ea9d2)

### 🌟 Características Principales

#### 🔐 **Autenticación y Autorización**
- Registro/login de usuarios con hash de contraseñas
- JWT tokens para autenticación segura
- Roles diferenciados: Cliente y Administrador

#### 🎭 **Catálogo de Películas**
- Listado completo con información detallada
- Búsqueda por título, director o descripción
- Filtrado por género
- Stock en tiempo real

#### 🛒 **Carrito de Compras**
- Agregar/quitar películas
- Editar cantidades
- Validación de stock
- Cálculo automático de totales

#### 💳 **Sistema de Compras**
- Validación de stock antes de procesar
- Registro de compras en base de datos
- Actualización automática de inventario
- Notificaciones por email

#### 👩‍💼 **Panel Administrativo**
- CRUD completo de películas
- Gestión de stock
- Visualización de compras
- Estadísticas del sistema

### 🏗️ Arquitectura Técnica

#### **Backend - Spring Boot**
- **Framework**: Spring Boot 3.2.0
- **Seguridad**: Spring Security + JWT
- **Base de Datos**: H2 (desarrollo) / PostgreSQL (producción)
- **ORM**: Hibernate/JPA
- **Notificaciones**: Spring Mail
- **API**: REST con CORS configurado

#### **Frontend - React**
- **Framework**: React 18 con TypeScript
- **Routing**: React Router DOM
- **HTTP Client**: Axios
- **Estado**: Context API
- **Estilos**: CSS Modules

### 🚀 Instalación y Ejecución

#### **Prerrequisitos**
- Java 17+
- Node.js 16+
- Maven 3.6+

#### **Backend (Puerto 8080)**
```bash
cd backend
mvn spring-boot:run
```

#### **Frontend (Puerto 3000)**
```bash
cd frontend
npm install
npm start
```

### 🧪 Credenciales de Prueba

#### **Administrador**
- **Usuario**: `admin`
- **Contraseña**: `admin123`

#### **Cliente**
- **Usuario**: `user`
- **Contraseña**: `user123`

### 📊 Base de Datos

El sistema incluye datos de prueba:
- 8 películas populares con información completa
- Usuarios de prueba (admin y cliente)
- Stock inicial configurado

### 🔗 API Endpoints

#### **Autenticación**
- `POST /api/auth/login` - Iniciar sesión
- `POST /api/auth/register` - Registrar usuario

#### **Películas**
- `GET /api/movies` - Listar todas las películas
- `GET /api/movies/{id}` - Obtener película por ID
- `GET /api/movies/search?q={term}` - Buscar películas

#### **Carrito**
- `GET /api/cart` - Obtener items del carrito
- `POST /api/cart` - Agregar item al carrito
- `PUT /api/cart/{id}` - Actualizar cantidad
- `DELETE /api/cart/{id}` - Eliminar item

#### **Compras**
- `POST /api/purchases/checkout` - Procesar compra
- `GET /api/purchases` - Historial de compras

#### **Admin**
- `POST /api/admin/movies` - Crear película
- `PUT /api/admin/movies/{id}` - Actualizar película
- `DELETE /api/admin/movies/{id}` - Eliminar película
- `GET /api/admin/stats` - Estadísticas del sistema

### 🎯 Estado del Proyecto

![Admin Demo](https://github.com/user-attachments/assets/ce9874e8-de18-4e9b-80ad-f980bd266288)

#### ✅ **Completado**
- ✅ Sistema de autenticación completo
- ✅ Catálogo de películas funcional
- ✅ Carrito de compras operativo
- ✅ Sistema de compras con validaciones
- ✅ Panel administrativo básico
- ✅ Integración frontend-backend
- ✅ Base de datos con datos de prueba
- ✅ Responsive design

#### 🚧 **Próximas Mejoras**
- Implementar completamente el panel admin
- Página de detalle de películas
- Historial de compras detallado
- Sistema de notificaciones en tiempo real
- Integración con pasarela de pagos
- Tests automatizados

### 🛡️ Seguridad

- Contraseñas hasheadas con BCrypt
- Tokens JWT con expiración
- Validación de entrada en frontend y backend
- Autorización basada en roles
- CORS configurado para desarrollo

### 📝 Notas de Desarrollo

- La aplicación está configurada para desarrollo local
- Las imágenes de películas usan placeholders
- El email se simula en consola durante desarrollo
- Base de datos H2 en memoria (se reinicia en cada ejecución)

### 🤝 Contribución

Este es un MVP funcional listo para:
- Extensión de funcionalidades
- Implementación de mejoras UI/UX
- Integración con servicios externos
- Despliegue en producción