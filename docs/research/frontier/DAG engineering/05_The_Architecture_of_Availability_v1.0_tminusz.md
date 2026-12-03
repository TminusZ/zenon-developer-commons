# The Architecture of Availability

## Dissemination, verifiable coding, custody and the economics of recovery

**Frontier · DAG Engineering · Paper 05 of 06**  
**Author:** TminusZ · Zenon Developer Commons  
**Version:** v1.0 — accepted research baseline (conditional revisions incorporated)  
**Date and literature cutoff:** December 3, 2026  
**Prerequisites:** Papers 01–04 v1.0  
**Reference baseline:** *The Network of Momentum: Architectural Renaissance*, RFC-00–05 v1.0  
**Status:** Non-normative comparative research. No coding scheme, Sentinel committee, reward policy, retention period or production deployment is selected.

---

## Abstract

An efficient consensus protocol cannot compensate for a ledger whose data cannot be retrieved. Conversely, distributing every transaction to every participant repeatedly can make an otherwise sound protocol economically inaccessible. This paper investigates the engineering space between these two extremes for Zenon's dual ledger: full replication, separated worker dissemination, coded verifiable information dispersal (VID), data availability sampling (DAS), repair, and durable archival recovery. The comparison distinguishes availability of bytes from correctness of their encoding, availability at certification from availability after churn, and access to transaction data from authority to determine ledger state. It extends RFC-02 using recent literature including eAVID, low-complexity AVID (SPAA 2026), Starfish, FoldDAS (November 28, 2026), collective DAS using locally testable codes (November 29, 2026), and the November revision of Shoup's Plotkin-attack analysis. The latter is a particularly important warning against translating random-erasure reliability into Byzantine guarantees. Quantitative examples compare identical workloads and explicitly distinguish network totals, per-node loads, steady-state storage, burst serialization, repair and cumulative probabilistic error. We conclude with falsifiable tests for evaluating Sentinel-based designs without merely transferring centralization from one node class to another.

## 1. What this paper is trying to establish

Paper 01 explained the evolution of DAG consensus. Paper 02 showed that density and serialized evidence are different properties. Paper 03 distinguished certification from spendable execution. Paper 04 examined progress under variable delays, finite resources and epoch transitions. Now suppose a quorum commits a vertex containing the hash of a batch, but nobody can supply enough of the batch to execute its transactions. Agreement on a hash does not repair this failure. An honest node may know which object it needs while having no way to obtain it.

The central question is:

> Under identical transaction workloads, adversarial assumptions, finality guarantees and resource envelopes, which availability architecture allows Zenon to deliver independently verifiable native state with the lowest sustainable system-wide cost, while remaining recoverable through withholding, overload, operator failures and committee changes?

The comparison permits full replication, selective dissemination, erasure coding, different custody populations, mixed deployment, or a negative result. It does not assume that a dedicated availability network, higher theoretical throughput, or a particular cryptographic primitive is necessary. It asks whether separation actually lowers the barrier to participation when the costs of the other roles are counted.

### 1.1 Evidence and limits

The locked RFC-02 provides the generalized distinct-share invariant, custody and credit lifecycle, and the baseline role separation. This paper is an educational and comparative extension, not a replacement for it. References marked PRIMARY have relevant primary-text mechanism or theorem passages inspected, not independently proven. BASELINE denotes a characterization carried forward from the locked RFC or previous papers. SPEC denotes a published specification, not measured production behavior. WATCH denotes an abstract, proceedings entry or limited-access source; WATCH candidates cannot be ranked on uninspected claims. MODEL denotes our own analytical or executable toy calculations, not a deployed benchmark. The search is targeted to the December 3 cutoff, not a claim of exhaustive coverage. Several full texts were inaccessible; their limitations are preserved in the bibliography.

## 2. The six promises hidden in the word availability

| Property | Question answered | Insufficient evidence |
|---|---|---|
| Position binding | Is the returned fragment the one committed at that index? | A successful response without authentication |
| Encoding consistency | Do the committed fragments describe a recoverable, unique object under the code? | A Merkle root of arbitrary strings |
| Dispersal availability | Have enough independent parties acquired sufficient usable fragments? | A sender's own assertion |
| Retrieval | Can an eligible requester reconstruct the object under the fault and network model? | Proof that it existed once |
| Retention and repair | Will it remain recoverable through failures, pruning and membership change? | An old availability certificate |
| Execution validity | Does the reconstructed data yield the claimed valid ledger transition? | Correct coding or an available batch |

An authenticated commitment answers a question about identity, not existence. An availability statement answers a question about access under declared assumptions, not whether a transfer is valid. A validity proof answers a question about computation, not automatically whether users can retrieve the data needed for exits or future witnesses. A finalized state root answers a question about an agreed state, not by itself the history or the data needed to build that state independently.

```mermaid
flowchart LR
    A[Account blocks] --> B[Admission and encoding]
    B --> C[Custody evidence]
    C --> D[Consensus ordering]
    D --> E[Retrieve and validate]
    E --> F[Executed state commitment]
    F --> G[Persistent proof and recovery]
    B -. independent verification .-> E
    C -. repair and handoff .-> G
```

This diagram is a logical separation of obligations. The operations may overlap; some protocols execute before ordering or couple custody with consensus. None may remove an obligation merely by changing when it occurs.

### 2.1 A simple coding example

Split a message into two field elements a and b. Store a, b and a+b on three independently available machines. Any two distinct, correct fragments recover both elements. If one machine is lost, recover its data from the other two. However, a malicious encoder can store a, b and a+b+1 and commit to all three. Merkle proofs verify each of these committed values perfectly while different pairs can recover incompatible messages. The example separates index authentication from codeword correctness. An MDS code protects against arbitrary erasures of up to n-k correctly encoded symbols, not arbitrary undetected corruption. When symbols are corrupt rather than absent, error-correction bounds and authentication rules matter.

This is why a DA protocol must specify both its coding construction and the event at which a malformed encoding becomes impossible, detectably invalid, or safely rejected. If reconstruction is allowed to return an invalid marker, explain how ordering, finality, liveness and user promises handle that outcome. Do not label every VID completion a proof of valid original bytes.

## 3. Historical choices and what they buy

### 3.1 Full replication

The simplest conceptual approach is for each full validator to download the complete proposed data and check it before endorsing availability. It minimizes coding complexity and can simplify recovery when enough independent replicas retain the object. Full replicas can serve independent verifiers without decoding. It does not require that every node send to every other node: gossip, trees, peer selection and workers can reduce redundant transmission. A Byzantine distributor can selectively withhold, so a single local copy is not a distributed availability guarantee.

Full replication costs storage and bandwidth. Under a count-based quorum q with at most f malicious identities, a correctly verified receipt from q distinct holders implies at least q-f honest holders at certification, provided honest receipt semantics require complete validated possession and durable retention. If q=f+1, this is only one guaranteed honest copy, not a guarantee against additional honest disk loss. If the fault bound includes only Byzantine faults, crash/repair assumptions must be separately modeled. Full replication can be a reasonable low-volume baseline, rather than an obsolete design to dismiss.

### 3.2 Narwhal-style worker separation

