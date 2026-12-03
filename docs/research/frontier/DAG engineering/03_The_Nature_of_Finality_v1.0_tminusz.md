# The Nature of Finality

## From agreement to spendable value

**Frontier · DAG Engineering · Paper 03 of 06**  
**Author:** TminusZ · Zenon Developer Commons  
**Version:** v1.0 — accepted research baseline  
**Date:** December 3, 2026  
**Prerequisites:** *The Evolution of the DAG*, v1.0; *Dense vs. Sparse*, v1.0  
**Reference baseline:** *The Network of Momentum: Architectural Renaissance*, v1.0 (RFC-00–05)  
**Status:** Non-normative research. No consensus, wire format, transaction-model replacement, cryptographic migration or production deployment is selected. Analytical examples and a small executable counterexample are not protocol benchmarks.

---

## Abstract

A transaction can be authenticated, admitted, uniquely certified, ordered, executed, and persistently finalized at different times. A user may also need a separate proof that any independently obtained credit can be spent. Collapsing these milestones into a single latency figure hides some of the most important design decisions in distributed payments. Zenon's independently authored Send and Receive account blocks make these distinctions particularly consequential. They enable account-local authorship and asynchronous delivery but introduce a second signed transition, a dependency on the originating Send, and potentially long-lived receivables.

This paper compares conventional ordered execution, explicit certificates, consistent-broadcast payments, DAG-integrated fast paths, accelerated total-order consensus and alternative payment representations. It analyzes the original FastPay, Sui Lutris, Mysticeti-FPC and November 2026 FinWhale primary texts; uses the previously reviewed consensus lineage from Papers 01–02; and identifies recent signature-free and multi-proposer research as additional candidates. The pinned Momentum-Mahi v4 proposal is examined separately from the original Mahi-Mahi and Mysticeti protocols. Its published FastPath predicate establishes uniqueness under stated assumptions, while its projection selects candidates and executes them afterward; a conditional projection trace shows that these properties are not equivalent. The paper models matched completed-payment costs, critical paths, quorum evidence, offline-recipient stock and physical resource limits. All resource figures are reproducible scenarios, not measured performance. The objective is a defensible comparison of guarantees and trade-offs, not an argument for retaining or abandoning the block-lattice.

## 1. The question left by Paper 02

Paper 01 distinguished the transaction ledger from the graph used to establish agreement. Paper 02 examined how much authenticated evidence consensus participants exchange, and whether dense, sparse or lane-based designs can distribute it more economically. Neither establishes that an individual payment is spendable merely because its containing vertex is committed.

Suppose Alice transfers 10 ZNN to Bob. An exchange displays the payment, Bob immediately purchases something from Carol, and then the network rotates its Pillar committee. Which protocol statement assures Carol that the money funding Bob's purchase cannot disappear? What exactly did the first certificate promise? Can Carol independently verify that promise without trusting a remote RPC server? If a valid Send exists but Bob has not issued a Receive, who controls the funds, and how can the system make progress when Bob is offline?

The primary research question is:

> Under matched fault, availability, admission, execution and recovery assumptions, which consensus and transaction interface gives Zenon persistent, independently verifiable spendable finality with the lowest sustainable cost for a completed payment, without sacrificing independent account authorship or other baseline properties unless those changes are explicitly justified?

The question permits four outcomes: an optimized existing interface, a new causal execution interface, a partial-order or fast-path interface, or a materially different transaction representation. It also permits the result that none meets the reference envelope. Safety claims must survive adversarial execution, not merely normal-case latency measurements. We distinguish compatibility requirements from architectural objectives; existing user and contract semantics are the comparison baseline, not an axiom that no change may ever be justified.

### 1.1 Scope and evidence

This paper owns the boundary between ordering, conflict resolution, execution, durable finality and user-visible spendability. Paper 04 owns the detailed asynchronous/pacemaker/common-coin analysis, Paper 05 owns dissemination, data retention and recovery mechanics, and Paper 06 compares complete systems. RFC-04 owns serial-equivalence and prospective execution-oracle design; RFC-05 owns authenticating complete validation state and recovery. No locked publication is modified here.

Evidence labels used throughout:

- **PRIMARY:** identified primary paper, with the mechanism sections actually inspected in this pass; not an independent theorem proof.
- **BASELINE:** carried forward from the locked Papers 01–02 or Renaissance RFCs; previously documented scope and limits remain applicable.
- **CODE:** specific lines inspected in the supplied Go v1 archive; not a live network observation.
- **SPEC:** exact pinned public proposal; not proof of implementation or deployment.
- **MODEL:** original analytical or executable toy model under stated assumptions.
- **WATCH:** bibliographic or abstract-level reading; not a ranked, proof-verified candidate.

The search cutoff is December 3, 2026. The literature is deliberately selective around the finality question, not a claim to exhaust every 2026 publication. Sources and precise inspection limitations appear in References and evidence notes.

## 2. Finality is a set of guarantees, not one timer

A blockchain can supply strong guarantees about an ordered log and weak guarantees about whether a particular operation succeeded. Conversely, a payment protocol may establish a unique transfer without agreeing on a total order for unrelated transfers. The term consensusless means the restricted operation does not require general total-order consensus. It does not mean there are no validators, votes, trusted cryptographic assumptions, or conditions for progress.

The following vocabulary is local to this paper. Do not assume other authors use these labels identically.

| Milestone | What the evidence establishes | What it does not establish by itself |
|---|---|---|
| Authored | The appropriate user signed the operation | Balance, admission, absence of conflict |
| Admitted | A node accepted it under stated admission checks | Global selection or future execution |
| Available | Required bytes are retrievable under a declared fault and retention model | Validity or ordering |
| Uniquely certified | A quorum has endorsed a specified version or conflict key under an enforceable vote rule | Successful execution, insertion in a later cut, epoch persistence |
| Ordered | The operation or its container has a stable position in a consensus output | Whether application execution succeeds |
| Executed | A deterministic transition produced an effect or a defined rejection | Persistent canonicality if execution is speculative |
| Persistently finalized | The protocol prevents incompatible finalized histories, including under permitted recovery and committee changes | Independent client verification without a usable witness |
| Transferably verified | A verifier can authenticate the claimed finalized outcome under an explicit trust base | Immediate retrievability of all full-node state |
| Spendable | The recipient can validly authorize a dependent spend against the finalized effect, subject to normal admission and available resources | Guaranteed immediate inclusion of that new spend |

These are predicates, not a universal linear state machine. Availability can be established before or after some evidence is formed; execution can precede total ordering; a proof may attest a failed execution as reliably as a successful one. A provisional local credit may be usable for speculative operations, but that is not the same user contract as persistent spendability.

```mermaid
flowchart TD
    A[Signed operation] --> B[Admission and availability]
    B --> C[Conflict evidence]
    B --> D[Ordered input]
    C --> E[Valid execution]
    D --> E
    E --> F[Persistent executed outcome]
    F --> G[Authenticated credit or claim]
    G --> H[Spendable by recipient]
    F --> I[Transferable proof to wallet]
    I --> H
```

This diagram is an obligation map. Some designs combine boxes; others choose a different causal ordering. Both persistence and access to the actual state or a suitable proof are essential at the interface. A validator that can re-execute a transaction from a canonical log does not necessarily need the same witness as an offline merchant.

### 2.1 Safety, liveness and economic confidence

Safety means incompatible effects cannot both satisfy the protocol's finality predicate under its fault and cryptographic assumptions. It is not a claim that finality survives arbitrary key compromise, a voluntary social fork, a broken hash or a compromised committee outside the model. Liveness specifies when a correct request eventually makes progress. Availability supplies the information to validate and recover the outcome. An indefinitely delayed message can make a safe system temporarily unusable. This is not a safety failure.

Bitcoin's probability of reversal is assessed using its probabilistic chain-selection assumptions and confirmation depth, unlike a quorum-based deterministic finality rule under a bounded Byzantine adversary. Neither model should be compared by treating the first visible block as the same risk level as a persistently finalized BFT effect. A bridge introduces another security domain: an L1 order or L2 certificate does not itself establish Bitcoin settlement finality. The present paper addresses native payments, not BTC custody or Zeno domain settlement.

### 2.2 Time notation

Let `d` denote an illustrative one-way message delay in a stable network regime, not the maximum WAN RTT, not a fixed round period, and not an asynchronous time guarantee. Let `w` denote admission/batching/round-alignment delay; `x` execution and durable-state work; `v` proof acquisition and verification; and `u` any recipient authorization or availability delay. Paper 02's round rate `r` is a separate load parameter. A theoretical message-delay lower bound starts at a specified protocol event and ends at a specified decision event. End-to-end payment latency also contains client and application work. Do not sum overlapping work twice or identify a local vote with a client receipt.

## 3. Why Zenon has two transaction boundaries

### 3.1 The current compatibility baseline

Zenon has separately authored account chains. A normal Send consumes the sender's balance and creates a receivable addressed to the recipient; a Receive on the recipient's account chain consumes the claim and credits that account. The transfer therefore has two authorizations and two account transitions, with independent chains connected by the Send hash. Momentum orders accepted account blocks and provides an authenticated history; the precise current fork/finality model must be distinguished from any future QC-based engine. A scheduled legacy Momentum is not automatically a BFT certificate.

```mermaid
flowchart LR
    A0[Alice frontier a] --> S[Send S: debit 10]
    S --> A1[Alice frontier a+1]
    S --> P[Pending claim for Bob]
    B0[Bob frontier b] --> R[Receive R: references S]
    P --> R
    R --> B1[Bob frontier b+1: credit 10]
    B1 --> C[Next spend by Bob]
```

**CODE:** The supplied archive `go-zenon-v1-main.zip` has ZIP comment `124b4ced598e39431c4238c963b331a33f3d1d06`. In `internal/vm/verifier/account_block.go:939–977`, `fromHash` resolves the referenced Send, requires a recorded confirmation height no later than the Receive's `MomentumAcknowledged.Height`, checks recipient identity (with a specific historical compatibility exception), and checks the recipient's `IsReceived` marker. In `internal/vm/supervisor/vm.go:345–362`, balance subtraction is guarded by available funds; `:492–515` marks the Send received and credits the resolved amount/token. These are directly inspected source paths, not an audit of the full verifier or deployed network. The historical exception must be preserved in compatibility replay rather than generalizing it into a prospective rule.

