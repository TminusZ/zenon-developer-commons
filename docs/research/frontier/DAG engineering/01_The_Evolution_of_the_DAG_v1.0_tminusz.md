# The Evolution of the DAG

## From causal history to the Network of Momentum

**Frontier · DAG Engineering · Paper 01 of 06**  
**Author:** TminusZ · Zenon Developer Commons  
**Version:** 1.0 · December 3, 2026 (accepted research baseline)  
**Status:** Accepted introductory survey — all four independent review gates passed; two non-blocking hygiene notes addressed; no architecture selected  
**Baseline:** *The Network of Momentum: Architectural Renaissance*, v1.0 (RFC-00–05)

> To understand which consensus architecture Zenon should pursue, we must first understand which problems the architectures that preceded it were designed to solve.

## Abstract

A directed acyclic graph represents dependencies; it is not itself a consensus algorithm. This survey traces the evolution from causal ordering and linear ledgers to account chains, gossip-based voting, certified DAGs, uncertified DAGs, sparse graph construction and parallel proposal lanes with non-DAG ordering. It asks whether a dense, compactly encoded consensus graph, a sparse consensus graph, or a parallel non-DAG consensus mechanism offers the best engineering fit for the Network of Momentum. The deployed block-lattice is the reference transaction model. Its separate Send and Receive blocks permit independent authorship but introduce dependencies and lifecycle costs; competing transaction representations remain controls for later evaluation, not a replacement proposal in this paper.

The central quantitative result is conditional: dense adjacency is not equivalent to expensive hash-list serialization. At 400 equal-weight participants and four rounds per second, a simple full-fanout model yields 109.09 Mbps of per-peer parent-hash ingress, but only 0.64 Mbps for a parent-membership bitmap, or 1.05 Mbps for a bitmap with a 32-byte commitment to exact parent identities and content. The compact figures assume compatible local context; recovering missing or equivocating parents, binding votes, and authenticating data remain necessary. They do not constitute a protocol implementation or full control-plane measurement.

Narwhal/Tusk is a historical reference architecture, not an authority constraint. The series will evaluate candidates by comparable security models, execution semantics, resource use, recovery and migration costs. The literature is selective; primary-paper mechanisms and fault models are distinguished from proof audits, prototype evaluations and reported production deployments. The available full-text sparse-paper readings are retained from v0.2; the source notes identify the sections inspected and limits of verification. No superiority of sparse consensus, the block-lattice, or the Meta-DAG is presumed.

---

## 1. The problem existed before the blockchain

Imagine four independent computers processing transactions. Two of them receive different transactions almost simultaneously. A third receives them in the opposite order; the fourth has not yet received either. Each computer has a locally coherent view of events. None has direct access to a universal clock or the complete instantaneous state of the network.

In 1978, Leslie Lamport described this problem through the causal ordering of distributed events [1]. If one event can influence another — for example, a message is sent and later received — the two events have a meaningful ordering. If two events cannot be connected through such causal relationships, they may be concurrent. Their timestamps alone do not establish a trustworthy order.

That insight is essential to distributed ledgers. A transfer that consumes an earlier transfer must respect its dependency. Two independent transfers between unrelated accounts may not require an economically meaningful order relative to one another. Two competing transfers spending the same balance, however, require a common resolution. The distinction is between **causality**, which tells us what must precede what, and **agreement**, which tells us which admissible history participants accept.

A directed acyclic graph (DAG) expresses the former naturally. A consensus protocol must provide the latter. Neither is interchangeable with the other.

## 2. Reading a DAG

Formally, a DAG is a graph `G = (V, E)` with vertices `V`, directed edges `E`, and no directed cycle. In the examples below, arrows run from an earlier dependency toward the dependent event. Protocols often store references in the reverse direction, from a new block to its parents; the causal relation is the same.

```mermaid
flowchart LR
    A[Account event A] --> C[Dependent event C]
    B[Independent event B] --> D[Dependent event D]
    C --> E[Event depending on C and D]
    D --> E
```

*Figure 1. A partial order. A and B need not be ordered relative to each other, but E must follow both branches. Diagrams throughout this paper are conceptual, not protocol wire specifications.*

A vertex may represent a transaction, a batch, an authenticated message or an entire block. An edge can represent a previous account state, a send–receive dependency, a previously observed consensus vertex, or another authenticated relationship. The meaning of the edge is supplied by the protocol. A hash pointer commits to content; it does not by itself establish the truth, validity, availability or finality of that content.

A **partial order** allows unrelated events to remain incomparable. A **total order** selects a single sequence for all events in a specified set. A finite DAG admits a topological ordering, but different nodes with different local DAGs may produce different sequences. Even identical nodes can choose different valid topological orders unless a deterministic tie-break rule is specified. Agreeing on the graph cut and its admissible contents is itself a consensus problem.

This is why the familiar claim that DAGs are inherently faster than blockchains is incomplete. A graph exposes concurrency; it does not guarantee that the network can safely exploit it.

## 3. Bitcoin: agreement through a canonical chain

Bitcoin's 2008 design solved a different problem from conventional distributed database replication: how strangers could converge on a transaction history without a fixed trusted membership [2]. Proof of work supplies an economically costly basis for competing histories, and nodes select the valid chain with the greatest accumulated work. Finality is probabilistic under the relevant assumptions, rather than a deterministic committee certificate.

```mermaid
flowchart LR
    A[Block 1] --> B[Block 2]
    B --> C[Block 3]
    C --> D[Block 4]
```

*Figure 2. The selected linear history. A temporary fork creates competing branches; the figure shows only the eventual selected chain.*

A chain is itself a special case of a DAG. The distinction is that Bitcoin's canonical history is linear even though its network may temporarily observe competing branches. Bitcoin orders transactions in batches; it does not require each user to maintain a globally agreed individual account chain.

There are important reasons to value linearity: a straightforward history model, independent validation and a widely understood rule for choosing among valid branches. Its costs come from the particular consensus, propagation and validation constraints, not from the abstract shape of a line alone. A linear history can be produced by a parallel dissemination protocol; a DAG-shaped history can still be bottlenecked by centralized processing.

Subsequent designs explored whether parallel block production and richer graph histories could retain more useful work. Proof-of-work BlockDAG designs such as PHANTOM/GHOSTDAG exemplify this direction [3]. They should not be confused with committee-based DAG BFT: their adversarial assumptions and mechanisms for resolving competing histories differ. More recent DAGs did not render Bitcoin obsolete; they addressed different requirements.

## 4. Two parallel branches: the block-lattice and the gossip history

### 4.1 The block-lattice

RaiBlocks, now Nano, approached parallelism at the transaction layer. Its 2017 whitepaper describes an architecture in which accounts maintain their own chains, with transfers represented by separate send and receive blocks [4].

```mermaid
flowchart LR
    subgraph Alice
        A0[Previous balance] --> A1[Send 5] --> A2[Next account block]
    end
    subgraph Bob
        B0[Previous balance] --> B1[Receive 5] --> B2[Next account block]
    end
    A1 --> B1
```

*Figure 3. Independent chains with a cross-account dependency. Alice's send must exist before Bob's receive can consume it.*

This architecture allows different accounts to author state transitions independently. It reduces unnecessary authoring dependencies, but it does not make double-spending impossible. An account owner can sign two conflicting successors to the same account state. A voting or consensus mechanism must select at most one valid successor, and receipt processing must prevent duplicate consumption of a send.

The block-lattice answers: **how is transaction state represented and authored?** It does not, by itself, answer how all conflicts are resolved, whether information remains available, or how a new node verifies the current state. Nano's own representative voting mechanism is distinct from its account-chain representation.

### 4.2 Hashgraph and virtual voting

