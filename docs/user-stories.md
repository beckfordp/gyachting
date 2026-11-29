# User Stories — R0, walking skeleton

From the [story map](./story-map.md), release R0: one marina, a small seeded fleet and two
skippers; a hire goes from search to return, with and without a skipper. Personas:
[personas.md](./personas.md).

Status: draft, first pass. Which service does each task is decided as the stories start;
open questions that change them are in [open-questions.md](./open-questions.md). R1–R3
are written from the map once R0 is under way.

## US-1 — Seed a marina
As the platform, the skeleton starts with a marina's fleet and its skippers seeded, so
every side can be exercised before marina operations has screens.
- Seeded data, not features: no staff sign-in, no blocks, one day rate per boat.
- Every boat and skipper is a resource with an empty calendar.

### Tasks
- [ ] US-1.1: seeded fleet: four boats with names, length, berths and a day rate
- [ ] US-1.2: seeded skippers: two, with a day rate, available every day
- [ ] US-1.3: boats and skippers registered as resources with availability

## US-2 — See what's free
As a customer (Dan), I choose a start date and a number of days and see the boats free on
every one of them, so I only look at boats I can have.
- A boat booked or held on any day of the range isn't shown.
- Each boat shows the hire price for the range.

### Tasks
- [ ] US-2.1: boats free for a date range, with the hire price

## US-3 — Add a skipper
As a customer (Aisha), I say I want a skipper and see only the boats with a skipper free
too, so I don't find a boat nobody can sail for me.
- Skippered: a boat is shown only if at least one skipper is free on every day.
- Bareboat in R0 is the customer's word; a qualification on file comes in R2.
- The skipper's day rate is added to the price.

### Tasks
- [ ] US-3.1: bareboat or skippered on the search
- [ ] US-3.2: skippered search: boats with a skipper free for the range, priced with the
  skipper

## US-4 — Hold the days
As a customer, the boat, and a skipper if I asked for one, are held for my days while I
pay, so nobody takes them from under me.
- Boat and skipper are held together or not at all (open question 2).
- In R0 a hold is released when paid or abandoned; it lapsing on a timer is R1 (open
  question 1).

### Tasks
- [ ] US-4.1: hold several resources for a date range, all or nothing
- [ ] US-4.2: release a hold

## US-5 — Book and pay
As a customer, I pay the hire in full with a saved test card and the hold becomes a
booking, so the boat is mine for those days.
- Payment in full at booking; deposit and balance are R1 (open question 6).
- A payment that fails releases the hold.

### Tasks
- [ ] US-5.1: checkout creates the hire for the held boat, skipper and dates
- [ ] US-5.2: payment for the hire total
- [ ] US-5.3: paid hold becomes a booking on each resource's calendar

## US-6 — Get confirmation
As a customer (Aisha), I'm emailed the hire: boat, dates, skipper, marina, price, so I
can tell the crew.

### Tasks
- [ ] US-6.1: email when the hire is booked

## US-7 — See my hires
As a skipper (Tom), I see the hires I'm booked on, with the boat and the dates, so I know
where I'm needed.

### Tasks
- [ ] US-7.1: a skipper's booked hires

## US-8 — Hand over
As a dock hand (Kofi), I see today's handovers and mark each one handed over, so the hire
has started.

### Tasks
- [ ] US-8.1: today's handovers
- [ ] US-8.2: mark a hire handed over

## US-9 — Check the boat back in
As a dock hand, I see today's returns and mark each one returned, so the hire is complete
and the customer hears so.
- No fuel or damage charges in R0 (R2).

### Tasks
- [ ] US-9.1: today's returns
- [ ] US-9.2: mark a hire returned
- [ ] US-9.3: email when returned, hire complete

## US-10 — Look up a hire
As support (Lena), I see a hire and its timeline: held, booked, paid, handed over,
returned; so I can answer a customer.

### Tasks
- [ ] US-10.1: hire timeline for support
