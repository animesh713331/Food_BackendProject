# 🍽️ Food Menu API

A simple and beginner-friendly **Node.js + Express** backend project that provides:

* Food menu management (CRUD for admin)
* User cart system
* Middleware-based authentication
* Error handling

This project is perfect for learning backend concepts such as routing, middleware, CRUD operations, and request handling.

---

## 🚀 Features

### **👨‍🍳 Admin Features**

* Add new food items
* Update existing food items
* Delete items from menu
* Protected routes using custom middleware

### **🛒 User Features**

* View food menu
* Add items to cart
* Remove items from cart
* View cart

### **🧩 Additional Concepts Covered**

* Express routing
* Custom authentication middleware
* JSON body parsing
* Array-based in-memory database
* Status codes & basic error responses

---

## 📂 Project Structure

```
/your-project
│
├── middleware/
│     └── auth.js
│
├── app.js
└── package.json
```

---

## 🛠️ Installation & Setup

### **1️⃣ Clone the Repository**

```bash
git clone https://github.com/your-username/FoodMenuAPI.git
cd FoodMenuAPI
```

### **2️⃣ Install Dependencies**

```bash
npm install
```

### **3️⃣ Start the Server**

```bash
node app.js
```

The server runs on: **[http://localhost:3000](http://localhost:3000)**

---

## 🧪 API Endpoints

### 🔸 **Public Routes**

#### **Get all food items**

```
GET /food
```

---

### 🔒 Admin Routes (Protected)

Middleware requires token validation.

#### **Add new item**

```
POST /admin
Body:
{
  "id": 17,
  "food": "Pizza",
  "category": "veg",
  "price": 300
}
```

#### **Update an item**

```
PATCH /admin
Body:
{
  "id": 3,
  "price": 1200
}
```

#### **Delete an item**

```
DELETE /admin/:id
```

---

## 🛒 User Cart Routes

#### **Add item to cart**

```
POST /user/:id
```

#### **Remove item from cart**

```
DELETE /user/:id
```

#### **View cart**

```
GET /user
```

---

## 🔐 Authentication Logic

The project includes a simple dummy middleware that checks a hardcoded token.

```js
const token = "ABCDEF";
```

This can later be upgraded to **JWT authentication**.

---

## 📘 Future Improvements

Here are ideas to make the project more advanced:

* Add JWT-based authentication
* Connect to MongoDB or PostgreSQL
* Use MVC folder structure
* Add validation with Joi/express-validator
* Add Swagger API documentation
* Add pagination and search
* Use environment variables (.env)

---

## 🤝 Contributing

Pull requests are welcome! Feel free to open issues for feature requests or bugs.

---

## 🧑‍💻 Author

**Animesh Singh**

If you like this backend project, ⭐ star the repo on GitHub!

---