Hashgraph, publicly described in 2016, used a different kind of DAG: a history of gossip events, with references connecting a participant's previous event and information received from another participant [5]. These few direct references can encode a rich causal history over time. The voting algorithm derives agreement-related evidence from that history rather than requiring a separate message for every logical vote.

This is an early example of a sparse event DAG. It is historically important because it disproves the idea that sparse DAGs are a wholly new invention of the 2025–2026 period. What is newer is the application of sparsification to modern structured, low-latency, high-throughput DAG-BFT protocols.

Virtual voting does not eliminate communication. Participants must still disseminate authenticated events, obtain missing ancestry and perform the computations required by the decision rule. A sparse immediate parent set can generate a substantial transitive causal past. Conversely, a dense immediate parent set may make a quorum relationship easier to establish without additional graph traversal.

The block-lattice and Hashgraph are complementary conceptual examples, not equivalent systems. One describes transaction ownership and dependency; the other records observations that can support consensus. This distinction leads directly to Zenon's original design.

## 5. Zenon in 2020: two graphs with different responsibilities

The original *Network of Momentum* whitepaper, dated March 31, 2020, describes two distinct ledgers: a block-lattice for settled account-chain transactions and a Meta-DAG for the information used by virtual voting [6]. It also discusses vote weighting, participant roles, admission-related proof of work and projection between the ledgers.

```mermaid
flowchart TB
    U[Users author account blocks] --> P[Admission and propagation]
    P --> G[Meta-DAG: authenticated consensus history]
    G --> O[Agreement and projection]
    O --> L[Block-lattice: settled account-chain transactions]
    L --> V[Independent validation of ledger state]
```

*Figure 4. Conceptual responsibilities in the intended architecture. The specific dissemination, commitment and projection procedures remain engineering choices; this is not a claim that the depicted Meta-DAG is deployed.*

The significance of this model is that consensus messages are not automatically identical to the durable transaction history. The graph that establishes agreement may be optimized for communications and discarded or compacted when its obligations have been resolved. The account-chain ledger may be optimized for ownership, dependencies and verification. The two structures can have different lifecycles, but their relationship must be explicitly defined and authenticated. The benefits of this separation do not imply that the transaction representation or ordering graph must be retained unchanged.

This separation does not mean a validating node can ignore transaction data. If a node independently re-executes state transitions, it must obtain the relevant inputs, even when a separate worker disseminates them. A commitment, certificate or state root may authenticate data without making it available or proving every execution step. Proof-based verification would require additional mechanisms and explicitly stated trust assumptions.

There is also a historical distinction between the whitepaper and the deployed protocol. The legacy Go implementation uses a linear Momentum history that references account blocks rather than a realized round-based consensus Meta-DAG. The community's implementation reconciliation research documents that gap [7]. The original design should therefore be read as an architectural specification and research direction, not evidence that every proposed capability shipped.

### 5.1 The transaction–consensus boundary

The existing account-chain ledger is our compatibility baseline, not an assumed optimum. An alternative must demonstrate an advantage under equivalent economic semantics and independent verification, including the cost of migrating balances, outstanding receivables, authorization and historical continuity. This introductory paper does not attempt that migration design.

In Zenon, Alice can author a Send that creates a pending receivable while Bob is offline. Bob's subsequent Receive must consume that specific Send and follow Bob's previous account block. A competing Send at Alice's account height, an invalid debit, a duplicate Receive or a missing predecessor cannot be made valid just by placing its containing consensus vertex into an agreed DAG cut. Conversely, a commitment that includes a valid transaction's data does not by itself guarantee that projection selects and executes that transaction. **Authoring, admission, agreement, deterministic execution, and spendable finality are distinct milestones.** Ordering must preserve relevant dependencies and supply an unambiguous conflict-resolution rule. The client-facing guarantee must specify when a recipient can safely spend and whether the outcome survives recovery and committee changes.

An atomic account transfer or a Sui-style owned-object operation can serve as an alternative workload reference without assuming that either should replace the block-lattice [12, 21]. They remove the mandatory separate recipient operation for a simple transfer, but have their own concurrency, versioning, discovery and migration costs. The existing model's independent authoring is valuable only to the extent that the end-to-end implementation can safely exploit it. Paper 03 will compare equivalent completed payments, not raw account blocks, and explicitly account for offline recipients, conflicting authorizations, dependent re-spends, shared contracts and pending obligations. No transaction-model selection is made here.

## 6. The rise of structured DAG BFT

Byzantine fault tolerance (BFT) addresses agreement when some participants can behave arbitrarily, including lying, withholding messages and presenting inconsistent histories. Modern committee protocols commonly assume a fixed membership for a protocol instance, authenticated messages or channels, and a Byzantine bound below one third of the applicable voting population. The exact fault model varies. A stake-weighted Zenon adaptation is not justified merely by replacing a node count with a stake total.

For illustration, take `n = 3f + 1` equal-weight validators with at most `f` Byzantine participants. A quorum contains `2f + 1` validators. Two such quorums intersect in at least `f + 1` validators, so they share at least one honest member. With four validators, one may be Byzantine and a quorum contains three. Any two three-member quorums overlap in at least two identities. At least one of those two is honest.

This intersection supports safety only when honest validators follow rules that prevent conflicting votes or incompatible decisions. It does not prove safety of an arbitrary protocol. It also does not establish that a specific batch remains retrievable, or that a certified transaction will survive execution.

Conventional leader-driven consensus can concentrate dissemination, proposal construction and voting coordination at one validator. Efficient protocols such as HotStuff reduced communication overhead in consensus itself, but payload dissemination remained a separate engineering challenge [8]. A committee may agree on a block digest very quickly while struggling to obtain and validate the block's actual contents.

DAG-Rider, introduced in 2021, used a structured DAG built from reliably disseminated vertices and asynchronous agreement derived from their structure [9]. Validators contribute concurrently, and logical rounds create a common framework for establishing what participants have observed. Randomized decisions allow progress under the protocol's asynchronous assumptions. In such a design, a validator is no longer required to wait for a single proposer to supply all application data.

An asynchronous protocol can make probabilistic or expected progress under eventual delivery and its stated adversary assumptions. It cannot guarantee an absolute millisecond deadline when delivery delays are unbounded. A permanently isolated minority cannot be promised ordinary quorum-based progress.

## 7. Narwhal and Tusk: what changed in 2021–2022

Danezis, Kokoris-Kogias, Sonnino and Spiegelman introduced Narwhal and Tusk in a May 2021 preprint, subsequently published at EuroSys 2022 [10]. The work addressed a problem that is especially pertinent to Zenon: ordering small authenticated commitments and reliably disseminating the potentially much larger payloads behind them are different jobs.

Narwhal is the dissemination and storage component; Tusk is an asynchronous ordering protocol built on that component. A primary process maintains the graph of certified headers, while workers handle batches of transactions. The certificates and causal references supply the evidence that the ordering layer uses. This does not imply that each worker or validator may delete its data whenever it wishes.

```mermaid
flowchart LR
    C[Client submissions] --> W[Parallel workers]
    W --> B[Disseminated transaction batches]
    B --> N[Narwhal: certified DAG of headers]
    N --> T[Tusk: randomized ordering]
    T --> O[Ordered batches]
    O --> X[Application validation and execution]
```

*Figure 5. The conceptual Narwhal–Tusk pipeline. Narwhal can also be paired with other ordering protocols.*

In the paper's model, the additional consensus logic of Tusk interprets the DAG without a separate consensus message phase. This is distinct from claiming that the complete system requires no voting, certificates, randomness or network traffic. Narwhal's graph construction and data dissemination still incur communication costs.

