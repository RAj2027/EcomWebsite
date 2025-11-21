# 🔐 Authentication System Setup Guide

## ✅ What's Been Implemented

### BACKEND
- ✅ **POST /auth/signup** - Register new users with bcrypt password hashing
- ✅ **POST /auth/login** - Login with email/password verification
- ✅ **GET /auth/verify** - Check if auth system is active
- ✅ Password hashing using bcrypt (10 salt rounds)
- ✅ Email and username uniqueness validation
- ✅ Password strength validation (min 6 characters)

### FRONTEND
- ✅ **signup.html** - Complete signup form with validation
- ✅ **login.html** - Complete login form with session storage
- ✅ **auth.js** - Helper functions for authentication
- ✅ localStorage session management
- ✅ Role-based redirects (customer/vendor)

---

## 🚀 Quick Start

### 1. Install bcrypt
```bash
npm install bcrypt
```

### 2. Start Your Server
```bash
node src/server.js
```

### 3. Test the Authentication Flow

#### A. Sign Up
1. Visit: `http://localhost:4000/views/signup.html`
2. Fill in the form:
   - Full Name: `John Doe`
   - Email: `john@example.com`
   - Password: `password123`
   - Confirm Password: `password123`
3. Click "Create Account"
4. You'll be redirected to login page

#### B. Login
1. Visit: `http://localhost:4000/views/login.html`
2. Enter credentials:
   - Email: `john@example.com`
   - Password: `password123`
3. Click "Sign In"
4. You'll be redirected to home page

---

## 📝 API Endpoints

### 1. Signup
```
POST http://localhost:4000/auth/signup
Content-Type: application/json

{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "password123",
  "role": "customer"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "user": {
    "id": 1,
    "username": "johndoe",
    "email": "john@example.com",
    "role": "customer"
  }
}
```

**Error Response (400):**
```json
{
  "success": false,
  "message": "User with this email or username already exists"
}
```

### 2. Login
```
POST http://localhost:4000/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "Login successful",
  "user": {
    "id": 1,
    "username": "johndoe",
    "email": "john@example.com",
    "role": "customer"
  }
}
```

**Error Response (401):**
```json
{
  "success": false,
  "message": "Invalid email or password"
}
```

---

## 💾 Session Management

### How It Works

#### After Successful Login:
```javascript
// User data is stored in localStorage
localStorage.setItem('user', JSON.stringify({
  id: 1,
  username: 'johndoe',
  email: 'john@example.com',
  role: 'customer'
}));
localStorage.setItem('isLoggedIn', 'true');
```

#### Check if User is Logged In:
```javascript
// In any page
const user = JSON.parse(localStorage.getItem('user'));
const isLoggedIn = localStorage.getItem('isLoggedIn') === 'true';

if (isLoggedIn) {
  console.log('User:', user.username);
}
```

#### Logout:
```javascript
localStorage.removeItem('user');
localStorage.removeItem('isLoggedIn');
window.location.href = '/views/login.html';
```

---

## 🛠️ Using Auth Helper Functions

Include `auth.js` in your HTML:
```html
<script src="/public/js/auth.js"></script>
```

### Available Functions:

#### 1. Check if logged in
```javascript
if (isLoggedIn()) {
  console.log('User is logged in');
}
```

#### 2. Get current user
```javascript
const user = getCurrentUser();
console.log(user.username, user.email, user.role);
```

#### 3. Logout
```javascript
logout(); // Clears session and redirects to login
```

#### 4. Require authentication
```javascript
// At the top of protected pages
requireAuth(); // Redirects to login if not authenticated
```

#### 5. Update UI based on auth status
```javascript
updateAuthUI(); // Auto-updates user icon in navbar
```

---

## 🔒 Password Security

### Hashing Process:
```javascript
// Signup - Password is hashed before storing
const saltRounds = 10;
const hashedPassword = await bcrypt.hash(password, saltRounds);
// Stored in database: $2b$10$xyz...abc (60 characters)
```

### Verification Process:
```javascript
// Login - Password is compared with hash
const isMatch = await bcrypt.compare(password, hashedPassword);
// Returns true if password matches
```

---

## 🎯 Role-Based Redirects

### After Login:
```javascript
if (user.role === 'vendor') {
  // Redirect to vendor dashboard
  window.location.href = '/views/vendor-dashboard.html';
} else {
  // Redirect to home page
  window.location.href = '/views/home.html';
}
```

### Creating Vendor Account:
```javascript
// In signup, set role to 'vendor'
{
  "username": "vendor1",
  "email": "vendor@example.com",
  "password": "password123",
  "role": "vendor"
}
```

---

## 🧪 Testing with Postman/Thunder Client

### Test Signup:
```
POST http://localhost:4000/auth/signup
Body (JSON):
{
  "username": "testuser",
  "email": "test@example.com",
  "password": "test123",
  "role": "customer"
}
```

### Test Login:
```
POST http://localhost:4000/auth/login
Body (JSON):
{
  "email": "test@example.com",
  "password": "test123"
}
```

---

## 🐛 Troubleshooting

### "bcrypt not found" error
```bash
npm install bcrypt
```

### "User already exists" error
- Email or username is already registered
- Try different credentials or check database

### Login not working
- Verify email and password are correct
- Check server console for errors
- Ensure bcrypt is installed

### Session not persisting
- Check if localStorage is enabled in browser
- Verify user data is being stored after login
- Check browser console for errors

---

## 📊 Database Schema

The `users` table should have:
```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(255) NOT NULL UNIQUE,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  role ENUM('customer', 'vendor', 'admin') DEFAULT 'customer',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## ✨ Features Included

✅ Secure password hashing with bcrypt
✅ Email and username uniqueness validation
✅ Password strength validation (min 6 chars)
✅ Email format validation
✅ Role-based authentication (customer/vendor)
✅ Session management with localStorage
✅ User-friendly error messages
✅ Automatic redirects after login
✅ Helper functions for auth checks
✅ Clean, minimal code

---

## 🚀 Next Steps (Optional Enhancements)

1. **JWT Tokens** - Use JWT instead of localStorage
2. **Email Verification** - Send verification emails
3. **Password Reset** - Forgot password functionality
4. **Remember Me** - Persistent sessions
5. **Profile Management** - Update user details
6. **Admin Panel** - Manage users
7. **OAuth** - Google/Facebook login

---

## 📞 Quick Reference

| Action | Endpoint | Method |
|--------|----------|--------|
| Signup | `/auth/signup` | POST |
| Login | `/auth/login` | POST |
| Verify | `/auth/verify` | GET |

Your authentication system is now fully functional! 🎉
