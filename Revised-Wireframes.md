# Revised Wireframes

These wireframes document design changes made after the initial wireframes were implemented and tested. Changes were driven by UX feedback, persona alignment, and technical findings during development.

---

## Key Changes from Initial Wireframes


### 1. Seat Map — Interactive Click-to-Select

**What changed:** The seat selection was initially a dropdown per passenger. It was revised to a full interactive seat map with click-to-assign behaviour.

**Why:** Feedback from **Participant A (Maddie)** highlighted that seat maps on other booking sites were confusing, especially on mobile. Our revised design uses colour-coded seats by cabin class, a sticky seat map panel, and a clear "Select Seat" button per passenger that activates the map. This directly addresses the pain point of families being unable to easily select adjacent seats (David O'Brien persona, User Story #2).

### 2. Autocomplete for Airport Search

**What changed:** Departure and destination inputs were changed from plain text fields to autocomplete fields that query the `/search-airports` endpoint.

**Why:** Typing full airport names or IATA codes is error-prone. The autocomplete shows both city-level options ("London — all airports") and specific airports ("London — Heathrow (LHR)"), reducing friction. This supports **Marcus Chen's** (business traveller) need for fast, frictionless booking.

### 3. Swap Button for Departure/Destination

**What changed:** A ⇄ swap button was added between departure and destination fields.

**Why:** A small quality-of-life feature for return trip bookings. Observed as a common pattern in competitor sites during UX research.

### 4. Connecting Flights Support

**What changed:** When no direct flights exist, the system now searches for connecting flights and displays them with layover information.

**Why:** This was identified as essential during product owner discussions. Maddie (Participant A) specifically mentioned the difficulty of booking multi-leg flights to Australia, wanting to compare stopovers and total travel time in one view.

### 5. Flight Rescheduling Feature
**What changed:**
A flight rescheduling feature was added to the booking management page, allowing passengers to select a new available flight date and pay any fare difference directly through the system.
**Why:**
During discussions around booking flexibility, it became clear that passengers needed a way to manage unexpected schedule changes without contacting airline staff. The updated design keeps the rescheduling process within a single workflow, reducing friction and supporting the job story of passengers wanting to independently change flights while clearly viewing any additional costs.

### 6. Complaint Submission and Management
**What changed:**
A complaint submission feature was added to the website, alongside a complaint management interface in the admin dashboard where staff can review and reply to passenger concerns.
**Why:**
Feedback from interviews and persona analysis highlighted the importance of accessible customer support. Passengers needed a clear way to report dissatisfaction with the website or airline service, while staff required a centralised system to manage complaints efficiently. This supports Priya Sharma’s workflow by reducing the need to switch between multiple systems when responding to customers.

### 7. Notification System for Passengers and Staff
**What changed:**
A notification system was introduced for both passengers and airline staff. Passengers now receive website notifications for events such as accepted or rejected information change requests, while staff receive operational updates related to flight status changes and customer requests.
**Why:**
Earlier wireframes relied heavily on manual checking and refresh behaviour, which increased the risk of missed updates. The revised notification system improves communication speed and visibility for both users and staff, supporting disruption management and helping passengers stay informed without repeatedly checking the system manually.

### 8. Flight Route Map Visualisation
**What changed:**
A visual flight route map was added to the booking and flight details pages, showing the departure airport, destination airport, and overall flight route.
**Why:**
Earlier wireframes displayed route information only as text, which made it harder for passengers to quickly understand longer or connecting journeys. The updated route map provides a clearer visual overview of the trip and helps users confirm they selected the correct route, especially for international and multi-leg travel.

### 9. Profile Information Management
**What changed:** 
The profile page was expanded to allow passengers to update their personal information and contact details directly through the website.
**Why:**
Initial wireframes treated profile information as mostly static, requiring passengers to contact support for changes. The updated design improves account management flexibility and supports the job story of users wanting to keep their personal and contact information accurate and up to date without relying on staff assistance.

### 10. Passenger Information and ID Change Requests
**What changed:**
A request system was added allowing passengers to submit requests to change personal booking information or identification details associated with a flight booking. Airline staff can then review, accept, or reject these requests from the admin dashboard.
**Why:**
During workflow reviews, it became clear that sensitive booking details such as passenger names or ID information should not be editable instantly without staff oversight. The request-based process improves security and accuracy while still giving passengers a convenient way to correct mistakes or update important travel information.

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
   - Reservation tracking by filter(date, user_id, status, etc.)
   - Flight availability & Changes(change flight status - cancel, delay, schedule). Filter the result(date, flight status, etc.)
   - Report Generation:  number of bookings per flight, the most popular routes, and peak booking times

4. **interact with users:**
   - accept/reject user's queries (request for change for passenger info)
   - reply the complaint from users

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

1. Home (`/`) — public home page renders `searchFlight.peb` with the hero and flight search form.
   - If the session user is admin, `/` instead renders `adminHome.peb` as the admin dashboard.
2. Search Flights (`POST /search-flights`) — processes the flight search and renders `flights.peb` with outbound and optional return results.
   - Autocomplete backend: `GET /search-airports?q=...`
3. Confirm Booking (`POST /book-flights`) — builds the booking summary, passenger form, and interactive seat maps in `confirmBooking.peb`.
4. Confirm Booking Submit (`POST /confirm-booking`) — stores a pending booking in session and redirects to `/payment`.
5. Payment (`GET /payment`) — displays `payment.peb` with the current payment total.
6. Payment Submit (`POST /payment`) — finalises the booking, creates the booking record, and redirects to `/payment-success?bookingId=X`.
7. Payment Success (`GET /payment-success`) — shows confirmation and booking next actions on `payment-success.peb`.
8. Profile (`GET /profile`) — shows active bookings, loyalty points, profile summary, and booking actions on `profile.peb`.
9. Profile Edit (`GET /profile/edit`, `POST /profile/edit`) — edit personal name/email and save changes.
10. Booking Detail (`GET /booking-detail?id=X`) — view full reservation details on `bookingDetail.peb`.
    - Cancel booking: `POST /cancel-booking`
    - Update passenger info: `GET /update-passenger-info?bookingId=X`
    - Update contact info: `GET /update-contact-info?bookingId=X`, `POST /update-contact-info`
    - Submit info-change request: `POST /submit-info-request`

### Reschedule Flow

1. Search reschedule flights (`GET /reschedule/flights?bookingId=X&departureDate=YYYY-MM-DD&returnDate=YYYY-MM-DD`) — re-run search for new flights and render `flights.peb` with reschedule flags.
2. Choose seats for reschedule (`POST /reschedule/select-seats`) — build the reschedule seat-selection page in `rescheduleSeats.peb`.
3. Confirm reschedule (`POST /reschedule/confirm`) — if ticket difference is positive, redirect to `/payment?totalPrice=...&reschedule=true`; if free, execute the reschedule and redirect to `/booking-detail?id=X&rescheduled=true`.

### Complaint Flow

1. User complaint page (`GET /complaint`) — render `complaint.peb` to submit and view user complaints.
2. Submit complaint (`POST /complaint`) — save the complaint and re-render `complaint.peb` with feedback.

### Auth Flow

1. Login (`GET /login`, `POST /login`) — email and password login, then redirect back to the referring page or `/profile`.
2. Register (`GET /register`, `POST /register`) — full name, email, password registration, then redirect to `/login`.
3. Forgot Password (`GET /forgot-password`, `POST /forgot-password`) — enter email to request a password reset OTC.
4. Reset Password (`POST /reset-password`) — submit OTC and new password to restore account access.
5. Logout (`GET /logout`) — clear session and redirect to `/`.

### Admin Flow

1. Admin dashboard (`GET /`) — admin users see `adminHome.peb`, including:
   - reservation tracking filters
   - recent bookings
   - recent cancellations
   - upcoming flights
   - user counts
   - pending change requests
   - charts and route analytics
2. Admin change-request review (`GET /admin/pending-requests`) — render `adminRequests.peb`.
3. Handle request (`POST /admin/handle-request`) — approve or reject user information change requests.
4. Chart endpoints:
   - `GET /admin/chart/bookings-over-time`
   - `GET /admin/chart/booking-status`
   - `GET /admin/chart/busiest-routes`
   These return PNG charts generated server-side.
5. Admin flight status update (`POST /admin/update-flight-status`) — update flight status from the dashboard.
6. Admin flight table fragment (`GET /admin/flights-fragment`) — AJAX endpoint for paginated flight tracking.
7. Admin complaints (`GET /admin/complaints`) — render `adminComplaints.peb` for support staff responses.
8. Admin complaint reply (`POST /admin/complaints/reply`) — send reply to a user complaint.