The key trade was that a validator could build on explicitly certified prior vertices. In the published identity-based model with `n = 3f+1` and at most `f` Byzantine validators, a Narwhal block's availability certificate requires `2f+1` acknowledgments; honest signers attest to the stored block and the uniqueness rule for that author and round. Later certified blocks refer to a quorum of previous-round certificates. This is not identical to unconditional reliable-broadcast totality for every merely certified block: §4.1 explains retrieval from signers when certified descendants reference it. Tusk uses a shared random coin and causal histories to establish ordering under asynchrony (§5). A certificate is not an execution certificate.

The 2022 paper's §3.3 also explains a substantive retention mechanism: consensus agrees on a pruning round so nodes do not compute inconsistent causal histories after independent garbage collection. Old consensus material can leave the active working set, and uncommitted transactions can be resubmitted; §8.2 distinguishes transaction-level fairness from committing every old DAG vertex. This is a bounded-active-history design under its assumptions, not proof that all transaction storage or recovery costs are bounded. These specific mechanisms, rather than density alone, explain the technical significance of the paper in its own historical context [10].

The published evaluation reported roughly 160,000 transactions per second at about three seconds of latency for Tusk. Those are reported consensus/mempool experiment results, not full Zenon account-chain execution or mobile-node benchmarks. The separate Narwhal–HotStuff configuration reported over 130,000 transactions per second, and experiments with additional workers reached 600,000 transactions per second [10]. They must not be merged into a single Tusk benchmark. The result of enduring importance is the separation of dissemination and ordering, not a transferable throughput number.

## 8. Historical context: the 2023 Narwhal/Tusk recommendation

