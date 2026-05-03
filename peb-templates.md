# Pebble Templates

All frontend pages are rendered server-side using Pebble templates. The template files live in `src/main/resources/templates/` and use the `.peb` extension.

---

## Template Hierarchy

Every page extends `base.peb`, which holds the shared HTML structure that all pages use. The exception is the password pages, which are standalone.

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

`forgotPwd.peb` and `reset-password.peb` do not extend `base.peb` — they are simple standalone pages.

---

## base.peb — Master Layout

This is the shared wrapper that every page slots into. It contains the navbar, the skip-to-content link for keyboard users, and the main landmark element that the page content goes inside. The navbar shows a Profile link if the user is logged in, or a Login link if not.

The template exposes three blocks that child pages fill in: `title` for the page title, `head` for any extra head content, and `content` for the main page body.

---

## booking.peb — Home Page

The landing page. Has a hero section at the top with the airline branding, then a booking form below it. The form lets users choose one-way or return, pick the number of adults and children, type in departure and destination airports (with live autocomplete), and select travel dates. There is also a swap button to flip the departure and destination around. A sidebar next to the form shows travel announcements.

---

## login.peb — Login Page

A simple centred card on a gradient background. Has email and password fields, a link to the forgot password page, and a link to register. If the login fails, an error message appears. It also captures where the user came from so it can redirect them back after they log in.

---

## register.peb — Registration Page

Same card layout as the login page. Has fields for first name, middle name (optional), last name, email, and password. Shows an error message if something goes wrong during registration, with a link back to login for users who already have an account.

---

## forgotPwd.peb — Forgot Password

A minimal standalone page with just an email input and a submit button. Submitting it sends a one-time code to the user's email address.

---

## reset-password.peb — Reset Password

Another standalone page. Shows the user's email, then asks them to enter the 6-digit code they received and choose a new password.

---

## flights.peb — Flight Results

Shows the results after a user searches for a flight. Direct flights appear as cards showing departure and arrival times, airport names, terminals, duration, and price. Connecting flights are shown separately with both legs visible, the layover duration, and the connecting airport. For return trips there is a second section for the return leg. The user picks a flight and submits the form to move to the booking step.

---

## confirmBooking.peb — Seat Selection and Passenger Details

This is the most complex template in the project. It has two panels side by side — passenger forms on the left and an interactive seat map on the right.

The passenger forms have one section per traveller. Each person needs a full name, an ID or passport number, and a seat selected from the map. Clicking "Select Seat" activates the map for that passenger.

The seat map stays fixed on screen while the forms scroll. Seats are colour coded by class and exit rows are highlighted. Occupied seats are greyed out and cannot be selected. JavaScript manages which passenger is active, handles seat clicks, prevents the same seat being picked twice, and validates the form before submission.

---

## editBooking.peb — Edit Booking

Shown when a user wants to change an existing booking from their profile. Displays the booking summary and flight details, and lets the user update passenger names and ID numbers. Seat and passenger type are shown but cannot be changed. There is also a button to cancel the booking entirely.

---

## profile.peb — User Profile

Shows the logged-in user's bookings as a list of cards. Each card shows the booking ID, date, status, price, and the full flight details for that booking. There is an edit link on each card and a logout button at the top.

---

## adminHome.peb — Admin Dashboard

Shown instead of the normal home page when an admin logs in. Has a stats row at the top showing total registered users, then a grid of charts — bookings over time, booking status breakdown, and busiest routes. Below that are three tables covering recent bookings, recent cancellations, and upcoming flights. The bookings table has a search bar for filtering.

---

## Template Variables

Variables are passed from `Routing.kt` to each template as a map. These four are available on every page:

| Variable | Type | Description |
|---|---|---|
| `loggedIn` | Boolean | Whether the user is logged in |
| `username` | String | The user's email address |
| `message` | String | A flash message shown once then cleared |
| `isAdmin` | Boolean | Whether the user has admin access |
