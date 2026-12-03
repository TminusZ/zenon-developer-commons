# Architectural Convergence

## Choosing the engineering architecture of the Network of Momentum

**Frontier · DAG Engineering · Paper 06 of 06**  
**Author:** TminusZ · Zenon Developer Commons  
**Version:** v1.0 — accepted research baseline (locked)  
**Date and inherited literature cutoff:** December 3, 2026  
**Prerequisites:** DAG Engineering Papers 01–05, accepted v1.0  
**Reference baseline:** *The Network of Momentum: Architectural Renaissance*, RFC-00–05 v1.0; Implementation Reconciliation Report v0.2  
**Status:** Non-normative comparative engineering research. No protocol, implementation branch, incentive mechanism, cryptographic migration or spork is selected or authorized.

---

## Abstract

A network cannot be evaluated by the speed of its consensus algorithm in isolation. Agreement must yield valid, persistent, independently verifiable state; the evidence and data needed to reach and recover that state must remain affordable under the same adversary. The preceding five papers traced the history of DAGs, compared dense and sparse evidence, distinguished certification from spendable value, investigated asynchronous progress, and examined dissemination and custody. This paper converges those findings into competing Zenon architectures and an engineering decision procedure. It includes the existing client as a control, certified and uncertified dense ordering, authenticated compact encoding, leader-concentrated sparse ordering, a non-DAG lane-and-cut alternative, and an explicit Momentum-Mahi reconciliation branch. Original Mahi-Mahi and the 2026 adaptive Steelhead approach are compared as separate timing variants, not assumed to be interoperable with arbitrary graph structures. Recent formal, liveness, finality and availability research supplies additional testable modules rather than an invented composite protocol. Shared execution, retention, checkpoint and admission contracts make the comparison meaningful. Conditional calculations expose when even favorable control-plane traffic cannot coexist with recovery, wallet proof serving or post-quantum witnesses. The conclusion is a prioritized sequence of discriminating experiments, not a declaration of a winning protocol. It establishes what evidence would make a different choice rational.

## 1. Where the six-paper series leaves the reader

A DAG is a way to represent causality. A blockchain is one special case of an ordered history. A block-lattice organizes account-owned histories. None of those structures, by itself, defines a fault-tolerant consensus protocol. Consensus is the set of rules by which replicas agree on sufficiently precise statements under stated failure and delivery assumptions. The next engineering question is what those statements authorize.

| Paper | Finding to carry forward | What it does not establish |
|---|---|---|
| 01 — The Evolution of the DAG | Independent authoring, local graph interpretation and ordering are distinct. Kaine's 2023 recommendation was historically intelligible because Narwhal/Tusk had those properties and a pruning mechanism. | That a 2023 choice is mandatory today, or that every modern DAG satisfies its intended function. |
| 02 — Dense vs. Sparse | Logical parent count, wire bytes, recovery, peak fanout and consensus evidence are distinct. Compact dense can nominally beat a sparse codec; weak links and correlated misses can reverse the comparison. | Which representation is cheapest on a real adversarial WAN, or which graph safely supports a fast path. |
| 03 — The Nature of Finality | Unique certification is not equivalent to successful execution, persistent credit or independent wallet evidence. Two-delay agreement and two-delay spendability are different metrics. | A safe Zenon fast path or a better transaction representation. |
| 04 — Consensus Without Clocks | Safety, termination and responsiveness are separate. Randomized asynchronous progress has a concrete purpose but costs randomness, key management and recovery. | A weighted adaptive hybrid with end-to-end proven application liveness. |
| 05 — The Architecture of Availability | Correct coding, distinct-fragment custody, retrieval, retention and execution are different promises. A cheaper validator is not necessarily a cheaper network. | A proved and economically sustainable Sentinel arrangement. |

The objective of convergence is not to make these results agree by removing the inconvenient ones. It is to make architecture comparisons sufficiently complete that the same evidence can disqualify a favored choice and improve a less fashionable one.

**Falsifiable central question:** At a fixed adversary, compatibility contract, complete-payment workload and physical envelope, which architecture, if any, offers a strict improvement in persistent spendable finality, sustained capacity, independent recoverability or total economic accessibility without regressing the governing invariants? If no option dominates, identify the trade-off and the condition under which each is preferable. If none passes the baseline, retain the failure as a research result.

### 1.1 Evidence boundary

The five accepted local Markdown papers and RFC-00–05 were used as the source basis for this synthesis. Their primary reading records, version pins and review findings remain binding qualifications. PRIMARY means the relevant mechanism was inspected in an earlier paper; BASELINE is a locked research result or earlier reading record; SPEC means a proposal or source specification; WATCH means insufficient full-text inspection; MODEL means our new arithmetic or conditional reasoning. Acceptance by the supplied independent reviewer is a publication disposition, not a proof certificate. We do not claim a fresh theorem audit of each paper, reproduction of reported performance, or exhaustive December 2026 search. A supplemental public search in this revision did not return useful new primary records. Therefore no unverified new titles are promoted to candidates. The 2026 literature reviewed in Papers 01–05 is aggregated by the actual engineering obligation it addresses. In particular, WATCH items remain acquisition targets, not performance evidence. All conclusions below are subject to the stated source limits.

## 2. What Zenon actually needs to agree on

The existing native transaction structure separates authorization on independently owned account chains from ordering through Momentums. A Send debits one account and creates a claim; a Receive consumes the specified Send and credits the destination. Under the inspected Go v1 compatibility path, a Receive must refer to a sufficiently confirmed Send in the acknowledged Momentum context, so newly confirmed Sends are not consumable in that same Momentum. This is not a universal property of all possible block-lattices. It is a semantic boundary in the inspected client, with historical exceptions and embedded-contract behavior that must be preserved or explicitly versioned (RFC-04 §3, Paper 03 §3). The original 2020 Meta-DAG vision is an intended consensus architecture, not an assertion that the legacy deployed Momentum chain already executes it.

Zenon's potential engineering advantage is that ownership exposes natural conflict domains. A user cannot freely mutate another user's account chain. Ordinary independent Sends may admit parallel evaluation while contract mailboxes, issuance, Plasma and shared state impose additional dependencies. This is a useful design constraint, not proof of independence: a Receive depends on a confirmed Send and a unique claim; contract-directed Sends can trigger shared validation and descendant effects; the canonical writer updates shared indexes and state. A faster consensus cannot remove those dependencies by changing their names.

```mermaid
flowchart TD
    U[Authorized user account blocks] --> A[Bounded admission and dissemination]
    A --> O[Ordering or restricted fast decision]
    O --> P[Canonical execution and dependency closure]
    P --> D[Durable outcome, state and pending claims]
    D --> V[Transferable finality and state evidence]
    V --> W[Wallet or full validator: spendable balance]
    A --> R[Recoverable data custody]
    R --> P
    D --> S[Authenticated snapshot and retention]
    S --> P
```

*Figure 1. Functional boundaries. An actual protocol may fuse stages or perform them concurrently; each guarantee must nevertheless be accounted for. Arrows indicate dependencies, not required sequential network delays.*

A new consensus implementation may preserve these semantics through an adapter. A more ambitious change could permit same-Momentum Send → Receive → re-spend or automatic credit. The latter alternatives are not prohibited, but they change more than ordering. They must carry their own deterministic oracle, migration and conservation proof. Kaine's historical recommendation of Narwhal/Tusk is useful because its actual 2021–2022 mechanisms separate dissemination and agreement, use a certified DAG and provide asynchronous ordering with a random leader mechanism. No founder preference is used as technical evidence against later sparse, compact or lane/cut alternatives (Paper 01 §8).

### 2.1 Properties that must survive every choice

RFC-00's INV-01 through INV-08 remain the governing baseline: safety, sovereignty, recoverability, resource boundedness, economic accessibility, interoperability, evolution and falsifiability. They are constraints, not a weighted marketing score. In particular:

- No two incompatible finalized state effects under the declared fault model. A final rejection is not a successful payment.
- No trust in an opaque worker, state executor or archive provider; any checkpoint/weak-subjectivity or cryptographic assumption is explicit. Distinguish full replay from verification of valid transitions from an authenticated checkpoint and from proof-only client operation.
- Certified obligations remain recoverable until an authenticated equivalent replacement satisfies the retention contract. Local timers cannot waive committed debts.
- Admission, reservations, DAG retention, replay, state growth and serving work have enforceable bounds. Economic incentives do not substitute for bounds.
- User-access and inclusion assumptions, relay and archive costs, operator independence, membership, upgrade and restart are assessed together.

A protocol can preserve safety while deliberately refusing new work at a resource limit. That is not an asynchronous liveness pass at the offered load. Report the eligible admitted set, progress of committed work, rejection policy and recovery time separately.

## 3. Freeze the experiment before choosing the technology

### 3.1 Comparable physical and fault envelope

| Dimension | Reference fixture |
|---|---|
| Pillars | RFC-00 A: 100 identities, top 10% hold 40% weight; C: 200 and B: 400, top 10% hold 25% weight; equal-weight controls for all three |
| Faults | 20% Byzantine voting weight sensitivity where applicable; actual identity and weight threshold tests separately; correlated ownership, ASN and region outages; 10% membership turnover with actual stake churn |
| Network | 100–250 ms RTT, loss, jitter and asymmetric 100 Mbps ingress / 25 Mbps egress; 35 Mbps uplink sensitivity separately |
| Reference hardware | Physical Pi 5, 4 Cortex-A76 cores, 8 GB RAM, NVMe, cooling; at least three physical voting/validating Pi peers for N ≥ 50; rotate role and weight assignments |
| Resource ceilings | RSS ≤ 6.5 decimal GB, active storage ≤ 1 TB including scratch, host writes ≤ 150 TB/year at continuous declared load; control ≤ 15 Mbps each direction within total cap; 12 W DC / 15 W AC mean over 24h, 16 W peak DC at 1 s sampling |
| Workload | 250 / 1,000 / 2,000 successful complete native payments/s, plus independent hot-account, offline recipient, shared contracts, invalid submissions and recovery fixtures |
| Latency | Reference stretch P50 ~1 s irreversible Send / ~2 s spendable Receive from first Send submission; P95/P99 and failed or censored requests reported; proof acquisition and re-spend tested separately |
| Bootstrap | Reference 10M accounts / 100M historical account blocks, static target <30 min; moving tip tested separately; authenticated manifest, pending claims, contracts, roots and actual bytes published |
| Cryptography | Horizon C (classical) and Horizon Q (CRQC adversary) are different trials. No classical pass implies quantum-safe operation. |

