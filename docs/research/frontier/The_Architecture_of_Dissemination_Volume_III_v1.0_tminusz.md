# The Architecture of Dissemination — Volume III
## Sentinel Data Plane: Architectural Selection and Recommendation
**Author:** TminusZ | **Master version:** 1.0-RC1 | **Evidence cutoff:** 2026-12-03

**Status:** Six independently hostile-reviewed papers accepted and locked at research level. Master RC1 is submitted for final integrated hostile review; it is not yet master v1.0. No protocol or deployment is qualified. All physical, weighted-composition and consumer conformance gates retain their original outstanding status.

## Editorial synthesis and reading guide

The preferred engineering program starts with Q1: optimized existing Momentum, independent Narwhal-inspired authenticated transport, direct fallback and content-addressed archives with full native replay. Q2 (corrected compact Mysticeti) is the first ordering experiment, with Q3 (source-native Starfish/Starfish Speed) the primary integrated rival; Bluestreak and Autobahn remain challengers. R6 low-complexity 2D AVID is the preferred coded archival experiment, with R5 RedStuff as the operational alternative. H1/H0 precede optional H2/H3 selective retrieval. Balanced MiniCast remains an independent broadcast experiment. None is a proved composition. Retention, custody and consensus changes require separate proofs, activation and maintainer authority. If no complete profile passes all gates, record NO QUALIFIED CONFIGURATION.

The six chapters below are embedded verbatim from frozen Markdown sources, with explicit chapter delimiters. References to numbered sections, appendices and bracket-numbered sources are local to the named paper unless stated otherwise; III-01–III-06 identify these six chapters. No citation or code renumbering is performed, so standalone paper references and executable harnesses remain intact. Earlier chapter statuses describe their original review disposition, not the master review status. The master-level crosswalk and review charter at the end are editorial additions only.

### Table of contents

1. The Architecture of Dissemination
2. The Economics of Weighted Broadcast
3. Encoded Dissemination
4. Self-Healing Custody
5. Independent Verification and Historical Replay
6. Sentinel Architectural Selection and Recommendation


---

<!-- BEGIN FROZEN PAPER 01: 01_The_Architecture_of_Dissemination_LOCKED_v1.0_tminusz.md; SHA-256 20d8ba57ee4c6cb30e5493c8d52cd923f9126606d6f7a1c7aa94f3ae948ad9eb -->

# The Architecture of Dissemination
## Volume III — Paper 01: The Sentinel–Consensus Boundary
**Author:** TminusZ | **Version:** 1.0 | **Evidence cutoff:** 2026-12-03

**Status:** Research accepted with minor revisions incorporated (independent verdict supplied December 3, 2026); locked at v1.0. Analytical screen executed; no new protocol qualified, no implementation approved, no production changes. Companion to Architectural Renaissance, DAG Engineering Volume I and Architectural Discrimination Volume II. This paper starts the data-plane investigation, not a reopening of the locked consensus volume.

## Abstract

Zenon's account-chain architecture separates transaction authorship from canonical ordering. An independently operated Sentinel tier may further separate distribution and custody from voting, but moving traffic to another role does not eliminate the work or transfer the security guarantee automatically. We define the minimal interface between the two roles, distinguish transport from reliable broadcast, availability and retention, and construct a falsifiable candidate screen using the inherited workload and weighted committees. Recent work on encoded cordial dissemination, bandwidth-balanced stake-weighted broadcast and sparse DAGs gives concrete alternative configurations; it does not establish that independently bonded Sentinels can replace voting-node custody. The immediate objective is to determine whether a simpler, common transport substrate can serve the required consensus controls, and which protocols need specialized availability adapters or an integrated proof. We also introduce a new comparative research lead, Dugong, without selecting its consensus rules.

## 1. Inherited boundary and non-goals

Normative research baseline for this draft: *Architectural Discrimination v1.0*, SHA-256 `fc8cf78d7ebc8a211b2ac5e593d166bcc7e4cd3414052c8d6e7ef40be7fb8ccc`, inspected locally, especially §2.4, Chapter 5 and Chapter 6. Inherit D0–D3, DII01–06, ZC-01–10, the RFC-01 §9.1 escalation restriction, and WP0–WP7. Do not change any accepted baseline, even when a new candidate appears promising. Full prior RFC/Volume I text, private Zeno/ZVM artifacts and contemporary chain source snapshots were not newly audited in this draft; WP0 must obtain and freeze them.

The working invariant remains: consensus orders, executors compute, settlement anchors. Neither a Sentinel nor an execution service may become an exclusive sequencer. Pillars must retain the ability to validate required native input. Zeno and ZVM must reconstruct canonical inputs, context, assignments and history independently; new public Momentum cadence or EVM timestamp mapping requires a versioned, approved migration. No claims of finality at mere relay receipt or sampling success. No new token economics, collateral changes, hybrid protocol authorization or imposed external VM execution.

## 2. Define the service before selecting the algorithm

There are four distinct guarantees:

| Layer | Guarantee | Does not establish |
|---|---|---|
| T — Transport | Authenticated bytes reach intended destinations, with bounded retry under declared service conditions | Agreement on a single value or irrevocable retention |
| B — Broadcast | Protocol-specific consistency/agreement, validity and termination in its fault/timing model | A perpetual archive or independent execution |
| A — Availability | Committed bytes are recoverable under explicit holder, encoding and time assumptions | Canonicality or execution validity |
| R — Retention | Committed historical bytes or explicitly approved equivalent evidence remain accessible for a defined horizon, including handoff and repair | Correct sequencing of inputs |

T can be common infrastructure. B/A may be inseparable from a particular ordering proof. R can be investigated against a common committed stream, but must satisfy each consumer's recovery rights. An application-facing digest should not be mistaken for a universal data availability certificate. A receipt for storage and a proof of valid codeword encoding are different things. DAS is not a replacement for full data required for native state transitions.

### 2.1 Proposed research interface (not an activated wire format)

- `reserve(object_id, domain, byte_budget, maxCertifyOrder, admission_context)` — acquire a bounded reservation before accepting or writing payloads; bind a unique `reservation_id`, canonical expiry and authority context; reject over-budget, stale or conflicting requests. Enforce `B_reserved + B_certified <= W_avail` atomically, including in-flight objects and recovery overhead under the applicable budget.
- `release(reservation_id, canonical_release_evidence)` — idempotent, authorized credit return only under the inherited expiry/recoverable-replacement rules; certification transfers reserved bytes into certified accounting without double credit. Uncertified expired dispersals can be released only after the canonical expiry condition is proven; certified bytes remain charged until authorized recoverable replacement/release. A local timer, missing response or stalled execution is not canonical expiry. Retain the reservation/expiry tombstone for replay protection according to the inherited policy.
- `submit(bytes, domain, admission_context)` — authenticates, rate-limits, and admits or returns an explicit failure; no ordering authority.
- `disperse(object_id, codec_id, epoch, bytes)` — returns transport/custody evidence, not consensus finality.
- `verify_evidence(evidence, object_id, codec_id, epoch, policy_id)` — checks protocol-specific signer set, codeword binding, fragment assignment and applicable rules. A successfully verified receipt must not be stronger than its theorem.
- `retrieve(object_id, authenticated_context, deadline_policy)` — requests full canonical bytes or reconstructible fragments; authenticates result; exposes failure and retry rather than silently omitting content. A local deadline is not a proof of unavailability in asynchrony.
- `repair` and `handoff` — maintain recoverability against specified failures and epochs; require proof of new custody before authorized discard.
- `replay(range, domain)` — returns canonical ordered inputs and completeness evidence derived from the settled history; no trust in relay filtering.

An evidence descriptor should bind network/domain separation, version, epoch, payload length, digest, codec/encoding parameters, assignment commitment and authority policy, plus `reservation_id`, the canonical `maxCertifyOrder` expiry binding, the evidence type and its exact signed statement. The admission context carries the reservation handle; all subsequent disperse/verify transitions must validate the handle, object and epoch binding and reject expired certification. The precise accounting, expiry and recoverable-replacement rules remain those of locked RFC-02 §7.1 and RFC-03 §3 (as identified in the independent review; original RFC text still requires WP0 verification). This is a proposed semantic field inventory, not an implemented encoding. WP2 must specify canonical serialization, reject alternate encodings and domain/epoch replay, and account for every byte.

Separate the state transitions received → admitted → dispersed → eligible-for-ordering (if the protocol requires prior availability) → ordered → executed → durable. The exact allowed transitions depend on the candidate: a Starfish header may participate before its payload becomes sequenceable; the API must not collapse those states. A failed or delayed proof may stall an eligible object but cannot change an already committed canonical input sequence.

## 3. Authority separation and adversarial model

Pillar voting weight and Sentinel custody authority are different mathematical objects. A weighted BFT quorum is not evidence of a sufficient number of distinct shards. A Sentinel count threshold is not justified by collateral alone. Record separately P (Pillar identities/weights), S (custody identities/weights or assignment), O (correlated administrative operators) and F (failure domains: hosting, ISP, region, power). Test P/S overlap, adaptive compromise and simultaneous churn rather than treating membership lists as independent sampling distributions.

For a simple MDS object encoded into N distinct fragments, a custody certificate is sufficient for reconstruction only if the minimum number of distinct correct, recoverable fragments implied by its evidence is at least K. A signature count alone need not establish distinctness, consistent encoding or actual possession. With static equal-count custody, one unique fragment per signer, N=100, q=67 and at most 33 faulty custody identities, at least 34 honest signers exist. K≤34 is a conditional count bound, not a deployable custody construction. If a single operator controls 34 identities, or churn removes honest holders, the premise may fail. Require authenticated codeword consistency and epoch retention plus an independent argument for all required properties.

The proposed architecture must fail safely if a Sentinel threshold cannot be met: do not relax availability evidence to preserve apparent throughput. Provide native direct submission/repair paths with admission control and a separately analyzed capacity budget; fallback may reduce performance under faults but must preserve integrity, deterministic replay and the candidate's stated liveness guarantees. Do not promise bounded latency under arbitrary network delay.

## 4. Candidate register and compatibility screen

Evidence levels: `ABSTRACT` = primary abstract inspected; `SPEC` = relevant public specification inspected; `README` = repository documentation inspected; `INHERITED` = locked predecessor; `WATCH` = additional evidence needed. None imply implementation correctness, independent proof reproduction, or physical qualification. All repository references below are discovery URLs, not immutable commit pins; freeze before comparative execution. Source links in §9.

| Candidate | Role | Strongest proposed connection | Main blocker | Evidence / disposition |
|---|---|---|---|---|
| D0 existing Zenon | Native delivery and fallback control | P0; all profiles retain independent submission | Matched Go/Rust baseline and actual wire counts | INHERITED; RETAIN |
| Narwhal [1] | Primary/worker separation and certified availability | P1; transport-only trial with P0, P2p, P3, P4 | Moving workers outside validator trust changes the proof assumptions | ABSTRACT; RETAIN |
| Starfish [2] | Encoded push dissemination, availability integrated in uncertified DAG | Integrated challenge to P2p, not a drop-in module | Weighted ACK/fragment bound, ordering and pacemaker proof | SPEC/README; RETAIN proposed comparator |
| Starfish Speed [3] | Optimistic full-payload strong votes and fallback | Integrated challenge to Starfish and P2p | Strong/weak intersection, pending-slot sequencing, full-data possession | SPEC; RETAIN proposed comparator |
| Sparse-Starfish-Speed [4] | Sparse metadata plus strong voting | Integrated challenge to P3 | Research WIP; exact references, ACK derivation, proof and physical wire cost | README; WATCH |
| Balanced CT / Balanced MiniCast / Capped Swiper [5] | Stake-weighted reliable broadcast, relay cost distribution | B layer for source-compatible adapters; separate direct/weighted RBC trial | Distinguish total and maximum upload; sender cost; independent S authority not implied | ABSTRACT; RETAIN priority RBC experiment |
| Autobahn [6] | Native lanes and certified cuts | P4 native availability; worker transport | Preserve lane authorship, proofs of availability and prefix retrieval | ABSTRACT/INHERITED; RETAIN |
| Mahi-Mahi [7] | Asynchronous uncertified DAG control | P2a with original dissemination first | Replacing data readiness with AVID needs liveness and weighted proof; no common coin substitution | ABSTRACT/INHERITED; RETAIN |
| Low-Complexity AVID [8] | Dispersal, storage, retrieval and repair | Independent A/R investigation after source controls | Exact theorem, encoding and implementation audit | ABSTRACT; RETAIN |
| eAVID [9] | Post-dispersal pruning | R-layer variant with custody policy | Prune condition, recovery/epoch handoff and role changes | ABSTRACT; RETAIN |
| Walrus/RedStuff [10] | Repair-optimized custody and epoch transition | R-layer comparison shared across P0–P4 | Recoverability and cost under Zenon membership/retention; no wholesale adoption | ABSTRACT; RETAIN |
| Sailfish++ [11] | Optimistic signature-free RBC and certified DAG | Alternative B and classical/PQ research control | Count-based proof translation, actual authentication and deployment costs | ABSTRACT; WATCH |
| FoldDAS, PeerDAS, AVID-M | Sampling and availability controls | Optional independent verification / established coded control | Full source audit; sampling is not deterministic execution availability | INHERITED/WATCH |
| Dugong [12] | Unified uncertified DAG decider and comparison framework | Separate ordering research/comparison harness | Proof/artifact audit, weighted adaptation, dissemination composition | ABSTRACT; WATCH |

### 4.1 Important distinctions and new evidence

Starfish's IIP describes a different payload-readiness rule from Mysticeti. IIP-12 (created May 18, 2026, marked Active at inspection) adds a possession-based optimistic vote and pending slot state. A pending committed slot can block sequencing; the fallback is the base Starfish path. The IIP explicitly distinguishes the new header and commit versions from base Starfish. Consequently, Starfish Speed's optimistic certificate timing must be measured through execution and durability, not counted as immediate spendability. IOTA documentation reports deployed Starfish, but this does not prove that each research-repository mode is deployed. The research repository identifies Sparse-Starfish-Speed as work in progress; its suggested sparse ACK scheme is an artifact to inspect, not a validated Zenon hybrid. Do not silently replace Bluestreak with that mode. [2–4]

Victor Shoup's 2026 preprint addresses weighted validators with fewer than one-third Byzantine stake. Its abstract separates voting weights from one-fragment-per-validator relay assignment. For its reported 200-validator Monad example, maximum relay-upload multiples are 72.2 (proportional CT), 8.7 (Balanced CT), and 2.2 (Balanced MiniCast); the balanced alternatives increase total relay cost. The reported Capped Swiper heuristic trades some maximum cost for lower total cost. These are author-reported figures for another stake distribution and cost definition, not Zenon measurements; the sender's initial dispersal is excluded from relay-upload. We must obtain the precise theorem and cost expressions before predicting Zenon-specific gains. The same weighted authority theorem cannot simply be transferred to an unrelated Sentinel committee. [5]

Dugong was submitted November 20, 2026. The abstract describes a parameterized decider representing eight prior and four additional configurations, a Lean 4 formalization, and Rust discrete-event simulator. This is a timely candidate for a common ordering comparison harness and proof-gap audit. It is not a data-plane solution, does not establish Zenon weight compatibility, and does not authorize an adaptive hybrid. Retain the existing locked ordering shortlist; evaluate the new evidence in an explicit addendum if verified. [12]

Walrus/RedStuff uses a separate blockchain control plane to coordinate storage allocation, proof-of-availability submission and staged epoch handoffs. Any Zenon-native R-layer adaptation must account for equivalent canonical control-plane obligations on L1 (or an explicitly approved equivalent), not merely import the codec. Its reported 4.5× blob-storage expansion is not a sub-second payment-batch benchmark; Paper 04 must test the different workload and coordination costs. [10]

### 4.2 Pairing decisions

The first experiment is not Mysticeti + Starfish + MiniCast + RedStuff. That is a composition of distinct mechanisms with no unified proof. Compare (a) common transport with unchanged native availability rules and (b) complete source-defined consensus/dissemination profiles. Candidate-specific changes to payload eligibility, voting, commit, reconstruction and sequencing constitute protocol changes, not plumbing. For Bluestreak, also trace missing-vote/ancestor dependencies independently of payload delivery; faster transfer cannot create missing voting evidence. For Autobahn, retain lane prefix validity and native availability evidence. For Mahi-Mahi, do not impose a synchrony-dependent availability gate and then claim asynchronous liveness.

## 5. Executed analytical screen

### 5.1 Full-data delivery is the conserved obligation

Inherited load: 2,000 native inputs/s × 690 B + 500 Zeno inputs/s × 1,024 B + 500 ZVM inputs/s × 512 B = 2,148,000 B/s. With 1.15 illustrative framing, full-stream transfer is 19.7616 Mbps (decimal units). Four hundred full-copy deliveries are 7,904.64 Mbps of receiver-facing payload traffic under the inherited accounting convention, excluding headers/proofs, repair and additional distinct physical transfers. This is a conditional workload accounting model, not a universal network cut bound. Local origin data, caching, actual per-role stream requirements and transfer reuse must be recorded in a physical experiment. A relay shifts egress; erasure coding may reduce redundant transfers or stored copies, not the required reconstructed bytes at each full-validation endpoint.

A useful stress test: assume the entire 400-copy final-hop load is served by S independent relays, no final-hop delivery from Pillars or local origins, perfect equal division, and 23 Mbps payload egress budget per relay (illustrative 25 Mbps minus 2 Mbps reserve, before extra protocol traffic). Mean final-hop egress is 7904.64/S Mbps. This yields an optimistic conditional minimum S=344; lower relay counts would require greater egress capacity or a changed topology. This is NOT a recommended Sentinel count, nor a lower bound on Sentinel population for other topologies.

| S | Mean relay egress (Mbps) |
|---:|---:|
| 50 | 158.0928 |
| 100 | 79.0464 |
| 200 | 39.5232 |
| 344 | 22.978605 |
| 400 | 19.7616 |
| 800 | 9.8808 |

The conditional residential-versus-provisioned fork is explicit: with 25 Mbps uplinks the final-hop-only model needs at least 344 Sentinels for 400 Pillars, nearly one-to-one before inter-Sentinel dispersal or repair, whereas 50–100 relays need 79.0464–158.0928 Mbps mean final-hop egress alone, motivating the VPS/colo service-cost and concentration audit under RFC-02 §3 and INV-05 (review-supplied references, to be frozen in WP0).

One outgoing full copy from a 25 Mbps Pillar with a 2 Mbps reserve leaves 3.2384 Mbps for control; this reproduces the locked exclusion. For a Sentinel design, measure ingress, max/median/p95 egress, all-role aggregate egress, origin bursts, repair, control and final-hop delivery separately. A single transmitted byte may be accounted under multiple logical roles, but not added twice to physical totals.

### 5.2 Weighted fixture discriminator

Use inherited A100 (top 10% holds 40% weight), C200 and B400 (top 10% holds 25%). Exact rational arithmetic gives:

| Fixture | Minimum identities >1/3 weight | Minimum identities >2/3 weight | Maximum identities <1/3 weight | Inherited minimum joint honest signers | Simple MDS expansion N/K at inherited K |
|---|---:|---:|---:|---:|---:|
| A100 | 9 | 51 | 49 | 9 | 11.111111× |
| C200 | 41 | 121 | 79 | 42 | 4.761905× |
| B400 | 81 | 241 | 159 | 82 | 4.878049× |

The first three columns are independently recomputed here by sorting exact weights and applying strict inequalities. The last two use the already accepted joint-quorum minimum and its arithmetic, not a new proof of that minimum. The >1/3 identity bound alone is not interchangeable with the joint honest signer bound. In particular C200/B400 differ by one. The two minimum-identity columns are candidate inputs for a future Balanced MiniCast theorem audit, not substitutions for its actual coding or relay-cost formulas. Preserve the separation between honest quorum intersections and correct fragment unions.

## 6. Experimental inventory

| Trial | Configuration and comparison | Falsification objective |
|---|---|---|
| SD0 | P0 existing delivery, Go and Rust if available | Match state/receipt/assignment oracle; identify actual bottleneck |
| SD1 | P0 plus independently operated relay transport; D0 direct fallback | No new trusted inclusion or availability rule; show whether Pillar p95 egress falls without violating all-role budgets |
| SD2 | Narwhal source control, primary/worker colocated then split | Original behavior first; compare independent worker trust/failure separately |
| SD3 | Balanced CT, Balanced MiniCast, Capped Swiper, proportional CT and full replication | Same message lengths, weighted fixtures and fault schedules; reproduce maximum and total cost, including sender, metadata and decode |
| SD4 | Source-native Mysticeti, Starfish, Starfish Speed, Bluestreak | Compare complete proof-compatible modes; per-object delivery and ordering trace, actual ACK/header costs and tail delay |
| SD5 | Sparse-Starfish-Speed research branch, after evidence freeze | No inherited guarantee; prove reachability, availability, weighted strong/weak classification before comparative claims |
| SD6 | Native Autobahn and Mahi-Mahi controls | Lane/cut completeness, recovery; asynchronous progress under fair delivery; no unproved adapter |
| SD7 | Full replication, simple authenticated MDS, AVID-M, RedStuff, Low-Complexity AVID, eAVID | Retention/retrieval/repair/pruning under identical object and horizon assumptions |
| SD8 | Replay and full physical trials | ZC-01–10 and DII01–06, independent native validation and domain derivation |

Run inherited WP0/WP1 before any broad rewrite. Start with deterministic replay and simulated schedule checks, then shaped WAN, then inherited Pi 5 hardware and mixed-role testbed. Retain all physical limits and 35 Mbps sensitivity from Volume II. Use both equal-count source-supported sizes and weighted A/C/B; no count-only security extrapolation. Tests must explicitly record honest-service and failure cases, not average over incompatible regimes.

Fault schedule: selective withholding and equivocation; invalid codeword and duplicate fragment indices; hidden ancestors/votes; heavy origin and light relay saturation; storage exhaustion and request floods; direct fallback during partial Sentinel outages; correlated operator and hosting failure; 10% membership churn; interrupted epoch handoff; replay of stale receipts; malicious pruning; repair competing with live inputs; asynchronous delivery fairness; cold retrieval of Zeno/ZVM history. Distinguish safety, eventual liveness and resource-budget failure. No finite timeout establishes asynchronous absence. Measure per-role CPU/RSS, NVMe writes, storage/retention, power, wire bytes, queue maxima and backlog recovery, end-to-end verified native spendability, per-domain completeness, p50/p95/p99 and worst observed latency. Record workload, seed, run length, warmup, failures, build hashes and hardware configuration; report failures and uncertainty.

## 7. Candidate admission gates (supplementary, not replacements)

| ID | Required evidence | Current status |
|---|---|---|
| SDG-01 | Pinned sources, precise property statements, codec and reproducible build | NOT RUN |
| SDG-02 | Weighted/independent custody proof and encoding soundness | NOT RUN |
| SDG-03 | Source-mode consensus composition, adversarial schedule checks | NOT RUN |
| SDG-04 | Native full delivery, explicit nonexclusive fallback, no hidden trust | NOT RUN |
| SDG-05 | Retention, repair, churn, pruning and cold recovery evidence | NOT RUN |
| SDG-06 | All-role bandwidth/economic/physical qualification | NOT RUN |
| SDG-07 | Inherited ZC-01–10, DII01–06 and applicable RFC gates | NOT RUN |

Passing a simulation is not a proof or physical pass. No new candidate is QUALIFIED. If existing transport improvements satisfy the required objectives, avoid needless availability-protocol changes. If they fail, record the exact discriminator before escalating. No claim about future Sentinel rewards until service costs, proof enforceability, service concentration, and attack economics have been tested.

## 8. Proposed research sequence and disposition

Paper 01 defines the seam and candidate inventory. Paper 02 will audit weighted reliable broadcast (CT/MiniCast/Swiper, source theorem and exact wire/cost model). Paper 03 will compare encoded push, pull and sparse integrated DAGs (Starfish, Starfish Speed, Bluestreak, Sparse-Starfish-Speed and original controls). Paper 04 will investigate independent custody, repair and pruning (MDS, AVID, RedStuff, eAVID). Paper 05 will investigate authenticated historical replay and independent validation. Paper 06 will discriminate complete data-plane configurations, costs and integration gates. These are proposed paper boundaries, subject to independent review; Paper 01 has been accepted at research level and the specified revisions incorporated; Paper 02 may proceed as an independently reviewed draft. The shared WP0/WP1 work remains necessary concurrently, and none of the papers substitutes for it.

## 9. Primary references and evidence limitations

Accessed December 3, 2026. Abstract/specification/README inspection only unless noted; complete theorem and code audits remain open. Mutable links are discovery locators; exact immutable source pins, build dependencies, raw measurements and source wire manifests belong in WP0. The August AVID abstracts were retrieved in search; direct versioned abstract opens did not resolve in this session. No full external PDF was analyzed in this draft.

1. Danezis et al., *Narwhal and Tusk: A DAG-based Mempool and Efficient BFT Consensus*, EuroSys 2022. https://doi.org/10.1145/3492321.3519594 ; https://arxiv.org/abs/2105.11827 ; https://github.com/MystenLabs/narwhal
2. *Starfish*, ePrint 2025/567 (revision title may differ); IIP-2. https://eprint.iacr.org/2025/567 ; https://iotaledger.github.io/IIPs/iips/IIP-0002/iip-0002.html ; deployment description https://docs.iota.org/about-iota/iota-architecture/consensus
3. Polianskii and Vorobev, *Starfish Speed Consensus Protocol*, IIP-12, 2026-05-18. https://iotaledger.github.io/IIPs/iips/IIP-0012/iip-0012.html
4. IOTA Starfish research repository, protocol comparison and WIP Sparse-Starfish-Speed description. https://github.com/iotaledger/starfish ; Bluestreak, ePrint 2026/898, https://eprint.iacr.org/2026/898
5. Shoup, *Bandwidth-Balanced Reliable Broadcast in Stake-Weighted Networks*, ePrint 2026/2337; received 2026-10-04, preprint. https://eprint.iacr.org/2026/2337
6. Giridharan et al., *Autobahn: Seamless high speed BFT*, SOSP 2024. https://arxiv.org/abs/2401.10369 ; https://github.com/pwang200/autobahn
7. Jovanovic et al., *Mahi-Mahi: Low-Latency Asynchronous BFT DAG-Based Consensus*, arXiv v2, 2024-10-17. https://arxiv.org/abs/2410.08670v2
8. Locher and Pignolet, *Asynchronous Verifiable Information Dispersal with Low Space and Communication Complexity*, August 2026. https://arxiv.org/abs/2608.24636
9. *eAVID: Asynchronous Verifiable Information Dispersal with Post-Dissemination Pruning*, August 2026. https://arxiv.org/abs/2608.15469
10. Danezis et al., *Walrus: An Efficient Decentralized Storage Network*, v4, 2026-08-10; accepted to ACM CCS 2026. https://arxiv.org/abs/2505.05370v4 ; https://github.com/MystenLabs/walrus
11. Shrestha et al., *Optimistic, Signature-Free Reliable Broadcast and Its Applications*, Sailfish++, ACM CCS 2025; use corrected arXiv v5 (2026-10-16, reviewer-supplied date), not the published algorithm with its subsequently documented liveness defect. https://arxiv.org/abs/2505.02761v5 ; correction notice https://www.losa.fr/research/ ; formal specification deposit https://zenodo.org/records/20358830 (not reproduced)
12. Danezis, Kokoris-Kogias and Sonnino, *Dugong: Composing Uncertified DAG Consensus*, submitted 2026-11-20. https://arxiv.org/abs/2611.27473

## Appendix A — Reproduction

Python 3 standard library only. Save the following block as `sentinel_screen_v0.1.py` and execute `python sentinel_screen_v0.1.py`. Reproduces §5, not candidate benchmarks or security proofs.

```python
from fractions import Fraction as F
from math import ceil

L = 2000*690 + 500*1024 + 500*512
B = F(L*8, 10**6)*F(115,100)
assert L == 2148000 and B == F('19.7616')
print('raw_Bps',L,'framed_Mbps',float(B),'400_copy_Mbps',float(400*B))
print('Pillar reserve after one full egress copy',float(25-2-B))
print('relay count, mean final-hop egress Mbps, relay-only conditional floor at 23 Mbps')
for s in (50,100,200,344,400,800):
    print(s, round(float(400*B/s),6),ceil(400*B/23))
print('fixture,n,min_count_weight_gt_1/3,min_count_weight_gt_2/3,max_corrupt_count_lt_1/3,inherited_joint_k,one_fragment_expansion')
for name,n,top,k in [('A',100,F(2,5),9),('C',200,F(1,4),42),('B',400,F(1,4),82)]:
    w=sorted([top/(n//10)]*(n//10)+[(1-top)/(n-n//10)]*(n-n//10),reverse=True)
    assert sum(w)==1
    def smallest_above(q):
        s=F(0)
        for i,x in enumerate(w,1):
            s+=x
            if s>q: return i
    s=F(0); f=0
    for x in reversed(w):
        if s+x>=F(1,3): break
        s+=x; f+=1
    print(name,n,smallest_above(F(1,3)),smallest_above(F(2,3)),f,k,round(n/k,6))
print('Independent equal-count custody example: N=100, f=33, q=67, K<=34; conditional only')
assert 67-33==34

```

## Appendix B — Hostile review instructions

Challenge the inherited assumptions and scope boundary, the four-layer taxonomy, protocol evidence and compatibility claims, strict weight arithmetic, final-hop model and caveats, the failure model, evidence interface, gates, and candidate completeness. Identify missing control profiles and any unsupported inference from weighted voting to independent custody. Re-run Appendix A. Separate blocking defects, major analytical gaps and non-blocking suggestions. Explicitly distinguish research acceptance from an implementation or deployment verdict.

## Appendix C — Lock record

Independent review disposition: ACCEPT WITH MINOR REVISIONS; M1 reservation/expiry contract, M2 residential/provisioned fork, M3 Walrus control-plane caveat, N1 venue/correction metadata incorporated; N2 Dugong remains explicitly adjacent ordering research. No second review required by supplied verdict. Research acceptance only; no SDG, DII, ZC or WP qualification advanced. Original Appendix A bytes unchanged.


<!-- END FROZEN PAPER 01 -->


---

<!-- BEGIN FROZEN PAPER 02: 02_The_Economics_of_Weighted_Broadcast_LOCKED_v1.0_tminusz.md; SHA-256 9f84256b941842b5e06843af6b56798de6cadf9d5b90b3c42db877beb43ecbee -->

# The Economics of Weighted Broadcast
## Volume III — Paper 02: Balanced CT, MiniCast and Capped Fragment Allocation
**Author:** TminusZ | **Version:** 1.0 | **Evidence cutoff:** 2026-12-03

**Status:** ACCEPTED AND LOCKED at research level after independent ACCEPT WITH MINOR REVISIONS; M1 and N1–N2 incorporated, second review waived. Analytical and finite-byte sensitivity screens executed; no protocol qualified, no implementation approved. Companion to locked Paper 01 v1.0 and Architectural Discrimination Volume II v1.0. Do not infer a new authorization to alter consensus or Sentinel custody.

## Abstract

Stake-weighted consensus does not require stake-proportional networking costs. Shoup's recent weighted reliable-broadcast constructions offer a concrete way to preserve voting weights while assigning fewer fragments to heavy validators. We examine the applicable reconstruction thresholds, distinguish fragment-count security from custody guarantees, and independently compute leading relay costs for the inherited Zenon fixtures. Balanced MiniCast sharply reduces the maximum modeled broadcast burden relative to Balanced CT, but its full-rate, all-validator relay configuration still exceeds the residential Pillar uplink target. The benefit of capped allocation depends on the distribution: a restricted exact search finds improvements for A100 but none for C200/B400 under the chosen fragment-count and per-code cap. At small batch sizes, authentication and message overhead may reverse the ranking. The result motivates testing source-native broadcast first and offloaded transport second, without silently transferring voting authority to Sentinels. 

## 1. Scope and inherited requirements

Normative research baselines: Paper 01 v1.0 (SHA-256 `20d8ba57ee4c6cb30e5493c8d52cd923f9126606d6f7a1c7aa94f3ae948ad9eb`) and Architectural Discrimination v1.0 (SHA-256 `fc8cf78d7ebc8a211b2ac5e593d166bcc7e4cd3414052c8d6e7ef40be7fb8ccc`). Preserve the four-layer distinction T/B/A/R, DII01–06, SDG-01–07, ZC-01–10, WP0–WP7, and the RFC-01 escalation restriction. The full historic RFCs and private application implementations have not been independently audited for this paper. Their requirements remain mandatory and must be frozen in WP0.

Question: which weighted broadcast method is worth implementing as an SD3 control, and under what conditions does offloading its transport help? This paper does not choose the Meta-DAG or establish an independent Sentinel quorum. It compares costs for *one* broadcast of an input, then a stream of distinct broadcasts. Independent full validators still need complete authenticated native input; Zeno and ZVM still require complete canonical inputs, context and replay. A receipt, fragment, RBC delivery or optimistic certificate is not a canonical order, execution result or durable settlement.

The newly locked reservation contract is inherited: `B_reserved + B_certified <= W_avail`, canonical `maxCertifyOrder` binding, unique reservation identity, atomic accounting and authorized release/replacement. No automatic release on local timeout or peer disappearance. A bounded admission policy may refuse new objects; it must not invalidate admitted protocol obligations merely because a queue fills.

## 2. Source model and security discriminator

### 2.1 Evidence and properties

Primary source [1] is the November 12 versioned mirror of Victor Shoup's October 4, 2026 preprint. Its §§2–5 and 7, including the protocol and cost definitions, were inspected; mathematical expressions on PDF pages 3 and 7 were checked visually. This is a source-level analytical reading, not a mechanized reproof. The referenced software artifact was not retrievable through the available web route; the original eight-distribution dataset and Capped Swiper implementation have not been reproduced. The independent screen in Appendix A is expressly a different, restricted allocation search.

Model: fixed membership, authenticated point-to-point communication, arbitrary message delays, static corruptions with Byzantine weight strictly below W/3, collision-resistant hashing and well-defined erasure-code decoding. Fair eventual delivery between correct participants is necessary for termination statements. Reliable broadcast (RBC) is per sender/instance: honest-sender validity, consistency of honest outputs, and eventual completion after an honest sender starts or an honest party delivers. This is not total-order broadcast; it supplies neither canonical order nor unbounded retention. An invalid-codeword rejection is not application delivery. RBC instance identifiers must bind epoch, sender, sequence and encoding domain. A new Sentinel role, adaptive corruptions, lost persistent state, epoch change or bounded queues require separate composition arguments.

### 2.2 Strict weighted thresholds

Let w(S) be the sum of physical participant weights, W the total, and θ in {1/3, 2/3}. Define νθ as the smallest cardinality of any subset with w(S) > θW. Sorting weights descending and taking the shortest strictly qualifying prefix obtains νθ. For arbitrary nonnegative integer fragment allocations v_i, define V = Σ v_i and K*(v,θ) = min over qualifying S of Σ_{i∈S} v_i. An allocation can reconstruct for every qualifying set only if K ≤ K*. Distinct authenticated indices, complete bundles where required, codeword soundness and the source protocol's possession guarantees are additionally necessary. Merely satisfying this inequality is not a proof of reliable broadcast.

| Fixture | Heavy/light participants | Integer weights per participant | W | ν1/3 | ν2/3 | Inherited joint honest-signer minimum |
|---|---:|---:|---:|---:|---:|---:|
| A100 | 10 / 90 | 6 / 1 | 150 | 9 | 51 | 9 |
| C200 | 20 / 180 | 3 / 1 | 240 | 41 | 121 | 42 |
| B400 | 40 / 360 | 3 / 1 | 480 | 81 | 241 | 82 |

The last column is the inherited joint quorum/corruption optimization, not ν1/3. E.g., C200's heaviest 40 participants reach exactly 80 weight and fail the strict test. The additional identity raises weight to 81. B400 similarly reaches 160 with 80 identities and requires 81. A100 reaches 48 with eight heavy identities, 54 with nine. For the >2/3 guard, A100's ten heavy identities plus 41 light have 101 weight; C200's twenty heavy plus 101 light have 161; B400's forty heavy plus 201 light have 321. These thresholds are source-compatible for the respective code guards; the stronger inherited joint honest-signer number must not be substituted into a general qualifying-set requirement.

### 2.3 Why MiniCast is different

Balanced CT uses a single (n,ν1/3) code. A weighted echo/vote rule yields enough correct fragment holders to complete reconstruction under the source assumptions. Balanced MiniCast uses (n,ν2/3) for the main code and (n,ν1/3) for recovery of each main fragment. Decode-and-confirm plus the recovery feedback path allow it to use the higher main threshold: a validator missing its fragment can regain it from qualified recovery evidence and then participate. The main threshold is not a claim that >2/3 stake is honest. If the recovery phase is removed, or evidence is detached from the proof's required complete fragment bundles, the main threshold is not automatically safe. Source §5, Theorems 5.1–5.2, and Appendix A are the controls for an implementation review. [1]

