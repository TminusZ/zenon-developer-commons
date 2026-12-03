# Dense vs. Sparse

## The cost of collective agreement

**Frontier · DAG Engineering · Paper 02 of 06**  
**Author:** TminusZ · Zenon Developer Commons  
**Version:** v1.0 — accepted research baseline (independent hostile review cleared v0.2)  
**Date:** December 3, 2026  
**Prerequisite:** *The Evolution of the DAG*, v1.0  
**Status:** Accepted for publication following independent hostile review; non-normative; no protocol selection, production guarantee or implementation authorization.

---

## Abstract

The first paper established the distinction between Zenon's transaction block-lattice and its intended consensus Meta-DAG. This paper asks how much authenticated information a consensus network must communicate to make agreement possible, and where that information should reside. Dense quorum ancestry, compressed dense ancestry, sampled ancestry, leader-concentrated ancestry, cryptographic certificates and independent lanes with agreed cuts represent materially different answers. None can be ranked merely by counting edges, quoting consensus throughput, or invoking the original roadmap. We compare their mechanisms, safety assumptions, information placement, recovery obligations and performance under a common residential-node resource envelope. The analysis includes reproducible arithmetic, counterexamples, explicit limits of the evidence and an experimental charter. The principal conclusion is conditional: fewer edges may reduce steady-state traffic, but can relocate rather than eliminate evidence, computation, latency or infrastructure costs. Conversely, compact dense encoding can preserve logical quorum ancestry at surprisingly low wire cost, provided exact parent identity and availability are maintained. The choice for Zenon must be made at the level of a complete validated ledger, not an isolated consensus benchmark.

## 1. The question left by Paper 01

A dense graph is not synonymous with an inefficient graph. A sparse graph is not synonymous with a decentralized one. These are properties of a representation and an operating protocol; their consequences must be derived rather than assumed.

Paper 01 established a controlled counterexample to the simple claim that dense ancestry must be prohibitively expensive: with 400 authors and four rounds per second, transmitting 267 separate 32-byte parent hashes gives about 109.09 Mbps of parent fields per receiving validator, whereas a bitmap with an authenticated mapping digest gives about 1.05 Mbps before context recovery. Neither number includes the complete protocol. The former is a particular explicit encoding; the latter is a conditional compression design, not an implemented or proven Zenon codec. The same paper showed why a designated sparse leader's fanout can exceed a residential uplink even when committee-average traffic is small.

The research question is therefore:

> Under equivalent fault, network, workload, finality and verification assumptions, which placement and representation of consensus evidence achieves agreement and recoverability with the lowest sustainable resource burden, and does it preserve the semantics needed by Zenon's transaction ledger?

A satisfactory answer must be capable of favoring dense, sparse, certificate-assisted or lane/cut systems. It may also find that no candidate meets all targets, or that different configurations suit different committee sizes. It must not infer a winner from historical chronology.

The 2023 Narwhal/Tusk recommendation is historical context from Paper 01. Its engineering significance is the separation of reliable dissemination, agreement and coordinated pruning, not a documented preference for a particular edge count. Modern alternatives should be asked to deliver those useful properties under their stated models; they need not imitate the original implementation.

## 2. What an edge actually means

A vertex is an authenticated proposal or event, not necessarily a user transaction. In a structured graph each validator may author one vertex per logical round. A reference can express knowledge of an earlier vertex, an explicit protocol vote, a causal dependency, or an obligation to retrieve and validate history. Those meanings are protocol-defined: a hash link alone is not a vote, a validity proof or proof that another node retains the data.

Consider a four-validator system with at most one Byzantine validator. Honest participants A, B and C need a quorum of three. Suppose that a later vertex X references A1, B1 and C1. A verifier that has the referenced objects knows which three particular observations X binds to. If Y references B1, C1 and D1, the sets overlap in B1 and C1. At least one overlapping author must be honest. If the protocol's voting rule prevents honest authors from endorsing two incompatible values, this intersection can support an agreement proof. It is the voting and validation rule, not graph density alone, that gives the intersection its force.

```mermaid
flowchart BT
    subgraph Previous[Previous round]
        A[A1] ~~~ B[B1] ~~~ C[C1] ~~~ D[D1]
    end
    subgraph Next[Next round]
        X[X: A B C] ~~~ Y[Y: B C D]
    end
    X --> A & B & C
    Y --> B & C & D
```

*Figure 1. Two three-author parent sets intersect in two authors. Arrows point from child to referenced parent. Authenticated content, honest voting discipline and retrieval remain necessary.*

For integer total voting weight W, let q = floor(2W/3)+1, and let Byzantine weight B be strictly below W/3. For any two quorums of weight at least q, their overlap has weight at least 2q−W > B. Thus at least some honest weight lies in the overlap. This statement says nothing about how many machines hold a given object, whether those machines are independently controlled, or whether an honest signer has the resources to serve it. In the identity-based model n=3f+1, q=2f+1, the analogous overlap contains at least f+1 identities. Do not substitute one model for the other when a proof depends on cardinality, not weight.

### 2.1 Four distinct jobs

Dense previous-round edges often perform several jobs simultaneously: recording ancestry for deterministic ordering; providing inputs to voting and certification predicates; pacing honest authors by requiring them to observe sufficiently recent committee progress; and facilitating the discovery of missing history. Removing edges can be beneficial if a different mechanism performs the displaced jobs with equivalent guarantees. For example, a certificate may summarize quorum observations, while a retrieval scheduler keeps a lagging validator up to date. But a summary of a vote is not necessarily a summary of all history required to execute the eventual output.

The most important question to ask when reading a sparse-protocol paper is not “how few references does it use?” It is “what replaces each function of the removed references, and under what assumptions?”

## 3. A map of the design space

The following taxonomy uses two independent axes: logical ancestry (how many relationships exist and where) and wire representation (what bytes encode or replace those relationships). A third axis, the ordering rule, determines whether consensus is extracted from the graph or run separately. Authentication, synchrony and storage are independent design choices.

| Family | Where agreement evidence lives | What is gained | What must be paid or proven |
|---|---|---|---|
| Dense certified | Quorum-linked vertices with reliable-broadcast certificates | Unambiguous delivered values, mature dissemination abstraction | Certification rounds, signatures, payload and parent retrieval |
| Dense uncertified | Signed vertices and graph voting predicates | Less pre-certification latency; direct evidence for many implicit votes | Equivocation handling, causal completeness, pacemaker proof |
| Compact dense | Same logical parent set, authenticated compact encoding | Smaller steady-state messages without changing logical reachability | Exact reconstruction, binding, cache and recovery costs |
| Sampled sparse | Selected edges with verifiable sampling evidence | Potentially scalable ancestry without a large leader vertex every round | Probabilistic reachability, proof generation, weighted sampling, longer inclusion tails |
| Leader-concentrated sparse | Few ordinary edges; richer leader history and claims | Small ordinary blocks with deterministic quorum evidence where required | Leader bursts, claim validation, retrieval and leader schedule constraints |
| Certificate-assisted sparse | Short ancestry plus cryptographically aggregated voting evidence | Compact transferable attestations and potentially low metadata | Key setup, signature verification, signer representation, data retrieval |
| Independent lanes + cuts | Per-proposer chains and separate quorum agreement over tips | Parallel ingestion without global round barrier in data layer | Cut consensus, view changes, stalled/forked lanes and bounded backlog |

These rows are not mutually exclusive. A compact dense graph may use aggregate certificates; a sparse design may use a rich leader header with a compressed representation. A graph of lane ancestry can be drawn for Autobahn, but its total-order decision is not the same mechanism as DAG virtual voting. This is why it is treated as a genuine competing ordering architecture, not a different name for sparsification.

### 3.1 The distinction from Zenon's block-lattice

A user account chain is already structurally sparse, since its own previous block and, for a Receive, the associated Send are sufficient to express its basic dependency links. That is not a consensus proof. The consensus committee has a different problem: agreeing which valid authorizations and shared-state actions become irreversible. Counting edges in an account chain does not tell us how to structure that committee's Meta-DAG.

```mermaid
flowchart LR
    A[Account A: Send] --> R[Account B: Receive]
    B[Account B: prior block] --> R
    A --> C[Candidate consensus input]
    R --> C
    C --> O[Ordering evidence]
    O --> E[Deterministic validity and execution]
    E --> S[Spendable committed state]
```

*Figure 2. Account dependency edges and consensus ordering are different abstractions. A Receive must have both of its required dependencies satisfied. Ordering evidence alone cannot create spendable funds.*

Paper 02 treats the existing transaction model as the compatibility baseline. Comparing an atomic transfer or owned-object model under equivalent economic semantics is a legitimate subsequent experiment (Paper 03), not an assumption that the current model is optimal. The density comparison must hold transaction semantics constant first, otherwise an improvement in payload representation could be mistakenly attributed to consensus.

## 4. Dense ancestry: the reference design, not a relic