If a primary paper assumes equal identities and at most f Byzantine identities, run that model first. A successful experiment with weighted stake does not prove the weighted adaptation; it is a distinct hypothesis. If an architecture needs a different trust or fault contract, label it separately rather than compare unlike guarantees. One cannot improve decentralization by reducing the eligible committee without recording the new concentration and membership risks.

### 3.2 Normalize outcomes, not benchmark headlines

Report offered, admitted, ordered, executed-valid, finalized, proof-verified and complete payments independently. In the reference split payment two native blocks complete one payment. The conversion is not valid for mixed workloads or automatic-credit alternatives. A paper reporting 200,000 sequenced operations/s has not established 100,000 successful Zenon payments/s. A datacenter validator and a four-core ARM64 full validator are not equivalent. A two-message-delay result begins and ends at the points defined by its theorem; end-user latency additionally includes access, batching, missing data, execution, persistence and notification. For a favorable 100–250 ms RTT, a symmetric one-way d of 50–125 ms gives 2d = 100–250 ms and 5d = 250–625 ms, not an unconditional wall-clock guarantee. The remote recipient notification difference from Paper 03 must be charged for every comparable split-payment path.

For transaction-model experiments compare equal value transferred, same finality and censorship contract, identical initial balances, pending claims and equivalent failures. No alternative receives a fictitious wire size, no signature-free scheme receives free transferable receipts, and no external rollup's amortized operations count is silently added to native L1 throughput.

## 4. A complete experimental architecture is a composition contract

Define a candidate as a tuple `K = (M, N, G, W, C, X, F, D, R, V, E)`:

| Component | Required definition |
|---|---|
| M | Membership, stake/identity authority, fault assumptions, key lifecycle and reconfiguration |
| N | Network assumptions, delivery fairness, timeout/clock semantics and progress contract |
| G | Ordering structure: linear proposal, dense/sparse DAG, or independent lanes and cuts |
| W | Canonical wire object, signatures, binding, decoding, recovery and compression |
| C | Agreement, commit/skip and delivered-prefix rules; randomness if required |
| X | Execution oracle, dependency rules, conflict handling, acknowledgment, Plasma and contracts |
| F | Finality statement, persistence, proof scope and wallet/user behavior |
| D | Dissemination, receipt and coding/availability contract |
| R | Retention, custody, repair, resource reservations and garbage collection |
| V | State commitment, canonicality, synchronization, verification profile and crash recovery |
| E | Role capacity, costs, service incentives, participation assumptions and censorship bypass |

A new mechanism can be integrated if its guarantees imply the premises of the next component, under one common admissible adversary. Different proofs may quantify over different sets: a stake quorum, a number of independent shard holders, a fixed identity committee, an eligible sampled leader set, or a set of honest authenticated channels. These are not interchangeable. A proof of order and a proof of storage may both be correct yet fail when an adapter uses an unsupported conversion between their thresholds. The release of old data can likewise break a previously valid proof or recovery rule. Composition is an engineering research problem, not a matter of assembling citations.

### 4.1 Common experimental adapters

To isolate the comparison, the primary classical trials use the following *requirements* (not selected implementations): native split-payment compatibility semantics; independently executing Pillars; executed-outcome proof rather than provisional credit; authenticated committee transitions; bounded pre-admission and durable commitments; verified state recovery and archive availability; complete payment counters; independent worker/bypass trials. Begin with the least-assumption available data delivery configuration for each source protocol, compare full/colocated replication with an external worker, and only then compare MDS-coded custody under matched guarantees. A source protocol that requires reliable broadcast, availability proofs or vote barriers must retain them; these costs are charged to the branch, not stripped to enforce a false uniformity.

For modern ordering prototypes, use a deterministic native execution adapter that first attempts to preserve the current historical acknowledgment contract. It maps agreed decisions to versioned canonical inputs and never claims that inclusion implies valid effect. If this adapter cannot implement the source protocol's guarantees without semantic change, stop that trial and name the required change. State checkpoints use a declared verification profile from RFC-05; a checkpoint is not presumed authoritative because a majority of arbitrary providers offers it. For all branches, an actual wire specification, state transition oracle, membership and storage contract must be completed before a release candidate exists. These are **complete comparison profiles in terms of obligations**, not complete executable protocols.

## 5. Competing architecture profiles

The purpose of this section is to compare coherent alternatives, not give a low-level codec the same status as a consensus algorithm. Dense, compact and sparse variants can coexist with different finality or custody mechanisms only if their proofs allow it. The IDs below are local to Paper 06, not the RFC-00 fixture names A/C/B.

### P0 — Optimized existing execution and linear Momentum control

**Profile:** Preserve the inspected historical transaction and Momentum verification model, retain its actual consensus authority and fork/confirmation contract, improve stateless verification, storage, account-local evaluation and canonical commit only where equivalent. Start with native full delivery and declared optional relay; no new DA promise is assumed. Retention and recovery must remain compatible with existing acknowledgment validity until a separately activated rule changes it. Evaluate the complete authenticated state and evidence profile; measure actual legacy confirmation and its trust/fault boundaries rather than attribute a new BFT theorem to it.

**Advantages:** Lowest semantic migration risk; establishes the actual bottleneck; benefits from client optimization even if Meta-DAG research stalls. Existing wallet and embedded contract behavior provide a valuable correctness reference. **Disadvantages:** Legacy cadence/confirmation and global ordering may limit latency; prefetch/historical import performance is not live payment performance. The existing protocol's security and resource profile may fail the desired target. **Reject or revise if:** the reference cannot meet its declared safety/verification contract, or optimization cannot meet the necessary throughput/latency. Preserve it as an oracle even if not a candidate for new consensus. This is not a recommendation to leave a known vulnerability unaddressed.

### P1 — Certified dense DAG with classical asynchronous ordering

**Profile:** Narwhal/Tusk (EuroSys 2022) as a historical reference: certified causal dissemination, worker/primary separation, explicit evidence and randomized asynchronous ordering under its source fault/network model. First test the original identity committee. A Zenon weighted adaptation and epoch transitions require separate proofs. Use source-compliant worker dissemination and certified data retention; compare co-located and Sentinel roles without weakening certification. Canonical execution follows ordered input, not an early credit path. Issue executed-state proof/checkpoints and retain dependencies under the common requirements. Explicit-hash and authenticated compact codecs are experiments on the same logical graph if decoding preserves signed identity, equivocation and certificate rules.

**Advantages:** Mature conceptual separation of dissemination/ordering and explicit availability/ancestry evidence; direct historical alignment with Kaine's rationale; reference for comparing removal of certificates. **Disadvantages:** Extra certification traffic and round latency, cryptographic CPU, dense reference cost and potentially expensive recovery. Threshold randomness and reconfiguration are nontrivial. **Reject or revise if:** source-compliant control traffic or certificate verification exceeds the physical budget even at relevant initial loads, weighted or epoch assumptions cannot be reconciled, or progress requires an unbounded retained DAG. This option need not win the latency benchmark to remain an instructive security control.

### P2 — Uncertified dense ordering, explicit and compact encodings

**Profile:** Evaluate a corrected Mysticeti-style partially synchronous commit engine, and original Mahi-Mahi as a *separate* asynchronous engine on its own dense DAG. Do not mix their commit rules in this profile. LiDO-DAG's reported liveness correction and FinWhale's repaired/push pacemaker require source-level audit before the selected Mysticeti variant is used. Both engines need actual author authentication, exact strong/weak links and valid data availability under their source rules. Test explicit hashes, then a canonical bitmap plus content binding and weak-link escape codec. Source proof hypotheses and cryptographic horizon remain explicit. Use order-then-execute finality and the common storage/verification contract; no native FastPath yet. If a correct compact codec is not available, retain the explicit representation or a different branch.

**Advantages:** Removes per-vertex quorum-signing round where the source protocol allows it; dense graph carries direct causal quorum evidence. Compact encoding can drastically reduce normal bytes without changing topology. Original Mahi-Mahi provides a distinct randomized liveness comparator; no need to assume a hybrid to test it. **Disadvantages:** Uncertified equivocation, missing-reference recovery, weak links, agreement on decode context and memory growth can offset the nominal savings. Partially synchronous variant cannot claim asynchronous termination; randomized variant adds key/coin work. **Reject or revise if:** compressed bytes fail exact logical-vertex reconstruction under skew or equivocation, or recovery tails, control growth, execution or coin costs violate the gates. The observed result may favor explicit encoding at low committee counts and compact encoding at higher counts, or favor neither.

### P3 — Leader-concentrated sparse ordering

**Profile:** Bluestreak (ePrint 2026/898, October revision) as the inspected partially synchronous sparse candidate; preserve its actual referenceability, claims, leader and pacing rules, rather than implement Paper 02's illustrative graph as if it were Bluestreak. Compare ordinary and rich leader vertices with both explicit and authenticated compact encodings. Source-compatible data transfer, bounded retrieval and safe GC remain mandatory. Independently executing Pillars order then execute native payments; finality, proof, repair and epoch changes require the same adapters. Run equal-weight source-model control, then only a separately justified weighted variant. Evaluate leader relay trees and redundant delivery as distinct configurations with measured costs and failure assumptions.

**Advantages:** Low ordinary metadata; potentially better scale under a large committee; leader-rich information may make recovery structure more explicit. **Disadvantages:** Rich leader burst serialization, context retrieval, selective withholding, referenceability and possibly delayed availability. Sparse reachability does not imply the dense next-round quorum-intersection argument used in Momentum-Mahi. The partial-synchrony model is a genuine change from randomized asynchronous termination. **Reject or revise if:** a physical Pi leader cannot sustain fair role rotation under fault and recovery; sparse proof/codec combination cannot preserve exact evidence; or waiting for rich anchors impairs inclusion. The 2026 reported benchmarks at different validator counts and hardware tiers remain distinct, not predictions for Zenon.