Both designs need deterministic canonical coding, fragment-position authentication and a decode/re-encode consistency check against the agreed commitment. Count each physical identity once per guard; reject duplicate indices, partial bundles, conflicting tags, wrong positions, malformed length and old epoch allocation. A Merkle inclusion proof alone is not a proof that an arbitrary committed collection is a valid codeword.

### 2.4 Source cost convention and limits

For clarity we reproduce the mathematical cost model, not the source's pseudocode. Let m be message bytes. For one CT allocation (v,K), the leading per-validator relay coefficient is c_i = n v_i/K. The sender's initial distribution coefficient is V/K, separate from c_i. For MiniCast with main allocation (v,K1), recovery allocation (u,K2), V1 = Σv_i, V2 = Σu_i, the unoptimized leading coefficient is:

```
c_i = n v_i/K1 + u_i V1/(K1 K2)
mean(c_i) = (V1/K1) [1 + V2/(n K2)]
sender_initial = V1/K1
aggregate_relay = n mean(c_i)
```

The source counts n transmissions in its analytical convention, including the self-position; a physical implementation does not send to itself. We preserve the convention so candidate comparisons match the theorem. All coefficients omit hashes, padding, protocol headers, requests, encoding CPU, storage and retransmits. The MiniCast formula is an upper-bound accounting expression; it is not a guaranteed observed cost. The source's omission of recovery fragments for known voters improves the balanced coefficient to n/K1 + (n−K1)/(K1 K2). Direct repair is the simpler but more expensive balanced variant with coefficient 2n/K1−1 in that optimized model. Its control-flow latency must not be attributed the faster rounds of a different protocol without a separate proof. [1, §§5.4–5.5, 7]

