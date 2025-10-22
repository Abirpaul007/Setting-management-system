# ⚙️ Setting Management System

A comprehensive **user settings management platform** designed to handle user profiles, authentication, and password security through a modern and responsive interface.  
Built using **React Native (Expo)** on the frontend and **Node.js + Express + MongoDB** on the backend, this project ensures smooth integration, secure data flow, and an intuitive user experience.

---

## 🌟 Overview

The **Setting Management System** enables users to:
- Create an account and log in securely  
- Manage and update personal details (name, phone, age, etc.)  
- Change passwords with validation  
- Maintain persistent user sessions using JWT  
- Interact with a clean, mobile-first UI  

This system is ideal for mobile apps requiring personalized settings management, profile configuration, and secure authentication mechanisms.

---

## 🚀 Features

- 🔐 **User Authentication**
  - Signup and login system with JWT token authentication
  - Encrypted password storage using bcrypt

- 👤 **Profile Management**
  - View and update personal details
  - Persist user data in MongoDB

- 🔄 **Password Change**
  - Validate current password and update securely

- ✅ **Form Validation**
  - Backend + frontend validation for all inputs

- 📱 **Cross-Platform**
  - Built using **React Native (Expo)** for Android & iOS

- 🎨 **Modern UI**
  - Smooth design with gradients and responsive layouts

---

## 🧰 Tech Stack

| Layer | Technologies |
|:------|:--------------|
| **Frontend** | React Native (Expo), Axios, AsyncStorage, Expo Router |
| **Backend** | Node.js, Express.js, MongoDB, Mongoose |
| **Authentication** | JSON Web Token (JWT) |
| **Design** | LinearGradient, Custom Styles, Expo Icons |

---

## ⚙️ Installation & Setup Guide

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Abirpaul007/Setting-management-system.git
cd Setting-management-system
```
2️⃣ Install Dependencies
For Frontend:
```bash
npm install
```
For Backend:
```bash
cd backend
npm install
```
3️⃣ Configure Environment Variables



4️⃣ Run the Application
Start Backend Server
```bash
cd backend
node server.js
```
Start Frontend (Expo)
```bash
npx expo start
```
🔐 Authentication & User Profile API
📘 Overview

This API provides user registration, login, and profile management using Express, MongoDB, and JWT authentication.

Base URL:
```bash
/api
```
🚀 Endpoints
1️⃣ Register a New User

Endpoint:
```bash
POST /api/auth/register
```

Description:
Creates a new user account, initializes their profile settings, and returns a JWT token.
```bash
Request Body:

{
  "email": "user@example.com",
  "password": "securepassword"
}
```

Validation Rules:

email → must be a valid email.

password → minimum 6 characters.

Success Response:
```bash
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR..."
}
```

Error Responses:

Status	Example Message	Cause
400	{"success": false, "message": "Invalid email"}	Invalid email format
400	{"success": false, "message": "Password must be 6+ chars"}	Password too short
400	{"success": false, "message": "Email already exists"}	Email already in use
500	{"success": false, "message": "Server error"}	Internal server issue
2️⃣ Login Existing User

Endpoint:
```bash
POST /api/auth/login
```

Description:
Authenticates a user using their email and password and returns a JWT token.
```bash
Request Body:

{
  "email": "user@example.com",
  "password": "securepassword"
}

```
Validation Rules:

email → must be valid.

password → required (cannot be empty).
```bash
Success Response:

{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR..."
}
```

Error Responses:
```bash
Status	Example Message	Cause
400	{"success": false, "message": "Invalid credentials"}	Wrong email or password
400	{"success": false, "message": "Invalid email"}	Invalid email format
500	{"success": false, "message": "Server error"}	Internal server issue
```
🔑 Protected Routes

Once logged in, include your token in the header for any authenticated request:

Header Example:

Authorization: Bearer <your_jwt_token>

3️⃣ Get User Profile

Endpoint:
```bash
GET /api/settings/profile
```

Description:
Fetches the current user’s saved profile details.

Headers:

Authorization: Bearer <token>


Success Response:
```bash
{
  "success": true,
  "profile": {
    "name": "John Doe",
    "age": 25,
    "phone": "9876543210"
  }
}
```
4️⃣ Update User Profile

Endpoint:
```bash
PUT /api/settings/profile
```

Description:
Updates user profile details (name, age, phone).

Headers:

Authorization: Bearer <token>


Request Body:
```bash
{
  "profile": {
    "name": "John Doe",
    "age": 25,
    "phone": "9876543210"
  }
}
```

Success Response:
```bash
{
  "success": true,
  "profile": {
    "name": "John Doe",
    "age": 25,
    "phone": "9876543210"
  }
}
```

Error Responses:

Status	Example Message	Cause
400	{"success": false, "message": "Invalid token"}	Missing or bad token
500	{"success": false, "message": "Server error"}	Internal issue
