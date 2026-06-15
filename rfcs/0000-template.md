# RFC 0000: <title>

- **Status:** Draft
- **Author(s):** <your name / handle>
- **Created:** <YYYY-MM-DD>
- **Targets spec version:** <e.g. 0.2.0>

## Summary

One paragraph: what does this change, in plain terms?

## Motivation

What problem does this solve? What can't be expressed today? If this is
implementer-driven, link the issue or the `PROTOCOL_FEEDBACK.md` entry that
surfaced it.

## Design

The concrete proposal. Show the YAML. Specify:

- Which layer(s) it touches (`matches`, `transforms`, `processors`,
  `guardrails`, `credentials`).
- Which stage(s) it runs at (`list` / `request` / `response`).
- How it composes with existing behaviour and across multiple documents.
- Failure modes (load-time vs call-time, fail-open vs fail-closed).

```yaml
# Example profile fragment demonstrating the change.
version: 0.1.0
matches:
  name: example
```

## Alternatives considered

What else could solve this, and why is this proposal preferred?

## Migration

Is this breaking? What does an existing profile need to do to adopt it? Does
it need a new conformance fixture?

## Unresolved questions

Anything deliberately left open for discussion on the PR.