A sampled sparse alternative (*DAGs for the Masses*, DISC 2025 brief announcement, arXiv v4 March 2026) is a separate research subprofile, not a drop-in optimization of Bluestreak. It requires its actual randomness model, failure probability over the lifetime and stake/adversary proof. Certificate-assisted sparse research such as Clownfish is WATCH until the full primary text is inspected. Do not use the P3 leader formula to price either sampled or certificate-assisted sparse protocols.

### P4 — Multi-proposer dissemination with lane-and-cut ordering

**Profile:** Autobahn (SOSP 2024, arXiv v4) is the non-DAG ordering control. Independent lanes disseminate prefixes asynchronously; a separate partially synchronous consensus agrees on a cut. Retain source proof-of-availability voting and view-change safety; an f+1 availability proof under the source voting rules is not a final non-equivocation or executed-state certificate. Test cut agreement, fork recovery, bounded unexecuted prefix, reroute and executed-outcome evidence against the native transaction oracle. Compare colocated lane sources with separately bonded worker provision only after availability premises are restated. Recovery authenticates agreed cut and native state; no arbitrary truncation of ordered prefixes.

**Advantages:** Independent batch cadence; avoids requiring all cross-lane ancestry in the agreement graph; useful control against the assumption that the Meta-DAG must be implemented literally. **Disadvantages:** Separate cut agreement votes, view-change evidence, lane censorship/fork risk and backlog behind compact cut vectors; source model only partially synchronous for agreement. **Reject or revise if:** ordered prefix work or lane proof traffic exceeds the resource envelope, failed lane recovery blocks eligible payments, or canonical projection is not deterministic. Native transaction-layer parallelism does not imply a lane's order should directly mutate shared state.

### P5 — Momentum-Mahi v4 reconciliation

**Profile:** DeeZ's proposal at commit `e59730ae0a59ae3c62cc815de264ca5cb67e3ddd`, tree `d27c7c89bf0ca1771088f7d7dc481b408a11f3e4`. Published components: stake-weighted dense uncertified vertices; 2-delay account FastPath; 3-delay deterministic optimistic ordering; five-round coin grouping; BLS coin/QCs; Sentinel/colocated modes; deterministic Virtual Momentum; same-wave dependency execution. This is the most direct Zenon-specific integrated comparator. It is not identical to original Mahi-Mahi. In its as-published form, isolate and reproduce the open obligations in §6 before treating its fast-path or weighted DA promises as established. Do not quietly substitute the P2 or P3 model and report the repaired architecture as the original specification. A repaired branch must have its own revision, exact executable schedule and finality contract. If a guarantee cannot be proved, disable that guarantee and compare the resulting weaker profile as such.

**Advantages:** Directly aims to leverage the account-chain/shared-contract split and retain a Momentum interface; same-wave execution and early user effects could reduce the full payment path. **Disadvantages:** The greatest seam and composition work in this comparison: ordered-prefix progress, weighted randomness, execution persistence, proof transfer, state-root and acknowledgment versioning, custody, epoch and resource migration. The aggressive raw throughput claims are not Pi measurements. **Reject or revise if:** the exact promised finality or retrieval contract admits a counterexample, or necessary repairs erase the latency/economic advantage. Do not transfer a flaw in this community composition to the original underlying research.

### P6 — Adaptive hybrid ordering as a separate research branch

**Profile:** Steelhead (September 2026 v2 preprint) studies interleaving partially synchronous and asynchronous commit rules on a shared DAG using agreed evidence to adapt the balance. Its source assumptions, slot scheduling and reported Lean proofs must be verified at the actual revision. Compare against source pure-mode controls (P2) and the fixed hybrid comparator (P5), initially with order-then-execute semantics and no native early spendability claim. The source DAG and randomness conditions are retained; a weighted version or sparse graph adaptation requires a new argument. The finality, availability and resource contracts are unchanged in scope. Report transitions and maintenance of the delivered prefix, not merely fast individual commits. 

**Advantages:** Targets the engineering problem of achieving favorable healthy-network latency while retaining asynchronous progress during disruption; adaptive assignment may avoid unnecessary coin work or prefix stalls in some regimes. **Disadvantages:** More control-state and proof composition than pure modes, possible oscillation, randomness/key-management overhead, and lack of independently reproduced proof or hardware results here. **Reject or revise if:** a reachable schedule fails agreed adaptation or prefix liveness; the scheme's assumptions cannot be translated safely to Zenon; or switching overhead erases practical gain. Steelhead's existence is not evidence that a fixed hybrid necessarily fails in the same way, nor a repair by renaming Momentum-Mahi.

### 5.1 Comparison at a glance

| Profile | Healthy-network opportunity | Disruption contract to establish | Evidence/cost concentration | Migration delta | First discriminating test |
|---|---|---|---|---|---|
| P0 | Optimize existing path | Actual legacy assumptions | Existing roles / single canonical writer | Lowest for compatible changes | Profile full live verification + writes |
| P1 | Worker batching and virtual ordering | Source asynchronous ordering | Explicit certificates, workers, dense evidence | New ordering adapter | Full source-compliant control and cert CPU |
| P2 | Low-latency uncertified ordering | Partial sync OR pure async, not interchangeable | Dense references, compact recovery, coin if used | New ordering adapter | Symmetric codec and valid DAG reconstruction |
| P3 | Small ordinary vertices | Partial sync source; other variants separate | Rich leaders, pull/relay recovery | New ordering adapter | Residential leader peak / tail and fault placement |
| P4 | Independent lanes/cut pipeline | Partial sync agreement; lane recovery | Lane proofs, cut votes and bounded prefixes | New ordering adapter | Stalled/forked lane and execution backlog |
| P5 | Native fast path plus same-wave execution | Proposed hybrid async/optimistic composition | Strong links, coin, custody, projection, early locks | Large, versioned semantics | Fully reachable finality / skip / DA traces |
| P6 | Adaptive healthy vs disrupted ordering | Source hybrid proof and agreed adaptation | Schedule state, coin, proof + recovery | New ordering plus adaptation | Prefix progress under repeated network shifts |

These profiles span distinct choices at the timing, topology, and finality axes. None passes the full stack simply because one column is favorable. P0 is a reference, not assumed to satisfy the new BFT target. All six prospective profiles have incomplete implementation contracts for Zenon. Primary protocol implementations can be measured in isolation without representing a candidate Zenon architecture as implemented.

## 6. Momentum-Mahi: the binding obligations at the center of convergence

The proposal is important enough to be tested precisely, not dismissed on general grounds. Papers 02–05 recorded several independent issues. Their evidence grades matter.

| ID | Obligation and evidence level | Necessary resolution |
|---|---|---|
| MM-01 | Paper 03 §8.1 conditional projection trace: certified block S may lose to earlier-sorted S′ for the same account height if both enter an uncommitted cut. The published proof establishes ancestry, not precedence or successful execution. A complete reachable hybrid trace is outstanding. | Prove certification requires validity, dependency closure and durable locks; define certificate precedence independent of local observation, or withdraw persistent FastPath claim. Construct full slot/worker/cut schedules. |
| MM-02 | Paper 04 §10.1 written skip predicate quantifies over known candidates; empty local set makes literal universal test vacuous. Specification gap, not a demonstrated deployment exploit. | Require explicit slot-level negative evidence covering possible unknown/equivocating candidates. Establish agreement with direct/indirect/coin decisions. |
| MM-03 | Paper 04 §10.1 indirect decision offset and five-round grouping vs original overlapping Mahi-Mahi waves. Proof-transfer obligation, not established attack. | Prove common decided prefix, including delayed earlier slots, exact maturity offsets, and positive conditional chance of eventual output under the same scheduler. |
| MM-04 | Papers 04 §9 and 05 §4 weighted quorum/count mismatch. Concrete countermodel to unqualified inference using weights (70,10,10,10), not a proof every real distribution is impossible. | Define share and shard assignment, admissible fault sets, unpredictability, threshold reconstruction and surviving distinct indices; test skew and churn. |
| MM-05 | Paper 05 §11 summary-to-batch binding and colocated/external retrieval. A vertex may carry sufficient apparent summary evidence without the correct executable bytes unless exact receipt and summary binding is checked. | Verify canonical summary derivation, hash/codeword consistency, retrieval and retention through execution and checkpoint replacement. |
| MM-06 | Papers 03–04 epoch key/lock continuity and local clock guards. New committee, old coin key and delayed fast proof need one compatible adversary. | Domain-separate votes, define safe reconfiguration and old-key lifetime, authenticate state and obligations, make invalidity vs retry deterministic. |
| MM-07 | RFC-04/05 same-wave dependencies, commitment and historical validation. Changing acknowledged-state semantics can alter valid outcomes. | Joint versioned annex, differential execution, state-root/patch semantics, authenticated pending claims, atomic durability and mixed-version gates. |
| MM-08 | RFC-02/03/05 resource and recovery accounting. High throughput with unavailable data, oversized retained history or unbounded control DAG is not acceptable. | Bound all three progress horizons, enforce credit lifecycle and verify replacement equivalence; prove recovery-safe GC and measure all roles. |

A helpful distinction: MM-01 is a counterexample to the *inference* that causal inclusion forces canonical execution inclusion. The actual source scheduler could prevent the constructed cut; if so, that prevention is part of the proof. MM-04 is a counterexample to replacing identity count with stake weight without the missing distribution constraints. The others are explicit specification and integration obligations. None is reported here as a reproduced exploit on mainnet or testnet.

### 6.1 What would justify adopting native early finality?

Keep early execution off the compatibility path until the ordered baseline works. The restricted path must state exactly which balance, predecessor, claim, acknowledged state and Plasma conditions are locked, what is reserved before promising success, how conflicting votes are excluded, how a recipient obtains the proof, how ordered execution respects the durable promise and how every epoch carries the obligation. A lock that cannot be recovered by a restarted validator is not durable. An early proof that the wallet cannot independently verify is not sovereign proof. A finalized Send whose Receive cannot be executed is not a completed payment.

