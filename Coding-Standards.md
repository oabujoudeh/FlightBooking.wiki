# Coding Standards

This page documents the coding standards agreed upon by the team for the FlightBooking project.

---

## Language & Framework

- **Language:** Kotlin (following [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html))
- **Framework:** Ktor 3.4.0
- **JVM:** Java 21
- **Build tool:** Gradle (Kotlin DSL)

---

## Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Classes | PascalCase | `FlightDAO`, `UserSession`, `ChartService` |
| Objects (singletons) | PascalCase | `Database`, `OTC`, `AircraftConfigs` |
| Functions | camelCase | `searchFlights()`, `getOrGenerateSeats()` |
| Variables | camelCase | `flightId`, `departureCity`, `totalPrice` |
| Constants | SCREAMING_SNAKE_CASE | Used sparingly (prefer `val` in companion objects) |
| Database columns | snake_case | `user_id`, `flight_date`, `is_admin` |
| Template files | camelCase.peb | `confirmBooking.peb`, `editBooking.peb` |
| CSS classes | kebab-case | `flight-result-card`, `auth-btn`, `seat-legend` |
| CSS variables | kebab-case with `--` prefix | `--navy`, `--gold`, `--border` |

---

## File Organisation

```
src/main/kotlin/com/flightbooking/
├── Application.kt       # Entry point
├── Routing.kt            # All HTTP routes
├── Database.kt           # SQLite connection
├── Templating.kt         # Pebble engine config
├── UserSession.kt        # Session data class + helpers
├── Security.kt           # Password hashing (BCrypt)
├── EmailService.kt       # SMTP email sending
├── OTC.kt                # One-time codes
├── Utils.kt              # Shared utility functions
├── Flight.kt             # Data classes
├── Seat.kt               # Seat data class
├── AircraftConfig.kt     # Aircraft seat layouts
├── ChartService.kt       # Server-side chart generation
└── DAO/
    ├── UserDAO.kt         # User + booking operations
    ├── FlightDAO.kt       # Flight search
    ├── SeatDAO.kt         # Seat generation + retrieval
    ├── AirportDAO.kt      # Airport autocomplete
    └── AdminDAO.kt        # Admin analytics queries
```

---

## Code Style Rules

### General

- Use `val` over `var` wherever possible (immutability preferred)
- Use `.use{}` blocks for all database connections and prepared statements to prevent resource leaks
- Prefer Kotlin's null-safe operators (`?.`, `?:`, `!!` only after null guard)
- Keep functions short and single-purpose
- Use early returns for guard clauses (e.g., `if (session == null) { redirect; return }`)

### Database Access

- All DB access goes through DAO singleton objects
- SQL queries use parameterised prepared statements (never string concatenation) to prevent SQL injection
- Each DAO method opens and closes its own connection via `Database.getConnection().use{}`
- Results are mapped to `Map<String, Any>` or data classes before being passed to templates

### Templates

- All page templates extend `base.peb` (except standalone auth pages)
- Template variables are passed as `Map<String, Any>` from routes
- Use `nonNullSessionData()` helper to avoid null issues in templates
- Conditional rendering uses Pebble's `{% if %}` / `{% for %}` tags

### CSS

- CSS variables defined in `:root` for the colour palette
- Responsive design via `@media` queries
- No external CSS frameworks — all styles are custom in `style.css`
- Component styles grouped with comment headers

### Security

- Passwords hashed with BCrypt via jBCrypt library
- Sessions expire after 1 hour
- Admin routes check `session.isAdmin` before processing
- Booking operations verify user ownership (user_id match)
- Redirect URLs sanitised to prevent open redirect attacks

---

## Accessibility Standards

All templates follow these accessibility practices:

- **Skip-to-content link** in `base.peb` — hidden link that becomes visible on focus, allowing keyboard users to bypass the navbar
- **Focus indicators** — global `*:focus` style with a visible blue outline (`2px solid #005fcc`) on all interactive elements
- **ARIA labels** — added to navigation, logo, form inputs without visible labels, seat map buttons, flight selection radio buttons, and action buttons (cancel booking, remove account, logout)
- **`role="alert"`** on all error message containers so screen readers announce errors immediately
- **`aria-required="true"`** on required form fields alongside the HTML `required` attribute
- **`aria-describedby`** linking password inputs to their hint text
- **`aria-hidden="true"`** on decorative elements (airplane emojis, required-field asterisks)
- **`aria-live="polite"`** on dynamic content (seat map prompt updates)
- **`aria-disabled="true"`** on occupied seat buttons
- **Descriptive `alt` text** on all chart images (e.g., "Line chart showing bookings and revenue over time")
- **Table accessibility** — `<caption>` elements, `scope="col"` on all table headers
- **`.sr-only` utility class** for screen-reader-only content (visually hidden but accessible)
- **Proper `<label>` associations** — all form inputs have labels with matching `for`/`id` attributes

---

## Code Quality Practices

The following cleanup practices are applied across the codebase:

- **No `println()` for error handling** — removed all `println()` statements from DAO and service classes; catch blocks return appropriate defaults silently
- **Resource leak prevention** — all `PreparedStatement` and `ResultSet` objects wrapped in `.use{}` blocks
- **No dead code** — removed unreachable code, test `main()` functions, and commented-out code
- **No unused imports** — removed stale imports across all files
- **No unused dependencies** — removed `password4j` from `build.gradle.kts` (project uses `jbcrypt`)

---

## Linting

The following tools are recommended for maintaining code quality:

- **Detekt** — static analysis for Kotlin (code smells, complexity, style)
- **KLint** — Kotlin linter and formatter

---

## Git Workflow

- **Never commit directly to main** — all work on feature branches
- **Pull requests** required for merging to main
- **Branch naming:** descriptive names (e.g., `profilePage`, `confirmPage`, `managementJoe`)
- **Commit messages:** concise description of what changed and why
- Avoid committing broken code, database files with test data, or credentials
