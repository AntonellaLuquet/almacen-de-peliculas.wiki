# 4. Arquitectura Técnica y Diseño

## Sistema
- **Frontend:** React 18 + Vite (SPA), Context API, Axios, React Router
- **Backend:** Java 21 + Spring Boot 3.2 (API REST modular), JWT Auth, JPA, H2/PostgreSQL
- **Base de datos relacional:** MySQL, tablas: Usuario, Pelicula, Carrito, ItemCarrito, Compra

## Componentes principales
- Catálogo: listado, filtros, detalles
- Carrito: manejo de productos, totalización, alteración
- Usuarios: registro/login/perfil
- Pedidos: proceso y confirmación email
- Administración: CRUD de catálogo y usuarios

## Diagrama de arquitectura (texto)
Usuario → Frontend (React SPA) → API REST (Spring Boot) → Base de datos  
Administrador → Panel → CRUD películas y usuarios  
Servicio → Envío de emails (confirmación de pedido)

## Estructura carpetas (ejemplo)
- `/frontend/pages/`
- `/frontend/components/`
- `/backend/src/main/java/com/almacenpeliculas/`
- `/docs/wireframes/`

## Control de versiones
- Rama main (estable), dev (desarrollo), rama por feature