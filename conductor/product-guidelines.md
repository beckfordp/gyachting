# Product Guidelines — gYachting

## Language
Use the domain's words ([primer glossary](../docs/primer.md#words-the-domain-uses)):
resource, availability, hold, booking, block, turnaround, hire, bareboat, skippered,
qualification, day rate, booking deposit, balance, security deposit, handover, return
check. The same word in stories, APIs, events and UI.

## Stories
- The [story map](../docs/story-map.md) is the source; a story that changes the map
  changes the map first.
- Stories are written per release slice, in gluon's `docs/user-stories.md` format
  (US-N, tasks naming the service).

## Reuse
- [Reuse is harvested](../README.md#reuse-is-harvested): gluon services as they are where
  they fit; a `gy-` copy where gYachting needs changes; generic changes raised as change
  requests in the gluon service's backlog.

## Repo hygiene
- Commits: `<type>(<scope>): <description>`, one line.
- Never commit `.idea/` or `.claude/`.