Mysticeti-FPC provides a useful precedent for owned-state processing, including the paper's epoch-transition distinction between execution and persistence. FinWhale's fast path instead accelerates general agreement and imposes stronger fast-path participation. Lemonshark (NSDI 2026) explores early outcomes on certified Bullshark with its sharded transaction classification and reliable-broadcast premise. These are **three different branches**. None is an implementation recipe for native account-chain early finality. Compare each against common F01–F12 gates. A safer first experiment is a faster order-then-execute branch that makes no early irreversible assertion, followed by a restricted certified-effect experiment if the measured user benefit is worth the complexity.

## 7. The 2026 research frontier, organized by engineering benefit

The reader should not have to recognize protocol names to understand why an alternative matters. This table consolidates the findings of Papers 01–05. Reading grades are inherited; no performance claim or security theorem is upgraded merely by inclusion in this synthesis.

| Engineering decision | Relevant literature | Potential gain | Price or limit | Status for Zenon |
|---|---|---|---|---|
| Separate dissemination from ordering | Narwhal/Tusk (2022), Autobahn (2024) | Parallel batch transport and fewer ordering stalls | Availability proofs, relay load, backlog | Core P1/P4 comparators |
| Remove per-vertex certification | Cordial Miners, Mysticeti (NDSS 2025), Mahi-Mahi (ICDCS 2025 lineage) | Lower coordination latency and signature traffic | Need causal vote, equivocation and progress evidence | Core P2 comparators |
| Compress dense evidence | Paper 02's bitmap + content-binding model | Smaller common-case parent records without reducing logical reachability | Canonical context, escapes, misses, responder egress | MODEL; implement and falsify first |
| Sparse ancestry | *DAGs for the Masses* v4 (2026), Bluestreak (Oct 2026) | Less ordinary metadata | Sampling proof or rich-leader bottleneck; source-model limits | P3 research; not one protocol |
| Alternative sparse certificates and transport | Clownfish (Jun 2026), Starfish (Nov 2026 revision) | Candidate evidence and dissemination improvements | Exact proof, traffic and live recovery not re-audited | WATCH |
| Faster agreement | FinWhale (DISC 2026); Shoal/Shoal++ | Lower favorable ordering latency | Participation, consistency, pacemaker and slow path conditions | P2 variant; F09 |
| Faster owned-state outcome | Mysticeti-FPC, FastPay, Sui Lutris | Avoid unnecessary total ordering or receiver authorization | Epoch persistence, different transaction model | Separate semantics experiments; F01–F12 |
| Early outcomes from ordered DAG evidence | Lemonshark (NSDI 2026) | Earlier valid outcomes | Certified Bullshark and sharded classification premise | PRIMARY, not a plug-in |
| Asynchronous/hybrid progress | Original Mahi-Mahi; Steelhead v2 (Sep 2026) | Randomized progress, adaptive timing | Key setup, common coin, agreed prefix and adaptation | P2/P6 |
| More flexible growth or leadership | MANTA (Oct 2026), Barnacle (Sep 2026), Tuna, Octopus | Alternative latency and scheduling behavior | Full-text mechanisms and model comparisons outstanding | WATCH; no ranking |
| Formal consensus composition | Dugong (Nov 2026), LiDO-DAG (IEEE S&P 2026) | More precise proof boundaries and counterexamples | Weighted membership, ledger effects and implementation refinement are extra work | Dugong PRIMARY; LiDO-DAG reading gate remains |
| Bounded adversarial progress | Lifefin v4 (Dec 1 2026) | ACS-based recovery from uncommitted DAG growth in studied model | Extra recovery state/traffic, eligibility, safety and output refinement | PRIMARY; RFC-03 composition outstanding |
| Better common randomness/setup | Quadratic ADKG, Subcubic Coin Tossing (DISC 2026); PODC 2026 results | Potentially reduce setup or communication cost | Exact model, adaptive security, weighted/PQ assumptions | WATCH; not presumed compatible |
| Cheaper signature-free ordering | Vantage; *Optimal Signature-Free Consensus Made Simple* (Nov 30 2026) | Less transferable signature work internally | MAC/channel assumptions, portable state proofs, PQ scope | WATCH/limited PRIMARY; separate profile only after full source audit |
| Elastic dispersal and repair | eAVID v2, low-complexity AVID (SPAA 2026) | Lower retention or recovery cost | Safe discard condition, peak writes, repair, quorum model | eAVID BASELINE; AVID PRIMARY selected passages |
| Transparent encoding/sampling | ZODA, DEEP-FRIDA (May 2026), FoldDAS (Nov 28), collective DAS with locally testable codes (Nov 29) | Lower proof, commitment or encoding burden depending on scheme | Sampling/serving bytes, soundness, actual reconstruction, ARM64 cost | Inspect exact premise and parameters; A04–A09 |
| Negative coding result | Shoup, *Plotkin Attacks!* (Nov 2026 revision) | Avoid random-erasure assumptions for Byzantine-selected fragments | Precise code/attack domain and full proof reading | WATCH; MDS control first |
| Historical retention and recovery | Decentralized Data Archival (ITCS 2026), RFC-05 succinct verification candidates | Reduced mandatory local history, independently checked bootstrap | Canonicality, state completeness, prover and archive independence | Archival WATCH; RFC-05 gates remain open |

A coherent comparison might use an older consensus protocol, an improved codec and a newer data-retention method. Its merit depends on the verified contracts, not on how many recent papers it incorporates. For example, one may test eAVID retention on a source-compatible dispersal protocol without altering its ordering rule; however, pruning may remove ancestors or bytes required by that rule. A separate proof is then necessary. The same caution applies to installing Lifefin recovery on an engine whose fast path has outstanding locks. The recovery action must respect every prior promise, not just finalize a new subset.

### 7.1 Choose the decision before the mechanism

```mermaid
flowchart TD
    Q[Measured bottleneck or unmet guarantee] --> B{What fails?}
    B -->|Control bytes| C[Codec and topology comparison]
    B -->|Healthy finality| F[Agreement acceleration vs restricted effect]
    B -->|Network instability| A[Pure async vs adaptive hybrid]
    B -->|Data recovery or retention| D[Replicated vs verifiable coded custody]
    B -->|Execution or state writes| X[Account-local evaluation / storage / commitment]
    B -->|Client verification| V[Executed receipt / authenticated checkpoint]
    C --> T[Same security, semantics and resource test]
    F --> T
    A --> T
    D --> T
    X --> T
    V --> T
    T --> R{Strict benefit with all required gates?}
    R -->|No or unknown| N[Retain control or redesign]
    R -->|Yes| S[Independent review and integrated qualification]
```

*Figure 2. Decision procedure. Optimizing a component is not itself architectural qualification.*

## 8. Unified physical accounting: when an apparent win disappears

### 8.1 Bandwidth conservation and sensitivity

Reuse Paper 02 §7's intentionally illustrative models, not actual protocol manifests. For n authors at r vertices/s per author, with one full copy per other author, mean object size M gives framed one-direction rate `B = h × 8r(n−1)M/10^6` Mbps. Here `H0 = 160 B`, `h = 1.15`, `q = floor(2n/3)+1`, weak links w in addition to strong references. For sparse ordinary objects `MO = H0+96`; rich leader `ML = MO+32n`, or `MLC = MO+an+ceil(n/8)+32` for a-byte age and authenticated binding, with the Paper 02 out-of-range escape and context-resolution conditions. Exactly one rich leader per round; rotating mean `( (n−1)MO + ML )/n`. Dense explicit `MD = H0+32(q+w)`; compact `MC = H0+ceil(n/8)+32+32w`. These are simplified source-independent encodings. They exclude additional votes, coding certificates, loss, per-miss payloads and protocol-specific headers. A separate format is needed for sampled sparse, actual Bluestreak, certified dense, and lane/cut messages. The model is not a claim that any one such protocol implements these formats.

At 400 equal-weight authors, r = 4 Hz, w = 0 or 4, the following rounded framed control rates apply in the zero-miss scenario. With 2,000 complete payments/s, 345 B/block × 4,000 blocks/s gives one full framed payload stream of 12.696 Mbps. The control cap of 15 Mbps is included in 25 Mbps egress, not additive to it.

| Illustrative codec | Framed control Mbps/direction | Egress residual with 0 outgoing payload copies | With 1 outgoing payload copy | With 2 outgoing payload copies |
|---|---:|---:|---:|---:|
| Dense explicit, w=0 | 127.803 | -102.803 | -115.499 | -128.195 |
| Dense compact, w=0 | 3.553 | 21.447 | 8.751 | -3.945 |
| Dense compact, w=4 | 5.433 | 19.567 | 6.871 | -5.825 |
| Sparse explicit rich leader | 4.229 | 20.771 | 8.075 | -4.621 |
| Sparse compact rich leader, a=1 | 3.777 | 21.223 | 8.527 | -4.169 |

*Table 2. Conditional long-run rates, not peak capacities. Every full validator still receives a payload stream to execute independently; zero outgoing copies implies separate provisioned delivery/serving infrastructure. That infrastructure must preserve censorship resistance, availability and economics. Residual is after only the terms shown, not a new allocation to another service. A negative residual is a hard failure under these assumptions; a positive one is necessary but insufficient.*

At w=0, the nominal compact dense mean is lower than compact sparse, but the gap is only about 0.224 Mbps. Additional older-round references or context repair can reverse it. At a=1 the illustrative rich leader sends 399 × 738 B before framing; its serialization takes roughly 108 ms on an otherwise idle 25 Mbps link, but the full outgoing payload stream reduces available rate to 12.304 Mbps and extends this to roughly 220 ms before any other control work. For a=4, the corresponding peak exceeds one 250 ms round interval even on an idle framed uplink. These leadership peaks and compact-dense responder bursts are separate from long-run means. A realistic model schedules traffic and records backlog rather than allocating the same residual bandwidth to every process simultaneously. At r=4 the simple explicit dense model even exceeds the total 100 Mbps ingress before payloads. Lower cadence or a different transport/representation may change that conclusion. No topology is disqualified by a codec it does not require.

### 8.2 What a light wallet does to the residual budget