Sender-aware variants in §5.6 need a separate sender-specific threshold νθ,s (minimum number of non-senders required when the sender's weight contributes). The source sender-aware variants permit the sender to relay no fragment data in addition to its initial dispersal; WB5 must verify that property and the sender-specific allocation, rather than assume a saving. They are not equivalent to subtracting one from every threshold without checking the sender. The screen below instead adds sender dispersal and relay costs explicitly and averages the sender cost only in the stated equal-rotation scenario. A fixed origin or highly uneven proposal sizes can be much worse for that origin.

## 3. Comparative allocation screen

### 3.1 Controls and exact restricted search

Three allocation families for each protocol:

- Balanced: one fragment per physical participant (for each code).
- Exact ratio: v_i equals the integer fixture weight, so the two distinct classes receive 6/1 or 3/1 fragments. This is a finite proportional control, not the author's optimal Swiper assignment or large-code asymptote.
- Tier-cap: independently for each code, enumerate nonnegative integer allocations a to every heavy identity and b to every light identity. Require 1 ≤ V ≤ 4n, K*=min qualifying fragment count >0, and n max(a,b)/K* ≤ 1.1 n/νθ. Minimize V/K*, breaking ties by maximum cost, V, a, b, K*. This exact restricted family does not cover unequal allocations within a tier. It is not a reproduction of Capped Swiper and does not prove a global optimum. Separately optimizing the two codes is not joint optimization of total MiniCast cost.

For fixed a,b≥0 and heavy count x, the minimum light count satisfying x w_h+y w_l>θW is max(0, floor((θW−x w_h)/w_l)+1). Ignore infeasible y>n_l. Enumerating all x gives K* exactly for the restricted two-tier allocation: the minimum at fixed x occurs at this minimal y. The method evaluates zero-fragment assignments too, with the source's certified NULL convention needed in any realization. It does not authorize a zero-fragment vote to count as possession of bytes.

| Fixture | Code threshold | Balanced (a,b; V,K) | Exact ratio (a,b; V,K) | Tier-cap optimum (a,b; V,K) |
|---|---|---|---|---|
| A100 | 1/3 | 1,1; 100,9 | 6,1; 150,51 | 6,1; 150,51 |
| A100 | 2/3 | 1,1; 100,51 | 6,1; 150,101 | 1,1; 100,51 |
| C200 | 1/3 | 1,1; 200,41 | 3,1; 240,81 | 1,1; 200,41 |
| C200 | 2/3 | 1,1; 200,121 | 3,1; 240,161 | 1,1; 200,121 |
| B400 | 1/3 | 1,1; 400,81 | 3,1; 480,161 | 1,1; 400,81 |
| B400 | 2/3 | 1,1; 400,241 | 3,1; 480,321 | 1,1; 400,241 |

### 3.2 Leading relay coefficients (per object)

Each cell gives maximum / mean validator relay bytes as a multiple of message bytes. Excludes initial sender dispersal and overhead.

| Fixture | Balanced CT | Exact ratio CT | Tier-cap CT | Balanced MiniCast | Exact ratio MiniCast | Tier-cap MiniCast |
|---|---:|---:|---:|---:|---:|---:|
| A100 | 11.111 / 11.111 | 11.765 / 2.941 | 11.765 / 2.941 | 2.179 / 2.179 | 6.115 / 1.529 | 2.191 / 2.018 |
| C200 | 4.878 / 4.878 | 7.407 / 2.963 | 4.878 / 4.878 | 1.693 / 1.693 | 3.782 / 1.513 | 1.693 / 1.693 |
| B400 | 4.938 / 4.938 | 7.453 / 2.981 | 4.938 / 4.938 | 1.680 / 1.680 | 3.766 / 1.506 | 1.680 / 1.680 |

Example A100: Balanced MiniCast has c_i=100/51+100/(51×9)=1000/459=2.178649. In the restricted tier-cap solution the main allocation is unchanged, and the recovery has V2=150, K2=51. The heavy participant relays 100/51+6×100/(51×51)=2.191465; the mean is 100/51×[1+150/(100×51)]=2.018454. Maximum increases ~0.59%, mean falls ~7.36%. For CT the exact-ratio allocation already meets the cap; its mean falls ~73.53% compared with Balanced CT, but the maximum increases ~5.88%. C200/B400 offer no gain from this restricted search at these settings. That is not a negative result for general Capped Swiper.

Relative to Balanced CT, Balanced MiniCast reduces the modeled max coefficient about 80.39% for A100, 65.29% for C200, and 65.97% for B400. These are our own analytical results, not the Monad study or real hardware measurements. Mean savings do not establish maximum savings; the proportional variants illustrate that a small average may conceal a large infrastructure burden for heavier validators. Test actual stake/operator distributions, not just idealized tiers.

## 4. Continuous workload, relay economics and the physical seam

### 4.1 Stream accounting

Use inherited mixed workload L=2,148,000 application bytes/s (2,000 native ×690; 500 Zeno ×1024; 500 ZVM ×512). Applying the inherited illustrative framing multiplier 1.15 gives B=19.7616 Mbps. Model one source-compatible RBC instance per distinct batch of this stream, with each participant eligible to relay every instance. This is not one full stream originated by every participant; multiplying input by n again would be erroneous. If domains share only part of their traffic through RBC, scale the coefficient by the actual admitted RBC stream and account for the residual route separately. If bytes are re-broadcast or repeated, charge them again.

| Fixture | Balanced CT maximum relay Mbps | Balanced MiniCast maximum relay Mbps | Tier-cap MiniCast maximum relay Mbps | Balanced MiniCast aggregate relay Gbps | Mean per node incl. evenly rotating sender Mbps (Balanced MiniCast) |
|---|---:|---:|---:|---:|---:|
| A100 | 219.573 | 43.054 | 43.307 | 4.305 | 43.441 |
| C200 | 96.398 | 33.460 | 33.460 | 6.692 | 33.624 |
| B400 | 97.588 | 33.204 | 33.204 | 13.282 | 33.286 |

This is a leading modeled relay term with illustrative framing, not a measured wire trace or a universal lower bound. Sender dispersal, control and repair omitted from the relay column must be charged when present. For each instance, the maximum ordinary-sender total may include both c_i and V1/K1. At B400 that is (1.680242+1.659751)B ≈66.0036 Mbps if one origin sustains the entire stream, before finite overhead. Equal-origin averaging does not provision for sender bursts. In steady state a given role's input and output capacities must each satisfy its own worst admitted service condition.

The inherited 400-copy full-validation obligation is 7.90464 Gbps under the same framing convention. The B400 MiniCast aggregate relay number includes the modeled dissemination that may accomplish these full-data deliveries; do not add the full-validation obligation again unless it is a distinct physical transfer. If Sentinels relay to Pillars after a separate inter-Sentinel RBC, both legs may be distinct and must be counted. Local delivery and duplicate-fragment suppression must be taken from actual traces. No savings credit for deleting necessary validation data.

### 4.2 Residential exclusion of the modeled source configuration

The 25 Mbps uplink with 2 Mbps reserved leaves 23 Mbps for all other outbound traffic. Even the balanced main-code term alone is 38.748, 32.664 and 32.799 Mbps for A100/C200/B400, respectively, using the n-send convention and 1.15 framing. Subtracting a local self-send does not bring any of them below 23 Mbps. Thus a residential node cannot sustain the *modeled full-rate, all-to-all main-fragment sends*, before recovery, sender and consensus traffic. This is an exclusion of the screened configuration, not of the protocol family or Sentinel offloading. A protocol with different topology, partial participation, batching, service allocation, stream selection or send suppression needs its own proof and accounting. It cannot inherit the theorem unconditionally.

Optimized balanced MiniCast relay coefficients (excluding sender/control) at this rate imply 40.858 / 32.978 / 32.960 Mbps; direct repair gives 57.735 / 45.566 / 45.837 Mbps. The optimized bound would fit at most ~56.29% / 69.74% / 69.78% of the stream within 23 Mbps if provisioned for that bound alone, with no other overhead or duties. This is a budgeting sensitivity, not an achieved throughput limit. At B400 even the 35 Mbps sensitivity leaves only 33 Mbps after the reserve; the unoptimized leading term exceeds it, and the optimized term leaves ~0.04 Mbps before other costs. The native Pillar's control needs remain separate.

### 4.3 The Sentinel provisioned-service fork

Locked Paper 01 §5.1: if S Sentinels alone evenly serve all 400 full-copy final hops, at the inherited framing, S=50/100 require ~158.09/79.05 Mbps mean outbound respectively; S≥344 at 23 Mbps is an optimistic relay-only final-hop floor. The same fork persists here. Source-native weighted RBC has n participants in its proof, not S interchangeable hosts. Moving fragment delivery to independently operated workers can reduce Pillar egress only if the necessary certified bundles, guard messages, acknowledgments and eventual delivery still hold under the revised adversarial/service model. A small provisioned relay population may create operator/AS/hosting concentration and correlated outages; measure actual capacity, cost and fallback load under INV-05, rather than making collateral a substitute for a service proof.

For a transport-only trial keep validator identity, guard semantics and authentication intact. Compare (i) native direct transport, (ii) bonded relay assistance with authenticated forwarding, and (iii) direct authenticated fallback at limited admission. If the relay is the only holder, this is no longer merely transport: classify it as a candidate availability/custody redesign and require new SDG-02/03 evidence. Sentinel weights or shard allocations cannot be inferred from Pillar stake.

## 5. Finite batches and latency: the ranking can reverse

The leading coefficients hide per-instance overhead. To expose the sensitivity, define an explicit illustrative serialization, *not* a production or source wire format. One 64-byte fixed envelope for every message (includes tag/instance/type and other fields as a budget, not a completed canonical layout); 8 additional bytes for one certified fragment's indices/length bookkeeping; 32-byte hash siblings; d=ceil(log2 n) for a padded binary tree; GF(2^16) symbol padding. CT uses one authentication path per fragment and one short control message per recipient. MiniCast uses one path per main fragment, two for each recovery fragment and one short control message per recipient. No proof compression, vote aggregation or transport retries are credited. The 1.15 multiplier is an outer illustrative overhead on this entire serialized byte budget. Actual authentication, channel setup, length fields, reservation metadata, message amortization and protocol-dependent flags need a pinned serializer and physical measurement; the assumed 64 bytes is not certified sufficient for every field.

For an m-byte object, let f=2 ceil(m/(2K)), g=2 ceil(f/(2K2)). CT relay model: n[(64+8+32d+f)+64]. MiniCast relay model: n[(64+8+32d+f)+(64+8+64d+g)+64]. Sender distribution adds n(64+8+32d+f). Both models use balanced allocations, all-n convention, every recovery message charged at full size, and equal-sized, equally rotating origins. Multiply [relay + sender/n]/m by B to get modeled mean outbound Mbps at the inherited stream. The all-recovery charge is an upper-bound stress case for recovery within this illustrative wire model: healthy direct receipt and skipping recovery for known voters can reduce that charge and shift the observed crossover to smaller batches; SD3 must measure this rather than assume a universal crossover. This is one explicit message-budget screen, not a proven upper bound on source wire traffic or a claim about exact round complexity.

| Fixture | Object size (B) | Balanced CT Mbps | Balanced MiniCast Mbps |
|---|---:|---:|---:|
| A100 | 4,096 | 397.316 | 470.776 |
| A100 | 65,536 | 232.720 | 70.132 |
| A100 | 537,000 | 223.110 | 46.693 |
| C200 | 4,096 | 476.806 | 978.247 |
| C200 | 65,536 | 120.714 | 92.654 |
| C200 | 537,000 | 99.780 | 40.847 |
| B400 | 4,096 | 920.593 | 2,109.213 |
| B400 | 65,536 | 149.192 | 162.780 |
| B400 | 537,000 | 104.092 | 49.113 |
| B400 | 2,148,000 | 99.401 | 37.246 |

537,000 bytes is 250 ms of aggregate arrival at the mixed workload, not necessarily a valid per-origin or per-domain batch. If 400 origins divide arrivals evenly and each flushes at 4 Hz, the mean arrival per object is only 1,342.5 bytes, before batching policy or admission effects. Large objects may require multiplexing, longer accumulation, or a small number of senders, all with distinct costs and decentralization implications. Small-batch latency cannot be inferred from large-object coefficients. E.g., at 65,536 bytes B400 MiniCast costs more in this budget than CT despite its asymptotic advantage. A central aggregator is not an authorized fix; investigate multiple concurrent origins and proof-compatible bundling with censorship controls and maximum wait. Record arrival-to-admission, batching wait, RBC delivery, ordering, execution, durable spendability and replay as separate latency components. Keep the 1-second public Momentum/EVM constraint separate from RBC cadence. Asynchronous rounds are causal message steps, not guaranteed WAN delays.

## 6. Comparative candidates and experiments

| Profile | Purpose | Specific falsification |
|---|---|---|
| WB0 existing D0 delivery | Actual native baseline | Reproduce canonical bytes/receipts; measure max/mean egress, recovery and fairness |
| WB1 authenticated full replication / weighted Bracha reference | Noncoded controls, distinct from each other | Separate naive direct distribution from RBC; verify consistency/completeness in the latter |
| WB2 Balanced CT / exact ratio CT | Single-code controls | Strict weight guards, malformed codeword rejection, complete bundles |
| WB3 Balanced MiniCast / direct-repair variant | Two-stage recovery controls | Withhold sender fragments; late recovery must produce identical outputs; bound all repair traffic |
| WB4 allocation-based CT and MiniCast | Restricted tier-cap versus source Capped Swiper | Reproduce the author's artifact when available; check all qualifying sets, validate deterministic allocation and code lengths |
| WB5 sender-aware variants | Origin asymmetry | Check sender-conditioned threshold and local/self-send removal; compare fixed and rotating origin budgets |
| WB6 unchanged source-native RBC with external transport workers | Sentinel integration | Drop, reorder, delay and equivocate at relay; preserve end-to-end authentication and direct fallback |
| WB7 adjacent controls: Sailfish++ corrected RBC, 2025/779 round optimization, balanced BRB, RaptorCast | Detect missed latency/communication alternatives | Verify exact theorem, implementation/version, assumptions and real codeword/repair logic before comparison |

WB7 is not a claim of equivalence. RaptorCast is an implementation-oriented dissemination control with different delivery/fault goals; it needs a precise theorem/interface comparison rather than being labeled interchangeable RBC. Sailfish++ must use the corrected arXiv revision and not the known liveness-defective published algorithm. The round-complexity paper [3] must be checked for weighted assumptions and translated only with a proof. [4–6]

### 6.1 Protocol-specific interfaces

| Ordering family | Permitted initial study | Proof blocker before integration |
|---|---|---|
| Existing Momentum | Relay-only trial, unchanged canonical validation | Native admission, nonexclusive direct submission, identical replay |
| Mysticeti | Source-native DAG control, external transport with existing payload rules | Changes to uncertified vertex availability or voting require commit/liveness proof |
| Bluestreak | Native sparse metadata, separately measured relay transport | Sparse reachability and payload availability remain distinct; no invented ACK certificate |
| Starfish / Starfish Speed | Integrated coded DAG controls | Existing possession/ACK rules, pending slot semantics and weighted adaptation |
| Autobahn | Preserve native lane/cut semantics; transport assistance | Prefix completeness, lane certificate validity and fairness |
| Mahi-Mahi | Asynchronous source-compatible RBC comparator | No synchrony-dependent admission/availability gate can be assumed compatible |

Do not promote a hybrid merely because CT/MiniCast and a DAG use similar coding or voting mechanisms. Paper 03 is responsible for integrated encoded DAG candidates and must use the native comparison first. Dugong remains an adjacent ordering-comparison harness, not a new B-layer primitive.

### 6.2 Experimental design and evidence requirements

- Freeze exact source versions, cryptographic assumptions, implementation language/runtime, compiler flags, allocation inputs, code dimensions, deterministic tie-breaks, wire manifest and test fixtures. Verify the source Capped Swiper artifact and compare against independently calculated K*. No downloaded artifact was executed here.
- Begin with fixed-epoch equal-count source controls; then A/C/B fixtures, actual measured stake distributions if available, and correlated operators. Test heavy-origin bursts, sender equivocation, missing bundles, invalid codewords, partial confirmations, delayed recovery, replayed old allocation descriptors, duplicate indices, zero-fragment identities, and membership changes. Include adversarial schedules that selectively withhold messages from light versus heavy participants. Do not confuse a finite delay experiment with proof of asynchronous termination.
- Admission tests: simultaneous stalled dispersals; exact byte reservations covering padding, recovery, stored proof and queued bytes under the agreed budget; canonical expiry before certification; expiry racing certification; atomic release and recoverable-replacement proofs; restart and stale-epoch replay. RBC termination under unbounded fair delay and bounded storage/admission cannot be made simultaneously unconditional by local eviction. State the admitted-object service and epoch-retirement contract and prove its composition; refuse new admission under saturation rather than deleting indispensable fragments. Account for denial of service from many origins and malicious maximum-sized inputs.
- Use identical distinct-input rates, canonical output oracle, group sizes, object distributions, batching policies, adversarial schedules and seeds. Sweep 4 KiB–2.148 MB, balanced and unequal origin rates, 1/2/4 Hz flush policy, independent relay populations 50/100/200/344/400 as applicable. Compare 25/35 Mbps Pillar shaping and provisioned Sentinel budgets; vary latency and loss. Evaluate Pi 5/ARM64 resource use, NVMe and VPS/colo cost, then shaped WAN and actual deployment-style physical runs. Preserve all inherited DII/ZC targets.
- Record per-role wire egress/ingress including sender distribution, actual self-send omission, retransmission, cryptographic metadata, backlog and repair; separately account for shared physical transfers. Measure max, median, p95, p99 and worst observed per-node burst rates; latency distributions and causal phases; encode/decode/re-encode CPU, RSS, disk IOPS, write amplification, retained bytes and recovery after fault. Trace whether independently validated native inputs and Zeno/ZVM histories exactly match the reference. Publish the raw logs and rejected cases, not just throughput averages.

## 7. Disposition

**Retain Balanced MiniCast as the leading weighted-coded broadcast candidate to investigate, not as a selected production dissemination protocol.** Retain CT as the essential one-code reference and direct repair as a complexity/latency sensitivity. Prioritize Capped Swiper verification rather than presuming its gains generalize to Zenon. Restricted allocation evidence already shows why: A100 can benefit, while C200/B400 show no gain in our symmetric tier family at the specified cap. The finite-byte screen identifies a material ranking reversal at small messages; source-native batching and origin strategy are essential discriminators. The residential target cannot be met by the modeled full-rate all-to-all main-fragment relay path even before control traffic. Investigate a genuinely independent, provable transport/custody seam rather than assigning unlimited Pillar work to new hardware by fiat.

All SDG-01–07 remain NOT RUN as qualification gates, as do applicable DII, ZC and WP gates. No repository changes or implementation approval. Open findings for WP0/SD3: obtain and hash author artifact; reproduce source stake distributions; full security proof audit including malformed input/complete bundle handling; implement exact wire serializer; trace source-native and offloaded variants; prove bounded reservations and expiry in composition; test hardware and economics. Paper 03 may proceed: the independent reviewer accepted the paper subject to M1, corrected here, and N1–N2, incorporated here; no second review required.

## 8. References and audit record

[1] Victor Shoup, *Bandwidth-Balanced Reliable Broadcast in Stake-Weighted Networks*, IACR ePrint 2026/2337. Original submitted 2026-10-04; preprint, versioned mirror 2026-11-12. https://eprint.iacr.org/2026/2337 ; inspected PDF https://opencryptology.org/2026/2337/versions/20261112T011638Z.pdf . Primary formulas §§3–5, 7; author software artifact locator cited in source reference 17: https://github.com/victorshoup/bandwidth-balanced-rbc-artifacts/blob/v1/bandwidth-balanced-rbc-artifact.zip . Artifact not retrieved or pinned to an immutable commit; mirror PDF version identified by dated URL, not local file digest.

[2] Thomas Locher and Victor Shoup, *MiniCast: Minimizing the Communication Complexity of Reliable Broadcast*, EUROCRYPT 2025, ePrint 2024/571, https://eprint.iacr.org/2024/571 . Background source; no fresh full proof audit.

[3] Thomas Locher and Victor Shoup, *Improving the Round Complexity of MiniCast*, ePrint 2025/779; published under revised title *Towards Reliable Broadcast with Optimal Communication and Round Complexity*, SPAA 2026 (publication information from [1] reference list). https://eprint.iacr.org/2025/779 . Adjacent control, not a source-verified weighted construction here.

[4] Shrestha et al., *Optimistic, Signature-Free Reliable Broadcast and Its Applications*, ACM CCS 2025; corrected arXiv version https://arxiv.org/abs/2505.02761v5 ; author correction notice https://www.losa.fr/research/ ; implementation locator https://github.com/qyu100/SFSailfish ; proof repository https://github.com/nano-o/CCS-2025-specs-and-proofs . Corrected version and formal artifact must be pinned before WB7; not executed here.

[5] Alhaddad et al., *Balanced Byzantine Reliable Broadcast with Near-Optimal Communication and Improved Computation*, PODC 2022, https://eprint.iacr.org/2022/776 . Related equal-count control; no weighted transfer asserted.

[6] Category Labs, *RaptorCast: Designing a Messaging Layer*, May 2025. https://www.category.xyz/blogs/raptorcast-designing-a-messaging-layer (source locator from [1], not newly inspected).

[7] Tonkikh and Freitas, *Swiper: a new paradigm for efficient weighted distributed protocols*, PODC 2024, DOI 10.1145/3662158.3662799, https://eprint.iacr.org/2023/1164 ; Zinovyev, *Weight reduction in distributed protocols: new algorithms and analysis*, DISC 2025, https://eprint.iacr.org/2025/1076 . Allocation background, not independently reproduced.

All new numerical tables derive from Appendix A or explicitly stated algebra. Primary-paper formulas are separate from the independent assumed-wire screen. The access blocker for the author's artifact and absence of exact serializers prevent a source-native finite-byte comparison. External source citations are locators, not declarations of deployed code or physical performance.

## Appendix A — Reproduction harness

Save the code block as `weighted_broadcast_screen_v0.1.py` and execute `python weighted_broadcast_screen_v0.1.py > weighted_broadcast_results_v0.1.csv`. Python 3 standard library only; exact rational arithmetic for selection and costs, decimal display to six places. Output consists of 18 allocation CSV rows and a comment-prefixed finite-wire sensitivity section of 18 rows. SHA-256 of script: `0b8dc11256a0b26e3d6443c5ef536cdc5842e3c1e443afdfefd29cbedbf7313d`. SHA-256 of output: `0fa7b30c275d12f1f1526d2cb4bbf0b6ae558a746754d0b445d8beff83207783`. The optimized/direct-repair sensitivity in §4.2 follows the stated formulas and is independently checkable with rational arithmetic; no network protocol is executed. The embedded script is byte-identical to the supplied standalone file.

```python
"""Independent analytical screen, not Shoup's implementation or a network benchmark."""
from fractions import Fraction as F
from math import ceil
import csv,sys
L=2148000
RAW=F(L*8,10**6)
FRAME=F(115,100)
B=RAW*FRAME
FIXTURES=[('A100',100,6,1),('C200',200,3,1),('B400',400,3,1)]

def qualifying(n,wh,wl,t):
    h=n//10; l=n-h; W=h*wh+l*wl
    # Minimal light count for each possible heavy count, strict inequality.
    return [(a,b) for a in range(h+1)
            for b in [max(0,(t*W-a*wh)//wl+1)] if b<=l]

def threshold(pairs,a,b):
    return min(x*a+y*b for x,y in pairs)

def cap_search(n,pairs,nu,cap=F(11,10)):
    # Exhaustive within the two-tier symmetric allocation family only.
    h=n//10; l=n-h; best=None
    for a in range(4*n//h+1):
        for b in range((4*n-h*a)//l+1):
            V=h*a+l*b
            if not V: continue
            k=threshold(pairs,a,b)
            if k<=0 or F(n*max(a,b),k)>cap*F(n,nu): continue
            key=(F(V,k),F(n*max(a,b),k),V,a,b,k)
            if best is None or key<best: best=key
    assert best is not None
    _,_,V,a,b,k=best
    return a,b,V,k

def prop(n,wh,wl,pairs):
    return wh,wl,n//10*wh+(n-n//10)*wl,threshold(pairs,wh,wl)

def balanced(n,nu): return 1,1,n,nu

def cost(n,main,rec=None):
    a,b,V,k=main
    c=[F(n*a,k),F(n*b,k)]
    if rec:
        x,y,U,j=rec
        c=[c[0]+F(x*V,k*j),c[1]+F(y*V,k*j)]
    return max(c), (c[0]+9*c[1])/10, F(V,k)

def wire(n,k,j,m):
    # Illustrative, padded GF(2^16) symbols, two-level Merkle, all n sends.
    d=(n-1).bit_length(); f=2*ceil(F(m,2*k))
    if j is None:
        relay=n*(64+8+32*d+f)+n*64
        sender=n*(64+8+32*d+f)
    else:
        g=2*ceil(F(f,2*j))
        relay=n*(64+8+32*d+f)+n*(64+8+64*d+g)+n*64
        sender=n*(64+8+32*d+f)
    # Equal-sized objects, equal rotation, all roles counted, per validator.
    return (F(relay)+F(sender,n))*B/m

def fmt(x): return f'{float(x):.6f}'

def main():
    writer=csv.writer(sys.stdout,lineterminator='\n')
    writer.writerow(['fixture','profile','main_h','main_l','main_V','main_K','rec_h','rec_l','rec_V','rec_K','max_relay_x','mean_relay_x','sender_initial_x','max_relay_Mbps_framed','aggregate_relay_Mbps_framed','mean_plus_rotating_sender_Mbps_framed'])
    for name,n,wh,wl in FIXTURES:
        p=qualifying(n,wh,wl,F(1,3)); q=qualifying(n,wh,wl,F(2,3))
        k=threshold(p,1,1); j=threshold(q,1,1)
        assert (k,j)=={'A100':(9,51),'C200':(41,121),'B400':(81,241)}[name]
        for label,m,r in [('balanced_CT',balanced(n,k),None),('balanced_MiniCast',balanced(n,j),balanced(n,k)),('exact_ratio_CT',prop(n,wh,wl,p),None),('exact_ratio_MiniCast',prop(n,wh,wl,q),prop(n,wh,wl,p)),('tier_cap_CT',cap_search(n,p,k),None),('tier_cap_MiniCast',cap_search(n,q,j),cap_search(n,p,k))]:
            mx,av,s=cost(n,m,r)
            writer.writerow([name,label,*m,*(r or ('','','','')),fmt(mx),fmt(av),fmt(s),fmt(mx*B),fmt(n*av*B),fmt((av+s/n)*B)])
        # Independent necessary upper bound on workload from payload-only max relay, assuming all instances.
        assert B*F(n,j)>23
    print('# Illustrative finite wire: balanced protocols only; each row Mbps mean rotating sender incl. relay')
    for name,n,wh,wl in FIXTURES:
        k=threshold(qualifying(n,wh,wl,F(1,3)),1,1); j=threshold(qualifying(n,wh,wl,F(2,3)),1,1)
        for m in [4096,16384,65536,262144,537000,2148000]:
            print(f'# {name},{m},{fmt(wire(n,k,None,m))},{fmt(wire(n,j,k,m))}')
if __name__=='__main__': main()
```

## Appendix B — Independent hostile review instructions

Return ACCEPT, ACCEPT WITH MINOR REVISIONS, REVISE or REJECT at research level only. Identify blocking findings and separate evidence gaps from arithmetic errors. Re-run Appendix A and compare digests. Independently inspect [1] §§2–5 and 7, not just its abstract, and verify the distinction between a weight guard, the required fragment count and actual possession. Check strict inequality thresholds for all fixtures; exact ratio allocations; the restricted search's completeness within its stated family; sender/relay/aggregate accounting; distinction between unoptimized bound and optimized costs; finite-wire assumptions and batch-origin arithmetic. Challenge the residential exclusion's precise scope, the no-double-counting rule, and whether reservation expiry is safe under the admitted-object asynchronous service model. Check that transport offloading does not silently transfer availability or voting authority. Attempt to falsify the proposed selection priorities and controls, especially where new data could overturn the small-batch ranking. Do not require physical qualification for research acceptance, but reject any claim that analytical calculations establish implementation readiness. Return concrete edits and any additional source controls needed before Paper 03.


<!-- END FROZEN PAPER 02 -->


---

<!-- BEGIN FROZEN PAPER 03: 03_Encoded_Dissemination_LOCKED_v1.0_tminusz.md; SHA-256 2c06bc130aaca37159ad175348a5d1bb8d099bc1d64d306e8fff512217b97a01 -->

# Encoded Dissemination
## Volume III — Paper 03: Push, Pull and Sparse Integrated DAGs
**Author:** TminusZ | **Version:** 1.0 | **Evidence cutoff:** 2026-12-03

**Status:** Independently ACCEPTED (research-level); locked v1.0 with two non-blocking clarifications. Conditional arithmetic and finite-byte stress screens reproduced; no protocol implementation, simulation or physical benchmark executed here. No protocol qualified, no change to consensus authorized. Companion to locked Papers 01 and 02 and Architectural Discrimination v1.0.

## Abstract

Dissemination and consensus cannot be optimized independently when the ordering rule relies on the propagation of availability evidence. Recent Starfish research demonstrates the value of encoded push under selective dissemination, but also reports a healthy-network bandwidth/latency trade-off. Bluestreak attacks a different bottleneck: dense metadata. Starfish Speed reduces the optimistic sequencing delay using strong possession votes, while its sparse research derivative attempts to combine both ideas. We compare source-defined mechanisms, explicitly separate the first transmission, repair, full-data reconstruction and metadata, and examine how unequal Zenon voting weights invalidate a direct count-based coding translation. A finite-wire screen shows that encoded repair may be significantly worse than full-object pull for small objects or minimal duplication, and better for sufficiently large objects under redundant full-copy delivery. Sparse ACKs can lower average cost while concentrating expensive leader bursts. We therefore recommend an ordered set of comparative experiments rather than the unproved composition of promising mechanisms. Independent Sentinels should first be tested as an authenticated, bounded transport tier, with no authority transfer; integrated DAG changes require distinct safety, liveness and resource proofs.

## 1. Inherited constraints and decision question

This paper inherits the exact locked bytes of Paper 01 (`20d8ba57ee4c6cb30e5493c8d52cd923f9126606d6f7a1c7aa94f3ae948ad9eb`), Paper 02 (`9f84256b941842b5e06843af6b56798de6cadf9d5b90b3c42db877beb43ecbee`) and Volume II (`fc8cf78d7ebc8a211b2ac5e593d166bcc7e4cd3414052c8d6e7ef40be7fb8ccc`). The local copies were inspected. Complete original RFC texts, private application code and approved current-chain vectors are not available in this working directory and remain WP0 dependencies. Preserve RFC-01 §9.1 custom-hybrid escalation, DII01–06, SDG-01–07, ZC-01–10, WP0–WP7, and the inherited constitutional requirements; none is superseded by this paper.

Our working question is not whether Starfish is faster than Mysticeti in a synthetic benchmark. It is which *delivery configuration* best preserves independent Zenon validation while reducing the maximum honest participant's service burden, especially under selective dissemination and slow peers. Separate T (transport), B (reliable broadcast), A (availability), and R (retention). A relay receipt is not a vote; a vote is not a canonical assignment; a committed header is not necessarily a sequenceable payload; ordered is not executed or durable. The protocol's evidence and time model determine the legal transitions.

Inherited workload: 2,000 native × 690 B/s, 500 Zeno × 1,024 B/s and 500 ZVM × 512 B/s = 2,148,000 raw bytes/s; framing multiplier 1.15 gives 19.7616 Mbps. This is a declared workload, not observed Zenon transaction size or throughput. The 25 Mbps egress cap with 2 Mbps reserved leaves 23 Mbps. Physical qualification also retains 100 Mbps ingress, per-direction framed control ≤15 Mbps, Pi 5/8 GB/NVMe power, RSS, writes and storage limits, 35 Mbps sensitivity, and the WAN conditions in Volume II. Full validators must still obtain all canonical bytes necessary to verify native effects and application input completeness. The application-facing Momentum cadence is not automatically the internal consensus cadence. ZVM integer-second strict parent timestamp and Zeno canonical assignment/Settlement semantics remain hard compatibility constraints.

## 2. Current primary evidence and candidate discrimination

### 2.1 Full-payload pull versus encoded push

The latest Starfish ePrint record, revised 2026-11-03, is titled *Making Uncertified DAG BFT Provably Live with Linear Payload and Quadratic Metadata Communication* [1]. Earlier copies carry the Starfish title. It analyzes the difficulty of sustaining uncertified DAG liveness when ancestors are selectively disseminated. Its push pacemaker and coded payload path address different aspects of that problem. The public IIP-2 [2] describes independent header checks, full-data origin transmission, Reed–Solomon repair shards, payload ACKs accumulated in later headers, and a linearizer which sequences sufficiently acknowledged data. A header is therefore not equivalent to a sequenceable payload. Merkle inclusion authenticates fragments, not the correctness of an arbitrary codeword; full/reconstructed payload validation against the agreed commitment is necessary before relying on it.

A useful distinction is that source-defined Starfish is not simply a Sentinel erasure-code multicast service. Its acknowledgment and sequencing rules affect the protocol's safety and liveness arguments. Replacing its native path with a worker receipt, or adding its sequencing rule to Mysticeti without the corresponding proof, is a new protocol change. A transport experiment can deliver the same signed messages without changing who signs, what possession means, or how order is derived. Its liveness argument still needs to account for the changed path and direct fallback.

[1] reports a 100-validator synthetic WAN comparison (about 257k vs 190k tx/s for Starfish vs Mysticeti, sub-second median in Starfish), and selective-dissemination experiments in which pull latency reaches tens of seconds and encoded push remains around two seconds. The paper's observational mainnet comparison reports requests −86%, p99 consensus latency −27%, well-connected validator consensus latency +16%, and bytes sent per sequenced byte +133%. These are author-reported evidence, not a controlled Zenon physical comparison. Do not infer that encoded push always reduces healthy traffic. The latest abstract and implementation specifications were inspected; the current ePrint PDF could not be opened in this session, so no full theorem audit or reproduction of those measurements is claimed.

### 2.2 Optimistic sequencing is not a new native payment FastPath

IIP-12 [3] adds a strong possession vote for the leader and every payload it acknowledges. The optimistic and standard paths have different sequencing behavior; a committed pending slot prevents later sequencing until its classification resolves via the protocol. The weak fallback is necessary. The protocol-version transition changes header and commit formats and ordering behavior. The source reports a 19-validator p50 change of ~206 to ~174 ms for transaction commit, with block commit ~181 ms in both modes; this is not independent spendability or a full execution benchmark. The proposal reports merged implementation and mainnet activation from protocol version 35; we have not independently verified a live network state snapshot.

This is distinct from a separate transaction FastPath: an integrated optimistic availability/sequencing improvement can advance the general ordered stream, but cannot bypass unresolved earlier slots, validity, execution, persistence or application-specific confirmation. Do not mix base and Speed linearizers at an unversioned boundary. Test parity, not simply equal block digests.

### 2.3 Sparse metadata and the hidden availability problem

The inspected Bluestreak mirror [4] describes a count-based, partially synchronous construction with n=3f+1, a sparse ordinary header and richer leader references. A sparse ancestry alone does not establish the certification claim; its recipient must retrieve and verify missing votes before relying on that claim. It uses a pull pacemaker with an explicit liveness argument (also discussed for Mysticeti's ordering rule). Its reported committee scaling test uses emulated ten-region delays, c5d.xlarge (4 vCPU, 8 GiB), 4,000 tx/s. The authors report about 320 B mean metadata at 400 validators against 13 KB for Mysticeti and comparable or better median latency. These are observed under their own representations and experiment, not the hypothetical compact dense versus sparse Volume II wire figures. Section 7 expressly identifies a need to extend the availability argument when combining sparse history with Starfish. That is the principal proof gap for SD5.

The shared Rust research repository [5] documents nine modes, a full-mesh TCP baseline, configurable push/pull, and different storage/authentication settings. Sparse-Starfish-Speed is explicitly WIP: ACK representation is concentrated in leaders and strong voting helps derive omitted acknowledgments. The repository distinguishes healthy and worst-case metadata complexity; its current table lists quadratic/cubic for the sparse mode and quartic/quartic for its standard Starfish and Starfish-Speed modes, as per-round metadata accounting in that harness. Do not conflate those columns with the asymptotics of alternative compressed-certificate variants in [1]. The research harness excludes ledger execution. For WP0, archive exact revisions and manifests, not just mode names. The source README is a discovery record, not a verified build or full code audit. Its `--block-authentication` option separates ed25519-consensus, blst BLS, and SLH-DSA-SHA2-256s/f from consensus mode; use the actual supported combinations for separate Horizon C/Q profiling, not as proof that every mode is interchangeable.

### 2.4 Comparative register

| ID | Complete source-defined control or proposed research configuration | What must be preserved | Principal discriminator |
|---|---|---|---|
| E0 | P0 existing Momentum, D0 direct | Native validity, author identity, canonical effects | Actual Go/Rust baseline and direct admission |
| E1 | E0 plus independent Narwhal-inspired T workers | Same signed input and voting semantics; D0 fallback | Whether moving transport reduces peak Pillar egress without moving trust |
| E2 | Corrected Mysticeti, native pull | Actual liveness conditions and causal history | Selective-dissemination requests, bytes and queue age |
| E3 | Corrected Mysticeti, source-supported push or delayed-push mode | Same ordering decisions; correct pacemaker and references | Full-payload repeated sends vs lower tail delay |
| E4 | Starfish source-native encoded push | Header/payload separation, valid codeword, native ACK and sequencing rule | Actual coded repair costs, nonsequenceable backlog |
| E5 | Starfish Speed source-native | E4 plus valid strong/weak classification, pending resolution and versioned sequencing | End-to-end benefit under missing acknowledged payloads |
| E6 | Bluestreak native sparse pull | External-to-ancestry vote/claim checks, pacemaker | Missing vote fetch, concentrated leader burst |
| E7 | Sparse-Starfish-Speed research WIP | Sparse claims and reconstructed ACKs proven sound, strong/weak semantics | Coupled sparse-availability proof; not a qualified combination |
| E8 | Starfish-BLS / Mysticeti-BLS, source-defined modes | Certified claims and actual authenticated encoding; same relevant safety | Signature verification, metadata, key/algorithm assumptions |
| E9 | Autobahn native lanes/cuts, Mahi-Mahi native async control, Narwhal–Tusk certified control | Original per-mode availability, timing and retrieval guarantees | Compare complete native alternatives, not arbitrary adapters |
| E10 | CT / MiniCast / sender-aware WB5, per locked Paper 02 | Weighted RBC guards and reconstruction/recovery | Separate B-layer control, not an implicit replacement for E4/E5 ACKs |

E7 is a distinct research object; it neither inherits E6's sparse proof unmodified nor qualifies a custom hybrid. E8 is optional for evaluating source-compatible metadata compression; standard and aggregate authentication are not interchangeable, including any future PQ policy. Dugong is retained as an adjacent ordering comparison harness only. The original locked ordering shortlist remains in effect. Paper 06 may recommend a prototype track or measured comparative experiment; changing the consensus shortlist requires the existing explicit escalation and review rules.

## 3. Weighted availability: the first hard blocker

### 3.1 Full-payload possession versus fragment possession

For equal-count n=3f+1, a quorum of 2f+1 ACKs with at most f faulty holders implies at least f+1 honest ACKs. A code with threshold f+1 is a natural bound if each honest ACK holder is obliged to retain/serve its distinct shard. IIP-2 ACKs follow availability of transaction data, not arbitrary receipt of a shard. A strong vote in IIP-12 is even more specific: full possession of the leader payload and all acknowledged payloads. Do not weaken either to a generic fragment receipt.

For the inherited stake fixtures, let Q have weight >2W/3 and F have weight <W/3. The necessary bound for a one-distinct-shard-per-identity retention design is min |Q\\F|. It is not the number of validators needed to reach >1/3 weight. Appendix A independently enumerates corrupt and honest heavy/light counts; without loss for this minimization all corrupt identities are included in Q (adding corrupt identities cannot increase the honest count and can only help the guard). For each corrupt count and honest-heavy count, find the minimum nonnegative integer honest-light count that strictly qualifies. Search all feasible counts; no assumption of a particular quorum distribution.

| Fixture | Honest identity minimum | Example (corrupt heavy, light; honest heavy, light) | Illustrative count threshold floor((n−1)/3)+1 | n / honest minimum |
|---|---:|---|---:|---:|
| A100 | 9 | 0,47;9,0 | 34 | 11.111111 |
| C200 | 42 | 0,79;20,22 | 67 | 4.761905 |
| B400 | 82 | 0,159;40,42 | 134 | 4.878049 |

The count column is an arithmetic reference only: C200 is not n=3f+1; no source theorem is extrapolated to that committee. For A100, corrupt weight 47 <50 and nine heavy honest identities contribute 54, total 101 >100. There can be only nine guaranteed honest ACK identities despite a stake-qualified quorum. The analogous C200/B400 weights are 79+82=161>160 and 159+162=321>320. This falsifies using the count-based threshold unchanged *if* the new weighted design relies on those honest holders each retaining only one distinct shard. It does not falsify recovery from honest full-payload holders: such holders could re-encode and serve multiple indices, but that changes the retained state and bandwidth/service obligation and needs a new argument. One must not claim a 11.11× wire expansion for every Starfish transfer from this storage calculation alone.

### 3.2 Independent Sentinel custody cannot inherit the Pillar quorum theorem

A different custody set S with an independently justified fault bound and assignment might allow a larger reconstruction threshold, but an ACK generated by a Pillar must have the meaning required by the consensus theorem. If the Pillar acknowledges based on S evidence rather than actual local possession, the composed theorem must show why the resulting evidence is sufficient for ordering and recovery. An honest Sentinel may still share a failure domain with another. Operators, hosting/AS, epochs, assignments, adaptive compromise and release policies belong in the security model, not a reward assumption.

Safe candidate paths: (a) maintain original per-Pillar possession and voting rules; relay transport moves only bytes; (b) compare source-native weighted RBC from Paper 02 under its own guards; (c) separately design and prove S evidence with recovery and canonical retention, subject to explicit approval and all gates. Option (a) can be investigated without changing consensus semantics. Option (c) is not automatically authorized by the current research.

## 4. Cost accounting: conserved bytes and origin concentration

### 4.1 Direct origin floor and the independent-worker opportunity

The source of each input must get bytes to its recipients. Consider n validators, one origin initially holding an object, every other validator obtaining one full copy directly from that origin. Exclude external clients, framing except inherited multiplier, and all header, repair and control bytes. If origin i supplies fraction s_i of the total framed stream B, its direct upload is (n−1) s_i B. Under uniform origins the mean per validator is (n−1)B/n. This is a lower-bound scenario for this topology, not a bound on every overlay. If clients are external and all n validators require delivery, the inherited nB aggregate full-copy provisioning model still applies. In this origin-local model count only n−1 physical transfers, not an additional local send.

| Fixture | Uniform origin egress Mbps | Remaining of 23 Mbps | Max origin share fitting 23 Mbps | One concentrated origin Mbps |
|---|---:|---:|---:|---:|
| A100 | 19.563984 | 3.436016 | 1.1756% | 1,956.3984 |
| C200 | 19.662792 | 3.337208 | 0.5849% | 3,932.5584 |
| B400 | 19.712196 | 3.287804 | 0.2917% | 7,884.8784 |

At B400, uniform share is 0.25%; even a small sustained concentration exceeds the modeled budget before control. A fixed origin need not be a leader: any high-volume author or service can create a hotspot if its worker directly fans out all data. The result motivates worker fanout, parallel origins, bounded batches and diversified paths. It does not imply that raw transactions must be evenly spread across Pillars, or that an untrusted worker can certify its own input. Dispersal to multiple relays introduces additional physical transmissions which must be counted. Preserve Paper 01's final-hop fork: S≥344 at residential 23 Mbps (optimistic service floor with 400 external full copies); S=50 or 100 requires mean 158.0928 or 79.0464 Mbps final-hop egress before any other work. A worker tier with those budgets must be measured and economically audited, not assumed free.

### 4.2 Conditional repair model: when does coding win?

We isolate one object m bytes, origin local, x of n−1 peers receiving one full copy initially, u=n−1−x peers missing data. We assume the other peers eventually recover; do not infer that the specific selective-delivery schedule itself establishes the source protocol's safety or liveness. Direct phase sends x copies. Pull case: each missing peer receives d full copies (d≥1; d−1 represents completed redundant data deliveries, not request count). Coded case: each missing peer receives q distinct authenticated shards of a valid (n,k) code, q≥k; enough valid indices and capable senders must actually be reachable. The model is intentionally a conditional traffic comparison; it is not a Starfish implementation, topology, or exact theorem bound. It does not allocate sends to providers; max upload can be higher or lower for the same aggregate. It excludes the initial formation of shards at separate providers, if required, ACKs, headers, partial transmissions, requests and retransmits. Source holders may derive shards locally from full payload, but must budget CPU and persistence. If pre-distribution or duplicate physical transmissions occur, add those bytes separately.

Use a 64 B illustrative envelope per full copy; each shard also incurs 8 B bookkeeping and 32 B per Merkle sibling for a padded binary tree of depth ceil(log2 n). The fragment uses padded 16-bit symbols: f=2 ceil(m/(2k)). Let p=64+8+32 ceil(log2 n). The raw payload-path wire budgets are:

```
P = x(m+64) + u d(m+64)
C = x(m+64) + u q(f+p)
```

For u>0, coding wins in this screen iff d > q(f+p)/(m+64). Multiplying both by 1.15 leaves this ratio unchanged; the table displays raw bytes divided by raw object size, across the whole object distribution, not per-node Mbps or storage expansion. If k shards reconstruct locally, do not add an additional full transmission of the reconstructed bytes on the same receiver. If the receiver then actually sends a full copy, count that distinct transfer. Uniform multiplicative compression is not credited; real authenticated bytes and wire capture must replace the envelope.

B400 example: k=82 from §3's conditional weighted one-shard retention bound, x=199 and u=200. Values rounded to 3 decimals. This is not Starfish's actual codec or required quorum threshold; it is a stress sensitivity for the proposed one-shard authority model.

| Object m | Pull d=1 | Pull d=2 | Pull d=4 | Coded q=82 | Coded q=123 |
|---:|---:|---:|---:|---:|---:|
| 4,096 B | 405.234 | 608.359 | 1,014.609 | 1,843.711 | 2,664.512 |
| 65,536 B | 399.390 | 599.585 | 999.976 | 489.478 | 634.619 |
| 537,000 B | 399.048 | 599.071 | 999.119 | 410.055 | 515.571 |

At 4 KiB even four completed full copies per missing peer are cheaper than exactly 82 separately authenticated shards. At 64 KiB, coding with q=k beats d=2, but q=123 loses. At the illustrative 537 kB aggregate quarter-second batch, q=82 or q=123 beats d=2, neither beats perfect d=1. The 537 kB input is a *network-wide* aggregation sensitivity (2.148 MB/s ÷4); it is not assumed that every one of 400 authors generates a 537 kB block at 4 Hz. Uniform per-author raw input at that cadence is ~1,342.5 bytes; source block/batch size, aggregation wait, admission and origin distribution are critical. For one raw batch m, minimum d for coded advantage is floor(q(f+p)/(m+64))+1, with strict comparison; no universal crossover or healthy traffic prediction. The code enumerates 4 KiB, 64 KiB, 537 kB and 2.148 MB, d∈{1,2,4}, q=k or ceil(1.5k) capped at n, for all three fixtures. A small q does not make a shard path feasible when providers are missing.

Consequences: (1) no unconditional choice of push over pull based on asymptotics; (2) test useful-push suppression of redundant data rather than full causal push indiscriminately; (3) compare actual delivered and wasted bytes, not just counts of requests; (4) batch small items only if end-to-end latency and fairness pass. Source-native coded push may realize a different pattern and cost than this model. The correct response is trace-based testing, not replacing its proof with this budget.

## 5. Sparse ACKs: average savings versus leader concentration

An ACK reference count and a consensus ancestry reference count are different quantities. In the research repository sparse mode, omission/derivation of ACKs is a semantic change, not just serialization. To show the potential concentration independent of an exact source wire layout, assume each dense vertex includes a explicit ACK references of e bytes each, r=4 rounds/s, one vertex per participant per round, direct fanout to n−1 other peers. The sparse comparison puts the same a references only in the single leader's vertex and ignores the non-leader bit/claim overhead, which is nonzero in any implementation. No claim that the two encodings convey equivalent evidence. This synthetic list-only accounting charges the same bytes per leader occurrence; dense each round, sparse one turn in n under uniform rotation.

Dense per-author steady ACK list rate = 8h r (n−1)ae/10^6 Mbps; sparse per-author mean = dense/n; leader burst = h(n−1)ae bytes, or 8 times that divided by 10^6 Mbps averaged over a whole one-second window containing the single burst. Here h=1.15. At B400 with a=400:

| Reference assumption | Dense ACK list only, steady Mbps | Sparse ACK list only, uniform mean Mbps | Sparse leader's single burst, framed Mbit | Seconds to transmit burst at 23 Mbps, no other traffic |
|---|---:|---:|---:|---:|
| 32 B | 187.944960 | 0.469862 | 46.986240 | 2.042880 |
| 56 B | 328.903680 | 0.822259 | 82.225920 | 3.575040 |

This is not the actual Sparse-Starfish-Speed header size or measured bytes. e=32 and 56 are sensitivities for digest-only and larger reference representations; neither implies a complete ACK serialization. Both burst service times exceed the 250 ms target interval even if other work is stopped; under the mixed direct-origin path the remaining budget would be much smaller. The 32 B mean looks harmless while the leader role can be impossible at its cadence on a direct residential fanout. If a=100, the burst costs fall by 4×, still 0.511 or 0.894 seconds at 23 Mbps in these models. A common transport tier might redistribute authenticated copies, but introduces new first-hop traffic and failure modes. Model leader chains, duty clustering, actual ACK batching, compression, forwarding and recovery before choosing a sparse encoded architecture. Do not count a forwarded ACK twice as both physical control and separate availability traffic unless distinct transfers occur.

The README's small local illustrative benchmark [5] used ten validators, 1,000 TPS, 60 s, WAN emulation, random payloads, RocksDB and LZ4. It lists p50 transaction latency of 475.2 ms (Mysticeti), 473.0 ms (Bluestreak), 505.1 ms (Starfish Speed), 486.8 ms (Sparse-Starfish-Speed), and 621.6 ms (Starfish). Header medians differ; these are not weighted tests or a controlled same-transport comparison, and the modes are mutable. In particular the WIP mode does not outperform Bluestreak in that example. No reason to select it without proof and tail/resource evidence. Freeze exact source commits and benchmark settings before using these numbers in a decision.

## 6. Pending slots, data readiness and backpressure

The source-defined optimistic path can allow header decisions earlier than full stream sequencing. A single pending slot can block later payloads even if their local data is available. Treat sequence backlog separately from payload storage and control queues. Track t_submit, t_admit, t_header_verified, t_payload_verified, t_evidence_ready, t_ordered, t_sequenceable, t_executed, t_durable and t_consumer_verified for each object (some states may be reached in a different order per protocol; the trace cannot invent a canonical order). Track pending slots and head-of-line queue, actual missing bytes, bytes reserved/certified, duplicate/rejected items, and time to recover. In Starfish Speed, committed pending cannot be treated as skip to unblock a later slot. An incompatible sequence is a safety failure, not an acceptable timeout optimization.

For a pure service screen, assume input continues at L=2.148 MB/s while output stops for t seconds, every admitted byte remains pending, and all are subsequently serviced at μ=3 MB/s raw. Backlog L t; when new arrivals continue, ideal drain time L t/(μ−L). With no new arrivals, L t/μ. These are analytical fluid bounds for this byte service model, not CPU or end-to-end latency predictions, and do not add header, proof, index or retention overhead. The 3 MB/s service rate is inherited as a sensitivity, not a measured Starfish or Zenon execution rate. Admission may instead stop at the credit cap; then backlog is lower at the cost of refused/deferred input and must be measured accordingly.

| Stall | Raw backlog | Drain with live arrivals | Drain with no new arrivals |
|---:|---:|---:|---:|
| 2 s | 4.296 MB | 5.042 s | 1.432 s |
| 10 s | 21.48 MB | 25.211 s | 7.160 s |
| 60 s | 128.88 MB | 151.268 s | 42.960 s |
| 600 s | 1,288.8 MB | 1,512.676 s | 429.600 s |

Inherit `B_reserved + B_certified <= W_avail` and unique reservation, `maxCertifyOrder`, canonical expiry/recoverable replacement and idempotent release semantics. Count in-flight fragments, proofs, queued repair and pending metadata against the applicable budget; if the actual capacity includes distinct budgets, explicitly prove their coupling and bound each. Do not discard previously certified live obligations on local timeout. A rejected or unadmitted input is not sequenced by merely observing a relay copy. At saturation, stop admitting new work under the canonical policy, isolate per-origin and per-domain abuse, preserve reserved service for already admitted objects and native direct fallback. Specify restart persistence, tombstones and replay protection before claiming boundedness. Under asynchrony, a finite timeout is neither a proof of absence nor a general right to release. Test stalls alongside churn, repair, and lagging execution rather than assuming a responsive network. Distinguish bounded admission from liveness for admitted requests.

## 7. Proof obligations and falsification experiments

### 7.1 Obligations before any candidate is qualified

| ID | Question | Failure condition |
|---|---|---|
| ED1 | Header/data and domain binding | Same header yields incompatible validated canonical payloads, forged index/epoch, invalid codeword accepted, or equivocation changes settled history |
| ED2 | Weighted availability | Admitted adversarial schedule leaves fewer correct retrievable shards/full holders than required; a count-only proof is used under weighted faults |
| ED3 | Sparse claim completeness | A reference or strong classification is accepted without verifiable supporting votes/ACK commitments; two honest views sequence different prefixes |
| ED4 | Pending resolution | A committed pending slot is skipped, output diverges, or post-stabilization service remains stalled despite the source proof's premises |
| ED5 | Transport independence | A Sentinel can manufacture eligibility, suppress an already admitted canonical input permanently under the declared fault model, or direct fallback is unaffordable/unavailable under its declared assumptions |
| ED6 | Boundedness and churn | Unbounded reserved/certified state, unsafe expiry/pruning, lost admitted object across restart/epoch, or repair crowds out promised live obligations |
| ED7 | End-to-end semantics | Any ZC-01–10 failure, mismatched native effects/receipts, missing Zeno assignment/evidence, inconsistent ZVM inbox or unauthorized timestamp/cadence change |
| ED8 | Physical economics | Any applicable resource cap fails, or service concentration/cost is externalized without measurement and an explicit accepted alternative policy |

ED1–8 supplement existing gates, not replacements. They are NOT RUN as implementation gates. The numerical examples are potential disqualifiers for specific modeled configurations, not proof of protocol failure. Fault models must distinguish static/dynamic corruption, weighted membership, independent custody, delivery timing and fair service. For a source theorem expressed in equal-count n=3f+1, establish a native unweighted control first (e.g., 100, 199 or 202, 400 as appropriate) then a separate weighted variant, not a silent parameter change. For partial synchrony evaluate after stabilization with measured bandwidth/processing constraints consistent with the proof's delay assumption. For Mahi-Mahi do not infer bounded liveness under arbitrary delay or replace its coin. For Autobahn preserve native lane prefix proofs. All new wire encodings must be canonical, versioned and reject malformed fields.

### 7.2 Experimental sequence

WP0 and WP1 continue concurrently; no new deployment changes. Freeze source version, repository commit/tree and build artifacts, code path and enabled flags, exact fixtures including Zeno/ZVM maintainer vectors, and network traces before comparisons. Pin [1] current theorem, [4] exact revision, [5] implementation and [3] implementation mapping; acquire the actual IOTA benchmark code and source-native ACK/shard layouts. No source code modification or independent protocol run is represented here.

SD4a: reproduce source-native E2–E6 in matched equal-count settings, fixed and random realistic payloads, compression off/on with byte accounting, same storage configuration and explicit durability policy. Also reproduce separate corrected pacemaker and source-supported `pull`, `push-causal` and `push-useful` modes; `push-useful` uses cordial knowledge tracking and is identified by the README as the production iotaledger/iota strategy. Treat it as the production baseline, not indiscriminate causal push. A README flag alone is not proof of protocol composition; document what changes. Use paired fault schedules/seeds; compare per-node distributions and worst observed values. Retain E0/E1, E9 and E10 as references. SD4b: independently verify weighted guards and possession/retention semantics before weighted stress. SD5: examine E7 in its exact WIP version; construct claim/ACK dependency traces and require a proof or explicit unproved gap before comparison. Do not deploy a research hybrid. E8 can test actual serialization/verification trade-offs, using the swappable block-authentication flag for separate Horizon C/Q work packages where supported; prove compatibility, do not infer it from the flag.

Transport topology submatrix: full mesh; authenticated independent workers with source-native eligibility unchanged; worker relay with nonexclusive direct fallback; native useful-push versus causal-push versus pull where proof-compatible. Sweep worker population 50/100/200/344/400, provisioned and residential budgets, 25/35 Mbps Pillar egress, load 0.5×/1×/1.25× target, actual 4 KiB–2.148 MB object sizes and 1/2/4 Hz policies. Use equal and skewed origins; 537 kB network-wide batch must not be multiplied by the number of origins. Test after stable warmup, overload and recovery; measure 1 s and 60 s windows and individual burst drain, with declared queue caps. Start with deterministic schedule tests, then simulation, then shaped WAN, and inherited physically instrumented validating/voting Pi 5 peers. At least three such full validators must participate in the large mixed-role testbed. No fabricated benchmark data.

Fault schedule must include selective dissemination of headers separately from payloads; valid headers with unavailable data; equivocation and inconsistent commitment; invalid or repeated fragment indices; missing vote claims beyond a sparse ancestry; slow or offline origin, leader and worker; strong-vote omission or delayed acknowledged payload; pending followed by otherwise ready slots; old epoch messages; restart mid-dispersal; correlated operator failures; full credit window and direct-fallback competition; recovery storms and delayed application consumers. Define bounded attacker traffic assumptions separately from unbounded adversarial scheduling; monitor honest-service traffic so Byzantine egress is not incorrectly charged as an honest guarantee. Record accepted/rejected input traces, not just transaction count.

Metrics: aggregate *physical* bytes by unique transfer and phase; max/p95/p50 honest-node egress and ingress by role and window; useful/deduplicated payload bytes, complete repeated copies, partial transfers and shard/proof/header/ACK/request bytes separately; origin share and leader burst; authenticated reconstruction and encoding CPU, queue age and drops, post-stall drain, storage and writes, power/RSS; p50/p95/p99 and max observed native verified spendability; separately Zeno assignment-ready and ZVM reproducible canonical inbox times. Normalize by distinct accepted input bytes and execution outputs, not by all generated synthetic transactions. Report failed and censored observations, unfilled queues and retention growth. Compare actual all-role cost and operator concentration, including Sentinel service, not just a better-looking Pillar counter.

### 7.3 Decision rule carried into Paper 06

First retain E1 as the least-semantic-change data-plane experiment, with native eligibility and direct fallback. This is an engineering priority, not a recommendation to deploy a particular Narwhal certificate system. Compare E2/E3/E4/E5/E6 as distinct source-native configurations. The encoded family earns priority over a proof-compatible pull/control profile if it eliminates observed selective-delivery tail failures under the same declared fault and service model while passing every inherited cap and not worsening accepted input completeness or independent validation. If both pass, report Pareto trade-offs in healthy traffic, tail latency, maximum-node bandwidth, CPU, storage, cost and operational complexity. Do not introduce an unsupported numeric tolerance or choose by average TPS alone; Paper 06 must pre-register any quantitative preference margins, in addition to the hard inherited gates, before physical comparison. If no profile passes, recommend a bounded, falsifiable comparative experiment and record the exclusions; custom hybrid escalation only by the prior authorization procedure.

Sparse-Starfish-Speed deserves a targeted proof-and-artifact investigation, not unconditional promotion. A successful source-native Bluestreak proof does not automatically establish sparse ACK availability; Starfish's payload guarantee does not establish missing vote availability. Conversely, if the source-compatible transport and compact corrected ordering control meet the requirements, adding an integrated coded DAG may be unnecessary. Keep Balanced MiniCast as a weighted broadcast comparator, not as an assumed Starfish repair algorithm. The sender-aware variant, allocation and finite-message reversal established in Paper 02 remain independent discrimination inputs.

## 8. Findings and disposition

1. Encoded push is a credible integrated alternative with real deployment evidence in another network, but higher normal-case bandwidth is possible. Its main benefit is controlling selective-dissemination amplification and tail failure, not automatically reducing every byte counter.
2. A weighted ACK does not guarantee the count-based honest fragment population. A100 can imply only nine honest ACK identities. Preserve full possession or independently justify custody and recovery under the intended weighted model.
3. Perfect one-copy pull wins the illustrative finite repair screen; coded repair gains when enough costly full-copy duplication is avoided. Small objects, shard-proof cost, oversending and actual batch formation can reverse that ranking.
4. Sparse metadata can hide a concentrated leader service cost even when average per-author ACK cost is small. Measure role windows; shifting work to provisioned workers is not eliminating it.
5. Faster optimistic header/commit timing does not bypass pending sequence resolution, bounded admission, execution, durability or Zeno/ZVM replay.

**Research disposition:** prioritize proof-compatible transport comparison (E0/E1) and matched source-native corrected Mysticeti, Starfish, Starfish Speed and Bluestreak (E2–E6), retain E9/E10 controls, and investigate E7's proof gap explicitly. No candidate qualified, no selection of consensus or custody, no change to the locked Volume II conclusions. Paper 04 will address independent retention, repair, pruning and epoch transitions rather than assume the hot-path ACK provides indefinite history. The final recommendation in Paper 06 and the assembled master require independent hostile review.

## 9. References and evidence record

Accessed December 3, 2026; URLs are source locators unless explicitly versioned. No immutable repository pin or clean build was established for this paper. Source-native proof, wire layout and hardware verification remain WP0/SD4/SD5 work. No claimed access to private application code.

[1] N. Polyanskii, S. Mueller, I. Vorobyev, *Making Uncertified DAG BFT Provably Live with Linear Payload and Quadratic Metadata Communication*, ePrint 2025/567, last revision November 3, 2026, originally received March 28, 2025. https://eprint.iacr.org/2025/567 . Latest abstract/metadata inspected. Current direct PDF inaccessible; earlier title not substituted for current theorem.

[2] N. Polianskii, *IIP-2: Starfish Consensus Protocol*, created 2025-04-16, active. https://iotaledger.github.io/IIPs/iips/IIP-0002/iip-0002.html . Public specification inspected, including data manager, encoder and linearizer. IOTA public architecture description: https://docs.iota.org/about-iota/iota-architecture/consensus . Deployment reported by project, not independently node-verified.

[3] N. Polianskii and I. Vorobev, *IIP-12: Starfish Speed Consensus Protocol*, created 2026-05-18, active. https://iotaledger.github.io/IIPs/iips/IIP-0012/iip-0012.html . Specification and reported 19-node comparison inspected; PR locator https://github.com/iotaledger/iota/pull/11691 (not code-audited).

[4] N. Polyanskii, I. Vorobyev, S. Müller, *Bluestreak: Uncertified DAG BFT with Sparse Metadata*, ePrint 2026/898, originally submitted May 7, 2026. https://eprint.iacr.org/2026/898 ; https://opencryptology.org/2026/898.pdf (mirror, inspected 53-page version, title/abstract checked visually; source registry reports October 7 update and November 14 verified upload, https://opencryptology.org/2026/898 ). Sections 1–2 and evaluation/discussion excerpts inspected; not a full proof audit. Exact PDF digest and revision lineage outstanding.

[5] IOTA Foundation, Rust DAG BFT research benchmarking framework, https://github.com/iotaledger/starfish . README inspected, protocol, dissemination, storage, cryptography and dryrun tables. Mutable main, WIP Sparse-Starfish-Speed; source pin, code audit, exact serializers and independent build outstanding. This is not the same artifact as deployed IOTA. See https://blog.iota.org/why-starfish-matters/ for project context.

[6] G. Danezis, L. Kokoris-Kogias and A. Sonnino, *Dugong: Composing Uncertified DAG Consensus*, arXiv:2611.27473, 2026-11-20. https://arxiv.org/abs/2611.27473 . Inherited adjacent ordering-harness candidate, not data-plane qualification.

[7] Locked Volume III Papers 01–02 and Architectural Discrimination v1.0, digests in §1. Inherited workload, security fixtures, constraints, and qualification gates. Paper 02 independently audits Shoup, *Bandwidth-Balanced Reliable Broadcast in Stake-Weighted Networks*, ePrint 2026/2337, https://eprint.iacr.org/2026/2337 . Do not replace its source-specific accounting by the conditional repair screen here.

## Appendix A — Reproduction harness

Save the following block as `encoded_dissemination_screen_v0.1.py`. Execute `python encoded_dissemination_screen_v0.1.py > encoded_dissemination_results_v0.1.csv`. Python standard library only; exact rational arithmetic, displayed to six decimals. Column meanings: quorum = count-reference k, weighted minimum k, witness; metric1/2 = count/weighted n/k; origin = uniform egress, remaining budget, fractional (not percentage) max share, concentrated egress; recovery = object bytes, full-copy multiplicity d, shard count q; metric1/2 = P/m,C/m, metric3=C/P, metric4=(C−P)/m; ACK = a,e,r; metric1/2 = dense/sparse mean Mbps, metric3=single framed burst Mbit, metric4=ideal burst service seconds; stall = duration seconds; metric1=raw backlog bytes, metric2/3=drain seconds with/without ongoing arrivals. All numbers are conditional arithmetic; no messages are sent and no protocol is simulated. Harness and output SHA-256 recorded below.

Script SHA-256: `8bdb47d18b86679609c924e5333b23a7014da1c3d948f3221f77a6aaa703ed1d`. CSV SHA-256: `417f49bd7175624a38553f6a98d80cf2f3eed95770dab2844a8679aefc3b916e`.

```python
"""Conditional analytical cost screens, not protocol simulations. Decimal Mbps; exact rational arithmetic."""
from fractions import Fraction as F
from math import ceil
import csv, sys
B=F(197616,10000) # framed mixed payload Mbps
L=2148000
H=F(115,100)
R=F(23)
FIXTURES=[('A100',100,6,9),('C200',200,3,42),('B400',400,3,82)]
def fmt(x): return f'{float(x):.6f}'
def rate(b,r=1): return F(b*r*8,10**6)*H

def quorum(n,heavy,k):
    h=n//10; l=n-h; W=h*heavy+l
    # minimum honest identities among all possible weight-qualifying quorums and corruptions
    best=n+1; witness=None
    for a in range(h+1): # corrupt heavy, b corrupt light
        for b in range(l+1):
            cw=a*heavy+b
            if 3*cw>=W: continue
            for c in range(h-a+1): # honest heavy in quorum
                d=max(0,(F(2*W,3)-cw-c*heavy)//1+1)
                if d<=l-b and c+d<best:
                    best=c+d; witness=(a,b,c,d)
    assert best==k
    return best,witness

def recovery(m,n,k,x,d,q):
    # One origin already has m; x of its n-1 peers get one full copy.
    # Remaining u peers either pull d full copies or each receive q distinct shards.
    # All q are charged; q>=k. This is conditional on shard reachability.
    assert 0<=x<=n-1 and d>=1 and k<=q<=n
    u=n-1-x
    f=2*ceil(F(m,2*k)); proof=64+8+32*(n-1).bit_length()
    # Raw wire model, excluding header/vote traffic; each full copy has 64 B envelope.
    direct=x*(m+64)
    pull=direct+u*d*(m+64)
    coded=direct+u*q*(f+proof)
    return pull,coded

def main():
    w=csv.writer(sys.stdout,lineterminator='\n')
    w.writerow(['section','fixture','parameter1','parameter2','parameter3','metric1','metric2','metric3','metric4'])
    for name,n,h,k in FIXTURES:
        actual,wi=quorum(n,h,k)
        countk=(n-1)//3+1
        w.writerow(['quorum',name,countk,actual,':'.join(map(str,wi)),fmt(F(n,countk)),fmt(F(n,k)),'',''])
        w.writerow(['origin',name,n,'equal_rotation','full_direct',fmt(B*F(n-1,n)),fmt(R-B*F(n-1,n)),fmt(R/(B*(n-1))),fmt(B*(n-1))])
        for m in [4096,65536,537000,2148000]:
            for d in [1,2,4]:
                for ratio in [F(1),F(3,2)]:
                    q=min(n,ceil(k*ratio)); x=(n-1)//2
                    p,c=recovery(m,n,k,x,d,q)
                    w.writerow(['recovery',name,m,d,q,fmt(F(p,m)),fmt(F(c,m)),fmt(F(c,p)),fmt(F(c-p,m))])
        # Synthetic ACK list only: a distinct objects per list, 32 or 56 B refs.
        # One leader per round, all authors broadcast directly to n-1 peers.
        for a in [n//4,n]:
            for e in [32,56]:
                dense=rate((n-1)*a*e,4) # per-author continuous explicit ACK list
                sparse=rate((n-1)*a*e,4)/n # uniform average leader share
                burst=(n-1)*a*e
                w.writerow(['ack',name,a,e,4,fmt(dense),fmt(sparse),fmt(rate(burst)),fmt(rate(burst)/R)])
    for stall in [1,2,10,60,600]:
        backlog=F(L*stall)
        w.writerow(['stall','mixed',stall,'raw','',str(backlog),fmt(backlog/F(3000000-L)),fmt(backlog/F(3000000)), ''])
if __name__=='__main__':main()
```

## Appendix B — Independent hostile review instructions

Return ACCEPT, ACCEPT WITH MINOR REVISIONS, REVISE or REJECT at research level. Independently verify §1 baselines and source versions; challenge all source claims, especially the distinction between current Starfish ePrint and earlier versions, native full origin send versus coded repair, actual ACK possession, strong/weak quorum exclusion, pending-slot semantics and source-specific liveness. Inspect the original paper/implementation and WIP branch where accessible; report unavailable evidence rather than assume it. Check that this paper does not substitute a generic storage receipt for a protocol-specific availability guarantee or treat a WIP candidate as a qualified hybrid.

Re-run Appendix A byte-for-byte. Independently derive all weighted witness bounds and confirm the exact strict inequalities, including why the one-shard bound is conditional. Verify that the n−1 topology is distinguished from the n-copy external-origin floor; check origin shares, framed rates, coding padding and Merkle overhead, strict recovery crossover, the 537 kB aggregate-versus-per-author distinction, ACK leader bursts and mean accounting, and pending queue drain. Attempt to find counterexamples to the stated scope (e.g., full-payload retention, invalid codewords, multiple provider transmissions, uneven authors, incomplete delivery, nonuniform leader turns, or pending-slot abandonment). Check that the screen does not present any modeled quantity as a measured Starfish/Bluestreak serializer or benchmark. Review whether ED1–ED8 and the inherited gates provide falsifiable, measurable discriminators, whether unproven source composition is clearly marked, and whether the research priority gives Paper 06 an actionable path without prematurely selecting a protocol. Separate mathematical defects from uncompleted WP0/physical experiments. Require corrections and explicit dispositions before locking v1.0; no physical qualification implied by research acceptance.

## Lock disposition (2026-12-03)

Independent verdict: ACCEPT (research-level); N1 production push-useful baseline and N2 swappable classical/PQ authentication incorporated. No blocking findings. All arithmetic, tables and embedded harness retained unchanged. No protocol qualification or implementation authorization.


<!-- END FROZEN PAPER 03 -->


---

<!-- BEGIN FROZEN PAPER 04: 04_Self_Healing_Custody_LOCKED_v1.0_tminusz.md; SHA-256 9f1f0ba94ed841142ceeedda420582cf078f25d60dec75b2207cea8e23b7f139 -->

# Self-Healing Custody
## Volume III — Paper 04: Independent Retention, Repair and Safe Pruning
**Author:** TminusZ | **Version:** 1.0 | **Evidence cutoff:** 2026-12-03

**Status:** ACCEPTED AND LOCKED (research-level); independent review ACCEPT, N1–N2 incorporated. Source-defined mechanisms and conditional arithmetic screen; no implementation, theorem certification, physical benchmark or deployment approval. No protocol selected. All inherited gates remain open.

## Abstract

A Sentinel service that can relay a live transaction is not necessarily able to retain it, replace a failed holder, or reconstruct canonical history after successive membership changes. Storage expansion alone is therefore an inadequate discriminator. We compare full replication and one-dimensional Reed–Solomon controls with Walrus/RedStuff, the 2026 low-space/communication AVID construction of Locher and Pignolet, its minimum-storage-regenerating-code variants, and eAVID's post-dissemination pruning. We separate service guarantees, transient availability, persistent custody, clean handoff and destructive repair. Under a 30-day synthetic retained stream, 100 equal-assignment storage slots and the leading source terms, the two-dimensional low-complexity AVID alternative reduces modeled storage from 25.054 TB to 16.703 TB and single-slot repair communication from 0.418 TB to 0.251 TB relative to the RedStuff reference. The 1.8× storage variant trades lower steady storage for more repair traffic; an illustrative monthly cost crossing occurs at approximately 10.26 replacement-slot events per 100 slots when per-TB storage-month and repair-transfer prices are numerically equal. eAVID's pruning is attractive for responsive fixed committees, but its all-Done condition and limited extra-failure slack cannot be silently extended to mobile faults or epoch churn. No such screen establishes that independent Sentinel evidence may replace the possession required by an ordering protocol. We recommend a two-track experiment: keep live delivery proof-compatible and compare independent historical custody profiles on identical immutable segment manifests, with explicit bounded admission and canonical handoff. Final architecture selection remains Paper 06's task.

## 1. Scope and inherited commitments

Read with locked Paper 01 (SHA-256 `20d8ba57ee4c6cb30e5493c8d52cd923f9126606d6f7a1c7aa94f3ae948ad9eb`), Paper 02 (`9f84256b941842b5e06843af6b56798de6cadf9d5b90b3c42db877beb43ecbee`), Paper 03 (`2c06bc130aaca37159ad175348a5d1bb8d099bc1d64d306e8fff512217b97a01`), and Architectural Discrimination v1.0 (`fc8cf78d7ebc8a211b2ac5e593d166bcc7e4cd3414052c8d6e7ef40be7fb8ccc`). The frozen copies were inspected locally; original RFC text and private consumer code/vectors must still be frozen and verified under WP0. Nothing here overrides RFC-01 §9.1 custom-hybrid escalation, RFC-02/03, DII01–06, SDG-01–07, ZC-01–10, INV-05, or WP0–WP7. WP0/WP1 proceed concurrently.

The inherited declared mixed offered workload is 2,000 native payment-equivalents × 690 B + 500 Zeno events × 1,024 B + 500 ZVM events × 512 B per second, giving L=2,148,000 B/s raw; the illustrative framing factor 1.15 gives B=19.7616 Mbps. This is not measured chain data. All throughput and retention tables assume continuous full admission of this particular byte stream; actual admitted/committed bytes, duplicate objects, witnesses, headers, receipts, proofs, state snapshots and write amplification must be measured separately. No claim is made about actual historical storage capacity or emission budgets.

Retain 25 Mbps Pillar egress, 2 Mbps reserve, 100 Mbps ingress, 15 Mbps framed control cap per direction, 35 Mbps sensitivity, RTT 100–250 ms and the inherited physical Pi 5/8 GB/NVMe gates (6.5 GB process RSS, 1 TB active storage, 150 decimal TB/year host writes, specified power limits). Sentinel infrastructure may use provisioned hosting; its operating economics, independence and correlated failures remain mandatory. Full native validators still require full canonical input delivery. The aggregate 400-copy live delivery screen of 7.90464 Gbps is not replaced by the archive storage factor. Zeno's authenticated assigned-input context and ZVM's independent inbox derivation and public-Momentum timestamp semantics must survive cold retrieval. Do not require a Pillar to run an external VM/prover simply to qualify an archive profile.

Paper 04 studies R (retention) and its interaction with A (availability), not a new consensus. The canonical historical replay details and completeness verification belong to Paper 05. We use 30/90/365-day rolling stocks as analytical sensitivities, **not** a proposed deletion or maximum challenge window. If a required history is unbounded, the model must include the resulting linear growth, with an independently audited archive layer; a finite rolling cache alone cannot discharge that obligation.

## 2. Independent custody: what exactly is promised?

### 2.1 Four distinct objects and deadlines

| Object/state | Required property | Release condition |
|---|---|---|
| Live ingress object | Correct signed bytes; bounded admission | Canonical expiry if uncertified, or transfer to the next obligation |
| Consensus-eligible object | Protocol-specific evidence, including possession where required | Source-native safe release only; no replacement by a weaker custody receipt |
| Canonical segment | Exact reproducible ordered records and authenticated domain context | Recovery obligation continues until an authorized, demonstrably recoverable successor or expiry under an approved retention policy |
| Index/checkpoint/proof material | Authentic range, epoch, version, lookup and reconstruction context | Only when equivalent verification and replay rights are preserved |

An authenticated fragment is not proof of valid codeword encoding. A codeword commitment is not a certificate that enough distinct fragments are durably held. A valid old certificate is not a proof that its holders are alive now. A fresh retrieval proof is not evidence that all future clients will receive service or that canonical history is complete. A digest is not the data. Separate these predicates and time intervals in every profile.

The proposed R-layer descriptor extends the semantic inventory in Paper 01: object ID and exact canonical byte digest; network/domain, range and canonical order bounds; codec/version, original length/padding, indexed commitments and assignment policy; custody epoch and policy hash; source evidence type; reservation ID and `maxCertifyOrder`; retention obligation and its release authority; predecessor/successor links and handoff evidence. This is not an authorized on-wire schema. Canonical admission binds a finite obligation; `maxCertifyOrder` is an uncertified-admission expiry and must not be interpreted as the expiration of certified historical data. Keep signed custody promises distinct from eligibility votes.

### 2.2 Fault bound over actual assignments, not marketing identities

Let S be custody slots, O independent administrative operators, and F the allowed correlated physical/hosting/network failure sets. For each object, let I_i be the fragment indices that holder i is obligated to retain, C an admissible set of certified holders and A a fault coalition. A necessary condition for an MDS-based recoverable promise is

```
min_{C,A admitted by the policy} | union_{i in C \\ A} I_i | >= K.
```

Count distinct, correct, durably serviceable fragments (not receipt count), and require an authenticated binding to one valid codeword. For codes with locality or non-MDS reconstruction sets, substitute the exact rank/decodability condition; a cardinality bound alone is insufficient. The proof must quantify over actual assignment and reconfiguration, including overlapping operators, unavailable honest holders if modeled, and correlated failures. Stake and custody capacity may be separate, but independent distribution cannot be assumed from a separate collateral token or role name. A policy that enforces count and weight must still demonstrate that honest responders alone can attain it under the liveness premises.

Equal slots, one distinct shard per slot, q=N−f acknowledgments and f Byzantine slots imply at least N−2f honest promised shards at certification, assuming authenticated correct-codeword possession. With N=100, f=33, q=67, K≤34. If completion at all correct holders is proved, a later state can instead rely on N−f=67 correct holders, not on initial q−f. Do not apply that later bound at the first certificate. Papers 01–03 established that a Pillar stake quorum on the inherited A100/C200/B400 fixtures may guarantee only 9/42/82 honest signers, respectively, giving one-index raw MDS expansions of 11.111/4.762/4.878 at those committee sizes. This is not an estimate for a separately justified custody authority.

Counterexample to identity-count assumptions: 100 slots, ten operators, ten slots each. Four operators under common control represent 40 slots, above the 33-slot bound. Three malicious operators plus a common outage of another ten-slot operator can also exceed the budget, even when no more than three operators are malicious. Merely capping one identity or account is not an operator-independence proof. A geographically distinct host may share a control plane, transit provider or storage backend. Record an auditable assignment/failure-domain matrix; model compromise and outage together where the theorem counts both. Bonding and challenge payments are not substitutes for this evidence.

### 2.3 Repair and mobile fault model

Distinguish (a) missing fragments during initial dispersal, (b) repair of one permanently lost slot after stabilization, (c) clean transfer from an online departing holder, (d) simultaneous loss, (e) entire epoch reassignment, and (f) a mobile adversary that compromises successive holders. A static f-fault guarantee does not imply indefinite recovery against cumulative data erasure. Without a bound on adversarial movement relative to replenishment or a persistent honest storage premise, a mobile adversary can erase a codeword's available information in successive stages. Detection, replacement, authenticated assignment and repair completion are distinct from the coding theorem. If the adversarial budget already includes crashed slots, do not add a separate f crashes; if an experiment introduces extra outages, label it an explicit stronger fault scenario and test fail-closed behavior.

## 3. Current technology inventory and security distinctions

### 3.1 Source-native controls and new candidates

The following evidence was inspected on 2026-12-03. Source theorem/implementation audit is still WP0/WP2 work. References distinguish full text/sections from abstracts. No repository was built, no measured hardware result was independently replicated.

| ID | Mechanism | Primary comparison | Open dependency |
|---|---|---|---|
| R0 | Existing archival/native storage and direct replay | Actual client baseline; complete bytes | Measure Go/Rust, archive lifecycle, snapshot and replay semantics |
| R1 | Independent replicated custody | Simple copy, repair and request failover | Exact replica assignment, minimum independent survival and write completion |
| R2 | Authenticated 1D RS/MDS | Low-complexity erasure code; reconstruct/re-encode repair | Full valid codeword binding, partial ACK, adversarial retrieval and churn |
| R3 | DispersedLedger AVID-M / near-optimal AVID | Distinguish availability for ordering from durable historical retention | Source-native validity and retrieval under its stated fault premises |
| R4 | Committing AVID with Partial Retrieval [4] | Stronger archival commitment and partial reads | Proof/encoding cost and full-data repair |
| R5 | Walrus / RedStuff [1,2] | Repair-efficient storage, operational epoch model | Native control-plane cost, actual assignment and object scale |
| R6 | Locher–Pignolet low-complexity AVID §3 [3] | Lower leading storage, dispersal and one-node recovery coefficients | Completion guarantee, consistency, proof generation, actual repair/churn |
| R7 | Locher–Pignolet MSR variants §4 [3] | Tune storage/repair trade-off, including space-oriented limit | Code parameters, subpacketization, exact proof and hardware cost |
| R8 | eAVID [5] | Elastic post-dispersal pruning under static committee assumptions | All-Done responsiveness, temporary footprint, safe replacement/epochs |
| R9 | Shelby [6,7] | Operational control/data separation and service economics comparator | Dedicated backbone assumptions and audit incentives; not a Sentinel endorsement |

Optional code-family comparator: minimum-storage regenerating (MSR) codes and local reconstruction codes. The ordinary erasure-only MSR cut-set relation for file M, k data nodes and d contacted helpers at minimum storage is α=M/k and total repair transfer dα/(d−k+1). This is not a Byzantine repair guarantee. To use it, prove verifiable helper outputs, exact regeneration, assignment, subpacketization feasibility and availability of d correct helpers or explicitly account for excess contacts. [8] supplies the regenerating-code foundation. LRC locality alone does not guarantee safety of the recovery group. Keep full RS as a simple experimental control, not as a claim that every AVID uses the same encoding or repair algorithm.

### 3.2 RedStuff and Walrus: repair is a system operation

Walrus's v4 paper (2026-08-10, CCS 2026 acceptance metadata supplied by Paper 01 review) describes a static shard protocol coupled to an external canonical blockchain for epoch control. Primary and secondary erasure-coded slivers support repair by transferring authenticated intersections rather than retrieving the entire blob. The proof's unit is a shard, not necessarily a distinct machine. Shard allocation, write certification, reader consistency, and staged reconfiguration are part of the system, not consequences of the 4.5× factor alone. Its ACDS validity guarantee for an honest writer must not be equated with guaranteed successful retrieval from every maliciously formed commitment; malformed blobs can lead to rejection. [1, §§2–4,6]

The published deployment evidence is valuable: v4 reports 686 TB stored by July 2026; its epoch-change case involved about 2.5 TB of actual shard transfer across roughly four hours. That is evidence of a real operational system, not a sub-second Zenon transaction test. The example's receivers already held metadata. [1, §7] Walrus's documentation separately describes billed capacity at 1,000 shards with a fixed 64 MB metadata term [2]; do not confuse billing with actual disk bytes or copy that term to Zenon. Test actual authenticated sliver/proof layouts, small segments, peak memory, writes, and decode. A Zenon adaptation must reproduce equivalent authorization, epoch signaling, resource acquisition and retention expiry semantics on the L1 or an explicitly reviewed equivalent. Moving canonical coordination to an assumed external service is not permitted by the current research.

### 3.3 Low-complexity AVID: lower asymptotic costs, different obligations

Locher and Pignolet's August 26, 2026 v2 text [3, Table 1, Definition 2.1, §§3–4] compares a symmetric two-dimensional scheme to RedStuff's asymmetric scheme. Its main profile uses n−t reconstruction rows and recovery after completed dispersal; the authors analyze asynchronous authenticated communication, known static topology and at most t=floor((n−1)/3) corrupt nodes. Retrieval is guaranteed after the stated number of honest participants terminates, not merely when an arbitrary client presents n−t ACKs. A malformed input can yield bottom (⊥). Full consistency checks can require re-encoding and recomputing the commitment. Robust variants are not assumed implemented. In particular, do not accept a custody certificate for an invalid canonical payload just because an AVID theorem permits consistent rejection.

The source gives leading communication/storage coefficients, not actual bytes on TCP or total hostile traffic. It also models an additive proof/commitment term. Its recovery algorithm presupposes a replacement mechanism and appropriate completed data at helpers; full mobile-committee migration requires its own argument. The lower storage factor is particularly attractive, but does not establish the same operational transition guarantees as Walrus. Its parameterized variant exchanges lower storage for higher read/repair cost at gamma=1.8; gamma=1.5 has full-object-scale recovery. These are source-native comparative profiles, not a ready-made weighted AVID or a proof of integration into Mysticeti, Bluestreak, Autobahn, Starfish or Mahi-Mahi.

### 3.4 eAVID: elasticity, not a general deletion policy

Kerur, Malkhi and Reiter's 2026 preprint [5, §§4,6] uses N=3F+1 and a (2N,2F+1) MDS code (here our notation is encoded count, threshold; the source orders these parameters differently). Each participant receives two unique fragments. A correct Done follows adopted-root and codeword checks plus storage of its pair. The normal completion guard uses N−F Done messages; there is also a separate optimistic path. Local pruning requires a Done from every node and one's own Done; a participant then retains at least one of its two indices. This is safe within the source fault and persistence assumptions, including mixed local pruning states. Source-reported experiments with 10/16/22 nodes show 42.4/44.8/45.9% storage reductions in responsive runs; with F unresponsive, pruning does not occur and the source measures slightly higher storage than its baseline. Do not extrapolate the experiment to weighted committees or a changing custody roster.

For canonical history, elastic discard of a redundant shard does not imply expiry of the retained object. A Done signal cannot be replayed from an old custody epoch to prune new custody, and a previously correct holder later removed from the policy cannot be counted indefinitely. The exact native proof must remain intact in native controls; a Zenon policy requiring additional durable slack or a verified replacement before pruning is a distinct candidate, not the original eAVID algorithm. We do not assume eAVID can be combined with RedStuff or the low-complexity AVID code simply because both use erasure coding.

### 3.5 Why the other controls stay in scope

Committing AVID [4] is especially relevant to Paper 05's selective historical retrieval: it distinguishes robust output delivery and partial retrieval from a scheme that can return a consistent failure for a malicious writer. DispersedLedger [9] is a consensus/data-dispersal comparator, not an indefinite retention solution. Shelby [6,7] explicitly explores serving and economic incentives, including a dedicated network and incentive analysis; its topology and incentive assumptions require independent validation. Keep all source-native controls as published rather than silently substituting a new custody set, encoding or payment policy. Neither token rewards nor an audit proof alone guarantee independent retrieval under correlated failures.

## 4. Steady storage, repair and the leading-byte screen

### 4.1 Model and comparability limits

Define H(D)=L×86400×D raw bytes retained over D days, with decimal TB. Let n be provisioned storage **slots** for a hypothetical evenly assigned stock (multiple slots per machine require explicit concentration accounting). Let s be the aggregate retained payload coefficient, d the initial dispersal traffic coefficient, r the per-read transfer coefficient and a(n) the one-lost-slot repair coefficient. These distinguish storage bytes from communication bytes; do not sum all operations unless they represent actual distinct physical transfers. Ignore compression, metadata, indexing, signatures, proofs, padding, malformed traffic, disk overhead and correlated outage cost in this leading-byte screen. Values from source analyses are rounded bounds on honest-participant traffic; multiplying those terms by our inherited 1.15 multiplier is a sensitivity, not a measured wire benchmark or bound against arbitrary malicious traffic. All profile costs must be reconstructed from actual traces under a common fault/service definition. Equal-slot figures for n=50/200 are arithmetic only, not invocations of n=3f+1 source theorems.

| Screen label | s | d | r | a(n) | Meaning |
|---|---:|---:|---:|---:|---|
| rep4 | 4 | 4 | 1 | 1 | Four ideal complete copies per object, clean read/copy repair; distinct placement and write/liveness proof not established |
| rs3 | 3 | 3 | 3 | 1 | Stylized 1D RS: nominal 3× provisioned storage/initial distribution, up to 3× shard-response payload for read, ideal one-object valid-shard reconstruction for repair; no extra proof bytes or adversarial repair traffic |
| avid2024 | 1.5 | 9 | 1.5 | 1.5 | Alhaddad et al. leading comparison as tabulated in [3] |
| redstuff | 4.5 | 7 | 1.5 | 7.5/n | RedStuff leading comparison in [3], not measured Walrus wire |
| avid2d | 3 | 6 | 1.5 | 4.5/n | Locher–Pignolet §3 leading comparison in [3] |
| avidmsr18 | 1.8 | 6.12 | 1.6 | 16.2/n | Locher–Pignolet §4 gamma=1.8 illustrative bound [3] |
| avidmsr15 | 1.5 | 4.5 | 1.5 | 1.5 | Space-oriented variant gamma=1.5 [3] |

The source table abstracts additive terms and uses asymptotic/leading constants. In particular, the simple RS control is a constructed illustrative repair floor, not [3]'s exact Alhaddad 2022 profile, and R1 is not security-equivalent to a BFT write protocol. For a 4-copy placement, r=1 needs one reachable complete honest copy; d=4 assumes each copy sent once, and waiting for all four would not be live under arbitrary unresponsive replicas. For the simple RS control, 3× approximates n/(f+1); exact finite thresholds, coding and requests are future wire work. We normalize to the common **offered** stream to expose costs, not assume all profiles provide the same guaranteed completed service. Storage mean is aggregate/n across slots; for rep4 it assumes uniform assignment over many objects, not striping an individual object among all n.

H(30)=5.567616 TB; H(90)=16.702848 TB; H(365)=67.739328 TB. A full validator that retained all this workload locally would reach 1 decimal TB of raw objects in roughly 5.39 days (before state/indexes); one year of raw payload alone is 67.739 TB of host input, not actual SSD host writes. This exposes the need for explicit active-state vs historical retention, not permission to prune canonical evidence at that point.

### 4.2 100-slot, 30-day retained stock

| Profile | Aggregate raw payload storage TB | Mean per slot TB | One lost-slot repair TB (modeled) | 1 Gbps repair-only time days |
|---|---:|---:|---:|---:|
| rep4 | 22.270464 | 0.222705 | *see note below* | *see note below* |
| rs3 | 16.702848 | 0.167028 | 5.567616 | 0.592848 |
| avid2024 | 8.351424 | 0.083514 | 8.351424 | 0.889272 |
| redstuff | 25.054272 | 0.250543 | 0.417571 | 0.044464 |
| avid2d | 16.702848 | 0.167028 | 0.250543 | 0.026678 |
| avidmsr18 | 10.021709 | 0.100217 | 0.901954 | 0.096041 |
| avidmsr15 | 8.351424 | 0.083514 | 8.351424 | 0.889272 |

Repair times use (aH×8×1.15)/capacity with unit conversions; they describe an ideal aggregate transfer service bottleneck, assuming helpers can supply it, no CPU or control overhead, and exclusive repair capacity. They are not wall-clock protocol guarantees. The rep4 script conservatively charges one full corpus read (a=1) for a full-corpus copy recovery sensitivity. **For a genuinely balanced four-replica placement across 100 slots, a clean replacement of one slot's objects instead transfers its own mean 4H/n=0.222705 TB, about 0.023714 days at 1 Gbps;** one complete-corpus replica would mean a different assignment. Do not compare the full-corpus rep4 row to balanced-slot repair. Per-slot missing-object lists and source/target placement determine actual costs; rep4 is excluded from replacement and break-even comparisons below.

At n=100, R6 reduces modeled R5 steady payload storage by one third, repair traffic by 40% and the tabulated dispersal coefficient by 1/7 (~14.29%). The 1.8× variant reduces R6 storage by 40% while increasing its repair coefficient by 3.6×. At 365 days these same profiles require 203.217984 TB (R6), 304.826976 TB (R5), and 121.930790 TB (gamma=1.8) aggregate raw payload stock. These are incremental historical custody totals, not combined full-validator disk usage or an estimate of current Zenon chain growth. They show why long retention and repair demand have to be evaluated jointly.

### 4.3 Live dispersal load is not archival capacity

Multiplying d by B, under continuous full admission and the conditional framing sensitivity:

| Profile | Aggregate modeled initial dispersal Mbps | Equal-division mean per 100 slots Mbps |
|---|---:|---:|
| rs3 | 59.284800 | 0.592848 |
| avid2024 | 177.854400 | 1.778544 |
| redstuff | 138.331200 | 1.383312 |
| avid2d | 118.569600 | 1.185696 |
| avidmsr18 | 120.940992 | 1.209410 |
| avidmsr15 | 88.927200 | 0.889272 |

The mean divides aggregate by slot count solely to expose scale. It is not maximum egress, nor is all traffic sent by storage slots (clients and other roles may contribute). In particular the R6 dispersal construction includes an initial client step with leading 3M bytes; a single client continuously originating the whole stream would face about 59.285 Mbps for that payload term alone, before other steps. A batching origin may be a worker rather than a Pillar, but one needs to measure distributed origins, role assignment and queue service. Do not charge both a physical fragment transfer and its logical availability effect as separate egress; do count a separately sent historical archive write. None of these archive numbers removes the 400 full live-copy requirement or authorizes waiting for archival completion on the payment critical path. A valid archive must not delay the source-native consensus evidence beyond the qualified service envelope.

## 5. Churn and economic crossover

### 5.1 Clean handoff versus destructive loss

Suppose a 30-day stock is held at steady state, n=100, and 10% of slots (10 replacements) change over a 24-hour interval. In an ideal clean handoff, each target receives its assigned payload from a serving predecessor: z s H/n bytes. For independent destructive repair events, z a H bytes, assuming each event's source theorem premises are met and no reconstruction work is shared. This is a *serialized/independent-event accounting stress*, not a theorem that ten simultaneous failures can always be repaired or that all ten will be destructive. Both outcomes may be mixed; use measured topology, metadata and additional overlap. A clean transfer of bytes is not authorization to release the old copy.

| Profile | Clean transfer TB | Destructive repair TB | 24-hour aggregate repair-only framed Mbps |
|---|---:|---:|---:|
| rs3 | 1.670285 | 55.676160 | 5,928.480000 |
| redstuff | 2.505427 | 4.175712 | 444.636000 |
| avid2d | 1.670285 | 2.505427 | 266.781600 |
| avidmsr18 | 1.002171 | 9.019538 | 960.413760 |
| avidmsr15 | 0.835142 | 83.514240 | 8,892.720000 |

If R6 repair were divided perfectly across 100 send-capable slots, the 10%-in-one-day scenario implies an additional aggregate-average-equivalent 2.667816 Mbps per slot, before live delivery, metadata and helper skew; source/target role placement may be much worse. At 100 Mbps of allocated exclusive ingress a single R6 repair takes 0.266782 day, versus 0.444636 for R5 and 0.960414 for gamma=1.8. At 23 Mbps as a separate restricted repair-link sensitivity the respective times are 1.159920, 1.933200 and 4.175712 days. The inherited Pillar 23 Mbps *egress* remainder is not its ingress cap. An operator using a symmetric 23 Mbps repair allocation would not finish even the R6 one-slot case within 24 h under this accounting. Walrus's actual epoch trace is informative but not comparable directly to the synthetic corpus or equal slots.

A repair schedule must have reserved resources in addition to the live service floor. Let A be admitted new repair obligation in raw bytes/s and μ the independently allocated effective raw repair service after all other work. In a simple single-queue fluid bound, backlog Q evolves as Q'=A−μ while Q>0. If μ>A, clearance takes Q/(μ−A); otherwise no finite continuous-load clearance is guaranteed. In the 24-hour R6 stress, equal division is not sufficient: destination ingress, helper egress, control signing, decode and storage writes can each be the actual bottleneck. Record age of the oldest endangered segment, surviving valid indices and time until durable replacement, not just average Mbps. Stop admission rather than silently violate old obligations when safety slack disappears.

### 5.2 Monthly cost crossing for repair-efficient versus space-efficient AVID

Let c_s be currency per TB-month for stored raw payload, c_e currency per raw TB of repair payload (before framing), z independent destructive replacement-slot events per 30-day accounting period, and H the 30-day fixed stock. Ignore initial dispersal, reads, metadata, proof generation, redundant writes, taxes, hardware, operator minimum charges, and live traffic **only for this partial marginal model**. Then

```
C_p = c_s s_p H + c_e z a_p H
C_p - C_R6 = H[(s_p-3)c_s + z(a_p-4.5/n)c_e].
```

For gamma=1.8, Δs=−1.2, Δa=11.7/n, so equal partial costs occur at z*=1.2n/(11.7(c_e/c_s)). With n=100 and c_e/c_s=1 in the stated monthly units, z*=10.256410 events, or 10.2564% of slot count. This is not a measured churn rate, probability, integer event or current provider quote. If repair egress is billed per framed wire TB at the same numerical price ratio, multiply repair bytes by 1.15 and divide the crossing by 1.15 (10.256410/1.15 = 8.918617 events at ratio 1). For c_e/c_s=0.1 or 10 the threshold becomes 102.564103 or 1.025641 events. For gamma=1.5, Δs=−1.5, Δa=1.5−4.5/n, yielding at n=100 and ratio 1 just 1.030928 events; at n=400 it is 1.007557 events. Below these thresholds the corresponding space-oriented profile has lower partial cost; above, R6 does. This exposes how cheaply priced storage can be outweighed by destructive repair and why the mix of clean handoff and failed recovery matters. RedStuff is higher in both modeled coefficients relative to R6, but cannot be dismissed on this alone: it offers system-level reconfiguration and deployment evidence not supplied by the arithmetic. For clean handoff the transferred payload scales with s, so a different crossing applies; the destructive-repair formula must not be used for clean transitions.

Full INV-05 cost study must charge provisioned uplinks, egress by region/direction, IOPS, NVMe endurance/capital, retained metadata, copies during transitions, staff, proofs, power, service audits, reserve capacity and degraded-mode service. Include concentration and affordability when one entity holds multiple slots, and tests with 10% membership churn, attrition and infrastructure failures. No ZNN/QSR price or current reward rate is assumed. An economically convenient custody set is not automatically Byzantine-resilient.

## 6. Elastic pruning: arithmetic, adversarial slack and history

### 6.1 Finite committee calculation

Under the eAVID source's N=3F+1 count model, K=2F+1, full nominal provisioned pair storage coefficient is 2N/K; if every node eventually prunes one fragment it is N/K. Let p be the fraction of all nominal node-object pairs that have pruned one fragment, in a provisioned-storage accounting model where each slot initially has both. Then s(p)=(2−p)N/K. Baseline fixed-code nominal coefficient is N/(F+1). This measures payload only and assumes equal fragment size with no padding. Actual honest occupied storage in a degraded run is not necessarily the full nominal stock; do not count unavailable slots as measured disk occupancy. No p is guaranteed in the adverse case. The source's proof is not an argument for deleting whole expired historical segments.

| N | F | Baseline s | eAVID pair s | eAVID fully pruned s | Payload saving vs baseline after full pruning |
|---:|---:|---:|---:|---:|---:|
| 10 | 3 | 2.500000 | 2.857143 | 1.428571 | 42.8571% |
| 16 | 5 | 2.666667 | 2.909091 | 1.454545 | 45.4545% |
| 22 | 7 | 2.750000 | 2.933333 | 1.466667 | 46.6667% |
| 100 | 33 | 2.941176 | 2.985075 | 1.492537 | 49.2537% |

For N=100, p=0.5 yields s=2.238806; p=0.99 gives 1.507463. Before any pruning its payload stock is ~1.4925% greater than the finite fixed-code baseline (the difference from 3× tends to zero). Budget pair storage and transient full-data validation, not the healthy pruned target. Even if a malicious minority withholds Done for all objects, the protocol must not use unverified timeout-based deletion to recover space. Separate reserved/uncommitted bytes and completed-but-unpruned bytes. Long-running stock size must include the required retention policy; backpressure must be triggered before the promised capacity is exhausted. No reward can force an adversary to send a valid Done.

### 6.2 Extra outages beyond the declared budget

Consider the normal q=N−F Done path before any all-Done observation, q−F honest pair holders; a conservative count of guaranteed distinct fragments is 2(q−F). After any valid all-Done observation, N−F honest holders have stored their pairs and may each prune to one, leaving at least N−F=K. In an **out-of-model** extra-loss scenario, c of those correct holders permanently lose all promised fragments without repair, beyond the existing F Byzantine slots. Lower bounds based on these witness sets become 2 max(0,q−F−c) before all-Done and max(0,N−F−c) after. If later honest holders also retained extra fragments, actual recovery may succeed; a lower bound below K proves loss of the stated guarantee, not universal failure of the code. These are count witnesses, not the eAVID theorem for extra crash faults or for the fast path.

| N=100, F=33, K=67 | Before all-Done: guaranteed indices in witness model | After all-Done/pruning: guaranteed indices in witness model |
|---|---:|---:|
| c=0 | 68 | 67 |
| c=1 | 66 | 66 |
| c=5 | 58 | 62 |

One additional permanent loss can invalidate the worst-case guaranteed margin at either stage. This is **not** a flaw in eAVID under its stated budget. It identifies a Zenon requirement: either include outages within the justified fault budget, reserve additional redundancy, complete repair before further loss, or explicitly decline the stronger liveness claim. A membership transition cannot simply copy old Done metadata to a new identity. Require fresh authenticated possession in the target assignment and preserve adequate old service until activation. eAVID as a fixed-committee comparison should retain its exact source guards; any stronger dynamic variant must pass new independent proof review.

### 6.3 Safe release contract and epoch handoff

Proposed research invariant: for every still-obligated canonical object, at every activated custody version there exists a reachable set satisfying the approved reconstruction predicate under the declared fault model. During transition, maintain an old valid promise or an explicitly proven joint old/new promise until the new one is durably established. Neither an epoch number nor a Merkle root alone proves this invariant. Study the following state machine as a **requirements-level design**, not a verified reconfiguration protocol:

```
RESERVED -> DISPERSED -> CERTIFIED -> CANONICAL/RETAINED
                         |                 |
                         |                 +-> COPY/REPAIR_PENDING
                         |                        -> TARGET_VERIFIED
                         |                        -> CANONICAL_ACTIVATION
                         |                        -> OLD_RELEASE_AUTHORIZED
                         +-> RELEASE only under exact applicable canonical rules
RESERVED/DISPERSED -> EXPIRED_UNCERTIFIED -> RELEASE_AUTHORIZED
```

`reserve` atomically enforces `B_reserved+B_certified<=W_avail` using the inherited boundedness contract; physical bytes in temporary encode buffers, duplicates, handoff copies, repair queues and proof/index storage need explicit reserved accounting, either inside W_avail or in coupled, separately bounded capacities. Certification moves credits without double return. Uncertified expiry is based on canonical `maxCertifyOrder`, not local time. If old custody is still required, the data must remain serviceable during restart, partial migration and settlement stalls; require durable transition logging and idempotent credits/tombstones. Handoff target evidence binds the same canonical digest, length, range, codec version, index assignments, authority policy and target epoch. A new codec needs verified decode/re-encode equivalence, not just a new root. Activate via canonical authorization only after approved target recovery and durable obligations; stale old receipts cannot release new storage. If transfer stalls, preserve the last safe policy and stop/defer admissions at the cap, rather than declaring success. If the old and new committees both lose their guaranteed service, fail closed and report violation; do not promise progress under unsupported faults.

At a clean 10% move in R6, ideal copied payload is 1.670285 TB, hence temporary overlap can raise stored payload from 16.702848 to 18.373133 TB if all ten old assignments remain until all target copies finish. This is an illustrative overlap budget (not a general maximum; staging, parallel repair, version changes and metadata can increase it). Copying/re-encoding the whole stock can require far more. Finite retention is a policy decision external to codec pruning: a still-required Zeno fraud/validity proof input, withdrawal context, native evidence or ZVM derivation range may not be deleted merely because it is old or a checkpoint exists. Paper 05 must specify exact replay entitlements and verify any recoverable replacement. An archive commitment cannot replace those bytes.

## 7. Finite-object overhead and segment design

### 7.1 Why blob-oriented results do not decide the live path

Leading terms dominate only when data objects are sufficiently large. [3, Table 1] includes additive proof terms proportional to n² times a proof size, with possible batching reductions for some schemes. To isolate the possible scale, suppose **one independent p-byte proof unit per ordered slot pair per object**, Q=n²p (including self-pair as a simplifying upper-count convention). This is a constructed sensitivity, not an actual source serializer, a lower bound on optimized commitments, or a claim that every proof travels over WAN. If physically transmitted once per modeled pair at 4 network-wide objects/s, the framed aggregate term is 4Q×8×1.15/10^6 Mbps. If locally retained instead, count storage separately; never add the same physical copy twice. At n=100 and p=32 B:

| Object | Q / object payload |
|---|---:|
| 4 KiB | 78.125000× |
| 64 KiB | 4.882812× |
| 537,000 B (250 ms at mixed offered stream) | 0.595903× |
| 2,148,000 B (one second) | 0.148976× |
| 128,880,000 B (60 seconds) | 0.002483× |

Q=320,000 B; at 4 Hz this is 11.776 Mbps aggregate. At n=400, p=32 B, Q=5.12 MB and the same 4 Hz sensitivity yields 188.416 Mbps aggregate. These are not per-slot traffic rates. Actual proof batching, signatures, vector commitment setup, codeword validation and traffic patterns may substantially alter them. Using 60-second archive segments does not mean the source protocol runs at 4 Hz for those segments; recompute the actual object rate. A 60-second segment is a deliberate test object, not a consensus cadence change. Similarly, 537 kB is the network-wide 250 ms input stock, not 537 kB per origin.

The next experiment should compare hot-path objects (4–64 KiB, 537 kB and real distributions) with 1 s, 10 s, 60 s and larger immutable canonical segments. Larger archive segments can amortize authentication but increase delay to first independent custody, peak memory, random-access amplification and the loss/retry blast radius. Preserve exact object inclusion and canonical sequence ranges; verify streaming encoding, small partial reads versus whole-object reconstruction, segment tail flush, and deterministic replay when missing one fragment or segment. If archival completion lags, retain the source-native live obligation and charge the overlap; never make a payment appear final based on an archive receipt or delay canonical inclusion by introducing an unreviewed new requirement. If a pipeline needs a maximum segment age, define the admission/retention bound and test it rather than infer a wall-clock liveness guarantee in an asynchronous model.

### 7.2 Classical and post-quantum horizon

Keep the original Horizon C/Q separation. A Merkle proof authenticates bytes under a binding hash, not that the leaves form a valid codeword. Commitment schemes, authentication, polynomial consistency checks, proof batching, signature verification, codec overhead and key/epoch rotation need separate profiles. Pairing-based KZG/BLS and discrete-log IPA cannot be labeled post-quantum. Hash-based constructions require concrete quantum security parameters and appropriate authentication; SLH-DSA source-native benchmark options in Paper 03 do not establish a PQ-safe custody composition. Compare classical and Q configurations with exact serialized proof lengths and verification costs on ARM64, including malformed-input rejection. A theoretically smaller proof is not automatically the best for small CPU/memory budgets.

## 8. Experimental program and falsification gates

These are additional research discriminators for SDG-02/05/06, not replacements for earlier gates. All implementation gates remain NOT RUN. Controls R0/R1/R2 are required even if more sophisticated alternatives appear superior analytically. Match actual semantics before comparing performance. Use exact source code/revisions, build flags, proofs and test vectors under WP0/WP2. Do not invent a storage protocol by combining independent attractive features without a composed theorem.

| Gate | Claim to challenge | Falsifier or required evidence |
|---|---|---|
| CR1 | Assignment and codeword binding | Duplicate/forged shard index, invalid encoding accepted as canonical, wrong digest/range, or admissible fault coalition leaves insufficient rank |
| CR2 | Retention and bounded admission | Reservation oversubscription, uncharged in-flight or overlap, stale expiry release, storage beyond declared cap, or deletion of still-certified required data |
| CR3 | Repair correctness | Valid replacement cannot be obtained under source premises, wrong repair accepted, repair cannot meet declared capacity/service window, or insufficient independently available helpers |
| CR4 | Pruning | Mixed pruned/unpruned states, withheld Done, crash/restart or replay causes unsafe discard under claimed fault model; healthy-space target falsely relied on in degraded mode |
| CR5 | Epoch handoff | Old release precedes adequate durable new custody; canonical activation inconsistent; stale or equivocated evidence, mobile fault or interrupted reconfiguration breaks recoverability under declared model |
| CR6 | Independent verification | Any cold reader cannot recover and independently authenticate the complete required canonical native/Zeno/ZVM records, or proof alone is substituted for bytes needed by validation |
| CR7 | Physical and economic budget | Applicable inherited Pi/uplink/RSS/write/power limits fail; independent archive not viable under audited operator costs, degraded service or concentration; queue not stable at declared load |
| CR8 | Consensus composition | Altered eligibility/possession, order, liveness or consumer semantics; any ZC-01–10 failure or unapproved hybrid/authority change |

### 8.1 Staged comparative implementation plan

**SD6a, source-native controls:** exact native membership and supported sizes first (including N=100 and 400 where valid; other counts are arithmetic unless supported). Reproduce source proofs' completion and read criteria; archive code/commit, compiler, codec, scheme and flags. Compare full replication, authenticated RS, R4, R5, R6, R7 (gamma 1.5/1.8 plus supported finite variants), R8 and R9 where executable. If no code is available, explicitly label a reference reimplementation; independent test vectors and proof audit must precede its use. Require read consistency, durable ACK-before-crash behavior, reject-invalid-encoding, and repeatable output. Verify valid data retrieval rather than just absence of disagreement on invalid data.

**SD6b, common object stream:** the identical authenticated canonical segment sequence from native plus Zeno/ZVM fixtures, with real and random incompressible bytes, trace offered/admitted/retained and replayed bytes. Test segment sizes and read locality as in §7, capacities for 30/90/365-day modeled stocks and actual feasible test stock. Do not pretend a smaller-scale physical run stored a full modeled year. Measure client/worker origin, max/p95 per-slot and per-operator egress and ingress, helper fanout, all honest and observed malicious bytes separately, proof construction and verification, CPU, RSS, disk writes, peak retained stock, index growth, and power. Measure p50/p95/p99 and worst completion, reconstruction time and fraction unsuccessful; report unsuccessful attempts in denominators.

**SD6c, destructive versus clean handoff:** 1/10/25% slot turnover sensitivities (25% is a stress input, not an authorized fault premise), independent and clustered operators, loss of initial/canonical fragments, corrupted helper symbols, malicious writer, withheld ACK/Done, partial responses, slow asymmetric peers and multiple reassignments. Include a 10%-in-24h case and check the actual source-defined failure threshold and migration contract. Separate churn events that leave old holders reachable from destructive failures; vary helper skew, concurrent repairs and actual target capacity. Use deterministic schedule traces first, then simulation and shaped WAN, then physical trials. Define an explicit recovery service window per authorized policy; compare time to sufficient durable target fragments, queue age and headroom, not just a byte count. Test unsafe all-Done replay, crash between fsync and ACK and between activation and deletion, old/new joint failure, canonical order stall, restart tombstones and depletion of reserved repair credits. Do not loosen required K or source guards in degraded mode.

**SD6d, cross-layer isolation:** R0 and independent archive profiles run behind the same proof-compatible E0/E1 transport and source-native ordering controls as appropriate. Hold canonical history and eligibility rules constant to attribute gain correctly. Compare at least corrected Mysticeti, Bluestreak, Starfish source-native and Autobahn controls without modifying their guards; Mahi-Mahi retains its own asynchronous proof obligations. For a new A/R coupling use a separate explicitly authorized proof and gate. Measure all live full-copy and control traffic alongside archive workload, not just an isolated storage microbenchmark. Run at least three physical instrumented full-validating/voting Pi 5 nodes in inherited mixed-role testbed and provisioned Sentinels separately. Include nonexclusive native fallback, historical read during live faults and slow archive peers without enabling permanent censorship. Cold replay and the exact application completeness vectors are Paper 05's required follow-up, not satisfied here.

### 8.2 Decision rule for Paper 06

The current analytical discriminators favor **R6 (low-complexity 2D AVID)** as the principal *repair-efficient archival challenger* to R5, with R5 as the principal deployed-system/epoch-control reference; R7's gamma=1.8 and space-optimal controls become especially important when destructive repair is sufficiently rare or cheap. R8 is the leading *elastic fixed-committee pruning experiment* and may reduce healthy storage, but not a default long-lived dynamic-custody choice until its handoff and failure-budget obligations are separately demonstrated. R1/R2/R4 retain a place as simpler or stronger guarantee controls. No basis exists to claim that one AVID design is a plug-in replacement for the hot-path availability of all ordering modes. The recommendation must compare end-to-end profiles and preserve the simplest proof-compatible transport baseline; it must not mandate an unproved combination. If a verified R6 implementation cannot match R5's recoverability and handoff under the same approved fault and resource envelope, the leading-term advantage is insufficient. Conversely, R5 must justify its extra stock and operational complexity in Zenon's workload. Reject a deployment profile on any integrity/canonical completeness failure, then on inability to recover under its declared premises or applicable capacity/physical gates; only compare costs among eligible profiles. These are ordered *research priorities*, not a qualified selection.

## 9. Primary references and audit register

[1] Danezis et al., *Walrus: An Efficient Decentralized Storage Network*, arXiv:2505.05370v4, 2026-08-10. https://arxiv.org/abs/2505.05370v4 ; full HTML https://arxiv.org/html/2505.05370v4 inspected §§2–4,7, including reconfiguration and reported observations. Venue status inherited from Paper 01 reviewer; verify against final proceedings in WP0. Repository https://github.com/MystenLabs/walrus — discovery pointer; no immutable source/build audited.

[2] Walrus documentation, *RedStuff Encoding Algorithm*, https://docs.wal.app/docs/system-overview/red-stuff ; mutable documentation inspected; billing and shard terminology are not independent benchmarks. Freeze actual release docs in WP0.

[3] Thomas Locher and Yvonne-Anne Pignolet, *Asynchronous Verifiable Information Dispersal with Low Space and Communication Complexity*, arXiv:2608.24636v2 (2026-08-26), SPAA 2026 proceedings metadata, DOI 10.1145/3816782.3819202. https://arxiv.org/abs/2608.24636v2 ; direct HTML unavailable in this session; version-marked HTML mirror inspected (Table 1, Definition 2.1, §§3–4): https://rt.http3.lol/index.php?q=aHR0cHM6Ly9hcnhpdi5vcmcvaHRtbC8yNjA4LjI0NjM2djI . WP0 must replace the proxy as the archival evidence source with the canonical versioned PDF https://arxiv.org/pdf/2608.24636v2 and ACM proceedings record https://doi.org/10.1145/3816782.3819202 ; preserve the proxy only as provenance of the original inspection. Freeze authoritative bytes and verify formulas/proofs and proceedings metadata before implementation qualification. No code artifact verified.

[4] Nicolas Alhaddad, Leonid Reyzin, Mayank Varia, *Committing AVID with Partial Retrieval and Optimal Storage*, IACR ePrint 2024/685. https://eprint.iacr.org/2024/685 ; abstract record inspected via https://opencryptology.org/2024/685 ; leading coefficients in §4 taken from [3]'s comparative table, not independently re-derived from this paper. Near-optimal AVID predecessor: https://eprint.iacr.org/2022/775 .

[5] Rithwik Kerur, Dahlia Malkhi, Michael K. Reiter, *eAVID: Asynchronous Verifiable Information Dispersal with Post-Dissemination Pruning*, arXiv:2608.15469. https://arxiv.org/abs/2608.15469 ; retrieved text includes September 2026 manuscript heading and §§4.1–4.3,6.2–6.4. Exact final version/hash still to freeze, direct versioned HTML inaccessible; no implementation or measurement replicated. Guard and finite-count arithmetic independently screened here.

[6] Goren et al., *Shelby: Decentralized Storage Designed to Serve*, arXiv:2506.19233 (2025-06-24). https://arxiv.org/abs/2506.19233 ; abstract inspected; source-native architecture/economics comparator only, not a validated direct match.

[7] Crystal, Goren, Kominers, *Rationally Analyzing Shelby: Proving Incentive Compatibility in a Decentralized Storage Network*, arXiv:2510.11866. https://arxiv.org/abs/2510.11866 ; abstract/metadata discovery; full incentive theorem not audited.

[8] Dimakis et al., *Network Coding for Distributed Storage Systems*, https://arxiv.org/abs/0803.0632 ; foundational regenerating-code reference. Additional parameter reference: *Minimum Storage Regenerating Codes For All Parameters*, https://arxiv.org/abs/1602.04496 ; abstract-level identification, not a Byzantine repair proof.

[9] Yang et al., *DispersedLedger: High-Throughput Byzantine Consensus on Variable Bandwidth Networks*, NSDI 2022, https://www.usenix.org/conference/nsdi22/presentation/yang ; inherited reference, availability/retention distinction to be audited at exact source revision. No independent benchmark run.

All citations are to research sources or public records, not endorsements or proof that the protocols meet Zenon's requirements. The source claims and our conditional numerical consequences must be separately reviewed. No protocol implementation or new theorem formalization was performed in this paper. Full source pinning, exact serialized proof sizes, independent fault assumptions, epoch safety and actual costs remain open.

## Appendix A — Reproduction harness

Save the following block exactly as `custody_repair_screen_v0.1.py`. Run `python custody_repair_screen_v0.1.py > custody_repair_results_v0.1.csv`. Standard-library Python only. Decimal TB and Mbps, exact rational arithmetic until formatting. Results reproduce the screen, not a storage protocol. The `rep4` repair column is the explicit full-corpus-copy sensitivity rather than a balanced-slot replacement (see §4.2); not included in churn/break-even rows.

CSV fields: `stock`: H, aggregate payload TB, per-slot mean TB, modeled one-repair raw TB; `repair`: repair raw TB, ideal days at 23/100/1000 Mbps; `dispersal`: dB aggregate, equal-division mean, rB illustrative per-stream read traffic (one read of each admitted object), repair TB; `eavid/storage`: baseline, pair footprint, p-adjusted footprint, fractional saving versus baseline; `eavid/extra_crash`: before-bound, K, after-bound, K; `churn`: number of slot replacement events, clean-transfer TB, destructive-repair TB, modeled framed aggregate Mbps over 24 h; `proof_sensitivity`: constructed aggregate proof bytes per object, ratio to object, evenly divided bytes per slot, aggregate Mbps at 4 Hz; `break_even`: delta storage coefficient, delta repair coefficient, crossing replacement events per 30-day period, crossing as fraction of slot count. Fraction strings in parameter column are exact inputs. No stochastic model or workload trace is generated.

```python
#!/usr/bin/env python3
"""Conditional arithmetic, not an implementation or protocol simulator."""
from fractions import Fraction as F
from math import ceil
import csv,sys
L=2148000; frame=F(115,100); B=F(L*8,10**6)*frame
W=csv.writer(sys.stdout,lineterminator='\n');W.writerow(['case','profile','n','parameter','metric1','metric2','metric3','metric4'])
def row(case,profile,n,param,*vals): W.writerow([case,profile,n,param,*[f'{float(v):.6f}' for v in vals]])
profiles={'rep4':(F(4),F(4),F(1),F(1)), 'rs3':(F(3),F(3),F(3),F(1)), 'avid2024':(F(3,2),F(9),F(3,2),F(3,2)), 'redstuff':(F(9,2),F(7),F(3,2),None), 'avid2d':(F(3),F(6),F(3,2),None), 'avidmsr18':(F(9,5),F(153,25),F(8,5),None), 'avidmsr15':(F(3,2),F(9,2),F(3,2),F(3,2))}
def repair(p,n): return {'redstuff':F(15,2*n),'avid2d':F(9,2*n),'avidmsr18':F(81,5*n)}.get(p,profiles[p][3])
for n in (50,100,200,400):
 for days in (30,90,365):
  H=F(L*86400*days,10**12)
  for p,(s,d,r,_) in profiles.items():
   a=repair(p,n); row('stock',p,n,days,H,s*H,s*H/n,a*H)
   # one replacement; raw repair, framed link, independent allocated ingress budgets
   if days==30:
    row('repair',p,n,days,a*H,a*H*10**6*8*frame/23/86400,a*H*10**6*8*frame/100/86400,a*H*10**6*8*frame/1000/86400)
    row('dispersal',p,n,days,d*B,d*B/n,r*B,a*H)
for n in (10,16,22,100,199,400):
 f=(n-1)//3; assert n==3*f+1
 q=n-f;k=2*f+1
 for pr in (F(0),F(1,2),F(99,100),F(1)):
  # pr = fraction of retained node-object pairs with one shard removed
  base=F(n,f+1); before=F(2*n,k); after=F(n,k); eff=before-pr*after
  row('eavid','storage',n,str(pr),base,before,eff,1-eff/base)
 for c in (0,1,5):
  row('eavid','extra_crash',n,c,2*max(0,q-f-c),k,max(0,n-f-c),k)
for n in (50,100,200,400):
 H=F(L*86400*30,10**12)
 for p in ('rs3','redstuff','avid2d','avidmsr18','avidmsr15'):
  s=profiles[p][0]; a=repair(p,n)
  for churn in (F(1,100),F(1,10),F(1,4)):
   # 30 day retained steady stock, ceil churn*n replacements across 24h
   z=ceil(churn*n); handoff=F(z,n)*s*H; rec=z*a*H
   row('churn',p,n,str(churn),z,handoff,rec,rec*10**6*8*frame/86400)
for n in (100,400):
 for p in (32,96,256):
  for m in (4096,65536,537000,2148000,128880000):
   o=n*n*p;row('proof_sensitivity','one_proof_unit_per_pair',n,f'{p}:{m}',o,F(o,m),F(o,n),F(o*8*4,10**6)*frame)
# fixed-day storage/repair break-even at equal per-TB costs, not a measured bill
for n in (100,400):
 for p in ('redstuff','avidmsr18','avidmsr15','rs3'):
  # avid2d baseline. monthly cost delta = (S_p-3)*H*c_s + z*(a_p-a_main)*H*c_e
  ds=profiles[p][0]-3; da=repair(p,n)-repair('avid2d',n)
  if ds<0 and da>0:
   for ratio in (F(1,10),F(1),F(10)):
    # c_e / c_s
    z=-ds/(da*ratio);row('break_even',p,n,str(ratio),ds,da,z,z/n)
```

## Appendix B — Independent hostile review instructions

Review as a distributed systems/storage researcher, not as an advocate for any candidate. Independently check all source properties and dates, especially [3] Table 1/Definition 2.1 and §4 finite-vs-leading distinction, RedStuff's ACDS versus committing AVID distinction, and eAVID's normal and fast completion/pruning semantics. Verify the assignment-union necessary bound; produce a counterexample if the stated extra-loss arithmetic or migration invariant is insufficient under the declared premises. Check the exact arithmetic in §4–7, unit conversions, cost crossing, distinction between nominal slot storage and actual occupancy, clean versus destructive events, rep4 caveat, proof-overhead sensitivity and no double counting with live final-hop traffic. Re-run the embedded harness; challenge the comparability of all source-derived coefficients and any implied guarantees or missing profile. Inspect whether the proposed state machine preserves canonical reservation/expiry and durable replacement semantics, whether old/new epoch release is safe under the specified fault model, and whether the falsification gates can distinguish the alternatives without relying on unverified Zeno/ZVM assumptions. Distinguish demonstrated arithmetic, source claims, hypotheses and unrun gates. Identify blocking mathematical/structural issues, substantive refinements, and non-blocking notes with explicit dispositions. Do not infer deployment readiness from research acceptance. Recommendation remains Paper 06; no protocol/authority/custody composition selected here.

Reproduction record: 284 data rows; harness SHA-256 `af761f3deeaf42850fbafb7b36d25f78e2851e8b5bdd0064e645bfdd103a3663`; CSV SHA-256 `0d14284ed23eb2d8abd504923e2e0e6ca18d7eea2edefbd1658e073f158eab1c`. Independently rerun locally against the saved CSV, byte-identical.

## Lock disposition (2026-12-03)

Independent verdict ACCEPT (research-level); all calculations accepted; N1 raw/framed egress convention and N2 canonical WP0 evidence replacement noted. No second review required. No implementation or qualification gate passed.


<!-- END FROZEN PAPER 04 -->


---

<!-- BEGIN FROZEN PAPER 05: 05_Independent_Verification_and_Historical_Replay_LOCKED_v1.0_tminusz.md; SHA-256 86a4792d91e2a431b2751c9e0d16cce797b292677e20d13c7c289ded8c129f64 -->

# Independent Verification and Historical Replay
## Volume III — Paper 05: Authenticated History, Complete Domain Retrieval and Sovereign Validation
**Author:** TminusZ | **Version:** 1.0 | **Evidence cutoff:** 2026-12-03

**Status:** ACCEPTED AND LOCKED (research-level); independent review ACCEPT, N1–N2 incorporated. Requirements, source comparisons, conditional arithmetic and a synthetic executable proof experiment; no new deployed protocol, proof certification, source-equivalence test, physical benchmark or qualification. No candidate selected. Paper 06 must make an independently reviewed recommendation.

## Abstract

A Sentinel network can provide authentic fragments, fast availability certificates and efficient historical repair without providing a *complete canonical execution history*. A correctly authenticated transaction may coexist with an omitted transaction, an incorrect source assignment, a stale fork or an unapproved checkpoint. This paper distinguishes four services: canonical-source authentication, complete ordered projection, byte retrieval and independent execution verification. It compares full native replay, untrusted acceleration indexes, authenticated positional and namespaced indexes, proof-backed projection and explicitly authorized state checkpoints. Under the inherited 2.148 MB/s synthetic mixed stream, a 60-second authenticated domain segment with a hypothetical additional 96 bytes per event reduces the framed read rate from 19.7616 Mbps for the complete offered stream to 5.1520 Mbps for Zeno or 2.7968 Mbps for ZVM, before cross-domain dependencies and omitted system costs. This is a selective-consumer benefit, not a reduction in native full-validator requirements. A 30-day full-stream backlog at a 100 Mbps link and 3 MB/s effective raw replay service takes 75.63 days to drain while fresh data continue arriving; at 25 Mbps the equivalent floor is 113.17 days. Thus efficient live delivery alone does not establish sustainable independent cold validation. An executable synthetic Merkle interval experiment verifies 6,545 small positive interval cases and rejects omission, reordering, wrong counts, wrong roots and extra proof material in its specific test fixture; it also demonstrates that an internally consistent but truncated index verifies against its own untrusted root. We propose a minimum-trust implementation track beginning with full replay and independently checkable archives, followed by complete authenticated projections and optional sampling/checkpoint research. No proof of application correctness is inferred from data availability. No pruning or snapshot trust change is authorized.

## 1. Inherited constraints and provenance

This paper consumes the following frozen research sources (local bytes checked):

| Source | SHA-256 |
|---|---|
| Volume II — Architectural Discrimination v1.0 | `fc8cf78d7ebc8a211b2ac5e593d166bcc7e4cd3414052c8d6e7ef40be7fb8ccc` |
| Volume III Paper 01 v1.0 | `20d8ba57ee4c6cb30e5493c8d52cd923f9126606d6f7a1c7aa94f3ae948ad9eb` |
| Paper 02 v1.0 | `9f84256b941842b5e06843af6b56798de6cadf9d5b90b3c42db877beb43ecbee` |
| Paper 03 v1.0 | `2c06bc130aaca37159ad175348a5d1bb8d099bc1d64d306e8fff512217b97a01` |
| Paper 04 v1.0 | `9f1f0ba94ed841142ceeedda420582cf078f25d60dec75b2207cea8e23b7f139` |

Preserve RFC-00–05 and Volume I as cited by these predecessors, in particular RFC-01 §9.1 (custom-hybrid escalation), RFC-02/03 (economics, reservations, boundedness), RFC-04/05 (execution, recovery and verification), DII01–06, SDG-01–07, ZC-01–10, INV-05 and WP0–WP7. The original RFC files are not independently re-audited here. Neither Paper 04's storage coefficients nor this paper's retrieval screen closes a physical gate. WP0/WP1 remain parallel prerequisites, not deferred until all papers finish. All new gates are NOT RUN except explicitly identified synthetic calculations/tests.

Baseline: 2,000 native payment-equivalents/s × 690 B, 500 Zeno events/s × 1,024 B and 500 ZVM events/s × 512 B. Raw stream L=2,148,000 B/s; framing multiplier F=1.15; framed B=19.7616 Mbps. One full delivery to each of 400 full validators gives 7.90464 Gbps aggregate delivery (distinct additional network transfers must be counted separately). Native-only rate is 1,380,000 B/s or 12.696 Mbps framed; the domain payloads are already within L. Full validators still receive the full canonical input required by their verification rules. No application execution, cryptographic witness, history proof or replay service is free. Carry 25 Mbps Pillar egress (2 Mbps reserve), 100 Mbps ingress, 15 Mbps framed control cap per direction, 35 Mbps sensitivity, 100–250 ms RTT, Pi 5/8 GB/NVMe and the inherited RSS/storage/endurance/power limits; use actual measured wire bytes once available. The 25 Mbps *ingress* row later is a separate cold-reader sensitivity, not a change to the Pillar egress requirement.

### 1.1 Distinct meanings of independent verification

| Verification service | What can be established | What is not established |
|---|---|---|
| C: canonical source | Authentic finalized (or appropriately provisional) L1 commitment, chain continuity and applicable rules | Retrieval or external execution correctness |
| P: complete projection | Every eligible input in the requested canonical scope, in the defined execution order, with dependency context | Availability forever, correctness of external runtime effects |
| D: data recovery | Exact bytes committed to C/P, under explicit recovery/retention assumptions | Completeness of the index or authority of the root |
| E: execution verification | Native transitions or domain execution/proofs from the prescribed verified input and initial state | An independently chosen canonical history or indefinite historical service |

These are verification services, not replacements for Paper 01's T/B/A/R dissemination guarantees. T transports bytes; B/A establishes protocol-specific eligibility/availability; R keeps required history recoverable. C/P/D/E describe what a reader can establish. A transport receipt, fragment proof, a DAG vote, an indexer signature, a state root, a proof of correct execution and a finality proof are not interchangeable. In particular, a proof of knowledge of a state preimage is not a proof that all prior transitions were valid. A native validator need not run arbitrary external VMs; a Zeno or ZVM independent verifier needs its own domain rules and appropriate trusted starting conditions.

## 2. The replay contract: source first, optimization second

### 2.1 Required canonical evidence

Define the following **semantic inventory** rather than an activated serialization or mandated header change. For an input/event, authenticate the network and genesis identity, historical rules version, canonical source height/hash and position, relevant account-block hash and exact bytes, previous-link/context where required, execution/assignment position, domain identifier, event type, schema version, and dependency identifiers. Source Momentum and later assignment Momentum may differ. A request must identify a canonical interval, consumer/domain, projection rule version, expected prior cursor, anchor finality policy and (for provisional data) branch identity. The response must bind its endpoints, sequence count including zero, returned data or authenticated references, necessary inclusion and completeness evidence, continuation information and error status. Canonical authorization is not created by including a field in a manifest.

Keep canonical heights/positions distinct from transport sequence and worker-local batch IDs. Never derive canonical replay order from arrival time, unordered sets, namespace sort without original positions, or erasure-code fragment indices. Source and assigned order can be different, and the oracle must specify which order applies. A duplicate is checked against the actual activated replay rules rather than discarded by a guessed hash key. Inputs that are malformed or rejected may be required for the consumer's deterministic decision; they cannot be removed based on an indexer's interpretation of relevance. A source-hash inclusion proof for a transaction is inadequate if the application requires authenticated metadata from an earlier or later canonical state.

### 2.2 Three application-specific requirements

**Native L1.** Start from the authenticated genesis or an independently justified, explicitly authorized checkpoint. Verify activated historical rules, canonical Momentum continuity, all required account-block contents, signatures, authorization, plasma/admission, send/receive dependencies, embedded-contract effects and state transitions. Preserve the ability to replay a historical prefix and independently derive all relevant roots/effects without an exclusive relay. A state commitment alone does not provide missing input bytes, historical state proofs or historical verification. Do not equate a transport header with an executed native block. Full validation and full historical retention are different obligations; the latter can be distributed only under a valid retrieval contract.

**Zeno.** Inherited source audit (Volume II §2.2, Appendix B [3–5]) examined the published devnet manifest at `cf1c9c0e0f0ca3b257bdbd019c5589c2c27f748f`, go-zenon `2835c436b197fece5c76adf4ba8dc1decca2e3ea`, and executor `a14bf0e08dad8eabeb1a0e0add9bbaf1e2adac9f`. The follower reads ranged detailed Momentums and checks continuity; its header sort/cross-check is not full independent native validation. Settlement assignment is domain-specific and indexed; the original Send Momentum may precede its assignment. `DecodeAssignedInput` binds global input index, source account-block hash and source Momentum height, timestamp and hash. This is inherited evidence, not a fresh audit of the current private/deployed system. A replay service must preserve the actual assignment evidence, ordinal continuity, original source bytes and context, applicable admission/escrow/proof/withdrawal rules and state needed to reproduce decisions. Include prior deposits, pending storage purchases, calls, deployments, releases and actual assignment policy rather than infer all inputs from raw Send filtering. A domain proof does not independently authenticate its L1 source unless the public statement and verifier actually bind that source. Do not claim the Phase 1 executor trust assumptions have disappeared. The developer's current roadmap and activated proof versions need WP0 owner confirmation; future fraud/validity obligations are not assumed implemented.

**ZVM.** Inherited September 13 proposal [3] describes native/relayed inbox envelopes, chunked deployment and independently derived EVM blocks. Its implementation and finalized derivation vectors remain unavailable here. Verify complete canonical inbox data, exact derivation version, rejection and duplicate rules, envelope order, dependency fragments, parent chain, timestamps, fee/gas parameters and activation settings. Compare derived transaction list, receipts, execution root, block hash and reorg trace in independently configured clients with equivalent fork settings. Never infer a one-to-one redeemable bridge or shared Settlement ABI. Preserve the inherited strict-parent integer timestamp constraint: a wall-clock-preserving public 4 Hz Momentum-to-EVM-block mapping would repeat seconds and fail the unchanged Paris Engine API constraint [4]. Segment duration is archive grouping only; a 60-second archive segment must preserve every original public Momentum boundary and timestamp, including empty Momentums and multiple input events. It does not batch away consumer-visible time or change consensus cadence. Any new grouping or timestamp mapping needs versioned maintainer approval and ZC-04/08/10 testing.

### 2.3 Exact ordering and dependency counterexamples

Consider a two-height trace: at h=10 a canonical Send S contains input bytes and time t; at h=12 the Settlement assigns S to domain d as ordinal j. A query returning all domain-tagged sends in [12,12] can legitimately return none relative to the chosen filter and still miss the required assigned input. An index of only assignments at h=12 can contain the correct ordinal and hash yet be unable to execute because h=10 bytes were deleted. A correct replay service needs the versioned assignment projection *and* the authenticated source dependency. Conversely, a valid inclusion proof for S at h=10 does not prove that S was assigned to d at ordinal j. These are synthetic counterexamples motivated by the inherited follower semantics, not observed Zeno failures.

For an inbox trace A writes x=1; B observes x and writes y=x. A then B and B then A have identical sets, but can have different effects. An NMT ordered by namespaces is therefore not itself the execution sequence; retain original canonical order keys and verify deterministic projection. Even preserving transaction sequence can be insufficient when an application observes block boundaries, time or fork parameters. Include empty height ranges, no-event intervals, version transitions and reorgs in the oracle.

## 3. Candidate technology register and evidence scope

| Profile | Mechanism | What it improves | Required conditions / disposition |
|---|---|---|---|
| H0 | Complete canonical historical scan, existing native validation | Reference truth and fallback | Mandatory control; scalable storage/serving remains open |
| H1 | Content-addressed immutable archive segments + untrusted locator/index; verify and scan complete source | Discovery, caching, repair and resumable retrieval without consensus changes | Mandatory first implementation profile; canonical source proof still required |
| H2 | Committed per-domain indexed sequence/count + positional Merkle interval proofs | Exact contiguous selective replay and efficient gap detection | Proposed research interface; requires verified canonical projection and approved anchor; not current wire format |
| H3 | Namespaced Merkle Trees (NMT), Celestia-inspired | Efficient namespace inclusion/completeness and absence | Strong alternative index; semantic relevance and original order still need proof |
| H4 | vChain/vChain+ authenticated query indexes | Richer predicates and authenticated nonmatching regions | Secondary comparator; index construction cost, commitment trust, accumulators/PQ dependencies |
| H5 | Succinct proof of deterministic projection/derivation | Verify filtering and order against canonical source without scanning every record | Research alternative; actual statement, public inputs, prover cost and setup/crypto horizon mandatory |
| H6 | Approved authenticated checkpoint plus verified suffix | Reduce cold-start history execution | Only under explicit trust model, retained archive rights and versioned migration; not equivalent to genesis replay |
| H7 | PeerDAS / FoldDAS / Deep-FRI-style sampling | Lightweight availability diagnostics under precise assumptions | Auxiliary light-reader path; never substitutes for required full validation or historical recoverability |
| H8 | Committing AVID with partial retrieval | Retrieve selected committed data from coded custody | Pair with H1–H5 only after exact byte and partial-retrieval theorem checks; not a canonical index |

These are complementary layers or alternative configurations, not a single protocol recipe. Use identical verified obligations when comparing. H1 can initially avoid a new consensus commitment by reconstructing existing authenticated history and checking all relevant source records. H2/H3 selective queries may require a new verified commitment or proof of derivation from existing roots. Adding a new root signed by Pillars is an activated rule change if it is made consensus-authoritative; no unilateral approval is given. H5 must prove the correct source, scope, completeness and rule version, not simply that a sequence was hashed. H6 must not silently relax earlier trust assumptions.

### 3.1 Source-native lessons

- RFC 9162 [5] defines domain-separated Merkle leaf/node hashes and append-only consistency proofs. Use as a well-specified log-proof reference, not as blockchain finality or a proof of filter completeness. A valid consistency proof links two log roots; whether either root is canonical remains a separate question. Our synthetic proof below uses its own fixed padded tree, not RFC 9162 wire/tree semantics.
- Celestia NMT [6] commits namespace ranges in nodes and organizes leaves by namespace. Its completeness and absence checks are a useful starting point for selective retrieval. Distinguish Celestia's parity namespace convention from application event order. A valid proof for an entire namespace proves the contents of that namespace under the root and namespace rules, not that the producer classified all relevant source events correctly. Verify the mapping from actual Zeno assignments or ZVM derivation, not a nominal domain tag. Do not treat a coded row commitment as a global application index. Freeze the actual spec/codec and proof verifier in WP0.
- vChain and vChain+ [7] provide authenticated Boolean/range-query designs, useful if simple domain partitions are insufficient. The published vChain+ repository describes an academic prototype; not audited here. Compare authenticated data structure insertion/storage costs and proof verification, not just query latency. More sophisticated predicates are not automatically warranted for simple ordered domain streams. VeriTS [8], a 2026 preprint on verifiable time-series aggregates, is an adjacent control for analytics, not an exact replay solution. VeriTS includes a bit-exact authenticated aggregate interval-tree path using minimum covering sets and boundary proofs, alongside its optional approximate learned-model-segment path (independent review, arXiv:2608.28318v2; full-text freeze remains WP0). Neither aggregate-query path is itself a canonical execution-input projection; approximate aggregate correctness cannot meet the no-omission oracle.
- Ethereum's EIP-4444 [9] explicitly separates tip validation from older history and describes checkpoint bootstrap with a weak-subjectivity assumption. The draft and the July 2025 partial-history-expiry announcement are different evidence: the latter reports client support for removing pre-Merge history. Do not generalize that to a proof of universal historical availability. Portal's DHT and Era archive formats [10] are useful discovery and storage references; one available honest source can suffice to retrieve authenticated full bytes, but this does not establish that such a source will exist, or that it will be reachable during a deadline. A content identifier guarantees integrity under its hash assumptions, not service.
- OP Stack derivation [11] illustrates why L1 origin, sequencing windows, deposits, configuration, reorg resets and bounded decompression need exact versioned semantics. Its own sequencer/batcher assumptions do not transfer to Zenon. Do not import its timing or bridge rules; use it as a test-design reference for deterministic derivation from canonical L1 data.
- Committing AVID with Partial Retrieval [12] is a useful custody primitive for selective access, subject to the paper's coding and commitment assumptions. Paper 04's leading storage and repair screen does not establish arbitrary per-event retrieval costs. Benchmark retrieval amplification versus object size, segment size, proof overhead and cross-domain dependency fanout.
- PeerDAS [13] and November 28, 2026 FoldDAS [14] address authenticated sampling of coded data. FoldDAS is field-agnostic and uses foldable linear codes, as described by the publication; its theorem and implementation are not reproduced here. Deep-frida [15] is a 2026 transparent-sampling comparator; verify exact setup, commitment size, proof generation, query and soundness before comparison. These are availability diagnostics, not historical service or independent execution proofs. Do not infer post-quantum security merely from a hash-based interface: audit the full authentication, commitment, proof, randomness and finality stack under Horizons C/Q.

## 4. An authenticated projection experiment

### 4.1 Requirements-level construction

A canonical projection is a deterministic function F_v(H,[a,b],d) of authenticated history H, explicitly versioned rule v, requested interval and domain d. It returns an ordered sequence plus an authenticated dependency inventory. If the rule needs state outside the range, F_v's inputs include that authenticated starting state and dependency evidence. An indexer may compute F_v, but its signature alone is not evidence that the sequence is correct. Establish one of the following anchor paths:

1. Full native/source replay by the verifier, including exact consumer filtering/assignment logic; use indexes only as hints. No additional trusted projection commitment needed.
2. A canonical, independently validated commitment to F_v (or an agreed equivalent complete index), where the authorized validators verify the deterministic projection against the correct source under activated rules. Merely ordering a submitted root is insufficient. The root must be bound to canonical source commitment, range and version; no new mandatory arbitrary VM execution by Pillars.
3. A sound proof of the exact deterministic projection relation against an independently authenticated canonical source commitment, with version, bounds, ordered outputs and dependency bindings in the public statement. If input classification requires executing an external application, that proof/verification obligation belongs to the relevant domain, not silently to Pillars. This alternative adds cryptographic assumptions and costs and is NOT RUN.

For H2, propose a committed manifest of source interval, source chain/root, per-domain ordered count and root, version, boundary/cursor metadata and required dependencies. Empty domain streams have an explicitly authenticated count zero and a defined empty-root encoding. The full requested range must be covered by contiguous authenticated manifests and prior/end anchors. Within a committed ordered stream, a positional range proof binds count and ordinal to exact records; verify expected intervals, no gaps/overlaps, no duplicates not allowed by the consumer, and matching continuation. Across source ranges, verify all relevant heights, including those with zero events, and authenticated cumulative counts/cursors or equivalent range coverage. A server cannot select the range endpoints on behalf of a verifier that needs an exhaustive query. A count with an attacker-chosen root is not an independent proof. Count and ordinal must be checked for overflow and replay/domain/version separation. All encodings here are illustrative; canonical serialization, bounded requests, signatures and proof wire sizes require WP2.

### 4.2 Executed synthetic experiment (not a candidate implementation)

Appendix A implements a toy fixed padded binary Merkle tree with SHA-256. Leaves hash a leaf tag, position, length and payload; deterministic padding uses a different tag and position; internal nodes use a separate tag; the final root includes leaf count. It reconstructs the tree from an expected nonempty interval plus a canonical sequence of outside-subtree hashes. The proof verifier consumes the exact supplied records and hashes, rejects wrong counts and unexpected extra nodes, and checks the reconstructed root against an external expected value. The model's `u` encodes a nonnegative integer as eight big-endian bytes; trusted local fixture lengths and bounds are used. It is not hardened for unbounded untrusted counts, hostile Python object types, memory/stack denial of service or live wire parsing. Empty streams are conceptual count/empty-root checks under §4.1, not part of this interval verifier. The root binds position, but does not bind network/domain/height/version unless the separate anchor inventory is authenticated; the toy intentionally tests only the interval primitive.

| Case in executed fixture | Expected / observed |
|---|---|
| Valid [3,12) over 16 events | Accept |
| Omit an interior event | Reject (count mismatch) |
| Swap two returned events | Reject (root mismatch) |
| Wrong committed count | Reject |
| Extra proof node | Reject |
| Wrong expected root | Reject |
| Truncated projection, server's own new root | Accept relative to that root (counterexample to trusting it) |
| Same truncated data against canonical full root | Reject |
| All nonempty intervals over n=1..33 | 6,545 successful positive tests |

These tests do not constitute cryptographic security certification or completeness proof for a real source projection. An omitted event padded with another event of equal length is also a root mismatch under the assumed collision resistance, but this specific mutation is not independently executed here. Fuzz replacement/padding, duplicate items, variable length, empty ranges, root rebinding, tree shape, multi-manifest gaps and branch substitution in WP2. An index constructed from an incomplete source can pass every local interval test; the canonical anchoring step must catch it. A malicious provider refusing to answer is availability failure, not false proof acceptance. Return `UNAVAILABLE`, `STALE_BRANCH`, `INVALID_PROOF`, `NOT_AUTHORIZED`, `RATE_LIMITED` distinctly from an authenticated empty result. Never advance the durable replay cursor past an unverified dependency.

### 4.3 Finite proof costs

Using the toy proof's explicit outside-subtree hashes (32 B/hash), selected results:

| Count | Entire real interval, including padding sibling hashes | One leaf at index 0 | 100 consecutive leaves beginning at floor(n/3) |
|---:|---:|---:|---:|
| 500 | 64 B | 288 B | 320 B |
| 5,000 | 192 B | 416 B | 320 B |
| 30,000 | 160 B | 480 B | 352 B |

The last column is an example interval, not a maximum. Entire-domain retrieval may locally reconstruct deterministic padding and compute the root from all returned records, requiring no sibling hashes; that is the method charged in §5. Partial query costs additionally include leaf data, counts, positions, manifest/authentication, other domain/dependency proofs, transport and storage. Repeated individual point proofs duplicate common siblings; contiguous multiproofs can amortize those costs. Proof generation/verification, index writes and memory are not measured. For context, retrieving a single leaf in the 30,000-record example costs 480 B of siblings alone; per-record proof delivery at 500/s would add 240,000 B/s raw (2.208 Mbps framed) before event payload. A full segment amortizes the root/count, but waiting for a new 60-second closed segment would introduce latency. Hot-path proofs must use actual canonical commitments and required finality; archival segmentation must not impose an artificial 60-second native settlement delay or rewrite public Momentum grouping.

## 5. Selective retrieval: what bandwidth can actually be saved?

### 5.1 Matched conditional wire model

At the synthetic mixed offered load, define domain rates r_Z=512,000 B/s, r_V=256,000 B/s and r_B=768,000 B/s for both. Events per second e=500 for each or 1,000 for both. Assume a hypothetical authenticated anchor of 256 B per requested segment and a root+64-bit count of 40 B per requested domain, beyond existing event bytes. Additional authenticated metadata m=0,96,192 B per event is a sensitivity, not a decoded Zeno/ZVM format. For segment duration t=1,10,60 seconds, d=1 or 2 requested domains, an optimistic fully retrieved domain segment rate is:

```
R_d = r_d + e*m + (256 + 40*d)/t  raw B/s
B_d = 8*1.15*R_d/10^6            framed Mbps
M_d = 1.15*R_d*30*86400/10^12     decimal TB/30 days
```

No sibling hashes for the entire stream in this model because the verifier reconstructs its root and deterministic padding. The 256 B anchor is an illustrative accounting placeholder, not a finality proof size or an assertion that one segment anchor exists today. Root/count and anchor binding must be verified (§4.1). No extra bytes for source history dependencies, receipts, state proofs, repeated retrieval, signed manifests, proof-backed projection, codeword reconstruction, retries or independently fetched headers beyond the declared placeholder are charged. The 1.15 factor is not a guarantee; measure actual frames. For a common transport copy already received by a reader, charge the incremental transfer only, not a duplicated fictional bill.

| Requested stream, t=60 s | m=0 B | m=96 B | m=192 B |
|---|---:|---:|---:|
| Zeno | 4.710445 Mbps | 5.152045 Mbps | 5.593645 Mbps |
| ZVM | 2.355245 Mbps | 2.796845 Mbps | 3.238445 Mbps |
| Both | 7.065652 Mbps | 7.948852 Mbps | 8.832052 Mbps |
| Full inherited stream (no added index metadata) | 19.761600 Mbps | 19.761600 Mbps | 19.761600 Mbps |

At m=96 and t=60, fractions of the baseline are 26.071%, 14.153% and 40.224%; monthly delivery to one continuously consuming reader is 1.669263, 0.906178 and 2.575428 TB respectively. The full baseline is 6.4027584 TB framed per reader per 30 days (400 copies = 2,561.10336 TB). Using 1-second segments for both at m=96 yields 7.951891 Mbps, very close to the 60-second 7.948852 Mbps *under this placeholder-only model*. Actual per-commit finality/anchor material can dominate that difference. No result permits removing full native input deliveries from the 400-copy budget. Domain readers in these rows are additional consumers who would otherwise scan the full mixed stream, not every Pillar. If verification of the projection requires full scan on the reader, it forfeits the selective bandwidth saving. If source dependencies or proof overhead consume the avoided bytes, the saving disappears.

### 5.2 Economic and topology implications

For C additional independent domain consumers, no reuse, price c_e per framed TB and chosen profile d, the variable delivery saving relative to their full scans is C*c_e*(6.4027584−M_d). This is an ideal marginal term, not a net Sentinel saving: include index construction, storage, proof generation, state dependency reads, repair and fallback. For example, at t=60, m=96, 100 readers of both streams would deliver ~257.543 TB versus ~640.276 TB/30 days, difference ~382.733 TB. At hypothetical USD 2 per framed TB this is ~USD 765.47/month gross delivery difference before incremental costs. The example assumes all these deliveries are separately paid; no claim about current provider quotes or demand. An indexer that must fetch a second full copy and maintain multiple replicas may negate the result at small reader counts. Compare single-reader and high-fanout cases and record all actual transfers by role. The objective is open, verifiable serving with replaceable indexers, not a new monopoly for query RPCs. If authoritative projection construction would require an unapproved L1 schema/consensus change, H1 remains the safe baseline.

### 5.3 Source dependencies and segment amplification

A selective read rate is not merely namespace size. Define additional nonoverlapping authenticated dependency bytes D per second (exclude duplicates already delivered), index/proof wire bytes P, repeated/recovery bytes Q, all in comparable units. The advantage persists only if these plus R_d's extra framing/metadata are smaller than the avoided full delivery, counting any new producer/indexer traffic at system level. Under the 60 s/96 B example, both-domain R_d is 864,005.6 B/s; the raw headroom relative to L is 1,283,994.4 B/s. Zeno-only headroom is ~1,587,994.4 B/s and ZVM-only ~1,843,994.4 B/s. This is not available bandwidth reserved on a Pillar; it is an algebraic comparison of reader profiles. Large cross-domain dependencies, earlier sends, missing deploy chunks, receipt proofs or full-source validation can consume it. Whole-object recovery for a 1 KiB event in a 128.88 MB 60-second full segment can be orders of magnitude more expensive than partial retrieval. Paper 04's 60-second segment example was for archival proof amortization; choose segment and chunk granularity jointly with actual access distribution. H8 partial retrieval or small authenticated subsegments must demonstrate measured useful-byte/total-byte ratios and independent repair safety.

## 6. Cold validation, queue stability and checkpoints

### 6.1 Recovery is a moving-target problem

Paper 04 computed raw retained stocks for continuous admitted load; here we treat the same offered stream as a hypothetical fully admitted canonical stream. Let r be its raw rate, T the past backlog duration, I the ideal ingress Mbps, f=1.15 and c the effective raw replay/verification service in B/s. Assume serial backlog service bounded by both ingress and effective CPU/storage service, no other traffic, equal per-byte cost for old and new inputs, and an ideal pipelined steady service rate:

```
H = r*T                          raw bytes
mu = min(I*10^6/(8*f), c)         effective raw B/s
T_offline = H/mu                 if no new arrivals need service
T_live = H/(mu-r)                only if mu>r
mu<=r => no finite live drain in this model
```

Actual CPU, database, proof validation, state dependencies, compression, I/O and parallel scheduling can reduce service or change the per-byte relationship. The 3 MB/s and 20 MB/s cases are hypothetical effective replay rates, not Pi 5 benchmarks. If history retrieval and execution cannot pipeline, effective service is lower. If live serving uses separate reserved resources, specify them and measure end-to-end work. This is an optimistic conditional lower bound, not expected sync time.

| Full 30-day backlog = 5.567616 raw TB | Ingress | Effective CPU ceiling | Offline transfer/replay floor | Live catch-up floor |
|---|---:|---:|---:|---:|
| Low compute | 100 Mbps | 1 MB/s | 64.44 d | NO DRAIN |
| Link-limited | 25 Mbps | 3 MB/s | 23.71392 d | 113.17349 d |
| Compute-limited | 100 Mbps | 3 MB/s | 21.48 d | 75.63380 d |
| Higher compute | 100 Mbps | 20 MB/s | 5.92848 d | 7.38858 d |

At 100 Mbps/20 MB/s, a 365-day backlog (67.739328 raw TB) has a 72.12984-day offline floor and 89.89441-day live catch-up floor. A one-day backlog at 100 Mbps/3 MB/s still takes 2.52113 days to catch up; at 25 Mbps/3 MB/s, 3.77245 days. A 1 TB active disk holds at most ~5.39 days of this raw history alone, before active state or indexes (Paper 04). A validator can stream older history without storing it all locally, but only if archive retrieval, effective replay, crash recovery and active state fit its limits. Sustained live validation alone does not prove practical cold independent verification.

For the raw domain-only sensitivity (optimistic lower bounds ignoring §5 metadata/proofs and source dependencies), a 30-day Zeno stock is 1.327104 TB and a ZVM stock 0.663552 TB. At 100 Mbps/3 MB/s identical effective byte service, Zeno offline/live floors are 5.12/6.17363 days; ZVM 2.56/2.79883 days. Actual runtimes differ substantially and may not scale with input bytes; these are not EVM/executor throughput estimates. Selective retrieval only helps if the consumer already has a valid projection anchor and required domain initial state. A full-validation node must not use the cheaper domain rows to claim native cold-sync qualification.

### 6.2 Checkpoint policy: four different objects

| Object | Minimum verification requirement | Cannot replace by itself |
|---|---|---|
| L1 native state snapshot | Authenticated canonical root, rule/version binding, exact state reconstruction, approved starting trust | Historical validity, historical transaction bytes, domain states |
| Settlement state and assigned cursor | Actual ABI/state root, pending obligations, exact cursor and source binding | External executor state correctness, missing source context |
| Zeno domain snapshot/commitment | Actual domain rules, state root, proof or explicit trust policy and continuation cursor | Canonical source authenticity or earlier withdrawals/proof dependencies |
| ZVM EVM snapshot | Correct derived block/hash/root/fork config and authenticated inbox source cursor | Full independent prior derivation or L1 history |

Checkpoint paths must be classified: (i) locally produced by complete independent replay, (ii) imported with an approved verified historical-transition proof and explicit security assumptions, (iii) trusted/weak-subjectivity checkpoint under an explicitly authorized policy, or (iv) unverified convenience snapshot (not sufficient). Even (ii) may establish valid transitions without supplying history needed for audits, historical queries, future proof serving or withdrawals. Do not silently turn (iii) into (i). Retain an independent genesis-to-tip verification route if the inherited contract requires it. A checkpoint cannot justify deleting objects with unresolved consumer dependencies. Require an immutable manifest including snapshot state root, source height/hash/version, consumer root/cursor, pending obligations, format/version, chunk lengths/digests, custody policy and activation/finality evidence; verify data before use, never trust an archive's self-signed root. Test mismatched snapshots, corrupted chunks, older rules, stale branch, migration, replay from last safe anchor, restart midway, and simultaneous serving of several bootstraps. A bounded snapshot transfer might save old replay but adds storage and traffic not priced here. No snapshot size assumption or guaranteed boot time is made.

### 6.3 Retention versus expiry

Preserve Paper 01/04 state-machine semantics. A reservation expiry (`maxCertifyOrder`) permits authorized release of *uncertified* bytes after canonical expiry; it is not the lifetime of certified history. A certified object's retention dependency graph links its canonical source commitment, assignments, proof/withdrawal obligations, domain cursors, checkpoint coverage and archive placement. Release only after every active obligation is expired under its actual rule, discharged by an approved equivalent or transferred to verifiably recoverable custody plus canonical activation. Old and new custody epochs must overlap as needed; same digest and codec/assignment context or verified decode/re-encode equivalence. Keep the actual old required objects during a stall or handoff failure; bound admission and all staging/replay buffers rather than silently dropping history. A local request timeout or inability to get a proof does not imply absence, expiry or permission to delete. A proof of a current root cannot discharge a historical source obligation just because its state effects are included. Future Zeno challenge windows, proof public inputs and ZVM withdrawal rules must be read from the relevant maintainer-approved versions. No universal rolling 30/90/365-day deletion rule is proposed.

## 7. Sampling: important, but not a replay guarantee

### 7.1 Static withholding discriminator

For an illustrative valid MDS encoding into N distinct fragments with K needed, suppose a fixed unavailable object has at most A=K−1 globally retrievable fragments before the verifier samples. Assume uniformly random distinct fragment indices, independently chosen after the available set is fixed, authenticated openings, no adaptive serving, no eclipse, and a consistent codeword. Probability all s requested samples are available (thus false acceptance under this simplified rule) is at most:

```
p_FA = C(K-1,s)/C(N,s) if s<=K-1; else 0.
```

This is a static finite combinatorial bound only. It does not characterize actual PeerDAS, FoldDAS, eAVID or Starfish; it does not establish network availability from one reader's sample, correct encoding from a generic Merkle opening, long-term retention, adaptive safety or execution validity. N=100,K=34 is the independent equal-count one-shard joint lower-bound sensitivity from Paper 01; N=400,K=134 and K=82 illustrate equal-count and inherited weighted reconstruction bounds, not fully specified storage protocols. N=100,K=67 is a high-rate-code sensitivity, not a claimed safe one-shard stake-only custody configuration.

| N,K | s=4 | s=8 | s=16 | s=32 |
|---|---:|---:|---:|---:|
| 100,34 | 1.04355e−2 | 7.46107e−5 | 8.66957e−10 | 2.30749e−25 |
| 100,67 | 1.83800e−1 | 3.08648e−2 | 6.35594e−4 | 4.89964e−8 |
| 400,134 | 1.18559e−2 | 1.29338e−4 | 1.18209e−8 | 3.05767e−17 |
| 400,82 | 1.58340e−3 | 2.12328e−6 | 2.21782e−12 | 1.84686e−25 |

A naive claim that 16 samples always provide extremely strong protection is false even in this restrictive model: at N=100,K=67 the bound is ~0.06356% for one unavailable object. Across M independent trials, probability of at least one false accept would be 1−(1−p)^M; without independence the union bound min(1,Mp) remains valid if the per-trial premise applies. At M=1,000 and p=0.000635594, the union bound is 0.635594, not a negligible security parameter. Do not apply this bound when the per-trial adversary premise fails. Lower K improves the fixed-set sampling bound at the price of expansion and repair; use Paper 04's costs and independent authority assumptions. A selective responder can serve a verifier's samples on demand while refusing retrieval to others; availability to a particular reader at one moment is not guaranteed global recovery. Test adaptive serving, hidden sampling, distinct peer/failure-domain coverage, bad encodings, repeated sample choices, churn and withholding during a later proof deadline. Require the actual source security game and implementation. No DAS design is promoted as a consensus voting or custody substitute.

### 7.2 Horizons and interoperability

For Horizon C compare source-native authenticators/commitments and exact verifier parameters. For Horizon Q audit quantum resistance of signatures, hash security level, codeword binding, proof soundness and setup, randomness and finality, not just Merkle nodes. The toy SHA-256 hash length is a classical illustrative encoding and is not a full PQ qualification; changing hash length or signature can materially alter proof and index cost. Run source-defined PeerDAS and transparent code-commitment comparators with matched security targets, not identical byte-count assumptions. Never equate Merkle proof validity with codeword consistency. Sampling should remain optional for appropriately scoped light clients unless the selected consensus theorem explicitly requires it and the relevant integration is approved. Full validators and independent domain execution verifiers retain their actual required data rights.

## 8. Experimental work packages and falsification gates

Paper 05's additional gates H-01–H-10 below supplement SDG-04/05/06/07, DII01–06 and ZC-01–10, not replace them. All are **NOT RUN** as integration/physical tests. Only the Appendix A toy model and arithmetic have been executed. Gate thresholds are research acceptance tests for comparison, not new constitutional network parameters.

| Gate | Required experiment and oracle | Falsifier / decision consequence |
|---|---|---|
| H-01 canonical anchor | Native source fixture from pinned WP0/WP1 reference; forged root, stale branch, wrong epoch/rules and unauthenticated index | Any incorrect root accepted as canonical excludes that profile |
| H-02 complete projection | Differential complete scan vs H1/H2/H3/H5 for both domains; zero-event heights, duplicates, rejects, skipped interior/trailing ranges, wrong sort/classification | Any unexplained missing/additional/reordered input or accepted incomplete proof excludes it |
| H-03 dependency closure | Delayed Settlement assignment resolving earlier Send, partial deployment chunks, cross-range context, pending withdrawal/proof dependencies | Any missing or unauthenticated source needed by actual runtime blocks qualification |
| H-04 replay parity | Compare reference and candidate native effects, assignment ordinals, Zeno contexts, and independently derived ZVM blocks/receipts/roots; forced pre-final reorg and activation boundary | Any unexplained divergence; no claim of parity before maintainer vectors |
| H-05 cold verification | Start from approved initial conditions and 1/30/90/365-day logical fixtures; measure effective replay rate, end-to-end cold sync, backlog slopes while live input continues | Sustained mu<=r or unbounded state/queues fails proposed load; compare actual cold service against preregistered target, no hidden checkpoint trust |
| H-06 independent service | Multiple administrative operators, malicious/missing relay, archive churn, selective withholding, direct requests and independent index rebuilding | Exclusive relay/indexer or unverifiable omission, no approved fallback or unsafe cursor advancement fails |
| H-07 safe release | Lost slot, old/new epoch interruption, stale release, active proof/dependency, restart and stalled certification | Any lost still-required input, credit leak/double return, unapproved expiry or unsafe release fails |
| H-08 snapshot migration | Correct/wrong roots, missing chunks, stale version/branch, locally replayed vs imported starting state, pending obligations | Trust change without authorization or false state acceptance fails; history rights must be retained |
| H-09 sampling scope | Candidate-specific security games; static withholding, inconsistent codeword, adaptive response, correlated failure, classical/PQ configurations | Any claimed guarantee outside its proved scope or replacing full required data with sample success fails |
| H-10 physical/economic | Pi 5/ARM64 native reader and provisioned Sentinel/indexer; 100–250 ms WAN, role-specific ingress/egress, CPU/RSS, DB writes, NVMe, proof generation/serving, concurrent repairs and cold bootstrap; actual payer accounting | Inherited physical/boundedness limits, infeasible operator distribution, unaccounted mandatory service or no sustained replay stability fail |

### 8.1 Experimental profiles and ordering

- Phase H0/H1 (WP0/WP1/WP5): freeze native chain sources, exact historical prefix, Zeno public/pinned devnet plus maintainer-approved assignment/IPC vectors, and ZVM owner-approved schema/Engine API vectors. Run full scan and content-addressed segment serving against the same canonical truth. Independent archive mirrors can serve immutable bytes; no new consensus rule needed for lookup acceleration if clients verify all existing source evidence. Record source data availability and independent replay rate before claiming an optimized index is necessary.
- Phase H2/H3: implement research-only ordered per-domain index and NMT alternative on those fixtures, verify full source projection independently, record root/count/proof wire, build costs and dependency fetches. Compare exact omission resistance and useful-byte delivery. If the index cannot be verified from existing commitments, keep it as a nonauthoritative optimization and propose the minimum additional proof/commitment for explicit review; no immediate spork authorization. H4 is secondary for richer predicate workloads.
- Phase H5/H8: compare proof-backed projection and partial AVID retrieval only if source semantics match and measured dependency or scan cost justifies their extra machinery. In parallel compare R6/R5/R7 from Paper 04 using identical authenticated segment manifests; separate live admission/repair budgets and historical query capacity. eAVID pruning cannot replace dynamic custody proofs. Use raw and framed pricing consistently.
- Phase H6/H7: test checkpoint and sampling paths as explicitly scoped alternatives or adjuncts, with documented trust, setup, history rights, version migration and security target. Do not compare a trusted snapshot with genesis replay as if equivalent. Keep H0 full-source control available for falsification even if checkpoint import is practical.

Use repeated 24-hour steady tests and separate fault/burst/cold-start windows, deterministic seed and per-phase admitted/ordered/executed counts. Record incomplete queries in the denominator; P99 of successful requests alone is insufficient. Count per-reader wire, per-indexer ingress/egress, bytes served per useful byte, proof generation and verification time, index update/storage amplification, replay speed relative to live rate, queue maximum/time above cap, time to restore a lost domain cursor, failed/empty distinction, native CPU/DB writes, cost per independent operator and per delivered TB, including proof servers and replica repair. For cold target choose before testing a maximum permitted delay and initial trust for the intended role; report sensitivity and unachieved targets rather than select a value here without maintainer input. Enforce all inherited gates as written; faster history sync does not qualify consensus.

### 8.2 Obligations carried into Paper 06

1. Mandatory native full verification, direct/fallback and archived source availability baseline; independent Sentinels cannot become the sole source of canonical truth. No mandatory external VM/prover on Pillars.
2. Compare full scan plus verifiable archive first (H1), and authenticated indexed domain delivery (H2/H3) as a measured optional optimization. Require complete projection anchor, authenticated no-event coverage and source-dependency closure. If data required for proof-backed projection cannot be verified from existing roots, do not hide that consensus or proof change.
3. Prioritize Paper 04's custody comparison on common immutable historical data, not live consensus object coefficients. Retention/pruning and checkpoint authorization are distinct. No eAVID, RedStuff or low-complexity AVID parameter is selected here.
4. Candidate profile must provide a measured replay service rate above its admitted stream under actual shared resource budgets, or clearly delimit offered load and failure modes. It must retain practical independent historical recovery under its declared trust model; no claim that a particular checkpoint policy is sufficient until verified. Report storage, concurrency and cold archive egress rather than treating them as free.
5. Carry the 7.90464 Gbps full-validator final-hop floor, the provisioned-versus-residential fork, bounded reservation/expiry, weighted availability proofs, handoff and real application gates. Do not infer lower aggregate delivery from selective consumers, or a universal proof interface from toy Merkle intervals.
6. Recommendation should explicitly discriminate the first implementable transport/custody/history profile and credible challenger, list conditional exclusions, preregister gates and decision thresholds, and undergo separate hostile review before integrated master review. This paper's acceptance will not constitute that recommendation or deployment approval.

## 9. References and audit register

Accessed 2026-12-03; distinguish primary public specifications/abstracts from inherited source inspection. No external code built or audited afresh. Mutable URLs are discovery locators unless commit/version pinned. No external PDF was analyzed for this draft. The authoritative source artifacts and full theorem checks remain WP0.

[1] Volume II, *Architectural Discrimination* v1.0, §2.2/2.4, Chapter V §5.4, Chapter VI, Appendix B. Inherited immutable Zeno source links [2] and Paris reference [4]. See frozen hashes §1.

[2] Zeno-L2, `zeno-devnet/sources.txt` at https://github.com/Zeno-L2/zeno-devnet/blob/cf1c9c0e0f0ca3b257bdbd019c5589c2c27f748f/sources.txt ; `follower.go` at https://github.com/Zeno-L2/zeno-executor/blob/a14bf0e08dad8eabeb1a0e0add9bbaf1e2adac9f/internal/ledger/follower.go ; `decode.go` at https://github.com/Zeno-L2/zeno-executor/blob/a14bf0e08dad8eabeb1a0e0add9bbaf1e2adac9f/internal/ledger/decode.go . Source findings inherited from Volume II, not newly fetched or executed. Developer description https://forum.zenon.org/t/project-zeno/2384 (inherited November 2026 record).

[3] sol, *Zenoglyphs VM (ZVM)*, September 13, 2026 proposal https://forum.zenon.org/t/zenoglyphs-vm-zvm/2371 . Inherited proposal inspection; private implementation and final schema/vectors unavailable.

[4] Ethereum Execution APIs, Paris Engine API, `engine_forkchoiceUpdatedV1` timestamp rule, immutable commit `32fae20be73cdecc8881559682f533ec371e17d3`, https://github.com/ethereum/execution-apis/blob/32fae20be73cdecc8881559682f533ec371e17d3/src/engine/paris.md ; inherited re-verification in Volume II. Actual ZVM client/fork conformance unrun.

[5] Laurie et al., RFC 9162, *Certificate Transparency Version 2.0*, December 2021, Experimental RFC, §§2.1–2.1.4 https://www.rfc-editor.org/rfc/rfc9162.html . Primary HTML record and log-proof descriptions inspected. The Appendix A toy is not RFC-compatible.

[6] Celestia, NMT specification and docs, https://github.com/celestiaorg/nmt/blob/main/docs/spec/nmt.md ; https://docs.celestia.org/learn/celestia-101/data-availability/ ; https://pkg.go.dev/github.com/celestiaorg/nmt%40v0.24.5 . Primary specification/documentation excerpts inspected, including range and absence semantics and namespace rules; no pinned code audit. Exact NMT verifier and data-layout integration to freeze.

[7] Xu, Zhang, Xu, *vChain: Enabling Verifiable Boolean Range Queries over Blockchain Databases*, SIGMOD 2019, institutional publication record https://scholars.hkbu.edu.hk/en/publications/vchain-enabling-verifiable-boolean-range-queries-over-blockchain--2/ ; Wang et al., *vChain+: Optimizing Verifiable Blockchain Boolean Range Queries*, ICDE 2022, https://research.polyu.edu.hk/en/publications/vchain-optimizing-verifiable-blockchain-boolean-range-queries/ ; research prototype https://github.com/hkbudb/vchain-plus . Abstract/bibliography and repository description inspected. No complete construction audit or benchmark comparison.

[8] *VeriTS: Verifiable Model-Enhanced Time-Series Queries on Blockchain Systems*, arXiv:2608.28318, August 2026, https://arxiv.org/abs/2608.28318 . Primary abstract only. Adjacent query research, not an exact input-replay candidate.

[9] EIP-4444, *Bound Historical Data in Execution Clients*, draft created 2021-11-02, https://eips.ethereum.org/EIPS/eip-4444 ; Ethereum Foundation, *Partial history expiry announcement*, July 8, 2025, https://blog.ethereum.org/2025/07/08/partial-history-exp . Primary draft text and announcement excerpts inspected. Distinguish draft full retention policy from reported partial support; no new current deployment audit.

[10] Ethereum Portal network and history providers, https://ethereum.org/developers/docs/networking-layer/portal-network/ ; https://eth-clients.github.io/history-endpoints/ ; https://github.com/ethereum/portal-network-specs/blob/master/legacy/history/history-network.md ; EraE discovery note https://notes.ethereum.org/j65MUa-KTB-hZ2kDrijS9A . Documentation excerpts only; legacy spec and mutable docs not a frozen current protocol. Do not infer guaranteed archive coverage or new format adoption from a proposal.

[11] OP Stack, *L2 Chain Derivation Specification*, https://specs.optimism.io/protocol/derivation.html . Primary public spec HTML overview and relevant search excerpts on L1 origin, reorgs and bounded channel decoding; no source implementation test. Different trust and execution architecture.

[12] Alhaddad, Reyzin, Varia, *Committing AVID with Partial Retrieval and Optimal Storage*, ePrint 2024/685, https://eprint.iacr.org/2024/685 ; https://opencryptology.org/2024/685 . Bibliographic/abstract record and Paper 04 inherited comparison; no full theorem or retrieval cost audit.

[13] EIP-7594, *PeerDAS — Peer Data Availability Sampling*, https://eips.ethereum.org/EIPS/eip-7594 ; https://ethereum.org/roadmap/fusaka/peerdas/ . Specification/documentation records inspected. Security analysis discovery pointers: *Foundations of Data Availability Sampling*, https://eprint.iacr.org/2023/1079 ; *A Documentation of Ethereum’s PeerDAS*, https://eprint.iacr.org/2024/1362 . No full PDF/theorem analysis. The static sampling bound in §7 is independently derived, not sourced as a PeerDAS guarantee.

[14] *FoldDAS: Field-agnostic data availability sampling for blockchain networks*, publication dated 2026-11-28, https://doi.org/10.1007/s12083-026-02315-6 . Primary publisher record and excerpts on code commitment and security goals inspected; no full theorem or software audit. New watch candidate, not a mature or demonstrated Zenon component.

[15] *Deep-frida: transparent data availability sampling with smaller size*, publication dated 2026-04-01, https://doi.org/10.1186/s42400-026-00564-9 . Primary publisher record/abstract-level discovery, no independent proof or implementation audit. Related 2026 targeted sampling record https://escholarship.org/uc/item/3rp7t72p is a watch item; source and applicability not fully inspected. Do not infer comparable soundness or performance.

## Appendix A — Executed reproduction harness

Save the following exact block as `historical_replay_screen_v1.0.py`. Run `python historical_replay_screen_v1.0.py > historical_replay_results_v0.1.csv` (Python 3 standard library only). It emits 442 data rows (excluding header), using rational arithmetic for byte and sampling calculations until formatting. It also executes the synthetic interval proof experiment; no network, real chain, external cryptographic code, or runtime is tested. CSV sampling values use scientific notation to avoid displaying tiny nonzero probabilities as zero. The proof experiment is not a source-level protocol implementation or a general security proof.

```python
"""Synthetic replay discriminators. Not Zenon wire code, DAS protocol or benchmark."""
import csv, sys, hashlib, struct
from fractions import Fraction as F
from math import comb
w=csv.writer(sys.stdout,lineterminator='\n');w.writerow(['section','profile','parameter','metric','value'])
def emit(s,p,k,m,v): w.writerow([s,p,k,m,(f'{float(v):.12e}' if s=='sampling' else f'{float(v):.9f}') if isinstance(v,(F,float)) else v])
L=2148000; framing=F(23,20); streams={'native':1380000,'zeno':512000,'zvm':256000,'both_domains':768000,'full':L}
for sec in (1,10,60):
 for extra in (0,96,192):
  for p in ('zeno','zvm','both_domains'):
   e=1000 if p=='both_domains' else 500
   # hypothetical common anchor 256 B, each requested domain root+count 40 B; whole domain segment, no sibling hashes
   anchor=256+40*(2 if p=='both_domains' else 1)
   raw=streams[p]+e*extra+F(anchor,sec)
   emit('selective',p,f'{sec}s/{extra}B','framed_Mbps',raw*8*framing/10**6)
   emit('selective',p,f'{sec}s/{extra}B','fraction_full_payload',raw/L)
   emit('selective',p,f'{sec}s/{extra}B','TB_30d',raw*framing*2592000/10**12)
# raw payload replay, live arrivals use same service. Ingress payload rate is ideal after framing; CPU is raw replay ceiling.
for p in ('full','zeno','zvm'):
 r=streams[p]
 for days in (1,30,90,365):
  for mbps in (25,100,1000):
   for cpu in (1_000_000,3_000_000,20_000_000):
    service=min(F(mbps*10**6,8)/framing,F(cpu)); stock=r*days*86400
    emit('cold',p,f'{days}d/{mbps}Mbps/{cpu}Bps','stock_TB',F(stock,10**12))
    emit('cold',p,f'{days}d/{mbps}Mbps/{cpu}Bps','offline_days',F(stock,86400)/service)
    emit('cold',p,f'{days}d/{mbps}Mbps/{cpu}Bps','live_catchup_days',F(stock,86400)/(service-r) if service>r else 'NO_DRAIN')
# Static missing-set sampling, uniform draws without replacement; not an adaptive adversary proof.
for n,k in ((100,34),(100,67),(400,134),(400,82)):
 a=k-1
 for samples in (4,8,16,32):
  miss=F(comb(a,samples),comb(n,samples)) if samples<=a else F(0)
  emit('sampling',f'N{n}K{k}',samples,'false_accept_static',miss)
# Toy complete indexed sequence proof: fixed power-of-two tree, authenticated count, deterministic padding.
# Leaves bind ordinal and byte length; tree commitment is distinct from source/consensus authentication.
def H(x):return hashlib.sha256(x).digest()
def u(x):return struct.pack('>Q',x)
def leaf(i,b):return H(b'\x00'+u(i)+u(len(b))+b)
def pad(i):return H(b'\x02'+u(i))
def pair(l,r):return H(b'\x01'+l+r)
def size(n):return 1<<(max(1,n)-1).bit_length()
def tree(items):
 n=len(items);N=size(n); t=[b'']*(2*N)
 for i in range(N):t[N+i]=leaf(i,items[i]) if i<n else pad(i)
 for i in range(N-1,0,-1):t[i]=pair(t[i*2],t[i*2+1])
 return H(b'\x03'+u(n)+t[1]),t,N
def makeproof(items,a,b):
 root,t,N=tree(items); proof=[]
 def visit(i,l,r):
  if r<=a or b<=l:proof.append(t[i]);return
  if r-l>1:
   m=(l+r)//2;visit(i*2,l,m);visit(i*2+1,m,r)
 visit(1,0,N);return root,proof
def verify(root,n,a,b,items,proof):
 # n == 0 is explicitly rejected by the nonempty interval guard; check empty root/count separately.
 if not 0<=a<b<=n or len(items)!=b-a:return False
 if any(not isinstance(x,bytes) or len(x)!=32 for x in proof):return False
 it=iter(proof);N=size(n)
 def visit(l,r):
  if r<=a or b<=l:return next(it)
  if r-l==1:return leaf(l,items[l-a])
  m=(l+r)//2;return pair(visit(l,m),visit(m,r))
 try:
  t=visit(0,N)
  if next(it,None) is not None:return False
  return H(b'\x03'+u(n)+t)==root
 except (StopIteration,IndexError,ValueError,struct.error):return False
items=[b'event-'+str(i).encode() for i in range(16)]
root,p=makeproof(items,3,12)
checks={'valid':verify(root,16,3,12,items[3:12],p),'omitted':verify(root,16,3,12,items[3:7]+items[8:12],p),'reorder':verify(root,16,3,12,items[3:5]+[items[6],items[5]]+items[7:12],p),'wrong_count':verify(root,15,3,12,items[3:12],p),'extra_proof':verify(root,16,3,12,items[3:12],p+[bytes(32)]),'wrong_root':verify(bytes(32),16,3,12,items[3:12],p)}
for k,v in checks.items():assert v==(k=='valid');emit('toy','range',k,'accepted',int(v))
# Honest inclusion for a maliciously truncated index is valid relative to that index, not canonical source.
truncated=items[:7]+items[8:]; rt,pt=makeproof(truncated,0,len(truncated));assert verify(rt,len(truncated),0,len(truncated),truncated,pt)
emit('toy','projection','unanchored_truncated_index','accepted_relative_to_own_root',1)
assert not verify(root,len(truncated),0,len(truncated),truncated,pt)
emit('toy','projection','truncated_against_canonical_root','accepted',0)
# Exhaustive interval check across small nonpower-of-two trees
count=0
for n in range(1,34):
 xs=[u(i) for i in range(n)]
 for a in range(n):
  for b in range(a+1,n+1):
   rr,pp=makeproof(xs,a,b);assert verify(rr,n,a,b,xs[a:b],pp);count+=1
emit('toy','range','n1..33','positive_cases',count)
# proof sizes count only sibling hashes, excluding envelope and leaf bytes.
for n in (500,5000,30000):
 xs=[u(i) for i in range(n)]
 for a,b in ((0,n),(0,1),(n//3,n//3+1),(n//3,n//3+min(100,n-n//3))):
  rr,pp=makeproof(xs,a,b);assert verify(rr,n,a,b,xs[a:b],pp)
  emit('range_overhead',str(n),f'{a}:{b}','sibling_bytes',32*len(pp))
```

Expected SHA-256 of the standalone script: `27400a172748cae421437b962ec4a47650f6dfc1c71787ddeb889119332d7fb7`.

Expected SHA-256 of CSV: `41e3c7171ad6fba3f195f8ae333940867a6f21779f58e76f53799742993c1cc3`.

## Appendix B — Independent hostile review instructions

Review as an independent distributed-systems, authenticated-data-structure and blockchain verification researcher. Do not accept an indexer root as canonical merely because the toy interval proof verifies. Challenge every anchor path, source dependency, state/cursor and completeness obligation; supply counterexamples for omitted inputs, omitted whole heights, duplicate/reordered inputs, stale roots, mismatched rule versions, wrong namespace classification, false empty responses, missing prior Send data and checkpoint/reorg boundaries. Verify the inherited Zeno source and ZVM proposal descriptions without assuming private implementation access. Check timestamp and public Momentum boundary preservation. Distinguish authenticated retrieval, valid codeword commitments, execution proofs and independent history. Examine whether H0–H8 and H-01–H-10 cover the relevant alternatives and can falsify the preferred experimental order without inventing a new trust model. Reproduce every arithmetic table, proof size, conditional reader rate, monthly delivery cost, cold backlog equation and sampling bound. In particular, check that full-domain reconstruction can omit explicit padding siblings while the toy partial proof sends them, that raw cold-replay rates are optimistic and distinct from metadata-bearing wire rows, and that the static sampling calculation does not imply adaptive or long-term guarantees. Check all primary-source characterization and bibliography, including November 2026 FoldDAS and April Deep-frida, using actual source evidence. Verify Appendix A byte identity, CSV and positive/negative tests; identify further hostile-input tests without mislabeling this toy as a hardened verifier. Report blocking defects, substantive refinements and non-blocking notes separately, with explicit disposition. No protocol selected or deployment approval. Paper 06 must use the accepted evidence to give a falsifiable recommendation, separately hostile-reviewed, then a master RC1 with integrated review.

## Lock disposition (2026-12-03)

Independent verdict ACCEPT (research-level). N1 clarified exact and approximate VeriTS paths; N2 added a comment only to the embedded verifier. The original v0.1 harness is preserved; the v1.0 comment-only harness produces all 442 data rows byte-identically. No implementation or qualification gate passed.


<!-- END FROZEN PAPER 05 -->


---

<!-- BEGIN FROZEN PAPER 06: 06_Sentinel_Architectural_Selection_and_Recommendation_LOCKED_v1.0_tminusz.md; SHA-256 567ec5e0aa4998e2e1daa45108061ba37f24316e09e862f97cdca61a05368859 -->

# Sentinel Architectural Selection and Recommendation
## Volume III — Paper 06: A Modular Data Plane, Explicit Alternatives and Qualification Roadmap
**Author:** TminusZ | **Version:** 1.0 | **Evidence cutoff:** 2026-12-03

**Status:** ACCEPTED AND LOCKED at research level after independent ACCEPT WITH MINOR REVISIONS (December 3, 2026); M1–M3 and N1 incorporated; N2 recorded for master assembly. Papers 01–05 accepted and frozen. Second paper-level review waived. This paper recommends an ordered prototype architecture and a conditional research preference; it does not select a production consensus protocol, qualify an availability/custody theorem, authorize a hybrid, change token economics or approve deployment. All physical and integration gates remain NOT RUN. A separately reviewed master RC1 follows acceptance and locking of this paper.

## Abstract

We recommend **independent, Narwhal-inspired Sentinel transport (D1), end-to-end authenticated by existing participants, with protocol-native broadcast and availability rules preserved; separate repair-efficient historical custody (D2/D3), with Locher–Pignolet low-complexity two-dimensional AVID (R6) as the first coded archival challenger; and content-addressed canonical archives with independent full replay (H1/H0) as the initial retrieval contract.** The first implementation uses optimized existing Momentum (P0), not a consensus rewrite. Corrected compact Mysticeti (P2p) remains the first ordering candidate to challenge on that common transport, with native Bluestreak and Autobahn controls and source-native Starfish/Starfish Speed as the strongest integrated encoded-dissemination alternative track. Walrus/RedStuff (R5) is the primary operational custody alternative. This is a sequence of independently testable hypotheses, not a proof that the components compose or a requirement to implement all of them. Balanced MiniCast is retained as a weighted broadcast experiment, not selected for the full-rate residential Pillar hot path. Neither weighted vote certificates, fragment receipts, sampling nor an indexer's self-consistent root can substitute for the complete source evidence required by native, Zeno and ZVM consumers.

The inherited 19.7616 Mbps mixed stream must reach 400 full validators (7.90464 Gbps aggregate delivery). A new planning sensitivity shows that 100 provisioned relay endpoints would need 111.787 Mbps each at maximum assumed 1.25× mean load after 10% endpoint loss and a 2 Mbps reserve, even before distinct archival traffic. Under a conditional shared-pool accounting of 30-day R6 retention, ten independent destructive slot replacements in 24 h and separate historical writes, this becomes 117.139 Mbps; with 20% payload headroom it becomes 145.923 Mbps. These are scenario budgets, not topology proofs or operator minima. The corresponding residential relay count grows from an optimistic 344 to 478 before archive traffic; small provisioned Sentinel populations cannot be called decentralized merely because their mean service rate fits a link. Cold replay and fallback are separate binding constraints. A 30-day backlog cannot be cleared in seven days at the target stream over 100 Mbps ingress under the stated framing alone. We propose explicit falsifiers, staged work packages, and a no-winner decision rule if no complete profile qualifies.

## 1. Evidence and authority of this recommendation

The following frozen sources are locally hash-checked; the individual hostile-review dispositions are recorded in the lock inventory. This is an integration of accepted evidence, not a fresh external literature search or a rerun of protocol implementations. Primary source locators in §10 derive from those papers and retain their evidence labels.

| Source | SHA-256 |
|---|---|
| Architectural Discrimination v1.0 | `fc8cf78d7ebc8a211b2ac5e593d166bcc7e4cd3414052c8d6e7ef40be7fb8ccc` |
| III-01 locked v1.0 | `20d8ba57ee4c6cb30e5493c8d52cd923f9126606d6f7a1c7aa94f3ae948ad9eb` |
| III-02 locked v1.0 | `9f84256b941842b5e06843af6b56798de6cadf9d5b90b3c42db877beb43ecbee` |
| III-03 locked v1.0 | `2c06bc130aaca37159ad175348a5d1bb8d099bc1d64d306e8fff512217b97a01` |
| III-04 locked v1.0 | `9f1f0ba94ed841142ceeedda420582cf078f25d60dec75b2207cea8e23b7f139` |
| III-05 locked v1.0 | `86a4792d91e2a431b2751c9e0d16cce797b292677e20d13c7c289ded8c129f64` |

Preserve Architectural Renaissance RFC-00–05, DAG Engineering Volume I, Volume II and the inherited physical, economic and semantic gates. The original RFC/Volume I text has not been freshly acquired in this turn; where these volumes are referenced we rely on the locked predecessor and require WP0 confirmation of exact clauses. The locked Volume II still states no consensus candidate has qualified; its priority experiments and RFC-01 §9.1 custom-hybrid escalation conditions are binding. The recommended D1 prototype is a transport change only under a strict observational-equivalence contract; anything stronger is a separately reviewed change. Research branches must not be represented as authorized mainnet implementations. In particular, no claim is made to speak for Kaine, the Zeno maintainers, ZVM owners or the network's governance.

We distinguish four decisions:

1. **Select first engineering work:** yes, D1 + H1/H0 with P0 unchanged and existing retention policy. This is a specific implementation recommendation for a testbed.
2. **Prioritize protocol challengers:** yes, P2p with its own availability rules, source-native E4/E5, P3 and P4; archival R6 vs R5. No new safety theorem is assumed.
3. **Select a qualified complete production configuration:** no. No such configuration exists in the current evidence.
4. **Authorize new consensus, eligibility, retention, custody or execution semantics:** no. These require the applicable governance, proof and physical gates.

Any recommendation can be overturned by its falsification tests. If a simple transport improvement on existing Momentum satisfies the approved service targets, a replacement consensus protocol does not earn preference merely by being newer. If no D1 configuration improves the baseline without weakening independence, retain D0 and revise the topology/admission target rather than impose a privileged Sentinel tier.

## 2. The proposed architectural contract

### 2.1 Preferred endpoint and minimum-change first build

```mermaid
flowchart TD
  A[Account-chain authors] --> T[Independent Sentinel transport: authenticated forwarding]
  A --> F[Nonexclusive direct native route]
  T --> B[Protocol-native broadcast and availability]
  F --> B
  B --> O[Pillar ordering, source-native eligibility]
  O --> X[Native deterministic validation and execution]
  X --> M[Canonical executed Momentum and historical context]
  M --> C[Independent archive writers and custody]
  C --> H[Content-addressed authenticated history]
  M --> H
  H --> V[Independent native replay]
  H --> Z[Zeno assignment and source replay]
  H --> E[ZVM inbox and EVM derivation]
```

Arrows are obligations and candidate data flows, not proposed wire messages. The archive consumes authenticated canonical data; it is **not** permission to remove a source protocol's hot-path availability, write-ahead persistence or historical-retention requirements. Until a new custody policy is approved, retain the reference history obligations and measure R6/R5 with duplicated test data on a sidecar. Archive lag must not silently turn already ordered required data into unavailable history. If the approved storage ceiling is approached, throttle or halt additional admission under canonical rules while protecting already admitted/certified obligations. A new archive promise is a release prerequisite only after its proof and activation are authorized. Do not stall an existing source protocol on an unqualified sidecar or let it discard data because the sidecar reports a receipt.

The common T layer forwards original signed objects or authenticated chunks with validated identity, length, digest and version. It can implement multiple paths, bounded queues and duplicate suppression without becoming an author, vote signer, certification authority or sequencer. Local transport IDs are never substituted for canonical order keys. Workers may check inexpensive syntax/authentication to protect their own resources, but cannot make a canonical rejection or change eligibility, and direct submission bypasses them. Deduplicate only exact authenticated transport identities; don't collapse conflicting same-account or same-height inputs whose handling matters to the reference. A worker receiving bytes does not attest that the Pillar possesses or has executed them. A split Narwhal worker architecture requires source-level proof when certified-worker semantics change; the first profile borrows the worker separation principle only, not a transplanted Narwhal certificate.

### 2.2 Bounded admission, service classes and release

Inherit Paper 01 §2.1, Paper 04 §6.3, Paper 05 §6.3 and RFC-02/03 as cited. The proposed test harness implements a local resource cap in addition to existing canonical admission; it is not a new activated protocol format. Preserve the canonical reservation identifier, byte limit, domain, codec, epoch, admission context and `maxCertifyOrder` binding for every relevant promise. Enforce atomically `B_reserved + B_certified <= W_avail` under the approved policy; account for in-flight and temporary overlap/repair bytes within the appropriate bounded resource envelopes. A canonical state transition moves rather than duplicates credit; expiry and release require actual authorized evidence, not worker wall-clock guesses. A late ACK from a previous epoch cannot resurrect a released reservation. Persist idempotency/tombstones and test crash before/after certification, fsync, expiry and release.

Prioritize the following resource obligations, without granting unilateral canonical ordering to the transport scheduler: (i) valid source-native control and admitted live data; (ii) endangered custody repair, committed pending prefix recovery and existing obligations; (iii) independently serviceable history and new input admission; (iv) speculative fetch/prefetch. Their exact reserved shares are test parameters with bounded queues and documented service guarantees, not a universally correct strict-priority scheduler. Strict priority can starve history or repair and is therefore a falsifiable control, not the chosen algorithm. Use separate admission caps and minimum service for endangered obligations under the declared fault/timing model. If service cannot cover both already promised live and endangered historical work, reject new offered load, report degraded service and escalate. Do not recover capacity by unapproved deletion, lowering reconstruction threshold, suppressing older admitted inputs or allowing a faster new certificate to skip a blocked prefix.

### 2.3 Trust boundaries and failure cases

| Authority | Controls | Explicitly does not control |
|---|---|---|
| Account owner / native author | Signed input | Canonical global order |
| Pillar voting committee | Native consensus under its actual weighted fault model | Unverified external VM effects or independent archive identity count |
| Transport Sentinel | Routing, admission to its bounded local queue, retransmission | Vote on behalf of a Pillar, exclusive inclusion or finality |
| Custody operator | Authenticated byte/fragment storage and verifiable repair under its own promise | Canonical history, ability to satisfy a voting quorum by identity alone |
| Archive/index reader | Check canonical anchor, completeness and recovered bytes | Choose an alternative execution sequence from a relay's untrusted index |
| Zeno / ZVM executor or derivation client | Its actual authorized computation/verification | Rewrite native source context, force Pillars to run arbitrary external VM |

Network and custody failures may correlate with voting operators, provider regions, ASes, relay software, keys, finances and administrative ownership. A different role label is not proof of independence. Record ownership and physical/control domains, shared infrastructure, actual fragment assignment and fallback routes; use independently controlled identities for any declared count theorem. Model Byzantine voting stake, independent-custody corruption, additional unresponsive or permanently lost slots and temporal/mobile faults distinctly. Do not add independent failure probabilities without proving independence. In an authorized slot assignment, define the minimum over all admissible corrupt/unavailable sets of the number of *distinct valid and reachable* indices actually guaranteed at completion and during each active epoch. Require at least the code's reconstruction rank; prove valid codeword binding and termination under the actual guards as well. This necessary index bound is not a sufficient AVID or broadcast theorem. When a profile requires full-payload possession (e.g. IIP-12 strong vote), no number of fragment receipts alone may substitute. This directly preserves the A100/C200/B400 joint honest-signer witness counts 9/42/82, distinct from strict weight-prefix thresholds and from a proposed independent custody committee.

## 3. Complete profile register and explicit recommendations

Profiles are experiment sequences and conditional end-state hypotheses. Source-native controls retain their actual B/A behavior. For any new adapter, test without it first; if the source theorem does not cover the adapter, it has not inherited that theorem. H0 is always the reference oracle; D0 is always a nonexclusive route, with a separately declared lower-service fallback. A historical R6/R5 experiment is out of the consensus critical path until a qualified integration proves otherwise.

| ID | Hot path (ordering / B/A / T) | Retention and reading | Disposition / what earns advancement |
|---|---|---|---|
| Q0 | P0 actual current optimized native delivery, D0 | R0 / H0 | Mandatory truth and resource baseline; Go and Rust if available, not assumed equivalent |
| Q1 | P0 unchanged / unchanged native rules / independent Narwhal-inspired D1 with D0 bypass | R0 + H1 mirror, H0 verification | **First implementation**; minimal semantic change; requires parity, nonexclusive fallback and measurable gain |
| Q2 | Q1 first; then corrected P2p compact dense / native B/A / proof-compatible D1 only | R6 archive challenger + H1/H0; optional H2/H3 only after anchor proof | **Preferred staged target for research**; no inherited compact-codec, weighted liveness or custody-composition proof |
| Q3 | Source-native Starfish E4, then E5 Speed; compare actual useful-push, pull and causal modes where valid | R6 or independently tested R5 + H1/H0 | **Strongest integrated encoded-DAG alternative**; must beat Q2 end-to-end under matched resilience and actual costs; weighted ACK and pending-prefix proof first |
| Q4 | P3 Bluestreak native sparse / native pull and claim guards, D1 only if proved | Same archival/replay experiment as Q2 | Mandatory sparse control; leadership concentration, vote retrieval, weighted referenceability |
| Q5 | P4 Autobahn native lane/cut certificates / native prefix recovery, D1 transport only | Same R/H control | Mandatory distinct data/ordering architecture; certify lane ownership/prefix and cut fairness |
| Q6 | P1 Narwhal–Tusk; P2a Mahi-Mahi; original timing and availability/coin rules in separate runs | Same R/H control where compatible | Mandatory certified and asynchronous controls; no blanket synchrony assumption or coin substitution |
| Q7 | Source-native WB2/3/4/5 CT/MiniCast variants with original weighted participants; WB6 transport-only split separately | R0/H0 first | Weighted broadcast discriminator; no implicit Starfish or Mysticeti ACK replacement |
| Q8 | E7 Sparse-Starfish-Speed WIP; only source mode or separately approved proof program | R0/H0 first | High potential but deferred as a selection; coupled sparse-ACK/strong-vote proof missing |
| Q9 | Q1 or any individually qualified source-native hot path | R5 operational custody challenger, H1/H0 | **Preferred custody fallback/alternative** if R6 cannot satisfy dynamic handoff or real performance; no wholesale Walrus chain |
| Q10 | Q1 or source-native qualified path | R1/R2/R4/R7 controls; R8 pruning in independent experiment; H2/H3/H5 selective retrieval | Cost/guarantee variants, not required combined stack |

Q6 denotes two distinct runs, not a Narwhal–Mahi hybrid. Q2 and Q3 do not assume their transport interfaces are already proved. Q2 is the first ordering experiment preference on the basis of Volume II's pure-mode priority, not a claim of superior measured performance. Q3 is the most relevant integrated rival because Starfish's encoded dissemination and voting/availability rules are designed together; IIP-12 adds full-payload strong votes and pending-prefix resolution, not a simple networking optimization. Q4 and Q5 must be measured even if the Q2 and Q3 artifacts are easier to build. P5/P6 existing hybrid comparators remain in Volume II's inventory; retain their tests without authorizing a new hybrid or treating Q8 as an automatic substitute.

### 3.1 Why not choose the newest code across every layer?

| Candidate | Positive accepted discriminator | Decisive limitation / role |
|---|---|---|
| Narwhal | Explicit dissemination/ordering separation and worker parallelism (III-01) | First architectural pattern; actual source-certified worker trust cannot be moved silently |
| Corrected compact Mysticeti | Dense compact vs sparse modeled metadata close; source-weighted control (II) | Compact encoding hypothetical, liveness correction and weighted commit proof open |
| Starfish / Speed | Source-reported 86% fewer requests and 27% lower p99 latency following migration (III-03); integrated encoding | Same report 133% more bytes per sequenced byte and 16% higher well-connected-validator latency; cannot generalize from migration; full PDF/pins pending |
| Bluestreak / Sparse-Starfish-Speed | Lower ordinary reference metadata; explicit sparse candidate (III-03) | Illustrative 400-Pillar leader burst takes 2.04–3.58 s at 23 Mbps before competing work; WIP not proved; average traffic insufficient |
| Autobahn | Separate lanes and cut ordering | Source-native lane/cut safety, complete prefix and fairness still need audits |
| Balanced MiniCast | B400 leading max relay 33.204 vs Balanced CT 97.588 Mbps (III-02) | Full-rate modeled ordinary relay exceeds 23 Mbps; optimized bound still 32.960; small-batch recovery sensitivity reverses ranking; separate B experiment |
| R6 2D AVID | 3× stock, 6× initial dispersal and 4.5/n repair leading coefficients (III-04) | Static authenticated fault assumptions, codeword/completion and real proofs/handoff missing; no hot-path selection |
| R5 RedStuff | Operational committee-change evidence, repair-efficient storage (III-04) | 4.5× stock, 7× initial dispersal, 7.5/n repair model; external control-plane obligations; blob scale not payment batch scale |
| R7 MSR | Reduced stock in low-loss or inexpensive-repair regimes (III-04) | Repair cost can outweigh stock benefit; actual proof/subpacketization cost unknown |
| R8 eAVID | Healthy post-dispersal pruning savings ~42.86–49.25% in screened committees (III-04) | Extra-crash bound can fall below reconstruction threshold after one additional permanent loss; no default dynamic pruning |
| H1 / H2 / H3 | Authenticated complete source scan plus possible selective read savings (III-05) | Canonical projection and dependency completeness cannot be asserted from an index root |
| H7 sampling / FoldDAS / PeerDAS / Deep-frida | Optional independently scoped sampling controls (III-05) | Not full recovery, execution validity or durable archive; defer as a mandatory service |
| Dugong / Sailfish++ / adjacent broadcast and storage | Useful source-mode ordering harness or research controls | No new proof compatibility inferred; corrected Sailfish++ revision required, Dugong is not a data plane |

These dispositions eliminate certain *configurations or unjustified claims* rather than entire research families. No candidate's full theorem or source implementation is claimed newly verified. Do not interpret a reported relative production latency improvement as measured Zenon finality. In Paper 03's synthetic finite repair model at B400, for two full-copy deliveries per missing recipient, pull vs coded is 608.359× vs 1843.711× at 4 KiB and 599.071× vs 410.055× at 537 kB. This is precisely why Q1 should start with simple useful forwarding and Q3 must compete on actual batch and fault traces. It does not prove a universal crossover or a Starfish wire coefficient.

### 3.2 Compatibility requirements per consensus candidate

| Ordering control | What D1 can provide without new semantics | What cannot be offloaded by assertion |
|---|---|---|
| P0 | Authenticated original message forwarding, alternate route, bounded retry | Existing authorization, execution, source ordering or finality |
| P2p | Deliver exact DAG objects and required dependencies, help retrieval | Compact ref reconstruction or weighted commit/skip/pacemaker proof |
| P3 | Forward sparse claims and requested vote/reference material | Verify leader claim completeness, avoid equivocation, guarantee reachability |
| P4 | Transport source lane data and certified cut dependencies | Replace native availability certificates with arbitrary storage receipts |
| E4/E5 | Forward source-native encoded fragments, ACKs, requested full payload | Change meaning of ACK, strong/full possession, weak vote or pending resolution |
| P1 | Transport original primary/worker objects, signatures, certificates | Assume external independent workers are covered by original custody theorem |
| P2a | Deliver under stated fair asynchronous model, preserve original messages | Treat deadlines as absence proofs or replace coin/async availability with synchronous timeout |

Run source-native equal-count controls at valid source committee sizes first, then actual weighted A100/C200/B400 configurations only after distinct proof obligations are registered. Adaptation of a count-based n=3f+1 theorem to weighted stake or multi-slot operators is not an experimental tuning parameter. All source modes must be versioned; one source harness's flag support does not establish proof-compatible composition. Use the iotaledger/starfish `push-useful` mode as its production baseline according to the inspected README; compare `push-causal` and `pull` as their actual supported source modes. Profile classical and PQ authentication separately (Ed25519/BLS and SLH-DSA flags where provided); no blanket PQ guarantee for other components or implicit signature substitution.

## 4. Integrated physical and economic discrimination (new executed planning screen)

### 4.1 One conserved stream, separate physical transfers

Use the common offered workload L = 2,148,000 raw B/s (2,000 × 690 native, 500 × 1,024 Zeno, 500 × 512 ZVM). F = 1.15 illustrative framing; B = 8FL/10^6 = 19.7616 Mbps. N=400 full validators in this sensitivity. A distinct full copy to each gives D = NB = 7,904.64 Mbps aggregate delivery. This is a normalized delivered payload obligation; it becomes aggregate remote final-hop egress only under the explicit all-remote assumption. Local delivery and actually reused transfers reduce distinct physical bytes and must be measured. We do not add D to a native dissemination total that already accounts for it. Nor do we multiply the entire stream by the number of authors before calculating its offered bytes.

For a candidate independent relay pool of S installed endpoints, assume exactly one of those endpoints sends each final-hop copy, and A = S − ceil(S f) remain send-capable after an endpoint loss fraction f. Let d be an archival initial-write leading coefficient, a a single destroyed slot repair coefficient, H a raw archival stock, z replacements within T seconds. Define a conditional shared-pool planning ledger:

```
H = L * 86400 * days             # raw bytes
Q = D + d*B + 8*F*z*a*H/(T*10^6) # aggregate modeled Mbps
mean = Q/A
peak_assumed = sigma * mean
link_needed = reserve + peak_assumed
link_planning = reserve + peak_assumed / 0.8
```

All historical dispersal/repair sends in Q are assumed distinct from final-hop sends **and** assigned to the active relay pool for this sensitivity only. In actual AVID/Walrus some senders/targets may be external to that pool, and storage slots and relay endpoints need not be the same entities or count. The separate 100-slot archival stock below is a fixed logical control; co-location requires an explicit slot mapping and a separate proof. If custody traffic runs in an independent pool, omit these terms from the relay ledger and provision them on the actual senders; total distinct physical transfer accounting still includes them. Origin ingest, other inter-worker transfers, real consensus/control beyond reserve, retries, proofs, serving archive reads, attack traffic, client egress and execution/storage constraints are absent from Q. The skew factor sigma is an assumed max/mean ratio, not derived from a real scheduler. The 2 Mbps reserve is a planning sensitivity from the predecessors; the additional 20% headroom is a **proposed research sensitivity**, not an inherited cap or guarantee. These calculations can rule out a budget under the specified assignment, but cannot qualify one that fits.

### 4.2 Relay availability and concentration sensitivity

Fixed 30-day H=5.567616 TB; R6: d=6, a=4.5/100; R5: d=7, a=7.5/100; R7 gamma=1.8: d=6.12, a=16.2/100. Assume ten separately repairable destructive events in 24 h (not an assertion about ten simultaneous faults or corruption tolerance). R6 adds 118.5696 Mbps live archival write plus 266.7816 Mbps repair; R5 adds 138.3312 + 444.636 Mbps. No historical read charge in this table. Under a real storage-only repair scheduling arrangement those terms are charged on the relevant helpers and targets instead.

| Relay profile | No lost endpoints, even split; link + reserve | 10% lost, sigma=1.25; link + reserve | Same with 20% modeled payload headroom |
|---|---:|---:|---:|
| S100 final hops only | 81.0464 | 111.7867 | 139.2333 Mbps |
| S100 + R6 distinct writes/repair | 84.8999 | 117.1388 | 145.9235 Mbps |
| S100 + R5 distinct writes/repair | 86.8761 | 119.8834 | 149.3543 Mbps |
| S50 final hops only | 160.0928 | 221.5733 | 276.4667 Mbps |
| S50 + R6 distinct writes/repair | 167.7998 | 232.2775 | 289.8469 Mbps |
| S344 final hops only | 24.9786 | 33.9767 | 41.9709 Mbps |

All numeric rates in this table are Mbps; the 20% column means at most 80% of capacity remaining after reserve used by these modeled terms. It is not a measured traffic bound. S100 at 100 Mbps no longer fits even the final-hop stress case; S100 at 200 Mbps is the first **provisioned reference point** for the experimental design, not a required Sentinel link speed or selected operator count. S50 at 200 Mbps fails that final-hop stress. S344 residential fits only under the almost perfectly even, no-loss final-hop model; remaining capacity is essentially zero. Moving fanout off Pillars does not make the network cheap or failure-proof. **Additional inter-worker sensitivity (review M1):** uniform origin shares forwarded once to the other 99 of 100 relays add B × 99/100 = 19.563984 Mbps mean egress per relay; conservatively holding this aggregate inter-relay byte volume constant after 10% endpoint loss and applying 1.25 skew gives 27.1722 Mbps peak additional egress (24.4550 Mbps with skew alone). These are distinct transfers only if not reused by other legs; actual fan-in, redistribution, topology and correlated peaks must be traced. Adding that stress term to the R6 ledger gives approximately 144.31 Mbps including reserve, or 179.89 Mbps with the same 80%-utilization headroom convention applied to both payload terms. Thus 200 Mbps is a tight experimental reference, not a comfortable margin; 100 Mbps is excluded even before this leg. The original table and harness deliberately omit this sensitivity.

For link C and reserve R=2 Mbps, the same model requires at least ceil(sigma Q/(C−R)) active endpoints; choose the smallest S with S−ceil(S f) at least that many. With no additional headroom:

| Link per endpoint | Loss / skew | Final hops only | + R6 distinct archive | + R5 distinct archive |
|---|---|---:|---:|---:|
| 25 Mbps | 0% / 1 | 344 | 361 | 370 |
| 25 Mbps | 10% / 1.25 | 478 | 502 | 514 |
| 100 Mbps | 10% / 1.25 | 113 | 118 | 122 |
| 200 Mbps | 10% / 1.25 | 56 | 59 | 60 |

These are capacity minima for a hypothetical allocator attaining the skew limit, not minimum Byzantine-safe operators, a proof of topology or an instruction to create that many Sentinel slots. The 10% service-loss sensitivity is separate from voting-stake and storage-fault assumptions. It can be optimistic if the same provider outage removes many relay and storage operators, or malicious workers waste substantial capacity without going offline. Size the actual topology using constrained routing, per-destination fairness and adversarial traces. Pre-register S=50/100/200/344/400 and 25/100/200/1000 Mbps service sensitivities; include 0/10/20% endpoint loss and provider/AS-correlated outages. An operator holding multiple endpoints counts once in the relevant administrative independence metric. Report concentration by actual traffic and custody assignment, not merely node count.

### 4.3 Direct fallback is a bounded service, not magic redundancy

Consider direct authenticated fanout from m equally loaded origins, each delivering its share to N−1 remote peers. With budget C−2, the payload-only ceiling on the fraction of the fixed mixed workload is min(1, m(C−2)/(B(N−1))). For N400, C=25 Mbps, m=1 gives 0.2917% of the stream (5.834 native payment-equivalents/s if all three rates scale together); m=10 gives 2.9170% (58.340 native/s); m=400 gives an ideal full-stream cap, leaving only ~3.288 Mbps at each equal-origin node after the assumed reserve and actual direct fanout payload. This is **not** a measured fallback throughput or a guarantee of balanced authoring, consensus liveness, execution, fairness or preservation of existing admitted work. The per-origin traffic floor includes fanout only, and origin/author placement may be quite different. At C=35 there is another sensitivity, not a replacement for the inherited limit. A single-origin degraded route with all-native workload is a different workload, not the fixed mixed-rate result.

A legitimate fallback must be pre-tested with malicious or absent Sentinel routes, preserve all reference-native checks and source order, service already admitted data and pending historical obligations, and throttle new offered demand within an approved liveness/admission policy. Reserve a path to submit independently, not just a read-only RPC. The protocol cannot require every client to be its own high-bandwidth fanout origin; independent reachable native submission routes and authenticated retrieval must exist. If required minimum degraded admission cannot be met, either add an independently operated capacity tier, choose a different topology, or reject the deployment profile. If there is no source-valid recovery or safety margin, halt new admissions rather than invent an availability certificate or drop an already admitted object. Document recovery and re-entry conditions. A relay routing outage alone must not activate new consensus rules or a different fork.

### 4.4 Historical stock and cold-sync constraints

At 30/90/365 days raw stock is 5.567616/16.702848/67.739328 TB (III-04). Using the 100-slot leading terms and a 24-hour single-target repair window:

| Profile | 30-day aggregate stock | 30-day one-target ingress floor | 90-day one-target ingress floor |
|---|---:|---:|---:|
| R6 | 16.702848 TB | 26.6782 Mbps | 80.0345 Mbps |
| R5 | 25.054272 TB | 44.4636 Mbps | 133.3908 Mbps |
| R7 gamma=1.8 | 10.021709 TB | 96.0414 Mbps | 288.1241 Mbps |

These are ideal framed transfer rates, not total endpoint bandwidth or repair deadline guarantees. Add concurrent live, actual helper skew, decoding, writes and proof verification. R6's advantage over R5 is a credible reason to prototype it; actual dynamic reconfiguration must be earned independently. R7's partial economic crossover is 10.2564 events/month on raw repair bytes, or 8.9186 on framed repair egress at equal numerical c_e/c_s=1 and n=100; it is not an empirical churn frequency. Clean handoff pricing is different. R8's static pruning promise cannot silently grant a dynamic one: one additional permanent loss beyond its stated F in the 100-slot witness can lower guaranteed indices from 68 to 66 before all-Done and from 67 to 66 after pruning, below K=67. Maintain old custody until valid replacement and canonical activation. No approved retention horizon follows from a 30-day sensitivity; preserve required history and dependencies regardless of stock age until a lawful alternative is verified.

For cold replay of D days while arrivals continue, any target catch-up duration U days requires effective raw service at least L(1+D/U). This combines the new data rate and backlog reduction. The framed ingress floor is 8F times that rate. For 30 days / 7 days the floor is 11.353714 MB/s raw and 104.454171 Mbps ingress; hence even infinite CPU cannot reach that target at the inherited 100 Mbps link under the assumed full-stream framing, absent an approved workload/compression/trust change. For 30 days / 30 days: 4.296 MB/s raw, 39.5232 Mbps ingress. For 90 days / 30 days: 8.592 MB/s, 79.0464 Mbps. Paper 05 independently demonstrates 75.6338 days for a 30-day backlog at 100 Mbps / 3 MB/s replay, and 113.1735 days at 25 Mbps / 3 MB/s. A service at or below L never drains live backlog. These are optimistic fluid floors excluding random access, dependency proof, CPU contention, storage and archival availability. We propose 30-day recovery within 30 days as a **research target for the 30-day test corpus**, not an authorized protocol requirement; seven-day recovery is a stress target. RFC-00 §10’s locked <30-minute authenticated checkpoint/snapshot sovereign-bootstrap gate (F1/F2, 10M-account / 100M-block fixture) remains separate and unchanged; the 30-day full-history replay sensitivities here concern F0/H0 without trusting a checkpoint and do not replace that gate or equate its starting trust with full replay. An operator-friendly maximum cold join time and starting trust must be set by the maintainers before qualification, not silently lowered by the experimenter. If actual replay falls below the declared target, increase service, optimize validation or research an explicitly approved checkpoint with preserved independent history rights; do not present a trusted snapshot as full replay.

### 4.5 Costs and operator viability

At 30 days of constant offered load, all-remote final-hop deliveries alone total 2,561.10336 decimal TB framed. A hypothetical currency price per billable TB of 0.5/2/10 yields 1,280.55/5,122.21/25,611.03 currency units per month, as in Volume II. Do not assume every transmission is billed the same way; these are deliberately comparable accounting sensitivities, not actual quotes or payouts. For the same distinct-transfer assumption and ten separately repairable destructive events in a **month** (not the preceding one-day burst repeated for every day), at price 2 per framed TB:

| Profile | Variable transfer cost only / month |
|---|---:|
| Final-hop only | 5,122.21 |
| + R6 initial writes & repair | 5,204.80 |
| + R5 initial writes & repair | 5,221.45 |
| + R7 gamma=1.8 initial writes & repair | 5,221.32 |

R6 and R5 cost differences here are modest because the conserved full-copy delivery dominates. That is not a conclusion about actual costs, especially where archive reads, stock, proof compute or bundled bandwidth dominate. Do not extrapolate this partial marginal comparison into a Sentinel reward proposal. Let each independent operator i have an audited monthly fixed cost F_i (hardware amortization, power, ISP/colo, staffing, risk reserve) and variable bills on the actual measured direction/region/traffic tiers and storage. The total mandatory service cost includes Pillar, Sentinel, archival/index, proof and domain execution roles only to the extent required by the promised service; identify payer and physical transfer once. INV-05 requires a sustainable, distributed operating model under realistic concentration, attrition and churn. In the inherited homogeneous pool example, if variable cost alone exceeds available service revenue, reducing operator count cannot fix it; a positive residual must also cover the required independent operators' fixed costs. For heterogeneous operators evaluate individually, including correlated provider loss and unprofitable withdrawal. Freeze actual costs, current service revenue, approved collateral/reward rules and affordability bounds with owners during WP0; we invent no token emissions, slashing proof or price. A proof of possession is not a proof of latency, sufficient availability, truthful capacity or incentive compatibility. Service audits, payment for measured work and any incentive mechanism are separate research requiring governance and security review.

## 5. Native, Zeno and ZVM verification is a hard compatibility gate

Retain Paper 05's C/P/D/E split: canonical source authentication, complete ordered projection, recovered bytes and independent execution. A proof of membership is insufficient for a query claiming completeness. The accepted toy interval test checked 6,545 positive ranges and rejects specific omitted/reordered/wrong-root cases, yet a truncated index passes against its own untrusted root. That result governs the retrieval recommendation: start with H1 untrusted content-addressed locator and authenticated full scan H0; construct H2 positional and H3 namespace alternatives only with canonical root/count anchoring, no-event coverage, actual dependency closure, and versioned execution order. A root over an index created by an untrusted Sentinel is not an anchor. If the existing L1 lacks a sufficient commitment, a proposed authenticated projection needs separately reviewed canonical proof or commitment changes, not a hidden API substitution.

For native readers, full validation must recover the complete required source bytes, preserve send/receive dependencies, authorization, plasma, rejection and state rules. A 30-day archive sensitivity does not authorize deletion of older canonical history. Native validator storage rights and replay availability are distinct from keeping all historical bytes on every validator; any change to retention must preserve actual recovery obligations and be approved.

For Zeno, use the actual Settlement assignment ordinal and version, original source account-block bytes and hash, source Momentum hash/height/time, assignment evidence, dependent escrow/withdrawal/proof context and applicable canonical rules. The Send may precede the assignment by many Momentums. `DecodeAssignedInput` and `follower.go` are source-bound inherited evidence (III-05 §2.2; actual pinned sources [10]). Do not simply filter raw Sends by a namespace. Compare the exact input contexts, canonical ordinal order, rejects and outcomes through owner-approved fixtures. Zeno's Phase 1 trust model is not changed by faster availability; any future fraud/validity proof is versioned and separately tested. Do not require every Pillar to execute the external VM/prover.

For ZVM, preserve complete ordered inbox/envelopes, source positions, dependency chunks, accepted/rejected/duplicate rules, empty public Momentum boundaries, timestamps and fork/activation parameters. Under the current one-to-one public Momentum/EVM proposal, do not increase public cadence to 4 Hz with integer wall-clock timestamps: four consecutive Momentums within a second cannot all satisfy the strict-parent Paris Engine API rule. Internal ordering cadence and historical segment grouping are different clocks; a 60-second archive segment does not merge Momentums or change execution time. Hold current public semantics in the first build. If later changing cadence, require a separately versioned and reviewed mapping, replay/receipt/root parity across independent clients and explicit ZC-04/08/10 approval. Actual private ZVM implementation and final vectors remain unavailable here. The 2026 proposal and source pin are references, not conformance evidence.

Selective retrieval could benefit domain consumers: at 60-second grouping and 96 B additional metadata/event, III-05 modeled Zeno 5.152045 Mbps, ZVM 2.796845 Mbps and both 7.948852 Mbps vs 19.7616 Mbps full. These exclude extra dependencies and proof-serving costs and do not reduce native full-validator input. Only advance H2/H3 if the net measured useful-byte and independent replay gains persist with real metadata, cross-range data, proof verification, canonical root generation, failure handling and full index-building cost. Retain H0 to falsify any optimized index. Sampling (PeerDAS/FoldDAS/Deep-frida) may later provide scoped availability evidence for a lightweight role, but not execution completeness or full byte recovery. Static sampling probability is not a proof against adaptive withholding or correlated failures. Do not mandate sampling, checkpoints or external proof systems in Q1/Q2.

## 6. Implementation sequence and actionable deliverables

The following extends WP0–WP7 without resetting or replacing them. Work can run in parallel where dependencies permit; no later work cancels an earlier gate. Start engineering now, not another general survey.

| Stage | Deliverable | Decision on completion |
|---|---|---|
| A — WP0/WP1 | Immutable Go/Rust and source-mode artifacts, exact historical oracle, workload, Zeno/ZVM owner vectors, source theorem/fault versions, role/economic contracts; optimized P0 native resource trace | Identify actual bottleneck; if execution/storage dominates, fix it before attributing improvement to consensus |
| B — WP2/WP5, Q1 | Minimal T workers in existing P0 testbed; authenticated source-preserving forwarding, duplicate/queue protection, D0 bypass, H1 locator and H0 scan; unchanged native/consensus decisions | First go/no-go for D1; stop if replay or inclusion changes or worker is exclusive |
| C — WP2/WP3/WP4 | Equal-count source controls for P2p/P3/P4/E4/E5 and P1/P2a; exact serializers and weighted proof/ACK tests; CT/MiniCast as distinct WB track | Exclude concrete formats over budget or unsupported substitutions; decide which pure modes can enter matched physical tests |
| D — WP3/WP5 | R0/R1/R2 vs R6/R5/R7/R8, same authenticated archival objects and held stock, repeated fault/handoff; keep old history, measure complete replacement and return | Prefer R6 only if recoverability, dynamic epochs, economics and real decode/repair beat or justify it; use R5 as principal operational alternative; keep simple safe control if neither passes |
| E — WP5 | H2/H3 complete-projection tests and native/Zeno/ZVM differential replay with actual dependency closure, cold start and malformed proof tests | Optional selective path only after canonical anchor and all dependencies proved; checkpoint and sampling separate review |
| F — WP6 | Integrated physical Q1, then individually proof-admitted Q2/Q3/Q4/Q5 and controls; simultaneous live, reads, repair and cold-start load, full Pi limits and economics | Reject concrete failures, record feasible workload regions; no qualification by simulation alone |
| G — WP7 | Exact manifest, full gate ledger, independent reruns, Pareto/operational decision, migration/spork and maintainer review | Select only a fully passing profile with declared semantics; otherwise NO QUALIFIED CONFIGURATION |

### 6.1 First code boundary and observability (not production implementation)

For the Q1 transport-only build, isolate a relay process or sidecar from the native reference client. Its versioned adapter exposes authenticated send, receive, retry/cancel, byte counters and status. No `vote`, `finalize`, `assign_input`, `authorize_release` or `execute_external` endpoint. The native adapter validates exactly the same signed bytes, rejects malformed frames before unbounded allocation, and uses its original admission and consensus state machine. Pair the Q1 reference adapter with RFC-03 §2’s Pillar-local aggregate egress shaping and pre-allocation response reservations/bounds: the documented go-zenon-v1 `internal/protocol/budget.go` per-peer 16 MiB/s (134.217728 Mbps) allowance and post-construction reply accounting (Architectural Renaissance Appendix A C-05/C-11) cannot protect a 25 Mbps aggregate uplink or bounded RAM against a flooded relay. Test concurrent adversarial requests and ensure reservation/release and response construction are bounded before allocating; no sidecar trust or semantic change is implied. If existing software cannot expose such a boundary without changing semantic behavior, record that as a Q1 blocker rather than silently patching consensus. An independent index process may serve opaque canonical archive segments, immutable content hashes and locator hints; the reader still checks source evidence and scans. No new canonical field is emitted in Q1. Use reference-native archives as truth and duplicate data for storage research until safe replacement is proved and approved.

Instrument with deterministic event/object IDs and per-role counters from serialization through send, arrival, validated receipt, eligibility, order, execution, durability and retrieval. Record per-hop actual bytes and distinguish distinct copies, local delivery, retransmits, proofs, control, archive writes, repair and historical reads. Counters are telemetry, not signed proof. Cross-check packet capture/interface counters against object accounting and all roles. Record refused admissions, failures, timeouts, missing observations and incomplete tail intervals in denominators. Measure p50/p95/p99 and worst for remote native spendability (not certificate only), assignment availability, ZVM replayable block, recovery of oldest admitted input and pending prefix; report safety separately. Observe actual resource accounting including reserved/certified stock, transient unpruned data, target epoch overlap, WAL/DB compaction and writes.

### 6.2 Experimental manifest and fairness

Use shared source inputs and actual dependencies; fixed seeds and paired fault schedules, repeated runs, synchronized measurement and exact release configuration. Freeze actual source-supported object sizes and 4/64 KiB, 537 kB and up to 2.148 MB sensitivities; do not pretend aggregate input per interval is each author's payload. Test 1/2/4 Hz internal cadence only where source-valid and preserve public Momentum cadence. Evaluate 0.5×/1×/1.25× offered workload and native-only plus mixed, burst, skewed origins and adversarial requests. Report admitted/ordered/executed/durable counts separately for native, Zeno and ZVM events; external execution rate is separate. Match the durability and service commitments of comparisons, not just input TPS. Record actual proof formats, node count, weight, codec, timers, signatures, retries, topology, worker roles, data distribution, power and storage configuration. Do not compare a healthy optimistic mode to a worst-case recovery mode without labels. Source-native useful push, causal push and pull are separate measured profiles. For every claimed causal improvement record ablation: Q0 vs Q1 transport only; same Q1 hot path with R0 vs R6/R5; H0 vs H1 and H2/H3; source-native ordering vs its proved D1 adapter. A comparison between Q2 and Q3 alone cannot attribute gains to encoding versus consensus rules.

Preserve locked Volume II reference limits: instrumented voting and full-validating Pi 5 (4 Cortex-A76 cores, 8 GB RAM, NVMe, active cooling), peak RSS <=6.5 GB, active storage <=1 TB, annualized host writes <=150 decimal TB under declared continuous load, 12 W DC / 15 W AC 24-hour means and 16 W DC sampled peak, framed control <=15 Mbps per direction, total <=100 Mbps ingress and <=25 Mbps egress, 100–250 ms RTT, 1s/60s windows and backlog; 35 Mbps separate sensitivity. At least three physical full-validating voting Pi peers in required Regime C mixed testbed; not passive observers; 24-hour compaction-drain run plus separate burst, recovery and cold tests. Freeze exact full inherited regime/load/latency targets from RFC-00/Volume I before execution; these screens do not relax any of them. Provisioned workers need independently declared and tested limits including ingress, egress, memory, storage, repair, proof CPU and operator budget, with real distribution and cost audited. Do not apply the Pillar residential cap blindly to a deliberately provisioned Sentinel or exempt it from all economic requirements. Treat classical and post-quantum horizons separately, with actual cryptographic dependencies, key setup and resource costs.

## 7. Explicit decision thresholds and falsification gates

### 7.1 Hard gates first

All inherited RFC/INV, EC/W/T/X/D/F/C/A/J/DII, ZC-01–10, WP0–WP7, SDG-01–07, WB, ED1–8, CR1–8 and H-01–10 obligations remain applicable as specified by their frozen sources. WB/SD profile names are experiments, not claims of passed gates. Record a separate outcome for each applicable gate: PASS, FAIL, NOT RUN, NOT APPLICABLE with precise rationale; distinguish arithmetic, source theorem, simulation, implementation, physical and conformance evidence. No aggregate score can compensate for a safety or semantic failure. The following SSEL tests are decision-level cross-layer discriminators; they are additional, and all are NOT RUN as protocol/integration/physical experiments. Appendix A is only a model screen.

| Gate | Required discriminator | Reject or stop condition |
|---|---|---|
| SSEL-01 | Immutable reproducible source, exact serialization and reference oracle | Missing required proof/source/vector: not eligible for qualification; any unexplained differential divergence excludes the configuration |
| SSEL-02 | T boundary: malicious/absent workers, duplicate/reorder/conflict, independent submission/retrieval, no changed eligibility | Exclusive relay, forged identity/possession accepted, altered canonical validity/order or lost already admitted obligation under declared premises |
| SSEL-03 | Weighted B/A and custody: exact source guards, independently proved fault/assignment/reconstruction and epoch rules | Counterexample to safety, insufficient valid retrievable rank/possession, unsupported weighted substitution or unapproved composition |
| SSEL-04 | Live queue and bounded credit under stalls, repair, 10% turnover and provider loss | Any canonical credit leak/double return, unauthorized release, required-byte loss, cap breach or sustained backlog growth at claimed service load after stabilization |
| SSEL-05 | Real physical gates across all roles, per-node peak and simultaneous workload | Any inherited hard cap failure under its test semantics; unsupported mandatory provisioned role or resource double-counting |
| SSEL-06 | Dynamic custody recovery: interrupted epoch, destructive loss, mobile-fault and malicious helper tests; compare 30/90/365 stock sensitivities | Failed recoverability within declared premises, incorrect repair accepted, old release before valid target/activation, or cannot meet approved repair service window |
| SSEL-07 | C/P/D/E oracle: native, assigned Zeno, ZVM with source evidence, actual receipts, reorg and exact time/activation | Any unexplained omitted/added/reordered input, unauthorized trust or cadence change, incorrect effect/root or incomplete dependency accepted |
| SSEL-08 | Cold full replay and optional selective retrieval under live load and finite caps | Effective service <= live rate, failed approved cold target, omitted dependency or unanchored completeness, exclusive indexer, unapproved snapshot trust |
| SSEL-09 | Economic and independence audit including correlated operator/provider failure, attrition, capacity and all payer costs | Infeasible cost under approved service budget, unsafe concentration, no viable independent fallback or hidden mandatory cost; missing evidence remains NOT RUN |
| SSEL-10 | Integration/migration and rollback, approved interfaces, owner review; scope of RFC-01 escalation | Unapproved new consensus, custody release, hybrid, timestamp or economic changes; no production authorization implied by prototype recommendation |

### 7.2 Preregister comparative decision thresholds (proposals, not inherited RFC limits)

Before matched runs agree on the exact service-level targets with maintainers, publish the fault envelope and freeze admissible configurations. The following thresholds are proposed to make the research recommendation falsifiable; they do not silently become constitutional requirements. If owners require stricter values, retain those; if a threshold changes, rerun the comparison and publish the reason rather than tune after seeing results.

* **Q1 vs Q0:** at matched admitted and durable goodput, same native effects and proof/service contracts, at declared target/stress loads (250 / 1,000 / 2,000 native payments/s, with the declared mixed-load components where applicable), not idle or near-zero load, target at least 20% reduction in p95 per-Pillar outbound wire demand with no increase in the maximum observed sustained window above the relevant cap. Do not accept merely transferring bandwidth to an unaudited provider. Require no more than 5% p99 native remote-spendability regression in healthy trials, no regression in approved domain-visibility and inclusion deadlines, and passing degraded-mode floor. If Q0 already fits and Q1 improves neither bandwidth nor operational independence, keep Q0. If Q1 fails the 20% gain but both profiles pass, do not claim D1 superiority; consider a smaller proof-compatible variant or retain Q0. Compare paired replicates with uncertainty intervals; an effect smaller than measurement variance is inconclusive, not a pass. These gain targets are research heuristics requiring confirmation, not a proof or a performance prediction.
* **Provisioned relay planning:** S100 / 200 Mbps initial reference, with 2 Mbps reserve and 20% modeled payload headroom sensitivity; test actual all-role envelopes, 10% random and clustered endpoint loss, 1.25 max/mean skew sensitivity, and 0.5×/1×/1.25× loads. If the real max role load or reserve needed exceeds provisioned service, change and retest topology/capacity with actual costs; if that makes INV-05 fail, reject. Headroom is not a substitute for measuring bursts or proof-compatible deadlines. The low-rate D0 ceiling in §4.3 is not the approved degraded service target; choose a concrete minimum before fault trials, and reject if not met. Never lower existing admitted obligations in response.
* **Q2 vs Q3/Q4/Q5/Q6:** same canonical source, comparable guaranteed service and fault/timing class; run matched healthy and fault cohorts, and compare p99 spendability, prefix and data-ready latency, durable goodput, max/p95 role traffic, repair and total cost. Promote a more complex ordering/availability path only if it passes all gates and improves at least one preregistered binding target without unacceptable regressions in the others. A conditional threshold for prioritizing engineering attention is >=20% gain in the identified binding resource or tail metric, with no >5% healthy p99 regression where latency is not the gain metric; stronger resilience may justify a separately approved trade-off even when healthy bytes increase. Compare full distributions and uncertainty; do not average asynchronous and partially synchronous guarantees into one score. If multiple non-dominated passing configurations trade cost against resilience, publish the Pareto set and obtain explicit decision criteria; no artificial scalar ranking. If none passes, apply inherited RFC-01 §9.1 rather than authorize a custom hybrid by this paper.
* **R6 vs R5/R7:** 30-day corpus, 100 logical slots and separately proof-valid committee sizes; test 10 separately repairable destructive replacements over 24 hours plus clean handoffs, source-valid simultaneous faults and clustered/mobile failure where the respective approved theorem permits. Target durable repair within 24 h for the 30-day stress while maintaining live and reader service, subject to actual approved repair SLA. Require zero incorrect repair or unsafe release in all traces and the corresponding proof obligation; passing finite tests does not prove safety. R6's lower source coefficients justify first effort, not a forced result. Prefer it to R5 only after comparable dynamic custody and real cost/repair advantage or a demonstrated binding budget improvement. R5 may win on epoch safety, implementation readiness or measured operational cost, provided equivalent recovery guarantees and caps. R7 may win on low destructive-churn cost under matched guarantees; compare clean vs destructive and raw vs framed billing. If none is safe, retain old history plus a simpler approved R0/R1/R2 control, do not prune. If current storage cannot support admitted demand, reduce future admission and seek approved capacity; no indefinite full-rate promise from an infeasible fallback.
* **H2/H3 vs H1/H0:** require exact projection equality, canonical anchors, all dependencies and full-history independence. Proposed gain threshold is >=20% reduction in actual consumer bytes for each domain for which an optimized service is claimed, including proof and dependency fetches, with no binding index/proof-serving budget breach. No adoption of unanchored filtering. Cold trial should demonstrate the approved target, with 30-day/30-day and seven-day stress sensitivities (§4.4); use effective measured replay while fresh input continues. Preserve full-native fallback even if selective retrieval is successful.

### 7.3 When to abandon the preferred architecture

If Q1 cannot preserve source behavior or demonstrate sufficient independent service, do not add R6 or a new DAG in hopes of obscuring the failure; address the T boundary or retain D0. If compact P2p cannot satisfy weighted correctness, actual serialization or physical caps, that configuration does not advance; Q3/Q4/Q5 are genuine alternatives, not contingency rhetoric. If Starfish's actual weighted ACK and pending rules prove incompatible, retain source-native evidence and reject the proposed adaptation without denying its performance in IOTA's stated model. If R6 lacks an implementable dynamic handoff proof or real benefits, Q9/R5 is the primary alternative; if neither qualifies, keep safe existing retention. If independent archival economics fails for every design at target load, the target or service provisioning must change through an explicit decision, not by assuming extra Sentinels, collateral or a fee-free backend. If no complete configuration passes every applicable gate, WP7 records **NO QUALIFIED CONFIGURATION** and the exact missing work. That is a successful negative research result rather than an excuse to ship an unproved hybrid.

## 8. Migration and staged rollback

Stage B is testnet/sidecar transport only, preserving native message formats and activated state. A relay service can be disabled with verified D0 direct bypass; prove draining or retransmission of admitted data and preservation of reservations on restart. H1 mirrors are nonauthoritative and can be rebuilt from authenticated canonical history. Introduce no mandatory dependency on a new archive while testing R6/R5. Any later A/R certificate or new wire/control contract requires versioned source-compatible design, historical replay and explicit authority activation. Prepare old/new membership and codec manifests, dual-serving or an explicitly verified joint promise, durable replacement evidence, resource overlap budget, and canonical activation before old release. Rollback from a protocol activation is not assumed possible by toggling a flag; a fork, finalized effects or old data deletion may be irreversible. Define upgrade, downgrade and recovery with maintainers, preserving outstanding reservations, deposits, withdrawals and historical source evidence. Stop new admission if safety slack cannot be maintained. Do not reinterpret a Sentinel route outage as a consensus upgrade signal.

## 9. Recommendation for independent review

**Build first:** Q1, an independent authenticated transport and history-serving prototype on optimized existing Momentum. Use Narwhal's worker separation as the architectural reference; measure D0 bypass and no new trust. Run WP0/WP1 and source-native controls concurrently.

**Target for the next qualified architecture:** investigate Q2, corrected compact Mysticeti with its own availability semantics, independent transport only if compatible, R6 repair-efficient archival custody as a separately qualified subsystem, H1/H0 with optional authenticated H2/H3. Preserve public settlement semantics and external execution independence. This is the preferred *research direction*, not a claim that compact Mysticeti or R6 has passed a theorem or physical gate.

**Strongest alternative:** Q3 source-native Starfish then Starfish Speed as integrated encoded-dissemination/ordering alternatives; compare Bluestreak and Autobahn independently, and retain mandatory Narwhal–Tusk and Mahi-Mahi controls. For custody Q9/R5 is the strongest operational alternative. Do not collapse these orthogonal choices into a single forced combination. Balanced MiniCast remains the primary weighted broadcast experiment; use real source-native WB comparisons, sender-aware variants and finite-wire recovery traces. Its modeled full-rate residential all-to-all configuration is excluded, not the technology itself.

**Defer as required production mechanisms:** Sparse-Starfish-Speed WIP until coupled proof and source pin, eAVID dynamic pruning until safe handoff, mandatory DAS or snapshot trust, separate native payment FastPath or full asynchrony solely for novelty, and any custom hybrid without RFC-01 escalation. The only claim now is priority and conditional exclusion. No forced external VM on Pillars, no exclusive gateway, no inferred reward schedule, no weakening of full-data delivery or history rights.

**The implementation thesis:** separate delivery, agreement and history without separating the network from its verifiable truth. Use simpler transport before changing consensus, preserve source-native availability, introduce independently proved durable custody and optimize retrieval only against complete canonical source. The architecture should remain replaceable at real proof boundaries, not at imaginary universal interfaces. The strongest evidence we have concerns conditional bandwidth, custody, proof overhead and replay barriers; the evidence we do not have is an end-to-end passing implementation. The next work is code, proofs, maintainer vectors and physical trials, not another paper claiming an unmeasured winner.

## 10. Primary source map and unresolved audit record

Use the frozen Papers 01–05 and Volume II for detailed source inspection and claims. No new public source material was required for this synthesis; the links below are inherited evidence locators, not a claim that a new browsing/verification was performed. Source freeze must acquire exact PDFs, revision dates, repository commits/tree IDs, build manifests, immutable theorem statements and actual serialization. In particular, the current Starfish full PDF was inaccessible in Paper 03, the Low-Complexity AVID canonical v2 PDF/proceedings must replace the mirror as authoritative evidence, source Capped Swiper artifact is not independently verified, and private/current Zeno/ZVM implementation vectors are still outstanding. The current published records may subsequently change; do not represent mutable repository URLs as pins.

1. Danezis et al., *Narwhal and Tusk*, EuroSys 2022, https://arxiv.org/abs/2105.11827 ; https://doi.org/10.1145/3492321.3519594 ; https://github.com/MystenLabs/narwhal (III-01, source abstract and inherited evidence).
2. Starfish, ePrint 2025/567, revised Nov 3, 2026, https://eprint.iacr.org/2025/567 ; IIP-2 https://iotaledger.github.io/IIPs/iips/IIP-0002/iip-0002.html ; IIP-12 https://iotaledger.github.io/IIPs/iips/IIP-0012/iip-0012.html ; research harness https://github.com/iotaledger/starfish (III-03, inspected abstract/spec/README, not immutable code audit).
3. Bluestreak, ePrint 2026/898, https://eprint.iacr.org/2026/898 (III-03 source version mirror, exact digest outstanding); Mysticeti https://arxiv.org/abs/2310.14821 and https://github.com/MystenLabs/mysticeti (Volume II source-control and corrected proof/codec requirements; no new audit).
4. Shoup, *Bandwidth-Balanced Reliable Broadcast in Stake-Weighted Networks*, ePrint 2026/2337, https://eprint.iacr.org/2026/2337 (III-02 full-text mathematical audit; source software reproduction outstanding).
5. Autobahn https://arxiv.org/abs/2401.10369 ; https://github.com/pwang200/autobahn ; Mahi-Mahi https://arxiv.org/abs/2410.08670v2 ; Dugong https://arxiv.org/abs/2611.27473 ; corrected Sailfish++ https://arxiv.org/abs/2505.02761v5 (III-01/03, Volume II; ordering and broadcast controls; precise source and proofs still to freeze).
6. Locher and Pignolet, *Asynchronous Verifiable Information Dispersal with Low Space and Communication Complexity*, https://arxiv.org/abs/2608.24636v2 ; https://arxiv.org/pdf/2608.24636v2 ; https://doi.org/10.1145/3816782.3819202 (III-04 Table 1 leading terms, version-marked mirror inspected there; authoritative archive freeze outstanding).
7. Walrus, https://arxiv.org/abs/2505.05370v4 ; https://github.com/MystenLabs/walrus ; https://docs.wal.app/docs/system-overview/red-stuff (III-04 source text and system evidence, not an independently reproduced deployment).
8. eAVID https://arxiv.org/abs/2608.15469 ; Committing AVID https://eprint.iacr.org/2024/685 ; Shelby https://arxiv.org/abs/2506.19233 (III-04, proof/implementation gates open).
9. NMT https://github.com/celestiaorg/nmt/blob/main/docs/spec/nmt.md ; PeerDAS https://eips.ethereum.org/EIPS/eip-7594 ; FoldDAS https://doi.org/10.1007/s12083-026-02315-6 ; Deep-frida https://doi.org/10.1186/s42400-026-00564-9 (III-05 scoped research controls; no source implementation qualification).
10. Zeno public pinned source manifest https://github.com/Zeno-L2/zeno-devnet/blob/cf1c9c0e0f0ca3b257bdbd019c5589c2c27f748f/sources.txt ; https://github.com/Zeno-L2/zeno-executor/blob/a14bf0e08dad8eabeb1a0e0add9bbaf1e2adac9f/internal/ledger/follower.go ; https://github.com/Zeno-L2/zeno-executor/blob/a14bf0e08dad8eabeb1a0e0add9bbaf1e2adac9f/internal/ledger/decode.go (III-05, Volume II inherited source evidence). ZVM proposal https://forum.zenon.org/t/zenoglyphs-vm-zvm/2371 ; Paris Engine API strict timestamp rule https://github.com/ethereum/execution-apis/blob/32fae20be73cdecc8881559682f533ec371e17d3/src/engine/paris.md (Volume II immutable reference; actual consumer parity unrun).

## Appendix A — Executed reproduction harness

Extract this Python block as `sentinel_selection_screen_v0.1.py` and execute `python sentinel_selection_screen_v0.1.py > sentinel_selection_results_v0.1.csv`. It emits 1,187 data rows, using the Python standard library and rational arithmetic. No network, protocol simulation, actual cryptography or physical test is included. Model constants are scenario assumptions, not approved settings. This is new synthesis arithmetic; original accepted paper harnesses remain separate.

```python
"""Conditional planning screens, not measured wire traffic or protocol proof."""
import csv,sys
from fractions import Fraction as F
from math import ceil
w=csv.writer(sys.stdout,lineterminator='\n');w.writerow(['section','profile','parameter','metric','value'])
def emit(s,p,k,m,v):w.writerow([s,p,k,m,f'{float(v):.9f}' if isinstance(v,(F,float)) else v])
L=2148000; frame=F(23,20); B=L*8*frame/10**6; N=400; final=N*B
# Each final-hop copy sent by exactly one active relay; separate archive transfers assumed distinct.
# 100 archival slots, 30d stock; 10 independent destructive events in 24h, not simultaneous fault theorem.
H=F(L*30*86400,10**12)
arch={'none':(F(0),F(0)), 'R6':(F(6),F(45,1000)), 'R5':(F(7),F(75,1000)), 'R7g18':(F(612,100),F(162,1000))}
for s in (50,100,200,344,400):
 for lost in (0,F(1,10),F(1,5)):
  active=s-ceil(s*lost)
  for name,(d,a) in arch.items():
   repair=10*a*H*10**12*8*frame/(86400*10**6)
   total=final+d*B+repair
   for skew in (F(1),F(5,4),F(3,2)):
    # 2 Mbps additional control reserve; 20% headroom is a proposed research planning sensitivity.
    # All modeled distinct transfers assigned to the same active pool for this what-if only.
    peak=skew*total/active
    key=f'S{s}/lost{lost}/skew{skew}'
    emit('relay',name,key,'active',active)
    emit('relay',name,key,'aggregate_payload_Mbps',total)
    emit('relay',name,key,'peak_payload_Mbps',peak)
    emit('relay',name,key,'link_with_2Mbps_reserve',peak+2)
    emit('relay',name,key,'link_with_2Mbps_reserve_and_20pct_payload_headroom',peak/F(4,5)+2)
# Minimum number of active senders for final hops; if failures remove ceil(S*loss), solve exactly.
for link in (25,100,200,1000):
 for loss in (F(0),F(1,10),F(1,5)):
  for skew in (F(1),F(5,4)):
   for name,(d,a) in arch.items():
    repair=10*a*H*10**12*8*frame/(86400*10**6)
    total=final+d*B+repair
    active=ceil(skew*total/(link-2))
    s=active
    while s-ceil(s*loss)<active:s+=1
    emit('relay_floor',name,f'{link}Mbps/lost{loss}/skew{skew}','minimum_installed',s)
# D0 fallback single origin sending to N-1 remote recipients, reserve only 2 Mbps;
# no consensus/control traffic counted beyond that reserve. Scale all three offered streams together.
for n in (100,200,400):
 for origin_count in (1,10,n):
  for link in (25,35):
   # equal source partition, all origins each send to n-1 peers; not a guarantee of fairness or eligibility
   f=min(F(1),F((link-2)*origin_count,1)/(B*(n-1)))
   key=f'N{n}/origins{origin_count}/{link}Mbps'
   emit('fallback','D0',key,'max_mixed_fraction',f)
   emit('fallback','D0',key,'native_payments_per_s_at_fixed_mix',2000*f)
# Cold replay deadlines: new arrivals continue; service must meet L+backlog/time, both CPU and wire floors.
for days in (1,30,90,365):
 for target in (1,7,30,90):
  service=F(L)*(1+F(days,target))
  key=f'{days}d_stock/{target}d_target'
  emit('cold','full',key,'raw_service_MBps',service/10**6)
  emit('cold','full',key,'minimum_ingress_Mbps',service*8*frame/10**6)
# Max combined raw archive stock for 100 slots; 90d is 3x 30d; leading terms only.
# Repair target ingress for one slot, single endpoint, assuming all source preconditions.
for days in (30,90,365):
 h=F(L*days*86400,10**12)
 for name,s,d,a in [('R5',F(9,2),F(7),F(75,1000)),('R6',F(3),F(6),F(45,1000)),('R7g18',F(18,10),F(612,100),F(162,1000))]:
  emit('custody',name,f'{days}d','stock_TB',s*h)
  emit('custody',name,f'{days}d','slot_repair_ingress_Mbps_24h',a*h*10**12*8*frame/(86400*10**6))
  emit('custody',name,f'{days}d','ten_event_aggregate_repair_Mbps_24h',10*a*h*10**12*8*frame/(86400*10**6))
# Aggregate framed TB monthly, assuming constant 30-day stress (not forecast) and disjoint transfers.
for name,(d,a) in arch.items():
 for events in (0,1,10,30):
  final_tb=final*10**6/8*30*86400/10**12
  archive_tb=d*H*frame
  repair_tb=events*a*H*frame
  emit('cost',name,f'{events}_destructive_events_month','final_hop_TB',final_tb)
  emit('cost',name,f'{events}_destructive_events_month','distinct_archive_write_TB',archive_tb)
  emit('cost',name,f'{events}_destructive_events_month','distinct_repair_TB',repair_tb)
  for price in (F(1,2),F(2),F(10)):
   emit('cost',name,f'{events}_events/{price}_per_TB','variable_wire_cost',(final_tb+archive_tb+repair_tb)*price)
```

Harness SHA-256: `3a5c64633a6e108fa3a576beb8fce20f0293c4d6eabc1d040d4880b1ad82ff29`. CSV SHA-256: `dd845e0bcfab37eff4eeccc5a12bdc644ab3d9cda800468115529b2c43484a99`.

## Appendix B — Independent hostile review of the recommendation (required)

Review this paper as an adversarial distributed-systems, cryptography, storage, network and blockchain engineer independent of the author. Do not accept the recommendation because the previous five papers were accepted. Their accepted arithmetic and conclusions are evidence, not permission to assume a composition. The final verdict must separately address the adequacy of the research recommendation, not only mathematical reproducibility.

1. Reconcile every claimed discriminator against the frozen source papers. Verify all hashes, the 1,187 CSV rows, relay floors with ceiling of lost endpoints, headroom convention, distinct-transfer assumption, same-pool versus separately provisioned custody, fallback origin ceiling, repair rates, live cold deadlines and variable cost units. Find double-counted, omitted or mislabeled bytes, rates or time windows. Check the table values independently; a fitted model is not physical qualification. Test whether provisioning, correlation or mandatory costs invalidate the recommendation.
2. Attack the Q1 boundary: can a purported T-only relay forge possession, change eligibility, suppress a source, cause unbounded queue, alter dedup semantics or prevent nonexclusive fallback? Check reservation/expiry, local versus canonical admission and safe behavior under overload. Does the recommended first build actually avoid a change to consensus or canonical history? Require a counterexample if not.
3. Challenge Q2/Q3/Q4/Q5 pairings; examine whether the source-mode availability predicates are preserved and whether the preferred priority over the integrated alternative is justified by evidence, not assumed interoperability. Check Q6 and existing P5/P6 controls remain mandatory where applicable. Challenge any hidden new hybrid, weighted count substitution, proof gap, liveness timing assumption, or collapsed Starfish possession/fragment semantics. Assess whether a stronger or simpler eligible experiment is missing.
4. Attack the archival recommendation R6 over R5/R7: distinguish source leading terms, static theorem, actual completion, repair, dynamic epoch handoff, transient storage and independent operator assignment. Check for old/new simultaneous failures, malicious helper, loss of history with still-pending domain obligations, unsafe pruning and invalid codeword acceptance. Challenge whether R6 is only a priority hypothesis and R5 a real alternative; no storage selection without proof and measured gates. Test the economic assumptions and whether reward changes are incorrectly implied.
5. Attack C/P/D/E completeness, canonical anchoring and delayed Zeno assignment/source context, actual ZVM derivation and timestamp compatibility; reject any claim of conformance without actual owner-approved vectors. Verify independent native full delivery and replay, no forced VM, optional sampling/checkpoints only within their stated guarantees. No archive segmentation alters public Momentum boundaries.
6. Review all physical and economic thresholds: exact inherited limits vs proposed research sensitivities, per-role constraints, fault envelopes, admitted vs offered throughput, pending prefixes, actual effective cold replay, measured tails, confidence/replicates, meaningful comparison and all mandatory costs. Are the proposed falsifiers sufficient to overturn Q1/Q2/R6? Do not allow a cost/latency score to average away safety, compatibility or custody failure. Require explicit degraded SLA and operator independence evidence before any qualification.
7. Review implementation order, owner decisions and rollback conditions. Is it clear which concrete code work starts now, what evidence moves a profile into or out of the shortlist, and what to do if no profile qualifies? Check that RFC-01 §9.1 and all inherited gates remain open and controlling. Identify any decision not supported by the accepted papers or any missing required test.

Provide distinct verdicts for (a) arithmetic and evidence fidelity, (b) architecture/selection reasoning, (c) falsification and implementation roadmap, (d) security, consumer and governance boundary. State ACCEPT, REVISE or REJECT at research level, with blocking findings, major revisions and minor notes. An ACCEPT means the recommendation is a justified, falsifiable next engineering program, not a qualified implementation or production authorization. After findings are resolved, freeze Paper 06 in the inventory, assemble the six frozen sources into master RC1, reproduce all harnesses and obtain an integrated hostile review that includes this recommendation before master v1.0.


<!-- END FROZEN PAPER 06 -->


---

# Master assembly appendix — gate traceability and integrated review

## A. SSEL cross-layer traceability (review N2)

This is an engineering routing index, not a new proof, equivalence claim, exhaustive mapping of every inherited requirement, or authorization to merge/waive gates. Numbers with slash shorthand refer to the same preceding prefix (e.g. ZC-02/03/09 means ZC-02, ZC-03, ZC-09). DII01–06 refer to Volume II Chapter V; WP0–7 and ZC-01–10 to Volume II; SDG, ED, CR and H to Volume III Papers 01, 03, 04 and 05. WB experiments and the remaining RFC/INV and Volume I/II gate families continue independently under their original definitions. Every applicable gate must have its own recorded evidence and disposition. All rows below remain NOT RUN as integrated qualification.

| SSEL | WP | ZC | DII | SDG | ED | CR | H |
|---|---|---|---|---|---|---|---|
| SSEL-01 | WP0–2 | ZC-01 | — | SDG-01 | ED1 | CR1 | H-01/H-04 |
| SSEL-02 | WP1/2/4/5 | ZC-02/03/09 | DII01 | SDG-03/04 | ED4/5/7 | CR8 | H-06 |
| SSEL-03 | WP3/4/5 | ZC-05/06 | DII02/03 | SDG-02/03/05 | ED1–4 | CR1/3/5/8 | H-09 |
| SSEL-04 | WP4/5/6 | ZC-05/06 | DII03/06 | SDG-05/06 | ED4/6 | CR2–5/7 | H-05/07 |
| SSEL-05 | WP2/6 | ZC-09 | DII01/04/06 | SDG-04/06 | ED8 | CR7 | H-10 |
| SSEL-06 | WP3/5/6 | ZC-05/10 | DII02/03 | SDG-02/05 | ED2/6 | CR1–5 | H-06/07 |
| SSEL-07 | WP0/1/4/5 | ZC-01–10 | DII05 | SDG-03/07 | ED7 | CR6/8 | H-01–04/08 |
| SSEL-08 | WP5/6 | ZC-01/03/05/09 | DII01/05/06 | SDG-04/05/07 | ED5/7/8 | CR6/7 | H-01–06/08/10 |
| SSEL-09 | WP0/6/7 | ZC-09 | DII04/06 | SDG-04/06 | ED5/8 | CR7 | H-06/10 |
| SSEL-10 | WP0/3/5/7 | ZC-06/07/08/10 | DII03/05 | SDG-03/05/07 | ED6/7 | CR4/5/8 | H-04/07/08 |

## B. Assembly record and final integrated hostile review charter

Independent reviewer: audit this complete volume, not just the last paper. Verify frozen source hashes, embedded scripts and output bytes, and independently reproduce the new M1 inter-worker sensitivity. Check that the final recommendation follows the actual source-native guarantees and excludes unsupported substitutions; especially challenge the separate voting/custody authorities, all-role wire budgets, burst and fallback assumptions, bounded reservations, dynamic handoff and retained history, canonical source/projection/byte/execution verification, and native/Zeno/ZVM application rights. Confirm that RFC-00 authenticated bootstrap and full-history replay are separate and that RFC-03 local shaping is a prerequisite for Q1. Check the traceability table against the original gate definitions; it does not discharge any gate. Compare the preference against alternatives at the same fault model and service promise; reject an unsupported hybrid or production claim. Evaluate whether the preregistered discriminators can overturn the recommendation, including the no-qualified-configuration outcome.

Return distinct verdicts for arithmetic/reproduction, source and cross-paper consistency, architectural selection, security/consumer compatibility, and implementation/falsification roadmap. Classify blocking, major and minor findings; state ACCEPT, REVISE or REJECT at research level and any required edits. Master v1.0 requires disposition of this integrated review. Passing paper review does not establish physical or theorem qualification. No source repository or token economics changed.

## C. Frozen source manifest

- `01_The_Architecture_of_Dissemination_LOCKED_v1.0_tminusz.md` — SHA-256 `20d8ba57ee4c6cb30e5493c8d52cd923f9126606d6f7a1c7aa94f3ae948ad9eb`
- `02_The_Economics_of_Weighted_Broadcast_LOCKED_v1.0_tminusz.md` — SHA-256 `9f84256b941842b5e06843af6b56798de6cadf9d5b90b3c42db877beb43ecbee`
- `03_Encoded_Dissemination_LOCKED_v1.0_tminusz.md` — SHA-256 `2c06bc130aaca37159ad175348a5d1bb8d099bc1d64d306e8fff512217b97a01`
- `04_Self_Healing_Custody_LOCKED_v1.0_tminusz.md` — SHA-256 `9f1f0ba94ed841142ceeedda420582cf078f25d60dec75b2207cea8e23b7f139`
- `05_Independent_Verification_and_Historical_Replay_LOCKED_v1.0_tminusz.md` — SHA-256 `86a4792d91e2a431b2751c9e0d16cce797b292677e20d13c7c289ded8c129f64`
- `06_Sentinel_Architectural_Selection_and_Recommendation_LOCKED_v1.0_tminusz.md` — SHA-256 `567ec5e0aa4998e2e1daa45108061ba37f24316e09e862f97cdca61a05368859`
