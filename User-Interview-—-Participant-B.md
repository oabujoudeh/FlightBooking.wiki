# User Interview — Flight Booking System
## Participant B — Ben

## Meeting Details
**Date**: 20/02/2026

**Participant Pseudonym**: Participant B

**Interviewer(s)**: Omar Abujoudeh

**Location**: In-person

**Consent**: ☑ Confirmed verbally

**Duration**: ~12 minutes

---

## Context
This is a peer needs-finding interview. The goal is to understand how real users currently
experience flight booking — what works, what frustrates them, and what they wish existed.
Findings will be used to validate and refine our user stories and personas.

---

## Q1: Recent booking experience
**Question**: "Think about the last time you booked a flight — walk me through the process from searching to getting your confirmation. What did you use?"

**Response**:
"I booked for five me, my wife, and three kids — last November for a half-term trip. I did it on the laptop because I didn't trust myself to do it on my phone with all the stages. I went directly through the airline's website, searched the dates, picked a flight, and then filled in all the passenger details. Honestly it took about 45 minutes because there are a lot of forms when you've got five people. Got the confirmation email at the end. I'd never call to book — too much hassle."

**Observations**:
- Chose desktop over mobile specifically because of complexity — five passengers is a high-form-count flow
- Dismisses phone booking for complex bookings but may use mobile for simple searches
- Time cost (45 minutes) is notable — booking five passengers is significantly slower than one

**Themes**: Desktop preference for complex bookings, group booking friction, online self-service

---

## Q2: Pain points
**Question**: "What frustrated you most about that experience? Was there anything that made you think 'this should be easier'?"

**Response**:
"The seat selection was the worst. It let me choose seats but kept pushing me to pay extra for anything halfway decent. All I wanted was five seats near each other — it shouldn't be that hard. I ended up paying extra for three of them and just hoped the remaining two would auto-assign close by. They did, but I was genuinely anxious about it the whole time because there's no guarantee. And on mobile those seat maps are tiny — I've tried it on my phone before and I nearly booked the wrong row because I couldn't see the layout clearly."

**Observations**:
- Paying for adjacent seats felt coercive — had to pay for some and gamble on the rest
- Anxiety about outcome persisted after booking because the system gave no confirmation of proximity
- Mobile seat map is too small to use reliably — nearly caused an error

**Themes**: Adjacent seat selection UX, upselling friction, mobile seat map usability

---

## Q3: Finding the right flight
**Question**: "Tell me about a time you had trouble finding the right flight — maybe the filters weren't helpful, or there were too many results. How did you handle it?"

**Response**:
"For Lanzarote it was manageable — maybe six or seven options. But when I was looking at a ski trip earlier in the year there were loads of results and the filters weren't detailed enough. I wanted to rule out anything before 7am because with three kids that's just not realistic, and I couldn't do it. There was a price filter and a basic sort but no departure time window. I ended up going through every result manually to find the sensible ones."

**Observations**:
- Departure time filter is missing or too coarse — a critical filter for families with children
- Manual scanning of results is the workaround — time-consuming and error-prone
- Price filter exists but time-of-day filtering does not meet his needs

**Themes**: Departure time filtering, family-appropriate search filters, result volume management

---

## Q4: Disruption and communication
**Question**: "Has a flight ever been delayed, cancelled, or changed on you? How did you find out, and what was that experience like?"

**Response**:
"Coming back from Spain once, there was about a two-hour delay. Nothing came through to us beforehand — no email, no text. We found out when we got to the airport and checked the board. With three kids, two extra hours in an airport is genuinely tough. If I'd known earlier I could have left the house later, or at least got them prepared. I really want a text — something that cuts through rather than an email that gets buried."

**Observations**:
- Notification failure caused unnecessary early arrival and extended airport wait with young children
- SMS preference is explicit — email described as unreliable
- Advance notice would have directly changed behaviour (later departure from home)

**Themes**: Proactive SMS notification, early warning for families, notification channel preference

---

## Q5: Airport experience
**Question**: "Once you'd booked, how did you know where to go at the airport — which terminal, where to check in, where to collect your bags? What helped or confused you?"

**Response**:
"Manchester we know well, so that's fine. But we flew from Stansted once and I was Googling which terminal we needed while we were in the car on the way there. The confirmation email had the flight number and the gate time, but nothing about the terminal or the layout. Baggage reclaim I just follow the signs when we land — I've never had that information in advance. It would really help to have all of it in one place on the booking, even if it updated closer to the time."

