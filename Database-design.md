# Database Wiki
 
## Overview
 
This database is built on **SQLite** and powers the flight booking platform, covering airport and route management, flight scheduling, user accounts, frequent flyer programs, booking management, customer complaints, and information change requests. It consists of **13 tables** organised into the following modules:
 
<img width="1073" height="993" alt="Screenshot 2026-05-07 at 17 51 58" src="https://github.com/user-attachments/assets/e66b60ba-1fec-48c2-b858-b1b564ef3457" />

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
| `actual_departure` / `actual_arrival` | Actual local departure and arrival times |
| `overnight` | Whether the flight crosses midnight (`0`/`1`) |
| `status` | Current flight status: `Scheduled`, `Delayed`, `Cancelled`, `Departed` or `Arrived` |
 
---
 
### `seats` — Seat Inventory per Flight
 
Stores the full seat map for each flight instance. Every seat on every flight is a separate row, allowing individual occupancy to be tracked.
 
| Column | Description |
|---|---|
| `seat_id` | Auto-increment primary key |
| `flight_id` | The flight this seat belongs to, references `flights.flight_id` |
| `seat_number` | Seat identifier (e.g. `12A`) |
| `class` | Cabin class: `economy`, `business`, or `first` |
| `is_occupied` | Whether the seat is taken (`0` = available, `1` = occupied), defaults to `0` |
 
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
| `status` | Booking status (e.g. `Confirmed`, `Cancelled`) |
| `contact_email` / `contact_phone` | Contact details for this booking, may differ from the account email |
 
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
 
## Module 5: Customer Support
 
### `complaints` — User Complaints
 
Records complaints submitted by users. Each complaint is linked to the user who raised it and goes through a simple status lifecycle.
 
| Column | Description |
|---|---|
| `complaint_id` | Auto-increment primary key |
| `user_id` | The user who submitted the complaint, references `users.user_id` |
| `content` | Free-text body of the complaint |
| `status` | Current status, defaults to `pending` |
| `created_at` | Timestamp when the complaint was submitted, defaults to current time |
 
---
 
### `change_requests` — Account Change Requests
 
Tracks requests submitted by users to change their personal or contact information. Changes are not applied directly — they go through an approval flow managed by administrators.
 
| Column | Description |
|---|---|
| `user_id` | The user requesting the change, references `users.user_id` |
| `change_to` | The new value being requested |
| `change_type` | What is being changed: `personal_info` or `contact` |
| `status` | Approval status: `pending`, `accepted`, or `rejected`. Defaults to `pending` |
  
---
 
## Entity Relationship Overview
 
```
airports ←── routes ──→ airports
               ↓
            flights ──→ seats
               ↓
       booking_flights ──→ bookings ──→ users ──→ frequent_flyer
                               ↓            ↓
                      booking_passengers  complaints
                                          change_requests
```

## Module 1: Administration

### `admins` — Administrator Accounts

Stores administrator login credentials and account details for staff who manage the system dashboard and airline operations.

| Column          | Description                                            |
| --------------- | ------------------------------------------------------ |
| `admin_id`      | Auto-increment primary key                             |
| `username`      | Unique username used for admin login                   |
| `password_hash` | Hashed password for secure authentication              |
| `full_name`     | Full name of the administrator                         |
| `email`         | Unique email address associated with the admin account |

## Module 2: Airports

### `airports` — Airport Information

Stores airport details used for flight routes, search functionality, and route map visualisation.

| Column       | Description                                    |
| ------------ | ---------------------------------------------- |
| `airport_id` | Primary key representing the airport code      |
| `name`       | Full name of the airport                       |
| `city`       | City where the airport is located              |
| `country`    | Country where the airport is located           |
| `timezone`   | Timezone of the airport                        |
| `latitude`   | Geographic latitude coordinate of the airport  |
| `longitude`  | Geographic longitude coordinate of the airport |

## Module 3: Bookings

### `booking_flights` — Booking Flight Segments

Links bookings to their associated flights. Supports bookings containing multiple flight legs or connecting flights.

| Column              | Description                                              |
| ------------------- | -------------------------------------------------------- |
| `booking_flight_id` | Auto-increment primary key                               |
| `booking_id`        | References the related booking in `bookings.booking_id`  |
| `flight_id`         | References the associated flight in `flights.flight_id`  |
| `flight_sequence`   | Order of the flight segment within the booking itinerary |

## Module 3: Bookings

### `booking_passengers` — Passenger Details

Stores passenger information associated with a booking, including identification details and assigned seats.

| Column         | Description                                             |
| -------------- | ------------------------------------------------------- |
| `passenger_id` | Auto-increment primary key                              |
| `booking_id`   | References the related booking in `bookings.booking_id` |
| `full_name`    | Full name of the passenger                              |
| `id_number`    | Identification or passport number of the passenger      |
| `type`         | Passenger type (e.g. `Adult`, `Child`, `Infant`)        |
| `seat_id`      | References the assigned seat in `seats.seat_id`         |

## Module 3: Bookings

### `bookings` — Booking Header

The top-level record for each reservation. A single booking can cover multiple passengers and multiple flight legs.

