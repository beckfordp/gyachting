# Open questions

Undecided; each is settled by an ADR in [`adr/`](./adr/) before the story that needs it.

1. **How long is a hold kept, and does it block others?** Suggested: fifteen minutes, and
   yes, a held day isn't free to anyone else.
2. **How is a boat and a skipper held together, all or nothing?** One request that
   holds several resources at once, or a hold per resource with a saga that releases the
   others when one fails?
3. **What is a day?** Hire in whole days, handover in the morning and return in the
   afternoon of the last day. In which timezone are days counted, and is the return day
   free for the next hire?
4. **Turnaround and blocks.** Is turnaround a block added after each booking, or a rule
   applied when availability is worked out? Suggested: a block, one day, from R1.
5. **Which skipper?** Customer picks one, or the platform assigns any free skipper?
   Suggested: assigned in the skeleton; named skippers later.
6. **Money: in full, or deposit and balance?** Suggested: in full in the skeleton; 30%
   deposit and the balance four weeks before from R1; security deposit held at handover
   from R2.
7. **Cancellation policy.** Refund by how far ahead the hire is; what are the steps, and
   what happens to the skipper's fee?
8. **Qualifications.** How a bareboat customer's qualification is recorded and checked,
   and who checks it: the platform at booking, or the dock hand at handover.
9. **One identity with roles, or separate accounts?** Marina operations, skippers and dock
   hands need sign-in from Release 1.
10. **Weather in the sandbox.** No weather or tide feeds are reachable. Weather calls are
    made by a person (skipper or marina ops) in gYachting, not fetched.
