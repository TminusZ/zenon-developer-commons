# Consensus Without Clocks

## Synchrony, asynchrony and the engineering of resilience

**Frontier · DAG Engineering · Paper 04 of 06**  
**Author:** TminusZ · Zenon Developer Commons  
**Version:** v1.0 — accepted research baseline (conditional revisions incorporated)  
**Date and literature cutoff:** December 3, 2026  
**Prerequisites:** Papers 01–03, accepted v1.0  
**Reference baseline:** *The Network of Momentum: Architectural Renaissance*, RFC-00–05 v1.0  
**Status:** Non-normative comparative research. No protocol, threshold cryptosystem, committee policy or production deployment is selected.

---

## Abstract

The ability of a distributed ledger to agree under adversarial conditions is distinct from the ability to continue agreeing. A protocol may preserve every finalized payment while ceasing to finalize new payments when network delays become unpredictable. Zenon's architectural choices must account for this distinction, for independent verification, and for the finite resources of residential operators. This paper synthesizes the progression from partially synchronous and randomized asynchronous consensus to recent attempts to combine their advantages. In particular, September 2026 Steelhead provides a direct scholarly comparator for Momentum-Mahi's interleaving of Mysticeti-like and Mahi-Mahi-like decisions. November 2026 Dugong and December 2026 Lifefin revisions expose the importance of composition, recovery and finite storage. Lemonshark, recent asynchronous key-generation results, and emerging scheduling research add further alternatives. We compare these against the same fault, timing, application and hardware conditions; derive explicit sensitivity models; and identify falsifiable obligations. The objective is to determine what Zenon would gain, what it would pay, and what evidence would justify choosing one network model over another. The newest papers do not constitute a ready-made combined protocol.

## 1. The question left by Paper 03

Paper 01 established the historical and conceptual landscape; Paper 02 distinguished logical ancestry from its wire representation; Paper 03 separated authorization, unique certification, ordering, execution, persistence and spendability. Paper 04 asks under which network conditions those milestones can continue to occur.

Imagine two honest Zenon users in different regions. Both have valid funds and independently authored Sends. An upstream network failure delays messages between regions. A healthy local RPC server reports the last finalized Momentum but cannot establish a new executed state. One user sees their payment in a vertex and the other does not. Should the network wait for a designated leader, change leaders, commit through an unpredictable leader, or resolve the two transactions independently? A satisfactory answer must say what is safe to report to each user, what eventually progresses, what assumptions make progress possible, and what state is retained during the disruption.

The central falsifiable question is:

> Under matched Byzantine, network, availability, epoch, execution and resource assumptions, which ordering and recovery design gives Zenon the strongest economically sustainable liveness without weakening the persistent spendable-finality contract established in Paper 03?

The comparison permits a well-engineered partially synchronous system, a fully asynchronous system, an adaptive hybrid, or a non-DAG alternative. It also permits no candidate meeting the reference envelope. Asynchrony is a candidate property, not a predetermined winner. The compatibility baseline is the dual ledger; any alternative execution semantics must be explicitly versioned and evaluated, not inferred from consensus alone.

### 1.1 Evidence and scope

- **PRIMARY:** mechanism passages of the primary paper inspected, including relevant proof statements when accessible; not an independently checked theorem or reproduced artifact.
- **BASELINE:** prior locked paper's documented reading and limitations retained.
- **SPEC:** identified community specification, not an implementation or production claim.
- **MODEL:** original arithmetic or abstract state sketch; not a full-protocol simulation.
- **WATCH:** bibliographic or abstract-level evidence only. No mechanism-level recommendation or ranking rests on these entries.

This is a targeted, contemporary survey through December 3, 2026, not an exhaustive systematic review. Searches covered terms including asynchronous DAG BFT, dual-mode consensus, early finality, adaptive leaders, formal verification, common coins, DKG, liveness attacks and non-DAG asynchronous consensus, prioritizing primary arXiv versions and conference records. Full-text access was incomplete for several recent publications. Paper 05 owns coding, availability, custody and archival recovery; Paper 06 owns integrated architecture selection. No previously accepted publication is changed.

## 2. What a clock can and cannot tell a distributed system

### 2.1 Network models

| Model | Delay assumption | Practical implication | Limitation |
|---|---|---|---|
| Synchronous | Known upper bound on correct-to-correct message delays, plus stated processing assumptions | Waiting for a suitably chosen bound has meaning | Underestimated bound invalidates arguments depending on it |
| Partially synchronous | A bound eventually applies (e.g. after an unknown global stabilization time, GST); formulations differ on whether the bound is known | Safety can be unconditional with respect to delay while termination follows stabilization | There need not be a useful pre-GST deadline |
| Asynchronous | Correct-to-correct messages are eventually delivered under the fairness model, with no known finite delay bound | Randomized progress can avoid depending on eventual timing stabilization | No finite wall-clock delivery guarantee; permanent disconnection falls outside eventual-delivery assumptions |

The terminology is about proof assumptions, not whether software uses timers. Retransmission, batching, rate limiting, monotonic local clocks and resource admission can be useful in an asynchronous protocol. A local timeout cannot by itself prove a remote message never existed. It must not silently become evidence allowing a contradictory commit.

### 2.2 Agreement, termination and responsiveness

Agreement means correct replicas do not decide incompatible values; validity restricts admissible decisions; termination concerns eventual decisions. For atomic broadcast, include integrity and eventual delivery of eligible correct submissions under the precise validity and scheduling model. Application-level admission and successful execution are additional requirements. Responsive consensus is normally defined relative to actual message delay under specified favorable conditions, rather than waiting for a conservative known delay bound. It is not a synonym for asynchrony. A fast path can require stronger cooperation than the fault tolerance of the fallback path.

The FLP result [1] rules out guaranteed deterministic termination in a fully asynchronous message-passing consensus model with even one possible crash, under its assumptions. It does not say consensus cannot ever terminate, that safety is impossible, or that randomization and additional assumptions cannot enable progress. The partial-synchrony work of Dwork, Lynch and Stockmeyer [2] provides a different route to liveness. Randomized protocols change the termination guarantee: almost-sure termination is probability one under the stated adversary and scheduler model, not a deterministic upper bound on seconds or number of rounds.

```mermaid
flowchart LR
    A[Valid submission] --> B[Dissemination and admission]
    B --> C[Agreement decision]
    C --> D[Canonical execution]
    D --> E[Persistent evidence]
    E --> F[Spendable value]
    N[Delay / loss / withholding] -.-> B
    N -.-> C
    R[Finite CPU, memory and network] -.-> D
```

Each arrow is an interface with a distinct service and failure model. An asynchronous ordering theorem is not a theorem about all five interfaces.

### 2.3 Quorum connectivity is not a promise of partition availability

For the equal-weight illustrative committee `n=3f+1`, `q=2f+1`, any two quorums intersect in at least `f+1` authors. Under at most `f` Byzantine authors and an appropriate non-equivocation/voting rule, that intersection contains an honest author. For integer stake weights, let total `W`, Byzantine bound `F=floor((W-1)/3)` and quorum `Q=W-F`. Intersection weight is at least `2Q-W`, which is greater than `F`. These are sufficient intersection facts, not complete commit proofs.

For `W=100`, `Q=67`, a 60/40 partition cannot form a quorum on either side. A 70/30 partition may have enough connected weight on the larger side, but progress also requires enough cooperative eligible stake, the right data and the particular protocol's other conditions. If a component of weight 70 contains weight 20 that withholds, it may have only 50 responsive weight. A partition that persists forever is not the eventually-delivered asynchronous model. No paper should promise that a disconnected wallet can safely spend against a new network-wide state without some additional explicitly defined trust or risk mechanism.