Paper 03 §10.2 gives a conditional amortized certificate plus two Merkle inclusion paths of 450.92 B/payment for a wallet-verifiable batch receipt. At 2,000 payments/s, a serving endpoint that handles one such proof per payment has 8.296928 Mbps framed egress. The model assumes amortized certificate delivery, not independent cold wallet fetches, and a receipt with the required executed-state semantics. Full validators holding the batch need not fetch each inclusion path. On the compact dense w=0 example with one outgoing full payload stream, serving that proof workload leaves only 0.454 Mbps for all other egress; with four weak links the residual is negative. On the sparse compact example it leaves about 0.230 Mbps. These are **co-location sensitivity cases**, not a requirement that every validator serve all wallets. They illustrate why light-client efficiency must include the cost of the proof producer and provider, and why a highly specialized proof-serving tier is an economic and trust-model choice.

### 8.3 Coin share and certificate traffic

Paper 04's conditional 96 B BLS share model, one broadcast per participant per k rounds, r=4, n=400, produces 0.3523968 Mbps framed per node at k=4. A greater frequency increases the rate; DKG and invalid-share verification are separate. This is not the source protocol's actual total traffic, and the share model must not double-count bytes already in a vertex manifest. A hypothetical independent stream added to the w=0 compact dense + payload + receipt case leaves only ~0.101 Mbps (0.1013408 Mbps using unrounded inputs). The same independent stream added to the sparse compact case leaves a deficit. Coin share compression, selective collection or batching may reduce costs but change evidence, latency and fault assumptions. Neither MAC-based communication nor threshold aggregation establishes a portable receipt by itself.

### 8.4 Payload floor and the post-quantum boundary

RFC-02 and Paper 05 §13 give a full reference block with replacement of only the 64 B classical signature. The table charges one payload copy, 2 blocks/payment, h=1.15. The Q rows deliberately exclude public-key growth, certificate/coin traffic, recovery and other overhead.

| Witness assumption | Bytes/block | 250 pay/s framed | 1,000 pay/s framed | 2,000 pay/s framed |
|---|---:|---:|---:|---:|
| Classical reference | 345 | 1.587 | 6.348 | 12.696 |
| ML-DSA-44 replacement | 2,701 | 12.425 | 49.698 | 99.397 |
| ML-DSA-65 replacement | 3,590 | 16.514 | 66.056 | 132.112 |

At 2,000 pay/s the 65 replacement alone exceeds the 100 Mbps ingress cap. The 44 replacement leaves 0.6032 Mbps, far below the full 15 Mbps control allowance. Neither result is a proof that all Q architectures are infeasible. A different authenticated transaction representation, witness/verification strategy or lower workload may change the bound. A classical BLS coin is not a solution to the Q-horizon liveness requirement: a CRQC threatens unpredictability/unforgeability as well as ordinary signatures. A separate quantum-safe coin is needed for a corresponding asynchronous guarantee; a partial-synchrony fallback is a different liveness contract, not a proof of the same one. Hash-based DA and a transparent state proof do not repair broken authority or historical anchors. Evaluate authorization, commitment parameters, setup, coins, quorum evidence, checkpoints and upgrade signatures end to end. No Q candidate is accepted by a Horizon C experiment.

### 8.5 Storage and execution — independent walls

At 4,000 blocks/s × 345 B, raw history grows 119.232 GB/day or 43.51968 TB per 365-day year. One decimal TB fits about 8.39 days of raw blocks alone. The 150 TB/year host-write budget corresponds to 1,189.12 B per block at continuous stretch load, including all attributable writes. An implementation persisting blocks twice and amplifying state updates may exhaust it; authenticated tree logical writes are not necessarily device host writes. Measure actual SMART deltas and delayed compaction, not theoretical SSD rating. A design which keeps unbounded spendable pending claims or active accounts has not solved persistent state growth by deleting old history. Admission/state-growth meters must preserve valid future rights under the adopted protocol.

For arrival λ=4,000 account blocks/s and 1,000 blocks per wave, a stage of service time S has utilization ρ=λS/1000. At the RFC-00 target ρ≤0.75, S≤187.5 ms. This is a per-stage sensitivity for a serial bottleneck, not a sum of independent CPU budgets or a proof of queue stability. Real shared CPU/IO, burst arrivals, conflicts, and proof generation change the distribution. If the measured executing stage serves 2,500 complete pay/s after an outage with 2,000 pay/s new input, 10 minutes of admitted 2,000 pay/s backlog (1.2 million payments) requires 40 minutes of drain under constant rates. If no headroom remains, catch-up never completes in that model. Backpressure and separately bounded control retention are not optional. Do not promise to admit this much work during every stall; RFC-03's credits must cap outstanding obligations.

## 9. Sentinel and archival integration: architecture rather than subsidy

### 9.1 Three data-plane choices across the same ordering engines

| Data-plane experiment | Benefit | Principal constraint | Decision rule |
|---|---|---|---|
| D0 source-compliant full delivery / colocated workers | Simplest full-execution availability control; no extra independent service quorum by default | Repeated payload delivery and correlated resources | First measure whether a minimal worker arrangement suffices at initial load |
| D1 external replicated Sentinel workers | Separate heavy transport from voting and allow dedicated service | Independent operators, admission fairness, real delivery receipts and bounded bypass | Retain only if role costs and failure tolerance beat D0 under matched guarantees |
| D2 external verifiable coded custody, MDS control | Reduce stored redundancy per custodian; improve reconstructability under declared faults | Distinct share count, code consistency, repair, full executor delivery and peak scratch | Require A01–A12 and RFC-02 invariant before dropping replication or shrinking reservations |

D0 does not mean every protocol may omit certification; source-required reliable broadcast or custody attestations still apply. D2 is not a license for independently validating Pillars to sample rather than execute. eAVID's conditional post-dispersal savings require its actual discard and availability premise. FoldDAS, DEEP-FRIDA, locally testable collective DAS and ZODA compare different proof/sampling costs; none eliminates the need to retrieve executable data or durable replacement. Sampled assurance must explicitly state the adversary, probability per event, collective extraction and lifetime soundness; it cannot substitute for guaranteed reconstruction of a specific ordered native batch unless that implication is proved.

The weighted example (70,10,10,10) illustrates the distinct-shard issue: 70 stake units can form a supermajority under the standard strict two-thirds threshold for total weight 100, while representing a single custodian. A rule expecting k≥2 distinct shares cannot derive them from that stake threshold alone. The same class of mismatch affects threshold coins but the required cryptographic property is different. Neither assigning a share per identity nor increasing the bond automatically establishes the required cardinality after faults. RFC-02's generalized invariant must quantify over all admissible fault sets and surviving unique fragment indices under the actual assignment and retained receipts. Explicitly include common operators and correlated regions.

### 9.2 Economic feasibility and degraded service

At the reference 400-full-validator workload one stream per recipient corresponds to 5.0784 Gbps aggregate ingress, counting delivered copies once. If 100 workers provided all of that traffic equally, mean worker delivery would be 50.784 Mbps before extra coding/repair/redundancy; it is not a measured maximum or marginal cost. A worker with two links to the same failed provider is not independent. With total monthly demand Dagg TB, emissions Epool USD, marginal transit cTB and fixed cost Cbase, Paper 05 and RFC-02's simplified model is `profit=(Epool−cTB×Dagg)/Ns−Cbase`. A strict variable-cost deficit worsens per remaining operator as Ns falls; at equality fixed costs remain unpaid at all counts. Even positive surplus may imply a break-even count below the security minimum. Actual tariffs, load variation, capital, collateral, repair and operator entry/exit require separate evaluation; no token-price forecast is made.

At 25 pay/s, a direct single-origin degraded broadcast to 199 or 399 recipients requires 31.58 or 63.32 Mbps framed, violating the reference 25 Mbps uplink. Degraded service must have its own bounded dissemination topology, workload, recovery and inclusion contract. Bypass cannot be just a user reaching an honest node: require admitted eligibility, proposer obligation and progress under the chosen consensus. Recovery cannot discard ordered unavailable data or weaken execution checks. RFC-03's control growth limits apply even at zero payload load, as Lifefin's attack surface shows. A bounded recovery protocol and safe stop rule are a requirement for every stack.

## 10. The execution, retention and sovereign verification contract

An ordering profile should not be chosen before understanding whether the existing client or state layout is the bottleneck. RFC-04's conservative account-local parallel evaluation hypothesis leaves a single canonical writer and preserves historical acknowledgment and embedded contract rules; it is not a generic EVM speculation engine. First establish differential replay against the pinned Go v1 source and an independently pinned second implementation where available. Capture exact invalid outcome, patch hash, mailbox, descendant, Plasma, epoch, spork and ordering behavior. New same-Momentum semantics require a separate versioned serial reference and equivalence proof, including failed dependencies and deterministic tie-breaks. Prefer measured bottleneck removal to a new execution architecture for its own sake.

RFC-03 §4.1 distinguishes three progress horizons: control-plane rounds (independently bounded coordination and recovery), ordered payload (throttled by availability credits and queue depth), and executed state (canonical execution and recoverable checkpoint sealing). Faster ordering cannot license credit reclamation ahead of the authenticated recoverable-replacement frontier. Admission bounds include uncommitted control vertices, queued bytes, CPU, outstanding certified dependencies, persistent state growth, and recovery work. Garbage collection must preserve safety evidence, not simply remove objects older than a wall-clock window. Retention depends on live readers, historical acknowledgment and witnesses, snapshots, outstanding promises and replay. A locally expensive but otherwise valid block cannot be declared canonically invalid solely because one node ran out of memory; apply the defined canonical admission/rejection boundary and safe suspension instead.

RFC-05 separates canonical history from validity of a supplied state. A valid state transition proof on a noncanonical history does not establish the canonical chain. A checkpoint that binds an incomplete validation state cannot replace the original data; equivalence must include the pending Send set, consumed claims, contracts, authority and required historical context. A new or restarting node needs explicit membership, checkpoint and key-compromise assumptions and verified importer, not just a state root. An authenticated snapshot may enable full independent validation *from the declared trust base*, while proof-only verification and replay from genesis are separately named profiles. Proof production and serving cannot be treated as zero-cost; delayed proof providers and compromised old keys must not silently change the trusted frontier. If using signature-free consensus, specify the exact portable certificate or checkpoint, its signer authority or validity/canonicality proof, maximum proof age and fail-closed boundary. Distinguish source protocol safety among current members from a wallet's independent ability to verify old decisions.

