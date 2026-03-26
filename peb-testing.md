# Pebble Template Testing

This page documents the manual and visual testing performed on the frontend templates.

---

## Testing Approach

Pebble templates are server-side rendered, so they are primarily tested through:

1. **Manual browser testing** — loading each page and checking layout, data display, and interactions
2. **Edge case testing** — testing with empty data, missing fields, and boundary values
3. **Responsive testing** — checking layout at different viewport widths (mobile, tablet, desktop)
4. **Cross-browser testing** — verifying in Chrome, Firefox, and Safari

---

## Test Cases by Page

### booking.peb (Home Page)

| Test | Expected | Status |
|---|---|---|
| Page loads without login | Booking form displayed, Login button in navbar | Pass |
| Page loads with login | Booking form displayed, Profile button in navbar | Pass |
| Trip type toggle | Switching to round trip shows return date; one-way hides it | Pass |
| Airport autocomplete | Typing 2+ characters shows suggestions from `/search-airports` | Pass |
| Swap button | Departure and destination values swap correctly | Pass |
| Departure date minimum | Cannot select a date in the past | Pass |
| Return date minimum | Cannot select a date before departure date | Pass |
| Submit with missing fields | Redirects back to home (server-side null check) | Pass |
| Admin user visits `/` | Admin dashboard shown instead of booking form | Pass |

### login.peb

| Test | Expected | Status |
|---|---|---|
| Valid login | Redirects to profile (or referrer page) | Pass |
| Invalid credentials | Error message "Invalid email or password" shown | Pass |
| Redirect after login | User returns to the page they were on before clicking Login | Pass |
| Redirect sanitisation | Login from forgot-password/reset/register redirects to /profile instead | Pass |

### register.peb

| Test | Expected | Status |
|---|---|---|
| Valid registration | Redirects to login page | Pass |
| Duplicate email | Error message "Registration failed" shown | Pass |
| Weak password | Registration fails (password validation in UserDAO) | Pass |
| Empty required fields | Registration fails gracefully | Pass |

### flights.peb

| Test | Expected | Status |
|---|---|---|
| Direct flights found | Flight cards displayed with times, prices, radio buttons | Pass |
| No direct flights | Connecting flights section shown with layover info | Pass |
| No flights at all | Empty results (no crash) | Pass |
| Round trip search | Both outbound and return sections displayed | Pass |
| Select and book | Selected flight IDs submitted to `/book-flights` | Pass |

### confirmBooking.peb

| Test | Expected | Status |
|---|---|---|
| Flight summary displayed | Outbound (and optional return) flight details shown | Pass |
| Passenger forms rendered | Correct number of adult/child fieldsets | Pass |
| Seat map loads | All cabins and decks rendered with correct colours | Pass |
| Select seat | Clicking available seat assigns it to active passenger | Pass |
| Occupied seat | Cannot select occupied seats (disabled) | Pass |
| Duplicate seat prevention | Cannot assign same seat to multiple passengers | Pass |
| Submit booking | Creates booking and redirects to profile | Pass |
| Not logged in | Redirects to login | Pass |

### profile.peb

| Test | Expected | Status |
|---|---|---|
| Bookings displayed | All active bookings shown with flight details | Pass |
| No bookings | Empty list (no crash) | Pass |
| Edit booking link | Navigates to edit page for that booking | Pass |
| Not logged in | Redirects to login | Pass |

### editBooking.peb

| Test | Expected | Status |
|---|---|---|
| Booking details shown | Correct booking info and passengers displayed | Pass |
| Save changes | Passenger details updated, redirects to profile | Pass |
| Cancel booking | Status set to cancelled, redirects to profile | Pass |
| Invalid booking ID | Redirects to profile | Pass |

### adminHome.peb

| Test | Expected | Status |
|---|---|---|
| Charts render | All three chart images load from `/admin/chart/*` endpoints | Pass |
| Total users displayed | Correct count shown | Pass |
| Recent bookings table | Bookings listed with correct data | Pass |
| Search/filter bar | Typing filters table rows client-side | Pass |
| Cancellations table | Only cancelled bookings shown | Pass |
| Upcoming flights table | Future flights listed in date order | Pass |
| Non-admin access | `/admin/chart/*` routes redirect to `/` | Pass |

---

## Responsive Breakpoints Tested

| Width | Layout |
|---|---|
| 1200px+ | Full two-column layout |
| 1000px | Grid collapses to single column |
| 768px | Navbar padding reduced, hero text scales down |
| 375px (mobile) | All content stacks vertically, seat map scrollable |