A practical evaluation should distinguish random jitter, temporary regional isolation, selective delay of leaders, loss of quorum, withheld payloads, validator crash and locally overloaded verification. These are different experiments, not interchangeable meanings of 'bad network'.

## 3. Why asynchronous ordering mattered historically

Kaine's March 2023 remarks about Narwhal/Tusk, documented in Paper 01, connected independent interpretation of a DAG and shared randomness to the envisioned Meta-DAG. This is historical context, not an endorsement of an immutable timing model. At the time, Narwhal/Tusk provided an implementable path to separated dissemination and asynchronous ordering [3]. The certified graph simplified some evidence obligations but imposed extra work. Later protocols explicitly reconsidered both the costs of certification and the network assumptions. The engineering question is whether the useful properties can be achieved more economically under Zenon's actual conditions, not whether a new design conforms to a historical preference.

### 3.1 Partially synchronous ordering

A deterministic proposer or leader schedule simplifies leader identification and may achieve short normal-case commit paths. A pacemaker or DAG advancement rule coordinates progress; timeouts allow attempts to advance when a designated proposal is late. Under the model, sufficiently favorable communication eventually allows progress. During arbitrary delay before GST, no theorem about bounded termination follows. Rotating leaders does not by itself defeat an adversary that can repeatedly delay known leaders. Conversely, a healthy residential network may rarely experience such conditions; measuring the frequency and cost of degradation is part of the engineering case for a hybrid or asynchronous system.

Mysticeti-C (Paper 01 and [4]) reduces explicit certification overhead by deriving votes from an uncertified DAG. Its favorable three-message-delay behavior and partially synchronous liveness are a valuable baseline, not a guarantee for arbitrary networks. Mysticeti-FPC is a distinct transaction path, and its finality semantics from Paper 03 must not be conflated with Mysticeti-C's consensus timing. Modern implementations may differ from published pseudocode. The protocol and code version are separate evaluation objects.

### 3.2 Asynchronous ordering

A randomized hidden leader can be selected after validators have fixed relevant evidence rather than being known when an attacker schedules that evidence. The reason to use a common coin is not randomness for its own sake: it removes a deterministic target and can support positive conditional probability of progress. Some asynchronous designs instead use common subsets or binary agreement. Every design has a cost in communications, cryptographic setup, buffering or expected rounds. We must verify the actual adversary: static versus adaptive corruption, private versus public authenticated channels, erasures, scheduler access to shares, and the timing of random revelation.

The benefit for Zenon is potentially stronger progress under unpredictable connectivity, not faster payments in every environment. An asynchronous protocol remains dependent on eventual message delivery, sufficient honest participation and valid recoverable data. A proof in an ideal model with unbounded resources may not hold under a fixed physical working set without additional flow control or recovery mechanisms.

## 4. Original Mahi-Mahi: the central comparator

The primary Mahi-Mahi manuscript [5], arXiv v2, 17 October 2024 (conference lineage ICDCS 2025), replaces per-vertex certification with an uncertified graph. Its four- and five-delay variants have different lower bounds on the number of directly committable leaders. Waves overlap, rather than grouping the entire ledger into disjoint five-round units. A common coin determines multiple leader slots retrospectively; direct and indirect decisions use causal evidence. Appendix C's liveness argument distinguishes a strong adversarial schedule from a probabilistic network model. This reading inspects the primary specification and liveness lemmas; it does not reproduce the proofs or WAN benchmark.

### 4.1 Why the additional round matters

Consider the paper's five-delay equal-weight theorem: at least `2f+1` candidate authors can be committed directly in a proposal round among `3f+1` authors. Selecting `l` distinct uniform leader slots after the relevant evidence is fixed gives the upper bound on total failure:

```
P(no eligible leader) <= C(f,l) / C(3f+1,l), for l <= f
P(no eligible leader) = 0 under the counting premise, for l > f
```

The premise includes the paper's graph and voting rules and random leader election. It is not a generic property of DAGs, and it must not be transferred to a sparse or weighted adaptation without proving the corresponding property. Four-delay variants have a weaker worst-case counting premise, potentially only one directly committable leader; that may still provide probabilistic progress, yet be much less attractive under a scheduler that persistently realizes the worst case. Favorable network behavior can make shorter waves competitive. One must not compare a worst-case proof bound of one protocol to an empirical median of another and call it a measured advantage.

Table 1 computes conditional success bounds for three committees (MODEL, equal weights, fixed eligible set, uniform distinct sampling):

| n | f | Five-delay, 1 leader | Five-delay, 3 leaders | Four-delay, 3 leaders, only 1 eligible |
|---:|---:|---:|---:|---:|
| 100 | 33 | 67.000% | 96.626% | 3.000% |
| 199 | 66 | 66.834% | 96.463% | 1.508% |
| 400 | 133 | 66.750% | 96.379% | 0.750% |

The second committee is deliberately 199 to satisfy `n=3f+1`; Paper 02's 200-node scenario is not silently substituted. See executable Appendix A for precise figures. In the one-eligible case, selection probability is `l/n`, not a measured success rate. No bound here is a transaction inclusion deadline. Later indirect decisions and correlated wave outcomes matter.

If each opportunity has conditional success probability at least `p>0` given every admissible history, then the probability of no success after `m` opportunities is at most `(1-p)^m`, by the chain rule. Independence is not required for this conditional lower bound, but establishing that uniform conditional guarantee is required. The expected opportunity count to first success is at most `1/p`. Opportunities may overlap, have unequal durations or be blocked by an earlier undecided slot; multiplying by a nominal wave duration does not yield a worst-case wall-clock bound. The proof does not assume seconds exist between adversarial deliveries.

### 4.2 What can be gained or lost in Zenon

Mahi-Mahi's attraction is an asynchronous multi-leader path that avoids per-vertex explicit certification. Its trade-offs include common-coin establishment, buffer rounds, evidence retention and potentially more costly recovery of missing ancestors. The number of leaders influences direct decision opportunities and the amount of scheduled evidence. In the transaction ledger, the additional ordering delay may be irrelevant for operations whose executed effects can be independently proven earlier; it may be critical for embedded-contract mailboxes. Paper 03's F01–F12 gates remain necessary for either case.

## 5. Steelhead: a direct 2026 comparator to Momentum-Mahi

This is the most targeted discovery of this survey. Steelhead [6], arXiv:2609.30163v2, 28 September 2026, explicitly instantiates a shared-DAG composition of Mysticeti and Mahi-Mahi at `n>=3f+1`. A period `k` assigns every k-th proposal round to the randomized rule, while other rounds use the optimistic rule. The authors identify why a fixed `k>1` may not suffice for their own ordered output: unresolved intermediate slots can block delivery even when a later coin slot commits. They introduce an asynchronous control reading of the same DAG, a common pivot/window, and deterministic adjustment of the next interval, including a return to `k=1` when output stalls. Appendix B and C state composition and mechanization results. The evaluation is simulation, not physical Zenon benchmarking. This paragraph describes the inspected paper, not an independently verified implementation.

### 5.1 Why a hybrid is more than two valid protocols

```mermaid
flowchart TD
    A[Shared authenticated DAG] --> B[Known-leader slots]
    A --> C[Retrospective coin slots]
    B --> D[One deterministic slot sequence]
    C --> D
    D --> E[Longest decided prefix]
    E --> F[Canonical execution]
    C --> G[Agreed control evidence]
    G --> H[Next interval rule assignment]
    H --> A
```