### 10.1 Bootstrap arithmetic and live-tip qualification

At 100 Mbps, an ideal 30-minute download transfers 22.5 GB decimal, or 20.25 GB at 90 Mbps usable throughput, before proof checking, decompression, state installation and readiness. Consider a conditional 10 GB snapshot at 90 Mbps plus 300 s nonoverlapping verification/installation: 888.89+300=1,188.89 s (~19.81 min). At 2,000 pay/s during that time, the tip advances by ~2.378 million complete payments (simplified uniform workload). A replay stage at 2,500 pay/s with the same new load drains the backlog in ~4,755.56 s (~79.26 min), for ~99.07 min combined, excluding contention or further latency. The 79.26-minute drain assumes sustained execution of 2,500 pay/s (5,000 account blocks/s), 25% above the 4,000 blocks/s continuous stretch workload, while the node also receives and buffers the live 4,000 blocks/s stream. This is unmeasured service capacity, not a Raspberry Pi 5 performance claim. At unchanged attributable host writes per block and the full stretch write-rate allowance, the execution rate alone would correspond to 187.5 TB/year if sustained continuously, versus the 150 TB/year envelope; concurrent buffering, compaction, CPU and thermal demand must also be measured. A transient excursion is not itself an annual-endurance violation, but the sustained catch-up rate cannot be presumed feasible. Authenticated delta snapshots or lower steady-state input may therefore be necessary for practical live-tip convergence. Static <30 min does not establish live <30 min. The actual RFC-05 fixture has a prescribed 10M accounts and 100M historical blocks; this 10 GB size is a sensitivity, not a measured fixture or proposed shrinkage. Authenticated delta snapshots or pipelining may improve catch-up but must demonstrate equivalence, completeness and shared resource bounds. When proof generation or archive retrieval is unavailable, explicitly report which verification profile can still progress and what is trusted.

## 11. Choosing how much of the block-lattice to change

Paper 03 evaluated split Send/Receive, sponsored or batched receiving, automatic account credit and owned-object alternatives. The following research order is not a declaration that the existing transaction layer is optimal.

| Representation | Engineering gain | Cost / hazard | When worth investigating |
|---|---|---|---|
| Existing split Send/Receive, compatible | Independently owned chains, explicit claims and minimal migration | Two native blocks, remote wallet round trip, pending-claim stock | Reference across every ordering choice |
| Split with explicit batched/sponsored Receive | Potentially reduce user delay/overhead | Authorization, fee/Plasma attribution, replay and duplicate claims | If measured recipient overhead dominates and claim semantics can be preserved |
| Same-Momentum dependency execution | Reduce mandatory inter-Momentum wait | Versioned dependency, validation and persistence changes; contract interactions | Only after compatibility path and new serial oracle pass F02–F06 |
| Automatic credit / atomic transfer | Offline recipient need not author separate Receive; fewer stages possible | Shared balance mutation, concurrency, new state/migration and proof rules | If equivalent end-to-end outcome demonstrably improves accessibility |
| Owned-object model | Fine-grained conflict domains | Object lifecycle, fragmentation, migration and shared-object paths | If benefits survive realistic workloads and preservation of user rights |

A change that achieves lower transaction latency by changing what the word payment means is not a fair benchmark. Conversely, a faithful compatibility baseline that misses the desired targets is not automatically entitled to remain the final design. Measure both the cost of preserving semantics and the cost of a justified migration. Project Zeno's execution domains and Bitcoin anchoring are separate functions: L1 consensus may order and settle commitments to externally executed work, but domain operation throughput, proving/DA costs, forced exits and bridge custody assumptions are distinct. No native performance comparison uses rollup operations as completed L1 payments, and no faster finality makes a separate Bitcoin custody mechanism trustless by itself.

## 12. A decision framework that does not manufacture a winner

First apply hard feasibility gates: a precisely stated admissible model; agreement and application safety; independent verification from declared trust base; recoverability; boundedness; compatible versioning; measured resource/economic constraints. Reject a branch for a demonstrated incompatible guarantee or failed target under stated conditions. Mark it **UNKNOWN** if proof or measurement is missing. UNKNOWN is not a pass and not a proved failure. Keep different liveness/trust models in different comparison classes. For candidates that pass the same gates, use a Pareto comparison: lower P50/P95/P99 latency, higher sustained goodput, smaller peak resource/recovery demand, lower total recurring cost and less provider concentration; disclose trade-offs rather than add subjective scores. A strict dominance assertion requires all selected dimensions and matched security, semantics and hardware, not one impressive benchmark.

| If the observed problem is… | Prioritize this experiment | Do not infer… |
|---|---|---|
| CPU/storage bottleneck in the current client | P0 compatibility optimization, RFC-04/05 | That a different consensus fixes execution |
| Large dense control traffic | P2 explicit vs authenticated compact, P3 rich-leader variants | That density alone determines traffic |
| Long healthy-network ordering | Corrected P2 partial sync / FinWhale comparison, P4 | That ordering latency equals spendability |
| Poor progress under disruption | P2 pure async, P6 adaptive; compare P5 | That randomization guarantees progress during permanent partition |
| Native credit still slow after ordering improves | Restricted-effect and versioned execution tests, P5 after repairs | That a certified summary is a final balance |
| Delivery/retention dominates | D0/D1/D2 and eAVID/ZODA/other qualified research | That reducing one custodian's disk reduces total operator cost |
| Cannot verify or recover affordably | RFC-05 authenticated state/replay, wallet proof contract | That a root or proof establishes canonicality alone |
| Q workload exceeds limits | Separate lower-load Q experiment and new authentication research | That classical signatures/coins or hash-based DA establish Q safety |

### 12.1 What we can say now, and what remains unknown

The model supports several useful *negative* results: two outgoing full classical payload copies already exceed the 25 Mbps link at stretch load; the ML-DSA-65 full-block sensitivity exceeds 100 Mbps before additional overhead; unbounded history is incompatible with a fixed 1 TB active-storage cap under sustained positive load; and stake weight is not identity cardinality. These statements are conditional or mathematical, not architectural verdicts. Compact dense vs sparse is genuinely open because header representation, skew, recovery and fanout determine the crossover. P0–P6 all lack integrated evidence against the same testbed and acceptance contract. The most rational research priority is to reduce uncertainty with common tests, not to select a winner based on familiarity or novelty.

The preferred **research sequence**, not deployment decision, is to establish the common compatibility oracle and measurements (P0), run matched classical order-only P1–P4 comparisons, examine the P5 obligations and P6 timing composition on their exact models, then pursue restricted-effect execution if the user-visible benefit warrants it. Test availability modes in parallel against a fixed ordered workload so their effect can be isolated. This permits independent contributors to improve one module without being required to accept a wholesale architectural rewrite. It also allows an earlier positive result to survive rejection of a later speculative component. P5 and P6 remain comparative research branches (an existing community proposal and a 2026 literature comparator, respectively); this is not authorization to open a custom hybrid. RFC-01 §9.1 permits custom hybrid escalation only after **each** of Narwhal–Tusk, Bluestreak and Autobahn has a demonstrated INV-01–INV-05 constitutional failure or an independently reproduced failure of required weighted Regime A or physical-in-the-loop Regime C within the declared reasonable tuning range. Record remediation attempts; missing evidence, a toy encoding failure or Regime B failure alone is insufficient. Any escalated hybrid must satisfy a new composition proof, resource model and the same gates, including INV-06–INV-08. Production integration remains a separate review, not a consequence of comparative research.

## 13. Converged experimental charter

The preceding D01–D10, F01–F12, C01–C12, A01–A12 and RFC-00–05 gates are inherited in full; the following J01–J14 are integration checkpoints, not replacements or automatic closure of individual gates. Report NOT RUN, PASS, FAIL or NOT APPLICABLE with justification and source evidence; separate model assertions, formal proof obligations, fault-injection outcomes, physical measurements and economic sensitivities. A passed finite trace set is not a theorem. A failed beyond-model stress test does not refute a theorem within its assumptions.

| Gate | Method / required output | Stop condition or discriminating observation | Inherited gates |
|---|---|---|---|
| J01 — Compatibility oracle | Pin historical schedule, Go source, independent client, reference traces, roots, errors, pending claims and contracts | Replay divergence blocks performance claims | F03/04/11, RFC-04 E gates, RFC-05 S04/12 |
| J02 — Resource baseline | Physical Pi live profiling, cryptography, DB, VM, canonical writer, proof serving; 24h with compaction drain | Cannot identify measured bottleneck or exceeds cap without disclosure | D09, F10, RFC-00/03/04 |
| J03 — Wire and topology | Equal workload/source assumptions, exact manifest; dense/compact/sparse, skew, miss bursts, role rotation, lane/cut separately | Invalid decoding, unbounded context recovery, physical rate/peak failure | D01–D07, D09 |
| J04 — Timing and prefix | Pure partial/async, fixed/adaptive; deliberate delayed candidates, selective leader withholding, partition/rejoin, changing delay | Conflicting decisions or liveness failure within stated model; prefix not merely individual commits | C01–C05, C12 |
| J05 — Authority and randomness | Weight/identity fixtures, invalid/withheld shares, DKG, threshold, coin unpredictability, membership and epoch keys | Unsupported fault-model conversion or unsafe epoch/coin rule | C06/07, D08, A02 |
| J06 — Application refinement | Full hybrid slot traces, conditional projection falsifier, exact locks, valid/rejected Send/Receive, contract effects | Final promise lost, invalid value or nondeterministic state | F01–F06, C10, MM-01–03 |
| J07 — Data binding and delivery | Batch mismatch, malformed codeword, receipt, distinct-index attack, optional/external workers | Wrong payload accepted or ordered data unreconstructable in model | A01–A04, MM-04/05 |
| J08 — Retention and finite progress | Uncommitted control growth, reservations/expiry, recovery-priority isolation, prune/repair, readers, authenticated replacement | Promise discarded or resource cap violated; no fair admitted progress | A05–A10, C08/09, RFC-03, RFC-05 S07/10 |
| J09 — Membership and migration | 10% churn, retiring-key compromise, lagging peers, power loss, mixed software/sporks | Lost certified batch, conflicting state, ambiguous authority or unsafe downgrade | F06/11, C07/09, A09, RFC-05 S06/08/16 |
| J10 — Client semantics and proof | Independently verify outcomes and re-spend from cold/warm clients, offline receipt, proof backlog, stale state | False final-spendable result or unjustified trust change; receipt budget failure | F07/08/12, RFC-05 S13/18 |
| J11 — Bootstrap and archival | Static prescribed fixture + moving tip, forged/withheld snapshot, bad chunk, interrupted import, concurrent live workload | Incomplete/canonicality failure or unreported latency/resource miss | A11, RFC-05 S01–S15 |
| J12 — Economics and censorship | Model and measure worker/relay/archive/prover costs, attrition, 25 pay/s degraded topology, selective honest user exclusion | Unsustainable required quorum, unaffordable role, unsupported inclusion promise | D10, A12, RFC-02 §7/9, RFC-00 §4.4 |
| J13 — Cryptographic horizons | Separate C/Q statement and parameter manifests, authorization, common coin, receipts, historical trust, Q payload and proof tests | Classical-only primitive asserted Q secure; Q resource fail not labeled | C06, A12, RFC-00 §4.3, RFC-05 S16 |
| J14 — Integrated qualification | Run all applicable tests for a fixed complete candidate, report all role costs and uncertainty, independent implementation/hostile review | Any open hard safety/recovery obligation; no production recommendation without evidence | All five papers and all six RFCs |

