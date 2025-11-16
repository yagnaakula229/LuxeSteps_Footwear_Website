# LUXE STEPS - React + Node.js Full Stack Application

A luxury designer footwear e-commerce platform with advanced features including authentication, shopping cart, orders management, and reservations system.

## Project Structure

```
luxe-steps/
├── luxe-steps-frontend/      # React.js frontend
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/       # Reusable components
│   │   ├── pages/           # Page components (Cart, Checkout, Orders)
│   │   ├── services/        # API integration
│   │   ├── store/           # Zustand state management
│   │   ├── styles/          # Global styles
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
│
└── luxe-steps-backend/       # Node.js/Express backend
    ├── src/
    │   ├── routes/          # API routes
    │   │   ├── auth.js      # Authentication
    │   │   ├── shoes.js     # Products
    │   │   ├── orders.js    # Orders management
    │   │   ├── reservations.js  # Reservations
    │   │   └── users.js     # User profiles
    │   ├── models/          # MongoDB models
    │   ├── middleware/      # Auth & validation
    │   └── index.js
    ├── .env.example
    └── package.json
```

## Features

### Frontend (React)
- ✅ Responsive design with Tailwind CSS
- ✅ Component-based architecture
- ✅ State management with Zustand
- ✅ Client-side routing (React Router)
- ✅ Shopping cart functionality
- ✅ Reservation system
- ✅ Login/Register
- ✅ Order history
- ✅ Checkout process

### Backend (Node.js/Express)
- ✅ RESTful API
- ✅ JWT authentication
- ✅ MongoDB integration
- ✅ User management
- ✅ Product management (CRUD)
- ✅ Order management
- ✅ Reservation system
- ✅ Role-based access (admin/customer)
- ✅ Input validation
- ✅ Error handling

## Setup Instructions

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd luxe-steps-frontend
npm install
```

2. Create `.env` file:
```
REACT_APP_API_URL=http://localhost:5000/api
```

3. Start development server:
```bash
npm run dev
```

Frontend will run on `http://localhost:3000`

### Backend Setup

1. Navigate to backend directory:
```bash
cd luxe-steps-backend
npm install
```

2. Create `.env` file from `.env.example`:
```bash
cp .env.example .env
```

3. Configure MongoDB:
   - Update `MONGODB_URI` in `.env`
   - Ensure MongoDB is running

4. Configure JWT:
   - Set a secure `JWT_SECRET` in `.env`

5. Start backend server:
```bash
npm run dev
```

Backend will run on `http://localhost:5000`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user

### Products
- `GET /api/shoes` - Get all shoes (paginated)
- `GET /api/shoes/:id` - Get shoe by ID
- `POST /api/shoes` - Create shoe (admin only)
- `PUT /api/shoes/:id` - Update shoe (admin only)
- `DELETE /api/shoes/:id` - Delete shoe (admin only)

### Orders
- `POST /api/orders` - Create order
- `GET /api/orders/my` - Get user's orders
- `GET /api/orders/:id` - Get order details
- `PUT /api/orders/:id` - Update order status (admin only)

### Reservations
- `POST /api/reservations` - Create reservation
- `GET /api/reservations/my` - Get user's reservations
- `DELETE /api/reservations/:id` - Cancel reservation

### Users
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile
- `GET /api/users` - Get all users (admin only)

## Database Models

### User
- name, email, password (hashed)
- address, city, state, zipCode, country
- phone, avatar
- role (customer/admin)
- orders, reservations arrays

### Shoe
- name, description, price
- image, stock, designer
- material, size, color
- rating, reviews

### Order
- user reference
- items (shoe, quantity, price)
- subtotal, tax, shippingCost, total
- status (pending, processing, shipped, delivered, cancelled)
- paymentMethod, paymentStatus
- shippingAddress, trackingNumber

### Reservation
- user reference
- shoe reference
- status (pending, confirmed, completed, cancelled)
- expiryDate

## Environment Variables

### Frontend (.env)
```
REACT_APP_API_URL=http://localhost:5000/api
```

### Backend (.env)
```
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/luxe-steps
JWT_SECRET=your_secret_key
JWT_EXPIRE=7d
STRIPE_SECRET_KEY=your_key
STRIPE_PUBLISHABLE_KEY=your_key
```

## Technologies Used

### Frontend
- React 18
- React Router 6
- Tailwind CSS
- Zustand (State Management)
- Axios (HTTP Client)

### Backend
- Node.js
- Express.js
- MongoDB & Mongoose
- JWT Authentication
- Bcrypt (Password hashing)
- Express Validator

## Future Enhancements

- [ ] Stripe payment integration
- [ ] Email notifications
- [ ] Admin dashboard
- [ ] Product reviews & ratings
- [ ] Search & filters
- [ ] Wishlist feature
- [ ] Referral program
- [ ] Analytics dashboard
- [ ] Real-time notifications
- [ ] Video product demos

## Development

### Running both servers simultaneously

Terminal 1 (Frontend):
```bash
cd luxe-steps-frontend
npm run dev
```

Terminal 2 (Backend):
```bash
cd luxe-steps-backend
npm run dev
```

## Troubleshooting

1. **MongoDB Connection Error**: Ensure MongoDB is running locally or update connection string
2. **CORS Error**: Check that frontend and backend URLs match in configuration
3. **JWT Token Issues**: Verify JWT_SECRET matches on backend
4. **Port Already in Use**: Change PORT in .env or kill the process using that port

## License

MIT License - Feel free to use this project for personal or commercial use.

## Support

For issues, questions, or suggestions, please create an issue in the repository.
