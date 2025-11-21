# 🔐 How to Login as a Vendor - Complete Guide

## Quick Start (3 Steps)

### Step 1: Create a Vendor Account
1. Go to: `http://localhost:4000/views/signup.html`
2. Fill in the signup form:
   - **Full Name**: Your name
   - **Email**: Your email address
   - **Password**: At least 6 characters
   - **Confirm Password**: Same as password
   - **Account Type**: Select **"Vendor - Sell products"** ⭐
3. Check "I agree to Terms & Conditions"
4. Click "Create Account"

### Step 2: Login with Vendor Account
1. Go to: `http://localhost:4000/views/login.html`
2. Enter your email and password
3. Click "Sign In"
4. You'll be automatically redirected to the vendor dashboard!

### Step 3: Access Vendor Dashboard
- After login, you'll be at: `http://localhost:4000/views/vendor-dashboard.html`
- Start managing your products!

---

## 📋 Detailed Instructions

### Creating a Vendor Account

**Option 1: Through Signup Page (Recommended)**

1. **Navigate to Signup Page**
   ```
   http://localhost:4000/views/signup.html
   ```

2. **Fill in the Form**
   - Full Name: `John Vendor`
   - Email: `vendor@example.com`
   - Password: `vendor123`
   - Confirm Password: `vendor123`
   - Account Type: **Vendor - Sell products** ⭐ (This is the key!)

3. **Submit**
   - Click "Create Account"
   - You'll see: "✅ Account created successfully! Please login."
   - You'll be redirected to login page

**Option 2: Direct Database Insert (For Testing)**

If you want to quickly create a vendor account directly in the database:

```sql
INSERT INTO users (name, email, password, role) 
VALUES ('Test Vendor', 'vendor@test.com', '$2b$10$hashedpassword', 'vendor');
```

Note: The password needs to be bcrypt hashed. Use the signup page instead for proper hashing.

---

## 🔑 Login Process

### Step-by-Step Login

1. **Go to Login Page**
   ```
   http://localhost:4000/views/login.html
   ```

2. **Enter Credentials**
   - Email: The email you used during signup
   - Password: Your password

3. **Click "Sign In"**
   - The system checks your credentials
   - If role is "vendor", you're redirected to vendor dashboard
   - If role is "customer", you're redirected to home page

### What Happens Behind the Scenes

```javascript
// Login checks your role
if (data.user.role === 'vendor') {
  window.location.href = '/views/vendor-dashboard.html';
} else {
  window.location.href = '/views/home.html';
}
```

---

## 🎯 Quick Test Accounts

### Create These Test Accounts

**Vendor Account:**
- Email: `vendor@fitcheckco.com`
- Password: `vendor123`
- Role: Vendor

**Customer Account:**
- Email: `customer@fitcheckco.com`
- Password: `customer123`
- Role: Customer

---

## 🔍 Troubleshooting

### Problem: "Access denied. Vendor account required."

**Cause**: You're logged in as a customer, not a vendor.

**Solution**:
1. Logout from current account
2. Create a new account with "Vendor" role
3. Login with the vendor account

### Problem: Can't access vendor dashboard

**Check these:**
1. ✅ Are you logged in?
   - Check localStorage: `localStorage.getItem('user')`
   
2. ✅ Is your role "vendor"?
   ```javascript
   // Open browser console and run:
   const user = JSON.parse(localStorage.getItem('user'));
   console.log(user.role); // Should be "vendor"
   ```

3. ✅ Is the server running?
   - Check: `http://localhost:4000/api/health`

### Problem: "User not found" or "Invalid credentials"

**Solutions**:
- Make sure you created the account first
- Check if email is correct
- Check if password is correct (case-sensitive)
- Try creating a new account

---

## 🛠️ Manual Database Check

### Check if Vendor Account Exists

```sql
-- Check all users
SELECT id, name, email, role FROM users;

-- Check only vendors
SELECT id, name, email, role FROM users WHERE role = 'vendor';

-- Check specific vendor
SELECT * FROM users WHERE email = 'vendor@example.com';
```

### Update Existing User to Vendor

If you have a customer account and want to make it a vendor:

```sql
UPDATE users 
SET role = 'vendor' 
WHERE email = 'your-email@example.com';
```

---

## 📱 Testing the Complete Flow

### Full Test Scenario

