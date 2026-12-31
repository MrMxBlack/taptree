# TAPTREE Architecture Proposal and Decisions Needing Approval
Date: 2026-12-25 Dhaka. Status: proposal, no code written.

## Proposed shape
: Modular monolith first. One TypeScript application with separated domain modules, PostgreSQL for entities, relationships, evidence and history, Redis only when a queue is proven necessary, background workers for indexing and verification, graph traversal through indexed edge tables and recursive queries before any graph database.
: Three experiences in one product: Explorer, Builder, Research. English and Simplified Chinese, phone first, because Rohan works phone only and TapeOut tools carry both languages.
: Every factual surface carries provenance: source, block context where relevant, verification status, protocol version, freshness. Missing data renders UNAVAILABLE or an empty state, never a sample number.

## Decisions for Rohan
: 1. Build surface. Option A: a Muse Space first, fast to see and test on phone, with real data entered only through verified sources and honest unavailable states, then a standalone repository later. Option B: standalone Next.js and PostgreSQL repository from day one, slower to first visible result and needs hosting decisions. Recommendation: A for Phase 1 foundation proof, with the data model and verification logic written so they can move to B without redesign.
: 2. First chain. Recommendation: BNB Smart Chain only in Phase 1, Base and X Layer added through the chain adapter registry after the first chain passes its gates.
: 3. First real data. Recommendation: protocol registry from the official TAP index plus circuit identity resolution design, before any service, agent or receipt data, because those depend on live implementations that may not exist yet.
: 4. Public visibility. Recommendation: internal only until Rohan approves posting, same rule as NEED2BUILD and TapTry while the X reach label is unresolved.

## Rejected for now, with reasons
: Microservices, Neo4j, separate graph engine: no benchmark evidence yet, blueprint forbids premature complexity.
: Automatic transactions, key rotation, mandate execution: prohibited without explicit authorization, and TAP-18 Phase 0 enforces nothing.
: Majority vote attestation: TAP-16 forbids it.