Narwhal separates bulk data ingestion/dissemination from ordering small references. This is the historical model that made worker parallelism interesting for Zenon. A worker split can remove repeated full-payload transmission from the consensus critical path and allow worker throughput to scale, but every full executor still needs the data it executes. An ordered reference is not an execution shortcut. Moving work onto machines with greater uplinks has an operator cost and changes the relevant liveness assumptions.

Autobahn is an alternative because it separates lane dissemination from ordering cuts without requiring the same dense DAG commit structure. Its availability receipts have their own assumptions; a receipt from an independent Sentinel population cannot be substituted for a receipt from the consensus population without proving the composition. Paper 02 compares the control planes; this paper compares the delivery and custody planes, holding execution requirements fixed.

### 3.3 Asynchronous verifiable information dispersal

VID allows a potentially faulty sender to disperse an object among a committee so that honest participants agree on an object or defined outcome and recovery is possible under stated conditions. The exact completion and retrieval predicates differ across protocols. The original AVID work, and later DispersedLedger (NSDI 2022), are foundational. DispersedLedger separates ordering from the rate at which individual validators retrieve data and uses AVID-M [1,2]. This is attractive on heterogeneous uplinks, but delay between ordering and execution must appear in the latency metric of Paper 03. A node that orders faster than it can retrieve and execute is not delivering spendable payments at its ordering rate.

### 3.4 Data availability sampling

DAS allows a verifier to assess whether an encoded object is recoverable by checking a small fraction of it. The security of a sampling claim depends on the code, binding, network and adversary model, sample distribution, and what honest participants collectively retain and share. Sampling is not a replacement for downloading native execution data. Ethereum's PeerDAS (EIP-7594) is an important real engineering comparison: it distributes blob data in columns rather than requiring each node to download every blob, using the existing KZG commitment ecosystem [3]. Its object and purpose differ from Zenon native account blocks. The fact that a light verifier can sample blob data does not mean a full L1 executor can compute a state transition from the same samples.

## 4. Equal-weight custody and the weighted-stake trap

Use N for number of storage identities, F for admissible Byzantine identities, K for number of distinct correctly encoded fragments needed for recovery, and q for receipt count. Capital W and Q refer to stake totals rather than identity cardinality. Treat independent storage operators and failure domains separately from nominal identity counts.

With one unique fragment per holder and an MDS code, q receipts and at most F Byzantine holders imply at least q-F usable distinct fragments if every honest holder actually retains and serves its assigned fragment. Thus K <= q-F is a sufficient count condition in that simplified model. This bound is tight for the stated information: the q-F honest holders could be the only responders. Increasing K improves code rate but weakens tolerance to withholding unless custody changes as well. In a committee with N=100, F=33 and q=67, K cannot exceed 34 on these premises. Certifying 67 signatures and hoping 67 fragments remain available would be incorrect.

### 4.1 Weighted counterexample

Momentum-Mahi v4's Sentinel worker specification [4] describes one shard per Pillar and a stake-supermajority custody certificate, then infers that enough honest distinct shards exist. A weighted receipt threshold does not establish a count threshold.

Consider four identities with weights (70,10,10,10), total W=100 and Q=67. The heavy identity alone can certify a batch. If that identity is honest and retains one shard, only one distinct shard is guaranteed by that certificate; the other three identities can withhold without exceeding the 33-unit adversarial bound. A code requiring K=2 is already unsupported. This is a counterexample to the implication from weight to shard count, not a claim about the actual Pillar distribution or reachable implementation state. It uses the same static concentration illustration as Paper 04's coin argument, exposing a different obligation.

The example remains relevant even if a protocol requires a larger minimum identity count: a design must state that count, the allowed concentration and the assignment of distinct fragments, then prove recoverability over every allowed signer and adversary set. A certificate with stake and count conditions is an option, not necessarily live under all stake-admissible withholding sets. A heavy honest signer could form a stake quorum while failing the count condition; that trade-off must be explicit.

### 4.2 Generalized reconstruction invariant

RFC-02 §4.1 requires the worst-case union of distinct currently retained and retrievable fragments to reach K. For a set R of authenticated retention commitments, an admissible fault set A, and a holder's retained indices S_i, the simplified MDS condition is:

```
min over admissible A of | union_{i in R \ A} S_i | >= K
```

Use actual assigned fragments, not signer count or total stored bytes. Repeated copies of one index do not improve the union. Count operator failures across all their identities together. Include correlated storage providers, cloud accounts and common software defects as sensitivity scenarios; the stated proof model must specify which correlated sets are tolerated. For non-MDS codes the corresponding condition is recoverability/rank or a formally justified probability over the permitted adversary, not just number of indices. The set R and its retention semantics must be bound to the same batch, codec parameters, epoch and handoff state.

```mermaid
flowchart TB
    C[Certified commitment] --> R[Authenticated retention set R]
    R --> A[Remove an admissible fault set]
    A --> U[Union of remaining distinct indices]
    U --> K{Enough decodable evidence?}
    K -->|Yes| D[Reconstruct and validate]
    K -->|No| X[Availability promise not established]
```

## 5. The cutting edge: elastic custody and efficient repair

### 5.1 eAVID (2026)

The October 8 revision of eAVID [5] is already examined in RFC-02. We retain that source reading rather than claim a fresh full-proof audit; the versioned full text could not be reopened in this turn. In its static count-fault model, N=3F+1, the construction uses a (2F+1,2N) code and may distribute two distinct fragments per identity. Redundant local fragments may later be discarded on protocol-authenticated evidence that preserves decodability. Its important idea is that **the redundancy needed to finish an asynchronous dispersal need not equal the redundancy retained under healthy conditions**.

Consider N=100, F=33. Standard one-fragment (34,100) coding has aggregate nominal expansion 100/34=2.941. The eAVID-like initial (67,200) assignment has expansion 200/67=2.985; any 67 holders that each retain two distinct fragments leave 68 after removal of 33 holders, sufficient for K=67. In the ideal all-holders steady state, one distinct fragment per holder gives expansion 100/67=1.493 and leaves 67 fragments after removing 33 holders. These are idealized raw symbol calculations, not the paper's measured storage values. Metadata, encoding checks, padding, retransmission and persistent-state overhead are additional. The actual discard rule and responder state are essential; removing one fragment at each of the original 67 certifying holders would leave only 34 under the same fault bound, so cannot be justified by the original certificate alone.

This is especially relevant to Sentinels that retain data over a bounded horizon. The opportunity is to reduce normal-case storage without relying on predicted network timing. The danger is interpreting healthy conditions as permanent, dropping data before a recoverable handoff, or treating a storage protocol for a static set as a reconfiguration protocol for bonded operators. eAVID does not reduce the byte floor for full native execution. Evaluate its initial write and peak storage costs, not just its post-prune footprint. RFC-02's deterministic codeword checking and authenticated responder obligations remain the starting hypotheses.

### 5.2 SPAA 2026: low-complexity AVID

Locher and Pignolet [6] present a two-dimensional encoding and dispersal approach explicitly optimizing dispersal, retained space, retrieval and recovery together. Their paper's definitions distinguish dispersal termination by sufficiently many honest parties from retrieval before completion. The recovery problem is particularly relevant when a storage node loses its local data and must rebuild without requiring a full object download for every missing shard. The publication is a peer-reviewed proceedings contribution; an arXiv text mirror was inspected for the encoding model and availability lemma, not the full asymptotic proof or implementation. It is a candidate for a repair branch independent of eAVID. We do not assume their guarantees can be merged or that every completed invocation returns a usable application batch; a defined invalid outcome must be handled by Zenon's admission rules.

