# Quick Start Guide

## Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

## Installation

### 1. Frontend Setup
```bash
cd luxe-steps-frontend
npm install
```

Create `.env`:
```
REACT_APP_API_URL=http://localhost:5000/api
```

Start frontend:
```bash
npm run dev
```

### 2. Backend Setup
```bash
cd luxe-steps-backend
npm install
cp .env.example .env
```

Update `.env` with your MongoDB URI and JWT secret.

Start backend:
```bash
npm run dev
```

## Access the Application

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000/api

## Key Features to Test

1. **Browse Products** - Home page displays all luxury shoes
2. **Add to Cart** - Add shoes to shopping cart
3. **Make Reservation** - Reserve a shoe with contact details
4. **Register/Login** - Create account and login
5. **Checkout** - Complete purchase with payment details
6. **Order History** - View previous orders

## API Testing

Use Postman or similar tool to test endpoints:

```
POST http://localhost:5000/api/auth/register
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

## Database Seeding (Optional)

To add sample data, connect to MongoDB and insert:

```javascript
db.shoes.insertMany([
  {
    name: "Milano Elite",
    description: "Handcrafted Italian leather with gold accents",
    price: 12000,
    stock: 12,
    image: "url",
    designer: "Italian Designer",
    material: "Premium Leather"
  },
  // ... more shoes
])
```

Enjoy your LUXE STEPS application! 🎉
