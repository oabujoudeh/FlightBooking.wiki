# Personas

## What is a Persona?

A **persona** is a character based from research that represents a key example of users of the proposed system. Rather than designing for a vague "average user", personas give the team a "real", individual to refer back to throughout the project.

Each persona is built from patterns observed across real users (interviews, surveys, observation) and include:

- **Name** — makes the persona memorable and personal
- **Background** — age, occupation, tech confidence, relevant life context
- **Goals** — what they are ultimately trying to achieve with the system
- **Pain points** — frustrations with current systems or workflows
- **Job stories** — structured statements of the form *"When (situation), I want to (motivation), so I can (outcome)."*
- **Behaviours & preferences** — how they interact with technology day-to-day

### Why do personas matter for this project?

The mark scheme explicitly rewards work that traces every design decision back to a persona. Personas should influence:

- Which features are prioritised and why
- How the UI is laid out and labelled
- What accessibility requirements apply
- How the demo narrative is structured
- How tests are framed acceptance criteria per user type)

---

## Project Personas

---

### Persona 1 — Marcus Chen, Business Traveller

| | |
|---|---|
| **Age** | 34 |
| **Occupation** | Management Consultant |
| **Location** | Leeds, UK |
| **Tech confidence** | High — uses smartphone and laptop daily |
| **Travel frequency** | 2–3 flights per month for work |

**Background**

Marcus travels regularly for client meetings across the UK and Europe. He books flights himself through his company's portal or directly with airlines. He is time-poor and expects the booking process to be fast and frictionless. He has accumulated enough miles with EJO Air to qualify as a frequent flyer, though he rarely knows whether that status is being recognised at the desk.

**Goals**

- Book flights quickly online without needing to call anyone
- Find the best flight for his schedule using filters (departure time, number of stopovers, price)
- Stay informed if his flight is delayed or cancelled so he can rearrange his day
- Know exactly which terminal to go to and where to collect his bags without hunting for information

**Pain Points**

- Wastes time calling airlines when online systems fail or are unclear
- Often misses flight status updates because he is in meetings
- Baggage reclaim information is usually buried or only on physical boards at the airport

**User Stories Covered**

- *As a passenger, I can reserve a flight booking online, so that I don't need to call the airline to book a flight.*
- *As a passenger, I can set filters such as price, arrival time, stopover etc. so that I do not need to search for flights manually.*
- *As a passenger, I can receive a text reminder 24 hours before departure OR if a flight is delayed or cancelled so that I will not miss the flight.*
- *As a passenger, I can check which terminal my flight will depart from and arrive at, and where to check in and collect my baggage (real-time updates).*

**Job Stories**

- When I am about to book a work trip, I want to filter flights by departure time and number of stops, so I can pick the option that fits my schedule without comparing dozens of results manually.
- When my flight is delayed, I want a text notification immediately, so I can inform my client and rearrange my travel without checking the airline app repeatedly.

---

### Persona 2 — David O'Brien, Family Traveller

| | |
|---|---|
| **Age** | 42 |
| **Occupation** | Primary School Teacher |
| **Location** | Bradford, UK |
| **Tech confidence** | Moderate — comfortable with everyday apps, less so with complex booking flows |
| **Travel frequency** | Once or twice a year (family holidays) |

**Background**

David travels with his wife and three children (aged 5, 8, and 11). Family trips are planned weeks in advance and represent a significant financial and logistical commitment. His biggest concern is keeping his family together on the plane — previous experiences of being seated separately have caused real stress, particularly with his youngest. He relies on clear, simple interfaces because he often books on his phone while managing the kids.

**Goals**

- Book multiple tickets in one transaction and guarantee adjacent seats for his family
- Filter by price to stay within the family holiday budget
- Receive reminders so the family is not caught off-guard by changes
- Have clear terminal and check-in information to keep the airport experience calm

**Pain Points**

- Seat selection tools are often confusing or charge extra without clarity
- Being split across the cabin with young children is unacceptable — current systems don't prioritise this
- Long booking flows on mobile are hard to complete without errors

**User Stories Covered**