For the current native path, merely possessing a signed Send or knowing its hash is insufficient. The Receive must reference the required confirmed predecessor. Treat a new same-wave Send/Receive path as an explicit consensus-visible change, not an optimization that already follows from Kahn topological sorting. RFC-04 §§3.2–3.5 distinguishes existing serial equivalence from prospective ordered-batch semantics. RFC-05 §4 explains why validation state includes more than balances and arbitrary state roots. Both constraints are relevant to finality.

### 3.2 What two blocks buy, and what they cost

Independent user authorship gives the recipient control over the advancement of its own account chain. A sender can pay an offline recipient without its signature, by creating a pending claim. Receiving can be deferred or scheduled with the recipient's other activity. A malicious sender cannot simply author the recipient's account-chain block. Different accounts can author blocks in parallel; storage and validation can exploit this organization.

The cost is not simply two times every byte and two times every database write. A Send and a Receive have different fields and effects. The second authorization, admission operation, balance update, pending-claim lookup and consumed-claim marker are real. An offline recipient cannot have its own newly authorized Receive executed until the relevant key or authorized mechanism is available. A pending asset may be economically secured to a recipient without yet being spendable through the existing balance interface. A wallet that displays an incoming payment must not imply that it can immediately fund an outgoing payment. The system must retain claims even if the original account-block bodies are pruned.

The two-block model is not a prerequisite for concurrency. A system can protect a sender's sequence number and automatically apply incoming credits, or represent ownership through objects. Those models relocate the contention, authorization and indexing obligations. The appropriate question is whether they can match Zenon's existing economics and independent verification while reducing cost, not whether they also happen to have DAG-shaped histories.

### 3.3 Three payment paths must not be conflated

A. **Native simple transfer:** sender debits; receiver later claims.  
B. **Contract-directed transfer:** the destination mailbox and shared contract effects may depend on other calls; the fact the author is a user does not make the whole effect independent.  
C. **Dependent spend:** the recipient creates an outgoing operation relying on new credit. Its validity depends on the exact finalized credit, the correct recipient frontier and resource rules. Concurrent modifications can invalidate an optimistic operation.

Classifying a transaction solely by whether the author address is an embedded contract is insufficient to decide all of its execution and finality obligations. This does not mean every Send to an embedded address needs a single global execution lock: it means deposit finality, mailbox delivery and contract outcome must have separately defined predicates.

## 4. What a quorum actually proves

Consider a fixed epoch with `n = 3f + 1` equal-weight validators and quorum `q = 2f + 1`. For any two quorums `Q1` and `Q2`,

```text
|Q1 ∩ Q2| >= 2q - n = f + 1.
```

At least one intersection member is honest when at most `f` validators are Byzantine. If honest validators sign at most one value for a conflict key, two different values cannot both receive such a quorum. This is a local non-equivocation lemma, conditional on a precisely defined conflict key and a durable vote rule. The key might be `(chain, epoch, account, sequence)`, `(object ID, version)`, a leader slot, or a unique consumed input. Different keys have different semantics. A validator must not lose its lock on crash or equivocate through independent worker processes, key aliases or ambiguous encodings.

For integer stake weights with total `W`, bound `F = floor((W-1)/3)`, quorum threshold `Q = W-F`, the intersection is at least `2Q-W > F`. Weight intersection is not a count of distinct machines or data shards. The earlier Paper 02 weighted-quorum findings continue to apply. Do not transplant an identity-count fast-path theorem merely by replacing `q` with a stake sum.

```mermaid
flowchart LR
    B[Byzantine account owner signs conflicting X and Y] --> X[Votes for X]
    B --> Y[Votes for Y]
    X --> Q1[Quorum Q1]
    Y --> Q2[Quorum Q2]
    Q1 --> O[At least one honest intersection member]
    Q2 --> O
    O --> L[Exclusive durable lock rules prohibit both]
```

### 4.1 Uniqueness is weaker than execution validity

Suppose Alice has 5 units of a token. A signed proposal spending 10 can have a unique hash, correct sequence and no competitor. Under a vote predicate that checks only uniqueness and signatures, it could be certified. It must still fail the balance rule. The problem is not quorum intersection; the quorum voted for a weaker statement.

Similarly, a proposal referencing a nonexistent predecessor, a stale acknowledged Momentum, an unavailable payload, an already consumed claim or insufficient resource allowance may be unique. A quorum on a batch digest may establish availability or ordering but cannot automatically certify every operation's successful state transition. Some systems validate inputs before locking and define execution as total with a recorded failure effect; others order input before validation. The statement must say which one. An authenticated rejection is not a finalized credit.

### 4.2 The lock can create a liveness problem

With four validators, at most one faulty validator and a three-vote quorum, a malicious client can show conflicting transactions to different honest validators. Two honest validators may lock `X`; one locks `Y`; the Byzantine validator withholds. Neither can gather three votes. A client that loses its own request after only partial dissemination can produce similar stuck state without deliberate attack. Clearing locks on a local timeout is unsafe if a hidden quorum may exist. The solution requires certified recovery, an agreed resolution, a correctly designed epoch handoff or another proved lock-release rule. Such a lock failure is often account-local rather than a network-wide halt, which is a useful property, but it remains a real availability and UX problem. Define separately what happens to innocent recipients whose incoming funds depend on the disputed account.

## 5. The classical choice: order first, execute deterministically

In conventional replicated state-machine execution, consensus establishes an ordered input history, and correct replicas apply a versioned deterministic transition function. Separate validity checks or signed execution outcomes authenticate the resulting state. Total ordering is a comparatively simple compatibility interface for shared contracts, global capacity rules and legacy Momentum consumers. It resolves ordering-dependent conflicts without a second competing authority for the same state.

Its disadvantage is that independent transactions may wait for globally coordinated ordering even when their relative order is immaterial. This may be improved by batching, parallel authoring, pipelining and deterministic parallel execution without removing the canonical order itself. The semantic simplicity of one ordered stream does not require serial CPU execution. RFC-04 already establishes the obligation to compare optimized serial and parallel compatible modes under identical historical output, including shared indexes, receipt markers, Plasma, descendant effects and ChangesHash.

| Ordering choice | Main reason to evaluate it | Main cost or condition |
|---|---|---|
| Existing linear Momentum, optimized execution | Lowest semantic migration burden; baseline for comparison | Existing cadence and confirmation/fork model; separate Receive dependency |
| Certified DAG (Narwhal/Tusk lineage) | Availability and explicit ancestry evidence | Certification phases and resource burden; asynchronous coin/key model |
| Uncertified DAG (Mysticeti-C/Mahi-Mahi family) | Fewer upfront vertex-signature phases; pipelined ordering | Equivocation handling, recovery, exact commit/pacemaker proofs |
| Sparse DAG | Potentially less control metadata | Must preserve proof premises; concentrated claims or sampling assumptions |
| Lanes and agreed cuts (Autobahn-style) | Parallel dissemination without requiring a consensus DAG | Cut locks, availability and prefix ordering still needed |

These are BASELINE mechanisms discussed in Papers 01–02. All could in principle feed a verified serial execution contract. Neither a sparse topology nor a certified vertex gives a wallet a valid executed effect unless the interface supplies one. A slow but safe compatibility baseline must remain in the experiments to reveal whether execution, dissemination or ordering is actually limiting completed payments.

## 6. The alternative: do not order what does not conflict

Two independent operations need not agree on a single relative ordering if their effects commute, their authorization constraints are independent and their causal dependencies are satisfied. For example, unrelated outgoing payments from separate prefunded accounts may be valid whichever is processed first. Two withdrawals from one insufficient balance do not commute as accept/reject decisions. Two credits into one account commute in pure arithmetic, but interaction with a dependent debit, a global limit, a token freeze or a contract hook can change that result. Therefore identify the exact conflict set rather than infer independence from account ownership alone.

### 6.1 FastPay: a payment-specific comparator

FastPay (AFT 2020) [3, PRIMARY §§4.1–4.3, Figure 2, §5 selected text] uses signed sequence-bound transfer orders, authority validation and a quorum certificate. Delivering the certificate advances the sender sequence and settles debit/credit effects with replay protection; recipients need not separately sequence a claim. Credits can be applied asynchronously, and the certificate submission can be delegated. The paper distinguishes confirmation to a recipient from actual settlement. It describes prefunded payments and a Primary interface, not arbitrary shared contracts or the complete Zenon permissionless validator lifecycle.

**Zenon relevance:** This is a fair alternative to the assumption that every recipient must sign a Receive. It does not establish that removing Receives is safe for Zenon. Its model relies on incoming credit semantics and a defined authority/sequence recovery discipline. A transfer to an offline recipient can be settled by someone else, but a later spend still depends on the relevant authorities having the credit information. Pending credits, cross-shard delivery, duplicate prevention and retention do not vanish. Compare a FastPay-inspired account model only with a full description of its trust base, funded balance, reconfiguration and contract interaction.

### 6.2 Sui Lutris: explicit transaction and effects certificates

Sui Lutris (CCS 2024) [4, PRIMARY §§3.2–3.3 and 4.2–4.3] separates locking of owned object inputs from execution effects. A transaction certificate authenticates input authorization/locks under the committee; an effects certificate concerns execution results. Owned-object operations may avoid total ordering; shared-object operations require ordering to resolve competing uses. During reconfiguration, the protocol stops new locks and sequences outstanding executed transactions before the handover; nonfinal local effects can be rolled back.

The lesson for Zenon is that input uniqueness, application success and persistent effects require different reasoning. Object versions permit fine-grained parallelism even for one owner. Zenon's account frontier gives a simpler conflict key but may serialize independent transfers from the same high-activity account. Object splitting introduces fragmentation, coin selection, object discovery, storage and witness complexity. Neither transaction representation gets a free performance advantage: compare their actual state and economic semantics.