Conceptual Steelhead-inspired research diagram, not its exact algorithm. Control reading and delivered ledger have different purposes. The important general insight is that adaptation itself must be agreed, deterministic where required, and live even when normal ledger progress stops. A locally measured RTT is useful telemetry; allowing it to select conflicting slot types is not safe unless explicitly reconciled.

A toy sequence illustrates head-of-line blocking: `S0=commit`, `S1=undecided`, `S2=commit`. A consumer that delivers only a decided prefix cannot expose S2 as a new canonical state yet. A second reading that can eventually decide a control pivot may support recovery, but its output must not accidentally be treated as a second ledger. This is an illustration, not a counterexample to every fixed hybrid. Momentum-Mahi has different indirect rules; its behavior must be proved under those rules. In particular, the fact that Steelhead needs adaptation does not establish that DeeZ's fixed schedule is unsafe or necessarily non-live.

### 5.2 Candidate experiment, not an adoption recommendation

Compare a pure Mahi-Mahi baseline, a correctly configured Mysticeti baseline, Momentum-Mahi's pinned fixed schedule, and a Steelhead-style adaptive rule. Ensure identical dissemination, committee and payloads where interfaces permit. Sweep `k=1,2,4,8`, plus the actual fixed-wave schedule separately; include startup, degradation, recovery and repeated regime changes. Count coin rounds, useful delivered slots, unresolved-prefix length, cumulative decided but undelivered work and actual executed effects. Measure adaptation compute, window retention, replay cost and rotation state. A candidate with faster average commitment but increasing undelivered prefix is not making comparable progress.

## 6. Dugong, LiDO-DAG and the cost of proof composition

Dugong [7], November 20, 2026 preprint, presents a parameterized Decider with separate thresholds for direct commit, skip and indirect linkage; its formal reasoning highlights the distinction between candidate-level non-support and slot-level blame. Its own mechanism layers include adaptive scheduling, checkpoints and durable crash recovery. The paper reports Lean 4 safety and liveness mechanization and a Rust library/simulator. These are scoped results, not guarantees for arbitrary parameter choices or all weighted committee and application adaptations. Primary sections III–V and Appendix A context were inspected; no theorem checker was run.

The main engineering implication for Frontier is that a precisely parameterized, testable commit-rule interface is preferable to assembling attractive rules informally. A Zenon adaptation would need to map each vote, parent acceptance rule, threshold and indirect decision into the relevant proven conditions. A proof about a graph constructed under one rule cannot simply be transplanted to a graph with a different sparse acceptance rule. A verified ordering algorithm does not establish state-transition validity, disk safety, transferable evidence, or epoch transfer without separate interfaces.

LiDO-DAG's IEEE S&P 2026 Mysticeti verification [8] reports correction of a liveness issue in its modeled protocol; the author page and artifact record were inspected. The exact theorem, counterexample schedule and variant are still a WATCH item here, not a claim about the current Sui production deployment. The next verification task is to obtain the precise theorem and run the artifact before treating the result as a proof baseline. The two formalization projects are complementary research leads, not evidence that a particular Zenon hybrid is already verified.

## 7. Lifefin: liveness when memory is finite

The December 1, 2026 v4 revision of *Liveness Attacks on DAG-based BFT and A Generic Solution* [9] identifies resource-driven loss of progress in decoupled systems. Lifefin uses an Agreement on Common Subset recovery mechanism, with coordinated preparation, activation and return to the underlying ordering rule. Its Sailfish and Mysticeti instantiations retain recovery resources and prevent inconsistent commitment across the transition. The authors report comparable throughput in normal operation. The manuscript is a preprint with a future/placeholder PVLDB reference; no completed 2027 publication is assumed. Primary §§3, 5–7 and recovery proof structure were inspected, but its resource and security claims have not been reproduced for Zenon.

### 7.1 Why 'eventually' is insufficient for a physical node

A ledger can keep ingesting and authoring work while order delivery stalls. If arrivals continue faster than retirements, pending data grows. With unlimited arrivals and no retirement, no finite memory/disk cap can store all uncommitted bytes indefinitely. That is a conservation argument, independent of any consensus paper. A physical system must bound admission, move work to an explicitly provisioned durable tier, safely discard/retry uncommitted work, or recover and retire it. It cannot preserve all commitments by deleting evidence without proving recovery and availability invariants.

For the reference workload, 2,000 completed payments/s means 4,000 account blocks/s under split Send/Receive, each assumed 345 B. During a stall, if this rate is offered rather than completed, raw newly submitted bytes accumulate at 1.38 MB/s. A 10-minute stall can yield 828 MB of payload before indexes, graph references, duplicates, rejected blocks, proofs, queues or database write amplification. The number is a capacity exposure, not an assumption that these payments could all legally be authored during the stall. Separate independent Send workload and dependency-limited Receive workload in actual trials.

| Offered blocks/sec | 60 s stall | 600 s stall | 3,600 s stall |
|---:|---:|---:|---:|
| 500 | 10.35 MB | 103.5 MB | 621 MB |
| 2,000 | 41.4 MB | 414 MB | 2.484 GB |
| 4,000 | 82.8 MB | 828 MB | 4.968 GB |

The payload backlog is distinct from the uncommitted DAG control-vertex backlog targeted by Lifefin. Admission throttling can reduce newly admitted user bytes, but even at zero user load a protocol that continues advancing rounds without committing may accumulate signed vertices, ancestry, certificates and indexes. For illustration, 400 authors at 4 vertices/s each produce 960,000 vertices in 600 seconds if all continue at that rate; at a hypothetical 256 B each this is 245.76 MB before indexes or payloads. This is a conditional count, not a Lifefin benchmark or a claim that every implementation advances when idle. The bounded-resource ACS recovery path must retire or safely transfer control evidence as well as payloads; admission control alone does not establish this property.

This payload-only estimate is not a RAM estimate. A design may place payloads on disk, defer submission or reject with a retryable response. Rejections must be reported, not counted as goodput. If a certified account block is already promised persistence, the system cannot turn that promise into retryable admission without an explicit safe semantic boundary. Paper 03 remains the authority for comparison of promises.

### 7.2 Recovery reserve and queue drainage

For a work queue with arrival rate `lambda`, service rate `mu` during recovery, and stall duration `T`, the accumulated work `B=lambda*T` drains in `B/(mu-lambda)` only if `mu>lambda`, assuming the same units and constant rates. At 2,000 payment-equivalents/s offered for 600 s, backlog is 1.2 million equivalents; at 2,500/s recovery service the drain lasts 2,400 s, or 40 minutes. This is a conditional queue model, not an assumption that the dependencies allow every equivalent to complete. If `mu=lambda`, there is no catch-up; `mu<lambda` grows the queue. A high headline consensus throughput may not help if execution, storage or proof serving is the real bottleneck.

The test must reserve CPU, memory, egress and disk for fallback and authenticated recovery while the ordinary path is under load. A fallback activated only after all resources are exhausted is not a bounded-resource design. A timer can trigger a readiness signal; the recovery protocol must not infer agreement from that local observation. Include honest churn and simultaneous restart, and distinguish recoverable uncommitted data from durable finality evidence.

## 8. The 2026 research frontier beyond the core shortlist

This table aggregates current research by engineering problem, not popularity. PRIMARY entries have inspected mechanism passages; WATCH entries have verified bibliographic/abstract evidence, but are deliberately not ranked. Paper 06 must update this table if later versions become available before publication.

