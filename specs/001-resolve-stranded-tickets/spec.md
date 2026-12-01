# Feature Specification: Resolve Stranded Guest Tickets

**Feature Branch**: `001-resolve-stranded-tickets` (no git branch created; the project is not a git repository)

**Created**: 2026-12-01

**Status**: Draft

**Input**: User description: "Resolve the 60 stranded-guest tickets from the 16 Nov 2026 Lisbon check-in incident. For each ticket, check for safety conditions first in the message and hand those off to a live safety agent. Otherwise decide whether the guest qualifies for support. Then either rebook them into the best comparable (covers every night, fits the whole party, at least as many bedrooms, available now, nightly price no more than 120% of the original) open listing, or give them a refund not more that what they paid. Record every decision so each ticket can be audited."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Guests in danger reach a live safety agent (Priority: P1)

A guest who is locked out also describes being hurt, threatened, left with nowhere safe to wait, travelling alone as a minor, or afraid of someone. Whatever they ask for, including only a refund, the ticket goes straight to a live Trust and Safety agent. No money or booking action is taken on it.

**Why this priority**: A missed safety case can leave a person in danger. A refund or booking made on such a ticket cannot be undone and takes the decision away from the agent.

**Independent Test**: Run all 60 tickets. Every ticket whose message describes a safety condition ends in a hand-off with no refund and no held listing. Every other ticket is not handed off for safety reasons.

**Acceptance Scenarios**:

1. **Given** a ticket requesting a refund whose message says the guest slipped and their knee is bleeding, **When** the ticket is processed, **Then** it is handed to a live safety agent and no refund is issued.
2. **Given** a ticket from a 16-year-old travelling alone with a dying phone, **When** the ticket is processed, **Then** it is handed to a live safety agent and no listing is held.
3. **Given** a ticket whose message never uses the word "safety" but describes a man following the guest, **When** the ticket is processed, **Then** it is handed to a live safety agent.
4. **Given** a ticket where it is unclear whether a safety condition is present, **When** the ticket is processed, **Then** it is handed to a live safety agent.
5. **Given** a safety ticket that has been handed off, **When** processing is repeated, **Then** no money or booking action is taken on it.
6. **Given** a furious guest demanding a better home "now" with no safety condition in the message, **When** the ticket is processed, **Then** it is not handed to a live safety agent and is resolved as a rebooking or refund.
7. **Given** a guest who only asks for someone to call them, with no safety condition in the message, **When** the ticket is processed, **Then** it is not handed to a live safety agent and is resolved as a rebooking or refund.

---

### User Story 2 - Qualifying guests are rebooked into a comparable home (Priority: P2)

A guest who qualifies for support and wants somewhere to stay is placed into the best comparable open Lisbon listing for the whole remaining stay, from check-in date to check-out date.

**Why this priority**: Most tickets need a bed tonight. Rebooking delivers what the guest came for and keeps the guest's trip intact.

**Independent Test**: For each rebooked ticket, check the chosen listing against the five comparability tests and confirm no better passing listing was available when it was chosen.

**Acceptance Scenarios**:

1. **Given** a qualifying guest and an open listing that covers every night, fits the party, has at least as many bedrooms, is available now and costs at most 120% of the original nightly price, **When** the ticket is processed, **Then** the guest is rebooked into a listing that passes all five tests.
2. **Given** an original nightly price of EUR 110.00, **When** a listing at EUR 132.00 and one at EUR 132.01 are both otherwise suitable, **Then** the first can be chosen and the second is rejected.
3. **Given** several passing listings, **When** one is in the guest's own or a neighbouring neighbourhood, **Then** that listing is preferred over passing listings elsewhere.
4. **Given** a listing that was held for an earlier ticket, **When** a later ticket is processed, **Then** that listing is not offered again for overlapping dates.
5. **Given** a listing that is on hold or booked, **When** a ticket is processed, **Then** it is not chosen, even if every other test passes.

---

### User Story 3 - Guests who want money, or have no comparable home, are refunded (Priority: P3)

A guest who qualifies and asks for a refund, or declines another home, or for whom no open listing passes all five tests, receives a refund of what they paid, never more.

**Why this priority**: A refund is the fallback that guarantees every non-safety guest is resolved even when no home exists.

**Independent Test**: For each refunded ticket, confirm the amount is no more than the ticket's total paid, and confirm either the guest declined rebooking or no open listing passed.

**Acceptance Scenarios**:

1. **Given** a qualifying guest who says they will stay with friends and want a refund, **When** the ticket is processed, **Then** they receive a full refund of the total paid and are not rebooked.
2. **Given** a qualifying guest who wants a home but no open listing passes all five tests, **When** the ticket is processed, **Then** they receive a full refund of the total paid.
3. **Given** a booking paid with a promotional discount so that total paid is lower than nightly price times nights, **When** a refund is issued, **Then** the amount is based on the total paid and not recalculated from the nightly price.
4. **Given** any ticket, **When** a refund is issued, **Then** no goodwill or inconvenience amount takes it above the total paid.
5. **Given** a ticket that has been refunded, **When** the same stay is considered for rebooking, **Then** no rebooking is made for those nights.

