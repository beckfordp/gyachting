# gYachting

Yacht hire online: customers find a boat free for the days they want, book it with a
skipper or sail it themselves, and collect it from the marina. One marina, for
simplicity. An application built on the Gluon platform as its own repo; gshop, the
exemplar the platform grew with, stays inside gluon.

Status: discovery. The domain, personas and story map are drafted; how gYachting uses
gluon, its services and its frontends come next.

## Start here
- [Primer](./docs/primer.md): the domain in one sitting
  ([as a page](./docs/diagrams/primer.html)).
- [Personas](./docs/personas.md): the six people gYachting serves.
- [Story map](./docs/story-map.md): the backbone and the release slices (R0–R3).
- [User stories](./docs/user-stories.md): the walking skeleton (R0) as stories.
- [Open questions](./docs/open-questions.md): what isn't decided yet.
- [ADRs](./docs/adr/): gYachting's own decisions (none yet).

## What makes it more than gshop
gshop sells things from stock; gYachting hires out things that come back. That changes
three things:

- **Availability, not stock.** A boat or a skipper is a **resource** with a calendar.
  Hire is booked in whole days; a booking takes the resource for those days, and a
  **hold** keeps them while the customer checks out, then lapses. gluon has nothing that
  keeps a resource's calendar yet.
- **Two resources, one booking.** A customer qualified to sail **bareboat** books just the
  boat. Anyone else books a boat *and* a skipper, and both must be free on every day of
  the hire, or neither is booked.
- **The boat comes back.** Handover, return, fuel and damage: a **security deposit** is
  held at handover and released, or partly kept, after the return check.

The [primer](./docs/primer.md#how-it-differs-from-gshop) has the detail.

## gluon as the substrate
gYachting builds on what gluon already has rather than starting again:

- **Services:** gluon's Rust services (`services/*-rs`: user, payment, notification,
  order, catalog, cart, inventory, fulfilment).
- **Tools:** `tools/rust-service-template` for new services; `tools/gluon-kube` to run
  them in the sandbox.
- **Libraries:** `lib/gluon-rs` (HTTP, persistence, events, telemetry, testing).
- **Ways of working:** Conductor and its `workflow.md`, gluon's user-story format, ADRs,
  the contract harness (`tests/contract`) and the Playwright acceptance suite
  (`tests/acceptance`), the sandbox's export and save.

## Reuse is harvested
1. **As is** where a gluon service fits: gYachting runs its own instance of it.
2. **Copied** where it needs changes: gYachting copies the service into `services/` with a
   `gy-` prefix (`gy-order-service-rs`) and changes its own copy.
3. **Folded back** where a change is generic: gYachting raises a change request in that
   service's gluon backlog (`services/<service>-rs/conductor/tracks.md`, `## Backlog`,
   "CR from gyachting: …"), to be taken into the gluon service later.

Using as is and copying pull against each other: a copy is quick and free to change but
drifts from gluon; as is keeps one service but constrains gYachting. Where the line falls
is open, to be settled here.

## Layout
```
gyachting/
├── conductor/      product, tech stack, workflow, tracks
├── docs/           primer, personas, story map, user stories, open questions, ADRs
├── services/       gYachting's services, own and gy- copies, each its own repo (gitignored here)
└── frontends/      gYachting's frontends, each its own repo (gitignored here)
```

gYachting lives in gluon's checkout at `apps/gyachting`, its own repo, gitignored by gluon.

## License
MIT, as gluon: [LICENSE](./LICENSE). Every file in gYachting and its service and frontend
repos that takes a comment starts with `SPDX-License-Identifier: MIT` in that comment,
after any shebang or doctype: Rust, TOML, YAML, Dockerfiles, shell, Python, SQL,
TypeScript, HTML (`// …`, `# …`, `-- …`, `<!-- … -->`). Markdown, JSON, lockfiles,
`.gitignore` and `LICENSE` don't take one. Nor do copied third-party files (they keep
their own licence, named in a NOTICE beside them) or generated and captured output. Each
repo carries its own `LICENSE`.

## In the sandbox
gluon's sandbox export carries gYachting (`bin/lib/sandbox.py`, `SHARED_REPOS` and
`SANDBOX_REPOS`); from gluon on the laptop:

```sh
bin/sandbox-export --app gyachting    # gyachting-gluon.tar.gz: no Scala, no plans
```

`bin/sandbox-save` in the sandbox brings gYachting's commits back.