| Research | Date/venue and evidence | Engineering question for Zenon | Principal cost or limitation to investigate |
|---|---|---|---|
| Steelhead [6] | Sep 28 2026 v2, preprint; PRIMARY | Can the shared DAG alternate timing regimes without a separate ledger? | Adaptive decision evidence, replay, weighted proof and finite storage |
| Dugong [7] | Nov 20 2026 v1, preprint; PRIMARY | Can one verified rule framework compare configurations? | Parameter and fault-model applicability; execution and epoch seams |
| Lifefin [9] | Dec 1 2026 v4, preprint; PRIMARY | Can ordering recover from memory pressure without invalidating decisions? | ACS reserve, activation, state retention and compatibility |
| Lemonshark [10] | NSDI May 2026; PRIMARY | Can a safe transaction outcome precede global vertex commitment? | Read/write conflict partitioning, cross-shard coordination and state mapping |
| MANTA [11] | Oct 25 2026 preprint; WATCH | Can flexible graph growth avoid rigid cadence delays? | Exact acceptance and fault assumptions, proof and workload normalization |
| Barnacle [12] | Sep 2026 preprint; WATCH | Can leader count adapt to network conditions? | Agreed scheduling, control overhead, tail behavior |
| LiDO-DAG Mysticeti [8] | IEEE S&P May 2026; WATCH | Can the liveness proof and implementation be checked mechanically? | Exact variant, artifact replay, no inferred production vulnerability |
| FinWhale [13] | DISC Nov 2026; BASELINE (Paper 03) | Can general consensus decide in two delays under favorable participation? | Fast-path resilience trade-off and fallback |
| Bluestreak [14] | Oct 2026 revision, preprint; BASELINE (Paper 02) | Can sparse partial-synchrony compete under residential bandwidth? | Leader burst and recovery; no asynchronous theorem transfer |
| Quadratic ADKG [15] | DISC Nov 2026; WATCH | Can setup/rotation avoid excessive asynchronous key generation? | Random-oracle and erasure assumptions; constants, weighted adaptation |
| Subcubic coin tossing [16] | DISC Nov 2026; WATCH | Can a common coin reduce dependence on a PKI? | Weaker coin semantics, resilience slack, communication and channels |
| Asynchronous Algorand [17] | PODC 2025; WATCH | Can non-DAG agreement achieve substantially less communication? | Agreement primitive vs. full atomic broadcast, assumptions and integration |
| DPCM / Octopus [18] | IACR ePrint 2026/2598; WATCH | Can producer/consumer composition yield a different asynchronous ordering layer? | Exact interface, model and full benchmarks not inspected |
| Tuna [19] | July 2026 online journal record; WATCH | Alternative low-latency asynchronous DAG decision mechanism | Acquire full primary article and verify model |
| FIDES [20] | July 2026 publication record; WATCH | Can trusted components replace costly certificates/coins? | Hardware trust, attestation, vendor dependencies and deployment accessibility |
| Pangolin [21] | Oct 2026 preprint; WATCH | Can trusted hardware accelerate commitment and SMR? | Same trust and cost questions; not a drop-in alternative |
| AionBFT [22] | March 2026 online article; WATCH | Alternative fast/async switching outside the preferred family | Exact reconciliation and evaluation conditions not inspected |
| Optimal Signature-Free Consensus [23] | Nov 30 2026 preprint; BASELINE/WATCH from Paper 03 | Reduce consensus cryptography without sacrificing transferable state evidence | Full implementation and coin compatibility unverified |

### 8.1 Lemonshark deserves a separate reading

Lemonshark [10] studies safe transaction outcomes even before a non-leader block has been formally committed. It constrains transaction placement and interprets dependencies through sharded key-space and distinct transaction types. Its primary §3 describes uncertainty introduced by previously unseen conflicting blocks, with later sections developing early-outcome conditions. The authors report latency improvement up to 65% in their evaluation; this is not a Zenon payment latency. This is a genuine alternative to deriving a fast path only from the uniqueness of an account height. Testing equivalent outcome predicates against account chains, pending Sends, Receives, and shared contracts could reveal whether a restricted early execution guarantee is feasible without changing the ledger's economics. Its persistence argument relies on the certified Bullshark DAG and reliable-broadcast persistence, with explicit sharded transaction classes (types alpha, beta and gamma); neither that evidence nor the classification transfers directly to an uncertified Meta-DAG or Zenon’s account-chain and embedded-contract model. No Lemonshark theorem is assumed to map to Zenon; Paper 03's finalized-effect predicate remains the benchmark.

### 8.2 What was not established by the survey

MANTA's primary abstract reports 30–70% latency reductions in its evaluated heterogeneous WAN settings; the full HTML and PDF endpoints were inaccessible in this pass. Barnacle's abstract describes adaptive multi-leader scheduling and comparative latency improvements; the full version was not accessible in this pass. These figures are research leads, not comparative measurements in the matrix. DPCM/Octopus, Tuna, AionBFT, FIDES and Pangolin need full-paper access, assumptions and experimental manifests. No uninspected claim is used to recommend a Zenon integration. The literature is broad enough to expose distinct branches, not to certify that no more recent work exists.

## 9. Common coins and the hidden costs of randomness

A common coin is a shared randomized outcome with specified agreement, unpredictability, termination and bias properties. These properties vary across constructions; a weak binary coin is not automatically a uniform leader selector. A public pseudorandom sequence derived from a known seed is predictable to a scheduler and cannot replace a retrospectively revealed leader election merely because it appears statistically random. If threshold signatures implement a coin, the relevant properties include share verification, uniqueness of reconstructed output, hiding until the required protocol point, domain separation, and availability of sufficient shares. Do not confuse an aggregate signature over independently generated keys with a threshold signature under one jointly established key. Both may use BLS12-381, but their setup, evidence and failure models differ.

**Cryptographic horizon boundary.** A BLS12-381 threshold coin belongs to RFC-00 Horizon C (classical). A cryptographically relevant quantum adversary invalidates the discrete-log-based secrecy/unforgeability assumptions, so unpredictability and the corresponding randomized liveness proof cannot be carried into Horizon Q. Any Tusk-, Mahi-Mahi-, Steelhead- or Momentum-Mahi-style instantiation relying on such a coin must separately establish a quantum-resistant coin with the required agreement, unpredictability, reconstruction, bias and adversarial timing properties, including its setup and rotation. A proved quantum-resistant partially synchronous fallback may instead preserve progress after stabilization, but does not satisfy an asynchronous liveness claim. All authentication, evidence and safety assumptions must also be re-evaluated; replacing the coin alone is insufficient.

### 9.1 Weighted committees: two different threshold problems

The standard equal-author proof uses a bound on Byzantine identities and a count of eligible authors. A weighted committee instead bounds adversarial stake. A set of weight 67 out of 100 need not contain 67% of identities. Paper 02 already establishes this distinction for parent and custody evidence. It also matters for random leader selection and coin reconstruction.

Consider 100 identities, two with weight 34 each and 98 sharing weight 32 (rational weights scaled to integers if required). A directly committable set containing the two heavy identities holds 68% of total weight but only 2% of authors. Under uniform identity selection of three distinct leaders, the probability of selecting at least one of those two is `1-C(98,3)/C(100,3)`, about 5.94%. This is a counting example, not a reachable graph execution or proof that such a weighted eligible set exists in Momentum-Mahi. Under probability proportional to stake, the chance of success can be very different. If the eligible set is fixed before unpredictable sampling, has at least weight Q, and each draw among remaining identities is proportional to remaining stake, then conditional on previous failures the eligible weight fraction cannot decrease. The all-failure bound is then at most `(1-Q/W)^l`. The premise of a committable set of weight Q and the correct sampling distribution must be established; selecting distinct identities is not identical to independently drawing stake units. The argument is not proof of an adaptive protocol or of sufficient leader diversity.

