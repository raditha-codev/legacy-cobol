# Modernization Brief — Core Credit-Card Ledger & Billing

Our card platform runs on an IBM z/OS mainframe. There is **no mainframe runtime** you can use, and the original authors are gone. Everything you have is in this repository. Your goal is to modernize the core ledger & billing capability into a cloud-native service and show it behaves the same as the legacy system.

> This is based on a well-known public sample application. Don't rely on what you or your AI assistant remember about it. **Back every behavioral claim with an exact `file:line` in this repo.**

For an overview of the repository layout, see [`PROJECT.md`](PROJECT.md). A legacy client handoff document is in [`docs/CLIENT_SPEC.md`](docs/CLIENT_SPEC.md), and a small production batch extract for reconciliation is in [`app/data/golden/`](app/data/golden/).

## Scope

- **In scope:** daily transaction posting, interest calculation & billing (including fees), transaction reporting & batch housekeeping, online bill payment (delivered as an API), and branch-migration data export/import (`CBEXPORT`/`CBIMPORT`).
- **Out of scope:** IMS/DB2/MQ extensions, customer statements, 3270 green-screen emulation.

## Deliverables

1. **Discovery & lineage:** what each in-scope program and job does, how data flows from inputs to outputs, and the order jobs run in. Every claim is cited.
2. **Unknowns register:** an entry for each surprising or ambiguous behavior, with options (A) bug-for-bug parity or (B) a fix. The default is parity until an SME signs off.
3. **Parity tests:** synthetic, human-readable fixtures derived from the source code. The tests run deterministically against a real database.
4. **Modern service:** data layer, batch jobs, bill-payment API, and run instructions. Built incrementally (e.g. Java / Spring Boot / Spring Batch / PostgreSQL).

## Builder / Breaker

Teams work in pairs. Each team builds its own solution and challenges a peer's. Breakers write new test cases, justified only by `file:line` citations, that expose gaps. Builders fix the code, add a register entry, or rebut with evidence.

## Done when

1. **Evidence:** discovery is complete and its citations are correct.
2. **Unknowns:** every register entry has an SME decision.
3. **Parity:** all tests pass, including registered unknowns and accepted Breaker cases.
4. **Peer review:** all Breaker findings are closed.
5. **Operability:** the service starts cleanly from an empty database, batch order follows the legacy dependencies, and the run instructions work.
