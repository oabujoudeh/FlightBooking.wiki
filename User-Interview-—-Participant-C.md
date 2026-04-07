# User Interview — Flight Booking System
## Participant C — Sarah

## Meeting Details
**Date**: 20/02/2026

**Participant Pseudonym**: Participant C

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
"We went to Tenerife last summer — me, my husband, and our two kids. I booked it on my laptop because honestly doing something like that on my phone feels too fiddly when you've got four passengers and luggage options and all that. I used EasyJet I think. I searched the dates, picked one that wasn't too early because getting kids up at 4am is a nightmare, added everyone in, chose some seats, paid. It took maybe half an hour because I kept second-guessing whether I was picking the right seats. I got the confirmation email and printed it off."

**Observations**:
- Deliberately avoided early morning departures — departure time filtering driven by family logistics
- Chose desktop because multi-passenger mobile flows feel unmanageable
- Seat selection caused hesitation and uncertainty during checkout
- Printed confirmation email — suggests she values physical backup / lower digital confidence

**Themes**: Family booking, desktop for complex flows, seat uncertainty, departure time filtering

---

## Q2: Pain points
**Question**: "What frustrated you most about that experience? Was there anything that made you think 'this should be easier'?"

**Response**:
"The seat map was really confusing. There were some seats highlighted in different colours — I think some were extra legroom, some were paid, some were free — but it wasn't obvious which was which. I was just clicking around trying to get four seats together and I wasn't totally sure what I was paying for until I got to the payment page. And then right at the end there were extra charges I hadn't budgeted for — something about choosing seats and a booking fee. It felt sneaky. I nearly abandoned it at that point."

**Observations**:
- Seat map colour coding was unclear — different tiers were not legible without prior knowledge
- Tried to manually find four adjacent free seats without guidance from the system
- Unexpected fees at checkout nearly caused booking abandonment
- "It felt sneaky" — strong trust violation linked to late price disclosure

**Themes**: Seat map legibility, family seating UX, hidden fees, checkout trust

---

## Q3: Finding the right flight
**Question**: "Tell me about a time you had trouble finding the right flight — maybe the filters weren't helpful, or there were too many results. How did you handle it?"

**Response**:
"When we were trying to find flights for four people that fit our school holiday dates the prices were all over the place. If you move by even one day the price changes completely. I was going back and forth on the calendar view trying to find the cheapest day that still worked for us. There's no way to say 'find me the cheapest weekend departure in this two-week window' — you just have to click through each day and hope. My husband was also looking on his laptop at the same time, comparing. We probably spent an hour just on that stage."

**Observations**:
- School holiday constraints narrow the window significantly but prices spike exactly then
- Calendar view used but no flexible-date lowest-price summary available
- Split household effort (two laptops comparing) mirrors Participant A's multi-site comparison pattern
- No mechanism to express "cheapest within a window" — the mental model exists but the tool doesn't support it

**Themes**: Flexible date searching, price-calendar view, peak period pricing, family budget constraints

---

## Q4: Disruption and communication
**Question**: "Has a flight ever been delayed, cancelled, or changed on you? How did you find out, and what was that experience like?"

**Response**:
"Our return flight was delayed by about three hours. I found out because I checked the airline app while we were in the hotel — nothing had come through to tell me. If I hadn't happened to check I'd have gone to the airport at the original time. We ended up stuck in the hotel lobby with two tired kids waiting for it to get late enough to leave. It was fine in the end but really stressful not knowing what was happening. They sent one email while we were in the air home but that was useless at that point."

**Observations**:
- Found out about delay by proactively checking the app — no notification was sent
- Email update arrived after the flight had landed — entirely useless timing
- Children amplify the emotional cost of uncertainty and delays
- Explicitly described checking the app as something she happened to do, not prompted — notification gap

**Themes**: Proactive disruption notification, notification timing, family stress amplified by delays

---

## Q5: Airport experience
**Question**: "Once you'd booked, how did you know where to go at the airport — which terminal, where to check in, where to collect your bags? What helped or confused you?"

**Response**:
"I always have to Google the terminal because it's never obvious from the email. I think it said something like 'check the airport website' which isn't very helpful. At the airport we just followed signs which was fine for check-in, but baggage reclaim was a bit chaotic — there were loads of flights landing at the same time and we were waiting at the wrong belt for five minutes before someone told us. The kids kept wandering off which made it worse. Just knowing the belt number in advance would have made it so much less stressful."

**Observations**:
- Confirmation email deferred to "check airport website" — not self-contained
- At the airport, relied on physical signage and verbal tip from a stranger for baggage belt
- Wasted time at wrong baggage belt — direct cost of missing information
- Family context raises stakes of confusion: children wandering while parents wait

**Themes**: Terminal info in confirmation, baggage reclaim specificity, family airport anxiety

---

## Q6: Travelling with others
**Question**: "Have you ever booked flights for more than one person — family, friends, colleagues? How did the seating work out, and was there anything awkward about that process?"