### 5.3 Repairable DAS and long-lived data

Boneh, Neu, Nikolaenko and Partap's *Data Availability Sampling with Repair* [7] adds repair as an explicit property of a DA system. The design space includes local recovery rather than downloading an entire encoded object whenever a small portion is lost. This is a valuable direction for reducing recurring Sentinel traffic, but the full proof and chosen parameters were not inspected here; WATCH, not a measured replacement for eAVID or RS. Walrus's published Red Stuff design [8] is a distinct operational comparison: two-dimensional coding and repair with epoch migration, with an author-reported 4.5x expansion. This is a storage network, not a native-payment executor. Compare its actual custody term, proof and repair costs under identical failure rates; do not import its headline storage factor as a guaranteed Zenon bound. A production deployment does not remove the need to verify the exact current protocol or prove compatibility.

The underlying lesson is that a system optimized for first publication may be poor at restoration. A system optimized for cheap repair may store more redundancy. A system optimized for minimum stored bytes may incur expensive encoders or more demanding response assumptions. We need the complete lifecycle, not a single storage ratio.

## 6. The cutting edge: proving correct encoding and sampling

### 6.1 Classical commitments and transparent alternatives

KZG commitments provide succinct evidence about polynomial evaluations and are widely used in coded availability systems. Pairing-based binding and trusted setup assumptions must be documented. They are Horizon C candidates only under RFC-00. Hash commitments avoid the same algebraic setup but do not make arbitrary fragments into a codeword. Proof systems for proximity and code binding address that missing relation. The literature on foundations of DAS [9] distinguishes the cryptographic interface from the concrete code or transport. It is not enough to compare commitment byte sizes without considering encoding work, opening verification, extraction conditions, serving storage and sample traffic.

ZODA (ePrint 2025/034) [10] is the locked RFC-02 candidate using randomized tensor-code proximity checks; the original reading describes probabilistic correctness evidence and a bad-encoding proof. Its zero-overhead terminology refers to the particular encoding-proof construction, not zero storage, gossip, hashes, decoding time or verification cost for the entire DA system. Its code-distance, randomness and lifetime soundness conditions matter. No new theorem audit was performed here. Treat it as a transparent coding candidate, not a post-quantum availability guarantee for the full network.

### 6.2 FoldDAS and DEEP-FRIDA (2026)

FoldDAS, published November 28, 2026 [11], uses a foldable code, authenticated recursive layers and position-selectable openings. The security argument couples opening consistency to recoverability, and the evaluation compares storage for serving proofs with commitment and sample costs. The authors report smaller commitments and serving storage than FRIDA in their selected parameter sets, at the expense of larger sampling communication. The reference comparison includes batch openings for 128 coordinates and megabyte-scale inputs. Zenon cannot assume that these relative gains persist at much smaller batches or with one wallet requesting one sample. A Sentinel needs to pay for the auxiliary layers it serves; a wallet needs to pay for forced paths not amortized across a shared batch. This is a serious new candidate for small-batch/large-batch crossover testing, not a benchmark on ARM64.

DEEP-FRIDA [12], published May 6, 2026, refines a transparent DAS construction by using the DEEP technique for opening consistency beyond the unique-decoding-radius regime under its parameter assumptions. It is a useful alternative in a comparison of commitment size versus sampling communication and computation. The primary discussion identifies a theoretical trade-off; its claimed reductions are not a directly comparable Zenon workload. Neither method is a drop-in replacement for deterministic VID custody receipts. Test the actual code rate, full transcript error bound, setup cost, proof serving and active peer availability.

### 6.3 November 29: collective DAS using locally testable codes

*Fast-Encodable Locally Testable Codes for Collective Data Availability Sampling* (arXiv:2611.39309v1) [13] is one of the newest papers in this survey. Theorem 1.1 specifies a code family, independent uniform line samples by sufficiently many clients, and extraction from their collected transcripts. The guarantees are formulated in a classical random-oracle model with fixed public resource bounds, including total hash queries. All clients accepting without successful collective extraction is an explicitly bounded event. A single accepting wallet is not the same as the required population accepting, and clients' transcripts must actually be available to the extractor. The code family and constants must be instantiated rather than treating an asymptotic result as a small-batch speed benchmark.

For Zenon the possible advantage is an alternative transparent sampling architecture with efficient encoding and recovery interfaces. The potential cost is the necessary collective participation, authenticated sampling transcripts, and practical extraction infrastructure. It might be more relevant to large external settlement blobs or snapshots than to a few hundred kilobytes of native payments per short ordering interval. The latter is a hypothesis for comparison, not a conclusion. Its classical theorem cannot be promoted to a quantum-random-oracle guarantee without additional argument.

### 6.4 An important distinction: availability sampling versus encoding soundness

For an illustrative fixed withholding set, suppose exactly B of M coordinates are unavailable and s distinct coordinates are uniformly sampled without replacement. The probability of missing every unavailable coordinate is:

```
P_miss = C(M-B,s) / C(M,s) <= (1-B/M)^s
```

For M=100, K=34, a valid MDS encoding becomes undecodable by erasures when 67 or more coordinates are absent (at most 33 remain). A 67-coordinate fixed withholding set therefore has miss bound 0.33^s. For a different code and a 25% withheld fraction, 0.75^s is the simpler bound. To make this bound at most 2^-40 requires 97 independent draws in the latter with-replacement model. These are only withholding calculations, not protocol security estimates. An adversary that learns a sample before deciding what to serve can selectively answer queries and then refuse broader reconstruction. Correlated peers, biased selection, repeated queries to the same endpoint, and malicious coding break the simple inference. A sampler must have the commitment fixed before its random selection, authenticate replies, and use a protocol whose proof models adaptive response behavior and collective reconstruction. Do not simply substitute a favorable code rate into an unrelated sampling theorem.

The lifetime bound is equally important. If each of T supported certification events has a soundness failure probability at most 2^-b under the joint adversary model, a union bound gives at most T*2^-b; independence is not required. At four events per second, 365 days/year, ten years, T=1,261,440,000. To bound that component by 2^-64, b must be at least 95 bits (ceil(64+log2 T)). This ignores additional verification attempts, concurrent workers, retries, multiple checks per batch and setup failures. Those count too. At 100 events/s over ten years the requirement is at least 99 bits. Treat these as illustrative allocations; the cryptographic security parameter need not equal the claimed per-event error. For Horizon Q use the actual quantum adversary model, query budget and construction-specific bound.

## 7. The cutting edge: a negative result that matters

Shoup's *Plotkin Attacks! On the (Mis)use of Raptor Codes in Asynchronous Verifiable Information Dispersal* (ePrint 2026/2338, November 12 revision) [14] is an important warning. The available primary abstract describes a reconstruct-later pattern in which a Byzantine disperser can select which honest holders contribute to a certifying quorum. It reports attacks on R10 and RaptorQ in that setting and empirical tests under specific parameters. The key distinction is between random erasures and adversarial selection of a poorly decodable subset. The full proof and experiments were not inspected in this revision; WATCH for precise bounds, not a blanket vulnerability statement about deployed systems or all fountain codes.

