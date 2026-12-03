# Architectural Discrimination

*Evidence-driven selection of the next Network of Momentum architecture*

**Frontier · DAG Engineering · Volume II**  
**Author:** TminusZ  
**Version:** 1.0 — consolidated research edition; independently accepted and locked (research-level)  
**Evidence cutoff:** 2026-12-03  
**Classification:** Stage-0 discrimination, source inspections and executed analytical models; no physical qualification or protocol selection  
**Recommended repository location:** `docs/research/Frontier/DAG Engineering/Architectural_Discrimination.md`

---

## Preface

Architectural Renaissance established the engineering constitution. DAG Engineering Volume I established the available mechanisms and their trade-offs. This volume moves from exploration to discrimination: compare actual candidate configurations under a common execution, verification, fault and resource contract, identify incompatibilities, and prioritize the experiments that can resolve the remaining choices. It is one living document rather than six standalone publications. Project Zeno and ZVM are mandatory compatibility targets throughout; neither project is required to adopt the other or to change its architecture without maintainer-approved migration. The underlying consensus engine must not turn external VM execution into a mandatory L1 voting requirement.

Chapter 1 incorporates the complete revised Economics of Consensus v0.2, including the original embedded reproduction harness and revision disposition. Its four prior review corrections have been checked against the preserved source and rerun analytical harness; the independent Chapter 1 v0.2 acceptance audit closed B1, M1, M2 and N1 at research level. Chapters 2–6 have received individual research-level ACCEPT verdicts and are incorporated from their frozen v1.0 review files. Their non-blocking notes are incorporated or explicitly resolved in the assembly record. The independent final integration audit of v1.0-rc1 returned ACCEPT at research level; all six chapters and the assembled volume are locked in v1.0. The purpose is to narrow configurations and proof obligations, not to announce a protocol winner.

### Principal findings at this revision

- The explicit-reference Mysticeti research-artifact configuration at 4 Hz and 200/400 authors exceeds the control budget under full direct delivery. Removing artifact-specific serialization overhead still leaves the N400 explicit-digest sensitivity over budget. Compact encoding and source-compliant sparse candidates remain open.
- Both inspected Mysticeti and Narwhal artifacts implement stake-weighted quorum machinery. This helps prioritize concrete source audits but does not establish full weighted consensus, coin or custody compatibility.
- At the full inherited less-than-one-third stake fault bound, count-only `n≥3f+1` assumptions cannot be inherited unchanged in the A100/C200/B400 fixtures. Static enumeration also identifies much tighter honest-fragment bounds than stake alone suggests.
- A separate native FastPath is not yet justified by a measured improvement in persistent end-to-end spendability. Compare corrected ordinary ordering and deterministic parallel execution first.
- An unchanged one-Momentum-per-EVM-block mapping at 4 Hz cannot preserve integer wall-clock timestamps with standard strict-parent timestamp validation. Preserve public cadence or explicitly agree a versioned derivation rule; do not force ZVM into a custom execution client.
- A shared mixed workload, weighted storage and recovery materially change the data-plane budget. Pruning and checkpointing must preserve Zeno's actual assigned-source context and ZVM's independently reproducible input history.

These are conditional exclusions or source observations, not protocol-family verdicts. No required weighted or physical gate has yet been run. No custom hybrid escalation or deployment is authorized by this document.

## Contents

