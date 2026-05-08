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

### Test Summary
<img width="1245" height="893" alt="Screenshot 2026-05-08 at 16 52 28" src="https://github.com/user-attachments/assets/40dfaf13-a4c6-4650-b97e-486cf2bb2220" />


<img width="2524" height="974" alt="Screenshot 2026-05-08 162917" src="https://github.com/user-attachments/assets/4c994866-2a55-4569-a69c-5dfc467ee694" />

Tests are automatically run on every push and pull request to main via GitHub Actions.

- Workflow: .github/workflows/test.yml
- Runner: Ubuntu latest with Java 21 
- Command: ./gradlew test
- PRs to main require all tests to pass before merging

