# Testing

This page covers both the automated tests written in Kotlin and the manual browser testing done on the frontend templates.

---

## Automated Tests

The automated tests live in src/test/kotlin/ and are run with Gradle. They cover the backend logic — security, routing, data access, and utility functions. There are seven test files in total.

### SecurityTest

Tests the password hashing and validation logic in Security.kt.

| Test | What it checks |
|---|---|
| Hash is not plain text | The hashed password is different from the original |
| Different hash each time | The same password produces a different hash on each run (BCrypt salting) |
| Correct password verifies | Right password matches the stored hash |
| Wrong password fails | Incorrect password does not match |
| Case sensitive | Lowercase version of a password does not match the uppercase original |
| Valid password accepted | A password meeting the rules passes validation |
| Too short rejected | Passwords under 8 characters are rejected |
| Exactly 8 chars accepted | 8-character password is the minimum and is accepted |
| No uppercase rejected | Password with no uppercase letter fails |
| No lowercase rejected | Password with no lowercase letter fails |
| No digit rejected | Password with no number fails |
| Empty password rejected | Empty string is rejected |

### OTCTest

Tests the one-time code system used for password resets in OTC.kt.

| Test | What it checks |
|---|---|
| Code is 6 digits | Generated code is always 6 characters long |
| Code is numeric | Code only contains digits |
| New code replaces old one | Generating a second code for the same email makes the first one invalid |
| Correct code verifies | The code that was generated passes verification |
| Wrong code fails | A made-up code does not pass |
| Unknown email fails | An email with no code stored returns false |
| Code consumed after use | A code cannot be used twice |
| Different emails get different codes | Each email only works with its own code |
| Cannot use another email's code | User A's code does not work for user B |

### RoutingTest

Tests the HTTP routes in Routing.kt using Ktor's test application.

| Test | What it checks |
|---|---|
| Home page loads | GET / returns 200 |
| Branding present | Home page body contains "EAJO Air" |
| Login page loads | GET /login returns 200 |
| Register page loads | GET /register returns 200 |
| Forgot password page loads | GET /forgot-password returns 200 |
| Bad login shows error | POST /login with wrong credentials stays on the login page and shows an error message |
| Logout redirects home | GET /logout redirects to / |
| Profile requires login | GET /profile without a session redirects to /login |
| Confirm booking requires login | POST /confirm-booking without a session redirects to /login |
| Cancel booking requires login | POST /cancel-booking without a session redirects to /login |
| Edit booking requires login | GET /edit-booking without a session redirects to /login |
| Update booking requires login | POST /update-booking without a session redirects to /login |
| Airport search needs 2 chars | GET /search-airports?q=L returns an empty array |
| Airport search works | GET /search-airports?q=London returns results containing London |
| Empty flight search redirects | POST /search-flights with no params redirects back to home |
| Admin chart blocked for non-admins | /admin/chart/bookings-over-time redirects to / |
| Admin status chart blocked | /admin/chart/booking-status redirects to / |
| Admin routes chart blocked | /admin/chart/busiest-routes redirects to / |
| Complaint page requires login | GET /complaint without a session redirects to /login |
| Submit complaint requires login | POST /complaint without a session redirects to /login |
| Admin complaints page requires admin | GET /admin/complaints without admin redirects to / |
| Admin complaints reply requires admin | POST /admin/complaints/reply without admin redirects to / |
| Payment page loads | GET /payment returns 200 |
| Payment success page loads | GET /payment-success returns 200 |

### UserDAOTest

Tests the user data access functions in UserDAO.kt.

| Test | What it checks |
|---|---|
| Email exists for real user | Known email returns true |
| Email does not exist for unknown | Made-up email returns false |
| Case sensitivity | Lookup with different case does not crash |
| Login with unknown email fails | Returns failure and not admin |
| Login with empty email fails | Empty string is rejected |
| Login with empty password fails | Empty string is rejected |
| getUserID for real user | Returns a positive integer |
| getUserID for unknown user | Returns -1 |
| Bookings for invalid user ID | Returns an empty list |
| Cancel invalid booking | Returns false, does not crash |
| Register with duplicate email | Returns false |
| Register with weak password | Returns false |

### AdminDAOTest

Tests the admin dashboard data queries in AdminDAO.kt.

