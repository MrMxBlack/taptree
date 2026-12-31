# TAPTREE Security Risk Register, Phase 0
Date: 2026-12-25 Dhaka. No code exists yet, so this is a pre build register, not a passed audit.

: R1 Draft protocol drift. Every TAP is Draft, so formats can change. Control: versioned adapters, capability detection, conformance tests per TAP version, draft label in UI and API.
: R2 Unsealed contracts. TAP-10 states contracts are not sealed and no independent audit is published. Control: record implementation behind each proxy at the pinned block, surface upgrade risk in Trust Passports.
: R3 RPC lying or disagreement. Control: TAP-10 operator agreement, pinned blocks, TAP-21 proof checks where supported, UNAVAILABLE instead of guessing.
: R4 Untrusted netlist evaluation. Control: TAP-02 gate and REF depth bounds before evaluation, decoder length checks, no allocation from unvalidated counts.
: R5 Signature misuse. A valid signature proves attribution, not truth. Control: separate signed claim from verified fact in every model and screen, low s enforcement, signer resolved through TAP-11 only.
: R6 Private data leakage. TAP-14 and TAP-19 content must never be collected. Control: metadata allowlist, export privacy filter, no plaintext fields in schema.
: R7 SSRF through service and MCP endpoints. Control: https only, no credentials in URLs, private address blocking, response size and time caps, strict JSON parsing.
: R8 Schema and manifest drift presented as attack. Control: fingerprint change triggers reinspection wording, never an automatic security accusation.
: R9 Fake completeness. The biggest product risk is a beautiful dashboard over invented data. Control: zero fabrication policy, demo data labelled and excluded from production, empty states, implementation ledger.
: R10 Secret handling. No secrets supplied yet. Control: environment or secret manager only, never frontend, never logs, never chat.