### 6.3 Mysticeti-FPC: put fast-path evidence into the DAG

Mysticeti (NDSS 2025) [5, PRIMARY §IV, Figures 5–8 and §V selected text] embeds explicit transaction votes in signed DAG vertices. Observing votes from `2f+1` distinct validators permits fast execution within an epoch. Persistent finality requires either the stronger quorum of certificate patterns or a certificate pattern in the causal history of a consensus-committed block. The paper's Figure 6 illustrates locally executed transactions reverting at reconfiguration when stronger evidence has not propagated. Epoch closing stops qualifying fast-path activity and commits sufficient closure evidence to carry finalized effects forward. Mixed owned/shared inputs use consensus as well as owned-input votes.

The difference between the two levels is central:

```mermaid
flowchart TD
    T[Transaction proposal] --> V[Quorum of explicit transaction votes]
    V --> E[Safe within-epoch execution]
    V --> P[Quorum certificate patterns or ordered certificate]
    P --> F[Persistent fast-path finality]
    E --> X[Possible epoch rollback if not finalized]
    F --> N[Effect carried into next epoch]
```

An honest wallet must not advertise the first level as the second. The theoretical reduction in individual signatures comes from using already signed DAG vertices to carry votes; it does not make verification of individual accepted effects or client proof construction free. Paper 01 distinguishes the paper's FPC variant from Mysticeti-C's documented deployment in Sui. Sui's implementation may evolve; no current production claim about the exact FPC design is inferred from the paper. Furthermore, FinWhale uses a repaired push-based Mysticeti pacemaker rather than relying on the original liveness argument; Paper 04 must account for that distinction.

For Zenon, the main opportunity is not simply importing an object-based system. It is designing a comparable conflict and effects certificate for independently authored account transitions, while proving the interface to the canonical Momentum and its shared state. If an operation spends a credit from a previous fast-path operation, finality must be closed under that dependency. No descendant may be advertised as persistent while its indispensable ancestor remains reversible. A protocol can allow tentative execution of a chain of dependent operations, but its client-facing proof must capture the closure before irreversible acceptance.

## 7. The 2026 frontier: two delays can mean different things

### 7.1 FinWhale: faster general ordering, not a payment-only shortcut

Ladelsky and Friedman, *FinWhale: An Optimally Resilient 2 Rounds Terminating DAG Protocol*, DISC 2026, November 2 [6, PRIMARY §§2–4, Fig. 2, Appendix A selected lemmas]. It extends a push-pacemaker Mysticeti variant with an additional direct fast commitment and compatible indirect/skip rules. For its parameterization `n = 3f + 2p - 1`, `1 <= p <= f`, the slow path tolerates `f` Byzantine identities; the direct fast path needs `n-p` votes, an honest leader and the favorable post-GST regime with at most `p` actual failures. The ordinary quorum in this parameterization is `2f+p`. The tight committee bound additionally requires leader-consistent round-r blocks under the paper’s validity/parent-selection rules; the relaxed `n = 3f + 2p + 1` construction dispenses with that extra leader-consistency requirement [6, additional discussion]. Later evidence patterns preserve the fast decision against conflicting slow-path decisions. The conference version defers its liveness proof to the full version, which was not accessible here; neither proof is independently checked.

This distinction from Mysticeti-FPC is decisive. FinWhale accelerates the atomic-broadcast decision, including shared-state input. Mysticeti-FPC avoids waiting for general ordering for suitably restricted operations. The two latency claims end at different milestones.

**MODEL, equal identities only:** for given `n`, the feasibility condition is `3f + 2p - 1 <= n`; the exact paper construction is evaluated below only at equality (plus its stated `p=1` form). Other values are arithmetic feasibility, not a claimed protocol instance. For full fast-path resilience (`p=f`), `n=5f-1`. For minimal committee (`p=1`), `n=3f+1`. Consider 100 validators:

| Exact model | `n` | `f` | `p` | Slow quorum `2f+p` | Fast votes `n-p` |
|---|---:|---:|---:|---:|---:|
| Minimal committee | 100 | 33 | 1 | 67 | 99 |
| Intermediate example | 100 | 27 | 10 | 64 | 90 |
| Greater fast resilience, nearby size | 99 | 20 | 20 | 60 | 79 |
| Larger committee with same 33-fault budget | 164 | 33 | 33 | 99 | 131 |

Thus the attractive two-delay fast path at 100 nodes with a 33-fault budget needs 99 votes. Two offline validators can deny that fast path, although the slow path remains available under its assumptions. At `n=99,f=p=20`, the fast threshold is lower, but total tolerated fault fraction has fallen from roughly one-third to one-fifth. A 20% adversarial *weight* fixture is not an interchangeable statement about 20% of identities. The increased membership cost, vote fanout, recovery traffic and proof conditions all count against the faster nominal decision. These numbers do not imply that a user transfer or executed state root is finalized in two network delays.

A strong reason to consider FinWhale for Zenon is the prospect of lower shared-order latency without introducing a separate off-consensus payment authority. A strong reason to retain a restricted fast path as an alternative is that the latter can exploit the independent state model without requiring a nearly unanimous fast quorum on every shared-order decision. The meaningful experiment is the completed-payment distribution, including unfavorable cases and the execution/receipt interval.

### 7.2 Other competing directions and research maturity

| Research | What is established at the present evidence level | Question for Zenon |
|---|---|---|
| HotStuff-1, SIGMOD 2025 [7, WATCH] | Published one-phase speculation research; abstract identifies the prefix speculation dilemma | Can lower-latency client evidence be provided without exposing a speculative prefix as persistent credit? |
| Steelhead, September 2026 [8, WATCH] | Primary abstract identifies interleaving two DAG commit-rule families, including Mysticeti/Mahi-Mahi | Does the composition theorem cover the exact stake and fallback model? Does it address only ordering, not execution? |
| Cadence, July 2026 [9, WATCH] | Primary abstract describes independent pipelined slots, multi-proposer ordering and separate speculative/final decisions under partial synchrony | Could parallel slot consensus avoid the DAG overhead while delivering the same economic finality? What bounds outstanding slots? |
| LiDO-DAG, IEEE S&P 2026 [10, WATCH] | Proceedings and artifact record identify mechanically checked proofs for a modified Mysticeti protocol | Which pacemaker and exact variant are proven, and are the fast-path and application layers in scope? |
| Vantage, August 2026 [11, BASELINE/WATCH] | Signature-free BFT candidate in RFC-05 and Paper 02; primary full proof not inspected here | How are decisions made independently verifiable by non-participants? |
| Optimal Signature-Free Consensus Made Simple, November 30, 2026 [12, PRIMARY §1–2 inspected] | New UAC-based partial-synchrony construction claims three-delay good-case consensus, quadratic communication per view, bounded memory and `n>=3f+1`; upcoming OPODIS 2026 version | Can a separately authenticated executed checkpoint provide external proof without erasing the savings of a signature-free internal protocol? |

The last paper is newly available as of the cutoff; its OPODIS event is scheduled for December 9–11, after this paper's date. Do not call the conference already held or claim independent confirmation of its full theorem. The primary introduction explicitly differentiates authenticated channels from transferable signatures. A message that Bob personally authenticates from Alice cannot automatically be proved to Carol using only that point-to-point authentication. That is a substantial engineering issue for wallet, bridge and restart verification, not a reason to dismiss signature-free consensus. The other WATCH entries are acquisition targets, not ranked results. Paper 04 will investigate timing, liveness and composition, and Paper 05 the effects on recovery. A useful non-DAG comparison is Cadence/Autobahn-like ordering with a conservative executed-effects proof, not a superficial race between published TPS figures.

## 8. Momentum-Mahi: a specific boundary, not a verdict on Mahi-Mahi

**SPEC:** Reopened the public proposal at commit `e59730ae0a59ae3c62cc815de264ca5cb67e3ddd` on December 3, 2026 (associated tree `d27c7c89bf0ca1771088f7d7dc481b408a11f3e4`, identified in Papers 01–02). The cited `uncertified-meta-dag.md` blob is `75d30c3813f8f3cea2a0e86aaf81b0bd14cc581e`, and `virtual-momentum-projection.md` blob is `5c4ae764d3758b7fafeaa2bd995bdd982b8d7af7`. Also reopened `sentinel-workers-and-routing.md` blob `3d50f1d6623b19ecfd5d35f22eb32dad66073952`. These are specification artifacts, not proof that corresponding engine behavior is deployed. The original Mahi-Mahi paper [13] is the BASELINE asynchronous ordering reference, not the source of the following integration issue.

Lane A of the proposal defines `VotesFor(u,b)` over a vertex `v` containing a block summary. A next-round voter must directly reference `v` as a strong parent and have no conflicting `(Address,Height)` summary in its causal history. A weighted quorum satisfies `IsFastPathCertified`. Theorem 1 argues unique certification using honest self-parent chains and quorum intersection. Theorem 2 argues inclusion via dense quorum ancestry. The proposal permits constructing a Receive after this certification. Lane B proposes hybrid optimistic/asynchronous total ordering. Separately, projection sorts uncommitted vertices by round and author, keeps the first candidate for each account height, filters continuity/recency, builds a dependency graph and verifies/applies blocks in deterministic topological order. The proposal subsequently collects signatures over the emitted Momentum. These are distinct operations.

### 8.1 A conditional projection counterexample

Take four equal-weight Pillars `H1,H2,H3,B`, with `B` Byzantine. One account owner (which may be Byzantine independently of Pillar corruption) signs two *individually state-valid* alternative Sends `S` and `S'` for the same address and height, both using the same existing balance and correct acknowledgment. `S'` transfers the funds to a different recipient. Assume no candidate has been executed in the parent state.

