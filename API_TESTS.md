# Cart API Testing Guide

## Base URL
```
http://localhost:4000
```

---

## 1. Add Product to Cart

### Endpoint
```
POST /cart/add
```

### Headers
```
Content-Type: application/json
```

### Request Body
```json
{
  "user_id": 1,
  "product_id": 1,
  "qty": 2
}
```

### Success Response (201 Created)
```json
{
  "success": true,
  "message": "Product added to cart",
  "cart_item_id": 1,
  "quantity": 2,
  "action": "added"
}
```

### Update Existing Item Response (200 OK)
```json
{
  "success": true,
  "message": "Cart updated successfully",
  "cart_item_id": 1,
  "quantity": 4,
  "action": "updated"
}
```

### Error Responses

**Missing Fields (400)**
```json
{
  "success": false,
  "message": "Missing required fields: user_id and product_id are required"
}
```

**User Not Found (404)**
```json
{
  "success": false,
  "message": "User not found"
}
```

**Product Not Found (404)**
```json
{
  "success": false,
  "message": "Product not found"
}
```

**Insufficient Stock (400)**
```json
{
  "success": false,
  "message": "Insufficient stock. Only 5 items available"
}
```

---

## 2. Get User Cart

### Endpoint
```
GET /cart/:user_id
```

### Example
```
GET /cart/1
```

### Success Response (200 OK)
```json
{
  "success": true,
  "cart_items": [
    {
      "cart_item_id": 1,
      "qty": 2,
      "created_at": "2025-01-21T10:30:00.000Z",
      "product_id": 1,
      "name": "Graphic Print T-Shirt",
      "price": "212.00",
      "image": "/public/images/products/shirt1.png",
      "stock": 50,
      "subtotal": "424.00"
    }
  ],
  "total_items": 1,
  "total_amount": "424.00"
}
```

---

## 3. Update Cart Item Quantity

### Endpoint
```
PUT /cart/update/:cart_item_id
```

### Example
```
PUT /cart/update/1
```

### Headers
```
Content-Type: application/json
```

### Request Body
```json
{
  "qty": 3
}
```

### Success Response (200 OK)
```json
{
  "success": true,
  "message": "Cart item updated",
  "quantity": 3
}
```

---

## 4. Remove Item from Cart

### Endpoint
```
DELETE /cart/remove/:cart_item_id
```

### Example
```
DELETE /cart/remove/1
```

### Success Response (200 OK)
```json
{
  "success": true,
  "message": "Item removed from cart"
}
```

### Error Response (404)
```json
{
  "success": false,
  "message": "Cart item not found"
}
```

---

## Thunder Client / Postman Collection

### Add to Cart Request
```
Method: POST
URL: http://localhost:4000/cart/add
Headers:
  Content-Type: application/json
Body (JSON):
{
  "user_id": 1,
  "product_id": 1,
  "qty": 2
}
```

### Get Cart Request
```
Method: GET
URL: http://localhost:4000/cart/1
```

### Update Cart Item Request
```
Method: PUT
URL: http://localhost:4000/cart/update/1
Headers:
  Content-Type: application/json
Body (JSON):
{
  "qty": 5
}
```

### Remove Cart Item Request
```
Method: DELETE
URL: http://localhost:4000/cart/remove/1
```

---

## Testing Workflow

1. **First, create a test user and product in your database:**

```sql
-- Insert test user
INSERT INTO users (username, email, password, role) 
VALUES ('testuser', 'test@example.com', 'hashedpassword', 'customer');

-- Insert test product
INSERT INTO products (vendor_id, name, price, description, image, stock) 
VALUES (1, 'Graphic Print T-Shirt', 212.00, 'Stylish graphic tee', '/public/images/products/shirt1.png', 50);
```

2. **Test adding to cart:**
   - Use POST /cart/add with user_id=1, product_id=1, qty=2

3. **Verify cart contents:**
   - Use GET /cart/1

4. **Update quantity:**
   - Use PUT /cart/update/1 with new qty

5. **Remove item:**
   - Use DELETE /cart/remove/1

---

## Notes

- The API automatically handles duplicate items by updating quantity
- Stock validation is performed before adding/updating items
- All responses include a `success` field for easy error handling
- Cart items are automatically linked to products via foreign keys
- Deleting a product will cascade delete its cart items

---

## cURL Examples

### Add to Cart
```bash
curl -X POST http://localhost:4000/cart/add \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1, "product_id": 1, "qty": 2}'
```

### Get Cart
```bash
curl http://localhost:4000/cart/1
```

### Update Cart Item
```bash
curl -X PUT http://localhost:4000/cart/update/1 \
  -H "Content-Type: application/json" \
  -d '{"qty": 3}'
```

### Remove Cart Item
```bash
curl -X DELETE http://localhost:4000/cart/remove/1
```
