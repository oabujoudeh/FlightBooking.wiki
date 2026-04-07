# User Interview — Flight Booking System
## Participant B — Ryan

## Meeting Details
**Date**: 19/02/2026

**Participant Pseudonym**: Participant B

**Interviewer(s)**: Joseph Hill

**Location**: In-person

**Consent**: ☑ Confirmed verbally

**Duration**: ~10 minutes

---

## Context
This is a peer needs-finding interview. The goal is to understand how real users currently
experience flight booking — what works, what frustrates them, and what they wish existed.
Findings will be used to validate and refine our user stories and personas.

---

## Q1: Recent booking experience
**Question**: "Think about the last time you booked a flight — walk me through the process from searching to getting your confirmation. What did you use?"

**Response**:
"I booked a flight to Amsterdam for a work thing last month. I went on the airline's site on my laptop, searched Manchester to Schiphol, filtered by morning departure so I could make the afternoon meeting, picked the one that fit, paid, got the confirmation straight to my email. Probably took five or six minutes. I prefer doing it on my laptop because you can see more on the screen at once — on my phone the pages feel a bit cramped. I book pretty regularly, maybe every couple of months."

**Observations**:
- Prefers desktop for the larger viewport — "see more at once"
- Departure time filtering was the primary selection criterion, driven by work schedule
- Books frequently — treats it as a routine task
- Confirmation email is expected and received immediately

**Themes**: Desktop preference, departure-time filtering, work-driven booking, frequent traveller

---

## Q2: Pain points
**Question**: "What frustrated you most about that experience? Was there anything that made you think 'this should be easier'?"

**Response**:
"The main thing that gets me is when you need to change a booking. I've had to shift flights a few times because meetings get rescheduled, and every time it feels like you're starting from scratch — you can't just say 'move this to the next day', you have to cancel, rebook, pay a fee, and sometimes the price has gone up. It's the same airline, the same route, I just need a different date. It should be one click. Also — and this is annoying — the confirmation email sometimes doesn't have all the details. I've had to go back into the app to find the terminal."

**Observations**:
- Changing a booking is disproportionately painful — cancel-rebook-repay cycle
- Has to change bookings regularly due to work meeting rescheduling
- Expects a modify-in-place option with minimal friction
- Confirmation email is incomplete — missing terminal information forces a return visit to the app

**Themes**: Booking modification UX, rebooking friction, incomplete confirmation content

---

## Q3: Finding the right flight
**Question**: "Tell me about a time you had trouble finding the right flight — maybe the filters weren't helpful, or there were too many results. How did you handle it?"

**Response**:
"There was a time I was trying to fly Leeds Bradford to Edinburgh and there are only a handful of options so that was fine. But Dublin is a pain — loads of routes go via different airports and the prices shift constantly. I ended up just refreshing the same search every day for a week to catch a better price. I'd love something like a price alert — just email me when a seat on this route drops below a certain amount. I shouldn't have to keep checking manually."

**Observations**:
- Manually polling a search page daily to track prices — a clear gap for price alerts
- Explicitly described the ideal feature: threshold-based price notifications
- Distinguishes between simple domestic routes (fine) and busier international ones (frustrating)

**Themes**: Price tracking, notification alerts, international route complexity

---

## Q4: Disruption and communication
**Question**: "Has a flight ever been delayed, cancelled, or changed on you? How did you find out, and what was that experience like?"

**Response**:
"Yeah, I had a delay on a flight back from Dublin — about two hours. I got an email from the airline but it came through about forty minutes after I was already at the gate waiting. So it wasn't exactly useful. The gate staff knew but there was no announcement for ages. I just sat there not knowing if we were leaving. What I actually wanted was a notification the moment it was confirmed — not an email I'd see hours later. Something that comes through to my phone immediately."

**Observations**:
- Received email notification but it arrived too late — already at the airport
- Gate staff had information that wasn't being communicated to passengers
- Explicitly prefers push notifications over email for time-critical disruption
- "The moment it was confirmed" — wants immediacy, not batched updates

**Themes**: Notification timeliness, push over email for disruption, information asymmetry between staff and passengers

---

## Q5: Airport experience
**Question**: "Once you'd booked, how did you know where to go at the airport — which terminal, where to check in, where to collect your bags? What helped or confused you?"

**Response**:
"Manchester I know well by now — I've been there enough times. But the first time I flew out of Heathrow Terminal 5 I had no idea which entrance to use and my confirmation email just said 'London Heathrow'. I had to Google it on the way there. Baggage reclaim is always a lottery — you just look at the boards when you land. I've never once had that in my booking confirmation. It would be dead useful if it was in the app, even updated in real time."

**Observations**:
- Confirmation email lacks terminal specificity — "London Heathrow" is not actionable
- Relies on Google for terminal information en route to the airport
- Baggage carousel information is entirely reactive — never seen it proactively provided
- Unprompted echoed the same wish as Participant A: real-time baggage info embedded in the booking

