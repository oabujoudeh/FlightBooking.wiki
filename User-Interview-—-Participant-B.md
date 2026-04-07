# User Interview — Flight Booking System
## Participant A — Maddie

## Meeting Details
**Date**: 18/02/2026

**Participant Pseudonym**: Participant A

**Interviewer(s)**: Joseph Hill

**Location**: In person

**Consent**: ☑ Confirmed verbally

**Duration**: ~10 minutes

---

## Context
This is a peer needs finding interview. The goal is to understand how real users currently
experience flight booking, what works, what frustrates them, and what they wish existed.
Findings will be used to validate and refine our user stories and personas.

---

## Q1: Recent booking experience
**Question**: "Think about the last time you booked a flight and walk me through the process from searching to getting your confirmation. What did you use?"

**Response**:
"I booked a flight to Paris about three weeks ago. I just went straight to the airline's website on my phone, searched Leeds Bradford to Charles de Gaulle, picked the cheapest one that wasn't a stupid time, paid, and got the confirmation email. It was pretty quick honestly maybe 10 minutes. I've done it so many times now it's kind of automatic. I always book online, I'd never call that feels really outdated."

**Observations**:
* Booked entirely on mobile without hesitation
* Dismisses phone booking as "outdated", showing a strong preference for self service online
* Described the process as routine, suggesting high booking frequency

**Themes**: Online self service, prefers mobile, speed

---

## Q2: Pain points
**Question**: "What frustrated you most about that experience? Was there anything that made you think 'this should be easier'?"

**Response**:
"The seat selection was annoying it kept trying to charge me extra for basically every seat. And then when I tried to find a seat near the front without paying, the map was so small on my phone I couldn't really tell what I was picking. Also the filters weren't great — I wanted to sort by price but it kept defaulting back to 'recommended' every time I went back to change something."

**Observations**:
* Frustrated by upselling during seat selection
* Mobile UI for seat maps is too small and unclear
* Filter state not persisting between searches, which causes repetition

**Themes**: Seat selection UX, filter persistence, mobile usability

---

## Q3: Finding the right flight
**Question**: "Tell me about a time you had trouble finding the right flight — maybe the filters weren't helpful, or there were too many results. How did you handle it?"

**Response**:
"Australia is the worst for this. There are so many stopovers and the prices are all over the place depending on the layover length. I usually end up on like three different websites comparing at the same time. I really just want to be able to say — show me flights under £900, max one stopover, departing after 10am — and just get that list. Most sites don't let you do all of that at once, or one of the filters just doesn't work properly."

**Observations**:
* Long haul routes produce overwhelming results without good filtering
* Currently uses multiple websites at the same time to compensate, which shows a clear gap
* Has a clear mental model of the exact filters she wants: price cap, max stopovers, departure time window

**Themes**: Multi criteria filtering, long haul complexity, cross site comparison frustration

---

## Q4: Disruption and communication
**Question**: "Has a flight ever been delayed, cancelled, or changed on you? How did you find out, and what was that experience like?"

**Response**:
"Yes — my flight back from London got cancelled once and I found out when I was literally already at the airport and the board just said 'cancelled'. No email, no text, nothing before I left the house. I had to queue for like an hour to get rebooked. If they'd texted me two hours earlier I could have sorted it from home. I also had a delay on my way to Australia and I only found out because someone in the group chat mentioned it — not from the airline."

**Observations**:
* Found out about a cancellation through the airport departure board, with no prior notification
* Significant time and stress were wasted queuing for something that could have been resolved remotely
* Delay information came from a peer network, not the airline, which points to a total communication failure
* Explicitly said a text notification would have changed her behaviour

**Themes**: Proactive delay and cancellation notifications, SMS preferred, early warning reduces impact

---

## Q5: Airport experience
**Question**: "Once you'd booked, how did you know where to go at the airport — which terminal, where to check in, where to collect your bags? What helped or confused you?"

**Response**:
"Leeds Bradford is small so it's fine, but when I flew from Heathrow it was a nightmare. I didn't know which terminal until I Googled it the morning of. And baggage reclaim — I just follow everyone else honestly. I never know in advance which carousel it'll be, you just have to look at the boards when you land. It would be so useful if that was in the app or on the booking confirmation — like 'your flight lands at Terminal 2, baggage reclaim belt 4' — even if it updated last minute."

**Observations**:
* Relies on Google rather than the booking system for terminal information
* Baggage reclaim is entirely reactive, with no pre trip information available
* Explicitly described her ideal: terminal and belt information embedded in the booking, with real time updates
* Large airports like Heathrow are significantly more confusing than regional ones

