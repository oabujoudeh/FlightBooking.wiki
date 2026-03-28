## Overview

This database is built on **SQLite** and powers the flight booking platform, covering airport and route management, flight scheduling, user accounts, frequent flyer programs, and booking management. It consists of **10 tables** organized into the following modules:

---

## Module 1: Routes & Flights

### `airports` — Airport Directory

Stores reference data for all airports. Each airport is uniquely identified by its **IATA code** (e.g. `LHR`, `LBA`).

| Column | Description |
|---|---|
| `airport_id` | IATA airport code, primary key |
| `name` | Full airport name (e.g. "Heathrow Airport") |
| `city` | City the airport serves |
| `country` | Country |
| `timezone` | Timezone identifier (e.g. `Europe/London`), used for local time calculations |

---

### `routes` — Route Definitions

Defines the **static configuration** of a flight path between two airports — schedule, aircraft type, and pricing. A single route can have many individual flight instances across different dates.

| Column | Description |
|---|---|
| `route_id` | Auto-increment primary key |
| `flight_number` | Flight number (e.g. `EJ123`) |
| `departure_airport` / `arrival_airport` | Origin/destination airports, referencing `airports.airport_id` |
| `departure_terminal` / `arrival_terminal` | Terminal assignments at each airport |
| `aircraft_type` | Aircraft model (e.g. `Boeing 737`) |
| `planned_departure` | Scheduled departure time (time only, no date) |
| `base_duration_minutes` | Expected flight duration in minutes |
| `season` | Schedule season this route applies to (e.g. W25/26) |
| `price_economy` | Economy class fare (required) |
| `price_business` | Business class fare (optional) |
| `price_first` | First class fare (optional) |

---

### `flights` — Flight Instances

Each record represents a route operating on a **specific date**. This is the entity that passengers actually book onto.

| Column | Description |
|---|---|
| `flight_id` | Auto-increment primary key |
| `flight_date` | The calendar date of this flight |
| `route_id` | The route being operated, references `routes.route_id` |
| `departure_localtime` / `arrival_localtime` | Actual local departure and arrival times |
| `overnight` | Whether the flight crosses midnight (`0`/`1`) |
| `status` | Current flight status: `Scheduled`, `Delayed`, `Cancelled`, or `Completed` |
| `award_available` | Whether this flight is available for mileage redemption (`0`/`1`) |

---

## Module 2: Users & Frequent Flyers

### `users` — Registered Users

Stores account information for all registered platform users.

| Column | Description |
|---|---|
| `user_id` | Auto-increment primary key |
| `first_name` / `middle_name` / `last_name` | Full name (middle name optional) |
| `email` | Unique email address, used for login |
| `password_hash` | Hashed password |
| `created_at` | Account creation timestamp, defaults to current time |

---

### `frequent_flyer` — Frequent Flyer Program

A one-to-one extension of `users`, tracking each enrolled member's **tier, points, and miles**. Not every user is required to have a record here.

| Column | Description |
|---|---|
| `user_id` | Primary key, also references `users.user_id` (one-to-one) |
| `membership_number` | Unique membership identifier |
| `tier_level` | Membership tier (e.g. Silver, Gold, Platinum) |
| `membership_point` | Accumulated membership points, defaults to 0 |
| `miles_balance` | Redeemable miles balance, defaults to 500 (welcome bonus) |
| `end_date` | Membership expiry date |

---

## Module 3: Bookings

### `bookings` — Booking Header

The top-level record for each reservation. A single booking can cover multiple passengers and multiple flight legs.

| Column | Description |
|---|---|
| `booking_id` | Auto-increment primary key |
| `user_id` | The user who made the booking, references `users.user_id` |
| `booking_date` | Timestamp when the booking was created |
| `total_price` | Total amount charged for the booking |
| `status` | Booking status (e.g. Confirmed, Cancelled) |
| `contact_email` / `contact_phone` | Contact details, may differ from the account email |

---

### `booking_flights` — Flight Legs per Booking

Links a booking to one or more flights, enabling **multi-leg itineraries**. `flight_sequence` defines the order of legs within the journey.

| Column | Description |
|---|---|
| `booking_flight_id` | Auto-increment primary key |
| `booking_id` | Parent booking, references `bookings.booking_id` |
| `flight_id` | The flight for this leg, references `flights.flight_id` |
| `flight_sequence` | Position of this leg in the itinerary (1st, 2nd, etc.) |

---

### `booking_passengers` — Passenger Details

Records the identity information of **every passenger** on a booking. A single booking can include multiple passengers (e.g. a family trip).

| Column | Description |
|---|---|
| `passenger_id` | Auto-increment primary key |
| `booking_id` | Parent booking, references `bookings.booking_id` |
| `full_name` | Passenger's full name |
| `id_number` | Document number (passport or national ID) |

---

## Module 4: Administration

### `admins` — Admin Accounts

Stores back-office administrator credentials, **completely separate from the user table** to enforce privilege isolation.

| Column | Description |
|---|---|
| `admin_id` | Auto-increment primary key |
| `username` | Unique login username |
| `password_hash` | Hashed password |
| `full_name` | Administrator's real name (optional) |
| `email` | Unique email address |

---

## Entity Relationship Overview
```
airports ←── routes ──→ airports
               ↓
            flights
               ↓
       booking_flights ──→ bookings ──→ users ──→ frequent_flyer
                               ↓
                      booking_passengers
```

- A **route** connects two **airports** and generates many **flights** over time
- A **booking** belongs to one **user** and can contain multiple **flight legs** and **passengers**
- **frequent_flyer** is an optional one-to-one extension of a user account