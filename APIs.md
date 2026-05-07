# APIs and Data Layer

This page documents the API endpoints, data access objects, and data classes used by the application.

---

## REST Endpoints

### GET /search-airports?q={query}

Airport autocomplete endpoint. Returns a JSON array of matching airports and cities.

Requires a minimum of 2 characters in the query. Results match against city name, airport name, and IATA code. City matches appear first, followed by individual airport matches.

```json
[
  { "label": "London (all airports)", "value": "London", "type": "city" },
  { "label": "London - Heathrow (LHR)", "value": "LHR", "type": "airport" }
]
```

### GET /admin/flights-fragment

Admin-only JSON endpoint used to refresh the flight tracker table without a full page reload. Accepts optional flightDate and flightNumber query parameters for filtering. Returns flight data for the given date alongside the previous and next dates that have flights.

### Admin Chart Endpoints

These serve PNG images and require admin authentication. Non-admin requests are redirected to /.

| Endpoint | Returns |
|---|---|
| GET /admin/chart/bookings-over-time | Line chart of bookings and revenue by date |
| GET /admin/chart/booking-status | Pie chart of booking statuses (confirmed/cancelled) |
| GET /admin/chart/busiest-routes | Bar chart of top 10 routes by booking count |

---

## Data Access Objects

All database access is handled through singleton DAO objects in src/main/kotlin/DAO/.

### UserDAO

| Method | Returns | Description |
|---|---|---|
| getUserDetails(userId) | User? | Get a full User object by ID |
| emailExists(email) | Boolean | Check if an email address is already registered |
| register(user, ...) | Boolean | Register a new user — validates password rules and checks for duplicate emails |
| loginUser(email, password) | LoginResult | Verify credentials against the users and admins tables, returns success and isAdmin |
| resetPassword(email) | Boolean | Generate a one-time code and send a reset email |
| confirmResetPassword(email, otc, newPassword) | Boolean | Verify the one-time code and update the password |
| getUserID(username) | Int | Get a user's ID by their email address |
| getBookings(userID) | List | Get all bookings for a user with full flight details |
| getBookingById(bookingId, userID) | Map? | Get a single booking with its flights and passengers, scoped to the user |
| cancelBooking(bookingId, userID) | Boolean | Set a booking's status to cancelled |
| updateBookingPassengers(bookingId, userID, passengers) | Boolean | Replace the passenger details on a booking |
| createBooking(userID, email, flightIds, totalPrice, passengers, contactEmail, contactPhone, tripType) | Boolean | Create a booking with flights, passengers, and seat assignments |
| getLoyaltyPoints(userID) | Int | Get the loyalty miles balance for a user |
| getBookingForReschedule(bookingId) | Map? | Get the booking details needed to start a reschedule — origin, destination, price, passenger count, cabin |
| executeReschedule(bookingId, newFlightIds, newTotalPrice, passengerSeatSelections) | Boolean | Replace the flights and seats on a booking and update the total price |
| getPassengerIdsByBooking(bookingId) | List\<Int\> | Get the passenger IDs for a booking |
| getFlightIdsForBooking(bookingId) | List\<Int\> | Get the flight IDs linked to a booking |
| getPassengersForBooking(bookingId) | List\<Map\> | Get full passenger details for a booking |
| updateUserEmail(userId, newEmail) | Boolean | Update a user's email address |
| insertChangeRequest(userId, changeTo, type) | Boolean | Submit a passenger info change request for admin review |

### FlightDAO

| Method | Returns | Description |
|---|---|---|
| getAvailableFlights(dep, arr, date) | List\<FlightDisplayDTO\> | Returns a unified sorted list of direct and connecting flights for the search results page |
| searchFlights(departure, arrival, date) | List\<Flight\> | Search for direct flights by city or airport code and date |
| searchConnectingFlights(departure, arrival, date) | List\<ConnectingFlight\> | Search for one-stop connecting flights with layover constraints |
| getFlightOverview(flightId) | Flight? | Get full flight details by ID |

### SeatDAO

| Method | Returns | Description |
|---|---|---|
| getOrGenerateSeats(flightId, aircraftType) | List\<Seat\> | Get the seats for a flight, generating them from the aircraft config if they do not exist yet |

### AirportDAO

| Method | Returns | Description |
|---|---|---|
| searchAirport(query) | List\<Map\> | Search airports by city, name, or IATA code |
| getLabel(value) | String | Get the display label for an airport or city value |

### AdminDAO

| Method | Returns | Description |
|---|---|---|
| getTotalUsers() | Int | Count of all registered users |
| getAllBookingsGroupedByDate(filterSeason) | List\<Map\> | Booking count and revenue grouped by date, sorted oldest to newest |
| getBookingStatusCounts() | List\<Map\> | Count of bookings per status |
| getRecentBookings(limit) | List\<Map\> | Latest bookings, default limit 20 |
| getRecentCancellations(limit) | List\<Map\> | Latest cancelled bookings, default limit 20 |
| getUpcomingFlights(limit) | List\<Map\> | Flights from today onwards, default limit 20 |
| getBusiestRoutes(limit, startDate, endDate, filterSeason) | List\<Map\> | Top routes by booking count, default limit 10 |
| trackReservations(filterDate, filterUsername, filterStatus) | List\<Map\> | Search and filter all reservations for the admin reservations table |
| trackFlights(filterDate, filterNumber) | List\<Map\> | Get flights for the admin flight tracker, optionally filtered by date and number |
| getAdjacentFlightDates(currentDate) | Map\<String, String\> | Returns the previous and next dates that have flights, used for pagination in the tracker |
| updateFlightStatus(flightId, newStatus) | Boolean | Update the status of a flight (Scheduled, Delayed, Cancelled, or Completed) |
| getBookingsPerFlight(limit, filterDate, filterSeason) | List\<Map\> | Booking count per individual flight, used for analytics |
| getPendingChangeRequests() | List\<Map\> | Get all passenger info change requests with pending status |
| approveChangeRequest(userId) | Boolean | Approve a pending change request and apply the update |
| rejectChangeRequest(userId) | Boolean | Reject a pending change request |