At round 1, H1 carries `S`; B carries `S'` with B's author bytes sorting before H1. All three honest round-2 vertices reference H1, H2 and H3's round-1 vertices, excluding B's vertex, and contain no `S'`. They form a quorum certifying `S` under the published local predicate. B's round-2 vertex references its own round-1 vertex and two honest round-1 vertices, including H1. This is structurally admissible under the stated quorum/self-parent rules, even though its history contains both account alternatives. A round-3 H1 vertex can reference its own round-2 vertex, H2's round-2 vertex and B's round-2 vertex. It contains both `S` and `S'` in its causal past. Honest round-3 references are not a new vote for `S` under the round-2 predicate; they need not certify a conflicting account block. The existence of the round-2 certificate is not undone by later discovery of `S'`.

```mermaid
flowchart TD
    B1[B r1: S-prime, earlier author] --> B2[B r2: self + H1 + H2]
    H1[H1 r1: S] --> B2
    H1 --> V1[H1 r2 votes S]
    H1 --> V2[H2 r2 votes S]
    H1 --> V3[H3 r2 votes S]
    V1 --> Q[Three votes certify S]
    V2 --> Q
    V3 --> Q
    B2 --> C[H1 r3 causal cut includes both]
    V1 --> C
    V2 --> C
    C --> P[Projection first by round and author]
    P --> W[S-prime retained; S discarded]
```

Other required parents are omitted in the figure, specified in the text. No honest Pillar equivocates. This is an explicit local causal-history and projection trace, conditional on a first uncommitted cut containing both vertices (or a preceding cut having selected `S'`). It is **not** yet a full reachable consensus schedule respecting every earlier slot's decision, retrospective coin outcome, home routing, worker admission and prior projection state. The code in Appendix A exercises the stated local predicate and the conflicting candidate-selection rule; it does not simulate the hybrid commit engine. A complete attack or impossibility proof must show which cut sequences are actually admissible. If an additional normative rule guarantees the certified candidate is always executed before a competing candidate can enter such a cut, this trace may be unreachable; that rule and proof are not supplied by causal inclusion alone.

Given the conditional cut, the proposal's step 2 deduplicator retains `S'` and discards `S` before execution. Both were individually admissible against the common parent state, so merely rerunning balance validation need not detect a defect. The certified block is present in the cut yet can be absent from the executed Momentum. Sorting by round alone does not give a unique priority among different proposals in the same round. In this conditional trace, a Byzantine author with a lexicographically earlier identifier need not win an arrival race: if its round-1 `S'` is in the same first uncommitted cut as the already-certified round-1 `S`, the (round, author) sort selects `S'` regardless of arrival order or certification. This remains conditional on cut reachability and does not imply rollback of an already executed canonical payment. This falsifies the general inference **causal inclusion implies execution inclusion** without claiming to have disproved the entire engine. A full trace should be a priority for independent review, rather than declaring the proposal irreparable. Do not confuse the original Mysticeti or Mahi-Mahi proofs with the proposal's additional semantics.

### 8.2 Further cases that need a stronger statement

| Case | Failure of the weak certificate interpretation | Required evidence |
|---|---|---|
| Unique but invalid balance/Plasma | A summary-only uniqueness predicate does not establish validity | State-pinned pre-vote checks or finalized deterministic effect |
| Receive names missing, unconfirmed, wrong-recipient or consumed Send | Correct account height does not establish the underlying claim | Exact dependency, recipient, single-consumption and acknowledgment rules |
| Certified operation delayed past an acknowledgment window or cap | Eventual causal appearance may occur after admissibility changes | Validity/reservation rule that survives queueing or explicit nonfinal label |
| Certified child of an unexecuted parent | Uniqueness of child cannot make its funding real | Closure of finalized effects under prerequisites |
| Same account height selected earlier by slow path | Cross-path conflict key must be shared | Compatibility theorem or canonical resolution before irrevocable receipt |
| Data unavailable when projecting | Summary certificate cannot supply missing bytes | Bounded recoverable availability obligations, pause not canonical rejection |
| Epoch change or crash | Old uniqueness evidence may be lost when locks or graph state are pruned | Durable handover and state/witness recovery protocol |

The worker specification calls for static checks and availability mechanisms, and some implementation details may strengthen these predicates. This table identifies requirements at the interface, not allegations that every case is exploitable in a complete implementation. Confirm full worker validation, precise signed fields, and how batch summaries bind actual block bytes. The external Sentinel shard threshold also inherits Paper 02's weight-versus-cardinality obligation; it is addressed fully in Paper 05, not solved by a FastPath vote.

### 8.3 Four repair hypotheses

| Candidate | Promise | Engineering price / falsifier |
|---|---|---|
| A. Order then certify executed Momentum only | Clear persistent outcome and simple wallet anchor | FastPath becomes advisory; measure loss of low-latency UX |
| B. Durable valid-input reservation and priority | Fast evidence can constrain projection | Must prove lock durability, common knowledge or cut evidence, deterministic late arrival and reserved capacity; no priority based on local observation |
| C. Two-stage woven effects finality | Fast execution plus stronger persistence evidence, inspired by FPC | More evidence/rounds, compatible shared-path and epoch-close proof; no inheritance of FPC theorem by analogy |
| D. Separate certificate-driven payment plane | Can settle independently of general ordering | New state ownership, credit accounting, reconciliation and recovery interface; larger migration cost |

A naive repair that says choose the certified block first is not sufficient. One replica may know a certificate while another executing the same ordered cut does not. Their outcomes would diverge if the rule consults local observations. Bind qualifying evidence to the canonical execution input, or prove that every admissible cut includes sufficient information to reconstruct the same certified winner and reserve its dependencies/resources. A priority certificate for an invalid operation can also cause liveness or fairness failure. Keep candidate A as the conservative control; B–D require independent proofs. No change is proposed as an authorized spork.

## 9. Transaction representation: four fair engineering competitors

A comparison of finality schemes needs equivalent economic outputs. Define a completed native payment as the payer losing exactly amount `a`, the correct payee gaining exactly `a` in persistent spendable credit, and conservation of the relevant asset (excluding explicitly modeled fees, issuance or burns). The receiver must be able to authorize a subsequent spend without any dependence on tentative history. For existing Zenon count a successful Send/Receive pair. For other representations count the same effect, not two artificial blocks.

| Representation | How credit becomes spendable | Principal advantage | Principal disadvantage |
|---|---|---|---|
| A. Existing split authoring | Confirm Send; receiver authorizes and confirms Receive | Account ownership; asynchronous claim and compatibility | Second lifecycle and offline-recipient delay |
| B. Split authoring with causal same-cut execution | Exact Send/Receive dependencies evaluated together in a new canonical execution mode | Avoids mandatory waiting for a separate cut where valid | Explicit new acknowledgment, validity, reservation and effect proofs; recipient authorization still required |
| C. Automatic-credit account model | Sender-authorized transfer debits payer and credits recipient under protocol rules | No recipient signature for credit; offline users can be credited | Shared credit/frontier semantics, replay, state growth and balance races; migration of pending claims |
| D. Owned objects | Valid input versions consumed; new output assigned to recipient | Fine-grained concurrency; no recipient signature to acquire ownership under typical transfer rules | Object indexing, fragmentation, shared input contention, state/witness migration |

An atomic debit-and-credit transition is another form of C: ordering or an atomic execution contract determines both effects together. A FastPay-style asynchronous credit message is not necessarily atomic across replicas; test it separately from atomic canonical state. An offline payee gains spendable protocol state if all necessary delivery/commit conditions finish even while its device is offline; it cannot itself sign a subsequent transfer until online. The offline-recipient metric must therefore separate **protocol credit ready** from **recipient device available**. Do not charge an alternative model for user absence when it can legitimately settle without user participation.

Sponsored, batched or delegated Receives are additional intermediate candidates. Paying a recipient's Plasma is not permission to sign for that recipient. An explicit delegation must bind recipient, allowed claims, maximum work, replay scope, revocation and finality; it creates key-management and user-consent risks. A batched Receive can amortize per-block overhead but changes the block format and consumed-claim semantics; an invalid claim must not accidentally commit a partial or duplicate credit. These are research variants, not assumed capabilities of the current client.

### 9.1 Preserve economic and application semantics

For model C or D, a migration manifest must cover balances, pending claims (including old and previously consumed Sends), account-chain ownership, acknowledgment references, tokens, Plasma/PoW, embedded contract storage, pending mailboxes, contract descendant outcomes, client proofs and auditability. A new credit representation can be more efficient for payments and still be worse for independent state verification. Include account creation and dust/spam, resource attribution for unsolicited credits, hot accounts and conflicting outgoing spends. If another model introduces fees or weaker independent validation, state the change explicitly; do not benchmark it as equivalent feeless admission.

### 9.2 Parallelism versus per-account progress

One account frontier serializes causally dependent authored operations. A wallet may pipeline many correctly chained operations, so the maximum sender rate is not automatically the inverse of finality latency. A strictly sequential client waiting for proof between each operation, however, achieves at most `1/T` operations per second where `T` is that wait. Multiple independent objects could improve owner-local concurrency; concurrent incoming credits to an account could commute if not coupled to spending decisions. Test both sequential authorization and allowed pipelining, with one hot payer, one hot recipient, independent pairs, mixed contract workloads and chained re-spends. A high aggregate throughput benchmark using only independent accounts does not measure the experience of an exchange or merchant account.

## 10. Quantitative comparison under the Renaissance envelope

All examples in this section are MODEL values, not observations. Retain RFC-00 §5's Pi 5 8 GB fixture: process RSS <= 6.5 decimal GB, active storage <= 1 TB, host writes <= 150 TB/year, control <= 15 Mbps per direction **within** total ingress <= 100 Mbps and egress <= 25 Mbps, mean system power <= 12 W DC/15 W AC (24-hour) and <=16 W DC one-second peak. The target workloads are 250, 1,000 and 2,000 completed payments/s. The baseline uses classical signatures. Post-quantum signatures are a separate capacity horizon. Use `h=1.15` as the same illustrative transport/framing allowance in Paper 02. Real measurements include actual overhead, retransmissions and all processes instead of multiplying measured wire bytes again.

### 10.1 Payload cost: same outcome, different representation

Let `P` be completed payments/s, `s` and `r_b` be mean serialized bytes of Send and Receive, and `a_b` be the mean complete equivalent alternative input bytes. `r_b` is not the round rate. Under one full payload copy per independently executing node, one direction, with no additional effects/DA/receipt metadata:

```text
split_raw = 8 P (s + r_b) / 10^6 Mbps
atomic_raw = 8 P a_b / 10^6 Mbps
framed = h × raw
```

For the reference split model take `s = r_b = 345 B` from RFC-00's illustrative block size, not an exact measurement of each block type. Alternative cases `a_b=345, 500, 690 B` deliberately sweep representation costs instead of assuming the alternative is half the size. These are arbitrary controls, not measured encodings for FastPay, Sui or Momentum-Mahi. In a complete benchmark add effect records, proofs and storage; payload size alone cannot rank the models.

| Completed payments/s | Split 690 B/payment | Alternative 345 B | Alternative 500 B | Alternative 690 B |
|---:|---:|---:|---:|---:|
| 250 | 1.587 | 0.7935 | 1.150 | 1.587 |
| 1,000 | 6.348 | 3.174 | 4.600 | 6.348 |
| 2,000 | 12.696 | 6.348 | 9.200 | 12.696 |

All table values are framed Mbps. At 2,000 payments/s, one outgoing split-payload copy leaves 12.304 Mbps for **all** other egress; the nominal control cap cannot be used in full at the same time. Two full copies alone require 25.392 Mbps, above the entire residential uplink. A 500 B alternative would leave 15.8 Mbps after one outgoing copy, but still only 15 Mbps of permitted control traffic, with the remainder needed for other data. This is the conditional value of reducing the payment lifecycle's bytes. A consumer-only full verifier may not relay the same number of payload copies; every worker's bandwidth and infrastructure cost must still be accounted for. Compare all designs under the same relay workload and role.

For writes, 150 decimal TB/year at continuous 2,000 payments/s is `150e12 / (365×86400×2000) ≈ 2,378 B/payment` in total attributable host writes, or about 1,189 B/AccountBlock for a two-block pair. That is an envelope, not a measured database write rate. At lower utilization more per-payment writes may fit, but idle maintenance, history, indexing, rejected work and later compaction remain in the budget. Compare identical successful payments plus rejected operations, not isolated raw operation throughput. Store-and-forward cost cannot be removed from the network simply by moving it off a Pi.

### 10.2 What transferable evidence costs

Consider a hypothetical identity-based committee of 400 with `q=267`, a 50-byte signer bitmap, 64-byte classical signatures and a 96-byte BLS aggregate. Ignore all message bodies, domain/version/state commitments, key distribution and cryptographic validation costs for the first calculation. These are illustrative format choices; actual protocols differ. A regular BLS aggregate over one common statement requires validated public keys/rogue-key defenses, correct membership and a safe signing rule; a threshold signature and an aggregate signature are not interchangeable. A compact signature does not make quorum collection or pairing verification free.

```text
individual signature bytes = 267 × 64 = 17,088
aggregate+bitmap bytes = 96 + 50 = 146
```

At 2,000 payments/s, if both account blocks need separately transferable certificates and every full node receives each certificate once:

| Evidence policy | Modeled wire bytes per payment | Framed traffic, one copy |
|---|---:|---:|
| Two individual-signature lists, no signer identifiers | 34,176 | 628.8384 Mbps |
| Two aggregate signatures with bitmaps | 292 | 5.3728 Mbps |
| One aggregate batch certificate for every 100 account blocks, amortized (certificate distribution only) | 2.92 | 0.053728 Mbps |
| Wallet batch evidence: amortized certificate + two standalone inclusion paths | 450.92 | 8.296928 Mbps |
| Cold wallet: two distinct batch certificates + two standalone inclusion paths (no certificate reuse) | 740 | 13.616 Mbps |

The first row is a lower bound on that format, not a claim that any named protocol uses per-transaction unaggregated votes at all nodes. The third row assumes a quorum signs a batch commitment that binds the **executed outcomes** or the exact appropriate statement and its membership; no transaction is final merely because the batch was ordered. For a binary Merkle tree padded to 128 leaves, one inclusion path contains seven 32-byte siblings = 224 B, excluding leaf, index, root and metadata. If a wallet retrieves two standalone paths per completed payment, that is 448 B/payment of proof-path data in addition to the appropriate authenticated root(s). Serving every path separately at 2,000 payments/s would amount to 8.2432 Mbps framed per serving endpoint for those path bytes alone; shared caches and multiproofs may substantially reduce aggregate traffic. The fourth row combines the two paths with amortized certificate distribution, assuming each certificate is delivered once per 100 account blocks at the modeled serving endpoint, with authenticated roots and other metadata still excluded. It is not a standalone proof size for an arbitrary cold wallet. If both blocks share a batch and a wallet has no cached certificate, the modeled evidence is 146 + 448 = 594 B (10.9296 Mbps at the same demand); if they lie in distinct batches it is 292 + 448 = 740 B (13.616 Mbps, fifth row). These figures are evidence components, not complete protocol receipts. Full validators that already hold the entire canonical batch need not download per-payment paths. Wallet proof demand, cache hit rates, batch boundaries and distribution must be measured rather than assumed universal.

The architectural trade-off is between explicit portable evidence, reusable signed graph evidence and cheaper internal agreement with an additional checkpoint or proof. A batched signature can be efficient, but batching may increase time-to-proof and create a hidden dependency on the producer of the membership witness. Under an asynchronous schedule a signer-set bitmap without authenticated keys and exact signed statement is not enough. Under an epoch change, a proof needs the correct authority at the correct epoch. Report the CPU cost of verification including cold key caches, signature generation, aggregate construction and attack-induced invalid work. Report the cost of the complete proof in bytes, not only a signature.

### 10.3 Critical-path latency: normalize endpoints before comparing

For a deliberately simple serial model, measure from an already-authorized Send ready at an ingress proposer to the recipient obtaining a persistent credit proof. Set `w_s=w_r=50 ms`, `x_s=x_r=10 ms`, `v=20 ms` as invented local work allowances, one-way stable delay `d=50, 100, 125 ms`, and online recipient local processing/authorization `u=40 ms` (including local Send-proof handling before constructing the Receive). Define `k` as the additional number of sequential one-way WAN notification/proof-discovery legs before Receive construction: `k=0` for a co-located recipient, `k=1` for a pushed proof to a remote online recipient, or `k=2` for an immediate remote poll/response. These assume the Receive is then ready at the next ingress; any separate remote submission delay must also be added. The fixed `v` allowance covers local final-proof handling, not a remote proof-delivery leg. This is not a conversion of WAN RTT to consensus rounds. Real message delays differ across peers; queueing, execution, proof acquisition and recipient discovery can overlap. The model uses serial sums to expose dependency costs, not a universal lower or upper bound.

For two sequential ordered account transitions each with illustrative 3-delay order decision, **assuming** the ordered decision plus deterministic execution suffices to establish persistent effects and no extra certificate round is needed (otherwise add that time explicitly):

```text
T_split(k) = w_s + 3d + x_s + k*d + u + w_r + 3d + x_r + v
           = 180 + (6+k)d ms
