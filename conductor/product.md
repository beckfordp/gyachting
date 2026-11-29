# Product Guide — gYachting

## Context
gYachting is an application on the Gluon platform; the platform's own docs live in
gluon's `docs/`. gYachting's decisions are in [`../docs/adr/`](../docs/adr/).

## What this app does
Yacht hire at one marina: customers find a boat free for the days they want and book it
bareboat, if qualified, or with a skipper; both must be free on every day of the hire.
Dock hands hand boats over and check them back in; the customer pays the hire, and fuel
and damage come out of a security deposit. See [`../docs/primer.md`](../docs/primer.md).

## Users
Six personas ([`../docs/personas.md`](../docs/personas.md)): Dan and Aisha (customers),
Rhys (marina operations), Tom (skipper), Kofi (dock hand), Lena (support).

## Scope
The [story map](../docs/story-map.md) is the plan: R0 walking skeleton, R1 real
availability, R2 real handovers, R3 trust and care. Stories in
[`../docs/user-stories.md`](../docs/user-stories.md); each becomes a track here or in a
service repo.

## Services
Decided as the stories start, under gYachting's
[reuse rule](../README.md#reuse-is-harvested).

## Goals
- Show gluon as a substrate: gYachting built from its services, tools, libraries and ways
  of working.
- A demo that runs end to end in the sandbox and on the laptop, like gshop.