**Observations**:
- Resorts to Google for terminal information — booking confirmation does not provide it
- Baggage reclaim is entirely reactive — no pre-trip data available
- Explicitly described the ideal: everything in one place on the booking with real-time updates

**Themes**: Terminal and baggage info in booking, large/unfamiliar airport confusion, real-time updates

---

## Q6: Travelling with others
**Question**: "Have you ever booked flights for more than one person — family, friends, colleagues? How did the seating work out, and was there anything awkward about that process?"

**Response**:
"The seating is my biggest thing. The seat map should make it obvious which seats are next to each other when you're booking for a family. At the moment it's just a grid and you figure it out yourself. The one time I didn't pay for seat selection, my youngest ended up four rows away from us. She was five. We had to sort it out at the gate and it was stressful. I always pay now, but I shouldn't have to pay a premium just to sit with my own children."

**Observations**:
- Auto-assignment actively separated a five-year-old from her parents — a real safeguarding concern for the parent
- The existing seat map does not surface adjacency clearly for group bookings
- Paying a premium for adjacent family seats is seen as unfair — the user feels the system should handle this by default

**Themes**: Family adjacent seating, default assignment behaviour, group booking UX

---

## Q7: Trust and security
**Question**: "How much do you trust flight booking websites with your personal and payment details? Has anything ever made you hesitant to complete a booking?"

**Response**:
"I stick to the actual airline websites. Third-party ones I don't really trust — I've heard too many stories of added fees or things not being covered the same way. With five of us the total is pretty significant so I want to be sure of what I'm paying. As long as the price is clear upfront with no surprises at checkout, I'm comfortable saving my card details."

**Observations**:
- Strong preference for airline-direct booking over aggregators, driven by financial risk with large group bookings
- Price transparency is a trust signal — hidden fees are a dealbreaker
- Willing to save payment details on trusted sites

**Themes**: Price transparency, trust in direct airline booking, financial risk of group booking

---

## Q8: Wishlist
**Question**: "If you could change one thing about any flight booking website you have used, what would it be?"

**Response**:
"Better seat selection for families. Just make it obvious which seats are next to each other and let a family book adjacent seats without it being a whole ordeal. And text messages if the flight is delayed — those two things would genuinely make a real difference for us."

**Observations**:
- Unprompted named exactly two things — both already in our user stories
- Family seating and SMS notifications are his top priorities, consistent throughout the interview

**Themes**: Family seating, proactive SMS notification

---

## Scope Clarification Questions

| Question | Answer |
|---|---|
| Do you typically book on mobile or desktop? | Desktop for complex bookings; mobile for simple browsing only |
| Do you use loyalty/frequent flyer programmes? | No — doesn't fly frequently enough to accumulate points |
| Do you travel with children or people who need accessibility support? | Yes — three children aged 5, 8, and 11 |
| Do you use filters when searching — price, time, stopovers? | Yes — price is primary; departure time window is important but often missing |
| Do you prefer email, SMS, or app notifications for flight updates? | SMS — "I always read texts straight away, emails get lost" |

---

## Summary

### Top pain points identified
1. Adjacent seat selection for families is unclear and requires paying a premium with no guaranteed outcome — child was separated from parents on a previous flight
2. No proactive SMS notification for delays or cancellations — found out at the airport with three young children
3. Departure time filter unavailable or too coarse — had to manually scan all results to filter out early morning flights

### Needs confirmed (aligns with existing user stories)
- Online booking without needing to call
- Price and departure time filters
- Family/group adjacent seat selection as a first-class feature
- SMS notification for delays and cancellations
- Terminal and baggage reclaim information clearly on the booking confirmation

### Quotes worth keeping
> "My youngest ended up four rows away from us. She was five at the time. We had to sort it out at the gate and it was stressful."
> "I shouldn't have to pay a premium just to sit with my own children."
> "If I'd known earlier I could have left the house later, or at least got them prepared."

---

## Job Story Ideas

- "When I am booking flights for my family, I want adjacent available seats to be clearly highlighted on the seat map, so I can select them in one step without paying a premium or risking being separated from my children."
- "When my flight is delayed, I want to receive an SMS before I leave the house, so I can adjust our departure time and avoid an extended wait at the airport with young children."
- "When I am searching for flights suitable for a family, I want to filter by a minimum departure time, so I do not have to manually check every result to rule out impractical early morning options."

---

## Actions / Follow-ups
| Action | Owner | By When |
|---|---|---|
| Use family seating quote ("four rows away, she was five") in demo narrative — strong real-world evidence | | |
| Prioritise adjacent-seat highlighting on seat map for group bookings | | |
| Add minimum departure time as a filter option in the search flow | | |
