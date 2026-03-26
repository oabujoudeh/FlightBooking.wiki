# Product Owner Interview Notes

**Date:** Week 1 (initial needs-finding meeting)
**Attendees:** Omar, Ashley, Edith, Joe
**Format:** In-person meeting with product owner

---

## Key Requirements Discussed

### Core Booking System
- Users must be able to search for flights by departure city, destination city, and date
- Support for one-way and round-trip bookings
- Flight results should show departure/arrival times, duration, price, and terminal information
- Users should be able to select seats during the booking process
- Booking confirmation with passenger details (name, ID number)

### User Accounts
- Registration and login system with email and password
- Password reset functionality via email (one-time code)
- User profile page showing booking history
- Ability to edit or cancel existing bookings

### Connecting Flights
- If no direct flights exist between two cities, the system should search for one-stop connecting flights
- Layover time should be shown and must fall within a reasonable window (45 minutes to 8 hours)
- Combined price and total duration should be displayed

### Admin / Staff Features
- The product owner highlighted that airline staff need visibility into booking data
- An operations analyst should be able to see booking volumes, popular routes, and revenue trends
- Front desk agents need to look up passenger and flight information quickly

### Security
- Passwords must be hashed (not stored in plain text)
- Sessions should expire after a reasonable time
- Input validation on all forms

---

## Priorities Identified (MoSCoW)

| Priority | Feature |
|---|---|
| **Must** | Flight search, booking, user accounts, seat selection |
| **Must** | Password hashing, session management |
| **Should** | Connecting flight search |
| **Should** | Booking edit and cancellation |
| **Should** | Admin dashboard with booking analytics |
| **Could** | SMS/email notifications for flight changes |
| **Could** | Frequent flyer programme integration |
| **Won't** | Live chat support (this sprint) |
| **Won't** | Real-time flight status tracking |

---

## Follow-Up Questions Raised

1. What level of seat class differentiation is needed? → First, Business, Economy with different pricing
2. Should the admin dashboard be a separate login? → No, use a flag on the existing user account
3. How should connecting flights be priced? → Sum of individual leg prices
4. What aircraft types need to be supported? → Multiple types with different seat configurations (resolved by building AircraftConfig system supporting 10 aircraft types)

---

## Job Stories Derived

- **When** I want to fly somewhere, **I want to** search by city and date **so that** I can see available flights and prices
- **When** I've found a flight, **I want to** select my seats and enter passenger details **so that** my booking is confirmed
- **When** my plans change, **I want to** edit my booking or cancel it **so that** I'm not locked into a flight I can't take
- **When** I'm an airline analyst, **I want to** see booking trends and route popularity **so that** I can make data-driven operational decisions
