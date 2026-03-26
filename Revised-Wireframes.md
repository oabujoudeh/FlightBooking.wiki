# Revised Wireframes

These wireframes document design changes made after the initial wireframes were implemented and tested. Changes were driven by UX feedback, persona alignment, and technical findings during development.

---

## Key Changes from Initial Wireframes

### 1. Flight Selection — Radio Buttons Replace Links

**What changed:** The initial flight results page used individual "Select" links for each flight. This was replaced with radio buttons and a single "Book Selected Flights" submit button.

**Why:** During Week 3 planning, the team identified that the link-based approach made it difficult to select both an outbound and return flight before proceeding. Radio buttons allow the user to review both choices before committing. This also aligns with **David O'Brien's** (family traveller) need to carefully compare options before booking for multiple passengers.

### 2. Seat Map — Interactive Click-to-Select

**What changed:** The seat selection was initially a dropdown per passenger. It was revised to a full interactive seat map with click-to-assign behaviour.

**Why:** Feedback from **Participant A (Maddie)** highlighted that seat maps on other booking sites were confusing, especially on mobile. Our revised design uses colour-coded seats by cabin class, a sticky seat map panel, and a clear "Select Seat" button per passenger that activates the map. This directly addresses the pain point of families being unable to easily select adjacent seats (David O'Brien persona, User Story #2).

### 3. Autocomplete for Airport Search

**What changed:** Departure and destination inputs were changed from plain text fields to autocomplete fields that query the `/search-airports` endpoint.

**Why:** Typing full airport names or IATA codes is error-prone. The autocomplete shows both city-level options ("London — all airports") and specific airports ("London — Heathrow (LHR)"), reducing friction. This supports **Marcus Chen's** (business traveller) need for fast, frictionless booking.

### 4. Swap Button for Departure/Destination

**What changed:** A ⇄ swap button was added between departure and destination fields.

**Why:** A small quality-of-life feature for return trip bookings. Observed as a common pattern in competitor sites during UX research.

### 5. Connecting Flights Support

**What changed:** When no direct flights exist, the system now searches for connecting flights and displays them with layover information.

**Why:** This was identified as essential during product owner discussions. Maddie (Participant A) specifically mentioned the difficulty of booking multi-leg flights to Australia, wanting to compare stopovers and total travel time in one view.

---

## New Page: Admin Dashboard

This page was added to support the **James Bailey** persona (Flight Operations Analyst) and **User Story #4** (flight analyst seeing reservation stats).

### Layout

The admin dashboard is shown when an admin user navigates to `/`. It contains:

1. **Stats row** — key metrics at a glance:
   - Total registered users

2. **Charts grid** (server-side rendered PNGs via XChart):
   - Bookings over time (line chart — date vs count and revenue)
   - Booking status breakdown (pie chart — confirmed vs cancelled)
   - Busiest routes (bar chart — top 10 routes by booking count)

3. **Data tables:**
   - Recent bookings (with search/filter bar) — booking ID, email, date, price, status
   - Recent cancellations — booking ID, email, date, revenue lost
   - Upcoming flights — flight number, date, departure time, route, price, status

### Design Decisions

- Charts are generated server-side as PNG images using the XChart JVM library. This avoids adding a JavaScript charting dependency and keeps the frontend simple.
- The search bar on recent bookings uses client-side JavaScript filtering (no server round-trip) for instant results.
- Admin routes are protected by checking `session.isAdmin` — non-admin users are redirected to the regular home page.

---

## Colour Scheme and Design Language

### Colour Palette

The colour scheme was chosen to convey trust, professionalism, and a premium feel appropriate for an airline brand.

| Role | Colour | Hex | Rationale |
|---|---|---|---|
| Primary (Navy) | Dark navy blue | `#0b1f3a` | Conveys authority and trust — standard in airline/aviation branding (BA, Lufthansa, Singapore Airlines). Used for navbar, hero backgrounds, and business class seat indicators. |
| Primary variant | Deeper navy | `#07162b` | Subtle gradient depth for the navbar and hero section. |
| Accent (Gold) | Warm gold | `#d4af37` | Signals premium quality and complements navy. Used for CTAs, highlights, selected states, and first class indicators. Chosen over generic blue/green to differentiate from standard web app palettes. |
| Accent hover | Darker gold | `#c19b2e` | Hover/active state for gold elements. |
| Background | Light grey | `#f6f7fb` | Neutral, low-contrast background. Easy on the eyes for extended use (relevant to Priya Sharma — airline agent persona who uses the system all day). |
| Text | Near-black | `#0f172a` | High contrast against the light background for readability. |
| Muted | Slate grey | `#5b6472` | Secondary text, metadata, timestamps. |
| Border | Light grey | `#e6e8ee` | Subtle card and input borders that don't compete with content. |
| Economy class | Green | `#22c55e` | Distinct from navy (business) and gold (first) in the seat map. Green is commonly associated with "available" or "go". |
| Error | Red | `#b30000` on `#ffe5e5` | Standard error colour pairing. High contrast for accessibility. |

### Typography

- **Font stack:** `system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif`
- System fonts were chosen for fast loading (no external font requests) and native feel across platforms.
- Heavy font weights (700–900) are used for headings, prices, and CTAs to create clear visual hierarchy.

### Component Design

- **Cards:** White background with subtle border and shadow (`0 20px 55px rgba(0,0,0,0.10)`). Rounded corners at `18px` for a modern, approachable feel.
- **Buttons:** Gold with navy text, `999px` border-radius for pill shape. Hover lifts with `translateY(-1px)` for tactile feedback.
- **Inputs:** `14px` border-radius, gold focus ring (`box-shadow: 0 0 0 4px rgba(212,175,55,0.18)`). Focus states are visually distinct for accessibility.
- **Seat map:** Compact 30×30px seat buttons with colour coding by class. Selected seats get a gold outline ring. Occupied seats are greyed out with `cursor: not-allowed`.

### Responsive Design

- The layout switches from a 2-column grid to single column at `1000px` breakpoint.
- Navbar padding reduces on mobile.
- Hero heading scales down from `52px` to `40px`.
- The booking form and seat map stack vertically on smaller screens.

---

## Page-by-Page Flow

### Regular User Flow

1. **Home** (`/`) — hero + booking form. User searches for flights.
2. **Flight Results** (`/search-flights`) — list of matching flights with radio selection. User picks outbound (and optionally return) flight.
3. **Confirm Booking** (`/book-flights`) — flight summary + passenger details + interactive seat map. User fills in passenger info, selects seats, and submits.
4. **Profile** (`/profile`) — shows all active bookings. User can edit passenger details or cancel bookings.
5. **Edit Booking** (`/edit-booking?id=X`) — modify passenger names, IDs, and seat assignments for an existing booking.

### Auth Flow

1. **Login** (`/login`) — email + password. Redirects back to the referring page on success.
2. **Register** (`/register`) — full name + email + password. Redirects to login on success.
3. **Forgot Password** (`/forgot-password`) — enter email, receive OTC via email.
4. **Reset Password** (`/reset-password`) — enter OTC + new password.
5. **Logout** (`/logout`) — clears session, redirects to home.

### Admin Flow

1. **Admin Home** (`/`) — when `isAdmin` is true, the home page renders the admin dashboard instead of the booking form.
2. **Chart endpoints** (`/admin/chart/*`) — serve PNG chart images for bookings over time, booking status breakdown, and busiest routes.
