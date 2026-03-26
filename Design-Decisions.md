# Design Decisions

This page documents the key design decisions made throughout the project, including the rationale behind each choice and how they connect to our personas and user stories.

---

## Colour Picking Process

### Step 1: Research

We started by analysing existing airline websites (British Airways, Emirates, Singapore Airlines, Ryanair) to identify common patterns:

- **Premium airlines** (BA, Emirates, Singapore) use dark navy/blue with gold or red accents
- **Budget airlines** (Ryanair, easyJet) use bright primary colours (yellow, orange) for high energy
- Since EAJO Air is positioned as a full-service carrier with first, business, and economy classes, we aligned with the premium palette

### Step 2: Palette Selection

We settled on **navy + gold** as the primary combination:

| Colour | Hex | Role |
|---|---|---|
| Navy | `#0b1f3a` | Primary — navbar, hero, business class seats |
| Deep Navy | `#07162b` | Gradient depth for backgrounds |
| Gold | `#d4af37` | Accent — CTAs, highlights, first class, focus rings |
| Dark Gold | `#c19b2e` | Hover states |
| Light BG | `#f6f7fb` | Page background |
| Text | `#0f172a` | Body text |
| Muted | `#5b6472` | Secondary text, metadata |
| Border | `#e6e8ee` | Card and input borders |
| Green | `#22c55e` | Economy class seats |
| Error Red | `#b30000` | Error messages |

### Step 3: Testing Against Personas

- **Marcus Chen** (business traveller): The navy/gold palette feels professional and trustworthy — important for someone booking frequently and managing expense reports
- **David O'Brien** (family traveller): The clear colour coding in the seat map (gold = first, navy = business, green = economy) helps him quickly find economy seats and keep his family together
- **Priya Sharma** (airline agent): The light background (`#f6f7fb`) and high-contrast text reduce eye strain during extended use
- **James Bailey** (operations analyst): The admin dashboard uses the same palette for consistency, with chart colours that are distinct and readable

### Step 4: Accessibility

- Text contrast ratios were checked against WCAG AA requirements
- Navy text on white background: contrast ratio > 12:1 (passes AAA)
- Gold on navy: contrast ratio ~4.8:1 (passes AA for large text, used only for headings and buttons)
- Error states use red text on pink background for colour-blind accessibility (not relying on colour alone)
- Focus states use a visible gold ring (`box-shadow`) so keyboard users can track their position

---

## Page Flow Design

### Why a Single-Page Booking Flow?

The booking process was designed as a linear flow: **Search → Results → Confirm → Profile**. Each step is a separate page rather than a single-page app because:

1. **Simplicity** — server-side rendering with Pebble templates is simpler to build and debug than a client-side SPA
2. **Bookmarkability** — each step has its own URL, making it easier to return to
3. **Persona alignment** — David O'Brien (family traveller) is not tech-savvy; a traditional multi-page flow is more familiar than a dynamic SPA

### Auth Flow Decisions

- **Redirect after login**: The login page captures the `Referer` header and redirects back to where the user came from. This means a user browsing flights who clicks "Login" doesn't lose their place.
- **OTC for password reset**: We chose a 6-digit one-time code sent via email rather than a reset link. This is simpler to implement and avoids URL token expiry issues. The code expires after 5 minutes.
- **Session duration**: 1 hour cookie timeout. Long enough for a booking session, short enough for security.

### Admin vs Regular User

Rather than building a separate admin login system, we added an `isAdmin` flag to the existing user account. When an admin logs in, the home page (`/`) renders the admin dashboard instead of the booking form. This was simpler and avoids maintaining two authentication systems.

---

## Seat Map Design

### Why an Interactive Map?

Participant A (Maddie) highlighted that seat selection on existing booking sites was confusing, with small seat maps that were hard to use on mobile. Our approach:

1. Seats are **colour-coded by class** — gold for first, navy for business, green for economy
2. Seats are **large enough to tap** on mobile (30×30px minimum touch target)
3. The seat map is **sticky** on desktop so it stays visible while scrolling through passenger forms
4. **Exit rows** are visually highlighted with a gold left border and label
5. **Occupied seats** are greyed out with `cursor: not-allowed`

### Multi-Deck Aircraft Support

Some aircraft (e.g., A380) have multiple decks. The seat map handles this by:
- Adding deck labels ("Main Deck", "Upper Deck")
- Prefixing seat numbers with M/U to avoid collisions
- Rendering each deck as a separate section

This is driven by the `AircraftConfig` system which defines layouts for 10 different aircraft types.

---

## Technology Choices

| Decision | Choice | Rationale |
|---|---|---|
| Backend framework | Ktor | Lightweight, Kotlin-native, good for learning |
| Database | SQLite | Simple, file-based, no server setup needed |
| Templating | Pebble | Twig-like syntax, good Ktor integration |
| Password hashing | BCrypt (jBCrypt) | Industry standard, built-in salt |
| Email | Jakarta Mail (Mailtrap) | Simple SMTP, sandbox for development |
| Charts | XChart | JVM-native, generates PNGs server-side, no JS dependency |
| Session storage | Ktor Sessions (cookie) | Simple, stateless on the server |

---

## Design Evolution Timeline

| Week | Change | Reason |
|---|---|---|
| 1 | Initial wireframes created | Team kickoff, establishing page structure |
| 1 | Navy/gold colour scheme chosen | Aligned with premium airline branding |
| 2 | Autocomplete added to airport search | Reducing input errors, faster booking |
| 2 | Auth flow implemented with redirect-back | User shouldn't lose context when logging in |
| 3 | Radio buttons replace select links on flights page | Better for comparing outbound + return together |
| 3 | Interactive seat map replaces dropdowns | Persona feedback — clarity and family seating |
| 3 | Connecting flights support added | Product owner requirement, Participant A feedback |
| 4+ | Admin dashboard added | James Bailey persona, User Story #4 |
| 4+ | Booking edit and cancellation | User Story #1, profile page completeness |
