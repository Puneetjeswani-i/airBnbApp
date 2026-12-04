# AirBnb App: Hotel Booking Backend

A REST API for an Airbnb-style hotel booking platform, built with **Spring Boot 3** and **Java 21**.
Guests search hotels, book rooms and pay with **Stripe**. Hotel managers list hotels, manage inventory and pricing, and see revenue reports.

![Java](https://img.shields.io/badge/Java-21-orange) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-brightgreen) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue) ![Stripe](https://img.shields.io/badge/Payments-Stripe-635bff)

---

## Features

**Guests**
- Sign up and log in with JWT. A short-lived access token is paired with a refresh token stored in an HttpOnly cookie.
- Search hotels by city and dates, with the price for those dates.
- View hotel details and room prices.
- Book rooms, add co-travellers and pay through Stripe Checkout.
- See booking status and booking history. Manage profile and saved guests.

**Hotel managers** (`HOTEL_MANAGER` role)
- Create, update, delete and activate hotels and room types.
- Activating a hotel creates one year of inventory for every room.
- View and update inventory by date range: surge factor, open or closed.
- See all bookings and revenue reports for a hotel.

**Under the hood**
- **No double bookings:** inventory has one row per room per day, and available rooms = total − booked − reserved. Bookings take a `PESSIMISTIC_WRITE` lock on the rows they need.
- **Booking state machine:** `RESERVED → GUESTS_ADDED → PAYMENTS_PENDING → CONFIRMED`, plus `CANCELLED` and `EXPIRED`.
- **Stripe webhook:** a booking is confirmed only after the webhook signature has been verified. Cancelling triggers a Stripe refund.
- **Dynamic pricing (Decorator pattern):** base price × surge × occupancy (1.2 when >80% booked) × urgency (1.15 within 7 days) × holiday (1.25).
- **Hourly `@Scheduled` job:** writes the final price into `inventory` and the cheapest price per hotel per day into `hotel_min_price`, which search uses.
- **Consistent responses:** every response uses an `ApiResponse` envelope (`timeStamp`, `data`, `error`), produced by a global exception handler.

## Tech stack

| Layer | Technology |
|---|---|
| Language / framework | Java 21, Spring Boot 3.4 (Web, Data JPA, Security, Validation) |
| Database | PostgreSQL with Hibernate |
| Auth | Spring Security, JWT (JJWT), BCrypt |
| Payments | Stripe Java SDK (Checkout Sessions + webhooks) |
| Utilities | ModelMapper, Lombok, springdoc-openapi (Swagger UI) |
| Build | Maven (wrapper included) |

## Architecture

```
Client ──► JWTAuthFilter (Spring Security) ──► Controllers ──► Services ──► JPA Repositories ──► PostgreSQL
                                                     │
                                Stripe Checkout ◄────┘──► Webhook (/webhook/payment)
                     PricingUpdateService (@Scheduled, hourly) ──► inventory.price, hotel_min_price
```

```
src/main/java/com/codingshuttle/projects/airBnbApp
├── advice/       # ApiResponse envelope + global exception handler
├── config/       # ModelMapper, Stripe, CORS
├── controller/   # REST endpoints
├── dto/          # request/response objects
├── entity/       # User, Hotel, Room, Inventory, Booking, Guest, HotelMinPrice
├── exception/    # custom exceptions
├── repository/   # Spring Data JPA (incl. locking queries)
├── security/     # JWTService, JWTAuthFilter, WebSecurityConfig, AuthService
├── service/      # business logic, CheckoutService, PricingUpdateService
├── strategy/     # pricing decorators
└── util/         # helpers (e.g. current user)
```

## Getting started

### Prerequisites
- JDK 21+
- PostgreSQL. For example, with Docker:
  ```bash
  docker run -d --name airbnb-pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=airBnb -p 5432:5432 postgres:16
  ```
- A Stripe account (test mode keys) and, for local webhooks, the [Stripe CLI](https://stripe.com/docs/stripe-cli)

### Configuration
Create a `.env` file in the project root (it is loaded automatically and must **not** be committed):

```properties
DB_URL=jdbc:postgresql://localhost:5432/airBnb
DB_USERNAME=postgres
DB_PASSWORD=postgres
JWT_SECRET_KEY=<random string, at least 32 characters>
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
FRONTEND_URL=http://localhost:8080
```

### Run
```bash
./mvnw spring-boot:run
```
The API runs at `http://localhost:8080/api/v1`, and Swagger UI is at `http://localhost:8080/api/v1/swagger-ui/index.html`.

To receive Stripe webhooks locally:
```bash
stripe listen --forward-to localhost:8080/api/v1/webhook/payment
```

> Every new user gets the `GUEST` role. To make a hotel manager, update the role in the database:
> `UPDATE user_roles SET roles='HOTEL_MANAGER' WHERE user_id=<id>;`

## API overview

All paths are relative to `/api/v1`. 🔒 = needs `Authorization: Bearer <accessToken>`.

| Area | Method & path | Description |
|---|---|---|
| Auth | `POST /auth/signup` | Register (role GUEST) |
| | `POST /auth/login` | Returns access token and sets the refresh-token cookie |
| | `POST /auth/refresh` | New access token from the cookie |
| Browse | `GET /hotels/search` | Search by city, dates, rooms (paged) |
| | `GET /hotels/{hotelId}/info` | Hotel details and room prices |
| Booking 🔒 | `POST /bookings/init` | Reserve rooms |
| | `POST /bookings/{id}/addGuests` | Attach guests |
| | `POST /bookings/{id}/payments` | Create a Stripe Checkout session (returns URL) |
| | `POST /bookings/{id}/cancel` | Cancel and refund |
| | `GET /bookings/{id}/status` | Booking status |
| User 🔒 | `GET/PATCH /users/profile` | View / update profile |
| | `GET /users/myBookings` | Booking history |
| | `GET/POST/PUT/DELETE /users/guests…` | Saved guests |
| Admin 🔒 (manager) | `POST/GET /admin/hotels`, `GET/PUT/DELETE /admin/hotels/{id}` | Hotel CRUD |
| | `PATCH /admin/hotels/{id}/activate` | Activate and create inventory |
| | `GET /admin/hotels/{id}/bookings`, `/reports` | Bookings and revenue report |
| | `…/admin/hotels/{hotelId}/rooms[/{roomId}]` | Room CRUD |
| | `GET/PATCH /admin/inventory/rooms/{roomId}` | View / update inventory (surge, closed) |
| Webhook | `POST /webhook/payment` | Stripe events (signature verified) |

## Booking flow

```
search ─► POST /bookings/init        (RESERVED: inventory.reserved_count += n, rows locked)
       ─► POST /bookings/{id}/addGuests  (GUESTS_ADDED)
       ─► POST /bookings/{id}/payments   (PAYMENTS_PENDING: redirect to Stripe Checkout)
       ─► Stripe ─► POST /webhook/payment (checkout.session.completed)
                                          (CONFIRMED: reserved → booked)
```

## Roadmap
- Release reserved inventory when a booking expires
- Account for `roomsCount` in search, and move search and info filters to query parameters
- Return 403 / 400 (instead of 500) for ownership errors and invalid webhook signatures
- Batch inserts and remove N+1 queries in the pricing scheduler
- Refresh-token rotation and revocation
- Integration tests (Testcontainers) and Flyway migrations