The conceptual issue can be illustrated without assuming the paper's attack. Over GF(2), take a two-symbol message (a,b), and store the symbols (a,a,b,a+b) at four different indices. A receipt from two distinct indices is not sufficient for recovery if both contain a. The selected rows have rank one rather than two. A code can be effective on average yet fail under adversarial fragment selection. The toy code is not RaptorQ. It demonstrates why the generalized union condition in §4 is sufficient only when the code has the assumed any-K recovery property. An actual implementation should either use that property or prove the corresponding stronger conditional rank/recovery guarantee.

For Zenon, this is a reason to begin with a clearly specified MDS baseline, compare faster alternatives under adversarial erasure patterns, and require a codeword validity rule that is compatible with user finality. It is not a reason to declare every other code unusable. Encoding throughput under uniform random failures is not a substitute for the security proof.

## 8. Dissemination: push, pull, and the cost of who serves whom

A payload can arrive by eager push, on-demand pull, or a mix. Push can reduce retrieval latency because data is already present; pull avoids sending unneeded data. A Byzantine producer can create missing-parent or missing-payload requests that concentrate load on honest peers. Paper 02's context-miss amplification is a control-plane instance of the same problem. A DA design can move costs from normal operation into the tail of request latency and egress.

Starfish (ePrint 2025/567, November 3, 2026 revision) [15] is particularly relevant here. Its primary abstract describes a push pacemaker for partially synchronous uncertified DAG BFT, distributing headers and RS fragments separately and building availability evidence through the graph. Its authors claim improved worst-case payload communication at the cost of an additional round of latency. The revised full text was not accessible in this turn; retain the earlier Paper 02 WATCH classification for mechanism details and do not assume the liveness proof transfers to Momentum-Mahi or asynchronous consensus. Test the identified architectural direction as a separate push/fragment branch with explicit payload and metadata accounting.

### 8.1 A normalized payload floor

Use the locked reference workload: 345 B per account block (classical), two blocks per completed payment, transport factor h=1.15. In a sustained, successful 2,000-payments/s test, the raw logical payload is 1,380,000 B/s. A full executor must receive at least one copy or an equivalent reconstructable representation, absent a separately established compression scheme. This illustrative raw payload is 11.04 Mbps and the framed one-copy rate is 12.696 Mbps. Real transaction sizes and compressibility must be measured, not assumed to equal the model.

| Completed payments/s | Blocks/s | One raw stream (Mbps) | One framed stream (Mbps) | Raw data/day (GB) |
|---:|---:|---:|---:|---:|
| 250 | 500 | 1.380 | 1.587 | 14.904 |
| 1,000 | 2,000 | 5.520 | 6.348 | 59.616 |
| 2,000 | 4,000 | 11.040 | 12.696 | 119.232 |

A 25 Mbps residential uplink has 12.304 Mbps remaining after one framed outgoing stream. Two copies require 25.392 Mbps, exceeding the entire link before metadata. At the 15 Mbps control allowance, even a single copy cannot fit. Control, payload, repair and user-proof traffic are within the same total envelope. The reference is not a promise that control consumes exactly 15 Mbps.

### 8.2 Network-wide accounting, not just per-Pillar accounting

Assume 400 independent full executors, all receiving one framed equivalent stream, and ignore intra-worker replication for the moment. Their combined inbound payload boundary is 400*12.696=5,078.4 Mbps (5.0784 Gbps). If one of those nodes already holds the complete data at the relevant starting boundary, direct delivery to the remaining 399 would require 5,065.704 Mbps at its uplink. If 100 workers divide total serving evenly and send all copies to 400 separate executors, the average outgoing delivery is 50.784 Mbps per worker, before ingestion, coding, repairs, redundant routing and bursts. This is a conditional accounting example, not a prescribed Sentinel count or proof that workers share load uniformly. A tree can distribute the relay burden but does not erase receiver demand; intermediate sends are counted at each relay. Native payment validation remains an independent requirement for every full validator. External rollup execution and native execution must have separate capacity reports.

```mermaid
flowchart LR
    U[Users] --> W[Worker ingestion and custody]
    W --> P1[Pillar 1: full execution]
    W --> P2[Pillar 2: full execution]
    W --> PN[Pillar N: full execution]
    P1 --> Q[Agreed executed state]
    P2 --> Q
    PN --> Q
    W --> R[Recovery and archive tier]
```

A load-balancing design should report the worst node, worst failure domain and short windows in addition to means. Worker count cannot be chosen from mean egress alone. A single missing high-fanout relay, a skewed batch distribution, and a targeted request storm may all create conditions under which a normal average says little about the saturated links. Account for incoming and outgoing traffic separately and use the same framing convention across candidates.

### 8.3 Coding traffic and small-batch proofs

At 2,000 payments/s with four hypothetical batch intervals per second, one aggregate batch is 345,000 B raw. This is an aggregate workload interval, not an assertion that every author emits such a batch. Splitting that workload among 100 producers yields a mean 3,450 B per producer if exactly balanced; such small objects may be a poor fit for per-fragment proofs. For a single 345,000 B object and an illustrative (34,100) code, a byte-rounded fragment is ceil(345000/34)=10,148 B; actual field-symbol alignment can add padding. A 32 B hash binary Merkle path in a 128-leaf padded tree costs 224 B, before index, header and signatures. Sending one coded fragment plus path to each of 100 holders gives 1,037,200 raw bytes per batch; four per second, framed, costs 38.16896 Mbps at the distributor if it sends all 100 copies. With a (67,200) scheme, byte-rounded fragment size is 5,150 B; a 256-leaf tree has 256 B paths. Sending 200 individually authenticated fragments gives 1,081,200 B/batch and 39.78816 Mbps at the distributor. A shared multiproof for two fragments to the same holder may reduce this latter overhead; measure both approaches. These are symmetric per-fragment path illustrations, not AVID protocol message totals. In the 3,450 B per-producer case the (34,100) per-fragment size is only 102 B, so the 224 B path can dominate. Batching may improve efficiency at a cost in admission delay, buffering and proof latency. Test a range of batch sizes rather than optimize for one large batch.

## 9. Retention, repair and the physical limit of history

At the stretch workload, raw native account-block data alone grows by 43.51968 decimal TB/year at continuous target load. A dedicated 1 TB disk holds approximately 8.39 days of that raw stream if nothing else uses the disk. RFC-00's active-storage cap includes state, indexes, WAL, temporary space, retained proofs and maintenance, so this is an absolute optimistic upper bound, not a recommended retention period. A full native validator's write budget of 150 TB/year leaves a conditional raw-to-host-write amplification budget of about 3.45 if all writes are attributable to that payload and other writes are zero. Host writes and NAND writes differ; idle maintenance, compaction and proof stores consume this budget too. Coding and pruning do not automatically reduce write endurance: data may first be written at higher redundancy then discarded. An elastic scheme that halves retained bytes may still write the full initial amount.

| Tier | What it must guarantee | What can be separately optimized |
|---|---|---|
| In-flight batches | Retrieve every batch whose certified persistence is promised | Credits, bounded queues, alternative service routes |
| Recent executed history | Recovery, proofs, epoch handoff and reconciliation under policy | Retention and repair windows |
| Authenticated snapshots | Complete usable state, membership and finality trust chain | Chunking, incremental repair, independent acquisition |
| Historical archive | Declared access to pruned historical objects | Archive economics, redundant providers, verifiable audits |

