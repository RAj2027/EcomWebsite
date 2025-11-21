# 🚀 Quick Start: Login as Vendor

## 3 Simple Steps

### 1️⃣ Create Vendor Account

Go to: **http://localhost:4000/views/signup.html**

Fill in:
- Name: `Your Name`
- Email: `your-email@example.com`
- Password: `yourpassword` (min 6 characters)
- Confirm Password: `yourpassword`
- **Account Type: Select "Vendor - Sell products"** ⭐ **IMPORTANT!**

Click **"Create Account"**

---

### 2️⃣ Login

Go to: **http://localhost:4000/views/login.html**

Enter:
- Email: `your-email@example.com`
- Password: `yourpassword`

Click **"Sign In"**

---

### 3️⃣ You're In! 🎉

You'll be automatically redirected to:
**http://localhost:4000/views/vendor-dashboard.html**

Now you can:
- ✅ View your products
- ✅ Add new products
- ✅ Delete products
- ✅ See statistics
- ✅ Manage inventory

---

## 🎯 Test Account (Quick Setup)

Want to test immediately? Create this account:

```
Name: Test Vendor
Email: vendor@test.com
Password: vendor123
Account Type: Vendor
```

Then login with:
```
Email: vendor@test.com
Password: vendor123
```

---

## ⚠️ Important Notes

1. **Must select "Vendor" during signup** - This is the key difference!
2. **Server must be running** on port 4000
3. **Database must be connected** (MySQL via XAMPP)

---

## 🔍 Quick Check

After login, you should see:
- ✅ Sidebar with your name
- ✅ Dashboard, Products, Orders, Analytics, Settings menu
- ✅ 4 stat cards showing metrics
- ✅ Products table
- ✅ "Add Product" button in header

If you see "Access denied" → You're logged in as customer, not vendor!

---

## 🆘 Troubleshooting

**Problem**: Can't access vendor dashboard

**Solution**: Make sure you selected **"Vendor - Sell products"** during signup!

**Quick Fix**: Create a new account and select Vendor this time.

---

That's it! You're ready to manage products on FitCheckCo! 🎉
