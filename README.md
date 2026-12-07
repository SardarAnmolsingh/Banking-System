# 🏦 Banking Ledger Management System

<p align="center">

![Node.js](https://img.shields.io/badge/Node.js-20.x-green?logo=node.js)
![Express](https://img.shields.io/badge/Express.js-Backend-black?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-green?logo=mongodb)
![JWT](https://img.shields.io/badge/JWT-Authentication-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Status](https://img.shields.io/badge/Status-Completed-success)

</p>

A **secure RESTful Banking Ledger Management System** built using **Node.js, Express.js, MongoDB, and JWT Authentication**.

The application enables users to securely manage bank accounts, perform transactions, authenticate using JWT, and maintain complete transaction records while following a scalable MVC architecture.

---

# ✨ Features

- 🔐 JWT Authentication
- 👤 User Registration & Login
- 🍪 Secure Cookie Authentication
- 🔒 Password Hashing using bcrypt
- 🏦 Bank Account Management
- 💰 Deposit Money
- 💸 Withdraw Money
- 📊 Transaction History
- 📧 Email Integration using Nodemailer
- 🛡 Protected API Routes
- ⚡ RESTful API Design
- 📂 Modular MVC Architecture

---

# 🛠 Tech Stack

## Backend

- Node.js
- Express.js

## Database

- MongoDB
- Mongoose

## Authentication

- JWT
- bcryptjs
- Cookie Parser

## Email Service

- Nodemailer
- Google OAuth2

## Development Tools

- Postman
- Git
- GitHub
- VS Code

---

# 📁 Project Structure

```text
Banking-System
│
├── src
│   ├── config
│   ├── controllers
│   ├── middleware
│   ├── models
│   ├── routes
│   ├── services
│   └── utils
│
├── server.js
├── package.json
├── .env.example
└── README.md
```

---

# 🚀 Getting Started

## 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/banking-ledger-system.git
```

```bash
cd banking-ledger-system
```

---

## 2️⃣ Install Dependencies

```bash
npm install
```

---

## 3️⃣ Configure Environment Variables

Create a `.env` file in the root directory.

Refer to `.env.example`.

---

## 4️⃣ Run Development Server

```bash
npm run dev
```

Production

```bash
npm start
```

---

# 🔑 Environment Variables

```env
PORT=
MONGO_URI=
JWT_SECRET=

EMAIL_USER=

CLIENT_ID=
CLIENT_SECRET=
REFRESH_TOKEN=

COOKIE_SECRET=
```

---

# 📌 API Modules

## Authentication

- Register User
- Login User
- Logout User

---

## User

- Create Account
- Get Profile
- Update Profile

---

## Transactions

- Deposit Money
- Withdraw Money
- View Transaction History

---

# 🔒 Security Features

- JWT Authentication
- Password Hashing (bcrypt)
- Secure Cookies
- Protected Routes
- Environment Variables
- Token Validation
- MongoDB Injection Prevention

---

# 📈 Future Enhancements

- Admin Dashboard
- Role-Based Access Control (RBAC)
- Transaction Analytics
- PDF Bank Statements
- Docker Support
- Swagger Documentation
- Unit Testing
- CI/CD Pipeline
- Rate Limiting
- Redis Caching

---

# 📷 Screenshots

> Add screenshots here.

```
assets/
├── login.png
├── dashboard.png
├── transactions.png
└── api.png
```

---

# 💡 Learning Outcomes

This project demonstrates practical experience with:

- REST API Development
- Authentication & Authorization
- MongoDB Data Modeling
- Backend Architecture
- Middleware Design
- Secure Authentication
- Environment Variable Management
- Express Routing
- API Testing
- Git & GitHub Workflow

---

# 🤝 Contributing

Contributions, issues, and feature requests are welcome.

Feel free to fork the repository and submit a pull request.

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**Anmol Singh**

- GitHub: https://github.com/yourusername
- LinkedIn: https://linkedin.com/in/yourprofile

---

<p align="center">

⭐ If you found this project helpful, consider giving it a star!

</p>