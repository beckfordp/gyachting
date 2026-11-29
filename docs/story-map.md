# Story map

Jeff Patton's form. The backbone runs left to right in the order the work happens, from
setting up the fleet to putting things right; each release below it is a thin, usable
path end to end, not a component. Personas: [personas.md](./personas.md). *(seeded)*
marks a stand-in that is seeded data, not a built story. As a page:
[diagrams/primer.html](./diagrams/primer.html#map).

## Backbone

| # | Activity | Who | Steps |
| --- | --- | --- | --- |
| A1 | Run the fleet | Marina ops | Set up boats · Set day rates · Block days |
| A2 | Run the skippers | Skipper | Set my availability · See my hires |
| A3 | Find a boat | Customer | Choose dates · See what's free · Add a skipper |
| A4 | Book | Customer | Hold the days · Pay · Get confirmation |
| A5 | Change my mind | Customer | Move the dates · Cancel |
| A6 | Hand over | Dock hand | Ready the boat · Hand over |
| A7 | Return | Dock hand | Check the boat back in · Record fuel and damage |
| A8 | Settle | Customer | Pay what's owed · Hear what changed |
| A9 | Make it right | Support | Look up a hire · Refund |

## R0 — Walking skeleton

One marina, a small seeded fleet and two skippers: a hire goes from search to return, with
and without a skipper.

| Step | Stories |
| --- | --- |
| Set up boats | *(seeded)* Fleet seeded: boats with names, sizes and a day rate each |
| Set day rates | *(seeded)* One day rate per boat, all year |
| Set my availability | *(seeded)* Skippers seeded, available every day |
| Choose dates | Pick a start date and a number of days |
| See what's free | Boats free on every day of the hire |
| Add a skipper | Bareboat or skippered: skippered shows only boats with a skipper free too |
| Hold the days | Boat, and skipper if wanted, held together, or neither |
| Pay | Pay the hire in full with a saved test card; the hold becomes a booking |
| Get confirmation | Email: the hire booked |
| See my hires | The skipper's booked hires |
| Hand over | Today's handovers · Mark handed over |
| Check the boat back in | Today's returns · Mark returned |
| Hear what changed | Email: returned, hire complete |
| Look up a hire | See a hire and its timeline |

## R1 — Real availability

The calendar is the product: held, blocked, turned around and changeable.

| Step | Stories |
| --- | --- |
| Set up boats | Staff sign in · Add, edit, retire a boat |
| Set day rates | Day rates by season |
| Block days | Block a boat for maintenance · Block refused when it would break a booking · Turnaround day after each hire |
| Set my availability | Skipper signs in · Skipper sets available and blocked days |
| See what's free | Fleet calendar for marina ops · Nearest free dates offered |
| Hold the days | Hold lapses after fifteen minutes, then released · Two customers, one boat: the first hold wins |
| Pay | Booking deposit to book · Balance due before the hire |
| Move the dates | Move a hire to free days, boat and skipper together |
| Cancel | Cancel, refund by how far ahead |
| See my hires | Skipper told of new and changed hires |
| Hear what changed | Reminder before a hold lapses · Reminder: balance due |

## R2 — Real handovers

The boat comes back, and what comes back settles the money.

| Step | Stories |
| --- | --- |
| Add a skipper | Bareboat needs a qualification on file |
| Ready the boat | Pre-hire checklist · Boat fails the check: swap for a similar one or cancel |
| Hand over | Inventory signed at handover · Security deposit held |
| Check the boat back in | Return checklist: fuel, inventory, hull |
| Record fuel and damage | Fuel charged · Damage recorded with a note and a photo |
| Pay what's owed | Fuel and damage taken from the security deposit; the rest released |
| Hear what changed | Told what was kept from the deposit and what's released |

## R3 — Trust and care

When the weather or the boat lets the customer down, it's put right quickly.

| Step | Stories |
| --- | --- |
| Find a boat | Boat pages with photos and specs · Book my boat again |
| Hand over | Crew list before the hire |
| Move the dates | Weather: move the hire or take a credit |
| See my hires | Skipper falls ill: another free skipper assigned, or the customer told |
| Return | Late return charged |
| Look up a hire | Handover and return checks on the timeline |
| Refund | Refund a disputed damage charge · Credit for a hire lost to the weather |

## Later, not sliced yet

Several marinas, one-way hires · Flotillas · Half-day and evening hires · Extras (dinghy,
paddleboards, provisioning) · Crew and hostess as further resources · Dynamic pricing by
demand · Owner boats in the fleet (charter management) · Reviews · Live weather and tides ·
Waitlist for a full weekend
