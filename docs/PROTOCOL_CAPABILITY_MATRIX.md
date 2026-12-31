# TAPTREE Protocol Capability Matrix
Checked 2026-12-25 against the official TapeOutProtocol TAPs repository index and the individual TAP texts named below. Repository commit shown by the index page: 527477ecb7cf68ee9e86d8292669d57fe1680572.

## Headline finding
: Every TAP in the official index is Draft. None is Review, Candidate or Final. TAPTREE must label every protocol integration as Draft based and must never present a draft capability as a finalized production guarantee.

## Matrix
: TAP-01 TAP Purpose and Process. Draft. Process only.
: TAP-02 Circuit Netlist Format and Evaluation Semantics. Draft. Netlist records NAND, LATCH and REF, well formedness, one beat semantics, read only contract functions, test vectors. Tools must bound gates and REF depth before evaluating untrusted netlists. REF graph is acyclic while the beacon implementation does not change, marked Open until the factory is sealed.
: TAP-10 DeWEB Access and Messaging Layers. Draft, version 1.1. Chains: BNB Smart Chain 56, Base 8453, X Layer 196. Identity is processor contract plus circuit ID, container is the ERC-6551 account, holder is ownerOf. Reads need independent operator agreement and one pinned block. Contracts are not sealed and no independent audit is published, stated in the TAP itself.
: TAP-11 TapeAPI Service Manifest and Holder Delegation. Draft. Service identity, manifest and signer resolution. Required by TAP-13, 14, 15, 16, 17 and 18, so it is the keystone dependency and must be read in full before Phase 3.
: TAP-12 Sealed Commitments and Verdicts over TapeSend. Draft. Not in the first blueprint scope.
: TAP-13 Signed Responses for Container Services. Draft. Signed envelope binds container, request id, request object, ok flag, body and time. Canonical JSON per TAP-11 section 6. Low s signatures only. Block member is unsigned and informative.
: TAP-14 Private Channels Between Containers. Draft. End to end encrypted channel, holder signed channel key record. TAPTREE may index only publicly disclosed metadata. Plaintext collection is prohibited.
: TAP-15 MCP Tools as Container Service Methods. Draft. Manifest mcp member pins toolsSha256 over the normalized tool list. Hidden text in tool definitions must be refused. Changed tools produce a signed TOOLS_CHANGED refusal.
: TAP-16 Attested Reads from Independent Container Services. Draft. At least two independent services, same integer block, every signed answer identical or the read is rejected. No majority vote. Contradiction records are evidence.
: TAP-17 AI Usage Receipts for Container Services. Draft. Signed receipt binds request and response hashes, reported model and usage, and price table amounts. A receipt does not prove which model actually ran.
: TAP-18 Container Agent Mandates and Task Messages, Phase 0. Draft. Holder signed mandate, offer, verdict and revocation. Nothing is enforced, no amount, no asset, no subdelegation, enforcement none in every result.
: TAP-19 Private Group Conversations Between Containers. Draft. Metadata only for TAPTREE, same rule as TAP-14.
: TAP-21 Proof-Verified Reads. Draft. EIP-1186 proofs against the pinned block stateRoot, outcomes proven, proof-unavailable, proof-mismatch. A proof adds a check and never replaces TAP-10 agreement. Single operator clients must not claim proof verified reads.

## Capability decision
: Buildable now as read only, draft labelled: TAP-02 netlist decoding with limits, TAP-10 identity resolution design, TAP-13 envelope verification, TAP-15 tool digest, TAP-21 proof verification.
: Buildable only with live services that actually implement them, otherwise UNAVAILABLE: TAP-11 manifest resolution, TAP-16 attested reads, TAP-17 receipts, TAP-18 mandates.
: Metadata only, never content: TAP-14 and TAP-19.
: Not available anywhere in the index: any Final TAP, payment enforcement, escrow, reputation. TAPTREE must not claim them.
