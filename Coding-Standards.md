# Coding Standards

This page documents the coding standards we agreed on.

---

## Language and Framework

- Language: Kotlin
- Framework: Ktor 3.4.0
- JVM: Java 21
- Build tool: Gradle with Kotlin DSL

---

## Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Classes | PascalCase | FlightDAO, UserSession, ChartService |
| Objects (singletons) | PascalCase | Database, OTC, AircraftConfigs |
| Functions | camelCase | searchFlights(), getOrGenerateSeats() |
| Variables | camelCase | flightId, departureCity, totalPrice |
| Constants | SCREAMING_SNAKE_CASE | Used sparingly, prefer val in companion objects |
| Database columns | snake_case | user_id, flight_date, booking_date |
| Template files | camelCase.peb | confirmBooking.peb, editBooking.peb |
| CSS classes | kebab-case | flight-result-card, auth-btn, seat-legend |
| CSS variables | kebab-case with -- prefix | --navy, --gold, --border |

---

## File Organisation

```
src/main/kotlin/com/flightbooking/
├── Application.kt              # Entry point
├── Routing.kt                  # All HTTP routes
├── UserSession.kt              # Session data class and helpers
├── ChartService.kt             # Server-side chart generation
├── Config/
│   ├── Database.kt             # SQLite connection
│   └── Templating.kt          # Pebble engine config
├── DAO/
│   ├── UserDAO.kt              # User and booking operations
│   ├── FlightDAO.kt            # Flight search
│   ├── SeatDAO.kt              # Seat generation and retrieval
│   ├── AirportDAO.kt           # Airport autocomplete
│   └── AdminDAO.kt             # Admin analytics queries
├── DTO/
│   └── FlightDTO.kt            # FlightDisplayDTO for search results
├── Model/
│   ├── Flight.kt               # Flight and ConnectingFlight data classes
│   ├── Seat.kt                 # Seat data class
│   └── User.kt                 # User data class
├── Service/
│   ├── EmailService.kt         # SMTP email sending
│   └── OTC.kt                  # One-time codes for password reset
└── Util/
    ├── AircraftConfig.kt       # Aircraft seat layouts
    ├── Security.kt             # Password hashing (BCrypt)
    └── Utils.kt                # Shared utility functions
```

---

## Documentation

All public classes and functions must have KDoc comments. This includes DAO methods, data classes, utility functions, and service classes.

A KDoc comment should explain what the function does, list each parameter with @param, and use @return to describe what is returned where applicable.

```kotlin
/**
 * Checks if an email is already in the users table.
 *
 * @param email the email to check
 * @return true if the email exists, otherwise false
 */
fun emailExists(email: String): Boolean { ... }
```


---

## Code Style Rules

### General

- Use .use{} blocks for all database connections and prepared statements to prevent resource leaks
- Prefer Kotlin null-safe operators (?., ?:, and !! only after a null guard)
- Keep functions short and single-purpose
- Use early returns for guard clauses, for example checking if a session is null before proceeding

### Database Access

- All DB access goes through DAO  objects
- SQL queries use parameterised prepared statements — never string concatenation — to prevent SQL injection
- Each DAO method opens and closes its own connection via Database.getConnection().use{}
- Results are mapped to Map<String, Any> or data classes before being passed to templates

### Templates

- All page templates extend base.peb
- Template variables are passed as Map<String, Any> from routes
- Conditional rendering uses Pebble's if and for tags

### CSS

- CSS variables defined in :root for the colour palette
- Responsive design via @media queries
- Component styles grouped with comment headers

### Security

- Passwords hashed with BCrypt via the jBCrypt library
- Sessions expire after 1 hour
- Admin routes check session.isAdmin before processing
- Booking operations verify user ownership by matching user_id
- Redirect URLs are sanitised to prevent open redirect attacks

---

## Accessibility Standards

All templates follow these accessibility practices:

- Skip to content link in base.peb — hidden link that becomes visible on focus, allowing keyboard users to bypass the navbar
- Focus indicators — global *:focus style with a visible blue outline on all interactive elements
- ARIA labels on navigation, logo, form inputs without visible labels, seat map buttons, flight selection radio buttons, and action buttons
- role="alert" on all error message containers so screen readers announce errors immediately
- aria-required="true" on required form fields alongside the HTML required attribute
- aria-describedby linking password inputs to their hint text
- aria-hidden="true" on decorative elements such as airplane emojis and required-field asterisks
- aria-live="polite" on dynamic content such as the seat map prompt
- aria-disabled="true" on occupied seat buttons
- Descriptive alt text on all chart images
- Table accessibility — caption elements and scope="col" on all table headers
- .sr-only utility class for screen-reader-only content that is visually hidden
- Proper label associations — all form inputs have labels with matching for and id attributes

---

## Linting

Ktlint is used to enforce consistent code formatting across the project. Linting is run manually and any reported errors should be resolved before merging. The rules follow the standard Kotlin coding conventions with no custom overrides.

---

## Code Quality Practices

- No println() for error handling — catch blocks return appropriate defaults silently
- Resource leak prevention — all PreparedStatement and ResultSet objects wrapped in .use{} blocks
- No dead code — unreachable code, test main() functions, and commented-out blocks should be removed
- No unused imports — stale imports should be cleaned up
- No unused dependencies — build.gradle.kts should only include libraries the project actually uses

---

## Git Workflow

- Never commit directly to main — all work should be on feature branches
- Pull requests are required for merging to main
- Branch names should be descriptive, for example profilePage, confirmPage, or managementJoe
- Commit messages should briefly describe what changed and why
- Do not commit broken code, database files containing test data, or credentials