### ComplaintDAO

| Method | Returns | Description |
|---|---|---|
| submitComplaint(userId, content) | Boolean | Insert a new complaint for the given user |
| getComplaintsForUser(userId) | List\<Map\> | Get all complaints for a user, most recent first |
| getAllComplaints() | List\<Map\> | Get all complaints across all users including user email, for the admin page |
| replyToComplaint(complaintId, reply) | Boolean | Save an admin reply and set the complaint status to resolved |

---

## Data Classes

### Flight

Stores the full details for one flight, used internally and passed to templates via Utils.flightToMap().

```kotlin
data class Flight(
    flightId, flightNumber, aircraftType,
    departureCity, arrivalCity,
    departureAirportName, arrivalAirportName,
    departureTerminal, arrivalTerminal,
    departureDate, departureTime, arrivalTime,
    arrivalDayOffset,   // 0 = same day, 1 = next day
    durationMinutes,
    priceEconomy,
    priceBusiness,
    priceFirst
)
```

### ConnectingFlight

Wraps two Flight objects that together make up a one-stop journey.

```kotlin
data class ConnectingFlight(
    leg1: Flight,
    leg2: Flight,
    totalDurationMinutes,
    layoverMinutes,
    totalPrice
)
```

### FlightDisplayDTO

A flat model used on the search results page. Both direct and connecting flights are mapped into this structure so the template can handle them in a single loop.

```kotlin
data class FlightDisplayDTO(
    flightId,             // "123" for direct, "123_456" for connecting
    isConnecting,
    departureAirport, arrivalAirport,
    departureTime, arrivalTime,
    arrivalDayOffset,
    totalDurationDisplay, // formatted string e.g. "2h 30m"
    priceEconomy, priceBusiness, priceFirst,
    departureTerminal, arrivalTerminal,
    stopCity,             // connecting city, null for direct flights
    layoverMinutes        // 0 for direct flights
)
```

### LoginResult

Returned by UserDAO.loginUser(). Checks both the users and admins tables.

```kotlin
data class LoginResult(
    success: Boolean,
    isAdmin: Boolean
)
```

### UserSession

Stored in the session cookie. Provides the data available to every template. Also temporarily holds pending booking and reschedule data between the confirmation step and payment.

```kotlin
data class UserSession(
    username,            // email address
    loggedIn,
    message,             // flash message, cleared after display
    isAdmin,
    pendingBooking,      // holds booking data between confirm and payment
    pendingReschedule,   // holds reschedule data between confirm and payment
    rescheduleBookingId  // ID of the booking being rescheduled
)
```

### PendingBooking

Stored temporarily in the session after /confirm-booking and cleared after /payment processes it.

```kotlin
data class PendingBooking(
    flightIds,
    totalPrice,
    passengers,
    contactEmail,
    contactPhone,
    tripType
)
```

### PendingReschedule

Stored temporarily in the session when a reschedule requires an extra payment, cleared after /payment processes it.

```kotlin
data class PendingReschedule(
    bookingId,
    newFlightIds,
    newTotalPrice,
    passengerSeatSelections  // Map of passengerId to comma-separated seats e.g. "3A,7A"
)
```

### User

Represents a registered user account.

```kotlin
data class User(
    userId,
    firstName, middleName, lastName,
    email,
    passwordHash,
    createdAt
)
```

### Seat

Represents one seat on a specific flight.

```kotlin
data class Seat(
    seatId, flightId,
    seatNumber,   // e.g. "12A"
    seatClass,    // "Economy", "Business", or "First"
    isOccupied
)
```

---

## Database

SQLite database at database/flights.db. Connections are managed through Database.getConnection() which returns a fresh connection per operation. All DAO methods use .use{} blocks to make sure connections are closed properly.

### Key Tables

| Table | Purpose |
|---|---|
| users | Passenger accounts (name, email, hashed password) |
| admins | Admin accounts — stored separately from users for security |
| airports | Airport reference data (IATA code, name, city, country, timezone) |
| routes | Flight route templates (airports, terminals, schedule, aircraft type, prices) |
| flights | Individual flight instances (date, route, status) |
| seats | Seat inventory per flight, generated from aircraft config on first access |
| bookings | Booking records (user, date, total price, status) |
| booking_flights | Links bookings to one or more flights to support multi-leg journeys |
| booking_passengers | Passenger details per booking (name, ID, type, assigned seat) |
| frequent_flyer | Frequent flyer membership data (tier, points, miles balance) |
| complaints | Customer complaints (user, content, status, admin reply) |
| change_requests | Passenger info change requests pending admin approval |