Narwhal/Tusk [3] separates reliable batch dissemination from asynchronous ordering using a certified DAG. Its useful property for our purposes is that reliable broadcast provides a common delivered value and certified ancestry can support local ordering and retrieval. A quorum of parent identities is materialized as references. Tusk's shared randomness is part of its ordering mechanism; it is not a generic property of dense graphs. The EuroSys paper describes coordinated garbage collection and reconstruction, so a dense graph need not retain all historical vertices indefinitely. A pruning rule must nevertheless preserve data and state needed for subsequent verification.

Mysticeti-C [4] removes per-vertex reliable-broadcast certification, moving agreement evidence into signed DAG ancestry and commit/skip decisions. Its low-latency optimistic design operates under partial synchrony. It is especially relevant to Zenon because its FPC variant studies fast paths for independently owned state, a separate subject from topology. Mahi-Mahi [5] is an asynchronous uncertified DAG approach, not merely Mysticeti with a shorter or longer timeout. Its randomness-based commit mechanism and overlapping waves must be analyzed under their own assumptions.

### 4.1 Why a dense graph can still be attractive

A full previous-round quorum offers many alternative ancestry paths; evidence that would require a separate certificate in a sparse protocol may already be encoded in the graph. An author can participate as an ordinary proposer without being the unique source of committee-wide ancestry. Multiple prospective leader slots may be evaluated from already-created vertices, subject to the particular protocol's scheduling rules. A dense design can simplify some proofs of reachability and evidence retention, and make parallel direct observations useful during recovery.

These benefits are conditional. Dense ancestry can cause recursive missing-parent fetches, many graph traversals, repeated certificate checks and larger in-memory indexes. A node can know a parent hash and still not have its content. A graph with abundant edges can still stall under an incorrect pacemaker. Dense vertices, especially under equivocation, can force expensive lookup or retrieval of histories that contain no useful application work. Validity and boundedness must be tested independently of reachability.

### 4.2 Compressing the graph without changing its logic

Take n=400, a fixed committee and an equal-weight quorum q=267. A previous-round membership bitmap costs 50 bytes, compared with 8,544 bytes for q bare hashes. This is an encoding improvement of roughly 171× for the parent field, not a reduction in logical references or graph traversal. A candidate authenticated codec could use the following logical identity:

```
parent_mapping = canonical_list[(committee_index, parent_digest)]
commitment = H(domain || chain_id || epoch || round || committee_digest ||
               canonical_bitmap || parent_mapping)
```

The notation is schematic; a real codec needs fixed or unambiguous length-prefixed fields, canonical index ordering, an exact domain, hash algorithm, signature coverage and version. A sender supplies the bitmap and commitment. A receiver uses the epoch mapping and locally known previous-round values to reconstruct the exact list. If the digest matches, it reconstructs the original signed logical vertex and runs the original validation rule. If not, it must obtain an authenticated exact list, verify the digest and fetch any missing vertices before accepting. Reject wrong indices, duplicates, noncanonical padding, wrong epoch and round, unavailable dependencies and mismatching digests. Compression is an optimization of representation only if every accepted result corresponds to a valid original vertex, with no newly accepted logical values.

```mermaid
flowchart TD
    W[Signed bitmap + mapping digest] --> D[Resolve parent identities from local context]
    D --> H{Exact digest matches?}
    H -->|Yes| V[Validate reconstructed logical vertex]
    H -->|No| F[Bounded exact mapping retrieval]
    F --> K{Mapping and parents available and valid?}
    K -->|Yes| V
    K -->|No| Q[Defer or reject; never vote on a guessed mapping]
```

*Figure 3. Compact-dense codec hypothesis. It is not a proposed change to the accepted graph or commit rule. Availability, canonical encoding and recovery are unresolved implementation obligations.*

Consider a Byzantine author B who signs X and Y for the same author/round and sends them to different recipients. A bitmap signed by an honest child that simply names B permits divergent decoding if each recipient uses its first-seen variant. A binding digest prevents acceptance of two different reconstructed mappings except by breaking its binding property, assuming canonical encoding and proper authentication. It does not ensure the correct mapping is available. The child might be malicious, unavailable or selectively disseminating. The fallback must be accessible through authenticated, redundantly retained information, and its request amplification cannot exceed budgets under sustained attack. If safety requires a mapping but liveness requires moving without it, the codec cannot simply substitute another parent; it must use the underlying protocol's legitimate missing-vertex progress mechanism.

A certified graph may offer a simpler route to unique `(epoch, round, author)` resolution; this still requires retrieving the certified value, maintaining epoch mappings, and verifying its certificate. Extra links to older rounds cannot be represented by a previous-round-only bitmap. A protocol-specific codec must encode them explicitly. Distinguish signer bitmaps in aggregated signatures from parent-selection bitmaps: a signer set authenticates a statement; a parent set identifies a graph relationship. Reusing a field for both requires a proved equivalence, not a naming convention.

**Zenon implication:** the first research baseline should be dense explicit encoding and a functionally equivalent compact dense variant. That isolates the cost of graph topology from serialization. A comparison solely against an unoptimized hash-list implementation would not justify a new consensus design.

## 5. Sparse ancestry: two substantially different approaches

### 5.1 Sampled ancestry — Sparse Bullshark

*DAGs for the Masses* [6], in its March 2026 v4 manuscript, modifies partially synchronous Bullshark using certified previous-round vertices. It samples D parents, commits to the available quorum using a KZG vector commitment, and uses Telescope ALBA proofs to constrain sampling; self and anchor links may be added. The direct-commit threshold increases from f+1 to 2f+1. The authors' argument gives probabilistic atomic-broadcast properties against computationally bounded adaptive adversaries in an identity-count model n=3f+1. The proof of total order is Theorem 5.1 and Appendix A. Their evaluation is a discrete-event network simulation, not physical Pi operation. The DISC 2025 brief announcement does not independently validate all subsequent v4 changes.

Our interest is the change in *evidence structure*. Instead of explicitly recording every member of a collected quorum, a proposer offers evidence of a sufficiently rich set with sampled links. The protocol's reachability argument is statistical and cryptographic, not a deterministic intersection of two small visible parent lists. Merely selecting a few random validators in Momentum-Mahi would lose the guarantee that its next-round quorum ancestry contains an honest FastPath voter. A weighted adaptation requires its own soundness and reachability proof.

#### A toy calculation — why random edges cannot be substituted casually

Suppose n=100, exactly 33 identities are Byzantine and a hypothetical validator chooses k distinct identities uniformly from the full committee, without adversarial selection or grinding. The probability that every selected identity is Byzantine is `C(33,k)/C(100,k)`, with zero for k>33. This is only an illustration of one elementary sampling event, not the failure probability of Sparse Bullshark or any real consensus algorithm. Real proofs involve causal reachability, commitments, multiple rounds, biased arrival sets and the adversary's available work. For k=2 the toy probability exceeds 10%; for k=8 it is much smaller, but repeated opportunities still matter. Appendix A provides exact values. If a protocol's own proof supplies a per-event bound epsilon, a union bound over T explicitly defined events is at most min(1,T epsilon), whether or not events are independent. Over an unbounded lifetime one cannot assert that a fixed positive epsilon implies zero failure. Security horizons and parameter changes must be declared.

For Zenon, a stake-weighted sample with replacement, a sample of unique machines and a sample of virtual shares are different random variables. If a large operator controls many keys, count-based independence can be illusory. A protocol may have a valid weighted proof; this paper does not assume one from the identity-based result. KZG also introduces a commitment setup and classical algebraic assumptions. Its proof costs and setup lifecycle cannot be omitted from a comparison to ordinary signatures and hash references. This is a concrete candidate for very large committees, not an obvious choice for 100–400 Pillars where proof overhead may be relatively important.

### 5.2 Leader-concentrated ancestry — Bluestreak

The October 7, 2026 revision of *Bluestreak* [7] uses partially synchronous, uncertified consensus with n=3f+1 identities. Ordinary vertices carry self ancestry, an optional preceding-leader vote and a certificate claim; a designated leader carries broader ancestry. A claim becomes referenceable only when its underlying vote evidence can be locally checked. Section 5's pull pacemaker requires a quorum of referenceable previous-round objects and an author’s own block before advancing. The paper reports safety/liveness arguments and O(n²) happy-case aggregate metadata communication with ordinary signatures, versus O(n³) for direct-fanout dense hash lists, treating the security parameter as fixed. This is the authors' specified model, not a result about all dense encodings.

```mermaid
flowchart BT
    subgraph R1[Earlier round]
       A1[A1] ~~~ B1[B1] ~~~ C1[C1] ~~~ D1[D1]
    end
    subgraph R2[Next round]
       A2[A2] ~~~ B2[B2 leader] ~~~ C2[C2] ~~~ D2[D2]
    end
    A2 --> A1 & B1
    C2 --> C1 & B1
    D2 --> D1 & B1
    B2 --> A1 & B1 & C1 & D1
```

*Figure 4. Conceptual leader-concentrated topology. B1 is also shown as the previous leader for illustration, not an actual round-robin schedule. The figure omits claims, verification and recovery messages and is not a protocol execution.*