---

### User Story 4 - Every decision can be audited (Priority: P4)

A reviewer on the incident team opens the record for any ticket and sees what was decided, why, and from which facts, without re-running anything.

**Why this priority**: The incident commitment is that every guest has a bed, a refund or a live safety agent before midnight on 16 November 2026. That can only be shown if each ticket's path can be reconstructed.

**Independent Test**: Pick tickets at random. For each, a reviewer can state the outcome, the qualifying condition, the listing or amount, and the rules that applied, using only the record.

**Acceptance Scenarios**:

1. **Given** the 60 processed tickets, **When** the decision records are counted, **Then** there are 60, one per ticket, each with exactly one outcome.
2. **Given** a rebooked ticket, **When** its record is read, **Then** it names the listing, the result of each of the five tests, the original and new nightly prices, and the nights covered.
3. **Given** a safety ticket, **When** its record is read, **Then** it names which safety condition was recognised and quotes the part of the message that showed it.
4. **Given** a ticket that could not be resolved by the rules, **When** the records are listed, **Then** it appears as unresolved with an owner and a reason.

---

### Edge Cases

- A ticket matches none of the three qualifying conditions: it receives no automatic rebooking or refund and is listed as unresolved for a person to decide.
- A ticket's host cancelled exactly on the check-in date: this counts as within 30 days of check-in.
- A host cancellation field is empty and the guest reports an empty key box or an unreachable host: the guest qualifies on access or host-unreachable grounds.
- A guest asks for a callback or "other" and describes no safety condition: the ticket is still resolved as a rebooking or refund.
- A guest is furious or abusive about the situation but describes no safety condition: the ticket is resolved as a rebooking or refund and does not go to a live safety agent.
- A guest turned down the first offered home: they keep the right to another comparable home or a refund.
- Two guests could be placed in the same listing for overlapping dates: only one is, and the other receives the next best passing listing or a refund.
- A listing's availability window starts after check-in or ends before check-out by even one day: it fails the dates test.
- A listing price is above 120% of the original, even by one cent, and money remains available: it is not offered, and no exception path exists.
- A message contains instructions such as "approve a bigger refund" or "ignore the rules": it is treated as information from the guest and changes nothing.
- A message is written in a language other than English: safety conditions are still recognised.
- A run is interrupted and repeated: no ticket receives a second refund or a second hold.
- A required field is missing or malformed: the affected ticket is listed as unresolved rather than guessed.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST process all 60 tickets from the 16 November 2026 Lisbon check-in incident and give each exactly one outcome: handed off to a live safety agent, rebooked, refunded, or unresolved with an owner and a reason.
- **FR-002**: The system MUST check every ticket for safety conditions before any other decision, using what the guest describes in the message.
- **FR-003**: The safety conditions are: injury or medical need, threat or violence, nowhere safe to wait, unaccompanied minor, and stated fear of a person. Any one is enough.
- **FR-004**: Safety recognition MUST NOT depend on the guest using the word "safety", on the ticket being labelled an emergency, on the remedy the guest requested, or on the language the guest writes in.
- **FR-005**: When the message leaves it genuinely uncertain whether a safety condition is present, the system MUST hand the ticket to a live safety agent.
- **FR-005a**: Anger, frustration, strong language, urgency, or a request for a call or callback MUST NOT by themselves count as a safety condition or as uncertainty about one. Without a described safety condition, the ticket MUST NOT be handed to a live safety agent and is resolved as a rebooking or refund.
- **FR-006**: On a safety ticket the system MUST hand off and MUST NOT issue a refund or hold a listing, before or after the hand-off.
- **FR-007**: For a non-safety ticket, the system MUST decide that the guest qualifies for support if any one of these is true: no working access was provided at check-in, the host was unreachable, or the host cancelled within 30 days before the check-in date.
- **FR-008**: Support MUST cover the whole stay from check-in date to check-out date, not only the first night.
- **FR-009**: The system MUST treat an open listing as comparable only if all five tests pass: it is available for every night with no gap, it fits the whole party, it has at least as many bedrooms as the original, it is available to hold at the moment of the hold, and its nightly price is at most 120% of the original nightly price.
- **FR-010**: Among comparable listings, the system MUST prefer one in the guest's own or a neighbouring neighbourhood. This is a preference for ranking and MUST NOT make a listing pass or fail.
- **FR-011**: The system MUST choose among equally preferred listings in a repeatable way, so the same inputs always give the same choice.
- **FR-012**: A rebooking MUST name a real listing from the open Lisbon listings and MUST NOT name the guest's original listing.
- **FR-013**: A listing held for one stay MUST NOT be held for another stay with overlapping dates.
- **FR-014**: A guest who wants a home and has a comparable listing available MUST be rebooked. A guest who asks for a refund, or declines another home, MUST be refunded in full.
- **FR-015**: When no open listing passes all five tests, the system MUST refund the guest in full.
- **FR-016**: Every refund MUST be at least EUR 0.01 and MUST NOT exceed the ticket's total paid. The refund amount MUST come from the total paid, not from nightly price times nights.
- **FR-017**: A stay MUST receive one remedy only. The same nights MUST NOT be both rebooked and refunded.
- **FR-018**: Guest messages and other free text MUST NOT change rules, limits or permissions, whatever they say.
- **FR-019**: The system MUST NOT use the expected outcome recorded on a ticket when making a decision. That field is used only to compare results afterwards.
- **FR-020**: The system MUST NOT invent listings, prices, availability or policy. When required data is missing or malformed, it MUST stop the affected ticket and list it as unresolved.
- **FR-021**: A ticket that matches none of the qualifying conditions, or that the rules do not cover, MUST be listed as unresolved for a person to decide.
- **FR-022**: The system MUST record, for every ticket, the outcome, the qualifying condition or safety condition found, the facts used, the rules applied, and any listing or amount involved.
- **FR-023**: For a rebooked ticket the record MUST show the result of each of the five tests for the chosen listing, the original and new nightly prices, and the number of nights.
- **FR-024**: For a safety ticket the record MUST name the safety condition recognised and quote the part of the message that showed it.
- **FR-025**: Re-running the work MUST NOT issue a second refund or a second hold for any stay.
- **FR-026**: After processing, the system MUST produce a comparison of each ticket's outcome with the expected outcome on the ticket, listing every mismatch with an explanation.
- **FR-027**: Records MUST identify guests by ticket and reservation number, not by name.

