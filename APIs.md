# APIs

This page documents the API endpoints and data access layer used by the application.

---

## REST Endpoints

### `GET /search-airports?q={query}`

Airport autocomplete endpoint. Returns JSON.

**Parameters:**
- `q` — search query (minimum 2 characters)

**Response:** JSON array of matching airports/cities

```json
[
  { "label": "London (all airports)", "value": "London", "type": "city" },
  { "label": "London - Heathrow (LHR)", "value": "LHR", "type": "airport" }
]
```

City matches appear first, then individual airport matches. Results match against city name, airport name, and IATA code.

### Admin Chart Endpoints

These endpoints serve PNG images and require admin authentication.

| Endpoint | Returns |
|---|---|
| `GET /admin/chart/bookings-over-time` | Line chart of bookings and revenue by date |
| `GET /admin/chart/booking-status` | Pie chart of booking statuses (confirmed/cancelled) |
| `GET /admin/chart/busiest-routes` | Bar chart of top 10 routes by booking count |

**Content-Type:** `image/png`

---

## Data Access Objects (DAOs)

All database access is handled through singleton DAO objects in `src/main/kotlin/DAO/`.

### UserDAO

| Method | Returns | Description |
|---|---|---|
| `emailExists(email)` | Boolean | Check if email is registered |
| `register(user, ...)` | Boolean | Register a new user (validates password, checks duplicates) |
| `loginUser(email, password)` | LoginResult | Verify credentials, returns success + isAdmin |
| `resetPassword(email)` | Boolean | Generate OTC and send reset email |
| `confirmResetPassword(email, otc, newPassword)` | Boolean | Verify OTC and update password |
| `getUserID(username)` | Int | Get user ID by email |
| `getBookings(userID)` | List | Get all active bookings for a user with flight details |
| `getBookingById(bookingId, userID)` | Map? | Get single booking with flights and passengers |
| `cancelBooking(bookingId, userID)` | Boolean | Set booking status to cancelled |
| `updateBookingPassengers(bookingId, userID, passengers)` | Boolean | Replace passenger details for a booking |
| `createBooking(userID, email, flightIds, totalPrice, passengers)` | Boolean | Create booking with flights, passengers, and seat assignments |

### FlightDAO

| Method | Returns | Description |
|---|---|---|
| `searchFlights(departure, arrival, date)` | List\<Flight\> | Search direct flights by city/airport and date |
| `searchConnectingFlights(departure, arrival, date)` | List\<ConnectingFlight\> | Search one-stop connecting flights with layover constraints |
| `getFlightOverview(flightId)` | Flight? | Get full flight details by ID |

### SeatDAO

| Method | Returns | Description |
|---|---|---|
| `getOrGenerateSeats(flightId, aircraftType)` | List\<Seat\> | Get seats for a flight, generating them from aircraft config if not yet in DB |

### AirportDAO

| Method | Returns | Description |
|---|---|---|
| `searchAirport(query)` | List\<Map\> | Search airports by city, name, or IATA code |
| `getLabel(value)` | String | Get display label for an airport/city value |

### AdminDAO

| Method | Returns | Description |
|---|---|---|
| `getTotalUsers()` | Int | Count of registered users |
| `getAllBookingsGroupedByDate()` | List\<Map\> | Booking count and revenue grouped by date |
| `getBookingStatusCounts()` | List\<Map\> | Count of bookings per status |
| `getRecentBookings(limit)` | List\<Map\> | Latest bookings (default 20) |
| `getRecentCancellations(limit)` | List\<Map\> | Latest cancelled bookings (default 20) |
| `getUpcomingFlights(limit)` | List\<Map\> | Flights from today onwards (default 20) |
| `getBusiestRoutes(limit)` | List\<Map\> | Top routes by booking count (default 10) |

---

## Data Classes

### Flight
```kotlin
data class Flight(
    flightId, flightNumber, aircraftType,
    departureCity, arrivalCity,
    departureAirportName, arrivalAirportName,
    departureTerminal, arrivalTerminal,
    departureDate, departureTime, arrivalTime,
    arrivalDayOffset, durationMinutes, price
)
```

### ConnectingFlight
```kotlin
data class ConnectingFlight(
    leg1: Flight, leg2: Flight,
    totalDurationMinutes, layoverMinutes, totalPrice
)
```

### UserSession
```kotlin
data class UserSession(
    username, loggedIn, message, isAdmin
)
```

### Seat
```kotlin
data class Seat(
    seatId, flightId, seatNumber, seatClass, isOccupied
)
```

---

## Database

SQLite database at `database/flights.db`. Connection managed through `Database.getConnection()` which returns a new connection per operation. All DAO methods use `.use{}` blocks to ensure connections are properly closed.

### Key Tables

| Table | Purpose |
|---|---|
| `users` | User accounts (email, password hash, admin flag) |
| `airports` | Airport master data (IATA code, name, city, country, timezone) |
| `routes` | Flight routes (airports, terminals, schedule, aircraft type) |
| `flights` | Individual flight instances (date, route, status, price) |
| `seats` | Seat inventory per flight (generated on first access) |
| `bookings` | Booking records (user, date, price, status) |
| `booking_flights` | Links bookings to flights (supports multi-leg) |
| `booking_passengers` | Passenger details per booking (name, ID, type, seat) |
| `frequent_flyer` | Frequent flyer membership data (not yet implemented) |