For Zenon, the architectural appeal is reduced ordinary-vertex overhead and a route to ordinary-signature consensus without KZG sampling or a threshold-signature setup for the core commit mechanism. The costs move into leader history, pacemaking and locally verified claims. The author of a signed claim is not trusted simply because the claim is signed. If a node must fetch multiple missing votes before it may reference the block, the latency and egress of those fetches are part of the protocol cost. A verifier cannot discard the evidence merely because a leader once sequenced its associated data. Pruning requires a proof that the retained checkpoint is sufficient for both later voting and independent recovery.

A fixed leader schedule also changes the significance of each machine's upload capacity. Rotating the duty makes mean resource usage more even; it does not reduce the time required by a single underprovisioned leader to send its history. A leader-assignment rule that skips weak machines may improve latency while reducing equality of participation. A relay tree may reduce the leader's local bytes at the expense of more forwarding steps and new failure domains. These are hypotheses to measure rather than reasons to dismiss the protocol.

### 5.3 Why these two sparse proposals are not interchangeable

Sparse Bullshark distributes a sample across ordinary authors and uses a proof to support probabilistic ancestry properties; Bluestreak distributes compact claims and concentrates ancestry, requiring local evidence and a partially synchronous recovery mechanism. A candidate that combines them would change both the reachability structure and the rules that decide when a block is referenceable. There is no proof-by-association. If the combination discards either model's key invariant, the original proof no longer establishes its properties. Their names both contain the word sparse; the mechanisms and engineering consequences are different.

## 6. Competing directions at the research frontier

A 2026 architecture survey that treats Bluestreak as the only modern competitor would repeat the selective-history error identified in Paper 01. The following candidates expand the test space; source-access limitations explicitly constrain the claims made here.

### 6.1 Certificate-assisted sparsity and robust dissemination

The November 3, 2026 revision of Polyanskii, Müller and Vorobyev's ePrint 2025/567 [8] reports Starfish's combination of a push pacemaker and erasure-coded payload dissemination, as well as multi-signature/delayed-history variants for Starfish and Mysticeti. Its abstract reports that selective dissemination can substantially degrade pull-based systems, and that pushing evidence trades additional ordinary-case bytes for improved recovery. The accessible ePrint record was inspected; the revised full PDF was inaccessible on this pass. Thus these are author-reported research directions, not an audited mechanism or proof. Bluestreak's full text (§3, §6, Appendix H) provides an inspected independent technical comparison with Mysticeti-L and a BLS multi-signature implementation variant [7]. The latter is not identical to threshold signatures: it identifies signers in a bitmap, avoids the threshold DKG of that comparison, but retains group-operation and key-registration costs.

A threshold certificate can have fixed signature length even if many participants contributed. A multi-signature usually needs an authenticated representation of its actual signer set; for stake-weighted validation, the verifier must know the epoch weights and verify threshold satisfaction. Neither makes payload or omitted ancestry available by itself. Generating votes, aggregation, verifying a pairing-based signature and maintaining authenticated key material must all be counted. A compact certificate can save bytes while becoming the CPU bottleneck on four ARM cores. Conversely, an efficient batch verifier can outperform naive verification; measure it rather than equating the number of signatures with elapsed time.

Clownfish [9] is a June 2026 preprint on sparse edges in partially synchronous BFT. Its primary landing page and Bluestreak's related-work description identify it as a certificate-assisted sparse competitor. The primary full text was not accessible in this pass, so it is an acquisition and audit target only, not a ranked result. Likewise Vantage's signature-free approach belongs in the later cryptographic and transferable-finality investigation; no claim is made that it satisfies the present Meta-DAG requirements or makes Zenon's Ed25519 accounts post-quantum safe.

### 6.2 Autobahn — remove the cross-lane DAG from ordering

Autobahn [10], SOSP 2024 and arXiv v4 January 2025, separates asynchronous per-replica dissemination from partially synchronous agreement. In the core data layer (§5.1), a car extends a lane and an f+1 proof of availability attests that at least one honest participant has stored the relevant prefix under the paper's voting discipline. This is not a non-equivocation certificate: Byzantine lanes can fork. A separate consensus protocol agrees on a cut of certified tips, with a fast path using n votes and a slower path with 2f+1 quorums plus confirmation. View change recovers potentially committed proposals. Its optional optimistic tips change availability requirements (§5.5.2). The authors' model and rules, rather than just their reported speed, make this an important architectural control.

```mermaid
flowchart LR
    A1[A:1] --> A2[A:2] --> A3[A:3]
    B1[B:1] --> B2[B:2]
    C1[C:1] --> C2[C:2] --> C3[C:3]
    A3 --> Cut[Agreed cut: A3 B2 C3]
    B2 --> Cut
    C3 --> Cut
    Cut --> Order[Deterministic ordered lane prefixes]
```

*Figure 5. Independent lane production and a separately agreed cut. Arrows within a lane indicate extension. A cut agrees on prefixes, not individual account-chain execution validity.*

A benefit for Zenon could be separating slow dissemination from the ordering critical path and allowing more flexible batch cadence at low usage. An additional benefit is the explicit cut: instead of recursively deriving an arbitrary cross-lane ancestry frontier, validators can request named prefixes. Costs include lane proofs, cut vectors, votes and timeouts, and the need to bound uncommitted lane work. A cut that is small in bytes may imply a large execution backlog. A stalled Sentinel or Pillar lane must not become the permanent censor for some users; the system requires rerouting and duplicate handling. The original data-lane availability argument assumes a certain fault and voting model; one cannot assume a smaller set of unbonded Sentinel lanes inherits it. For Zenon's purposes, lane and cut is a legitimate competing architecture even if the term Meta-DAG is interpreted narrowly in the original whitepaper. Preserve the function of independently authored transactions, not the label of the ordering mechanism.

### 6.3 New negative results and future work

The IEEE S&P 2026 LiDO-DAG Mysticeti mechanization [11] explicitly reports a liveness counterexample and a repaired proof in its public paper description; the proceedings record and artifact are located. This is a warning against treating a published commit-rule proof as a complete implementation liveness guarantee. Before using its corrected conditions in a design, inspect the theorem's exact variant and network model. The Frontier reading queue also contains *Steelhead* [12] (September 2026, dual-mode ordering on a shared DAG) and *MANTA* [13] (October 2026, flexible DAG growth). Their primary abstracts were located; full HTML was inaccessible. The claims of better composition or latency remain unranked until Paper 04 reads their mechanisms and proofs. A newer preprint is not necessarily a better protocol. FinWhale (DISC 2026) [14] is a relevant published two-message-delay fast-path candidate for Paper 03; its scope is agreement latency, not automatically spendable payments. The selected literature is current to the stated search date, not an exhaustive systematic review.

## 7. A fair communication model

### 7.1 Variables and measurement boundaries

We define n as the number of active authenticated consensus authors, not registered Pillars, wallet users or independent full verifiers. Let r be vertices produced per author per second (also the round rate only in the one-vertex-per-author-per-round scenario). Let H₀ = 160 B be the same illustrative fixed application header in all variants, including ordinary authentication and fixed framing-independent fields. Reserve h = 1.15 for the transport/framing sensitivity inherited from RFC-01/02. This factor is a modeling allowance, not a measured network overhead or a bound on retransmission. Equal-weight quorum size q = floor(2n/3)+1 is illustrative, not a universal protocol threshold. Use decimal bits and bytes throughout. Every other author receives one copy of each produced object; extra votes, payloads, losses, retries and recovery are excluded from the zero-miss baseline. Table 1 is application bytes converted to Mbps; comparisons to physical caps use h consistently. No variant is a measured wire format or universal lower bound.

For a dense graph with q strong previous-round references and w additional older-round weak links per vertex:

- Explicit hashes: `M_D(w) = H0 + 32q + 32w` bytes.
- Compact dense: `M_C(w) = H0 + ceil(n/8) + 32 + 32w` bytes (previous-round bitmap, binding digest, explicit weak-link hash sidecar).

The sidecar is covered by the authenticated logical vertex. An exact hash identifies the older object, whose round, author and eligibility must be validated after retrieval. The model assumes list lengths/format tags fit the common fixed header; if an actual format also needs author indices, round fields, lengths or escapes per weak link, add their bytes to both variants where applicable. A bitmap for r−1 cannot encode r−2, r−3 or other older dependencies. WAN round skew and delayed vertices can make weak links useful or required by the actual protocol. The nominal w=0 comparison is not a prediction that skew or weak links disappear. Sweep w and the distribution of age, including correlated tails, rather than treating older links as cost-free. The model adds w to the q strong parents, not replacing strong quorum members; a protocol with a different rule needs a different manifest.

For leader-concentrated sparse, ordinary vertices `M_O = H0+96` (two hash references plus an auxiliary claim), and one rich leader `M_L = M_O+32n` (n tip hashes plus the same auxiliary fields). The rotating mean is `[(n−1)M_O + M_L]/n = H0+128`. For a compact sparse leader, name the same tips with bitmap, binding digest and one round field per named author:

`M_LC(a) = M_O + an + ceil(n/8) + 32`, with `a ∈ {1,2,4}` bytes.

