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
| POST | /payment | Yes | Process payment and create booking |
| GET | /payment-success | No | Payment success confirmation page |
| GET | /edit-booking | Yes | Edit booking page |
| POST | /update-booking | Yes | Save booking changes |
| POST | /cancel-booking | Yes | Cancel a booking |
| GET | /update-passenger-info | Yes | Passenger info change request form |
| POST | /submit-info-request | Yes | Submit passenger info change request |
| GET | /reschedule/flights | Yes | Search replacement flights for a reschedule |
| POST | /reschedule/select-seats | Yes | Seat selection page for a reschedule |
| POST | /reschedule/confirm | Yes | Confirm and execute the reschedule |
| GET | /complaint | Yes | Submit a complaint and view complaint history |
| POST | /complaint | Yes | Submit a new complaint |
| GET | /admin/chart/bookings-over-time | Admin | PNG chart: bookings over time |
| GET | /admin/chart/booking-status | Admin | PNG chart: booking status breakdown |
| GET | /admin/chart/busiest-routes | Admin | PNG chart: busiest routes |
| POST | /admin/update-flight-status | Admin | Update the status of a flight |
| GET | /admin/flights-fragment | Admin | JSON feed of flights for the dashboard tracker |
| GET | /admin/pending-requests | Admin | View pending passenger info change requests |
| POST | /admin/handle-request | Admin | Approve or reject a passenger info change request |
| GET | /admin/complaints | Admin | View all customer complaints |
| POST | /admin/complaints/reply | Admin | Reply to a complaint and mark it resolved |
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

POST /confirm-booking — Requires login. Collects the outbound and optional return flight IDs, cabin classes, passenger details, and contact information. Calculates the total price and stores everything in the session as a pending booking, then redirects to /payment.

GET /payment — Renders the payment page with the total price passed as a query parameter.

POST /payment — Requires login. Reads the pending booking from the session. If it is a reschedule payment, calls UserDAO.executeReschedule(). Otherwise calls UserDAO.createBooking() to create the booking, clears the pending booking from the session, and redirects to /payment-success.

GET /payment-success — Renders the payment success confirmation page.

### Profile and Booking Management

GET /profile — Requires login. Looks up the user ID from the session email, fetches their bookings via UserDAO.getBookings(), and renders profile.peb.

GET /edit-booking — Requires login. Loads the booking by ID scoped to the logged-in user via UserDAO.getBookingById(). Redirects to /profile if the booking is not found or does not belong to the user.

POST /update-booking — Requires login. Collects updated passenger names, ID numbers, types, and seats from the form, then calls UserDAO.updateBookingPassengers(). Redirects to /profile.

POST /cancel-booking — Requires login. Calls UserDAO.cancelBooking() with the booking ID and user ID. Redirects to /profile.

GET /update-passenger-info — Requires login. Loads the booking by ID and renders update_info.peb so the user can request a name or ID change.

POST /submit-info-request — Requires login. Submits the change request via UserDAO.insertChangeRequest() for admin review. Redirects to /profile with a success flag.

### Reschedule Flow

GET /reschedule/flights — Requires login. Accepts a booking ID, new departure date, and optional return date. Loads the original booking details, saves the booking ID to the session, and searches for available replacement flights excluding the original ones. Renders flights.peb with reschedule-specific flags.

POST /reschedule/select-seats — Requires login. Takes the selected replacement flight and calculates the price difference against the original booking. Builds the seat map for the new flight and renders reschedule_seats.peb with pre-filled passenger names and pricing information.

POST /reschedule/confirm — Requires login. Collects the new seat selections for each passenger. If there is an extra charge, stores the reschedule data in the session and redirects to /payment. If the change is free, calls UserDAO.executeReschedule() immediately and redirects to the edit booking page.

### Complaints

GET /complaint — Requires login. Loads the user's complaint history via ComplaintDAO.getComplaintsForUser() and renders complaint.peb.

POST /complaint — Requires login. Saves the complaint to the database via ComplaintDAO.submitComplaint() and sends a notification email to the support address. Renders the complaint page with a success message and the updated history.

### Admin Charts

All three admin chart routes check session.isAdmin and redirect non-admins to /. They call the relevant AdminDAO method for data, pass it to ChartService to generate a PNG image, and serve it via respondBytes() with a PNG content type.

### Admin Management

POST /admin/update-flight-status — Requires admin. Updates the status of a flight (Scheduled, Delayed, Cancelled, or Completed) via AdminDAO.updateFlightStatus(). Returns 403 for non-admins and 400 if required parameters are missing.

GET /admin/flights-fragment — Requires admin. Returns a JSON response containing flight tracking data for a given date, used by the admin dashboard to refresh the flight table without a full page reload. Accepts flightDate and flightNumber as optional query parameters for filtering.

GET /admin/pending-requests — Requires admin. Fetches all pending passenger info change requests via AdminDAO.getPendingChangeRequests() and renders admin_requests.peb.

POST /admin/handle-request — Requires admin. Accepts an action of approve or reject and calls the relevant AdminDAO method. Redirects back to /admin/pending-requests.

GET /admin/complaints — Requires admin. Fetches all complaints across all users via ComplaintDAO.getAllComplaints() and renders admin_complaints.peb.

POST /admin/complaints/reply — Requires admin. Saves the admin reply and sets the complaint status to resolved via ComplaintDAO.replyToComplaint(). Redirects back to /admin/complaints.

---

## Session Management

Sessions are configured in UserSession.kt. They use a cookie named user_session with a 1-hour max age. The session stores username, loggedIn, message, isAdmin, and temporary fields for pending bookings and reschedule data.

The helper function nonNullSessionData() wraps getSessionData() to return a map with guaranteed non-null values for use in templates.

---

## Static Assets

Static files are served from src/main/resources/static/ at the /static/ path, including style.css and JavaScript files.