**Response**:
"Every time I book it's for the whole family. The seating is the most stressful part. I have to make sure my youngest — she's six — is sitting next to me or my husband, not just near us. The seat map doesn't tell you which seats are adjacent, you kind of have to count and squint at it. The first time I booked for all four of us I got confused and we ended up with me and one kid together and my husband and the other kid a row behind, which was fine but it wasn't what I wanted. I've learned to screenshot the map before I confirm because I don't fully trust myself to get it right."

**Observations**:
- Adjacent seating for a young child next to a parent is an explicit safety/care requirement, not a preference
- Seat map provides no adjacency assistance — relies entirely on user spatial reasoning
- Has developed a workaround (screenshot before confirm) to compensate for lack of review step
- Prior booking resulted in non-ideal seating arrangement — validated family seating user story directly

**Themes**: Adjacent seat requirement for family, child safety seating, seat map legibility, lack of confirmation review step

---

## Q7: Trust and security
**Question**: "How much do you trust flight booking websites with your personal and payment details? Has anything ever made you hesitant to complete a booking?"

**Response**:
"I only book direct with the airline now. I used a comparison site once and the price that came up was different on the actual booking page — like it went up mid-flow. I was suspicious something dodgy was going on so I left it and went direct. With the main airlines I'm fine, I've saved my card a couple of times. The main thing that makes me nervous is hidden costs — if the price on the search page isn't what I actually pay I get anxious about whether anything else is being slipped in. I want to know exactly what I'm spending before I put my card in."

**Observations**:
- Now exclusively books direct with airlines after a bad price-bait experience with a comparison site
- Price increase mid-flow was interpreted as suspicious behaviour, not just a dynamic pricing issue
- Explicitly links anxiety about fees to broader uncertainty about the total cost
- Wants to know the final total before reaching payment — full price transparency expectation

**Themes**: Direct airline trust, price consistency throughout flow, hidden fee anxiety, payment confirmation clarity

---

## Q8: Wishlist
**Question**: "If you could change one thing about any flight booking website you have used, what would it be?"

**Response**:
"Make the seating clearer for families. Just have a mode where you say 'I have two kids under ten' and it shows you which blocks of seats are available where you can all sit together — none of this clicking around a tiny map trying to count rows. That would save so much stress. And while I'm at it — tell me the total cost before I get to the payment page. I don't want to type in my card details and then see a number I wasn't expecting."

**Observations**:
- Spontaneously proposed a family-mode seat selection UX — show available family-sized blocks
- "Counting rows" on the current map confirms adjacency is not surfaced visually
- Second request (total cost upfront) is consistent with Participants A and B — price transparency is a cross-participant need
- Both wishes are unprompted and specific — she has clearly thought about these before

**Themes**: Family seating mode, block seat selection, full price visibility before checkout

---

## Scope Clarification Questions
*Use these only if relevant to this participant — do not force them.*

| Question | Answer |
|---|---|
| Do you typically book on mobile or desktop? | Desktop — mobile is too fiddly for multi-passenger bookings |
| Do you use loyalty/frequent flyer programmes? | No — flies once or twice a year, not often enough |
| Do you travel with children or people who need accessibility support? | Yes — two children (ages 6 and 9), youngest must be seated with a parent |
| Do you use filters when searching — price, time, stopovers? | Yes — departure time and price cap, avoids early mornings and multiple stopovers |
| Do you prefer email, SMS, or app notifications for flight updates? | App notification — checks her phone more than email; doesn't like texts from unknown numbers |

---

## Summary

### Top pain points identified
1. Seat map gives no guidance for keeping a family together — adjacency is invisible and selecting seats is stressful
2. Hidden fees revealed at checkout undermine trust and nearly caused booking abandonment
3. No proactive notification when flight is delayed — found out by chance, not by the airline

### Needs
- Family-aware seat selection UX — surface available adjacent blocks rather than requiring manual spatial reasoning
- Full price transparency before payment step — no fee surprises at checkout
- App push notification for flight status changes — timely enough to act on
- Terminal and baggage reclaim information embedded in the booking confirmation
- Flexible date price overview — cheapest day within a holiday window

### Quotes worth keeping
> "It felt sneaky."
> "Just have a mode where you say 'I have two kids under ten' and it shows you which blocks of seats are available."
> "I want to know exactly what I'm spending before I put my card in."
> "I've learned to screenshot the map before I confirm because I don't fully trust myself to get it right."

---

## Job Story Ideas

- "When I am booking flights for my family, I want the seat map to highlight available groups of adjacent seats rather than requiring me to count rows, so I can guarantee my youngest is sitting next to me without guessing."
- "When I am completing a booking, I want to see the full total cost — including all fees — before I enter my payment details, so I am not caught off guard at checkout."
- "When my return flight is delayed, I want a notification sent immediately to my phone, so I can adjust our plans from the hotel rather than arriving at the airport only to wait."

---

## Actions / Follow-ups
| Action | Owner | By When |
|---|---|---|
| Sarah's seat map feedback directly validates the family seating user story — use as evidence in demo narrative | | |
| Price transparency concern echoed by all three participants — elevate to must-have in MoSCoW | | |