A related difficulty is an identity-based threshold coin under a stake-based adversary. Consider weights `(70,10,10,10)`, `W=100`, `F=33`. A single heavy honest author holds enough weight to form a quorum, while three small Byzantine authors are within the allowed Byzantine weight. A conventional `t`-of-4 coin with one share per identity requires `t>3` to remain unpredictable against those three corruptions, but `t<=1` for reconstruction by the heavy author if the other three withhold. No such threshold exists. This is a deliberately extreme weighted committee, not a claim about present Pillar distribution. It demonstrates why merely replacing a vote count with stake weight is insufficient. Capping weights, assigning weighted shares or adopting a separate coin committee each changes the security or availability model. Test actual and stress distributions, and specify rounding, committee selection and admissible concentration before claiming a weighted theorem.

### 9.2 DKG and epoch transition

The new 2026 DKG literature matters precisely because a common coin is not free. The DISC 2026 abstract of *Quadratic Asynchronous DKG from Plain Setup* [15] reports quadratic communication and constant rounds with a conventional public-key setup, against fewer than a third adaptively corrupt parties, under random-oracle and secure-erasure assumptions. This is an attractive primitive-level result, not a proven stake-weighted DKG for Zenon or a benchmark on physical Pi nodes. The DISC 2026 common-coin paper [16] reports subcubic PKI-free constructions with different resilience and probabilistic failure parameters. Its binary coin and weaker success semantics require careful transformation before they can serve multi-leader election. PODC 2025 Asynchronous Algorand and the July 2026 PODC DKG/common-coin literature also merit full study. See [17,24].

Epoch changes must bind the membership and weight snapshot, key and threshold, chain identifier and election domain to an agreed transition. A DKG that fails to finish by a proposed epoch boundary presents an engineering choice: postpone membership activation, execute a proved transition protocol, or adopt another explicit safe fallback. Continuing to use a previous committee's key does not automatically preserve the new committee's adversary assumptions; retaining stake in a revocation lock does not prevent extraction or misuse of obsolete shares. New validators must authenticate the old committee's decisions and receive all required durable state before voting. Recovery from a failed rotation must be independently testable rather than relying on all operators coordinating manually.

If an epoch is sized by wall-clock time, a hard local-clock cutoff cannot itself prove the previous epoch has finalized or that the next key is ready. If it is sized by delivered Momentums, a stall may delay reconfiguration. Either choice requires a documented transition rule. In Paper 05, availability certificates and snapshots must bind the same membership/version boundary. Paper 03's transferable proof cost applies even if an internal ordering path dispenses with signatures.

### 9.3 Illustrative recurring coin traffic

For a deliberately simple direct-fanout model, suppose every author emits a 96-byte share in each coin round, all peers receive it once, round rate `r=4/s`, framing factor `h=1.15`, one coin round per `k` rounds and one share per author. The incremental per-node wire rate, each direction, is `h*8*96*(n-1)*r/k` bits/s. It excludes proof verification, request/response, DKG, key manifests, headers and aggregate distribution. Shares may be piggybacked, aggregated or relayed; this model is not the actual wire format of Steelhead or Mahi-Mahi. Compare alternative dissemination paths under identical assumptions, charging actual bytes at every relay. For 400 authors:

| k | Share rounds/sec | Framed incremental Mbps/direction |
|---:|---:|---:|
| 1 | 4 | 1.410 |
| 2 | 2 | 0.705 |
| 4 | 1 | 0.352 |
| 8 | 0.5 | 0.176 |

A longer period reduces recurring share traffic in this model but may delay randomized decision opportunities. If all shares are verified locally, `k=1` at 400 authors can imply 1,596 incoming share verifications/s, before other work. This is a workload count, not a CPU measurement. Batch verification and selective reconstruction can change it. Do not assume each node verifies every share in a real protocol; test normal and adversarial invalid-share paths and quantify denial-of-service exposure. Separate DKG burst measurements from recurring coin costs. Adding even the 0.352 Mbps figure to a saturated Paper 02 configuration requires checking the residual budget, not treating the 15 Mbps control limit as an additional entitlement.

## 10. Momentum-Mahi: pinned-specification reconciliation

The comparator is the December 3, 2026 commit `e59730ae0a59ae3c62cc815de264ca5cb67e3ddd`, tree `d27c7c89bf0ca1771088f7d7dc481b408a11f3e4` [25]. This is a community engineering proposal. Sections 4 and 6 of its specification describe weighted stake thresholds, an epoch DKG and BLS coin, a dense uncertified DAG, deterministic optimistic anchors, five-round grouping, a local grace cap and unified decision rules. Do not equate its theorem statements with the original Mahi-Mahi proof. Paper 03's pinned FastPath/projection trace is retained as a conditional finding, not a reproduced production exploit.

### 10.1 Concrete audit obligations

| Published design element | Engineering attraction | Adversarial question before acceptance |
|---|---|---|
| 2-delay account-chain FastPath | May shorten user path without full contract ordering | Does the certified effect survive the actual ordered cut, validation, recovery and epoch change? Paper 03 F01–F06 |
| 3-delay deterministic anchor | Fast shared ordering in healthy network | Does the fast decision agree with delayed coin, skip and indirect decisions? |
| Fixed five-round grouping with retrospective leaders | Unpredictable fallback opportunities | Does an unresolved earlier slot prevent output indefinitely? Prove progress of delivered prefix, not just existence of committed vertices |
| Strong-parent quorum and weak links | Causal intersection and delayed inclusion | Are author/weight counts unique and is retention sufficient to preserve evidence? |
| Weighted BLS coin | Compact shared randomness | Are share threshold, eligibility theorem and leader distribution proved under the same weight/adversary model? |
| Epoch key fallback | Avoid a failed DKG stopping the system | Is the old-key fault assumption preserved across reconfiguration? |
| Local grace and time checks | Latency pacing and timestamp sanity | Are delay-dependent rejection rules compatible with eventual acceptance and asynchronous liveness? |
| Virtual Momentum projection | Preserve public ledger interface | Does execution actually honor ordering and any persistent fast-path promises? |

The important distinction in the pinned spec is that the rule for a direct skip quantifies over known candidate vertices. Taken literally, a universal quantification over an empty local candidate set is true, even with no vote evidence. An actual implementation may require an explicit candidate, round maturity, nonempty evidence or slot-level blame before evaluating this rule. Without that guard the written predicate is under-specified as a safe irreversible skip. More generally a proof must quantify over unknown conflicting candidates, not only a local observation. Dugong offers a useful conceptual comparison, but its rule cannot be pasted into Momentum-Mahi without proving the composition. This is a specification obligation, not a full adversarial trace. A second interface issue is whether indirect anchor selection starts strictly after the last relevant decision round. At the decision round itself, quorum intersection with an entire set of certificate holders is not an invariant of each individual vertex. A later vertex with a quorum of parents may supply that intersection under the proper assumptions. Verify exact anchor offsets for all optimistic and coin-slot combinations before claiming mutual safety.

The source also uses round-index conventions for coin shares that require consistent interpretation between schema comments and normative validation. Align one-indexed slots, share round, coin domain and replay tests; never allow one node to sign a share for a different wave than another. If a local time-future guard rejects a causally valid vertex, specify whether it is quarantined and retried versus permanently invalidated, and prove compatibility with the intended model. Local timers, timestamp fields and fixed window choices are not inherently contradictory to asynchrony, but validity cannot depend on inconsistent local observation without reconciliation.

