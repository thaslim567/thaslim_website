# 🍽️ La Maison — Restaurant Management System

A full-stack restaurant management web application with a customer-facing website and a protected admin dashboard.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React.js (Vite), TailwindCSS, React Router, Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB + Mongoose |
| Auth | JWT + bcryptjs |
| Image Upload | Multer |

---

## Project Structure

```
restaurant-management-system/
├── client/                         # React frontend (Vite)
│   ├── src/
│   │   ├── components/
│   │   │   ├── common/             # Shared components (Spinner, ProtectedRoute)
│   │   │   └── customer/           # Customer-facing components (Navbar, Footer, MenuCard)
│   │   ├── pages/
│   │   │   ├── customer/           # Home, Menu, About, Reservation, Contact
│   │   │   └── admin/              # Login, Dashboard, Menu, Reservations, Messages
│   │   ├── layouts/                # CustomerLayout, AdminLayout
│   │   ├── services/               # Axios API service layer
│   │   └── utils/                  # Auth helpers, formatters
│   ├── tailwind.config.js
│   └── vite.config.js
│
├── server/                         # Express backend
│   ├── config/                     # DB connection
│   ├── controllers/                # Route handlers
│   ├── middleware/                 # Auth, upload, error handler
│   ├── models/                     # Mongoose schemas
│   ├── routes/                     # Express routers
│   ├── uploads/                    # Stored food images
│   └── server.js
│
├── .env.example
└── README.md
```

---

## ⚙️ Setup & Installation

### Prerequisites

- Node.js v18+
- MongoDB (local) or MongoDB Atlas account

---

### 1. Clone the repository

```bash
git clone <repo-url>
cd restaurant-management-system
```

---

### 2. Backend Setup

```bash
cd server
npm install
```

Create the `.env` file:

```bash
cp .env.example .env
```

Edit `.env` with your values:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/restaurant_db
JWT_SECRET=your_super_secret_key_here
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

Start the server:

```bash
npm run dev
```

The API will be running at `http://localhost:5000`

---

### 3. Frontend Setup

```bash
cd client
npm install
npm run dev
```

The app will be running at `http://localhost:5173`

---

### 4. Create Admin Account

After starting the server, run this **once** to create the initial admin:

```bash
curl -X POST http://localhost:5000/api/admin/setup \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@restaurant.com", "password": "admin123"}'
```

Or use any REST client (Postman, Insomnia, etc.)

Then log in at: `http://localhost:5173/admin/login`

---

## 📋 API Endpoints

### Authentication
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/admin/login` | Public | Admin login |
| GET | `/api/admin/profile` | Private | Get admin info |
| POST | `/api/admin/setup` | Public (one-time) | Create initial admin |

### Menu
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/menu` | Public | Get all items (supports `?category=` & `?search=`) |
| GET | `/api/menu/:id` | Public | Get single item |
| POST | `/api/menu` | Admin | Create item (multipart/form-data) |
| PUT | `/api/menu/:id` | Admin | Update item |
| DELETE | `/api/menu/:id` | Admin | Delete item |

### Reservations
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/reservations` | Public | Submit reservation |
| GET | `/api/reservations` | Admin | Get all (supports `?status=`) |
| PUT | `/api/reservations/:id` | Admin | Update status |
| DELETE | `/api/reservations/:id` | Admin | Delete reservation |

### Contact
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/contact` | Public | Submit message |
| GET | `/api/contact` | Admin | Get all messages |
| DELETE | `/api/contact/:id` | Admin | Delete message |

---

## 🎨 Features

### Customer Website
- **Home Page** — Hero banner, featured dishes, about section, testimonials, reservation CTA
- **Menu Page** — Category filters (Starter, Main Course, Dessert, Drinks), search bar, card grid
- **Reservation Page** — Full booking form stored in MongoDB
- **About Page** — Story, chef intro, gallery, values
- **Contact Page** — Contact form, map, opening hours

### Admin Dashboard (Protected)
- **Login** — JWT authentication with bcrypt password hashing
- **Menu Management** — Add/edit/delete dishes with image upload
- **Reservation Management** — View, approve, reject, delete bookings
- **Message Management** — View and delete contact messages

---

## 🚀 Deployment

### Frontend → Vercel / Netlify

1. Build the client:
   ```bash
   cd client && npm run build
   ```
2. Deploy the `dist/` folder to Vercel or Netlify
3. Set environment variable: `VITE_API_URL=https://your-backend-url.com`
4. Update `vite.config.js` proxy OR use full API URL in `services/api.js`

### Backend → Render / Railway

1. Push the `server/` folder to a Git repo
2. Create a new Web Service on Render or Railway
3. Set environment variables:
   - `MONGO_URI` — MongoDB Atlas connection string
   - `JWT_SECRET` — Your secret key
   - `CLIENT_URL` — Your frontend URL
   - `NODE_ENV=production`

### Database → MongoDB Atlas

1. Create a free cluster at [mongodb.com/atlas](https://mongodb.com/atlas)
2. Whitelist your server's IP address
3. Get the connection string and use it as `MONGO_URI`

---

## 🔒 Security Notes

- JWT tokens are stored in `localStorage` and sent as `Bearer` tokens
- Passwords are hashed with bcrypt (salt rounds: 10)
- All admin routes require a valid JWT
- File uploads are restricted to images only (max 5MB)
- CORS is configured to only allow the specified client origin

---

## 📝 Environment Variables Reference

```env
PORT=5000                          # Server port
MONGO_URI=mongodb://...            # MongoDB connection string
JWT_SECRET=your-secret-key         # JWT signing secret (keep secret!)
CLIENT_URL=http://localhost:5173   # Frontend origin for CORS
NODE_ENV=development               # 'development' or 'production'
```

---

## License

MIT — Free to use and modify for personal or commercial projects.