1. **Create Vendor Account**
   ```
   Name: Test Vendor
   Email: testvendor@example.com
   Password: test123
   Role: Vendor
   ```

2. **Login**
   - Use the credentials above
   - Should redirect to vendor dashboard

3. **Verify Dashboard Access**
   - URL should be: `/views/vendor-dashboard.html`
   - You should see:
     - Sidebar with your name
     - Stats cards (Products, Orders, Revenue, Rating)
     - Products table
     - "Add Product" button

4. **Test Product Management**
   - Click "Add Product"
   - Fill in product details
   - Submit
   - Product should appear in table

---

## 🔐 Authentication Flow Diagram

```
User Signup
    ↓
Select "Vendor" Role
    ↓
Account Created (role: vendor)
    ↓
Login with Credentials
    ↓
System Checks Role
    ↓
Role = "vendor"? 
    ↓ YES
Redirect to Vendor Dashboard
    ↓
Dashboard Checks Auth
    ↓
user.role === "vendor"?
    ↓ YES
Show Dashboard
```

---

## 💡 Pro Tips

### 1. Stay Logged In
- Check "Remember me" during login
- Your session persists in localStorage

### 2. Quick Access
- Bookmark: `http://localhost:4000/views/vendor-dashboard.html`
- Direct access if already logged in

### 3. Multiple Accounts
- Use different browsers for testing
- Chrome: Customer account
- Firefox: Vendor account

### 4. Check Your Role Anytime
Open browser console and run:
```javascript
const user = JSON.parse(localStorage.getItem('user'));
console.log('Role:', user.role);
console.log('Name:', user.username);
console.log('ID:', user.id);
```

---

## 🚀 Quick Commands

### Check if Logged In
```javascript
// Browser console
localStorage.getItem('isLoggedIn'); // Should be "true"
```

### Get Current User
```javascript
// Browser console
JSON.parse(localStorage.getItem('user'));
```

### Logout
```javascript
// Browser console
localStorage.clear();
window.location.href = '/views/login.html';
```

### Change Role (Testing Only)
```javascript
// Browser console - Change customer to vendor
const user = JSON.parse(localStorage.getItem('user'));
user.role = 'vendor';
localStorage.setItem('user', JSON.stringify(user));
window.location.reload();
```

---

## 📊 Account Types Comparison

| Feature | Customer | Vendor |
|---------|----------|--------|
| Browse Products | ✅ | ✅ |
| Add to Cart | ✅ | ✅ |
| Place Orders | ✅ | ✅ |
| Vendor Dashboard | ❌ | ✅ |
| Add Products | ❌ | ✅ |
| Manage Products | ❌ | ✅ |
| View Sales Stats | ❌ | ✅ |

---

## 🎓 Example Credentials

### For Quick Testing

**Vendor 1:**
```
Email: vendor1@fitcheckco.com
Password: vendor123
```

**Vendor 2:**
```
Email: vendor2@fitcheckco.com
Password: vendor123
```

**Customer:**
```
Email: customer@fitcheckco.com
Password: customer123
```

---

## ✅ Verification Checklist

After creating vendor account and logging in:

- [ ] Redirected to `/views/vendor-dashboard.html`
- [ ] See vendor name in sidebar
- [ ] See 4 stat cards (Products, Orders, Revenue, Rating)
- [ ] See "Add Product" button
- [ ] See products table
- [ ] Can open "Add Product" modal
- [ ] Can add a test product
- [ ] Product appears in table
- [ ] Can delete product

---

## 🆘 Need Help?

### Common Issues

1. **"Cannot read property 'role' of null"**
   - You're not logged in
   - Go to login page and login

2. **Redirected to home instead of dashboard**
   - Your account is "customer", not "vendor"
   - Create a new account with vendor role

3. **"Access denied" message**
   - Your role is not vendor
   - Check role in localStorage
   - Create vendor account

### Debug Mode

Enable debug logging:
```javascript
// Add to browser console
localStorage.setItem('debug', 'true');
```

---

## 📞 Support

If you're still having issues:

1. Check browser console for errors (F12)
2. Check server logs
3. Verify database connection
4. Check if server is running on port 4000
5. Try creating a fresh vendor account

---

**Last Updated**: 2024  
**Version**: 1.0.0  
**Status**: ✅ Fully Functional
