# 🔧 Troubleshooting Vendor Signup Error

## Common Issues & Solutions

### Issue 1: Server Not Running
**Error**: Cannot connect to server / Network error

**Solution**:
1. Make sure server is running:
   ```bash
   node src/server.js
   ```
   Or:
   ```bash
   npm start
   ```

2. Check if server is on port 4000:
   - Open browser: `http://localhost:4000/api/health`
   - Should see: `{"status":"healthy"}`

---

### Issue 2: Database Connection Error
**Error**: Database connection failed

**Solution**:
1. Start XAMPP
2. Start MySQL service
3. Check port (default: 3306, yours: 3307)
4. Verify database exists: `ecommerce_db`

---

### Issue 3: "User already exists"
**Error**: User with this email already exists

**Solution**:
1. Use a different email
2. Or delete existing user from database:
   ```sql
   DELETE FROM users WHERE email = 'your-email@example.com';
   ```

---

### Issue 4: Password Validation Error
**Error**: Password must be at least 6 characters

**Solution**:
- Use password with 6+ characters
- Example: `vendor123`

---

### Issue 5: Role Not Being Set
**Error**: Account created but role is "customer" instead of "vendor"

**Solution**:
1. Make sure you selected "Vendor - Sell products" in dropdown
2. Check database:
   ```sql
   SELECT id, username, email, role FROM users;
   ```
3. If wrong, update:
   ```sql
   UPDATE users SET role = 'vendor' WHERE email = 'your-email@example.com';
   ```

---

## Quick Test Steps

### Step 1: Check Server
```bash
# Terminal 1 - Start server
node src/server.js

# Should see:
# ✅ Connected to MySQL database
# ✅ Table 'users' ready
# 🚀 Server running on port 4000
```

### Step 2: Test Signup API Directly
Open browser console (F12) and run:

```javascript
// Test signup API
fetch('http://localhost:4000/auth/signup', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    username: 'Test Vendor',
    email: 'testvendor@example.com',
    password: 'vendor123',
    role: 'vendor'
  })
})
.then(r => r.json())
.then(data => console.log('Response:', data))
.catch(err => console.error('Error:', err));
```

**Expected Response**:
```json
{
  "success": true,
  "message": "User registered successfully",
  "user": {
    "id": 1,
    "username": "Test Vendor",
    "email": "testvendor@example.com",
    "role": "vendor"
  }
}
```

### Step 3: Verify in Database
```sql
SELECT * FROM users WHERE email = 'testvendor@example.com';
```

Should show:
- username: Test Vendor
- email: testvendor@example.com
- role: vendor
- password: (hashed)

---

## Debug Mode

### Enable Console Logging

Add this to `src/routes/authRoutes.js` after line 10:

```javascript
router.post('/signup', async (req, res) => {
  console.log('📝 Signup request received:', req.body); // ADD THIS LINE
  const { username, email, password, role = 'customer' } = req.body;
  // ... rest of code
```

This will show what data the server receives.

---

## Common Error Messages

### "Please provide username, email, and password"
- **Cause**: Missing required fields
- **Fix**: Fill in all fields in signup form

### "Please provide a valid email address"
- **Cause**: Invalid email format
- **Fix**: Use proper email format (example@domain.com)

### "Password must be at least 6 characters long"
- **Cause**: Password too short
- **Fix**: Use 6+ character password

### "User with this email or username already exists"
- **Cause**: Email/username already registered
- **Fix**: Use different email or delete existing user

### "Database error"
- **Cause**: MySQL not running or connection issue
- **Fix**: Start XAMPP MySQL service

### "Failed to create user"
- **Cause**: Database insert failed
- **Fix**: Check database permissions and table structure

---

## Manual Vendor Creation (Backup Method)

If signup still doesn't work, create vendor manually:

### Method 1: Using MySQL Workbench/phpMyAdmin

```sql
-- Generate hashed password first (use bcrypt online tool)
-- For password "vendor123", hash is:
-- $2b$10$abcdefghijklmnopqrstuvwxyz1234567890ABCDEFGHIJ

INSERT INTO users (username, email, password, role)
VALUES (
  'Manual Vendor',
  'manual@vendor.com',
  '$2b$10$YourHashedPasswordHere',
  'vendor'
);
```

### Method 2: Using Node.js Script

Create file `create-vendor.js`:

```javascript
const bcrypt = require('bcrypt');
const mysql = require('mysql2');

const db = mysql.createConnection({
  host: 'localhost',
  user: 'root',
  port: 3307,
  password: '',
  database: 'ecommerce_db'
});

async function createVendor() {
  const hashedPassword = await bcrypt.hash('vendor123', 10);
  
  db.query(
    'INSERT INTO users (username, email, password, role) VALUES (?, ?, ?, ?)',
    ['Quick Vendor', 'quick@vendor.com', hashedPassword, 'vendor'],
    (err, result) => {
      if (err) {
        console.error('Error:', err);
      } else {
        console.log('✅ Vendor created! ID:', result.insertId);
      }
      db.end();
    }
  );
}

createVendor();
```

Run:
```bash
node create-vendor.js
```

---

## Verification Checklist

After signup, verify:

- [ ] Server is running (port 4000)
- [ ] MySQL is running (XAMPP)
- [ ] Database `ecommerce_db` exists
- [ ] Table `users` exists
- [ ] Signup form loads
- [ ] All fields are filled
- [ ] "Vendor" is selected in dropdown
- [ ] Password is 6+ characters
- [ ] Passwords match
- [ ] Terms checkbox is checked
- [ ] No console errors (F12)
- [ ] User appears in database
- [ ] Role is set to "vendor"

---

## Still Having Issues?

### Check These:

1. **Browser Console (F12)**
   - Look for red error messages
   - Check Network tab for failed requests

2. **Server Console**
   - Look for error messages
   - Check if request is received

3. **Database**
   - Check if user was created
   - Verify role field

4. **Network**
   - Check if API endpoint is correct
   - Verify server is accessible

---

## Contact Info

If you're still stuck, provide:
1. Error message from browser console
2. Error message from server console
3. Screenshot of signup form
4. Database user table screenshot

---

**Last Updated**: 2024  
**Status**: Troubleshooting Guide
