# Pebble Templates

All frontend pages are rendered server-side using [Pebble](https://pebbletemplates.io/) templates. Template files live in `src/main/resources/templates/` and use the `.peb` extension.

---

## Template Hierarchy

All pages extend `base.peb`, which provides the shared HTML structure:

```
base.peb
├── booking.peb          (Home / flight search)
├── login.peb            (Login form)
├── register.peb         (Registration form)
├── flights.peb          (Search results)
├── confirmBooking.peb   (Seat selection + passenger details)
├── editBooking.peb      (Edit an existing booking)
├── profile.peb          (User profile + booking list)
└── adminHome.peb        (Admin dashboard)
```

`forgotPwd.peb` and `reset-password.peb` are standalone templates (they do not extend `base.peb`).

---

## base.peb — Master Layout

Provides the shared structure for all pages:

- `<!DOCTYPE html>` with charset and viewport meta tags
- Navbar with logo (`EAJO Air`) and conditional auth button:
  - Logged in → "Profile" link
  - Not logged in → "Login" link
- `{% block title %}` — page title (defaults to "EAJO Air")
- `{% block head %}` — optional extra `<head>` content
- `{% block content %}` — main page content

---

## booking.peb — Home Page

The landing page and primary entry point. Contains:

- **Hero section** with airline branding and tagline
- **Booking form card** (2:1 grid with sidebar):
  - Trip type segmented control (one-way / round trip)
  - Passenger count fields (adults, children)
  - Departure and destination inputs with live autocomplete from `/search-airports`
  - Swap button (⇄) to reverse departure/destination
  - Date pickers with minimum date constraints
  - Search button
- **Updates sidebar** with travel announcements
- **JavaScript**: handles autocomplete, trip type toggle, return date visibility, date constraints, and route swap

---

## login.peb — Login Page

Centred auth card on a gradient background:

- Email and password fields
- Hidden `redirect_url` field (captures referrer to redirect back after login)
- Error message display
- Links to "Forgot password?" and "Register"

---

## register.peb — Registration Page

Auth card layout with:

- First name, middle name (optional), last name, email, password fields
- Password requirements hint
- Error message display
- Link to login page

---

## forgotPwd.peb — Forgot Password

Standalone minimal form:

- Email input field
- Submit button to request a one-time code
- Error message display

---

## reset-password.peb — Reset Password

Standalone minimal form:

- Pre-filled email display
- 6-digit OTC code input
- New password field
- Error message display

---

## flights.peb — Flight Results

Displays search results after a flight search:

- **Hero section** showing the search route
- **Direct flights** listed as horizontal cards with:
  - Departure/arrival times, airport names, terminal info
  - Visual flight track line with dots and plane icon
  - Duration, stop type badge ("Direct")
  - Price and radio button for selection
- **Connecting flights** (1-stop) shown separately with:
  - Both legs displayed
  - Layover duration and connecting airport
  - Combined price
- **Return flights** section (for round trips)
- Form submits selected flight IDs to `/book-flights`

---

## confirmBooking.peb — Booking Confirmation + Seat Selection

The most complex template. Two-panel layout:

- **Flight summary** at the top: selected outbound (and optional return) flight details with badges
- **Left panel — Passenger forms**:
  - One fieldset per passenger (adults first, then children)
  - Full name, ID number, seat assignment
  - "Select Seat" button activates the seat map for that passenger
  - Active passenger fieldset highlighted
- **Right panel — Interactive seat map** (sticky):
  - Deck labels for multi-deck aircraft
  - Cabin sections colour-coded (gold = First, navy = Business, green = Economy)
  - Exit rows highlighted with gold border
  - Seat legend
  - Click a seat to assign it to the active passenger
  - Occupied and already-selected seats disabled
- **JavaScript**: manages active passenger state, seat click handling, duplicate prevention, form validation

---

## editBooking.peb — Edit Booking

Displayed when editing an existing booking from the profile page:

- Booking summary (ID, date, status, email, total price)
- Flight details for each flight in the booking
- Editable passenger fields (name, ID number)
- Type and seat shown as read-only
- Save changes button
- Cancel booking button (separate form)
- Back to Profile link

---

## profile.peb — User Profile

Shows the logged-in user's bookings:

- Username greeting
- List of active booking cards, each showing:
  - Booking ID, date, status, price
  - Flight details (number, route, departure/arrival times, terminals, duration)
  - "Edit Booking" link
- Logout button

---

## adminHome.peb — Admin Dashboard

Rendered instead of `booking.peb` when the logged-in user is an admin:

- **Stats row**: total registered users
- **Charts grid** (server-rendered PNG images):
  - Bookings over time (full-width line chart)
  - Booking status breakdown (pie chart)
  - Busiest routes (bar chart)
- **Recent bookings table** with search/filter input
- **Recent cancellations table**
- **Upcoming flights table**
- **JavaScript**: client-side filtering for the bookings search bar

---

## Template Variables

Variables are passed from `Routing.kt` to templates as `Map<String, Any>`. Common variables available in all pages (via `nonNullSessionData()`):

| Variable | Type | Description |
|---|---|---|
| `loggedIn` | Boolean | Whether user is logged in |
| `username` | String | User's email address |
| `message` | String | Flash message (cleared after display) |
| `isAdmin` | Boolean | Whether user has admin privileges |
