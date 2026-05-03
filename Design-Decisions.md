# Design Decisions

This page documents the key design decisions made throughout the project, including the reasoning behind each choice and how they connect to our personas and user stories.

---

## Colour Picking Process

### Step 1: Research

We started by looking at existing airline websites (British Airways, Emirates, Singapore Airlines, Ryanair) to see what colour patterns they use:

- Premium airlines like BA and Emirates use dark navy or blue with gold or red accents
- Budget airlines like Ryanair and easyJet use bright colours like yellow and orange
- Since EJO Air is a full-service carrier with first, business, and economy classes, we went with a premium palette to match that positioning

### Step 2: Palette Selection

We chose navy and gold as the main colours for the brand:

| Colour | Hex | Role |
|---|---|---|
| Navy | `#0b1f3a` | Main brand colour — navbar, hero sections |
| Deep Navy | `#07162b` | Darker shade used for gradient backgrounds |
| Gold | `#d4af37` | Accent colour — buttons, highlights, focus rings |
| Dark Gold | `#c19b2e` | Hover state for gold buttons |
| Light BG | `#f6f7fb` | Page background |
| Text | `#0f172a` | Main body text |
| Muted | `#5b6472` | Secondary text like labels and metadata |
| Border | `#e6e8ee` | Card and input borders |
| Error Red | `#b30000` | Error messages |

For the seat map specifically, we use softer pastel versions of the class colours rather than the full brand colours, so they are easier to read at a glance without being too harsh on the eye:

| Colour | Hex | Role |
|---|---|---|
| First class | `#e8d9a0` | Seat background for first class |
| Business class | `#b8c9e0` | Seat background for business class |
| Economy class | `#a8d4b8` | Seat background for economy class |
| Occupied | `#e2e5ea` | Greyed out seats that are already booked |

### Step 3: Testing Against Personas

- Marcus Chen (business traveller): The navy and gold palette looks professional and trustworthy, which matters for someone booking flights regularly for work
- David O'Brien (family traveller): The colour coding on the seat map helps him quickly spot economy seats and find ones that are next to each other for his family
- Priya Sharma (airline agent): The light background and high contrast text reduces eye strain during long shifts
- James Bailey (operations analyst): The admin dashboard uses the same palette for consistency, with chart colours that are easy to tell apart

### Step 4: Accessibility

- Text contrast ratios were checked against WCAG AA requirements
- Navy text on white background has a contrast ratio above 12:1, which passes AAA
- Gold on navy has a contrast ratio of around 4.8:1, which passes AA for large text and is only used on headings and buttons
- Error states use red text so they stand out clearly
- Focus states use a visible gold ring so keyboard users can see where they are on the page

---

## Page Flow Design

### Why a Multi-Page Booking Flow?

The booking process follows a simple linear flow: Search, then Results, then Confirm, then Profile. Each step is its own page rather than a single-page app because:

1. Server-side rendering with Pebble templates is simpler to build and easier to debug
2. Each step has its own URL, so users can navigate back without losing their progress
3. David O'Brien (family traveller) is not particularly tech-savvy, so a traditional multi-page flow is more familiar than a dynamic single-page app

### Auth Flow Decisions

- Redirect after login: The login page captures where the user came from and sends them back there after logging in, so they do not lose their place while browsing flights
- One-time code for password reset: We send a 6-digit code by email rather than a reset link. This is simpler to build and avoids issues with reset links expiring at the wrong time. The code expires after 5 minutes
- Session duration: Cookie timeout is set to 1 hour, which is long enough to complete a booking but short enough to be reasonably secure

### Admin vs Regular User

Rather than building a completely separate admin login system, we added an isAdmin flag to the existing user account. When an admin logs in, the home page renders the admin dashboard instead of the regular booking form. This avoids having to maintain two separate authentication systems.

---

## Seat Map Design

### Design Choices

Participant A (Maddie) said that seat selection on other booking sites was confusing, especially on mobile, with seat maps that were too small to use properly. To address this:

1. Seats are colour coded by class using the pastel colours described above
2. Seats are large enough to tap on mobile with a minimum touch target of 30x30px
3. On desktop the seat map stays fixed on screen while the passenger forms scroll, so users do not lose track of their selection
4. Exit rows are highlighted with a gold left border and a label so passengers can spot them easily
5. Occupied seats are greyed out with a not-allowed cursor so it is obvious they cannot be selected

### Multiple Aircraft Support

Some aircraft like the A380 have two decks. The seat map handles this by adding deck labels for Main Deck and Upper Deck, prefixing seat numbers with M or U to avoid duplicates, and rendering each deck as a separate section on the page.
