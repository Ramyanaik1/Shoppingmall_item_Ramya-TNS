# 🛒 Shopping Mall Item Management System

## 📌 Project Overview

The **Shopping Mall Item Management System** is a web application developed using **Spring Boot** that allows users to manage shopping mall items efficiently.

The application follows a layered architecture including **Controller, Service, Repository, and Entity layers** to perform operations such as adding, updating, viewing, and deleting items.

This project demonstrates the implementation of **CRUD operations** using **Spring Boot, Maven, and REST APIs**.

---

## 🚀 Features

* ➕ Add new shopping mall items
* 📋 View list of available items
* ✏️ Update item details
* ❌ Delete items
* 🔎 Search and manage item records
* 🗄️ Database integration using Spring Data JPA

---

## 🛠️ Technologies Used

* **Java**
* **Spring Boot**
* **Spring Data JPA**
* **Maven**
* **REST API**
* **MySQL / H2 Database**
* **IntelliJ IDEA / Eclipse / Spring Tool Suite**

---

## 📂 Project Structure

```
Shoppingmall_item_Ramya-TNS
│
└── Shoppingmall_product1
    │
    ├── src/main/java/com/example/Shoppingmall_product1
    │   │
    │   ├── controller
    │   │     └── Item_Controller.java
    │   │
    │   ├── entity
    │   │     └── Item_entity.java
    │   │
    │   ├── repository
    │   │     └── Item_repo.java
    │   │
    │   ├── service
    │   │     └── Item_Service.java
    │   │
    │   └── ShoppingmallProduct1Application.java
    │
    ├── src/main/resources
    │     └── application.properties
    │
    └── pom.xml
```

---

## ⚙️ Installation and Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Ramyanaik1/Shoppingmall_item_Ramya-TNS.git
```

### 2️⃣ Open the Project

Open the project in:

* **IntelliJ IDEA**
* **Eclipse**
* **Spring Tool Suite (STS)**

### 3️⃣ Install Dependencies

Maven will automatically download dependencies from the **pom.xml** file.

### 4️⃣ Configure Database

Update the **application.properties** file with your database configuration.

Example:

```
spring.datasource.url=jdbc:mysql://localhost:3306/shoppingmall
spring.datasource.username=root
spring.datasource.password=yourpassword

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### 5️⃣ Run the Application

Run the main class:

```
ShoppingmallProduct1Application.java
```

Spring Boot will start the server on:

```
http://localhost:8080
```

---

## 🔄 CRUD Operations

| Operation | Description                       |
| --------- | --------------------------------- |
| Create    | Add new shopping mall items       |
| Read      | Retrieve and display item details |
| Update    | Modify existing item information  |
| Delete    | Remove items from the database    |

---

## 📡 API Endpoints (Example)

| Method | Endpoint      | Description    |
| ------ | ------------- | -------------- |
| GET    | `/items`      | Get all items  |
| GET    | `/items/{id}` | Get item by ID |
| POST   | `/items`      | Add new item   |
| PUT    | `/items/{id}` | Update item    |
| DELETE | `/items/{id}` | Delete item    |

---

## 🎯 Learning Objectives

This project helps in understanding:

* Spring Boot project structure
* REST API development
* CRUD operations with Spring Data JPA
* Layered architecture (Controller, Service, Repository)
* Maven dependency management

---

## 👩‍💻 Author

**Ramya Naik**
Computer Science Engineering Student

GitHub:
https://github.com/Ramyanaik1

---

## 📄 License

This project is developed for **educational and learning purposes**.