| Test | What it checks |
|---|---|
| Total users is non-negative | Count is 0 or above |
| Bookings by date returns a list | Result is not null |
| Bookings by date has correct keys | Each entry has date, count, and revenue |
| Bookings by date sorted ascending | Dates go from oldest to newest |
| Status counts returns a list | Result is not null |
| Status counts has correct keys | Each entry has status and count |
| Status counts are positive | Every status in the result has at least one booking |
| Recent bookings respects limit | Asking for 5 never returns more than 5 |
| Recent bookings has correct keys | Each entry has bookingId, bookingDate, totalPrice, status, contactEmail |
| Recent cancellations returns a list | Result is not null |
| Recent cancellations respects limit | Limit parameter is followed |
| Upcoming flights returns a list | Result is not null |
| Upcoming flights respects limit | Limit parameter is followed |
| Upcoming flights has correct keys | Each entry has flightId, flightDate, status, flightNumber, departureCity, arrivalCity |
| Busiest routes returns a list | Result is not null |
| Busiest routes respects limit | Asking for top 3 never returns more than 3 |
| Busiest routes sorted descending | Highest booking count is first |

### UtilsTest

Tests the helper functions in Utils.kt.

| Test | What it checks |
|---|---|
| Hours only | 120 minutes formats as "2h" |
| Hours and minutes | 150 minutes formats as "2h 30m" |
| Minutes only | 45 minutes formats as "0h 45m" |
| Zero | 0 minutes formats as "0h" |
| One minute | 1 minute formats as "0h 1m" |
| Long flight | 865 minutes formats as "14h 25m" |
| flightToMap has all expected keys | Map contains all required fields for templates |
| flightToMap values are correct | Individual fields match the source flight object |
| flightToMap overnight flag | arrivalDayOffset is passed through correctly |
| connectingFlightToMap has all keys | Map contains all fields for both legs plus layover and pricing |
| connectingFlightToMap pricing | Economy prices add up correctly; null in either leg makes the combined price null |

### ComplaintDAOTest

Tests the complaint data access functions in ComplaintDAO.kt.

| Test | What it checks |
|---|---|
| Submit complaint returns true | Valid userId and content inserts successfully |
| Submit complaint with invalid user | A userId that does not exist returns false |
| getComplaintsForUser returns list | A user with complaints gets a non-null result |
| getComplaintsForUser returns empty for unknown user | A userId with no complaints returns an empty list |
| getComplaintsForUser has expected keys | Each entry has complaintId, content, status, reply, createdAt |
| New complaint has pending status | A freshly submitted complaint has status "pending" |
| getAllComplaints returns list | Result is not null |
| getAllComplaints has expected keys | Each entry has complaintId, content, status, reply, createdAt, userEmail |
| replyToComplaint returns true | Valid complaintId and reply text updates successfully |
| replyToComplaint sets status to resolved | After reply, status is "resolved" not "pending" |
| replyToComplaint with invalid ID returns false | A complaintId that does not exist returns false |

---

## Manual Template Testing

These tests were done by hand in the browser, checking layout, data display, and interactions on each page.

### searchFlight.peb (Home Page)

| Test | Expected | Status |
|---|---|---|
| Page loads without login | Booking form shown, Login in navbar | Pass |
| Page loads with login | Booking form shown, Profile and Complaint in navbar | Pass |
| Trip type toggle | Switching to return shows return date, one-way hides it | Pass |
| Airport autocomplete | Typing 2+ characters shows suggestions | Pass |
| Swap button | Departure and destination values swap | Pass |
| Departure date minimum | Cannot pick a past date | Pass |
| Return date minimum | Cannot pick a date before departure | Pass |
| Submit with missing fields | Redirects back to home | Pass |
| Admin visits / | Admin dashboard shown instead | Pass |

### login.peb

| Test | Expected | Status |
|---|---|---|
| Valid login | Redirects to profile or referrer page | Pass |
| Invalid credentials | Error message shown | Pass |
| Redirect after login | User returns to the page they were on | Pass |
| Redirect sanitisation | Login from reset or register pages goes to profile | Pass |

### register.peb

| Test | Expected | Status |
|---|---|---|
| Valid registration | Redirects to login | Pass |
| Duplicate email | Error message shown | Pass |
| Weak password | Registration fails | Pass |
| Empty required fields | Registration fails gracefully | Pass |

### flights.peb

| Test | Expected | Status |
|---|---|---|
| Direct flights found | Flight cards shown with times and prices | Pass |
| No direct flights | Connecting flights section shown | Pass |
| No flights at all | Empty results, no crash | Pass |
| Round trip search | Outbound and return sections both shown | Pass |
| Select and book | Selected flight IDs submitted correctly | Pass |

### confirmBooking.peb