An unsigned one-byte relative age 1–255 covers 255 rounds back (~63.75 s at 4 Hz); 0 is reserved in this illustrative codec. Two bytes cover ages 1–65,535. Four bytes are a wider-field sensitivity (or absolute-round format if epoch length fits); not a requirement. Each relative age is defined against the child's round. Out-of-range references must use an authenticated explicit escape or wider codec version, never truncate or wrap. If only a subset of authors is represented, offsets are encoded for that subset in canonical order; our controlled leader includes all n. Exact identity binding and retrieval are necessary just as for compact dense. All sparse variants retain ordinary vertex sizes in this comparison; an implementation with additional weak links, richer claims, proofs or variable parent counts must add the corresponding cost. These choices model representation, not proof of protocol equivalence.

For mean M bytes, per-node long-run application ingress and egress under full fanout and uniform rotation are `B_raw = 8 r (n−1) M / 10^6` Mbps; `B_wire = h B_raw`. Aggregate replicated traffic is n times either value (count delivered copies once). In a leadership turn the leader emits (n−1) copies of its rich vertex; the mean hides that peak. Direct fanout is an explicitly controlled comparator, not a claim that real protocols use it. Independent lanes and cuts have separate message families/rates (§8.3).

### 7.2 Controlled comparison

All columns share H₀ = 160 B and the same direct delivery assumptions. Dense columns use w=0 solely to isolate the codec. The sparse compact columns sweep round-field sizes. Sampled sparse and certificate-assisted schemes are not assigned fabricated message sizes.

| Authors | Hz | Dense hashes | Dense compact | Sparse hash leader | Sparse compact 1 B | Sparse compact 2 B | Sparse compact 4 B |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 100 | 1 | 1.825 | 0.162 | 0.228 | 0.204 | 0.205 | 0.206 |
| 100 | 2 | 3.650 | 0.325 | 0.456 | 0.408 | 0.409 | 0.413 |
| 100 | 4 | 7.299 | 0.649 | 0.912 | 0.816 | 0.819 | 0.825 |
| 100 | 8 | 14.598 | 1.299 | 1.825 | 1.631 | 1.638 | 1.650 |
| 200 | 1 | 7.081 | 0.345 | 0.458 | 0.410 | 0.411 | 0.414 |
| 200 | 2 | 14.162 | 0.691 | 0.917 | 0.819 | 0.822 | 0.829 |
| 200 | 4 | 28.325 | 1.382 | 1.834 | 1.638 | 1.645 | 1.657 |
| 200 | 8 | 56.650 | 2.764 | 3.668 | 3.277 | 3.290 | 3.315 |
| 400 | 1 | 27.783 | 0.772 | 0.919 | 0.821 | 0.824 | 0.831 |
| 400 | 2 | 55.566 | 1.545 | 1.839 | 1.642 | 1.648 | 1.661 |
| 400 | 4 | 111.133 | 3.090 | 3.677 | 3.284 | 3.297 | 3.322 |
| 400 | 8 | 222.265 | 6.180 | 7.354 | 6.568 | 6.594 | 6.645 |

*Table 1. Raw modeled Mbps per node per direction; multiply every value by h=1.15 for the transport sensitivity. No recovery or other message families included.*

At 400 authors and 4 Hz, framed dense compact is 3.553 Mbps versus 4.229 Mbps for the sparse hash leader and 3.777, 3.791, 3.821 Mbps for compact sparse with one-, two- and four-byte ages respectively. Small round fields primarily reduce the leadership-turn peak because the richer leader occurs once per round among n authors. Compact dense can beat even compact sparse on nominal mean traffic at these sizes; this narrow result is conditional on no older links, exact cache hits and the stated sizes. Additional older links change the comparison: with four weak links, compact dense reaches 5.433 Mbps before recovery, exceeding all three compact sparse nominal cases. This does not show a real sparse protocol would need no extra claims or recovery. Compare the same logical requirements, with separate measured message manifests.

For fixed 32-byte explicit hashes, aggregate direct-fanout dense reference traffic grows cubically in n at fixed r and quorum fraction; sparse mean reference traffic quadratically. A bitmap still uses O(n) bits, so compact dense has the same asymptotic order with a smaller coefficient. Compact sparse leader offsets are O(n) per turn, amortized over n authors, so their modeled mean is O(1). These claims hold for fixed age-field width, bounded w and one rich leader per round. Relay topology, multiple leaders, sparse sampling or different cadence alter the constants or scaling; an asymptotic graph result is not a resource or liveness guarantee.

### 7.3 Context-miss and round-skew sensitivity

Let p be the fraction of compact-dense received vertices requiring a full q-hash mapping (32q B). Assume one exact mapping per miss, with no duplicate repairs, and no request, extra proof or missing parent payload bytes. The weak-link sidecar is already sent in the base vertex; fetching its actual missing vertices costs extra and is not included here. For the receiver:

`B_wire(w,p) = h × 8 r (n−1) [M_C(w) + p(32q)] / 10^6` Mbps.

At n=400, r=4, w=0, the raw base is 3.089856 Mbps and framed base 3.553334 Mbps. Each percentage point of misses adds 1.254533 Mbps framed. The isolated framed control cap of 15 Mbps is exhausted at p ≈ 9.12%, not the v0.1 unframed 10.9%. Paper 01's parent-only model has a different boundary; its locked arithmetic is not overwritten. The 2,000 complete payments/s stretch fixture has 4,000 blocks/s × 345 B = 11.04 Mbps raw per full payload copy, or 12.696 Mbps framed. One outgoing copy leaves 12.304 Mbps of the 25 Mbps total egress cap for **all** other traffic (less than the standalone 15 Mbps control cap). Under the additional hypothetical symmetry of one outgoing mapping response per inbound mapping miss on average, the egress ceiling is given in the final column. This symmetry is not a security or service guarantee.

| Weak links w per dense vertex | Compact bytes | Framed zero-miss control Mbps | Miss ceiling at 15 Mbps control | Symmetric miss ceiling with one framed outgoing payload copy |
|---:|---:|---:|---:|---:|
| 0 | 242 | 3.553 | 9.12% | 6.98% |
| 1 | 274 | 4.023 | 8.75% | 6.60% |
| 4 | 370 | 5.433 | 7.63% | 5.48% |
| 8 | 498 | 7.312 | 6.13% | 3.98% |
| 16 | 754 | 11.071 | 3.13% | 0.98% |
| 32 | 1266 | 18.589 | None — base exceeds cap | None — base exceeds cap |

*Table 2. 400 authors, 4 Hz; raw sidecar hashes are 32 B each, with lengths in H₀. Thresholds are remaining-budget arithmetic, not safe operating limits. At w=32, the raw algebraic thresholds are negative (−2.86% and −5.01%); even zero misses exceed the respective budgets. Other traffic and bursts reduce headroom.*

The receive-side p is not a bound on the author's outbound workload. Suppose k peers simultaneously request the exact same q-hash mapping from one Pi author (unicast response per requester). Even an honest author can be targeted by a correlated cache miss after disruption. Its extra egress is `8 k (32q)` raw bits, or `h × 8 k (32q)` framed bits. At q=267:

| Simultaneous requests k | Raw response Mbit | Framed response Mbit | Minimum framed serialization at idle 25 Mbps (ms) |
|---:|---:|---:|---:|
| 1 | 0.068 | 0.079 | 3.1 |
| 10 | 0.684 | 0.786 | 31.4 |
| 50 | 3.418 | 3.930 | 157.2 |
| 100 | 6.835 | 7.860 | 314.4 |
| 399 | 27.272 | 31.363 | 1254.5 |

*Table 3. One mapping response per request; excludes request framing, missing vertex contents, cryptographic proofs, ordinary traffic and contention.*

At k=50, the extra 3.4176 Mbit raw (3.93024 Mbit framed) needs 157.2 ms on an otherwise idle 25 Mbps uplink. If all 50 replies are to be served within 250 ms, these framed replies alone demand 15.72 Mbps over that interval, before ordinary traffic. At k=399 the response workload alone requires >1 s. Uniform inbound averages cannot establish sender-side resource safety. Deduplicating work or using independently retained mapping caches/relays may reduce an individual author's load, but unicast bytes still have to be delivered; availability and Byzantine fault tolerance of those sources must be demonstrated. Bound request bytes, global outstanding work, amplification per peer and per object, retry intervals and authentication before expensive reconstruction. A per-peer cap multiplied by n is not a global cap. Expiring unresolved state may preserve memory while destroying a liveness obligation.

Apply the same miss accounting to compact sparse rather than assuming its rich claims are always reconstructible. For illustration, one full n-hash tip mapping per rich-leader miss costs 32n B; a node receiving one rich leader per round except its own leadership turn sees `r(n−1)/n` such objects/s on average. With rich-leader miss fraction p_L, the incremental framed ingress is `h × 8 r(n−1)/n × p_L × 32n / 10^6` Mbps, excluding ordinary claim/tip retrieval and older references. At n=400, r=4, a unit p_L adds 0.469862 Mbps to the mean; concentrated k responses cost `h × 8 k(32n)` bits per rich claim. These are separate conditional rates, not an assumption that p=p_L. At k=50 this rich mapping alone is 5.888 Mbit framed (235.5 ms on an idle 25 Mbps uplink). The sparse proof/claim protocol may use a different recovery object altogether. Measure the joint distribution of cache misses, missing data bytes, response fanout, time to referenceability and evidence availability for each candidate. Paper 04 must establish safe progress and Paper 05 retention.

