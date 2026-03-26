# Routing

All HTTP routes are defined in `src/main/kotlin/Routing.kt` inside the `configureRouting()` function. Routes are registered using Ktor's routing DSL.

---

## Route Overview

| Method | Path | Auth Required | Description |
|---|---|---|---|
| GET | `/` | No | Home page (booking form or admin dashboard) |
| GET | `/login` | No | Login page |
| POST | `/login` | No | Process login |
| GET | `/register` | No | Registration page |
| POST | `/register` | No | Process registration |
| GET | `/forgot-password` | No | Forgot password page |
| POST | `/forgot-password` | No | Send one-time code |
| POST | `/reset-password` | No | Reset password with OTC |
| GET | `/logout` | Yes | Clear session and redirect |
| GET | `/profile` | Yes | User profile with bookings |
| POST | `/search-flights` | No | Search for flights |
| GET | `/search-airports` | No | Airport autocomplete (JSON) |
| POST | `/book-flights` | No | Confirm booking page (seat selection) |
| POST | `/confirm-booking` | Yes | Submit final booking |
| GET | `/edit-booking` | Yes | Edit booking page |
| POST | `/update-booking` | Yes | Save booking changes |
| POST | `/cancel-booking` | Yes | Cancel a booking |
| GET | `/admin/chart/bookings-over-time` | Admin | PNG chart: bookings over time |
| GET | `/admin/chart/booking-status` | Admin | PNG chart: booking status breakdown |
| GET | `/admin/chart/busiest-routes` | Admin | PNG chart: busiest routes |
| GET | `/static/*` | No | Static assets (CSS, JS) |

---

## Route Details

### Home — `GET /`

Checks the user session:
- If `isAdmin` is true → renders `adminHome.peb` with dashboard data (recent bookings, cancellations, upcoming flights, total users)
- Otherwise → renders `booking.peb` with session data
- Clears any flash message after display

### Authentication

**`GET /login`** — Captures the `Referer` header to redirect back after login.

**`POST /login`** — Validates email/password via `UserDAO.loginUser()`. On success, creates a `UserSession` with `username`, `loggedIn`, and `isAdmin` fields. Redirects to the referrer page (or `/profile`). Sanitises redirect URL to avoid redirecting to auth pages.

**`GET/POST /register`** — Collects first name, middle name, last name, email, password. Calls `UserDAO.register()` which validates the password and checks for duplicate emails.

**`GET/POST /forgot-password`** — Sends a one-time code via email using `OTC.generateAndSave()` and `EmailService`.

**`POST /reset-password`** — Verifies OTC and updates password via `UserDAO.confirmResetPassword()`.

**`GET /logout`** — Clears the `UserSession` cookie and redirects to `/`.

### Flight Search

**`POST /search-flights`** — Accepts departure, destination, date, trip type, and passenger counts. Searches for direct flights via `FlightDAO.searchFlights()`. If none found, searches for connecting flights via `FlightDAO.searchConnectingFlights()`. For round trips, also searches return flights. Renders `flights.peb`.

**`GET /search-airports`** — JSON endpoint for autocomplete. Returns matching airports/cities from `AirportDAO.searchAirport()`. Requires minimum 2 characters.

### Booking

**`POST /book-flights`** — Takes selected flight ID(s) and passenger counts. Loads flight details, generates the seat map using `AircraftConfigs` and `SeatDAO`, and renders `confirmBooking.peb`.

**`POST /confirm-booking`** — Requires login. Collects passenger details (name, ID, seat) and flight IDs. Calculates total price, creates the booking via `UserDAO.createBooking()`, and redirects to profile.

**`GET /edit-booking`** — Requires login. Loads booking by ID (scoped to user) via `UserDAO.getBookingById()`. Renders `editBooking.peb`.

**`POST /update-booking`** — Requires login. Collects updated passenger data and calls `UserDAO.updateBookingPassengers()`.

**`POST /cancel-booking`** — Requires login. Sets booking status to "cancelled" via `UserDAO.cancelBooking()`.

### Admin Charts

All admin chart routes check `session.isAdmin` and redirect non-admins to `/`. They call `AdminDAO` for data and `ChartService` to generate PNG images, served via `call.respondBytes()` with `ContentType.Image.PNG`.

---

## Session Management

Sessions are configured in `UserSession.kt`:
- Cookie-based sessions (`user_session`)
- 1-hour max age
- Session data: `username`, `loggedIn`, `message`, `isAdmin`

The helper function `nonNullSessionData()` wraps `getSessionData()` to guarantee non-nullable values for template rendering.

---

## Static Assets

Static files are served from `src/main/resources/static/` at the `/static/` path. This includes `style.css` and any JavaScript files.