In public messages attributed to Mr Kaine on March 28–29 and April 5, 2023, Narwhal/Tusk was identified as a candidate implementation of the whitepaper's Meta-DAG. The recorded reasons include Tusk's local interpretation of agreement and shared randomness ([March 29, 276757](https://t.me/zenonnetwork/276757)), Narwhal's mempool processing ([276758](https://t.me/zenonnetwork/276758)) and garbage collection ([276762](https://t.me/zenonnetwork/276762), [April 5, 278352](https://t.me/zenonnetwork/278352)). The April discussion also distinguishes the partially synchronous Bullshark variant ([278348](https://t.me/zenonnetwork/278348)). The evidence comes from a community-supplied single-author Telegram export, not an independently authenticated complete transcript; reply context and timezone are incomplete.

The relevant technical context is the EuroSys 2022 system described in §7: certified quorum ancestry, separate dissemination and ordering, randomized asynchronous ordering, and consensus-coordinated garbage collection [10, §§3–5, 8.2]. The archive records historical interest in these properties; it does not establish a comparison against sparse graphs, a motivation for choosing dense ancestry, or the relative merits of any architecture in 2026.

## 9. Density, encoding and the cost of agreement

### 9.1 What density buys

In a structured, equal-weight DAG with `n = 3f+1` validators, a quorum of `2f+1` distinct authors intersects any other such quorum in at least `f+1` authors. A dense design can materialize quorum observations as parent links. This makes certain reachability and voting arguments straightforward. A protocol must still bind each observation to the correct content, ensure honest voting discipline and deal with unavailable ancestors. Certified reliable broadcast can establish agreement on a single delivered value for an author/round, whereas best-effort dissemination alone cannot. This is why density and certification must be considered independently.

```mermaid
flowchart BT
    subgraph R1[Round 1]
        A1[A] ~~~ B1[B] ~~~ C1[C] ~~~ D1[D]
    end
    subgraph R2[Round 2]
        A2[A] ~~~ B2[B] ~~~ C2[C] ~~~ D2[D]
    end
    A1 --> A2 & B2 & C2
    B1 --> A2 & B2 & D2
    C1 --> A2 & C2 & D2
    D1 --> B2 & C2 & D2
```

*Figure 6. A quorum-parent graph. The logical edges are independent of how they are represented on the wire.*

### 9.2 A compact dense graph is a serious competitor

A parent list can contain a hash for each edge. But when an epoch committee is known and each parent is from the previous round, a bitvector indexed by validator can encode the parent set in `ceil(n/8)` bytes. With 400 validators that is 50 bytes, compared with 8,544 bytes for 267 bare 32-byte hashes (170.88 times fewer bytes for this field). The dense graph still has 267 logical edges; its wire representation is compact.

The decoder must resolve each included identity to a particular vertex. In a certified DAG, an authenticated reliable broadcast delivery rule may ensure a unique value per author/round. A bitmap can exploit that uniqueness provided the authenticated encoding binds the epoch, round, committee mapping and membership bits and the recipient has, or can recover, the required delivered values. In an uncertified DAG, a first-seen convention cannot establish this property. For example, Byzantine author B sends signed vertex X to P and signed vertex Y to Q for the same round. An authenticated child naming B only would be decoded with different parents at P and Q. Two distinct causal histories would be assigned to the same authenticated child. Slashing B afterward does not fix an ambiguous commitment.

A candidate compact codec can sign a canonical bitmap plus a domain-separated 32-byte digest of the ordered `(author, parent hash)` mapping. Correct recipients resolve the parent hashes from local context and check the digest. An unresolved or mismatched digest prevents acceptance; it triggers bounded retrieval of exact mappings and missing blocks. The full mapping must be recoverable even if the original child author stops serving it. A bare root is not an availability proof, and a bitmap is not a certificate. A codec that compresses an authenticated hash list rather than redefining the commit rule has the clearest route to equivalence: decode to exactly the original signed logical vertex before voting. It must use a deterministic canonical representation, reject ambiguous encodings, and not accept a fallback that changes the committed mapping. Neither codec is asserted to exist in Zenon or the benchmarked protocols. Weak links across multiple rounds and optional extra fields require separate encodings. A certificate-signers bitmap is a different object: it identifies the signers of an authenticated statement, not necessarily the graph parents.

### 9.3 Equal-weight comparison and round-rate sensitivity

Model assumptions: `n` active consensus authors (not all registered Pillars); every author creates exactly one vertex per logical round; each vertex is delivered once to each other author; steady state, no loss; `q=floor(2n/3)+1`; all parents lie in the previous round. Let `r` be completed graph rounds per second, `b=ceil(n/8)`, and `L` bytes of parent encoding per vertex. Per-peer reference-field ingress and, for this uniform full-fanout design, egress are both `8(n-1)rL/10^6` Mbps. Network-wide transmitted reference bytes per second are `n(n-1)rL`. The four columns use `L=32q`, `b`, `b+32`, and `b+32+32q`. The last is a full hash-list sidecar on every vertex plus compact header, not a universal worst-case bound. All are parent-related fields only. Bitmap-only requires unique resolvable parents; bitmap + binding assumes context hits. Neither includes certificates, signatures, block or protocol headers, framing, retrieval requests, duplicate deliveries or transaction payloads. The rate grid is a sensitivity sweep, not a benchmark or claim that 4 Hz is necessary. A protocol round, a consensus decision, a Momentum and a completed payment are different events.

| Authors | q | Rounds/s | Hash list (Mbps) | Bitmap (Mbps) | Bitmap + binding (Mbps) | Full sidecar every time (Mbps) |
|---:|---:|---:|---:|---:|---:|---:|
| 100 | 67 | 1 | 1.698 | 0.010 | 0.036 | 1.734 |
| 100 | 67 | 2 | 3.396 | 0.021 | 0.071 | 3.467 |
| 100 | 67 | 4 | 6.792 | 0.041 | 0.143 | 6.935 |
| 100 | 67 | 8 | 13.584 | 0.082 | 0.285 | 13.870 |
| 200 | 134 | 1 | 6.826 | 0.040 | 0.091 | 6.917 |
| 200 | 134 | 2 | 13.653 | 0.080 | 0.181 | 13.834 |
| 200 | 134 | 4 | 27.306 | 0.159 | 0.363 | 27.669 |
| 200 | 134 | 8 | 54.612 | 0.318 | 0.726 | 55.338 |
| 400 | 267 | 1 | 27.272 | 0.160 | 0.262 | 27.534 |
| 400 | 267 | 2 | 54.545 | 0.319 | 0.523 | 55.068 |
| 400 | 267 | 4 | 109.090 | 0.638 | 1.047 | 110.137 |
| 400 | 267 | 8 | 218.180 | 1.277 | 2.094 | 220.274 |

These results establish an encoding sensitivity, not a topological ranking: compact dense references alone do not exceed the 15 Mbps control budget at any tested rate or committee size. That does not imply full consensus fits the budget. At 400 validators and four rounds/s, a codec using bitmap + binding plus an average full-sidecar miss fraction `p` adds `109.089792p` Mbps to its 1.046976 Mbps baseline. The 15 Mbps budget would be exhausted at roughly `p=0.128` if no other control traffic existed. This is a per-peer equivalent byte fraction, not the Byzantine fraction; correlated context misses and retries can create bursts and send-side hot spots. Even a hypothetical 128-byte non-reference overhead per received vertex adds another 1.634 Mbps at that rate. At four rounds/s the hash-only 109 Mbps case is above the 100 Mbps total ingress envelope even before other traffic. The relevant contrast is encoding plus fault/recovery behavior, not whether the DAG is dense on paper.

A separate illustrative sparse format, with two 32-byte references plus one 32-byte certificate-claim field per ordinary block, and a single leader carrying `n` 32-byte parent hashes plus a 32-byte claim, has mean parent/claim bytes per vertex `[(n−1)96 + 32n + 32]/n`. At `n=400`, four rounds/s, the mean is 127.84 bytes per vertex (about 1.632 Mbps per peer on average); one leadership turn with full direct fanout requires approximately 40.96 Mbit of reference/claim fields (40.96 Mbps if averaged over one second). On an otherwise idle 25 Mbps uplink, serialization alone takes about 1.64 seconds, exceeding a nominal 250 ms round slot at four rounds/s by a factor of about 6.55. This is a per-turn direct-fanout demand, not a claim about instantaneous throughput; scheduling, tree/relay fanout and transport can change the source burden, but must be accounted for separately. This is not Bluestreak's wire format or a complete protocol comparison; claim retrieval and common fields are omitted in both cases. The sparse leader list is assumed to have one identifiable block per author for this calculation. If a candidate can safely reconstruct it using the same 50-byte bitmap and a 32-byte binding, the leader-field size falls, just as with a dense graph. Conversely, if exact-parent context fails, either topology must pay for recovery. A lane/cut protocol must count lane certificates, tip vectors, cut votes, leader dissemination and missing-lane retrieval, rather than be assigned a nominal zero metadata cost merely because it lacks dense parent lists. It illustrates that compact dense encoding may outperform sparse hash references in nominal bytes, while sparse topology may reduce logical ancestry validation or memory work. A rotating high-egress role can still exceed a residential link. Measure peak as well as average.

### 9.4 Unequal stake and active membership

For total weight `W`, take quorum weight `Q > 2W/3` and adversarial weight `< W/3`. The weighted intersection inequality is `w(A∩B) ≥ w(A)+w(B)−W > W/3`; this is a weight bound, not a bound on the number of distinct peers, shards or independently operated machines. If every parent slot is unique and authentication/locking rules justify the weighted adaptation, this can support a safety argument. The parent count varies with which validators respond. A committee cap changes `n`; it does not eliminate the need to evaluate membership concentration, selection and reconfiguration.

The following sensitivity uses the exact synthetic strata of RFC-00: the top tenth of identities holds the indicated weight, equal weights within each stratum. `q_high` is the count when greedily adding highest weights first; `q_low` is the count when adding lowest weights first and stopping at strictly more than 2/3. The latter is a particular admissible selection order, not the maximum possible size of a quorum (a full set also qualifies). Rates are hash-only or bitmap-plus-binding at 4 rounds/s, using the same full-fanout assumptions. This is not measured Alphanet stake.

| n | Top 10% weight | Equal-weight q | q_high | q_low | Hash high-first (Mbps) | Hash low-first (Mbps) | Compact bound-field (Mbps) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 100 | 40% | 67 | 51 | 92 | 5.170 | 9.327 | 0.143 |
| 200 | 25% | 134 | 121 | 161 | 24.657 | 32.808 | 0.363 |
| 400 | 25% | 267 | 241 | 321 | 98.467 | 131.153 | 1.047 |

For A (100 validators), 20% adversarial weight can be five high-weight identities or thirty low-weight identities. These two cases may exert radically different pressure on a count-based sampling or shard protocol even at the same weight. A sampled identity quorum theorem cannot be ported by simply changing `2f+1` to a stake threshold. Committee membership, voting weights and operator independence are distinct. RFC-00's 15 Mbps control target counts all real traffic per direction within a 100 Mbps ingress / 25 Mbps egress envelope; these illustrative tables cannot establish a pass. Use equal-weight controls to validate algebra, then weighted regimes, real membership snapshots and fault assignments in Paper 02.

### 9.5 What must be measured

Compare canonical hash lists, lossless context compression with exact-content binding, sparse parent sampling, sparse leader/claim schemes and lane-tip consensus at matched security and throughput. Record actual serialized sizes, wire bytes including recovery, hash resolution and validation CPU, logical-edge storage, cache misses, per-node and leader egress, queue growth and finality latency under loss, equivocation, delayed ancestors, restart and churn. Include 1/2/4/8 Hz offered round schedules where supported, plus actual sustainable achieved rates. Reject a compact representation that admits different decoded graph edges for identical authenticated bytes. Reject any proposed scaling advantage if it disappears after certificates, repair, execution or recovery are counted. These are concrete requirements for Paper 02, not a result favoring sparse consensus.

## 10. Consensus evolves along competing paths, not one timeline

### 10.1 Certified DAGs: Bullshark, Shoal and Shoal++

Bullshark (CCS 2022) retains reliable-broadcast DAG construction. The full asynchronous protocol alternates scheduled steady-state leaders and randomized fallback decisions, with a validator's voting mode determined from its causal history so the two modes cannot decide incompatible anchors. The standalone partially synchronous variant instead uses scheduled anchors and eventual synchrony for progress [11]. In the latter, `f+1` direct votes for a certified anchor suffice under the `n=3f+1` identity model: every later quorum of `2f+1` parents intersects those supporters. Certificate uniqueness and the indirect decision rule matter to this argument; it cannot be applied unchanged to uncertified equivocating vertices.

Shoal (June 2023 preprint) treats the first agreed, non-skipped anchor of a Narwhal-based ordering instance as a restart boundary: it interprets the existing DAG again from the next round, using an agreed mapping of leaders derived from the committed anchor's causal history. Its algorithms 1–2 allow pipelining and reputation-based scheduling without trusting independently computed local rankings [18, §§2–3]. The framework relies on its underlying protocol's certified DAG and first-anchor agreement property; its evaluated partially synchronous Bullshark instantiation retains `n=3f+1` with at most `f` Byzantine participants and uses timeouts when required for liveness (§5.2). This is not a new unconditional asynchronous liveness result.

Shoal++ (NSDI 2025, May 2024 preprint) makes an important refinement: its fast direct rule can act on `2f+1` signed next-round proposals supporting an already certified anchor, rather than waiting for those proposals to be certified. The authors' Lemma 1 argues that at least `f+1` honest supporters will eventually be certified, preserving the underlying Bullshark decision. Additional changes try multiple anchors and interleave staggered DAG instances with deterministic output ordering [19, §§2, 5–6]. It assumes partial synchrony and a static adversary controlling at most `f` of `3f+1` replicas. Its 4.5-message-delay average is a reported analytical common-case result, not a fixed deadline. These certified designs remain competitors: removing upfront certificates is not the only way to reduce latency. Reputation and parallel instances have fairness and resource implications for later testing.

### 10.2 Uncertified DAGs: Cordial Miners, Mysticeti and Mahi-Mahi

Cordial Miners (May 2022 preprint, DISC 2023) dispenses with reliable broadcast as a building block, but does not dispense with agreement evidence. In the fixed identity model (`f < n/3`, known keys, eventual honest-to-honest delivery), signed blocklace histories encode observations; a block approves a non-equivocating history, ratification uses supermajority approval, and a final leader is super-ratified in its wave. The eventual-synchrony and randomized asynchronous variants use different wave lengths and progress conditions. The asynchronous variant assumes a shared coin [17, §§2, 4–6 and Appendix A]. Its significance is that equivocation exclusion can be implemented inside graph interpretation, rather than certified before every vertex enters the graph. This does not establish that the graph's topology is sparse.

Mysticeti (October 2023 preprint, NDSS 2025) accepts singly signed, causally complete proposals, with at least `2f+1` prior-round references under its identity model. Its support predicate distinguishes equivocating versions using a specified traversal, and next-round support plus later certificate patterns decide proposer slots; unresolved slots can be decided indirectly from later committed slots. It assumes authenticated reliable communication, `n=3f+1` per epoch, at most `f` Byzantine validators and eventual synchrony for liveness; no coin is used for Mysticeti-C's progress [12, §§II–III]. The NDSS paper reports deployment of Mysticeti-C in Sui and separately evaluates Mysticeti-FPC; that is not evidence that the entire paper's FPC design shipped unchanged. It is especially important that FPC distinguishes a quorum of transaction votes sufficient for safe execution within an epoch from stronger evidence required for persistence across reconfiguration (§IV-B/D). A locally executed but not finalized transaction can be reverted at an epoch transition in that model. That distinction motivates, rather than solves, Zenon's finality seam.

Mahi-Mahi (October 2024 preprint, ICDCS 2025) constructs an uncertified DAG with overlapping waves beginning every round. The five-round form has a proposal, two boost rounds, voting, and a certification round; a shared coin revealed late retrospectively selects multiple candidate leaders. The four-round form omits a boost round. The paper's model permits adaptive corruption of at most `f` of `3f+1` validators and arbitrary finite honest-message delays, assuming cryptographic security and a global perfect coin with suitable setup. Its alternative random-arrival analysis is a performance model, not a replacement for the asynchronous safety model [13, §§II–III and Algorithm 3]. These are network-hop targets for commit attempts, not fixed wall-clock guarantees. Both Mysticeti and Mahi-Mahi remain significant comparators even if compact dense encodings are practical.

Momentum-Mahi v4 [14] is an adaptation proposed for Zenon, not the original Mahi-Mahi protocol. Its two paths, weighted committee, common coin, DAG-to-Momentum projection and execution rules must be checked together. An example of a falsifiable integration question: can two conflicting blocks at one account height be ordered so that a FastPath-certified block loses to a first-seen canonical traversal choice? The published candidate's certification argument establishes causal presence, whereas its projection can filter candidates by account slot and then validate state. Paper 03 must construct a complete valid trace or rule out the scenario and state the exact finality semantics. No result about Mysticeti or Mahi-Mahi alone resolves that obligation. In particular, Momentum-Mahi's five-round grouping and FastPath certification predicates are not identical to original Mahi-Mahi's overlapping waves or Mysticeti-FPC's two levels of execution/finality evidence. Paper 03 examines the state interface and Paper 04 the consensus composition; neither equivalence is asserted here.

### 10.3 Non-DAG ordering: Autobahn

Autobahn (SOSP 2024, arXiv v4 January 2025) [20] combines independent proposal lanes with a partially synchronous consensus mechanism that agrees on cuts of their tips. Data proposals can grow in parallel without cross-lane quorum-parent references. Each lane's certification and predecessor relationship support retrieval; an ordered cut defines the newly included suffixes. An optimistic tip can reduce latency, but missing data may have to be retrieved before voting. Its proof of availability (PoA) for a lane uses a different threshold and purpose than consensus commitment; the two cannot be substituted.

```mermaid
flowchart LR
    A1[Lane A: batch 1] --> A2[Lane A: batch 2]
    B1[Lane B: batch 1] --> B2[Lane B: batch 2] --> B3[Lane B: batch 3]
    C1[Lane C: batch 1] --> C2[Lane C: batch 2]
    A2 --> Cut[Agreed cut of lane tips]
    B3 --> Cut
    C2 --> Cut
    Cut --> Log[Deterministic ordered log]
```

*Figure 7. Conceptual lane-tip ordering. The cut is an agreement result, not a quorum-parent DAG vertex; the data lanes are themselves chains.*

This falsifies the premise that parallel dissemination necessarily requires graph-shaped ordering. It does not falsify Zenon's dual-ledger objective: a lane-tip system can in principle order account-chain transactions, atomic account transfers or objects. The potential costs are explicit leader/view coordination, dependence on eventual synchrony for commitment, availability repair and a deterministic mapping from lane cuts to execution. Lane ownership is by proposer, not user account. Evaluate a lane-tip reference alongside a conventional leader-based baseline; if either delivers equivalent semantics and resource costs more effectively, the Meta-DAG is not a necessary implementation choice. Do not infer fully asynchronous liveness from an asynchronous data layer.

## 11. The modern sparse DAG: two different engineering strategies

Sparse logical edges are not the same as compact encoding of dense edges. The two contemporary designs below reduce logical adjacency, but supply different evidence in its place. Full paper protocol sections, correctness arguments and evaluation sections were consulted during this revision. This is a reading of the authors' arguments, not independent proof verification or benchmark reproduction.

### 11.1 Sampling the quorum: DAGs for the Masses

The DISC 2025 brief announcement and March 1, 2026 full arXiv v4 of *DAGs for the Masses* [15] describe a certified Sparse Bullshark under partial synchrony. The full v4 differs materially from the early multisignature-based sketch. Section 4.2 uses a vector commitment to the candidate certificates, a hash-derived seed, an approximate lower-bound argument (ALBA) and openings for sampled elements. The receiver checks the proof and membership. A direct-commit threshold of `2f+1` replaces `f+1`. In §5.1 and Appendix A, a directly committed anchor has a quorum of supporters; reliable broadcast ensures at most one delivered vertex per author/round. At most `f` non-supporting vertices remain. Lemmas A.1–A.3 reduce inconsistent anchor reachability to a sampling-proof failure, bounding failure over polynomial-length executions under computational assumptions. Theorems 5.1–5.2 state high-probability total order, agreement and validity; post-stabilization liveness uses the broadcast delivery bound and timers. Section 6 uses a Rust discrete-event simulator, not a production cluster.

**Engineering implications.** A sample size cannot be justified by treating random choice as an honest-only operation. A Byzantine proposer may grind candidate sets or withhold data; the exact proof, commitment binding and adversary budget matter. The proof's reliable-broadcast uniqueness and identity-count model do not apply automatically to uncertified weighted Zenon vertices. Sampling may delay inclusion of unpopular or slow validators even when the next anchor commits. The latency estimates in §5.2 depend on the distribution of arrivals; worst-case scheduling must be separately studied. Compare sampling against lossless dense compression, include all certification and proof bytes/CPU, and account for security over the network's lifetime. The benchmark should report actual security parameters rather than picking a small D solely to improve bandwidth. If proof overhead or probabilistic failure assumptions are unacceptable, reject this candidate even if its simulator demonstrates strong nominal scaling.

### 11.2 Concentrating ancestry: Bluestreak

Bluestreak (IACR ePrint 2026/898, October 7 revision) [16] uses partial synchrony and ordinary signatures/hashes. Non-leader blocks reference their own preceding block and optionally the preceding leader, and can claim an earlier leader's certificate. Leader blocks carry richer ancestry. A claim is not itself a certificate: a block becomes referenceable only when inherited claims can be justified with locally available votes (§4). The §5 pacemaker pulls missing history and voting evidence; honest round advancement requires a quorum of referenceable previous-round blocks. Appendix F proves agreement using honest non-equivocation, quorum intersections and referenceability to connect direct and indirect decisions. Appendix G derives post-stabilization progress, including delayed-pull recovery and round synchronization. Theorems 1–2 state prefix-consistent output and eventual sequencing of honestly proposed payloads after GST. The experiment (§6; Appendix A) uses a shared Rust implementation and emulated WAN latencies, including a 38-byte reference encoding, not a bitmap-compressed dense baseline. Reported lower average metadata at 400 nodes is evidence about that implementation comparison.

```mermaid
flowchart BT
    subgraph S1[Round 1]
        P1[A] ~~~ L1[B: leader] ~~~ Q1[C] ~~~ R1[D]
    end
    subgraph S2[Round 2]
        P2[A] ~~~ L2[B: leader] ~~~ Q2[C] ~~~ R2[D]
    end
    P1 --> P2 & L2
    L1 --> P2 & L2 & Q2 & R2
    Q1 --> Q2 & L2
    R1 --> R2 & L2
```

*Figure 8. Conceptual leader-aggregated topology; actual leaders rotate. This diagram omits certificate claims, validation evidence and pacemaker messages.*

**Engineering implications.** An implementation cannot simply count unverified claims or discard the evidence that makes old blocks referenceable. If claim recovery becomes a prerequisite for new votes, measure correlated request load, maximum outstanding references, withholding, eviction, crash recovery and tail latency. Leader egress may be larger than the mean. Although this proof model does not require threshold signatures, that does not make the protocol post-quantum: its ordinary signatures still have their own security assumptions. Nor does the theorem cover weighted membership, account-level fast finality or a claim of full asynchronous progress. A concrete integration must preserve the referenceability and scheduling invariants or establish new ones. Removing dense links from Momentum-Mahi invalidates any argument that needs all later vertices to directly reference a quorum. It is not legitimate to inherit the Bluestreak proof merely by adopting its two-reference format.

### 11.3 What remains contested

| Design | Evidence replacing direct edges | Critical assumption to examine | Potential reason not to choose it |
|---|---|---|---|
| Dense, compressed | Exact mapping reconstructed from known parents and binding commitment | Unique or exactly recoverable authenticated parents | Recovery and logical graph work erase savings |
| Sparse Bullshark | Certified sampled vertices and verifiable sampling | Reliable broadcast, proof soundness and identity-based quorum | Probabilistic consistency budget, proof cost or inclusion delay |
| Bluestreak | Votes plus verified certificate claims; leader ancestry | Referenceability and pull recovery after GST | Leader burden, missing-vote repair, different liveness model |
| Autobahn | Availability-backed lane tips and explicit cut agreement | Partial synchrony, lane retention and consensus lock rules | View coordination, transfer/recovery or fairness cost |

For the introductory comparison, hold the committee, workload, authentication costs and delivery model constant wherever they are compatible; report partial-synchrony and asynchronous guarantees separately where they are not. Dense ancestry may carry more logical references and, with comparable explicit encoding, more steady-state reference bytes. Compact encoding can reduce that difference substantially. Sparse ordinary vertices may shift ancestry, evidence retrieval and communication bursts to other roles, particularly a designated leader in Bluestreak-like designs. Random-sampling sparsity has a different cost and proof structure; neither all sparse DAGs nor lane/cut protocols have the same recovery behavior. The proper engineering question is not whether sparse DAGs look elegant. It is whether they outperform the best defensible dense encoding and non-DAG ordering reference under matched semantics and constraints. The reported results of sparse papers demonstrate why the comparison is worth running, not which candidate must win.

## 12. A taxonomy for the remaining series

The following axes describe different questions. They are not mutually exclusive categories, and none alone determines decentralization.

| Axis | Alternatives | What is at stake for Zenon? |
|---|---|---|
| Transaction organization | Global chain, block-lattice, object or dependency graph | Whether unrelated account transitions require common authoring or execution dependencies |
| Agreement representation | Linear log, round-based DAG, gossip history, parallel proposal lanes | How consensus participants record and interpret observations |
| Direct reference density | Dense quorum parents, bounded random parents, leader-aggregated sparse parents | Metadata cost, proof structure, leader load, recovery work |
| Certification | Explicit certificates, implicit voting evidence, hybrids | Signing cost, network delays, proof accessibility |
| Network assumptions | Synchronous, partially synchronous, asynchronous | Under what conditions progress is guaranteed; safety may have a different assumption |
| Leader coordination | Fixed or rotating leader, multiple anchors, retrospective randomized selection | Targeted denial of service, fairness and communication concentration |
| Ordering scope | Total order, dependency-respecting partial order, per-object or per-account fast paths | Whether independent transfers can finalize earlier without compromising shared state |
| Dissemination | Inline payload, parallel workers, erasure-coded dispersal | Whether all required inputs remain retrievable at bounded cost |
| Retention and verification | Active DAG, checkpoints, snapshots, archival history, succinct proofs | Safe pruning, independent validation and recovery of lagging or new participants |

A linear Momentum history can be produced by a DAG, parallel-lane BFT or conventional consensus; any of these can order distinct transaction representations. Compare the ordering and execution axes independently before measuring their composition. A topology change is not automatically a ledger migration, and a ledger migration is not automatically a consensus improvement.

## 13. A six-paper investigation with falsifiable outcomes

**Primary engineering question:** Under explicitly matched security and finality semantics wherever possible, can a compact dense DAG, a sparse DAG, or parallel lanes with ordered cuts deliver lower resource costs and tail latency for the existing Zenon transaction model without weakening availability, independent validation or recovery? If the model itself is the bottleneck, compare equivalent completed-payment workloads against alternative representations in Paper 03. The falsifiable outcome is a measured trade-off frontier, including the possibility that no candidate meets the requirements; neither topology nor a throughput number is predetermined. The Renaissance RFCs supply experimental reference constraints, not a result or permission to waive independent validation. If two designs cannot satisfy the same security model, report them as different options, not a single performance ranking. Asynchronous progress is a separate security objective: compare partially synchronous and fully asynchronous candidates in their respective guarantee regimes and report what is lost if that requirement is relaxed.

| Paper | Question | Falsification or decision gate |
|---|---|---|
| **01 — The Evolution of the DAG** | What does each architecture encode, and why did the alternatives arise? | Distinguish transaction representation, graph topology, serialization, certification and ordering; correct unsupported historical and technical claims. |
| **02 — Dense vs. Sparse** | Does sparsifying logical edges improve resource use over lossless dense compression and lane ordering? | Match offered load, actual progress and security; reject any claimed improvement that disappears in authenticated encoding, claim retrieval or leader egress. |
| **03 — The Nature of Finality** | Does a block-lattice or alternative transaction model enable safe spendable finality at lower cost? | Competing same-height blocks, duplicate receives, invalid balances, offline recipients and same-wave dependencies must not violate execution guarantees. |
| **04 — Consensus Without Clocks** | Which safety and liveness guarantees survive delayed and selective delivery? | Formal or executable adversarial traces; characterize required GST, coins, locks and fallback; no absolute time guarantee in full asynchrony. |
| **05 — The Architecture of Availability** | Can workers, Sentinels and recovery services keep inputs independently retrievable at bounded cost? | Withhold data, equivocate on encodings, rotate membership, restart, prune, and test reconstruction plus execution. |
| **06 — Architectural Convergence** | Which complete candidate should survive comparison, and at what migration cost? | Compare best dense, sparse, non-DAG and legacy baselines; a no-change or no-candidate-passes verdict is acceptable. |

For later experiments use the locked RFC-00 fixtures (100/200/400 identities with stated weight distributions, equal-weight controls, 20% Byzantine-weight sensitivity, 10% membership turnover); tests of identity-based protocols use their own identity fault models. Measure on instrumented physical Raspberry Pi 5 participants under realistic asymmetric links, not by equating datacenter consensus TPS with completed payments. The initial 250, 1,000 and 2,000 completed payments/s targets are comparative workload points; count actual successful state transitions and validate the same final state independently. In the current ledger this means send and receive. For other models it means the same economic outcome, not an artificial requirement to author two blocks. Record RSS, disk growth and host writes, CPU, power, full ingress/egress, storage, p50/p95/p99 spendable-credit latency and recovery. Pre-register workloads and software revisions; publish failing runs. An engineering candidate unable to prove safety or preserve required independent verification is excluded regardless of speed. If every design misses a constraint, report the measured reason and reconsider the requirements transparently.

## 14. Conclusion

The historical record does not demonstrate an evolutionary law from dense to sparse DAGs. Sparse gossip histories predate several dense structured protocols. Reliable broadcast and quorum-parent DAGs made parallel dissemination and agreement tractable; uncertified protocols reduce upfront phases; compact encoding reduces redundant bytes; sparsification changes proof structure; and non-DAG lane ordering separates the same responsibilities in a different way. These are competing and sometimes complementary engineering ideas.

The immediate result is that density alone cannot diagnose a bandwidth bottleneck. A dense graph with safe context compression deserves a full comparison against a sparse graph, including the cost of retrieving missing evidence. The research must measure whether the existing account-chain interface achieves valid, spendable and persistent finality at acceptable lifecycle cost. The block-lattice remains the compatibility baseline; replacement is not a prerequisite for evaluating consensus. The historical Narwhal/Tusk recommendation remains useful background, but neither retaining it nor replacing it needs a founder's endorsement. The next paper will investigate the cost and evidentiary meaning of graph edges, with results capable of favoring any of the competing architectures.

---

## Open technical risks and resolution obligations

The first independent review identified weaknesses in the quantitative baseline, literature coverage, historical framing and architectural scope. The revised survey addresses these in the body. The following are unresolved technical issues, not a scorecard or claims of closure.

| Risk | Required resolving evidence | Consequence if unresolved |
|---|---|---|
| R01 — Compact parent ambiguity | Codec specification; two equivocations, context misses, authenticated exact decode and bounded fallback trace | Compact-dense candidate cannot claim equivalent safety |
| R02 — Recovery traffic defeats compression | Byte-level implementation benchmark with correlated cache misses, malicious requests, retransmissions and restarts | Reject nominal bandwidth advantage |
| R03 — Sparse reachability and sampling proof | Verify v4 proof assumptions, parameters and lifetime failure bound; implement correct weighted variant or explicitly retain identity model | No weighted Zenon integration claim |
| R04 — Sparse claim verification and retention | Reproduce Bluestreak rule/pace invariants under selective withholding and safe pruning | No safe composition or bounded resource claim |
| R05 — Lane cut availability and fairness | Reproduce Autobahn certificate and lock model, test stalled lanes and recovery after adverse periods | No non-DAG superiority claim |
| R06 — Transaction representation | Matched transfer, hot account/object and offline-recipient workload; complete migration and pending-receivable semantics | Neither retaining nor replacing block-lattice is established |
| R07 — FastPath persistence | Full adversarial trace or proof that certified valid state transitions cannot lose under projection, reconfiguration or recovery | No irreversible FastPath UX claim |
| R08 — Real-world decentralization | Matched fault/weight fixtures, physical Pi measurements including maximum leader egress and independent validation | No production resource or throughput claim |

**Revision disposition:** v1.0 promotes the accepted v0.2.1 charter resubmission. The independent hostile review supplied on December 3, 2026 returned ACCEPT with all four gates passed: neutral comparison, verified primary lineage, bounded historical context, and falsifiable handoff to Papers 2–6. The two non-blocking hygiene notes are addressed: Reference [14] identifies the verified commit and its associated tree separately, and §9.3 expresses the direct-fanout leader burden in Mbit per turn and uplink serialization time. No substantive technical conclusions were changed during promotion. R01–R08 remain open research obligations; acceptance applies to this introductory survey, not to a protocol selection, proof audit or benchmark report.

## References and evidence notes

The following references are primary papers or project documentation unless indicated. Dates refer to original public versions or publication venues as stated; later revisions are not retroactively available to the 2023 historical decision. Targeted literature update on December 3, 2026; this is a selective historical survey, not a systematic census of all DAG literature.

1. Lamport, L. (1978). *Time, Clocks, and the Ordering of Events in a Distributed System*. Communications of the ACM 21(7), 558–565. [DOI](https://doi.org/10.1145/359545.359563) · [Author's research record](https://www.microsoft.com/en-us/research/publication/time-clocks-ordering-events-distributed-system/).
2. Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System*. [Whitepaper](https://bitcoin.org/bitcoin.pdf).
3. Sompolinsky, Y., Wyborski, S., and Zohar, A. *PHANTOM GHOSTDAG: A Scalable Generalization of Nakamoto Consensus*. [IACR ePrint 2018/104](https://eprint.iacr.org/2018/104). Historical comparator; not a proposed Zenon consensus primitive.
4. LeMahieu, C. (November 2017 revision). *RaiBlocks: A Feeless Distributed Cryptocurrency Network*. [Original whitepaper in Nano documentation](https://docs.nano.org/whitepaper/english/).
5. Baird, L. (2016). *The Swirlds Hashgraph Consensus Algorithm: Fair, Fast, Byzantine Fault Tolerance*. Swirlds Technical Report 2016-01. [Historical overview](https://www.swirlds.com/wp-content/uploads/2016/06/2016-05-31-Overview-of-Swirlds-Hashgraph-1.pdf) · [Hashgraph virtual voting documentation](https://hashgraph.github.io/docs/principles/virtual-voting/).
6. The Zenon Team (March 31, 2020). *Network of Momentum — Leaderless BFT Dual Ledger Architecture*, draft v0.1. [Original whitepaper](https://zenon.network/download/whitepaper.pdf) · [Community HTML transcription](https://tools.zenon.tv/docs/whitepaper).
7. TminusZ (2026). *The Network of Momentum: Architectural Renaissance*, v1.0, RFC-00–05; *NoM Implementation Reconciliation Report*, v0.2. Zenon Developer Commons. [Repository](https://github.com/TminusZ/zenon-developer-commons). Local research baselines; consult the versioned documents rather than inferring production capabilities from this overview.
8. Yin, M., Malkhi, D., Reiter, M. K., Gueta, G. G., and Abraham, I. (2019). *HotStuff: BFT Consensus with Linearity and Responsiveness*. PODC 2019. [arXiv:1803.05069](https://arxiv.org/abs/1803.05069).
9. Keidar, I., Kokoris-Kogias, E., Naor, O., and Spiegelman, A. (2021). *All You Need is DAG*. PODC 2021. [arXiv:2102.08325](https://arxiv.org/abs/2102.08325).
10. Danezis, G., Kokoris-Kogias, L., Sonnino, A., and Spiegelman, A. (2022). *Narwhal and Tusk: A DAG-based Mempool and Efficient BFT Consensus*. EuroSys 2022. [arXiv:2105.11827](https://arxiv.org/abs/2105.11827) · [DOI](https://doi.org/10.1145/3492321.3519594). First posted May 25, 2021; v4 dated March 16, 2022. Published April 2022 proceedings. [Author-hosted proceedings PDF](https://sonnino.com/papers/narwhal-and-tusk.pdf); rechecked §§3–5, 8.2–8.4 (certificates, agreed pruning, retrieval and Tusk ordering).
11. Spiegelman, A., Giridharan, N., Sonnino, A., and Kokoris-Kogias, L. (2022). *Bullshark: DAG BFT Protocols Made Practical*. CCS 2022. [arXiv:2201.05677](https://arxiv.org/abs/2201.05677) · [Partially synchronous version, arXiv:2209.05633](https://arxiv.org/abs/2209.05633). [Author-hosted full paper](https://sonnino.com/papers/bullshark.pdf); reviewed Algorithm 2 and steady-state/fallback vote-mode explanation; the standalone variant is also described in [19, §3.1.1].
12. Babel, K., Chursin, A., Danezis, G., Kichidis, A., Kokoris-Kogias, L., Koshy, A., Sonnino, A., and Tian, M. (2025). *Mysticeti: Reaching the Latency Limits with Uncertified DAGs*. NDSS 2025. [Conference record](https://www.ndss-symposium.org/ndss-paper/mysticeti-reaching-the-latency-limits-with-uncertified-dags/) · [arXiv:2310.14821v6](https://arxiv.org/abs/2310.14821v6), revised November 24, 2025. [NDSS proceedings PDF](https://www.ndss-symposium.org/wp-content/uploads/2025-929-paper.pdf); rechecked §§II–IV, including Figures 5–7 and execution versus finality across epochs; the conference text is the basis of the discussion.
13. Jovanovic, P., Kokoris-Kogias, L., Kumara, B., Sonnino, A., Tennage, P., and Zablotchi, I. (2025). *Mahi-Mahi: Low-Latency Asynchronous BFT DAG-Based Consensus*. ICDCS 2025. [arXiv:2410.08670](https://arxiv.org/abs/2410.08670). [UCL proceedings manuscript](https://discovery.ucl.ac.uk/id/eprint/10219717/1/mahi-mahi.pdf); rechecked §§II–III, Figure 1 and Algorithm 3.
14. DeeZ / 0x3639 (2026). *Zenon Consensus Upgrade*, Momentum-Mahi v4. [Pinned commit e59730ae0a59ae3c62cc815de264ca5cb67e3ddd](https://github.com/0x3639/zenon-consensus-upgrade/commit/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd) (December 3, 2026, 10:30:19 UTC; associated Git tree `d27c7c89bf0ca1771088f7d7dc481b408a11f3e4`, as returned by the [Git commit API](https://api.github.com/repos/0x3639/zenon-consensus-upgrade/git/commits/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd)). Community engineering proposal, not a peer-reviewed result or production claim.
15. Anoprenko, M., Tonkikh, A., Spiegelman, A., Kuznetsov, P., Zinovyev, A., and Shprenger, K. *DAGs for the Masses*. [Full arXiv v4, March 1, 2026](https://arxiv.org/abs/2506.13998v4) · [PDF (v4 identified by title-page version stamp)](https://arxiv.org/pdf/2506.13998) · [DISC 2025 brief announcement (four-author version)](https://doi.org/10.4230/LIPIcs.DISC.2025.45). Versioned landing URL was inaccessible during revision; unversioned PDF returned v4. Consulted §§4.2, 5, 6 and Appendix A; no independent proof or simulator replication. The 2025 brief announcement is not peer review of all later v4 changes.
16. Polyanskii, N., Vorobyev, I., and Müller, S. *Bluestreak: Uncertified DAG BFT with Sparse Metadata*. [IACR ePrint 2026/898](https://eprint.iacr.org/2026/898) · [Full PDF mirror](https://opencryptology.org/2026/898.pdf). October 7, 2026 revision (first received May 7). Preprint. Consulted §§3–6, Appendix A, F and G (including direct and indirect safety arguments and post-GST recovery lemmas); independent proof reproduction and experiments remain outstanding.
17. Keidar, I., Naor, O., Poupko, O., and Shapiro, E. *Cordial Miners: Fast and Efficient Consensus for Every Eventuality*. DISC 2023. [Proceedings](https://doi.org/10.4230/LIPIcs.DISC.2023.26) · [May 2022 preprint lineage](https://arxiv.org/abs/2205.09174). [DISC full text](https://drops.dagstuhl.de/storage/00lipics/lipics-vol281-disc2023/LIPIcs.DISC.2023.26/LIPIcs.DISC.2023.26.pdf); consulted §2, §4.2–4.3, §5 and Appendix A definitions, with specific attention to ratification and leader finality; proof audit deferred.
18. Spiegelman, A., Arun, B., Gelashvili, R., and Li, Z. *Shoal: Improving DAG-BFT Latency and Robustness*. [arXiv:2306.03058](https://arxiv.org/abs/2306.03058), first posted June 5, 2023. [Full v2 manuscript mirror](https://www.datocms-assets.com/131589/1714138853-2306-03058v2.pdf); consulted §§2–3, Algorithms 1–2, §5.2 and §7.2. Cited here as an inspected preprint, not a verified proceedings version.
19. Arun et al. *Shoal++: High Throughput DAG BFT Can Be Fast and Robust!* NSDI 2025. [USENIX proceedings and paper](https://www.usenix.org/conference/nsdi25/presentation/arun) · [Preprint, May 2024](https://arxiv.org/abs/2405.20488). [NSDI full text](https://www.usenix.org/system/files/nsdi25-arun.pdf); rechecked §2, §3.1.1, §§5–6 including Lemmas 1–2 and Theorem 1. Proof audit and benchmark reproduction deferred.
20. Giridharan, N., Suri-Payer, F., Abraham, I., Alvisi, L., and Crooks, N. *Autobahn: Seamless high speed BFT*. SOSP 2024. [DOI](https://doi.org/10.1145/3694715.3695942) · [arXiv v4, January 20, 2025](https://arxiv.org/abs/2401.10369v4) · [PDF](https://arxiv.org/pdf/2401.10369). Consulted §5 lane construction and cut agreement, §5.5.2 optimistic tips and proof excerpts including Lemma 7 and Appendix B.1. No independent proof or benchmark reproduction.
21. *Sui Lutris: A Blockchain Combining Broadcast and Consensus*. [arXiv:2310.18042](https://arxiv.org/abs/2310.18042). Additional transaction model reference; compare detailed ownership, locking, availability and epoch transition rules in Paper 03.

**Historical archive:** Community-supplied public Telegram export `Mrkainez(20261201-021420).json`, March–April 2023 message links in §8. No claim of archive authentication or inference of private intentions.

**Scope:** Targeted primary-source refresh on December 3, 2026, not an exhaustive systematic search. Historical references retained from v0.1, with new literature and precise version evidence where examined. The central model and numerical calculations are original illustrative analyses. No benchmark was run, no protocol proof was independently reproduced, and no production architecture was selected. The primary-section readings of Narwhal/Tusk, Bullshark, Cordial Miners, Shoal, Shoal++, Mysticeti and Mahi-Mahi were refreshed for the charter resubmission. The previous draft's detailed reading notes for the modern sparse papers and Autobahn are retained; the versioned arXiv v4 landing page for DAGs for the Masses was inaccessible on this pass. These are readings of protocol mechanisms and author-stated models, not independent theorem-level audits. Detailed proof verification and physical benchmarking belong to Papers 2–6.

---

*Frontier · DAG Engineering — Understanding precedes engineering.*