A timestamp, elapsed retention period, or consensus GC watermark alone cannot authorize deletion if a required object has no recoverable successor. The credit lifecycle of RFC-02/03 is a compatibility boundary: track reservation, live custody and release independently of ordering. If the backlog is unbounded during an asynchronous stall, finite storage cannot promise acceptance of unlimited new certified objects. For data whose persistence has already been promised, release must preserve that promise. Rate-limiting user data does not stop control-vertex inflation from Paper 04.

### 9.1 A repair budget example

For a 100 GB set of correctly encoded data distributed over equal holders, suppose a failed holder retained 1 GB of unique fragments and each complete object reconstruction consumes total input D bytes. The repair scheme's download cost depends on which objects were affected, code locality and reuse, not merely the 1 GB of lost storage. For a simplified concrete 345,000 B batch, a naive single-fragment repair by decoding the entire payload can read at least 345,000 B of useful symbol data and writes one 10,148 B fragment in the (34,100) case. That useful-read-to-replacement ratio is about 34; a local repair code might lower it but has its own redundancy/distance parameters. This is an illustrative algorithm, not a universal lower bound for all repair schemes. Simultaneous repairs, failed decodes, authentication paths and network traffic must be charged at all senders. A repair operation is a bounded service with admission, prioritization and backpressure, not free background activity.

At 25 Mbps physical uplink, sending one decimal GB requires at least 320 seconds on an otherwise idle link (368 seconds with the illustrative framing multiplier); at 5 Mbps residual capacity the corresponding framed serialization is 1,840 seconds. A 100 Mbps ingress link transfers at most 22.5 GB in 30 minutes before overhead and verification. Recovery must not silently consume all of the consensus bandwidth or outrun retention. The relevant metric is time to restore sufficient redundancy while servicing live traffic, not raw decoder throughput.

### 9.2 Churn and recovery ordering

Before a new epoch activates, authenticate new membership and parameters, explicitly list live commitments and their required retention, deliver or reconstruct shares for the receiving cohort, and verify durable custody evidence. A release rule must cover all outstanding commitments; insufficient overlap between old and new membership is not automatically fatal if a correct handoff exists, but overlap alone does not prove delivery. An old receipt proves a past event, not present possession. Model delayed old messages, simultaneous departures, loss of retired keys, and replacement operators. This composes with Paper 04's committee and key transition obligations and Paper 03's persistent finality. A failure to hand off can require delaying activation, restricting new admission or using a proved alternative recovery path. A snapshot from a trusted archival service alone does not establish independently verifiable canonical history; RFC-05 governs the recovery trust base.

## 10. Sentinel economics and independence

There is a crucial distinction between using Sentinels as optional accelerators, required relay infrastructure, and required security-bearing custodians. If independent Pillars can retrieve directly and keep consensus live when Sentinels disappear, the dependency is different from a system in which all native transactions require a separately bonded availability quorum. A fallback that only works at a lower load may be acceptable if its capacity, security and client behavior are explicit. Do not equate an optional route with guaranteed inclusion; censorship tests must exercise a bounded bypass under selective exclusion.

| Model | Engineering advantage | Main cost or risk |
|---|---|---|
| Full Pillar replication | Fewer distinct role assumptions | Residential uplink and history burden |
| Colocated workers | Operational simplicity and common administration | Correlated outages and competition for CPU/egress |
| External Sentinel workers | Separate bulk load from voting | Availability dependency and service economics |
| Sentinel-coded custody | Reduced per-holder retained data | Encoding verification, quorum mapping, repair and custody churn |
| Global archive layer | Removes mandatory perpetual local history | Historical access and checkpoint trust assumptions |
| Light-client sampling | Less data for availability checks | Collective retrieval premises; no replacement for full execution |

Paying a participant does not prove service, and slashing a participant does not restore lost data. Proofs of possession or retrievability address specified auditing games; practical decentralized archival requires resistance to correlated copies, operators sharing infrastructure and dishonest claims of independent replicas. The ITCS 2026 paper *Decentralized Data Archival: New Definitions and Constructions* [16] explicitly motivates this separate problem for an incrementally growing dataset. The abstract and proceedings record are WATCH; do not infer that its construction is ready for the Sentinel contract. Permissionless VID for Bitcoin rollups [17] likewise supplies a separate security problem rather than simply replacing a fixed committee with arbitrary pseudonyms. The underlying membership, participation, bond and availability assumptions must be compared to Zenon's own; RFC-02's economic models are not observations of future revenues.

**Quantitative economic boundary (RFC-02 §9.2).** Under the conditional homogeneous-operator model, monthly per-Sentinel profit is $\pi(N_s)=(E_{pool}-c_{TB}D_{agg})/N_s-C_{base}$, where $E_{pool}$ is total monthly emissions valued in USD, $D_{agg}$ is total monthly Sentinel delivery and dispersal in TB, $c_{TB}$ is marginal USD/TB and $C_{base}>0$ is fixed monthly cost per operator. If $E_{pool}>c_{TB}D_{agg}$, the zero-profit count is $(E_{pool}-c_{TB}D_{agg})/C_{base}$, which still needs to exceed the fault-tolerance minimum. If $E_{pool}<c_{TB}D_{agg}$, fewer operators make the loss per remaining operator larger at fixed demand; at equality every operator loses its fixed cost, independently of count. Thus $E_{pool}\le c_{TB}D_{agg}$ admits no positive-count break-even under these assumptions. This is an attrition risk, not a proved dynamic equilibrium or forecast of Zenon rewards. Heterogeneous tariffs, demand throttling, redundancy, collateral and entry/exit dynamics must be measured.

**Quantitative degraded-mode boundary (RFC-02 §7.3).** At only 25 completed payments/s, 50 account blocks/s × 345 B × 8 × 1.15 gives 0.1587 Mbps per full outgoing copy. A single origin delivering directly to 99, 199 or 399 peers requires 15.71, 31.58 or 63.32 Mbps respectively, before other traffic. The 200- and 400-Pillar scenarios exceed the 25 Mbps uplink even at this reduced rate. Distributed origin and bounded-fanout forwarding may reduce the peak at one source but require a separate proof of delivery, independence and bounded recovery. Honest Pillar stake alone is not a degraded-mode dissemination guarantee. Recovery must preserve already ordered obligations; it cannot skip unavailable committed data to restore throughput.

The operating report for each branch should include: number of independent operators, capacity per operator, traffic distribution including tails, hardware and recurring uplink/storage costs, service redundancy and repair reserves, collateral exposure separately from recurring expense, and loss of capacity when participants leave. A design that enables 400 low-cost Pillars but requires one dominant payload provider is not necessarily an improvement in economic decentralization. Conversely, a provisioned independent Sentinel population may be a defensible trade-off when its capacity and censorship alternatives are established. Both directions deserve a fair experiment.

## 11. Reconciling Momentum-Mahi without conflating layers

The pinned v4 Sentinel specification and Virtual Momentum projection [4] motivate four concrete integration tests.

**A. Custody evidence.** The stake/count counterexample in §4.1 shows an insufficient inference in the literal spec. Establish a provable fragment mapping and fault model before adopting the Phase C coded mode. This does not establish a deployed exploit. Test distributions in RFC-00, not only equal weights.