| Column          | Description                                               |
| --------------- | --------------------------------------------------------- |
| `booking_id`    | Auto-increment primary key                                |
| `user_id`       | The user who made the booking, references `users.user_id` |
| `booking_date`  | Timestamp when the booking was created                    |
| `total_price`   | Total amount charged for the booking                      |
| `status`        | Booking status (e.g. `Confirmed`, `Cancelled`)            |
| `contact_email` | Contact email associated with the booking                 |
| `contact_phone` | Contact phone number associated with the booking          |
| `trip_type`     | Type of journey (e.g. `One-way`, `Return`)                |

## Module 4: User Requests

### `change_requests` — Profile Change Requests

Stores requests submitted by users to change personal or contact information, allowing administrators to review and approve or reject updates.

| Column        | Description                                                   |
| ------------- | ------------------------------------------------------------- |
| `user_id`     | References the user submitting the request in `users.user_id` |
| `change_to`   | The new information requested by the user                     |
| `change_type` | Type of requested change (`personal_info` or `contact`)       |
| `status`      | Current request status (`pending`, `accepted`, `rejected`)    |
| `completed`   | Indicates whether the request has been processed              |

## Module 4: User Requests

### `complaints` — Customer Complaints

Stores complaints submitted by users regarding the website or airline services, including administrator replies and complaint status tracking.

| Column         | Description                                                        |
| -------------- | ------------------------------------------------------------------ |
| `complaint_id` | Auto-increment primary key                                         |
| `user_id`      | References the user who submitted the complaint in `users.user_id` |
| `content`      | Complaint message submitted by the user                            |
| `status`       | Current complaint status (e.g. `pending`, `resolved`)              |
| `created_at`   | Timestamp when the complaint was submitted                         |
| `reply`        | Administrator response to the complaint                            |

## Module 5: Flights

### `flights` — Flight Schedule Information

Stores scheduled flight instances, including departure and arrival times, route associations, and operational status updates.

| Column                | Description                                                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------- |
| `flight_id`           | Auto-increment primary key                                                                     |
| `flight_date`         | Date of the scheduled flight                                                                   |
| `route_id`            | References the related route in `routes.route_id`                                              |
| `departure_localtime` | Scheduled local departure time                                                                 |
| `arrival_localtime`   | Scheduled local arrival time                                                                   |
| `overnight`           | Indicates whether the flight arrives on the following day                                      |
| `status`              | Current operational flight status (`Scheduled`, `Delayed`, `Cancelled`, `Departed`, `Arrived`) |

## Module 5: Flights

### `routes` — Flight Route Information

Stores detailed route-level flight information including airports, terminals, aircraft assignments, scheduling data, seasonal availability, and pricing per cabin class.

| Column                  | Description                          |
| ----------------------- | ------------------------------------ |
| `route_id`              | Auto-increment primary key           |
| `flight_number`         | Flight number assigned to the route  |
| `departure_airport`     | Departure airport code or name       |
| `arrival_airport`       | Arrival airport code or name         |
| `departure_terminal`    | Terminal used for departure          |
| `arrival_terminal`      | Terminal used for arrival            |
| `aircraft_type`         | Aircraft model assigned to the route |
| `planned_departure`     | Planned departure date and time      |
| `base_duration_minutes` | Estimated flight duration in minutes |
| `season`                | Season in which the route operates   |
| `price_economy`         | Economy class base price             |
| `price_business`        | Business class base price            |
| `price_first`           | First class base price               |

## Module 5: Flights

### `seats` — Seat Availability

Stores seat-level information for each flight, including seat allocation, class type, and occupancy status.

| Column        | Description                                                               |
| ------------- | ------------------------------------------------------------------------- |
| `seat_id`     | Auto-increment primary key                                                |
| `flight_id`   | References the related flight in `flights.flight_id`                      |
| `seat_number` | Seat identifier (e.g. 12A, 3C)                                            |
| `class`       | Seat class (e.g. Economy, Business, First)                                |
| `is_occupied` | Indicates whether the seat is already taken (0 = available, 1 = occupied) |

## System Table

### `sqlite_sequence` — Auto-Increment Tracking

Internal SQLite system table used to track the last sequence number for tables that use `AUTOINCREMENT`.

| Column | Description                                   |
| ------ | --------------------------------------------- |
| `name` | Name of the table that uses AUTOINCREMENT     |
| `seq`  | Last used auto-increment value for that table |

## Module 1: Users

### `users` — User Accounts

Stores passenger account information including authentication details and profile data used across bookings and system interactions.

| Column          | Description                                     |
| --------------- | ----------------------------------------------- |
| `user_id`       | Auto-increment primary key                      |
| `first_name`    | User’s first name                               |
| `middle_name`   | User’s middle name (optional)                   |
| `last_name`     | User’s last name                                |
| `email`         | Unique email address used for login and contact |
| `password_hash` | Hashed password for secure authentication       |
| `create_at`     | Timestamp when the account was created          |

 
- A **route** connects two **airports** and generates many **flights** over time
- A **booking** belongs to one **user** and can contain multiple **flight legs** and **passengers**
- **frequent_flyer** is an optional one-to-one extension of a user account
- **seats** records the full seat map for each flight instance, tracking occupancy per seat
- **complaints** and **change_requests** are both user-initiated support records managed through an admin approval workflow