### 13.1 Execution sequence and reproducibility package

1. **S0 — Evidence freeze:** Create immutable source, committee, semantics, trust and hardware manifests. Acquire and inspect missing primary texts before depending on their mechanisms; verify version hashes and test artifacts. Record proof assumptions and publication type. Correct citations by errata rather than editing locked papers.
2. **S1 — Baseline:** Build the same execution/verification oracle and profile source-compatible behavior at idle and under native workloads. Measure offered vs actual complete payments, P95/P99, CPU, RSS, bytes, power and writes. Use independent reference implementations where feasible; publish invalid and migration fixtures.
3. **S2 — Isolated discriminators:** Compare explicit/compact dense vs source-compliant sparse and lane/cut ordering; evaluate data-plane modes and retention on identical batches, including small-batch and recovery costs. Compare timing under separate declared models. Start with equal weights, then attempt justified stake/reconfiguration adaptation. Keep the actual source wire manifest separate from Paper 02 toy models.
4. **S3 — Formal contracts:** State and check invariants for exact ancestry, delivered prefix, authorized authority, availability, execution and persistent effect. Mechanized proof efforts may use Dugong or relevant primary artifacts only within their actual scope. Model-check small counterexamples with full causal and scheduler constraints. A successful finite enumeration is evidence of test coverage, not proof of unbounded safety.
5. **S4 — Integrated prototype:** Choose only components that pass the relevant prior gates, with no silent assumption conversions. Compare ordered baseline against optional early-effect path and alternative receiving semantics with separate versioned oracles. Test adversarial recovery and real hardware before expanding load. Retain unsuccessful traces and compare the least-complex solution that meets the same target.
6. **S5 — Decision record:** Publish hard-gate outcomes, Pareto frontier, remaining uncertainty, migration requirements, user-facing semantics and a maintainer-review proposal only if justified. If a candidate fails, publish the measured result. No automatic progression to mainnet or a spork.

For reproducibility, include exact repository commit and tree identifiers, compiler/runtime flags, dependency lockfile, fixture generator seed, network graph/shape and fault schedule, raw time series and per-message byte counters, test script versions, hardware/SSD and power-meter details, inclusion and failure counts, role cost model, and proof-checker versions. Record separate durations for source execution, simulation, and physical runs; report repeated trials and variability rather than a single best run. All J gates are outstanding at publication of this draft. Appendix A verifies arithmetic only.

## 14. Conclusion: where the engineering advantages actually lie

Zenon's distinctive opportunity is not that it uses the word DAG. It is the possibility of independent account authoring combined with an efficient agreement mechanism, deterministic state transition, inexpensive independent verification and controlled resource admission. Some of the most promising improvements preserve that compatibility surface; others challenge it. A dense DAG provides explicit causal context and may be made inexpensive through careful encoding. A sparse DAG can reduce ordinary metadata at the cost of richer evidence recovery and possible leader pressure. Lane-and-cut ordering provides a real alternative to literal Meta-DAG ordering. Randomized asynchronous consensus avoids assuming a predictable post-stabilization delay, but its exact fault and resource model and coin costs matter. Adaptive hybridization may combine attractive regimes but adds composition obligations. Faster owned-state effects can improve payment experience only if those effects are persistent, valid and independently verifiable. Coded Sentinel custody can reduce storage redundancy only if the correct data remains recoverable and the service economy survives.

Kaine's recommendation was an informed historical candidate for the architecture of 2023. It is not a constraint on the answer in 2026. DeeZ's proposal is an important contemporary Zenon-specific candidate that should receive precise evaluation and credit for its direction, without presuming that inherited proofs cover its changes. The cutting edge is a set of research opportunities and counterexamples, not an automatic upgrade checklist.

The most important outcome of the series is that a reader can now ask of any future proposal: *What is agreed? What makes that agreement final for the user? Under which faults will progress resume? Who has the data? Who can verify it? Who pays for it, and can ordinary independent operators participate?* A protocol which answers all of these questions with compatible proofs and reproducible evidence is a stronger engineering candidate than a faster protocol that cannot answer one of them. Our next work should be measurements and formalization of the remaining seams. The architecture must earn its selection.

## References and provenance

The following links preserve primary source locators and prior reading status from the locked series; this is a synthesis bibliography, not a claim of a fresh full-text inspection. Consult the corresponding paper for authors, section locators, exact scope, publication status and limitations. A bibliographic entry marked WATCH is not a supported recommendation.

1. TminusZ, *The Network of Momentum: Architectural Renaissance*, RFC-00–05 v1.0; *Implementation Reconciliation Report* v0.2. Local locked baseline. The governing physical, fault and invariants are in RFC-00 §§3–6, 10; availability and service boundaries RFC-02 §§4–10; boundedness RFC-03 §§3–10; execution compatibility RFC-04 §§2–10; canonical state and recovery RFC-05 §§3–11.
2. TminusZ, Frontier DAG Engineering Papers 01–05, accepted v1.0 (December 3, 2026). Local locked Markdown files; their reference numbers and proof-inspection labels are not silently replaced. In particular Paper 02 §7; Paper 03 §§7–11; Paper 04 §§4–11; Paper 05 §§4–13. Paper 05 promotion is conditional on the supplied review, not a separate v1.0 audit. Baseline source hashes are recorded in Appendix B.
3. Danezis et al., *Narwhal and Tusk: A DAG-based Mempool and Efficient BFT Consensus*, EuroSys 2022. https://arxiv.org/abs/2105.11827 . BASELINE Paper 01, primary mechanism reading inherited.
4. Babel et al., *Mysticeti: Reaching the Latency Limits with Uncertified DAGs*, NDSS 2025. https://www.ndss-symposium.org/wp-content/uploads/2025-929-paper.pdf ; https://arxiv.org/html/2310.14821v6 . PRIMARY Papers 01–04; distinguish FPC and C and the later liveness corrections.
5. Jovanovic et al., *Mahi-Mahi: Low-Latency Asynchronous BFT DAG-Based Consensus*, https://arxiv.org/abs/2410.08670v2 . PRIMARY Paper 04 [5], source wave/coin/counting conditions, not DeeZ's proposal.
6. *DAGs for the Masses*, DISC 2025 brief announcement / arXiv v4 March 2026, https://arxiv.org/abs/2506.13998v4 ; Polyanskii, Vorobyev and Müller, *Bluestreak*, ePrint 2026/898 (Oct 7 revision), https://eprint.iacr.org/2026/898 . BASELINE Papers 01–02; exact source proof and weighted adaptations remain outstanding.
7. Giridharan et al., *Autobahn: Seamless high speed BFT*, SOSP 2024, https://arxiv.org/html/2401.10369v4 . PRIMARY Paper 02 [10], source lane/PoA/cut rules.
8. DeeZ / 0x3639, *Zenon Consensus Upgrade*, Momentum-Mahi v4. https://github.com/0x3639/zenon-consensus-upgrade/commit/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd . SPEC pinned commit, associated tree `d27c7c89bf0ca1771088f7d7dc481b408a11f3e4`. Relevant paths: `website/docs/specification/uncertified-meta-dag.md`, `virtual-momentum-projection.md`, `sentinel-workers-and-routing.md`, `system-model-and-crypto.md`. Prior paper citation erratum for RFC-05 remains recorded. No new complete code or consensus execution audit here.
9. de Angeli et al., *Steelhead*, Sept 28 2026 v2, https://arxiv.org/abs/2609.30163v2 ; Danezis et al., *Dugong*, Nov 20 2026 v1, https://arxiv.org/html/2611.27473v1 . PRIMARY Paper 04 [6–7]; reported formal artifacts not executed independently.
10. Zhang et al., *Liveness Attacks on DAG-based BFT and A Generic Solution*, Lifefin, Dec 1 2026 v4, https://arxiv.org/html/2511.15936v4 . PRIMARY Paper 04 [9]; separate boundedness proof for Zenon.
11. Ladelsky and Friedman, *FinWhale*, DISC 2026, https://doi.org/10.4230/LIPIcs.DISC.2026.2 ; Hu et al., *Lemonshark*, NSDI 2026, https://www.usenix.org/conference/nsdi26/presentation/hu-michael ; https://arxiv.org/html/2604.03974v1 . PRIMARY Papers 03–04; tight-bound leader condition, deferred full liveness proof, certified DAG and sharded transaction classification limitations preserved.
12. Baudet, Danezis and Sonnino, *FastPay*, AFT 2020, https://arxiv.org/abs/2003.11506 ; Blackshear et al., *Sui Lutris*, CCS 2024, https://arxiv.org/abs/2310.18042 . PRIMARY Paper 03 [3–4]; alternative semantics, not direct Zenon benchmark.
13. Polyanskii, *Vantage*, https://arxiv.org/abs/2608.16504v2 ; Fernández-Pinto et al., *Optimal Signature-Free Consensus Made Simple*, Nov 30 2026, https://arxiv.org/abs/2611.41761 . WATCH / limited primary reading, Paper 03 [11–12]. Portable evidence and Q analysis open.
14. Paper 04 [8,11–12,15–24] contains the versioned WATCH register for LiDO-DAG, MANTA, Barnacle, ADKG/coin research, AionBFT, Octopus, Tuna and further branches. Paper 02 [8–9] contains Starfish and Clownfish WATCH records; none ranked on inaccessible text.
15. Paper 05 [4–18] contains the primary/BASELINE/WATCH record for eAVID, low-complexity AVID, ZODA, DEEP-FRIDA, FoldDAS, collective DAS, Plotkin Attacks, archival and alternative custody. Consult exact links and reading scopes there. Shoup ePrint 2026/2338, https://eprint.iacr.org/2026/2338 , remains WATCH. Recent records carried forward as reviewed in Paper 05, not independently refreshed here.
16. Community Telegram archive, Kaine, March 29, 2023, https://t.me/zenonnetwork/276757 , https://t.me/zenonnetwork/276758 , https://t.me/zenonnetwork/276762 . Historical context only (Paper 01 §8), not proof of motivation beyond the recorded statements or architectural authority.