T_split(0) = 180 + 6d ms  (co-located)
T_split(1) = 180 + 7d ms  (remote push)
T_split(2) = 180 + 8d ms  (remote poll/response)
```

For a hypothetical atomic one-operation payment with the same 3-delay order decision, fixed `w=50 ms`, `x=20 ms`, `v=20 ms`,

```text
T_atomic = 90 + 3d ms
```

For two independently persistent restricted fast-path decisions, model a 2-delay uniqueness/execution stage plus *one further assumed* evidence delay per operation; `T_fast_persistent(k) = 180 + (6+k)d`. This illustrative equality deliberately does not imply a result about the actual FPC path. A two-delay execution acknowledgment alone would instead produce `180+(4+k)d` in this serial shape, but is not a comparable persistent receipt. A same-cut candidate may pipeline the Receive after provisional Send evidence and finalize both with one executed outcome; its critical path must count construction, dependency propagation, commit and final proof. No fixed latency is assigned without a schedule that proves all those conditions.

| One-way `d` | Split persistent, local | Split persistent, remote push | Split persistent, remote poll | Split provisional, local (not persistent) | Atomic persistent, local |
|---:|---:|---:|---:|---:|---:|
| 50 ms | 480 ms | 530 ms | 580 ms | 380 ms | 240 ms |
| 100 ms | 780 ms | 880 ms | 980 ms | 580 ms | 390 ms |
| 125 ms | 930 ms | 1,055 ms | 1,180 ms | 680 ms | 465 ms |

All figures exclude separate client-to-ingress submission and final remote proof-delivery legs. For a matched remote endpoint, add the same final proof-delivery delay to both split and atomic cases (e.g., another `d` for a push); add any extra Receive submission delay to the split case if required by its topology. The intermediate notification cost `k*d` is specific to the split path. None is a predicted Zenon performance figure. Sweep `v`, notification policy, submission and proof delivery independently in physical benchmarks. Do not compare the provisional column to persistent results as if they had the same guarantee. Nor does FinWhale's `2d` ordering include every prior undecided slot, execution or wallet receipt. Under full asynchrony no fixed time bound is inferred. A fault-dependent optimistic path must be measured with fallback cases included, not averaged only over successful optimistic runs.

### 10.4 Offline recipients and accumulated claim stock

A split ledger can have an excellent confirmation time and a poor completed-payment time for recipients that rarely claim. Let `P_offer` be sustained successfully finalized Sends/s (not completed pairs), `alpha` the fraction creating deferred claims and `D` their mean claim residence time in seconds. Under steady-state conditions with finite mean residence time and stable arrival/departure rates, Little's law yields expected deferred stock `P_offer × alpha × D`. This is not a hard bound or proof of stationary behavior.

At 2,000 finalized Sends/s, 1% deferred and mean 24-hour residence, expected stock is 1,728,000 outstanding claims. At 160 B illustrative logical data per claim, this is 276.48 MB before indexes, tree nodes, write amplification, compression or temporary storage. At mean 30 days the same assumptions imply 51,840,000 claims and 8.2944 GB of logical data. Permanently unclaimed assets violate the finite-mean assumption and can grow without bound. A fee-free system needs a protocol-defined, economically accessible admission/retention approach; deleting unclaimed property on a local timer is not a solution. Automatic credit may remove this particular deferred-receive stock but create accounts, indexes, objects or credit delivery logs. Compare all persistent liabilities. Paper 05 will study availability and pruning; RFC-05 requires retaining or reconstructing every live validation dependency.

## 11. Transferable finality, restart and the epoch boundary

### 11.1 What should a Syrius wallet be able to prove?

A fully verifying node can derive execution from an authenticated ledger and the relevant state. A light verifier cannot treat an RPC server's successful transaction response as equivalent to that work. A proposed finality witness for wallet use must identify the network, protocol/epoch, authority, exact input or executed effect, canonical anchor, success/rejection disposition, asset, amount, recipient, relevant dependency or claim status and state/commitment context. The verifier must know which authority was valid at that point and how it is linked to its trust base. A Merkle inclusion proof against an arbitrary root authenticates only membership in that root. A signed root is not a proof that arbitrary historical execution was correct under a full-validator threat model. RFC-05 separates canonicality, validity, completeness and availability; follow its exact trust profiles.

Candidate witness interfaces:

| Witness | Strength | Cost/limitation |
|---|---|---|
| Quorum-signed executed result | Direct evidence under committee trust and exact signing rules | Signature collection, batch proof, authority history, possibly execution-before-signing cost |
| Signed canonical Momentum + result membership | Reuses a shared anchor and amortizes signatures | Wait for anchor; prove relevant executed result rather than input inclusion only |
| Raw signed DAG vote/decision witness | Reuses existing consensus evidence | May require many vertices and dependency history; transferability must be proved |
| Signature-free agreement + separately authenticated checkpoints | Potentially cheaper internal cryptography | Additional portable authentication layer, checkpoint delay and recovery assumptions |
| Validity proof over executed history | Can reduce trusted execution assumptions for a light verifier | Prover cost, proof verification, canonical history and complete-state availability remain separate |

This is why the latest signature-free work matters even if Zenon retains Ed25519 accounts. Removing consensus-layer signatures may improve some resource dimensions, but changes the mechanism through which a third party authenticates decisions. It does not by itself give post-quantum user signatures, secure key exchange or long-range protection. A threshold or aggregate signature under a classical curve is not post-quantum. Compare cryptographic horizons independently and account for any new checkpoint-signing committee as a real security component.

### 11.2 Reconfiguration cannot erase obligations

Suppose one epoch certifies a transaction, then committee membership changes. Even if every within-epoch quorum intersects, a cross-epoch quorum intersection proof does not follow from the same inequality. The participants, weights, keys and durable lock state may differ. Even the same identities may restart without the appropriate persisted metadata. A new epoch must obtain an authenticated predecessor state or proof of safe handoff that captures all previously promised irreversible effects. This applies to pending receivables, consumed-claim markers, outstanding reserved inputs and all effect dependencies. A quorum certificate that was valid in an old epoch is not sufficient authorization to consume the same state again in a new one.

A conservative handoff stops issuing new irreversible fast-path evidence, resolves or safely transfers every qualifying obligation, commits a canonical executed checkpoint and committee transition, and establishes new-node readiness. The exact mechanism need not be a global downtime interval if a proof supports pipelining; it must not leave a race between checkpoint contents and subsequently promised irreversible effects. This is a research contract inspired by the distinction in Lutris/FPC, not a proposal to copy either epoch-change algorithm. Stress 10% membership turnover from the RFC fixtures, adversarial skew, signer-key rotations, crash before durable lock and restart from a checkpoint that predates a fast certificate. Evaluate both honest online clients and a wallet returning after several epochs.

### 11.3 Finality language for users

Use terms that reflect the protocol statement: pending submission; authorized; provisionally executed; final incoming claim; final spendable credit; final rejection. An exchange may apply additional operational settlement or risk checks. No protocol should present an early FastPath notification as unconditional balance finality unless it meets the specified persistence, execution and transferability properties. An unsuccessful transaction with a final error should not be reported as a successful transfer. Avoid hiding these distinctions behind one attractive sub-second counter. Wallet proof acquisition and subsequent re-spend success must be benchmark endpoints.

## 12. Comparative decision matrix

The table evaluates engineering fit and missing obligations, not a weighted score or a ranking. Individual schemes can be combined only if composition is proved. Keep fault models explicit: original consensus papers generally use fixed identity committees, while Zenon research targets weighted stake and rotating membership; the latter requires additional proof, not arithmetic substitution.

| Candidate | Best reason to consider | Principal finality cost | Block-lattice compatibility | Falsifying observation |
|---|---|---|---|---|
| Optimized order-then-execute baseline | Minimal semantic migration | Two boundaries and possible waiting for global order | High in compatible execution mode | Fails latency or hardware targets despite optimization |
| Faster DAG or lane/cut order + executed outcome proof | Improves all ordered inputs including shared state | Ordering still not successful execution; proof/availability tail | Potentially high with a defined adapter | Cannot reproduce canonical outcomes or sustained cap |
| FinWhale-style total-order acceleration | Two-delay favorable ordering for shared and independent input | Fast quorum and slow-path coexistence; partial synchrony | Potentially high; requires weighted/reconfiguration adapter | Expected benefit disappears under realistic faults or fallback |
| Mysticeti-FPC-inspired account fast path | Restricted conflicts can finish before general ordering | Stronger persistence evidence, locks, epoch closure | Promising but substantial seam work | A final fast effect loses to ordered execution or reconfiguration |
| Momentum-Mahi v4 as published | Integrates native account semantics with asynchronous ordering goals | The precise certification/projection bridge is unresolved | Explicit design intent; new semantics | Admissible execution trace violates a promised final credit |
| FastPay-inspired automatic credit | Offline recipient need not author a claim | New credit/sequence/contract and recovery semantics | Material transaction-model change | Credit duplicates, balance races, weaker economic or validation model |
| Owned-object interface | Finer-grained owner-local parallelism | Object lifecycle, shared input and witness management | Material transaction-model change | Migration or state overhead erases workload advantage |
| Signature-free internal ordering with portable checkpoint | Lower reliance on consensus signatures | External proof path and checkpoint trust/latency | Orthogonal to account model | Wallet/restart proof costs or trust changes erase gain |

The locked Paper 02 comparison of dense/sparse/compact/lane evidence is orthogonal to this matrix. A compact dense ordering engine may beat sparse ordering on a particular link, yet still have slow spendable credit. A sparse engine may sustain a larger committee while requiring more proof retrieval. A fast-path variant may reduce independent payment latency but make recovery and epoch transitions much more complex. There is no justified blanket preference for any combination. The end-to-end outcome is the relevant engineering frontier.

## 13. Experimental and adversarial charter

Use RFC-00/02/03/04/05 and Paper 02's D01–D10 as binding reference assumptions for comparable experiments, not evidence that targets are achieved. Include the 100/200/400-identity and specified unequal-weight fixtures, equal-weight controls, 20% adversarial stake sensitivity and 10% turnover. For a protocol proved only with identity faults, test its stated model and mark the weighted case as a separate unproven candidate. Test load at 250/1,000/2,000 completed payments per second, with separate offered/admitted/ordered/executed/finalized/credit counts. Run same payment semantics and resource profiles; report any deviations. The reference is a full independently validating Pi 5 with 8 GB RAM and shaped 100/25 Mbps links including realistic loss, 100–250 ms RTT and recovery traffic. Distinguish testbed participants, relay nodes, worker nodes, proof generators and clients; scale tests may need emulated participants but cannot prove all nodes meet physical limits.

| Gate | Falsifiable test | Required evidence before advancement |
|---|---|---|
| F01 — Finality contract | Compare each claimed fast decision against explicitly defined uniqueness, execution, persistence and wallet predicates | Versioned signed statements, verifier and safety assumptions; no undefined finality label |
| F02 — Conflicting same-height inputs | Construct fully admissible Momentum-Mahi slot/wave/worker/cut schedules with delayed competing Send | Proof or executable trace with all prior decisions and certificate visibility; no incompatible final effects |
| F03 — Validity and admission | Overdraft, missing predecessor, wrong receiver, stale ack, duplicate claim, insufficient Plasma, reservation overflow | Deterministic success/rejection with conservation and no spendable invalid credit |
| F04 — Dependency closure | Send → Receive → re-spend and mixed shared-state calls under same cut and across cuts | Canonical serial oracle, exact dependencies, closure under persistent effects, resource/cap agreement |
| F05 — Lock recovery | Split votes, client crash, delayed hidden quorum, validator restart before/after durable write | No contradictory certificates; account-local progress under declared recovery assumptions |
| F06 — Epoch transfer | Last-moment fast execution/certification, 10% churn, key rotations and lagging restart | Finalized effects never lost, new epoch authenticates complete state, tentative effects clearly marked |
| F07 — Offline and hot-account workload | Same-value online/offline payment and high-contention tests for split, sponsored/batched, atomic, object and automatic-credit comparators | Equal economic outcome; measured claim stock, storage, bytes, latency, authorizations and migration delta |
| F08 — Transferable proof | Wallet from trusted genesis/checkpoint obtains and validates valid, invalid, stale and conflicting evidence | Exact authority, outcome, dependency and proof trust model; record byte/CPU/latency and service cost |
| F09 — Fast/slow consensus composition | FinWhale quorum sweep and optimistic/async/partial-order failure paths; combine with executed-result anchor | Same safety/validity contract; conditional latency and fallback incidence measured; no theorem transfer by name |
| F10 — Integrated physical envelope | Full nodes, concurrent receipt generation, relays, recovery, churn, invalid work and proof queries | All RFC-00 caps measured including tails, sustained goodput, per-role cost, 24h write/power/compaction, no hidden infrastructure |
| F11 — Compatibility and migration | Differential replay against existing serial reference and prospective deterministic oracle; migrate pending and consumed claims | Bit-identical historical path or explicit versioned semantic change with complete conservation and recovery vectors |
| F12 — Irreversible UX | Merchant accepts then immediately re-spends after each labeled proof stage; inject failover and epoch boundary | No false positive final-spendable indication; measured time-to-usable-proof and dependent spend success |

### 13.1 Stages and experimental controls

1. **Specification:** define finality predicates and state interface for each candidate, pin source revisions and enumerate failure models. F02 should first attempt a complete hybrid schedule, or prove an invariant excluding the conditional local trace in §8.1. Do not use the toy model as a substitute for that work.
2. **Small adversarial models:** exhaust small committee and account histories including crashes, equivocations, delayed votes, concurrent fast/slow path and epoch transitions. A bounded state exploration that finds no violation is not a general proof. Require a proof appropriate to unbounded operation and any weighted/generalized model.
3. **Compatible reference implementation:** compare current serial execution to optimized compatible path; separately implement versioned prospective serial oracle. Log exact input and outcome bytes and relevant state; local I/O failure pauses rather than generating canonical rejection (RFC-04).
4. **Instrumented prototypes:** compare executed-proof path and every latency milestone under equal offered workload and network regime; include p50/p95/p99 and censored/stalled operations. Count offline users separately and report unconditional and conditional outcomes. A low p99 computed after dropping stalled transactions is invalid.
5. **Integrated validation:** rerun at physical resource limits with actual encodings, payload/dissemination/recovery, external proof service and archival costs. Publish raw results, negative runs, source manifests, hardware and traffic scripts. Record separate consensus decision, Send final claim, Receive final credit, proof observed and dependent spend accepted times. Benchmark both comparable steady-state and adverse conditions without cherry-picking favorable fast paths. Record actual client-to-proposer delay.

No F01–F12 gate has been empirically cleared in this draft. The small Appendix A trace and arithmetic checks are completed analytical exercises only. These gates refine R06/R07 from Paper 01 and the finality seam in Paper 02 without superseding any locked RFC gate.

## 14. Conclusion and handoff

The Network of Momentum's account-chain model is a valuable starting point because it makes independent authorship and causal relationships explicit. That does not establish its optimality for payments. Split Send/Receive can provide useful control over claims and account histories, but it exacts a second authorization, proof and resource lifecycle. Automatic credit and owned objects are legitimate comparisons under equal economic and verification assumptions. Their costs are different, not zero.

The most important principle is that a vote proves the statement for which it was cast. No graph topology, quorum size or signature format converts a uniqueness certificate into persistent executed credit without a correct interface. Mysticeti-FPC shows why execution and epoch-persistent finality can differ. FinWhale shows how a different fast path can accelerate general ordering without the same transaction restriction, at a conditional fast-participation cost. The newest signature-free research asks how much cryptography internal agreement really needs; external verification must remain a separate explicit design objective. Momentum-Mahi merits continued investigation, and its certification/projection seam is a concrete place to test and improve the proposal.

The research trajectory is now clear:

| Next paper | Question carried forward from this paper |
|---|---|
| 04 — Consensus Without Clocks | How do fast/slow commit, timeout, fallback, random coin, weighted committee and epoch-closure mechanisms preserve these exact finality predicates under delayed and selective delivery? Which liveness assumptions are essential? |
| 05 — The Architecture of Availability | How do Sentinels ensure payload, vote and live claim dependencies are recoverable for execution, proof construction and pruning, under the same hardware envelope? |
| 06 — Architectural Convergence | Which complete consensus + transaction + execution + availability + verification combination actually meets the target, and what is the engineering migration price? |

Paper 04 should distinguish partial synchrony with post-GST progress from randomized asynchronous progress with eventual delivery, inspect Steelhead and the exact repaired Mysticeti variant, and test whether the proposed Momentum-Mahi hybrid's decision and fallback rules compose. Paper 05 must not assume a certificate implies retrievable executed state. Paper 06 can reject every candidate if necessary. A defensible architectural decision is a comparison of independently verifiable, persistent economic effects and measured infrastructure cost, not a vote for the newest paper.

---

## References and evidence notes

[1] **BASELINE:** TminusZ, *The Evolution of the DAG*, v1.0, and *Dense vs. Sparse*, v1.0, Frontier DAG Engineering, December 3, 2026. Reopened local locked Markdown documents, particularly Paper 01 §§5.1, 9–13 and Paper 02's transaction-interface discussion and D01–D10. These are independently reviewed research baselines, not experimental proof.

[2] **BASELINE/CODE:** TminusZ, *The Network of Momentum: Architectural Renaissance*, v1.0, RFC-00 §§5, 10; RFC-04 §§3–4, 10; RFC-05 §§3–7, 9; Implementation Reconciliation Report v0.2. Reopened relevant local Markdown sections. Supplied `go-zenon-v1-main.zip`, ZIP comment `124b4ced598e39431c4238c963b331a33f3d1d06`; code locations in §3.1. Archive provenance is not independent evidence of deployed revision. Community whitepaper mirror: https://tools.zenon.tv/docs/whitepaper (primary text represented by community mirror; historical lineage in Paper 01). No new complete code audit or execution test was undertaken.

[3] **PRIMARY:** Mathieu Baudet, George Danezis, Alberto Sonnino, *FastPay: High-Performance Byzantine Fault Tolerant Settlement*, AFT 2020, https://arxiv.org/abs/2003.11506 ; primary PDF https://arxiv.org/pdf/2003.11506 . Inspected §§4.1–4.3, Fig. 2, selected §5 text. Not a theorem audit of all sharding/Primary interactions or reconfiguration. No numerical throughput adopted.

[4] **PRIMARY:** Sam Blackshear et al., *Sui Lutris: A Blockchain Combining Broadcast and Consensus*, CCS 2024, https://arxiv.org/abs/2310.18042 ; https://docs.sui.io/paper/sui-lutris.pdf . Inspected §§3.2–3.3, 4.2–4.3 and selected proof text. The document's defined effects-certificate terminology is not automatically equivalent to this paper's local labels. No production-code verification.

[5] **PRIMARY:** Kushal Babel et al., *Mysticeti: Reaching the Latency Limits with Uncertified DAGs*, NDSS 2025, DOI 10.14722/ndss.2025.240929, https://www.ndss-symposium.org/wp-content/uploads/2025-929-paper.pdf . Inspected §IV and selected §V text, particularly Figs. 5–8 and the epoch-close mechanism. Distinguish C and FPC; paper's deployment evidence concerns C. No independent theorem proof or production-code audit. Later liveness work [6,10] is relevant.

[6] **PRIMARY:** Razya Ladelsky and Roy Friedman, *FinWhale: An Optimally Resilient 2 Rounds Terminating DAG Protocol*, DISC 2026, published November 2, DOI 10.4230/LIPIcs.DISC.2026.2, https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2026.2 . Conference PDF: https://drops.dagstuhl.de/storage/00lipics/lipics-vol397-disc2026/LIPIcs.DISC.2026.2/LIPIcs.DISC.2026.2.pdf . Inspected system model, repaired Mysticeti/push pacemaker, direct/indirect/skip rules and selected safety lemmas. Liveness is deferred to the full version in the proceedings; https://arxiv.org/abs/2606.26292 full PDF was inaccessible. No theorem-level endorsement, implementation benchmark or stake-weighted adaptation.

[7] **WATCH:** Dakai Kang, Suyash Gupta, Dahlia Malkhi, Mohammad Sadoghi, *HotStuff-1: Linear Consensus with One-Phase Speculation*, SIGMOD 2025, https://arxiv.org/abs/2408.04728 . Primary abstract and PDF landing content available; detailed prefix-speculation proof not inspected in this pass. Acquisition target, not a ranked result.

[8] **WATCH:** *Steelhead: Interleaving Partially Synchronous and Asynchronous Commit Rules on a Shared DAG*, September 2026 preprint, https://arxiv.org/abs/2609.30163 . Primary abstract inspected; full composition theorem and latest revision still require acquisition and audit. Paper 04 target. No inference about Momentum-Mahi compatibility.

[9] **WATCH:** Fatima Elsheimy et al., *Cadence: Extreme Pipelining with Multiple Concurrent Proposers*, July 2, 2026 preprint, https://arxiv.org/abs/2607.02275 . Primary abstract inspected; full slot and bounded outstanding-work arguments not audited. Simulation results are not measurements of native payment execution. Paper 04/06 target.

[10] **WATCH:** *Mechanized Safety and Liveness Proofs for the Mysticeti Consensus Protocol under the LiDO-DAG Framework*, IEEE S&P 2026. Proceedings record https://www.computer.org/csdl/proceedings-article/sp/2026/606500a149/2bojvcxTanK ; artifact https://zenodo.org/records/17345693 ; author publication https://www.cs.yale.edu/flint/certikos/publications/sp26.html . Records inspected; full mechanization not executed or re-audited. Paper 04 target; FinWhale directly documents its own repaired pacemaker basis.

[11] **BASELINE/WATCH:** Nikita Polyanskii, *Vantage*, arXiv:2608.16504v2, https://arxiv.org/abs/2608.16504v2 . Retain RFC-05's limitations; no primary proof inspection in this pass or full-network post-quantum claim.

[12] **PRIMARY (limited):** Antonio J. Fernández-Pinto, Manuel Bravo, Gregory Chockler and Alexey Gotsman, *Optimal Signature-Free Consensus Made Simple*, arXiv:2611.41761, posted November 30, 2026, https://arxiv.org/abs/2611.41761 . Primary text §§1–2 inspected; author manuscript lists OPODIS December 9–11, 2026 (future relative to cutoff). Treat as current pre-conference manuscript, not independently validated theorem/benchmark. The remainder of the proof and a portable checkpoint interface are outstanding.

[13] **BASELINE:** Philipp Jovanovic et al., *Mahi-Mahi: Low-Latency Asynchronous BFT DAG-Based Consensus*, IEEE ICDCS 2025, https://arxiv.org/abs/2410.08670 . Paper 01's inspected reading and primary abstract reconfirmation retained; full HTML access failed in this pass. Detailed overlapping-wave/liveness analysis reserved for Paper 04; not the same specification as Momentum-Mahi.

[14] **SPEC:** 0x3639, *Zenon Consensus Upgrade*, Momentum-Mahi v4, https://github.com/0x3639/zenon-consensus-upgrade/tree/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd . Commit `e59730ae0a59ae3c62cc815de264ca5cb67e3ddd`, associated tree `d27c7c89bf0ca1771088f7d7dc481b408a11f3e4`. Reopened pinned sources and individual blob identifiers in §8: [uncertified Meta-DAG §§4–5](https://github.com/0x3639/zenon-consensus-upgrade/blob/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd/website/docs/specification/uncertified-meta-dag.md), [Virtual Momentum projection §1](https://github.com/0x3639/zenon-consensus-upgrade/blob/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd/website/docs/specification/virtual-momentum-projection.md), [Sentinel routing and availability](https://github.com/0x3639/zenon-consensus-upgrade/blob/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd/website/docs/specification/sentinel-workers-and-routing.md). No claim of implementation correspondence or full hybrid counterexample. Citation erratum for RFC-05 recorded in Paper 02; the locked RFC is unchanged.

---

## Appendix A — Reproduce the analytical tables and conditional projection trace

Python 3, standard library only. This toy model checks the arithmetic in §§7 and 10, verifies the minimum quorum intersection for the four-node example and constructs the local causal-history trace of §8.1. It checks strong parent cardinality, self-parenting, the exact simplified vote condition and deterministic same-height selection. It deliberately does **not** model the full Momentum-Mahi commit rules, batch certificate validation, home routing, network timing, signatures, account execution, epochs or all prior cuts. The supplied account candidates are assumed individually valid against a common parent. The trace shows a conditional projection failure, not that every (or any particular) real consensus execution reaches that cut. It is a falsifier of a logical implication in isolation, not an audited implementation exploit. Extend with the complete pinned spec before making a stronger claim.

```python
from itertools import combinations
from math import isclose, ceil

