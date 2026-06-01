# Movie_Booking_System_Microservices# 🎬 Movie Booking System — Microservices Architecture

A production-grade movie booking platform built with **ASP.NET Core 10**, **C#**, and **5 independent microservices**. Supports user authentication, movie/show management, real-time seat locking, and Stripe payment processing — all routed through a single API Gateway.

---

## 📌 Table of Contents

- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [Microservices](#microservices)
  - [Auth Service](#1-auth-service)
  - [Movie Service](#2-movie-service)
  - [Booking Service](#3-booking-service)
  - [Payment Service](#4-payment-service)
  - [API Gateway](#5-api-gateway)
- [API Reference](#api-reference)
- [Security](#security)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)

---

## Architecture Overview

```
Client (Postman / Frontend)
            │
            ▼
    ┌───────────────┐
    │  API Gateway  │  ← Single entry point (port 5000)
    │   (Ocelot)    │    JWT validation, rate limiting, routing
    └───────┬───────┘
            │
  ┌─────────┼──────────────────────┐
  │         │                      │
  ▼         ▼                      ▼
Auth     Movie Service        Booking Service
Service  (port 5134)          (port 5241)
(5132)   Movies, Shows,       Seat locking,
Register Seats                10-min timer,
Login                         auto-expiry
JWT                               │
                                  ▼
                           Payment Service
                           (port 5xxx)
                           Stripe integration
                           Webhook handling
```

### Communication Flow
```
User selects seat
      ↓
Booking Service locks seat (10 min timer starts)
      ↓
Seat shows RESERVED to all other users
      ↓
User pays via Stripe
      ↓
Payment confirmed → Booking = CONFIRMED, Seat = BOOKED
      OR
10 min expires  → Booking = EXPIRED,    Seat = AVAILABLE
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | C# 13 |
| Framework | ASP.NET Core 10 |
| ORM | Entity Framework Core 10 |
| Database | PostgreSQL (separate DB per service) |
| Authentication | JWT Bearer Tokens |
| Password Hashing | BCrypt |
| API Gateway | Ocelot |
| Payment | Stripe.NET |
| Messaging | RabbitMQ |
| Caching | Redis |
| Environment | DotNetEnv |
| Documentation | OpenAPI / Swagger |

---

## Microservices

Each service is a **completely independent project** with its own:
- Git repository
- PostgreSQL database
- Environment variables
- Port number
- Dockerfile

---

## 1. Auth Service

**Port:** `5132` | **Database:** `movie_auth_db`

Handles user registration, login, and JWT token generation. All other services validate tokens using the same shared JWT key.

### Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/api/auth/register` | ❌ Public | Register new user |
| `POST` | `/api/auth/login` | ❌ Public | Login and get JWT token |

### Register
```http
POST /api/auth/register
Content-Type: application/json

{
  "fullName": "John Doe",
  "email": "john@example.com",
  "password": "Test@123"
}
```

**Response (201):**
```json
{
  "message": "Registration successful! Please login to continue.",
  "email": "john@example.com"
}
```

**Error Responses:**
| Status | Scenario |
|--------|---------|
| `400` | Missing or invalid fields |
| `409` | Email already registered |
| `429` | Too many requests (max 3/min) |

---

### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "Test@123"
}
```

**Response (200):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "fullName": "John Doe",
  "email": "john@example.com",
  "role": "User",
  "expiresAt": "2026-05-26T22:00:00Z"
}
```

**Error Responses:**
| Status | Scenario |
|--------|---------|
| `400` | Missing fields |
| `401` | Invalid email or password |
| `429` | Too many requests (max 5/min) |

---

### Key Features
- BCrypt password hashing
- JWT tokens with 1hr expiry
- Role-based claims (`User` / `Admin`)
- Rate limiting per endpoint
- Global exception handler with proper status codes

---

## 2. Movie Service

**Port:** `5134` | **Database:** `movie_db`

Manages movies, shows, and seat availability. Public routes are open to all users. Admin routes require a valid JWT with `Admin` role.

### Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/api/movies` | ❌ Public | Get all movies |
| `GET` | `/api/movies/{id}` | ❌ Public | Get single movie |
| `POST` | `/api/movies` | 🔒 Admin | Add new movie |
| `PUT` | `/api/movies/{id}` | 🔒 Admin | Update movie |
| `DELETE` | `/api/movies/{id}` | 🔒 Admin | Delete movie |
| `GET` | `/api/shows/movie/{movieId}` | ❌ Public | Get all shows for a movie |
| `GET` | `/api/shows/{id}` | ❌ Public | Get single show |
| `POST` | `/api/shows` | 🔒 Admin | Create show + auto-generate seats |
| `DELETE` | `/api/shows/{id}` | 🔒 Admin | Delete show |
| `GET` | `/api/seats/{showId}` | ❌ Public | Get available seats for a show |

### Create Movie (Admin)
```http
POST /api/movies
Authorization: Bearer {token}
Content-Type: application/json

{
  "title": "Avengers Endgame",
  "description": "The Avengers assemble once more",
  "genre": "Action",
  "language": "English",
  "durationMinutes": 181,
  "releaseDate": "2019-04-26T00:00:00Z",
  "posterUrl": "https://example.com/poster.jpg"
}
```

**Response (201):**
```json
{
  "id": 1,
  "title": "Avengers Endgame",
  "description": "The Avengers assemble once more",
  "genre": "Action",
  "language": "English",
  "durationMinutes": 181,
  "releaseDate": "2019-04-26T00:00:00Z",
  "posterUrl": "https://example.com/poster.jpg",
  "createdAt": "2026-05-26T00:00:00Z"
}
```

---

### Create Show (Admin) — Auto-generates seats
```http
POST /api/shows
Authorization: Bearer {token}
Content-Type: application/json

{
  "movieId": 1,
  "hall": "Hall A",
  "showTime": "2026-05-26T18:00:00Z",
  "price": 15.00,
  "totalRows": 5,
  "seatsPerRow": 10
}
```

**Response (201):**
```json
{
  "id": 1,
  "movieId": 1,
  "movieTitle": "Avengers Endgame",
  "hall": "Hall A",
  "showTime": "2026-05-26T18:00:00Z",
  "price": 15.00,
  "totalSeats": 50,
  "availableSeats": 50
}
```

> Seats are auto-generated as A1, A2...A10, B1...B10, etc.

---

### Get Available Seats
```http
GET /api/seats/1
```

**Response (200):**
```json
[
  { "id": 1, "seatNumber": "A1", "row": "A", "status": "Available" },
  { "id": 2, "seatNumber": "A2", "row": "A", "status": "Available" },
  { "id": 3, "seatNumber": "A3", "row": "A", "status": "Available" }
]
```

> Only `Available` seats are returned. `Reserved` and `Booked` seats are hidden.

---

## 3. Booking Service

**Port:** `5241` | **Database:** `movie_booking_db`

The core of the system. Handles seat locking with a **10-minute timer** using `ConcurrentDictionary` and background `Task` with `CancellationToken`. Seats are automatically released if payment is not completed in time.

### Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/api/bookings` | 🔒 User | Book a seat (locks for 10 min) |
| `GET` | `/api/bookings/my` | 🔒 User | Get my bookings |
| `GET` | `/api/bookings/{id}` | 🔒 User | Get single booking |
| `DELETE` | `/api/bookings/{id}` | 🔒 User | Cancel booking |
| `PUT` | `/api/bookings/{id}/status` | 🔒 Internal | Update status (called by Payment Service) |

### Create Booking — Seat Lock Flow
```http
POST /api/bookings
Authorization: Bearer {token}
Content-Type: application/json

{
  "showId": 1,
  "seatId": 5
}
```

**Response (201):**
```json
{
  "id": 1,
  "userId": 2,
  "showId": 1,
  "seatId": 5,
  "seatNumber": "A5",
  "price": 15.00,
  "status": "Pending",
  "createdAt": "2026-05-26T02:00:00Z",
  "expiresAt": "2026-05-26T02:10:00Z",
  "minutesRemaining": 10
}
```

**Error Responses:**
| Status | Scenario |
|--------|---------|
| `409` | Seat reserved by another user |
| `409` | Seat already confirmed/booked |
| `404` | Show or seat not found |
| `429` | Too many requests (max 10/min) |

---

### Booking Status Flow
```
PENDING → seat locked for 10 mins
       ↓
  Payment done    No payment (10 min)
       ↓                ↓
  CONFIRMED          EXPIRED
  Seat = BOOKED    Seat = AVAILABLE again
       
  User cancels?
       ↓
  CANCELLED
  Seat = AVAILABLE again
```

---

### Get My Bookings
```http
GET /api/bookings/my
Authorization: Bearer {token}
```

**Response (200):**
```json
[
  {
    "id": 1,
    "seatNumber": "A5",
    "price": 15.00,
    "status": "Confirmed",
    "minutesRemaining": 0
  },
  {
    "id": 2,
    "seatNumber": "B3",
    "price": 15.00,
    "status": "Pending",
    "minutesRemaining": 7
  }
]
```

---

### Key Features
- `ConcurrentDictionary` for thread-safe seat locking
- `Singleton` SeatLockService holds all active locks in memory
- Background `Task.Delay` + `CancellationToken` for auto-expiry
- `IServiceScopeFactory` to safely update DB from background thread
- Calls Movie Service internally to verify seat availability

---

## 4. Payment Service

**Port:** `5xxx` | **Database:** `movie_payment_db`

Handles Stripe payment processing. Creates a PaymentIntent, returns a `clientSecret` to the frontend, and confirms payment via webhook or manual confirmation.

### Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/api/payments` | 🔒 User | Create Stripe payment intent |
| `POST` | `/api/payments/confirm` | 🔒 User | Confirm payment |
| `GET` | `/api/payments/my` | 🔒 User | Get my payments |
| `POST` | `/api/payments/webhook` | ❌ Public | Stripe webhook handler |

### Create Payment Intent
```http
POST /api/payments
Authorization: Bearer {token}
Content-Type: application/json

{
  "bookingId": 1,
  "amount": 15.00,
  "currency": "cad"
}
```

**Response (201):**
```json
{
  "id": 1,
  "bookingId": 1,
  "amount": 15.00,
  "currency": "cad",
  "status": "Pending",
  "clientSecret": "pi_xxx_secret_xxx",
  "publishableKey": "pk_test_xxx",
  "createdAt": "2026-05-26T02:00:00Z"
}
```

> Use `clientSecret` + `publishableKey` in your frontend with Stripe.js to render the payment form.

---

### Confirm Payment
```http
POST /api/payments/confirm
Authorization: Bearer {token}
Content-Type: application/json

{
  "paymentIntentId": "pi_xxx"
}
```

**Response (200):**
```json
{
  "id": 1,
  "bookingId": 1,
  "status": "Completed",
  "amount": 15.00
}
```

---

### Stripe Test Cards
| Card Number | Scenario |
|-------------|---------|
| `4242 4242 4242 4242` | Payment success ✅ |
| `4000 0000 0000 0002` | Payment declined ❌ |
| `4000 0025 0000 3155` | 3D Secure required |

> Use any future expiry date, any 3-digit CVC, any postal code.

---

### Webhook Flow
```
Stripe → POST /api/payments/webhook
              ↓
    Verify Stripe signature
              ↓
  payment_intent.succeeded → mark Completed
                           → notify Booking Service
  payment_intent.failed    → mark Failed
                           → release seat lock
```

---

## 5. API Gateway

**Port:** `5000` | No database

Single entry point for all services. Built with **Ocelot**. Routes all requests to the correct downstream service. In production this is where you would add centralized JWT validation so individual services don't need to handle auth.

### Route Mapping

| Gateway URL | Routes To | Service |
|-------------|-----------|---------|
| `/api/auth/*` | `localhost:5132/api/auth/*` | Auth Service |
| `/api/movies/*` | `localhost:5134/api/movies/*` | Movie Service |
| `/api/shows/*` | `localhost:5134/api/shows/*` | Movie Service |
| `/api/seats/*` | `localhost:5134/api/seats/*` | Movie Service |
| `/api/bookings/*` | `localhost:5241/api/bookings/*` | Booking Service |
| `/api/payments/*` | `localhost:5xxx/api/payments/*` | Payment Service |

### All APIs via Gateway (port 5000)
```
POST   http://localhost:5000/api/auth/register
POST   http://localhost:5000/api/auth/login

GET    http://localhost:5000/api/movies
POST   http://localhost:5000/api/movies
GET    http://localhost:5000/api/movies/{id}
PUT    http://localhost:5000/api/movies/{id}
DELETE http://localhost:5000/api/movies/{id}

GET    http://localhost:5000/api/shows/movie/{movieId}
GET    http://localhost:5000/api/shows/{id}
POST   http://localhost:5000/api/shows
DELETE http://localhost:5000/api/shows/{id}

GET    http://localhost:5000/api/seats/{showId}

POST   http://localhost:5000/api/bookings
GET    http://localhost:5000/api/bookings/my
GET    http://localhost:5000/api/bookings/{id}
DELETE http://localhost:5000/api/bookings/{id}

POST   http://localhost:5000/api/payments
POST   http://localhost:5000/api/payments/confirm
GET    http://localhost:5000/api/payments/my
POST   http://localhost:5000/api/payments/webhook
```

---

## Security

### JWT Authentication
- Auth Service **creates** tokens with a private JWT key
- All other services **verify** tokens using the same key
- Tokens expire after **1 hour**
- Roles embedded in token claims (`User` / `Admin`)

### Rate Limiting (per service)
| Endpoint | Limit |
|----------|-------|
| Register | 3 requests/min |
| Login | 5 requests/min |
| Bookings | 10 requests/min |
| Payments | 10 requests/min |
| Global | 100 requests/min |

### Other Security Practices
- BCrypt password hashing (never stored plain text)
- Role-based authorization (`[Authorize(Roles = "Admin")]`)
- Global exception handler (no internal errors exposed to client)
- CORS policy configured
- Stripe webhook signature verification
- Environment variables for all secrets (never hardcoded)

---

## Getting Started

### Prerequisites
- .NET 10 SDK
- PostgreSQL
- Stripe account (free test mode)

### 1. Clone all services
```bash
git clone https://github.com/yourusername/movie-auth-service
git clone https://github.com/yourusername/movie-service
git clone https://github.com/yourusername/booking-service
git clone https://github.com/yourusername/payment-service
git clone https://github.com/yourusername/api-gateway
```

### 2. Create databases
```bash
psql postgres -c "CREATE DATABASE movie_auth_db;"
psql postgres -c "CREATE DATABASE movie_db;"
psql postgres -c "CREATE DATABASE movie_booking_db;"
psql postgres -c "CREATE DATABASE movie_payment_db;"
```

### 3. Setup .env in each service
Copy `.env.example` to `.env` and fill in your values:
```bash
cp .env.example .env
```

> ⚠️ JWT_KEY, JWT_ISSUER, and JWT_AUDIENCE must be **identical** across all services.

### 4. Run migrations in each service
```bash
dotnet ef database update
```

### 5. Start all services
```bash
# Terminal 1
cd movie-auth-service && dotnet run

# Terminal 2
cd movie-service && dotnet run

# Terminal 3
cd booking-service && dotnet run

# Terminal 4
cd payment-service && dotnet run

# Terminal 5
cd api-gateway && dotnet run
```

### 6. Test via Gateway
All APIs available at: **http://localhost:5000**

---

## Environment Variables

Each service uses a `.env` file. Never commit real values — use `.env.example` as a template.

### Auth Service
```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=movie_auth_db
DB_USER=postgres
DB_PASSWORD=
JWT_KEY=
JWT_ISSUER=MovieAuthService
JWT_AUDIENCE=MovieBookingApp
JWT_EXPIRY_HOURS=1
```

### Movie Service
```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=movie_db
DB_USER=postgres
DB_PASSWORD=
JWT_KEY=                    # same as Auth Service
JWT_ISSUER=MovieAuthService
JWT_AUDIENCE=MovieBookingApp
```

### Booking Service
```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=movie_booking_db
DB_USER=postgres
DB_PASSWORD=
JWT_KEY=                    # same as Auth Service
JWT_ISSUER=MovieAuthService
JWT_AUDIENCE=MovieBookingApp
MOVIE_SERVICE_URL=http://localhost:5134
```

### Payment Service
```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=movie_payment_db
DB_USER=postgres
DB_PASSWORD=
JWT_KEY=                    # same as Auth Service
JWT_ISSUER=MovieAuthService
JWT_AUDIENCE=MovieBookingApp
STRIPE_SECRET_KEY=sk_test_
STRIPE_PUBLISHABLE_KEY=pk_test_
STRIPE_WEBHOOK_SECRET=whsec_
BOOKING_SERVICE_URL=http://localhost:5241
```

### API Gateway
```env
AUTH_SERVICE_URL=http://localhost:5132
MOVIE_SERVICE_URL=http://localhost:5134
BOOKING_SERVICE_URL=http://localhost:5241
PAYMENT_SERVICE_URL=http://localhost:5xxx
```

---

## Repositories

| Service | Repository |
|---------|-----------|
| Auth Service | [github.com/yourusername/movie-auth-service](https://github.com/khanjan-dave/Movie-Auth-Service) |
| Movie Service | [github.com/yourusername/movie-service](https://github.com/khanjan-dave/Movie-Service) |
| Booking Service | [github.com/yourusername/booking-service](https://github.com/khanjan-dave/Movie-Booking-Service) |
| Payment Service | [github.com/yourusername/payment-service](https://github.com/khanjan-dave/Movie_Payment_Service) |
| API Gateway | [github.com/yourusername/api-gateway](https://github.com/khanjan-dave/Movie-Api-Gateway) |

---

*Built with ASP.NET Core 10 · C# · PostgreSQL · Stripe · Ocelot · RabbitMQ · Redis*