## Appendix A — Reproducible arithmetic (Python 3 standard library)

This script reproduces the illustrative values in §§8–10. No protocol code, fault simulation, benchmark or mechanized proof is executed. It uses decimal units. The fixed modeled header and framing factors originate in Paper 02, the wallet receipt in Paper 03, the coin stream in Paper 04 and the data-plane quantities in Paper 05/RFC-02. Actual wire manifests replace these illustrative sizes before hardware qualification.

```python
from math import ceil, isclose
h=1.15
H0=160
n,r=400,4
q=2*n//3+1
wire=lambda M: h*8*r*(n-1)*M/1e6
MO=H0+96
ML=MO+32*n
MLC=lambda a: MO+a*n+ceil(n/8)+32
avg=lambda L: ((n-1)*MO+L)/n
rows={
    'dense explicit':wire(H0+32*q),
    'dense compact w0':wire(H0+ceil(n/8)+32),
    'dense compact w4':wire(H0+ceil(n/8)+32+32*4),
    'sparse explicit':wire(avg(ML)),
    'sparse compact a1':wire(avg(MLC(1))),
}
P=2000
B=345
payload=h*8*2*P*B/1e6
proof=h*8*P*450.92/1e6
coin=h*8*96*(n-1)*r/4/1e6
for key,c in rows.items():
    print(key, round(c,3), [round(25-c-k*payload,3) for k in range(3)],
          'proof-serving residual',round(25-c-payload-proof,6),
          'with independent coin stream',round(25-c-payload-proof-coin,6))
expected = [
    (127.803,-102.803,-115.499,-128.195),
    (3.553,21.447,8.751,-3.945),
    (5.433,19.567,6.871,-5.825),
    (4.229,20.771,8.075,-4.621),
    (3.777,21.223,8.527,-4.169),
]
for c, exp in zip(rows.values(),expected):
    assert tuple(round(x,3) for x in (c,25-c,25-c-payload,25-c-2*payload))==exp
assert isclose(payload,12.696)
assert isclose(proof,8.296928)
assert isclose(coin,0.3523968)
assert isclose(25-rows['dense compact w0']-payload-proof-coin,0.1013408)
assert rows['dense compact w0']<rows['sparse compact a1']<rows['dense compact w4']
assert 2*payload>25
for a in (1,2,4):
    bits=h*8*(n-1)*MLC(a)
    print('rich leader',a,MLC(a),bits/25000,bits/((25-payload)*1000),'ms')
for b in (345,2701,3590):
    print('witness sensitivity',b,[round(h*8*2*p*b/1e6,3) for p in (250,1000,2000)])
assert isclose(h*8*4000*2701/1e6,99.3968)
assert isclose(h*8*4000*3590/1e6,132.112)
year=365*86400
raw_rate=4000*B
annual=raw_rate*year/1e12
print('history TB/year',annual,'days in TB',1e12/raw_rate/86400)
print('write budget B/block',150e12/year/4000)
assert isclose(annual,43.51968)
assert isclose(1000*.75/4000,.1875)
assert isclose(2000*600/(2500-2000),2400)
print('delivery aggregate and worker mean',n*payload,n*payload/100)
for N in (100,200,400):
    print('degraded fanout',N,h*8*50*345*(N-1)/1e6)
transfer=10e9*8/90e6
static=transfer+300
backlog=static*2000
drain=backlog/(2500-2000)
print('static min',static/60,'backlog payments',backlog,'drain min',drain/60,'total min',(static+drain)/60)
assert isclose((static+drain)/60,99.07407407407408)
assert isclose(drain/60,79.25925925925925)
# Conditional annualized write rate at unchanged per-block writes.
assert isclose(5000/4000,1.25)
assert isclose(150*5000/4000,187.5)
assert 100e6/8*1800==22.5e9
assert 90e6/8*1800==20.25e9
print('analytical checks passed; no protocol experiments executed')
```

## Appendix B — Baseline integrity and independent hostile review

This paper was submitted for review as the final comparative synthesis of the six-paper series, not a deployable protocol. Review the actual architecture profiles, math, claims and handoffs. In particular:

- Challenge whether the profiles are comparable at the same security and semantic contract, and whether any hidden source-specific vote, payload, proof or retention costs have been omitted. Distinguish a comparison profile from a complete implementation and require actual manifests before evaluating real performance.
- Reproduce the joint bandwidth, residual, proof-serving, coin, PQ, storage, degraded delivery and live bootstrap calculations. Challenge unfair co-location, header or recovery assumptions; keep peak service constraints separate from long-run means. Neither an illustrative feasible residual nor a resource wall is a proof of a protocol's measured performance.
- Verify the inherited primary-source status of each research direction. Do not silently upgrade WATCH papers, claim a new exhaustive literature survey, or apply results for equal identities/partial synchrony to weighted/asynchronous Zenon without proof.
- Audit MM-01–MM-08 for exact source semantics and evidence levels. Require a complete reachable schedule before labeling a conditional trace an exploit; do not treat the absence of that trace as proof the published guarantee holds.
- Check the cross-RFC safety, recovery, economic and canonicality obligations; identify gaps between the stated hard gates and any recommendation. Verify that selection is evidence-based, not weighted political preference. Preserve the accepted Papers 01–05 and RFC baselines, including their unresolved risks.

**Disposition:** The supplied independent hostile review of v0.1 returned ACCEPT WITH MINOR REVISIONS, conditional on M1, M2 and N1. No second review cycle was required. The accepted technical conclusions and earlier source pins are retained.

| Finding | Resolution |
|---|---|
| M1 | §12.1 explicitly preserves RFC-01 §9.1's three-baseline escalation rule; P5/P6 remain comparative research branches. |
| M2 | §10.1 qualifies the 5,000 blocks/s catch-up rate as unmeasured, identifies concurrent ingestion/buffering and conditional CPU, thermal and host-write pressure, and distinguishes annualized write rate from an actual endurance violation. Appendix A checks the rate sensitivity. |
| N1 | §8.3 corrects the residual to 0.1013408 Mbps (~0.101 Mbps); Appendix A asserts the exact value. |

**Publication status:** v1.0, promoted under the supplied reviewer's conditions. No architecture selected; no protocol proof, simulation, physical benchmark, production implementation, repository commit or spork performed by this paper. S0/S1 remain the next research stages. The baseline hashes below pin the actual local source files used in this revision, not remote Git objects or independent attestations.

- `01_The_Evolution_of_the_DAG_v1.0_tminusz.md` — SHA-256 `6c77c2c41de0a91c780666357007a5248578ec470147521e88f8020a406cb786`
- `02_Dense_vs_Sparse_v1.0_tminusz.md` — SHA-256 `37802842e3108726325b9b90a5fe7c7aa7a1b6590672d4d69c6b523372f8e7d4`
- `03_The_Nature_of_Finality_v1.0_tminusz.md` — SHA-256 `19610144253793a95a917815baed3db5f5dd7531e5766786b23b0f2242e4005d`
- `04_Consensus_Without_Clocks_v1.0_tminusz.md` — SHA-256 `288cd846efafdd81805d1caf8927bf8e508c9da815e99cdd8f0ef6916ce0c9ea`
- `05_The_Architecture_of_Availability_v1.0_tminusz.md` — SHA-256 `b37527653e899182b4e72170b87cc207321592c02ade0605201fb4065b933744`
- `NoM_Meta_DAG_RFC-00_v1.0_tminusz.md` — SHA-256 `6c767187a45fa4128a407e2e0a5c9485114c7b89aca46b97293dbce1d649e5a9`
- `NoM_Meta_DAG_RFC-01_v1.0_tminusz.md` — SHA-256 `5cfdc3a283ce464b023ea8392167359e064e4bc171f143d0185562dddbac8778`
- `NoM_Meta_DAG_RFC-02_v1.0_tminusz.md` — SHA-256 `3cbb54eee7d676db3b205740e504e01247ff6bdfe51f338ba248c90abb76468e`
- `NoM_Meta_DAG_RFC-03_v1.0_tminusz.md` — SHA-256 `afae350d63db3fa40a17bb55860a8130303634b87e9eff6871a1a2e32390d1f5`
- `NoM_Meta_DAG_RFC-04_v1.0_tminusz.md` — SHA-256 `09d05693cbd207763d67e3410a5315d96783b526ac1092bb21fe799bd2262fda`
- `NoM_Meta_DAG_RFC-05_v1.0_tminusz.md` — SHA-256 `d71443b7a263a488bf71f65bea7d3f0a0cfa08fe59ee290821a5ffb00928dd52`
- `NoM_Implementation_Reconciliation_Report_v0.2_tminusz.md` — SHA-256 `f1c977d09f0df2c91a505028d889a866ecef1c9c34cbba239d836a3c6986a30d`