**Themes**: Terminal information in booking, real time baggage updates, large airport complexity

---

## Q6: Travelling with others
**Question**: "Have you ever booked flights for more than one person — family, friends, colleagues? How did the seating work out, and was there anything awkward about that process?"

**Response**:
"I've booked for me and a friend a few times. The seating is always a bit stressful — you add two passengers but then the seat map doesn't make it obvious which seats are next to each other, and if you don't pay extra they'll just put you wherever. We ended up in different rows once which was really annoying for a 2 hour flight. I imagine if you had kids that would be genuinely awful."

**Observations**:
* Seat map does not clearly show adjacent available seats for group bookings
* Default seat assignment actively splits passengers unless extra is paid
* Unprompted drew a comparison to travelling with children, which validates the family seating user story

**Themes**: Group seating, adjacent seat visibility, default assignment behaviour

---

## Q7: Trust and security
**Question**: "How much do you trust flight booking websites with your personal and payment details? Has anything ever made you hesitant to complete a booking?"

**Response**:
"I'm pretty comfortable with the big airlines — I've saved my card on a few of them. Third party booking sites I'm more wary of. I had a thing once where a site was showing a price and then at the very last step added like £30 of fees that weren't mentioned before. I didn't book in the end. I think as long as the price is clear upfront and it looks like a proper website I'm fine."

**Observations**:
* Trusts established airlines but not third party aggregators
* Hidden fees at checkout are a trust breaker and caused her to abandon a booking
* Judges trustworthiness partly by the visual professionalism of the site

**Themes**: Price transparency, trust signals, hidden fee frustration

---

## Q8: Wishlist
**Question**: "If you could change one thing about any flight booking website you have used, what would it be?"

**Response**:
"Honestly the notifications thing — just text me if something changes. I shouldn't have to check the app or find out at the airport. And maybe make it clearer when I'm a frequent flyer — I've got status with one airline and half the time the desk staff don't seem to know, I have to tell them myself. It feels like the system isn't joined up."

**Observations**:
* Unprompted raised two distinct issues: notifications and frequent flyer recognition
* Frequent flyer status is not surfaced to staff automatically, so she has to advocate for herself
* Describes the system as "not joined up", which is a key insight about data visibility for staff

**Themes**: Proactive notifications, frequent flyer status visibility for staff

---

## Scope Clarification Questions

| Question | Answer |
|---|---|
| Do you typically book on mobile or desktop? | Mobile — always on her phone |
| Do you use loyalty/frequent flyer programmes? | Yes — has status with one airline, flies frequently enough to accumulate points |
| Do you travel with children or people who need accessibility support? | No, but mentioned families unprompted |
| Do you use filters when searching — price, time, stopovers? | Yes — price cap, max stopovers, departure time are her main filters |
| Do you prefer email, SMS, or app notifications for flight updates? | SMS — "I actually read texts, emails get buried" |

---

## Summary

### Top pain points identified
1. No proactive SMS notification when a flight is delayed or cancelled, so she found out at the airport
2. Filters do not work reliably or persist between searches, especially on long haul routes
3. Frequent flyer status is not visible to staff, so she has to tell them herself every time

### Needs confirmed (aligns with existing user stories)
* Online booking without needing to call
* Price, stopover, and time filters
* Text notification for delays and cancellations
* Terminal and baggage information in real time
* Staff being able to identify frequent flyer status
* Filter state should persist when a user navigates back, which is a small but high friction issue
* Price should be fully transparent at the start of the booking flow, not revealed at checkout

### Quotes worth keeping
* "I'd never call — that feels really outdated."
* "If they'd texted me two hours earlier I could have sorted it from home."
* "I've got status with one airline and half the time the desk staff don't seem to know — I have to tell them myself."
* "I just want to say — show me flights under £900, max one stopover, departing after 10am — and get that list."

---

## Job Story Ideas

* "When my flight is delayed or cancelled, I want to receive an SMS immediately, so I can rebook or adjust my plans before travelling to the airport."
* "When I am searching for a long haul flight, I want to set a price cap, maximum stopovers, and departure time window simultaneously, so I can get a shortlist without comparing across multiple websites."
* "When I arrive at an airline desk as a frequent flyer, I want my status to be visible to the staff automatically, so I receive the priority service I am entitled to without having to explain it myself."

---

## Actions / Follow ups
| Action | Owner | By When |
|---|---|---|
| Use Maddie's filter feedback to prioritise persistent filter state in search UI | | |
| Use frequent flyer visibility quote in demo narrative — strong real world evidence | | |