### 10.2 Proposed proof contracts

Use a model that defines separately: accepted vertices and exact ancestry; slot assignment; vote and blame predicates; certificate and indirect anchor conditions; output prefix; application projection; durable recovery state; and epoch key validity. At each boundary assert agreement, monotonicity and the relevant progress obligation. The weighted commit/skip model must prove no incompatible decisions under delayed and equivocating proposals. The hybrid must prove a positive conditional chance of eventual **output** under admissible fair scheduling, not only random selection of a leader. Then prove the application refinement: a finalized output determines one executed state and preserves every promised persistent effect. The Paper 02 sparse replacement requires a new ancestry argument. Neither a mechanically checked abstract Decider nor a successfully replayed account-chain trace covers all of these contracts automatically.

## 11. Physical feasibility: matching the Renaissance envelope

RFC-00's reference is a physical four-core Raspberry Pi 5, 8 GB, cooled NVMe, <=6.5 GB process RSS, <=1 TB active storage, <=150 decimal TB/year attributable host writes at sustained declared duty, 15 Mbps framed control per direction inside 100/25 Mbps total ingress/egress, and 12 W DC / 15 W AC 24-hour mean (16 W DC peak, 1 s sample). The native targets are 250, 1,000 and 2,000 complete Send/Receive payments/s, with stretch medians of about one second irreversible Send and two seconds spendable Receive. These are proposed gates, not claims of current capacity. Use matched hardware, data, valid/invalid ratio, fault distributions and wallet proof service. A candidate may be rejected for cost even if its isolated agreement theorem is correct.

### 11.1 Latency in comparable units

Let `d` be a uniform one-way network delay in a deliberately idealized healthy trace, with symmetric RTT `2d`. Let `m` count serial message-delay stages in a specific commit path. `m*d` excludes batch wait, processing, quorum-tail delay, serialization, retransmission, coin setup, proof notification and execution. Values below are illustrative critical-path components, not predictions of actual protocol latency.

| One-way d | 2d | 3d | 4d | 5d |
|---:|---:|---:|---:|---:|
| 50 ms | 100 | 150 | 200 | 250 |
| 75 ms | 150 | 225 | 300 | 375 |
| 125 ms | 250 | 375 | 500 | 625 |

These assumptions correspond to symmetric 100–250 ms RTT, not 100–250 ms one-way delay. The fast path from Paper 03 has additional recipient and execution obligations, so even a 2-delay ordering component cannot be advertised as complete native payment latency. For an asynchronous schedule no finite upper bound on `d` exists. Use controlled delay distributions and record tail plus actual fault-time progress, including unfinished payments at test end. Do not discard timeouts and report latency only for successful requests.

### 11.2 Comparison across candidate families

| Family | Healthy-case advantage | Degradation advantage | Main burden | Key proof/measurement gate |
|---|---|---|---|---|
| Partially synchronous DAG (Mysticeti / Bluestreak lineage) | Short normal-case decisions; sparse variants can reduce ordinary metadata | Safe under arbitrary delay within fault model; progress when timing premise returns | Leader/pacemaker and recovery; sparse leader concentration | Measured tail and stabilization recovery, verified corrected rule |
| Certified asynchronous DAG (Narwhal/Tusk lineage) | Clear availability and graph evidence | Randomized progress under fair eventual delivery | Certificate overhead, extra stages and coin | Bounded custody and full-node physical envelope |
| Uncertified asynchronous DAG (Mahi-Mahi) | Less upfront certification; overlapping waves | Hidden leaders and randomized progress | Coin/DKG, multi-wave state, missing parents | Weighted eligibility, persistence and finite storage |
| Shared-DAG adaptive hybrid (Steelhead research) | Uses cheap optimistic slots in healthy regimes | Can adapt from agreed control evidence | Composition, adaptation and recovery proof | Actual prefix liveness, weighted rule refinement, reproducible tails |
| Fixed hybrid (Momentum-Mahi v4 proposal) | Native fast-path and shared ordering in same graph | Intended coin fallback | Fixed-slot interactions, weighted coin, projection | Complete proofs and traces under adversarial scheduler |
| Alternative lane/cut or non-DAG ordering | Separate proposal and ordering rates | Depends on exact network model, not lane topology | Cut recovery and state execution | Compare Autobahn's partial-synchrony baseline and independently verified asynchronous alternatives |
| Resource recovery overlay (Lifefin lineage) | Rarely invoked in healthy traces | Explicit capacity-aware recovery | Reserve and activation safety | Bounded working-set proof with valid admission and execution |

Rows describe families, not a claim that every member has identical assumptions. Lemonshark is an early-outcome research branch; it cannot be ranked against agreement-only latency without an application predicate. Dugong and LiDO-DAG are proof frameworks, not competing hardware benchmarks. WATCH items remain outside ranked conclusions.

## 12. Experimental and adversarial charter

The test suite is deliberately architecture-neutral. All branches must expose the same success definition, retain independent verifier requirements and record safety violations separately from liveness failures. Baselines must be tuned competently, and unavailable source/artifacts must be disclosed rather than replaced by an invented benchmark. Use Paper 02 D01–D10 and Paper 03 F01–F12 as prerequisites where relevant.

| Gate | Test | Pass condition / observable output |
|---|---|---|
| C01 — Network contract | Inspect each proof, channels, fairness, scheduler and fault model; map to deployment | Explicit hypotheses and no stronger claimed guarantee than proof |
| C02 — Delayed leaders | Emulate selective delay and burst loss without changing fault budget | No incompatible decisions; report delivered prefix and censoring under declared model |
| C03 — Partition | Sweep connected honest weight, temporary 60/40 and 70/30 splits, rejoin | No unsafe progress without evidence; eventual recovery under stated assumptions; no fictitious finite async guarantee |
| C04 — Wave/slot composition | Exhaustively explore small graphs, equivocation, unknown candidates, direct/indirect and coin decisions | No inconsistent slots or output prefixes; proof obligations for unbounded state explicitly retained |
| C05 — Adaptive schedule | Healthy/degraded/recovering phases and repeated oscillation; compare pure modes, fixed and adaptive hybrid | All nodes agree assignments, preserve output, quantify adaptation and coin overhead |
| C06 — Weighted coin | Equal and skewed stake, adversarial low-weight identity counts, withheld/invalid shares | Verified threshold, conditional randomness, recoverability and eligible leader probability under same model; separate Horizon C BLS evaluation from Horizon Q coin and authentication proof (or explicitly weaker partially synchronous fallback) |
| C07 — Epoch transition | Failed/late DKG, membership/key changes, old-share leakage and restart | Safe finalized membership transition; no old-key ambiguity; liveness under declared participation assumptions |
| C08 — Resource exhaustion | Sustained valid/invalid workload, bounded queues, delayed ordering and missing data | Peak RSS/storage/traffic remain within declared caps or explicit controlled rejection; persistent promises survive |
| C09 — Crash recovery | Durable write boundary, simultaneous restart, corrupted/truncated local cache | Reconstructed state and locks agree with canonical reference; no double-sign or finalized regression |
| C10 — End-to-end semantics | Replay dependent Send/Receive, re-spend and contract calls during mode/epoch changes | F01–F12 application and verification properties, not merely agreement |
| C11 — Physical comparison | Shaped 100/25 Mbps, physical Pi 5 voting peers, role rotation, recovery and proof load | RFC-00 envelope and complete-payment metrics including tail and 24h attributable writes/power; disclose any failures |
| C12 — Proof and reproducibility | Exact source revisions, Lean/Rocq artifacts where available, manifests, seeds and independent hostile review | Reproducible results with stated limits; no open safety finding presented as resolved |