| Test | Expected | Status |
|---|---|---|
| Flight summary shown | Outbound and optional return details displayed | Pass |
| Passenger forms rendered | Correct number of adult and child sections | Pass |
| Seat map loads | All cabins rendered with correct colours | Pass |
| Select a seat | Clicking a seat assigns it to the active passenger | Pass |
| Occupied seat | Cannot select occupied seats | Pass |
| Duplicate seat prevention | Cannot assign the same seat to two passengers | Pass |
| Submit booking | Creates booking and redirects to profile | Pass |
| Not logged in | Redirects to login | Pass |

### profile.peb

| Test | Expected | Status |
|---|---|---|
| Bookings shown | All active bookings listed with flight details | Pass |
| No bookings | Empty list, no crash | Pass |
| Edit booking link | Goes to the edit page for that booking | Pass |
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
| Charts render | All three chart images load | Pass |
| Total users shown | Correct count displayed | Pass |
| Recent bookings table | Bookings listed with correct data | Pass |
| Search bar filters table | Typing filters rows client-side | Pass |
| Cancellations table | Only cancelled bookings shown | Pass |
| Upcoming flights table | Future flights listed in date order | Pass |
| Non-admin access blocked | Admin chart routes redirect to / | Pass |
| Complaints button visible | Complaints button shown in header row | Pass |
| Complaints button navigates correctly | Clicking it opens the admin complaints page | Pass |

### complaint.peb

| Test | Expected | Status |
|---|---|---|
| Page requires login | Not logged in redirects to /login | Pass |
| Page loads when logged in | Complaint form displayed | Pass |
| Complaint link in navbar | Visible when logged in, not when logged out | Pass |
| Submit empty form | Error message shown | Pass |
| Submit valid complaint | Success message shown, complaint appears in history below | Pass |
| History shows pending badge | Newly submitted complaint shows pending status | Pass |
| History shows reply | When admin has replied, reply text is visible below complaint | Pass |
| History shows resolved badge | Replied complaint shows resolved status | Pass |
| No history | If no previous complaints, empty state message shown | Pass |

### admin_complaints.peb

| Test | Expected | Status |
|---|---|---|
| Page requires admin | Non-admin redirected to / | Pass |
| Complaints listed | All submitted complaints visible with user email | Pass |
| Pending complaint shows reply form | Textarea and Send Reply button visible | Pass |
| Resolved complaint shows no form | Reply form not shown after reply sent | Pass |
| Resolved complaint shows reply text | Admin reply visible in the resolved row | Pass |
| Send reply updates status | After submitting reply, status badge changes to resolved | Pass |
| No complaints | Empty state shown with no crash | Pass |

### payment.peb

| Test | Expected | Status |
|---|---|---|
| Page loads after booking confirmation | Total price displayed correctly | Pass |
| Submit payment | Redirects to payment success page | Pass |
| Booking created after payment | Booking appears in user profile after success | Pass |

### payment-success.peb

| Test | Expected | Status |
|---|---|---|
| Page loads after payment | Confirmation message displayed | Pass |
| Link to profile works | User can navigate to profile to see new booking | Pass |

### reschedule_seats.peb

| Test | Expected | Status |
|---|---|---|
| Page loads for valid booking | Seat map and passenger list shown | Pass |
| Passenger names pre-filled | Names from original booking appear in form | Pass |
| Price difference shown | Extra charge displayed if new flight is more expensive | Pass |
| Free reschedule shown | Free label shown if new flight is same price or cheaper | Pass |
| Seat selection works | Seats can be assigned to each passenger | Pass |
| Submit redirects to payment if extra charge | Payment page shown when surcharge applies | Pass |
| Submit completes immediately if free | Booking updated without going to payment | Pass |

### admin_requests.peb

| Test | Expected | Status |
|---|---|---|
| Pending requests listed | All pending info change requests shown | Pass |
| Approve button updates request | Request removed from list after approval | Pass |
| Reject button removes request | Request removed from list after rejection | Pass |
| No pending requests | Empty state shown with no crash | Pass |

### update_info.peb

| Test | Expected | Status |
|---|---|---|
| Page loads for valid booking | Booking ID shown, name and ID fields present | Pass |
| Submit request | Redirects to profile with success message | Pass |
| Invalid booking ID | Redirects to profile | Pass |

---

## Responsive Testing

| Width | Layout |
|---|---|
| 1200px+ | Full two-column layout |
| 1000px | Grid collapses to single column |
| 768px | Navbar padding reduced, hero text scales down |
| 375px (mobile) | All content stacks vertically, seat map scrollable |
