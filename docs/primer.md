# The domain in one sitting

A yacht hire is a promise about days: this boat, these dates, at this marina, ready to
sail. Between the booking and the handover the calendar is everything. A boat can be in
only one place, a skipper can be on only one boat, and the weather, the yard and the last
hire's damage all get a say before the lines come off.

As a page: [diagrams/primer.html](./diagrams/primer.html).

## How it differs from gshop

gshop is gluon's e-commerce exemplar: browse, basket, checkout, pick and ship. A yacht
hire looks the same until three things bite.

| | gshop | gYachting |
| --- | --- | --- |
| **What's sold** | Items from stock; one sold is one gone | Days on a **resource** (a boat, a skipper) that comes back; a booking takes the resource's **availability** for those days |
| **The basket** | Independent lines | A boat for some days, and, unless the customer can sail **bareboat**, a **skipper** for the same days: both free on every day, or no booking |
| **Money** | Charged at checkout | A **booking deposit** to book, the **balance** before the hire, a **security deposit** held at handover and released, or partly kept, after the return check |

## The sides

| Side | Wants |
| --- | --- |
| **Customer** | The right boat on the days they have off, with a skipper if they need one, and no surprises at the pontoon. |
| **Marina operations** | Runs the fleet: which boats are for hire, their day rates by season, and the days they're out for maintenance. |
| **Skipper** | Freelance, sets the days they're available; wants hires that fit their calendar and a boat that's ready. |
| **Dock hand** | Hands boats over and checks them back in: briefing, inventory, fuel, damage. |

## Where the money goes

An illustrative three-day hire of a 38-foot sailing yacht in high season, with a skipper.
Real charter prices vary widely; these are round numbers.

| Line | When | Amount |
| --- | --- | ---: |
| *Sea Breeze*, 38 ft, Fri–Sun, 3 days at £450 | Booking | £1,350.00 |
| Skipper, 3 days at £200 | Booking | £600.00 |
| Final clean | Booking | £80.00 |
| **Hire total** | Booking | **£2,030.00** |
| Booking deposit, 30% | Booking | £609.00 |
| Balance | 4 weeks before | £1,421.00 |
| *Security deposit, held on the card* | Handover | *£1,500.00* |
| Fuel, 18 L at £2.00 | Return | £36.00 |
| Lost winch handle | Return | £45.00 |
| **Kept from the security deposit** | After the return check | **£81.00** |

The rest of the security deposit, £1,419, is released.

## A hire's life, against the calendar

1. **Mar — boat found** (customer). *Sea Breeze* is free Fri 12 – Sun 14 June; so is a
   skipper.
2. **Mar — held** (platform). Boat and skipper held for those three days while the
   customer checks out; nobody else can take them.
3. **Mar — booked** (customer). Deposit paid; the hold becomes a booking on both
   calendars.
4. **May — balance paid** (customer). Four weeks before the hire.
5. **Thu 11 — boat readied** (dock hand). Cleaned, fuelled, inventory checked after the
   last hire.
6. **Fri 12, 09:00 — handover** (dock hand). Crew list, briefing, inventory signed;
   security deposit held.
7. **Fri–Sun — sailing** (customer, skipper). Out and back to the marina; the skipper's
   in charge.
8. **Sun 14, 17:00 — returned** (dock hand). Fuel topped up, inventory and hull checked,
   damage noted.
9. **Mon 15 — settled** (platform). Fuel and damage taken from the security deposit; the
   rest released; receipt sent.
10. **Mon 15 — free again** (platform). *Sea Breeze* back on the calendar after the
    turnaround day.
11. **Later — put right** (support). A disputed damage charge reviewed and refunded.

## Where it goes wrong

| What happens | Usual handling |
| --- | --- |
| The boat is free but no skipper is | Not bookable with a skipper; other dates or boats offered |
| The hold lapses before checkout | Boat and skipper released for others; customer searches again |
| Two customers try to book the same days | The first hold wins; the second is told the days have gone |
| The boat fails its pre-hire check | Swapped for a similar boat, or the hire cancelled and refunded |
| The skipper falls ill | Another skipper from those free; if none, hire moved or refunded |
| Weather too bad to sail | Skipper or marina decides; often days moved, sometimes credited |
| Late return | A late-return charge; the next hire's turnaround squeezed |
| Damage found at the return check | Repair cost taken from the security deposit, up to its amount |
| Customer cancels | Refund by how far ahead: full, part, or deposit kept |
| Customer claims bareboat but isn't qualified | Refused at handover unless a skipper is free; sometimes offered a skipper |

## Words the domain uses

- **Resource**: something with a calendar that can be booked: a boat, a skipper.
- **Availability**: the days a resource is free; what's left once bookings, holds and
  blocks are taken out.
- **Hold**: days on one or more resources kept for one customer for a short time while
  they check out; it lapses unless they book.
- **Booking**: days taken on one or more resources by a paid hire.
- **Block**: days a resource isn't for hire: maintenance, a skipper's day off.
- **Turnaround**: the gap a boat needs between hires to be cleaned and checked.
- **Hire (charter)**: one booking of a boat for one or more whole days.
- **Bareboat**: hired without a skipper; the customer, or someone in their crew, is
  qualified to sail it.
- **Skippered**: hired with a professional skipper in charge.
- **Qualification**: the certificate that lets a customer sail bareboat, such as a
  recognised day skipper or coastal skipper certificate.
- **Day rate**: the price of a boat, or a skipper, for one day; boats' rates change with
  the season.
- **Booking deposit**: the part of the hire paid to book.
- **Balance**: the rest of the hire, due some weeks before it.
- **Security deposit**: held on the card at handover against fuel and damage; released,
  or partly kept, after the return check.
- **Handover**: the boat passed to the crew: briefing, inventory, deposit.
- **Return check**: the boat checked back in: fuel, inventory, hull, damage.
- **Marina, berth, pontoon**: where the boats live; one marina in gYachting.