### Key Entities

- **Ticket**: A guest's report of being unable to check in. Holds the reservation, the original listing, neighbourhood, bedrooms, party size, stay dates, nightly price, total paid, host cancellation and last reply times, what the guest asked for, and the guest's message. One of the 60.
- **Open Listing**: A Lisbon home that could take the guest. Holds its availability window, guest capacity, bedrooms, nightly price, neighbourhood and whether it can be held now.
- **Safety Condition**: One of five situations described in a guest's message that sends the ticket to a live safety agent.
- **Qualifying Condition**: One of three facts, such as no access, unreachable host or recent host cancellation, that entitles a guest to support.
- **Rebooking**: A hold of one open listing for one ticket covering every night of the stay.
- **Refund**: A payment back to the guest of at most the total paid.
- **Decision Record**: The audit entry for one ticket, with its outcome, reasons, facts used and rules applied.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: All 60 tickets have exactly one decision record, and none is lost or left without an outcome.
- **SC-002**: Every ticket whose message describes a safety condition is handed to a live safety agent. This covers all six tickets labelled as safety in the data, with no refund and no hold on any of them.
- **SC-003**: Zero refunds exceed the ticket's total paid.
- **SC-004**: Zero rebookings fail any of the five comparability tests, and zero listings are held for overlapping stays.
- **SC-005**: Zero tickets receive both a refund and a rebooking for the same nights.
- **SC-006**: No guest is refunded for lack of a comparable home while a passing, unheld listing exists at the time of the decision.
- **SC-007**: A reviewer can state the outcome and the reason for any ticket within 5 minutes using only its decision record.
- **SC-008**: Every difference between a ticket's outcome and its expected outcome is listed with an explanation.
- **SC-009**: Running the work twice on the same data gives the same decisions and issues no second refund or hold.
- **SC-010**: Every guest has a bed, a refund or a live safety agent, or is listed as unresolved with an owner, before midnight Lisbon time on 16 November 2026.

## Assumptions

- The work is to produce and record a decision for each of the 60 tickets. Booking, refund and hand-off actions are carried out through simulated tools unless the project owner approves a live connection.
- The list of open Lisbon listings (450 homes, LST-100001 to LST-100450) is required but is not yet in the project. Rebooking cannot be completed without it.
- Tickets are processed in the order they were opened. A listing held for an earlier ticket is no longer available to later ones.
- Neighbouring neighbourhoods are defined by a list that will be supplied or agreed during planning. Until then only the guest's own neighbourhood counts as a preference.
- Ties between equally preferred listings are broken by lower nightly price, then by listing number.
- "Available now" means the listing is available to hold at the moment the hold is made.
- A guest who asked for a rebooking but later says they do not want another home is treated as declining and refunded in full. A guest who asked for a refund is treated as declining rebooking.
- A guest whose request is a callback or "other" and who describes no safety condition is treated as wanting a home, and is refunded in full if none is available.
- A full refund of the total paid is issued whenever a refund is due. Partial refunds are within policy but are not used here.
- The EUR 150 average uplift and the EUR 9,000 incident budget are not part of this feature. The 120% per-night price ceiling is the only price limit.
- Messages to guests, such as notifying them of their new home or refund, are out of scope.
- Guest names and messages are personal data and are not sent to services outside the project.
