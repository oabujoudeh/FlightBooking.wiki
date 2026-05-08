# Pebble Templates

All frontend pages are rendered server-side using Pebble templates. The template files live in src/main/resources/templates/ and use the .peb extension.

---

## Template Hierarchy

Every page extends base.peb, which holds the shared HTML structure that all pages use. The exceptions are the password pages, which are standalone.

```
base.peb — global layout wrapper used by all pages.
searchFlight.peb — home / flight search page.
flights.peb — search results page showing outbound and optional return flights.
confirmBooking.peb — booking confirmation page with passenger details and seat selection.
payment.peb — payment entry page.
payment-success.peb — payment confirmation page.
profile.peb — user profile page with active bookings and loyalty points.
bookingDetail.peb — booking detail page for reservation review, cancellation, and updates.
editProfile.peb — edit account profile page.
updateInfo.peb — passenger information change request page.
updateContact.peb — booking contact information update page.
complaint.peb — user complaint submission and history page.
login.peb — login page.
register.peb — registration page.
forgotPwd.peb — forgot password request page.
reset-password.peb — password reset page.
adminHome.peb — admin dashboard homepage.
adminRequests.peb — admin pending change request review page.
adminComplaints.peb — admin complaint management and reply page.
rescheduleSeats.peb — reschedule seat selection page.


---

Updated .peb Page List (Current Code)

The following list is based on the actual .peb templates and current routing in the repository.

**base.peb — Master Layout**

Shared wrapper used by every page. Contains the navbar, skip-to-content link, and the main content landmark. Child pages fill in:

title — page title
head — extra head content
content — main body
When logged in, the navbar shows Profile and Complaint links. When not logged in, it shows Login instead.



**searchFlight.peb — Home Page**

Landing page with hero branding and the flight booking form. Lets users choose:

one-way or return
adults and children
departure and destination airports with live autocomplete
travel dates
swap departure/destination
Also includes a sidebar for announcements.



**login.peb — Login Page**

Centered card on a gradient background. Has email/password fields, a forgot password link, and a register link. Shows an error message on invalid login and preserves the referring page so the user can be redirected back after login.

register.peb — Registration Page

Same card layout as login. Collects:

first name
middle name (optional)
last name
email
password
Shows registration errors and links back to login.



**forgotPwd.peb — Forgot Password**

Minimal standalone page with an email input and submit button. Sends a one-time code to the user’s email.

reset-password.peb — Reset Password

Standalone page that shows the user’s email and asks for:

6-digit code
new password
Used to complete password reset.



**flights.peb — Flight Results**

Displays search results. Shows:

direct flight cards with departure/arrival times, airports, terminals, duration, price
connecting flights with both legs, layover duration, and connection airport
return trip results in a second section
User selects a flight and proceeds to booking.



**confirmBooking.peb — Seat Selection and Passenger Details**

Most complex template. Has two panels:

left: passenger forms
right: interactive seat map
Passenger forms require:

full name
ID/passport number
seat selection
Seat map:

stays fixed while forms scroll
colour codes seats by class
highlights exit rows
greys out occupied seats
prevents duplicate selection
is managed with JavaScript to keep the active passenger and selection logic in sync
rescheduleSeats.peb — Reschedule Seat Selection

Used during the reschedule flow. Works like confirmBooking.peb, but:

pre-fills passenger names from the original booking
shows price difference summary
indicates whether the change is free or if extra payment is due
bookingDetail.peb — Booking Detail

Shows an existing booking from profile. Displays:

full reservation summary
flight details
cancellation option
passenger info/update actions
contact update actions
This is the current booking edit/detail page.


**editProfile.peb — Edit Profile**

User profile edit page. Lets a logged-in user update personal name and email.



**updateInfo.peb — Passenger Info Change Request**

Form that lets a user request a passenger name or ID change for an existing booking. The request is sent to admin for approval instead of applying immediately.



**updateContact.peb — Contact Info Update**

Page for updating booking contact details like email and phone for an existing booking.



**payment.peb — Payment**

Shown after passenger details are confirmed. Displays total price and collects payment details. On submission, the booking is created and the user moves to payment success.



**payment-success.peb — Payment Success**

Confirmation page shown after successful payment. Confirms booking creation and prompts the user to view their profile.



**profile.peb — User Profile**

Shows the logged-in user’s bookings as a list of cards. Each booking card includes:

booking ID
date
status
price
flight details
Also includes logout and navigation to personal info and complaint sections.

**complaint.peb — Submit a Complaint**

Allows a logged-in user to submit a free-text complaint. Also shows the user’s complaint history with status and admin replies.

**adminHome.peb — Admin Dashboard**

Admin homepage shown instead of the normal landing page for admin users. Includes:

header buttons for Pending Requests and Complaints
registered users count
charts: bookings over time, booking status breakdown, busiest routes
tables for recent bookings, recent cancellations, upcoming flights
flight status tracker and filters
adminRequests.peb — Pending Info Change Requests

Admin-only page listing passenger info change requests. Each request shows:

user
requested change
Approve/Reject buttons
adminComplaints.peb — Complaints

Admin-only page listing passenger complaints. Each entry shows:

user email
complaint content
date
status
reply form
After reply, the complaint is marked resolved.

## Template Variables

Variables are passed from Routing.kt to each template as a map. These four are available on every page:

| Variable | Type | Description |
|---|---|---|
| loggedIn | Boolean | Whether the user is logged in |
| username | String | The user's email address |
| message | String | A flash message shown once then cleared |
| isAdmin | Boolean | Whether the user has admin access |