h = 1.15

def wire_mbps(rate, byte_count):
    return rate * byte_count * 8 * h / 1e6

# 7.1 FinWhale exact identity-model examples
for n, f, p in [(100, 33, 1), (100, 27, 10),
                (99, 20, 20), (164, 33, 33)]:
    assert n == 3*f + 2*p - 1 and 1 <= p <= f
    q = ceil((n+f+1)/2)
    assert q == 2*f+p and n-p >= q
    print('finwhale', n, f, p, q, n-p)

# 10.1 Payload
for P in [250, 1000, 2000]:
    print('payload', P, [round(wire_mbps(P, b), 6)
                         for b in [690, 345, 500, 690]])
assert isclose(wire_mbps(2000,690),12.696)
assert isclose(25-wire_mbps(2000,690),12.304)
assert isclose(2*wire_mbps(2000,690),25.392)
assert isclose(wire_mbps(2000,500),9.2)
print('write budget', 150e12/(365*86400*2000))

# 10.2 Evidence; hypothetical exactly 400 equal identities
n, q = 400, 267
plain = q*64
agg = 96+ceil(n/8)
path = 7*32
assert plain == 17088 and agg == 146 and path == 224
for b in [2*plain, 2*agg, 2*agg/100, 2*path, 2*agg/100+2*path, agg+2*path, 2*agg+2*path]:
    print('evidence', b, wire_mbps(2000,b))
