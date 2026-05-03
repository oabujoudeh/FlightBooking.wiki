# Database Design

## Overview

This database is built on **SQLite** , covering airport and route management, flight scheduling, user accounts, and booking management.


<img width="1559" height="980" alt="Screenshot 2026-05-03 at 18 58 57" src="https://github.com/user-attachments/assets/b6d0d575-6724-4b27-a0c2-1bc266c8ddcc" />

---

## Airports

The airports just stores basic information about every airport that the airline operates from or flies to. Each airport is identified by its **IATA code** (for example `LHR` for Heathrow or `LBA` for Leeds Bradford), which is an internationally recognised three-letter code that every airport in the world has. We use this as the primary key instead of a number because it is already unique and it makes the data easier to read when you are looking at it directly.

As well as the code, we store the airport's full name, the city it serves, the country it is in, and its timezone. The timezone is important because flight departure and arrival times need to be shown in local time, so the system needs to know what timezone each airport is in to do those calculations correctly.

This table is referenced by the routes table, which uses airport codes to define where a flight departs from and where it arrives.

---

## Routes

The routes table defines the template for a flight path. Rather than storing all the flight details again and again for every single day a flight operates, we separate the fixed information (like which aircraft is used, what the flight number is, and what the prices are) into the routes table. This means if EJ123 flies from Leeds to Heathrow every morning, all of that repeated information only needs to be stored once.

Each route has a flight number, a departure airport and an arrival airport stored in the ariport table, and terminal information for each end of the journey. This is useful for passengers who need to know which terminal to go to. We also store the aircraft type, the planned departure time, how long the flight is supposed to take, and which season the route is active in — because airlines often change their schedules between summer and winter.

The price columns (price_economy, price_business, price_first) store the base fares for each class of travel. Business and First class are optional because not every aircraft has those cabin classes.

The routes table connects to the flights table — each individual flight that actually takes place is linked back to the route it belongs to.

---

## Flights

While routes describes a flight path in general, the flights table represents a specific flight on a specific date. For example, route EJ123 might fly every day, so there would be one row in routes but hundreds of rows in flights, one for each day it operates. This is the table that passengers actually book onto.

Each flight record stores the date it is operating, a reference back to its route, and the actual departure and arrival times in local time. We also store an overnight flag which tells the system whether the flight crosses midnight, because this affects how arrival times are displayed — a flight leaving at 11pm and arriving at 1am the next day could look confusing without this.

The status column is important for keeping passengers informed — it can be Scheduled, Delayed, Cancelled, or Completed. There is also an award_available flag which records whether frequent flyer miles can be redeemed on that particular flight.

The flights table connects to seats, booking_flights, and back to routes for all the static flight information.

---

## Seats

The seats table stores every individual seat on a flight. When a new flight is created in the system, a full set of seats is generated for it based on the aircraft type assigned to its route. Each seat belongs to one specific flight, so if the same route operates on Monday and Tuesday, there are two completely separate sets of seat records — one for each day.

Each seat has a seat number (like 12A), a class (Economy, Business, or First), and an is_occupied flag that tracks whether it has been booked or not. This flag is what allows the seat selection screen to show passengers which seats are still available.

The seats table connects to the flights table since every seat belongs to a flight and to booking_passengers when a passenger is assigned a seat, their record points back to this table.

---

## Users

The users table stores the account information for every person who registers on the platform. We store their first name, middle name , and last name separately rather than as one combined field, because this makes it easier to display names in different formats and is more consistent with how airlines typically handle passenger names on booking systems.

Each user has a unique email address which is what they use to log in, and we store a hashed version of their password rather than the password itself. Storing the actual password would be a big security risk, so we hash it using BCrypt which means even if someone got access to the database they could not read the passwords. The create_at column records when the account was made.

The users table connects to bookings because a user can make many bookings over time and to frequent_flyer since a user may or may not be enrolled in the loyalty programme.

---

## Frequent Flyer

The frequent_flyer table is an extension of the users table. Not every user will be a member of the loyalty programme, so rather than putting all the frequent flyer columns directly into users and leaving them empty for most people, we put them in a separate table. This keeps the users table clean and means you only have a frequent_flyer record if you are actually enrolled.

Because it is a one-to-one relationship, the primary key of frequent_flyer is the same user_id as the linked user which means there cannot be two frequent flyer records for the same person.

We store the membership number, the tier level (Basic, Silver, Gold, or Platinum), how many membership points they have earned, their redeemable miles balance, and when their membership expires. New members start with 500 miles as a welcome bonus which is set as the default value in the database.

The tier level and frequent flyer status is something that staff need to be able to see quickly when a passenger is at the desk or on live chat, so having it stored directly in the database means it can be pulled up instantly alongside the rest of the passengers booking information.

---

## Bookings

The bookings table is the top level record for a reservation. When a user completes a booking it creates one row here, regardless of how many passengers are travelling or how many flights are involved. Think of it like the header of a receipt — it records who made the booking, when it was made, the total price charged, and the current status (for example Confirmed or Cancelled).

We also store contact details on the booking itself (contact_email and contact_phone) separately from the users account details. This is because the person making the booking might want confirmation sent to a different address, and it also covers cases where someone is booking on behalf of another person.


---

## Booking Flights

The `booking_flights` table is a linking table that connects a booking to the specific flights it includes. We need this because a single booking might cover more than one flight — for example a connecting journey from Leeds to Heathrow to New York would involve two separate flights but only one booking.

Each row in `booking_flights` points to a `booking_id` and a `flight_id`, and has a `flight_sequence` number so the system knows what order the legs come in (leg 1, leg 2, and so on). Without the sequence number it would not be possible to know which flight comes first in the journey.

---

## Booking Passengers

The booking_passengers table stores the details of every individual passenger on a booking. A single booking can have multiple passengers like a family of five, so there will be one row here for each person travelling.

We store the passenger's full name and their passport or ID number, which airlines require for identification. We also store a type to record whether the passenger is an adult or a child, which can affect pricing. Finally, there is a seat_id which links directly to the specific seat in the seats table that has been assigned to this passenger. This is how the system knows which seat belongs to which person, and it is also how the seat gets marked as occupied so it does not get booked twice.

---

## Admins

The admins table stores login credentials for back-office staff who manage the system. It is kept completely separate from the users table on purpose — this means there is no way for a regular passenger account to accidentally be given admin access, and it makes it simpler to manage permissions. An admin has a unique username, a hashed password, their full name, and a unique email address.

The admins table does not connect to any of the other tables directly. Admin users can view and manage data across all tables through the admin dashboard, but the admin account itself is kept separate for security reasons.

---

## How It All Fits Together

To summarise how the tables all relate to each other:

- airports feeds into routes, defining where flights go from and to
- routes feeds into flights, turning a route template into real scheduled flights on specific dates
- flights generates a set of seats, one per seat on the aircraft for that day
- users can make bookings, and may optionally have a frequent_flyer record linked to them
- A booking links to one or more flights through booking_flights
- A booking also links to one or more booking_passengers, and each passenger is assigned a specific seat
- admins sits separately and manages everything but is not linked to any of the passenger-facing tables

This structure means that data is only stored once and then referenced where it is needed, which keeps the database consistent and avoids problems like having to update the same piece of information in multiple places.