### 7.4 Peak leader serialization

Direct fanout of a rich vertex of M bytes requires `8(n−1)M` raw bits from its author. At 400 validators, four rounds/s and a 25 Mbps uplink, the round slot is 250 ms. Compare equal framing and alternative round encodings:

| Rich leader encoding | Application bytes | Raw Mbit per turn | Raw serialization at 25 Mbps (ms) | Framed serialization at 25 Mbps (ms) |
|---|---:|---:|---:|---:|
| Explicit hashes | 13,056 | 41.675 | 1667.0 | 1917.0 |
| 1-byte round field | 738 | 2.356 | 94.2 | 108.4 |
| 2-byte round field | 1,138 | 3.632 | 145.3 | 167.1 |
| 4-byte round field | 1,938 | 6.186 | 247.4 | 284.6 |

*Table 4. Full direct fanout on an otherwise idle uplink; local serialization floors, not end-to-end finality bounds.*

The one-byte relative age reduces the rich vertex to 738 B and framed direct serialization to ~108.4 ms, rather than the four-byte variant's ~284.6 ms (raw ~247 ms). The two-byte alternative is intermediate. Thus the original v0.1 observation that a compact sparse leader consumes almost the entire slot applies only to the specific four-byte raw model; it is not a general property of compact sparse. Even the shortest encoding has to share the uplink with ordinary/background traffic and recovery. For comparison a dense compact w=0 author sends 0.888 Mbit per round (35.5 ms idle serialization). On a 25 Mbps link with a continuous 12.696 Mbps framed outgoing payload copy, residual link capacity is 12.304 Mbps before other control traffic: the one-byte rich leader needs ~220.2 ms at that residual rate. This is not a scheduler guarantee; control priority may delay payload instead. Assess queueing and completed payments rather than assuming either flow has exclusive access.

A relay tree with branching factor b can reduce the leader's initial upload to at most b copies per tree. For b=8 and n=400 an optimistic balanced depth is three hops; the leader with 13,056 B sends 0.836 Mbit raw or 0.961 Mbit framed to eight children, taking ~38.4 ms framed at 25 Mbps before background traffic. Remaining peers forward the object; ideal reliable distribution still needs n−1 successful deliveries. Two redundant trees roughly double transmitted bytes; they do not automatically guarantee Byzantine connectivity. Three sequential hops can entail substantial WAN delay, and a bad first-hop relay can withhold an entire subtree. Test source authentication, fallback paths, request storms and relay capacity. A better placement or pipelining may improve latency, but a nominal average-bandwidth pass says nothing about these obligations.

## 8. Stake weights, cadence and end-to-end work

### 8.1 Same voting weight, different graph sizes

The locked RFC-00/01 fixtures use n=100 with the top 10% of identities holding 40% of weight (A), n=200 with top 10% holding 25% (C), and n=400 with top 10% holding 25% (B). Weight is equal inside each stratum. We deliberately retain these fixtures, including their unusual letter order, and compare them with equal weights. A >2/3 stake quorum can include a different number of authors depending on which stratum is observed first. For these stylized distributions, the earliest heavy-first and light-first quorum counts are:

| Fixture | Heavy-first count | Light-first count | Raw dense hash ingress at 4 Hz (heavy / light) | Raw compact bitmap + digest ingress at 4 Hz |
|---|---:|---:|---:|---:|
| A: 100 | 51 | 92 | 5.677 / 9.833 Mbps | 0.649 Mbps |
| C: 200 | 121 | 161 | 25.676 / 33.827 Mbps | 1.382 Mbps |
| B: 400 | 241 | 321 | 100.510 / 133.196 Mbps | 3.090 Mbps |

The table retains raw application rates (w=0); apply h=1.15 for wire comparisons, so the B-fixture compact entry is ~3.553 Mbps framed. Weak-link and mapping-recovery costs remain additional. These counts do not mean a protocol must or may always use the smallest quorum; scheduling, availability, its exact threshold, additional independent identity constraints and the actual delegated stake distribution determine what can be accepted. For example, in fixture A, 45 of the light identities collectively hold 30% stake. An adversary controlling those identities remains below one-third of stake but exceeds the equal-identity Byzantine bound of 33. A theorem stated for up to 33 faulty identities cannot simply certify this case. The reverse can also matter: a handful of heavily weighted operators can carry substantial stake. Stake-weighted certificates do not imply that equally many independent machines retain the data.

A naive design may reduce n by selecting a small active committee, thereby reducing metadata. This is not an encoding optimization: it changes the network's security and participation model. Evaluate representation probability, capture risk, rotation and reconfiguration costs, censorship exposure, correlated operators and delegation incentives. Keep full verification distinct from voting. Ten thousand independent validating users do not imply ten thousand consensus authors, and a smaller committee does not remove the need to keep independent validation affordable.

### 8.2 Rate versus latency

Four rounds per second is a controlled scenario, not a target derived from the literature. Sweeping r over 1, 2, 4, 8 Hz gives a linear change in these steady wire estimates, but protocols produce different numbers of messages per decision and different actual round times. A certified round may include extra communication; a sparse claim can trigger extra retrieval; an asynchronous round can last indefinitely in wall-clock time under an unbounded-delay schedule. A lane producer can emit cars independently of cut consensus. Comparing all candidates at the same nominal rate is useful for isolating encoding and not sufficient for a latency-matched evaluation.

For the 400-node compact dense baseline the calculated vertex-only ingress ceiling at 15 Mbps is about 16.9 vertices per author per second with h=1.15 (19.4 Hz unframed) in the ideal zero-miss, zero-weak-link model. That is not an achievable WAN cadence: propagation, voting, scheduling, execution and recovery impose other constraints. Conversely, lowering cadence may make a dense hash design fit a bandwidth cap while missing user-visible latency targets. In a model with d sequential logical rounds on a commit path, d/r seconds is a regular-cadence sensitivity, not a theorem or a transaction's total latency. A protocol with an independent fast lane or variable batching delay needs a different path model. Record actual P50/P95/P99 and unsuccessful requests instead of translating Delta claims into fixed milliseconds. Paper 03 defines the client milestones in detail, and Paper 04 tests synchrony and recovery assumptions.

### 8.3 Lane/cut accounting

For a separately agreed-cut system define rates a_i (cars per second in lane i), c (cut attempts per second), sizes C_i (car control fields), T (cut proposal bytes), V (individual vote bytes), K (certificate bytes), and the actual directed fanout for each message type. A node's raw control traffic is the sum over transmitted or received messages of their exact application sizes, including car proposals, proof receipts, cut proposals, fast/slow votes, view-change messages and recovery. Under one-copy-to-all car delivery, incoming car fields alone are `8 sum_{i≠self} a_i C_i /10^6`. Apply the same framing allowance for modeled wire traffic (or measure actual wire bytes). If a cut has a tip for each of n lanes, it contains a vector of n positions/digests or an authenticated compact equivalent. The leader might send a large cut directly or via relays. If lanes are idle, cover only changed tips when the actual protocol allows it; do not assume arbitrary omission is safe. Separately account for votes and certificate construction. Changing lane count changes placement and security obligations. No lane/cut pass is assigned without an actual message manifest; its engineering advantage is decoupled cadence and targeted prefix retrieval, not a magically cost-free cut.

## 9. What published experiments actually establish

The October 2026 Bluestreak manuscript [7, §6 and Appendix B] uses comparable Rust implementations, emulated ten-region delay, and a low aggregate load of 4,000 transactions/s for committee scaling. Its 400-validator test uses 4 vCPU, 8 GiB, up-to-10-Gbps cloud machines; the highest reported 120-node throughput experiments use 16 vCPU machines. The authors report ~220,000 sequenced transactions/s with RocksDB and ~400,000 using a write-ahead-log store at 120 validators. Their metadata reduction and comparison with Mysticeti are valuable evidence under those conditions. They are not independent Zenon execution benchmarks, not residential-link validation, and not evidence that those throughput and committee-size figures occurred in the same run. The experiments also expose an important comparison variable: database write amplification changes measured saturation. Preserve identical storage semantics and separately report durability settings. A WAL-only sequencer benchmark is not an authenticated account-state storage benchmark.

For Sparse Bullshark [6, §5–6] the simulation supports investigation of committee scaling and inclusion delay under its model. Simulation timing, sample proof costs and fault assumptions need reproduction; an estimate of graph metadata cannot certify real CPU or storage usage. For Autobahn [10, §6] compare both normal operation and recovery after network blips. Its control paths and data-prefix retrieval should be compared to a correctly configured dense and sparse baseline, not a stalled or misconfigured foil. Do not compare a benchmark for raw ordered payloads with one for valid executed transactions, or compare fault-free median latency with adversarial tail latency. Neither newer nor higher published TPS determines the choice for Zenon.

