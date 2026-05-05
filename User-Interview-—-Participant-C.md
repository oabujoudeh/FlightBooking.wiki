# User Interview — Flight Booking System
## Participant C — "Iglofi-Majipango the Susquatch"

## Meeting Details
**Date**: 20/02/2026

**Participant Pseudonym**: Participant C

**Interviewer(s)**: EDITH

**Location**: Online

**Consent**: ☑ Confirmed verbally

**Duration**: ~10 minutes

---

## Context
This is a peer needs-finding interview. The responses to this interview were translated from Chinese. The goal is to understand how real users currently experience flight booking — what works, what frustrates them, and what they wish existed. Findings will be used to validate and refine our user stories and personas.

---

## Q1: Recent booking experience
**Question**: "Think about the last time you booked a flight — walk me through the process from searching to getting your confirmation. What did you use?"

**Response**:
"I booked through the Cathay Pacific official website, selects the flights and specific dates. Because it was a connecting flight, I got a discount during the booking, a full-fare Premium Economy ticket was available at half price."

**Observations**:
- Chose the airline's official website over third-party OTAs, suggesting a preference for direct booking when fare advantages are present
- The connecting itinerary was the specific trigger for going direct, the discount was only accessible through the official channel

**Themes**: Direct airline preference for fare optimization, connecting flight complexity, price-driven platform choice

---

## Q2: Pain points
**Question**: "What frustrated you most about that experience? Was there anything that made you think 'this should be easier'?"

**Response**:
"I had 20,000 miles and wanted to use them to offset part of the cost, but during the payment stage I simply couldn't find where to apply miles as a payment method."

**Observations**:
- User had clear intent to use miles but was blocked by poor information architecture, the redemption option was either hidden or absent at the payment stage
- Frustration was not about the miles program itself but about interface discoverability
- This represents a missed conversion moment for the airline: the user was willing to spend loyalty currency but the UI failed to facilitate it

**Themes**: Loyalty redemption friction, payment stage UX failure, discoverability as a core pain point

---

## Q3: Finding the right flight
**Question**: "Tell me about a time you had trouble finding the right flight — maybe the filters weren't helpful, or there were too many results. How did you handle it?"

**Response**:
"Last year I was trying to use miles to book an ANA flight, but within my target dates I couldn't find any information about that flight at all. Fortunately, five days before departure, the flight finally showed up on the website."

**Observations**:
- The flight existed operationally but was not surfaced in the award booking interface within the user's search window, a transparency failure, not an availability failure
- User adopted a passive workaround (checking back repeatedly) rather than contacting support, suggesting low confidence that human assistance would resolve the issue
- The 5-days-before resolution created unnecessary anxiety and constrained the user's planning flexibility

**Themes**: Award inventory visibility gap, passive workaround behavior, last-minute resolution anxiety

---

## Q4: Disruption and communication
**Question**: "Has a flight ever been delayed, cancelled, or changed on you? How did you find out, and what was that experience like?"

**Response**:
"I once booked a 9am flight but overslept and didn't wake up until 8:30am. Luckily, the airline had sent a text message that morning saying the flight was delayed until 10:30am, I was so relieved I hadn't missed it."

**Observations**:
- The proactive delay notification via SMS functioned as an accidental safety net, the user benefited from it without having sought it out
- Positive experience was entirely dependent on the airline's outbound communication, not on any action the user took
- This highlights how much emotional weight a single well-timed notification can carry, it converted a near-disaster into relief

**Themes**: Proactive notification as trust-builder, passive reliance on airline communication, emotional stakes of real-time updates

---

## Q5: Airport experience
**Question**: "Once you'd booked, how did you know where to go at the airport — which terminal, where to check in, where to collect your bags? What helped or confused you?"

**Response**:
"The day before boarding, the airline sends an online check-in email to your inbox, where you can choose your seat and find all the information you need."

**Observations**:
- The check-in email is treated as the single authoritative source for pre-airport information: terminal, seat, and logistics all consolidated there
- User expressed no confusion, suggesting the email format met expectations for this particular airline
- Reliance on a single touchpoint (email) creates vulnerability, if that email is missed or goes to spam, the user has no fallback navigation strategy

**Themes**: Email as primary information hub, single-channel dependency, pre-departure communication effectiveness

---

## Q6: Travelling with others
**Question**: "Have you ever booked flights for more than one person — family, friends, colleagues? How did the seating work out, and was there anything awkward about that process?"

