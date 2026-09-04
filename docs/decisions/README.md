# Architecture Decision Records

A permanent record of architectural decisions. Each ADR:
- Explains the context (why a decision was needed)
- States the decision
- Records the consequences (pros/cons)
- Notes the reversal condition (if any)

## Numbering

Format `NNNN-kebab-case-title.md`, with a sequence number.

## Current ADRs

- [0001 — Tauri v2 + Rust stack](0001-tauri-v2-rust-stack.md)
- [0002 — rusqlite vs sqlx](0002-rusqlite-vs-sqlx.md)
- [0004 — SatNOGS as catalog source](0004-satnogs-as-catalog-source.md)
- [0005 — Sync API shape](0005-sync-api-shape.md)
- [0006 — Embedded catalog snapshot](0006-embedded-catalog-snapshot.md)
- [0008 — UI design system (Shell v2 Calm)](0008-ui-design-system.md)
- [0010 — Generic rotor architecture](0010-generic-rotor-architecture.md)
- [0011 — Single public repository](0011-single-public-repository.md)
- [0012 — Location detection (IP + system positioning)](0012-location-detection.md)
- [0013 — Quick Track operations redesign](0013-quick-track-ops-redesign.md)
- [0014 — Alpha release channel and versioned distribution](0014-alpha-release-channel.md)
- [0015 — TLE group membership (B-017)](0015-tle-group-membership.md)

> Note: some ADR numbers (0003, 0007, 0009) belong to internal development processes and are
> not part of this repository; the gaps in numbering are intentional.

Inside an ADR, `K1`, `K2`, … number that document's own decision points, and `F0`–`F9` refer to
the numbered implementation phases the project was built in (all complete — the label records
when something was built). `B-0NN` refers to a backlog entry; the backlog is part of the
development workflow and is not published here. The same legend appears in
[the calculation canon](../calculations.md#identifier-legend).

## When to write an ADR

- When a new major crate is added
- When an architectural boundary changes (a layer added or removed)
- When a choice reverses or supersedes an earlier decision
- When a decision involves a performance/security trade-off

## When not to write an ADR

- Trivial implementation details
- Renames
- Bug-fix decisions
- Refactoring (unless it changes a boundary)
