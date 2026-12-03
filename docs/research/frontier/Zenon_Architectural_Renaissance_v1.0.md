# The Network of Momentum: Architectural Renaissance

*A Modern Research Framework for Scalable, Feeless and Sovereign Decentralized Infrastructure*

**TminusZ**  
Zenon Developer Commons · December 2026  
Version 1.0 · Consolidated research edition

---

## Abstract

The Network of Momentum was conceived as a dual-ledger architecture in which independent account chains produce transactions and a separate consensus ledger establishes canonical order. The central question of this research is whether that architectural separation, combined with modern distributed-systems research and the emerging Zenon client implementations, can support high-throughput native payments without pricing ordinary users out of independent verification.

This work develops a connected framework across six reviewed research specifications: architectural invariants, Meta-DAG consensus, Sentinel dissemination and data availability, bounded resource consumption, parallel account-chain execution, and sovereign verification with succinct synchronization. It treats affordable validation as a governing constraint rather than a secondary optimization. Consensus throughput is not confused with executed payments, data availability is not confused with transaction validity, and proof validity is not confused with canonical history or recoverability.

The collection builds on historical Zenon research and existing community engineering, including the Go v1 and Rust client work associated with DeeZ and the authenticated-state work of DigitalSloth. Its contributions are a set of architectural contracts, conditional analytical models, comparative research candidates, hostile-review dispositions and falsifiable experimental gates. The objective is not to prescribe a new network implementation in advance of evidence, but to establish what must be demonstrated before the original architectural vision can be realized safely at greater scale.

**Keywords:** dual ledger; account chains; Meta-DAG; Byzantine fault tolerance; Sentinel workers; data availability; Dynamic Plasma; deterministic execution; sovereign verification; sparse Merkle trees; succinct synchronization; post-quantum security.

**Research status:** Independent Developer Commons research. All six constituent RFCs are reviewed v1.0 baselines. Their acceptance is at the specification level only. Protocol-specific proofs, comparative evaluation, implementation integration and physical benchmarks remain outstanding. This publication is non-normative for deployed Alphanet; it is not maintainer endorsement, a production specification, or authorization to change the network.

<a id="introduction"></a>

## Introduction — Scaling without surrendering sovereignty

The most important measure of a decentralized network is not simply how much computation it can coordinate, but who can independently verify the result. Higher throughput achieved by making validation inaccessible would defeat the central purpose of this research. The governing hypothesis is therefore that Zenon's native architecture can be modernized while preserving the distinction between transaction authoring, consensus ordering, execution and independently verifiable state.

The original dual-ledger design provides the architectural starting point. Existing implementation work provides an engineering baseline rather than a blank slate. Modern consensus and cryptographic techniques provide candidates, not preselected winners. The specifications that follow use a common threat model and reference hardware envelope to test whether these elements compose into a safe, recoverable and economically accessible system.

This framework also separates native L1 scaling from external execution. Project Zeno and Bitcoin-facing systems are relevant through their settlement interfaces, but external execution or proof-verified operations cannot be counted as native payments. The research neither dictates the internal design of those projects nor assumes their separate security, data-availability or custody obligations are resolved.

### The architectural argument

| Research layer | Central question | Governing contribution |
|---|---|---|
| Foundations | What must remain true as the network scales? | Eight invariants, threat fixtures and physical acceptance budgets (RFC-00). |
| Ordering | Which modern consensus architecture can establish canonical order within those limits? | Comparative protocol evaluation before selection; explicit safety, weighting and recovery requirements (RFC-01). |
| Dissemination | How can independent validators obtain payloads without unsustainable upload demands? | Sentinel worker candidates, distinct-share recoverability, delivery accounting and safe availability release (RFC-02). |
| Resource governance | How can progress remain bounded under adversarial traffic and stalls? | Availability credits, separate progress horizons, deterministic Plasma metering and capacity controls (RFC-03). |
| Execution | How much can existing account-chain semantics deliver before new complexity becomes necessary? | Measure-before-parallelize discipline, canonical execution parity and durability alternatives (RFC-04). |
| Verification | How can a fresh or recovering node independently verify and obtain the necessary state? | Complete validation-state authentication, explicit trust bases, recoverable snapshots and succinct-history candidates (RFC-05). |

Each layer is conditional on the others. A faster ordering engine is not a network-level improvement if payloads cannot be reconstructed, execution cannot keep pace, or bounded storage cannot be maintained. An authenticated state root is not a recovery object until its contents are both semantically correct and obtainable. Local resource pressure must never change canonical validity. These constraints make the interfaces between layers as important as the components themselves.

### Reference targets and boundaries

The following targets summarize the governing RFC-00 and the downstream accounting. They are research hypotheses and acceptance envelopes, not reported performance or deployed guarantees.

| Metric | Reference target |
|---|---|
| Validator hardware | Physical Raspberry Pi 5, four Cortex-A76 cores, 8 GB RAM, NVMe and active cooling |
| Peak process RSS | At most 6.5 decimal GB, subject to the lower measured operational ceiling |
| Active storage | At most 1 TB, including retained and temporary data within the declared boundary |
| Host-write endurance | At most 150 decimal TB/year at continuous target load |
| Residential link | 100 Mbps ingress / 25 Mbps egress; control traffic at most 15 Mbps per direction within the total cap |
| Power | At most 12 W DC and 15 W AC 24-hour means; 16 W DC peak at 1-second sampling |
| Native payments | 250 initial; 1,000 baseline stretch; 2,000 long-term stretch complete payments/s |
| Payment latency | Approximately 1 s irreversible Send and 2 s spendable Receive, stretch median |
| Sovereign bootstrap | Under 30 minutes to verified checkpoint readiness for the declared 10M-account / 100M-block fixture; live-tip convergence measured separately |

The classical Ed25519 and post-quantum horizons are evaluated separately. A completed ordinary native payment includes both Send and Receive; mixed workloads require their own measured denominators. The reference hardware constraint cannot be silently relaxed to accommodate a preferred protocol. A failed target is a valid research result.

### From research to engineering

The next phase begins with pinned implementations and literature, explicit assumptions, dependency audits and baseline measurements. Candidate selection follows the decision gates in the individual RFCs. The execution research begins with the optimized single-writer client; a more complex executor is advanced only when measured bottlenecks and correctness obligations justify it. Prospective ordered-batch semantics, protocol composition, recovery equivalence, header-version coordination and proof-system economics remain open integration work. No candidate earns production readiness from a reviewed paper alone.

<a id="contents"></a>

## Contents

1. [Part 1 · RFC-00 — Architectural Invariants and Threat Model](#rfc-00)
2. [Part 2 · RFC-01 — Modern Meta-DAG Consensus](#rfc-01)
3. [Part 3 · RFC-02 — Sentinel Dissemination and Data Availability](#rfc-02)
4. [Part 4 · RFC-03 — Bounded Resource Consumption](#rfc-03)
5. [Part 5 · RFC-04 — Parallel Account-Chain Execution](#rfc-04)
6. [Part 6 · RFC-05 — Sovereign Verification and Succinct Synchronization](#rfc-05)
7. [Appendix A · NoM Meta-DAG — Implementation Reconciliation Report](#implementation-reconciliation)
8. [Appendix B · Consolidated reference map](#reference-map)
9. [Appendix C · Source integrity and editorial provenance](#source-integrity)

### Reading the collection

The following parts preserve the technical content, equations, assumptions, local section numbers, citations, experimental gates and historical review dispositions of the locked standalone RFCs. Chapter headings have been nested under the publication title, and unique navigation anchors have been added. A section citation such as “RFC-02 §7.2” refers to that chapter's own numbering. The status statements in earlier review and reconciliation records describe their original stage of work; they are retained for traceability. The original v0.2 reconciliation report is not relabeled v1.0. The C-14 and C-15 findings are recorded in subsequent RFCs, as indicated in the reference map.

The reference map consolidates navigation to the original evidence registers without rewriting or silently renumbering citations, because the RFCs use local reference identifiers and different evidence qualifications. Source claims remain subject to the limitations recorded in the corresponding chapter. No new technical conclusions, proof results or external-source verification are asserted by this editorial edition.

---

<a id="rfc-00"></a>

## Part 1 — RFC-00 — Architectural Invariants and Threat Model

**Collection:** Network of Momentum Meta-DAG Consensus Research  
**Version:** 1.0 — research baseline (second review dispositions incorporated)  
**Research attribution:** TminusZ  
**Date:** 2026-12-02  
**Status:** Independent Developer Commons research baseline; cleared for downstream comparative research by the supplied second review, subject to the edits recorded in §15. Non-normative for the deployed network; not an approved implementation specification or maintainer endorsement.

<a id="rfc-00-section-1"></a>

### 1. Abstract

This collection investigates whether Zenon's historically proposed dual-ledger meta-DAG can be realized using modern distributed-systems research while preserving affordable, independent verification. It does not select a consensus protocol, mandate changes to active developer branches, or claim demonstrated throughput. Its governing objective is to make computation scalable without making sovereignty expensive.

The reference hypothesis is that a future Network of Momentum (NoM) can support high-throughput native payments on commodity validating hardware by improving dissemination, consensus, execution, resource allocation and state maintenance. External execution and proof settlement are separate research tracks; their throughput must never be counted as native L1 payment throughput.

<a id="rfc-00-section-2"></a>

### 2. Master invariant and scope

> Throughput improvements must not make independent verification of protocol correctness inaccessible to commodity-hardware operators.

The permanent requirement is independent, affordable verification under explicit assumptions. Raspberry Pi 5 is the 2026 reference engineering envelope, not a permanent protocol constant. A candidate missing this envelope fails the stated research target; it must be revised, deferred or assigned a different hardware class with the trade-off explicitly disclosed. The target must not be relaxed silently to accommodate a preferred design.

Sovereign verification means independently establishing consensus validity, native state-transition validity, and the validity of any external settlement proof accepted by L1, with an explicit genesis or authenticated checkpoint trust basis. It does not imply every node stores all historical data, every node has consensus voting rights, or proof validity alone establishes availability, censorship resistance or exit liveness.

Out of scope: prescribing Project Zeno's internal design; choosing a production consensus replacement; changing collateral requirements; deploying or activating sporks; claiming existing community code is audited; or promising six-figure native TPS. No repository changes are authorized by this research document.

<a id="rfc-00-section-3"></a>

### 3. Eight governing requirements

| ID | Requirement | Acceptance rule |
|---|---|---|
| INV-01 | Safety | Under the declared adversary and network assumptions, honest nodes cannot finalize conflicting histories; identical finalized input produces identical canonical state. State validity and ordering finality are distinct. |
| INV-02 | Sovereignty | Verification must not depend on a trusted worker, sequencer, archival server or opaque snapshot provider. Any cryptographic, checkpoint, weak-subjectivity or availability assumption must be explicit. |
| INV-03 | Recoverability | Certified data must be reconstructable throughout the required retention horizon under the declared fault model. Execution cannot skip ordered data based on subjective timeouts. |
| INV-04 | Resource boundedness | Bounded message sizes, admission, queues, memory and persistent-state growth must be defined. Under overload, backpressure or rejection is allowed; unbounded buffering is not. |
| INV-05 | Economic accessibility | Costs of validating and recovering must be measured across the full system. Specialized infrastructure may be used but its costs, operator independence, incentives and censorship risks must be disclosed. |
| INV-06 | Interoperability | Independent clients agree on canonical consensus-visible encodings, ordering, execution, commitments, errors and upgrade transitions. Local database bytes need not match unless historical compatibility explicitly requires it. |
| INV-07 | Evolution | Upgrades define activation, version negotiation, replay/downgrade protections, mixed-version behavior, migration, failure handling and historical verification rules. |
| INV-08 | Falsifiability | Performance claims include pinned source revisions, workload, hardware, topology, measurement definitions, failure criteria, and reproducible tests. Hypotheses must not be labeled measured results. |

**Cross-cutting liveness obligation:** Every candidate must separately specify conditions for termination/progress, fairness of honest admission, recovery after overload and partitions, and any probabilistic guarantees. Safety is required even outside the liveness envelope where the protocol promises it. No protocol guarantees progress under arbitrary permanent communication failure.

<a id="rfc-00-section-4"></a>

### 4. Threat model

Define the eligible validator population, voting weights, operator ownership, fault threshold and adversary adaptivity before selecting a protocol. Do not conflate one-third of identities with one-third of voting weight. A protocol's BFT guarantee applies only under its actual assumptions.

Evaluate at minimum:

- Byzantine participants: equivocation, conflicting state inputs, malformed encodings, valid-but-expensive traffic, selective relay, and strategic withholding.
- Network adversary: delay, loss, asymmetric partitions, eclipse attempts, targeted leader unavailability and correlated regional/ISP failures, clock drift and NTP manipulation. State whether authenticated honest-to-honest delivery is eventual or bounded after stabilization. RFC-01/03 must declare which timeouts, Plasma windows and retention rules use local monotonic time, authenticated protocol timestamps, or logical rounds; specify clock-error bounds, test clock skew and time-source loss, and prevent subjective wall-clock observations from changing canonical execution. RFC-02 must align its retention rules with these assumptions.
- Availability adversary: inconsistent erasure coding, duplicate share assignment, false retention attestations, adaptive corruption and selective chunk delivery; Sentinel censorship of otherwise valid user submissions, including coordinated refusal across worker lanes.
- Resource adversary: valid uncommitted DAG growth, post-order execution backlog, hot-account contention, persistent key creation, expensive verification and compaction stalls.
- Economic adversary: stake concentration, shared operators, bribery, resource-price manipulation, and insufficient rewards for required storage or bandwidth.
- Recovery adversary: stale checkpoints, malicious snapshot contents, missing pending sends, replay, corrupted local databases, partial durable commits and restart across upgrades; historical validator-key compromise after exit or collateral release, long-range alternative histories, and conflicting authenticated checkpoints.

Distinguish safety failures, liveness failures, resource-envelope violations and degraded user experience. A test that exceeds the fault threshold is a stress test, not a demonstration that the protocol violates its stated theorem. A fault-injection simulation is not a proof.

<a id="rfc-00-section-4-1"></a>

#### 4.1 Committee risk

For a committee of size m sampled independently with replacement from a population with adversarial fraction p, the probability of reaching the one-third seat threshold is P[Binomial(m,p) >= ceil(m/3)]. Use the actual protocol threshold if different. Sampling without replacement from a finite uniform population requires the hypergeometric distribution; stake-weighted or correlated operators require a different model. Across repeated draws, use a union bound or a justified dependence model. Exceeding a threshold voids the associated security guarantee; it is not synonymous with successful exploitation.

The original whitepaper's grouped dissemination proposal is not assumed to be independent consensus sharding. Independent state sharding is deferred unless its security, cross-shard conservation and recovery model are demonstrated. Validity-proof-protected execution domains may be evaluated separately.

<a id="rfc-00-section-4-2"></a>

#### 4.2 Common validator and network regimes

All RFCs shall use the following common comparison fixtures in addition to any candidate-specific experiments. These synthetic regimes are not claims about the current Alphanet stake distribution. Publish the complete membership, weights, operator mapping, seed, placement, and fault assignment before measurement.

| Regime | Pillar identities | Reference weight fixture | Purpose |
|---|---:|---|---|
| A — concentrated | 100 | Top 10% hold 40% of voting weight; remaining 90% hold 60%; equal within each stratum | DPoS-like concentration sensitivity |
| B — moderate | 400 | Top 10% hold 25% of voting weight; remaining 90% hold 75%; equal within each stratum | Larger, moderately skewed committee |
| C — intermediate | 200 | Same weight proportions as B | Physical-in-the-loop WAN comparison and scaling point |

For each, also run an equal-weight control and correlated operator/ISP sensitivity. An empirical Alphanet weight fixture may supplement A only when pinned to a documented height and independently reproducible; it must not silently replace the synthetic fixture. Run 20% Byzantine voting weight (or the largest representable subset not exceeding it), with both dispersed and concentrated fault placement; report actual weight, identity count, and targeted leader outages separately. For identity-threshold protocols, use their specified identity bound rather than treating stake weighting as a supported feature; weighted adaptations require their own safety/liveness argument. Test threshold and beyond-threshold behavior separately. Do not infer independence from node count.

**Dynamic reconfiguration fixture:** RFC-01 and RFC-02 must jointly specify and test live epoch transitions under active load, including a reference 10% membership turnover (by identity count, with actual weight churn reported) in the Pillar and Sentinel populations, and voting-weight shifts. Publish old/new memberships, weights, operator mappings, activation boundary and a reproducible churn seed. Report both per-epoch fault bounds and cross-epoch adversary assumptions, including retiring-key compromise and correlated turnover. Authenticate the new membership under the previous epoch or another explicitly justified trust rule; define certificate domain separation, old-epoch in-flight batch availability, retention, outstanding obligations, incoming-validator state synchronization, and fallback/GC carryover. Test delayed old-epoch certificates, insufficient overlap, lagging joiners and departures while batches remain unexecuted. Require no conflicting finalized histories or lost certified batches under the declared fault model, and measure interruption and recovery against a stated liveness bound rather than assuming uninterrupted progress. A candidate requiring a different safe transition model must document the difference and run a comparable sensitivity test.

<a id="rfc-00-section-4-3"></a>

#### 4.3 Cryptographic horizons and recovery trust

- **C — classical:** Standard computational adversaries without a cryptographically relevant quantum computer (CRQC). Classical signatures, KZG and pairing-based proofs may be evaluated as explicitly transitional candidates, with their setup, binding, soundness and migration assumptions disclosed.
- **Q — post-quantum:** A CRQC adversary; require explicit quantum security assumptions and parameters for authorization, consensus, availability commitments, historical proofs and upgrade authentication. Classical Ed25519, KZG and pairing-based Groth16 do not satisfy this horizon alone. Hash-based commitments and STARK-family proofs are candidates, not automatically sufficient. No classical benchmark establishes Q-horizon compliance. Define transition timing and what historical guarantees survive key compromise; migration cannot retroactively repair a broken historical trust anchor.

RFC-05 must explicitly model long-range attacks with withdrawn historical keys. Distinguish genesis verification from checkpoint-based verification, weak-subjectivity windows and independently verifiable external anchors (including Bitcoin as a candidate). No mechanism is selected here. Specify how the first trusted checkpoint is obtained, authenticated, refreshed and challenged; a proof of valid transitions under an alternative historical validator set is not automatically proof of canonical history. A candidate needing a trusted checkpoint shall label that trust assumption and may not claim trustless genesis bootstrap. INV-02 permits only explicitly declared and reviewed trust bases; it does not certify all such bases as equivalent.

<a id="rfc-00-section-4-4"></a>

#### 4.4 Inclusion and censorship resistance

RFC-01/02/03 must specify a direct user-to-Pillar path, forced-inclusion mechanism, or a justified alternative with an explicit conditional censorship-resistance bound. Define eligible valid submissions, resource limits, retry paths, inclusion deadline under declared network assumptions and how users demonstrate submission if required. Availability of included batches is not evidence of fair admission. Test selective exclusion of an honest user's valid traffic while other batches remain available, including correlated Sentinel operators. Bypass paths must remain bounded under spam and cannot grant subjective execution exceptions.

<a id="rfc-00-section-5"></a>

### 5. Reference hardware and engineering budgets

The reference platform is a physical Raspberry Pi 5, four Cortex-A76 cores, 8 GB RAM, one NVMe device, active cooling, and a residential-class network. Record OS, clocks, thermal state, SSD model/capacity, filesystem, database configuration and power measurement boundaries. Cloud 4-vCPU instances are not substitutes for physical ARM64 measurements.

**Hybrid physical-in-the-loop testbed:** For N >= 50, N-k consensus peers may run on cloud/container hosts with measured WAN emulation (100–250 ms pairwise RTT, loss, jitter, and asymmetric ingress/egress limits; avoid accidentally doubling RTT with bidirectional delay). At least k >= 3 physical instrumented Pi 5 devices must participate as full voting/validating peers in the live quorum, not passive observers. Rotate their weight stratum, leader/worker assignments and fault exposure where supported. All Pi pass/fail CPU, RSS, storage/SMART, thermal and DC/AC measurements must come exclusively from those devices. Record host contention, topology, actual shaping and seed; repeat with different placements. Hybrid results establish behavior of that mixed testbed and measured Pi participants only, not an all-Pi WAN deployment or a proof of safety. Small all-physical tests and independent geographically distributed validation remain necessary before production claims.

| Metric | Proposed target | Measurement boundary |
|---|---|---|
| Peak process RSS | <= 6.5 GB | Include all node subprocesses; also measure total system memory, kernel/network buffers and swap. |
| Active storage | <= 1 TB | Includes retained history, witnesses, state, indexes, WAL, temporary compaction/snapshot space; report usable capacity and peak occupancy. |
| Endurance | <= 150 decimal TB of host writes/year at 100% declared target-load duty cycle | Separate stress bytes/block from annualized duty-cycle scenarios (§6.2); include all node-attributable device writes, idle maintenance and deferred compaction; report SSD rating and internal NAND writes separately where observable. |
| Consensus control traffic | <= 15 Mbps per direction | Include framing, retransmission, certificates, DAG metadata and recovery; counted within total traffic below. |
| Total residential traffic | <= 100 Mbps ingress; <= 25 Mbps egress | Full node traffic across all interfaces, including control, payload, DA, relays, proofs, snapshots and retries. Report 35 Mbps egress sensitivity separately; not a substitute for the 25 Mbps baseline. |
| System power | <= 12 W DC and <= 15 W AC 24-hour means; <= 16 W DC peak (1-second sampling) | Include board, cooler and NVMe on DC side; AC includes PSU losses. Record meter, sample rate, transient excursions and any throttling. Shorter experiments report means/peaks but cannot establish 24-hour compliance. |
| Native capacity | 250 payments/s initial; 1,000 baseline stretch; 2,000 long-term stretch | Count only successful complete send+receive pairs, not merely ordered/accepted blocks. |
| Latency | ~1 s irreversible Send; ~2 s spendable Receive (stretch median) | End-to-end clock starts at first Send submission; automated Receive submitted immediately after Send execution finality; stops at Receive execution finality. Report P50/P95/P99, failures, ordering and execution timestamps separately. Not an existing guarantee. |

Residential link scenarios must include asymmetric uplinks and realistic loss/RTT (including 100–250 ms), not just a nominal gigabit port. Shape the link at 100/25 Mbps; report all-node ingress and egress separately over the full benchmark, including 1-second and 60-second windows, backlog, dropped traffic and recovery catch-up. Measure traffic at the node boundary, not merely application payload. Apply the sustained total envelope during steady operation and concurrent recovery; standalone bootstrap may take longer if bandwidth-bound and must use the same shaped link. Distinguish payload-consuming full validators from payload-relaying full validators: both must independently validate native state; disclose who relays and serves data and whether the network remains live and recoverable if residential validators do not relay. Relay infrastructure costs and trust assumptions cannot disappear from accounting. Report acquisition and recurring costs, collateral separately, and worker/archival/proving infrastructure. Specify uptime assumptions before approval.

The 2,000 complete payments/s stretch target uses classical Ed25519 witnesses (horizon C). At 4,000 blocks/s and an assumed 345 B/block, one payload copy alone is 11.04 Mbps; each full relay copy adds comparable payload egress before framing. At the full 15 Mbps control-plane egress allowance, even one outgoing copy gives 26.04 Mbps before framing, exceeding the 25 Mbps total cap. Control and payload budgets are not additive entitlements: a full outgoing copy leaves at most 13.96 Mbps for all remaining egress before framing (two copies leave 2.92 Mbps). At stretch load, evaluate materially lower control overhead and limited fanout, or payload-consuming Pillars with separately provisioned Sentinel/relay egress. Neither topology is assumed viable; include proof, recovery and anti-censorship traffic, and account for relay costs and independence under INV-02/03/05. ML-DSA-65 signatures alone at 3,309 B/block would require 105.888 Mbps for one copy at that rate, before other fields. Q-horizon throughput is a separate experiment; no assumption of practical PQ aggregation or silent relaxation of the network envelope is allowed.

For latency, include all client retries, admission/DA waits, ordering, execution and finality. Automated receiving removes human delay but not wallet processing, submission or network delay; report receiver reaction time and separate Receive-submission-to-finality latency. Use synchronized clocks or a single monotonic client clock with trace correlation. Include failed or censored requests and report the fraction completing within the target; do not report only survivors.

The capacity targets are hypotheses. Failure to reach them is a valid research result. Do not prioritize reaching a numerical target over safety.

<a id="rfc-00-section-6"></a>

### 6. Throughput and resource accounting

Define independently: offered account blocks/s, admitted blocks/s, ordered blocks/s, executed valid account blocks/s, complete payments/s, externally proof-verified operations/s, and user-visible finality. For ordinary send/receive pairs, 2 account blocks per payment is a useful model, not a conversion rule for mixed traffic. Report native and external work separately.

<a id="rfc-00-section-6-1"></a>

#### 6.1 Stable execution pipelines

For wave size W and arrival rate lambda, the inter-arrival time is W/lambda. A serial bottleneck with mean service time S has utilization rho = lambda*S/W. Aim for rho <= 0.75 under the declared sustained workload; at 4,000 blocks/s and W=1,000, the stage budget is 187.5 ms (185 ms conservative target). Measure actual queue depths and latency tails. Shared CPU, disk, locks and dependencies can invalidate independent-stage assumptions. Admission must enforce bounded queues even when offered adversarial load exceeds service capacity; rho < 1 alone is not a Byzantine defense.

Mixed workloads must define the denominator. A test of 4,000 blocks/s including contract calls is not automatically 2,000 complete P2P payments/s. Report completed payments and contract operations separately.

<a id="rfc-00-section-6-2"></a>

#### 6.2 Write endurance

A 150 TB/year host-write target over 31,536,000 seconds is approximately 4.76 MB/s. At 4,000 blocks/s this is approximately 1,189 bytes of total host writes per block, including all attributable database and journal traffic. This is a capacity budget at **100% target-load utilization**, not a measured requirement for each block. Measure 24-hour stress host-write bytes per executed block using NVMe SMART deltas, including baseline maintenance and post-run compaction/checkpoint drain (report drain separately and include it in the attributable total). Report writes per complete payment and per offered block too, so invalid-work costs remain visible.

For duty-cycle sensitivity let u be the fraction of time at peak load, R_peak and R_idle measured total host-write bytes/s (including periodic maintenance in each regime). Annual host writes = 31,536,000 × [u R_peak + (1-u) R_idle] / 10^12 TB. Report u = 0.25, 0.50, 1.00; only u = 1.00 qualifies for the stated continuous-load budget. A candidate missing that budget can qualify for a separately named lower-duty or higher-endurance hardware tier only with explicit disclosure and revised economics, not a baseline pass. Measure actual SSD costs and rated endurance rather than assuming a retail price or guaranteed service life.

Illustrative non-SMT baseline (not inspected or measured): a 345 B block separately persisted twice would contribute 690 B/block; 200–300 B of flat-state updates at assumed 2.5–3.5× database write amplification adds 500–1,050 B/block, totaling 1,190–1,740 B/block or ~150–219 TB/year at 4,000 blocks/s. These numbers are conditional on that storage design; a separate durable block copy or particular amplification factor is not a protocol necessity. Do not treat them as a universal lower bound. Crash-safe alternative layouts and retention policies must be measured, not assumed.

The inspected state-tree source comments report ~3.3 KB of node writes per distinct modified key on a historical workload. If that rate carried over unchanged at one distinct modified key/block and 4,000 blocks/s, logical tree writes would be ~13.2 MB/s or 416.28 TB/year, before additional storage overhead. This extrapolation is a sensitivity case, not a benchmark or a prediction of SSD failure. Distinguish logical write volume, database-level amplification, host writes and internal NAND writes. Do not double-count WAL/compaction or treat rated TBW as an exact physical failure threshold.

RFC-04 will compare existing versioned storage with candidate checkpoint coalescing, non-LSM node persistence and flat-state/reconstructible-tree approaches. None is approved in advance. Checkpoint elision must preserve durable finality, crash recovery, proof-serving obligations and rollback rules. Temporal deduplication depends on workload locality; no fixed reduction is assumed.

<a id="rfc-00-section-6-3"></a>

#### 6.3 Persistent state growth

Pruning history does not bound active state. Every proposal must define a policy for persistent account/contract creation and abandoned state, with anti-griefing and resurrection semantics as appropriate. Candidate approaches include refundable deposits, resource accounting through Plasma, and expiry with authenticated recovery. Any opportunity cost, PoW expenditure, lockup or external fee must be disclosed; no mandatory native transaction fee does not mean zero economic cost. No state reclamation may confiscate balances or invalidate pending claims without an explicit protocol rule and security analysis.

<a id="rfc-00-section-7"></a>

### 7. Interface contracts

| Seam | Required contract | Failure test |
|---|---|---|
| Consensus ↔ Resource Control & Admission | Protocol-defined admission limits, deterministic GC watermarks, bounded post-order work and consensus-safe fallback/commit transitions (ACS or other justified recovery); local backpressure cannot change canonical execution. | Pre-stabilization DAG inflation (Lifefin class), offered load above execution capacity, asymmetric peer queue exhaustion, fallback/view transition with delayed certificates, epoch-boundary membership and voting-weight churn (§4.2). |
| Consensus ↔ DA | Canonical batch commitment, encoding soundness, unique authenticated shares, pre-certification, reconstruction and retention rules; epoch-bound certificates and handoff of outstanding availability obligations (§4.2). | Selective withholding, bad encoding, duplicate shares, delayed delivery, correlated outage, retiring-worker churn with certified batches in flight. |
| DA ↔ Execution | Ordered batches map unambiguously to available payloads; bounded in-flight work and feedback/admission rules preserve liveness and safety. | Sustained overload, slow execution and stalled ordered batch. |
| Execution ↔ Plasma | Deterministic resource accounting under canonical order, bounded verification work, explicit conflict and dependency handling. | Beneficiary changes, hot contracts, invalid/expensive traffic and congestion spikes. |
| Execution ↔ Commitments | Canonical state transitions and versioned commitment definitions; durable checkpoint and recovery semantics. | Power loss at commit boundaries, parallel scheduling variations, replay and cross-client root parity. |
| Pruning ↔ Verification | Authenticate all non-derivable validation state, preserve required proof/claim/challenge horizons and ensure recovery from untrusted sources under declared assumptions. | Forged frontier, false pending-send entry, stale checkpoint, withheld data and restart beyond retention. |
| L1 ↔ External settlement | Versioned proof statements, verifier soundness, replay protection, finality dependencies, DA and exit assumptions. | Invalid proof, withheld state, prover outage, forced-exit congestion and upgrade mismatch. |

For a threshold availability certificate with q signers, at most f Byzantine signers and k distinct shares required, q-f >= k is necessary in the simple one-unique-share-per-signer model. It is insufficient absent verifiable encoding, share authenticity, correct assignment and actual honest retention/service. Slashing alone cannot recover data. A subjective local timeout must never authorize divergent state execution. A recovery/void procedure, if considered, must be part of the consensus protocol and proven safe.

RFC-01 and RFC-03 jointly own the consensus/resource seam. For every candidate, specify admissibility vs local admission, committed batch size/work ceilings, round advancement, GC watermarks, fallback entry/exit and certificate carryover, and prove safety across normal and recovery paths. Recovery must preserve already decided history and bound resources without sacrificing honest progress under the stated liveness assumptions. Local queue policy alone is insufficient. A live DAG cannot expose a faster ordered stream than bounded execution can safely absorb indefinitely. Committed workload limits must be integrated with the protocol; a local full queue is not sufficient if it causes honest nodes to disagree.

<a id="rfc-00-section-8"></a>

### 8. Existing state-root work: pinned preliminary source finding

Pinned source: DigitalSloth's `go-zenon` commit `56ce2c384966f2f1940967257a0788d3998a5eef`.

The L1 fold whitelist commits to token balances and embedded-contract storage, excluding all other key categories. The live maintainer folds staged changes per momentum into a disk-backed, content-addressed copy-on-write tree with reference-counted shared nodes. Historical versions can be pruned subject to the retention and rollback rules; root memoization avoids duplicate producer/self-verifier computation. Historical prebuild exists for operators with an existing local chain database. It is not, by itself, an authenticated bootstrap protocol from untrusted peers.

RFC-05 must map every validation input to a commitment, proof, authenticated history, or deterministic reconstruction rule. Candidates include account frontiers, outstanding sends and receive-consumption status, momentum acknowledgments, consensus/epoch and Plasma state, and future authorization/key-rotation state. The exact coverage and derivability of these domains require source-level audit; this document does not assert an exploitable snapshot vulnerability or prescribe a particular number of new roots. An MMR or separate FrontierRoot is a candidate, not a requirement. Preserve existing balance/contract proof semantics unless a versioned migration is justified.

INV-06's historical-compatibility exception is relevant to Phase 0 ChangesHash coupling to legacy goleveldb batch serialization; the reported September 2026 signature-variant stall at height 14,103,620 illustrates why this deserves explicit cross-client regression coverage. See the developer hotfix report in §12. This is not a finding that the current StateRoot branch is affected by that historical incident.

This is a preliminary static inspection, not a full audit or independent execution of the branch. Source-comment measurements are developer-reported.

<a id="rfc-00-section-9"></a>

### 9. Provenance and architectural candidates

| Component | Provenance / status |
|---|---|
| Block-lattice and meta-DAG | Historical NoM architectural direction; Phase 0 account-chain implementation exists, proposed meta-DAG is not established as deployed. |
| Narwhal and Tusk | Explicitly named by Kaine in March 2023; comparative baseline, not an automatic protocol selection. |
| Dynamic/Adaptive Plasma, libp2p, specialized Sentinels, ZK IBD | Historically grounded directions; distinguish deployed, development and research status at pinned revisions. |
| Bluestreak, Autobahn (comparative baseline), hybrid sparse DAG, Lifefin-style recovery, erasure-coded Sentinel workers | Candidate modernizations; individual security results do not establish compositional safety. |
| Selective SMT StateRoot | Community development; pinned source inspected above. |
| WitnessRoot and PQ authorization | Community proposals; no deployed status implied. |
| Project Zeno | Separate external-execution research/development; interface only in this collection. |

Historical statements support research direction, not proof of implementation completeness or original author intent beyond the text. Modern candidates must be evaluated on their own assumptions.

<a id="rfc-00-section-10"></a>

### 10. Downstream charter and experimental gates

| RFC | Deliverable | Initial falsifiable gate |
|---|---|---|
| 01 — Modern Meta-DAG Consensus | Compare Narwhal–Tusk, Bluestreak, Autobahn (additional reference) and possible hybrid; analyze safety/liveness, epochs, membership and metadata costs. | Run A/B/C weight fixtures (§4.2); C is the 200-peer hybrid physical-in-the-loop minimum comparison with >=3 physical Pi 5 validators (§5); scale to 400 in B. Use 100–250 ms RTT and declared 20% Byzantine fault scenarios; separately exercise targeted leader unavailability. Report finality, recovery, total and control traffic; include dynamic epoch transitions and clock-skew tests (§4, §4.2). Separate proof of safety from experimental evidence. |
| 02 — Sentinel Dissemination and DA | Worker assignment, verifiable dispersion, availability certification, retrieval, retention, incentive and failure model. | Withhold certified shares within the declared fault threshold; demonstrate reconstruction and state parity. Separately test beyond-threshold halt/recovery behavior and selective user censorship with the specified inclusion path; include live epoch turnover and certified batches in flight (§4.2). |
| 03 — Bounded Resource Consumption | ACS or other justified progress recovery, admission, bounded DAG/execution queues, GC, Dynamic Plasma and persistent-state policy. | 60-minute adversarial DAG/transaction load on physical Pi with 10M pre-seeded accounts; bounded RSS, no swap reliance, honest progress after recovery assumptions hold; include consensus fallback, clock-skew sensitivity and post-order backpressure under the shared fixtures. |
| 04 — Parallel Account-Chain Execution | Deterministic conflict scheduling, execution/witness verification, commitment profiling and durable state maintenance. | 24-hour staged physical Pi benchmark: ramp 500–4,000 executed blocks/s, report payment/contract counts separately, stage utilization, P99 latency, root parity, host writes (stress bytes/block, duty-cycle sensitivity and continuous-load budget), network traffic and power. Use a pure-payment stretch run distinct from mixed/contract stress runs. |
| 05 — Sovereign Verification and Succinct Sync | Complete validation-state authentication, snapshot and proof trust model, pruning, historical validity and archival obligations. | Fresh Pi bootstraps a declared 100M-block simulated history with the shared 10M-account active-state fixture (RFC-03) from an adversarially supplied snapshot/proof, target <30 min including download, proof checking, decompression, state installation and readiness to validate; reject forged snapshots and validate subsequent blocks with canonical parity. Publish a deterministic fixture manifest and seed, actual key/value and pending-send counts, contract-state composition, compressed/uncompressed sizes, proof source and costs, long-range recovery assumptions, cryptographic horizon and shaped-link download time. At 100 Mbps ingress, the absolute 30-minute transfer ceiling is 22.5 decimal GB (20.25 GB at assumed 90 Mbps usable throughput), before verification time. Larger active-state fixtures must report verified MB/s, proof verification time, installation time and total elapsed time at the same shaped link; no fixed 30-minute target for arbitrary state sizes. If the reference fixture misses 30 minutes, report the failure and bottleneck without silently shrinking the fixture. |

Each RFC must include a threat model, alternatives, interface dependencies, failure conditions, source references and epistemic classification. A benchmark does not substitute for a safety proof or independent security review. Long-running load and crash/restart tests are mandatory before performance claims are promoted.

<a id="rfc-00-section-11"></a>

### 11. Research sequencing and decision record

1. Review RFC-00; record objections and amend the invariant/budget definitions.
2. Establish reproducible Phase 0/client-parity baselines and state-tree microbenchmarks in parallel with protocol comparisons.
3. Compare existing consensus and availability protocols before inventing hybrids; prove interface compatibility before integration.
4. Profile existing SMT against realistic state and workload sizes, including key locality, updates per wave, version retention, crash recovery and physical host writes.
5. Derive snapshot completeness from actual verification call paths and authenticated inputs; do not expand existing commitments without a demonstrated need.
6. Evaluate integrated prototypes in simulated and physical WAN testbeds. No claim of industry uniqueness without current, like-for-like competitor evidence.

Unresolved decisions: consensus selection; candidate-specific fault and membership model within reference fixtures; Sentinel worker incentives; durable checkpoint frequency; admissible state-growth policy; exact snapshot keyspace; cryptographic proof system and PQ migration; rollout/spork compatibility. All remain open, not implicit design commitments.

<a id="rfc-00-section-12"></a>

### 12. Evidence and references

- Kaine, 2023-03-28, historical roadmap: https://t.me/zenonnetwork/275986
- Kaine, 2023-03-29, meta-DAG represented by Narwhal-Tusk: https://t.me/zenonnetwork/276762
- Kaine, 2022-03-06, reported flagship phone `znnd` operation: https://t.me/zenonnetwork/224788
- Kaine, 2022-12-13, Raspberry Pi sync/run objective: https://t.me/zenonnetwork/265937
- Kaine, 2023-04-06, AI implementation and limited resources: https://t.me/zenonnetwork/278520
  (Telegram statements recovered from the community archive; not independent benchmark evidence.)
- Danezis et al., *Narwhal and Tusk: A DAG-based Mempool and Efficient BFT Consensus*: https://arxiv.org/abs/2105.11827
- *Autobahn: Seamless high speed BFT*, arXiv:2401.10369: https://arxiv.org/abs/2401.10369 (additional RFC-01 reference, combining parallel asynchronous dissemination with partially synchronous consensus; abstract inspected, full-text proof assumptions and exact revision to be pinned in RFC-01).
- DigitalSloth, pinned state-root commit: https://github.com/digitalSloth/go-zenon/commit/56ce2c384966f2f1940967257a0788d3998a5eef
- L1 fold whitelist: https://github.com/digitalSloth/go-zenon/blob/56ce2c384966f2f1940967257a0788d3998a5eef/common/trie/momentum_fold.go
- Tree storage: https://github.com/digitalSloth/go-zenon/blob/56ce2c384966f2f1940967257a0788d3998a5eef/common/trie/nodestore.go
- Live state-tree maintenance and historical measurement comments: https://github.com/digitalSloth/go-zenon/blob/56ce2c384966f2f1940967257a0788d3998a5eef/chain/state_tree.go
- Operator prebuild procedure: https://github.com/digitalSloth/go-zenon/blob/56ce2c384966f2f1940967257a0788d3998a5eef/docs/STATE_TREE_PREBUILD.md
- Independent Rust client research baseline: https://github.com/0x3639/zenon-rs
- Polyanskii, Vorobyev and Müller, *Bluestreak: Uncertified DAG BFT with Sparse Metadata*, IACR ePrint 2026/898, received 2026-05-07, revised 2026-10-07: https://eprint.iacr.org/2026/898 (preprint; partially synchronous, sparse non-leader references and leader-based round ordering; source metadata and abstract inspected; exact paper revision and detailed proof assumptions to be pinned in RFC-01).
- Zhang et al., *Lifefin: Escaping Mempool Explosions in DAG-based BFT*, arXiv:2511.15936v3, 2026-11-01: https://arxiv.org/abs/2511.15936v3 (review baseline; direct versioned page unavailable during revision). Version history also reports v4, 2026-12-01, retitled *Liveness Attacks on DAG-based BFT and A Generic Solution*: https://arxiv.org/abs/2511.15936v4 ; canonical version history and ACS/Sailfish/Mysticeti abstract inspected at https://arxiv.org/abs/2511.15936 (v4 entry notes a title change). RFC-03 must compare the pinned v3/v4 full texts before relying on specific fallback commit rules; this revision does not assert peer-review status or independently verify the proofs.
- Developer hotfix report, go-zenon v0.0.9, PR #81 (historical ChangesHash/signature-variant incident): https://forum.hypercore.one/t/go-zenon-v0-0-9-hotfix-momentum-stall-fix-81-community-spork-renewal-101/943

<a id="rfc-00-section-13"></a>

### 13. Epistemic status

Historical direction is documented in the supplied archive. The selected implementation properties above were inspected in pinned source. The write-budget arithmetic is derived from explicit assumptions. All Pi 5 system performance, storage mitigations, consensus integration, Sentinel availability and succinct-sync objectives remain hypotheses pending implementation, independent review and reproduction. RFC-00 v1.0 is the reviewed research baseline incorporating the supplied second review, not evidence that its targets have been achieved, independent maintainer approval, or a production protocol specification. All new weight fixtures, traffic caps, power averaging/peak windows and duty-cycle policies are explicitly chosen reference engineering conditions, not measured Alphanet properties. No tests were run as part of this revision.

<a id="rfc-00-section-14"></a>

### 14. Hostile review disposition (v0.1 → v0.2)

| Finding | Disposition | Location |
|---|---|---|
| B1 — 200-Pi testbed conflict | Addressed in text; >=3 physical voting Pi 5 peers in hybrid tests, with limitations on inference. | §§5, 10 |
| B2 — missing consensus/resource seam | Addressed in text; joint ownership, deterministic admission/GC, proof obligations across fallback and explicit failure tests. | §§7, 10 |
| M3 — total bandwidth loophole | Addressed in text; 100/25 Mbps shaped reference, 35 Mbps egress sensitivity, relay accounting, classical/PQ separate. | §§5, 10 |
| M4 — write endurance ambiguity | Addressed in text; 100% duty-cycle baseline retained, measured stress accounting and duty-cycle sensitivity; conditional non-SMT model, not physical lower bound. | §§5, 6.2, 10 |
| M5 — topology, cryptographic horizon, long-range and censorship gaps | Addressed in text; common synthetic weight fixtures, classical/PQ split, explicit checkpoint trust, conditional inclusion guarantee. | §§4.2–4.4, 10 |
| P6 — references, power, timing and compatibility | Addressed in text; Bluestreak revision metadata, Lifefin v3 retained with v4 notice and direct-access limitation, 24h DC/AC means and sampled peak, end-to-end clock, legacy ChangesHash context. | §§5, 8, 12 |

Disposition means the requested specification edits are present, not that their feasibility or security has been demonstrated. The supplied second review of v0.2 closed these six findings at specification level and requested the four residual edits recorded in §15 before promotion. RFC-01 comparative research may begin; protocol selection still requires its own review and evidence. Outstanding work includes obtaining the full pinned Lifefin revisions, empirical stake/operator fixtures, physical instrumentation, workload characterization, source audits, benchmark execution and compositional proofs. No downstream implementation or repository publication is authorized.


<a id="rfc-00-section-15"></a>

### 15. Second hostile-review disposition (v0.2 → v1.0)

The supplied second review approved promotion after R1–R4. The following are textual dispositions, not empirical validation. The eight invariants, continuous 150 TB/year host-write target, 100/25 Mbps total traffic envelope, classical/PQ separation, hybrid-testbed minimum and original review record are retained.

| Finding | Disposition | Location |
|---|---|---|
| R1 — 25 Mbps egress arithmetic | Added 26.04 Mbps one-copy-plus-control case, remaining egress budgets and candidate relay/consumer topologies; no relay trust exemption. | §5 |
| R2 — epoch reconfiguration and churn | Added 10% reference membership churn, weight shifts, authenticated handoff, in-flight certificate obligations and adversarial transition fixtures. Conditional liveness and safety rather than an unconditional no-stall claim. | §§4.2, 7, 10 |
| R3 — bootstrap time vs active-state volume | Bound 30-minute gate to the shared 10M-account fixture, require manifest and measured size; separate normalized larger-state results; 22.5 GB absolute / 20.25 GB illustrative wire ceiling. | §10 |
| R4 — clocks and citation hygiene | Added clock drift/NTP threat and logical-vs-wall-clock obligations; replaced mirror with canonical arXiv landing page and verified version history. | §§4, 10, 12 |
| Additional comparative baseline | Added Autobahn as an existing reference protocol, not a selected design or proof of equivalence to Narwhal–Tusk. | §§9, 10, 12 |

**Decision:** Promote this document to v1.0 as the collection's research baseline. RFC-01 comparative investigation and independent SMT profiling can proceed in parallel. No protocol has been chosen; the full pinned research proofs, code-level snapshot completeness, hardware feasibility, economic model and seam composition remain open. This revision did not execute tests, publish a GitHub tag, modify developer repositories, or independently validate the second review's empirical claims. A revision of these requirements must be versioned and justified rather than silently changing a benchmark.

[Return to contents](#contents)

---

<a id="rfc-01"></a>

## Part 2 — RFC-01 — Modern Meta-DAG Consensus

**Collection:** Network of Momentum Meta-DAG Consensus Research  
**Version:** 1.0 — reviewed comparative research specification; Stage 0 authorized  
**Research attribution:** TminusZ  
**Date:** 2026-12-03  
**Governing baseline:** `NoM_Meta_DAG_RFC-00_v1.0_tminusz.md`  
**Status:** Independent, non-authoritative research. No protocol selection, implementation, spork authorization or benchmark result.

<a id="rfc-01-section-1"></a>

### 1. Research question and scope

Can a modern consensus protocol realize Kaine's historically proposed meta-DAG while allowing a Raspberry Pi 5 to independently verify native execution and consensus within RFC-00's resource envelope? Compare existing designs before modifying them. Ordering throughput is not execution throughput, and neither is the number of complete Send+Receive payments. Specialized Sentinel dissemination is a candidate integration, not part of the published protocol guarantees. Project Zeno remains an independent research track.

The immediate deliverable is a comparative screen, not a new consensus algorithm. A candidate may fail a stated engineering budget without being cryptographically insecure. No candidate has demonstrated full RFC-00 compliance.

<a id="rfc-01-section-2"></a>

### 2. Pinned evidence and provenance

- Kaine, March 28–29, 2023: [roadmap](https://t.me/zenonnetwork/275986), [meta-DAG selection](https://t.me/zenonnetwork/276762). Community archive establishes historical direction, not an implementation proof.
- Danezis et al., [Narwhal and Tusk, v4](https://arxiv.org/abs/2105.11827v4), 2022-03-16. Canonical abstract and revision inspected; published EuroSys 2022. Multi-worker benchmark is a dissemination/ordering benchmark, not a full Zenon execution benchmark.
- Polyanskii, Vorobyev, Müller, [Bluestreak](https://eprint.iacr.org/2026/898), revision 2026-10-07. Canonical abstract and revision inspected. Preprint; 320 B average metadata at 400 validators in reported experiment, not a universal wire-size bound. Sparse references, claim verification and pull-based pacemaker are part of the design.
- [Autobahn](https://arxiv.org/abs/2401.10369), [v4](https://arxiv.org/abs/2401.10369v4), 2025-01-20; SOSP 2024, [DOI](https://doi.org/10.1145/3694715.3695942). Revision date and mechanism details are independently reported by the second reviewer; full-text retrieval and verification by this author remain outstanding. [Author-hosted paper](https://www.cs.cornell.edu/lorenzo/papers/Suri24Autobahn.pdf) indexed excerpts support the lane and PoA description. Author-PDF equivalence to v4 remains unverified.
- Zhang et al., [Lifefin v3](https://arxiv.org/abs/2511.15936v3), 2026-11-01; [v4](https://arxiv.org/abs/2511.15936v4), 2026-12-01. v4 canonical abstract and history inspected; v3 indexed excerpts inspected. Demonstrations concern Sailfish and Mysticeti, not a proved Bluestreak/Autobahn integration. Revision comparison remains open.
- [Dugong: Composing Uncertified DAG Consensus](https://arxiv.org/abs/2611.27473), v1, 2026-11-20. Newly identified preprint, indexed descriptions indicate a parameterized comparison of uncertified DAG protocols; investigate its Rust simulator as a possible reusable methodology, not an endorsed solution. The second reviewer identifies the associated [Lean 4 formalization](https://github.com/gdanezis/lean-dag/tree/48aa36c), including Mysticeti and Bluestreak (reported two references in non-leader blocks). Pin the full commit SHA and audit definitions, axioms, theorem coverage and assumption alignment with Zenon’s network, weighted quorum and wire model. Kernel verification, including AI-assisted proofs, is not deployment safety evidence. These repository details are reviewer-reported pending direct inspection.
- [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), ML-DSA signature sizes used for sensitivity calculations; not a deployed Zenon signature scheme.

Full pinned texts, checksums, theorem-level audits, source commits and reproduction of the results are outstanding. No full proof audit is claimed. All numeric scenarios below are conditional analytical estimates unless explicitly described as published measurements.

<a id="rfc-01-section-3"></a>

### 3. RFC-00 compliance and threat fixtures

Use A: 100 identities, top 10% hold 40% weight; C: 200, top 10% hold 25%; B: 400, top 10% hold 25%. Equal within each stratum. Also run equal-weight controls. Separate 20% Byzantine voting-weight tests from the candidate's actual identity-threshold assumptions. Concentrated and dispersed adversaries, correlated operators, threshold and beyond-threshold stress, authenticated epoch transitions, 10% churn, clock skew, targeted leader unavailability and pre-GST scheduling are required. Do not equate Byzantine identity count with weight. A valid equal-weight result is not evidence for weighted DPoS. For identity-based baselines, pin the exact supported N and f and quorum rules; if the implementation requires N=3f+1, use the nearest supported diagnostic size and disclose the difference. Do not use rounded quorum approximations as protocol rules.

Reference Pi: four Cortex-A76 cores, 8 GB RAM, NVMe, active cooling. Full node verification, 6.5 GB process RSS, 1 TB active storage, 150 decimal TB/year host-write target at continuous declared load, 12 W DC / 15 W AC 24h means, 16 W DC sampled peak. Shape 100 Mbps ingress / 25 Mbps egress; control <=15 Mbps per direction including framing and recovery. For large committees use >=3 physical voting/full-validating Pi nodes among emulated peers, with physical hardware metrics only from those Pi devices. 100–250 ms RTT; report actual topology, loss, jitter, placement and all interfaces. This does not establish all-Pi deployment performance.

Horizons C and Q remain separate. No downgrade or claim that a classical threshold signature or random coin is quantum-safe. Report total transmitted bytes, not just application-level metadata. RFC-01 primarily owns consensus; RFC-02 availability and RFC-03 resource control jointly own their respective seams. RFC-04 execution and RFC-05 recovery requirements cannot be waived.

<a id="rfc-01-section-4"></a>

### 4. Candidate analysis

<a id="rfc-01-section-4-1"></a>

#### 4.1 Narwhal–Tusk (historical baseline)

Narwhal separates reliable dissemination and causal history from ordering; Tusk uses randomized asynchronous ordering. Original reported Tusk performance ~160k opaque transactions/s at ~3s latency; ~600k with additional workers is a Narwhal-HotStuff result, not single-Pi Tusk execution. No fixed round duration or bound on asynchronous termination follows from the paper. Certified DAGs may reference previously cached certificates by identifier; charging every parent its full signature set on every reference is not a universal lower bound. Count header proposals, votes, certificate broadcasts, references, coin shares, retrieval and worker messages independently. The §5 unaggregated scenario charges 32 bytes per cached parent identifier and 66 bytes per signature/index in the vertex’s own certificate; it does not retransmit the parent certificates. Whether this encoding and rate match a real client remains open. Audit weighted threshold randomness and certificate verification, garbage collection, availability and reconfiguration. Retain even if the initial residential bandwidth model fails.

<a id="rfc-01-section-4-2"></a>

#### 4.2 Bluestreak (sparse DAG baseline)

Uses sparse non-leader ancestry, a richer leader vertex and verification of referenced claims; missing history/votes can be pulled. Published abstract gives constant amortized block metadata and quadratic aggregate happy-path round communication. This means linear average per-node metadata under ideal distribution, not an O(N) worst-case guarantee. 320 B/block is an observed average, not a fixed maximum. A leader's O(N) header can concentrate O(N^2) egress if sent directly to every peer; §5.1 quantifies this conditional bottleneck. Forwarding or tree routing must be costed and tested, including when a residential Pi is the leader or an overloaded forwarding node. Pull traffic, equivocations, delayed claims, recovery and partial synchrony may materially change the result. Test sparse leader suppression and targeted clock/network failures. Lifefin adaptation is unproven; first determine whether the inflation attack applies under actual admission and round-advance rules.

<a id="rfc-01-section-4-3"></a>

#### 4.3 Autobahn (lane and cut baseline)

Asynchronous per-replica data lanes chain proposals and certify them with availability votes; partially synchronous ordering finalizes cuts across lane tips. A PoA with f+1 full-data holders ensures at least one correct holder under the equal-identity fault model and retention assumptions; it does not imply every validator stores the payload at certification. The reviewer reports a single-phase optimistic cut path, a slow path with Confirm/CommitQC, and a tunable lane-coverage trigger in v4; verify exact conditions and message paths during Stage 0. Recovery round trips may be independent of backlog length, but bytes and processing time are not. Preserve original N lanes for baseline evaluation. A Zenon variant with L independent Sentinel lanes (16, 32, N as sensitivity points) is a new architecture: separate producer eligibility, consensus membership, availability signer population, and execution validation. Lower L does not reduce cut quorum size or vote transport automatically. RFC-02 must establish encoding soundness, unique shares, reconstruction, retention, censorship bypass and handoff. No claim of 1-to-1 security equivalence to Autobahn.

<a id="rfc-01-section-4-4"></a>

#### 4.4 Hybrid sparse DAG (deferred candidate)

Do not implement a custom hybrid as the baseline. Compare existing protocols and examine Dugong and Lifefin as relevant composition literature. For a hybrid prove cross-mode agreement, monotonic committed history, boundary leader constraints, view/certificate carryover, consistent fallback entry/exit, bounded admission during asynchrony, recovery after delivery resumes, and safe epoch transitions. Local timer or memory pressure may trigger a recovery request, never unilateral canonical history changes. No unconditional liveness during permanent partition. A hybrid requiring an incompatible coin, certificate or sync model must disclose the conflict.

<a id="rfc-01-section-5"></a>

### 5. Conditional bandwidth, cadence and CPU screen

Let N be validator identities, r average produced vertices per identity per second (not a universal protocol round rate), M average serialized metadata bytes per vertex and h=1.15 assumed framing multiplier. In a model where every peer receives exactly one object from each other peer, the incoming vertex stream is B=8 h r (N-1) M / 10^6 Mbps. This omits other protocol messages, and is neither an actual egress measurement nor a universal minimum for every protocol. Aggregate replicated vertex traffic is proportional to N*B; direct leader fanout and pull patterns must be separately evaluated. A 250 ms round is a scenario, not a proven WAN cadence or prerequisite for a particular finality time. Count unique received bytes, actual total received bytes, per-role egress and peak leader/recovery traffic.

Retained common-rate sensitivity at r=4 (not a selection gate; see §5.3 for latency-normalized, protocol-specific comparisons): Tusk Ed25519 M=200+(2/3)N*(32+66), aggregated M=350+(2/3)N*32, Autobahn all-N M=160+(1/3)N*66 (all supplied assumptions; no source-verified encoding or message-rate claim). The 98 B term models a 32 B parent identifier plus a 64 B signature and 2 B signer index in the vertex’s own certificate, with approximately 2N/3 of each; fractional counts are a smooth size model, not a valid quorum encoding. Cache misses and other votes are additional. Dense comparison interpolates 2500, 5000, 13000 B for N=100,200,400. Bluestreak M=320 B held constant as sensitivity. These are not directly comparable full protocol traffic estimates. The decoupled lane design lacks a justified wire model and is not assigned a pass.

| Conditional model | A: 100 | C: 200 | B: 400 |
|---|---:|---:|---:|
| Tusk unaggregated scenario | 24.53 Mbps | 97.15 Mbps | 386.66 Mbps |
| Tusk aggregate scenario | 9.05 Mbps | 33.81 Mbps | 130.44 Mbps |
| Dense DAG scenario | 9.11 Mbps | 36.62 Mbps | 190.88 Mbps |
| Autobahn all-N scenario | 8.60 Mbps | 33.39 Mbps | 131.56 Mbps |
| Bluestreak 320 B scenario | 1.17 Mbps | 2.34 Mbps | 4.70 Mbps |
| Sparse + ML-DSA-44 (one replaced signature) | 9.75 Mbps | 19.60 Mbps | 39.29 Mbps |
| Sparse + ML-DSA-65 (one replaced signature) | 12.99 Mbps | 26.11 Mbps | 52.35 Mbps |

At N=400, the sparse classical vertex-only model is 4.70 Mbps, while replacement of one 64 B signature with ML-DSA-44 or -65 gives 39.29 or 52.35 Mbps. No public-key overhead, votes, retransmissions or proof bytes included. PQ substitution is an illustration, not a secure construction; other primitives (including coins and availability commitments) require separate evaluation. At fixed 4,000 blocks/s and 345 B/block, one unframed payload stream is 11.04 Mbps independent of r (before batching/framing changes); modeled vertex control traffic is linear in r at fixed N and M. Actual control bytes may change with the workload, batching, certificate contents, or recovery behavior. One outgoing payload copy plus 15 Mbps control exceeds 25 Mbps. Payload consumer vs relay nodes must be measured separately. A consumer must still independently verify native execution and cannot trust the relay.

For each protocol derive counts per message type (serialized header, vote, certificate, reference, cut, view-change, fallback, coin, retrieval, ack, worker proof), sender role, fanout and rate, including duplicate messages and cache misses. Use exact implementation serialization and packet captures. Compute per-node ingress and egress; report median, maximum and leader/worker peak separately. For sparse claims, verify all relevant dependencies, not merely signature on the referencing vertex. A model that exceeds a budget can reject that particular configuration, not the entire protocol family.

<a id="rfc-01-section-5-1"></a>

#### 5.1 Per-role peak egress and leader serialization

For a leader vertex of L bytes, direct transmission to F recipients consumes 8hLF bits at the sender; serialization time in ms is 8hLF / 25,000 on an otherwise idle 25 Mbps uplink. These are illustrative full-header sizes supplied by review, not inspected wire encodings. Assume all copies are serialized through one shaped link. This is a local send-completion floor, not an end-to-end round duration; background traffic, pacing, propagation, authentication, and recovery add costs.

| Identities | Leader bytes (scenario) | Direct N-1 copies (ms) | 4 first-hop copies (ms) | 8 first-hop copies (ms) | Illustrative balanced tree depth (4 / 8 branching) |
|---:|---:|---:|---:|---:|---:|
| 100 | 2,800 | 102.0 | 4.1 | 8.2 | 4 / 3 |
| 200 | 5,500 | 402.8 | 8.1 | 16.2 | 4 / 3 |
| 400 | 12,000 | 1762.0 | 17.7 | 35.3 | 5 / 3 |

At N=400 and 10–13 KB leader sizes the direct-send floor ranges from 1.468–1.909 s. The 12 KB scenario requires 44.05 Mbit of egress, or 1.762 s at 25 Mbps, before other traffic; this cannot fit a 250 ms slot on that link. At N=200 it is 403 ms. The 15 Mbps control-plane sustained cap still applies even when the instantaneous total link is 25 Mbps. A 25 Mbps shaped link cannot burst beyond its configured allowance except as explicitly measured in its shaping queue. Evaluate competing traffic, queue occupancy, and short-window peaks; report the 1 s and 60 s windows required by RFC-00. Repeat with control service restricted to the remaining link budget (e.g., 15 Mbps, multiplying serialization time by 25/15).

A four- or eight-way dissemination tree reduces the leader's own upload to a few copies, not the aggregate transmission requirement. Idealized depths in the table are ceil(log_k N), not guarantees about actual routing; forwarding can be pipelined, and paths must be measured. A simple store-and-forward path model sums per-hop one-way propagation, serialization, queuing and verification. With symmetric 100–250 ms RTT, one-way propagation sensitivity is 50–125 ms per hop; asymmetric delays and retrieval round trips can be larger. At 400 peers an eight-way tree with three hops and a full 35.3 ms local fanout service budget per hop would give ~256–481 ms for a conservative serial path scenario before other delays; this is neither a measured value nor a lower bound on pipelined delivery. A Sentinel relay tier changes the available fanout and fault domain; it must not be presumed trustworthy, cost-free or a mandatory bottleneck. Compare direct, bounded-fanout redundant trees and independently provisioned Sentinel relays under the same link shapes. Verify authenticated claims, redundant paths and user bypass (RFC-02). Include relay infrastructure costs, withholding, pull bursts, and peak egress at both leader and forwarder. No sparse design passes on average ingress alone. An unredundant eight-way tree can lose roughly one eighth of recipients if a first-hop forwarder withholds. Evaluate redundancy c=2 and 3 via disjoint paths or bounded gossip: fully replicated trees multiply first-hop and aggregate bytes by c, but neither value guarantees Byzantine resilience without a connectivity and fault-placement argument. The 44.05 Mbit direct-broadcast scenario requires 2.94 seconds of a 15 Mbps control budget; at 25 Mbps line rate it takes 1.76 seconds and violates a 15 Mbps one-second window if sent continuously at line rate. Measure actual sliding-window traffic rather than interpreting 2.94 seconds as the duration of a violation.

<a id="rfc-01-section-5-2"></a>

#### 5.2 Control-plane CPU and cryptographic verification

A fresh-signature accounting scenario assumes every peer produces r=4 objects/sec and every received object requires verifying its own certificate once, without batching or cache hits. For the illustrative equal-identity fixture use f=floor((N-1)/3), PoA q=f+1, and a certificate with q=floor(2N/3)+1; these counts are scenario inputs, not a proof of the actual candidate quorum rules. At r=4 the incoming stream contains 4(N-1) objects/s. The following counts are signature verification requests, not CPU utilization measurements. They exclude individual proposals, votes, leader cuts, coin shares, recovery, duplicates, signing and native execution.

| Scenario | A: 100 verifications/s | C: 200 verifications/s | B: 400 verifications/s |
|---|---:|---:|---:|
| Sparse, one signature/vertex | 396 | 796 | 1,596 |
| Autobahn car PoA, f+1 signatures | 13,464 | 53,332 | 213,864 |
| Tusk certificate, strict >2N/3 signatures | 26,532 | 106,664 | 426,132 |
| Sparse ML-DSA, one signature/vertex | 396 | 796 | 1,596 |

The review's 24k–40k Ed25519 checks/s across four Cortex-A76 cores is an **unmeasured sensitivity assumption**, not a verified hardware limit. If it held for the actual implementation under concurrent work, the sparse N=400 control stream alone consumes ~4–7% of aggregate four-core verification capacity, and 4,000 additional native signature checks bring that illustrative share to ~14–23%. Tusk's 426,132 and Autobahn's 213,864 fresh-signature scenarios far exceed that assumption. This rejects only the specified verification workload on that assumed capacity. In reality locally observed votes may already be validated and reused when a certificate arrives; the signer set and signed transcript must be bound to the cache entry, including epoch/domain. Count cache hits/misses, batching, malformed-batch fallback and replay-induced revalidation, and separately charge votes at certificate collectors. Treat batch acceleration as measured, not assumed, and test attacker-driven invalid batches and cache eviction. For a per-core measured rate V, a stream of x fresh checks/s costs x/V core-equivalents; add signing, decode, dependency checks, aggregation, crypto hashing, execution and SMT workloads without double-counting. The integrated four-core budget is not exclusively available to consensus.

For aggregated BLS certificates, the model requests 396 / 796 / 1,596 certificate verifications/s at A/C/B, **not necessarily one pairing operation per certificate**. Measure pairing or multi-pairing cost, hash-to-curve, signer bitmap parsing, proof-of-possession and subgroup checks, public-key aggregation/cache behavior, and signature aggregation at the collector. A naive q-key aggregation for every uncached certificate can involve roughly q-1 group additions per certificate (e.g., 1,596*266 = 424,536 additions/s at N=400); actual group (G1/G2), algorithm, reuse and number of pairings depend on the selected scheme. Threshold signatures have distinct setup, share verification, reconfiguration and coin costs. BLS is classical-only here; no aggregation security or PQ readiness is inferred.

Under Horizon Q the sparse example still requests 1,596 checks/s at N=400, now using ML-DSA rather than Ed25519. The review's proposed 10–25% CPU share is not accepted without measurement. Benchmark ML-DSA-44/65 using exact libraries and flags on physical Cortex-A76, including verification, signing, key decoding, caching, invalid inputs and real memory/thermal conditions. Use the exact proposed protocol encodings, not an assumed universal signature substitution. Benchmark separately and concurrently with 500/2,000/4,000 native blocks/s, including payload witness verification, execution and state commits. Record per-role core-ms/message, effective throughput and tails, CPU frequency/throttling, allocation and queue depth. For every resource report observed ceilings under both cold and warm conditions. A standalone crypto microbenchmark cannot establish integrated RFC-00 compliance.

<a id="rfc-01-section-5-3"></a>

#### 5.3 Latency-normalized cadence screen

For the conditional vertex-only model, r_max = 15 / [8h(N-1)M/10^6]. This is the maximum incoming object rate per peer/s when the entire control budget is assigned to this one stream; reserve capacity for other messages and retransmission before choosing any actual cadence. It does not constrain outgoing role bursts or total traffic by itself.

| Conditional model | A: r_max | C: r_max | B: r_max |
|---|---:|---:|---:|
| Tusk unaggregated | 2.446 | 0.618 | 0.155 |
| Tusk aggregate | 6.632 | 1.775 | 0.460 |
| Dense DAG | 6.588 | 1.639 | 0.314 |
| Autobahn all-N cars | 6.978 | 1.797 | 0.456 |
| Sparse classical | 51.466 | 25.604 | 12.770 |
| Sparse ML-DSA-44 | 6.154 | 3.062 | 1.527 |
| Sparse ML-DSA-65 | 4.620 | 2.298 | 1.146 |

Use a **latency-normalized comparison** rather than requiring r=4 of all protocols. For a synchronous no-queue sensitivity only, define d as the number of sequential round intervals on the transaction's ordering critical path and E as submission/admission, DA, native execution and durable-finality time not overlapped with that path. The one-second Send target implies r_required >= d/(1-E) when E<1 s and r is the actual round cadence. Report d, E, their trace evidence, and overlap explicitly; actual asynchronous latency is not a deterministic d/r bound. As a common planning sensitivity use E=0.45 s (unmeasured), leaving 0.55 s for ordering. A two-interval path needs 3.64 rounds/s, a three-interval path needs 5.45, and a 4.5–7 mean-round scenario needs 8.18–12.73. No candidate's measured d or E is asserted by these numbers.

| Latency-normalized scenario | r required for ~1 s Send with E=0.45 s | B: modeled r_max | B: illustrative ordering time at r_max |
|---|---:|---:|---:|
| Tusk unaggregated, d=4.5–7 sensitivity | 8.18–12.73 | 0.155 | 29.0–45.1 s |
| Tusk aggregate, same d | 8.18–12.73 | 0.460 | 9.8–15.2 s |
| Sparse classical, d=2–3 sensitivity | 3.64–5.45 | 12.770 | 0.16–0.23 s |
| Sparse ML-DSA-44, same d | 3.64–5.45 | 1.527 | 1.31–1.96 s |
| Sparse ML-DSA-65, same d | 3.64–5.45 | 1.146 | 1.75–2.62 s |
| Autobahn all-N lanes | separate car and cut rates; derive cut critical path | 0.456 cars/s/peer (car-only model) | not inferable from car rate |

Numbers are rounded; d=4.5–7 is a reviewer-provided Tusk sensitivity, not a newly verified theorem or worst-case bound, and d=2–3 for sparse DAGs is an illustrative path, not a claimed property of Bluestreak. Rates above the achievable WAN round cadence cannot be credited. In particular the sparse classical 12.77/s ceiling is a bandwidth-only arithmetic result, not a credible global 78 ms round guarantee. For Tusk evaluate lower-rate 1.5–2/s scenarios as well as its published benchmark conditions; at N=400 even halving r=4 does not make the illustrative unaggregated/aggregated encodings compliant. Preserve any alternative encodings that may improve the result.

For Autobahn model independent car production r_car, tip-cut proposal/commit rate r_cut and view-change/retrieval traffic. At 4,000 native blocks/s spread uniformly over 400 lanes, the average lane carries 10 blocks/s: r_car=1 or 2 means average 10 or 5 blocks/car (before skew). In the car-only all-N scenario at N=400 this still implies 32.89 or 65.78 Mbps; r_car must fall below 0.456 even before reserving cut/vote overhead. It may increase waiting for a car to become available even if cut ordering is fast. Model separately batching deadlines, uneven lane loads, empty lanes, certificates and burst backlog. A generic full model is B_total = B_cars(r_car) + B_cuts(r_cut) + B_votes + B_recovery + B_other, counted per direction and role. Separate B_cuts into optimistic one-phase and slow-path Confirm/CommitQC traffic, including votes, path frequencies and recovery; model the lane-coverage threshold and timeout behavior rather than assuming fixed periodic cuts. Derive each term from the manifest, not an assumed O(LN) reduction. L=16–32 Sentinel lanes is a separate candidate requiring its own availability and composition proof; no numerical pass is assigned.

At N=400, r=1 yields 9.82 and 13.09 Mbps for sparse ML-DSA-44/65 vertex-only incoming traffic. It may fit that isolated 15 Mbps budget but leaves only 5.18/1.91 Mbps for other control ingress and says nothing about egress or signatures on native blocks. For d=2–3 the illustrative ordering interval is 2–3 s before execution; report slower Horizon Q performance rather than promise ~1 s. All rate sweeps must record actual Send/Receive latency, admitted versus completed throughput, and resource use. A candidate meeting a lower-rate target remains informative; it does not pass the stretch target by relabeling it.

At idle and 5 complete payments/s, measure actual vertex/cut production, empty rounds and headers, bandwidth and P50/P99 Send finality. Compare continuous cadence, idle backoff and coverage-triggered cuts; distinguish DAG rounds from canonical Momentum headers. At four rounds/s there are 126,144,000 round intervals/year, not necessarily that many checkpoint headers.

<a id="rfc-01-section-6"></a>

### 6. Finality and execution integration

Measure submission to ordered digest, ordered digest to fully available data, execution validity and durable commitment, then automated Receive submission and execution finality. Preserve original RFC-00 clock rules. Report distribution of each interval and end-to-end P50/P95/P99, including failed, censored or timed-out attempts. Do not infer latency from multiplying RTT by a nominal round count without checking actual dependencies, pipelining and scheduling. Autobahn's cut and Tusk/Bluestreak commits only order input; invalid account blocks require deterministic rejection semantics. Test same-account conflict, cross-wave pending receives, Plasma mutations and shared contracts with RFC-04. Offered 4,000 blocks/s mixed load is not 2,000 completed payments/s. Ordering-only traffic is labeled separately.

<a id="rfc-01-section-6-1"></a>

#### 6.1 MomentumAcknowledged and dual-ledger anchoring

Zenon account blocks reference a MomentumAcknowledged hash and height. A new consensus must define the authenticated object used by account blocks and preserve deterministic validation of acknowledgments, causal dependencies, freshness/expiry, Plasma and epoch accounting, and canonical block identity. Compare (A) one canonical Momentum per executed/committed wave; (B) fast ordered/executed waves with periodic canonical Momentum checkpoints; and (C) a versioned acknowledgment reference to an authenticated executed wave, with separate checkpoint headers. These are candidate designs, not compatible changes by default. An ordered-but-unexecuted batch digest cannot silently replace a valid acknowledged state. Audit existing validator, wallet/RPC, embedded contracts, reward/epoch and spork call paths before selecting semantics. Option B must explicitly establish whether Receive blocks may acknowledge an authenticated uncheckpointed executed wave or must await the next canonical Momentum; the latter can add nearly a full checkpoint interval, subject to actual validation semantics. If checkpointing delays when recipients can use funds, include that wait in finality rather than claiming the ordering latency as spendability.

At a 10 s checkpoint interval there are 3,153,600 headers/year; at 500 ms, 63,072,000 (20x); at 250 ms, 126,144,000 (40x), assuming continuous production and one header per wave. Bytes, sync cost and proof overhead depend on actual encoding and pruning. A faster header count is not itself a failure: compare authenticated header accumulation, retained history, proofs of canonical ancestry, rollback/retention policy, and snapshot bootstrap with RFC-05. Distinguish logical time/epoch length from header counts; do not speed up rewards or spork schedules by accident. Test stale acknowledgments, restart, old-epoch references, and cross-client parity through transitions. Maintain native Send and Receive execution rules and define upgrade compatibility before any implementation proposal.

<a id="rfc-01-section-7"></a>

### 7. Weighted voting, recovery and reconfiguration proof obligations

For each candidate define exact quorum intersection for a fixed membership, author/weight mapping, adversarial budget, certificate serialization, duplicate prevention, leader and coin selection and progress threshold. Strictly >2/3 weight quorums intersect in >1/3 weight; this arithmetic alone does not prove safety of round-based support, skip rules, chain quality, random coins or epoch transitions. Identity-count properties may fail with concentrated weights; use separate adaptation proofs. Authenticate old-to-new committee handoffs, preserve all decided history and outstanding availability obligations, define stale messages and retiring-key treatment, and specify who certifies the first new-epoch decision. Test 10% churn plus weight shifts, late certificates, lagging new peers and fallback in flight. Avoid a hidden requirement for an external trusted coordinator.

<a id="rfc-01-section-7-1"></a>

#### 7.1 Weighted proposer scheduling

In Regime A, compare identity-uniform rotation/selection and weight-proportional scheduling with identical weighted membership and fault seeds. With 10 of 100 identities holding 40% weight, the top stratum receives 10% of slots under uniform identity scheduling and an expected 40% under proportional scheduling; the remaining 90 identities receive 90% or 60%, respectively. Five concentrated top-stratum Byzantine identities hold 20% weight but receive 5% or an expected 20% of slots in these models; 30 bottom-stratum identities can hold 20% weight and receive 30% or an expected 20% of slots. These are arithmetic slot shares, not censorship probabilities. Exact low-weight eligibility, admission/collateral, independent operator count, scheduling predictability, and quorum assumptions matter. A weighted schedule is not automatically valid under an identity-based proof, and an identity schedule is not automatically insecure. Define chain quality, leader availability and fair inclusion; compare concentrated/dispersed Byzantine placement, correlated outages, targeted leader suppression and epoch churn. For randomized leaders distinguish expected share, variance, adversarial predictability, randomness/coin assumptions and Horizon Q. Report leader frequency, P95/P99 latency, longest progress gaps and inclusion tails. Test both schedules only where supported or label the adaptation unproven; prove safety/liveness for any changed schedule. Neither schedule is selected in advance.

For Lifefin-style threats, instrument uncommitted vertices, post-order queue, memory, bytes, progress and recovery. Require deterministic consensus-level admission/GC rules and a proof that recovery cannot conflict with the normal path. A bounded local queue or successful short test is insufficient; a resource cap must not permit an adversary to indefinitely crowd out honest input. Include direct user bypass/fair inclusion with RFC-02/03. Retain long-range recovery and clock assumptions from RFC-00; logical rounds and local monotonic timers must not be conflated.

<a id="rfc-01-section-8"></a>

### 8. Experiment protocol (not executed)

**Stage 0 — analytical and discrete-event pre-screen.** With the second review approved subject to these edits, pin the full literature and exact implementation source; then construct the per-message manifest, including message size, type, role, recipients, rate, cache state, signature checks, encoding, and adversarial path. Evaluate Dugong or another pinned simulator only for comparative message counts, modeled delays, pull-storm amplification, cadence, and weighted proposer schedules across A/C/B. Validate modeled counts against instrumented implementations before relying on them. Simulation cannot satisfy the physical Raspberry Pi CPU, RSS, NVMe, power or integrated hardware gates, nor prove correctness. No manifest or simulator has been built or run in this revision. Stage 1 must not start until review closes and Stage 0 findings are documented.

**Stage 1 — diagnostic and physical-in-the-loop experiments.**

1. Pin implementation, compiler, dependency revisions and serialization; publish manifest, seed, traffic matrix, workload and hardware instrumentation. Capture baseline idle traffic and per-message wire sizes. Use deterministic test keys only; no production Pillar keys.
2. Compare original equal-weight implementations at N=100,200,400 (or explicitly documented supported sizes) before proposing weighted variants. Equal-weight runs are diagnostic only, establishing implementation behavior against published baselines; they earn no A/B/C weighted compliance credit until candidate-specific proofs and weighted fixtures run. Sweep offered load and batching, and observed round cadence rather than forcing common artificial cadence. Run no-fault and specified within-threshold Byzantine cases. Record failures outside fault bounds separately.
3. Run hybrid physical-in-loop N=200 and 400 with >=3 physical voting/validating Pi nodes; rotate leader and weight positions. Specifically require actual physical Pi leader slots in each supported regime and report leader serialization/queue delay, local send completion, peer reception/availability, round completion, per-role CPU and short-window egress (direct vs. tree/relay). Include Pi forwarding roles, concurrent traffic, and compare identical workloads and failure schedules. Use measured RTT, asymmetric shaping, loss and jitter. Document actual cloud topology and resource contention. If implementation only orders dummy batches, no full-node hardware pass can be awarded.
4. Reference load: idle (zero offered payments), 5, 250, 1,000, 2,000 complete payments/s for integrated native tests; matching account-block rates, plus separate mixed-contract and invalid-work tests. Report idle bandwidth, empty-round/header rate and low-load P50/P99 Send finality (no latency sample at zero submissions). Use 10M-account fixture and RFC-04 dependency rules for integrated runs. 60-minute bounded-resource recovery test and 24-hour sustained integrated test; track drained backlog after test. Run multiple fixed seeds and publish raw logs.
5. Inject leader outages, pre-GST delayed delivery and valid DAG flooding, asymmetric queue exhaustion, missing chunks, overload, censorship, clock drift, crash/restart and epoch churn. Add a Byzantine pull-storm fixture: within declared identity and weight bounds (including the 20% weight scenario where supported), schedule withheld or delayed valid dependencies/claims and repeated synchronized retrieval attempts, including skew toward a physical Pi leader or forwarder. Measure request/response duplication, byte and CPU amplification, queue depth, fair service, 25 Mbps egress and progress recovery. Separate valid dependency retrieval from malformed/rejected traffic; verify that rate limiting or backpressure preserves the consensus/resource seam. Run only in isolated authorized testbeds. Recovery is measured after declared delivery conditions resume, never asserted under permanent partition. Include delayed old-epoch certs and cross-mode fallback if supported.
6. Independently check finalized ordered logs and executed state commitments across all honest clients, including delayed peers after recovery. Measure CPU per role, RSS/system memory, per-direction full wire traffic, thermal and power, NVMe host writes, latency tails, inclusion and missed progress. A protocol safety proof and independent code review remain required even if tests pass.

Acceptance: exact RFC-00 limits apply; publish every missed gate without retuning it away. Control-plane-only pass is provisional and does not imply full-system compliance. A weighted variant or Sentinel lane adaptation cannot inherit the published protocol's proof without demonstrating the changed assumptions. No protocol selected until evidence and review justify it. See §9 decision rules; no simulator, diagnostic, or control-plane-only pass counts as full-system compliance.

<a id="rfc-01-section-9"></a>

### 9. Disposition and open work

| Candidate | Current disposition | Blocking evidence |
|---|---|---|
| Narwhal–Tusk | retain historical baseline | exact message accounting, weighted/random coin, large-N measurement |
| Bluestreak | high-priority comparison | leader egress, recovery and claim-fetch costs, weighting, churn |
| Autobahn | high-priority comparison | pin full revision, vote/cut accounting, backlog resource bounds |
| Sentinel lane adaptation | research hypothesis | RFC-02 availability/inclusion and separate composition proof |
| Hybrid sparse DAG | deferred | necessity, composition proof, bounded recovery |
| Dugong | literature/methodology watch | inspect full paper, simulator and pinned Lean definitions/proofs; determine assumption alignment and relevance |

<a id="rfc-01-section-9-1"></a>

#### 9.1 Selection and hybrid escalation rule

Compare Narwhal–Tusk, Bluestreak and Autobahn with original-protocol baselines, then any separately proved Zenon adaptations. Pre-register workloads, cadence/latency targets, budgets, acceptance thresholds, fault schedules and seeds. Classify each candidate/target/horizon as pass, fail, or insufficient evidence. A fail must identify the violated invariant or resource/latency gate and the exact configuration, not merely an inefficient toy model. A missing proof or unexecuted experiment is insufficient evidence, not an empirical failure.

- **Preferred path:** advance an existing protocol (or explicitly proved adaptation) to integration review if it satisfies RFC-00 constitutional requirements and passes weighted Regime A and physical-in-the-loop Regime C within the declared Pi envelope, with independently reproducible results, no unresolved safety/availability/admission/reconfiguration defect, and explicit RFC-02/03/04/05 seam obligations. Among passing candidates compare the same security model, latency, sustained throughput, resource headroom and operational cost; no winner is preselected. This is a conditional research selection, not deployment authorization.
- **Regime B:** run and report N=400 regardless. A B failure does not force a hybrid if a smaller committee cap or separately provisioned relay tier is defensible. Any such restriction must be explicit, justified under RFC-00 economic accessibility and fault/correlation assumptions, and reviewed as a scoped result or amendment if it changes the governing baseline. It cannot be counted as a full A/B/C pass. Independent verification cannot be traded away to meet a number.
- **Hybrid escalation:** only open a custom sparse-fast-path/fallback design if **each** of the three existing baselines has a demonstrated failure of a constitutional obligation INV-01–INV-05 or an independently reproduced failure of either required gate (weighted Regime A or physical-in-the-loop Regime C) under the declared, reasonable tuning range. A proof-level impossibility/incompatibility may establish a constitutional failure; arithmetic for one encoding alone cannot eliminate a family. Record evidence and attempts at remediation. If all candidates merely lack evidence, complete the missing evaluation instead of escalating. A hybrid then requires a new composition proof, resource model and identical experimental gates; it receives no inherited safety guarantee. INV-06–08 remain mandatory in every path.

Next step: Stage 0 full-text and source pinning, theorem-assumption audit and per-message accounting manifest. The second reviewer approved v0.2 subject to R1–R5; Stage 1 remains gated on documented Stage 0 findings and review. Compare original protocols before choosing a hybrid. No new full-text paper retrieval, source-level implementation audit, simulation, hardware test or repository change was performed in this revision. Published results, conditional calculations and engineering hypotheses must stay separate. The objective remains sovereign verification on commodity hardware, not a headline TPS number.

<a id="rfc-01-section-10"></a>

### 10. Hostile-review disposition (v0.1 → v0.2)

| Finding | Change | Remaining verification |
|---|---|---|
| 98 B model precision | §4.1/5 decomposes parent IDs and own certificate signatures | Exact encoding and manifest |
| B1 leader burst | §5.1 direct/4-way/8-way sensitivity; §8 physical leader slots and egress | Actual leader sizes, relay topology, congestion and adversarial recovery |
| B2 CPU screen | §5.2 fresh signature counts, cache/batch and BLS/ML-DSA accounting | Physical ARM64 measurements and implementation paths |
| B3 common cadence bias | §5.3 r_max, explicit latency sensitivity, independent Autobahn car/cut rates | Measured cadence, d/E, integrated latency and actual message rates |
| M1 dual-ledger and weights | §6.1 anchoring options; §7.1 identity/weight scheduling | Code call paths, weighted proofs and epoch tests |
| M2 escalation | §9.1 falsifiable selection and escalation; B-scope restrictions | Pre-registered fixtures, reproducible results, all seam reviews |
| M3 citations and simulator | §2 mirror removed; §8 Stage 0 scope | Exact primary version retrieval and simulator audit |
| Minor tests | §5 payload-rate qualification; §8 diagnostic-only equal-weight runs and pull-storm tests | Experimental evidence |

All supplied review issues are addressed at the specification level, not empirically closed. Reviewer assumptions about crypto speed, leader sizes, round depths and signature counts are preserved as conditional scenarios rather than asserted as measured protocol facts. No change is made to RFC-00 v1.0. The v0.1 document remains unchanged. The v0.2 document remains unchanged. RFC-01 v1.0 is a reviewed research baseline, not an approved protocol; no consensus implementation or network upgrade is authorized.

<a id="rfc-01-section-11"></a>

### 11. Second hostile-review disposition (v0.2 → v1.0)

| Finding | Revision | Outstanding evidence |
|---|---|---|
| R1 literature | Autobahn v4 metadata, fast/slow cut accounting, coverage trigger; Lean audit | Direct full-text and full-commit pinning |
| R2 redundancy | c=2/3 scenarios, fault-placement caveat and sliding-window egress | Byzantine routing and pull recovery |
| R3 idle load | Zero and five payments/s fixtures | Measured idle costs and latency |
| R4 causality | Option B acknowledgment and checkpoint wait | Validator/wallet call-path audit |
| R5 escalation | Symmetric A/C required gates | Independent reproduction |

All five edits are incorporated. The reviewer’s literature findings are attributed rather than represented as newly inspected primary sources. No experiments, manifest construction, repository changes or independent full-text retrieval were performed in this revision. RFC-00 v1.0 remains governing and unchanged. Stage 0 is open; protocol selection remains deferred.

[Return to contents](#contents)

---

<a id="rfc-02"></a>

## Part 3 — RFC-02 — Sentinel Dissemination and Data Availability

**Collection:** Network of Momentum Meta-DAG Consensus Research  
**Version:** 1.0 — reviewed research baseline (amendments R1–R5 incorporated; lossless clean-text export)  
**Research attribution:** TminusZ  
**Date:** 2026-12-03  
**Governing baseline:** `NoM_Meta_DAG_RFC-00_v1.0_tminusz.md`  
**Companion specifications:** `NoM_Meta_DAG_RFC-01_v1.0_tminusz.md`; `NoM_Meta_DAG_RFC-03_v1.0_tminusz.md`  
**Status:** Independent Developer Commons research baseline; non-normative for the deployed network; not an approved implementation specification or maintainer endorsement. No data-availability protocol is selected, no Sentinel collateral or emission changes are authorized, and no availability, relay, or economic guarantees have been experimentally demonstrated. *(Note: Identical locked v1.0 technical specification re-exported cleanly with plain-text numerals/units and formal LaTeX reserved for equations.)*

<a id="rfc-02-section-1"></a>

### 1. Research question, scope and network coupling

Can permissionless, economically bonded Zenon Sentinels absorb high-fanout payload delivery, leader-vertex relaying, and short-horizon data availability so residential Raspberry Pi 5 Pillars remain inside RFC-00's 100/25 Mbps network envelope—**without silently relocating centralization from Pillars to Sentinels**, creating unbounded storage obligations during stalls, or leaving the network unable to process basic native payments during Sentinel degradation?

RFC-02 is independent of RFC-01 as a specification but inseparable from it at the network-design boundary. RFC-01 v1.0 established two concrete pressures that drive Sentinel dissemination research:

1. **Payload egress ceiling (RFC-00 §5 / RFC-01 §5):** At 2,000 complete payments/sec (4,000 account blocks/sec, assumed 345 B/block classical Ed25519), a single unframed payload stream consumes 11.04 Mbps. A residential Raspberry Pi 5 Pillar capped at 25 Mbps total egress cannot simultaneously run a 15 Mbps control plane and re-gossip full payloads to multiple peers.
2. **Leader burst ceiling (RFC-01 §5.1):** Direct all-to-all broadcast of a 12 KB leader vertex to 399 peers consumes 44.05 Mbit (1.762 s serialization on a 25 Mbps uplink before other traffic), requiring either redundant bounded-fanout peer trees or specialized Sentinel relay/worker infrastructure.

Sentinels do not eliminate aggregate network bandwidth; they redistribute delivery load from asymmetric residential uplinks (25 Mbps) onto provisioned Sentinel infrastructure whose full operating cost, operator independence, and failure modes must be audited under `INV-02`, `INV-03`, and `INV-05`. RFC-02 is structurally coupled to RFC-01 (consensus ordering), RFC-03 (bounded resource control, availability credits, and admission), RFC-04 (deterministic execution), and RFC-05 (recoverable snapshot availability).

**Out of scope:** Modifying deployed Alphanet Sentinel collateral or emission splits; turning Zenon into a general-purpose multi-hundred-MB/s external DA network competing directly with Celestia; prescribing Project Zeno's internal rollup DA choices (except where L1 interfaces apply); or claiming that collateral slashing alone guarantees data availability.

<a id="rfc-02-section-2"></a>

### 2. Historical baseline and pinned primary-source evidence

* **Deployed Alphanet Sentinel Baseline:** Under Zenon's Alphanet specification (`embedded.sentinel`), spawning a Sentinel locks 5,000 ZNN and 50,000 QSR collateral. Reported Alphanet protocol issuance distributes 4,320 ZNN and 5,000 QSR per 24 hours across network actors, allocating 13% of daily ZNN (561.6 ZNN/day) and 25% of daily QSR (1,250 QSR/day) to Sentinels as passive archival nodes. Exact active issuance curves remain subject to pinned on-chain contract verification prior to production economic modeling. Currently, no protocol-enforced erasure coding, active availability certification, service verification, or slashing exists on mainnet.
* **Kaine's Historical Role Separation:** The March 2020 Network of Momentum whitepaper positioned Sentinels as specialized transaction intermediaries between user account chains and Pillars, decoupling dissemination workloads from consensus ordering.
* **AVID-M (`arXiv:2110.04371v2`, 2021-10-13 — Yang et al., DispersedLedger):** Hash-based asynchronous Verifiable Information Dispersal (VID) using an $(N - 2f, N)$ erasure code and a 32 B Merkle root commitment; reduces per-message commitment overhead from $O(N)$ (`AVID-FP` cross-checksum) to $O(1)$ with hash-based (Horizon Q candidate) security. Encoding verification is deferred to retrieval unless coupled with pre-certification checks.
* **eAVID (`arXiv:2608.15469v2`, revised 2026-10-08 — Kerur, Malkhi, Reiter):** Asynchronous VID over $N = 3F + 1$ static parties with pairwise authenticated channels and a $(2F + 1, 2N)$ erasure code. Senders assign flexible fragment counts (two fragments per node under pessimistic dispersal). Any two echo quorums of size $2F + 1$ intersect in at least $F + 1$ parties (at least one honest party echoing at most one Merkle root), fixing a unique root $r^\star$. Enforces a deterministic `IsCodeword` re-encoding check during dispersal so non-codeword roots cannot collect a $2F + 1$ `Done` quorum (Lemma 7). Nodes elastically discard redundant local fragments post-dissemination based on authenticated responses across the active responding population, achieving up to 45% steady-state storage savings when all nodes respond while degrading gracefully to 6.9%–14.4% above the $(F + 1, N)$ baseline under adverse conditions. **Audit obligation:** eAVID assumes static membership and equal identity fault bounds ($F < N/3$); mapping its elastic discard predicate onto dynamic, multi-Sentinel Zenon operators requires an explicit proof.
* **ZODA (`ePrint 2025/034`, Jan 9, 2025 — Evans, Mohnblatt, Angeris):** Encodes data matrix $\tilde{X}$ via a randomly perturbed tensor code $G \tilde{X} D_{\bar r} G'^T$ over a finite field extension (e.g., $\text{GF}(2^{128})$ for random diagonal $D_{\bar r}$) with Merkle-committed row hashes, no trusted setup, and plausible post-quantum security. **Deterministic vs. Probabilistic Distinction (M9 / R5):** Unlike eAVID's deterministic codeword re-encoding check, ZODA's Ligero-style subspace proximity check is **probabilistic**—it guarantees that committed matrix $X$ is $q$-close ($q \le d/3$) to a unique valid encoding except with bounded soundness error $p'$ over challenge randomness $\bar r$ and sampled row/column sets $(S, S')$, and its decoder reconstructs with high probability conditioned on prior sampling. A failed equality check $Z_{ij} = g_i^T y_j$ yields a succinct bad-encoding proof. Per R5, the probabilistic soundness budget must account for **cumulative repeated certification events over the network's operational lifetime** (union bound across millions of certified batches per year), not merely the failure probability of a single verification, alongside Fiat-Shamir challenge assumptions and small-batch proof sizes.
* **VID-ST (IEEE S&P 2025):** Formalizes permissionless `Disperse`, `Verify`, and `Retrieve` with four properties—*Termination* (even under a malicious proposer), *Agreement*, *Availability*, and *Correctness*—under dynamic participation.
* **Autobahn PoA (`arXiv:2401.10369v4`) and Sei Giga Sedna Precedent:** Autobahn uses $f + 1$ full-replica votes for a Proof of Availability; Sei Giga's engineering documentation (`docs.sei.io/giga`, Nov 30, 2026) illustrates transitioning from full-batch lane routing to coded symbol bundles (*Sedna*). Neither is assumed secure when transferred to an independent, separately bonded Sentinel population without a dedicated composition proof.

All cited VID protocols assume equal-weight identity bounds ($F < N/3$) and authenticated channels; weighted or multi-Sentinel operator correlation, dynamic membership, and Horizon Q certificate overheads remain open Stage 0/1 audit obligations.

<a id="rfc-02-section-3"></a>

### 3. Architectural separation of network roles

To satisfy RFC-00 §5 (`INV-02`, `INV-03`, `INV-05`), RFC-02 formally distinguishes three operational node profiles:

| Node Profile | Hardware Envelope | Consensus Role | Payload / DA Role | Trust & Verification Boundary |
| :--- | :--- | :--- | :--- | :--- |
| **Payload-Consuming Pillar (Reference Target)** | Raspberry Pi 5 (100/25 Mbps, $\le 6.5\text{ GB}$ RSS ceiling, $\le 12\text{ W}$ DC mean) | Full Meta-DAG voting and native L1 state execution | Downloads certified batches (or reconstructs from Sentinel shares) and executes natively; does **not** re-gossip full payloads to peers | Sovereign verification (`INV-02`); trusts no individual Sentinel or relay |
| **Sentinel Worker / DA Node** | Commodity VPS or higher-uplink home/colo server *(full hardware and egress cost accounted under `INV-05`)* | None (no consensus voting rights) | Ingests user account blocks, pre-filters syntax/Plasma, encodes/disperses batches, signs availability certificates, serves shares and relays leader vertices | Untrusted individually; security relies strictly on cohort fault bounds ($f_s$), verifiable coding, and protocol accountability |
| **Optional Archival / Indexer Node** | High-storage server (multi-TB) | None | Stores long-term pruned history beyond L1 retention horizons | Non-consensus; zero authority over live validation or snapshot trust |

**Core Dependency Rule:** If residential Pillars operate strictly as payload consumers to fit inside 25 Mbps egress, network liveness and recoverability depend on Sentinel availability and relay capacity. RFC-02 must disclose the exact minimum Sentinel population, uplink requirements, and recurring operator cost required to keep the network live at 250, 1,000, and 2,000 complete payments/sec (`INV-05`).

<a id="rfc-02-section-4"></a>

### 4. Generalized distinct-share availability and verifiable coding

<a id="rfc-02-section-4-1"></a>

#### 4.1 Generalized distinct-share reconstruction invariant (B1, M9)

Counting certificate signers alone ($q_s - f_s \ge k$) is mathematically invalid whenever a protocol assigns multiple coded shares per participant (such as eAVID) or relies on elastic pruning across a broader authenticated responding set outside the original certificate quorum $Q$.

Let $R \supseteq Q$ denote the set of Sentinels holding **authenticated, protocol-verifiable retention commitments** (such as signed echoes or handoff receipts under the protocol's authenticated response conditions) for batch commitment $C$, let $F \subseteq R$ be any adversarial subset within the declared correlated-operator fault bound ($|F| \le f_s$), and let $S_{\text{ret}}(i)$ denote the set of distinct, cryptographically authenticated, **currently retained and retrievable** coded shares held by honest participant $i \in R \setminus F$.

Because honest nodes cannot identify which members of $R$ are honest, reconstructability requires that **for every** admissible adversarial subset $F$ of size at most $f_s$:

$$\min_{F \subseteq R,\; |F| \le f_s} \left| \bigcup_{i \in R \setminus F} S_{\text{ret}}(i) \right| \ge k$$

Correspondence across candidate VID configurations ($N_s = 3f_s + 1$):

* **Classic AVID-M $(f_s + 1, N_s)$:** One distinct share per signer, $R = Q$, $|Q| = 2f_s + 1 \implies$ worst-case removal of $f_s$ signers leaves at least $f_s + 1$ honest signers holding 1 share each, yielding $f_s + 1 = k$ distinct shares.
* **eAVID $(2f_s + 1, 2N_s)$ — Pessimistic dispersal:** Two disjoint shares per node ($|S_{\text{ret}}(i)| = 2$), $R = Q$, $|Q| = 2f_s + 1 \implies$ worst-case removal of $f_s$ signers leaves at least $f_s + 1$ honest nodes holding $2(f_s + 1) = 2f_s + 2 \ge 2f_s + 1 = k$ distinct shares.
* **eAVID $(2f_s + 1, 2N_s)$ — Elastic post-dissemination pruning:** A node may discard its redundant local share *only* after observing protocol-authenticated responses expanding $R$ to all $N_s = 3f_s + 1$ participants (including honest non-signers of $Q$). Removing any worst-case $f_s$ participants from $R$ leaves $N_s - f_s = 2f_s + 1$ honest holders holding 1 surviving share each, yielding $2f_s + 1 = k$ distinct shares.

<a id="rfc-02-section-4-2"></a>

#### 4.2 Five coupled pre-certification guarantees

The distinct-share inequality is necessary but strictly insufficient on its own. Before a Pillar Primary includes batch commitment $C$ in consensus, the protocol must enforce five coupled properties:

1. **Verifiable Encoding Soundness (Anti-Equivocation):** Non-codeword commitments cannot achieve certification (preventing conflicting reconstructions from different $k$-subsets). Candidates: KZG polynomial commitments (Horizon C transitional only; fails Horizon Q), eAVID's deterministic `IsCodeword` verification prior to `Done` quorum, or ZODA's probabilistic randomized tensor-code proximity checks budgeted over cumulative operational lifetime (R5) with succinct bad-encoding fraud proofs.
2. **Share Authenticity and Unique Assignment:** Every share binds `(C, epochID, laneID, shareIndex)` with a cryptographic inclusion proof preventing duplicate share counting across colluding signers or cross-epoch replay.
3. **Correlated-Operator Fault Bounds:** $f_s$ must bound multi-Sentinel operators (one entity locking multiple 5,000 ZNN / 50,000 QSR collaterals) and shared hosting/ASN dependencies, not raw Sentinel identities.
4. **Zero Subjective Execution Skipping (`INV-03`):** Once consensus orders certified commitment $C$, honest Pillars **must never skip executing $C$ based on local download timeouts**. Subjective skipping forks canonical state under selective adversarial delivery. Execution blocks until $k$ valid shares are reconstructed; any beyond-threshold void or override must be an explicit consensus-level protocol rule proven safe in RFC-01/02.
5. **Explicit Coding Blowup Accounting (Conditional Sensitivity Model):**

| Coding Regime (Cohort $n_s$) | Fault Bound ($f_s$) | Cert Quorum ($q_s$) | Recon Threshold ($k$) | Storage / Dispersion Blowup ($n_s / k$) | Aggregate Coded Dispersal at 4,000 blocks/s (11.04 Mbps raw) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Classic BFT VID** ($n_s = 3f_s + 1$) | $< 1/3$ | $2f_s + 1$ | $f_s + 1$ | ~3.0x | ~33.12 Mbps across cohort *(before framing and proofs)* |
| **Elastic `eAVID`** ($2n_s$ shards) | $< 1/3$ | $2f_s + 1$ | $2f_s + 1$ | ~3.0x dispersal; ~1.65x steady storage (~45% cut) | ~33.12 Mbps dispersal; reduced steady retention |
| **Conservative Margin** ($n_s = 4f_s + 1$) | $< 1/4$ | $3f_s + 1$ | $2f_s + 1$ | ~2.0x | ~22.08 Mbps across cohort *(lower fault tolerance)* |

*Note:* Downloading full batches for native execution on a Raspberry Pi 5 still requires ~1x raw payload (11.04 Mbps ingress at 4,000 blocks/s, plus Merkle/ZODA verification metadata and framing). Erasure coding primarily bounds per-Sentinel storage and upload fanout while eliminating single-Sentinel withholding deadlocks.

<a id="rfc-02-section-5"></a>

### 5. Workload partitioning vs. security partitioning

Partitioning Sentinels into small, independent security committees creates unacceptable committee-capture risk. Under an illustrative independent binomial model with adversarial Sentinel fraction $p = 0.20$ and a 16-member cohort tolerating at most $f_c = 5$ Byzantine seats (fault-bound breach at $X \ge 6$):

$$P(X \ge 6) = \sum_{j=6}^{16} \binom{16}{j} (0.2)^j (0.8)^{16-j}$$

Regenerated directly without intermediate rounding (N1 / R5):

| Independent Worker Cohorts ($L$) | Probability at Least One Cohort Exceeds Fault Bound |
| :---: | :---: |
| 1 | **8.1688%** |
| 8 | **49.4266%** |
| 16 | **74.4233%** |
| 32 | **93.4583%** |

*Illustrative independent sampling with replacement; finite-population sampling without replacement, multi-Sentinel ownership, and correlated operators require dedicated models. Exceeding a fault threshold voids the protocol's safety guarantee without proving exploitation.*

**Core Architectural Separation (B2):** Parallel batch ingestion and dissemination (**workload partitioning**) must be decoupled from availability certification (**security partitioning**). RFC-02 evaluates three committee topologies head-to-head:

| Topology | Workload Partitioning | Availability Security Domain | Capture Risk ($p = 0.20$) | Control & Certification Cost |
| :--- | :--- | :--- | :--- | :--- |
| **Candidate A: Disjoint Lane Cohorts** | $L \in \{8, 16, 32\}$ lanes | Disjoint sub-cohorts ($n_s = N_s / L$) | Severe for small $n_s$; fails risk budget | Lowest per-batch cert traffic |
| **Candidate B: Parallel Lanes, Shared Global Security** | $L$ parallel batch assemblers | Full active Sentinel population ($N_s \ge 100$) certifies/disperses every batch | Matches global fault bound (zero sub-committee weakening) | Higher cert signature count (bounded via §6.2 batching) |
| **Candidate C: Large Overlapping Cohorts** | $L$ parallel assemblers | Large overlapping cohorts (e.g., $n_s \ge 100$ drawn from $N_s \ge 300$) | Intermediate (must satisfy cumulative epoch union bound) | Moderate cert traffic; complex epoch rotation |

**Risk-Budget Screening Rule (N1 / R5):** Rather than imposing an arbitrary universal cohort-size cutoff, Candidate A is evaluated against an explicit per-epoch committee-breach risk budget $\epsilon_{\text{epoch}}$ (for example, an illustrative screening threshold of $\epsilon_{\text{epoch}} \le 10^{-6}$ across all $L$ lanes combined under correlated-operator bounds). Any illustrative $\epsilon_{\text{epoch}}$ is an RFC-02 screening threshold—not an approved RFC-00 constitutional constant unless RFC-00 formally adopts that value. Any disjoint-cohort parameterization failing the declared risk budget is rejected; RFC-02 prioritizes **Candidate B** and **Candidate C**.

<a id="rfc-02-section-6"></a>

### 6. Network-wide delivery, certificate batching & operational relay reliability

<a id="rfc-02-section-6-1"></a>

#### 6.1 Complete aggregate payload delivery accounting (B5)

Counting only inter-Sentinel coded dispersal (33.12 Mbps at 3x blowup) omits the dominant bandwidth requirement: **delivering reconstructed payloads to every full-executing Pillar**.

At 2,000 complete payments/sec (4,000 account blocks/sec, assumed 345 B/block classical Ed25519), each executing Pillar consumes 11.04 Mbps of raw payload (12.696 Mbps at $h = 1.15$ transport framing, before coding proofs, Merkle branches, and retries):

| Pillar Regime | Raw Aggregate Delivery | Framed Aggregate Delivery ($h = 1.15$) | Mean Delivery Egress / Sentinel ($N_s = 100$) | Mean Delivery Egress / Sentinel ($N_s = 50$) | Monthly Delivery / Sentinel ($N_s = 100$, 30-day continuous) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Regime A (100 Pillars)** | 1.104 Gbps | 1.270 Gbps | 12.70 Mbps | 25.39 Mbps | 4.11 TB/mo |
| **Regime C (200 Pillars)** | 2.208 Gbps | 2.539 Gbps | 25.39 Mbps | 50.78 Mbps | 8.23 TB/mo |
| **Regime B (400 Pillars)** | 4.416 Gbps | 5.078 Gbps | **50.78 Mbps** | **101.57 Mbps** | **16.45 TB/mo** |

Adding inter-Sentinel coded dispersal, leader-vertex relaying, retransmission overhead, and reconstruction spikes pushes total sustained per-Sentinel egress at Regime B ($N = 400$, $N_s = 100$, 2,000 pay/s) to roughly 75–110+ Mbps (24–36 TB/month per Sentinel) if residential Pillars operate strictly as zero-relay payload consumers.

**Mandatory Total-Flow Conservation Equation:** Every candidate topology must satisfy:

$$E_{\text{Sentinels}} + E_{\text{Pillars, payload}} + E_{\text{Relays}} \ge N_{\text{Pillars}} \cdot I_{\text{Pillar, payload}} + E_{\text{dispersal}} + E_{\text{overhead}}$$

A residential Raspberry Pi 5 Pillar shaped at 25 Mbps total egress may either (a) contribute zero payload egress (requiring Sentinels to supply 100% of the 1.27–5.08 Gbps delivery stream), or (b) run a sparse control plane well under 5 Mbps and contribute bounded peer-to-peer chunk forwarding (~10–15 Mbps), offsetting up to 50% of Sentinel delivery egress while remaining under 25 Mbps. Both delivery architectures must be benchmarked identically.

<a id="rfc-02-section-6-2"></a>

#### 6.2 Availability certificate rate decoupling & non-blocking super-batches (M6, R2)

Increasing the number of worker lanes $L$ must **not** linearly multiply independently certified objects without bound. Assuming 16 independent certificates/sec and 67 signers (64 + 2 B Ed25519; 2,420 + 2 B ML-DSA-44; 3,309 + 2 B ML-DSA-65), one received copy of the certificate signature lists alone consumes (excluding headers, public keys, consensus votes, framing, and retransmissions):

* **Ed25519:** 0.566 Mbps
* **ML-DSA-44:** 20.771 Mbps *(exceeds RFC-00's 15 Mbps control-plane cap alone)*
* **ML-DSA-65:** 28.395 Mbps *(exceeds RFC-00's 25 Mbps total residential egress cap alone)*

RFC-02 evaluates **cross-lane super-batch certification**, certificate reuse across pipelined rounds, and PQ certificate amortization, subject to two strict **non-blocking and soundness constraints (R2)**:

1. **Non-Blocking Canonical Subset Binding:** A super-batch certificate must bind an exact, canonical subset of *successfully dispersed* lane commitments. A single slow or withholding lane must **not** delay certification of unrelated available lanes unless the protocol explicitly requires that dependency.
2. **No False Merkle-Root Recovery Equivalence:** A certificate over an aggregate Merkle root covering multiple lane commitments must **not** be mistaken for proof that every underlying batch is independently recoverable; each included lane batch must independently satisfy §4.1 distinct-share recoverability and §4.2 encoding soundness prior to inclusion in the certified subset.

<a id="rfc-02-section-6-3"></a>

#### 6.3 Leader-relay independence and operational-time reliability (M1, M7)

To relieve RFC-01 §5.1 leader-upload bursts (1.762 s direct serialization for a 12 KB leader vertex at $N = 400$ on 25 Mbps), a residential Pillar leader may upload its signed vertex to $c$ Sentinel relays for high-uplink fanout. Relays cannot forge or alter the signed vertex and act strictly as availability accelerators rather than trusted consensus participants (`INV-02`).

Selecting $c = 2$ or 3 static relays does not guarantee an honest, reachable path under correlated operator/ASN outages or adaptive targeting. RFC-02 requires VRF or deterministic per-round relay diversity across distinct operator/ASN buckets plus a direct bounded-fanout peer-tree fallback if all $c$ relays fail to echo within a local monotonic timeout.

**Operational-Time Failure Evaluation (M7):** Evaluating relay reliability on single-round probability hides daily failure volume. At 4 relay selections/sec (345,600 selections/day) under an illustrative 30% independent unavailability rate (20% Byzantine + 10% uncorrelated outage):

| Selected Relays ($c$) | Single-Selection All-Unavailable Probability | Expected Failed Initial Selections / Day |
| :---: | :---: | :---: |
| 3 | 2.700% | **9,331 /day** |
| 5 | 0.243% | **840 /day** |
| 6 | 0.0729% | **252 /day** |
| 8 | 0.006561% | **23 /day** |
| 10 | 0.00059049% | **2 /day** |

Failed initial selections trigger fallback delivery rather than automatic consensus failure. Experiments must therefore measure 24-hour operational reliability: fallback recovery success rate, fallback egress bandwidth, P99/P99.9 round latency, and maximum consecutive failure streaks under correlated ASN/operator outages.

<a id="rfc-02-section-7"></a>

### 7. Bounded availability credits, recoverable release, degraded modes & epoch handoff

<a id="rfc-02-section-7-1"></a>

#### 7.1 Three-state availability credit lifecycle (B7, R1 — mandatory RFC-03 seam)

Prohibiting premature deletion during an execution stall creates an **unbounded storage obligation** if admission continues unthrottled. At 4,000 account blocks/s and 3x coding (14.90 GB/hour aggregate coded data, excluding metadata and extra replication), an execution stall accumulates:

* **1 hour:** 14.90 GB
* **24 hours:** 357.7 GB
* **7 days:** 2.50 TB
* **30 days:** 10.73 TB

Capping only certified-but-unreleased data still permits a malicious assembler to exhaust Sentinel storage by initiating dispersals that never achieve certification. Per **R1**, RFC-02 and RFC-03 jointly track availability credits across **three explicit states** (further refined into the canonical five-state lifecycle in RFC-03):

| Availability State | Resource Obligation |
| :--- | :--- |
| **Reserved, uncertified** | Capacity committed to an in-flight dispersal prior to certification |
| **Certified, unreleased** | Protected data bound to an availability certificate awaiting execution and recoverability |
| **Released** | Capacity reclaimed and available for reuse |

The fundamental global accounting invariant is:

$$B_{\text{reserved}} + B_{\text{certified}} \le W_{\text{avail}}$$

Enforcement requirements (jointly owned with RFC-03):

1. **Pre-Dispersal Reservation & Safe Reclamation:** Reservations must be acquired *before* substantial dispersal work begins, bound to an epoch and non-replayable identifier, and governed by bounded, consensus-safe reclamation rules when abandoned without certification.
2. **Per-Operator and Per-Cohort Ceilings:** Because a global credit window alone cannot prevent an individual Sentinel or cohort from being overloaded by uneven share assignment, local per-operator and per-cohort reservation/storage ceilings are mandatory.
3. **Reserved Recovery Capacity ($R_{\text{recov}}$):** A fixed fraction of Sentinel egress and Pillar ingress/CPU (e.g., $\ge 20\%$) is strictly reserved for reconstructing and completing stalled certified batches so ordinary submissions cannot starve recovery.

<a id="rfc-02-section-7-2"></a>

#### 7.2 Logical-round retention & recoverable-snapshot release condition (B3, B8)

Per RFC-00 §4, minimum retention horizons must depend strictly on committed logical rounds rather than unsynchronized wall clocks. Illustrative short-horizon storage footprints (assuming 345 B/block, 3x VID coding, distributed across 16 active holders per batch):

| Target Native Load | Raw Payload / Hour | Coded Cohort Storage / Hour (3x VID) | Per-Node Footprint (16 Holders, 1-Hour Horizon) | Per-Node Footprint (16 Holders, 24-Hour Horizon) |
| :--- | ---: | ---: | ---: | ---: |
| **250 pay/s** (500 blocks/s) | 0.62 GB | 1.86 GB | ~0.12 GB | ~2.80 GB |
| **1,000 pay/s** (2,000 blocks/s) | 2.48 GB | 7.45 GB | ~0.47 GB | ~11.18 GB |
| **2,000 pay/s** (4,000 blocks/s) | 4.97 GB | 14.90 GB | ~0.93 GB | ~22.36 GB |

A logical-round horizon alone cannot authorize deletion if execution stalls behind ordering (B3), and a finalized `StateRoot` is a cryptographic commitment rather than a recoverable backup (B8). A Sentinel may garbage-collect shares for certified batch commitment $C$ *if and only if* **all four** conjunctive release conditions hold:

1. **Minimum Retention Horizon Satisfied:** Current finalized logical round exceeds $H_{\text{cert}} + \Delta_{\text{min}}$ (preserving retrieval for lagging peers and audit challenges).
2. **Authenticated Execution Seal:** A finalized Pillar quorum certificate confirms $C$ has been deterministically executed and folded into finalized `StateRoot` checkpoint $K$.
3. **Replacement Recoverability Verified (B8 — RFC-05 Seam):** The replacement recovery object for checkpoint $K$—an independently obtainable and verifiable state snapshot or equivalent authenticated recovery package defined by RFC-05, not merely the 32-byte `StateRoot` hash—has been verified obtainable/recoverable under RFC-05's declared trust and recovery model.
4. **Zero Active Challenge or Epoch-Migration Lock:** No valid authenticated retrieval challenge or in-flight epoch share handoff referencing $C$ remains unresolved.

<a id="rfc-02-section-7-3"></a>

#### 7.3 Operating modes & degraded-mode dissemination analysis (B9, R3)

Because Candidate B concentrates availability into one global Sentinel security domain economically distinct from Pillars, an honest Pillar supermajority can coexist with a degraded or stalled Sentinel quorum. RFC-02 defines three explicit protocol operating modes (jointly governed with RFC-01 and RFC-03):

| Operating Mode | Entry Trigger (Deterministic Protocol Rule) | Dissemination & Certification Behavior | Safety / Sovereignty Guarantee |
| :--- | :--- | :--- | :--- |
| **Normal** | Healthy Sentinel quorum and $B_{\text{reserved}} + B_{\text{certified}}$ below high-water mark | Full Sentinel VID lanes and redundant leader relaying (up to stretch target) | Full RFC-00 envelope and verifiable coding |
| **Degraded** | Sentinel availability quorum fails to certify new batches for $T_{\text{deg}}$ consecutive rounds while prior ordered batches are executed | Bounded direct Pillar dissemination at reduced throughput inside a separately modeled dissemination envelope | Preserves basic feeless native payment liveness under honest Pillar supermajority; zero trust relaxation |
| **Recovery** | Unexecuted ordered batch stalled or $W_{\text{avail}}$ exhausted | Halts new normal certification; dedicates $R_{\text{recov}}$ strictly to reconstructing and executing stalled certified batches | **Degraded mode may NEVER bypass or skip already-ordered certified batches (`INV-03`)** |

**Degraded-Mode Direct Broadcast Sensitivity (R3):** A degraded target of 25–100 pay/s cannot be assumed viable across residential uplinks without specifying its dissemination topology. At 25 complete payments/s (50 blocks/s, 345 B/block, $h = 1.15$ framing $\implies 0.1587\text{ Mbps}$ per recipient), concentrated single-origin direct all-to-all broadcast requires:

| Pillar Regime | Recipients ($N - 1$) | Single-Origin Direct Upload at 25 pay/s | Relative to 25 Mbps Residential Uplink |
| :--- | :--- | :--- | :--- |
| **Regime A (100 Pillars)** | 99 | 15.71 Mbps | 0.63x *(leaves 9.29 Mbps for control)* |
| **Regime C (200 Pillars)** | 199 | **31.58 Mbps** | **1.26x (Exceeds 25 Mbps)** |
| **Regime B (400 Pillars)** | 399 | **63.32 Mbps** | **2.53x (Exceeds 25 Mbps)** |

*Concentrated-origin stress scenario, not a universal per-Pillar requirement; distributed origination and bounded-fanout forwarding can reduce individual upload requirements.* Consequently, degraded mode requires its own explicit dissemination topology, availability guarantee, and admission ceiling—an honest Pillar supermajority alone does not establish degraded payment liveness.

<a id="rfc-02-section-7-4"></a>

#### 7.4 Authenticated epoch share migration (M2)

Locked collateral in an unbonding queue deters rational exits but cannot force a crashed, offline, or malicious departing Sentinel to continue serving shares. For RFC-00 §4.2's live 10% membership turnover fixture, RFC-02 mandates:

1. **Epoch-Bound Certificates:** Every availability certificate binds `epochID` inside its signed statement; Epoch $e$ certificates cannot replay in Epoch $e + 1$.
2. **Pre-Transition Cohort Overlap:** Incoming Epoch $e + 1$ Sentinels join the active availability set during a mandatory overlap window *before* retiring Epoch $e$ Sentinels drop offline.
3. **Authenticated Share Migration:** Any certified Epoch $e$ batch that has not cleared §7.2's four-part release condition prior to the epoch boundary must either (a) satisfy the distinct-share invariant strictly across **continuing** Sentinels ($R_e \cap S_{e+1}$), or (b) complete authenticated share transfer/re-encoding to incoming Epoch $e + 1$ Sentinels confirmed by an Epoch $e + 1$ handoff receipt before retiring Sentinels are released from obligation.
4. **Deterministic Grace Cutoff & Authenticated Assignment:** Consensus in Epoch $e + 1$ may finalize late Epoch $e$ digests strictly within a bounded grace window (deterministically rejecting post-grace digests with zero subjective skipping), and Epoch $e + 1$ cohort membership derives deterministically from finalized Epoch $e$ state and unbiased epoch randomness.

<a id="rfc-02-section-8"></a>

### 8. Availability vs. execution validity, censorship bypass & Horizon Q accounting

<a id="rfc-02-section-8-1"></a>

#### 8.1 Five-stage validity boundary (B6)

Availability certification attests *bytes*, never *ledger validity*. RFC-02 enforces strict separation across five pipeline states (jointly owned with RFC-03 and RFC-04):

1. **Available Bytes:** Commitment $C$ satisfies §4.1 distinct-share recoverability and §4.2 encoding soundness.
2. **Authenticated Batch Contents:** Reconstructed bytes parse canonically and match commitment $C$ with valid framing.
3. **Admissible Account Blocks (Sentinel Pre-Filter):** Stateless checks performed by Sentinels prior to dispersal (schema conformance, Ed25519/PQ signature validity, basic PoW floor, non-duplicate block hash within batch) to prevent trivial invalid-byte amplification. *Sentinels do not establish global state validity.*
4. **Canonically Ordered Transactions:** RFC-01 Meta-DAG assigns deterministic total order to certified commitments.
5. **Valid Deterministic Execution (RFC-04):** Executing Pillars resolve state-dependent validity (double-spend conflicts, account-chain frontier continuity, `MomentumAcknowledged` validity, Dynamic Plasma sufficiency, embedded contract rules) and deterministically reject invalid blocks without halting or forking.

Because concurrency conflicts across parallel lanes can invalidate honestly admitted blocks, RFC-02 defers objective signed-obligation misconduct attribution vs. concurrency rate-limiting to RFC-03.

<a id="rfc-02-section-8-2"></a>

#### 8.2 Censorship-bypass candidate vs. forced inclusion (B4)

A direct user-to-Pillar ingress channel is formally designated a **Censorship-Bypass Candidate**—not guaranteed forced inclusion—until coupled to explicit consensus rules in RFC-01/03. RFC-02 separates four distinct steps:

1. **Access:** User reaches at least one honest Sentinel lane *or* honest Pillar ingress endpoint directly.
2. **Admission:** The honest endpoint validates syntax/Plasma/PoW and admits the block into its bounded local queue.
3. **Proposer Obligation:** Under declared RFC-01 consensus rules, honest Pillars include admitted bypass transactions in their own proposals (within a bounded reserved quota, e.g., 5%–10%) rather than relying solely on Sentinel digests.
4. **Eventual Ordering & Execution:** Under the consensus protocol's stated chain-quality and liveness assumptions, the transaction achieves canonical ordering and execution.

An indifferent or malicious Pillar may still ignore a direct submission; conditional censorship resistance holds *only* under explicit access, proposer-obligation, and chain-quality bounds, with strict Plasma/PoW admission floors protecting Pi 5 RSS from bypass spam.

<a id="rfc-02-section-8-3"></a>

#### 8.3 End-to-end Horizon Q (post-quantum) accounting (N3, M4)

Hash-based VID (`AVID-M`, `eAVID`, `ZODA`) does not make Sentinel DA post-quantum secure by itself. Full Horizon Q evaluation must account for four independent PQ overheads:

1. **Availability Certificate Signatures:** For 67 signers (+2 B signer index) at 16 certs/s, unaggregated ML-DSA-44 (2,420 B) consumes 20.771 Mbps and ML-DSA-65 (3,309 B) consumes 28.395 Mbps (§6.2).
2. **Merkle & Tensor Coding Proofs:** Hash-based inclusion proofs ($32\text{ B} \times \lceil \log_2 n_s \rceil$) add ~224–288 B/share, whereas ZODA's $\text{GF}(2^{128})$ field arithmetic and lifetime-budgeted proximity proofs require physical ARM64 profiling on small (100–350 KB) fast-finality Zenon waves.
3. **User Transaction Witnesses (N3):** Replacing a 64 B Ed25519 signature inside a 345 B account block yields:
   * **ML-DSA-65 (3,309 B sig):** $345 - 64 + 3{,}309 = 3{,}590\text{ B/block}$, requiring $3{,}590 \times 4{,}000 \times 8 = 114.88\text{ Mbps}$ raw 1x payload ingress per Pillar at 4,000 blocks/s.
   * **ML-DSA-44 (2,420 B sig):** $345 - 64 + 2{,}420 = 2{,}701\text{ B/block}$, requiring $2{,}701 \times 4{,}000 \times 8 = 86.43\text{ Mbps}$ raw 1x payload ingress per Pillar.
   *(Both figures exclude public-key expansion, framing, and PQ availability certificates, confirming that Horizon Q requires a separate, lower-TPS experiment per RFC-00 §5.)*
4. **Candidate Horizon Q Mitigations:** Cross-lane super-batch certification (§6.2), STARK-aggregated PQ certificates (audited for proving latency vs. finality), or Vantage-style pairwise MAC dissemination coupled with periodic PQ checkpoints (shared RFC-01/05 watch item).

<a id="rfc-02-section-9"></a>

### 9. Sentinel operating economics & conditional equilibrium

<a id="rfc-02-section-9-1"></a>

#### 9.1 Static yield sensitivity (N2, M3)

Using the reported Alphanet daily issuance (13% of 4,320 ZNN/day = 16,848 ZNN/30d and 25% of 5,000 QSR/day = 37,500 QSR/30d), each Sentinel in an equal-split population of $N_s = 100$ receives 168.48 ZNN/mo and 375.00 QSR/mo against locked collateral of 5,000 ZNN + 50,000 QSR:

| Market Regime (Illustrative Prices) | Collateral Value | Gross Monthly Emissions / Sentinel | Annual Gross Yield (360d / 365d) | Est. Monthly VPS/Egress Cost (2,000 pay/s, Regime B, ~30 TB) | Annual Net Operating Yield *(Excl. Capital Risk & Labor)* |
| :--- | ---: | ---: | ---: | ---: | :--- |
| **Severe Bear** ($0.20 ZNN, $0.02 QSR) | $2,000 | $41.20 /mo | 24.72% / 25.06% | $40–$90 /mo | **Negative to Break-Even** |
| **Moderate** ($1.00 ZNN, $0.10 QSR) | $10,000 | $205.98 /mo | **24.72% / 25.06%** | $40–$90 /mo | **13.92%–19.92%** |
| **Bull** ($5.00 ZNN, $0.50 QSR) | $50,000 | $1,029.90 /mo | 24.72% / 25.06% | $40–$90 /mo | 22.56%–23.76% *(attracts dilution)* |

*Illustrative prices only, not live market quotes; 360-day annualization equals 12 x 30 days ($2,471.76/yr moderate gross; $2,506.09/yr on 365-day basis). Excludes token depreciation, hardware amortization, DDoS protection, administrative labor, and collateral opportunity cost.*

<a id="rfc-02-section-9-2"></a>

#### 9.2 Conditional zero-profit equilibrium & attrition bifurcation (M8, R4)

Let $E_{\text{pool}}$ denote total monthly USD Sentinel emissions, $D_{\text{agg}}$ aggregate monthly delivery plus dispersal volume (TB) supplied by Sentinels, $c_{\text{TB}}$ marginal USD/TB egress cost, and $C_{\text{base}}$ fixed monthly base server cost per Sentinel. Under the simplifying assumptions of constant aggregate demand, linear bandwidth pricing, homogeneous operators, and equal reward distribution, net monthly operating profit per Sentinel is:

$$\pi(N_s) = \frac{E_{\text{pool}} - c_{\text{TB}} \cdot D_{\text{agg}}}{N_s} - C_{\text{base}}$$

This model exposes two distinct conditional operating regimes:

1. **Conditional Zero-Profit Equilibrium Regime ($E_{\text{pool}} > c_{\text{TB}} \cdot D_{\text{agg}}$):** When total monthly emissions exceed total variable bandwidth cost, declining Sentinel count concentrates net pool surplus per remaining operator toward the conditional zero-profit point $N_s^* = (E_{\text{pool}} - c_{\text{TB}} D_{\text{agg}}) / C_{\text{base}}$. **Residual risk:** $N_s^*$ may still fall below the minimum decentralized Sentinel count $N_{s,\min}$ required for fault tolerance.
2. **Attrition Death-Spiral Regime ($E_{\text{pool}} \le c_{\text{TB}} \cdot D_{\text{agg}}$):** When aggregate variable bandwidth cost exceeds total network emissions (e.g., severe bear market at full 2,000 pay/s load), every departing Sentinel shifts its delivery burden onto remaining Sentinels faster than emissions concentrate, driving $\pi(N_s)$ further negative as $N_s \to 0$.

**Qualification (R4):** Because real hosting markets feature nonlinear transit tiers, hard port ceilings, heterogeneous operator costs, collateral illiquidity, and delayed entry/exit decisions, $N_s^*$ is strictly a **conditional zero-profit equilibrium**, not demonstrated dynamic stability. Dynamic operator stability under volatile token prices remains an experimental simulation requirement.

<a id="rfc-02-section-9-3"></a>

#### 9.3 Service accountability, limits of slashing & cost offsets

* **Proof-of-Availability Accountability:** Transitioning Sentinels from passive archival nodes to active VID workers requires tying rewards to verifiable service participation (availability-certificate inclusion weighting and randomized chunk-retention audits over $\Delta_{\text{min}}$) to prevent passive free-riding.
* **Limits of Slashing:** Slashing collateral deters rational withholding *ex post* but cannot resurrect missing bytes; slashing must remain strictly secondary to verifiable coding (§4) and protected against false non-delivery griefing.
* **Bear-Market Cost Offsets:** If emissions alone fail bear-market stress tests at 2,000 pay/s, RFC-02 must transparently compare (a) partial Pi 5 chunk forwarding (~10 Mbps), (b) throttling aggregate throughput $D_{\text{agg}}$ via Dynamic Plasma / RFC-03, (c) supplemental Project Zeno L2 DA fees, or (d) revising the native L1 stretch target (`INV-05`).

<a id="rfc-02-section-10"></a>

### 10. Falsifiable experimental protocol (RFC-00 §10 gate — not executed)

All runs execute under pinned revisions, deterministic seeds, RFC-00 §4.2 Regimes A/C/B, 100–250 ms WAN RTT, and at least $k \ge 3$ physical instrumented Raspberry Pi 5 Pillars shaped at 100/25 Mbps:

1. **Gate 1 — Idle & Low-Load Baseline (M5):** Run 0 pay/s (idle) and 5 pay/s for 60 minutes; measure empty/small-batch certificate overhead, batch-formation wait latency (P50/P99), coding blowup on tiny batches, and minimum viable Sentinel operating cost.
2. **Gate 2 — Distinct-Share Withholding & Reconstruction (B1, B2, M9):** Test Candidate B (shared global security) vs. Candidate A/C at 250 / 1,000 / 2,000 pay/s; drop up to $f_s$ Sentinels post-certification (both pessimistic and elastic-pruned eAVID states). Require 100% deterministic reconstruction, `StateRoot` parity, and Pi 5 traffic within 100/25 Mbps.
3. **Gate 3 — Bad-Encoding & Invalid-Batch Griefing (B6):** Inject non-codeword dispersals and syntactically valid / state-invalid batches at 20% Byzantine Sentinel share; measure pre-cert rejection (or ZODA bad-encoding detection within lifetime soundness budget), wasted delivery bytes, and Pi 5 CPU impact.
4. **Gate 4 — Full-Network Delivery Conservation & Correlated Relay Diversity (B5, M1):** Measure actual Sentinel egress, Pi 5 ingress/egress (1 s and 60 s windows), and leader-relay fallback when $c - 1$ of $c$ relays fail simultaneously under correlated ASN outages.
5. **Gate 5 — Authenticated Release & Live 10% Epoch Share Migration (B3, B8, M2):** Stall execution past $\Delta_{\text{min}}$ and withhold RFC-05 snapshot confirmation; verify zero premature share deletion. Trigger 10% Sentinel and Pillar turnover with immediate hard-disconnect of retiring Sentinels; verify zero lost certified batches via continuing-Sentinel survival or authenticated share migration.
6. **Gate 6 — Censorship-Bypass & Spam Stress (B4):** Have 100% of Sentinel lanes drop a marked honest user's valid transactions; verify execution via direct user-to-Pillar bypass under honest Pillar chain quality while simultaneously flooding the bypass endpoint with spam (Pi 5 RSS $\le 6.5\text{ GB}$ ceiling).
7. **Gate 7 — Beyond-Threshold Halt & Recovery:** Drop greater than $f_s$ Sentinels; verify deterministic execution pause (zero subjective skipping/forking) and clean recovery once shares return.
8. **Gate 8 — Pre-Dispersal Credit Reservation, Stall & Recovery (B7, R1):** Saturate uncertified dispersal reservations (testing $B_{\text{reserved}} + B_{\text{certified}} \le W_{\text{avail}}$, per-operator caps, and abandoned-ticket reclamation) and separately stall execution on one certified batch under 4,000 blocks/s for 60 minutes; verify deterministic certification halt at $W_{\text{avail}}$, bounded disk, and immediate reconstruction via $R_{\text{recov}}$ once shares return.
9. **Gate 9 — Degraded Mode Transition & Dissemination Topology (B9, R3):** Take greater than $f_s$ Sentinels offline while keeping all Pillars healthy; verify transition from `Normal` -> `Degraded` using a bounded-fanout dissemination topology fitting inside Pi 5's 25 Mbps uplink without skipping any prior ordered certified batch, followed by clean return to `Normal`.
10. **Gate 10 — 24-Hour Operational Relay & Non-Blocking Super-Batch Certification (M6, M7, R2):** Run 24-hour continuous relay selection ($c = 6, 8, 10$) under 30% correlated unavailability and measure non-blocking cross-lane super-batch certificate bandwidth under Horizon C and Horizon Q while injecting single-lane withholding stalls.

<a id="rfc-02-section-11"></a>

### 11. Candidate disposition, open questions and epistemic status

| DA / Dissemination Candidate | Horizon C Fit | Horizon Q Fit | Primary Open Audit Obligation |
| :--- | :--- | :--- | :--- |
| **KZG-Verified RS Coding** | Strong (48 B proofs) | **Fails** (pairing-based) | Transitional only; trusted setup and migration overhead |
| **AVID-M / eAVID (Merkle VID)** | Strong (32 B root; elastic storage savings) | **Candidate** (hash-based) | Dynamic multi-Sentinel elastic pruning proof under correlated operators |
| **ZODA (Tensor Proximity Codes)** | Strong (optimal overhead + fraud proofs) | **Candidate** (hash-based) | Lifetime cumulative soundness budget $p'$ and small-batch ARM64 CPU/byte profiling |
| **Autobahn $f + 1$ Full-Copy PoA** | Baseline only | **Candidate** (with PQ sigs) | Fails coded-chunk reconstruction redundancy when decoupled to untrusted Sentinels |

**Epistemic Status:** Cited VID literature properties (`AVID-M`, `eAVID v2`, `ZODA`, `VID-ST`) reflect inspected abstracts and preprints, not completed theorem-level audits under Zenon's dynamic bonded Sentinel model. Alphanet collateral (5,000 ZNN / 50,000 QSR) and daily emission splits (13% of 4,320 ZNN, 25% of 5,000 QSR) remain subject to pinned on-chain contract verification. All bandwidth, storage, yield, binomial capture, relay reliability, and equilibrium figures are conditional analytical derivations under stated assumptions. No Sentinel DA prototype, coding benchmark, or dynamic economic simulation has been executed.

<a id="rfc-02-section-12"></a>

### 12. Consolidated hostile-review disposition record

<a id="rfc-02-section-12-1"></a>

#### 12.1 First hostile review (`v0.1` -> `v0.2`)

| ID | Finding | Resolution |
| :---: | :--- | :--- |
| **B1** | eAVID quorum arithmetic incomplete | Generalized distinct-share union invariant (§4.1); pinned eAVID v2 multi-fragment dispersal and elastic pruning (§2) |
| **B2** | Small cohort capture risk | Quantified multi-lane breach probabilities; separated workload vs. security partitioning; prioritized Candidate B (§5) |
| **B3** | Logical TTL premature deletion | Replaced TTL-only GC with conjunctive authenticated release conditions (§7.2) |
| **B4** | Forced inclusion overstated | Renamed to Censorship-Bypass Candidate with four-stage inclusion model (§8.2) |
| **B5** | Aggregate delivery undercounted | Quantified 1.104–4.416 Gbps raw (1.270–5.078 Gbps framed) delivery and total-flow conservation (§6.1) |
| **B6** | Availability vs. execution validity | Formalized five-stage validity pipeline and RFC-03/04 griefing boundary (§8.1) |
| **M1** | Relay independence | Added VRF/ASN diversity and bounded peer-tree fallback (§6.3) |
| **M2** | Retiring Sentinel offline risk | Added pre-transition cohort overlap and authenticated share migration (§7.4) |
| **M3** | Sentinel economic sustainability | Modeled ZNN/QSR emissions against bear/moderate/bull VPS egress costs (§9.1, §9.3) |
| **M4** | End-to-end Horizon Q overhead | Accounted for PQ cert signatures, Merkle/ZODA proofs, and PQ user witnesses (§8.3) |
| **M5** | Missing idle / low-load fixtures | Added 0 pay/s and 5 pay/s experimental Gate 1 (§10) |

<a id="rfc-02-section-12-2"></a>

#### 12.2 Second hostile review (`v0.2` -> `v0.3`)

| ID | Finding | Resolution |
| :---: | :--- | :--- |
| **N1** | Cumulative capture precision & cutoff | Replaced arbitrary $n_s \le 32$ cutoff with explicit risk-budget evaluation (§5) |
| **N2** | Collateral yield understated ~10x | Corrected moderate-scenario gross yield to 24.72% (13.92%–19.92% net operating yield, 360d basis) (§9.1) |
| **N3** | PQ payload omitted non-sig block bytes | Corrected ML-DSA-65 block size to 3,590 B (114.88 Mbps raw at 4,000 blocks/s; 86.43 Mbps ML-DSA-44) (§8.3) |
| **B7** | Unbounded storage during execution stall | Introduced consensus-coupled Availability Credit Window ($W_{\text{avail}}$) and reserved recovery capacity ($R_{\text{recov}}$) (§7.1) |
| **B8** | `StateRoot` commitment is not a recoverable backup | Bound GC release condition #3 to RFC-05 replacement recoverability (§7.2) |
| **B9** | Global Sentinel systemic dependency | Defined `Normal`, `Degraded`, and `Recovery` operating modes (§7.3) |
| **M6** | Certificate frequency bottleneck | Quantified 0.566 / 20.771 / 28.395 Mbps at 16 certs/s; added cross-lane batching (§6.2) |
| **M7** | Single-round vs. operational relay reliability | Quantified daily failed initial selections (9,331 down to 2 /day) and 24-hour fallback metrics (§6.3) |
| **M8** | Dynamic Sentinel attrition equilibrium | Derived $E_{\text{pool}}$ vs. $c_{\text{TB}} D_{\text{agg}}$ stability vs. death-spiral bifurcation (§9.2) |
| **M9** | eAVID responder set & ZODA soundness | Generalized union invariant over authenticated responder set $R \supseteq Q$; separated deterministic vs. probabilistic checks (§2, §4.1) |

<a id="rfc-02-section-12-3"></a>

#### 12.3 Closure audit amendments (`v0.3` -> `v1.0`)

| ID | Amendment Incorporated | Location |
| :---: | :--- | :--- |
| **R1** | Three-state pre-dispersal credit accounting ($B_{\text{reserved}} + B_{\text{certified}} \le W_{\text{avail}}$), safe abandoned-reservation reclamation, and per-operator/per-cohort ceilings | §7.1, §10 (Gate 8) |
| **R2** | Non-blocking super-batch canonical subset binding; explicit rule that an aggregate Merkle root cert does not prove independent per-lane recoverability | §6.2, §10 (Gate 10) |
| **R3** | Recalculated degraded-mode single-origin direct broadcast (15.71 / 31.58 / 63.32 Mbps at 25 pay/s); required dedicated degraded dissemination model and admission envelope | §7.3, §10 (Gate 9) |
| **R4** | Renamed §9.2 result to *conditional zero-profit equilibrium* with explicit simplifying assumptions; dynamic stability marked as an experimental obligation | §9.2 |
| **R5** | Regenerated exact unrounded binomial capture values (8.1688% / 49.4266% / 74.4233% / 93.4583%); distinguished illustrative $\epsilon_{\text{epoch}}$ from RFC-00 constants; required lifetime cumulative soundness budgeting for probabilistic coding checks | §2, §5 |

**Promotion Decision:** RFC-02 v1.0 is frozen as the collection's third reviewed research baseline alongside RFC-00 v1.0 and RFC-01 v1.0. RFC-00 v1.0 and RFC-01 v1.0 remain unchanged. No DA protocol has been selected, no physical tests or simulations have been executed, and no repository modification or spork activation is authorized.

[Return to contents](#contents)

---

<a id="rfc-03"></a>

## Part 4 — RFC-03 — Bounded Resource Consumption

**Collection:** Network of Momentum Meta-DAG Consensus Research  
**Version:** 1.0 — reviewed research baseline (closure amendments R1–R5 incorporated)  
**Research attribution:** TminusZ  
**Date:** 2026-12-03  
**Governing baseline:** `NoM_Meta_DAG_RFC-00_v1.0_tminusz.md`  
**Companion baselines:** `NoM_Meta_DAG_RFC-01_v1.0_tminusz.md`; `NoM_Meta_DAG_RFC-02_v1.0_tminusz.md`; `Implementation Reconciliation Report v0.2`  
**Status:** Independent Developer Commons research baseline; non-normative for the deployed network; not an approved implementation specification or maintainer endorsement. No Dynamic Plasma parameter changes, Lifefin fallback integrations, storage-engine rewrites, or spork activations are authorized. Experimental gates G1–G19 and protocol-specific safety proofs remain outstanding.

<a id="rfc-03-section-1"></a>

### 1. Scope and Qualified Master Law (R1)

RFC-03 governs the closed-loop resource-control architecture binding dissemination (RFC-02), consensus ordering (RFC-01), native execution (RFC-04), and historical pruning (RFC-05). It jointly owns **Seam #1 (`Consensus <-> Resource Control & Admission`)** with RFC-01 and **Seam #4 (`Execution <-> Plasma`)** with RFC-04.

> **RFC-03 Qualified Master Law:** Under the declared adversarial fault model and authenticated admission boundaries:
> 1. **Unconditional Boundedness and Safety:** Throughout the declared adversarial execution, no adversary operating within the declared fault threshold may force an honest participant to choose between violating protocol safety (`INV-01`) and exhausting its physical memory, storage capacity, endurance, or network envelope (`INV-04`).
> 2. **Conditional Liveness:** Eventual progress and honest admission resume once the declared network synchrony or eventual-delivery and availability prerequisites hold.
> 3. **Safe Throttling and Suspension:** Whenever recovery prerequisites (such as beyond-threshold data availability or permanent network partitions) are absent, the protocol must safely throttle or suspend new payload admission rather than accumulating unbounded state or forking canonically.

<a id="rfc-03-section-2"></a>

### 2. Reconciled `go-zenon-v1` Client-Layer Baseline

Static reconciliation of `go-zenon-v1` (pinned archive `124b4ced598e39431c4238c963b331a33f3d1d06`) establishes substantial existing client-layer resource engineering. RFC-03 preserves and builds upon these controls rather than duplicating them:

* **Peer Budgets and Quarantine (`C-05`, `C-11`):** `internal/protocol/budget.go` and `quarantine.go` enforce per-peer lookup rates (8,192/s, burst 32,768, 8x miss penalty), reply-byte allowances (16 MiB/s = 134.217728 decimal Mbps, burst 64 MiB), 4 s pacing, 2,048-identity budget caching, and 1-hour quarantine (1,024 peers, 64 per IPv4 `/16` or IPv6 `/48`). `internal/protocol/wire.go` caps requests at 256 hashes and responses at 128 blocks, with 2 MiB soft and 10 MiB hard wire limits. **Remaining RFC-03 gap:** Per-peer 134.2 Mbps allowances exceed the entire 25 Mbps residential uplink by 5.37x, and `manager.go:859–889` settles reply bytes *after* constructing the response (e.g., 16 concurrent 10 MiB responses hold 160 MiB of payload before allocator overhead). RFC-03 requires aggregate egress shaping and pre-allocation response-construction reservations.
* **Conservative Node Storage Defaults (`C-06`, `C-12`):** `internal/node/config.go` overrides library defaults to 160 MiB shared Pebble cache, 32 MiB `HotStateCache`, 32 MiB primary / 4 MiB auxiliary memtables, 3 / 2 stop-write memtable thresholds, 1,024 / 128 open files, and 2 compaction threads on 4-core CPUs. These are configured cache knobs, not measured whole-process RSS ceilings or endurance proofs.
* **Deterministic Dynamic Plasma (`C-07`, `C-09`, `C-14`):** `internal/pow/dynamic_plasma.go:214–297` already implements a consensus-critical, deterministic adaptive controller (4.2M default max base Plasma, 1.05M separate Fusion and PoW targets, floor price 1,000, denominator 20, max step 10%) using exact unsigned Euclidean floor division (`negFloorDivMag64`) rather than Go signed truncation. `C-14` further confirms that `Fuse` and `CancelFuse` executed in the current Momentum do not alter another account's Plasma eligibility within that same Momentum because eligibility reads immutable acknowledged/parent state. RFC-03 adopts this controller as its unmodified Phase 0 control experiment.

<a id="rfc-03-section-3"></a>

### 3. Canonical Availability Credit Lifecycle and Anti-Starvation (B1, B7, M11, R2)

Capping only certified-but-unreleased data allows malicious assemblers to exhaust Sentinel storage via incomplete dispersals, while naive local-round expiry races delayed availability certificates.

<a id="rfc-03-section-3-1"></a>

#### 3.1 Consistent Five-State Canonical Lifecycle (B1, B7, R2)

Availability credits follow a strictly deterministic, mutually exclusive canonical state machine covering both the successful certification path and the expiry path:

| State | Resource Obligation | Permitted Next Transitions |
| :--- | :--- | :--- |
| **1. Reserved (Uncertified)** | Capacity committed to an in-flight dispersal ticket prior to certification | `Certified` (canonical inclusion at or before `maxCertifyOrder`) **or** `Expired` (canonical consensus advances past `maxCertifyOrder` without certification) |
| **2. Certified (Unreleased)** | Protected shares bound to a canonical availability certificate awaiting execution | `Executed` (canonical execution completes) |
| **3. Executed (Awaiting Seal)** | Executed batches whose shares remain retained until RFC-02 §7.2's recoverable-snapshot release condition clears | `Released` (authenticated release condition clears) |
| **4. Expired (Terminal Outcome)** | Canonical closure proving certification can no longer succeed for `reservationID`; permanently bars certificate replay or resurrection | Reclaims abandoned dispersal capacity into `Released` upon authenticated consensus proof while retaining `reservationID` anti-replay closure |
| **5. Released** | Capacity returned to the global and local admission pools | Terminal for capacity accounting; `reservationID` remains non-replayable |

**Global and Local Credit Invariants:**

$$B_{\text{reserved}} + B_{\text{certified}} \le W_{\text{avail}}, \qquad B_{\text{op}, i} \le W_{\text{op}}, \qquad B_{\text{cohort}, j} \le W_{\text{cohort}}$$

where $B_{\text{certified}}$ includes both `Certified` and `Executed (Awaiting Seal)` batches. Per-operator ($W_{\text{op}}$) and per-cohort ($W_{\text{cohort}}$) caps prevent skewed lane assignment from overloading individual Sentinels while global credits remain open.

<a id="rfc-03-section-3-2"></a>

#### 3.2 Canonical Consensus-Ordered Expiry and Safe Reclamation (B7, R2)

Reservation expiry **must depend strictly on canonical consensus ordering**, never on the local round in which an individual node receives a certificate:

* Every reservation ticket binds `(epochID, reservationID, assemblerID, commitmentC, maxCertifyOrder)` and is strictly non-replayable.
* Every availability certificate binds `(epochID, reservationID, commitmentC, maxCertifyOrder)`.
* **Mutual Exclusion Rule:** A reservation enters `Certified` if and only if its valid certificate is included in the canonical consensus order at or before `maxCertifyOrder`. If canonical consensus advances past `maxCertifyOrder` without including a valid certificate for `reservationID`, the reservation enters the terminal `Expired` outcome, and any subsequent certificate referencing `reservationID` is deterministically rejected—preventing certificate resurrection.
* **Authenticated Reclamation:** Sentinels may reclaim shares and capacity from an abandoned or partial dispersal (transitioning reserved capacity to `Released`) *only* after observing authenticated consensus evidence that canonical ordering has passed `maxCertifyOrder` without certifying `reservationID`. Anti-replay tracking for closed/expired `reservationID` entries must persist across the active epoch (bounded by epoch-bound nonces or compact watermarks).

<a id="rfc-03-section-3-3"></a>

#### 3.3 Reservation-Cycling Anti-Starvation (M11)

To prevent Byzantine assemblers from monopolizing $W_{\text{avail}}$ by repeatedly reserving and abandoning credits, RFC-03 requires per-assembler active-reservation caps, exponential cooldown penalties on expired/abandoned reservations, and fair rotating or stake/service-weighted reservation slots guaranteeing bounded honest assembler access once declared network prerequisites hold.

<a id="rfc-03-section-4"></a>

### 4. Decoupled Progress Horizons, Control Compaction & Lifefin Safety (B2, B8)

Coupling consensus round advancement directly to execution progress ($r_{\max} \le r_{\text{executed}} + \Delta_{\text{window}}$) deadlocks recovery whenever an execution stall requires additional consensus rounds to complete epoch transitions or ACS fallback.

<a id="rfc-03-section-4-1"></a>

#### 4.1 Three Decoupled Progress Horizons (B2)

| Progress Horizon | Function | Backpressure Rule | Resource Ceiling |
| :--- | :--- | :--- | :--- |
| **1. Control-Plane Rounds** | Consensus coordination, view changes, epoch handoffs, and ACS fallback recovery | **Never deadlocked by payload execution stalls**; governed by independent bounded control retention | Strictly inside RFC-00's 15 Mbps control cap and bounded control memory slice |
| **2. Ordered Payload Horizon** | Admission and ordering of new executable Sentinel/user batch commitments | **Directly throttled by $W_{\text{avail}}$ and execution queue depth**; pauses cleanly at zero new payload bytes during stalls | Bounded by $W_{\text{avail}}$ and post-order execution queue cap |
| **3. Executed State Horizon** | Deterministic execution, state commits, and recoverable checkpoint sealing | Drives credit release back to Horizon 2 once RFC-02 §7.2 / RFC-05 seals clear | Bounded by RFC-04 pipeline utilization ($\rho \le 0.75$) and NVMe endurance budget |

<a id="rfc-03-section-4-2"></a>

#### 4.2 Bounded Control-Plane Retention and Safe Checkpoint Compaction (B8)

Decoupling Horizon 1 from Horizon 2 creates a secondary risk: if payload execution remains suspended for hours while control-plane rounds continue advancing, unbounded control headers and certificates can exhaust RAM or disk.

RFC-03 establishes a **Bounded Control-Plane Retention Invariant**:
* Control-only rounds fold into periodic authenticated **control checkpoints** that compact superseded empty-round metadata.
* **Safety-Dependency Preservation Rule (B8):** A checkpoint hash alone does *not* establish that earlier certificates can safely be discarded. Compaction must preserve all unresolved safety dependencies—including active epoch-transition authority proofs, unresolved Lifefin ACS fallback state, unexecuted ordered payload commitments, and any quorum certificates still required for late-joiner or RFC-05 verification—until authenticated evidence proves those dependencies are closed.
* **Lifefin v3/v4 Proof Discipline:** Any Lifefin-style ACS fallback (`arXiv:2511.15936v3/v4`) must carry a protocol-specific safety proof for the selected RFC-01 consensus candidate rather than being imported by analogy.

<a id="rfc-03-section-5"></a>

### 5. Hardened Recovery-Priority Isolation and Pre-Admission Bounds (B3, M9)

Assigning highest priority (`Class 0`) to recovery traffic without pre-admission bounds allows Byzantine validators to exhaust CPU, memory, and residential uplinks via forged timeouts or duplicate pull requests.

RFC-03 requires **six isolation controls** across `Class 0` (Recovery), `Class 1` (Normal Control and Censorship Bypass), and `Class 2` (Preemptible Normal Payload Ingestion):

1. **Pre-Admission Parsing and Auth Bounds (M9):** Bound raw socket connections, pre-authentication frame sizes, and signature-verification CPU budgets *ahead* of `Class 0` queues so unauthenticated or invalid-signature floods cannot starve authenticated recovery.
2. **Authenticated Eligibility:** Every `Class 0` request must be signed by an active Epoch-$e$ Pillar or bonded Sentinel and reference a verifiably ordered or in-flight commitment/round.
3. **Per-Participant and Per-Commitment Caps:** Hard quota of outstanding recovery requests per sender identity and per batch digest/round.
4. **Canonical Deduplication:** Equivalent missing-share or ancestor requests collapse into a single deduplicated outbound retrieval or multicast response.
5. **Split Sub-Budgets:** Consensus recovery (ACS/timeout/epoch certificates) and payload reconstruction (coded share retrieval) occupy separate, non-competing `Class 0` sub-budgets.
6. **Bounded Service Floor ($R_{\text{recov}}$):** `Class 0` holds a guaranteed minimum CPU and bandwidth floor preempting `Class 2` while capped by a hard `Class 0` ceiling inside the 25 Mbps residential uplink.

<a id="rfc-03-section-6"></a>

### 6. Enforceable Raspberry Pi 5 Memory Governance and Rejection Boundaries (B4, B9, B10, R3)

<a id="rfc-03-section-6-1"></a>

#### 6.1 Empirical Operational Memory Derivation and Exact RFC-00 Ceiling (B9, R3)

An earlier v0.2 partition (5.2 + 1.3 + 1.5–1.8 = 8.0–8.3 GB) overallocated the ~7.7–7.8 GiB usable RAM on an 8 GiB Raspberry Pi 5. RFC-03 retires fixed additive estimates and establishes an empirically derived operational governance rule using **consistent binary units (`GiB` / `MiB`)** while strictly preserving RFC-00's exact decimal ceiling:

$$\text{RSS}_{\text{op}} = \min\!\left(\text{RSS}_{\text{RFC-00}},\; \text{MemAvailable}_{\text{usable}} - M_{\text{non-proc, worst}} - M_{\text{emergency}}\right)$$

* **Exact RFC-00 Upper Ceiling (R3):** RFC-00 v1.0 locks Peak Process RSS at **6.5 decimal GB** (6,500,000,000 bytes, equivalent to **~6.054 GiB**). Expressing operational memory budgets in binary units (`GiB` / `MiB`) **must never silently relax or inflate this upper ceiling to 6.5 GiB** (~6.979 decimal GB). Furthermore, 6.054 GiB is an upper ceiling, not a guaranteed safe allocation on an 8 GiB Pi 5.
* **Worst-Case Non-Process Accounting:** $M_{\text{non-proc, worst}}$ must be derived from **worst-case measured** kernel slabs, TCP/QUIC socket buffers, NVMe driver rings, and bounded filesystem page cache under simultaneous compaction and recovery—never from an idle or instantaneous snapshot.
* **No Double-Counting Mapped Memory:** Memory accounting must use consistent Linux cgroup (`memory.current`, `anon`, `file`, `slab`) and `PSS`/`RSS` telemetry so memory-mapped database files (`mmap`) are not double-counted across process RSS and filesystem page cache.
* **Proactive Pre-OOM Enforcement (B4):** Implementations must enforce a soft backpressure watermark (e.g., 85% of $\text{RSS}_{\text{op}}$) and hard pre-allocation rejection (e.g., 92% of $\text{RSS}_{\text{op}}$), including pre-allocation reservations for outbound network responses (`C-11`), with zero swap reliance (`SwapUsed == 0`).

<a id="rfc-03-section-6-2"></a>

#### 6.2 Three-Tier Canonical Rejection Boundary (B10)

Local resource pressure must **never** alter canonical state validity across honest clients:

| Rejection Tier | Trigger | Scope | Canonical Effect |
| :--- | :--- | :--- | :--- |
| **1. Pre-Order Local Admission** | Peer budgets, local RSS soft/hard watermarks, unauthenticated floods | Local node only | May drop, pace, or defer uncertified/unordered traffic locally without affecting consensus |
| **2. Deterministic Protocol Rejection** | Insufficient Plasma, invalid signatures, expired reservations (`B7`), oversized batches | Global consensus rule | All honest Go and Rust clients reject identically |
| **3. Already-Ordered Execution** | Validly ordered certified batches under local memory/I/O pressure | Mandatory canonical completion | Local pressure may **delay** execution or spill bounded temporary buffers to disk via streaming/recovery—never skip or alter canonical state output |

<a id="rfc-03-section-7"></a>

### 7. Persistent State-Growth Capacity Invariant (B5, M6)

Renewable Plasma does not bound cumulative persistent state: at 100 new persistent entries/sec and an illustrative 500 B/entry effective footprint, active state grows by 1.58 TB/year, exhausting RFC-00's 1 TB ceiling in 7.6 months even with full history pruning.

RFC-03 requires an explicit **Persistent-State Capacity Invariant** separating state-neutral mutations (updating existing balances or consuming pending receives) from net persistent-state allocation (new accounts, unreceived-send dust, or contract storage slots):

| Candidate Mechanism | Capacity Property | Mandatory RFC-03 / M6 Audit Obligations |
| :--- | :--- | :--- |
| **1. Refundable QSR State Deposits** | Locks refundable QSR per allocated persistent byte; unlocked upon state deletion | **M6:** Model capacity ceiling against ongoing 5,000 QSR/day issuance, token repricing, whale allocation under super-linear curves, and grandfathered legacy accounts (`G17`) |
| **2. Asymmetric Multidimensional Plasma** | Steep Plasma cost for new persistent key creation | Insufficient alone to impose a hard cumulative upper bound because Plasma regenerates continuously |
| **3. Period-Bound State Expiry & Resurrection** | Archives long-dormant state into frozen epoch trees with cryptographic witness resurrection (zero balance confiscation) | Requires bounding exclusion/resurrection proof size and verifying witness availability when archival nodes are offline (RFC-05 seam, `G11`) |

<a id="rfc-03-section-8"></a>

### 8. Multidimensional Dynamic Plasma, Cadence & Signed Attribution (M1–M3, M7, M8, M10, R5)

<a id="rfc-03-section-8-1"></a>

#### 8.1 Deterministic Multidimensional Metering and Conflict Classes (M1, M7)

Extending `go-zenon-v1`'s existing Fusion/PoW controller (`C-07`), RFC-03 evaluates a deterministic four-dimension Plasma candidate (wire/DA bytes, cryptographic verification weights, execution/contention footprint, and net persistent-state allocation) while preserving `dynamic_plasma.go`'s exact Euclidean floor semantics across Go and Rust (`C-09`).

* **Deterministic Conflict Classes (M7):** Hot-address and embedded-contract contention must be metered strictly via **deterministic protocol conflict classes** (e.g., canonical per-wave access multiplicity on shared contract addresses)—never via implementation-dependent local lock durations or CPU timings.

<a id="rfc-03-section-8-2"></a>

#### 8.2 Cadence Normalization, Oscillation Damping & Rejected Demand (M2, M10, C-09)

* **Cadence Scaling (`C-09`):** `dynamic_plasma.go`'s +10% max step compounds to $1.1^6 \approx 1.77\times\text{/min}$ at 10 s intervals, but would compound to $1.1^{240} \approx 8.59 \times 10^9\times\text{/min}$ if executed unchanged on 250 ms Meta-DAG waves. RFC-03 compares cadence-normalized step parameters against periodic logical-time price checkpoints, incorporating EWMA smoothing and hysteresis to resist multi-domain delayed-feedback oscillation (`arXiv:2610.23305`).
* **Diagnostic-Only Rejected Demand (M10):** Stability analysis must distinguish *offered*, *admitted*, *ordered*, and *executed* utilization so hidden mempool drops do not mask congestion. However, because offered and locally rejected demand are **locally observable and trivially manipulable by spam**, they are strictly diagnostic signals and **must never directly determine canonical Plasma prices** without deterministic, authenticated protocol aggregation.

<a id="rfc-03-section-8-3"></a>

#### 8.3 Signed-Obligation Sentinel Accountability & Concurrency Conflicts (M3, M8, R5)

To preserve RFC-02's fundamental separation between data availability and execution validity, Sentinel accountability must be bound strictly to **explicitly signed obligations**:

* **Availability Signer Accountability (DA Signers):** Availability signers attest strictly to coded-share custody, verifiable encoding soundness, and unique share assignment for commitment $C$—*not* to the internal transaction syntax or user signature validity of decoded payloads. Consequently, a malformed transaction or invalid user signature inside a certified batch is **never automatically slashable misconduct by availability signers**. Availability signers are accountable only for violations of their signed availability attestation (e.g., signing conflicting availability roots for the same reservation/slot or failing verified encoding/custody commitments).
* **Batch Assembler / Pre-Filter Accountability (Explicitly Signed Only):** Accountability for syntactically malformed schemas, invalid user signatures, or duplicate intra-batch block hashes applies *exclusively* to the batch assembler (or designated pre-filter signer), and *only* if the protocol mandates an explicit signed pre-filter attestation binding that signer to stateless validity checks. Absent such a signed obligation, malformed contents are handled via bounded admission and rate-limiting controls rather than slashing.
* **Cross-Lane Concurrency Conflicts (Non-Punitive, M8):** Honestly admitted transactions can become invalid at RFC-04 execution due to concurrent cross-lane frontier or Plasma consumption, and adversaries may deliberately inject conflicting transactions into honest Sentinel lanes. Cross-lane concurrency conflicts are never attributed as Sentinel misconduct and must not trigger lane-level throttling or slashing; they are absorbed neutrally through deterministic per-account Plasma/PoW admission floors (`G16`).

<a id="rfc-03-section-9"></a>

### 9. Five-Tier Garbage Collection Taxonomy (B6)

| GC Category | Governance Level | Required Behavior |
| :--- | :--- | :--- |
| **1. Consensus Retention Eligibility** | **Protocol-Defined (Deterministic)** | All honest clients derive identical logical round watermarks for consensus vertices, fallback proofs, and epoch certs (`B8`) |
| **2. Certified DA Share Release** | **Protocol-Defined (Authenticated)** | Strictly governed by RFC-02 §7.2's four-part conjunctive release rule and §3.2 authenticated expiry evidence (`B7`, `R2`) |
| **3. Historical State Pruning** | **Protocol-Constrained (RFC-05 Seam)** | Preserves rollback windows, proof-serving obligations, and authenticated snapshot boundaries |
| **4. Local Cache Eviction** | **Implementation-Specific** | Go (`Pebble`/`HotStateCache`) and Rust (`Fjall`) manage RAM caches independently inside $\text{RSS}_{\text{op}}$ |
| **5. Database Compaction** | **Implementation-Specific** | Compaction schedules and storage layouts remain client-local, constrained by endurance and latency gates |

<a id="rfc-03-section-10"></a>

### 10. Independent NVMe Host-Write Endurance Gate (M4, M12, R4)

The governing RFC-00 continuous endurance constraint is **150 decimal TB of host writes per year** across all throughput regimes (4.76 MB/s continuous average over 31,536,000 seconds)—**not** a fixed universal per-block byte limit across lower throughput levels (**R4**).

The implied per-block host-write allowance scales inversely with sustained executed throughput $\lambda_{\text{exec}}$:

$$B_{\text{host/block}}(\lambda_{\text{exec}}) = \frac{150 \times 10^{12}}{31{,}536{,}000 \cdot \lambda_{\text{exec}}}$$

| Sustained Executed Throughput | Complete Payments/sec *(2 Blocks/Pay Model)* | Continuous Host-Write Allowance / Block | Governing Annual Ceiling |
| ---: | ---: | ---: | ---: |
| 500 blocks/s | 250 pay/s | **9,513 B/block** | 150 decimal TB/year |
| 1,000 blocks/s | 500 pay/s | **4,756 B/block** | 150 decimal TB/year |
| 2,000 blocks/s | 1,000 pay/s | **2,378 B/block** | 150 decimal TB/year |
| 4,000 blocks/s | 2,000 pay/s | **1,189 B/block** | 150 decimal TB/year |

*Analytical capacity allowance including all node-attributable host writes (WAL appends, flat-state and SMT commits, compaction, temporary checkpoints, recovery logs, and filesystem metadata), not measured SSD performance.*

Per **M12**, endurance accounting (`G8`) must measure total NVMe SMART `Data Units Written` (plus device-exposed internal NAND WAF where supported) across **all** operational lifecycle events—including crash-recovery WAL replay, snapshot installation, database rebuilds, and post-run deferred compaction drain—reported separately at $u = 0.25, 0.50, 1.00$ duty cycles.

<a id="rfc-03-section-11"></a>

### 11. Consolidated Falsifiable Experimental Gates (G1–G19)

All 19 gates execute under pinned revisions, deterministic seeds, RFC-00's physical Raspberry Pi 5 hardware-in-the-loop rule ($k \ge 3$ physical voting Pi 5s shaped at 100/25 Mbps, 100–250 ms WAN RTT), the shared 10M-account fixture, and pinned compiler/GC/transport settings (Go 1.26 / Rust, running profiling-enabled diagnostics separately from headline performance runs):

| Gate | Experiment | Primary Pass / Fail Criteria |
| :---: | :--- | :--- |
| **G1** | **60-Min Lifefin + Spam Endurance** | Simultaneous pre-GST DAG flooding, invalid-batch spam, and bypass load on physical Pi 5; RSS $\le \text{RSS}_{\text{op}} \le 6.054\text{ GiB}$ (6.5 decimal GB), 0 swap, honest commits recover via ACS |
| **G2** | **Credit-Window Saturation & Stall Recovery** | Stall execution while saturating admission; certification halts at $W_{\text{avail}}$; reserved $R_{\text{recov}}$ reconstructs stalled batch |
| **G3** | **24-Hour Persistent State-Bloat Griefing** | 20% QSR adversary maximizes new persistent keys and dust; active-state growth stays within §7 capacity invariant |
| **G4** | **Incomplete Dispersal & Reservation Exhaustion (B1)** | Byzantine assemblers flood uncertified reservations; $B_{\text{reserved}} + B_{\text{certified}} \le W_{\text{avail}}$, per-operator caps hold, abandoned tickets expire and release safely |
| **G5** | **Authenticated Recovery-Priority Flooding (B3)** | 20% Byzantine Pillars/Sentinels saturate `Class 0`; deduplication, per-peer caps, split sub-budgets, and 25 Mbps egress hold |
| **G6** | **Control Progress Under Suspended Payload (B2)** | Exhaust Horizon 2 via execution stall; Horizon 1 still completes epoch handoffs and ACS recovery without deadlock |
| **G7** | **Dynamic Plasma Oscillation Stress (M2)** | Alternating 100% spam and 0% idle sawtooth bursts with delayed feedback; damped convergence without honest lockout |
| **G8** | **24-Hour NVMe Endurance & Lifecycle Profiling (M4, M12, R4)** | Staged 500–4,000 blocks/s runs on physical Pi 5 including crash replay, snapshot install, and deferred compaction drain evaluated against the governing 150 decimal TB/year ceiling (9,513 down to 1,189 B/block) and $\le 12\text{ W}$ DC mean |
| **G9** | **Cross-Client Resource-Pressure Parity (B6)** | Go and Rust clients run under constrained RAM and distinct local cache/compaction policies; 100% identical canonical ordering and `StateRoot` |
| **G10** | **Normal <-> Degraded <-> Recovery Transitions** | Sentinel quorum offline -> bounded direct-Pillar `Degraded` mode inside 25 Mbps without skipping prior ordered batches -> clean recovery |
| **G11** | **State Expiry & Resurrection Under Archival Outage (B5)** | Expire inactive state while primary archival nodes are offline; verify witness resurrection availability, forged-proof rejection, and zero confiscation |
| **G12** | **Reservation Expiry vs. Delayed Certification Race (B7, R2)** | Deliver valid availability certificate right at/after canonical `maxCertifyOrder`; verify mutual exclusion, zero resurrection, anti-replay closure, and safe reclamation |
| **G13** | **24-Hour Control Operation with Payload Suspended (B8)** | Run Horizon 1 for 24 h with Horizon 2 paused; verify control-checkpoint compaction bounds RAM/disk while preserving all unresolved safety dependencies |
| **G14** | **Whole-System Memory Pressure Under Compaction & Recovery (B9, R3)** | Measure worst-case `MemAvailable`, kernel slabs, page cache, `mmap` PSS, and process RSS simultaneously under heavy compaction and recovery against 6.054 GiB ceiling; zero OOM-kill, zero swap |
| **G15** | **Go/Rust Canonical Parity Under Asymmetric Memory Pressure (B10)** | Subject one client to heavy memory pressure (`Pre-Order` drops and delayed execution) while the other runs unconstrained; verify 100% identical canonical state transitions |
| **G16** | **Adversarial Invalid-Batch Attribution Against Honest Lanes (M8, R5)** | Adversary submits cross-lane conflicting blocks and malformed transactions; verify availability signers are not slashed for unsigned execution validity and honest lanes are not erroneously throttled |
| **G17** | **Long-Term QSR Issuance vs. Persistent-State Capacity (M6)** | Simulate multi-year 5,000 QSR/day issuance, price swings, and grandfathered accounts against refundable deposit state ceilings |
| **G18** | **Plasma Stability Under Censored and Rejected Demand (M10)** | Inject heavy local mempool drops and selective censorship; verify diagnostic visibility while confirming local rejections cannot manipulate canonical Plasma prices |
| **G19** | **Recovery Authentication & Pre-Admission CPU Exhaustion (M9)** | Flood raw sockets with malformed and invalid-signature `Class 0` frames; verify pre-admission bounds protect authenticated recovery and consensus liveness |

<a id="rfc-03-section-12"></a>

### 12. Consolidated Review Disposition Record

<a id="rfc-03-section-12-1"></a>

#### 12.1 First Hostile Review (`v0.1` -> `v0.2`)

| ID | Finding | Resolution |
| :---: | :--- | :--- |
| **B1** | Incomplete credit lifecycle | Expanded to pre-dispersal reservation accounting ($B_{\text{reserved}} + B_{\text{certified}} \le W_{\text{avail}}$), per-operator/cohort caps, and expiring tickets (§3, G4) |
| **B2** | Backpressure deadlocks consensus recovery | Decoupled into three horizons (`Control-Plane`, `Ordered Payload`, `Executed State`) + protocol-specific Lifefin safety proof obligation (§4, G6) |
| **B3** | Recovery-priority weaponization | Added authenticated eligibility, per-peer/commitment caps, deduplication, split sub-budgets, and bounded service floor (§5, G5) |
| **B4** | Unenforceable memory ceiling | Separated OS/kernel reserve from process RSS and mandated proactive pre-OOM admission rejection (§6) |
| **B5** | Renewable Plasma fails to bound permanent state | Added persistent-state capacity invariant and comparative audit of refundable QSR deposits vs. period-bound state expiry (§7, G3, G11) |
| **B6** | Overly restrictive local GC | Established five-tier GC taxonomy preserving Go/Rust local cache/compaction independence (§9, G9) |
| **M1–M5** | Multidimensional Plasma, oscillation, attribution, endurance gate, qualified master law | Incorporated deterministic 4-dimension Plasma, EWMA/hysteresis damping, attribution boundary, NVMe SMART gate, and qualified master law (§1, §8, §10) |

<a id="rfc-03-section-12-2"></a>

#### 12.2 Second Hostile Review (`v0.2` -> `v0.3`)

| ID | Finding | Resolution |
| :---: | :--- | :--- |
| **B7** | Reservation expiry races delayed certification | Canonical consensus-ordered expiry (`maxCertifyOrder`), zero resurrection, and authenticated reclamation evidence (§3.2, G12) |
| **B8** | Independent control rounds accumulate unbounded history | Bounded control-plane retention invariant with periodic control checkpoints preserving all unresolved safety dependencies (§4.2, G13) |
| **B9** | Memory tiers overallocate usable physical RAM | Replaced fixed additive tiers with empirical $\text{RSS}_{\text{op}}$ derived from worst-case non-process memory and no `mmap` double-counting (§6.1, G14) |
| **B10** | Local resource pressure alters canonical validity | Three-tier rejection boundary separating pre-order local drops, deterministic protocol rejection, and mandatory ordered execution (§6.2, G15) |
| **M6–M12** | QSR supply deposits, deterministic contention, weaponized throttling, pre-admission auth CPU, rejected demand, reservation starvation, lifecycle endurance | Incorporated all seven major obligations and extended experimental gates G12–G19 (§3.3, §5, §7, §8, §10, §11) |
| **Go v1** | Implementation reconciliation (`C-05`–`C-14`) | Credited `budget.go`, `quarantine.go`, `wire.go`, `config.go`, and Euclidean-floor `dynamic_plasma.go`; added pre-allocation response reservations and cadence-scaling analysis (§2, §6.1, §8.2) |

<a id="rfc-03-section-12-3"></a>

#### 12.3 Final Closure Audit Amendments (`v0.3` -> `v1.0`)

| ID | Amendment Incorporated | Location |
| :---: | :--- | :--- |
| **R1** | Restored full Qualified Master Law with explicit safety/boundedness, conditional liveness, and safe-suspension clauses | §1 |
| **R2** | Made credit/reservation lifecycle strictly consistent across §3.1 and §3.2 (five states with `Expired` as terminal canonical outcome reclaiming capacity to `Released` while retaining anti-replay closure) | §3.1, §3.2, G12 |
| **R3** | Preserved RFC-00's exact 6.5 decimal GB (~6.054 GiB) RSS ceiling; explicitly prohibited silent inflation to 6.5 GiB under binary-unit reporting | §6.1, G1, G14 |
| **R4** | Generalized NVMe endurance gate to the governing 150 decimal TB/year (4.76 MB/s) ceiling across all throughputs (9,513 / 4,756 / 2,378 / 1,189 B/block at 500–4,000 blocks/s) | §10, G8 |
| **R5** | Bound Sentinel misconduct strictly to signed obligations, separating availability signer attestations from explicitly signed batch-assembler pre-filter obligations | §8.3, G16 |

**Epistemic Status and Promotion Decision:** `go-zenon-v1` client controls and Dynamic Plasma floor-division behavior reflect inspected source from Implementation Reconciliation Report v0.2. All protocol-level credit windows, Lifefin fallback proofs, memory margins, multidimensional Plasma controllers, and experimental gates G1–G19 remain unexecuted research obligations. RFC-03 v1.0 is promoted as the collection's fourth reviewed research baseline alongside RFC-00 v1.0, RFC-01 v1.0, and RFC-02 v1.0.

[Return to contents](#contents)

---

<a id="rfc-04"></a>

## Part 5 — RFC-04 — Parallel Account-Chain Execution

**Collection:** Network of Momentum Meta-DAG Consensus Research  
**Version:** 1.0 — reviewed research baseline (second hostile-review approval; residual notes R1–R2 recorded)  
**Research attribution:** TminusZ  
**Date:** 2026-12-03  
**Governing baseline:** `NoM_Meta_DAG_RFC-00_v1.0_tminusz.md`  
**Companion baselines:** RFC-01 v1.0 (ordering); RFC-02 v1.0 (dissemination and DA); RFC-03 v1.0 (bounded resource consumption); Implementation Reconciliation Report v0.2  
**Status:** Independent Developer Commons reviewed research baseline; non-normative for the deployed network; not an approved implementation specification or maintainer endorsement. Stage E0–E2 compatibility research may begin subject to the existing stage prerequisites and decision gates. RFC-05 v0.1 may be scoped. No executor, state-root design, consensus engine, storage migration, or spork is selected or authorized. No physical benchmark or new executable prototype has been completed. Prospective ordered-batch work remains blocked on the joint annex and applicable durability/proof requirements.

<a id="rfc-04-section-1"></a>

### 1. Abstract and research question

Can the existing Network of Momentum account-chain execution semantics support sustained, deterministic native payments on four Cortex-A76 cores without requiring a general-purpose speculative transaction engine, sacrificing independent validation, or exceeding residential hardware and network limits?

The research begins with DeeZ's existing optimized `go-zenon-v1` client, not an alternative VM. Its historical synchronization pipeline already parallelizes stateless verification and prefetching while retaining a single canonical writer. Its VM evaluates each account block against parent-pinned global state with an overlay of preceding blocks for that account. Newly confirmed Sends cannot be consumed in the same Momentum on the inspected canonical native execution path. Newly executed Fuse/CancelFuse operations do not immediately change another account's eligibility inside that Momentum: fused Plasma is read from the acknowledged historical state and consumption advances along the executing account chain.

These properties motivate a narrower hypothesis than arbitrary parallel smart-contract execution: **parallel account-local evaluation, sequential per-account dependencies, and deterministic content-ordered commit** may suffice for a substantial native workload. They do not establish independence of all verifier reads, contract effects, shared commit operations or implementation objects. This hypothesis must survive source audits, equivalence tests and physical measurement before adoption.

The objective is 250 complete native payments/s initially, 1,000 as baseline stretch, and 2,000 as long-term stretch, with RFC-00's ~1 s irreversible Send and ~2 s spendable Receive median stretch targets. Failure to reach any target is an informative result. No speedup justifies violating INV-01 through INV-08.

<a id="rfc-04-section-2"></a>

### 2. Scope, evidence discipline and decision order

<a id="rfc-04-section-2-1"></a>

#### 2.1 In scope

* Benchmark unmodified Go v1 execution and storage behavior before designing a parallel replacement.
* Separate cryptographic verification, state resolution, account evaluation, canonical commit, commitment generation and durability costs.
* Specify deterministic scheduling, invalid-input treatment, resource ceilings, parity and recovery for candidate parallel execution.
* Evaluate the incremental costs of authenticated state maintenance and witness processing without preempting RFC-05's trust model.
* Preserve the locked companion baselines and expose any proposed change to canonical acknowledgment or Momentum semantics as an explicit cross-RFC seam obligation.

<a id="rfc-04-section-2-2"></a>

#### 2.2 Out of scope

New general-purpose VM, replacement of deployed contracts, modifying emissions or collateral, prescribing Project Zeno's internal executor, selecting a Meta-DAG protocol, choosing a Momentum v3 schema, or requiring Go and Rust to share implementation code. External proof verification and channels are separately accounted; externally verified operations do not become native payments. This RFC does not authorize changes to active developer branches.

<a id="rfc-04-section-2-3"></a>

#### 2.3 Evidence classes

Use Stage 0 manifest vocabulary: `INSPECTED_CODE`, `INSPECTED_THEOREM`, `DERIVED_ANALYTICAL`, `ASSUMED_SENSITIVITY`, `MEASURED_HARDWARE`. Developer-reported measurements and reconciliation claims not independently reproduced are explicitly labeled as such in the source ledger; do not relabel them `MEASURED_HARDWARE`. Candidate mechanisms are proposed, not evidence of implementation. Attach source revision, path/line, workload, and units to every claimed result. Negative results and unresolved call paths remain visible.

Decision order: (i) establish reference semantics and reproducible fixtures; (ii) measure unmodified single-writer baseline; (iii) prototype minimal parallel evaluation only if a measured bottleneck warrants it; (iv) compare dependency-aware or commitment alternatives only if required; (v) select nothing until parity, crash safety, boundedness and hardware gates are met.

<a id="rfc-04-section-3"></a>

### 3. Pinned implementation and execution semantics

<a id="rfc-04-section-3-1"></a>

#### 3.1 Reference sources

Primary implementation: `go-zenon-v1-main.zip`, archive comment commit `124b4ced598e39431c4238c963b331a33f3d1d06`; archive SHA-256 `ae684cc62d04339297a41a445469b4b51f2df6a121143aec023dd9593be6ec4e`. Archive is a static source snapshot, not a verified signed commit or test attestation. The project declares Go 1.26.0 in `go.mod`. Local inspection environment has Go 1.23.2; compilation, race tests and benchmarks were not performed.

Secondary references: independent `zenon-rs` and legacy `go-zenon` for historical parity. The previous Rust work reported parity against Go dev `175f30560fa7347880f0c98cabb1ad27ba849f06`; pin full independent client revisions and compatible network/spork schedules before tests. This pass does not re-audit or compile the Rust client. DigitalSloth's `56ce2c384966f2f1940967257a0788d3998a5eef` is the state-tree research reference from RFC-00 §8, not a merged Go v1 dependency. The branch itself has not been reopened in this pass. Momentum-Mahi is an external proposal, not the pinned execution reference. Its published [virtual projection](https://github.com/0x3639/zenon-consensus-upgrade/blob/main/website/docs/specification/virtual-momentum-projection.md) and [FastPath design](https://github.com/0x3639/zenon-consensus-upgrade/blob/main/website/docs/specification/uncertified-meta-dag.md) were inspected in the reconciliation conversation; those pages are mutable links, not a pinned proof or implementation. Pin a full revision before E0 use. No bridge proof is relied upon here. This revision reopens the local archive for targeted checks of `momentum_vm.go:146–242`, `account_block.go:939–978`, `vm.go:175–283`, `momentum_store.go:1428–1509` and `quarantine.go` (FarEmbeddedAckGap). Other call-path claims retain the prior inspection provenance.

<a id="rfc-04-section-3-2"></a>

#### 3.2 Source-to-obligation map

| Source locator in Go v1 | Inspected behavior | Consequence / unresolved obligation |
|---|---|---|
| `internal/protocol/pipeline/pipeline.go:152–225` | Positional body/header matching; preverified verdicts attached to original block pointers; error consulted at canonical verification step. | Preserve identity and error precedence; immutable input lifetime is mandatory. |
| `pipeline.go:423` (`PrefetchBatch`), `:665–700`, `:1200–1292`, `:1294–1622` | Read-ahead, single-writer import, coalesced historical commit with staged history and spork boundaries. | Historical batch throughput is not live finality; measure direct vs coalesced paths separately. |
| `internal/vm/supervisor/momentum_vm.go:146–242` | Sequential loop; parent-pinned verifier context plus same-address overlay; separate canonical commit; `ContractSend` handling; final patch hash. | Candidate B must preserve same-address order and exact contract/descendant handling; no unconditional parallel-safety claim. |
| `internal/vm/supervisor/supervisor.go:117–192` | Verifies external block; derives account state; passes explicit parent Momentum store into VM. | Snapshot identity, state loader and spork context must remain identical. |
| `internal/vm/supervisor/vm.go:104–172,175–283` | Reads historical acknowledged fusion state and account-local cumulative consumption. | C-14: no newly executed cross-account Fuse/CancelFuse eligibility dependency on the inspected path; same-account accounting must serialize. |
| `vm.go:306–348,494–515` | Send validation (including embedded-destination method checks), transfer and Receive from the supplied Momentum store. | Account-local candidate initially restricted to ordinary native user payments; contract-directed Sends require separate audit. |
| `internal/vm/verifier/account_block.go:939–965` | Receive checks originating Send exists and confirmation height does not exceed acknowledged Momentum; contains historical receiver-mismatch exception. | No same-Momentum newly confirmed Send consumption under the inspected native path; legacy exceptions require replay vectors. |
| `supervisor.go:307–444`, `vm.go:518–860` | Embedded Receive generation, rollback/refund semantics, descendants and regenerated hash comparisons. | Keep contract chains and descendant groups atomic at the scheduling boundary; preserve successful protocol-level refund outcomes vs failures. |
| `internal/vm/verifier/momentum.go:343–503` | Content/body matching, resource caps, per-address continuity, descendant verification. | Input ordering is consensus-visible; actual validity rules are not merely per-address balance checks. |
| `internal/chain/momentum_store.go:1428–1509`, `internal/chain/mailbox.go:191–269` | Commits account patches, mirrors ZNN balance, confirms descendants before parent, mutates shared mailboxes and indexes. | Account-local evaluation does not make shared commit operations commutative. |
| `internal/storage/patch.go:167–181,257–309,423–447` | Last-write-wins patch merge; byte-sorted canonical entries; streamed SHA3 patch digest. | Preserve byte-exact historical commitment and duplicate-key/deletion behavior; never combine hashes as substitute for canonical patches. |
| `internal/storage/overlay.go:66–106,258–358,460–515` | Mutable overlay with local scratch/state; pooling and save/reset. | Pool availability is not thread safety. Assign private overlay lifetime per worker/account and bound retained capacity. |
| `internal/pow/dynamic_plasma.go:214–297` | Euclidean-floor resource-price update. | Maintain integer rounding, input order and phase-specific update semantics across clients. |

References C-08 through C-14 are implementation reconciliation findings, not new speed measurements. The direct source check of VM and verifier paths above corroborates the narrowed native hypothesis; it does not establish thread safety of all shared objects. Run a complete transitive read/write audit of `StoreLoader`, historical staging, `ChainCache`, contract registry, epoch stats, verifier caches, snapshots/iterators and all functions reachable from the parallel-safe class before any concurrency is enabled.

<a id="rfc-04-section-3-3"></a>

#### 3.3 Current path vs prospective Meta-DAG execution

In the inspected Phase 0 path, detailed Momentum contents are already selected and committed. Invalid body or commitment mismatches can cause rejection of the whole candidate Momentum (`momentum_vm.go:146–242`); errors can have distinct peer attribution. An ordered Meta-DAG input batch may instead contain conflicting proposals whose deterministic disposition is part of the new protocol. These are not interchangeable semantics.

Maintain two explicit modes of research:

* **Compatibility mode:** identical accepted input and canonical bytes/errors to existing Phase 0 serial execution. Invalid Momentum remains invalid; no silent per-block skip or rewritten signed content.
* **Prospective ordered-batch mode:** RFC-01/02/03 define immutable ordered batch inputs and a versioned execution-result specification, including deterministic per-block rejection/descendant handling where allowed. This mode is not implemented in Go v1. Design and prove its input-to-executed-Momentum mapping before benchmarking it as consensus-compatible.

<a id="rfc-04-section-3-4"></a>

#### 3.4 Ordered-batch reference contract — draft comparator only (B1, B3)

Define an immutable canonical stream of top-level inputs, exact byte framing, order and duplicates, authenticated parent/acknowledgment resolver, protocol version and deterministic vector of resource caps. Before executing, a serial admission pass assigns each candidate a conservative deterministic work reservation (bytes, cryptographic work, contract/descendant maximum, state growth, Plasma work class); choose a canonical prefix within all caps, with an explicit overflow disposition. Do not recycle reservations from failed inputs within the wave. Bound even the rejected-input metadata and parsing work by separate offered-byte/count/work ceilings before ordering. If the resource upper bound cannot be established, the operation is outside this experimental contract. Admission is independent of local pressure and success/failure of preceding execution; actual successful user Plasma accounting is distinct from work reservations. This conservative reservation may waste capacity; compare with a success-dependent serial-budget policy only as a separate reference variant, which cannot inherit B's independence proof. State allocation reservations use upper bounds, not merely average net growth; releases do not increase this wave's budget. No unauthorized change to Phase 0 Plasma semantics.

For the prospective comparator, traverse admitted items in immutable canonical order. An accepted operation atomically applies its prescribed account and shared effects; a deterministic state-invalid operation discards its entire private transaction/descendant effects, advances neither frontier nor account Plasma consumption, and cannot confer a valid predecessor or claim right. Its work reservation remains consumed for the wave; repeated rejected work is subject to RFC-03 neutral admission rules, not an unbounded free resource. PoW is not a globally consumed nonce in this candidate: no new nonce-spent state is introduced; replay protection follows canonical block identity/frontier and admitted-work rules. Descendants are an atomic scheduling group; a valid protocol refund is an accepted outcome, not a rejected transaction. A later block must validate against the last accepted frontier and exact authenticated acknowledgment; no hidden retries or reordering. Shared receive uniqueness and other mutable checks occur at canonical commit, with atomic rollback of a failed item's tentative effects. A local storage/availability error pauses and recovers; never emits a canonical rejection. Define a finite versioned error enum, total precedence and overflow policy before any oracle implementation; no Go error strings or local clock values enter consensus.

The outcome record must bind version, chain/epoch/wave, ordered input commitment, canonical input index and block hash, disposition (accepted/rejected/overflow), stable reason code, accepted descendant group commitment, executed-state commitment and actual deterministic resource accounting. Use a domain-separated canonical encoding and commitment authenticated by the execution-finality statement. Exact field widths, reason registry, hash framing and header placement require a joint RFC-01/03/05 annex; no new mandatory root or deployment authorization. `ChangesHash` alone is not evidence of identical rejected-input outcomes. Ordering does not establish successful execution or spendability.

**R1 — Residual ordered-batch crowding obligation (closure audit):** The draft comparator leaves account Plasma unchanged on deterministic rejection while consuming the reserved wave work. A funded account may therefore submit mutually conflicting signed blocks across lanes and use losing inputs to crowd out honest work without consuming additional account Plasma. Up-front work bounds establish a capacity ceiling, not fair admission or an adequate marginal cost of rejected work. The joint RFC-01/03/04/05 ordered-batch annex must evaluate a deterministic, account-attributable rejection charge, cooldown, or equivalent bounded neutral admission mechanism; distinguish objectively attributable rejected work from benign concurrency conflicts and invalid/unauthenticated third-party input; preserve signed-obligation accountability under RFC-03 §8.3; and specify cross-client outcomes, caps, replay resistance and honest-access falsifiers. No rejected-block Plasma charge, cooldown or other new canonical rule is selected here. Add this attack to prospective P5/E04/E15 when the annex is eligible for testing; do not claim prospective qualification before resolving it. Existing Phase 0 rejection semantics remain unchanged.

This is a draft reference contract, not a selected protocol. E0–E2 compatibility tests use the existing atomic-body serial reference only. Prospective E04/E15 and the invalid-ordered-batch portion of P5 remain blocked until a complete versioned serial oracle, resource admission specification and outcome commitment annex are approved and independently implemented. If the proposed semantics conflict with locked baselines, document the seam rather than silently updating them.

<a id="rfc-04-section-3-5"></a>

#### 3.5 Momentum-Mahi boundary (external reconciliation)

The published Momentum-Mahi proposal introduces FastPath-dependent same-wave Send→Receive, Kahn causal projection and inline embedded receives. These are proposed new verifier semantics, not C-10/C-14 properties of Go v1. Treat as a distinct C-M research variant with its own serial oracle, dependency rules, availability and executable-finality proof. A uniqueness certificate does not prove successful execution or inclusion; verify that canonical projection cannot discard a certified spend due to deduplication, resource caps, invalid ancestors or competing ordered inputs. No same-wave feature or consensus engine is selected; maintain the existing two-boundary comparator. Header v3/v4 coordination remains outside this revision.

<a id="rfc-04-section-4"></a>

### 4. Candidate execution architectures

| Candidate | Mechanism | Benefit sought | Disposition |
|---|---|---|---|
| A — optimized single-writer | Existing parallel stateless verification and read-ahead; existing sequential account evaluation and canonical commit. | Minimal change; clear reference and compatibility. | Mandatory baseline and preferred if targets met. |
| A+ — dependency-safe inter-wave pipeline | Overlap stateless preparation and permitted persistence/commit work across waves; retain exact serial execution semantics. | Improve utilization where stage overlap dominates. | Conditional comparator; no stale-parent evaluation. |
| B — bounded account-local parallel evaluation | Workers evaluate whitelisted account-local operations against immutable parent and own sequential prefix; single deterministic commit. | Exploit existing NoM semantics without speculative rollback. | Primary research hypothesis, contingent on source audit and measured need. |
| C — deterministic dependency-aware executor | Explicit dependency barriers/graph for operations not safely covered by B; only proven conflict-free subgraphs parallelized. | Handle hot/shared operations or future semantics if B inadequate. | Conditional comparator; no speculative engine selected. |

Do not compare a fully optimized new executor only against a deliberately serial, unoptimized reference. A includes all existing legal optimizations. Measure A with equivalent resource settings, verification obligations and durability. Avoid assuming Go or Rust is inherently faster. If A meets a target tier and B has no material system-level benefit, retain A. If A misses because of storage, commitment or network constraints, address that measured bottleneck rather than introducing more VM concurrency. A candidate that only improves historical replay has not met a live-capacity gate.

<a id="rfc-04-section-4-1"></a>

#### 4.1 Candidate B: immutable evaluation context

Define an ordered canonical input body `B = (b_0, ..., b_(W-1))`, authenticated parent state `P`, fixed protocol parameter/spork version `V`, and an authenticated acknowledged-state resolver `A(h, hash)`. Here W counts declared top-level scheduling units; separately account every descendant block and byte/work cost. Historical acknowledgments must resolve exactly to the permitted canonical snapshot, not merely a height. Freeze body ownership, parameters, context and preverification identity until all tasks terminate.

Each worker evaluates its assigned address's blocks in their original relative order. Its read view is the protocol-prescribed combination of P, authenticated historical state A, and earlier successful local account transitions. For Phase 0 compatibility, parent-pinned global reads remain pinned even if an earlier canonical commit would have mutated another address. Local results include canonical resulting block bytes, account patch, necessary global-commit inputs and typed error. Never expose partially completed evaluation to RPC, consensus, other accounts or a new parent snapshot.

Initial allowlist: native UserSend and UserReceive involving non-embedded addresses, ordinary canonical payloads, no descendants and a fully audited transitive read/write footprint. Do not assume this allowlist alone proves independence: historical exceptions, aliasing of receive claims, spork resolution, resource checks and shared caches still require audit. Embedded methods and unknown/future block types enter a serial reference path until explicitly admitted with proof and tests. An arbitrary transaction's declared access list is not trusted to define its actual dependency footprint.

<a id="rfc-04-section-4-2"></a>

#### 4.2 Deterministic commit and error precedence

Candidate B's merge replays `ApplyAccountBlockCommit` semantics in exact content order, including descendant ordering, mailbox transitions, confirmation heights, account header indexing, balance mirrors, deletes and overwrites. Do not merge per-worker final state indiscriminately: two different sources can send to one mailbox, and one Receive modifies sender and receiver metadata. A sorted final key list is not equivalent to ordered application of shared operations.

At the next canonical index i, the commit coordinator consumes only the result belonging to i, never whichever worker finishes first. Earlier canonical verification, evaluation and commit failures take precedence over later results, including an earlier commit failure before a later worker evaluation error. For Phase 0 compatibility, abort/discard the uncommitted Momentum on the same canonical failure as serial execution. Cancel and join every worker before releasing snapshots, returning overlays to pools or publishing a result. Resource or I/O failure is a local recovery event, not a new consensus-invalid transaction reason. Preserve body-tamper classification and historical exceptions; do not punish peers for local generation or I/O failures. Exact status/error equivalence must be defined at the consensus-visible and peer-policy boundaries.

For B qualification, deterministically partition by audited dependencies, retaining canonical index order for shared commit. Segment at unknown/shared evaluation dependencies; evaluate eligible account-local prefixes concurrently against the prescribed immutable parent and same-account prefix; execute serial-only groups at ordered barriers. An embedded-contract or unknown group cannot trigger automatic whole-body serial fallback as the production candidate. Only proven independent evaluation may cross a barrier; if an audit finds a true dependency, preserve it even if this reduces speed. Bound segment count, serial work, lookahead and wasted work; pre-admission caps must account for barrier-heavy mixes, and already-ordered work cannot be discarded. Whole-body fallback is allowed solely as an E2 diagnostic correctness scaffold, not an adversarial P3/P5 or E13 pass. The one-contract-per-1,000-block injection test can falsify B's suitability; no promise of speedup for every dependency pattern.

**R2 — Residual barrier-fragmentation obligation (closure audit):** P3 must test both uniformly interleaved and clustered serial-only contract operations at the same offered 80/20 mix. In the illustrative 1,000-top-level-block wave with a serial-only operation every fifth index, roughly 200 short four-block native segments can incur dispatch/join overhead greater than useful evaluation savings; this is an analytical scheduling sensitivity, not measured performance. Compare strict segment barriers with bounded evaluation across barriers only where the transitive read/write and validity/error-precedence audit proves independence of the prescribed immutable parent/acknowledged state and same-account prefix, including embedded-contract effects and shared resource checks. Commit all results strictly at canonical index order, respecting actual dependencies and discarding speculative results on earlier failure. Do not reorder canonical execution or assume parent-pinned reads alone prove safe cross-barrier evaluation. Record segment size/count, dispatch/join cost, buffered results, serial fraction, memory, latency and throughput versus A/A+; reject B for a tier if the measured fragmentation penalty defeats the existing advancement gates. R2 is a Stage E2/E13 obligation, not a claim of independence or a mandated optimization.

#### 4.2a Candidate A+ (B5)

Overlap stateless verification, decoding and bounded prefetch for wave k with wave k−1 work. Stateful evaluation of k may start only when k−1 has produced a complete immutable, authenticated logical parent view including all relevant effects; no reading partially committed or stale state. Overlap durable flushing of k−1 only under the D2 recovery contract (§8.2), or independent background work under D1. Preserve exact serial ordering and error semantics, cap number/bytes of in-flight parents, flush ordering and speculative preparation, and pin snapshots until dependents finish. If logical commit/hash is itself the dependency bottleneck, A+ cannot hide it. Compare measured overlap benefit under the same full-node CPU and storage contention; no fixed two-core assignment assumed.

<a id="rfc-04-section-4-3"></a>

#### 4.3 Candidate C: dependency scheduling only where necessary

For each scheduling unit define complete, conservative protocol-derived reads R_i and writes W_i partitioned into frozen parent reads, account-local prefix effects, and ordered shared effects. Include hidden reads and writes via embedded contracts, descendant creation, counters, epoch state, token supply, historical loader and version changes. Add directed edge i→j when serial semantics require j to observe or follow i (i < j); shared effects already handled by the canonical commit path are not automatically parallel VM dependencies. Preserve original order of noncommuting effects. Unknown effects serialize. Read/read conflicts require no state dependency but may contend on physical resources.

A graph with no edges is not sufficient proof if dependency classification is incomplete or mutable reads escape the declared context. No wall-clock scheduling decision may determine canonical result or price. Bounded deterministic fallback on discovered unknown dependencies must discard private speculative work before restarting with the reference semantics. No unconstrained retry loop. Optimistic/speculative scheduling is a separate candidate only if a simpler approach demonstrably fails; include its worst-case abort and re-execution costs in admission.

<a id="rfc-04-section-5"></a>

### 5. Correctness obligations

<a id="rfc-04-section-5-1"></a>

#### 5.1 Equivalence statement

Let `Serial(P,B,V,A)` be the reference transition (including error and commitment rules), and `Parallel(P,B,V,A,schedule)` a candidate implementation. For every permitted input and scheduling interleaving, given the same authenticated history and protocol version:

$$\operatorname{Obs}(\mathrm{Parallel}(P,B,V,A,\sigma))=\operatorname{Obs}(\mathrm{Serial}(P,B,V,A))$$

`Obs` includes canonical accepted/rejected outcome, canonical error class/precedence, produced block and descendant identity/order, balances, Plasma, frontiers, pending sends/receive consumption, contract state, confirmation indexes, state transition bytes and defined commitments. Local performance, cache eviction and database physical layout are excluded unless a historical encoding rule explicitly makes them canonical. An implementation may encounter a local failure, but it must recover/retry without claiming a different canonical result; parity is assessed once both complete identical input. A local failure cannot count as a successful execution.

Proof sketch for the restricted B class (conditional, not a completed proof), initially **only fixed-body Phase 0 compatibility** after deterministic global resource checks: each account projection has the same initial state and the same ordered local prefix, so inductively each pure deterministic evaluation produces the reference local patch if all reads obey §4.1. Replaying the same effects in canonical order then preserves the global intermediate commit state by induction. The proof fails if any evaluation depends on a mutable global value changed by a preceding different account, any local result escapes its scope, an earlier global commit changes validity, or error precedence diverges. The proof obligations are to establish the hypotheses for actual code, not merely restate induction.

B1/B3 refinement: do not apply the proof to prospective ordered batches until §3.4 is fully specified. Even with deterministic up-front work caps, shared receive/commit validity can change a later same-account prefix; defer that prefix or re-evaluate within a bounded deterministic barrier, never use a patch derived from a rejected predecessor. In `account_block.go:945–978`, originating Send and confirmation height are checked before receiver mismatch (historical exception at 961–967), then `accountStore.IsReceived` at 969–975. `momentum_vm.go:157–185` pins reads while `momentum_store.go:1494–1506` performs shared mailbox confirmation. These inspected paths establish an alias/error-precedence audit obligation, not a demonstrated double-credit bug. Trace two distinct receivers targeting one FromBlockHash, permitted historical exceptions, local account IsReceived and global mailbox effects; exclude aliasing groups from B until exact reference equivalence is demonstrated. If a global cumulative cap depends on earlier success, the decision is serial and must be modeled as such.

<a id="rfc-04-section-5-2"></a>

#### 5.2 Mandatory dependency and adversarial cases

| Case | Required parity |
|---|---|
| Multiple chained blocks for same address; gap, duplicate or forked Previous | Reference continuity, balances and cumulative Plasma; no goroutine ordering dependence. |
| Same Send claimed twice, wrong receiver, historical receiver exception, stale acknowledgment | Exactly reference receive consumption/invalidity; no double credit. |
| Many independent Senders to one receiver or embedded address | Canonical mailbox/sequence/index order, including duplicate keys and FIFO counters. |
| Receive for Send included only in current Momentum | Reference rejection; no accidental new visibility due to shared mutable overlay. |
| Fuse/CancelFuse and beneficiary user blocks in same Momentum; different acknowledgment ages | Historical eligibility pinned; correct per-account consumption and historical lookup failures. |
| Contract Receive, generated descendants, refunds, ABI edge cases, cross-contract calls | Reference regeneration, method rollback and valid refund semantics, no partial descendant confirmation. |
| Epoch reward/update, spork activation, Dynamic Plasma price and parameter change | Canonical version/height/acknowledgment and boundary-specific update timing. |
| Cold/missing snapshot, cache eviction, local read/write fault, canceled workers | No incorrect invalidity, no premature publication or use-after-release; deterministic recovery. |
| Invalid signatures/body mismatch plus earlier/later errors | Preserve canonical error precedence and correct peer attribution, even with parallel preverification. |
| Token amounts/overflow/zero values, deletion vs overwrite, sorted patch boundaries | Exact reference arithmetic, patch bytes and commitments. |

Prove conservation per token across account balances, pending transfers, contract operations, mint/burn and any protocol-defined fees. A balance sum alone cannot verify unique claim rights or canonical state. In future ordered-batch mode, rejected predecessors may invalidate dependent successors; specify deterministic handling without allowing reordering, hidden retry or missing credit accounting. No `skip` semantics inferred from Phase 0 behavior.

<a id="rfc-04-section-5-3"></a>

#### 5.3 Cross-client and formal work

Construct small exhaustive dependency traces (2–4 accounts, short chains, historical anchors, shared destinations, faults), randomized larger traces and adversarial mutations. Run serial/parallel comparisons across worker counts 1–4, randomized scheduling, cold/warm caches and varying GC. Compare canonical patches/roots and error class, not only balances or latest height. Instrument out-of-allowlist read/write detection in debug tests; run race detector and fault injection separately from throughput measurements. Use independent Rust executor as an oracle only where versions and canonical rules match; compare legacy replay for historical exceptions. Any independent agreement is supporting evidence, not a proof of absence of shared specification bugs. Record pinned code and toolchain, seed and minimized failing trace. No formal verification or new tests are claimed completed by this RFC.

<a id="rfc-04-section-6"></a>

### 6. Throughput, pipeline stability and four-core resource model

<a id="rfc-04-section-6-1"></a>

#### 6.1 Definitions and capacity targets

Measure offered, admitted, ordered, executed-valid and rejected account blocks/sec independently; report top-level and descendant counts, user/contract operations, actual paired completed payments/sec, latency, queue depth and failed/censored submissions. A Send alone is not a complete payment. For pure native payment experiments assume two account blocks per completed payment; steady-state accounting must reconcile in-flight inventory so queued Sends do not inflate completed throughput. Count proof-verified external operations separately.

For an execution wave of W=1,000 top-level native blocks and arrival rate lambda blocks/s, interval T=W/lambda. At target utilization rho<=0.75, maximum mean service time of a serial bottleneck is 0.75*T (RFC-00 §6.1).

| Complete payments/s | Blocks/s | Wave arrival interval | Mean serial-stage budget |
|---:|---:|---:|---:|
| 250 | 500 | 2,000 ms | 1,500 ms |
| 500 (diagnostic) | 1,000 | 1,000 ms | 750 ms |
| 1,000 | 2,000 | 500 ms | 375 ms |
| 2,000 | 4,000 | 250 ms | 187.5 ms (185 ms conservative target) |

The table is `DERIVED_ANALYTICAL`, not a proposed mandatory wave size or consensus round duration. A 1,000-block batch at 500 blocks/s alone may require up to ~2 s to fill under steady arrival. At idle or 5 pay/s, forced fill would be far worse. Measure variable-size/max-wait batches and actual latency; do not reuse 1,000-block full waves as the only latency fixture. A body containing contract descendants may exceed the equivalent work of 1,000 plain blocks. Use bytes, work and persistent allocation caps in addition to count.

Latency-bounded variable-wave sensitivity (M2), assuming steady offered rate, two native blocks/payment, no rejected work and timer-driven cut; fractional entries are means, not fractional blocks:

| Pay/s | Blocks/s | Mean W at 250 ms | Mean W at 500 ms |
|---:|---:|---:|---:|
| 5 | 10 | 2.5 | 5 |
| 250 | 500 | 125 | 250 |
| 1,000 | 2,000 | 500 | 1,000 |
| 2,000 | 4,000 | 1,000 | 2,000 |

Mean serial budgets are 187.5 and 375 ms respectively, independent of W for each fixed cadence. Respect actual protocol caps; 2,000-block waves are sensitivity only. Fit service cost S(W) = alpha + beta W plus measured nonlinearity, skew, descendants and contention; profile alpha separately from per-block beta, including empty-wave suppression and idle control checkpoint costs. Fixed cost per block at 2.5 vs 1,000 blocks is 400x if alpha unchanged. No implied latency pass.

<a id="rfc-04-section-6-2"></a>

#### 6.2 Stages and shared hardware

Distinguish network retrieval/decoding, stateless authentication, historical/current-state resolution, account evaluation, ordered commit + canonical commitment, durable publication and client notification. Stages may overlap where semantics permit. For each resource r with available capacity C_r, require total measured demand D_r(lambda) below sustainable capacity with headroom; count simultaneous workers, consensus, network, storage, GC, proof checks and recovery. Independent 75%-utilized serial stages sharing the same four cores are not independent capacity reservations.

A simple CPU sensitivity: 4 cores × 0.75 = 3 core-seconds per second if reserving 25% of aggregate CPU; at 4,000 blocks/s this gives at most 750 microseconds of aggregate CPU work per block before subtracting baseline control/recovery activity. If such baseline activity consumes 0.8 core-seconds/s, 550 microseconds/block remain. These are illustrative scheduling budgets, not measured CPU limits or mandatory operating percentages. Amdahl's law for a serial fraction f: ideal speedup <= 1/(f+(1-f)/p) before scheduling, memory and I/O overhead. With p=4, f=0.25 gives ~2.29x; f=0.5 gives 1.6x. Measure f separately for evaluation, shared commit, commitment and storage; compare actual end-to-end speedup, not just worker-loop speed.

**E1 Amdahl stop/go (B5, M6):** for each horizon and workload measure contention-loaded baseline serial critical-path service S_A, fraction a attributable exclusively to eligible account-local evaluation, effective worker count p_eff <= 4, and added scheduling/merge overhead H. Optimistic bound S_B >= S_A[(1-a)+a/p_eff]; modeled service adds H. Proceed to B only if this bound can meet the tier's 0.75T budget (and actual measured shared-resource capacities permit it) and a conservative measured overhead sensitivity leaves material headroom. Equivalently for p_eff >1, require a >= (1 - (0.75T-H)/S_A)/(1-1/p_eff); if >1 impossible. At f=0.75 ideal 4-core speedup is only 1.23x. This is a serial critical-path sensitivity, not an additive model of overlapping CPU/I/O stages; diagnose actual critical path and queue rates. Measure confidence/variance before selection. Horizon Q separately profiles ML-DSA verification, key/witness decoding, hashing, DA and control; B cannot cure a saturated authentication or network stage. No transfer of Horizon C gain to Q.

A workload-skew bound is max(total account-local CPU work/p, largest serial account-chain work) before commit and scheduling overhead. For example, if one account owns 40% of uniform-cost evaluation work, evaluation-only speedup cannot exceed 2.5x even with unlimited workers. Real hot contracts can be more expensive per block. Include hot-account/hot-contract fixtures; do not claim fourfold scale from four cores.

<a id="rfc-04-section-6-3"></a>

#### 6.3 Bounded queues and merge head-of-line behavior

Bound all in-flight work by count AND bytes/work: decoded body, retained immutable snapshots, preverified metadata, read-ahead, per-account overlays, result queue, commit patch, rollback/recovery and temporary disk. Reserve before allocation or execution. A slow earliest index can block ordered merge while later workers finish; use a bounded canonical lookahead/reorder window and backpressure when it fills. Ensure next required index can acquire a reserved worker and memory even when later results consume their allocation. Account a conservative worst-case result/patch amplification per admissible work unit; if unknown, exclude the unit from parallel evaluation until bounded. Cancellation joins workers and releases reservations; no unbounded goroutine creation, retained slices or cached historical views.

M1: bound simultaneous historical snapshot handles, cache bytes and pinned storage/version lifetime independently of worker count. Deduplicate exact `(height,hash)` handles with refcounts only where thread safety is verified; cap historical read/prefetch work and retain a reserved slot for earliest canonical progress. Release in finally/defer on all paths; avoid waiting for resources held by later results. `vm.go:244–267` uses StoreLoader with deferred release after reads; `:205–239` checks canonicality and compatible ChainCache. `quarantine.go:28,393–410` defines 360 as a far embedded acknowledgment threshold, not a universal recency window. Test 360 distinct valid heights where legal and actual maximum permitted spread, across cache-hit and StoreLoader-miss paths; count handles and bytes, pinned compaction versions, lock waits, latency and cancellation. No claim that hundreds of handles are currently pinned by Go v1.

Separate local admission from deterministic protocol admission (RFC-03 §6.2). No ordered input is dropped due to local RSS. Protocol caps on ordered batch work and post-order queue must be set such that the weakest supported reference hardware can process accepted work under the declared fault assumptions. If capacity is temporarily exhausted, pause new payload admission while retaining control and reserved recovery service. Prove that already-ordered work can complete within bounded resources; a queue limit alone is not such a proof.

<a id="rfc-04-section-6-4"></a>

#### 6.4 Plasma and feedback seam

Keep the existing Euclidean-floor Fusion/PoW controller as the unmodified Phase 0 comparator. Under future semantics define deterministic work metering: bytes/witnesses, fixed cryptographic/ABI cost weights, conservative access/contract/descendant counts, persistent state allocation and any bounded iteration cost. Cost classes must not depend on local cache misses, lock duration, thread count or measured wall time. Use actual profiling to calibrate proposals, then lock canonical integer cost tables by version. If conflict classes depend on the ordered batch, define when resource limits and validity are evaluated, avoiding circular admission/price computation. Account rejected work and failed prefilters without making locally observed spam canonical.

Follow RFC-03 §8.2: distinguish cadence-normalized prices vs periodic checkpoint updates; no silent 10 s -> 250 ms update-frequency migration. Keep same-account cumulative Plasma sequential and acknowledgment resolution exact. A new contract or authorization scheme must supply bounded work classification or remain excluded from the candidate until its cost is justified. Recovery traffic remains protected by RFC-03's service floor.

<a id="rfc-04-section-7"></a>

### 7. Ordering, execution and spendable finality

Under the inspected Phase 0 semantics NoM's native Send/Receive flow crosses an executed-state boundary; the separate C-M proposal would change this rule and requires independent proof. Measure separately: submission, admission, data availability, ordering, execution/commitment, protocol-defined irreversible execution finality, durable local publication, Receive construction/submission, Receive execution and spendable finality. An ordered batch can contain invalid or unavailable content; do not present its ordering time as successful transfer finality. Legacy DPoS confirmation is not automatically zero-rollback BFT finality.

RFC-01 §6.1 retains three anchoring options: (A) canonical Momentum per executed wave, (B) fast waves and periodic canonical checkpoints, (C) versioned executed-wave acknowledgment plus separate checkpoints. RFC-04 does not select among these. For every tested option, state exactly which authenticated executed state a user block may acknowledge; if Receive must wait for a checkpoint, include that wait. Existing verifier paths do not authorize uncheckpointed wave acknowledgment. Include wallet/RPC construction, acknowledgment freshness, parent derivation, reorg/spork behavior, epoch pricing and contract semantics in the seam audit. A state commitment computed locally does not prove it is canonically finalized.

At 250 ms full waves, two execution boundaries do not establish 500 ms spendability: dissemination, order, execution, receiver reaction, alignment and retry add costs. Conversely a one-second Send and two-second Receive median are hypotheses, not consequences of the verifier. Report P50/P95/P99 and failure/censorship fraction using a single monotonic client trace or correlated clocks. Record fraction completing within the stretch targets. Do not time only successful survivors.

Header-rate sensitivity: one header per 10 s yields 3.1536M/year; per 1 s yields 31.536M/year; per 250 ms yields 126.144M/year, even if empty. Include idle checkpoint/control cost and distinguish execution-wave records from durable canonical headers. Commitment format coordination is separate from RFC-04: Go v1 reserves v3 but existing verifier accepts v1/v2, and DigitalSloth StateRoot, WitnessRoot and BFT QC need explicit authenticated framing and activation. No demonstrated cross-branch schema collision is claimed. Do not modify locked RFCs or choose v3 fields here.

<a id="rfc-04-section-8"></a>

### 8. Authenticated commitment, durability and NVMe endurance

<a id="rfc-04-section-8-1"></a>

#### 8.1 Commitment accounting

Separate canonical `ChangesHash` from any authenticated long-lived `StateRoot`. Go v1 patch hashing is a canonical SHA3-256 encoding over sorted mutations in the inspected code. Preserve historical commitments exactly (including compatibility exceptions). A hash of per-worker patches is not equivalent to hashing the merged canonical patch. Measure merge sorting/iteration, encoding/hash CPU, changed key counts, overlay peak and storage writes independently.

DigitalSloth's pinned selective SMT work in RFC-00 §8 is a candidate additional commitment cost, not a full authenticated snapshot model. Compare unmodified Go v1 flat/versioned baseline to a separately pinned instrumented state-tree integration only after an explicit compatibility mapping. Do not claim that Go v1 already includes that branch, or that a balance/contract root authenticates all validation inputs. RFC-05 owns validation-state coverage, authenticated recovery objects and proof/retention semantics. RFC-04 must expose a deterministic transition interface sufficient for RFC-05 to authenticate every required validation domain; if a key is reconstructible, state the derivation and authenticated prerequisites.

Measure logical key changes, distinct keys, tree nodes touched, repeated-key coalescing, shared-node reuse, proof-generation and verification scratch, peak tree/database occupancy, writes from pruning and checkpoint installation. Compare exact-root-per-executed-wave with permitted checkpoint frequency or other equivalent commitment methods only if their finality/recovery contracts are explicitly defined and independently auditable. Coalescing writes must not silently eliminate required historical commitments. No new tree, pruning policy or commitment cadence is prescribed. Keep existing developer proof semantics unless a versioned alternative is justified.

<a id="rfc-04-section-8-2"></a>

#### 8.2 Crash consistency and publication

Historical replay can stage successive Momentums in memory and coalesce durable database writes; inspect `pipeline.go:1294–1622` and its `stagedHistory`/spork-boundary flush path. Its speed is not evidence that a live finalized state can be exposed before durable publication. Define what is atomic across forward state, canonical height/hash, undo or replay information, executed receipt/commitments, resource counters and indexes. Distinguish consensus-final execution from locally durable recovery; if a finalized execution can be reconstructed from certified data, prove the required retention/recovery contract before relying on it. Never release RFC-02 shares merely because a local write or a StateRoot exists. Require all RFC-02 §7.2 conditions and RFC-03 canonical lifecycle. Use the existing live path as baseline. Compare these explicit, unselected durability contracts (B4):

* D1 — synchronous per-wave durable publication. Complete atomic state/metadata batch and required device flush before exposing a locally durable executed result or signing a statement that asserts durable execution. Do not conflate ordering votes with execution votes. Persist protocol-required non-equivocation/lock safety state before signing or releasing votes, under either mode. Suppress unnecessary empty-state commits only when protocol/checkpoint semantics allow it.
* D2 — replay-backed group commit. A logical executed result may be exposed as consensus-final but not locally durable only after the protocol's execution-finality predicate holds AND a durable replay boundary and independently authenticated recoverable ordered inputs/outcomes are guaranteed under RFC-02/05. Persist own vote/lock safety state before signing; do not assume this has zero I/O cost. Maintain bounded unflushed wave count, bytes, age (illustrative 1–5 s) and retained certified history; a durable replay cursor must never advance beyond an atomic recovered state. Restart from last complete durable checkpoint and replay exact finalized sequence with version/epoch and receipt parity, no duplicate application or rollback of consensus-final state. Refuse new publication/signing when replay or safety-state prerequisites fail; pause payload rather than skip ordered work. Distinguish RPC states (logical finalized, locally durable, recovering); wallet spendability requires actual protocol finality, not a local volatile state. Pin DA release until replacement recoverability covers the entire replay interval and other §7.2 conditions hold. D2 is blocked on the selected consensus/DA/recovery proof and bounded replay contract; synthetic recovery tests do not qualify live publication.

A 200 ms fsync may violate a per-wave latency budget but does not alone imply mean rho >1. Measure mean and P99/P99.9 flush/commit delays, queue drift, stall bursts, SSD flush honesty and actual idle writes. A hypothetical 16 KiB of host writes at four commits/s is 65,536 B/s or 2.067 TB/year, not an observed WAL/journal minimum. Compare 250 and 1,000 ms cadences at idle, 5 pay/s and loaded tiers, including all vote safety-state writes and deferred compaction. No historical sync throughput extrapolation.

Fault-inject at pre-evaluation, after private patches, before/after canonical merge, during hash/tree generation, before/after durable batch and before/after publication. Restart from each fault and verify no duplicate debit/credit, no lost acknowledged state under declared recovery assumptions, no mismatched published frontier/root and no unauthorized rollback beyond finality. For local partial writes, recover using authenticated data or fail closed and request bounded recovery. Include power loss on physical test storage (not production keys); document SSD flush guarantees and filesystem configuration. Separate I/O errors and malicious remote inputs.

<a id="rfc-04-section-8-3"></a>

#### 8.3 Endurance and state growth

RFC-00/03 require 150 decimal TB/year continuous host writes, 4.756 MB/s over 31,536,000 s, approximately 1,189 bytes per executed block at 4,000 blocks/s (9,513 at 500; 4,756 at 1,000; 2,378 at 2,000). This is total operational write capacity, not a required fixed size per block. Include idle and invalid-work writes, WAL, undo/recovery, tree, compaction, logs, snapshots, metadata and post-run drain. Track SMART host writes separately from internal NAND WAF; never add WAF again to SMART host bytes. For duty-cycle u use measured peak and idle rates with separately amortized exceptional maintenance if not already included; report 0.25/0.50/1.00 and event-frequency assumptions. Only u=1 passes the continuous budget. At 150 TB/year the 24 h allowance is ~410.96 GB of total host writes. Include attribution boundaries and uncertainty if device is shared. Device rated endurance is not a guaranteed failure date.

RFC-00's source-comment sensitivity (~3.3 KB logical tree writes per distinct modified key) would imply 13.2 MB/s logical writes at 4,000 blocks/s and one modified key/block, or 416.28 TB/year before other overhead if unchanged. This is not measured Go v1 or Pi behavior, not necessarily host writes and not a lower bound; measure actual per-wave key reuse, layout and tree implementation. If authenticated state cost dominates, parallel VM work will not solve the system bottleneck. Evaluate alternate persistence/checkpointing only under RFC-05 trust and crash constraints.

Persistent-state capacity is separate from renewable Plasma and write endurance. Count active accounts, unreceived sends, contract storage, frontiers, indexes, retained historical/witness state and temporary space; apply RFC-03 §7 state-allocation policy when selected. A preseeded 10M fixture plus 24 h of unbounded fresh destinations is a different workload from steady-state transfers among existing accounts. Report logical allocation/deletion and physical occupancy (including peak temporary maintenance). An executor that maintains throughput while disk grows without bound fails INV-04.

<a id="rfc-04-section-9"></a>

### 9. Reference benchmark protocol (not executed)

<a id="rfc-04-section-9-1"></a>

#### 9.1 Stage E0 — build, replay and fixture manifest

Use isolated devnet/test keys only. Record archive/commit, toolchain patch (Go 1.26.x exact version; Rust exact version and lockfile), build flags, CPU architecture, GC/allocator settings (exact GOGC, GOMEMLIMIT, GOEXPERIMENT, GOMAXPROCS, compiler defaults, GOOS/GOARCH; separate optional goroutineleakprofile diagnostics), transport negotiation, OS/kernel, filesystem/SSD model, thermal and clock configuration. Pin source of workload generator, seed, protocol parameters, genesis, spork/epoch schedule and deterministic clock. Publish reproducible commands, machine-readable workload and expected traces, not invented test results. Baseline compatibility uses actual legal Phase 0 capacity/version; do not change deployed parameters to manufacture a high-throughput result. Separate diagnostic direct VM invocations from protocol-admissible live testing and label them. At current default 4.2M base Plasma / 21,000 = 200 minimum-base user blocks per Momentum before other limits; higher-throughput diagnostic waves require a declared test-only parameter or future protocol harness. Validate actual byte/contract limits, not just base Plasma.

Pre-seed the shared RFC-00/03 10M-account active-state fixture. Publish actual key counts, funded balances/token composition, Plasma distribution, frontier heights, acknowledgment age distribution, pending sends, contract state and physical database bytes. Generate seeded funded workload with valid paired sends/receives at successive permissible boundaries, enough outstanding claims to sustain target, no accidental supply creation. Keep fixture construction writes separate from steady-state, but account bootstrap/rebuild costs at lifecycle frequency. Repeat each client with equivalent logical state, not copied incompatible storage directories.

M4: fixture manifest must explicitly pin Pillar and Sentinel identities/counts, ownership/weight distribution, number of distinct delegators and stakers, delegation mappings and weights, reward eligibility, queued updates, epoch schedule and contract state. Keep 10M-account total and distinguish overlapping roles. Sweep realistic and high-delegation-count stress fixtures; do not silently equate every account with a delegator. E12/E13 runs must cross at least one actual epoch-settlement transition under the declared schedule; if not, extend run or label unqualified. Report transition latency, CPU, host writes and backlog separately from steady state.

Before performance: replay identical canonical bodies across reference clients with matching versions; deterministic result parity, including historical changes/exception vectors. A test-only ordered-batch oracle must be specified independently before claiming candidate Meta-DAG execution parity. Reuse existing mixed-client tests as fixtures when compatible; reported results are not newly reproduced.

<a id="rfc-04-section-9-2"></a>

#### 9.2 Stage E1 — single-writer isolation and profile

Run unmodified A first on physical Pi 5 at stock configured caches (160 MiB shared Pebble, 32 MiB hot state, primary 32 MiB memtable). Repeat with tuned cache sweep within RFC-03 operational whole-system budget, including overlays and transient headroom; no fixed cache-fit assumption. Run isolated warm-cache execution vs cold-cache full pipeline. Capture actual working-set size, cache hits/misses, historical snapshot resolution costs, disk read IOPS/latency, allocation bytes, GC pauses, ABI decoding, integer/Plasma accounting, per-address evaluation, mailbox/index commit, patch serialization/hash, authenticated-tree costs where applicable, durable writes and compaction.

Compare historical replay, producer/selector path, live validation and commit-to-notification paths separately. Do not equate Mom/s on mostly empty historical chain with account blocks/s. Separate already-preverified input from complete cryptographic validation. Warm-cache results are diagnostic, not live capacity. Run low-load idle/5 pay/s to measure fixed costs. Ramp 500/1,000/2,000/4,000 blocks/s under declared test-only rules. Find first saturation point by queue drift, CPU/I/O/GC bottleneck and tail latency, not merely peak output count.

If single-writer meets all relevant target gates, stop introducing parallel VM mechanisms for that tier. If single-writer evaluation is a measured bottleneck and all dependency obligations hold, apply §6.2 Amdahl stop/go before proceeding to B. If commit or persistence overlap dominates, test A+ where parent/durability rules permit. If another stage dominates, investigate that bottleneck first. M5: repeat single-writer profile with all four cores shared by live stateless Ed25519/PoW verification, network framing and background compaction/GC at declared rates; synthetic framing is a diagnostic, not integrated network evidence. Log per-stage core time and queues; no idle-core result counts as a full-node pass. Repeat per Horizon C/Q and variable-wave table.

<a id="rfc-04-section-9-3"></a>

#### 9.3 Stage E2 — equivalence and bounded prototype

Implement only the minimal candidate in an isolated research branch, without changing locked baselines or deployed nodes. Run B at 1, 2, 3 and 4 workers against A on the same trace, randomized scheduling and faults. Include whole-body conservative fallback only as diagnostic; qualify mixed workloads using audited bounded segments/barriers. E0/E1 establish the reference and Amdahl gate before an E2 B prototype. No prospective ordered-batch equivalence claim without §3.4 annex. Compare root/patch bytes, errors, queues, memory, speedup and total CPU/energy per completed payment. Require all parity tests pass before throughput claims. Use dependency-aware C only if B cannot meet tier and a proven dependency mechanism addresses measured cause. Formal proof of consensus safety, DA and transition semantics remains with respective RFCs.

<a id="rfc-04-section-9-4"></a>

#### 9.4 Stage E3 — physical integrated benchmark

RFC-00 §4.2 regimes: A=100 validators (top 10% holds 40% voting weight); C=200, B=400 (top 10% holds 25%); preserve the locked fault/weight cases including 20% adversarial voting weight concentrated/dispersed and 10% membership churn. Use >=3 physical instrumented Pi 5 voting validators in hybrid WAN test, rotate roles/weight strata; remaining peers may be emulated. Record actual RTT 100–250 ms, loss/jitter and 100/25 Mbps shaping, separate 35 Mbps sensitivity. A single Pi execution microbenchmark is not this integrated test. If selected consensus/DA implementation is unavailable, E3 remains blocked; a mock ordered stream is an isolated test, not BFT validation or end-to-end latency proof. Report real Pi CPU/RSS/NVMe/thermal/power only from physical devices. Horizon C and Q measured separately, including actual witness bytes, keys, signatures, DA and control overhead. No assumed practical PQ aggregation.

Workload strata (initial research fixture choices, not locked protocol requirements):

| Fixture | Purpose |
|---|---|
| P0 idle and 5 pay/s | Fixed overhead and batch-fill latency. |
| P1 pure native, uniform existing-account pairs | 250/500/1,000/2,000 complete payments/s target sweep. |
| P2 skewed native | Vary hot account's work share (e.g. 10/40/80%); hot receiver/mailbox fan-in, hot sender serialization. |
| P3 mixed 80/20 | 80% top-level offered user-payment blocks, 20% contract-directed/contract operations; compare uniformly interleaved and clustered arrivals at the same mix (R2); report actual resulting top-level + descendants, completed pairs and contract operations separately. Do not call 4,000 mixed blocks/s 2,000 pay/s. |
| P4 contract stress | Embedded receives, refunds, descendants, epoch reward/update, shared contract/address and boundary-specific Plasma mutations. Report deterministic operation mix and total resource weights. |
| P5 adversarial and recovery | Invalid/conflicting input, delayed/withheld ordered bytes, 360 distinct legal acknowledgment heights where permitted and maximum valid spread, one valid contract block per 1,000 native-wave blocks, memory pressure, snapshot/compaction and crash recovery; RFC-03 G1–G19 seams. |
| P6 state allocation | Fresh accounts/pending dust and contract allocation with declared state-cap mechanism; distinguish steady-state existing-account load. |

For P3 define whether contract operations include user Send + embedded Receive or independent generated work; publish generator counts and total executed account-block/descendant denominator. A payment completed at measurement start from a pre-run Send must not inflate the run's successful offered-pair completion count; reconcile pipeline inventory and drain. Track actual offered load vs accepted work with unique request IDs. At least three short repeat runs per diagnostic configuration (proposed methodology), randomized seed/placement; long-run evidence on the best candidates and reference. Run 24 h continuous target load for each claimed tier (or clearly label staged ramp as diagnostic, not proof of sustained tier), with post-run drain and separate failure/stress scenarios. Report raw logs, distributions and variance, avoid extrapolating from short peaks.

<a id="rfc-04-section-9-5"></a>

#### 9.5 Measurement boundaries and acceptance

* Peak process RSS <=6.5 decimal GB (6,500,000,000 bytes) across node subprocesses and <= measured operational cap under RFC-03; zero swap. Account total physical memory, mapped file residency and cgroup usage without double counting; use total usable physical capacity minus non-overlapping worst-case non-process use and reserve, not Linux's already net `MemAvailable` minus those costs again. Operational harness convention (M3): `RSS_op_bytes = max(0, min(6500000000, MemTotal_bytes - M_other_worst_bytes - M_emergency_bytes))`. Read MemTotal from `/proc/meminfo` (kB entries ×1024). Derive M_other from a disjoint physical-residency ledger: other processes' anonymous resident pages, kernel total including slabs (do not add slab again), socket/driver buffers not already included, non-node mapped/file cache and unmapped retained cache; account shared physical pages once via PSS/ownership and cgroup v2 `memory.current`/`memory.stat` reconciliation, not by summing overlapping counters (`kernel` includes slab; `file` may include mapped pages). Maintain separate conservative summed node RSS ceiling, physical occupancy and cgroup limits; reserve emergency headroom from measured worst simultaneous pressure, use independent reservations to enforce hard allocation bounds. Record MemAvailable only as pressure telemetry, not the gross minuend. RFC-03 §6.1 actually writes `MemAvailable_usable`, not `MemTotal`; this operational interpretation is consistent with its stated no-double-counting intent, not a claim of literal formula identity or an edit to the locked baseline. Log the discrepancy in the cross-RFC seam record and require maintainer/research agreement before integrated qualification. Record local allocation reservations and rejected inputs. Bound all in-flight memory, including pre-allocation response construction.
* Active storage <=1 decimal TB including temporary maintenance; host endurance <=150 decimal TB/year at continuous claimed load. Include lifecycle and deferred writes. Report SSD model, rated TBW, measured SMART units, attribution and WAF separately.
* Node total traffic <=100 Mbps ingress and <=25 Mbps egress; control <=15 Mbps per direction within total, not an extra entitlement. Measure complete framed traffic over 1 s/60 s windows including recovery, relay and proof messages; disclose burst policy and backlog. Include Sentinel/relay/archival infrastructure and cost under RFC-02/INV-05.
* System <=12 W DC and <=15 W AC 24 h mean, <=16 W DC peak with 1-second sampling. Include cooler and NVMe; note thermal throttling and frequency. Report joules per completed payment alongside idle baseline.
* Stable execution pipeline target rho<=0.75 at declared sustained workload with actual queue and latency tails; bounded overload and recovery, no positive backlog trend hidden by discarding input. All canonical parity and crash-safety obligations must pass. Measure finality at correct boundaries; median targets distinct from failure/tail rate.

Profile-enabled diagnostics (race detector, tracing, allocation/CPU profiling, optional goroutine leak analysis if supported by pinned toolchain) are separate from headline performance. Measure actual ARM64 runtime; AMD64 results are not substitutable. Record raw instrument overhead. A result qualifies only for the exact hardware, load, protocol/cryptographic horizon and deployment assumptions tested.

<a id="rfc-04-section-10"></a>

### 10. Falsifiable gates (RFC-04 local IDs; all outstanding)

These E-gates complement, not replace, RFC-00 §10 and RFC-03 G1–G19. Pass/fail numerical bounds inherit locked baselines; select any unfilled queue/cap/tail thresholds and justify them before running tests. Do not retrofit acceptance thresholds to results.

| Gate | Experiment | Required result / falsifier |
|---|---|---|
| E01 | Reference build and historical replay | Pinned reproducible compatible clients; canonical state/commitment parity and error vectors; no unacknowledged historical divergence. |
| E02 | Dependency read/write audit | Every operation admitted to B has verified complete effect classification and safe shared object lifetime; counterexample excludes class or requires revised proof. |
| E03 | Stock vs tuned single-writer | Actual physical Pi ceiling and stage profiles across workload/load tiers, cold/warm state; no parallel design justified without measured need. |
| E04 | Parallel equivalence | All exhaustive bounded traces and seeded randomized/adversarial traces match reference observables for varied workers/scheduling; any canonical difference fails. Compatibility first; prospective oracle blocked on §3.4 annex. |
| E05 | Causal boundaries | Same-wave newly confirmed Send/Receive rejected in compatibility path; Fuse/CancelFuse eligibility, historical snapshot and duplicate claim cases match exactly. |
| E06 | Contracts and shared commit | Correct descendant/FIFO/refund/epoch/spork semantics and mailbox/index order; no failed partial effects; compare full patch bytes. |
| E07 | Error precedence / local failure | Earlier canonical error wins; body-tamper/peer attribution unchanged; local I/O/OOM avoidance cannot create canonical rejection. |
| E08 | Head-of-line / overload | Slow early result, skewed accounts, invalid flood and memory pressure; all in-flight caps hold, next required work/recovery retains capacity; no leaked workers/snapshots; G2 distinct valid acknowledgment heights, lock waits and pinned bytes. |
| E09 | Dynamic Plasma seam | Integer parity and deterministic cost classes; cross-account eligibility and per-account consumption correct; cadence stability and rejected demand governed by RFC-03. |
| E10 | Commitment cost | Measured canonical patch/optional tree costs and exact root parity; no claim of complete authentication absent RFC-05 coverage. |
| E11 | Crash and recovery | Inject faults at all commit/publication boundaries; recover canonical result without double spend, lost finalized obligations or premature DA release; G4 D1/D2 power-loss comparison at 250/1,000 ms, D2 qualification subject to §8.2 prerequisites. |
| E12 | 24-hour pure native tier | Actual completed pairs, all physical resource caps, stable queues and defined latency; 250/1,000/2,000 tiers separately qualified; G3 live epoch crossing with separate settlement latency/write report. |
| E13 | Mixed and skewed workloads | Explicit payment/contract/descendant denominators, work caps and resource compliance under declared load; demonstrate no starvation under conditions of liveness; G1 one valid contract per 1,000-block wave, no automatic whole-body fallback; G3 live epoch crossing; R2 compare uniformly interleaved vs clustered P3 contract arrivals, record segment/dispatch overhead and test cross-barrier evaluation only after audited independence. Failure to beat A materially or meet target rejects B for that tier. |
| E14 | Endurance and state capacity | SMART host writes, maintenance/drain/lifecycle budget, peak active storage and state growth all within declared ceilings; lower-duty sensitivity not baseline pass; G4 D1/D2 idle/loaded SMART writes, vote persistence and fsync tail comparison. |
| E15 | End-to-end DA/order/execute finality | Integrated live candidate under A/C/B regimes and churn; measure irreversible Send and spendable Receive, retries/censorship, credit stalls and recovery; no ordering-only latency substitutions. |
| E16 | Independent implementation | Go/Rust independent compatible execution under asymmetric resource pressure and varied storage layout produce canonical parity; debug/race testing and minimized counterexamples published. |

Gates E01–E16 are research obligations. No tests have run and no benchmark fixture has yet been constructed by this document. Gate E15 requires RFC-01/02 implementation selection and RFC-05 recovery semantics for the relevant claimed mode; isolated tests cannot close it. For state-root integrations E10/E11/E14 require the pinned branch and explicit migration/commitment specification. With v1.0 research-baseline promotion, Stage E0–E2 compatibility work may begin before a full Meta-DAG implementation, in the existing decision order (E0 reference/dependency audit, E1 measurement, conditional E2 prototype); prospective qualification remains blocked by §3.4 including R1 and applicable D2 prerequisites. No new Stage E0–E2 work was performed for this revision.

<a id="rfc-04-section-11"></a>

### 11. Decision rule and interfaces for RFC-05

<a id="rfc-04-section-11-1"></a>

#### 11.1 Advancement criteria

1. If A satisfies a target tier on physical hardware and the complete applicable gates, prefer A; no parallelism mandate. If only isolated execution satisfies it, mark execution-stage feasibility only.
2. If A fails, diagnose per-horizon bottleneck and apply E1 Amdahl gate (§6.2). Prefer A+ if safe overlap addresses measured constraint. If A fails due to account evaluation and B has a proved admissible class with plausible critical-path benefit including overhead, compare B at identical verification/durability and resource constraints. Require all relevant safety/parity gates; quantify added complexity and maintenance.
3. If B is defeated by contract/commit dependencies or hot-account serial work, identify actual bottleneck; evaluate bounded C or an alternative resource/commitment design only when it addresses that bottleneck. State dependence cannot be eliminated by assigning more cores. No automatic escalation to speculative execution.
4. If no candidate reaches 1,000/2,000 stretch, publish the maximum demonstrated tier and failure reason (CPU, I/O, endurance, availability, memory, latency or safety). Do not relax RFC-00 hardware or decentralization budgets to declare a pass. Any higher hardware tier is explicitly separate.

<a id="rfc-04-section-11-2"></a>

#### 11.2 Execution-to-commitment contract

RFC-04 must give RFC-05 a versioned definition of executed input, canonical result/order, transition effects, commitment algorithm and authenticated checkpoint/recovery boundary. At minimum map account frontier, balances, pending sends and receive-consumption markers, Plasma/epoch/spork and contract state, required history/acknowledgment references and authorization metadata to committed data or proven derivation. Verify index reconstruction and durable recovery under the same trust model; no assumption that an existing selective root is complete. StateRoot/witness/header coordination belongs in the separate implementation reconciliation finding and RFC-05 interface research. RFC-05 cannot assume pruning is safe merely because execution has finished. RFC-02 release credits require recoverable replacement objects and no outstanding locks. Do not retain all history indefinitely as a substitute for a bounded recovery model.

<a id="rfc-04-section-11-3"></a>

#### 11.3 Explicit dependencies

| Owner | Open obligation relevant to RFC-04 |
|---|---|
| RFC-01 | Canonical order, execution/ordering finality distinction, wave/Momentum anchoring, version and activation barrier. |
| RFC-02 | Ordered payload availability, certified share reconstruction, bounded delivery and release obligations. |
| RFC-03 | Canonical ordered-work ceiling, pre-allocation accounting, independent horizons, deterministic metering, state capacity and safe throttling. |
| RFC-05 | Full validation-state authentication, recoverable snapshots, durable checkpoint and pruning/verification trust model. |
| Implementation reconciliation | Exact DigitalSloth branch and header schema, engine seams, independent client source revisions and physical measurements. |

<a id="rfc-04-section-12"></a>

### 12. Provenance, limitations and review charter

Locked source baselines (unchanged in preparing this draft):

| File | SHA-256 |
|---|---|
| `NoM_Meta_DAG_RFC-00_v1.0_tminusz.md` | `6c767187a45fa4128a407e2e0a5c9485114c7b89aca46b97293dbce1d649e5a9` |
| `NoM_Meta_DAG_RFC-01_v1.0_tminusz.md` | `5cfdc3a283ce464b023ea8392167359e064e4bc171f143d0185562dddbac8778` |
| `NoM_Meta_DAG_RFC-02_v1.0_tminusz.md` | `3cbb54eee7d676db3b205740e504e01247ff6bdfe51f338ba248c90abb76468e` |
| `NoM_Meta_DAG_RFC-03_v1.0_tminusz.md` | `afae350d63db3fa40a17bb55860a8130303634b87e9eff6871a1a2e32390d1f5` |

Supporting source: `NoM_Implementation_Reconciliation_Report_v0.2_tminusz.md` (C-01–C-13), subsequent C-14 source inspection in the review conversation and RFC-03 v1.0 §2. Go v1 `spec/01-PERFORMANCE-FORENSICS.md` and `README.md` document developer-reported synchronization and engineering findings; their claims do not establish live execution capacity. The local source archive was opened and targeted code inspected for v0.1 and the specific v0.2 checks recorded in §3.1. Reviewer Neon explicitly relied on supplied source records, not direct source inspection. Both distinction and remaining proofs are retained. No new external literature survey was undertaken: candidates are derived from the pinned implementation and locked research contracts. No repository tests, formal proof, simulation or Pi benchmark ran. The 10M-account fixture and quantitative caps not yet selected are open implementation research. The 80/20 workload, skew sweep, repeat counts, variable wave cadences, conservative up-front work reservations, durability modes and mixed-body diagnostic scaffold are author-selected research candidates, not maintainer-approved requirements.

**Historical review charter (v0.2):** hostile-review this draft against the existing four locked baselines and actual Go v1 call paths. Prioritize counterexamples to the account-local hypothesis, canonical invalid-body vs ordered-batch semantics, shared commits, error precedence, thread safety, bounded result buffers, live durability, rate/latency accounting, endurance and cross-RFC seams. Distinguish defects in specification from open experiments that the draft already requires. Do not require another design solely because benchmarks remain outstanding; require explicit falsifiers and a path to measuring them. Use stable B/M/N/G finding IDs and exact source locations with evidence classes. Do not claim source inspection without file access. Preserve RFC-00–03. Accept, revise or reject this research candidate, not an implementation release.

**Epistemic status:** v1.0 establishes a source-grounded decision procedure, not a proof that multicore execution is required or possible at the proposed target. It deliberately permits retaining the existing single-writer implementation. The only intended conclusion before experiments is that account-local parallelism is a plausible, testable candidate under constrained semantics.


<a id="rfc-04-section-13"></a>

### 13. First hostile-review disposition (v0.1 → v0.2)

All dispositions below are specification-level responses, not verified implementations. Neon review evidence was SUPPLIED_SOURCE_REPORT and DERIVED_ANALYTICAL; targeted reinspection in this revision is specified in §3.1. No benchmark or formal proof was performed.

| ID | Disposition and locator |
|---|---|
| B1 | Compatibility proof restricted; global offered-work caps reserved up-front in draft ordered comparator; receive-alias/error precedence audit (§3.4, §5.1). |
| B2 | B uses bounded deterministic segments; whole-body fallback diagnostic only; contract injection falsifier (§4.2, E13). |
| B3 | Draft serial outcome contract, explicit rejected-block effects and authenticated outcome obligations; prospective gates blocked on versioned annex (§3.4, E04/E15). |
| B4 | D1/D2 explicit durability alternatives and prerequisites, tail vs mean distinction, replay and vote persistence obligations (§8.2, E11/E14). |
| B5 | A+ and horizon-specific measured Amdahl gate; no stale-parent overlap (§4.2a, §6.2, §9.2, §11). |
| M1 | Historical handles and bytes bounded; distinguish 360 embedded-ack threshold from legal recency; E08 legal spread stress (§6.3). |
| M2 | 250/500 ms variable-wave sensitivity, fixed vs marginal work profile (§6.1). |
| M3 | Explicit non-overlapping physical ledger; RFC-03 notation discrepancy recorded without patch (§9.5). |
| M4 | Role and stake fixture parameters plus live epoch boundary in E12/E13 (§9.1). |
| M5 | Contention-loaded four-core baseline and isolated comparison (§9.2). |
| M6 | Separate Q authentication bottleneck and advancement decision (§6.2, §11). |
| N1 | Checked exact SHA-256-pinned v1.0 files: RFC-02 §7.2 is Logical-round retention & recoverable-snapshot release; §6.2 is certificate batching. RFC-03 §6.2 rejection boundaries, §8.2 cadence/rejected demand, §7 persistent state are correct. RFC-03 §10 is endurance. No citation change required for disputed references. |
| N2 | Exact Go runtime/environment and optional diagnostic settings in manifest (§9.1); no assumed AMD64 speedup transfer. |
| G1 | Adversarial one-contract-per-wave test E13; no guaranteed performance pass. |
| G2 | Distinct acknowledgment stress E08. |
| G3 | Epoch boundary E12/E13. |
| G4 | D1/D2 physical power-loss and write ablation E11/E14. |

**Historical disposition:** REVISE submitted for second hostile review. E01–E16 retained. Explicitly open: exact ordered-batch annex, D2 authenticated replay contract, complete dependency proof and physical gates, external Momentum-Mahi pin and composition review, RFC-03 memory-notation clarification, DigitalSloth commitment coverage. RFC-05 may be scoped independently but not finalized on unproved recovery semantics. RFC-00–03 and original RFC-04 v0.1 remain unchanged.


<a id="rfc-04-section-14"></a>

### 14. Second hostile-review closure and promotion (v0.2 → v1.0)

Neon's supplied second-review decision approves promotion after recording R1–R2; no third review cycle is required. The reviewer evaluated the v0.2 specification, locked baselines, reconciliation records and Go archive manifest, not individual Go source bodies. Its analytical conclusions are DERIVED_ANALYTICAL against SUPPLIED_SOURCE_REPORT, not independently INSPECTED_CODE or MEASURED_HARDWARE.

| Finding group | Closure decision | Remaining obligations |
|---|---|---|
| B1–B3 | Closed at research-specification level | Fixed-body compatibility, dependency audit and prospective versioned serial oracle remain to be implemented/tested. |
| B4–B5 | Closed at research-specification level | D1/D2 safety and durability gates; E1 quantitative bottleneck/Amdahl decision before E2. |
| M1–M6 | Closed at research-specification level | Snapshot bounds, small-wave cost, non-overlapping memory ledger, epoch fixtures, full-node CPU contention and separate Horizon Q diagnosis remain experimental. |
| N1–N2, G1–G4 | Closed at research-specification level | Exact source/toolchain pins and all E01–E16 gates retained. |
| R1 | Recorded in §3.4 | Reject-work crowding at unchanged Plasma; required joint ordered-batch annex resolution and prospective falsifiers, no chosen charging policy. |
| R2 | Recorded in §4.2, §9.4 and E13 | Interleaved vs clustered contract workloads; audit cross-barrier independence before enabling it; preserve canonical commit and reject non-beneficial B. |

**Promotion decision:** ACCEPT as the fifth reviewed research baseline, v1.0. This is approval to pursue Stage E0–E2 compatibility research under the existing sequential gates, not certification of a particular executor or blanket permission to implement parallelism. E0/E1 may falsify the need for B. E01–E16 remain outstanding. The joint ordered-batch annex (including R1), D2 authenticated replay contract, dependency proof (including R2), external Momentum-Mahi revision pin/composition review, RFC-03 memory-notation discrepancy and DigitalSloth commitment coverage remain open. RFC-05 can be drafted independently, without treating those seams as closed. No source code, formal proof, simulation or physical benchmark was executed or modified in this promotion.

**Provenance:** promoted from the unchanged RFC-04 v0.2 source (SHA-256 `837d33d1535445e76c2c4b101dc14a1b2f379bfdf1bd2f225d9250dad3fac6b1`). Only promotion metadata, the two residual notes, their fixture/gate references and closure record are amended. No technical change is made to RFC-00–03 or prior RFC-04 drafts.

[Return to contents](#contents)

---

<a id="rfc-05"></a>

## Part 6 — RFC-05 — Sovereign Verification and Succinct Synchronization

**Collection:** Network of Momentum Meta-DAG Consensus Research  
**Version:** 1.0 — reviewed research baseline (first-review dispositions and final closure notes incorporated)  
**Research attribution:** TminusZ  
**Date:** 2026-12-03  
**Governing baseline:** `NoM_Meta_DAG_RFC-00_v1.0_tminusz.md`  
**Companion baselines:** RFC-01 through RFC-04 v1.0; Implementation Reconciliation Report v0.2  
**Status:** Independent Developer Commons reviewed research baseline. Non-normative for deployed Alphanet; not maintainer approval or an implementation specification. No commitment layout, checkpoint authority, proof system, state-expiry mechanism, consensus protocol or spork is selected. No code, proof, benchmark or live migration was executed in preparing this promotion. All integrated gates and safety proofs remain outstanding.

<a id="rfc-05-section-1"></a>

### 1. Research question and master invariant

Can a freshly installed Zenon full validator independently authenticate the canonical ledger, obtain the complete validation state and begin validating new native transactions without replaying every historical AccountBlock, while respecting RFC-00's Raspberry Pi 5 envelope and RFC-02's recoverable-release requirements?

**Sovereign recovery invariant:** A joining or restarting verifier must establish (i) the applicable consensus authority and canonical history under an explicitly declared trust model, (ii) the validity of state transitions from that trust base, (iii) completeness and integrity of the validation state, and (iv) availability of the state and all remaining replay, claim, challenge and reconfiguration dependencies. A missing item causes a bounded recovery state, never subjective acceptance or skipped execution. Neither a signed root, a proof of valid computation, nor a locally installed snapshot alone establishes all four properties.

RFC-05 owns Seam 5 (Execution ↔ Commitments) jointly with RFC-04 and Seam 6 (Pruning ↔ Verification), with RFC-02 §7.2's replacement recoverability as a binding interface. It also constrains Seam 7 (L1 ↔ External settlement): settlement proofs must reference executed, canonically finalized state rather than merely ordered payloads or local execution results. RFC-01 owns consensus choice and transition safety; RFC-03 owns resource capacity and admission. Do not silently amend any locked RFC.

The native L1 goal remains inexpensive independent validation, not indefinite local archival storage. Scope includes archive and witness-provider economics because deleting historical bytes from Pi 5 validators does not eliminate the network's obligation to serve any still-required data. Project Zeno domain-proof design, BTC custody and bridge security are separate research workstreams. Mobile/browser proof verification is a supplemental profile, not evidence that a device can run a full Pillar. No throughput gain is inferred from succinct initial synchronization alone.

<a id="rfc-05-section-2"></a>

### 2. Evidence and current implementation boundary

<a id="rfc-05-section-2-1"></a>

#### 2.1 Pinned implementation references

**INSPECTED_CODE (v0.1 source audit; retained in v0.2):** local `go-zenon-v1-main.zip`, ZIP commit comment `124b4ced598e39431c4238c963b331a33f3d1d06`. Reopened `internal/nom/momentum.go`, `internal/nom/account_block.go`, `internal/vm/verifier/account_block.go`, `internal/vm/supervisor/vm.go`, `internal/chain/momentum_store.go`; source locators below refer to that archive. Prior reconciliation report covers the remaining engine, finality, storage and cache call paths; do not mistake those earlier inspections for newly executed tests.

**INSPECTED_CODE (v0.1 source audit; retained in v0.2):** DigitalSloth `go-zenon` commit `56ce2c384966f2f1940967257a0788d3998a5eef`; reopened the exact GitHub objects `common/trie/momentum_fold.go`, `chain/nom/protobuf.proto`, `chain/nom/momentum.go`, `verifier/momentum.go`, `docs/STATE_TREE_PREBUILD.md`. The L1 fold keeps only full keys with account-store prefix 0x03 followed by a 20-byte address and balance sub-prefix 0x03 or storage sub-prefix 0x04. It hashes full keys to paths, treats empty values as deletions, and excludes every other key category. The file explicitly distinguishes that L1 rule from L2 present-empty semantics. StateRoot is a version-3 hash input and Protobuf tag 14. The raw verifier requires v3 when the StateRoot spork is active and the transaction verifier recomputes the root (`verifier/momentum.go:147–165,406–423`). The prebuild procedure starts with a crash-consistent existing chain DB, not an untrusted peer's complete validation state; it detects mismatches against local history and has a background catch-up/readiness boundary. Its reported ~12 Momentums/s is historical tree folding, not Pi 5 native execution throughput. No new reproduction of the branch was performed.

**SUPPLIED_SOURCE_REPORT:** RFC-00 §8 and RFC-04 §8.1 document the selective copy-on-write tree, memoization, reference counting and historical ChangesHash compatibility concerns. Prior Reconciliation Report v0.2 C-01–C-13 and subsequent C-14 provide Go v1 baseline and parent-pinned reads. The current source audit confirms some specific call paths below, but the complete transitive read/write set remains a Stage S0 obligation.

**INSPECTED_SPEC (previous turn):** Momentum-Mahi proposal `0x3639/zenon-consensus-upgrade`, `website/docs/specification/virtual-momentum-projection.md`, `uncertified-meta-dag.md`, `sentinel-workers-and-routing.md`, `website/docs/implementation/go-zenon-v1-blueprint.md`. The prior GitHub retrieval returned tree identifier `e59730ae0a59ae3c62cc815de264ca5cb67e3ddd` and individual file blobs. Treat the mutable `main` links as proposal evidence, not proof of a deployed engine or a commit pin; reacquire exact full commit/blob hashes before using these as test inputs. Momentum-Mahi proposes same-wave causal execution, v3 StateRoot and ParentQC followed by v4 DAG projection. RFC-04's Phase 0 parent-pinned equivalence does not automatically extend to that proposal.

**EXTERNAL_RESEARCH / WATCH:** ZeroSync repository and roadmap were accessed; its README explicitly identifies early-stage security limitations and Utreexo bridge-node dependency for block verification tests. ZeroSync is a precedent for recursive historical proofs, not a Zenon implementation or a demonstrated production solution. Vantage arXiv:2608.16504v2 is a signature-free BFT research candidate. The first hostile reviewer reports primary metadata verification: Nikita Polyanskii (IOTA Foundation), submitted 2026-08-17, revised 2026-08-30, 65 pages, DOI 10.48550/arXiv.2608.16504 (SUPPLIED_SOURCE_REPORT). The v0.2 attempt to reopen the primary abstract failed; metadata is attributed, not independently confirmed in this revision. Its full theorem and recovery/checkpoint model remain uninspected here. Do not inherit its claimed performance, fault model or proof properties. Prior DeeZ WitnessRoot proposal is known from earlier reconciliation context; exact primary schema/activation details have not been recovered in this draft.

<a id="rfc-05-section-2-2"></a>

#### 2.2 Evidence taxonomy and scope

Use the collection's INSPECTED_CODE, INSPECTED_THEOREM, DERIVED_ANALYTICAL, ASSUMED_SENSITIVITY and MEASURED_HARDWARE labels, supplemented by SUPPLIED_SOURCE_REPORT, INSPECTED_SPEC, EXTERNAL_RESEARCH and OPEN. Do not upgrade source comments to measurements. Each candidate requires a complete pin (commit, dependencies, toolchain, genesis and network ID, spork schedule, proof-program version), primary-source audit and explicit assumptions. Do not treat a source tree hash as a commit hash. All proposed limits not inherited from RFC-00 are candidate parameters.

<a id="rfc-05-section-3"></a>

### 3. Four verification profiles and trust bases

| Profile | What it verifies | What it retains | Explicit exclusions |
|---|---|---|---|
| F0 — genesis replay full validator | Every applicable historical transition, consensus rules and canonical fork choice under the declared network/trust model | Validation state plus required recent history | Replay alone does not defeat a PoS long-range alternative under historical-key compromise |
| F1 — authenticated checkpoint full validator | Checkpoint authority plus full post-checkpoint execution | Complete validation state and authenticated replay/acknowledgment window | Historical execution before checkpoint is trusted or separately proven; not trustless genesis verification |
| F2 — succinct-history full validator | Verified historical transition proof, canonicality evidence, complete state and full ongoing native execution | Complete validation state and bounded recovery suffix | Proof does not eliminate active-state transfer or establish canonicality by itself |
| F3 — witness/light verifier (Sentry/Syrius candidate) | Authenticated checkpoint and requested inclusions/non-inclusions or witness-backed transitions under an explicitly narrower model | Roots, bounded proof/cache set, user keys and relevant witnesses | Not a full validator unless it checks every canonical transition with complete authenticated dependencies and meets availability requirements |

Archive/indexer is an independent service profile; its proofs are independently checked, but its availability and recurring costs are not free. An F2 verifier may fall back to F0 or F1 only by explicit user/operator choice and disclosure of the changed trust base; no silent downgrade. A pruned full validator need not answer every historical RPC or retain every old witness; disclose the RPC contract and how required data can still be served.

<a id="rfc-05-section-3-1"></a>

#### 3.1 Canonicality versus validity

Define checkpoint K by `(chainID, genesisHash, protocolScheduleCommitment, epoch, finalizedExecutionIndex, momentumHash, validationRootSet, consensusAuthorityCommitment, priorCheckpointID)` under canonical, versioned encoding. All fields used for trust decisions must be authenticated. This is an abstract statement, not a wire proposal. Finalized execution index must bind both ordering and executed outcomes; height alone is insufficient across conflicting histories. A proof of transition validity over one history does not show it is the network's canonical history. Distinguish:

* Legacy DPoS: apply actual historical fork-choice and rollback rules; a local FinalityWatermark or default reorg limit is not an externally transferable BFT certificate. Never represent Phase 0 confirmations as zero-rollback finality. Define and test a safe cutover with old/new membership, locked history, version and activation evidence.
* BFT quorum checkpoint: verify eligible authority, weights, epoch handoff, non-circular signed statement, exact quorum predicate and protocol-specific locking/commit rule. A mere quorum of signatures on unrelated vertices is not an execution seal. If the certificate finalizes a parent, do not label its child finalized until the applicable rule holds.
* Weak-subjectivity checkpoint candidate: operator independently obtains a sufficiently recent trusted checkpoint from explicitly named trust sources and verifies the refresh window, conflicting evidence and expiry. When stale, fail closed or follow an explicit re-onboarding procedure. Multiple peers reporting the same root are not automatically independent authority. Document risk of correlated trust sources and eclipse.
* External Bitcoin anchor candidate: commit a domain-separated checkpoint hash to a Bitcoin transaction under a defined authority/selection rule. Verify inclusion and the applicable Bitcoin chain-work and confirmation policy independently. Inclusion of one root on Bitcoin proves publication under the assumed Bitcoin security model, not validity of Zenon execution, unique authorized checkpoint or absence of competing roots. Define conflicting anchors, BTC reorgs, anchor withholding, stale checkpoints, first trust base and anchor costs. Bitcoin anchoring is not selected or claimed to eliminate all long-range attacks.

**Long-range adversary:** compromise withdrawn historical keys after exit; build a competing transition-valid history, including alternative epoch membership and spork schedule, and serve a valid-looking proof and snapshot. Test first-contact and returning-node attacks, not only live honest-majority tests. Genesis is a fixed starting state, not a guarantee of canonical history under all historical-key compromise scenarios. No fresh node may decide solely by latest claimed height, largest reported stake, first-seen snapshot, majority of unauthenticated servers or validity-proof acceptance. If no admissible trust base resolves conflicting authenticated candidates, stop and expose the conflict rather than select a subjective winner. Define explicit time/freshness assumptions for the chosen trust base, not peer wall-clock claims.

**B5 — first contact with no visible honest peer:** A pure PoS genesis transition proof (P3) does not by itself defeat a long-range history signed by compromised former authorities. Even a single internally valid-looking history may be adversarial. F0/F1/F2 under this threat model require an independently established canonicality trust base, not only a conflict detector. An F1/F2 weak-subjectivity candidate must pin an out-of-band checkpoint obtained through an explicitly authenticated independent channel, including its execution root, authority, chain and refresh window; its freshness must be assessed against a trusted local time policy and the protocol's key compromise/withdrawal assumptions. Absence, expiry or unverifiable ancestry of that checkpoint prevents readiness even when every connected peer agrees. A node may remain offline or non-voting indefinitely under eclipse; availability is not guaranteed.

An external anchor candidate must pin an independently acquired Bitcoin trust base and minimum cumulative-work/freshness policy, verify proof-of-work, difficulty transitions, header ancestry and transaction inclusion, and apply an authenticated Zenon checkpoint selection/authorization rule that rejects competing late anchors. An inclusion proof alone, a fixed confirmation count alone, or merely the greatest work among the attacker-provided chains is insufficient. Specify what independently obtained anchor information makes a forged Zenon history rejectable, how to handle delayed anchors and competing valid publications, and the Bitcoin reorg and long-range threat model. A Bitcoin-work anchor cannot attest Zenon state validity, and classical Bitcoin authorization cannot be assumed Horizon Q-safe. S03 tests uncontested eclipsed forks against the actual chosen trust base; fail closed if it is unavailable. No anchor mechanism is selected.

<a id="rfc-05-section-4"></a>

### 4. Complete validation-state authentication

<a id="rfc-05-section-4-1"></a>

#### 4.1 Logical schema and closure property

Let P be executed parent state, A the authenticated history/authority data admitted by the protocol, V the version/rules, and B the next canonical body or ordered-batch input. RFC-04 defines `Serial(P,B,V,A)` for Phase 0; its prospective ordered-batch reference contract remains blocked on the joint annex. Define `Obs` as canonical accepted/rejected outcomes and error precedence where consensus-visible, AccountBlock/descendant results, resource effects, exact ChangesHash, new roots, frontier and ordering/execution status. For recovery encoding E and decoding/install function D:

`Obs(Serial(P,B,V,A)) == Obs(Serial(D(E(P,A)).P,B,V,D(E(P,A)).A))`

for every admissible next input B under V, including invalid-body and historical exceptions, until the recovered node advances to the same subsequent executed state. For any two logical states sharing an authenticated root set and admitted history under the same V, consensus-observable transitions must coincide except with the declared commitment soundness error. Any distinct state values affecting the outcome must either be committed or have a deterministic, authenticated derivation. A per-key membership proof does not prove the complete state set, absence, range completeness or correct index construction. Classify every consensus-relevant read as COMMITTED, AUTHENTICATED_HISTORY, DERIVED (with proof of inputs), LOCAL_ONLY or OPEN. An OPEN read blocks full-validator snapshot qualification. Local cache misses or missing proofs are recovery failures, not new canonical invalidity reasons.

<a id="rfc-05-section-4-2"></a>

#### 4.2 Initial source-to-obligation matrix

The table is a starting inventory, not a completed transitive source audit. DS selective root coverage is specifically the pinned fold whitelist; auxiliary data may be derivable from other authenticated inputs and absence from this root alone is not proof of an exploitable vulnerability.

| Logical domain | Source or interface (Go v1 unless marked) | DS selective root coverage | Required recovery treatment |
|---|---|---|---|
| Balances and token amount semantics | `internal/chain/account_store.go:402,461`; DS `common/trie/momentum_fold.go` | Balance keys included | Canonical amount/token encoding; conservation; explicit absent vs zero semantics; recompute all leaves and root |
| Contract storage and token supply/fusion/reward state | `account_store.go:593`; `vm.go:269–283`; contract implementations | Storage keys included | Map all contract namespaces, counters, pending protocol jobs and schema versions; preserve L1 empty-delete convention; don't import it into L2 |
| Account frontier (height/hash and required previous block fields) | `account_store.go:291,339`; `verifier/account_block.go:785–796` | Outside whitelist | Authenticate frontier and all fields required by continuity/ack/Plasma reads; absence proofs for new accounts; do not trust a server-provided height |
| Pending Sends (sender, recipient, token, amount, hash, confirmation height, block type and required payload) | `verifier/account_block.go:940–978`; `momentum_store.go:614,1483–1506` | Outside whitelist except effects on balances | Authenticate complete outstanding claim set and necessary source payload; include indefinite pending claims unless a reviewed expiry/resurrection rule exists |
| Receive-consumption status and mailbox/FIFO | `account_store.go:530–539`; `mailbox.go:247–309`; `verifier/account_block.go:989–1006` | Outside whitelist | Authenticate non-receipt/consumed status or prove derivation from complete pending-set model and applicable exceptions; preserve contract FIFO ordering, sender/receiver checks and error precedence |
| Confirmation height/hash → account header lookup | `momentum_store.go:531–542,587–625,1483–1506` | Outside whitelist | Authenticate history membership/confirmation index or reconstruct from complete committed data; distinguish required outstanding claims from optional explorer history |
| Acknowledged Momentum, historical prices and spork mask | `verifier/account_block.go:799–840,1009–1015`; `momentum_store.go:417,644–677,870`; RFC-04 §6.3 | Not a complete historical commitment | Provide canonical header/history proofs plus exact historical state read set over all legal ack ages; bind `(height,hash)`; do not assume 360 is universal recency bound |
| ChainPlasma and historical fused QSR/consumption | `vm.go:123–172,175–283` | Current fused contract storage included; account consumption and historical context not fully established | Commit or prove current and applicable historical accumulators, beneficiary state and exact Euclidean-floor rules. Test Fuse/CancelFuse and old acknowledged state |
| Momentum body, ChangesHash and resource counters | `nom/momentum.go:129–166`; `momentum_store.go:1459–1480`; RFC-04 §§5,8 | Partial state effects only | Preserve versioned exact patch semantics, mirror/index consequences and body-vs-outcome distinctions; do not replace historical ChangesHash with a new root |
| Epoch authority, election/delegation, stake, reward settlement, spork activation | `consensus/engine/switcher.go:289–381,392–452`; delegation/spork/time indexes (audit open) | Some contract storage included; full authority derivation OPEN | Reconstruct authenticated membership/weight/activation and required historical data; prove transition from previous authority and reject self-authorizing new set |
| Authorization and witness data | `nom/account_block.go:120–166`; signature checks and future multisig/PQ rules (audit open) | Not a general authorization/witness commitment | Bind actual witness used by validity proof or replay, authorized key/scheme and rotation state; don't infer signature validity from account-block hash alone |
| Ordered but not executed commitments, reservation state, recovery locks | RFC-01/02/03 future seams | Not implemented by DS root | Include or authenticate control/payload/execution cursor, ticket closure, unresolved proof/epoch/challenge dependencies in recoverable checkpoint; no dropping ordered work |
| External settlement/domain state, proof and exit obligations | RFC-00 Seam 7; RFC-04 §11.2; Project Zeno separate | Coverage depends on versioned embedded state | Authenticate exact installed contract state, proof rules, custody and pending exits; do not claim to verify external domain execution not part of native consensus |

Important counterexample to test, not a live attack claim: two candidate recovery packages can contain identical balances and contract storage yet different pending Sends or account frontier data. If the importer validates only the selective root and trusts the remaining data, later native validation can disagree. S0 must either find an authenticated derivation making such a package impossible under the complete recovery contract or add a versioned commitment/proof for that domain. A non-receipt proof may be sufficient under a newly specified pending-set model; it is not an automatic substitute for legacy verifier `IsReceived` and historical exception semantics.

**M4 — pending claim / witness seam:** A pending Send must remain independently claimable regardless of age. Retain an authenticated claim record binding the exact source hash, sender and destination, token, amount, type, data, confirmation height/hash and every version-specific validation field (including historical recovery exceptions). Pruning the original signature/public key is eligible only when historical validity and finality are authenticated, the complete claim data and necessary confirmation lookup are preserved, and no remaining proof/challenge/replay requires those witness bytes. The reopened Go v1 `fromHash` path (940–978) loads the source, tests confirmation relative to acknowledgment, checks receiver and consumption; it does not itself reverify the source signature. This is not a proof that all transitive contract/refund paths are witness-independent. S0 must audit them before selecting a minimal claim record. A pending-set absence alone must not conflate spent, never existed and unavailable when the applicable observable rules distinguish them.

<a id="rfc-05-section-4-3"></a>

#### 4.3 Audit method and commitment candidates

Trace every read from Momentum verification, account verification, execution, contract calls (including descendants/refunds), consensus/election/sporks, replay, epoch close, recovery and relevant RPC validation. Instrument serial reference executor with logical read/write and result traces; cover both successful and failing paths, historical exceptions and local-error paths. Map to canonical bytes, authenticated derivation and retention obligation. Mutate each uncommitted domain with identical selected root and compare Obs; require independent Go/Rust schema fixtures and reconstruction. Instrumentation cannot prove completeness alone; supplement with source review, adversarial mutations, coverage and a formal dependency/closure argument for selected semantics. Any future rule must update the inventory before activation.

Candidate S-A: retain current selective StateRoot and authenticate additional logical namespaces via domain-separated auxiliary commitments or complete proven derivation. Candidate S-B: version a complete validation-state tree, preserving old proof semantics by explicit migration/dual roots as needed. Candidate S-C: proof-backed state/witness model (authenticated state plus mandatory availability of each witness needed to execute); explore only after S-A/B baseline. Compare read/write, storage, proof size, migration and independent client portability. No MMR, FrontierRoot or extra tree is mandated solely because it seems convenient. History accumulator proves membership/order under an authenticated root; it is not a history availability service or an execution-validity proof. Avoid committing physical database layout, cache contents or incidental indexes as new consensus semantics unless required for legacy compatibility. Specify namespace/domain separation, canonical sorting, unique key encoding, absent/present-empty rules, hash/path collision assumptions, max values, bounded proof parsing and non-inclusion. Validate recomputed root from the complete canonical key set, not simply a provider's chunk root. Any derived indexes must be rebuilt or verified from authenticated inputs and not imported blindly.

<a id="rfc-05-section-5"></a>

### 5. Momentum version and witness coordination — standalone finding C-15

This extends the **implementation reconciliation record**; does not change RFC-00–04 or allocate new wire tags. Re-open exact pins before proposing a unified migration. The following observations are directly verified where indicated:

| Branch/proposal | Version and schema | Hash/seal observation | Evidence boundary |
|---|---|---|---|
| Go v1 archive `124b4ced…` | Existing tags 1–13; current canonical v1/v2 | 160 B preimage v1, 176 B v2; version in first 8 B in both; v2 adds two 8 B prices. Hash fields 3/4/9 use nested HashProto framing. Unknown protobuf skipped, RLP trailing bytes rejected. | INSPECTED_CODE `internal/nom/momentum.go:132–212`; earlier C-01/C-03 verifier/decode inspection |
| DigitalSloth `56ce2c3…` | `StateRootMomentumVersion=3`; `bytes stateRoot=14`; RLP optional field | Appends raw 32 B StateRoot for v3+; corresponding spork-aware version check and recomputation | INSPECTED_CODE `chain/nom/protobuf.proto:39–54`, `chain/nom/momentum.go:15–16,60,68–90,142–168`; `verifier/momentum.go:147–165,406–423` |
| Momentum-Mahi proposal | v3 StateRoot tag 14, parent QC tag 15; v4 fields 16–20 | Proposed v3 208 B, v4 296 B preimage; QC is seal data outside hash; sample schema writes fields 3/4/9 as raw bytes rather than legacy nested HashProto | INSPECTED_SPEC, earlier retrieved `virtual-momentum-projection.md`, tree identifier `e59730…` is not a commit; exact file/blob/commit must be pinned before E0/S0 golden vectors |
| WitnessRoot proposal | Previously discussed v3 witness bundle commitment | No verified tag or canonical statement in this draft | SUPPLIED_SOURCE_REPORT / OPEN; retrieve exact proposal before schema decision |

**Finding:** DS v3 StateRoot and Mahi proposed tag 14 align in field number; this is not evidence of full wire compatibility. Mahi also reserves v3 for a distinct finality upgrade and adds tag 15, and the sample framing of legacy hash fields must be reconciled against actual nested HashProto encodings. A Protobuf `bytes` field and nested message both use length-delimited wire type but their payload semantics differ. Existing Go v1 skips unknown tags and does not include them in its 176 B v2+ preimage, while its canonical verifier rejects v3 under current rules. This demonstrates a coordination requirement, not a proven collision with the unresolved WitnessRoot proposal or a live exploit. Do not assume concurrent sporks introducing different meaning for version 3 are composable.

<a id="rfc-05-section-5-1"></a>

#### 5.1 Required joint compatibility annex (not normative)

Produce a table for each network/version: exact fixed/variable preimage byte offsets; field number, wire type, nested message framing and canonical decoder behavior; RLP/libp2p/RPC encoding; activation height and parent-state spork rule; old-node behavior; optional/required zero values; duplicate/unknown field policy; canonical hash/signing context; maximum bytes and verification work. A future new version should reject or safely ignore non-semantic unknown fields under an explicit compatibility rule; no ignored field may carry an authenticated consensus requirement. Keep v1/v2 historic semantics intact, including exact error and legacy exception behavior. Compare DigitalSloth existing proofs before choosing dual-root or new-root migration.

**M1 — monotonic version allocation:** Freeze one-to-one mappings from each activated consensus-visible header schema/hash/seal interpretation to a unique monotonically increasing `MomentumVersion`; never reinterpret an already activated version. If the DS StateRoot-only v3 activates first, subsequent consensus-visible ParentQC/WitnessRoot additions must use new higher version(s), preserving exact old v3 replay. If not activated, maintainers may agree a single joint v3 specification before activation, subject to historical and cross-client vectors. Version assignments in Momentum-Mahi are proposals, not reservations with authority. Non-semantic optional transport extensions may use a separately defined encoding revision only if they cannot change consensus-visible meaning. Spork order, migration roots, legacy decoding, unknown-field policy and fail-closed behavior are part of the jointly reviewed schedule. S02 includes both independent-spork activation orders and rejects version reuse.

QC design: distinguish a parent certificate from a certificate finalizing current execution; define non-circular `SealDigest` over the already-defined header/statement, chain/genesis ID, epoch, authority commitment, height/round and exact finality predicate; proof bytes not recursively included in what they sign. Authenticate any bitmap/committee data needed for consensus outcomes; canonicalize or explicitly allow multiple valid certificates for one statement without creating multiple canonical states. Do not require a node to sign a new finalized checkpoint before it can verify authority and execute relevant transitions. Persist lock/vote safety state as RFC-04 D1/D2 require; gate upgraded version on authenticated transition authority and historical compatibility, not merely node-local engine activation. Reject wrong-domain/epoch, duplicate signer, weight mismatch, stale parent QC, circular digest and version downgrade. A unified proposal needs maintainer coordination; this paper selects no final header or spork.

<a id="rfc-05-section-5-2"></a>

#### 5.2 Witness binding and pruning

Go v1 `AccountBlock.ComputeHash` uses a 306 B preimage; BasePlasma, TotalPlasma, ChangesHash, PublicKey and Signature are excluded (`internal/nom/account_block.go:120–166`). Do not infer that two full serialized blocks with the same account hash are interchangeable in all historical state/patch computations; RFC-00 §8 notes historical signature-variant sensitivity. A witness commitment candidate could bind a versioned, domain-separated leaf to `(chain, epoch/execution context where applicable, blockHash, authorizationSchemeID, authorized key or key reference, exact signature/witness bytes)` with canonical lengths/order and a unique binding between executed block and witness. Include scheme in the authenticated authorization statement, prevent downgrade and cross-chain replay, handle rotation and key lookup, descendants and exceptional historic forms. Leaf definition and tag allocation are deliberately OPEN. A WitnessRoot alone proves inclusion of bytes, not validity of the signature or authorization. A proof can attest historical signature checks, but pruning witness bytes must preserve every outstanding proof, challenge and recovery obligation; authenticate historical witness representation or exact deterministic derivation of any hash-sensitive metadata. Separate C-horizon legacy witness checking from Q-horizon transition claims; an attacker who can forge old signatures can exploit stale trust bases regardless of witness compression.

Witness release and active claim release are different predicates: historical witness bytes may become redundant while the authenticated non-witness claim remains mandatory (§4.2 M4). Preserve the exact signature variant wherever historical ChangesHash or a retained proof/challenge depends on it (§8.2 B4). Do not GC the historical evidence needed to produce an outstanding P3 proof merely because a new WitnessRoot exists.

<a id="rfc-05-section-6"></a>

### 6. Recoverable snapshot and replay contract

<a id="rfc-05-section-6-1"></a>

#### 6.1 Abstract recovery object and manifest

Candidate recoverable object R(K) consists of authenticated checkpoint K, complete validation state for K, authenticated history/authority/acknowledgment dependencies, and ordered suffix or proofs required to reach a declared readiness target. It carries a versioned logical manifest, not a raw Go or Rust database directory as trust basis. A raw DB can be an implementation-specific cache only after the same authentication. Define fields before choosing binary encoding:

* Protocol/schema version, chain and genesis identifiers, checkpoint identity and trust mode; exact finalized execution and ordering cursors and boundary hashes; root set and checkpoint proof/certificate references; proof-system ID, verification-program commitment, parameters and public input binding.
* Logical namespace inventory with expected canonical root/derivation and bounds; each chunk's namespace, canonical key interval, ordinal, count, compressed/uncompressed lengths, encoding/compression ID and content hash; authenticated manifest root binding the exact chunk sequence, range boundaries and totals. Manifest resource fields are enforced against independent local/protocol maxima, not accepted merely because a sender claims them.
* Required authority/epoch transitions and spork schedule, acknowledgment window and historical Plasma dependencies, pending claims and mailbox/FIFO state, unresolved ordered inputs, reservation/GC/recovery locks and replay cursor; explicit manifest for external objects and their retention/availability evidence. Include all roots and data needed to authenticate derived indexes. Version-specific empty namespaces represented explicitly.
* Retention service commitment for R and suffix: object ID, coding/assignment, holder identities/operators, capacity/reservation, epoch and service horizon, authenticated handoff and proof/challenge policy; applicable trust model and honest-holder reachability assumptions. Include archive/history obligations that cannot be discarded at snapshot boundary.

Provider manifest signature alone cannot make its roots canonical; use authenticated checkpoint commitments and verify the entire logical state closure. For M2, define canonical logical chunks with ordered disjoint key ranges, deterministic boundaries under the selected encoding, and authenticated namespace/range counts including empty ranges. Every chunk must carry a Merkle subtree/range proof (or equivalent authenticated completeness proof) against validationRootSet(K), or against a chunk-manifest root already proven semantically equivalent to that root set under §6.3. A list of individually valid leaf inclusions does not prove range completeness: bind interval endpoints, gaps/non-inclusion and total namespace coverage. Compression/framing may vary only under a declared bounded transport encoding and the DA commitment must identify the exact coded representation. Verify each chunk before it enters authenticated staging; an importer still independently recomputes logical roots and checks closure. A manifest hash is not an availability proof. Different compression can represent the same canonical state; do not let transport bytes change consensus identity. Before adoption, formalize canonical framing and bounds, include malformed and duplicate-field vectors. Never use arbitrary code, filesystem paths, DB write instructions or deserialization classes from peers.

<a id="rfc-05-section-6-2"></a>

#### 6.2 Bounded streaming importer state machine

1. Select the declared trust profile; authenticate K, canonicality evidence and applicable rules before expensive installation. Cap proof parsing, recursion depth, verifier work and retries; invalid/local timeouts are separate. Reject unknown version, stale/ambiguous authority and mismatched public inputs. Use authenticated network paths under explicit eventual-delivery assumptions; multiple peers can be used, not blindly trusted.
2. Reserve disk, memory, write and bandwidth capacity for snapshot plus indexes, temporary staging, old live state if any, proof checking and concurrent replay. Use bounded chunk sizes, concurrency, decompression ratio/output limits, range/count checks, per-peer and aggregate budgets; bound failed bytes and retry work. Reject duplicate/overlapping ranges, out-of-order where not allowed, count overflow, absent mandatory ranges and malformed leaves. No allocation proportional to untrusted claimed lengths. Authenticate every chunk before staging as verified, including bounded streaming decompression, canonical range proof and expected uncompressed digest/length. A temporary unverified chunk buffer is capped separately. Pin max chunk bytes C_max, proof bytes P_max, in-flight count J, per-peer failed-byte and attempt limits and an aggregate retry budget before testing; reject and replace a bad chunk independently without losing previously verified chunks. A single poisoned chunk wastes at most its bounded framing/chunk/proof and verification budget (not literally one byte); multiple simultaneous/repeated failures are bounded by the aggregate budgets, not by one chunk. Do not expose partial results as live state.
3. Stream logical state into isolated staging; recompute root(s) including complete namespace coverage and verify authenticated history/derivation; build required indexes and cross-check conservation and closure. Provider transport integrity cannot substitute for recomputation. Validate exact snapshot key boundaries and non-inclusion/absence semantics; index caches are not authority. If full root matching requires sorting or external merge, include its memory/disk/write costs and bound it; no unbounded in-memory map over 10M accounts.
4. Verify all mandatory authority/spork/ack/claim/replay dependencies. Resolve a pinned, authenticated readiness target and continuously catch up under RFC-04 ordering/execution contract. Keep explicit ordering/executed/durable cursors; no signing or full-validator readiness until state, applicable membership, replay boundary and durable safety state are consistent. A joining new identity needs authenticated activation. An existing validator with missing or corrupt vote/lock state enters non-voting quarantine (M3). It may not sign using the old authority/key merely because state has been restored. Candidate safe rejoin: remain non-voting through an authenticated, protocol-finalized epoch transition that retires the old signing authority and activates a fresh non-overlapping key/identity under the applicable membership rules. Prove old locks/unfinished decisions cannot conflict across that transition; rotate or revoke old key authority and persist the new epoch/domain, initial safety state and vote journal before signing. Rotation alone or an unauthenticated epoch number is insufficient. Alternatively recover the exact authenticated durable safety state with a protocol-specific proof of completeness and no rollback. If neither predicate is met, remain non-voting; test both routes, old-key replay and delayed old-epoch messages in S06. This is a candidate rejoin rule requiring the selected RFC-01 transition proof, not a deployable procedure.
5. Atomically install verified state and its checkpoint/cursor metadata, using crash-safe staging and bounded recovery journal. Preserve old valid state until replacement verification and installation succeed where needed; fail closed on corrupted or incomplete staging. On restart, resume only from verified chunk/cursor journal with revalidation as needed. Never overwrite trusted keys or local safety state from remote package. Use authenticated replay to reach current finalized execution, run parity comparison with replay control, then advertise readiness; distinguish current verified head from provider claimed tip and distinguish executed, durable and recoverable statuses.

<a id="rfc-05-section-6-3"></a>

#### 6.3 DA credit release and replacement recoverability (RFC-02 §7.2)

Release of a certified batch C requires all four existing conditions: committed logical retention horizon satisfied, authenticated execution seal at K, replacement recovery object verified obtainable/recoverable, and no unresolved authenticated challenge or epoch migration lock. RFC-03 §3 also governs expired-but-uncertified tickets, which require distinct canonical closure evidence. A checkpoint root or a successful download by one node is not an ongoing distributed availability guarantee. Candidate R(K) certification must bind the exact recovery object and declared complete validation-state roots; prove enough distinct authentic shares under admissible correlated operator failures (RFC-02 §4.1), encoding soundness, service horizon, authenticated epoch handoff and recovery bandwidth. If K's object uses older state plus a delta chain, authenticate and retain the entire transitive dependency closure until replaced, with bounded depth and bytes. Prohibit circular reliance on a batch slated for release to reconstruct the only replacement object. Verify retrieval from surviving holders in tests, not from the producer's local disk. Proof of custody does not guarantee immediate delivery; liveness is conditional on declared availability/delivery.

**B2 — mandatory semantic equivalence before DA release.** Availability of arbitrary bytes is not evidence that those bytes reconstruct the correct validation state. Define a versioned `RecoveryEquivalence(K, manifestRoot, codedObjectID, schemaID, dependencyRoot)` statement binding the full authenticated checkpoint identity, validationRootSet(K), canonical logical encoding/ranges, exact retrievable coded byte commitment, and all external dependencies. Candidate producer may be any executor or untrusted provider with access to complete executed state. Evaluate two certification paths:

- R-EQ-A (executing-authority attestation): the protocol's eligible executing quorum independently constructs or fully verifies the canonical snapshot representation against its complete executed state at K, signs the same domain-separated equivalence statement, and enforces quorum intersection under the selected fault model. **Final closure N2 — weighted authority:** In RFC-00 Regimes A/C/B, count authenticated active execution-authority weight at K under the selected protocol, never raw signer count; reject duplicate, ineligible, stale-epoch or incorrectly weighted signers. Pin the weight denominator, threshold and authority snapshot, and prove that the attesting threshold and intersection are sufficient for the exact execution-equivalence statement and fault assumptions. Do not substitute a Sentinel custody quorum for executing authority. Sentinels may construct/disperse the bytes but cannot attest state equivalence merely by holding shares; a Sentinel can qualify only under an explicitly proven independent state-validation role. Include deterministic encoding and authenticated mapping from manifest/chunk root to the exact erasure-coded object. Count all verifier construction, range proof, coding and storage costs; neither matching a provider hash nor signing the StateRoot alone is sufficient. Report per-Pi-5 manifest generation, range-proof generation and verification CPU time, peak RSS/scratch, disk I/O, host writes, power and egress separately under concurrent live processing; report external producer and Sentinel costs separately. No cost assumption is treated as measured.
- R-EQ-B (public proof): an untrusted producer constructs the snapshot and a sound proof that the exact committed bytes decode canonically to the complete validationRootSet(K), with namespace completeness, required dependency bindings, exact chunk hashes and commitment/coding linkage. Pin program, parameters, framing, public inputs and soundness budget; verification must bind the very same object ID used by the DA certificate. A proof for a different encoding or root cannot authorize release. Prover availability/cost and verification on reference hardware are part of INV-05, not presumed negligible.

For either path require **both** verified equivalence and independent DA reconstruction/retention assurance for the identical object, plus the existing execution seal, horizon and challenge/handoff closure. Authenticate the relation between coded shares and canonical chunk bytes (proof of encoding correctness); a Merkle root of unrelated coded data cannot be substituted. Neither threshold signatures nor proof of a root proves future reachability. Account for generation and verification on each executing Pillar, Sentinel, archive and external prover separately: CPU time, scratch and peak RSS, bytes written/read, egress/fanout, power, recurring cost, service diversity and interference with live execution. S07 deliberately certifies available garbage, missing namespaces, wrong checkpoint and mismatched coding/manifest roots and requires rejection before *any* old credits release. If both paths exceed the envelope or lack soundness, retain prior recovery objects and safely throttle. No equivalence mechanism selected.

Proposed handoff: construct and verify new object while old recovery object and necessary suffix remain protected; reserve new capacity before construction/dispersal, include simultaneous old/new copies and reconstruction scratch in credit and physical storage accounting; certify recoverability under the chosen protocol; canonically advance recovery checkpoint only with all dependencies covered; release old shares only after their own conditions clear. D2 unflushed executed state requires protected replay interval until the new recovery object covers it. A node's local fsync is neither necessary nor sufficient for network-wide release. Cap old/new/replay/partial reservations and challenge locks; if replacement cannot be certified before caps, throttle new payload and retain dependencies rather than release prematurely or accumulate unbounded obligations. Long-lived challenges and epoch churn need bounded canonical admission and resolution proof; cannot silently GC unresolved evidence. Snapshot replacement and ongoing recovery are service workloads included in RFC-02 economics and RFC-03 reserved recovery capacity. Snapshot cadence, holder count, storage caps and proof freshness remain Stage S1/S2 parameters, not hard-coded protocol values.

<a id="rfc-05-section-7"></a>

### 7. Bounded pruning and historical witnesses

<a id="rfc-05-section-7-1"></a>

#### 7.1 Retention is dependency-based, not merely age-based

For each retained object x define a versioned canonical dependency relation `Requires(y,x)` where y ranges over unresolved ordered inputs, authorized acknowledgment contexts, pending claims, current execution/replay boundary, challenges, epoch/authority transitions, historical proof obligations and recovery objects still advertised as usable. Eligible deletion requires the protocol's minimum horizon plus authenticated closure of every live dependency or proven substitution by an available equivalent. A local cache eviction is not protocol release; local archival retention can exceed the minimum but is not mandatory for every Pillar. The full dependency inventory and a compact bounded representation require Stage S0/S1 proof; a literal forever-growing dependency graph would itself violate RFC-03. Reserve retention for every newly admitted dependency before admitting it. No subjective timeouts authorize different canonical state.

| Object | Required replacement/condition before pruning | Dangerous shortcut to falsify |
|---|---|---|
| Historical AccountBlock bodies and witnesses | Historical validity proof or explicitly trusted checkpoint, all still-needed claim and acknowledgment data, legacy rollback/replay and challenge horizons satisfied | Drop old pending Send payload because its confirmation is older than TTL |
| Historical headers / consensus evidence | Authenticated canonical history/authority proof supporting all legal acknowledgment and finality checks, and a usable recovery anchor | Treat any signed tip or membership bitmap as a full history proof |
| Rollback / forward patches | Candidate-specific rollback and durable recovery contract; D1/D2 verified replay boundary, no lost finalized transition | Use local finality watermark alone as authority to delete |
| Sparse tree historical versions / reference-counted nodes | No live proof, snapshot, version, rollback or reader dependency; atomic reference-count update and verified root retention | Free a shared node while a proof or snapshot reader still pins it |
| DA shares / snapshot chunks | RFC-02 §7.2 and §6.3 here, safe handoff and replacement availability | Delete after root publication or after one downloader succeeds |
| Expired reservation closure / spent markers | Non-replayability and canonical claim status remain provable after compaction | Delete tombstone without authenticated absence/replay rule |
| Derived indexes and transient caches | Rebuild deterministically within declared time, disk, RSS and write budgets | Assume recomputation is free or that stale indexes are harmless |

Pruned validators must handle all admissible next inputs. In the reopened Go v1 archive, `momentumAcknowledged` (`internal/vm/verifier/account_block.go:799–856`) checks canonicality and nondecreasing acknowledgment for ordinary account chains, plus specific ContractReceive rules; it does not impose a universal maximum age in that function. Other rules and exceptions must still be audited. Never tighten an existing validity window through local pruning.

**B3 — two distinct pruning scopes.** Compatibility mode H0 preserves all historical acknowledgment contexts required by the actual deployed rules, using local data or authenticated independently obtainable data where the current protocol permits. Measure exact historical metadata growth by namespace, required reads per height, indexes, roots, fused-state version deltas, retention and service costs, and worst-case oldest legal ack. For H heights and average h bytes of retained header/context plus A bytes of actual versioned state/index history, count H×h + A plus overhead; measure A rather than assume a full state copy per height or zero storage. The §7.3 header sensitivity is a lower-scope component, not the complete estimate. If H0 cannot fit the 1 TB ceiling, recovery time or dependency availability, report H0 pruned-validator failure; do not claim compatibility pruning is solved.

Prospective versioned H1 (bounded acknowledgment horizon): new rules define `maxAckAge` in authenticated logical checkpoints (not wall-clock or local cache age), exact inclusive boundary and authenticated schedule/activation, with explicit handling of old signed blocks and embedded automatic Receive/refund exceptions. Ordinary users can construct a new acknowledgment without losing previously confirmed funds; indefinite pending Sends remain in the authenticated active claim set, independent of age. Re-signing/rebasing semantics and offline-user access must be audited; no unilateral expiry of balances or pending claims. Keep all historical read data required within the window, plus exceptional claim payloads. Choose the age only after measured storage, load and liveness tradeoffs.

Prospective versioned H2 (ancient acknowledgment witnesses): allow a bounded user-supplied witness to the exact canonical historical header/authority commitment and every historical value and absence needed by validation (including Plasma/fusion, consumption, spork and prior frontier data); prove history membership and state linkage to authenticated current trust base. Bind witnesses to the block/context with a versioned deterministic validation rule, cap proof bytes/CPU and provide an availability/service model for offline users. Missing witness is not a subjective invalidity reason for legacy blocks; define prospective admission/rejection semantics. Witness production/history serving cost and archive outage liveness are part of INV-05. Neither H1 nor H2 is an approved change; S0/S1 must prove closure, including all exceptions, and compare H0/H1/H2 before authorizing a pruning candidate.

Test oldest legal acknowledgment (including very old valid H0 contexts, H1 exactly at/after bound and H2 ancient forged/withheld witnesses), historical embedded recovery exceptions, indefinite pending claims, reorg below/at supported boundary and active readers during reference-count compaction. Report history RPC behavior (proof served, explicit pruned response, delegated non-trusted archive retrieval) separately from native execution readiness.

<a id="rfc-05-section-7-2"></a>

#### 7.2 Persistent state and dormant account resurrection

RFC-03 §7 leaves state deposits and expiry/resurrection unselected. History pruning alone does not cap active state. A dormant balance is not abandoned property. A state-expiry candidate must commit to frozen namespaces/epochs, support authenticated absence from active state and exact membership in the frozen state, prevent replay or duplicate resurrection, preserve total supply, pending claims, authorization/rotation and contract dependencies, and provide witness availability even if a designated archive is offline. Both deposit capacity and frozen-state commitments/witness serving consume resources; moving growth into unbounded root lists, spent tombstones or mandatory archive service is not a solution. An expired account cannot be declared nonexistent for spending or minting purposes. A lost witness must have an independent recovery path under the declared assumptions; zero confiscation is an explicit falsifier. No expiry or deposit is authorized by this RFC.

<a id="rfc-05-section-7-3"></a>

#### 7.3 Historical storage cost and external providers

At 4,000 account blocks/s × 345 B, the raw payload history alone is 1.38 MB/s, 119.232 GB/day and 43.51968 TB/year (365 days), excluding headers, signatures not included in that size model, indexes, proofs, coding, redundancy and churn. 3x coded retention would be 130.55904 TB/year aggregate if retained continuously; this is not a requirement to archive all payload forever. Header count at 10 s, 500 ms and 250 ms is 3.1536M, 63.072M and 126.144M per year respectively (RFC-01 §6.1). With illustrative 512 B/header that is 1.615, 32.293 and 64.586 decimal GB/year excluding seal/certificate variability. Measure actual encoded header/proof size and retention. A faster wave cadence can make raw header history a real cost, especially with PQ certificates. Recursive proof aggregation may compress verification, not necessarily data preservation; amortize proof production and audit/challenge serving separately.

Publish provider counts, independent operators/ASNs, geographic placement, retention and replacement frequency, peak and steady disk, aggregate ingress/egress, recovery response distribution, cost per month and capital/service risk. Include concurrent newcomers and rebuilds, retries and archive outages, not just an ideal download from one fast server. For J joining nodes each downloading D bytes over a window T, aggregate unique delivery demand is at least J×D/T bytes/s before overhead; relaying redistributes rather than eliminates the load. Admission/fairness for joining nodes must not starve ordered payload recovery. Compare paid or bonded archive service, voluntary archive and proof-backed witness service; no emission changes or fee mechanism is selected. Do not infer that paid L2 DA service subsidizes L1 indefinitely. Any model must disclose correlated failure, recurring cost and provider concentration under INV-05.

<a id="rfc-05-section-8"></a>

### 8. Succinct synchronization and historical proof candidates

<a id="rfc-05-section-8-1"></a>

#### 8.1 ZeroSync-style progression, without copying Bitcoin's trust model

ZeroSync's research/implementation [Z1–Z2] illustrates a recursive history-proof direction for Bitcoin. Zenon has a different consensus history and state machine: account chains, embedded contracts, Plasma, acknowledgments, sporks, evolving election/reward state, and possible future BFT ordering versus executed checkpoints. A Bitcoin header proof or UTXO accumulator cannot directly serve as Zenon's proof. Compare incremental milestones rather than claiming a production implementation:

| Candidate | Verified statement | Remaining requirement |
|---|---|---|
| P0 — replay oracle | Complete historical execution and applicable consensus verification | Time/history transfer, canonical history trust base |
| P1 — succinct header/authority proof | Header linkage, version schedule, membership transition and selected consensus/fork-choice checks from trust base | Does not prove user/contract transitions or complete active state |
| P2 — checkpoint + state-transition proof | All native execution since authenticated checkpoint, including receipts/rejections | Historical trust before checkpoint explicitly retained |
| P3 — recursive full historical proof | All historical applicable rules from fixed genesis, or explicit authenticated migration point, plus canonicality evidence under selected trust model | Proof soundness, canonical chain selection and complete state availability still separate |
| P4 — witness-backed ongoing verification | Verify future transitions with complete authenticated state access witnesses, or verify validity proofs of them | Different availability/trust/resource profile; no automatic full-validator equivalence |

P1 may be a useful early engineering target, but must be labeled header/authority verification. An assume-valid style mode that omits signatures, historical contracts or exceptions is a separate weaker mode, not P3. F2 qualification requires the complete selected proof and state contract, not a demo of proving SHA3 or checking one root.

<a id="rfc-05-section-8-2"></a>

#### 8.2 Versioned public statement and inductive obligations

Candidate public statement (abstract typed tuple, no selected circuit):

`(chainID, genesisHash, trustBaseID, ruleScheduleCommitment, programID, parameterID, startExecutionIndex, startMomentumHash, startValidationRoots, endExecutionIndex, endMomentumHash, endValidationRoots, endAuthorityCommitment, endOrderCursor, historyCommitment, outcomeCommitment, priorProofContext)`.

Define the base case from known genesis with its exact initial ledger/rules or from an explicitly declared authenticated checkpoint; bind that choice, not a prover-supplied root. For each step, prove the parent linkage, valid version/spork/authority under the applicable historical rules, canonical ordered input (or legacy Momentum content), authorization/signature/PoW and resource checks, exact serial transition or proven equivalent, descendants, mailbox and Plasma effects, epoch/reward settlement, ChangesHash and logical roots, correct accepted/rejected outcomes and order/execution boundary. No omitted steps, double-counted steps or prover-chosen rule schedule. For future ordered-batch semantics, require the RFC-01/03/04/05 joint annex including rejected-work accounting and receipt binding before proving anything beyond compatibility mode. Recursive aggregation verifies adjacent public outputs/inputs, same chain and compatible program/parameter identifiers, authenticated version migration, exact index continuity and no hidden unconstrained public fields. Every end-state root used by the snapshot must be bound. Verify proof and canonicality independently or prove their composition with explicit assumptions. Never treat a valid proof over fabricated authority as canonical history.

**B4 — exact historical signature variant:** The AccountBlock hash excludes its signature, whereas historical ChangesHash can depend on serialized signature bytes in the stored patch. The reported 14,103,620 stall and PR #81 hotfix illustrate this distinction (community report [H1]; not a complete PR audit). P3 must constrain the exact historical block representation including public key, signature variant, serialization, patch operation ordering and version-specific exception/hotfix rules that produce the committed ChangesHash; proving existence of *some* valid signature for the same AccountBlock.Hash is insufficient. A witness variant may be permitted by the historical rule but must reproduce the committed patch/hash and canonical history. Bind the actual used witness bytes to authenticated historical inputs or the exact verified transition commitment; do not assume an independent signature hash was present historically. S04 substitutes another valid signature of the same block hash, demands rejection when the committed patch differs, and exercises exact activation boundaries and canonical replay behavior. If the exact historic bytes or authenticated derivation are unavailable, P3 cannot claim full historical proof for that segment. Audit the actual historical client versions, fixes, and fixtures; no change to past hash semantics.

For proof implementations, publish executable reference transition, deterministic test vectors, full constraint/circuit/VM program hash, compiler and verifier hashes, public input encoding, field/range checks, trusted setup (if any), randomness/Fiat–Shamir domains, recursion and proof-compression assumptions, soundness parameters, upgrade authority and independent verification build. Constrain the actual computation, not host-provided hints by assertion. Reject forged receipts, skipped signature checks, omitted historical exception, integer wrap, malformed encodings, wrong program, proof for different genesis/chain, mismatched root, invalid recursion link and malicious migration. Compare exact execution trace to Go/Rust reference on valid and invalid inputs. Preserve historical ChangesHash byte semantics even when a new logical commitment is more convenient to prove. An upgrade to a new proof program must authenticate its rule activation and old-to-new statement equivalence; no arbitrary prover/verifier substitution. Keep proof verification code small and audited, but do not confuse LOC with security.

<a id="rfc-05-section-8-3"></a>

#### 8.3 Proof production capacity and cost

A small verifier is not enough if one unavailable prover is required to generate every checkpoint. Define lambda as sustained executed blocks/s, mu as measured long-run proving throughput in equivalent blocks/s including recursion/aggregation, re-proving and epoch transitions. If mu < lambda, proof backlog grows at least lambda−mu in a simple fluid model. If mu = lambda, no slack for outages. Require measured headroom and bounded backlog/freshness under chosen checkpoint interval, actual proof workload and availability assumptions; report mean/tail proving time, max backlog, proof size, verification CPU/RSS/bytes, energy and dollars per proof/checkpoint. Separate one-time genesis history proof cost from ongoing incremental production; 100M simulated AccountBlocks do not constitute a proven real historical trace. Run no mandatory proof production on reference Pi unless measured; all off-Pi prover costs and operator concentration belong to INV-05. Prover diversity affects availability, not correctness if verification soundness holds. Permissionless proof generation, reproducible input availability, deterministic public statements and independent alternative producers are preferred research criteria, not proven properties. Proof outage must not cause unbounded retained history or DA credits; keep bounded replay/old checkpoint window, throttle new admission when required, and preserve a documented F0/F1 fallback with explicit operator trust-mode choice. Never silently loosen security to meet a speed target.

**B4 — explicit prover stop/go.** Before S2/S13, publish a numeric budget manifest per profile and horizon: maximum total recurring prover/archive/DA cost per month, one-time historical proof/rebuild cost, marginal USD per executed block, verification cost, minimum independent producer/operator count and maximum correlated operator/ASN concentration, maximum proof age/backlog, and outage/rebuild recovery deadline. Justify against RFC-00 INV-05 and RFC-02 economic stress scenarios, including unpaid labor and capital, conservative token prices and no assumed fee/emission changes. No arbitrary dollar cap is ratified here; unset caps mean the economic gate is unqualified, not passed. Require measured sustained mu > lambda with declared outage slack and independent reproducibility under the pinned workload (Ed25519, SHA3, actual historical PoW, contracts, DB/patch semantics and recursion; no inferred Argon2id requirement absent historical rule evidence). Separate proof production from full-node execution throughput. If F2/P3 misses any pinned cost, independence, freshness or capacity bound, stop advancement at that tier; publish failed metrics and test F1 or P2 with an explicitly authenticated checkpoint and disclosed prior-history trust. P2 cannot be relabeled genesis F2/P3. F0 remains a separate replay path. A proof system that is sound but commercially unavailable fails the proposed service qualification, not necessarily its theorem.

<a id="rfc-05-section-9"></a>

### 9. Classical and post-quantum horizons

Horizon C can compare pairing-based and transparent proof systems, disclosing setup, cryptographic assumptions, circuit maturity and migration. Horizon Q must cover the entire trust chain: user authorization, old and new epoch authority, consensus/control authentication, DA commitments, snapshot and witness proofs, recursion, checkpoint refresh, and upgrade authorization. STARK-family hash-based commitments and transparent proof systems are candidates, not automatically quantum secure. Audit hash/digest sizes against quantum preimage and collision assumptions, Fiat–Shamir quantum random-oracle assumptions, field/security parameters, recursive verifier composition, cumulative lifetime soundness, and implementation security. Classical Ed25519, FROST/Schnorr, BLS and pairing-based SNARKs do not meet Q alone. Retrospectively wrapping a history in a STARK does not restore trust in historical signatures already forgeable under the assumed CRQC. Need a migration/anchor policy established before compromise, with independently authenticated rule/authority transitions, explicit treatment of legacy state and weak-subjectivity/anchor assumptions; no claim of retroactive quantum security.

Illustrative soundness accounting: for at most M accepted proof/certification opportunities with per-event failure epsilon, union-bound failure <= M epsilon (subject to the actual adaptive/recursive proof theorem). At 4 opportunities/s for 365 days, M = 126,144,000; an illustrative lifetime 2^-80 budget over this one year would require per-event epsilon <= 2^-80 / M (about 2^-106.91) if the simple union bound applies. Lifetime horizon, retry/adaptive proof attempts, recursion levels and DA soundness must be accounted jointly and not counted twice if a theorem already includes them. This is an analytical sensitivity, not an approved constitutional security parameter or sufficient PQ security claim. Use exact cryptographic theorem and event definition before setting budgets.

<a id="rfc-05-section-9-1"></a>

#### 9.1 Vantage-style signature-free consensus and transferable checkpoints

RFC-01 treats Vantage as a watch item. Pairwise authenticated MAC traffic may reduce signature cost in live consensus under a particular fault/key model. A third party receiving a transcript of symmetric MACs generally cannot independently distinguish which endpoint created them, and an offline verifier lacks those pairwise secrets. Thus a fast live MAC-based protocol does not by itself provide transferable historical finality evidence. Evaluate periodic authenticated checkpoints with quantum-resistant public signatures, proof-backed statements or another explicit public verifiability model. No proposed checkpoint may reintroduce a trusted opaque attester. Prove checkpoint binding to the actual live decision, no alternative history/epoch ambiguity, safe behavior when a checkpoint lags, and verifiable handoff across membership/key changes. Account for certificate frequency and bandwidth (RFC-02 §6.2), plus end-to-end Horizon Q accounting (§8.3); in a hybrid MAC/public scheme the security of durable authorization and checkpoint signatures remains essential. Do not infer Vantage's theorem, checkpoint GC rule or support for weighted Zenon membership from indexed abstract summaries; inspect the exact paper and implementation first. This remains a separate candidate, not selected integration.

**M5 — uncheckpointed tail:** Pin a maximum checkpoint interval Delta_ckpt in logical executed rounds and a separate observed wall-clock freshness/deadline policy under declared network assumptions. Live MAC-based decision state and publicly transferable finality are different cursors. Joining/offline nodes and restarts without authenticated live-session/safety state may execute verified tail data only provisionally and must not advance publicly verifiable finality or serve final settlement/withdrawal proofs beyond the last authenticated checkpoint unless a separately proven transferable tail certificate exists. Candidate recovery waits for the next authenticated PQ checkpoint committing the whole intervening execution/history and authority transition; then verifies state and advances. Bound retained tail bytes, checkpoint/DA backlog and serving cost; if checkpoint production stalls at the bound, throttle new admission or suspend the dependent profile, never discard required data or lower trust. No fixed wall-clock liveness under full asynchrony. S16 exercises crash/join immediately after checkpoint, missing checkpoint, stale authority, delayed tail and exact boundary; measure tail latency and storage and reject forged MAC transcript substitution. This is a research extension, not a claimed theorem of Vantage.

<a id="rfc-05-section-9-2"></a>

#### 9.2 Wallet / Sentry verification contract

A wallet may independently check a rooted balance or inclusion proof from arbitrary servers, but must also authenticate checkpoint authority/freshness, prove absence where relevant, distinguish pending Send from spendable Receive and avoid trusting a server's claimed confirmation count. For each profile publish verified predicates and unavailable capabilities: balance/token and account frontier proof, pending claim proof, source confirmation, spork/Plasma eligibility proof as required, and transaction status with ordering/executed/durable distinction. An inclusion proof for a Send is not proof that a Receive is spendable. Provide multi-source retrieval with privacy disclosure (queries expose account interest), bounded retry and stale proof warnings. An offline user cannot infer network freshness from a valid old proof. Test browser/mobile verifier size, proof decode/verify latency and memory/battery on actual target devices separately; no claim of Pi validator equivalence. No wallet UI changes or production key handling in this draft.

<a id="rfc-05-section-10"></a>

### 10. Physical budget and bootstrapping arithmetic

RFC-00 §10 defines the reference fixture: 100M-block simulated history, shared 10M-account active state, fresh physical Pi 5, 100/25 Mbps shaped WAN (100–250 ms RTT), <30 min including all download, verification, decompression, installation and readiness to validate. Do not shrink the fixture or count readiness at a static checkpoint as live-tip readiness. RFC-00 specifies readiness to validate subsequent transactions; S11a measures this at a fixed authenticated checkpoint, including validation of subsequent test blocks, and S11b reports moving live-tip convergence separately. If RFC-00 is interpreted to require live-tip convergence within 30 minutes, report the combined elapsed time against that target as well; no silent relaxation of the locked baseline. Use the same logical fixture as RFC-04 §9.1 (Pillar/Sentinel populations, delegator/staker counts, seed, balances/token composition, pending Sends, actual account and contract key counts, historical acknowledgment distribution, authority transitions, version/spork schedule, live epoch crossing). Prove from generated trace where claiming proof validity; a synthetic pre-seeded state alone cannot validate history. Separate Phase 0 actual historical replay fixture from prospective BFT ordered-batch fixture blocked on annex and selected consensus. Publish data generation and proof inputs so a third party can reproduce them.

<a id="rfc-05-section-10-1"></a>

#### 10.1 Download ceiling and non-overlapped sensitivity

Absolute wire ceiling in 30 min at 100 Mbps is 22.5 decimal GB. At illustrative 90 Mbps application throughput it is 20.25 GB before any sequential verification/install time. For sequential sensitivity, if t_other seconds are spent outside transfer, max transferable bytes = R_usable × (1800−t_other)/8, with R in bit/s. Streaming overlap can improve elapsed time but cannot exceed wire ceiling, and competes for shared CPU, memory and disk. The full benchmark must measure actual wall-clock critical path and ingress/egress, not add overlapping timers twice or assume all stages overlap perfectly.

| Time not overlapped with transfer | Max transfer at 90 Mbps usable | Status |
|---:|---:|---|
| 0 min | 20.25 GB | Upper sensitivity before verification/installation |
| 5 min | 16.875 GB | Analytical |
| 10 min | 13.50 GB | Analytical |
| 15 min | 10.125 GB | Analytical |

100M × 345 B = 34.5 GB of raw historical blocks under the classical size model, or 51.1 minutes transfer at 90 Mbps before overhead. This illustrates why compressing history verification is valuable, not a claim of measured database size or impossibility of compressed replay. 10M accounts × assumed 500 B/account = 5 GB, or 7.41 min transfer at 90 Mbps; this is only a sensitivity for one logical state component, not an estimate of the complete 10M fixture. Pending Sends, contract state, history dependencies, proof, manifest, indexes and compression can materially change it. At 90 Mbps, 5/10/15/20 GB of verified transfer would take ~7.41/14.81/22.22/29.63 min before non-overlapped work. Report normalized verified MB/s and complete wall-clock cost for larger fixtures; no fixed 30 min requirement for arbitrary state sizes. If reference fixture fails, report bottleneck and failure.

<a id="rfc-05-section-10-2"></a>

#### 10.2 Live catch-up and transfer contention

At 4,000 classical account blocks/s and RFC-02's 345 B and 1.15 framing sensitivity, live payload is 12.696 Mbps before control/proofs/retries. If this consumes the same usable 90 Mbps link, a simplified simultaneous snapshot bandwidth remainder is 77.304 Mbps (17.3934 GB in 30 min before other traffic). Not a guaranteed scheduler allocation. If snapshot acquisition instead pauses payload receipt for t seconds, backlog is at least lambda×t account blocks for steady load, and catch-up requires sustained measured execution rate strictly greater than arrival rate. For fluid approximation, drain time = backlog/(mu_exec−lambda); include verification, dependencies, disk and tail stalls. Snapshot age plus download time can create a larger suffix than a static fixture suggests. Use actual authenticated executed cursor, queue bounds and live rate; if no feasible headroom exists, select a safely bounded checkpoint/recovery policy or report failure, not silent payload loss. Test recovery concurrent with live validator operations as required by RFC-00 §5; newcomer isn't a live vote participant until readiness but already voting recovering nodes must not violate safety.

**B1 — moving target sensitivity (not a measured capacity limit).** RFC-04's rho <= 0.75 at lambda=4,000 blocks/s implies capacity **at least** 5,333.33 blocks/s in a simplified service model; it does not establish an upper bound. At exactly that boundary and without concurrent execution during bootstrap, backlog from a checkpoint already a seconds old and an install lasting t seconds is lambda(a+t). With mu=5,333.33, the net drain rate is 1,333.33 blocks/s. For a=0 and t=600 s, backlog=2.4M blocks, drain=1,800 s, total=40 min. At 15 or 20 min installation, total=60 or 80 min respectively. These optimistic fluid estimates exclude extra network, proof, disk and contention costs and assume ongoing availability. At the same utilization boundary, total time is 4t for a=0. A 30-minute live total with t=600 s would require mu >= 6,000 blocks/s (lambda + lambda*t/(1800-t)); with t=900 s, >=8,000; t=1,200 s, >=12,000. Initial checkpoint age increases these demands. A pinned deadline D > t requires mu >= lambda + lambda(a+t)/(D-t); if mu <= lambda no finite replay-only convergence at sustained load. Use measured contention-loaded rate at each tier, not these illustrative ceilings.

Compare ordinary replay R0 with multi-stage authenticated delta-snapshot R1: after installing K, acquire a compact canonical logical delta or replacement snapshot for a later authenticated checkpoint K', prove its exact transition/state-equivalence and canonicality, include deletions and all history, pending-claim, authority, order/receipt and outstanding dependency changes, verify atomic application and root equality, and then replay the bounded live suffix. A delta merely signed by an untrusted server is invalid; F2 requires proof of intervening historical validity (or explicit fully verified replay), and any F1 checkpoint trust change is disclosed. Bound number/depth/bytes of deltas, recovery credits, retries and temporary state, and measure production age, proof cost and network/installation time. Require actual reduction of the remaining backlog across rounds, otherwise fail or switch explicitly to a qualified profile. Delta generation and transfer must not assume the network stops; account for overlap and competing live traffic. S11a static and S11b live are independent reported outcomes, including total from first byte, latest authenticated checkpoint and lag; predeclare a live convergence deadline and report against original 30-minute target too. No delta path is assumed necessary or sufficient until measurement.

<a id="rfc-05-section-10-3"></a>

#### 10.3 Disk, RAM, writes and power

The total active storage ceiling is 1 decimal TB including validation state, retained history, witnesses, indexes, WAL, snapshot scratch, old/new staging and compaction. Peak disk occupancy, not just final compressed snapshot, must fit actual usable device capacity. For side-by-side install, measure `D_old + D_stage + D_indexes + D_replay + D_temp + D_other` with disjoint byte attribution. Sparse files, filesystem overhead and reference-count sharing measured rather than assumed. A 1 TB snapshot cannot be safely staged alongside another 1 TB state on the same 1 TB device; use smaller real fixture, proven streaming/in-place recovery with crash safety, external storage counted in profile, or reject candidate for that envelope. Never sacrifice old verified state without a recovery proof.

Use RFC-04 §9.5's non-overlapping MemTotal ledger and exact RFC-00 ceiling 6,500,000,000 B process RSS (~6.054 GiB); reserve worst-case non-process and emergency memory and account shared/mapped pages once. RFC-03 §6.1's ambiguous `MemAvailable_usable` notation is not raw Linux MemAvailable minus costs again; this follows the existing RFC-04 notation clarification without editing locked RFCs. Enforce byte-based pre-allocation caps for decoder, proof verifier, workers, history snapshot handles, sorting/root recomputation, index construction, network frames and replay; zero swap reliance and zero OOM. Whole-system power mean <=12 W DC, <=15 W AC and 16 W DC 1-s peak per RFC-00 measurement boundary; log thermal throttling, exact clock/SSD/OS and power including active NVMe/cooling. Distinguish reference bootstrap metrics from ongoing validator workload and competing recovery.

150 decimal TB/year host-write budget = ~4.756 MB/s continuous average. Initial install, recovery, tree build, proof caches, compaction and journal writes count at actual lifecycle frequencies, not assumed continuous snapshot churn; separate one-time setup and amortized rebuilds, avoid double counting SMART vs device NAND writes. For illustrative 20 GB total host writes per installation, once/day contributes 7.3 TB/year; 4/day contributes 29.2 TB/year, excluding ongoing workload. Actual bytes can be much larger due to index build, SMT and compaction. Compare total host-write budgets under simultaneous live workloads and exceptional maintenance. Never use the 1,189 B/block at 4,000 blocks/s as a fixed snapshot per-block allowance. Apply RFC-03 §10 and RFC-04 §8.3 lifecycle accounting including post-run drain and duty-cycle sensitivity. No hardware performance has been measured.

<a id="rfc-05-section-11"></a>

### 11. Research stages and falsifiable gates

<a id="rfc-05-section-11-1"></a>

#### 11.1 Sequencing and stop/go criteria

S0 — State and wire audit: pin all sources (including exact DigitalSloth and Go/Rust branches, proposal and WitnessRoot schema), enumerate transitive reads/commitment closure, produce versioned golden header/hash/codec vectors, legacy exception fixtures and candidate trust models. No new consensus or proof implementation before exact semantics and canonicality boundaries are documented. StateRoot branch profiling may proceed independently without requiring proof completeness.

S1 — Recovery reference: build logical manifest/schema, deterministic export/import and recompute closure against full replay reference; select/justify trust profile for each experiment. Measure root construction, streaming decode, indexes, storage peak, release/handoff and crash recovery on local synthetic test fixtures. Reject incomplete roots/imports or ambiguous authority. Do not activate pruning on production data.

S2 — Succinct proof prototype: apply §8.3 prover budget and advancement rule independently per horizon and profile; progressively prove header/authority then execution statements, validate negative vectors and cross-client parity, and benchmark prover and verifier separately. Require actual selected proof code and soundness review; candidate progress does not imply proof of deployed history. No ordered-batch proof qualification until joint annex complete. F1 checkpoint bootstrap is a valid separate experiment, not a shortcut counted as F2.

S3 — Physical integrated recovery: independently measure static checkpoint readiness (S11a) and moving-tip convergence (S11b), including authenticated delta candidates and total elapsed against RFC-00; physical Pi 5 F0/F1/F2 comparisons under shaped link, 10M active accounts and 100M simulated history, adversarial source/provider failure and current live suffix. For live consensus integration use RFC-00 A/C/B membership/weights, equal-weight control, 20% Byzantine weight or actual protocol fault threshold, correlated operator/ISP cases, 10% epoch churn and >=3 physical voting Pi 5s; mock ordered streams are labeled harness tests. Use 0 and 5 pay/s, 250/1,000/2,000 pay/s native tiers, 250/500/1,000 ms sensitivity plus 10 s legacy; test fixed header/checkpoint cadence separately from order cadence. Repeat seeded runs with different fault placement, report median/tails/max, confidence and failed runs; pin ARM64 Go 1.26.x/Rust, GOGC/GOMEMLIMIT/GOEXPERIMENT, compiler, DB, SSD, clocks and transport. Profiling separate from headline runs.

S4 — Independent replication and selection: publish manifest, source pins, raw metrics, proof/parameter files, traces and acceptance/disposition register. Only recommend a candidate for maintainer discussion after closure, safety, availability, cost and resource gates; no research document authorizes mainnet changes. If a simpler F1 or replay method suffices for an explicitly declared profile, report the benefit/trust tradeoff; do not mislabel it F2. If no F2 meets the target, retain existing validation path and report bottleneck, not a weakened proof or fixture.

<a id="rfc-05-section-11-2"></a>

#### 11.2 Gates S01–S18 (all outstanding)

Every gate states evidence, input manifest, expected result, measurement method, failure handling and applicable trust/fault horizon. Quantitative resource constraints are inherited; candidate-specific limits (proof freshness, retry budget, snapshot credit/horizon, max proof bytes, chunk/handle caps, convergence deadline, proof generation SLA) must be pinned **before** experiments with rationale and separate sensitivity runs. Unspecified values are open parameters, not automatically passing gates.

| ID | Falsifier / fixture | Pass criteria / evidence required |
|---|---|---|
| S01 | Complete validation-state closure | Full transitive read inventory; mutate frontier, pending Send, receive-consumption, FIFO, historical Plasma/ack, authority and spork inputs with same selective root. Every consensus-relevant read authenticated or proven derivable; zero accepted forged packages and no unexplained Obs difference. |
| S02 | Version/serialization and historical parity | Exact v1/v2 and pinned v3+ candidate golden bytes/hash, nested Protobuf vs raw bytes, RLP, unknown/duplicate/zero/missing fields, witness variants, independent spork activation orders and restart. Go/Rust/reference bytes and outcomes match; reject reuse of any activated version, ambiguity and silent old-node acceptance. |
| S03 | Canonicality/long-range attack | Compromised withdrawn keys, conflicting authority, stale bootstrap, and G4: fresh Pi 5 connected exclusively to Byzantine peers serving a single uncontested proof-valid alternative. Reject against independently pinned fresh checkpoint/Bitcoin-work anchor and authorized selection, or fail closed without trust base; no readiness from proof alone. Test stale/missing anchor and later honest reconnection. |
| S04 | Proof statement completeness | Wrong chain/genesis/program, skipped/duplicated step, forged root/receipt, missing signature or legacy exception, recursive link/version mismatch. Substitute another valid signature with identical AccountBlock.Hash but different committed patch bytes (B4); reject mismatch and test historical fix boundaries. Positive proof matches exact replay oracle; audit public inputs and soundness. |
| S05 | Snapshot completeness and importer abuse | Missing/overlapping/duplicate ranges, truncated data, forged manifest, decompression bombs, huge lengths, invalid proofs and stale provider. G1: corrupt one byte in a final-1% chunk of 10M-account stream; reject that chunk before verified staging; preserve verified chunks, no full redownload, wasted bytes bounded by pinned chunk/proof limits per attempt and aggregate retry cap. Verify completeness and final logical roots; bounded resources. |
| S06 | Crash-consistent installation and signing safety | Physical power loss during chunk, index, root, journal, install and publication; restart with missing/corrupt safety DB. No partial state or duplicate application; no votes using old authority while quarantined. Only rejoin after authenticated exact durable safety recovery or finalized safe epoch handoff revoking old authority and activating fresh key, durable new safety state; test delayed old votes and absent transition; otherwise remain non-voting. |
| S07 | Recoverable replacement and DA release | Stall execution, withhold replacement shares, certify root without data, duplicate/corrupt coding, active challenge. G2: fully available well-coded garbage, incomplete namespaces, wrong K and substituted manifest/coded root pass byte DA but must fail R-EQ-A/B equivalence; no release of old credits. Verify surviving-holder reconstruction, identical object binding, all RFC-02 §7.2 conditions and bounded simultaneous old/new/replay/scratch. For R-EQ-A, challenge raw-count majorities with insufficient active authority weight, duplicated signers, wrong epoch/weight and correlated operator faults under Regimes A/C/B; reject insufficient or ineligible weight. Measure per-Pi-5 manifest/proof generation and verification costs separately under live contention. |
| S08 | Epoch handoff and correlated outage | 10% Pillar/Sentinel churn, retiring-key compromise, hard-disconnect providers, delayed old certificates and correlated ASN failure. Authenticated authority and object migration; no lost certified dependencies within bound; beyond-bound safe suspension. |
| S09 | History pruning and acknowledgment parity | H0 oldest legal acknowledgment and growth measurements, H1 inclusive cutoff and exceptions, H2 ancient valid/forged/withheld witnesses. Indefinite pending Sends, double-receive, FIFO/refund, historical signature pruning and reorg. Recovered and replay outcomes equal for applicable version; no local pruning alters validity. If H0 cannot fit resources, record failure; H1/H2 require reviewed activation. |
| S10 | Tree GC and active reader race | Concurrent root fold, proof serving, prebuild catch-up, snapshot export, reference-count release, rollback/activation and crash. No shared-node deletion with live dependency; roots/bytes and readiness consistent with reference; bounded pins. |
| S11 | Physical 30-min bootstrap | G3 — S11a static K: fresh physical Pi 5, full 100M history/10M account fixture, 100/25 Mbps, proof+canonicality, transfer/decompression/root/index/installation and readiness to verify next test blocks <30 min or report failure. S11b live: 250/1,000/2,000 pay/s; measure checkpoint age, t, backlog, measured mu under contention, net drain and total time for replay vs authenticated delta snapshots; predeclared convergence deadline, report combined <30 min result as well. Never claim static pass implies live pass. Publish F0/F1/F2 and actual bytes. |
| S12 | Post-bootstrap ongoing validation | Subsequent native Sends/Receives, all embedded contract families, invalid inputs, live epoch settlement, new membership and version boundaries. 100% canonical outcomes, roots and necessary historical state parity against replay reference; no use of trusted remote execution. |
| S13 | Proof freshness and prover outage | Continuous proof production, independent providers and actual historical workload; outage, corrupt proof, delayed aggregation. Pin and test §8.3 cost, concentration, headroom and proof age/backlog caps, rebuild and freshness; report failures and explicit profile fallback. Unset budget cannot pass; bounded retention and throttle beyond availability. |
| S14 | Full-node resource overlap | Concurrent live processing, import/replay, snapshot serving, compaction and adversarial proof/connection flood. Respect RFC-00/03 total traffic, process/whole-system RAM, active disk, power, bounded work and recovery floors; report GOGC/GC, 1 s/60 s windows and tails. |
| S15 | Lifecycle endurance and provider economics | SMART host writes including initial build, crash, rebuild, periodic snapshots, proof caches and post-compaction; 150 TB/year continuous plus duty-cycle sensitivity, total infrastructure/operator cost and correlated failure across A/C/B. No unaccounted mandatory archive/prover expense. |
| S16 | Horizon Q and checkpoint transferability | Legacy key compromise, downgrade, forged history, key/authority transition, MAC transcript forgery; join/crash just after PQ checkpoint, missing/delayed next checkpoint. No publicly verified finality beyond last valid checkpoint without transferable proof; authenticate entire tail, bound Delta_ckpt/tail bytes, pause at cap and measure latency/cost. Test lifetime soundness and Q-specific assumptions. |
| S17 | State expiry/resurrection candidate | Archived witness withheld, duplicate resurrection, forged absence, pending claim and supply preservation under archived provider loss. Zero confiscation/duplication within declared availability assumptions, bounded growth and proof costs; if no candidate passes, expiry remains disabled. |
| S18 | Wallet / Sentry and external settlement boundaries | Stale checkpoint, wrong balance, missing claim, valid Send proof mislabeled spendable Receive, ordered-only domain/bridge receipt. Verify exact declared predicates, no overstatement of full-node status or executed finality; measure actual device costs separately. |

S01–S06, S09 and S10 may use compatibility harnesses before BFT selection. S07–S08, S11–S16 require the relevant selected DA/consensus/proof contracts for integrated qualification; isolated fixtures may exercise mechanisms without claiming end-to-end success. S17 applies only if state expiry is pursued. S18 is profile-specific; no mandatory wallet implementation before full-node research. A beyond-threshold test does not establish failure of a theorem under its assumptions. A finite negative test set does not prove cryptographic or consensus safety. Publication of results must classify defects vs unmet empirical gates vs unresolved proof obligations.

<a id="rfc-05-section-12"></a>

### 12. Cross-RFC obligations and decision register

| Interface | Required before integrated qualification | Ownership |
|---|---|---|
| Ordered versus executed checkpoint | Exact finality predicates, canonical order/outcome, version transition and public authority evidence | RFC-01/04/05 |
| Replacement recoverability | Distinct-share and encoding proof, semantic snapshot-to-validation-root equivalence bound to same coded object, availability service and authenticated handoff, capacity and dependency closure | RFC-02/03/05 |
| Ordered-batch reference contract | Rejection/resource accounting and canonical receipts (RFC-04 R1 crowding concern), exact serial oracle and root binding | RFC-01/03/04/05 |
| State capacity and witness expiry | Complete state and frozen/active namespace definition, pending obligations, no confiscation and bounded costs | RFC-03/05 |
| Durability D1/D2 | Atomic executed/replay/safety state, bounded unflushed history and authenticated recovery boundary | RFC-04/05 |
| Header/witness migration C-15 | Exact DS and Go/Rust parity, Mahi and WitnessRoot proposal pins, non-circular QC statement, monotonic version allocation and spork sequence | Separate implementation reconciliation and maintainers; RFC-05 research input |
| Historical proof and PQ | Proof coverage, trust base, canonicality, historical keys, soundness/upgrade and archive costs | RFC-01/05 |
| Project Zeno / Bitcoin | Exact L1 execution-finality and proof interfaces; external custody/DA assumptions remain separate | Separate domain/bridge research, RFC-05 seam only |

**Unselected choices:** state commitment layout and migration, snapshot encoding/chunking/certification/holder set, historical retention representation, trust base, checkpoint cadence and authority, proof system and prover architecture, F2 recovery strategy, post-quantum parameters, wallet verification profile, expiry mechanism. Stage S0 may show some auxiliary commitments unnecessary via authenticated derivation; do not prescribe extra roots prematurely. No promise of compatibility between independently developed branches until exact golden vectors and spork rules are agreed. No mandatory protocol fee, collateral or reward change is authorized. This closes the research collection's architectural scope, not its experimental or implementation readiness.

<a id="rfc-05-section-13"></a>

### 13. References and review provenance

Locked baselines were reopened from the working directory. The following SHA-256 values were calculated before v0.1 and rechecked before and after v0.2; unchanged. These are local document hashes, not Git tags or maintainer signatures.

- `NoM_Meta_DAG_RFC-00_v1.0_tminusz.md`: `6c767187a45fa4128a407e2e0a5c9485114c7b89aca46b97293dbce1d649e5a9`
- `NoM_Meta_DAG_RFC-01_v1.0_tminusz.md`: `5cfdc3a283ce464b023ea8392167359e064e4bc171f143d0185562dddbac8778`
- `NoM_Meta_DAG_RFC-02_v1.0_tminusz.md`: `3cbb54eee7d676db3b205740e504e01247ff6bdfe51f338ba248c90abb76468e`
- `NoM_Meta_DAG_RFC-03_v1.0_tminusz.md`: `afae350d63db3fa40a17bb55860a8130303634b87e9eff6871a1a2e32390d1f5`
- `NoM_Meta_DAG_RFC-04_v1.0_tminusz.md`: `09d05693cbd207763d67e3410a5315d96783b526ac1092bb21fe799bd2262fda`

Primary implementation locators:

- [D1] DigitalSloth pinned tree: https://github.com/digitalSloth/go-zenon/tree/56ce2c384966f2f1940967257a0788d3998a5eef ; exact files linked below (inspected this draft).
  - https://github.com/digitalSloth/go-zenon/blob/56ce2c384966f2f1940967257a0788d3998a5eef/common/trie/momentum_fold.go
  - https://github.com/digitalSloth/go-zenon/blob/56ce2c384966f2f1940967257a0788d3998a5eef/chain/nom/protobuf.proto
  - https://github.com/digitalSloth/go-zenon/blob/56ce2c384966f2f1940967257a0788d3998a5eef/chain/nom/momentum.go
  - https://github.com/digitalSloth/go-zenon/blob/56ce2c384966f2f1940967257a0788d3998a5eef/verifier/momentum.go
  - https://github.com/digitalSloth/go-zenon/blob/56ce2c384966f2f1940967257a0788d3998a5eef/docs/STATE_TREE_PREBUILD.md
- [D2] `go-zenon-v1-main.zip` local archive at `124b4ced598e39431c4238c963b331a33f3d1d06`; source locators in §§2,4,5. Prior Implementation Reconciliation Reports v0.1/v0.2 and C-14 inspection record. Go v1 repository https://github.com/0x3639/go-zenon-v1 ; archive is evidence, mutable repository is not substitute for pin.
- [M1] Momentum-Mahi https://github.com/0x3639/zenon-consensus-upgrade/blob/main/website/docs/specification/virtual-momentum-projection.md and https://github.com/0x3639/zenon-consensus-upgrade/blob/main/website/docs/specification/uncertified-meta-dag.md ; prior inspection of proposal, not deployed consensus. Exact commit and WitnessRoot primary source outstanding.
- [Z1] ZeroSync repository https://github.com/ZeroSync/ZeroSync (README accessed, early-stage warning and Utreexo dependency); [Z2] roadmap https://github.com/ZeroSync/ZeroSync/blob/main/docs/roadmap.md (indexed roadmap consulted); research site https://zerosync.org/ . No theorem-level or full proof-code audit in this draft; do not reuse prototype performance or soundness as Zenon results.
- [V1] Vantage: Availability-Graded Broadcast for Signature-Free BFT, https://arxiv.org/abs/2608.16504v2 ; DOI https://doi.org/10.48550/arXiv.2608.16504 . Metadata reported by first hostile reviewer: Nikita Polyanskii, IOTA Foundation, 2026-08-17 / revised 2026-08-30, 65 pages. Primary endpoint unavailable in v0.2 retrieval; theorem and metadata independent verification remain OPEN. No performance claims adopted.
- [H1] 0x3639, community hotfix report, 2026-09-30: https://forum.hypercore.one/t/go-zenon-v0-0-9-hotfix-momentum-stall-fix-81-community-spork-renewal-101/943 ; v0.2 web retrieval corroborates historical signature-variant issue, not a code-level PR audit. Exact historical client/patch vectors are S0 obligations.
- [R1] First hostile review supplied by Neon in conversation, 2026-12-03; B1–B5, M1–M5, N1–N2, G1–G4. Reviewer inspected document baselines and reported external metadata verification, but not the Go source bodies. Dispositions below.

<a id="rfc-05-section-14"></a>

### 14. Second hostile-review charter (historical) and epistemic status

Ask Neon to verify closure of the first review and falsify the specification using the five locked baselines, the exact source pins and their actual call paths, not merely agree with the roadmap. Prioritize completeness counterexamples, long-range and first-contact trust, non-circular certificate statements, exact wire parity, authenticated snapshot/import closure, DA release circularity and capacity, historical authorization and proof completeness, checkpoint freshness and prover economics, PQ transition and transferable checkpoint semantics, and quantitative bootstrap/write budget. Use B/M/N/G identifiers and identify exact violated invariant and proposed repair. Distinguish source inspection from supplied records; no claim to have read source bodies if only manifests are available. Do not count already explicitly gated experiments as design defects merely because unexecuted; challenge whether the gate could actually falsify the mechanism. Accept, revise or reject at research level only.

**Epistemic status:** StateRoot scope, v3 tag and spork-aware verifier observations are static inspections of the pinned DS branch. Go v1 account/Momentum hash and selected validation read paths are static inspections of the supplied archive. The broader matrix is incomplete until S0. Momentum-Mahi proposal evidence is from the previous retrieval, not proof of implementation. The trust models, logical schema, dependency-closure condition, snapshot/import procedure, proof statement, recovery protocol, cadence/cost sensitivities and experimental gates are research proposals. No theorem, executable proof, importer, snapshot protocol, network test or physical benchmark was completed. Primary WitnessRoot and Vantage details remain open. v0.2 reopens the local Go v1 acknowledgment and Receive verifier paths (799–856, 940–978), checks the locked RFC-02 section references, and incorporates the review and analytical sensitivities. No independent new full transitive code or theorem audit is claimed. No locked document was edited, no developer repo was modified, no implementation branch/spork was selected, and no maintainer endorsement is implied.


<a id="rfc-05-section-15"></a>

### 15. First hostile-review disposition (v0.1 → v0.2)

| ID | Disposition and location | Remaining qualification |
|---|---|---|
| B1 | Split static and live readiness S11a/b; explicit catch-up arithmetic and delta candidate (§10.2) | 5,333.33 is the minimum capacity implied by rho<=0.75, not measured maximum; report total against original target |
| B2 | Mandatory same-object semantic equivalence R-EQ-A/B before DA release (§6.3/S07) | Encoding/authority/proof composition and physical costs open |
| B3 | H0 compatibility retention vs H1 bounded age/H2 historical witnesses (§7.1/S09) | No age rule selected; quantify actual historical read set and capacity |
| B4 | Exact signature-variant/patch constraint (§8.2/S04); cost/profile advancement rule (§8.3/S13) | Historical rule audit, numeric candidate budgets and measured proof costs required |
| B5 | Independent first-contact trust anchor, uncontested eclipse, fail closed (§3.1/S03) | Checkpoint refresh/authority and Bitcoin selection proof not selected |
| M1 | Monotonic non-reused version semantics (§5.1/S02) | Maintainer coordination and exact header vectors open |
| M2 | Canonical range-complete chunks, verify before staging, bounded retry (§6.1–6.2/S05) | Select proof and chunk/aggregate bounds before testing |
| M3 | Non-voting quarantine until authenticated safety restoration or proven epoch/key handoff (§6.2/S06) | Selected consensus transition proof required |
| M4 | Pending claim retention independent of witness pruning (§4.2/5.2/S09) | Full transitive exception audit required |
| M5 | Bounded publicly unverified tail, checkpoint-gated recovery (§9.1/S16) | Candidate checkpoint interval and transferability proof open |
| N1 | Vantage v2 metadata attributed to reviewer (§2.1/13) | Primary retrieval failed independently; do not treat as verified theorem |
| N2 | RFC-02 §6.2 is primary certificate bandwidth; §8.3 Q overhead; both correct roles (§9.1) | Verified exact locked text and hash |
| G1 | Final-chunk poisoning and bounded retries (S05) | Not executed |
| G2 | Available-garbage substitution (S07) | Not executed |
| G3 | Static vs moving live convergence (S11a/b) | Not executed |
| G4 | Uncontested eclipsed forged history (S03) | Not executed |

The requested closure review was supplied by Neon on 2026-12-03. Decision: APPROVED WITH MINOR NOTES; no third review required. The reviewer accepted closure of B1–B5, M1–M5 and the first-review precision/gate amendments at research-specification level. Independent inspection of individual Go source bodies was not performed by the reviewer; the review relies on prior source records for those observations. Vantage and ZeroSync metadata verification is reviewer-reported. Do not conflate static readiness and live convergence, certified availability and semantic equivalence, or proof-valid history and canonical history. No new protocol choice is authorized.

<a id="rfc-05-section-16"></a>

### 16. Final closure and promotion (v0.2 → v1.0)

| Final closure ID | Disposition | Location / evidence required |
|---|---|---|
| N1 (closure) | Explicit gate mapping; the four G identifiers are refinements, not standalone gate rows. | §11.2 and mapping below; S01 remains the state-closure audit, not the available-garbage test. |
| N2 (closure) | R-EQ-A uses authenticated active execution-authority weight, with quorum intersection under the selected protocol; report reference-device construction and verification costs. | §6.3, S07; active weight, exact authority snapshot, duplicate/epoch/threshold vectors and Pi 5 resource measurements remain unexecuted. |

| First-review refinement | Existing gate | Required falsifier |
|---|---|---|
| G1 | S05 | Final-chunk single-byte poisoning; verify before staging and bound retries without a full redownload. |
| G2 | S07 | Available, correctly coded garbage that fails semantic equivalence must never authorize old-credit release. |
| G3 | S11a / S11b (within S11) | Measure static checkpoint readiness separately from live-tip convergence and authenticated delta alternatives. |
| G4 | S03 | An uncontested eclipsed long-range fork must be rejected against an independently authenticated trust base, or the node must fail closed. |

**Promotion decision:** RFC-05 v1.0 is frozen as the sixth reviewed research baseline alongside RFC-00–RFC-04 v1.0. All S01–S18 gates (including the S11a/b measurements), proof obligations, source audits and candidate-specific decisions remain outstanding. The earlier drafts and five prior baselines are retained unchanged. This is research-baseline closure, not implementation approval, formal verification, or maintainer endorsement. The implementation reconciliation report remains a separate v0.2 static record; C-14 and C-15 are subsequent records carried in the locked RFCs, not retroactive modifications to that report.

[Return to contents](#contents)

---

<a id="implementation-reconciliation"></a>

## Appendix A — NoM Meta-DAG — Implementation Reconciliation Report

**Version:** 0.2 — targeted static source reconciliation and follow-up dispositions  
**Research attribution:** TminusZ  
**Date:** 2026-12-03  
**Source:** supplied `go-zenon-v1-main.zip`, ZIP comment `124b4ced598e39431c4238c963b331a33f3d1d06`.  
**Status:** Independent, non-authoritative research. RFC-00, RFC-01 and RFC-02 locked research baselines remain unchanged. No protocol selection, implementation changes, build, test execution, physical Pi measurements, or independent cross-branch verification performed.

Evidence labels: INSPECTED_CODE = directly read source; DERIVED_ANALYTICAL = arithmetic or logical consequence with stated assumptions; OPEN = not demonstrated. Source locators are relative to archive root. This is not an exhaustive security audit.

<a id="implementation-reconciliation-section-1"></a>

### 1. Serialization and upgrade coordination (C-01, C-03)

- INSPECTED_CODE: `internal/nom/momentum.go:129–170` hashes version, chain identifier, previous hash, height, timestamp, Data hash, Content hash, ChangesHash, plus next Fusion and Work prices for all versions >=2. The respective preimages are 160 and 176 bytes. There is no separate StateRoot, WitnessRoot or QC field in the current structure. Protobuf tags 1–13 are documented at 169–170; unknown fields are skipped at 377–383. `internal/codec/proto/wire.go:237–243` provides the skipping primitive. RLP decoding rejects trailing bytes at `momentum.go:436–445`; protobuf skipping does not establish RLP compatibility.
- INSPECTED_CODE: `internal/common/params.go:232–233` defaults MomentumVersionV1=1 and V2=2. `internal/vm/verifier/momentum.go:188–198` selects one or the other according to Dynamic Plasma, rejecting other versions. `internal/consensus/engine/seam.go:25` reserves v3. A version constant does not implement canonical v3 acceptance.
- INSPECTED_CODE: `internal/node/node.go:393–409` initializes the switcher with legacy DPoS and `types.ZeroHash` as the consensus spork ID. `switcher.go:325–342` returns legacy for zero ID; configured active spork without registered v2 fails closed. Current startup is not an active BFT upgrade.
- DERIVED_ANALYTICAL: adding orthogonal unknown protobuf fields does not automatically bind them to the canonical hash. A coordinated envelope needs explicit serialization, hash/domain separation, version validation, consensus authority verification, upgrade and backward compatibility rules. QC signatures must authenticate a well-defined statement without a circular dependency on the QC itself.
- OPEN: compare actual DigitalSloth 56ce2c3 serialization and WitnessRoot proposal; no demonstrated three-way schema collision. Do not preselect a unified header or alter locked baselines.

<a id="implementation-reconciliation-section-2"></a>

### 2. Consensus engine and finality (C-02, C-04)

- INSPECTED_CODE: `internal/consensus/engine/seam.go:85–145` separates seal verification, reorg depth and epoch statistics. The generic engine lifecycle does not itself require a Narwhal worker/primary split. Supporting VertexHeader, Certificate, OrderedSubDag, OrderingFinalizer and SubDagSynthesizer contracts use Narwhal/Tusk concepts; generality across alternative protocols remains an integration question. EpochTicker and reward accounting semantics must be checked too.
- INSPECTED_CODE: `switcher.go:95–114` returns the committed frontier as finalized when the configured spork is enforced; otherwise delegates legacy finality. `switcher.go:250–257` installs the finality hook. `internal/chain/momentum_pool.go:360–389` advances the watermark, with commit call sites at 871 and 1073. `internal/storage/versioned.go:723–740` uses a monotonic atomic height; rollback checks at 1298–1299 and 1579–1580. This is real local enforcement, not just an interface.
- INSPECTED_CODE: `switcher.go:348–381` dispatches seal verification by height and reorg depth by frontier; with a registered upgraded engine it delegates reorg depth to that engine. `internal/node/node.go:462,502` passes the switcher as SealVerifier; `internal/protocol/manager.go:284–304` passes it to pipeline and reorg setup. `internal/protocol/pipeline/pipeline.go:1240–1258,1551–1561` sends the verifier into MomentumVM execution. `internal/vm/verifier/momentum.go:553` calls VerifySeal. `internal/p2p/switcher/switcher.go:266–357` has a separate libp2p cutover watcher, not evidence of a deployed DAG engine.
- OPEN: network-wide authenticated transition checkpoint, competing pre-cutover forks, epoch-zero authority, durable/reconstructed watermark under crash, ordering versus executed Send/Receive finality, staged/spork-index branch consistency and all mutation paths. Local rollback guards alone do not prove safe network-wide activation. Test activation, competing tips, restart, missing engine, and independently ordered but not yet executed payloads.

<a id="implementation-reconciliation-section-3"></a>

### 3. Resource controls (C-05–C-07)

<a id="implementation-reconciliation-section-3-1"></a>

#### 3.1 Existing peer protection

INSPECTED_CODE: `internal/protocol/budget.go:12–31,71–80,183–220`:

| Metric | Default |
|---|---:|
| Lookup rate / burst | 8192/s / 32768 |
| Lookup miss cost | 8 total (7 extra) |
| Reply bytes rate / burst | 16 MiB/s / 64 MiB |
| Default maximum debt | One corresponding burst |
| Real-clock pacing limit | 4 seconds |

`manager.go:494–524` caches budgets across reconnects, bounded to 2048 identities (`manager.go:27–28`). `manager.go:859–889` deduplicates GetBlocks hashes, admits/pace-charges before lookup, builds response, settles miss and reply-byte costs, and quarantines on budget exhaustion. Similar paths occur at 822–840 and 942–960. Reply cost is settled after constructing the response, not an advance global byte reservation.

`quarantine.go:20–29,78–81,135–148,194–235` sets 1-hour TTL, 1024 peer entries, 64 entries per IPv4 /16 or IPv6 /48; rejected candidates 4096, embedded receive cache 128 entries / 64 KiB, far-ack gap 360 and deferred cooldown 30s. These are node-local, not global DA obligations.

DERIVED_ANALYTICAL: 16 MiB/s = 134.217728 decimal Mbps per peer, 5.37 times the entire 25 Mbps research uplink. Per-peer burst 64 MiB = 536.87 Mbit. Not a measured network load or a defect in the Phase 0 implementation. RFC-03 needs aggregate egress shaping and separate control/recovery floors across all protocols, including pre-authentication and response-construction costs. Preserve existing defenses; do not rewrite them by default.

<a id="implementation-reconciliation-section-3-2"></a>

#### 3.2 Memory and storage

INSPECTED_CODE: `internal/node/config.go:34–48`, `internal/node/node.go:688–739`, `internal/storage/pebble/config.go:12–40,59–71,148–179`, `internal/storage/pebble/cache.go:10–11`, `internal/storage/hotcache.go:9–10,129–147,187–190,275–329`.

| Setting | Library | Node primary / aux |
|---|---:|---:|
| Shared Pebble cache | 512 MiB | 160 MiB shared |
| Hot state cache | 128 MiB | 32 MiB |
| Memtable | 64 MiB | 32 MiB / 4 MiB |
| Stop-writes memtable threshold | 4 | 3 / 2 |
| Max open files | 2048 | 1024 / 128 |
| L0 compaction threshold / stop writes | 4 / 24 | inherited |
| Bloom bits/key | 10 | inherited |
| Compaction concurrency | clamp(NumCPU/2,2,8) | 2 for 4 visible cores |

Node sizing overrides library defaults. HotStateCache uses 256 shards and second-chance clock eviction, with approximate key+value+64B entry accounting (not exact RSS). Value copies precede retention checks. Memtable thresholds are configured controls, not guaranteed total physical allocations. Measure aggregate RSS, cgroup memory, page cache, kernel, compaction and allocator headroom together; distinguish physical budget from deterministic canonical validity. SSD wear remains an independent measurement requirement.

<a id="implementation-reconciliation-section-3-3"></a>

#### 3.3 Existing deterministic Dynamic Plasma

INSPECTED_CODE: `internal/pow/dynamic_plasma.go:13–29,233–297`: max base Plasma 4.2M default (210k–2.1B allowed), separate Fusion and PoW utilization targets of 1.05M each, floor price 1000, denominator 20, max price change 10% default. Integer floor division and explicit clamp:

```
n1 = floor((used - target)*price/target)
delta = floor(n1/denominator)
p1 = price + delta
next = max(1000, min(max(p1, floor(price*(100-maxPct)/100)), floor(price*(100+maxPct)/100)))
```

At target utilization the price is unchanged. At 200% utilization, from price 1000, default adjustment gives 1050; at 400% it is capped at 1100. `internal/pillar/selector.go:883–884` computes prices for candidates; `internal/vm/verifier/momentum.go:374–445` independently recomputes canonical base Plasma and the prices, checks content protobuf byte cap, contract count and total base Plasma. `internal/common/params.go:296` defaults the content cap to 8,388,608 bytes. This is already deterministic, adaptive and consensus-critical. RFC-03 should use it as the control experiment, not claim to invent adaptive Plasma.

OPEN: availability credits including expiry race, permanent state budget, independently bounded control retention, priority isolation, aggregate ingress/egress, stable multidimensional delayed feedback, and cross-client safety under asymmetric resource pressure. G8 endurance remains unmeasured.

<a id="implementation-reconciliation-section-4"></a>

### 4. Execution and pipeline (C-08)

INSPECTED_CODE: `internal/protocol/pipeline/pipeline.go:50–53,715–734` defaults 256 momentums per chunk, GOMAXPROCS preverify workers, eight prefetch workers (clamped 4–8). `executeSingleWriterDirect:1200–1287` takes insertion lock, executes each Momentum and commits. `executeCoalescedChunk:1294–1606` holds insertion lock, stages historical patches, loads parent state, calls ApplyMomentum at 1558, checks unknown sporks, stages owned patch at 1582 and flushes at spork boundaries. This is pipelined historical sync, not demonstrated parallel canonical execution.

`internal/vm/supervisor/momentum_vm.go:69–145` validates against parent and creates pooled momentum overlay. Lines 146–226 process blocks sequentially in content order, read immutable parent global state with earlier same-address overlays, call Supervisor.ApplyBlock, build account patches and commit into momentum overlay, update mailboxes and confirmations. ContractSend blocks are copied there; embedded descendant handling belongs to contract receive execution. Lines 229–242 compute and compare canonical ChangesHash. `internal/vm/supervisor/supervisor.go:117–192` routes normal user execution through EnoughPlasma and ApplySend/Receive; `vm.go:104–175,306–367,494–518,532–733` covers resource check, transfers, receive and embedded receive execution. `internal/storage/overlay.go:106,149,258,358–414` provides overlay reads/writes and canonical changes; `patch.go:423–446` hashes serialized ordered patches using SHA3 streaming.

Crucial distinction: same-address overlays allow independent account evaluations to be investigated, but parent-state semantics, cross-account mailboxes, descendants, global changes and canonical patch ordering still require proof of equivalence. Parallelism must not change legal Send/Receive causality. Avoid designing a generic speculative executor unless baseline measurements justify it.

`spec/01-PERFORMANCE-FORENSICS.md` and `website/docs/developers/go-zenon-v1-vs-zenon-rs-architecture.md` report engineering improvements and historical sync comparisons. Those are source-reported observations, not independently reproduced measurements or full-load Pi throughput.

<a id="implementation-reconciliation-section-4-1"></a>

#### 4.1 First physical experiment, before RFC-04 design

Baseline unmodified consensus-compatible node; separate historical replay, isolated native VM workload, and live full-pipeline test. Populate 10M accounts; report exact fixture, cache temperature, payload composition, both account-block and complete-payment counts, valid contract workloads, hot-account and cross-account contention. Profile actual costs of ABI decoding, EnoughPlasma, overlay reads, storedAccountPatch, ApplyAccountBlockCommit, Changes/PatchHash, Pebble WAL/flush/compaction, concurrent cryptographic verification, and network I/O. Instrument CPU profiles, allocations, queue depth, latency percentiles, RSS/total memory, SMART host writes, and power. Include deferred compaction and crash recovery.

DERIVED_ANALYTICAL: for 1000-block waves arriving every 250ms (4000 blocks/s), a strictly sequential stage needs mean <=187.5ms for rho<=0.75. At 2000 blocks/s, the same wave arrives every 500ms and corresponding ceiling is 375ms. These are design sensitivities, not benchmark results. Existing default 4.2M Plasma / 21000 = 200 minimum-base user blocks per Momentum (`internal/pow/plasma.go:13,269–284`), so high-load VM tests must explicitly use synthetic/research parameters, not represent current protocol throughput. No physical Pi available in this audit.

<a id="implementation-reconciliation-section-5"></a>

### 5. Dispositions and next steps

1. RFC-00/01/02 remain frozen; append this report to eventual master collection. RFC-03 should credit actual Go v1 controls and retain the unresolved B7–B10, M6–M12 and G12–G19 obligations from second review. No promotion yet. The referenced review is now recorded in `NoM_Meta_DAG_RFC-03_v0.2_Second_Hostile_Review_tminusz.md` (disposition summary of the actual conversation review).
2. Audit future engine interfaces and cross-branch Momentum serialization once external source is available. Verify consensus spork activation semantics at all canonical paths; no deployment or conflict asserted.
3. Run measured single-writer baseline before choosing parallel execution. Separate DigitalSloth StateRoot overhead using pinned source when available.
4. External consensus-upgrade and BTC bridge site content, complete DigitalSloth branch comparison, zenon-rs cross-client audit, physical Pi benchmarks, and independently reproduced test results remain outside this pass.


<a id="implementation-reconciliation-section-6"></a>

### 6. Follow-up reconciliation (C-09–C-13)

#### C-09 — Price arithmetic and cadence

INSPECTED_CODE: `internal/pow/dynamic_plasma.go:214–230,233–297` explicitly implements Euclidean FloorDiv, including two negative-magnitude ceiling helpers and their use in the step-down path. Ordinary signed division would be wrong. `internal/pow/pow_test.go:776–844` includes exact negative step-down vectors (2000, used 1049999, target 1050000 -> 1999; used 999, target 1000 -> 1999; used 989, target 1000 -> 1998). `internal/pow/phase2_regression_test.go:132–137,203–221` defines an independent big-integer differential test over 10,000 random tuples. Test definitions inspected, not run. Cross-client parity remains open.

DERIVED_ANALYTICAL: default denominator 20 and maximum adjustment 10% give approximately -5% at zero utilization and +10% at sufficiently high utilization; rounding and the minimum price floor qualify this asymmetry. Ideal +10% per-update compounding: 1.1^6=1.771561 per minute at 10 seconds; 1.1^240=8,594,971,441 at 250ms. This is not a prediction: ignores price saturation, utilization changes and integer rounding. RFC-03 M2/M10 must compare cadence-normalized or checkpoint-based updates against the actual existing controller; account for changed capacity targets as well as update rate. Do not select parameters before feedback stability experiments.

#### C-10 — Native Receive evaluation is parent-pinned

INSPECTED_CODE: `internal/vm/supervisor/momentum_vm.go:110–120,157–187,647–659` pins global state to the parent, with only the executing address's account prefix redirected to its staging overlay. `internal/vm/verifier/account_block.go:143–157,252–266` supplies the pinned context; `:939–977` resolves the Receive's originating Send and requires its confirmation height <= acknowledged Momentum height. `internal/vm/supervisor/supervisor.go:151–192` explicitly uses opts.MomentumStore for VM reads; `vm.go:494–518` resolves the Send from that store. `internal/chain/momentum_store.go:614–620` uses the account-header index to locate the block. Thus an ordinary Receive cannot consume a Send newly included in that same Momentum. No speculative same-wave cross-account Receive dependency is necessary for this inspected semantic path.

INSPECTED_CODE: `momentum_store.go:1435–1509` and `internal/chain/mailbox.go:191–269` implement ordered mailbox, confirmation, balance mirror, and contract FIFO writes; `vm.go:123–172` accounts for rolling Plasma per address; `supervisor_test.go:1403–1435` defines same-Momentum Plasma overspend regression. Historical receiver-mismatch exception exists in `account_block.go:961–967`; preserve historical compatibility, not a blanket conflict-free claim. Canonical commit remains ordered, and contracts/descendants require their own dependency audit. `momentum_vm.go:229–242` hashes resulting patch. Candidate: parallel per-address evaluation, sequential same-address chains and deterministic content-ordered commit; baseline first. Prove equivalence for all valid/invalid cases, including error classification, historical exceptions, shared caches and thread safety. No parallel VM implemented or measured.

#### C-11 — Response construction before byte settlement

INSPECTED_CODE: `internal/protocol/manager.go:859–889` reserves lookup cost before work but settles reply bytes after construction. `internal/protocol/wire.go:35–40,605–650` caps requests at 256 hashes, responses at 128 blocks, checks 2 MiB soft limit after append, and checks 10 MiB wire limit after encoding a candidate, before append. Final RLP wrapping can allocate additional memory. 64 MiB is token-bucket burst, not per-response allocation. Hypothetical 16 concurrently retained 10 MiB responses = 160 MiB payloads, excluding transient objects and buffers. Not a measured attack or proved exploit. Audit global concurrency, maximum temporary encoding/decoded-body sizes, and existing transport caps; evaluate aggregate reservations before work, streaming and isolated recovery capacity. Preserve local peer controls.

#### C-12 — Cache-sensitive baseline protocol

INSPECTED_CODE: `internal/node/config.go:34–38,172–173,488` provides 160 MiB shared Pebble plus 32 MiB hot-state defaults and configurable SharedCacheBytes/HotCacheBytes. Benchmark stock defaults, then tuned cache within measured whole-system memory limits, plus isolated warm-cache VM and cold-cache full pipeline. Hold fixture, workload, client revision and protocol parameters constant. Record cache hit rates, actual data footprint, NVMe random reads/latency, CPU profiles, patch merge, compaction and power. The proposed 4–8% working-set coverage is unmeasured; cache bytes do not translate directly to key coverage. The total DB/overlay budget includes overlays, not just caches. No physical Pi benchmark performed.

#### C-13 — Header coordination disposition

Reaffirms C-01/C-03: inspected RLP strictness, Protobuf unknown-field skipping and v1/v2 canonical acceptance require explicit authenticated serialization and activation changes for new roots. Audit non-circular QC signing statement, domain separation, exact field tags, hash preimage, transport and transition against both developer branches before recommending an envelope. No actual cross-branch collision established. DigitalSloth 56ce2c3 source and external consensus/bridge docs remain unavailable to this pass.

<a id="implementation-reconciliation-section-7"></a>

### 7. Review provenance and remaining blockers

The second hostile review record is exported separately and resolves all IDs in §5. RFC-03 v0.2 remains unpromoted. The local Go toolchain is 1.23.2; the archive declares Go 1.26.0. No full repository test was executed. No locked baseline was modified. The full RFC-02 v1.0 consolidation requires its complete predecessor text, which is not in this working directory. The original RFC-03 v0.2 remains in the conversation. The new report is a static source/analytical addendum, not an implementation approval or experimental result.

[Return to contents](#contents)

---

<a id="reference-map"></a>

## Appendix B — Consolidated reference map

This index directs readers to the complete reference descriptions, source locators and evidence qualifications already recorded in the six baselines. It is not a new literature review. References with unresolved pins, unavailable full texts or reviewer-reported observations retain those limitations. Use the original local citation identifiers when reviewing a specific RFC.

| Evidence area | Original reference registers and source discussion |
|---|---|
| Historical architecture and Kaine's community statements | [RFC-00 §9](#rfc-00-section-9), [RFC-00 §12](#rfc-00-section-12), [RFC-01 §2](#rfc-01-section-2), [RFC-02 §2](#rfc-02-section-2) |
| Consensus literature: Narwhal–Tusk, Bluestreak, Autobahn, Lifefin, Dugong and related candidates | [RFC-00 §12](#rfc-00-section-12), [RFC-01 §2](#rfc-01-section-2), [RFC-01 §4](#rfc-01-section-4), [RFC-03 §4](#rfc-03-section-4) |
| Availability research: AVID-M, eAVID, ZODA, VID-ST and PoA | [RFC-02 §2](#rfc-02-section-2), [RFC-02 §4](#rfc-02-section-4), [RFC-02 §11](#rfc-02-section-11) |
| Go v1 implementation, peer limits, Plasma controller, execution and storage | [Appendix A](#implementation-reconciliation), [RFC-03 §2](#rfc-03-section-2), [RFC-04 §3](#rfc-04-section-3), [RFC-04 §12](#rfc-04-section-12) |
| DigitalSloth's pinned StateRoot and state-tree prebuild work | [RFC-00 §8](#rfc-00-section-8), [RFC-00 §12](#rfc-00-section-12), [RFC-05 §2](#rfc-05-section-2), [RFC-05 §4](#rfc-05-section-4), [RFC-05 §13](#rfc-05-section-13) |
| Momentum-Mahi proposal and header coordination | [RFC-04 §3](#rfc-04-section-3), [RFC-05 §5](#rfc-05-section-5), [RFC-05 §13](#rfc-05-section-13) |
| Succinct historical verification, ZeroSync, Vantage and PQ assumptions | [RFC-05 §8](#rfc-05-section-8), [RFC-05 §9](#rfc-05-section-9), [RFC-05 §13](#rfc-05-section-13) |
| Historical signature-variant and ChangesHash issue | [RFC-00 §12](#rfc-00-section-12), [RFC-05 §8](#rfc-05-section-8), [RFC-05 §13](#rfc-05-section-13) |

### Implementation reconciliation continuity

- C-01–C-13: original static reconciliation and follow-up dispositions in [Appendix A](#implementation-reconciliation).
- C-14: acknowledged/parent-pinned Plasma eligibility and execution observations in [RFC-03 §2](#rfc-03-section-2) and [RFC-04 §3](#rfc-04-section-3).
- C-15: distinct header-version and commitment coordination obligations in [RFC-05 §5](#rfc-05-section-5). This is a non-normative coordination finding, not evidence of an actual deployed collision.

<a id="source-integrity"></a>

## Appendix C — Source integrity and editorial provenance

The hashes below identify the complete standalone source files (UTF-8 bytes). They were recalculated from the local files and matched against the previously assembled master collection. Every standalone file was also verified to occur byte-for-byte in that earlier collection. This publication edition changes heading depth, inserts navigation anchors and adds editorial front matter and reference navigation; its rendered chapter bytes are therefore not identical to the standalone hashes. No technical paragraphs, formulae, tables or review records were removed or rewritten. The original files and the earlier master assembly remain unchanged. The source hashes are not signatures, Git tags or maintainer attestations.

| Source file | SHA-256 |
|---|---|
| `NoM_Meta_DAG_RFC-00_v1.0_tminusz.md` | `6c767187a45fa4128a407e2e0a5c9485114c7b89aca46b97293dbce1d649e5a9` |
| `NoM_Meta_DAG_RFC-01_v1.0_tminusz.md` | `5cfdc3a283ce464b023ea8392167359e064e4bc171f143d0185562dddbac8778` |
| `NoM_Meta_DAG_RFC-02_v1.0_tminusz.md` | `3cbb54eee7d676db3b205740e504e01247ff6bdfe51f338ba248c90abb76468e` |
| `NoM_Meta_DAG_RFC-03_v1.0_tminusz.md` | `afae350d63db3fa40a17bb55860a8130303634b87e9eff6871a1a2e32390d1f5` |
| `NoM_Meta_DAG_RFC-04_v1.0_tminusz.md` | `09d05693cbd207763d67e3410a5315d96783b526ac1092bb21fe799bd2262fda` |
| `NoM_Meta_DAG_RFC-05_v1.0_tminusz.md` | `d71443b7a263a488bf71f65bea7d3f0a0cfa08fe59ee290821a5ffb00928dd52` |
| `NoM_Implementation_Reconciliation_Report_v0.2_tminusz.md` | `f1c977d09f0df2c91a505028d889a866ecef1c9c34cbba239d836a3c6986a30d` |

### Editorial scope

The six RFCs retain their v1.0 research-baseline designations. The implementation reconciliation report retains v0.2. The new title and introductory synthesis do not constitute a technical revision or a change in authority. All evidence classifications, unresolved findings, assumptions, experiment prerequisites and cross-RFC decision gates remain in force as research obligations. Any subsequent technical change should be recorded as an explicit revision or erratum.

[Return to contents](#contents)