**Response**:
"On wide-body aircraft, it's best to find seats side by side. So far there haven't been any awkward situations. Last month I booked flights to Bangkok with a connection in Hong Kong with seat layouts of 1-2-1 and 2-2-2, we basically just chose positions where the two of us could sit together."

**Observations**:
- User demonstrated above-average spatial literacy around aircraft cabin layouts (1-2-1 vs 2-2-2), actively using this knowledge to secure adjacent seats
- No friction was reported, but this fluency is not universal, the smooth experience depended on the user already knowing what seat configurations to look for
- Group booking complexity was managed through personal expertise rather than platform guidance

**Themes**: Cabin layout literacy as a self-service skill, group seating dependency on user knowledge, platform leaving expertise gaps unfilled

---

## Q7: Trust and security
**Question**: "How much do you trust flight booking websites with your personal and payment details? Has anything ever made you hesitant to complete a booking?"

**Response**:
"Not really, domestic platforms and airline official websites are both trustworthy in my experience."

**Observations**:
- Trust is largely unconditional within familiar platform categories, no specific security features or signals were cited as trust-builders
- The user distinguishes implicitly between trusted channel types (official airline sites, domestic platforms) and presumably less-trusted ones, though no negative examples were offered
- Absence of hesitation may reflect habituation rather than informed trust, the user has not encountered a breach or incident that would prompt re-evaluation

**Themes**: Category-based platform trust, habituation over informed security awareness, low payment anxiety in familiar contexts

---

## Q8: Wishlist
**Question**: "If you could change one thing about any flight booking website you have used, what would it be?"

**Response**:
"I'd call out Air Canada's website specifically: every time I refresh the page, I have to log in all over again, and it requires phone verification each time too."

**Observations**:
- The pain point is specific and technical: session persistence failure combined with a high-friction MFA step creates a disproportionate authentication burden
- The user remembered this experience strongly enough to name the airline unprompted: negative authentication UX has lasting brand impact
- This is a fixable engineering issue that is costing the airline goodwill; the frustration is not with security itself but with unnecessary repetition of a secure step

**Themes**: Session management as UX failure, MFA friction vs. perceived security benefit, authentication experience as brand touchpoint

---

## Scope Clarification Questions
*Use these only if relevant to this participant — do not force them.*

| Question | Answer |
|---|---|
| Do you typically book on mobile or desktop? | Both, whichever is more convenient at the moment |
| Do you use loyalty/frequent flyer programmes? | Yes, frequently browse for mileage tickets |
| Do you travel with children or people who need accessibility support? | No |
| Do you use filters when searching — price, time, stopovers? | Yes, mainly price |
| Do you prefer email, SMS, or app notifications for flight updates? | Prefers email |

---

## Summary

### Top pain points identified
1. Mileage redemption entry is invisible at the payment stage, user had clear intent to redeem but could not find where to do so
2. Award inventory is not transparently surfaced, an ANA flight existed but was hidden from search results until five days before departure, forcing repeated manual checking
3. Airline official websites have poor session management, re-authentication on every page refresh adds unnecessary friction and damages brand perception

### Needs
- Visible, prominent miles redemption option at the payment stage
- Real-time award seat inventory transparency: if a flight exists, it should appear in search results within a reasonable booking window
- Persistent login sessions on airline websites, especially for users managing multi-passenger or multi-leg itineraries
- Proactive flight status SMS or push notification, the user benefited from one by chance, but should be able to rely on it by design
- Pre-departure email as a consolidated information hub: terminal, check-in location, and baggage reclaim all in one place, which this user already expects and relies on

### Quotes worth keeping
> "I had 20,000 miles and just couldn't find where to use them."
> "The flight was there, it just didn't show up until five days before."
> "Every time I refresh the page I have to log in all over again, and it asks for phone verification too."
> "I was so relieved I hadn't missed it."
> "We just looked for seats where the two of us could sit together."

---

## Job Story Ideas

- "When I am paying for a flight on an airline's official website, I want a clearly labelled option to apply my miles at checkout, so I can use the loyalty currency I have already earned without having to hunt for a hidden entry point."
- "When I am searching for award flights within a target date range, I want available flights to appear in search results well in advance of departure, so I can plan and book with confidence rather than repeatedly checking the website and hoping the flight surfaces."
- "When my flight is delayed, I want an SMS or push notification sent to me proactively, so I can adjust my morning plans rather than relying on a lucky coincidence to avoid missing my flight."

---

## Actions / Follow-ups
| Action | Owner | By When |
|---|---|---|
|  | | |
|  | | |