**B. Colocated mode.** A producer holding a full batch and broadcasting its vertex alongside payload does not establish that all quorum children hold retrievable complete payload unless the acceptance and retention predicates require it. The proposed lazy-fetch path needs evidence of actual custody and a bounded service rule. Specify which statement a voting vertex makes and whether honest children verify the referenced data before endorsing it. A hash may be accepted before execution only if the promise being made is correspondingly restricted.

**C. Binding of inline summaries to the data.** The proposed fast path votes over account-block summaries, while actual execution consumes retrieved blocks. A batch certificate must bind the exact ordered or canonically encoded summaries to the reconstructed blocks, including account, height, hash, flags and dependency fields. A valid root and correct encoding alone do not demonstrate that an inline summary was derived from those bytes. Construct a negative test with a mismatched summary and validly encoded batch; the protocol must not promise a fast-path effect that the full executor cannot realize. This is a verification obligation, not an assertion that the implementation omits such a check.

**D. Cross-layer release.** A DAG anchor can be decided while its data or dependent blocks are unavailable to a slow validator. A GC rule cannot free all evidence required by that validator without a recoverable alternative. The conditional projection conflict and epoch finality distinction of Paper 03 remain independent blockers. A better code cannot fix invalid state selection. A valid projection cannot retrieve a missing batch. A common coin cannot guarantee repair of data whose holders have permanently disappeared.

The proposed worker layer might be very valuable; the proper conclusion is to compare a colocated baseline, external replicated workers and coded independent custody under matched finality and recovery predicates. It is not to assume that the most novel scheme is the correct choice.

## 12. Literature map and candidate trade-offs

| Research or engineering approach | Evidence in this paper | Main opportunity | Primary question before Zenon integration |
|---|---|---|---|
| Narwhal / Autobahn | BASELINE Papers 01–02 | Separate data delivery from agreement | Full executor demand and exact receipt semantics |
| AVID-M / DispersedLedger | BASELINE, NSDI 2022 record | Asynchronous coded delivery | Invalid-codeword outcome, execution backlog |
| eAVID v2 | BASELINE RFC-02; preprint | Elastic post-dispersal storage | Safe discard, peak writes, dynamic operators |
| Low-complexity AVID | PRIMARY selected passages, SPAA 2026 | Efficient restoration and dispersal | Recovery accounting and exact completion predicate |
| PeerDAS | SPEC EIP-7594 | Operational sampled blob availability | Native execution mismatch, classical KZG |
| ZODA | BASELINE RFC-02, ePrint 2025 | Transparent encoding proof | Lifetime soundness and small-batch profiling |
| DEEP-FRIDA | PRIMARY mechanism discussion, May 2026 | Commitment/proof efficiency | Sampling costs and parameters |
| FoldDAS | PRIMARY §§5–7, Nov 28 2026 | Compact commitments and serving storage | More sampling communication, field/code instantiation |
| Locally testable collective DAS | PRIMARY theorem/model, Nov 29 2026 preprint | Fast encoding and collective extraction | Sufficient honest samplers, transcript availability, actual constants |
| Starfish revised | WATCH primary abstract | Push-coded dissemination | Partially synchronous proof and exact payload/metadata accounting |
| Plotkin attacks revised | WATCH primary abstract, Nov 12 2026 | Adversarial erasure failure analysis | Exact code and adversary assumptions |
| DAS with Repair | WATCH | Local repair economics | Concrete repair proof and parameter comparisons |
| Walrus | WATCH author/whitepaper records | Long-lived coded storage and migration | Actual current version and retention/repair semantics |
| Permissionless VID / iDDA | WATCH peer-reviewed records | Dynamic and permissionless participation | Proof assumptions, operator/Sybil model and economics |
| Coded distributed arrays / Aurelia / eDAS | WATCH metadata | Alternative coding, synchronization, confidentiality | Full texts and direct relevance to native ledger |

Additional research to examine before narrowing the shortlist includes *Efficient Data Availability Sampling via Coded Distributed Arrays* (June 2026), *Aurelia: Dynamic asynchronous BFT with bandwidth-efficient bootstrapping* (April 2026), and *eDAS: Extending Data Availability Sampling with Privacy and Compliance*. These are discovery entries, not rankings. The main branches are not mutually exclusive; combining them requires proof of the shared interface. The comparison does not certify which mechanism has the lowest latency, lowest compute, or strongest security on Pi hardware.

## 13. Cryptographic horizons

Horizon C allows classical commitments and signatures as transitional candidates with explicit trust assumptions. Horizon Q requires a separate end-to-end adversary and parameter evaluation. Hash-based coding proofs do not repair classical user authentication, BLS quorum signatures, classical DKG/common coins, or historical proof roots. A post-quantum signature substitution can materially change payload and custody receipt sizes. The 345 B reference workload is classical; RFC-00 gives a separate witness-size stress case. At 4,000 blocks/s, 3,309 B signatures alone imply 105.888 Mbps raw ingress (121.7712 Mbps framed) before other bytes, exceeding the 100 Mbps reference. RFC-02 §8.3 accounts for the full reference block with only the 64 B classical signature replaced (no public-key expansion): ML-DSA-65 gives 3,590 B/block, or 114.88 Mbps raw / 132.112 Mbps framed at 4,000 blocks/s; ML-DSA-44 gives 2,701 B/block, or 86.432 Mbps raw / 99.3968 Mbps framed. Even the latter leaves only 0.6032 Mbps of the 100 Mbps ingress envelope before control, proof and other traffic. Neither is an end-to-end PQ benchmark. The appropriate response is a separately measured Q workload and research into proof aggregation or alternative authorization, not silent relaxation of the hardware target. Transparent proof constructions require quantum-specific analysis of hash queries and soundness as well as wire measurements. Verify both publisher and verifier costs and preserve historical trust boundaries during migration.

## 14. Falsifiable experimental charter

Use the physical Pi 5 reference in RFC-00: four Cortex-A76 cores, 8 GB RAM, NVMe, peak RSS <=6.5 decimal GB, active storage <=1 TB including transient space, <=150 TB host writes/year under stated continuous workload, <=15 Mbps control each direction within 100 Mbps ingress and 25 Mbps egress total, power <=12 W DC / <=15 W AC 24-hour mean, and the specified peak DC target. Use 250/1,000/2,000 successfully completed Send+Receive payments/s; include invalid, duplicate, dependency-limited and censored submissions. Measure client end-to-end finality including admission, DA wait, retrieval, execution and proof notification. Use 100–250 ms WAN RTT, actual asymmetric bandwidth, fault and skew regimes from RFC-00 including 20% adversarial stake sensitivity and 10% churn. At N>=50 include at least three instrumented physical Pi voters per the hybrid testbed; virtual CPUs do not establish hardware compliance. Separate Horizon C and Q. Publish manifests, exact code versions, source parameters, seeds, actual traffic and per-role costs. These are proposed experiments, not results.