### 9.1 Zenon's reference envelope

Architectural Renaissance RFC-00 defines a physical Raspberry Pi 5 with four Cortex-A76 cores, 8 GB RAM, NVMe and active cooling as a reference research platform, not a perpetual requirement for all future hardware. The unchanged limits include 6.5 GB process RSS, 1 TB active storage, 150 decimal TB/year host writes at declared continuous target load, 15 Mbps control in each direction, and 100/25 Mbps total ingress/egress. Power is 12 W DC / 15 W AC as 24-hour means with a 16 W sampled DC peak. These are research targets, not claims about existing clients. Measure both voting and full-verification roles, and disclose costs of Sentinel, relay and archival infrastructure. Model 100–250 ms RTT, asymmetric links, loss, and actual clock/queue behavior. Use the 35 Mbps egress sensitivity separately, without quietly redefining the baseline.

A complete native payment ordinarily contains a Send and a Receive. Using the RFC's illustrative 345 B per account block, 250, 1,000 and 2,000 completed payments/s correspond in a simple paired workload to 500, 2,000 and 4,000 executed blocks/s. Their single-copy payload rates are 1.38, 5.52 and 11.04 Mbps respectively, before transport, additional contract activity, proofs or state synchronization. At the high target, one full outgoing payload copy leaves 13.96 Mbps of a 25 Mbps uplink under raw application-byte accounting; two copies leave 2.92 Mbps. With the common h=1.15 allowance, those payload streams instead consume 12.696 and 25.392 Mbps, leaving 12.304 Mbps or exceeding total egress by 0.392 Mbps even before control traffic. Control caps are not extra capacity on top of total link caps. A full validator can be a payload consumer rather than a high-fanout relay only if independent validation, retrieval and censorship-resistant access remain intact and the provisioning cost is allocated elsewhere transparently. At high load, native data can dominate even a highly optimized consensus header.

### 9.2 CPU, memory and long-term costs

With n=400 and r=4, a node receives 1,596 ordinary or leader vertices per second in our common scenario. If a vertex requires one new signature verification, that is 1,596 verification requests/s, before client signatures. If a hypothetical certificate requires checking 267 fresh distinct signatures without caching or aggregation, the naive product is 426,132 checks/s; it is not a benchmark, and a real certified design may verify fewer due to caching, aggregation or a different distribution of certificates. One BLS certificate is not one Ed25519 verification in CPU terms. If average verification time is t microseconds, request count times t divided by 10^6 is the equivalent single-core seconds demanded per second, with batching, concurrency and cache behavior to be measured. Never infer four-core throughput from nominal clock rate alone.

Logical parent degree can impose CPU and memory costs even if the wire field is compressed. A dense graph that expands q edges for each author has `n*q*r` new logical edge records/s in the common model. At 400, 267 and 4 this is 427,200 edge records/s. An illustrative 16 bytes of in-memory index storage per edge implies 6.8352 MB/s, or ~410 MB for 60 seconds of retained edges, before any vertex data, allocator overhead or state. A sparse graph may reduce this term, but must retain auxiliary claims, votes, retrieval indexes and any data necessary for its pacemaker. A packed bitmap or shared references may avoid materializing each dense edge; measure actual memory rather than requiring an inefficient representation. Pruning is a protocol operation with security preconditions, not merely a database setting. A network whose consensus stalls may have unbounded queue growth unless admission and pacing enforce limits that are consistent with eventual recovery.

The expected outcome of these analyses is not “sparse wins” or “dense wins,” but a set of plausible implementations and quantified resource bottlenecks. It may be possible to meet the bandwidth target by lowering an author's cadence, but that result must be evaluated with completed payments and finality. Post-quantum Horizon Q remains a separate problem: replacing an ordinary vertex signature with a larger PQ signature may dominate metadata even after sparsification. Retaining classical BLS randomness or KZG proofs does not create a fully post-quantum design. These issues connect to RFC-05 and the future finality and availability papers.

## 10. Adversarial implications for Momentum-Mahi

Momentum-Mahi v4 [15] proposes uncertified dense quorum ancestry, implicit account-block FastPath votes, deterministic optimistic anchors, a randomized fallback, and Virtual Momentum projection. Its published FastPath persistence reasoning relies on every next-round quorum intersecting an earlier voting quorum, so that the certified block becomes an ancestor of later vertices. The research defect identified in Paper 01 is a distinction between presence in a causal history and actual selection/execution. A conflicting account block that sorts earlier may be selected ahead of a certified one under the described projection rules. This remains a candidate counterexample to fully trace, not a claim of a reproduced exploit in production software.

Three independent changes must therefore not be conflated:

1. Re-encode the same dense graph with exact hash-preserving compression. This is primarily a codec and recovery question; if equivalent decoding is proved, it need not change consensus voting semantics.
2. Replace dense strong-parent quorums by small sampled or leader-concentrated sets. This changes the reachability and voting premises of the FastPath proof. Additional explicit evidence or a new proof is necessary.
3. Change the account-block projection or finality predicate to ensure irreversible executed validity. That issue exists even with full dense ancestry and must be resolved separately.

### 10.1 A simple obstruction to a naive sparse port

With n=7, f=2 and q=5, let five distinct authors vote for an account block B in round r+1. A dense next-round vertex with five distinct previous-round parents necessarily intersects that voter set (at least three identities, at least one honest under f≤2). A hypothetical two-parent next-round vertex can instead reference exactly the two authors outside that voter set, e.g. its self-parent and designated leader. It need not directly intersect any voter. This is a counterexample to inheriting the dense set-intersection inference from parent count alone; indirect paths may still carry B, and an actual sparse protocol may forbid the schedule through claim, pacing or certificate rules. It is not a counterexample to Bluestreak or Sparse Bullshark themselves, nor proof that B can be reverted in a real protocol. To port Momentum-Mahi safely, establish the persistence invariant using the new protocol's actual acceptance, decision and execution rules.

Weighted vote/custody assumptions, epoch randomness and cross-epoch persistence are also independent. Paper 04 will examine asynchronous and optimistic composition, including the overlapping waves of original Mahi-Mahi, and Paper 05 will address the distinct-shard availability problem under weighted custody. No simple topology substitution solves those obligations.

## 11. Decision framework: what each choice buys Zenon

| Candidate | Strong engineering reason to investigate | Primary cost to Zenon | Reject or defer if… |
|---|---|---|---|
| Dense explicit | Directly inspectable ancestry, reference baseline for proof | Larger graph metadata; possible certificate and retrieval amplification | Shaped links, memory or recovery exceed envelope at target finality |
| Dense compact | Preserve existing reachability while reducing reference bytes | Context binding/reconstruction and worst-case fetch costs | Identical signed logical content can decode differently, or recovery erases benefit |
| Sampled sparse | Spread sparse ancestry across authors; scalability for much larger committees | Proof/commitment overhead and probabilistic weighted reachability | Required lifetime error bound or adaptive weighted proof cannot be established |
| Leader-concentrated sparse | Reduce ordinary traffic using ordinary signatures | Burst uplink, verified claims, pacing and leader dependence | Peak roles or selective dissemination cause unsafe or persistently stalled execution |
| Certificate-assisted sparse | Transferable compact vote evidence; reduce some history dependencies | Setup, keys, aggregate verification, signer weights and recovery | CPU or reconfiguration cost defeats gains or availability is merely assumed |
| Lanes + cuts | Decouple data cadence from decision cadence; targeted prefix recovery | Separate consensus votes, cut fanout, lane fairness/backlogs | Availability/fork/lock proof or execution backlog bound fails |

A result that passes a safety gate and initial-load target but not the stretch target remains useful evidence at that operating point. A result that fails safety, exact decoding or independent verification cannot compensate with a speed gain. A practical decision should use a Pareto comparison rather than a weighted score whose chosen weights silently select a favorite. At comparable finality guarantees and workloads, one candidate dominates another only if it is no worse on all declared metrics and improves at least one; missing metrics mean the ordering is unknown. Operator economics and role participation are substantive metrics, not afterthoughts.

## 12. Experimental charter and hostile review gates

The following tests are proposed, not executed network experiments. The arithmetic in §7–9 was reproduced by a local deterministic Python calculation; Appendix A contains the reproduction recipe. No physical Raspberry Pi, adversarial scheduler or full protocol proof has been run for this document.

