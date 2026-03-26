# Test Results

This page tracks the results of testing performed throughout the project.

---

## Manual Testing Results

### Booking Flow

| Test | Date | Result | Notes |
|---|---|---|---|
| One-way flight search | Week 2 | Pass | Direct flights returned correctly |
| Round-trip flight search | Week 2 | Pass | Both outbound and return sections display |
| Connecting flights | Week 3 | Pass | Shows layover info when no direct flights available |
| Seat selection | Week 3 | Pass | Interactive map assigns seats correctly |
| Duplicate seat prevention | Week 3 | Pass | Cannot assign same seat to two passengers |
| Booking confirmation | Week 3 | Pass | Booking created, appears in profile |
| Edit booking | Week 4 | Pass | Passenger details update correctly |
| Cancel booking | Week 4 | Pass | Status changes to cancelled, removed from active list |

### Authentication Flow

| Test | Date | Result | Notes |
|---|---|---|---|
| Registration | Week 2 | Pass | New user created, redirects to login |
| Duplicate email registration | Week 2 | Pass | Shows error message |
| Login with valid credentials | Week 2 | Pass | Session created, redirects correctly |
| Login with invalid credentials | Week 2 | Pass | Error message displayed |
| Password reset (OTC) | Week 2 | Pass | Code sent via email, reset works |
| Expired OTC | Week 2 | Pass | Rejected after 5 minutes |
| Logout | Week 2 | Pass | Session cleared |
| Login redirect | Week 3 | Pass | Returns to referring page after login |

### Admin Dashboard

| Test | Date | Result | Notes |
|---|---|---|---|
| Admin sees dashboard on `/` | Week 4 | Pass | Regular users still see booking page |
| Bookings over time chart | Week 4 | Pass | PNG renders with correct data |
| Booking status pie chart | Week 4 | Pass | Shows confirmed/cancelled breakdown |
| Busiest routes bar chart | Week 4 | Pass | Top routes displayed |
| Recent bookings table | Week 4 | Pass | Correct data, search bar works |
| Cancellations table | Week 4 | Pass | Only cancelled bookings shown |
| Upcoming flights table | Week 4 | Pass | Future flights in date order |
| Non-admin chart access | Week 4 | Pass | Redirects to `/` |
| Total users stat | Week 4 | Pass | Correct count displayed |

### Security

| Test | Date | Result | Notes |
|---|---|---|---|
| SQL injection in search | Week 3 | Pass | Parameterised queries prevent injection |
| Access `/profile` without login | Week 2 | Pass | Redirects to login |
| Access `/admin/chart/*` as regular user | Week 4 | Pass | Redirects to `/` |
| Cancel another user's booking | Week 4 | Pass | Fails — user_id check prevents it |
| Password stored as hash | Week 2 | Pass | Verified in database — only bcrypt hashes |

### Responsive Layout

| Viewport | Date | Result | Notes |
|---|---|---|---|
| Desktop (1200px+) | Week 3 | Pass | Full two-column layout |
| Tablet (768px) | Week 3 | Pass | Single column, readable |
| Mobile (375px) | Week 3 | Pass | All content stacks, seat map scrollable |

---

## Automated Test Results

All automated tests are run via `./gradlew test` and enforced through a GitHub Actions CI/CD pipeline on every push and pull request to `main`.

### Test Suite Summary

| Test File | Tests | Status |
|---|---|---|
| **RoutingTest.kt** | 18 | All Pass |
| **SecurityTest.kt** | 11 | All Pass |
| **OTCTest.kt** | 9 | All Pass |
| **UtilsTest.kt** | 11 | All Pass |
| **AdminDAOTest.kt** | 17 | All Pass |
| **UserDAOTest.kt** | 13 | All Pass |
| **Total** | **79** | **All Pass** |

### RoutingTest — 18 tests