| Gate | Test | Required evidence |
|---|---|---|
| A01 — Semantics | Malformed committed data, bad codewords, mismatched summary, valid encoding of invalid transaction | No unproved execution or availability promise; specified handling of invalid outcomes |
| A02 — Distinct fragments | Enumerate small weighted/skewed committees, duplicate indices, correlated operators | Every admissible fault set preserves required decodability; no count-from-weight shortcut |
| A03 — Custody modes | Full replication, colocated worker, external replicated and coded custody with matched fault guarantees | Verified receipt semantics and comparable total traffic, latency and independent execution |
| A04 — Withholding | Selective serving and adaptive requests, Byzantine coder and honest decoder loss | Reconstruction/availability guarantee under stated adversary; bounded request costs |
| A05 — Elastic prune | Pessimistic dispersal, partial/full responder sets, delayed receipts, losses during prune | Release preserves invariant, measure peak bytes, writes, repair, correctness |
| A06 — Code choice | MDS baseline versus alternative codes, worst admissible erasure subsets, malformed commitments | Exact decoding conditions, lifetime soundness and CPU/memory/byte costs; no random-erasure substitution |
| A07 — DAS | Transparent vs classical commitments, multiple object and proof batch sizes, selective replies, insufficient samplers | Actual security parameters and collective recovery, separately measured verifier and server burden |
| A08 — Network | Balanced/unbalanced workers, fanout, push/pull, relay failures, client-proof and repair traffic | Physical caps, 1s/60s windows, load tails, no hidden traffic or proof overhead |
| A09 — Churn | 10% old/new turnover, delayed old-epoch commitments, simultaneous storage failures | Authenticated handoff before release, no lost persistent commitments, measurable interruption |
| A10 — Stall and GC | Advancing control DAG with zero user load; sustained admission above execution | Bounded storage/queues and safe progress/recovery, no deletion of promised data |
| A11 — Archive and sync | Cold bootstrap, moving tip, unavailable archive, conflicting snapshots, repair alongside live service | Complete authenticated state under explicit trust assumptions; report actual duration, no silent fixture shrinkage |
| A12 — Economics and Q | Independent provider attrition, low-volume fallback, classical/PQ proof and witness accounting | Documented service costs, fault tolerance, realistic sustainable throughput; no conflation of horizons |

## 15. Handoff to Architectural Convergence

Paper 06 must compare complete stacks, not create a catalog of favored components. It must state the control-plane topology, timing and fault model, transaction finality promise, data dissemination and proof scheme, custody and repair policy, membership transition, state trust and economic envelope for each candidate. It must compare incompatible assumptions directly. A sparse graph with efficient coding is not automatically better than compact dense consensus with full replication. An adaptive asynchronous hybrid with a classical threshold coin is not automatically a post-quantum system. A highly efficient sampler is not a full node. A worker role is not equivalent to an independent voting role.

The key unresolved questions are whether compact dense or sparse consensus best survives actual traffic and churn; whether fast-path certification can be made persistent and executable; whether hybrid asynchronous progress is affordable and provable; whether Sentinel custody can remain recoverable and censorship-resistant; and whether the whole stack fits the same physical and economic reference. Those are measurable and falsifiable. The answer may favor different configurations at different capacity targets, or no available candidate. The research series is intended to enable that conclusion rather than prejudge it.

## References and evidence record

[1] Cachin and Tessaro, *Asynchronous Verifiable Information Dispersal*, DISC 2005. BASELINE RFC-02 and subsequent AVID literature; foundational, not a fresh proof audit.

[2] Yang et al., *DispersedLedger: High-Throughput Byzantine Consensus on Variable Bandwidth Networks*, NSDI 2022, https://www.usenix.org/conference/nsdi22/presentation/yang ; https://arxiv.org/abs/2110.04371 . BASELINE RFC-02; venue record inspected.

[3] *EIP-7594: PeerDAS — Peer Data Availability Sampling*, https://eips.ethereum.org/EIPS/eip-7594 ; https://ethereum.org/roadmap/fusaka/peerdas/ . SPEC / engineering documentation, not an L1 native-execution benchmark.

[4] DeeZ / 0x3639, *Zenon Consensus Upgrade*, pinned commit `e59730ae0a59ae3c62cc815de264ca5cb67e3ddd`, associated tree `d27c7c89bf0ca1771088f7d7dc481b408a11f3e4`, https://github.com/0x3639/zenon-consensus-upgrade/blob/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd/website/docs/specification/sentinel-workers-and-routing.md and `virtual-momentum-projection.md` in the same directory. SPEC; previously inspected, exact commit identity verified in Papers 01–02. RFC-05 citation erratum retained.

[5] Kerur, Malkhi and Reiter, *eAVID: Asynchronous Verifiable Information Dispersal with Post-Dissemination Pruning*, https://arxiv.org/abs/2608.15469v2 (Oct 8, 2026 revision). BASELINE RFC-02; primary metadata and abstract corroborated; full versioned text inaccessible this turn. eAID, the crash-fault precursor, DISC 2026, https://doi.org/10.4230/LIPIcs.DISC.2026.16 ; do not equate crash and Byzantine bounds.

[6] Locher and Pignolet, *Asynchronous Verifiable Information Dispersal with Low Space and Communication Complexity*, SPAA 2026, https://doi.org/10.1145/3816782.3819202 ; https://arxiv.org/abs/2608.24636 . PRIMARY selected mechanism and availability passages from v2 HTML mirror; direct versioned HTML unavailable. Theorem-level audit outstanding.

[7] Boneh, Neu, Nikolaenko and Partap, *Data Availability Sampling with Repair*, https://eprint.iacr.org/2025/1414 . WATCH record and limited abstract; exact revision and full proof pending.

[8] *Walrus: An Efficient Decentralized Storage Network*, https://lefkok.github.io/publications/walrus/ . WATCH author publication record and whitepaper abstract; no independently verified current protocol manifest.

[9] Hall-Andersen, Simkin and Wagner, *Foundations of Data Availability Sampling*, https://eprint.iacr.org/2023/1079 ; and later FRIDA work, referenced by [11,12]. BASELINE foundational interface; exact constructions and proofs not re-audited.

[10] Evans, Mohnblatt and Angeris, *ZODA: Zero-Overhead Data Availability*, https://eprint.iacr.org/2025/034 . BASELINE RFC-02, primary abstract corroborated. Full theorem audit outstanding.

[11] Huang et al., *FoldDAS: Field-agnostic data availability sampling for blockchain networks*, Peer-to-Peer Networking and Applications, online November 28, 2026 (volume assigned 2027), https://doi.org/10.1007/s12083-026-02315-6 . PRIMARY mechanism, security and §7 parameter/cost passages; analytical evaluation not Pi measurement.

[12] *Deep-frida: transparent data availability sampling with smaller size*, Cybersecurity, online May 6, 2026, https://doi.org/10.1186/s42400-026-00564-9 . PRIMARY related work and construction/contribution discussion; proof and evaluation not independently reproduced.

[13] *Fast-Encodable Locally Testable Codes for Collective Data Availability Sampling*, November 29, 2026, https://arxiv.org/abs/2611.39309v1 ; https://arxiv.org/html/2611.39309v1 . PRIMARY Theorem 1.1 and collective model/interface passages; preprint, no implementation claim.

[14] Shoup, *Plotkin Attacks! On the (Mis)use of Raptor Codes in Asynchronous Verifiable Information Dispersal*, https://eprint.iacr.org/2026/2338 ; https://opencryptology.org/2026/2338 . WATCH primary abstract and Nov 12 revised version record; proof, parameter bounds and experiments pending full inspection.