No gate is closed by this survey or Appendix A. Small exhaustive models may falsify a protocol; passing them does not prove an unbounded protocol. The reference hybrid physical testbed requires at least three real Pi participants as active voting/validating peers for `N>=50`; do not substitute cloud CPU measurements for Pi compliance. Rotate leader/worker assignments and stake strata, test 20% adversarial-stake sensitivity and 10% churn alongside protocol fault thresholds, and publish exact membership/weight distributions. Adversarial tests are controlled research simulations, not disruption of public infrastructure.

## 13. What the reader should take into Papers 05–06

A dense DAG does not guarantee progress; a sparse DAG does not guarantee affordability. A short commit path does not guarantee spendable funds; a common coin does not guarantee timely output. The crucial design question is where each guarantee is enforced and where its cost appears. The existing Zenon architecture separates transaction authoring from consensus, which makes multiple ordering implementations worth comparing. It does not waive the proof of application execution or make a randomized scheduler intrinsically compatible.

The most promising *research comparison* is now a fair pure-mode baseline plus a repaired Momentum-Mahi comparator and an explicitly verified shared-DAG hybrid such as the Steelhead family. This is not a protocol selection: the newer composition paper offers a stronger basis to investigate the interface, not a result for weighted Zenon or its payment model. Investigate Lemonshark's early outcomes independently, and reserve the resource-aware recovery work for concrete storage/admission boundaries. Keep non-DAG alternatives available if their complete system is a better fit. The newest coin and DKG papers may alter the cost of asynchrony, but only after assumptions and constants are established.

Paper 05 will address the question hidden inside every causal edge: **are the actual data and required witnesses available, to whom, for how long, and at whose expense?** It must evaluate Sentinel custody, weighted identity/shard cardinality, verifiable encoding, reconstruction, retention, data availability sampling, authenticated snapshots and recovery. Paper 06 will aggregate the entire series and compare complete candidate architectures under matched engineering conditions. It should be possible to select neither, one, or several research branches without changing the stated criteria.

---

## References and source-reading record

Primary links are supplied for independent inspection; the distinction between primary mechanism reading and bibliographic reconnaissance is intentional. Bibliographic names and dates are not assertions that the paper's proof has been reproduced. All access and evidence judgments use the December 3, 2026 cutoff.

[1] Fischer, Lynch and Paterson, *Impossibility of Distributed Consensus with One Faulty Process*, JACM 1985, https://doi.org/10.1145/3149.214121 . Foundational theorem, model summarized; no new proof audit.

[2] Dwork, Lynch and Stockmeyer, *Consensus in the Presence of Partial Synchrony*, JACM 1988, https://doi.org/10.1145/42282.42283 . Foundational model, no new theorem audit.

[3] Danezis et al., *Narwhal and Tusk: A DAG-based Mempool and Efficient BFT Consensus*, EuroSys 2022, https://arxiv.org/abs/2105.11827 . BASELINE Paper 01; historical mechanism and prior reading limits retained.

[4] Babel et al., *Mysticeti: Reaching the Latency Limits with Uncertified DAGs*, NDSS 2025, https://arxiv.org/html/2310.14821v6 . BASELINE Papers 01–03. Distinguish C and FPC, and later proof repairs.

[5] Jovanovic et al., *Mahi-Mahi: Low-Latency Asynchronous BFT DAG-Based Consensus*, https://arxiv.org/abs/2410.08670v2 ; primary PDF https://arxiv.org/pdf/2410.08670v2 ; ICDCS 2025 lineage. PRIMARY: abstract, commit algorithm appendix, Appendix C counting bounds and common coin statements inspected. No independent proof/benchmark execution.

[6] de Angeli, Jovanovic, Kokoris-Kogias, Legner and Sonnino, *Steelhead: Interleaving Partially Synchronous and Asynchronous Commit Rules on a Shared DAG*, September 28, 2026 v2, https://arxiv.org/abs/2609.30163v2 , https://arxiv.org/pdf/2609.30163v2 . PRIMARY: §§3–5, Appendix C proof table and versioned PDF heading inspected; reported simulations and mechanized results not independently run. Preprint.

[7] Danezis, Kokoris-Kogias and Sonnino, *Dugong: Composing Uncertified DAG Consensus*, November 20, 2026 v1, https://arxiv.org/html/2611.27473v1 . PRIMARY: §§III–V, algorithm and surrounding mechanisms inspected; no full Lean execution. Preprint.

[8] Qiu, Xiao and Shao, *Mechanized Safety and Liveness Proofs for the Mysticeti Consensus Protocol under the LiDO-DAG Framework*, IEEE S&P 2026, https://www.cs.yale.edu/flint/certikos/publications/sp26.html and https://zenodo.org/records/17345693 . WATCH: author summary and artifact record, theorem not independently audited.

[9] Zhang, Yang, Sonnino, Loza and Kate, *Liveness Attacks on DAG-based BFT and A Generic Solution*, December 1, 2026 v4, https://arxiv.org/html/2511.15936v4 . PRIMARY: introduction, recovery mechanism, Sailfish example and proof outline inspected; code linked by authors at https://github.com/EtherCS/Lifefin . Preprint; future publication template does not establish published status.

[10] Hu, Yan, Yang, Liu and Li, *Lemonshark: Asynchronous DAG-BFT With Early Finality*, NSDI 2026, https://www.usenix.org/conference/nsdi26/presentation/hu-michael ; https://arxiv.org/html/2604.03974v1 . PRIMARY: problem definition, mechanism organization and abstract/evaluation claims inspected; proofs and benchmarks not independently reproduced. The paper is a new reading target for the finality branch.

[11] *MANTA: Unlocking DAG Flexibility in Asynchronous BFT*, Oct 25 2026, https://arxiv.org/abs/2610.34419 . WATCH: primary abstract; full text not accessible in this pass.

[12] *Barnacle: Adaptive Multi-Leader Scheduling for DAG-Based Consensus*, Sep 2026, https://arxiv.org/abs/2609.03978 ; v2 record dated Sep 10. WATCH: abstract and bibliographic record; full text not accessible.

[13] *FinWhale: An Optimally Resilient 2 Rounds Terminating DAG Protocol*, DISC 2026, https://doi.org/10.4230/LIPIcs.DISC.2026.2 . BASELINE Paper 03; its tight-bound leader consistency and fast-path participation caveats retained.

[14] Polyanskii, Vorobyev and Müller, *Bluestreak*, IACR ePrint 2026/898, https://eprint.iacr.org/2026/898 . BASELINE Paper 02 (October 2026 revision); partially synchronous, not a demonstrated async replacement.

[15] Abraham, Bacho and Stern, *Quadratic Asynchronous DKG from Plain Setup*, DISC 2026, https://doi.org/10.4230/LIPIcs.DISC.2026.9 ; https://eprint.iacr.org/2026/1159 . WATCH: primary proceedings abstract and assumptions, not full mechanism audit.

[16] Mizrahi and Wattenhofer, *Subcubic Coin Tossing in Asynchrony Without PKI*, DISC 2026, https://doi.org/10.4230/LIPIcs.DISC.2026.39 . WATCH: proceedings abstract; distinguish weak coin and resilience conditions.

[17] Abraham, Chouatt, Gilad, Stern and Yakoubov, *Asynchronous Algorand: Reaching Agreement with Near Linear Communication and Constant Expected Time*, PODC 2025, https://doi.org/10.1145/3732772.3733533 . WATCH: bibliographic record, proof and model not audited.

