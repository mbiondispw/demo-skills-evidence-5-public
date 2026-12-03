<!-- demo-skills:demo-section:begin (managed by /demo-setup; local edits are replaced) -->
## Demo build rules

These rules apply to every agent session in this repo. Vocabulary follows the
demo-skills glossary: Spec, Ticket, Act, Demo Playbook, Demo Org, Org Write,
Customer Source.
Repo values (customer, Demo Org aliases, demo date, concurrency cap, the
`rlm-base-dev` pin, Customer Source locations, the Demo Inbox Address pattern)
live in `.demo/settings.yaml`.

- Customer Sources are never committed. The canonical copy lives at
  `customer_sources.canonical`, outside the repo. The working copy in
  `customer_sources.path` is gitignored: never force-add it, and never copy
  Customer Source files elsewhere in the repo. Cite a source by file name and
  quote only the figures the work needs.
- Every Spec names the Acts it serves. A Spec that introduces an Act includes a
  Ticket amending the Demo Playbook.
- Glossary and ADR changes come from the grilling session, on a docs branch
  merged before `/to-spec`.
- Implementation Sessions change the glossary or the Demo Playbook only when
  their Ticket says so.
- The main checkout is only pulled. Work happens on a branch in a worktree or
  separate clone.
- Every Org Write goes through the Org Write wrapper, run from the repo root:
  `.demo/bin/demo-org-write <org> -- <command...>`, where `<org>` is the
  value of `demo_org.cci` in `.demo/settings.yaml`, even for `sf` commands, so
  one Demo Org has one Org Lock. It waits for the Org Lock and runs `cci` from
  a clean clone, so commit first and call `cci` directly, not inside
  `sh -c`. Exit 90 means a stale Org Lock: stop and ask the demo builder.
  Reading the org needs no wrapper.
- Revenue Cloud skills and CCI data tasks come from the sibling `rlm-base-dev`
  checkout at `rlm_base_dev.path` (relative to the main checkout, not a
  worktree), never from copies in this repo. Leave that checkout at
  `rlm_base_dev.commit`; moving it is the demo builder's call, followed by
  `/demo-setup` to re-pin.
- Text the customer sees (Demo Org records, labels, Proposals, documents) uses
  the team's normal business voice. It names the products, such as Agentforce
  and Quote Agent, and never the tooling that produced it.
- Destructive data changes (deleting records, truncating objects, overwriting
  loaded data) wait for explicit approval from the demo builder.
<!-- demo-skills:demo-section:end -->