[15] Polyanskii, Mueller and Vorobyev, *Making Uncertified DAG BFT Provably Live with Linear Payload and Quadratic Metadata Communication* (Starfish), https://eprint.iacr.org/2025/567 , Nov 3, 2026 update. WATCH primary abstract; no new full revised-text inspection.

[16] Shi, Silver and Mu, *Decentralized Data Archival: New Definitions and Constructions*, ITCS 2026, https://doi.org/10.4230/LIPIcs.ITCS.2026.116 . WATCH proceedings record.

[17] Fisch, Lazzaretti, Liu and Yang, *Permissionless Verifiable Information Dispersal (Data Availability for Bitcoin Rollups)*, IEEE S&P 2025, https://doi.org/10.1109/SP61157.2025.00248 . WATCH publication record; BASELINE RFC-02 for VID-ST.

[18] *Efficient Data Availability Sampling via Coded Distributed Arrays*, https://arxiv.org/abs/2606.16200 (Jun 15, 2026); *Aurelia: Dynamic asynchronous BFT with bandwidth-efficient bootstrapping*, https://doi.org/10.1016/j.hcc.2026.100397 (Apr 13, 2026); *eDAS: Extending Data Availability Sampling with Privacy and Compliance*, https://cic.iacr.org/p/3/2/8/ . WATCH metadata/abstract; not ranked.

[19] *Architectural Renaissance* RFC-00–05 v1.0 and Frontier Papers 01–04 v1.0, Zenon Developer Commons. Local locked versions. In particular, RFC-02 §§4–8, RFC-03 bounded credits, RFC-04 execution and RFC-05 snapshot trust; no change to locked texts.

## Appendix A — Reproducible analytical scenarios

Python 3, standard library only. These models test simple arithmetic, small-set invariants and illustrative probability bounds. They do not implement a full VID protocol, prove real code soundness, or benchmark a network.

```python
from math import comb, ceil, log2, log, isclose
from itertools import combinations

h = 1.15
B = 345
sec_year = 365*86400
for payments in (250,1000,2000):
    r = 2*payments*B
    print('payload', payments, r*8/1e6, h*r*8/1e6, r*86400/1e9)
r = 4000*B
raw = r*8/1e6
wire = h*raw
annual = r*sec_year/1e12
print('annual TB', annual, '1 TB days', 1e12/r/86400, 'host write ratio', 150/annual)
assert isclose(wire,12.696)
assert isclose(annual,43.51968)
assert 2*wire>25
print('receiver total Mbps',400*wire,'single direct fanout',399*wire,'100 worker mean',400*wire/100)

# Equal-weight raw expansion and worst-case recoverable cardinality.
N,F,q = 100,33,67
print('expansion', N/(q-F), 2*N/q, N/q)
assert 2*(q-F)>=q and N-F>=q and q-F<q

# A weighted quorum with insufficient unique fragments.
weights = (70,10,10,10)
W=sum(weights); fault=(W-1)//3; quorum=W-fault
assert weights[0]>=quorum and sum(weights[1:])<=fault
assert len({0})<2

# Enumerate the general distinct-index condition on a small set.
def min_union(assign, fault_sets):
    return min(len(set().union(*(set(s) for i,s in enumerate(assign) if i not in bad))) for bad in fault_sets)
small_faults=[set(x) for x in combinations(range(4),1)]
assert min_union([(0,),(1,),(2,),(3,)],small_faults)==3
assert min_union([(0,),(0,),(1,),(1,)],small_faults)==2

# Merkle tree padding, ideal raw byte rounding (not field alignment).
for n,k in [(100,34),(200,67)]:
    f=ceil(345000/k)
    path=32*ceil(log2(n))
    sent=n*(f+path)
    print('coded',n,k,f,path,sent,sent*4*8*h/1e6)
assert ceil(345000/34)==10148
assert ceil(345000/67)==5150
assert isclose(100*(10148+224)*4*8*h/1e6,38.16896)
assert isclose(200*(5150+256)*4*8*h/1e6,39.78816)
assert ceil(3450/34)==102

# Fixed withholding only; invalid for adaptive selective response without further proof.
def miss(M,missing,s):
    return comb(M-missing,s)/comb(M,s) if s<=M-missing else 0
for s in (5,10,20):
    assert miss(100,67,s)<=0.33**s
assert ceil(log(2**-40)/log(.75))==97
for rate in (4,100):
    T=rate*sec_year*10
    print('lifetime events',T,'bits',ceil(64+log2(T)))
assert ceil(64+log2(4*sec_year*10))==95
assert ceil(64+log2(100*sec_year*10))==99

# Conditional repair and bootstrap serialization.
assert isclose(1e9*8/25e6,320)
assert isclose(1e9*8*h/5e6,1840)
assert isclose(100e6/8*1800/1e9,22.5)
assert isclose(4000*3309*8*h/1e6,121.7712)
# RFC-02 degraded direct fanout and full-block Q sensitivity.
per_copy = 25*2*345*8*h/1e6
assert isclose(per_copy, 0.1587)
assert [round(per_copy*(n-1),2) for n in (100,200,400)] == [15.71,31.58,63.32]
for sig, block, raw_q, framed_q in [(3309,3590,114.88,132.112),(2420,2701,86.432,99.3968)]:
    assert 345-64+sig == block
    assert isclose(4000*block*8/1e6,raw_q)
    assert isclose(4000*block*8*h/1e6,framed_q)
# Homogeneous constant-demand model: strict deficit vs equality.
profit = lambda n,e,c,d,b: (e-c*d)/n-b
assert profit(10,80,1,100,5)<profit(20,80,1,100,5)
assert profit(10,100,1,100,5)==profit(20,100,1,100,5)==-5
print('analytical checks passed')
```

## Appendix B — Independent hostile-review charter

Review the research for substantive errors, not conformity to a preferred design. In particular, challenge the equal-weight versus weighted custody distinction and the conditions under which the distinct-index invariant suffices; verify all arithmetic and symmetry of modeling assumptions; challenge the difference between a failed coding outcome and a persistent availability promise; inspect eAVID's actual pruning and completion predicates against the RFC-02 baseline; check the November 2026 literature against exact versions and evidence labels; expose any confusion between sampling, actual collective recovery, and independent native execution; audit the pinned Momentum-Mahi obligations without promoting a local inference failure to a reachable implementation exploit; test whether the physical and economic charter charges all roles including repair, proof serving, epoch migration and archival traffic. Identify any new proof obligation rather than assume individually sound primitives compose. WATCH entries must stay unranked until primary-text review.

**Disposition:** The supplied independent review of v0.1 returned ACCEPT WITH MINOR REVISIONS, conditional on M1 and M2, with no further review cycle required. The accepted technical content is retained; the following changes satisfy the conditional promotion.

| Finding | Resolution |
|---|---|
| M1 | §10 adds RFC-02's conditional attrition boundary and degraded direct-fanout uplink limit, including the equality case and topology caveat. |
| M2 | §13 adds full-block ML-DSA-44/65 raw and framed bandwidth, with excluded public-key growth stated. Appendix A checks both calculations. |
| N1 | Optional benchmark observation deferred: the current pass did not recover Shoup's primary abstract independently; the prior WATCH warning remains intact. |

**Publication status:** v1.0, promoted under the supplied reviewer's conditions. The appendix is an analytical reproduction model, not physical validation. No independent theorem checks or protocol deployment are claimed. All previously accepted publications and repository contents are unchanged.