| Test | Result |
|---|---|
| Home page loads | Pass |
| Home page has branding ("EAJO Air") | Pass |
| Login page loads | Pass |
| Register page loads | Pass |
| Forgot password page loads | Pass |
| Bad login shows error message | Pass |
| Logout redirects to home | Pass |
| Profile requires login | Pass |
| Confirm booking requires login | Pass |
| Cancel booking requires login | Pass |
| Edit booking requires login | Pass |
| Update booking requires login | Pass |
| Airport search needs 2+ characters | Pass |
| Airport search finds "London" | Pass |
| Empty flight search redirects home | Pass |
| Non-admin can't see bookings chart | Pass |
| Non-admin can't see status chart | Pass |
| Non-admin can't see routes chart | Pass |

### SecurityTest — 11 tests

| Test | Result |
|---|---|
| Hash doesn't equal plain text | Pass |
| Same input produces different hashes (salting) | Pass |
| Correct password verifies | Pass |
| Wrong password doesn't verify | Pass |
| Password check is case sensitive | Pass |
| Valid password accepted | Pass |
| Password under 8 chars rejected | Pass |
| Password exactly 8 chars accepted | Pass |
| Password without uppercase rejected | Pass |
| Password without lowercase rejected | Pass |
| Password without digit rejected | Pass |

### OTCTest — 9 tests

| Test | Result |
|---|---|
| Generated code is 6 digits | Pass |
| Generated code is numeric only | Pass |
| New code overwrites previous | Pass |
| Correct code verifies | Pass |
| Wrong code doesn't verify | Pass |
| Unknown email doesn't verify | Pass |
| Code consumed after first use | Pass |
| Different emails get different codes | Pass |
| Can't use another email's code | Pass |

### UtilsTest — 11 tests

| Test | Result |
|---|---|
| formatDuration hours only (120m → "2h") | Pass |
| formatDuration hours and minutes (150m → "2h 30m") | Pass |
| formatDuration minutes only (45m → "0h 45m") | Pass |
| formatDuration zero (0m → "0h") | Pass |
| formatDuration one minute (1m → "0h 1m") | Pass |
| formatDuration long flight (865m → "14h 25m") | Pass |
| flightToMap contains all expected keys | Pass |
| flightToMap values are correct | Pass |
| flightToMap handles overnight flights | Pass |
| connectingFlightToMap contains all expected keys | Pass |
| connectingFlightToMap values are correct | Pass |

### AdminDAOTest — 17 tests

| Test | Result |
|---|---|
| Total users is non-negative | Pass |
| Bookings by date returns a list | Pass |
| Bookings by date has date/count/revenue keys | Pass |
| Bookings by date sorted ascending | Pass |
| Booking status counts returns a list | Pass |
| Booking status counts has status/count keys | Pass |
| Booking status counts are positive | Pass |
| Recent bookings respects limit | Pass |
| Recent bookings has expected keys | Pass |
| Recent cancellations returns list | Pass |
| Recent cancellations respects limit | Pass |
| Upcoming flights returns list | Pass |
| Upcoming flights respects limit | Pass |
| Upcoming flights has expected keys | Pass |
| Busiest routes returns list | Pass |
| Busiest routes respects limit | Pass |
| Busiest routes sorted descending | Pass |

### UserDAOTest — 13 tests

| Test | Result |
|---|---|
| Email exists for registered user | Pass |
| Email doesn't exist for unknown user | Pass |
| Email exists handles case variation | Pass |
| Login with nonexistent email fails | Pass |
| Login with empty email fails | Pass |
| Login with empty password fails | Pass |
| getUserID returns positive for registered user | Pass |
| getUserID returns -1 for unknown user | Pass |
| getBookings returns empty for invalid user | Pass |
| cancelBooking returns false for invalid ID | Pass |
| Register with duplicate email fails | Pass |
| Register with weak password fails | Pass |

---

## CI/CD Pipeline

Tests are automatically run on every push and pull request to `main` via GitHub Actions:

- **Workflow:** `.github/workflows/test.yml`
- **Runner:** Ubuntu latest with Java 21 (Temurin)
- **Command:** `./gradlew test`
- **Branch protection:** PRs to `main` require all tests to pass before merging

---

## Known Issues

| Issue | Severity | Status |
|---|---|---|
| OTC codes stored in memory (lost on server restart) | Medium | Known limitation — documented |
| No connection pooling (fresh connection per DB call) | Low | Acceptable for project scale |
| Seat map can be slow for large aircraft on first load (seat generation) | Low | Acceptable |
