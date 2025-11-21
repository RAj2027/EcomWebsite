# 🛒 Cart CRUD Implementation Guide

## ✅ What's Been Implemented

### BACKEND (src/routes/cartRoutes.js)
1. **POST /cart/add** - Add product to cart
2. **GET /cart/:user_id** - Get all cart items with product details
3. **DELETE /cart/delete/:id** - Remove item from cart

### FRONTEND
1. **order-page.html** - `addToCart()` function
2. **cart.html** - Full cart management with `loadCart()` and `removeItem()`

---

## 🚀 Quick Start

### 1. Start Your Server
```bash
node src/server.js
```

Server will run on: `http://localhost:4000`

### 2. Create Test Data

Run this SQL in phpMyAdmin:

```sql
-- Create test user
INSERT INTO users (username, email, password, role) 
VALUES ('testuser', 'test@fitcheckco.com', 'password123', 'customer');

-- Create test products
INSERT INTO products (vendor_id, name, price, description, image, stock) VALUES
(1, 'Graphic Print T-Shirt', 212.00, 'Stylish graphic tee', '/public/images/products/shirt1.png', 50),
(1, 'Thorns Graphic T', 145.00, 'Cool thorns design', '/public/images/products/shirt2.png', 30),
(1, 'Baggy Fit Hoodie', 80.00, 'Comfortable hoodie', '/public/images/products/hoodie.png', 25),
(1, 'Faded Relaxed-Fit Jeans', 210.00, 'Classic jeans', '/public/images/products/jean.png', 40);
```

### 3. Test the Flow

#### Option A: Using the Frontend
1. Open `http://localhost:4000/views/order-page.html`
2. Click "Add to Cart" button
3. You'll be redirected to cart page
4. View your cart items
5. Click delete button to remove items

#### Option B: Using Postman/Thunder Client

**Add to Cart:**
```
POST http://localhost:4000/cart/add
Content-Type: application/json

{
  "user_id": 1,
  "product_id": 1,
  "qty": 2
}
```

**Get Cart:**
```
GET http://localhost:4000/cart/1
```

**Delete Item:**
```
DELETE http://localhost:4000/cart/delete/1
```

---

## 📝 How It Works

### Frontend Flow

#### 1. Add to Cart (order-page.html)
```javascript
// When user clicks "Add to Cart"
addToCart() {
  - Gets user_id from localStorage
  - Gets product_id and quantity
  - POSTs to /cart/add
  - Redirects to cart.html on success
}
```

#### 2. View Cart (cart.html)
```javascript
// On page load
loadCart() {
  - Gets user_id from localStorage
  - Fetches from /cart/:user_id
  - Displays all cart items
  - Calculates totals
}
```

#### 3. Remove Item (cart.html)
```javascript
// When user clicks delete button
removeItem(cartItemId) {
  - Confirms with user
  - Sends DELETE to /cart/delete/:id
  - Reloads cart
}
```

### Backend Flow

#### POST /cart/add
```
Input: { user_id, product_id, qty }
↓
Insert into cart_items table
↓
Return: { message, cart_item_id }
```

#### GET /cart/:user_id
```
Input: user_id (URL param)
↓
JOIN cart_items + products
↓
Return: Array of cart items with product details
```

#### DELETE /cart/delete/:id
```
Input: cart_item_id (URL param)
↓
Delete from cart_items
↓
Return: { message: "Item removed" }
```

---

## 🔧 Configuration

### Update API URL (if needed)
In `cart.html`, change:
```javascript
const API_URL = 'http://localhost:4000';
```

### Set User ID
The frontend uses localStorage to get user_id:
```javascript
const user = JSON.parse(localStorage.getItem('user') || '{}');
const user_id = user.id || 1; // Defaults to 1 for testing
```

To set a user in localStorage (run in browser console):
```javascript
localStorage.setItem('user', JSON.stringify({ id: 1, name: 'Test User' }));
```

---

## 🎯 API Endpoints Summary

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/cart/add` | Add product to cart |
| GET | `/cart/:user_id` | Get user's cart items |
| DELETE | `/cart/delete/:id` | Remove cart item |

---

## 🐛 Troubleshooting

### Cart not loading?
- Check if server is running on port 4000
- Check browser console for errors
- Verify user_id exists in database

### Can't add to cart?
- Verify product_id exists in products table
- Check if user_id is valid
- Look at server console for errors

### CORS errors?
Add this to server.js if needed:
```javascript
app.use((req, res, next) => {
  res.header('Access-Control-Allow-Origin', '*');
  res.header('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE');
  res.header('Access-Control-Allow-Headers', 'Content-Type');
  next();
});
```

---

## ✨ Features Included

✅ Add products to cart
✅ View cart with product details
✅ Remove items from cart
✅ Quantity display
✅ Price calculations
✅ Empty cart message
✅ Smooth animations
✅ Error handling
✅ User-friendly alerts

---

## 🚀 Next Steps (Optional Enhancements)

1. **Update Quantity** - Add PUT endpoint to update qty
2. **Authentication** - Protect routes with JWT
3. **Stock Validation** - Check product stock before adding
4. **Duplicate Prevention** - Update qty if item already in cart
5. **Checkout Flow** - Create order from cart items

---

## 📞 Support

If you encounter any issues:
1. Check server console for errors
2. Check browser console for frontend errors
3. Verify database tables exist
4. Ensure test data is inserted

Your cart system is now fully functional! 🎉