assert isclose(wire_mbps(2000,2*plain),628.8384)
assert isclose(wire_mbps(2000,2*agg),5.3728)
assert isclose(wire_mbps(2000,2*agg/100),0.053728)
assert isclose(wire_mbps(2000,2*path),8.2432)
assert isclose(wire_mbps(2000,2*agg/100+2*path),8.296928)
assert isclose(wire_mbps(2000,agg+2*path),10.9296)
assert isclose(wire_mbps(2000,2*agg+2*path),13.616)

# 10.3 Illustrative serial critical paths
expected = [(480,530,580,380,240),(780,880,980,580,390),(930,1055,1180,680,465)]
for d, row in zip([50,100,125], expected):
    values = (180+6*d,180+7*d,180+8*d,180+4*d,90+3*d)
    assert values == row
    print('latency',d,*values)

# 10.4 Little's law, stable finite-mean deferred claims
for days in [1,30]:
    N = 2000*0.01*86400*days
    print('claims',days,int(N),N*160)
assert 2000*0.01*86400 == 1728000

# 4: local quorum-intersection lemma, equal identities
validators = ['B','H1','H2','H3']
quorums = list(map(set,combinations(validators,3)))
assert min(len(a & b) for a in quorums for b in quorums) == 2
assert all((a & b) - {'B'} for a in quorums for b in quorums)