1. [The Economics of Consensus](#chapter-1--the-economics-of-consensus)
2. [The Weight of Agreement](#chapter-2--the-weight-of-agreement)
3. [The Necessity of Asynchrony](#chapter-3--the-necessity-of-asynchrony)
4. [The Necessity of FastPath](#chapter-4--the-necessity-of-fastpath)
5. [The Optimal Data Plane](#chapter-5--the-optimal-data-plane)
6. [Architectural Selection](#chapter-6--architectural-selection)
7. [Shared analytical reproduction appendix](#shared-appendix--reproduce-chapters-26-analytical-screens)
8. [Baseline integrity and consolidated review charter](#baseline-integrity-and-consolidated-review-charter)
9. [Assembly and review record](#assembly-and-review-record)

All chapter-local section numbers, reference numbers and Appendices A–D inside Chapter 1 refer to the original Economics investigation. For example, Chapter 1 §5.4 means its queue experiment; Chapter 2 §2.3 means the new stake screen. References in other chapters use explicit links and Volume I section references. Existing RFC and Volume I identifiers retain their original meanings.

---

## Chapter 1 — The Economics of Consensus

*Source-grounded resource discrimination and the preservation of Zenon's execution domains.*

**Inherited revision:** Economics of Consensus v0.2, revised following independent hostile review; assembly verification completed; independent v0.2 disposition: ACCEPT (research-level), locked as Chapter 1 of Volume II v1.0.

### Abstract

The preceding Architectural Renaissance RFCs establish the engineering constitution of a modernized Network of Momentum (NoM); DAG Engineering Papers 01–06 establish the plausible consensus and data-plane choices. This investigation takes the next step: discriminate among concrete configurations by their cost of delivering equivalent, independently verifiable ledger outcomes. In addition to native payments, the ledger must continue to serve Project Zeno and Zenoglyphs VM (ZVM). The two projects consume different L1 interfaces: Zeno obtains Settlement-assigned inputs from an authenticated Momentum history, and ZVM proposes deterministic derivation of one EVM block per Momentum. Changing the ordering engine without preserving or explicitly migrating those interfaces can change application-visible history even when the same transactions are included. We therefore impose an application-compatibility gate on every candidate and account for mixed L1 workloads. We inspect pinned source structures for Narwhal, Mysticeti, the Autobahn research implementation, and Zeno's executor, then reconstruct a narrowly specified Mysticeti message size from its serialization path. We compare this with explicitly labeled dense and sparse hypothetical codecs, not invented measurements of other implementations. A reproducible arithmetic grid and deterministic queue experiment identify incompatible direct-delivery configurations, sensitivity to mixed domain inputs, and recovery bursts. These results narrow the design space without confusing an encoding failure with a protocol-family failure. Full wire manifests, native replay and hardware measurements remain required.

### 1. The transition from survey to discrimination

The research question is no longer whether a protocol has attractive properties. It is whether a concrete configuration can deliver a common ledger contract at an acceptable cost, and whether another configuration can deliver the same contract with less risk or expense. The common contract includes today's native transaction semantics and both contemporary execution projects. A fast ordering engine that makes domain input order ambiguous, consumes data that a cold derivation node cannot retrieve, or requires all Pillars to execute arbitrary VM code does not provide an equivalent service.

Retain the seven architectural profiles of DAG Engineering Paper 06, with P2 split into separate Mysticeti and Mahi-Mahi trials:

| Profile | Comparator | What this study can discriminate |
|---|---|---|
| P0 | Optimized existing linear Momentum / client | Baseline execution and application compatibility; actual performance outstanding |
| P1 | Certified Narwhal–Tusk | Certification, dissemination, signature and cache costs |
| P2p | Corrected partially synchronous Mysticeti | Source-derived explicit reference encoding, and separate authenticated compression experiments |
| P2a | Original randomized Mahi-Mahi | Dense evidence plus independent coin, wave and liveness obligations |
| P3 | Bluestreak | Ordinary metadata vs rich leader and pull recovery |
| P4 | Autobahn | Lane availability and independently paced cut agreement |
| P5 | Momentum-Mahi v4 | Existing community hybrid and native early-effect composition |
| P6 | Steelhead | Adaptive hybrid research comparator |

The main candidates remain P1–P4 (including both P2 modes). P5/P6 may be studied against them without opening a new custom hybrid. The selection rule of locked RFC-01 §9.1 still applies: *each* of Narwhal–Tusk, Bluestreak and Autobahn must have a demonstrated constitutional failure (INV-01–INV-05) or independently reproduced required weighted A or physical C failure over a reasonable tuning range before custom hybrid escalation. Document remediation. B400 failure by itself does not satisfy this gate; an alternative committee cap requires separate justified review. Unavailable evidence is not failure. No candidate receives an exemption from INV-06–08.

This paper is the first discriminator, not an amendment to the RFCs. Its 1,620-case grid is an arithmetic sensitivity screen. The ten-second queue traces below are executed deterministic service models, **not** a simulated BFT protocol, a fault-injection exploit, or a physical benchmark. The review target is the model and its compatibility contract. No mainnet, testnet, or project repository is changed.

### 2. A non-negotiable interface boundary: Zeno and ZVM

#### 2.1 Two projects, different responsibilities

Zeno's developer describes a runtime-neutral arrangement where L1 admits and orders inputs, an executor computes domain effects, and Settlement anchors commitments, escrow and withdrawals [1]. The November forum description is the basis for interpreting the published Phase 1 and Phase 2 scope; it describes a single registered executor in the testnet-only Phase 1, and a validity-proof-first Phase 2, with prove-on-challenge as a possible fallback. Earlier community research discussed different phases; do not mistake an earlier roadmap for the developer's current implementation contract. A valid proof of execution cannot turn an unauthenticated L1 input history into canonical history. Likewise, an L1 finality certificate cannot establish correctness of an unproved external computation. Solvency is not per-account correctness.

ZVM, as described by sol's September 13 proposal [2], posts transaction envelopes as ordinary NoM account blocks to an inbox and independently derives EVM blocks using the Engine API. It is intended to work without a new L1 spork initially. Native and relayed transaction lanes and chunked deployment are described; several envelope decisions (including intramomentum ordering and execution client) were explicitly open. The proposal reports prototypes on devnets, but its source was private in the published description. Neither source equivalence nor current operational state is established here. The planned noncustodial sale-style exit is not the same thing as an L1-enforced redeemable 1:1 bridge. A future ZVM runtime plugged into Zeno Settlement is a reasonable research option, **not** an established dependency of the current ZVM architecture or an obligation for either maintainer.

Both preserve an important separation: ordinary consensus participants need not run arbitrary application VMs in order to agree on L1. Zeno can choose executor software and proofs separately; ZVM can choose an EVM execution client and derive from the L1 stream separately. The base layer still needs deterministic embedded-contract execution (including activated Settlement), data availability, and independently verified native state. Externalization does not excuse counting actual executor, relayer, prover or archive costs.

```mermaid
flowchart TD
    A[Native account blocks and admitted domain data] --> B[Replaceable L1 ordering engine]
    B --> C[Canonical valid execution and Momentum history]
    C --> D[Native balances and embedded contracts]
    C --> E[Settlement assignments and committed inputs]
    C --> F[ZVM inbox and canonical derivation]
    E --> G[Zeno execution domains and receipts]
    G --> H[Commitments or proofs and withdrawal claims]
    H --> D
    F --> I[EVM execution via Engine API]
    C --> J[Authenticated retained data and history recovery]
    J --> E
    J --> F
```

The arrows are interfaces, not a new protocol design. Zeno and ZVM can remain independent. Do not assume they share the same state root, governance, custody or finality policy. The goal is substitutability of the ordering engine behind a versioned, auditable L1 contract, not mandatory convergence of the runtimes.

#### 2.2 Evidence from the actual Zeno follower

The Zeno devnet's `sources.txt`, pinned to commit `cf1c9c0e0f0ca3b257bdbd019c5589c2c27f748f`, selects go-zenon at `2835c436b197fece5c76adf4ba8dc1decca2e3ea` and zeno-executor at `a14bf0e08dad8eabeb1a0e0add9bbaf1e2adac9f` [3]. These are an identified published devnet configuration, not a claim about every deployed node. The executor's `internal/ledger/follower.go` at that exact revision was inspected [4]. Several consequences are stronger than the general architecture description:

- The source interface reads a frontier height and ranged detailed Momentums; confirmation depth, previous-hash continuity, checkpoints, and recent consumed hashes matter for replay and rollback.
- It independently sorts account-block headers by their bytes and cross-checks them against Momentum content. The source comment expressly limits this consistency check: the follower interface alone is not an independent verification of all hashes, signatures and canonicality. Preserve or strengthen the trust contract rather than describing it as trustless by fiat.
- The follower does **not** simply execute all raw user Send blocks sorted by address. The `assigned` path detects Settlement activity and obtains the domain-specific assignment from the source at `(domain, height, hash, next ordinal)`. It checks ordinal continuity and locates the original Send Momentum, which can be earlier than the assignment Momentum. Retention must cover these dependencies or provide equivalent authenticated historical access.
- The decoder's `DecodeAssignedInput` [5] takes the global input index and source account-block hash; the returned input context includes the source Momentum height, timestamp and hash. Its hash-verification precondition is explicit. A faster L1 that changes any of these semantics without migration is not a transparent replacement. Cross-check the IPC and Settlement assignment paths in the next source manifest; no full end-to-end execution audit is claimed.

This matters because an apparently reasonable change (e.g., moving all admitted sends into a new DAG-derived order) can change assigned input indices, source Momentum grouping, timestamps, storage caps, fee attribution, or the point at which a withdrawal becomes eligible. A deterministic order by itself is insufficient; the consumer must know which deterministic order and which context are authoritative.

#### 2.3 ZVM's distinct dependency

The proposal [2] describes a derivation node that maps each Momentum to one EVM block, rewinds through Engine API on L1 reorganization, and uses L1 data to reconstruct the derived chain. Consequently a faster Momentum cadence can change block-number progression, block timestamps and grouping, gas-ceiling opportunities per unit time, and derived parent hashes. It can also change the order of conflicting operations if the envelope order is affected. Even if native state roots are identical, derived application state and observable EVM metadata can differ. The exact ZVM rules and test vectors must be obtained from the maintainer before certifying any upgrade. No private source is presumed accessible.

Consider a deliberately minimal *illustrative* state transition: transaction A writes `x=1`; transaction B, if `x=1`, writes `y=1`. Applying A then B produces `(1,1)`; B then A produces `(1,0)`. The unordered input set is identical. A contract observing block height or time can distinguish even histories with the same input sequence but different grouping. This is not a discovered bug in ZVM or Zeno; it is a proof that set equality is too weak to be the compatibility oracle.

#### 2.4 Compatibility gate ZC-01–ZC-10

These gates supplement J01, J06, J09–J11 of Paper 06; they do not substitute for the RFC invariants. They are research proposals to be reviewed with the maintainers, not unilateral specifications of their systems. Every candidate must either preserve the existing activated rules or demonstrate a coordinated, explicitly versioned migration accepted for that consumer. A migration may change future behavior by agreement; it may not rewrite previously accepted history, silently change custody assumptions, or strand assets/inputs.

| ID | Required property | Test / failure criterion |
|---|---|---|
| ZC-01 | Historical reproducibility | Replay pinned pre-upgrade L1 and domain fixtures with reference implementations. Same historical hashes, assignments, input contexts, commitments and derived roots; any unexplained divergence blocks integration. |
| ZC-02 | Canonical native state and application order | Differential trace of complete valid/rejected account blocks, canonical content vs execution order, Settlement assignment order and ZVM versioned envelope order. Compare actual sequence, not only set/root. |
| ZC-03 | Domain input completeness | Include native and relayed envelopes, deposit, deploy chunks, calls, upgrades, storage purchase, replay protection, rejects and duplicate attempts. A consumer must never skip an eligible finalized input because one worker is missing. |
| ZC-04 | Context and cadence | Preserve or explicitly version height, hash, timestamps, epochs, confirmation policy, acknowledgment windows and time-dependent caps. Test rapid/empty Momentums, multiple inputs in one Momentum and boundaries, including sub-second L1 intervals with repeated Unix-second timestamps and explicit versioned time mapping. |
| ZC-05 | Availability and replay | Recover canonical input bytes, relevant assignment and source-Momentum evidence, proof data and ZVM envelope history from authenticated sources after pruning, faults and operator turnover. Define recoverable horizon and archive/checkpoint trust precisely. |
| ZC-06 | Finality and rollback | Distinguish proposed, ordered, executed and durable L1 effects; verify consumer checkpoints, pending roots and reorg handling. Faster certificate notification cannot authorize irreversible L2 settlement or withdrawal ahead of its own rules. |
| ZC-07 | Escrow and proof compatibility | Preserve activated Settlement ABI, per-domain and asset conservation, input/commitment binding, withdrawal replay prevention and proof verification semantics. Include proof bytes and verification CPU; future proof schemes are distinct versions, not assumed compatible. |
| ZC-08 | ZVM Engine API and client parity | Compare independent derivations across the activation and a forced pre-final reorg, including block parent, timestamp, transaction order, receipts and state root; test Engine API build/validation with equal parent timestamps, second-boundary batching, reorgs and any versioned timestamp mapping. Do not claim ZVM source compatibility until the private/frozen specification and vectors are accessible. |
| ZC-09 | Role independence and inclusion | No forced L1 VM execution, trusted sequencer, exclusive relay or operator-dependent canonical history. Test direct eligible input inclusion with executor/relayer offline; preserve fee/Plasma admission and explicitly authorized fee recipient rules. |
| ZC-10 | Safe evolution | Spork/activation, old/new client and SDK negotiation, header proof verification, historical compatibility, replay/downgrade protection, rollback policy and migration of outstanding deposits/withdrawals. Maintainer review and conformance, not inferred ABI compatibility from similar names. |

All ten are presently NOT RUN as implementation tests. ZC-02/04/05 are already identified as concrete risks from source inspection. No Zeno or ZVM integration is certified by this paper. Scope expands the test requirements without amending prior baselines or declaring new protocol authority.

### 3. Common economics and measurement boundary

Use RFC-00 reference Pi 5 (four Cortex-A76 cores, 8 GB RAM, NVMe, active cooling), peak process RSS 6.5 GB, active storage 1 TB, host writes 150 decimal TB/year at continuous declared target load, 12 W DC/15 W AC 24-hour means, 16 W DC sampled peak. Per direction, framed control <=15 Mbps; all traffic <=100 Mbps ingress and <=25 Mbps egress. RTT 100–250 ms; no converting one-way to RTT twice. Shape all interfaces; measure 1-second/60-second windows and backlog. At least three physical instrumented full-validating and voting Pi peers in the large mixed testbed; they are not passive observers. Report 35 Mbps sensitivity separately and all role costs.

| Regime | Identities | Weight fixture |
|---|---:|---|
| A | 100 | Top tenth 40%, remaining 60% |
| C | 200 | Top tenth 25%, remaining 75% |
| B | 400 | Same proportions as C |

The arithmetic below uses equal identity counts as a diagnostic, not a proof of a weighted adaptation. Run original supported committee sizes first; if a theorem requires n=3f+1, use the closest supported n and record it. Required weighted cases include 20% adversarial weight (concentrated and dispersed), correlation and 10% membership churn. Neither a valid weighted quorum formula nor a low byte count implies a weighted consensus proof. Horizon C is classical; Q requires new primitives and a separate resource qualification. No classical signature or common coin is declared post-quantum.

#### 3.1 Workload units

Native load p is **completed** Send+Receive pairs per second (250, 1,000, 2,000), with 0 and 5 for idle and low-load latency trials. For a stable all-success native stream the accounting assumption is 690 raw bytes per payment (2×345), not a claim of universal serialization size. Offered or ordered work must be reported separately from completion, including rejection, retries, dependence and abandoned operations. Do not count VM transactions as native payments.

Add z and v, *admitted L1 domain input events per second* for Zeno and ZVM respectively. For this screen only, b_z=1,024 and b_v=512 **incremental total L1 account-block bytes per input event**, inclusive of any constituent block bytes assigned to those synthetic events and excluding other domain traffic not in the fixture. The chosen averages are hypothetical budget probes, not measured encodings, expected demand, maximal transaction sizes or claims that each application action takes one block. Deposit/receive, deploy chunks, batch commitments, proof/withdrawal messages, envelopes and any ZVM relayer batch can have different sizes. The true effective bytes must be derived from traces. Do not count the same underlying transfer in both p and z/v; assign each block exactly once in the fixture. Future proofs and receipts, worker messages, replay or serving overhead are separate. A single envelope can contain multiple EVM operations or a fragment; gas, state effects and application throughput are separately reported. The mandatory compatibility gate does not establish a mandatory production load of 500+500 events/s; mixed load is a sensitivity until a demand/quotas profile is reviewed.

#### 3.2 Rate accounting

Let h=1.15 be the inherited framing *sensitivity* from RFC-01/02, M the raw serialized size including all modeled app-level envelopes, and r the produced object cadence per author per second. For a direct full-delivery scenario in which each of N−1 remote authors supplies exactly one object each round, with every source sending to every other identity:

`C = 8 h r (N−1) M / 10^6 Mbps`.

Use actual per-message paths for final evaluation, not universal full fanout. For message types j, sum `8 λ_j M_j k_j h_j / 10^6` in the relevant direction per node, where λ is production or receipt rate and k counts physical copies at that node; vary by role and time. Include each vote, signature/certificate, request, reply, acknowledgment, retransmission, fallback, data proof and peer maintenance message exactly once. h=1.15 is not an empirical TCP/TLS/QUIC multiplier. If actual wire bytes are measured, do not multiply by h again. Signed logical message size and transport envelope are separate evidence.

For c outgoing full payload copies in the synthetic mixed workload:

`D_out = c × 8 h (690p + b_z z + b_v v) / 10^6`.

`C_allow = max(0, min(15, 25 − D_out − P − R))`.

P is separately counted proof-serving traffic and R reserves capacity for unmodeled non-control egress. In this screen P=0 and R=2 Mbps is an **illustrative reservation**, not an adopted RFC gate or a claim that additional traffic fits. If control recovery is already inside C, do not charge the same bytes again in R. The zero-copy egress scenario does not mean zero ingress, zero network cost or a proof of availability. It must be paired with measured external relay and independent full validation. Two-copy failure may be addressed with topology, not by ignoring delivery obligations.

A configuration exceeds the model if C>C_allow or payload+reservation alone exceeds 25. A model-only pass is named `WITHIN_MODEL_ONLY`; this is deliberately weaker than even a full network pass. The full ingress model is not run in the grid: when symmetry and one received payload copy are assumed, compute it separately; all real ingress includes requests, payload and recovery, whether egress copies are zero or two.

### 4. Source freeze: what the code actually says

Three public research implementations and the application follower were inspected at specific commits via GitHub. This is a partial S0 manifest, not a checkout/build of each candidate. Exact commit/tree are separated; relevant source paths and blob IDs are recorded in Appendix B. Where a full source/serialization path is unavailable, maintain a blank rather than manufacture comparable wire sizes.

#### 4.1 Mysticeti: references cost more than a hash in the inspected artifact

The `MystenLabs/mysticeti` research artifact at `faf62c20bf0ea03d4a6b85e458487c52c6c43bad` contains a `BlockReference` with `u64` authority, `u64` round and 32-byte digest [6]. It includes its own reference, a vector of included references, a vector of base statements, a 128-bit timestamp, a boolean epoch marker, a 64-bit epoch and a 64-byte signature. The `BlockDigest` and `SignatureBytes` custom Serde implementations use `serialize_bytes`; `Data<T>` is **not** transparent but serializes its cached bincode bytes as another byte string. `NetworkMessage::Blocks` transports a vector of `Data<StatementBlock>`; the network serializes the outer message with bincode and writes a 32-bit length prefix. `Cargo.lock` identifies bincode 1.3.3 [6,7].

Under the standard bincode 1.3 top-level fixed-integer encoding, each byte-string length is an eight-byte integer, vector lengths are eight bytes, enum variant tags four bytes and bool one byte. For an empty-statement vertex with exactly q=`floor(2N/3)+1` references plus w additional weak references, the field-by-field reconstruction is:

| Field | Bytes |
|---|---:|
| One BlockReference: author, round, digest length, digest | 8+8+8+32=56 |
| Own reference | 56 |
| Includes vector length and entries | 8+56(q+w) |
| Empty statements vector length | 8 |
| Timestamp, epoch marker, epoch | 16+1+8=25 |
| Signature byte string | 8+64=72 |
| Inner StatementBlock subtotal | 169+56(q+w) |
| Data wrapper byte-string length | 8 |
| Outer enum + vector count + TCP length per message | 4+8+4=16 |
| Per object, batch of b identical-size blocks | 177+56(q+w)+16/b |

The final term is an amortized transport contribution, not a fractional wire field. b=1 is the present screen. The model has no transactions, explicit transaction votes, extra weak edges unless w is set, request/reply messages, ping/pong, retransmission, TCP/IP/TLS details or actual peer fanout. It assumes one exact serialization path and conventional bincode options; a golden serialization vector generated with the artifact is still required. It is not a claim that production Sui, a repaired Mysticeti commit rule, or Mahi-Mahi uses this encoding. Source review improves the fidelity of the model but does not substitute for instrumented execution. Further source work must check actual validity predicate, committee sizes and selected commit-rule correction (Paper 03–04), not inherit the theorem from the repository name.

This yields a sharper exclusion than using a generic 32-byte parent hash: the artifact's reference representation requires additional authority/round and byte-string fields. Of the 56 B per included reference, 32 B is the digest itself, 16 B is the explicit authority and round, and 8 B is the bincode byte-string length prefix. Only the last 8 B is strictly a serializer length cost; authority and round carry information that an alternative encoding must recover or bind correctly. A hypothetical canonical 32-byte-reference design may remove these through verified context, but must preserve exact reference identity, equivocation and reference order. The code comments make order especially important: if two blocks from the same authority and round are included, their order determines the conceptual vote. A bitmap plus binding digest does not automatically preserve this rule. A changed codec is a separate engineering experiment, not a source benchmark.

#### 4.2 Narwhal–Tusk: do not conflate certification with unaggregated signature repetition

The pinned Narwhal repository [8] includes `Header` with `payload` and `parents`, separate `Vote`, and `Certificate` containing the header, an `AggregateSignature` and a Roaring bitmap of signers. It is incorrect to assume every transmitted certificate repeats every parent's signatures or that this artifact necessarily transmits one 64-byte signature per signer. The aggregation type, encoding, signing algorithm, worker proof, bitmap representation, collector fanout, certificate frequency, GC and cache behavior must all be traced. The original paper and this source revision are distinct artifacts; verify the exact Tusk path and randomness used by a selected build. The source shows distinct messages, not their measured frequencies.

Under a separately specified unaggregated `q×(32+64)` witness representation, a single own-certificate witness at N=400, q=267 would use 25,632 raw bytes before headers. At four certificates/s from every author to every peer this term alone would be 376.36 Mbps framed. This arithmetic rejects that *unaggregated representation and traffic pattern*, not the inspected aggregate certificate and not Narwhal–Tusk. It is intentionally not entered in the comparative grid. Conversely an aggregated signature may make wire cost far smaller while imposing public-key aggregation, bitmap, pairing/share, verification and cache work; measure rather than assign constant zero overhead. Include header proposal + vote + certificate delivery and avoid double-counting a locally validated vote during certificate validation. Availability worker traffic remains separate.

#### 4.3 Autobahn: cars are not cuts

The SOSP 2024 artifact overview [9] points to an actual `autobahn` branch. We inspected branch commit `6d77e0307e9dc09cc8def2c846a20523646ab4de` of `neilgiri/autobahn-artifact`, not the overview branch. `primary/src/messages.rs` defines a lane header with payload and parent certificate, proposal entries, separate Prepare/Confirm/Commit message variants, consensus votes and a lane vote that can include consensus votes. `hotstuff/src/messages.rs` defines a QC containing a vector of `(PublicKey, Signature)` pairs and distinct timeout evidence. The research source contains comments/TODOs about digest binding; they are audit leads only, not independently reproduced security failures or claims about the published protocol theorem. Freeze the chosen implementation and verify actual digest and validation paths before treating it as a safety reference.

Car availability, cut proposal, cut votes, fast-path and fallback evidence can have different rates; piggybacked votes must be counted once. Use `C_car(r_car) + C_cut(r_cut) + C_vote + C_recovery`, with r_car and r_cut independent. A cut vector cost proportional to lane count does not imply every replica produces such a cut every round. An f+1 PoA under the source model does not mean all participants already hold the data. A lane producer and a cut leader have different burst loads; the source's signature-vector representation needs actual byte/recipient accounting, not transplanting the illustrative q-certificate model. No exact Autobahn whole-protocol Mbps or rank is assigned here. Narrowing follows actual per-role manifests and the attainable batching/latency frontier.

#### 4.4 Bluestreak, Mahi-Mahi and the two hybrids

Bluestreak's October 7 revision [10] describes sparse ordinary blocks with self and optional previous-leader reference and a certification claim; rich leader blocks reference tips from across the committee. Referenceability checks require evidence not necessarily in a block's own causal history. Pull retrieval can erase apparent steady-state savings. We rechecked the primary record; Paper 02 documents the deeper prior primary reading. Do not use the earlier illustrative 256-byte ordinary vertex or 738-byte compact leader as its actual wire format. Author-reported ~320-byte average metadata at 400 validators is a distinct experimental result, not a verified endpoint wire measurement. The paper revision reports an identity-based model; a stake-weighted adaptation is open. A reproducible source revision and full wire manifest were not obtained in this revision. Do not equate a missing public artifact with an impossible protocol.

Mahi-Mahi's original asynchronous protocol is a separate mode; its actual vote/coin, wave maturity, and data retention costs must be reconstructed separately [11]. Dense graph encoding is an independent axis, so the compact-dense grid below is a candidate codec for investigation, not a Mahi-Mahi measurement. The common coin and key setup cannot disappear from its budget. Momentum-Mahi v4 at `e59730ae0a59ae3c62cc815de264ca5cb67e3ddd` and Steelhead v2 are additional comparison branches [12,13]. The eight MM obligations of Paper 06 remain open. A conditional projection counterexample is not proof of full hybrid exploit reachability; same-wave ordering and Zeno Settlement assignment compatibility are nevertheless mandatory tests. Steelhead's adaptive rule and reported formalization are not a substitute for a weighted and resource-bounded implementation. No invented “hybrid discount” is applied.

### 5. Analytical discrimination: real byte cost versus possible encodings

#### 5.1 Direct explicit-reference configuration

Using §4.1 and h=1.15, 4 Hz, b=1, w=0, no other messages:

| N | Diagnostic q | Modeled serialized B/object | Framed direct per-node Mbps | Cadence ceiling at 15 Mbps (Hz) |
|---:|---:|---:|---:|---:|
| 100 | 67 | 3,945 | 14.372 | 4.175 |
| 200 | 134 | 7,697 | 56.367 | 1.064 |
| 400 | 267 | 15,145 | 222.377 | 0.270 |

At N=200 and 400, the specified direct full-delivery configuration is incompatible with the control envelope before payload, votes and recovery. At N=400 it also exceeds 100 Mbps ingress even for the assumed control-only path. At N=100 it nearly exhausts the control allowance; at 2,000 native payments/s one outgoing payload copy (12.696 Mbps) plus this control stream reaches 27.068 Mbps, over total uplink even without R. Batch length amortization alone cannot materially remove the O(q) reference term: taking b→∞ removes only 16 bytes/object. This is evidence against *that serialization × fanout × cadence*, not Mysticeti as a family or all dense DAGs. Lower observed cadence, source-authenticated compression, relay topology, smaller committees, different supported modes or a new proof could change the result. Do not count the same result as multiple independent protocol failures.

For clarity, at N=400, q=267, the exact framed contributions of the **included parent references** are 125.4532608 Mbps for 32q digest bytes and 94.0899456 Mbps for 24q explicit authority/round and length bytes (62.7266304 Mbps for the 16q fields and 31.3633152 Mbps for the 8q length prefixes). The remaining 193 fixed bytes/object, including the own reference and outer wrappers, contribute 2.8338576 Mbps; these sum to 222.377064 Mbps. A hypothetical replacement of only the included reference format with 32 B digests, leaving the fixed component unchanged, would cost 128.2871184 Mbps in the same direct-delivery fixture. This is not a valid decoder design by itself, but demonstrates that the explicit-hash configuration still exceeds the physical limits independently of the artifact-specific representation. The reviewer's approximate 127/95 Mbps split is directionally correct; the values here separate fixed overhead exactly.

The model does not imply a protocol must run at 4 Hz or that 0.27 Hz is achievable while meeting latency. The next comparison must find the feasible cadence/latency region from actual protocol dependencies, not select a rate to manufacture a pass. At 100–250 ms RTT, one cannot simply assign round duration from the count of WAN message delays. There are admission, batching, availability, network and execution waits.

#### 5.2 Matched illustrative compact and sparse encodings

Paper 02's accepted model uses H0=160 B, ordinary sparse `H0+96=256`, rich hash leader `256+32N`, rich compact leader `256+N a+ceil(N/8)+32` with one-byte age field a=1 in this screen, and compact dense `160+ceil(N/8)+32+32w`. These are research codecs, not claimed source serialization. They retain the same baseline header assumption; compact dense must bind exact variants and preserve semantic reference order; compact sparse must bind exact tips, handle older-round escape and separately retrieve supporting claims. A dense sidecar costs 32 B per extra weak reference under this illustration. A real sidecar may cost more; a compressed sparse variant may likewise need escapes and additional weak references. The inherited model's means assume one rich leader per round. The code sweeps the raw-hash sparse leader as well. Dense explicit from §5.1 uses a different, *source-derived* header and reference structure and is not a fair protocol ranking against hypothetical codecs.

At N=400, 4 Hz:

| Candidate encoding | Mean modeled object bytes | Framed direct traffic (Mbps) | Evidence |
|---|---:|---:|---|
| Mysticeti explicit structure | 15,145 | 222.377 | Source-structure reconstruction; not executed serialization |
| Dense compact w=0 | 242 | 3.553 | Hypothetical matched codec |
| Dense compact w=4 | 370 | 5.433 | Hypothetical sidecar sensitivity |
| Sparse hash leader | 288 | 4.229 | Hypothetical mean |
| Sparse compact leader a=1 | 257.205 | 3.777 | Hypothetical mean; 738 B rich object |

The sparse rotating mean cannot establish a peak-leader pass. Compact dense and compact sparse are both worth codec experiments; neither has a demonstrated wire/semantic pass. The nominal difference of ~0.223 Mbps between w=0 compact dense and one-byte sparse is smaller than many unmeasured message terms; one extra 32-byte dense weak link raises that dense stream to ~4.023 Mbps. Thus ordinary reference count alone cannot distinguish them. Keep both, measure round skew, recovery, weak-link distributions and evidence fetch under identical load and attack scheduling. The rich sparse leader's real claim-verification costs and older round offsets may dominate; dense reconstruction can dominate instead. The experiment should attempt to falsify both.

#### 5.3 Mixed application load changes the feasible region

One outgoing copy, R=2 Mbps, P=0, 2,000 native payments/s:

| Incremental Zeno and ZVM input events/s (z,v) | Framed payload Mbps | Remaining control ceiling Mbps | Dense w=0 max Hz | Dense w=4 max Hz | Sparse a=1 max Hz (mean) |
|---|---:|---:|---:|---:|---:|
| (0,0) | 12.696 | 10.304 | 11.60 | 7.59 | 10.91 |
| (100,100) | 14.109 | 8.891 | 10.01 | 6.55 | 9.42 |
| (500,500) | 19.762 | 3.238 | 3.65 | 2.38 | 3.43 |

The last row exposes a new discrimination result: all three compact *4 Hz* configurations exceed the illustrative remaining allowance even before their other control messages. With R=0, compact dense w=0 and the compact sparse rotating mean fit the raw total model at that load; w=4 does not (19.7616+5.432784=25.194384). The conclusion is therefore reserve- and traffic-sensitive, not a categorical denial of domain capacity. The reservation must ultimately be replaced by an empirical model. Even when average control fits, leader and recovery queues may not. Two full outgoing copies at native stretch alone consume 25.392 Mbps before any control. With 100+100 added domain events they consume 28.21824 Mbps; at 500+500 they consume 39.5232 Mbps. These are hard consequences of the declared byte and delivery assumptions, regardless of consensus choice.

The actual admissible domain-input region for a specified control budget C, proof traffic P, reservation R, c>0 is:

`b_z z + b_v v <= (25−C−P−R) × 10^6 / (8 h c) − 690p`.

At N400, p=2,000, c=1, C=3.5533344 (compact dense w=0), R=2, P=0, the RHS is about 733,768 bytes/s; along z=v with the synthetic sizes this is about 477.7 events/s **each**, before other traffic. For w=4 the boundary moves lower. This does not set a proposed Zeno or ZVM quota. An actual quota must account for gas, proof submissions, processing, fairness and fee/Plasma rules, not just bytes. A relay-heavy deployment may shift this bound outward for residential validators while raising the aggregate system cost and trust burden elsewhere. Treat each deployment as a distinct profile.

#### 5.4 Queue experiment: recovery and role burst, not just averages

The supplied Python harness reserves a uniform framed payload rate on a 25 Mbps local link; the remainder services a FIFO control queue in 1 ms ticks. It sends each modeled direct-fanout burst at the start of a 250 ms interval; a recovery event at t=1,000 ms injects 50 raw mapping replies (dense: 32q bytes/reply; rich sparse: 32N). The sparse trace is a selected leader-role window with one rich turn at t=1,000 ms, ordinary turns otherwise; it is not a full uniform 400-author schedule. The original queue rows use R=P=0 (no reserved headroom); the supplemental reservation rows below use R=2 Mbps, P=0 as in §5.3. The reservation is withheld as constant service capacity, not charged again as control bytes. It does not implement votes, network propagation, pacemaker, retransmission, feedback, sender authentication, or Byzantine scheduling. Queue age reports the maximum age of *fully drained* bursts; remaining backlog is reported separately so a censored burst cannot masquerade as a good latency result. Max queue occupancy is measured just after enqueue before service. It is a deterministic constructed service experiment, not protocol simulation.

N=400, 4 Hz, one payload copy, 10 s local window:

| Codec / selected role | Domain input z=v | Extra mapping replies | Peak queued framed bytes | Max fully drained burst age ms | End backlog bytes |
|---|---:|---:|---:|---:|---:|
| Dense w=0 | 0 | 0 | 111,042 | 73 | 0 |
| Dense w=0 | 0 | 50 | 602,322 | 392 | 0 |
| Dense w=0 | 500 | 0 | 111,042 | 170 | 0 |
| Dense w=0 | 500 | 50 | 602,322 | 920 | 0 |
| Dense w=4 | 500 | 0 | 406,680 | 603 | 242,980 |
| Dense w=4 | 500 | 50 | 897,960 | 1,325 | 734,260 |
| Sparse selected rich turn | 0 | 0 | 338,631 | 221 | 0 |
| Sparse selected rich turn | 0 | 50 | 1,074,631 | 699 | 0 |
| Sparse selected rich turn | 500 | 0 | 338,631 | 518 | 0 |
| Sparse selected rich turn | 500 | 50 | 1,074,631 | 1,642 | 0 |

Values rounded to the nearest byte/ms. The recovery traffic is intentionally symmetrical in *type of stress*, not equal size: the mapping workloads differ because the modeled number of required identities differs. Availability of cached mappings at alternate providers, compression, partial replies and request deduplication can change the result. No claim that these requests are necessarily reachable under each source protocol. The dense w=4 mixed case has persistent service deficit even without the burst; the sparse local leader case clears by 10 s but takes substantially longer than a nominal slot. A 920 ms control burst age is not 920 ms consensus finality. Queue priority could reduce one tail by delaying native or domain payloads, so compare both user completion and control latency. Rate limiting cannot discard safety-critical retrieval without a defined recovery path.

**Reservation-cliff sensitivity (same fixture, R=2 Mbps, no mapping burst):** At z=v=500, the payload is 19.7616 Mbps and the residual control service is 3.2384 Mbps. The identical FIFO harness yields:

| Codec | Control Mbps | Positive mean service deficit (Mbps) | Peak framed queue bytes | Max fully drained age (ms) | End backlog (bytes) |
|---|---:|---:|---:|---:|---:|
| Dense w=0 | 3.5533344 | 0.3149344 | 494,868 | 1,126 | 393,668 |
| Dense w=4 | 5.432784 | 2.194384 | 2,844,180 | 4,147 | 2,742,980 |

The w=0 deficit implies growth of 39,366.8 B/s while the assumed workload and reservation persist, even absent mapping requests; the ten-second backlog equals that rate times ten. The w=4 row likewise has a sustained deficit. With the §5.3 sparse rotating mean, control also exceeds 3.2384 Mbps (3.776592456 − 3.2384 ≈ 0.5382 Mbps), but the selected rich-turn trace above is not a full rotation and cannot independently establish the mean. "Unbounded" here describes an ideal infinite FIFO under persistent positive net arrivals: real finite queues must shed, throttle or otherwise change offered traffic, which may itself violate service obligations. These are conditional stability results, not measurements of actual protocol liveness. R=2 is still a sensitivity, not an empirically justified reservation or a new constitutional requirement.

This experiment supports a concrete research priority: measure the actual control/DA scheduler and burst service for a residential Pillar, not only its mean traffic. A fair comparison must include role rotation, recovery-serving nodes, concurrent proof serving and valid malicious dependency requests. In the grid, `EXCEEDS` is a statement about a model; no candidate-family or deployment gate has been failed by the queue model alone.

### 6. CPU, persistence and operator costs

Bandwidth alone is not economics. At p=2,000, 4,000 native signature witnesses/s are implied if each of two blocks has one witness; domain input witnesses, batched signed EVM envelopes, proof verification, certificate/share checks, and invalid messages add work. For a measured rate V for a specific verification operation (checks per core-second), x checks/s consume x/V core equivalents under an isolated linear approximation. On four cores this is not a promise of throughput; measure simultaneously with execution, trie updates, state reads, serialization, network and database compaction. At N=400, 4 Hz, one signature check per remote authored vertex is 1,596 checks/s before other tasks. With 4,000 native checks that is 5,596 checks/s, excluding domain traffic and invalid work. An unaggregated certificate may involve many checks, while an aggregate may involve a distinct expensive verification/key-aggregation path. Never substitute measured Ed25519 speed for BLS or SNARK verification cost. Source-confirmed aggregation is not the same as proof of good CPU scaling.

The 150 TB/year host-write limit corresponds to ~4.756 MB/s average decimal host writes at continuous load. At 4,000 native blocks/s alone that allows ~1,189 device-write bytes/block if there is no other activity. The raw classical native stream occupies 1.38 MB/s, ~43.52 TB/year. At z=v=500 and the synthetic input sizes, the raw incremental payload is 0.768 MB/s; native + domains =2.148 MB/s, ~67.74 TB/year. If all those bytes are written once, a *uniform* host-write multiplier could be at most about 2.21 before 150 TB/year, with no other writes. The corresponding 1 TB ideal raw history horizon is ~5.39 days, before state, indexes, journals, reserve and compaction. This is a conditional lower accounting floor for a store-every-byte model, not a DB benchmark or proof of a necessary host-write amplification. Pruned data can still have been written; total bytes persisted and retained must be measured separately. External archives, authenticated snapshots and availability repair must preserve the actual Zeno replay/withdrawal and ZVM derivation contracts. If pruning makes replay depend on one untrusted archive with no recovery guarantee, it violates the required availability or explicitly changes the trust model. A compact state root is not a substitute for data needed to reconstruct an execution domain.

The source of a performance gain must be identified. A faster Rust client or optimized Go storage path might improve P0/P2/P3 identically. A high-throughput GPU proof system can improve Zeno executor performance without changing base consensus. Conversely, requiring all voting Pillars to run a prover or EVM to participate changes the hardware requirement and fault distribution. Separate node roles: Pillar ordering and native verification, Sentinel dissemination and recovery, optional executor/prover, ZVM derivation/relayer, archive, wallet proof server. Model co-location explicitly rather than add each role's advertised maximum independently. Include device capital amortization, SSD replacement, power, upstream data and egress pricing, downtime, storage growth, and staffing. No current ZNN price, emissions or provider quote is required for the arithmetic conclusions. Use dated CAD/USD quotes and a parameter sweep in later economics work. Never infer sustainability from the existence of an incentive token alone. RFC-02's Sentinel attrition threshold and degraded-mode wall remain in force. A lower Pillar bill achieved by a mandatory underfunded relay is not economic accessibility.

### 7. Momentum cadence: speed without breaking the applications

A potentially valuable design axis is separating internal consensus commit cadence from the public application-facing Momentum projection cadence. Three compatibility experiments (not selected solutions):

1. **Preserved external cadence.** Faster internal ordering feeds a deterministic version-compatible projection at the existing public cadence. This minimizes some migration changes but can erase the wallet/executor latency gain if durable native effects and domain inputs remain visible only at that boundary. Do not assert fast external finality if the client cannot obtain verifiable executed evidence until the next public Momentum.
2. **Versioned faster public Momentum.** Emit more frequent canonical executed commitments with explicitly versioned timestamp, height, epoch/reward, acknowledgment, assignment, header-proof, withdrawal and ZVM derivation rules. Preserve historical prefix. More frequent headers may multiply retention and proof-sync work (10 s→250 ms is 40× headers for continuous fixed cadence) and may make EVM block-level limits behave differently. Measure actual opportunities, not assume a fixed gas limit remains equivalent per second. Both consumers require approved golden vectors and activation tests. In particular, Ethereum's standard timestamp denotes integer Unix seconds [15], and the Paris Engine API requires the proposed payload timestamp to be strictly greater than that of the current head, returning −38003 on invalid attributes [15]. A direct timestamp-preserving 1:1 projection of 250 ms Momentums would repeat integer timestamps: at aligned times T, T+0.25, T+0.50 and T+0.75 seconds, all four map to T, so the latter three cannot each extend their predecessor under that check. This is a concrete incompatibility with an unchanged 1:1, wall-clock-faithful mapping, not a general prohibition on sub-second L1 consensus. Compare batching multiple Momentums into a deterministically derived EVM block, retaining a slower application-facing cadence, or a separately agreed alternative timestamp rule. Simply using `max(parent+1, L1_seconds)` would advance the EVM clock by roughly four seconds per real second at sustained 4 Hz, changing contract deadlines and fork-time behavior. Relaxing monotonicity or changing units to milliseconds is a non-standard execution-client/semantic change requiring explicit authorization, not a drop-in Engine API solution. The private ZVM implementation and selected client configuration remain uninspected; require ZC-04/ZC-08 conformance vectors before claiming compatibility.
3. **Separate authenticated execution/event stream.** Introduce a new versioned adapter that exposes a finalized, ordered, available sequence of domain-relevant input events, bound to canonical L1 commitments, while supporting current Momentum readers through a verified projection. This is a research hypothesis, not a promise of drop-in compatibility. ZVM's proposed one-block-per-Momentum derivation may still require a separately agreed new fork/derivation rule. Zeno's Settlement index assignment and proof interface may require new version binding. Do not expose speculative DAG arrival order as canonical. An adapter without an authenticated chain binding and retention policy fails ZC-02/05/06.

An upgrade cannot be described as transparent solely because it keeps the name Momentum or the same RPC method. A canonical event sequence, header/hash/parent relationship, context, proof and availability promise must travel together. Before selecting a consensus candidate, test whether a minimal adapter preserves activated rules and whether any additional latency outweighs its benefit. If unavoidable semantic changes are necessary, bring the exact migration contract to the respective maintainers. No requirement that ZVM adopt Zeno or that Zeno use ZVM as its only EVM runtime. Preserve existing execution work, not a particular future integration theory.

### 8. Candidate disposition and genuine exclusions

| Candidate/configuration | Current finding | Next discriminator |
|---|---|---|
| P0 existing optimized | Retain as common reference; hardware performance unknown | Pin actual node+devnet+domain trace and compare live native execution, not prefetch/import |
| P1 Narwhal–Tusk | Certified source manifest partial; no actual full traffic result | Capture exact aggregate certificate, vote/worker and randomness paths; equal-weight then weighted proof |
| P2p artifact explicit full-delivery 4 Hz at N≥200 | Model-excluded configuration | Golden serialization and role counters; tune cadence/topology or separately prove compact codec |
| P2p/P2a authenticated compact | Conditionally retain; compression and proof transfer open | Exact decoding including competing variants, reference order, weak links, misses; P2a coin cost separately |
| P3 Bluestreak | Conditionally retain; illustrative sparse cost not artifact measurement | Obtain pinned implementation/serializer; role burst and retrieval tests, leader rotation and weight assumptions |
| P4 Autobahn | Retain; source path pinned, cut/PoA manifest unfinished | Extract real vote/PoA/QC paths and independent car/cut rate/coverage behavior |
| P5 Momentum-Mahi | Existing comparator; MM obligations remain open | Reproduce full-slot reachable cases, verify Settlement/VM seam and exact resource accounting |
| P6 Steelhead | Research comparator only | Verify actual adaptation, formal model, key/coin and prefix progress, source pure-mode controls |
| All: two full outgoing classical payload copies at native stretch | Model-excluded under 25 Mbps and h=1.15 | Alternate topology or load/committee regime; disclose external cost |
| All: mandatory L1 re-execution of arbitrary domain VMs | Incompatible with this study's required interface boundary unless separately authorized as an explicit change | Keep runtime outside consensus-critical execution; actual proof/Settlement costs still counted |

No entire protocol family eliminated; no full wire manifest complete and no required physical or weighted gate run. The narrowing is stronger than merely restating topology: the inspected explicit representation under direct high-cadence distribution is a specific target for removal or redesign, and the mixed workloads reveal why even compact control codecs need data-plane and resource separation. A candidate that only works by stripping the data required by Zeno or ZVM is not an acceptable substitute. An alternative that changes future semantics can be investigated with explicit migration rather than silently rejected or accepted. The governing RFC-01 escalation rule is unchanged.

### 9. The next experimental work: discriminators with closure criteria

This is a pre-registration proposal, not an account of completed experiments. Run S0 evidence freeze, then S1 baseline, S2 discriminators and S3 formal obligations in the order established by Paper 06 (overlap independent work where compatible). Record actual source revision and full manifest. Each test must distinguish evidence status `NOT RUN`, `INSUFFICIENT`, `MODEL EXCEEDS`, `MEASURED FAIL`, and `PASS` within scope; no paper-only pass is an integrated production qualification.

| Gate | Deliverable | Falsifier or decision relevance |
|---|---|---|
| EC01 | Exact encoded golden objects: Narwhal proposal/vote/cert; Mysticeti vertex/request/reply; Mahi-Mahi coin; Bluestreak ordinary/rich/claim; Autobahn PoA/cut/fast/slow | Byte accounting mismatch invalidates model calibration; document inaccessible artifacts |
| EC02 | Source-compliant rate/recipient graph and per-role transport counters, idle + 5/250/1000/2000 native load | A claimed low-byte design omits necessary votes, retrieval or traffic; compare measured, not assumed rates |
| EC03 | P0 reference native execution and ZC replay corpus, with current Zeno devnet and independently provided ZVM vectors | Divergent canonical execution, assignments or derivation blocks integration |
| EC04 | Full DAG compact codec tests with equivocation, weak links, missing context and round-age escape; sparse claims/leader decoder | Ambiguous reconstruction, binding failure, loss of original vote semantics or unbounded retrieval |
| EC05 | Discrete-event **protocol** traces, after valid message/state models exist; within-model faults, paced arrival, pull bursts, role rotation | Failure of prefix progress, fair admission or modeled queues; distinguish beyond-model stress |
| EC06 | Three physical voting/full-validating Pi nodes in mixed WAN testbed, 24h and 60m recovery | Control/total/CPU/RSS/writes/power/latency gate missed; raw counters and sustained/drained backlog required |
| EC07 | Mixed native+domain fixture, exact input composition and completion definitions, independent replay | Changed input order/semantics or underestimated overhead; no conflation of VM ops with native payments |
| EC08 | Cold/warm proof and history retrieval, archive/provider failure, executor/relayer stopped | Missing recoverable inputs, stale proof trust, or required single operator violates stated contract |
| EC09 | Crypto/VM/proof isolation profiles, per-role core time, cost/energy, no mandatory L1 VM | Claimed savings depend on not counting proof or specialized service; compare cost to same service |
| EC10 | Committee and leader profile, weighted/regime proof obligations, churn/correlated fault fixtures | Unproved conversion of identity thresholds, unsupported quorum/coin or availability model; handoff to Paper 02 |
| EC11 | Cadence migration differential ZC-01–10 and full mixed-version activation trace | Historical divergence, new unapproved time/custody semantics or lost data; test all applicable consumer versions |
| EC12 | Comparative report under RFC-01 §9.1, with alternative configurations and remediation attempts | Cannot eliminate family on illustrative or B-only failure; rank only comparable passed candidates, no custom hybrid by default |

For every run freeze seeds, source tree, dependency/compiler/runtime flags, test keys, network graph/shaping, actual membership weights/operator mapping, offered mix, admission limits, queue priorities, workload fixture hash, duration, packet and app-level counters, exact serialized byte totals, repeated trials and uncertainty. Report p50/p95/p99 and success fraction for native Send and spendable Receive; separate Zeno input assignment, accepted batch/withdrawal phases and ZVM derivation/finality lag. Count empty headers and historical bytes. Measure real role rotation and faults using isolated authorized testbeds only. All domain tests remain subject to their own security model. Do not certify Zeno Phase 2 proving correctness from an L1 performance screen or ZVM bridge trust from successful derivation.

#### 9.1 Handoff to Chapter 2 — The Weight of Agreement

The primary remaining question is not which protocol claims the highest TPS. It is which candidate's actual proof premises can survive concentrated voting weight without destroying efficiency, leader fairness or independent data custody. Paper 02 should produce a theorem-assumption matrix for P1–P4 and the comparison hybrids: quorum thresholds, identity-vs-weight counting, sampling, stake scheduling, coin share distribution, reconfiguration and custody. Start with impossibility/counterexamples and exact model conversion, then measure what can be carried over unchanged. If a weighted adaptation requires rearchitecting the central mechanism, report that as integration cost; if an incompatibility is mathematically demonstrated, record it under the proper RFC gate. Do not treat absent proofs as established impossibility. Continue maintaining the ZC compatibility matrix in every subsequent paper. The final selection must preserve both projects and the source-bound trust contracts; it is not decided by this study.

### 10. Research verdict

Prioritize the *least-complex* configurations with plausible resource headroom for exact manifests and replay tests. The explicit direct-fanout source reconstruction makes the encoding/topology question unavoidable. Compact dense and sparse formats are both plausible at lighter mixed loads, but neither is proven to survive authentic evidence recovery, sustained domain traffic or weighted committees. Narwhal certification and Autobahn's distinct lane/cut structure cannot be honestly ranked until their full costs are measured. Mahi-Mahi's randomized model and the hybrid branches cannot be ranked from a partially synchronous metadata screen. This is deliberate narrowing by exclusion of specific configurations and by prioritization of uncertainties with decision value, not a premature winner.

Zeno and ZVM are now explicit hard compatibility requirements in this proposed research series. No native consensus candidate can win by invalidating existing execution-domain assumptions or moving costs into invisible mandatory infrastructure. The appropriate next decision is S0 manifest completion and S1 compatibility baseline, not production integration. Independent hostile review should challenge all arithmetic and source-structure assumptions, particularly the bincode reconstruction, the mixed input byte accounting, the queue experiment's service abstraction, and whether ZC-01–ZC-10 actually protect the interfaces. Seek maintainer input before treating any application contract as a frozen implementation spec.

---

### Appendix A — Reproduction package

`consensus_screen_v0.2.py` is a standard-library Python 3.10+ harness. The original v0.1 script was present in the original ZIP package (SHA-256 `f564dd3f21795e699fdb6c9cfda29a50be41a88431f296feafb0b400579d7fc7`); the standalone paper did not contain it, so reproducibility from the paper alone was incomplete. The revised script is embedded below (originally supplied separately), with SHA-256 `d4aa70bf9816c9cc0333c86d73509e6e07b941507484d07e0e51e51d5263c319`. Save the code block verbatim, including the final newline, as `consensus_screen_v0.2.py` and run:

```sh
python consensus_screen_v0.2.py screen_results_v0.2.csv
```

The original 1,620-row grid and all original queue scenarios remain unchanged. It constructs 3 committee sizes × 4 cadences × 3 native loads × 3 mixed loads × 3 egress-copy counts × 5 format models. It uses exact rational arithmetic internally, prints deterministic local service traces for dense and sparse role windows, and now additionally prints the included-reference decomposition and R=2 queue traces. The revised script ran successfully with regression assertions, and the regenerated CSV is byte-identical to the original (SHA-256 `c17f46a7c6fa294987b4c78457e65bbc400798a28bb82df13af95486bfe1f3b7`). CSV uses decimal floats for convenience; exact arithmetic is in the script. The CSV is a research data output, not a benchmark. Idle and low-load tests, actual code serialization, source-compliant protocol simulation and physical runs are not yet implemented. The sparse selected-turn trace is not the same averaging window as the grid. The timestamp assertion is only a mathematical quantization example, not a run of an execution client.

```python
"""Stage-0 arithmetic and discrete-event service-queue screen, not protocol simulation.
Python 3.10+, standard library only. No networking or protocol implementation.
"""
from dataclasses import dataclass
from fractions import Fraction as F
from math import ceil
from collections import deque
import csv, sys
from pathlib import Path

H=F(115,100); UP=F(25); DOWN=F(100); CONTROL=F(15)
YEAR=365*24*3600

def mbps(bytes_per_s): return F(bytes_per_s)*8*H/10**6

def q(n): return 2*n//3+1

def source_mysticeti(n, weak=0, batch=1):
    # bincode 1.3 fixed-int model: each reference 8+8+8+32 bytes.
    # StatementBlock: own ref, two vec lengths, u128, bool, u64, byte-string sig.
    # Data wrapper 8; outer message enum 4 + vec length 8 + TCP prefix 4 per batch.
    return 177+56*(q(n)+weak)+F(16,batch)

def dense_compact(n,weak=0): return 160+ceil(n/8)+32+32*weak

def sparse(n,a=1):
    # Paper 02 illustrative format, not Bluestreak source serialization.
    ordinary=160+96; leader=160+128+ceil(n/8)+a*n
    return F((n-1)*ordinary+leader,n),leader

def sparse_hash(n): return F((n-1)*(160+96)+(160+96+32*n),n)

def payload(p,z=0,v=0,zbytes=1024,vbytes=512):
    # Incremental ALL L1 account-block bytes per domain input, not VM operations.
    return mbps(690*p+z*zbytes+v*vbytes)

def control(n,r,m): return mbps((n-1)*F(r)*m)

def max_rate(n,m,cap): return cap/mbps((n-1)*m)

@dataclass(frozen=True)
class Scenario:
    n:int; r:int; payments:int; z:int; v:int; copies:int; proof: F=F(0); reserve:F=F(0)
    @property
    def data(self): return self.copies*payload(self.payments,self.z,self.v)
    @property
    def allowance(self): return max(F(0),min(CONTROL,UP-self.data-self.proof-self.reserve))

def queue_trace(n, rate, object_bytes, workload, events, seconds=10, reserve=F(0)):
    """Deterministic fluid payload and queued control burst service, 1 ms ticks.
    events: (time_ms, raw extra bytes). All normal control sent in a round burst.
    Payload and optional non-control reservation are withheld per tick;
    remaining capacity is FIFO control. Reservation is in framed Mbps.
    No network delays/peer feedback/consensus/votes. Frames charged exactly once.
    Returns max queued framed bytes and max age of a fully drained burst.
    """
    per_tick=(UP-workload-reserve)*10**6/F(8000)
    if reserve<0 or per_tick<0: raise ValueError('invalid reservation or payload plus reservation exceeds link')
    assert 1000%rate==0
    extra={}
    for t,b in events: extra[t]=extra.get(t,0)+b
    fifo=deque(); backlog=F(0); peak=F(0); age=0
    for t in range(seconds*1000):
        incoming=F(extra.get(t,0))
        if t%(1000//rate)==0:
            size=object_bytes(t) if callable(object_bytes) else object_bytes
            incoming+=(n-1)*size
        if incoming: fifo.append([t,incoming*H]); backlog+=incoming*H
        peak=max(peak,backlog)
        room=per_tick
        while room and fifo:
            b=min(room,fifo[0][1]); fifo[0][1]-=b; room-=b; backlog-=b
            if fifo[0][1]==0: age=max(age,t-fifo[0][0]+1); fifo.popleft()
    return float(peak),age,float(backlog)

def main():
    out=Path(sys.argv[1]) if len(sys.argv)>1 else Path(__file__).with_name('screen_results_v0.2.csv')
    rows=[]
    for n in (100,200,400):
      formats={'source_explicit_mysticeti':source_mysticeti(n),'compact_dense_w0':dense_compact(n),'compact_dense_w4':dense_compact(n,4),'sparse_illustrative_1byte':sparse(n)[0],'sparse_illustrative_hash':sparse_hash(n)}
      for p in (250,1000,2000):
       for z,v in ((0,0),(100,100),(500,500)):
        for r in (1,2,4,8):
         for copies in (0,1,2):
          s=Scenario(n,r,p,z,v,copies, reserve=F(2));
          for name,m in formats.items():
           c=control(n,r,m)
           rows.append([n,r,p,z,v,copies,name,float(m),float(c),float(s.data),float(s.allowance),float(max_rate(n,m,s.allowance)), 'EXCEEDS' if c>s.allowance or s.data+s.reserve>UP else 'WITHIN_MODEL_ONLY'])
    with out.open('w',newline='') as f:
      w=csv.writer(f);w.writerow(['n','r','completed_native_payments_s','zeno_input_s','zvm_input_s','payload_egress_copies','format','object_B','control_Mbps','payload_Mbps','remaining_control_Mbps','max_cadence_hz','screen']);w.writerows(rows)
    print('Source-structure reconstruction and model traffic (4 Hz):')
    for n in (100,200,400):
      m=source_mysticeti(n); print(n,q(n),float(m),float(control(n,4,m)),float(max_rate(n,m,CONTROL)))
    print('N400 reference components (digest, struct/length overhead, fixed bytes):',
          *(float(control(400,4,x)) for x in (32*q(400),24*q(400),193)))
    print('Mixed payload/allowances at 2000 native payments/s, one copy, reserve 2 Mbps:')
    for z,v in ((0,0),(100,100),(500,500)):
      s=Scenario(400,4,2000,z,v,1,reserve=F(2)); print(z,v,float(s.data),float(s.allowance))
      for name,m in [('dense',dense_compact(400)),('dense_w4',dense_compact(400,4)),('sparse',sparse(400)[0])]: print(name,float(control(400,4,m)),float(max_rate(400,m,s.allowance)))
    for copies in (1,2):
      for z,v in ((0,0),(100,100),(500,500)):
       d=payload(2000,z,v)*copies; print('payload',copies,z,v,float(d))
    print('10-second local FIFO control service model, 400 peers, 4 Hz; 50 mapping requests at t=1000ms:')
    for w in (0,4):
      m=dense_compact(400,w)
      for z,v in ((0,0),(500,500)):
        load=payload(2000,z,v)
        for burst in (0,50):
          print(w,z,v,burst,queue_trace(400,4,m,load,[(1000,burst*32*q(400))]))
    load=payload(2000,500,500)
    reserve=F(2)
    for w in (0,4):
      deficit=control(400,4,dense_compact(400,w))-(UP-load-reserve)
      trace=queue_trace(400,4,dense_compact(400,w),load,[],reserve=reserve)
      print('Reserved mixed queue:',w,'deficit Mbps',float(deficit),'trace',trace)
    print('Sparse local role sensitivity: one rich turn at t=1000 ms; optional 50 mapping requests to that leader:')
    leader=sparse(400)[1]
    for z,v in ((0,0),(500,500)):
      for burst in (0,50):
        print(z,v,burst,queue_trace(400,4,lambda t:leader if t==1000 else 256,payload(2000,z,v),[(1000,burst*32*400)]))
    # Exact regression checks against independently derived expressions.
    assert q(400)==267 and source_mysticeti(400)==15145
    assert dense_compact(400)==242 and sparse(400)[1]==738
    assert payload(2000)==F('12.696') and 2*payload(2000)>UP
    assert payload(2000,100,100)==F('14.10912')
    assert payload(2000,500,500)==F('19.7616')
    assert control(400,4,dense_compact(400))==F('3.5533344')
    assert Scenario(400,4,2000,500,500,1,reserve=F(2)).allowance==F('3.2384')
    assert queue_trace(400,4,dense_compact(400),payload(2000),[])[2]==0
    assert control(400,4,32*q(400))==F('125.4532608')
    assert control(400,4,24*q(400))==F('94.0899456')
    assert control(400,4,193)==F('2.8338576')
    assert control(400,4,source_mysticeti(400))==F('222.377064')
    assert control(400,4,dense_compact(400))-(UP-load-reserve)==F('0.3149344')
    assert queue_trace(400,4,dense_compact(400),load,[],reserve=reserve)==(494868.0,1126,393668.0)
    assert queue_trace(400,4,dense_compact(400,4),load,[],reserve=reserve)==(2844180.0,4147,2742980.0)
    # Integer Unix-second projection of four quarter-second arrivals.
    ts=[(1700000000000+i*250)//1000 for i in range(4)]
    assert ts==[1700000000]*4
    print('PASS: regression assertions;',len(rows),'model rows; wrote',out)
if __name__=='__main__': main()
```


### Appendix B — Source and evidence register

Directly inspected sources are marked SOURCE or PRIMARY; inherited primary-paper reading scope is preserved from the accepted DAG Engineering series, not upgraded to newly reproduced results. The date of source access is 2026-12-03. Each GitHub file link uses the commit, not the associated tree. The source artifact's README and dependency manifest must be frozen with its build for reproducibility; no external candidate binary was executed in this revision.

1. digitalSloth, [Project Zeno](https://forum.zenon.org/t/project-zeno/2384), November 2026. PRIMARY developer description. Phase 1 scope, Settlement, executor, stated Phase 2 intent and prove-on-challenge fallback. A roadmap is not deployment evidence.
2. sol, [Zenoglyphs VM (ZVM)](https://forum.zenon.org/t/zenoglyphs-vm-zvm/2371), September 13, 2026. PRIMARY developer proposal. Inbox, derived EVM, one block per Momentum, Engine API, reorgs, proposed transaction envelopes, explicitly open decisions, exit trust limits. Implementation source private according to post; no source audit or verified current launch claim.
3. Zeno-L2, [zeno-devnet sources.txt](https://github.com/Zeno-L2/zeno-devnet/blob/cf1c9c0e0f0ca3b257bdbd019c5589c2c27f748f/sources.txt), SOURCE. Commit `cf1c9c0e0f0ca3b257bdbd019c5589c2c27f748f`, associated tree `733ed2756f61d8088c5f65b88e60f99c07e02d6e`; blob `683cfa9dd4217b8f88f6b592389fc83f8b98caf8`. Pins Go client `2835c436b197fece5c76adf4ba8dc1decca2e3ea`, executor as in [4], console `cce1847a6dadfcf89c08e047fb7357cc38be1271`, Rust contract SDK `bc1548d75473797f24bb3eb79f5594969c596e39`. These dependencies were identified, not all audited or run.
4. Zeno-L2, [internal/ledger/follower.go](https://github.com/Zeno-L2/zeno-executor/blob/a14bf0e08dad8eabeb1a0e0add9bbaf1e2adac9f/internal/ledger/follower.go), SOURCE. Commit `a14bf0e08dad8eabeb1a0e0add9bbaf1e2adac9f`, associated tree `00323994f2165d6dc81da300eabe311ddb30cf43`; blob `037a33221ec5b470d1e1716f6680bc3ff130b843`. Source interface and trust note (19–33), resume and confirmation fields, processMomentum and assigned paths (~393–555). Explicit dependence on Settlement assignments rather than merely address sorting all sends.
5. Zeno-L2, [internal/ledger/decode.go](https://github.com/Zeno-L2/zeno-executor/blob/a14bf0e08dad8eabeb1a0e0add9bbaf1e2adac9f/internal/ledger/decode.go), SOURCE. Same commit as [4], blob `e06d92b697d048be160d02ac869311ef77b605ac`. `DecodeAssignedInput` precondition and context, especially ~79–99 and ~186–209. Full IPC and L1 assignment execution audit outstanding.
6. MystenLabs, Mysticeti research artifact, SOURCE. Commit `faf62c20bf0ea03d4a6b85e458487c52c6c43bad`; associated tree `31a39733749446c08cb00cea84d6efd88edc8fb7`. [types.rs](https://github.com/MystenLabs/mysticeti/blob/faf62c20bf0ea03d4a6b85e458487c52c6c43bad/mysticeti-core/src/types.rs), blob `c93df50f40ae481d993d7facd7896ef8d9cc4fcf` (types and fields, ~4–123); [crypto.rs](https://github.com/MystenLabs/mysticeti/blob/faf62c20bf0ea03d4a6b85e458487c52c6c43bad/mysticeti-core/src/crypto.rs), blob `920acd9f4abff86d29ee6cdb2852c932c6671f3e` (lengths, 18–28; serialize_bytes ~309–343); [data.rs](https://github.com/MystenLabs/mysticeti/blob/faf62c20bf0ea03d4a6b85e458487c52c6c43bad/mysticeti-core/src/data.rs), blob `9c9561362d3bd448ac0424cb09629bf87d526f7e` (cached, nontransparent byte-string wrapper); [network.rs](https://github.com/MystenLabs/mysticeti/blob/faf62c20bf0ea03d4a6b85e458487c52c6c43bad/mysticeti-core/src/network.rs), blob `97f8abccb21c0887039184639b962abe4db6d0f2` (enum ~35–49; serialized length and bytes 400–402). [Cargo.lock](https://github.com/MystenLabs/mysticeti/blob/faf62c20bf0ea03d4a6b85e458487c52c6c43bad/Cargo.lock), blob `3689ecedece46eba18cd31f7a79bd7befdbf1bea`. Original paper: [Mysticeti, NDSS 2025](https://arxiv.org/abs/2310.14821), inherited primary reading Papers 01–04; this artifact is not production Sui or a proven repaired version.
7. [bincode 1.3.3 options documentation](https://docs.rs/bincode/1.3.3/bincode/config/index.html). Reference for standard top-level functions' fixed-int encoding; exact code path must still be tested against golden vectors. Not independently executed; arithmetic explicitly conditional on this configuration.
8. MystenLabs, Narwhal SOURCE, commit `e67f91530e6bd4ef7808e42f548f07e58764ec5b`, tree `8ae2abffd734994cc00c4ec41c26ef78c4ac549e`. [types/src/primary.rs](https://github.com/MystenLabs/narwhal/blob/e67f91530e6bd4ef7808e42f548f07e58764ec5b/types/src/primary.rs), blob `275e527616bfb5cc9b303de7b5712cebe9e54cf4`. Header (~77–85), Vote (~259–265), Certificate (~388–392), aggregate/bitmap verification path. Original protocol: [Narwhal and Tusk, EuroSys 2022](https://arxiv.org/abs/2105.11827), inherited Papers 01–04. Exact source proof and traffic correspondence outstanding.
9. Autobahn [artifact overview](https://github.com/pwang200/autobahn/blob/afd14d17d8a852cece43a2381fc6eb16e6ede379/README.md), SOURCE; overview commit `afd14d17d8a852cece43a2381fc6eb16e6ede379`, tree `ad23d0be46efdf9b996e6d7c71881f3abc66387c`, blob `15e8dc37f06720736eac15eb4d4b96377b4f5642`. Actual `neilgiri/autobahn-artifact` autobahn branch commit `6d77e0307e9dc09cc8def2c846a20523646ab4de`, tree `b4665849b073fe5df38fc6a3353fe0e9b665e660`: [primary/src/messages.rs](https://github.com/neilgiri/autobahn-artifact/blob/6d77e0307e9dc09cc8def2c846a20523646ab4de/primary/src/messages.rs), blob `eaaf4cc1634cab945a13c4b1fbcf69fad9a85c90` (Proposal, ConsensusMessage, Header, ConsensusVote and Vote); [hotstuff/src/messages.rs](https://github.com/neilgiri/autobahn-artifact/blob/6d77e0307e9dc09cc8def2c846a20523646ab4de/hotstuff/src/messages.rs), blob `1cb21cc8789cae81ff5bf066a385a38ea1bd918f` (QC, Timeout, TC). Original [Autobahn, SOSP 2024](https://arxiv.org/abs/2401.10369v4), inherited Papers 01–02, 06. No security judgment from TODO comments alone.
10. Polyanskii, Vorobyev, Müller, [Bluestreak, ePrint 2026/898](https://opencryptology.org/2026/898), revised October 7, 2026. PRIMARY bibliographic record and abstract rechecked, mechanism reading inherited from Paper 02; no new implementation source retrieved. No claim of independently reproduced benchmark.
11. [Mahi-Mahi, ICDCS 2025](https://arxiv.org/abs/2410.08670), inherited primary mechanism reading Papers 01 and 04. Separate source and coin manifest outstanding.
12. DeeZ/0x3639, [Momentum-Mahi v4](https://github.com/0x3639/zenon-consensus-upgrade/commit/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd), previously pinned commit, tree `d27c7c89bf0ca1771088f7d7dc481b408a11f3e4`. Inherited Paper 06 MM-01–08 audit; no new full implementation review.
13. [Steelhead, arXiv:2609.30163v2](https://arxiv.org/abs/2609.30163v2), September 28, 2026. Inherited Paper 04 primary reading; no independent Lean proof check or benchmark.
14. Architectural Renaissance, RFC-00–05 v1.0; DAG Engineering, Papers 01–06 v1.0. Accepted research baselines (not deployed code or proven integration). RFC-00 §§4–5, RFC-01 §§5,8–9, RFC-02 economics/DA, RFC-03 boundedness, RFC-04 execution and RFC-05 recovery/verification; Paper 02 §§7–8; Paper 06 §§5,6,12,13. Retain all scope limits and errata.

15. Ethereum, [Execution APIs — Paris, engine_forkchoiceUpdatedV1, specification point 8.1](https://github.com/ethereum/execution-apis/blob/32fae20be73cdecc8881559682f533ec371e17d3/src/engine/paris.md) and [Execution specifications — Shanghai TIMESTAMP instruction](https://ethereum.github.io/execution-specs/src/ethereum/forks/shanghai/vm/instructions/block.py.html). PRIMARY specification excerpts inspected 2026-12-03; integer Unix-second semantics and strict parent-time comparison. The original Engine API link was live; on 2026-12-03 the assembly re-verified the strict timestamp rule at commit `32fae20be73cdecc8881559682f533ec371e17d3`, blob `63482dba6f0442dae1242ae8da40f65a84b159b5`. This is a new immutable reference, not proof of the exact original inspected snapshot or a frozen ZVM implementation or tested client. Verify exact fork/client version in EC11.

### Appendix C — Independent hostile-review instructions

- Reproduce the script and check the source-structure byte reconstruction against [6–7]. Find any missing wrappers or serialization options. Verify the distinction between exact field sizes and unmeasured message frequencies. If possible produce an actual artifact golden byte vector; identify whether the chosen q and w correspond to valid source objects.
- Check all arithmetic, including reservation sensitivity, batch amortization, sparse rich-role queue and mapping bursts, write budget, and the mixed-domain event accounting. Challenge symmetry, rate/recipient assumptions, finite-window censoring, and the decision to use direct fanout only in this screen. Do not allow a model-only pass to become a physical benchmark or an encoding failure to become family elimination.
- Verify the Zeno follower's assignment and context logic at the pinned commit. Check which earlier raw-sort interpretations are incorrect. Challenge ZC-01–10 against actual Settlement fee attribution, proof/withdrawal, epoch/reorg and data-recovery behavior. Demand exact frozen ZVM vectors and independent derivation before granting ZVM compatibility; distinguish proposal claims from deployed facts.
- Check preservation of RFC-01 §9.1 and RFC-00 A/B/C gates. A successful 400-node diagnostic is not required to prove the theorem and a B-only failure is not custom-hybrid escalation evidence. Review proposed additional mixed workloads as sensitivities, not silent new target obligations.
- Identify specific tests that could overturn a narrowed configuration or priority. Return ACCEPT, REVISE or REJECT with scoped findings. Independent acceptance was open at publication of v0.2 and has since been granted in the Volume II final audit. Golden serialization, implementation and physical gates remain open.


### Appendix D — Revision disposition (v0.1 → v0.2)

| ID | Disposition | Evidence / remaining limitation |
|---|---|---|
| B1 | Addressed | Appendix A embeds the revised runnable harness and identifies both script hashes. Regenerated grid is byte-identical; The earlier v0.2 ZIP included CSV, script, log and manifest; this consolidated document embeds the code itself. No claim of protocol execution. |
| M1 | Addressed | §§4.1/5.1 split digest, authority/round, bincode length and fixed terms exactly. Explicit 32 B references still exceed the declared direct-delivery budget at N400/4 Hz; no family rejection. |
| M2 | Addressed | §5.4 and the harness retain the original R=0 runs and add R=2 queue cases with exact regression checks, including the positive w=0 deficit. |
| N1 | Addressed | §7, ZC-04 and ZC-08 incorporate standard integer-second/strict-parent timestamp constraints; [15] supplies the primary reference. No ZVM source access or live client conformance test claimed. |

Assembly verification: the preserved v0.2 hash matches; B1, M1, M2 and N1 remain represented in the chapter. Both embedded scripts executed successfully and the original 1,620-row grid hash matches. The prior hostile review and revision are recorded; the supplied final independent audit accepts Chapter 1 v0.2 at research level and closes all four findings. No prior locked baseline or repository content changed. All original source and experimental evidence limits remain in force.

---

## Chapter 2 — The Weight of Agreement

*When stake, identities, randomness, and physical custody cease to be interchangeable.*

### 2.1 Decision question and evidence boundary

Volume I, Papers 02 §8, 04 §9 and 05 §4 identified a family of incompatible inferences. We now quantify its importance using the actual RFC-00 stake fixtures, rather than relying exclusively on the four-identity illustrative counterexample. The objective is to decide which source mechanisms need a small parameter adaptation and which require a new security model. This is a Stage-0 static theorem-assumption screen, not the full weighted Regime A test. The analysis explicitly does not infer a live stake distribution from the synthetic fixtures.

The first task is to distinguish three mechanisms often collapsed into the same word quorum:

- **Consensus authority:** who can make two conflicting values impossible under the fault model?
- **Randomness authority:** who can predict, bias, or prevent reconstruction of a common coin before its prescribed reveal point?
- **Data custody:** how many distinct valid fragments remain retrievable after the permitted coalition withholds or loses data?

The first question uses stake. The second may use shares that do not correspond to stake. The third uses decodable fragment sets and actual retention. Signing a statement proves none of the latter properties without an explicit relationship between the signer and the mechanism.

### 2.2 A source-grounded distinction between candidates

Additional inspected primary sources, pinned to the same artifact commits as Chapter 1:

| Source | Observed mechanism | Scope of evidence |
|---|---|---|
| [Mysticeti `committee.rs`](https://github.com/MystenLabs/mysticeti/blob/faf62c20bf0ea03d4a6b85e458487c52c6c43bad/mysticeti-core/src/committee.rs), blob `4a4089807da0c0bd56d19a2a18555e693d5318a2` | Positive integer stake; total stake; strict one-third and two-thirds threshold comparisons; stake accumulation over distinct authorities; stake-aware leader selection; equal-stake benchmark constructor | Source inspection of committee primitives (lines 36–80, 122–179, 190–192, 306–324). Not a validation of all commit rules or a proof of a Zenon port. |
| [Narwhal `config/src/lib.rs`](https://github.com/MystenLabs/narwhal/blob/e67f91530e6bd4ef7808e42f548f07e58764ec5b/config/src/lib.rs), blob `3f18b947b1549f4fba0e4e745860691dc04ca1f3` | `Stake` is `u64`; authority stake and quorum/validity threshold functions | Source declarations and accessors inspected (lines 99, 489, 541–556). Not an audit of Tusk randomness, complete certification or live reconfiguration. |

This is useful evidence: do not treat every candidate as starting from zero on weighted quorum support. The Mysticeti artifact explicitly assigns weights, while its benchmark constructor assigns equal stake. Even so, a weighted implementation can retain unstated count-based assumptions in leader sampling, decision rules, certificate caches, epoch closing or fast paths. Its weighted leader code also uses floating-point weights in sampling; canonical cross-client leader selection requires specified arithmetic, ordering, seed and reproducible vectors, not an assumption of equivalence to Zenon's leader schedule. The inspected Narwhal implementation is similarly not a proof of a weighted asynchronous coin. A candidate with existing weighted machinery deserves source-audit priority, not an automatic safety pass. A newly implemented weighted profile must be evaluated against its own actual proof, not a convenient unweighted theorem.

### 2.3 Exact stake screen

For total positive weight W and a fixed epoch, let Q be a certificate threshold, F an upper bound on Byzantine weight. Two certificates intersect in at least 2Q−W weight. To force honest overlap require 2Q−W>F; to collect a quorum without adversarial cooperation require Q≤W−F. The customary Q>2W/3 and F<W/3 combination suffices for these set properties. It does not prove locks, validity, or commit-prefix agreement. In particular, count-based cryptographic thresholds are not obtained by substituting a fractional stake weight into a formula for number of distinct parties.

Use the inherited two-tier fixtures: A100 top ten identities hold 40%, C200 top twenty hold 25%, B400 top forty hold 25%; remaining weight is uniformly divided among the other identities. Define `f_max` as the maximum number of identities corruptible within the declared weight budget. Define `q_min` as the minimum identity count able to reach strictly more than two-thirds stake. Define `k_min` as the minimum number of honest signers among **any** valid stake quorum and allowed fault coalition. All calculations use exact rational arithmetic. `k_min` is not `q_min−f_max`: these extrema may occur in incompatible sets, so compute the joint extremum. The script in the shared appendix enumerates the possible high-/low-weight counts and uses a prefix maximum to find the largest admissible faulty weight fitting outside each proposed honest set. The method is exhaustive for this two-tier fixture; it is not exhaustive over real-world distributions.

| Fixture | Fault weight budget | Maximum faulty identities | Minimum stake-quorum identities | Minimum honest quorum identities | Minimum live identities |
|---|---|---:|---:|---:|---:|
| A100 | ≤20% | 30 | 51 | 21 | 70 |
| A100 | <1/3 | 49 | 51 | 9 | 51 |
| C200 | ≤20% | 48 | 121 | 73 | 152 |
| C200 | <1/3 | 79 | 121 | 42 | 121 |
| B400 | ≤20% | 96 | 241 | 145 | 304 |
| B400 | <1/3 | 159 | 241 | 82 | 241 |

**Result:** an identity-based protocol assuming `n≥3f+1` cannot inherit its full theorem under the stated stake fault model solely by counting identities. At the 20% sensitivity point all three fixtures satisfy that particular necessary count inequality, but at the full <1/3 stake bound all three fail it. Restricting the security claim to 20% weight to preserve an identity theorem would be a substantive reduction of the governing fault model, not a successful adaptation. The 20% trial remains important as a stress scenario. The complete model includes independent operator identities and correlated failure cases; one operator splitting a stake into multiple pseudonyms cannot be presumed to add fault independence.

For a simple identity-threshold secret with one share per identity and reconstruction threshold t, secrecy against up to f corrupt shares and reconstruction without those shares require `f < t ≤ n−f`. A100 at the full stake bound has t in {50,51}; C200 allows 80 through 121; B400 allows 160 through 241. The two-value A100 window, compared with 34 through 67 for an equal-weight 100-node committee, leaves virtually no operational slack for slow or straggling honest nodes even when consensus stake is healthy. These are necessary static threshold conditions only. They do not show that shares can be delivered before the protocol-specific reveal, that DKG is robust, or that the coin theorem works under the changed fault structure. For the previously published extreme (70,10,10,10), the corrupt coalition can hold three of four shares while consuming 30% weight: no t satisfies both. The result establishes why concentration limits or weighted cryptographic constructions must be part of the design, not why a particular real-world distribution is unsafe.

### 2.4 Sparse reachability and custody are not repaired by changing Q

A sampled DAG can be secure because its own sampling, validation and commit theorem establishes sufficient paths with high probability. It is not secure simply because every author belongs to a stake quorum somewhere. In a toy independent stake-proportional sample with replacement from a fixed target of weight share α, the miss probability after ℓ draws is `(1−α)^ℓ`. This is only a diagnostic conditional probability; it fails to account for adaptive target choice, adversarial withholding, randomness bias, unequal sampling without replacement, repeated owners and correlated samples. At α=2/3, six independent draws have miss probability 1/729. Over many opportunities that per-event bound may be inadequate, and an attacker may not expose the fixed target to honest samplers at all. Do not confuse it with the proof in *DAGs for the Masses* or Bluestreak. Both need their actual graph and fault assumptions. A sparse rich-leader proof is not automatically compatible with Momentum-Mahi's dense next-round persistence lemma.

For custody, if each honest signer stores one distinct fragment and no other fragments are promised, a stake-only certificate guarantees at most the table's `k_min` as a universally supportable MDS reconstruction parameter within the stated fixture. It also requires authenticated codeword consistency, retention and availability. The equal-weight configuration may support K=34 at N=100 under Q=67, f=33, while the analogous stake-only A100 fixture under the full fault weight model may guarantee only nine distinct honest fragments (raising raw MDS expansion from approximately 2.94× to 11.11×). This does not make erasure coding useless; it tells us to evaluate a separate storage authority, richer shard assignments or a combined weight/cardinality condition. A combined condition can also destroy liveness if it cannot be met by all honest available participants. Test both conditions for every allowed coalition, not only a favorable signing set.

### 2.5 Candidate consequence and application compatibility

| Candidate | Keep / discriminator | Required next evidence |
|---|---|---|
| P1 Narwhal–Tusk | Weighted source primitive is useful; classical asynchronous control | Exact certificate identity, Tusk coin and DKG assumptions; epoch and worker custody proof |
| P2p Mysticeti | Priority weighted partial-sync control | Commit/support/skip and leader schedule audit, corrected liveness rule, source-equivalent weighted vectors |
| P2a Mahi-Mahi | Keep independently | Weighted wave progression, sampling and unpredictable coin; full prefix proof |
| P3 Bluestreak | Keep pending source-model proof | Weighted referenceability and leader reachability; no transplant of dense proof |
| P4 Autobahn | Keep independent lane control | Weighted availability, cut QC and view-change contracts; lane inclusion fairness |
| P5/P6 hybrids | Comparative only | Joint weighted proof of all rules, reconfiguration and shared prefix; escalation rule unchanged |

A stake-adapted engine must produce one canonical executed L1 prefix; Zeno assignments, receipts and escrow proofs and ZVM derivation are consumers of that prefix, not voting mechanisms. Both require trusted authority-transition rules for validating historical and current commitments. Changing a committee may not destroy a finalized domain input, root, pending withdrawal, or the ability to recover the source Send used by an assignment. Admission to an executor role must not silently become eligibility to sign base-layer finality. Shared operator identities must be represented in fault fixtures even where multiple logical roles are economically distinct.

**Discrimination gates W01–W06 (new subtests of J05/J09/ZC):** (W01) freeze actual source theorem and implementation threshold predicates; (W02) reproduce adversarial concentration and all admissible small-set counterexamples; (W03) prove separate randomness/reveal/availability authority; (W04) audit sparse and lane reachability at weighted extremes; (W05) check old-to-new authority, late messages, reorg and durable obligation transfer; (W06) run real weighted A and physical C fixtures with concentrated and dispersed failures, including independently owned and correlated infrastructure. Only the static count screen is executed here. All protocol proof, source conformance and physical gates remain open.

---

## Chapter 3 — The Necessity of Asynchrony

*Choose a timing guarantee for the service, not a fashionable consensus label.*

### 3.1 Three contracts, not three speed classes

Partially synchronous BFT must maintain safety during unpredictable delays and obtains its termination guarantee after the network satisfies its eventual timing premises. Randomized asynchronous BFT provides probabilistic termination under its specified eventually-delivered communication and fair scheduling premises without waiting for a known global stabilization bound. A hybrid tries to obtain desirable fast-path behavior and asynchronous progress, but only if its two decision rules, skipped slots, epoch transitions and delivered prefix compose. An indefinitely partitioned quorum or permanently withheld mandatory data lies outside the respective progress premise. No protocol promises a fixed real-time finality bound under arbitrary delay.

For current research context, the primary bibliographic records of [Mahi-Mahi](https://arxiv.org/abs/2410.08670) and [Steelhead](https://arxiv.org/abs/2609.30163v2) were rechecked. Volume I Paper 04 provides the full-text mechanism-reading record for their relevant revisions, and for Lifefin ([arXiv:2511.15936v4](https://arxiv.org/abs/2511.15936v4)), Dugong ([arXiv:2611.27473v1](https://arxiv.org/abs/2611.27473v1)) and Lemonshark ([arXiv:2604.03974v1](https://arxiv.org/abs/2604.03974v1)). Steelhead is a particularly close research comparator to fixed hybrid schemes: its reported composition concerns interleaving on a shared DAG and jointly determined rule assignment, not a license to alternate any two implementations. Its source-model proofs and actual weighted/resource-bounded adaptation remain to be audited. Dugong may help structure proof obligations; a verification framework is not a certificate that an unrelated implementation is safe. Lifefin addresses growth of uncommitted DAG work during disruptions; throttle-only payload models miss that surface. WATCH candidates such as MANTA and Barnacle retain the evidence labels in Volume I; this chapter makes no new superiority claims from abstract-only records.

### 3.2 Pre-register the fault schedule before measuring the benefit

Use the same valid L1 submission stream, exact domain workloads and executed/proven state observation point for all candidates. Distinguish client ingress, honest author dissemination, accepted ordering, deterministic application execution, proof availability, persistent publication, and actual delivery to a consumer. For each fault fixture preserve deterministic seeds and record which queues and which certificates are delayed. Source-protocol admissibility is a first-class field. A finite delay schedule under full asynchrony is allowed but not a complete representation of an adaptive adversary. Do not count a permanent partition as an asynchronous liveness theorem failure.

| Scenario | Schedule (proposed) | Discriminator |
|---|---|---|
| FS0 Healthy | 50–125 ms one-way delays, low and high offered load | Actual P50/P95/P99 time from admission to persistent execution and verified domain input |
| FS1 Delayed quorum traffic | Deliberately delay selected honest references and votes for 1, 10, 60 s; eventual delivery | Timeout amplification, fast-path failure, ordered-prefix lag; distinguish slow from undecided |
| FS2 Selective leader withholding | Withhold proposals or data from adversarial leaders while a connected honest quorum remains | Whether fallback and skip rules retain inclusion and prefix safety |
| FS3 Alternating congestion | Alternate healthy and congested intervals; keep admissible fault set | Fixed versus adaptive commit-rule costs, mode oscillation, delayed-prefix head-of-line blocking |
| FS4 Partition/rejoin | No connected quorum for a bounded interval, then reconnect | Safety during partition, recovery/repair backlog and verified consumer resumption |
| FS5 Admissible asynchronous stress | No finite uniform delay bound, all required honest messages eventually delivered, adversarial schedule per theorem | Termination mechanism and uncommitted memory growth; report censored finite-run samples honestly |
| FS6 Epoch transition | 10% churn around a stalled prefix; delay old-authority messages | Coin/key/committee handoff and survival of native/application promises |

Run equal-weight source controls first. Then run weighted A/C under the same declared timing class. Compare pure P2p and P2a before P6 adaptive and P5 fixed schedules; compare P1 and P3/P4 within their own stated fault models. For safety tests, record conflicts rather than aggregate average throughput. For liveness tests, report committed **prefix** and oldest admitted eligible input, not only the most recent decided anchor. A newer committed slot is not evidence that every earlier slot can be skipped. In P5 reproduce the empty-candidate skip obligation and any proposed repairs in the full scheduler; a locally valid causal-cut example is not a full reachable counterexample. Test source-corrected rules rather than silently repair candidates in the benchmark harness.

### 3.3 Analytical screen: stall and recovery capacity

Use the synthetic Chapter 1 workload at p=2,000 completed payment-equivalent offered pairs/s and z=v=500 input events/s, with no duplicate attribution: 2,148,000 raw payload B/s. Suppose production continues while delivered commitment stalls. In a detached compact-dense illustrative graph, each of 400 authors produces four 242 B control objects per second and a full replica stores one of each; control backlog is another 387,200 raw B/s, even at zero user input. Assume no deduplication beyond one copy of each logical object and no reclamation of those uncommitted items. This is a conditional storage scenario, not an assertion that any actual protocol must generate vertices throughout a stall or store all uncommitted objects in RAM. Do not double count control objects whose representation embeds payloads.

| Commitment stall | Payload-only retained MB | Detached control MB | Combined retained MB |
|---:|---:|---:|---:|
| 60 s | 128.880 | 23.232 | 152.112 |
| 600 s | 1,288.800 | 232.320 | 1,521.120 |
| 1,800 s | 3,866.400 | 696.960 | 4,563.360 |

At a hypothetical service rate of 3,000,000 raw bytes/s for the same backlog, while the same incoming load continues, a 600 s payload-only stall takes ~1,513 s to drain; the combined case takes ~3,273 s. These are fluid arithmetic results, not physical CPU, I/O or consensus capacity. Control vertices may impose greater per-byte cryptographic and DAG-verification costs than payloads, so the combined drain estimate may understate recovery time on CPU-bound hardware; this requires measurement. The combined backlog already reaches 4.56 GB after 30 minutes, excluding resident application state and object overhead. A finite node cannot guarantee unrestricted admission/round growth through arbitrarily prolonged asynchrony. Replacing a commitment stall with a mode that continues to commit valid inputs can reduce the backlog only if data delivery and execution continue; a new coin cannot fix a saturated link or non-reconstructable batch.

Let a be admitted bytes/s, s normal delivered service bytes/s, and B current backlog. Drain time after rejoin is `B/(s−a)` if s>a, otherwise there is no finite steady-load drain. The scheduler must reserve capacity for repair and old obligations without allowing indefinite starvation of new honest submissions. For admitted work, define whether backpressure is visible before acceptance, whether receipts imply retained data, and whether cancellation is allowed. An already finalized Zeno input or an L1 event needed for ZVM derivation cannot be discarded merely to recover latency. Lifefin-like bounded-resource recovery is a research branch to compare with explicit admission reservations and bounded prefix handling; do not equate mechanisms or import proofs across graph formats. Classical BLS coin-share traffic and DKG add independent costs, and the BLS horizon is classical-only. No additional coin assumption solves Horizon Q automatically.

### 3.4 Decision rule: when the additional timing machinery earns its keep

A proposed asynchronous or adaptive branch advances if its source assumptions match the target and it either provides a required termination guarantee that the simpler model cannot provide, or measurably improves the specified disruption/recovery service under matched resources without sacrificing hard safety or verification. This is a comparison within and across clearly labeled model classes, not proof that a partial-sync protocol violates its own guarantee under asynchrony. If ordinary partially synchronous ordering satisfies the declared product and constitutional requirements, an adaptive hybrid has to justify its extra state, proof, threshold randomness and reconfiguration complexity. If stronger asynchronous progress is mandatory by a separately approved requirement, partial synchrony cannot be credited as equivalent merely because its median is better. RFC-01 escalation still governs any new custom hybrid.

Application-specific outcomes matter: report the time for a Zeno executor to obtain its next valid Settlement assignment and original Send evidence, and for a ZVM derivation client to obtain its next canonical block and replayable inbox, including restart. A fast internal anchor with a frozen external Momentum prefix is not a success. Compare output service by observed admitted input backlog, reorg/confirmation exposure and recovery of old domain data; external runtime correctness remains separate. The timing model must preserve ZC-04/05/06/08 at all mode boundaries.

**Discrimination gates T01–T06:** source-correct stable-mode controls; admissible adversarial delay/withholding traces; bounded prefix and recovery measurements including empty load; actual coin/DKG/epoch cost; common network-resource traces with Zeno/ZVM input delivery; independent replay and review. The stall/drain arithmetic is executed; none of the protocol fault simulations or physical trials is claimed complete.

---

## Chapter 4 — The Necessity of FastPath

*Do independent accounts require independent finality?*

### 4.1 The proposition to falsify

Zenon's block-lattice gives each account an authorized chain and exposes many independent state transitions, while embedded contracts and domain settlement share state and depend on a canonical order. There is no logical implication from local transaction ownership to a need for a second consensus finality mechanism. A sufficiently fast common ordering engine, deterministic dependency-aware execution and transferable executed-state evidence might meet the native user targets. Conversely, a carefully designed restricted early-effect path could improve common-case native payment latency without accelerating every shared contract. Test these against the same receipt semantics.

Compare four configurations behind the same activated native rules and identical public consumer contract:

| ID | Mechanism | Required outcome |
|---|---|---|
| F0 | Ordered serial execution reference | Correct state/reject/receipt oracle |
| F1 | Ordered deterministic parallel execution | Same F0 state/effects and external order; dependency DAG and canonical commit |
| F2 | Faster general ordering (e.g. source-qualified FinWhale-style fast order) + F1 | Same persistent effects; source fast-path participation and fallback measured |
| F3 | Restricted native FastPath with explicit locks and persistence | Same user rights and no lost executed promise through ordinary commitment, restart or epoch change |

A fourth payment representation (automatic credit or owned objects) remains a separate semantics/migration research branch from Volume I Paper 03. Do not count it as improved latency at unchanged semantics. Do not infer Zeno execution correctness or ZVM EVM receipt finality from a native FastPath certificate. Shared Settlement operations cannot take an account-local shortcut merely because the submission is an account block. A ZVM envelope might be encoded as a native Send, but its inclusion says nothing about the EVM computation outcome. A valid ordered rejected domain operation is not the same as a successful operation.

### 4.2 A matched critical-path comparison

Re-use Volume I Paper 03 §10.3 assumptions, adding the previously excluded remote Receive submission and final proof-delivery legs. Time begins with an authorized Send ready at ingress and ends with a remote recipient holding persistent executed proof. Fixed local processing, two batching allowances and proof handling total 180 ms in the split model. Let d be one-way stable delay; count one d for push notification after Send, one d for remote Receive ingress and one d for final proof push, in addition to two ordered decisions. If each general ordering decision takes 3d (F1), the modeled total is `180+9d`. If general order takes 2d (F2), the modeled total is `180+7d`. Both assume the decision and deterministic execution suffice for persistent effects, otherwise add evidence delay. For remote light wallets that do not independently re-execute, obtaining quorum-signed executed-state evidence may require a post-execution signing and aggregation leg for F1 and F2 as well. Charge the applicable evidence delay to all configurations under the same consumer contract; the table remains a conditional illustration, not a measured comparison. If F3 takes 2d per early-effect decision and then needs a separate serial d to make each effect durable, it is `180+9d` under this serial model. A genuine same-cut pipelined design can change this dependency graph but must prove the earlier Send and dependent Receive are both applied. None of these sums is a protocol latency prediction or an absolute lower bound. Proof construction and delivery can overlap, and queueing or missed fast paths can dominate.

| d | F1: 3d order + proof | F2: 2d order + proof | F3: 2d early effect + separate d persistence | F2 improvement over F1 |
|---:|---:|---:|---:|---:|
| 50 ms | 630 ms | 530 ms | 630 ms | 100 ms |
| 100 ms | 1,080 ms | 880 ms | 1,080 ms | 200 ms |
| 125 ms | 1,305 ms | 1,055 ms | 1,305 ms | 250 ms |

The table demonstrates a discrimination principle: one cannot claim that the native FastPath is necessary because a two-delay certificate is faster than a three-delay order if an extra persistence phase erases the difference. Nor can one claim the native path is unnecessary merely because an idealized F2 meets a user latency target. FinWhale's fast decision depends on its stronger participation threshold and source consistency rules (see Volume I Paper 03 §7); fallback must be included in every reported percentile. The native targets in RFC-00 distinguish Send and Receive, and the endpoints above are a whole online payment path, not separate proof of either RFC target. Measure both separately, plus end-to-end remote spendability and offline claim behavior. Report how fast the recipient can submit and finalize a subsequent spend, not just how fast a server returned a pending hash.

### 4.3 Test persistent effect, not just conflict certification

Use the previously pinned Momentum-Mahi v4 proposal and the MM obligation register in Volume I Paper 06 §6. The conditional projection trace in Paper 03 §8.1 shows that causally including a certified Send does not force the application deduplicator to select it: an earlier-sorting conflicting block in the same uncommitted cut could win the slot without consulting certification. This is a conditional local counterexample, not yet a demonstration that the full scheduler can reach that cut. The proof obligation is stronger than non-equivocation of FastPath votes: every previously promised valid effect must survive the canonical projection, and every later dependent block must use the correct value. A repair that merely makes FastPath win a tie may require additional rules for conflicting acknowledgments, ancestor validity, missing payload, locks that never release and transition to shared-state execution. Test all of them rather than reward a patched demonstration trace.

The simplest control is F1 with no early balance effects. Use a serial execution oracle for account predecessor ordering, cross-account Send/Receive edges, contracts, plasma, fees, rewards, escrow and failed calls. Compare the full outputs (state root, accepted/rejected sets, reason codes, receipts, balances, ordered assignments, original source hashes/context, withdrawal state). Parallel scheduling may vary internally, but its externally observable committed state and versioned input history must follow the canonical reference semantics. A fast path adds another state boundary, so test it under the same workload and all restart/epoch fixtures. If it cannot be proved and made to fit physical gates, disable it rather than call a provisional state final. Native users may still benefit from rapid general order and parallel evaluation.

### 4.4 A hard ZVM cadence discriminator; a separate Zeno context issue

At constant 250 ms public Momentum cadence, 40 Momentums occur over ten seconds in the illustrative aligned interval `[0,10)`. There are ten distinct integer Unix-second timestamps. Under the standard Engine API strict-parent check, a timestamp-preserving one-to-one EVM projection cannot construct all 40 sequential blocks. At most one per timestamp second can be represented if retaining wall-clock second values. A forced `max(previous+1, real_seconds)` rule creates timestamp 39 at the last Momentum whose real timestamp is 9: a 30-second clock lead after only that ten-second sample. This is executed arithmetic, not a ZVM or execution-client integration test. The primary [Paris Engine API specification](https://github.com/ethereum/execution-apis/blob/32fae20be73cdecc8881559682f533ec371e17d3/src/engine/paris.md) confirms the strictly greater payload-attributes check; Chapter 1 reference 15 records the inspected specification and limitations. The assembly re-verified the rule at commit `32fae20be73cdecc8881559682f533ec371e17d3` on 2026-12-03; the exact original live snapshot was not recovered. The Ethereum specification is a constraint for conventional compatible clients, not evidence of a particular private ZVM implementation.

The consequence is architectural rather than merely numerical. A fast consensus engine could emit a certified internal execution stream at 4 Hz, but public Momenta consumed by an unchanged ZVM cannot be assumed to emit EVM blocks at that cadence. Compare a preserved public cadence, an agreed second-bucket EVM derivation rule and a versioned authenticated stream with explicit mapping to public commitments. Define deterministic behavior for empty seconds, delayed arrivals, batching overflow, time regressions, finalized versus unsafe head, reorg, block gas limit/base fee update and contract timeouts. No consumer may derive from locally observed arrival times. A second-bucket mapping changes EVM block numbers and grouping and needs Sol's explicit migration agreement. A synthetic timestamp may affect fork activation and time-dependent contracts; it is not a transparent fix.

Zeno does not have this same 1:1 EVM requirement in its published runtime-neutral design, but its pinned follower and assigned-input decoder expose source Momentum height/time/hash and ordinal. Preserving only the unordered input set is insufficient; a cadence change can affect batch cuts, context and fee/reward or expiry assumptions. A valid proof over different inputs is not the correct proof of the old committed history. Require an explicit version boundary and replay oracle for both consumers, plus existing proofs/escrow/withdrawal semantics. Keep the existing execution clients outside L1 consensus; if a separate ZVM runtime in Zeno is later agreed by their maintainers, treat it as a new adapter with its own trust and custody model.

**Discrimination gates X01–X06:** prove and execute serial-vs-parallel differential traces; compare source-supported fast/general ordering under matched persistence; establish early-effect refinement and lock liveness; run standard Engine API conformance and reorg vectors; replay Zeno assignment/context, deposits/withdrawals and historical proofs; independently profile CPU, proof and native/application latency on ARM64. Only the simple latency and timestamp models are executed. The full FastPath decision and consumer migration remain open.

---

## Chapter 5 — The Optimal Data Plane

*Dissemination, verifiable custody, and historical replay for more than a payment network.*

### 5.1 Separate initial delivery from indefinite storage

The data plane has three distinguishable obligations: make valid inputs available before they can create an irrevocable commitment; enable every required full validator to obtain and execute its native input; retain or recover the history or equivalent authenticated evidence needed by independently verifying clients and external execution domains. A signature over a batch digest is not a proof of correct encoding or retention. Sampling is not a substitute for required native execution data. A successful initial dispersal does not authorize dropping shards while durable obligations remain.

The locked Volume I Paper 05 documents the primary readings of eAVID, Starfish, Low-Complexity AVID, FoldDAS and the collective DAS research, with a WATCH label for Shoup's adversarial Raptor-code warning. Their distinct promises cannot be combined by concatenating algorithms. For this new selection study use a simple MDS reference to provide a known subset-recoverability property, then compare eAVID-style post-dispersal pruning, two-dimensional repair and more compact proofs only after the actual construction, fault model and encoding commitments are frozen. eAVID v2: [arXiv:2608.15469v2](https://arxiv.org/abs/2608.15469v2). FoldDAS: [DOI 10.1007/s12083-026-02315-6](https://doi.org/10.1007/s12083-026-02315-6). Plotkin Attacks: [ePrint 2026/2338](https://eprint.iacr.org/2026/2338), WATCH; the full proof and comparative benchmark are not newly inspected. These references inherit the evidence limits in Volume I; no novel implementation performance is asserted.

Use the same native and mixed-domain load with these profiles:

| Plane | What it buys | What must be proved/measured |
|---|---|---|
| D0 full native delivery/colocated worker | Simpler possession and repair semantics | Peak origin fanout, actual complete delivery, explicit bounded fallback and retention |
| D1 independent Sentinel relay/worker | Shift bulk egress away from voting node | Independent routes, economic service stability and censorship bypass, all role costs |
| D2 authenticated coded custody | Reduce mandatory retained copies vs N-fold replication | Encoding soundness, worst-case distinct recoverable fragments, repair and safe pruning |
| D3 optional elastic or repair-optimized custody | Lower steady storage/repair cost where theorem permits | Exact safe discard, custody epochs, failed repair recovery and peak resource costs |

D0 and D1 are not intrinsically mutually exclusive; D2 may use D1 for bulk traffic; D3 is an extension requiring independent proof. Compare matched full-validator payload delivery even for coded custody. A smaller per-Sentinel shard does not imply each voting node needs only a shard to execute L1. Zeno external execution and ZVM derivation nodes still need their own admitted input stream, and proof-serving clients need canonicality evidence plus their requested content.

### 5.2 Weighted authority changes the erasure-code economics

Let the original mixed raw stream be 2.148 MB/s from Chapter 1, and assume ideal MDS coding into N equal fragments with threshold K (ignore padding, proofs and repair). Aggregate coded bytes generated per second = `2.148×N/K` MB/s. If a single encoder were responsible for one outgoing copy of each fragment, the corresponding framed egress would be `8×1.15×2.148×N/K` Mbps. It is a single-origin conditional screen, not a lower bound on every node or a network-total measure. Distributed coding/relay can redistribute cost but must establish correct encoding and data recovery. Under the modeled one-copy-per-fragment dispersal, distributing the encoder role does not eliminate the approximately 58–220 Mbps of aggregate framed coded-fragment delivery across the six rows. Charge this in addition to full-validator delivery where it requires distinct transfers; where a physical transfer serves both purposes, count it once. This is not a measurement of total network traffic. The equal-weight rows use q=floor(2N/3)+1 and f=floor((N−1)/3); the weighted rows use the joint `k_min` from Chapter 2 for <1/3 weight. Assume distinct one-fragment custody per signer with no independent additional holder promises. Use the largest K allowed by that simple worst-case guarantee; lower K increases redundancy.

| N | Authority model | K | N/K | Aggregate coded raw MB/s | Framed single encoder Mbps |
|---:|---|---:|---:|---:|---:|
| 100 | Equal count | 34 | 2.941 | 6.318 | 58.122 |
| 200 | Equal count | 68 | 2.941 | 6.318 | 58.122 |
| 400 | Equal count | 134 | 2.985 | 6.412 | 58.990 |
| 100 | Stake-only receipt | 9 | 11.111 | 23.867 | 219.573 |
| 200 | Stake-only receipt | 42 | 4.762 | 10.229 | 94.103 |
| 400 | Stake-only receipt | 82 | 4.878 | 10.478 | 96.398 |

The A100 weighted case produces an especially strong discrimination result: simply using the voting committee's stake certificate for one-shard-per-identity storage can worsen code expansion beyond 11×, even while meeting the stake predicate. Every row exceeds a 25 Mbps single encoder uplink at the stated mixed load. Neither result rejects erasure coding. It rejects relying on that custody abstraction and single-origin delivery at that target without a different deployment model. More independent storage holders, multi-index promises, availability voting separated from stake, or distributed dispersal may improve this profile if their independent fault assumptions and liveness are actually supportable. Their total role costs must be charged rather than transferring the bottleneck out of the table. An honest disperser may send to itself locally rather than over WAN; the modeled N outgoing copies deliberately include all fragment deliveries, and using N−1 copies changes none of these exclusions. This screen is not an estimate of eAVID or Walrus source traffic.

### 5.3 A concrete economic screen for shared infrastructure

Assume each of 400 full validators must receive one complete framed payload copy at the same mixed load; ignore redundant delivery, additional proof traffic, fragment distribution, repair, control and additional independent domain readers. Suppose for illustration all of that delivery is paid Sentinel egress. The delivered traffic is `2.148e6 ×400 ×1.15 × 30×86400 / 10^12 = 2,561.10336` decimal TB in a 30-day window. The equivalent continuous framed aggregate delivery is 7.90464 Gbps (19.7616 Mbps per validator), compared with 5.0784 Gbps for the native-only 400-validator stream under the same framing assumptions. These are aggregate delivered rates, not the uplink requirement of any single Sentinel. This is a modeled paid traffic pool, not a universally required paid egress or current observed demand. Co-location, local delivery and peer assistance can reduce the Sentinel share; repeated transfers and repair can increase it. Count measured actual copies at every payer. Do not price an ingress byte at an egress tariff unless the provider charges it.

| Hypothetical variable delivery price | Monthly variable cost alone |
|---:|---:|
| USD 0.50/TB | USD 1,280.55 |
| USD 2/TB | USD 5,122.21 |
| USD 10/TB | USD 25,611.03 |

These are sensitivities, not market quotes or estimates of Sentinel earnings. Under RFC-02's homogeneous cost model, the total pool E must exceed `cD` and additionally cover `N_s C_base` for the required number of independent operators. Otherwise no break-even at the intended fixed demand under that model; decreasing operator count is not a solution if variable cost exceeds the pool. Admission or demand reduction is a different regime and must be modeled. Include paid relayer, archive, Zeno executor/prover and ZVM derivation traffic separately. The same byte must not be counted as two different paid deliveries when the same physical transfer is reused. The economics paper's 25 Mbps per-node cap is not a claim that all infrastructure must fit inside one link. Higher-capacity service nodes are legitimate only where their concentration, failover, affordability and mandatory status are explicit. Preserve RFC-02's degraded-mode analysis: at 25 pay/s single-origin direct broadcast to 199/399 peers already requires ~31.58/63.32 Mbps framed. The fallback must be independently viable and may throttle new offered work without abandoning admitted obligations.

### 5.4 Zeno and ZVM make retention an application contract

The source-inspected Zeno follower can resolve an earlier Send Momentum referenced by an assignment in a later Momentum. A cold executor cannot reconstruct its domain using an authenticated current balance alone if the source block data, context or relevant canonical assignments have been deleted everywhere. The published ZVM proposal similarly requires historical inbox/envelope and derivation context. Both need replay or a versioned checkpoint/state-sync path that preserves their declared trust and independent verification rights. Distinguish native state snapshot, Settlement state root, external domain state root, EVM header/state root and historic input bytes. They are different objects. A commitment to an external state does not prove execution correctness unless the correct proof and verification contract exists for that domain. This research cannot declare that any existing Zeno Phase 1 trust assumption is removed by improved L1 finality.

Define a dependency record per batch: L1 canonical height/hash, epoch, version, payload/codec commitment, confirmed source index, required custody horizon and application references; use it to drive retention eligibility. The exact record is a research contract, not an ABI change. A release rule must prove that every active consumer obligation is either expired by its original rule, reproduced by an equivalent authenticated checkpoint, or transferred to a verified archive/repair set before deletion. The archive does not need to be every Pillar, but one unverified provider is not a sovereign replay guarantee. Test new client bootstrapping, old consumer reorg checkpoints, proof serving, churn, missing shards, delayed assignments, deploy chunk recovery and pending withdrawals. Any pruning that changes the replay or withdrawal trust model requires separately approved migration. Future Zeno fraud/validity-proof data lifetimes must be defined against the actual future Settlement rules; do not hard-code a roadmap assumption as a current implementation property.

A useful additional discrimination experiment separates payload delivery for native full validators from selective domain streams. It can reduce costs only if the canonical inclusion proof, completeness rule and retrieval paths let Zeno/ZVM clients establish what was omitted; a trusted filtering gateway would fail ZC-03/05/09. Compare full historical scan, authenticated indexed assignment/inbox serving and approved authenticated checkpoint bootstraps with matched completeness and reorg guarantees. An index may accelerate lookup without becoming the authority for canonical input order. Measure total data/CPU and costs for the indexer and consumer, including cold proof serving. This is an area of independent improvements regardless of consensus selection.

**Discrimination gates DII01–DII06:** independent full delivery and direct fallback; exact codeword binding and weighted fragment union; actual retrieval/repair and safe custody churn; economics with failure and attrition sensitivities; Zeno/ZVM authenticated replay and cold bootstrap; integrated physical storage/write/egress/censorship trials. Executed screens establish conditional expansion and economic boundaries only. No storage protocol or service topology is selected.

---

## Chapter 6 — Architectural Selection

*Eliminate unsupported configurations first; earn the right to choose a complete design.*

### 6.1 Evidence hierarchy and the current shortlist

The unit of decision is a configuration with pinned code, codec, fault model, authority/epoch transitions, data plane, public projection, native execution and consumer interfaces. A protocol family alone is not that unit. A failed arithmetic screen excludes the modeled configuration under its parameters; a proof-level incompatibility may exclude a broader class if its hypotheses cover that class. An implementation bug can justify repairing or rejecting a particular artifact without rejecting its underlying theorem. An untested candidate stays unknown. Use these status values: `MODEL-EXCLUDED`, `PROOF-OBLIGATION`, `SOURCE-SUPPORTED` (specific inspected mechanism only), `RETAIN`, `QUALIFIED` (all required gates independently reproduced), and `NOT RUN`. There is currently no QUALIFIED candidate.

| Configuration | Discrimination result now | Disposition |
|---|---|---|
| P0 existing optimized node | Source-compatible reference essential; no matched hardware result here | RETAIN as oracle |
| P1 Narwhal–Tusk | Existing stake and certificate primitives; actual full certificate/worker/coin traffic open | RETAIN required source control |
| P2p explicit research artifact, direct delivery, 4 Hz, N≥200 | Reconstructed framed stream >15 Mbps even before payload; hash-only sensitivity also excludes N400 case | MODEL-EXCLUDED for that configuration |
| P2p authenticated compact dense + ordinary ordering | Weighted committee code is a useful starting point; compact codec still hypothetical; weighted commit proof and liveness repair open | RETAIN priority pure-mode experiment |
| P2a original Mahi-Mahi | Asynchronous comparison; coin, weighted wave proof, resource bounds unresolved | RETAIN pure-mode control |
| P3 Bluestreak | Sparse ordinary metadata promising; source wire manifest, proof and weighted adaptation missing | RETAIN required source control |
| P4 Autobahn | Distinct lane/cut method; source structure inspected; actual traffic and binding proof audit open | RETAIN required source control |
| P5 Momentum-Mahi v4 | Specific projection, skip, weighted custody and coin obligations documented; full scheduler traces unresolved | RETAIN existing comparator; no production claim |
| P6 Steelhead | Relevant adaptive hybrid mechanism; proof/weight adaptation and costs not reproduced | RETAIN comparative only |
| Count-only theorem under all inherited <1/3 weight fixture faults | At A100/C200/B400 f_max exceeds n≥3f+1 assumption | MODEL-EXCLUDED as an unchanged fault-model substitution |
| Stake-only one-fragment quorum with K above the joint bound | Explicit admissible counterexamples in fixture; insufficient distinct honest signers | MODEL-EXCLUDED custody guarantee under those assumptions |
| Direct 4 Hz one-Momentum-per-EVM-block, integer wall-clock timestamp preserved | Repeated seconds violate standard strict-parent timestamp constraint | MODEL-EXCLUDED unchanged mapping |
| Two outgoing full copies, 2,000 native payments/s | 25.392 Mbps framed before control and domains | MODEL-EXCLUDED under 25 Mbps cap |
| One outgoing mixed-load copy at 2,000 native payments/s and z=v=500, R=2 Mbps, P=0, N=400 | 19.7616 Mbps payload leaves 3.2384 Mbps control service; all three modeled 4 Hz compact direct-delivery variants in Chapter 1 §5.3 exceed it | MODEL-EXCLUDED for those codecs, reserve and direct-delivery assumptions; other reserves, cadences and topologies remain open |

The strongest immediately actionable research path is corrected compact dense ordinary ordering, source-compliant sparse and independent lane/cut ordering; use certified asynchronous and pure randomized dense engines as controls. This is prioritization by unresolved discriminators and available artifact access, **not** a ranked performance result. No family has met the required weighted A and physical C gates; therefore no family is eliminated under RFC-01 §9.1 and no custom hybrid escalation is authorized. P1, P3 and P4 remain mandatory baseline comparisons even if a different prototype is convenient. Do not require Zeno/ZVM to converge into a single runtime or postpone them until a consensus rewrite is complete. An upgraded L1 must be evaluated with their interfaces from the beginning.

### 6.2 Architecture options that survive the common seam

Evaluate the ordering layer separately from the public execution interface, then join only qualified configurations. The common initial application seam is ordered valid native execution, versioned Momentum history, Settlement assignments, source-context and independently reproducible EVM derivation. This need not force an identical future header cadence, but any changed visible semantics need an agreed version and conformance. Use a shared compatibility oracle to compare options rather than implement five different application adapters whose bugs dominate the consensus results. Maintain independent custody and archival options against the same ordered stream. Avoid new trusted sequencers, forced VM execution on every voting Pillar or hidden provider dependencies.

```mermaid
flowchart TD
  R[Locked RFC and Volume I requirements] --> O[Common replay and application oracle]
  O --> P[Pure-mode order controls P1-P4]
  O --> D[Shared data-plane controls D0-D3]
  P --> J[Matched weighting timing and physical experiments]
  D --> J
  J --> E{All required hard gates passed?}
  E -->|No| F[Repair or document excluded configuration]
  E -->|Yes| K[Matched Pareto comparison]
  F --> G{RFC-01 escalation conditions met?}
  G -->|No| P
  G -->|Yes| H[Review separately proved custom hybrid]
  H --> J
  K --> V[Maintainer-reviewed integration candidate]
```

The diagram intentionally omits deployment authorization. P5 and P6 can be studied concurrently as existing research comparators; they cannot bypass the escalation and independent safety requirements. If a simpler protocol qualifies, a custom hybrid does not automatically become justified by the presence of faster individual commit rules. If no pure mode qualifies, a new composition must still pass all same gates and may fail too. Retain every negative result with its exact assumptions and remediation attempts.

### 6.3 First experiments worth doing, in order

The following work packages refine Paper 06 S0–S5 and J01–J14. They are not alternative acceptance gates; the full inherited RFC and D/F/C/A/J/ZC charters apply. Mark results individually; no package receives a pass from a theoretical or simulated result alone where physical or application-conformance evidence is required.

| WP | Deliverable | Next decision |
|---|---|---|
| WP0 Evidence freeze | Immutable commits and tree IDs, source theorem versions and exact serialization, dependency/build manifests, canonical L1/Zeno replay fixture, maintainer-supplied ZVM derivation vectors | Reject unverifiable comparability claims; freeze workload and trust models |
| WP1 Baseline | Current Go reference and any Rust candidate on same historic and live native inputs; pin Zeno devnet; compare accepted effects, state/receipt/assignment hashes and resource counters | Determine whether execution/storage is bottleneck before altering consensus |
| WP2 Wire discriminators | Actual serialization golden vectors; explicit/compact dense reconstruction tests; source-compliant sparse leader and request traces; lane/cut per-role counters; certified control costs | Exclude over-budget concrete formats/roles; retain viable tuning range |
| WP3 Weighted authority | Exhaustive small-schedule checker and source proof review, actual weighted fixtures, DKG and epoch/custody test vectors | Eliminate unsupported fault-model substitutions; refine candidates |
| WP4 Timing and finality | Equal-weight then weighted source-mode adversarial schedule; proof/receipt latency, prefix/queue recovery; F0/F1/F2/F3 matched tests | Decide whether async or native fast path buys required service |
| WP5 Data and domain conformance | Actual delivery/custody/pruning comparison, Zeno executor and ZVM Engine API golden/reorg/cadence/withdrawal traces, cold replay and proof serving | Exclude designs that break application rights or rely on unsustainable services |
| WP6 Integrated physical qualification | At least three instrumented voting Pi 5 peers in required Regime C mixed testbed; 24h compaction-drain run; A weighted and B sensitivity; all role traffic/cost and proof obligations | Advance only independently reproduced passing profiles; log scoped failures and unknowns |
| WP7 Decision and review | Exact configuration manifest, hard gate outcome matrix, matched Pareto table, migration/spork plan, maintainer review | Propose architecture only if justified; otherwise record remaining tests |

Pre-register knobs (committee size, cadence, batch size, worker count, relay topology, control and payload limits, crypto version, proof serving demand), fault seeds, metrics and acceptable tuning bounds. Use identical offered traffic and separately report admitted, ordered and completed valid native payments; report domain input events and actual execution operations separately. P50/P95/P99 and tails are per defined endpoint. Failed or not-completed operations must not vanish from the denominator. Capture bytes by message type, direction and role; use measured wire bytes rather than reapplying the 1.15 sensitivity. Report peak/mean RSS, DB writes, compaction debt, CPU, temperature, power and local storage; include archival and executor costs when they are mandatory to the promised service. Report 24-hour steady results separately from burst and catch-up. Require source and replay equivalence first, then performance. A source mock is allowed as a model fixture only if labeled, never as a benchmark of deployed software.

### 6.4 Canonical compatibility and acceptance record

No design advances with an unexplained divergence in a ZC gate. All ten ZC-01–10 gates in Chapter 1 remain NOT RUN as implementation tests. The weighted/queue/time/custody screens establish specific obligations for those tests, not their closure. In particular:

| Interface | Frozen behavior / change procedure | Required proof or trace |
|---|---|---|
| Native authorization and executed effects | Existing activated rules and historical prefix; any future semantic change explicit | Independent state/effect/receipt replay and rejection vectors |
| Zeno Settlement | Actual deployed or pinned devnet ABI, assignments and ordinal/context, escrow and withdrawal/proof version | Replay through pinned consumer; old and new commitment/withdrawal fixtures, restart and reorg |
| ZVM derivation | Current published mapping as reference hypothesis; actual private spec/vectors needed | Two execution clients with same accepted input and agreed timestamps, grouping, fork settings, roots and receipts; explicit migration if mapping changes |
| Finality and membership | Canonical executed evidence, authority handoff and retained pending obligations | Proof verification, stale/forged evidence, mixed versions and recovery |
| Data and roles | Authenticated source data, replay/repair, bounded admission, no mandatory arbitrary L1 VM execution | Source recovery, proof availability, loss/censorship, real capacity and economic independence |

For qualification, report every governing gate as PASS, FAIL, NOT RUN, or NOT APPLICABLE (with explicit rationale), with separate tags for theorem proof, source confirmation, model exclusion, simulation and physical evidence. Never average a failed safety or consumer-compatibility gate into a good performance score. Among passing candidates use a Pareto comparison on same guarantees: native remote spendability, domain input visibility, sustained mixed goodput, p99 recovery and inclusion, resource headroom, ongoing role cost and operational independence. If timing guarantees differ, keep those choices explicit; a model with eventual synchrony cannot be scored as asynchronous just because its experiment was fast. No invented 1–10 rating or weighting of priorities is supplied.

### 6.5 Research verdict and next submission

The investigation has narrowed several concrete configurations beyond Volume I. Dense explicit direct delivery cannot meet the stated large-committee/high-cadence budget; compact dense and sparse remain very close under favorable nominal assumptions (the illustrative crossover is approximately 0.475 additional 32-byte dense weak links per vertex, before sparse escapes, recovery or other asymmetry). Existing weighted source machinery gives useful controls, while full stake fault tolerance rules out blindly applying count-based theorems. The one-shard-per-voter stake-only availability abstraction can impose much greater coding redundancy than an identity-based budget suggests. The fixed-timestamp 4 Hz public mapping is incompatible with conventional Engine API validation. At high mixed load, delivery, recovery, proof and execution costs cannot be treated as separate independent entitlements. These are actionable constraints for implementation research.

The next step is WP0/WP1 with exact project-maintainer fixtures and WP2 serializers, not another unconstrained survey or a new deployment design. The master document should be revised as evidence arrives, with candidate status changes supported by reproducible negative or positive results. More extensive primary full-text and artifact acquisition, actual protocol simulation, formal verification, source-compatible replay, ZVM conformance and physical experiments are outstanding. No architecture family has been declared rejected or selected. No assertion of Zeno or ZVM production readiness or integration approval is made. This chapter and the integrated Volume II v1.0 are independently accepted at research level. This acceptance is not a new constitutional RFC, protocol selection or physical qualification.

---

## Shared appendix — Reproduce Chapters 2–6 analytical screens

Extract the following Python 3 standard-library script to `discrimination_chapters_2_6.py`. Run it independently of Chapter 1's embedded harness. Both scripts have been executed in the authoring environment; Chapter 1's 1,620-row CSV was regenerated and matches the earlier SHA-256. This appendix enumerates static stake-class extrema and computes conditional queue/capacity, latency, timestamp, MDS and cost sensitivities. It is not a BFT simulator, engine implementation, code serialization test, physical measurement, or cryptographic theorem verifier. For exact weight fractions, the two-tier fixture uses Python `Fraction`. The 3,000,000 B/s recovery service and assumed domain input sizes are deliberately hypothetical. Raw capacity and bandwidth quantities use decimal units.

**Script SHA-256:** `56acd46608162efb5676074d9ba9cea2b379d08fcbfba2a97ff015aa0d8fd680`

```python
from fractions import Fraction as F

# Exact two-tier fixtures. Fractions of total weight, not claimed live stake.
def fixture(n, top):
    h=n//10; l=n-h
    return h,l,top/h,(1-top)/l

def weighted(n,top,budget,strict):
    H,L,a,b=fixture(n,top)
    def allowed(w): return w<budget if strict else w<=budget
    faults=[(i,j) for i in range(H+1) for j in range(L+1) if allowed(i*a+j*b)]
    Q=[(i,j) for i in range(H+1) for j in range(L+1) if i*a+j*b>F(2,3)]
    fmax=max(i+j for i,j in faults)
    qmin=min(i+j for i,j in Q)
    # For each honest signer count, adversary can use remaining identities;
    # largest feasible weight among fault sets fitting in the complement.
    # Dynamic table for maximum feasible adversarial weight within remaining tiers.
    maxa=[[F(-1) for _ in range(L+1)] for _ in range(H+1)]
    for i in range(H+1):
        for j in range(L+1):
            w=i*a+j*b
            maxa[i][j]=max(w if allowed(w) else F(-1),maxa[i-1][j] if i else F(-1),maxa[i][j-1] if j else F(-1))
    hmin=min(i+j for i in range(H+1) for j in range(L+1) if i*a+j*b+maxa[H-i][L-j]>F(2,3))
    return fmax,qmin,hmin

rows=[]
for n,top in [(100,F(2,5)),(200,F(1,4)),(400,F(1,4))]:
    for budget,strict in [(F(1,5),False),(F(1,3),True)]:
        f,q,k=weighted(n,top,budget,strict)
        rows.append((n,str(budget),f,q,k,n-f,3*f+1<=n))
        print('weight',*rows[-1])
assert rows==[(100,'1/5',30,51,21,70,True),(100,'1/3',49,51,9,51,False),(200,'1/5',48,121,73,152,True),(200,'1/3',79,121,42,121,False),(400,'1/5',96,241,145,304,True),(400,'1/3',159,241,82,241,False)]
# Toy payload / detached control backlog. Full-node storage only, not actual protocol simulation.
payload=2000*690+500*1024+500*512
control=400*4*242
assert (payload,control)==(2148000,387200)
for T in (60,600,1800):
    print('stall',T,payload*T,control*T,(payload+control)*T)
    assert (payload+control)*T==2535200*T
for live in (payload,payload+control):
    cap=3000000
    backlog=600*live
    print('drain',live,float(F(backlog,cap-live)))
# Matched serial critical path, ms; remote push notification, final proof and separate Receive ingress included.
for d in (50,100,125):
    slow=180+9*d # two 3d order decisions, notification + receive submission + final proof
    two=180+7*d # two 2d order decisions, same extra legs
    early_persistent=180+9*d
    print('latency',d,slow,two,early_persistent,slow-two)
    assert early_persistent==slow
# Bounded wall-clock-compatible EVM derivation at 4Hz, toy mapping.
ms=list(range(0,10000,250)); sec=[t//1000 for t in ms]
assert len(ms)==40 and len(set(sec))==10
forced=[]
for t in sec: forced.append(max(t,forced[-1]+1) if forced else t)
assert forced[-1]-sec[-1]==30
print('time',len(ms),len(set(sec)),forced[-1]-sec[-1])
# Raw MDS overhead, plus illustrative one full independent origin delivery copy.
for N,K in [(100,34),(200,68),(400,134),(100,9),(200,42),(400,82)]:
    print('MDS',N,K,float(F(N,K)),float(F(payload*N,K)/1000000),float(F(payload*N,K)*8*F(115,100)/1000000))
# 30-day bulk delivery economics, actual prices not assumed.
D=F(payload*400*30*86400,10**12)*F(115,100)
print('aggregate delivered TB',float(D))
for c in (F(1,2),F(2),F(10)):
    print('variable cost',float(c),float(c*D))
# Full native + mixed, two full outgoing streams exceed 25 Mbps.
assert F(8*payload*2,10**6)*F(115,100)>25
# 4Hz sparse/dense illustrative crossover from original matched codec.
factor=F(8*4*399,10**6)*F(115,100)
base=factor*242
sparse=factor*(F(399*256+738,400))
assert sparse>base and sparse<base+factor*32
print('crossover weak refs',float((sparse-base)/(factor*32)))
```

Executed output (exact column meanings are given in the relevant chapters):

```text
weight 100 1/5 30 51 21 70 True
weight 100 1/3 49 51 9 51 False
weight 200 1/5 48 121 73 152 True
weight 200 1/3 79 121 42 121 False
weight 400 1/5 96 241 145 304 True
weight 400 1/3 159 241 82 241 False
stall 60 128880000 23232000 152112000
stall 600 1288800000 232320000 1521120000
stall 1800 3866400000 696960000 4563360000
drain 2148000 1512.6760563380283
drain 2535200 3272.63339070568
latency 50 630 530 630 100
latency 100 1080 880 1080 200
latency 125 1305 1055 1305 250
time 40 10 30
MDS 100 34 2.9411764705882355 6.317647058823529 58.12235294117647
MDS 200 68 2.9411764705882355 6.317647058823529 58.12235294117647
MDS 400 134 2.985074626865672 6.411940298507463 58.98985074626866
MDS 100 9 11.11111111111111 23.866666666666667 219.57333333333332
MDS 200 42 4.761904761904762 10.228571428571428 94.10285714285715
MDS 400 82 4.878048780487805 10.478048780487805 96.3980487804878
aggregate delivered TB 2561.10336
variable cost 0.5 1280.55168
variable cost 2.0 5122.20672
variable cost 10.0 25611.0336
crossover weak refs 0.47515625
```

---


## Baseline integrity and consolidated review charter

The following local baseline files were consulted or retained as the governing evidence contract. SHA-256 values identify the exact preserved revisions, not repository commits. No source document was edited. Chapter 1's source and script hashes identify the pre-consolidation revision; the master has a new identity. Sources are available in the research collection; these hashes are not claims that an unverified public repository copy is identical.

| Baseline | SHA-256 |
|---|---|
| `NoM_Meta_DAG_RFC-00_v1.0_tminusz.md` | `6c767187a45fa4128a407e2e0a5c9485114c7b89aca46b97293dbce1d649e5a9` |
| `NoM_Meta_DAG_RFC-01_v1.0_tminusz.md` | `5cfdc3a283ce464b023ea8392167359e064e4bc171f143d0185562dddbac8778` |
| `NoM_Meta_DAG_RFC-02_v1.0_tminusz.md` | `3cbb54eee7d676db3b205740e504e01247ff6bdfe51f338ba248c90abb76468e` |
| `NoM_Meta_DAG_RFC-03_v1.0_tminusz.md` | `afae350d63db3fa40a17bb55860a8130303634b87e9eff6871a1a2e32390d1f5` |
| `NoM_Meta_DAG_RFC-04_v1.0_tminusz.md` | `09d05693cbd207763d67e3410a5315d96783b526ac1092bb21fe799bd2262fda` |
| `NoM_Meta_DAG_RFC-05_v1.0_tminusz.md` | `d71443b7a263a488bf71f65bea7d3f0a0cfa08fe59ee290821a5ffb00928dd52` |
| `01_The_Evolution_of_the_DAG_v1.0_tminusz.md` | `6c77c2c41de0a91c780666357007a5248578ec470147521e88f8020a406cb786` |
| `02_Dense_vs_Sparse_v1.0_tminusz.md` | `37802842e3108726325b9b90a5fe7c7aa7a1b6590672d4d69c6b523372f8e7d4` |
| `03_The_Nature_of_Finality_v1.0_tminusz.md` | `19610144253793a95a917815baed3db5f5dd7531e5766786b23b0f2242e4005d` |
| `04_Consensus_Without_Clocks_v1.0_tminusz.md` | `288cd846efafdd81805d1caf8927bf8e508c9da815e99cdd8f0ef6916ce0c9ea` |
| `05_The_Architecture_of_Availability_v1.0_tminusz.md` | `b37527653e899182b4e72170b87cc207321592c02ade0605201fb4065b933744` |
| `06_Architectural_Convergence_v1.0_tminusz.md` | `3ea3f90f46d4341432bc1c1f843032f6022e673c040f756982e8e865c79c227b` |
| `01_The_Economics_of_Consensus_v0.2_tminusz.md` | `77e2e3b38fb54b2575866a79273f861a1b9d2fa15a695e8423a4f664826ebd50` |

### Consolidated independent hostile-review charter

Review the document as a single research volume. Verify that the original four Chapter 1 findings (B1, M1, M2, N1) remain resolved and that the embedded harness reproduces the original grid and revised reservation traces. The review may accept the inherited chapter independently without assuming acceptance of new material. Challenge the exact weighted quorum/cardinality extremum algorithm and independently reproduce it; verify that the joint honest bound, not a subtraction of independent extrema, is used. Check all timing and backlog assumptions, the complete remote endpoint definition, EVM clock example, equal-weight and stake-only custody expansion, and paid delivery cost calculations. Audit the new primary source references and reject extrapolation of committee primitives to full weighted safety. Challenge the research priorities if their supporting evidence is incomplete. Confirm every excluded configuration is scoped and that missing proofs are NOT RUN or open obligations rather than disguised failures. Verify that ZC compatibility protects both current project interfaces and their separate future migration decisions. Check that every claimed result is either source observation or reproducible conditional model, and that all inherited RFC and Volume I gates, including RFC-01 §9.1, remain binding. For every finding, record the section, evidence, severity, proposed test or correction and precise closure criterion. Do not accept a model as a protocol implementation or an independently reviewed draft as hardware validation.

**Next revision trigger:** concrete WP0/WP1/WP2 evidence or a documented correction requiring a new reviewed revision. The final integration audit of the assembled release candidate is complete. No source repository changes, maintainer approvals, deployment decisions, physical benchmark results or full protocol simulation are represented by this edition.

---

## Assembly and review record

**2026-12-03 — v1.0.** Six individual research-level ACCEPT verdicts are recorded from the supplied independent reviews. The final independent audit accepts Chapter 1 v0.2, closes B1, M1, M2 and N1, and accepts the integrated v1.0-rc1 volume. All blocking, major and minor review findings are closed. The release is locked at research level; only status and review-record housekeeping changed after the accepted release candidate.

### Chapter 1 verification

| Finding | Assembly check | Result |
|---|---|---|
| B1 | Verified original paper SHA-256; extracted and ran the embedded Python harness and compared regenerated CSV hash with the recorded 1,620-row dataset | PASS (analytical reproduction) |
| M1 | §§4.1 and 5.1 preserve the explicit digest (32 B), authority/round (16 B), length (8 B) decomposition; N400 4 Hz contributions sum to 222.377064 Mbps | PASS (model arithmetic; actual serialization not run) |
| M2 | §5.4 and harness retain R=0 and R=2; executed regressions show positive 0.3149344 Mbps deficit and 393,668 B end backlog for the mixed w=0 case | PASS (model reproduction) |
| N1 | §7 and ZC-04/08 retain integer-second/strict-parent constraint; assembly re-verified the Paris specification at the immutable reference in [15]; shared script yields timestamp 39 at real second 9 | PASS (source rule and illustrative arithmetic; ZVM integration not run) |

Both embedded scripts retain their original SHA-256 values. The CSV reproduces byte-for-byte. The original Chapter 1 v0.2 and all independently locked chapter files remain unchanged. Editorial integration changes consist of status/provenance updates, the newly verified Paris link in Chapters 1/4, and consolidation of duplicate appendices and review records. No historical baseline hashes have been re-verified except the Chapter 1 file; other baseline hashes remain inherited references.

### Individual research decisions and immutable source inventory

| Chapter | Disposition | Source SHA-256 | Remaining obligations |
|---|---|---|---|
| 1 | ACCEPT; original v0.2 source frozen; locked in Volume II v1.0 | `77e2e3b38fb54b2575866a79273f861a1b9d2fa15a695e8423a4f664826ebd50` | EC gates and source/hardware verification remain open |
| 2 | ACCEPT; locked v1.0 | `efd53f71a0ae56de5a1a8b3a9408129031ce890951d7c8775c4d008d4df2556b` | W01–W06; narrow coin slack and MDS expansion clarified |
| 3 | ACCEPT; locked v1.0 | `2d231665fdc963d3e43f4d6b654da794ac0314dfe5a29fac43d15df7daa2dd90` | T01–T06; CPU cost caveat and FS0–FS6 labels |
| 4 | ACCEPT; locked v1.0 | `aeb546c43e145a2615e5ca87a021913c1529f0e344f1eb41a9f6d7996e4c6cec` | X01–X06; symmetric executed-proof cost; Paris pin resolved at assembly |
| 5 | ACCEPT; locked v1.0 | `4f58e5430804b94e89f1d7d7f23d7d548942adad55f945096c1aa1d7c74b4ee5` | DII01–DII06; aggregate flow and distinct coded traffic clarified |
| 6 | ACCEPT; locked v1.0 | `ff384a76e0fed9c715ef61d75fc8ca6ac42b1a5ff4fd176c6b1d7e06b6b916f5` | WP0–WP7; mixed-load exclusion added; Chapter 1 corrections verified |

**Final integration review: ACCEPT (research-level).** The supplied independent audit confirms the assembly seam, source provenance, preservation of open gates, and consistency of conditional exclusions across all six chapters. Chapter 1 v0.2 is independently accepted. All EC/W/T/X/DII/WP and ZC-01–ZC-10 implementation and qualification obligations remain open or NOT RUN as specified; RFC-01 §9.1 remains binding. No consensus architecture is selected and no implementation, production readiness or physical qualification is implied. The next work is WP0/WP1 in code and on physical hardware.