| Gate | Experiment / proof obligation | Required evidence |
|---|---|---|
| D01 — Codec equivalence | Explicit vs compact dense, canonical epoch mapping, two equivocations, wrong digest, unknown parent, older links, restart | Same accepted logical vertices and ordered output; no ambiguous decode; exact invalid-input rejections |
| D02 — Recovery | Random and correlated misses, weak-link counts/ages, offset escapes, withheld mappings, simultaneous 1/10/50/100/399-request bursts, missing payload, Byzantine request flooding | Exact byte accounting by role, bounded global queues and retry rates, p99 recovery and preserved liveness assumptions |
| D03 — Weighted safety | A/C/B and equal-weight controls; 20% adversarial weight with different identity counts; threshold and beyond-threshold tests | Candidate proof model identified; no borrowed equal-identity theorem; counterexamples retained |
| D04 — Sampled ancestry | Verify v4 proof, security parameters, adaptive/grinding model, inclusion tails and weighted adaptation | Explicit lifetime/event failure budget, commitment setup and verification cost; no unproved parameter transplant |
| D05 — Leader peak | Rotate physical Pi devices through leader role; direct, bounded relay, redundant paths; clustered faulty leaders | 250 ms/1 s/60 s windows, 1/2/4-byte age variants and out-of-range escapes, leader service time, per-forwarder costs, fault placement and recovery |
| D06 — Certificates | Standard, multi-signature and threshold variants; caching on/off, actual signer set, epoch rollover | Full key and vote cost, CPU cycles, RAM, authenticated weight verification; cryptographic horizon declared |
| D07 — Lane/cut control | Matched native batches, cut-size/coverage distribution, stalled and forked lanes, fast/slow and view-change paths | Byte manifest by message and role, no permanent lane censorship, finite recovery and execution backlog |
| D08 — Causal/ledger seam | Same account conflicts, missing Send, duplicate Receive, re-spend, shared contract, reconfiguration | Deterministic committed state and explicitly defined finality; no irreversible client acknowledgment for a losing transition |
| D09 — Physical resource | At least three instrumented voting/validating Pi nodes among larger emulated peers; repeat role assignments | Full 100/25 shaped link; 15 Mbps control, RSS, storage, host writes, power, latency and successful complete payments |
| D10 — Economic accessibility | Provision relay/worker/archival functions and compare consumer vs relayer designs | Actual role costs, trust/fault assumptions, operator distribution and independent retrieval evidence |

A test matrix must include idle and 5 payments/s, 250/1,000/2,000 completed payments/s, fixed-rate and latency-matched scenarios, and adversarial replay traces. For large committees use the nearest supported identity sizes where the underlying proof requires n=3f+1, and record the mismatch with target n. Test 10% churn, correlated outages and leader faults, and record pre-GST behavior separately from measured recovery after GST. Do not compare safety outside one candidate's fault model as though it were an in-model failure. Define random seeds, run duration, workload, fixture hash, code commit, actual serialization, queue limits, durability policy, verification flags and endpoint measurements. Report admitted, ordered, valid executed blocks, completed payments, invalid work, unique bytes, duplicate bytes, leader/control bursts and p50/p95/p99 per stage. Long-duration resource tests must include compaction, idle maintenance and concurrent recovery. The storage and sync fixtures of Architectural Renaissance remain unchanged. Simulation can reject design assumptions; a passing finite simulation cannot prove safety. Physical measurements can establish performance only for the measured deployment and workload.

### 12.1 Open risk register for independent review

| ID | Current unresolved issue | Required disposition |
|---|---|---|
| R01 | Compact codec is a design hypothesis, not a verified implementation | Exact canonical spec, equivalence argument and adversarial test vectors |
| R02 | Miss model assumes one extra list; correlated repairs and weak-link payload recovery may dominate | Network trace and per-role request bounds under active adversary |
| R03 | Sparse Bullshark weighted application is not established | Inspect complete proof and establish compatible model or defer weighted use |
| R04 | Bluestreak claims and pacing may conflict with early account-level finality and pruning | Model the actual claim/referenceable rules, retention and projection; no shortcut |
| R05 | Cut agreement may imply excessive backlog; availability and fork choice differ from DAG rules | Matched lane/cut proof and execution measurement |
| R06 | New preprints and formal results have incomplete primary-text access in this revision | Read full texts before architecture-level characterization or ranking |
| R07 | Arithmetic is conditional, not observed hardware or protocol performance | Reproduce on a properly instrumented shaped-link testbed |
| R08 | Active identity counts, operator independence and stake weights do not coincide | Stake/identity/failure-domain manifest and explicit adversarial model |
| R09 | FastPath causal inclusion is not necessarily executed persistence | Resolve in Paper 03 and subsequent specification, or withdraw guarantee |

Independent reviewers should challenge the exact byte arithmetic, the normalizations, the use of quorum count versus weight, the claim that compact dense can be compared fairly, the treatment of sparse evidence, and the completeness of the candidate space. A compelling counterexample to a formula or assumption is a substantive finding, not something to be explained away. Acceptance of this paper would establish that the comparative research framework is sound and appropriately qualified, not that any candidate has passed the experimental gates.

## 13. Conclusion and handoff

The engineering choice is fundamentally about *where collective knowledge is recorded and how it can be independently recovered*. Dense ancestry preserves rich direct observations at the cost of a potentially large graph. Compact encodings can reduce that cost without changing the graph, but recovery and exact binding matter. Sampled sparsity changes the reachability argument and brings probabilistic proof machinery. Leader-concentrated sparsity changes who carries rich ancestry and how claims become verifiable. Certificate-assisted sparsity changes the balance between bytes, cryptography and key management. Lanes and cuts change the ordering architecture itself. Each is a coherent research candidate only within its model.

For Zenon, the purpose of the comparison is to preserve independent validation, secure agreement, economic accessibility and meaningful native payment finality. It is not to maximize graph sparsity or committee size as an end in itself. At modest committee sizes a compact dense design may be the simplest and strongest option; at large sizes a carefully implemented sparse design may deliver significant advantages, while a lane architecture may offer better decoupled cadence. None is demonstrated here to meet the entire reference envelope. A protocol that depends on well-provisioned relays may remain useful if those roles and costs are explicit; it should not be advertised as requiring only low-cost nodes for every function.

The next paper, **The Nature of Finality**, will investigate what it means for an account block or shared-state operation to be irreversible: certificates, virtual voting, fast paths, deterministic projection, epoch boundaries and the distinction between ordered data, validated execution and spendable funds. Paper 04 will ask when progress is possible and how recovery works. Paper 05 will establish the cost and security of obtaining and retaining data. Paper 06 will combine the evidence and select—or decline to select—an engineering direction. Density is only one axis; readers should carry these distinctions forward rather than treating this paper as a recommendation to adopt a particular protocol.

---

## Appendix A — Reproduction of the analytical model

The following dependency-free Python script uses rational arithmetic and decimal Mbps. It reproduces the revised encoding tables, framed thresholds, weak-link sensitivity, send-side burst and leader serialization, weighted-quorum table and toy sampling event. It is not a network simulator or proof. H0 is the fixed application header; h is the common framing multiplier. All cap comparisons use framed values. Negative threshold values in other scenarios would mean the base traffic already exceeds the cap, not a physically meaningful negative miss rate.

```python
from fractions import Fraction as F
from math import comb

H0, h = 160, F(115,100)

def sizes(n,w=0):
    q,b = 2*n//3+1, (n+7)//8
    o = H0+96
    return (H0+32*q+32*w, H0+b+32+32*w,
            F((n-1)*o+o+32*n,n),
            *(F((n-1)*o+o+a*n+b+32,n) for a in (1,2,4)))

def raw(n,r,m):
    return F(8*r*(n-1)*m,1_000_000)

def wire(n,r,m):
    return h*raw(n,r,m)

def fmt(x,d=6):
    return f"{float(x):.{d}f}"

for n in (100,200,400):
    for r in (1,2,4,8):
        print(n,r,[fmt(raw(n,r,m),3) for m in sizes(n)])

n,r,q=400,4,267
payload = F('11.04')
remaining = 25-h*payload
miss = wire(n,r,32*q)
base = wire(n,r,sizes(n)[1])
print('framed base, miss cost',fmt(base),fmt(miss))
print('framed payload, residual egress',fmt(h*payload),fmt(remaining))
for w in (0,1,4,8,16,32):
    m=sizes(n,w)[1]
    b=wire(n,r,m)
    print('weak links',w,m,fmt(b),fmt(100*(15-b)/miss,2),
          fmt(100*(remaining-b)/miss,2))
print('raw/framed zero-miss cadence ceiling',
      fmt(15/raw(n,1,sizes(n)[1])),fmt(15/wire(n,1,sizes(n)[1])))
for k in (1,10,50,100,399):
    burst=F(8*k*32*q,1_000_000)
    print('dense mapping burst',k,fmt(burst),fmt(h*burst),
          fmt(1000*h*burst/25,1))
print('50 replies in a 250 ms window, framed Mbps',
      fmt(h*F(8*50*32*q,1_000_000)/F(1,4)))
print('sparse leader mapping miss cost per unit p_L',fmt(h*F(8*r*(n-1)*32,1_000_000)))
print('50 sparse mapping replies, framed Mbit',fmt(h*F(8*50*32*n,1_000_000)))
for m in (H0+96+32*n, *(H0+96+a*n+(n+7)//8+32 for a in (1,2,4))):
    turn=F(8*(n-1)*m,1_000_000)
    print('leader turn',m,fmt(turn,3),fmt(1000*turn/25,1),
          fmt(1000*h*turn/25,1),fmt(1000*h*turn/remaining,1))
print('dense per turn framed Mbit, ms',fmt(h*F(8*(n-1)*sizes(n)[1],1_000_000)),
      fmt(1000*h*F(8*(n-1)*sizes(n)[1],1_000_000)/25,1))
print('relay 8 copies framed Mbit, ms',fmt(h*F(8*8*(H0+96+32*n),1_000_000)),
      fmt(1000*h*F(8*8*(H0+96+32*n),1_000_000)/25,1))

def first_quorum(weights):
    total=F(0)
    for i,w in enumerate(weights,1):
        total+=w
        if total>F(2,3): return i
for n,w in ((100,F(2,5)),(200,F(1,4)),(400,F(1,4))):
    heavy=[w/(n//10)]*(n//10)
    light=[(1-w)/(n-n//10)]*(n-n//10)
    a,b=first_quorum(heavy+light),first_quorum(light+heavy)
    print(n,a,b,fmt(raw(n,4,H0+32*a)),fmt(raw(n,4,H0+32*b)),
          fmt(raw(n,4,sizes(n)[1])))
for k in (2,4,8,16,32):
    print('toy all-Byzantine sample',k,comb(33,k)/comb(100,k))
```

