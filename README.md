# 👟 Tienda Online de Tenis

Aplicación web desarrollada con Spring Boot que simula una tienda online para la venta de tenis deportivos.

El proyecto implementa una arquitectura en capas y una estructura de entidades relacionadas para gestionar productos, usuarios y carrito de compras.

---

## 📖 Descripción

Esta aplicación permite:

- Gestionar productos
- Crear usuarios
- Asociar un carrito a cada usuario
- Agregar productos al carrito
- Calcular el total de la compra

El objetivo principal es aplicar conceptos de:

- Desarrollo Backend con Spring Boot
- Diseño de modelos relacionales
- API REST
- Persistencia con JPA

---

## 🏗️ Arquitectura

El proyecto sigue una arquitectura en capas:

- Controller → Manejo de endpoints REST
- Service → Lógica de negocio
- Repository → Acceso a base de datos
- Model → Entidades del sistema

---

## 🧩 Modelo de Datos

El sistema está compuesto por las siguientes entidades:

### 👤 User
Representa al usuario de la tienda.
- Un usuario tiene un carrito asociado.

### 🛒 Cart
Representa el carrito de compras.
- Pertenece a un usuario.
- Contiene múltiples productos a través de CartItem.

### 📦 Product
Representa los tenis disponibles en la tienda.
- Puede estar en múltiples carritos.

### 🧾 CartItem
Entidad intermedia que relaciona Cart y Product.
- Permite almacenar la cantidad de cada producto en el carrito.

---

## 📊 Relaciones entre Entidades

User (1) → (1) Cart  
Cart (1) → (N) CartItem  
Product (1) → (N) CartItem  

Esta estructura permite manejar cantidades y cálculos de manera flexible y escalable.

---

## 🚀 Funcionalidades Implementadas

- Crear, actualizar y eliminar productos
- Listar productos disponibles
- Crear usuarios
- Crear carrito asociado a usuario
- Agregar productos al carrito
- Calcular total del carrito

---

## 📂 Estructura del Proyecto

proyecto-[onlineshoes-grupo2]/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/[grupo2|onlineshoes]/│   │   │       
│   │   │           ├── [onlineshoesgrupo2]Application.java
│   │   │           ├── controller/
│   │   │           ├── service/
│   │   │           ├── repository/
│   │   │           ├── model/
│   │   │           │   ├── entity/     
│   │   │           │   └── dto/
│   │   │           ├── exception/
│   │   │           └── config/         
│   │   └── resources/
│   │       ├── application.properties
│   │       └── application-dev.properties
│   └── test/
├── pom.xml
└── README.md