**Themes**: Terminal specificity in confirmation, real-time baggage updates, proactive airport information

---

## Q6: Travelling with others
**Question**: "Have you ever booked flights for more than one person — family, friends, colleagues? How did the seating work out, and was there anything awkward about that process?"

**Response**:
"I've booked for two or three colleagues for a conference trip before. The annoying part was that I had to pick seats for everyone separately and none of the site made it obvious which free seats were actually next to each other. I ended up paying extra to guarantee we sat together because I couldn't work it out from the map. And then submitting expenses for the extra cost was a whole other headache. It shouldn't require paying more just to sit near your own colleagues."

**Observations**:
- Paid extra to secure adjacent seats because the default UI didn't surface which seats were adjacent
- Seat map UX fails for group bookings — individual selection with no group adjacency logic
- Downstream cost: had to expense the additional seat selection fee
- Echoes Participant A's frustration with default seat assignment splitting groups

**Themes**: Group seating UX, adjacent seat surfacing, upselling frustration

---

## Q7: Trust and security
**Question**: "How much do you trust flight booking websites with your personal and payment details? Has anything ever made you hesitant to complete a booking?"

**Response**:
"I'm fine with the main airlines — I've saved my card details on a couple of them. Third-party sites I'm a bit more sceptical. I booked through one aggregator site once and it looked dodgy — weird domain name, the design felt off, no obvious SSL padlock. I didn't complete it. I ended up going direct to the airline even though it was slightly more expensive. I think the biggest thing for me is just that the price at the end matches what was advertised at the start. I've been stung by fees that weren't visible until checkout."

**Observations**:
- Visual design and domain credibility are trust signals — abandoned a booking on aesthetic grounds
- Explicitly noted the SSL certificate / padlock as something he checks
- Price consistency end-to-end is a firm trust requirement — hidden fees are a dealbreaker
- Chose the direct airline over a cheaper aggregator due to trust concerns

**Themes**: Visual trust signals, price transparency, direct airline preference, hidden fees

---

## Q8: Wishlist
**Question**: "If you could change one thing about any flight booking website you have used, what would it be?"

**Response**:
"The booking change process. Hands down. I should be able to go in, find my booking, pick a new date on the same route, pay any difference if there is one, and be done in two minutes. Instead it's a whole ordeal. Second thing — and I know it's not really booking — but a proper price alert. Just tell me when it drops, and I'll book. I shouldn't be refreshing a page every day like it's 2005."

**Observations**:
- Two clear priorities: (1) in-place booking modification; (2) price alert notifications
- The "two minutes" framing suggests he has a clear mental model of what the ideal flow looks like
- "Like it's 2005" — expresses frustration that this is a solved problem in e-commerce, not yet in flight booking

**Themes**: Booking modification, price alerts, feature parity with general e-commerce

---

## Scope Clarification Questions
*Use these only if relevant to this participant — do not force them.*

| Question | Answer |
|---|---|
| Do you typically book on mobile or desktop? | Desktop — finds mobile too cramped for multi-step flows |
| Do you use loyalty/frequent flyer programmes? | Yes — has a frequent flyer account with one airline, accumulates miles |
| Do you travel with children or people who need accessibility support? | No — travels solo or with colleagues |
| Do you use filters when searching — price, time, stopovers? | Yes — departure time is primary, price secondary |
| Do you prefer email, SMS, or app notifications for flight updates? | Push notification to phone — "email is too slow for this stuff" |

---

## Summary

### Top pain points identified
1. Modifying a booking requires cancelling and rebooking — no in-place date change
2. Delay notifications arrive too late to be useful — already at the airport
3. Terminal and baggage information is absent from confirmation emails

### Needs
- In-place booking modification with minimal friction
- Immediate push notification for flight disruption (not email)
- Terminal specificity and real-time baggage carousel updates in the booking confirmation
- Price alert / threshold notification for tracked routes
- Adjacent seat visibility for group bookings without requiring paid upgrades

### Quotes worth keeping
> "I just need a different date — it should be one click."
> "What I actually wanted was a notification the moment it was confirmed."
> "I shouldn't be refreshing a page every day like it's 2005."

---

## Job Story Ideas

- "When my work schedule changes, I want to shift my booking to a different date on the same route, so I can rebook in minutes without paying a cancellation fee and starting from scratch."
- "When my flight is delayed, I want an immediate push notification to my phone, so I can adjust my plans before I have already left for the airport."
- "When I am monitoring a route for a future trip, I want to set a price threshold and receive an alert when a seat drops below it, so I do not have to manually check the site every day."

---

## Actions / Follow-ups
| Action | Owner | By When |
|---|---|---|
| Use Ryan's change-booking frustration to prioritise the edit booking flow in UI design | | |
| Push notification preference (over email) corroborates Participant A — note in notification user story | | |
