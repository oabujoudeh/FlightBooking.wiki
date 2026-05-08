# Test Plan

This outlines the testing strategy for the project.

---

## Testing Approach

We use a combination of:

1. Unit tests — testing individual DAO functions and utility methods in isolation
2. Integration tests — testing routes with the Ktor test framework to verify end-to-end behaviour
3. Manual testing — browser-based testing for UI, layout, and user flows
4. Security testing — verifying input validation, authentication, and authorisation

---

## Unit Test Scope

### DAO Layer

| DAO | Functions to Test | Priority |
|---|---|---|
| UserDAO | emailExists, register, loginUser, resetPassword, confirmResetPassword, getUserID, getBookings, cancelBooking, createBooking | High |
| FlightDAO | getAvailableFlights, searchFlights, searchConnectingFlights, getFlightOverview | High |
| SeatDAO | getOrGenerateSeats (generation and retrieval) | Medium |
| AirportDAO | searchAirport, getLabel | Medium |
| AdminDAO | getTotalUsers, getAllBookingsGroupedByDate, getBookingStatusCounts, getRecentBookings, getRecentCancellations, getUpcomingFlights, getBusiestRoutes | Medium |

### Utility Functions

| Module | Functions | Priority |
|---|---|---|
| Security | hashPassword, verifyPassword, isPasswordValid | High |
| OTC | generateAndSave, verify (including expiry) | High |
| Utils | formatDuration, flightToMap, connectingFlightToMap | Low |

---

## Integration Test Scope

### Route Tests

| Route | Test Cases |
|---|---|
| GET / | Returns booking page for regular users; admin dashboard for admins |
| POST /login | Valid login sets session; invalid shows error; redirect works |
| POST /register | Valid registration succeeds; duplicate email fails; weak password fails |
| POST /search-flights | Returns flights for valid route; empty for invalid; connecting flights when no direct |
| GET /search-airports | Returns matches for valid query; empty for short query |
| POST /confirm-booking | Requires login; creates booking with correct data |
| POST /cancel-booking | Requires login; only cancels the user's own bookings |
| GET /admin/chart/* | Requires admin; returns PNG content type; non-admin is redirected |

---

## Security Test Cases

| Category | Test | Expected |
|---|---|---|
| SQL injection | Pass SQL in search fields | Parameterised queries prevent injection |
| XSS | Submit script tags in form fields | Pebble auto-escapes output |
| Auth bypass | Access /profile without login | Redirects to /login |
| Admin bypass | Access /admin/chart/* without admin account | Redirects to / |
| Booking ownership | Cancel another user's booking | Fails due to user_id check |
| Password storage | Check database for plain text passwords | Only BCrypt hashes stored |
| Session expiry | Wait over 1 hour and access a protected route | Session expired, redirects to login |

---

## Manual Test Checklist

### Complete Booking Flow
- [ ] Search for a one-way flight
- [ ] Search for a round-trip flight
- [ ] View connecting flights when no direct routes exist
- [ ] Select a flight and proceed to booking
- [ ] Select seats for all passengers
- [ ] Confirm booking and verify it appears in profile
- [ ] Edit booking (change passenger details)
- [ ] Cancel booking and verify status change

### Auth Flow
- [ ] Register a new account
- [ ] Login with valid credentials
- [ ] Login with invalid credentials (error shown)
- [ ] Forgot password, receive OTC, reset password
- [ ] Logout clears session

### Admin Flow
- [ ] Login as admin and see the admin dashboard
- [ ] All three charts render correctly
- [ ] Recent bookings table is populated
- [ ] Search bar filters bookings
- [ ] Cancellations table shows only cancelled bookings
- [ ] Upcoming flights table shows future flights

### Responsive and Accessibility
- [ ] All pages usable at 375px width (mobile)
- [ ] All pages usable at 768px width (tablet)
- [ ] Tab navigation works on all forms
- [ ] Focus states visible on all interactive elements
- [ ] No WCAG Level A errors

---

## CI/CD — Continuous Integration

Tests run automatically using GitHub Actions. The workflow at `.github/workflows/test.yml` runs `./gradlew test` on every push to main and every pull request targeting main.

The pipeline uses Ubuntu with Java 21 (Temurin distribution). This means no broken code can reach the main branch without tests passing first.

---

## Test Tools

| Tool | Purpose |
|---|---|
| Kotlin Test (kotlin.test) | Test runner and assertions |
| Ktor Test Host | Integration testing of routes without starting a real server |
| GitHub Actions | Runs tests automatically on push and pull request |
| Browser DevTools | Responsive testing |
| WAVE / axe | WCAG accessibility checking |
