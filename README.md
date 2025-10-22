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
500	{"success": false, "message": "Server error"}	Internal issue1. How would you structure the API service layer for preference management?

You should isolate all API logic into a separate service module — this keeps your UI components clean and reusable.

Example structure:
```bash
/src
 ├── api/
 │    ├── index.js              // Axios instance & interceptors
 │    ├── authService.js        // login, register
 │    └── preferenceService.js  // preferences CRUD
 └── screens/
      └── PreferencesScreen.js
```

preferenceService.js:
```bash
import api from "./index";

export const getPreferences = async () => {
  return await api.get("/preferences");
};

export const updatePreferences = async (data) => {
  return await api.put("/preferences", data);
};

export const resetPreferences = async () => {
  return await api.delete("/preferences");
};

```
index.js (centralized Axios setup):
```bash
import axios from "axios";
import AsyncStorage from "@react-native-async-storage/async-storage";
import { API_URL } from "@/constants/api";

const api = axios.create({ baseURL: API_URL });

api.interceptors.request.use(async (config) => {
  const token = await AsyncStorage.getItem("token");
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

export default api;
```

✅ This approach ensures:

Single source of truth for all API calls.

Automatic token injection into headers.

Easy to mock during testing.

⚠️ 2. What approach would you take for handling API errors and loading states?

A clean approach is to use React hooks with consistent state tracking (loading, error, data).

Example in React Native:
```bash
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);

const handleUpdatePreferences = async (data) => {
  try {
    setLoading(true);
    setError(null);
    await updatePreferences(data);
    Alert.alert("Success", "Preferences updated!");
  } catch (err) {
    console.error(err);
    setError(err.response?.data?.message || "Something went wrong");
  } finally {
    setLoading(false);
  }
};

```
UI feedback:

Loading: show spinner or disable Save button.

Error: display via toast or inline message.

Success: show a confirmation message.

Optionally, for global error handling, you can use:

Axios interceptors to catch 401s or 500s.

Custom error utility to normalize messages.

📶 3. How would you implement offline support for preference changes?

Offline support ensures users can update preferences even without internet, and sync changes later.

Approach:

Detect network status:
```bash
import NetInfo from "@react-native-community/netinfo";

const isConnected = await NetInfo.fetch().then(state => state.isConnected);

```
If offline, store pending changes locally:
```bash
await AsyncStorage.setItem("pendingPreferences", JSON.stringify(data));


When online again, sync automatically:

NetInfo.addEventListener(state => {
  if (state.isConnected) {
    const pending = await AsyncStorage.getItem("pendingPreferences");
    if (pending) {
      await updatePreferences(JSON.parse(pending));
      await AsyncStorage.removeItem("pendingPreferences");
    }
  }
});
```

Optionally, use libraries like:

Redux Toolkit Query with caching and revalidation.

React Query with onSuccess, onError, and retry strategies.

✅ This gives a smooth user experience and prevents data loss when offline.

🧠 4. What type definitions would you create for the preference data structures?

If you’re using TypeScript, define clear interfaces to ensure type safety and consistency across the app.

Example:
```bash
// types/preferences.ts
export interface UserPreferences {
  theme: "light" | "dark";
  notifications: {
    email: boolean;
    push: boolean;
  };
  language: string;
  privacy: {
    showProfile: boolean;
    shareData: boolean;
  };
}

export interface PreferenceResponse {
  success: boolean;
  preferences: UserPreferences;
}

```
Usage in frontend:
```bash
const [preferences, setPreferences] = useState<UserPreferences | null>(null);
```

Usage in backend (Node.js with Mongoose Schema):
```bash
const PreferenceSchema = new mongoose.Schema({
  userId: { type: mongoose.Schema.Types.ObjectId, ref: "User", required: true },
  theme: { type: String, enum: ["light", "dark"], default: "light" },
  notifications: {
    email: { type: Boolean, default: true },
    push: { type: Boolean, default: true },
  },
  language: { type: String, default: "en" },
  privacy: {
    showProfile: { type: Boolean, default: true },
    shareData: { type: Boolean, default: false },
  },
});
```

