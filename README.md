# 🛒 JSON Server – Mock eCommerce REST API

This project uses **JSON Server** to provide a mock REST API for an eCommerce application using a single `db.json` file.

It is ideal for:
- Frontend development
- UI prototyping
- API testing
- Training and demos

---

## 📦 Features

- Zero backend coding
- Fully functional REST APIs
- Supports CRUD operations
- Realistic eCommerce data
- Works with React, Angular, or plain JavaScript

---
## Install JSON Server

## Global installation (recommended):

npm install -g json-server


## OR local installation:

npm install json-server

## 🔗 Available API Endpoints
📦 Products
GET    /products   - Get all products
GET    /products/1 - Get one product by id
POST   /products   - Add new product
PUT    /products/1 - Update one product by id
PATCH  /products/1 - Miner update one product by id
DELETE /products/1 - Delete one by id
GET /products?category=Laptops
GET /products?brand=apple

👤 Users
GET    /users
GET    /users/2
POST   /users

🛒 Carts
GET    /carts
GET    /carts?userId=2
POST   /carts
PATCH  /carts/1
DELETE /carts/1


