# Governance

The Agent Profile Protocol is in its early, pre-stable phase (`0.x`). Governance is intentionally lightweight and will formalise as the protocol and its community grow.

## Roles

| Role | Responsibility |
| --- | --- |
| **Maintainers** | Own the spec, merge changes, cut releases, and steward the RFC process. Listed in [`MAINTAINERS.md`](./MAINTAINERS.md) (to be added). |
| **Contributors** | Anyone who opens an issue, PR, RFC, or conformance fixture. |

## How decisions are made

- **Editorial / non-breaking changes** (typos, clarifications, new examples, new conformance fixtures): a maintainer may merge after one approving review.
- **Substantive / breaking changes** (new fields, changed semantics, removed behaviour): require an [RFC](./rfcs) and the agreement of a majority of maintainers. Because the protocol is `0.x`, breaking changes between minor versions are permitted, but they still go through the RFC process so the rationale is recorded.

## Versioning

The spec uses semantic versioning, declared per-document as `version: 0.1.0`.

- While the major version is `0`, minor-version bumps may include breaking changes.
- Once the protocol reaches `1.0.0`, breaking changes will require a major-version bump.

## Scope

This repo governs the protocol *specification* and its surrounding process. Individual implementations (hosts, SDKs, the reference playground) set their own contribution rules within their own repos, but MUST conform to the spec to call themselves conformant — see [`conformance`](https://github.com/agent-profile-protocol/conformance).