[18] *The Distributed Producer-Consumer Model Is All You Need: A Compiler for Asynchronous BFT*, IACR ePrint 2026/2598, https://eprint.iacr.org/2026/2598 . WATCH: metadata/abstract mirror, exact revision and full text pending.

[19] *Tuna: Optimal-Resilience Asynchronous DAG-Based BFT with Lower Latency*, online July 20, 2026, https://www.sciencedirect.com/science/article/pii/S2095809926004054 . WATCH: publisher record; full text not accessible.

[20] *FIDES: Secure and Scalable Asynchronous DAG Consensus via Trusted Components*, July 2026, https://scholars.cityu.edu.hk/en/publications/fides-secure-and-scalable-asynchronous-dag-consensus-via-trusted-/ . WATCH: university publication record.

[21] *Pangolin: Efficient DAG-based BFT State-Machine Replication with TEE-Accelerated Commitment*, October 19, 2026, https://arxiv.org/abs/2610.26295 . WATCH: primary abstract.

[22] *AionBFT: High-Throughput Asynchronous BFT Consensus with Even Faster Confirmation*, online March 4, 2026, https://www.sciencedirect.com/science/article/pii/S2096720926000291 . WATCH: publication metadata and highlights.

[23] *Optimal Signature-Free Consensus Made Simple*, Nov 30, 2026, https://arxiv.org/abs/2611.41761 . BASELINE/WATCH Paper 03, not a verified transferable-proof implementation.

[24] Abraham et al., *Nearly Quadratic Asynchronous Distributed Key Generation from Recursive Consensus*, PODC 2026, https://doi.org/10.1145/3796701.3815942 ; Feng, Mai and Tang, *Balanced and Adaptively Secure Asynchronous Common Coin and Byzantine Agreement with Sub-Quadratic Communication*, PODC 2026, https://doi.org/10.1145/3796701.3815954 ; Feng and Tang, *Asymptotically Optimal Adaptive Asynchronous Common Coin and DKG with Silent Setup*, CRYPTO 2025, https://doi.org/10.1007/978-3-032-01881-6_20 . WATCH: conference records and bibliographic references, full proofs not audited.

[25] DeeZ / 0x3639, *Zenon Consensus Upgrade*, Momentum-Mahi v4, pinned commit https://github.com/0x3639/zenon-consensus-upgrade/commit/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd ; associated tree `d27c7c89bf0ca1771088f7d7dc481b408a11f3e4` (Paper 01/02 verified commit API). SPEC: system model and cryptography, uncertified Meta-DAG, Virtual Momentum projection, and Sentinel routing, as inspected in this conversation and prior papers. The citation erratum for RFC-05 remains recorded; no locked text is rewritten.

[26] Giridharan et al., *Autobahn: Seamless high speed BFT*, SOSP 2024, https://arxiv.org/html/2401.10369v4 . BASELINE Paper 02, non-DAG ordering comparator; not automatically asynchronous because dissemination is parallel.

[27] *Architectural Renaissance* RFC-00–05 v1.0; Frontier Papers 01–03 v1.0, Zenon Developer Commons. Local locked versions. Resource limits and proposed evaluation charter, not production evidence.

## Appendix A — Reproducible analytical scenarios

Python 3 standard library only. Extract this code block into a `.py` file. All figures describe explicit conditional models, not protocol implementation benchmarks. The script checks the numerical values used in §§4, 7, 9 and 11. The weighted threshold example tests a static inequality, not actual share cryptography.

```python
from math import comb, isclose

H = 1.15

def five_delay(n, leaders):
    assert (n - 1) % 3 == 0
    f = (n - 1) // 3
    return 1 - (comb(f, leaders) / comb(n, leaders)
                if leaders <= f else 0)

for n in (100, 199, 400):
    f = (n - 1) // 3
    print('leader selection', n, f,
          *(round(100 * five_delay(n, l), 3) for l in (1, 3)),
          round(300 / n, 3))
assert isclose(five_delay(100, 3), 0.9662585034013605)

# Conditional weighted-eligibility illustration.
identity_success = 1 - comb(98, 3) / comb(100, 3)
print('two eligible identities:', 100 * identity_success)
assert 0.059 < identity_success < 0.060
weights = [70, 10, 10, 10]
W = sum(weights)
F = (W - 1) // 3
Q = W - F
assert sum(weights[1:]) <= F and weights[0] >= Q
assert not any(t > 3 and t <= 1 for t in range(1, 5))

for offered in (500, 2000, 4000):
    print('stall MB', offered,
          [offered * 345 * seconds / 1e6 for seconds in (60,600,3600)])
assert 4000 * 345 * 600 == 828_000_000
assert 400 * 4 * 600 == 960_000
assert 400 * 4 * 600 * 256 == 245_760_000
assert 2000 * 600 / (2500-2000) == 2400

for k in (1,2,4,8):
    print('coin', k, 4 / k, round(H * 8 * 96 * 399 * 4/k/1e6, 3))
assert isclose(H * 8 * 96 * 399 * 4/1e6, 1.4095872)

for d in (50,75,125):
    print('delay ms', d, [m*d for m in (2,3,4,5)])

# Prefix sketch: later local decisions cannot bypass an unresolved earlier slot.
slots = ['commit', 'undecided', 'commit']
prefix = []
for s in slots:
    if s == 'undecided':
        break
    prefix.append(s)
assert prefix == ['commit']
print('analytical checks passed')
```

## Appendix B — Independent hostile-review charter

Review v0.1 for actual proof and modeling defects, not whether it supports a preferred architecture. In particular:

- Verify Mahi-Mahi's exact four- and five-delay assumptions, eligibility counting and uniform-election probability; challenge any transfer to weighted or sparse graphs.
- Compare Steelhead's actual adaptive schedule and control reading to our conceptual description. Check whether any claim incorrectly transfers a Steelhead theorem or failure mode to Momentum-Mahi. Verify version and status.
- Check Dugong, Lifefin and Lemonshark against their primary texts, including fault model and exact scope. Challenge whether evidence inspection suffices for the characterization; keep WATCH entries unranked until full-text review.
- Reproduce Appendix A. Check the identity/stake example, conditional-probability argument, queue model, share traffic, framing and RTT conventions. Expose asymmetry in accounting of fast and slow paths.
- Audit the pinned Momentum-Mahi skip, indirect and epoch obligations. Separate a literal specification gap, a local abstract counterexample, a reachable full-protocol counterexample, and an implementation vulnerability. Do not promote a suspected defect beyond its evidence.
- Verify the connection to Papers 01–03 and RFC-00's physical envelope. The research should neither select a consensus architecture nor resolve Paper 05's separate custody questions without evidence.

**Disposition:** Independent hostile review of v0.1 returned ACCEPT WITH MINOR REVISIONS, with promotion conditional on M1–M3 and no second review cycle required. The supplied review is the basis of acceptance, not a new independent audit of v1.0.

| Finding | Resolution |
|---|---|
| M1 | §7.1 distinguishes uncommitted control vertices from payload backlog; Appendix A checks a conditional control-growth example. |
| M2 | §9 and C06 separate classical BLS coins from Horizon Q requirements; a partially synchronous fallback does not establish asynchronous liveness. |
| M3 | §8.1 explicitly records Lemonshark’s certified Bullshark persistence premise and sharded transaction classification. |

**Publication status:** v1.0, promoted under the reviewer’s stated conditions. No theorem mechanization or physical experiments have been executed by this author for this paper. No previous accepted research or repository content has been changed.
