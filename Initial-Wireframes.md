# Initial Wireframes

These wireframes were produced during Week 1 to establish the core page structure and user flow before development began. They were sketched collaboratively during the first team meeting and refined individually before being reviewed as a group.

---

## Page Flow (Site Map)

```
Landing / Home (booking.peb)
  ├── Login ──→ Profile (logged-in users)
  │     ├── Forgot Password ──→ Reset Password ──→ Login
  │     └── Register ──→ Login
  ├── Search Flights (POST) ──→ Flight Results
  │     └── Select Flight(s) ──→ Confirm Booking (seat selection + passenger details)
  │           └── Submit ──→ Profile (booking confirmation)
  ├── Profile
  │     ├── View Bookings
  │     ├── Edit Booking ──→ Update passengers/seats
  │     └── Cancel Booking
  └── Admin Home (admin users only)
        └── Dashboard with charts and tables
```

---

## Home / Booking Page

The landing page was designed as the primary entry point. The initial wireframe included:

- A **hero section** with the airline name and a tagline
- A **booking form card** overlapping the hero, containing:
  - Trip type toggle (one-way / round trip)
  - Departure and destination fields with autocomplete
  - Date pickers for departure and optional return
  - Adult and child passenger count
  - Search button
- A **sidebar card** for flight updates / announcements

The layout uses a 2:1 grid (booking form : sidebar) which collapses to a single column on mobile.

---

## Login / Register / Password Reset

These were designed as simple centred auth cards on a neutral gradient background:

- **Login**: Email, password, submit button, links to register and forgot password
- **Register**: First name, middle name (optional), last name, email, password with validation hints
- **Forgot Password**: Email field, sends a one-time code
- **Reset Password**: Email (pre-filled), OTC code, new password

All auth pages share the same card layout with consistent field styling.

---

## Flight Results Page

The initial wireframe showed flight results as horizontal cards, each displaying:

- Departure and arrival times (large, bold)
- Airport names and terminal info
- A visual flight track line connecting departure to arrival
- Duration and stop type (Direct / 1 Stop)
- Price on the right
- A radio button to select the flight

For round trips, outbound and return flights are shown in separate sections. A "Book Selected Flights" button appears at the bottom.

---

## Confirm Booking / Seat Selection

This was the most complex wireframe. The initial design included:

- A **flight summary** at the top showing selected outbound (and optional return) flight details
- A **two-column layout**:
  - Left: passenger detail fieldsets (name, ID, seat assignment for each adult/child)
  - Right: interactive seat map (sticky, scrolls with the user)
- The seat map shows:
  - Deck labels (for multi-deck aircraft)
  - Cabin sections (First / Business / Economy) colour-coded
  - Exit rows highlighted
  - Occupied seats greyed out
  - Selected seat outlined with a gold ring

---

## Profile Page

The profile page wireframe showed:

- User greeting with session info
- A list of active bookings, each showing:
  - Booking ID, date, total price, status
  - Flight details (route, times, terminals)
  - Edit and Cancel action buttons
- Cancelled bookings filtered out from the main view

---

## Admin Dashboard

The admin page was not part of the initial wireframes. It was added in a later sprint after the James Bailey (Flight Operations Analyst) persona was prioritised. See [[Revised Wireframes|Revised-Wireframes]] for the admin dashboard design.
