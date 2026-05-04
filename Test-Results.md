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
| Admin sees dashboard on / | Week 4 | Pass | Regular users still see booking page |
| Bookings over time chart | Week 4 | Pass | PNG renders with correct data |
| Booking status pie chart | Week 4 | Pass | Shows confirmed/cancelled breakdown |
| Busiest routes bar chart | Week 4 | Pass | Top routes displayed |
| Recent bookings table | Week 4 | Pass | Correct data, search bar works |
| Cancellations table | Week 4 | Pass | Only cancelled bookings shown |
| Upcoming flights table | Week 4 | Pass | Future flights in date order |
| Non-admin chart access | Week 4 | Pass | Redirects to / |
| Total users stat | Week 4 | Pass | Correct count displayed |

### Security

| Test | Date | Result | Notes |
|---|---|---|---|
| Access /profile without login | Week 2 | Pass | Redirects to login |
| Access /admin/chart/* as regular user | Week 4 | Pass | Redirects to / |
| Cancel another user's booking | Week 4 | Pass | Fails — user_id check prevents it |
| Password stored as hash | Week 2 | Pass | Verified in database — only BCrypt hashes |

### Responsive Layout

| Viewport | Date | Result | Notes |
|---|---|---|---|
| Desktop (1200px+) | Week 3 | Pass | Full two-column layout |
| Tablet (768px) | Week 3 | Pass | Single column, readable |
| Mobile (375px) | Week 3 | Pass | All content stacks, seat map scrollable |

---

## Automated Test Results

All automated tests are run via ./gradlew test and enforced through a GitHub Actions CI/CD pipeline on every push and pull request to main.

### Test Suite Summary

| Test File | Tests | Status |
|---|---|---|
| RoutingTest.kt | 18 | All Pass |
| SecurityTest.kt | 12 | All Pass |
| OTCTest.kt | 9 | All Pass |
| UtilsTest.kt | 11 | All Pass |
| AdminDAOTest.kt | 17 | All Pass |
| UserDAOTest.kt | 12 | All Pass |
| Total | 79 | All Pass |

### RoutingTest — 18 tests
<img width="1168" height="890" alt="Screenshot 2026-05-04 at 22 07 41" src="https://github.com/user-attachments/assets/20a7313a-91ac-42db-9410-f72278934d97" />

---

### SecurityTest — 12 tests
<img width="1214" height="782" alt="Screenshot 2026-05-04 at 22 07 18" src="https://github.com/user-attachments/assets/c6c5a7d7-37d4-465a-9477-932dfad97afc" />

---

### OTCTest — 9 tests
<img width="1156" height="704" alt="Screenshot 2026-05-04 at 22 06 56" src="https://github.com/user-attachments/assets/6fb84cb7-4bc0-4429-8b7e-ac4fab78caff" />

---

### UtilsTest — 11 tests
<img width="1161" height="767" alt="Screenshot 2026-05-04 at 22 05 52" src="https://github.com/user-attachments/assets/c139da9f-c0f6-4691-bfd2-2588aaf18dae" />

---

### AdminDAOTest — 17 tests
<img width="1142" height="928" alt="Screenshot 2026-05-04 at 22 05 35" src="https://github.com/user-attachments/assets/e79d33ab-5934-479e-aecf-3fcab0eee70a" />

---

### UserDAOTest — 12 tests
<img width="1223" height="848" alt="Screenshot 2026-05-04 at 22 05 01" src="https://github.com/user-attachments/assets/111fd54d-8f16-42e0-a70b-7c74f3439f52" />

---

## CI/CD Pipeline
<img width="631" height="536" alt="Screenshot 2026-05-04 at 21 56 08" src="https://github.com/user-attachments/assets/654e61b8-b8d9-460e-b37d-56dae811146b" />

Tests are automatically run on every push and pull request to main via GitHub Actions.

- Workflow: .github/workflows/test.yml
- Runner: Ubuntu latest with Java 21 
- Command: ./gradlew test
- PRs to main require all tests to pass before merging