- *As a Father, I should be able to get my family's tickets for seats next to each other, so that I can protect and care for my children easily and keep them in eyesight.*
- *As a passenger, I can reserve a flight booking online, so that I don't need to call the airline to book a flight.*
- *As a passenger, I can set filters such as price, arrival time, stopover etc. so that I do not need to search for flights manually.*
- *As a passenger, I can receive a text reminder 24 hours before departure OR if a flight is delayed or cancelled so that I will not miss the flight.*
- *As a passenger, I can check which terminal my flight will depart from and arrive at, and where to check in and collect my baggage (real-time updates).*

**Job Stories**

- When I am booking flights for my family, I want to select adjacent seats for all five of us in a single step, so I can be confident we will not be separated on the day.
- When our departure is approaching, I want a reminder text the day before, so the whole family is prepared and we do not risk missing the flight.

---

### Persona 3 — Priya Sharma, Airline Operations Agent

| | |
|---|---|
| **Age** | 27 |
| **Occupation** | Customer Service Agent, EJO Air |
| **Location** | Manchester Airport |
| **Tech confidence** | High — works with internal systems every shift |
| **Role** | Split between front desk (check-in/changes) and live chat (online support) |

**Background**

Priya handles passenger queries both at the airport desk and through the airline's website live chat, depending on her shift. At the desk she deals with last-minute bookings, seat changes, and disrupted travel. On live chat she resolves booking problems remotely. In both contexts she needs fast access to flight and passenger data. A key part of her role is recognising frequent flyers and escalating their service accordingly — EJO Air's loyalty customers expect to be acknowledged.

**Goals**

- Quickly look up any passenger's booking and flight details from a single view
- Make or modify bookings at the desk without relying on the passenger's app
- Respond to live chat requests with full context on the customer's issue
- Identify whether a passenger holds frequent flyer status so she can prioritise their service

**Pain Points**

- Switching between multiple internal tools slows her down when queues build up
- Frequent flyer status is not always visible at a glance — she has to dig through records
- Passengers on live chat repeat themselves because agents lack a shared history of the conversation

**User Stories Covered**

- *As a front desk operator, I can see flight information and user information to see if changes to a flight can be made at the desk, or if late bookings can be made, so that we can accommodate all customers and answer any questions.*
- *As a live chat agent, I can view customer support requests and interact with users, so that passengers can all book their tickets smoothly.*
- *As a staff member of EJO Air, I can tell whether the person who needs help is a regular passenger or a frequent flyer, so that frequent flyers receive priority service.*

**Job Stories**

- When a passenger arrives at my desk with a booking query, I want to pull up their flight and seat information immediately, so I can resolve the issue before the queue grows.
- When a live chat session opens, I want to see the customer's booking history and frequent flyer status upfront, so I can tailor my response and prioritise loyalty customers without asking them to repeat themselves.

---

### Persona 4 — James Okafor, Flight Operations Analyst

| | |
|---|---|
| **Age** | 31 |
| **Occupation** | Operations Analyst, EJO Air |
| **Location** | EJO Air Head Office, Leeds |
| **Tech confidence** | Very high — works with data tools and dashboards daily |
| **Travel frequency** | Rarely travels; works behind the scenes |

**Background**

James works in EJO Air's operations team, analysing booking data to inform scheduling, pricing, and resource planning decisions. He needs access to reservation data across all flights to identify trends — which routes are most popular, when bookings peak, and how full individual flights are running. His insights directly influence how the airline allocates aircraft and staffing. He does not need to interact with passengers directly but is a critical internal user of the system.

**Goals**

- Access a complete, up-to-date view of all reservations across the network
- Generate statistics on booking volumes per flight, most popular routes, and peak booking periods
- Export or query data without relying on the engineering team for one-off reports

**Pain Points**

- Reservation data is often siloed or only available via manual database exports
- No self-service analytics view means he waits days for data he needs immediately
- Inconsistent data formats make aggregating across flights error-prone

**User Stories Covered**

- *As a flight analyst, I can see all reservations so that I can generate stats such as number of bookings per flight, most popular routes, and peak booking times.*

**Job Stories**

- When I am preparing a quarterly capacity review, I want to query all reservation data filtered by route and date range, so I can identify peak periods and recommend schedule adjustments without manual data extraction.
- When a new route launches, I want to monitor booking volumes in real time, so I can alert the operations team early if the flight is underperforming and intervention is needed.

---
