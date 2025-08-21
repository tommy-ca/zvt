# Roadmap Improvements Proposal (Crypto Integration)

Date: 2025-08-18 | Scope: Exchange Integration + Services + Quality Gates

## Summary

This note proposes concise, high-signal improvements to the enhanced roadmap to increase executability and visibility.

## Changes Proposed

1) Status at a glance + OKRs
- Add a brief status line at top (done)
- Add Q-level OKRs for reliability, scale, and data quality (done)

2) Milestone gates
- Introduce Gate G1 and G2 with objective pass/fail criteria (done)

3) Connector task breakdown
- Mark connector scaffolds as done; add explicit soak-test tasks per exchange (done)

4) Single entrypoint
- Link `docs/CRYPTO_OVERVIEW.md` from roadmap for contributor orientation (done)

5) Risk register consolidation
- Keep risk table but add top-3 active risks with owners and next review date

## Active Risks (top-3)
- Exchange API drift: Owner Dev-Ex; Next review weekly; Mitigation: version pins + compatibility matrix
- WebSocket bursts > expected: Owner Services; Next review bi-weekly; Mitigation: backpressure + autoscale runbook
- Key management practices: Owner Security; Next review monthly; Mitigation: rotation + audit log sampling alert

## Rollout Notes
- Keep `ZVT_STEERING_ROADMAP_UPDATED.md` as the canonical source.
- Reflect weekly updates in the status-at-a-glance; update Gates/OKRs progress.
- Summarize changes in `CHANGELOG.md` under Unreleased.