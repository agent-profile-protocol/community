# Contributing

Thanks for your interest in the Agent Profile Protocol. This document explains where different kinds of contributions go and how to make them.

## Where things live

| You want to… | Go to |
| --- | --- |
| Report a spec ambiguity or bug | Open an issue in [`spec`](https://github.com/agent-profile-protocol/spec/issues) |
| Propose a substantive spec change | Open an [RFC](./rfcs) in this repo |
| Add a conformance fixture | Open a PR in [`conformance`](https://github.com/agent-profile-protocol/conformance) |
| Discuss process / governance | Open an issue in this repo |

## Proposing a spec change

1. **Small / editorial** (typo, clarification, example): open a PR directly against [`spec`](https://github.com/agent-profile-protocol/spec). Reference the section you're changing.
2. **Substantive** (new field, changed semantics, removed behaviour): open an RFC first.
   - Copy [`rfcs/0000-template.md`](./rfcs/0000-template.md) to `rfcs/0000-my-change.md` (keep `0000` until a number is assigned).
   - Fill in motivation, design, alternatives, and migration.
   - Open a PR. Discussion happens on the PR; a maintainer assigns the RFC number on merge.

## What makes a good change

- **Implementation-grounded.** If you've hit something while building a host, say so — implementer feedback is the strongest signal. (The reference playground tracks this in its `PROTOCOL_FEEDBACK.md`.)
- **One concept at a time.** Smaller, focused changes are easier to review and reason about.
- **Conformance-aware.** A behaviour change SHOULD come with a matching fixture in `conformance`, or a note on why one isn't needed.
- **Anonymised examples.** Use `foo.com`, `fooinc`, and zeroed identifiers in examples — never real org or customer data.

## Code of Conduct

All participation is governed by the [Code of Conduct](./CODE_OF_CONDUCT.md).
