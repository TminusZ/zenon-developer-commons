# Momentum-Mahi v4 — Independent Hostile Review

**Zenon Developer Commons · Frontier / DAG Engineering · External Protocol Reviews**  
**Review ID:** ZDC-FRONTIER-MM4-HR-001  
**Review version:** v1.0 — initial repository edition  
**Date:** December 3, 2026  
**Prepared for:** TminusZ · AI-assisted technical review (GPT-6.2)  
**Subject:** DeeZ / 0x3639 — Zenon Consensus Upgrade (Momentum-Mahi v4)  
**Disposition:** REVISE — major revision required before implementation freeze  
**Scope:** Specification and architectural review; not a code security audit or maintainer-approved specification.

> **Read the proposal first:** [DeeZ's Zenon Consensus Upgrade website](https://0x3639.com/zenon-consensus-upgrade/). This review is a response to the proposal's invitation for hostile review. The primary proposal and its author's own review instructions take precedence over any paraphrase in this document. The author is encouraged to rebut individual findings using the IDs below, exact source references, counterexamples and reproducible tests.

- **Upstream repository:** <https://github.com/0x3639/zenon-consensus-upgrade>
- **Pinned research reference:** [commit `e59730ae0a59ae3c62cc815de264ca5cb67e3ddd`](https://github.com/0x3639/zenon-consensus-upgrade/commit/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd)
- **Associated tree recorded in Volume I:** `d27c7c89bf0ca1771088f7d7dc481b408a11f3e4`
- **Suggested repository path:** `docs/research/Frontier/DAG Engineering/Reviews/Momentum_Mahi_v4_Hostile_Review_v1.0_tminusz.md`

## Abstract and disposition

Momentum-Mahi is a serious community proposal for modernizing Zenon's intended Meta-DAG architecture. Its combination of uncertified DAG ordering, optimistic deterministic leaders, asynchronous fallback, account-chain FastPath certification, Sentinel workers, canonical Virtual Momentum projection and Bitcoin-facing settlement addresses real engineering objectives. The proposal deserves rigorous examination rather than dismissal based on its ambition or provenance.

The principal concern is that individually attractive mechanisms do not automatically compose into a safe, live, recoverable and independently verifiable ledger. In particular, the specification has not established that uniquely certified account blocks necessarily become persistent executed effects, that its hybrid decision rules agree under the same scheduler, or that stake-weighted custody receipts guarantee enough distinct reconstructable fragments.

**Overall verdict: MAJOR REVISION REQUIRED — retain the research direction; do not freeze v4 as a production implementation specification.**

| Review dimension | Disposition |
|---|---|
| Consensus safety composition | Blocking proof obligations |
| Asynchronous liveness | Blocking proof obligations |
| FastPath persistent finality | Blocking execution/refinement obligations |
| Weighted data availability | Blocking countermodel and encoding obligations |
| Residential operation | Published hardware envelope exceeds ZDC research target; physical qualification not run |
| Zeno / ZVM compatibility | Unresolved |
| Implementation qualification | Not demonstrated in this review |

### Evidence and limitations

This repository edition converts the preceding hostile review into Markdown and preserves its 31 finding IDs. It uses the pinned specification readings and the existing research corpus described in the source register. It does not claim a fresh complete retrieval of every upstream chapter or a new audit of the live website, which may change. Exact upstream wording for findings outside the already pinned research passages should be rechecked against the immutable revision during triage. References to chapter or algorithm names are source locators, not claims that new line-level verification was performed for this edition.

Severity indicates the consequence if a finding remains unresolved, not the certainty that an exploit exists. The evidence labels distinguish **countermodel** (a mathematical or logical example disproving a stated inference), **conditional trace** (a local trace whose full protocol reachability remains open), **specification/proof gap** (missing or inconsistent normative obligations), and **research constraint/model** (an architectural target or conditional arithmetic screen). All findings are open unless closed through a subsequent review. No mainnet or testnet exploit is claimed. No GitHub issues have been filed. No Go/Rust implementation or formal proof suite has been independently qualified here.

## 1. Consensus safety and asynchronous liveness

### C01 — Indirect decision maturity offset

**Severity:** Critical · **Evidence:** Specification/proof gap  
**Locator:** Consensus specification §6, Rules A–D and §5.2; [uncertified Meta-DAG](https://github.com/0x3639/zenon-consensus-upgrade/blob/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd/website/docs/specification/uncertified-meta-dag.md).

The reviewed direct optimistic commit rule establishes a quorum of certificate holders in round `r+2`. The quorum-intersection argument ensures that a valid next-round vertex in `r+3` encounters a certificate holder under the dense parent rules. However, the indirect rule permits an anchor at `r' >= r+2`. A same-round vertex in `r+2` does not necessarily contain the certificate evidence held by other vertices at that round.

The claimed ancestry argument therefore does not establish the indirect rule's full maturity range. A contradictory decision is not ruled out by that argument; a reachable conflicting-commit schedule has not been demonstrated.

**Required resolution:** Derive separate maturity offsets for each direct, indirect, skip and randomized rule. Establish agreement over the contiguous decided prefix under the same adversary and scheduler. A one-line offset correction alone does not prove the hybrid.

### C02 — Vacuous DirectSkip over unknown candidates

**Severity:** Critical · **Evidence:** Logical specification gap  
**Locator:** Consensus Rule B.

A predicate requiring negative support for every locally known candidate is vacuously satisfied if the local candidate set is empty. Under delayed delivery, an honest node may know no candidate even though other nodes have received one.

Absence of local knowledge is not a certificate of nonexistence. A literal implementation must not convert such an empty-set result into an irreversible skip.

**Required resolution:** Specify slot-level authenticated negative evidence that covers unknown and equivocating candidates and is compatible with every commit rule. Supply delayed-arrival and equivocation conformance tests.

### C03 — Retrospective leader probability is not established

**Severity:** Critical · **Evidence:** Local countermodel to a quorum inference; full-wave proof gap  
**Locator:** Asynchronous commit and liveness argument.

The reviewed argument associates round-`5w+3` certification with at least two-thirds of proposal-round stake and claims a greater than 95% success probability across three retrospective leaders. The simple parent-quorum property alone does not establish that amount of certified stake.

Consider four equal-weight Pillars and three voting vertices:

| Voter | Strong parents |
|---|---|
| A | A, B, C |
| B | B, C, D |
| C | A, C, D |

A subsequent vertex referencing these three voters sees three votes for C, but only two votes each for A, B and D. The locally quorum-supported set is 25% of the proposal weight, not two-thirds. This is a countermodel to deriving the claimed bound from these quorum sets alone, not a full five-round execution or proof that the additional boost rules cannot establish a stronger invariant.

Original Mahi-Mahi uses overlapping waves, whereas the reviewed Zenon adaptation groups five rounds and interleaves optimistic leaders. Its liveness proof does not transfer automatically. Leader draws may also be correlated or weighted; the success probability must follow from the actual selection algorithm.

**Required resolution:** Prove the safe retrospective candidate set under all valid preceding rounds, the conditional probability of selection, and progress of the delivered prefix despite unresolved earlier slots. Distinguish expected network-delay counts from wall-clock guarantees: unbounded asynchronous delay precludes an unconditional 650 ms bound.

## 2. Block-lattice FastPath

### C04 — Certification does not force canonical execution precedence

**Severity:** Critical · **Evidence:** Conditional trace  
**Locator:** FastPath Theorems 1–2 and [Virtual Momentum projection, Algorithm 1](https://github.com/0x3639/zenon-consensus-upgrade/blob/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd/website/docs/specification/virtual-momentum-projection.md); Volume I Paper 03 §8.1.

Let H1, H2 and H3 be honest equal-weight Pillars and B Byzantine. A malicious account owner signs two individually valid but conflicting Sends, S and S′, at the same account height; S transfers to Bob, S′ to Carol. In round 1 H1 carries S, while B carries S′ and sorts earlier by author bytes. The three honest round-2 vertices reference the honest round-1 vertices, exclude B's vertex, and vote for S. B's round-2 vertex references its own predecessor and two honest predecessors. An honest round-3 vertex can subsequently include B's round-2 vertex alongside honest predecessors.

The round-2 certificate for S is unique, yet the later causal history can contain both S and S′. If both enter the same first uncommitted cut, projection's first-candidate rule may select S′ and discard S.

```mermaid
flowchart TD
    S[Send S: certified] --> CUT[Committed cut contains both]
    T[Send S-prime: earlier sort position] --> CUT
    CUT --> P[First candidate per account height]
    P --> R[S-prime retained]
    P --> D[S discarded]
```

The published ancestry argument is not a precedence or execution proof. No honest Pillar needs to equivocate in this local trace. A full reachable hybrid slot schedule, including preceding decisions, worker admission, routing and coin outcomes, remains outstanding. If such a cut is impossible, the exclusion must be shown formally.

**Required resolution:** Prove valid dependencies, durable conflict locks, canonical precedence, execution refinement and cross-epoch persistence. Otherwise downgrade FastPath to provisional certification rather than irreversible spendable finality.

### C05 — Unique FastPath certification is not contextual validity

**Severity:** Critical · **Evidence:** Execution proof gap

The stated voting predicate examines summaries, strong-parent references and conflicting account heights. That predicate alone does not establish sufficient balance, Plasma eligibility, valid predecessors, claim consumability or payload/summary equivalence. Other admission rules may address some of these conditions, but their preservation must be part of the proof.

**Required resolution:** Demonstrate complete contextual validity and dependency closure at certification, including the canonical state against which it is established, or defer spendability until deterministic execution.

### H01 — FastPath persistence across epochs

**Severity:** High · **Evidence:** Reconfiguration proof gap

Self-parent ancestry and within-epoch quorum intersection do not by themselves transfer unresolved locks or already promised effects to a new committee. Mysticeti-FPC's distinction between within-epoch execution and stronger persistence is directly relevant.

**Required resolution:** Authenticate all unresolved obligations, transfer locks and evidence, and test delayed certificates, restart and membership changes without reversing a promised persistent effect.

## 3. Virtual Momentum projection

### C06 — Author bitmap may depend on noncanonical equivocation observations

**Severity:** Critical · **Evidence:** Determinism ambiguity  
**Locator:** Virtual Momentum projection, Algorithm 1.

`AuthorBitmap = BitsetOf(non-equivocating authors)` contributes to the Momentum hash. If `EquivocatedInWave()` incorporates evidence outside the committed canonical cut, two honest replicas with the same cut but different extra observations may derive different hashes. This is conditional on the predicate's scope; it is not an observed hash divergence.

**Required resolution:** Define all projection inputs as functions of authenticated canonical evidence, with deterministic inclusion of equivocation proofs and byte-level replay vectors.

### H02 — Topological sorting is not an execution-equivalence proof

**Severity:** High · **Evidence:** Application refinement gap

Kahn's algorithm orders represented dependencies, but does not demonstrate that all dependencies are represented. Plasma, pending claims, embedded-contract scheduling, Settlement, acknowledgements, sporks and epoch rewards may involve shared state. Same-wave Send/Receive consumption and inline embedded-contract execution can change existing acknowledged-Momentum semantics.

**Required resolution:** Establish a serial reference executor and compare accepted/rejected operations, balances, pending claims, receipts, state roots, domain assignments and all externally observable effects. Version and migrate any intentional semantic changes.

### H03 — Ordered progress and durable execution are not atomically coupled

**Severity:** High · **Evidence:** Crash-consistency specification gap

The reviewed projection sequence marks vertices committed before retrieving batches and applying state effects. If that marker is persistent and retrieval or execution subsequently fails, restart may incorrectly skip unapplied data unless an explicit recovery mechanism prevents it.

**Required resolution:** Separate ordered, executed and durably persisted horizons; use atomic state/progress writes or an equivalent verified recovery journal. Inject crashes at every write boundary.

## 4. Cryptography, randomness and reconfiguration

### C07 — Stake-weighted quorum is not a threshold-share construction

**Severity:** Critical · **Evidence:** Countermodel to count/weight substitution  
**Locator:** [System model and cryptography](https://github.com/0x3639/zenon-consensus-upgrade/blob/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd/website/docs/specification/system-model-and-crypto.md).

Consider weights `(70, 10, 10, 10)`, total 100 and strict two-thirds quorum `q = 67`. One identity can satisfy the stake threshold. A stake threshold is therefore not automatically a threshold of independent BLS shareholders. Virtual shares and equal-share committees require different adversary, quantization and reconstruction arguments. The example does not rule out a correctly constructed weighted threshold scheme or a separately enforced distribution restriction.

**Required resolution:** Specify actual share assignment, key generation, threshold reconstruction, unpredictability, eligibility, adaptive corruption and fault bounds. Prove them in the same model as consensus.

### C08 — Old DKG key fallback lacks a joint-epoch guarantee

**Severity:** Critical · **Evidence:** Reconfiguration proof gap

If the next DKG fails and the prior threshold key remains in service, departing shareholders may no longer be members of the voting committee. Collateral locks alone establish neither continued participation nor preservation of the prior corruption bound.

**Required resolution:** Define a joint-epoch transition, authenticated key lifecycle, old-key retention limits, domain separation, and a recovery rule that preserves safety and liveness.

### H04 — Coin-round convention is inconsistent

**Severity:** High · **Evidence:** Reported normative inconsistency requiring pinned-source confirmation

The earlier review identifies a mismatch between the vertex schema/heading (`round mod 5 == 4`) and the body/implementation structure (`round mod 5 == 0`). These conventions must be reconciled; an indexing convention may resolve the discrepancy if stated explicitly.

**Required resolution:** Freeze a single canonical convention, wave/epoch boundaries and byte-level conformance examples.

### H05 — Dependency constraints are not cryptographic assurance

**Severity:** High · **Evidence:** Implementation security concern

The blueprint proposes small pure-Go implementations of BLS12-381, FROST and Equi-X under a restrictive dependency budget. Small source size is not evidence of safety. Threshold BLS, aggregate signatures and Bitcoin-compatible threshold Schnorr require distinct verification, transcript binding, subgroup, nonce, rogue-key and interoperability controls.

**Required resolution:** Prefer independently audited primitives and reproducible reference vectors, with explicit cryptographic review of any custom construction. Dependency count must not override assurance.

## 5. Sentinel dissemination and availability

### C09 — Weighted custody receipts do not imply distinct recoverable shards

**Severity:** Critical · **Evidence:** Mathematical countermodel  
**Locator:** [Sentinel workers and routing](https://github.com/0x3639/zenon-consensus-upgrade/blob/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd/website/docs/specification/sentinel-workers-and-routing.md); Volume I Paper 05.

Reuse weights `(70, 10, 10, 10)`. Under one-shard-per-Pillar assignment and a 67-unit receipt threshold, the 70-unit Pillar alone can certify custody. That guarantees only one distinct shard. Any code requiring `k >= 2` cannot derive recoverability from this certificate alone. No Byzantine behaviour is required to invalidate the inference.

**Required resolution:** For every admissible corrupt/unavailable holder set, prove that the remaining guaranteed valid, distinct and reachable indices have reconstruction rank at least `k`. Define placement, retention, assignment, fault correlation and epoch handoff. Do not conflate vote weight with reconstruction rank.

### C10 — Merkle authentication is not codeword consistency

**Severity:** Critical · **Evidence:** Mathematical countermodel to an availability inference

A malicious encoder may commit to inconsistent fragments. For example, a simple two-symbol code with fragments `a`, `b`, `a+b` can instead commit to `a`, `b`, `a+b+1`. All Merkle paths may be valid while different reconstruction subsets yield incompatible objects. A batch digest can detect a wrong reconstruction but does not guarantee successful reconstruction.

**Required resolution:** Use verifiable information dispersal or another proved encoding-consistency and retrieval construction. Specify malformed-codeword treatment and its consequences for ordered progress and liveness.

### H06 — Vertex references do not establish colocated payload custody

**Severity:** High · **Evidence:** Availability proof gap

Phase B streams worker payloads alongside vertices and proposes fetching missing batches from children that reference them. Referencing a vertex is not proof of full-payload possession and retention unless the native acceptance/voting rules establish those facts.

**Required resolution:** Bind eligibility to the native availability invariant, exact summary-to-batch derivation, payload digest, retention and retrieval. Test missing or mismatched batches, worker outages and concurrent recovery.

### H07 — Fixed home-Pillar failover does not establish censorship recovery

**Severity:** High · **Evidence:** Conditional liveness countermodel

The reviewed routing policy uses a home Pillar and the next three ranked Pillars. A sufficiently large admissible fault set can include all four. Observed DAG inclusion also need not imply successful canonical execution.

**Required resolution:** Progressive fallback with direct nonexclusive submission, bounded retries, retry after rejection where valid, and an eventual-inclusion guarantee under the declared fault model. Demonstrate that routing does not become exclusive sequencing authority.

## 6. Scalability and decentralization

### H08 — Published hardware envelope exceeds the residential target

**Severity:** High · **Evidence:** Research constraint, not a protocol correctness defect

| Resource | ZDC reference envelope | Momentum-Mahi reviewed envelope |
|---|---|---|
| CPU | Four Cortex-A76 cores | 16–32 cores |
| RAM | 8 GB | 32–64 GiB |
| Active storage | 1 TB | 2–4 TB enterprise NVMe |
| Network | 100 Mbps ingress / 25 Mbps egress | 500–1,000 Mbps, direction unspecified |
| Hardware class | Raspberry Pi 5 | Server class |

The ZDC envelope is an independent research target, not an enacted network rule or a requirement DeeZ has necessarily adopted. A server-class design may be valid but would not establish economically accessible full verification under that target.

**Required resolution:** Run matched physical Pi 5 and residential-link tests, including recovery, proof serving, power, SSD endurance and all operator roles; otherwise state the deliberate trade-off.

### H09 — Explicit dense parent metadata exceeds the control budget

**Severity:** High · **Evidence:** Reproduced conditional arithmetic  
**Locator:** Parent-reference schema; Volume I Paper 02 and Volume II Chapter 1.

Assume 4 rounds/s, equal-weight authors, quorum `q = floor(2n/3)+1`, full direct delivery, and 52 bytes per parent (20-byte author and 32-byte hash only). Parent-field ingress per receiver is:

`Mbps = (n - 1) * q * 52 * 4 * 8 / 1_000_000`

| Pillars | Quorum | Parent fields alone |
|---:|---:|---:|
| 100 | 67 | 11.037312 Mbps |
| 200 | 134 | 44.372224 Mbps |
| 400 | 267 | 177.270912 Mbps |

These values exclude round numbers, framing, signatures, summaries, coins, recovery and payloads. They are neither measured implementation rates nor topology-independent lower bounds. The ZDC control budget is 15 Mbps per direction within total link limits.

**Required resolution:** Qualify actual wire manifests and exact hash-preserving compact ancestry before changing the logical DAG. A membership bitmap alone is not binding to exact equivocation versions. Count context recovery, CPU and retained graph edges.

### H10 — 250,000–400,000 TPS lacks complete workload accounting

**Severity:** High · **Evidence:** Conditional throughput arithmetic

Using reviewed illustrative sizes of 68-byte Send summaries, 84-byte average mixed Send/Receive summaries and 250-byte account blocks:

| Resource | 250,000 blocks/s | 400,000 blocks/s |
|---|---:|---:|
| Send summaries | 136 Mbps | 217.6 Mbps |
| Mixed summaries | 168 Mbps | 268.8 Mbps |
| Full payloads | 500 Mbps | 800 Mbps |
| Mixed summaries + payloads, if separately delivered | 668 Mbps | 1,068.8 Mbps |
| Raw payload history per 24 hours | 5.4 TB | 8.64 TB |

The last row uses decimal TB and continuous load; none includes replication, storage write amplification, coding, control traffic or recovery. Actual serialization and possible deduplication must be measured. A complete native payment ordinarily requires both Send and Receive account blocks.

**Required resolution:** Report ordered blocks, valid executed blocks, completed native payments, external execution and verified settlement separately. Demonstrate end-to-end throughput and persistent spendability under a matched workload.

### H11 — 400-million L2 TPS is a data-rate extrapolation

**Severity:** High · **Evidence:** Performance claim qualification

Dividing aggregate Sentinel bandwidth by an assumed 12-byte compressed state-difference representation does not establish execution, proving, durable data availability, witness construction or settlement throughput. Sharding does not alone prove linear application scaling.

**Required resolution:** Label the estimate as a conditional data-plane scenario; supply a full accounting of executable workload, proving, encoding, repair, retention and verification costs before calling it transaction throughput.

### H12 — Global resource boundedness remains unproved

**Severity:** High · **Evidence:** Resource/liveness proof gap

Per-peer quarantine and round-lookahead restrictions are useful, but do not bound every global queue. Payloads, uncommitted vertices, ordered-but-unexecuted data, recovery traffic, equivocation evidence and retained history can accumulate while progress stalls.

**Required resolution:** Enforce byte-based admission reservations, global caps, separate progress horizons, canonical credit release and recovery-safe garbage collection. Test saturation, stalls, restarts and churn without silently weakening liveness or validity.

## 7. Project Zeno, ZVM and Bitcoin settlement

### C11 — Phase A needs an independent BFT finality proof

**Severity:** Critical · **Evidence:** Roadmap/proof obligation

The reviewed Phase A retains linear single-proposer ordering, adds aggregate quorum certificates and declares zero reorganization depth. `FinalizedHeightFor(h) == h` must be reconciled with a parent certificate finalizing `h-1`; the exact function contract may resolve this if specified. Signatures and a prohibition on reorganization alone do not establish voting locks, proposer replacement, equivocation safety or committee transition.

**Required resolution:** Establish Phase A's own consensus state machine, finality predicate and safety/liveness arguments before it is relied on for Bitcoin custody. Include conflicting-proposal and failed-proposer traces.

### C12 — BitVM2 cannot strengthen an insufficient settlement statement

**Severity:** Critical · **Evidence:** Conditional custody security gap

The reviewed institutional vault advertises security even against a dishonest Pillar supermajority. If reimbursement checks only a chain of Momentum quorum certificates and a state-inclusion proof authorizing a burn, a dishonest signing quorum can potentially certify a state that did not follow valid execution. An inclusion proof establishes membership under a root; it does not independently establish the validity of the transition that produced that root. This finding depends on the exact final verifier statement; any additional validity or dispute mechanism must be examined.

**Required resolution:** Specify the precise Bitcoin reimbursement statement and whether it proves valid Zenon execution or only committee authorization. Align the security claim with the actual verifier and adversary. Audit the bridge separately.

### H13 — Bitcoin deposit reorganizations require a liability policy

**Severity:** High · **Evidence:** Cross-chain accounting gap

SPV minting after a configured confirmation depth does not eliminate Bitcoin reorganization risk. A deep reorg can remove a deposit after its minted asset has circulated through finalized Zenon transactions.

**Required resolution:** Specify confirmation policy, exposure limits, reserve accounting, reorg reconciliation and emergency procedures. Do not equate probabilistic deposit finality with BFT ledger finality.

### H14 — Bitcoin checkpoint commitments need an explicit security policy

**Severity:** High · **Evidence:** Cryptographic/bootstrap specification gap

The reviewed 44-byte checkpoint contains truncated state-root and quorum-certificate commitments. Truncation changes security margins. A commitment recorded on Bitcoin does not itself establish that the committed history is legitimate.

**Required resolution:** Analyze the exact truncation lengths and attack objectives; define checkpoint authentication, conflict selection, omission handling, trust assumptions and bootstrap verification.

### H15 — Project Zeno compatibility requires maintainer-approved semantics

**Severity:** High · **Evidence:** Application integration obligation

Inline Settlement execution, altered Momentum boundaries, proof-system choices and changes to finalized input order can affect the actual Zeno assignment context. Zeno must remain able to reconstruct authenticated canonical assigned inputs independently; a consensus proposal does not establish authority to change Zeno's execution architecture.

**Required resolution:** Joint conformance against actual Zeno implementations and maintainer-approved vectors, including assignment context, source hashes, ordering, deposits, withdrawals and historical replay. Preserve the invariant: consensus orders, executors compute, settlement anchors.

### H16 — Subsecond public Momentum cadence conflicts with unchanged ZVM derivation

**Severity:** High · **Evidence:** Conditional compatibility constraint

At 4 Hz, 40 public Momentums occur in ten seconds, but only ten integer wall-clock second timestamps exist. A one-Momentum-per-EVM-block derivation that preserves those timestamps cannot satisfy a strictly increasing integer timestamp for all 40 blocks. Forcing each next timestamp to be at least one greater would yield a 30-second lead in this example. This is not a private ZVM implementation test; it is a constraint on the unchanged mapping and conventional Engine API semantics.

**Required resolution:** Separate internal consensus cadence from public Momentum cadence or agree a versioned derivation rule with the ZVM maintainer. Do not force a custom execution client without justification.

## 8. Implementation and wire conformance

### H17 — Architectural blueprint does not qualify implementations

**Severity:** High · **Evidence:** Outstanding implementation evidence

An acyclic import graph does not establish deadlock freedom. Striped locks do not prove deterministic shared-state execution. Historical replay before activation does not prove upgraded semantics. Actual Go/Rust integration, lock ranks, crash consistency, cross-client activation and the proposed formal proof suites remain unverified here.

**Required resolution:** Freeze source commits and build manifests; execute race, replay, failure-injection and interoperability suites. Independently check the relevant formal artifacts and their refinement into production code.

### M01 — Wire protocol identifiers need reconciliation

**Severity:** Medium · **Evidence:** Reported specification inconsistency requiring pinned-source confirmation

The earlier review reports differing DAG synchronization and transport identifiers with `/1` and `/1.0.0` suffixes. Verify whether these are intended aliases or conflicting normative identifiers.

**Required resolution:** Publish one versioned protocol registry, canonical encoding, bounds and cross-language golden vectors.

### M02 — Local-clock validity requires deterministic retry semantics

**Severity:** Medium · **Evidence:** Specification gap

Vertex checks against local clocks can initially classify the same message differently across honest nodes. Temporary future timestamps must not be conflated with permanent invalidity or provide a local-time shortcut to contradictory commitments.

**Required resolution:** Distinguish quarantine/retry from permanent rejection, define deterministic admissibility and prove liveness under the allowed clock and delivery assumptions.

## 9. Comparison with the ZDC research program

The following are research preferences and comparison obligations, not production selections or findings that every alternative is superior.

| Mechanism | Proposed disposition |
|---|---|
| Narwhal-inspired worker separation | Retain; test independent authenticated Sentinel transport with direct fallback |
| Uncertified Meta-DAG | Retain as a candidate |
| Corrected compact Mysticeti | First ordering experiment; qualify independently |
| Original Mahi-Mahi | Source-native asynchronous control; retain original timing and coin assumptions |
| Combined optimistic/asynchronous hybrid | Require new composition proof; compare Steelhead |
| Native FastPath | Defer persistent claims pending validity, execution and epoch proof |
| Reed–Solomon custody | Require correct encoding and weighted distinct-shard recovery invariants |
| Starfish / Starfish Speed | Primary integrated encoded-dissemination challenger |
| Bluestreak | Mandatory sparse comparison |
| Autobahn | Mandatory independent lane/cut comparison |
| Authenticated state commitments | Qualify independently |
| Bitcoin custody | Defer until consensus, accounting and custody proofs pass |
| Residential operation | Measure against the independent ZDC target |

Volume III recommends optimized Momentum with independent transport (Q1) first, corrected compact Mysticeti (Q2) as the first ordering experiment, and source-native Starfish (Q3) as the principal integrated rival. Bluestreak and Autobahn remain required comparisons. The research does not authorize a bespoke hybrid before the RFC-01 escalation gates are met. Failure to qualify any candidate is a legitimate result.

## 10. Suggested v5 revision sequence

```mermaid
flowchart TD
    A[Optimized Go and Rust baseline] --> B[Independent Sentinel transport with direct fallback]
    B --> C[Corrected compact Mysticeti]
    B --> D[Source-native Starfish and challengers]
    C --> E[Qualified ordering and deterministic execution]
    D --> E
    E --> F[Conditional hybrid and native FastPath experiments]
    E --> G[Separate authenticated custody and Bitcoin settlement qualification]
```

1. Establish existing-client parity, canonical execution, authenticated state and physical baseline measurements.
2. Introduce independent authenticated transport without silently moving protocol-native broadcast or availability authority to Sentinels.
3. Compare source-native and corrected ordering configurations under matched adversaries, workloads and physical envelopes.
4. Qualify canonical execution, Zeno/ZVM consumer conformance, retention and independent recovery.
5. Investigate a hybrid and native FastPath only if measured benefits warrant the additional composition obligations. If the hybrid is retained, compare the original Mahi-Mahi and Steelhead proof structures against the exact new rules.
6. Qualify Bitcoin custody and settlement as separate security domains. Do not infer Bitcoin-facing security from consensus signatures alone.

## 11. Finding register and review closure

| Class | Count | IDs |
|---|---:|---|
| Critical | 12 | C01–C12 |
| High | 17 | H01–H17 |
| Medium | 2 | M01–M02 |
| **Total** | **31** | All open for triage |

These are **31 review findings, not 31 confirmed software vulnerabilities**. The following is the suggested acceptance procedure for a response to this review:

- [ ] For each ID, identify the exact pinned source passage, accept/rebut/clarify the finding and record a disposition.
- [ ] For mathematical findings, provide a corrected theorem or show which explicit protocol assumption excludes the countermodel.
- [ ] For conditional traces, demonstrate full reachability or prove that the precise scheduler and admission rules forbid them.
- [ ] For proof gaps, provide normative rules and independently reviewable proofs or withdraw the unsupported guarantee.
- [ ] For hardware and performance findings, publish actual wire manifests, test harnesses and reproducible physical measurements under matched assumptions.
- [ ] For application and settlement findings, obtain maintainer-approved compatibility vectors and separate security reviews.
- [ ] Re-review all blocking findings against an immutable new revision. Do not close a finding merely because the surrounding prose changed.

### Reproduction of the arithmetic and local countermodels

The following minimal Python 3 harness exercises the arithmetic in C03, C07, C09, H09, H10 and H16. It does not simulate the consensus protocol, verify a formal proof, model actual serialization, or benchmark the network.

```python
from collections import Counter

parents = ({'A', 'B', 'C'}, {'B', 'C', 'D'}, {'A', 'C', 'D'})
support = Counter(p for group in parents for p in group)
assert {p for p, votes in support.items() if votes >= 3} == {'C'}

weights = [70, 10, 10, 10]
q = 2 * sum(weights) // 3 + 1
assert q == 67 and weights[0] >= q
assert len({0}) < 2  # One assigned shard cannot reconstruct k=2.

for n in (100, 200, 400):
    q = 2 * n // 3 + 1
    rate = (n - 1) * q * 52 * 4 * 8 / 1_000_000
    print(n, q, f'{rate:.6f} Mbps')

for tps in (250_000, 400_000):
    mbps = lambda size: tps * size * 8 / 1_000_000
    print(tps, mbps(68), mbps(84), mbps(250), mbps(334),
          tps * 250 * 86_400 / 1_000_000_000_000)

real_seconds = [i // 4 for i in range(40)]
assert len(set(real_seconds)) == 10
forced = [real_seconds[0]]
for ts in real_seconds[1:]:
    forced.append(max(forced[-1] + 1, ts))
assert forced[-1] - real_seconds[-1] == 30
```

## 12. Source register

### Primary review target

- DeeZ / 0x3639, [Zenon Consensus Upgrade — public proposal and review instructions](https://0x3639.com/zenon-consensus-upgrade/).
- [Upstream repository and history](https://github.com/0x3639/zenon-consensus-upgrade); [pinned v4 research commit](https://github.com/0x3639/zenon-consensus-upgrade/commit/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd).
- Pinned normative files: [uncertified Meta-DAG](https://github.com/0x3639/zenon-consensus-upgrade/blob/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd/website/docs/specification/uncertified-meta-dag.md), [Virtual Momentum projection](https://github.com/0x3639/zenon-consensus-upgrade/blob/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd/website/docs/specification/virtual-momentum-projection.md), [Sentinel workers and routing](https://github.com/0x3639/zenon-consensus-upgrade/blob/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd/website/docs/specification/sentinel-workers-and-routing.md), [system model and cryptography](https://github.com/0x3639/zenon-consensus-upgrade/blob/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd/website/docs/specification/system-model-and-crypto.md).

### Zenon Developer Commons research basis

- TminusZ, *The Network of Momentum: Architectural Renaissance*, v1.0, RFC-00–05. Architectural invariants, weighted consensus, Sentinel availability, boundedness, execution and sovereign verification.
- TminusZ, *DAG Engineering Volume I*, Papers 01–06 v1.0: *The Evolution of the DAG*, *Dense vs. Sparse*, *The Nature of Finality*, *Consensus Without Clocks*, *The Architecture of Availability*, *Architectural Convergence*. Paper 06 §6 preserves MM-01–MM-08, the inherited Momentum-Mahi obligation register.
- TminusZ, *Architectural Discrimination*, Volume II v1.0, especially Chapters 1, 2, 4, 5 and 6. Conditional resource discrimination, stake, FastPath, consumer compatibility and selection gates.
- TminusZ, *The Architecture of Dissemination*, Volume III master v1.0-RC1 as supplied; Papers 01–06 locked at research level. Q1/Q2/Q3 ordering preferences, independent transport, weighted broadcast, encoded dissemination, repair and historical replay. The supplied master labels itself RC1 pending integrated review; no physical qualification is claimed.

### Scholarly and interface comparators

- Danezis et al., [Narwhal and Tusk](https://arxiv.org/abs/2105.11827), EuroSys 2022.
- Babel et al., [Mysticeti: Reaching the Latency Limits with Uncertified DAGs](https://arxiv.org/abs/2310.14821v6), NDSS 2025. Distinguish Mysticeti-C and Mysticeti-FPC.
- Jovanovic et al., [Mahi-Mahi: Low-Latency Asynchronous BFT DAG-Based Consensus](https://arxiv.org/abs/2410.08670v2), ICDCS 2025. The original paper is not DeeZ's adaptation.
- de Angeli et al., [Steelhead](https://arxiv.org/abs/2609.30163v2), September 2026, as recorded in the research corpus.
- Giridharan et al., [Autobahn](https://arxiv.org/abs/2401.10369v4), SOSP 2024.
- Polyanskii, Vorobyev and Müller, [Bluestreak](https://eprint.iacr.org/2026/898), as recorded in Volume I.
- Starfish and Starfish Speed: source and evidence register in Volume III, including native availability and pending-prefix rules. Full source qualification remains outstanding.
- [Ethereum Paris Engine API, pinned specification](https://github.com/ethereum/execution-apis/blob/32fae20be73cdecc8881559682f533ec371e17d3/src/engine/paris.md), timestamp constraint examined in Volume II.

The scholarly locators above are inherited from the research corpus; their inclusion is not a claim of a fresh theorem audit or independent reproduction of published performance.

## Conclusion

**REVISE — v4 → v5. Retain the research direction; reject implementation freeze in its present form.**

DeeZ's proposal identifies many of the right problems: replacing outdated ordering machinery, preserving the account-chain model, improving network resilience and exploiting separate worker roles. The difficulty is not the ambition itself. It is establishing all of the claimed guarantees simultaneously. The next revision should demonstrate that a simpler modern architecture cannot meet Zenon's objectives before adding a bespoke hybrid and irreversible FastPath, and should qualify Bitcoin-facing custody independently.

This review is offered in response to the author's invitation, in the spirit of constructive adversarial engineering. A successful rebuttal, stronger theorem or passing experiment is a valuable outcome. The objective is a safer and more capable Network of Momentum, not a predetermined protocol winner.
