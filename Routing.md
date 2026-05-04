# Routing

All HTTP routes are defined in src/main/kotlin/Routing.kt inside the configureRouting() function. Routes are registered using Ktor's routing DSL.

---

## Route Overview

| Method | Path | Auth Required | Description |
|---|---|---|---|
| GET | / | No | Home page (booking form or admin dashboard) |
| GET | /login | No | Login page |
| POST | /login | No | Process login |
| GET | /register | No | Registration page |
| POST | /register | No | Process registration |
| GET | /forgot-password | No | Forgot password page |
| POST | /forgot-password | No | Send one-time code |
| POST | /reset-password | No | Reset password with OTC |
| GET | /logout | Yes | Clear session and redirect home |
| GET | /profile | Yes | User profile with bookings |
| POST | /search-flights | No | Search for flights |
| GET | /search-airports | No | Airport autocomplete (JSON) |
| POST | /book-flights | No | Seat selection and passenger details page |
| POST | /confirm-booking | Yes | Submit final booking and redirect to payment |
| GET | /payment | No | Payment page |
| POST | /payment | No | Process payment |
| GET | /payment-success | No | Payment success confirmation page |
| GET | /edit-booking | Yes | Edit booking page |
| POST | /update-booking | Yes | Save booking changes |
| POST | /cancel-booking | Yes | Cancel a booking |
| GET | /admin/chart/bookings-over-time | Admin | PNG chart: bookings over time |
| GET | /admin/chart/booking-status | Admin | PNG chart: booking status breakdown |
| GET | /admin/chart/busiest-routes | Admin | PNG chart: busiest routes |
| GET | /static/* | No | Static assets (CSS, JS) |

---

## Route Details

### Home — GET /

Checks the user session. If the user is an admin it renders adminHome.peb with dashboard data (recent bookings, cancellations, upcoming flights, total users). Otherwise it renders searchFlight.peb with session data. Any flash message stored in the session is cleared after display.

### Authentication

GET /login — Captures the Referer header so the user can be sent back to where they were after logging in.

POST /login — Validates email and password via UserDAO.loginUser(). On success, creates a UserSession with username, loggedIn, and isAdmin fields, then redirects to the referrer page or /profile. Redirects to /profile if the referrer was an auth page (forgot-password, reset-password, or register).

GET/POST /register — Collects first name, middle name, last name, email, and password. Calls UserDAO.register() which checks the password rules and looks for duplicate emails.

GET/POST /forgot-password — On POST, calls UserDAO.resetPassword() which generates a one-time code and sends it by email. If the email is not found, an error is shown on the forgot password page.

POST /reset-password — Verifies the one-time code and updates the password via UserDAO.confirmResetPassword(). On success redirects to /login, otherwise re-renders the reset page with an error.

GET /logout — Clears the UserSession cookie and redirects to /.

### Flight Search

POST /search-flights — Accepts departure airport, destination, departure date, return date, trip type, and passenger counts. Calls FlightDAO.getAvailableFlights() which returns a unified sorted list of direct and connecting flights as FlightDisplayDTO objects. For round trips, runs the same query again for the return leg. Renders flights.peb.

GET /search-airports — JSON endpoint used for the autocomplete on the booking form. Calls AirportDAO.searchAirport() and returns matching airports and cities. Returns an empty array if the query is shorter than 2 characters.

### Booking

POST /book-flights — Takes the selected flight and passenger counts. Parses the flight ID and cabin class from the selection string. Loads the flight details and generates the seat map using AircraftConfigs and SeatDAO. Renders confirmBooking.peb with the seat layout and passenger form data.

POST /confirm-booking — Requires login. Collects the outbound and optional return flight IDs and cabin classes, then redirects to /payment. The route also calculates the total price based on cabin class and number of passengers, collects passenger details from the form, and creates the booking via UserDAO.createBooking() before redirecting to /profile on success.

GET /payment — Renders the payment page (payment.peb).

POST /payment — Redirects to /payment-success.

GET /payment-success — Renders the payment success confirmation page (payment-success.peb).

### Profile and Booking Management

GET /profile — Requires login. Looks up the user ID from the session email, fetches their bookings via UserDAO.getBookings(), and renders profile.peb.

GET /edit-booking — Requires login. Loads the booking by ID scoped to the logged-in user via UserDAO.getBookingById(). Redirects to /profile if the booking is not found or does not belong to the user.

POST /update-booking — Requires login. Collects updated passenger names, ID numbers, types, and seats from the form, then calls UserDAO.updateBookingPassengers(). Redirects to /profile.

POST /cancel-booking — Requires login. Calls UserDAO.cancelBooking() with the booking ID and user ID. Redirects to /profile.

### Admin Charts

All three admin chart routes check session.isAdmin and redirect non-admins to /. They call the relevant AdminDAO method for data, pass it to ChartService to generate a PNG image, and serve it via respondBytes() with a PNG content type.

---

## Session Management

Sessions are configured in UserSession.kt. They use a cookie named user_session with a 1-hour max age. The session stores username, loggedIn, message, and isAdmin.

The helper function nonNullSessionData() wraps getSessionData() to return a map with guaranteed non-null values for use in templates.

---

## Static Assets

Static files are served from src/main/resources/static/ at the /static/ path, including style.css and JavaScript files.
