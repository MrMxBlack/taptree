# TAPTREE Phase 0 Report
Date: 2026-12-25 Dhaka. Prepared for Rohan approval before Phase 1.

## 1. What already exists
: No TAPTREE code or deployment. Existing TapeOut tools cover voice stats, updates, needs, trials and learning. None covers evidence graph, verification or Trust Passports, so TAPTREE is new work, not a rebuild.

## 2. What needs to be built
: Foundation first: entity model, relationship graph with provenance, evidence model, protocol registry, search, Explorer shell with honest empty states. Trust second. Intelligence divisions after that, one phase at a time.

## 3. Protocol integrations possible now
: Read only and draft labelled: TAP-02 netlist decoding with resource limits, TAP-10 identity and chain rules, TAP-13 signed envelope verification, TAP-15 MCP tool digest and hidden text refusal, TAP-21 proof verified reads with capability detection.

## 4. Experimental or unavailable
: Every TAP is Draft in the official index, checked 2026-12-25. TAP-11, 16, 17 and 18 need live implementations before real data can exist. TAP-14 and TAP-19 are metadata only. Payment enforcement, escrow and reputation do not exist in the index and must not be claimed.

## 5. External dependencies required
: Official TAP repository as source of truth, TAP-10 deployment addresses read at build time, RPC providers with operator labels per chain, hosting and database approval before production.

## 6. Architectural decisions needing approval
: Build surface, first chain, first real data, internal only visibility. Details and recommendations in ARCHITECTURE_DECISIONS.md.

## 7. Security risks
: Draft drift, unsealed contracts, RPC disagreement, untrusted netlists, signature overclaiming, private data leakage, SSRF, drift mislabelled as attack, fake completeness, secret handling. Details in SECURITY_AUDIT.md.

## 8. Phase 1 contents, after approval
: Application shell in English and Simplified Chinese, entity and relationship and evidence data model, protocol registry populated from the verified TAP index, universal search over registered entities, graph explorer over real registered relationships only, Trust Passport skeleton with provenance and limitations, empty and unavailable states everywhere data is missing, tests for provenance and status rules, ledger and documentation updated.
: Phase 1 will not claim live indexing, service monitoring, agent tracking or verification results that do not exist yet.

## Recommendation
: Approve the four decisions, then Phase 1 starts immediately in this chat, internal only, with a report at the end of the phase. No new feature list will be added before foundation quality is proven.