The script was executed locally for this revision. Selected checks are the framed 400-author, 4 Hz base of 3.553334 Mbps, isolated framed miss threshold of 9.1242%, and 50-response framed dense mapping burst of 3.930240 Mbit. The one-byte compact leader requires 738 B before framing; its framed serialization is shown in Table 4. The stretch-payload copy is framed as well as the control traffic. All previous toy sampling and weighted quorum results are unchanged.

### Appendix B — Revision disposition (independent review of v0.1)

| ID | Finding | v0.2 disposition / remaining obligation |
|---|---|---|
| B1 | Older-round links and send-side miss amplification omitted | §§7.1, 7.3 and D01/D02 add weak-link bytes, offset/age and correlated unicast burst cases; actual reference, retrieval and retry distributions must still be measured. |
| B2 | Sparse rich leader penalized by 4-byte round fields | §§7.1–7.4 and D05 sweep 1/2/4-byte ages, explicit out-of-range handling, and shared-link service time. Same authentication and recovery obligations remain. |
| M1 | Header symbol collided with framing multiplier; unframed cap test | H0=160 B, h=1.15. Raw Table 1 and §8.1 explicitly labeled; physical cap, miss, cadence and burst calculations use framed bytes. |
| M2 | Four-node example was not a counterexample | §10.1 uses n=7, f=2, q=5 directly, limited to failure of the direct-intersection inference. |
| M3 | Commit/tree identity mismatch | Reference [15] records the reverified Git commit API result, aligned with Paper 01; RFC-05 citation correction recorded as an erratum. No locked source edited. |

**Disposition (December 3, 2026):** Independent hostile review of v0.2 returned ACCEPT, closing B1, B2 and M1–M3 and clearing promotion to v1.0 without another review cycle. The reviewer reported successful arithmetic reproduction and accepted the comparative framework and D01–D10 experimental charter. This acceptance concerns the research document, not a validated codec, proven protocol composition or measured Pi performance. The original D01–D10 and R01–R09 research gates remain open. No technical changes were made in promotion from v0.2 to v1.0.

## References and evidence register

[1] TminusZ. *The Evolution of the DAG*, v1.0, Frontier: DAG Engineering, Paper 01 (December 3, 2026). Accepted independent hostile review; §5.1, §9, §11–13 and R01–R08. Local exact source inspected for this draft.  
[2] TminusZ. *The Network of Momentum: Architectural Renaissance*, v1.0, particularly RFC-00 §§5–6 and RFC-01 §§3, 5–8; *Implementation Reconciliation Report* v0.2. [Zenon Developer Commons](https://github.com/TminusZ/zenon-developer-commons). Reference fixtures and engineering envelope, not measured capabilities. Local versioned RFCs inspected.  
[3] Danezis et al. *Narwhal and Tusk: A DAG-based Mempool and Efficient BFT Consensus*, EuroSys 2022. [arXiv](https://arxiv.org/abs/2105.11827), [DOI](https://doi.org/10.1145/3492321.3519594). Mechanism reading from accepted Paper 01 §§7–8 and references; no renewed theorem audit.  
[4] Babel et al. *Mysticeti: Reaching the Latency Limits with Uncertified DAGs*, NDSS 2025, [arXiv v6](https://arxiv.org/html/2310.14821v6). Primary full HTML available, system model and mechanism context; use the exact version for further proof work.  
[5] Jovanovic et al. *Mahi-Mahi: Low-Latency Asynchronous BFT DAG-Based Consensus*, ICDCS 2025, [arXiv](https://arxiv.org/abs/2410.08670). Prior primary mechanism reading retained from Paper 01; detailed composition analysis deferred.  
[6] Anoprenko et al. *DAGs for the Masses*, [arXiv v4, March 1, 2026](https://arxiv.org/abs/2506.13998v4), [full PDF with v4 title stamp](https://arxiv.org/pdf/2506.13998), [DISC 2025 brief announcement](https://doi.org/10.4230/LIPIcs.DISC.2025.45). Rechecked §§3–4.2, Algorithm 5, §5 and evaluation context. Theorem 5.1 and Appendix A require independent verification before any integration.  
[7] Polyanskii, Vorobyev, Müller. *Bluestreak: Uncertified DAG BFT with Sparse Metadata*, [IACR ePrint 2026/898](https://eprint.iacr.org/2026/898), October 7 revision, [full paper mirror](https://opencryptology.org/2026/898.pdf). Rechecked system model, §3–5 claim/pacing conditions, §6, Appendix B and comparison with Mysticeti-L; no independent theorem or benchmark reproduction.  
[8] Polyanskii, Müller, Vorobyev. *Making Uncertified DAG BFT Provably Live with Linear Payload and Quadratic Metadata Communication*, [ePrint 2025/567](https://eprint.iacr.org/2025/567), November 3, 2026 revision. Primary abstract and metadata inspected; full revised PDF inaccessible. Starfish deployment and results are author-reported; source-read gate remains open.  
[9] Wang et al. *Clownfish: Scaling DAG-based BFT Consensus via Sparse Edges*, [arXiv:2606.04687](https://arxiv.org/abs/2606.04687), June 2026. Primary abstract and [7]'s related-work context only; full manuscript inaccessible; unranked reading target.  
[10] Giridharan et al. *Autobahn: Seamless high speed BFT*, SOSP 2024, [arXiv v4](https://arxiv.org/html/2401.10369v4). Rechecked §5.1–5.3, §5.5.2 and Appendix A context for lanes, PoA, fast/slow agreement and view changes; no independent theorem audit.  
[11] Qiu, Xiao, Shao. *Mechanized Safety and Liveness Proofs for the Mysticeti Consensus Protocol under the LiDO-DAG Framework*, IEEE S&P 2026, [author proceedings page](https://www.cs.yale.edu/flint/certikos/publications/sp26.html), [artifact](https://zenodo.org/records/17345693). Bibliographic and public description check; exact mechanized theorem and counterexample to be inspected in Paper 04.  
[12] *Steelhead: Interleaving Partially Synchronous and Asynchronous Commit Rules on a Shared DAG*, [arXiv:2609.30163](https://arxiv.org/abs/2609.30163), September 2026. Primary abstract located; no full-text inspection in this revision.  
[13] *MANTA: Unlocking DAG Flexibility in Asynchronous BFT*, [arXiv:2610.34419](https://arxiv.org/abs/2610.34419), October 2026. Primary abstract located; no full-text inspection in this revision.  
[14] *FinWhale: An Optimally Resilient 2 Rounds Terminating DAG Protocol*, [DISC 2026 proceedings](https://doi.org/10.4230/LIPIcs.DISC.2026.2). Proceedings description located; primary mechanism and proof reading deferred to Paper 03.  
[15] DeeZ / 0x3639. *Zenon Consensus Upgrade*, Momentum-Mahi v4. [Pinned commit e59730ae0a59ae3c62cc815de264ca5cb67e3ddd](https://github.com/0x3639/zenon-consensus-upgrade/commit/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd), December 3, 2026, 10:30:19 UTC. Associated tree `d27c7c89bf0ca1771088f7d7dc481b408a11f3e4`, reverified against the [Git commit API](https://api.github.com/repos/0x3639/zenon-consensus-upgrade/git/commits/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd). This agrees with locked Paper 01 [1]; RFC-05 v1.0 §1 and the schema-evidence table previously called the commit a tree identifier. Record that as a citation erratum, without silently editing the locked RFC or retroactively asserting its earlier file reads were pinned. Community engineering proposal; relies here on prior pinned source inspection and Paper 01. Not a production or peer-reviewed guarantee.  

**Evidence cutoff:** December 3, 2026. Targeted primary-source search and inspection, not a comprehensive systematic review. Theoretical comparison and model scenarios are our own; results reported by authors remain subject to normalization and independent reproduction. Full proof audits of the new candidates and real Zenon execution benchmarks have not been performed. The identified gaps are explicitly deferred rather than filled by inference. No modification to Paper 01, Architectural Renaissance or the repository was made.

---

*Frontier · DAG Engineering — Understanding precedes engineering.*