# 8.1: DAG local trace, genesis reference abstracted away
# Vertex key is (round, author); payloads are (conflict key, hash).
G = {}
K = ('alice', 7)
S, Sp = (K,'S'), (K,'S-prime')
def add(r, author, parents=(), payload=()):
    key=(r,author)
    assert key not in G
    assert len(set(parents)) == len(parents)
    assert all(p in G and p[0] < r for p in parents)
    if r>1:
        assert parents[0] == (r-1,author)
        assert len({a for rr,a in parents if rr == r-1}) >= 3
    G[key]=(tuple(parents),tuple(payload))
    return key

def ancestors(key):
    seen={key}
    todo=[key]
    while todo:
        for p in G[todo.pop()][0]:
            if p not in seen:
                seen.add(p); todo.append(p)
    return seen

def summary_set(key):
    return {b for v in ancestors(key) for b in G[v][1]}

b1=add(1,'B',payload=[Sp])
s1=add(1,'H1',payload=[S])
h2=add(1,'H2'); h3=add(1,'H3')
for a in ['H1','H2','H3']:
    selfp=(1,a)
    add(2,a,[selfp]+[p for p in [s1,h2,h3] if p!=selfp])
b2=add(2,'B',[b1,s1,h2])

def votes(v,proposal,block):
    return (v[0]==proposal[0]+1 and proposal in G[v][0]
            and block in G[proposal][1]
            and not any(k==block[0] and hh!=block[1]
                        for k,hh in summary_set(v)))
vs={a for a in validators if votes((2,a),s1,S)}
assert vs=={'H1','H2','H3'}
assert len(vs)>=3
cut=add(3,'H1',[(2,'H1'),(2,'H2'),b2])
assert {S,Sp} <= summary_set(cut)
# Assume this cut is uncommitted and both input candidates exist.
chosen={}
for key in sorted(ancestors(cut)):
    for conflict,hh in G[key][1]:
        chosen.setdefault(conflict,hh)
assert chosen[K]=='S-prime'  # projection discards the certified S
print('conditional projection: certified',S,'retained',chosen[K])
```

## Appendix B — Independent hostile-review charter

Review the actual manuscript, not the author's intended argument. Do not score basic terminology as a research result. The requested review should identify blocking defects, major issues and minor hygiene corrections with exact section/line references and falsifiable disposition requirements. In particular:

- Check the finality predicate taxonomy against the cited primary papers and the actual Go v1 verifier. Identify any conflation of admission, consensus, speculative execution, persistent credit or proof visibility.
- Reproduce the arithmetic and the local DAG trace. Attack the trace's admissibility assumptions; either construct a fully reachable conflicting cut schedule or specify why the complete rules prevent one. Check account conflict, batch, parent, slot and prior-state assumptions. Require any proposed repair to avoid nondeterministic reliance on local knowledge.
- Audit the FinWhale parameterization, honest-leader/post-GST conditions, quorum interpretation and evidence boundary. Verify that no identity theorem is silently generalized to stake. Check FPC's execution versus persistence and reconfiguration conditions.
- Challenge both the split-account and automatic-credit/object competitors: require equivalent economic output, authorization, feeless admission, hot-account and offline-recipient workload, storage and replay obligations. Identify missing costs that asymmetrically favor one candidate.
- Check framed versus raw bytes, proof serving roles, signature sizes, serialization and timing endpoints; reject extrapolations from toy arithmetic to Pi benchmarks. Ensure deferred-claim stock assumptions are explicit and no liveness claims use bounded wall-clock time in full asynchrony.
- Review the literature evidence labels. WATCH entries must not drive a recommendation. The primary sections inspected are not independent theorem proofs. Flag material omitted primary research within the stated finality scope, not all of Paper 04 or 05.

## Appendix C — Independent review disposition and promotion record

**December 3, 2026 — ACCEPT WITH MINOR REVISIONS.** The independent review of v0.1 found no blocking defects, reproduced the analytical results, accepted the conditional trace at its stated scope and cleared promotion after the specified revisions, without another review cycle. This record documents the author’s implementation of those changes; it is not a new independent audit of v1.0.

| Finding | Disposition in v1.0 |
|---|---|
| M1 — Batch certificate versus wallet inclusion path | §10.2 and Appendix A now account for combined amortized evidence and cold-wallet certificate retrieval, explicitly excluding remaining receipt metadata. |
| M2 — Remote recipient notification | §10.3 and Appendix A distinguish local, remote push and remote poll paths; separate submission and final proof delivery remain explicit additional costs. |
| N1 — FinWhale tight-bound condition | §7.1 notes the additional leader-consistency requirement and relaxed-bound alternative. |
| N2 — Projection tie-break | §8.1 explains arrival-independent candidate selection conditional on the first uncommitted cut, without claiming reachability or rollback of committed state. |

**Disposition:** Accepted research baseline v1.0 under the reviewer’s stated promotion conditions. No F01–F12 gate is empirically closed, no consensus or transaction representation has been selected, and no earlier baseline document or repository content has been changed. The revised Appendix A arithmetic and conditional trace are regression-checked, not a full protocol simulation.
