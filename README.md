# 🎉 EventHive – Event & Ticket Booking Platform

A scalable backend application for managing community events, ticket bookings, seat inventory, and role-based access control.

## 🌐 Live Links

- **Live URL:** `https://event-hive-three-sigma.vercel.app/`
- **API Base URL:** `https://event-hive-three-sigma.vercel.app`
- **Interview Video:** `https://drive.google.com/drive/folders/15XMQpFmjnm6W2Dpr1CcvIbGG9q6IJfoW?usp=drive_link`

## 🛠️ Technology Stack

- Node.js
- TypeScript
- Express.js 5
- PostgreSQL
- bcrypt
- JSON Web Token (JWT)

## ✨ Key Features

- User Registration & Login
- JWT Authentication
- Role-Based Authorization (Attendee & Organizer)
- Event Creation, Update & Delete
- Event Browsing & Search
- Ticket Booking & Cancellation
- Automatic Seat Management
- Booking History
- Secure Database Operations

## 👥 User Roles

**Attendee:**

- Browse and search events.
- Book tickets.
- View and cancel own bookings.

**Organizer:**

- All attendee permissions, except booking own events.
- Create, update, and delete own events.

## ⚙️ Installation & Setup

```bash
git clone https://github.com/DavRahim/EventHive-Assignment-2
cd EventHive-Assignment-2
npm install
```

Create a `.env` file:

```env
PORT=5000
DATABASE_URL=your_postgresql_url
JWT_SECRET=your_secret_key
JWT_EXPIRES_IN=7d
```

Run the application:

```bash
npm run dev
```

Build for production:

```bash
npm run build
npm start
```

## 📡 API Endpoints

**Base URL:** `/api/v1`

| Method | Endpoint               | Description             |
| ------ | ---------------------- | ----------------------- |
| POST   | `/auth/signup`         | User Registration       |
| POST   | `/auth/login`          | User Login              |
| POST   | `/events`              | Create Event            |
| GET    | `/events`              | Get All Events & Search |
| GET    | `/events/:id`          | Get Single Event        |
| PATCH  | `/events/:id`          | Update Event            |
| DELETE | `/events/:id`          | Delete Event            |
| POST   | `/bookings`            | Book Tickets            |
| GET    | `/bookings`            | Get User Bookings       |
| PATCH  | `/bookings/:id/cancel` | Cancel Booking          |

## 🗄️ Database Schema

Three main PostgreSQL tables:

1. **users** – User information and roles.
2. **events** – Event details and seat inventory.
3. **bookings** – Ticket reservations and booking status.

## 🔐 Security & Validation

- Password hashing with bcrypt.
- JWT-based authentication.
- Role-based access control.
- Parameterized SQL queries.
- Database constraints.
- Centralized error handling.

## 🏗️ Project Architecture

Feature-based modular and layered architecture:

`Routes → Controllers → Services → Database`

## 📊 HTTP Status Codes

- `200` – Success
- `201` – Created
- `400` – Bad Request
- `401` – Unauthorized
- `403` – Forbidden
- `404` – Not Found
- `409` – Conflict
- `500` – Internal Server Error

## 👨‍💻 Developer

**Project:** EventHive – Assignment 2

**Purpose:** Event & Ticket Booking Platform Backend Development.
