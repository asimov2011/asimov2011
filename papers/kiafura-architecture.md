# Kiafura: An Externalized Reasoning Architecture

Carmelo Fiorilla (ORCID: https://orcid.org/0009-0008-9952-1477), Independent researcher. Preprint, 9 November 2026. License: CC BY 4.0.

- DOI: https://doi.org/10.5281/zenodo.24063718
- Zenodo record: https://zenodo.org/records/24063718
- PDF: https://asimov2011.github.io/asimov2011/kiafura-architecture/kiafura-architecture.pdf
- HTML page: https://asimov2011.github.io/asimov2011/kiafura-architecture/

## 1 Introduction

Kiafura<a href="#fn1" id="fnref1" class="footnote-ref" role="doc-noteref"><sup>1</sup></a> is an architecture for a machine that reasons without tokens and without text. It was conceived for a need. Reasoning systems today grow by scaling a single model, in which memory, knowledge, control and the reasoning itself share the same weights; every answer is paid for by running all of them again, and the energy this requires keeps rising, to the point that access to it is becoming a matter of contention between companies and between states. Kiafura takes a different path: it keeps what it has learned instead of recomputing it, so that reasoning can run on small models over a large, explicit memory, at a fraction of the energy. Hypothesis 15.1 states this aim in a form that can fail.

The architecture is drawn in Figure 1. Its memory has two spheres built on one principle, raw and immutable knowledge kept in a *Volume* and continuously reorganised in a *Surface*: a static sphere for what the machine knows and a dynamic sphere for the project at hand, with no context window (Section 3). *Mengoli*, the machine’s external attention, draws from each Surface the small tangent plane the current step needs; the intersection of the two planes is the here-and-now, where *Osmosis* brings the problem into resonance with the tools and knowledge that apply (Section 4). *DSD* refines candidates by small steps driven by the residual, an identifier chooses among answers that all fit the evidence, and a gate lets out only what has been verified, or names its abstention (Sections 5 and 6). *Sleep* reorganises memory offline and the *dream* produces verified tasks with known answers (Section 7). A contract lets what the machine solves and verifies in a project become part of what it knows, so that it is designed to improve with use instead of being retrained (Section 8).

Language models have a precise place in this design. They are not the engine but the engineer: they help build the machine, tune it and step out, and at the boundary they translate between the world and the machine’s internal language, without the right to reason. Learned functions are left to very small, replaceable models; the cognitive cost is paid offline where the correct reference is known, and the online cost is kept as low as the problem allows.

Reasoning Theory (RT) asks what is the least a system needs in order to reason. RT proves which functions cannot be removed, identification apart from fit, a gate between candidates and claims and an evaluation boundary, adds grammar extension for transformational novelty under a stated conjecture, and conjectures where the cost of reasoning stops falling. Kiafura gives each of those functions an organ of its own; its other organs answer the limits of today’s systems and their energy cost. Table 3 gives the correspondence line by line. The proofs are in RT and are not repeated.

Kiafura is a design, not a finished system. A small part of it was built and measured on ARC-AGI-2, in ARC Prize 2026 <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>. This paper describes the whole machine and states, organ by organ, how much of it exists.

<figure id="fig:hero">

<figcaption><strong>Figure 1.</strong> The organs of Kiafura, coloured by the term of the cost floor each acts on. Green organs shorten the part of the answer that memory does not already supply; red organs supply or reduce the information needed to choose among compatible answers; blue organs keep the budget and the evidence honest; the purple organ extends the grammar when the current one cannot control the residual. Italic labels name the result of Reasoning Theory (RT) each organ answers. Mengoli (task-conditioned retrieval) and Osmosis (local reasoning in the retrieved intersection) are defined in Section 4, Dialectikos (synthesis of conflicting demonstrations) in Section 5, Blink (reorganisation of the Surfaces) in Section 7. <em>(Diagram; see the PDF: <a href="kiafura-architecture.pdf">kiafura-architecture.pdf</a>)</em></figcaption>
</figure>

##### Contributions.

1.  A reasoning architecture, described organ by organ, in which memory, control, verification and budget are explicit organs, language models only translate, and, where an organ answers a result of Reasoning Theory, the source is named (Sections 2, 3, 4, 5, 6, 7 and 10).

2.  A memory with no context window: two spheres on one principle, raw immutable knowledge and its continuous reorganisation, one for what the machine knows and one for the project, with the here-and-now as the intersection of their tangent planes; one artifact format for both, so that learning is a change of scope (Sections 3 and 4).

3.  A contract under which verified project experience becomes general knowledge, answering each open point of the design’s own gate, so that the machine is designed to improve with use instead of being retrained (Hypothesis 8.1; Section 8).

4.  An ordering of the static memory by the function each content serves, with identification priors and exclusions kept as explicit artifacts (Section 3.1); real-time reorganisation that keeps the machine deterministic (Section 7); a trace that makes availability, identification quality and the number of compatible classes countable on every task (Section 12.1); and an admission rule that keeps an organ only if it lowers one of the two terms of the cost floor (Section 13).

5.  A complete project followed from start to finish (Section 9), and a per-organ inventory of what is built and what each organ must show to stay (Sections 14 and 15).

Place in the series & Reasoning Theory is a theory of reasoning: what any reasoner must contain and what reasoning costs <span class="citation" cites="fiorilla2026rt">(Fiorilla 2026a)</span>. Kiafura is an architecture designed to overcome the limits of today’s systems and to reason with far less energy (this paper). *A Fragment of Kiafura on ARC-AGI-2* reports the small part of Kiafura built and measured in ARC Prize 2026, whose tasks offered the right conditions <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>.  
Starting point & A need, reasoning that keeps what it has learned instead of recomputing it, at a fraction of the energy; a constitution and a full specification of the machine; the functions and the cost floor of Reasoning Theory (RT); and a built fragment that compiled verified operational memories and emitted only what it could verify <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>.  
Done & The full design: two spheres without a context window, tangent access, DSD with noise shaping, the gate and the identifier, real-time sleep and the dream, the constitution, and the contract by which experience becomes knowledge (Sections 2, 3, 4, 5, 6, 7 and 8). The fragment that exists: operational memory, search backbone, verifier and fail-closed gate, process trace and lossless typed graphs (Section 14).  
Expected & That the machine improves with use at frozen code; that it reasons at a fraction of the energy of a monolithic model with a memory that grows at bounded active cost and no unsupported claim; that a small organ trained on its own verified material closes the choice among compatible answers (Hypotheses 8.1, 6.1 and 15.1).  
Unknown & Whether a small graph-native core suffices for transformational novelty; how deep the dataset behind the static memory must be; the exact form of the small model that reorganises the Surfaces; how far the online cost falls once the whole machine runs (Section 14).  
Next & The identifier, trained first on the fragment’s own verified labels and later on dreamed tasks; then the promotion contract on a stream of projects; then tangent access and sleep on a growing memory; then the generative organ under the minimum-sufficient-organ rule (Section 15).  
Worth doing & For anyone building a reasoner: keep the choice among compatible answers as a separate organ and its priors as explicit memory, record the class of every candidate, let verified experience update memory under a reuse proof, and admit an organ only when it moves one of the two terms of the floor (Section 3.1 and Sections 8 and 13).  

## 2 Principles

Kiafura is defined first by what it refuses to do and by the rules every organ obeys. These rules are decisions for the design, not results; they are binding on the machine and are chosen because RT, or the cost of violating them, makes them the cheapest way to meet its requirements.

##### Language models as transducers, without the right to reason.

Natural language is a boundary modality: RT does not require the reasoning state to be language (source: RT, Proposition 2.2). Language models are part of Kiafura as its transducers to and from the external world: one translates a request, a document or an observation into the machine’s internal language, the other translates the machine’s verified state back into prose. They belong to no reasoning loop and hold no epistemic authority: no label, judgement or training signal inside the machine comes from them. Both the raw input and its translation are kept in the project’s Volume, linked, so a mistranslation can always be traced and redone from the original. The audit test is that every decision of the machine can be reproduced from its internal language alone, without the transducer; a transducer that secretly does the reasoning fails it.

##### A tokenless native state.

The internal reasoning state is a typed, hierarchical causal hypergraph that carries the operational description of a solution in seven coordinates (source: RT, the Solution Vector, Definition 7.1): representation, executable graph, bindings, control, residual, verification and resources. Tokenless means only that no stream of natural-language tokens is the native state; graph symbols, identifiers, discrete actions and numerical vectors remain allowed. The whole path, retrieval, generation, control, execution, attribution of the residual, verification and consolidation, stays on the graph.

##### Determinism and audit.

With the same input, memory release, configuration, budget and declared seed, the machine produces the same states, decisions, answer and provenance, bit for bit. Every stochastic component is optional, seeded, logged, comparable with a deterministic counterpart and without authority over truth. Every decision can be reconstructed at any time: memory is append-only and lossless, the audit register is separate from memory, and its only canonical language is a typed, versioned trace format. Provenance distinguishes entity, activity, agent and derivation; a free-text field does not satisfy it.

##### Verified-only memory.

Nothing enters operational memory without provenance, reproducible execution, verification, an epistemic status and a contamination check. Negative knowledge is kept as well: falsified hypotheses, failure conditions, incompatible methods, limits of transfer.

##### Memory without a window.

Memory is unbounded by design, not physically infinite: it is not bounded in advance by the design or by a parameter count, it grows without retraining the system and without losing history, and it is reached at local cost. Online work per task must not grow with the size of memory; writing, indexing and sleep have a cost that is counted and amortised.

##### Energy as the measure, CPU as the aim.

The constitutional measure is total energy per unit of verified capability over the life cycle, amortised over reuse: discovery, distillation, verification, storage, activation and adaptation all count, and moving cost from online work into sleep does not count as saving it. Because knowledge and reasoning are kept in memory and delivered on demand, the active reasoner can be small; the aim is a runtime that runs on ordinary processors. Whether it does depends on the reasoner the programme identifies (Section 10): accelerators may be used to train small components or run ablations, and running on a processor is preferred, not imposed, wherever the required capability allows it.

##### Write once, reuse always.

Every element is written once, at the most general level compatible with its contract, and reused afterwards: the trace language, the epistemic states, provenance, the two spheres, tangent access, the controller, the verifier, the governor and the protocols. The rule reuses functional contracts; it does not oblige the machine to keep a worse implementation.

##### Build whole, test progressively.

The machine is built complete, because every function the theory names is needed, but no organ is kept on faith. Each has a reality gate, the measurable thing it must produce, checked at three levels: *intrinsic*, the organ produces its artifact correctly; *linked*, the consumer actually uses that artifact; *causal*, removing the organ worsens solved tasks or work end to end. Only the causal level promotes an organ. An organ that fails its gate is not deleted: the register of awakenings records the failure, its diagnosed cause, the condition under which retrying is worthwhile, and the obligatory retest when that condition is met. Before any search, the machine measures which targets are reachable in its action space and how far they are; a target outside that space calls for new general actions, not for more budget. And before adding an organ, it checks that the organ is not an existing one under another name: twenty-two candidate organs were reduced to ten in this way. Figure 1 draws them with two organs added later, the identifier and the generative organ; the remaining rows of Table 3 are their sub-components and supporting assets.

| Rule                                   | What it fixes                                                                                     | RT result served                       |
|:---------------------------------------|:--------------------------------------------------------------------------------------------------|:---------------------------------------|
| Transducers do not reason              | language models translate at the boundary; reasoning on the machine’s own state                   | C8 (language as interface)             |
| Tokenless graph state                  | the seven-coordinate solution on a typed causal graph                                             | substrate neutrality of the definition |
| Determinism, audit                     | same inputs give the same states and provenance; every decision replayable                        | A10, Thm 4.3                           |
| Verified-only memory                   | nothing enters memory without verification and status                                             | Prop. 4.2                              |
| Memory without a window                | growth without retraining; local access cost                                                      | Props 5.1, 7.2; C10                    |
| Energy over the life cycle; CPU as aim | joules per verified capability, amortised over reuse; a small reasoner that can run on processors | Prop. 5.1, C2                          |
| Write once, reuse always               | each contract written once at the most general level                                              | Prop. 5.1 ($D/n$ as a rule)          |
| Reality gates                          | intrinsic, linked, causal; reachability before search                                             | Thm 5.1, C1                            |

**Table 1.** The constitution of the machine and the result of Reasoning Theory each rule serves.

## 3 Memory: two spheres, no context window

Memory is not the reasoner. It is the part of the circuit that avoids paying again for work already done. In a monolithic model what the system knows is held in its weights and what it is working on is held in a context window; in Kiafura both are held in explicit, deterministic memory, and there is no window at all.

> **Definition 3.1 (Volume and Surface).** A *Volume* is raw knowledge: kept losslessly, append-only and immutable, and indefinitely long. A *Surface* is the continuous, dynamic reorganisation of that knowledge: a versioned structure derived from its Volume, with provenance back to it, that can always be regenerated from the Volume, a seed and a release. Keeping something in a Volume does not make it true.

Kiafura has two spheres built on this one principle (Figure 2). They differ in what their Volume holds and in how long they live, not in how they work.

##### The static sphere: what the machine knows.

Its Volume is the selected body of knowledge the machine is given: knowledge about reasoning and problem solving, methods, solved problems, explanations, documents and papers, examples, scientific and technical knowledge, protocols and cases, in original or canonical lossless form. In the ARC domain it is tasks, grids and demonstrations. Its Surface is the reorganisation of that knowledge into a form the reasoner can activate: executable rules and procedures, invariants and schemas, principles, links between forms of problem and modes of solution, and negative knowledge, in three layers, verified experience, procedures with a proof of reuse, and principles that change only by constitutional evolution. The static sphere holds what a monolithic model keeps in its weights, but externally, without a parameter limit, deterministically, and with every item traceable to its source.

##### The dynamic sphere: the memory of a project.

A project is any bounded activity the machine takes part in: a problem, a working session, a line of work. Its Volume is the project’s raw record, kept one to one: the working conversation, the project documents, data, feedback and external events, and everything the machine produced, each record tagged as external input or machine output. Its Surface is the live model of the project, entities, relations, constraints, goals, contradictions, alternative hypotheses and the state of the work, rebuilt continuously from the whole Volume and not only from the last input. The dynamic Surface models; it does not solve or verify. The sphere is born when the project opens. When the project closes its Volume remains as the permanent memory of the project, and its Surface stops being an operative state: the memory of the project stays, its working state ends.

##### The audit register.

Outside both spheres, a separate register records in the trace language every activation, attempt, execution, outcome, verification and decision. It is where reasoning is kept; the spheres keep knowledge.

Each item of a Surface is an *operational artifact* with one contract, the same in both spheres: roles and preconditions, the executable transformation, the output and its verifier, expected failures and limits, supported queries, offline and online cost, epistemic status and provenance. A certificate, a hash or a good compression may be evidence without being an operational artifact.

> **Design rule 3.1 (One format, two scopes).** Artifacts have the same format, the same contract and the same reorganiser in both spheres; the sphere an artifact belongs to is its *scope*, general or project. Learning from experience is then a change of scope, from project to general, granted only on proof of reuse (Section 8), and needs no second compiler.

This is write-once-reuse-always applied to the spheres themselves. It is the reason the two are homologous: a structure that the machine has built and verified inside a project is already in the form the static sphere stores.

##### The static Volume and its teachers.

The static Volume is meant to descend from a deep dataset. Depth here is depth of provenance: an artifact of the static Surface should be traceable through verified levels, from raw evidence to extracted representations, verified transitions, rules, concepts and principles. The deeper and better verified that chain, the more of the expensive work is paid once, offline. Existing knowledge reaches the static Volume with the help of language models acting as engineers and teachers outside the reasoning loop, in the sense of the constitution: they help build the machine and its corpus and then step aside. Their material enters as raw evidence labelled with its teacher provenance, reaches the Surface only through the same compilation gate as everything else, and is never used as evaluation evidence (source: RT, Theorem 4.3).

<figure id="fig:spheres">

<figcaption><strong>Figure 2.</strong> Two spheres, one principle, no context window. Each sphere keeps raw, immutable knowledge in its Volume and reorganises it continuously in its Surface. Mengoli draws from each Surface the minimal tangent plane relevant to the current action; the here-and-now is their intersection, where general knowledge binds to the project, and Osmosis works there. The audit register sits outside both spheres. <em>(Diagram; see the PDF: <a href="kiafura-architecture.pdf">kiafura-architecture.pdf</a>)</em></figcaption>
</figure>

### 3.1 What the static memory must hold

RT says what a reasoner cannot do without; each of those functions needs something stored if it is to run cheaply. We therefore order the contents of the static Surface by the function they serve (Table 2). Two of them deserve emphasis because monolithic models keep them only implicitly.

| Content                  | What it is                                                                       | Function (source: RT)                       |
|:-------------------------|:---------------------------------------------------------------------------------|:--------------------------------------------|
| Generative control       | operators, procedures, macros, strategies with guards                            | shortens the answer given memory, Conj. 5.2 |
| Identification priors    | which class was correct when several fitted, by form of problem, with provenance | supplies the choice, Thm 4.2                |
| Exclusions               | falsified hypotheses, failure conditions, incompatible methods                   | fewer compatible classes, Thm 4.2           |
| Applicability            | conditions, signatures and roles that let an artifact be found without scanning  | bounded active cost, Conj. 8.3              |
| Cost records             | observed cost of activating and adapting each artifact                           | budget as control, Thm 5.1                  |
| Principles and protocols | Da Vinci axioms and protocols, TRIZ structures                                   | the constitution                            |

**Table 2.** Contents of the static Surface, ordered by the function of Reasoning Theory each serves.

> **Design rule 3.2 (Store the prior).** Identification priors are first-class artifacts of the static Surface: explicit, with provenance, versioned, and subject to the same reuse proof as any other artifact.

The identification theorem says that choosing among answers the evidence leaves compatible is made of prior information and nothing else (source: RT, Theorem 4.2). A monolithic model holds such priors only implicitly, spread through its weights, where they can be neither inspected nor corrected. Kiafura keeps them where every other piece of knowledge is kept, so that a wrong preference can be found and retracted like a wrong rule. Exclusions matter for the same theorem from the other side: every falsified alternative that the machine remembers is one fewer compatible class, and fewer classes mean fewer bits to supply.

## 4 The here-and-now: tangent access

Kiafura has no context window. Its memory is deterministic and indefinitely long, and nothing of it is loaded wholesale into a working buffer. What the reasoner works on at any moment is the here-and-now: a small structure drawn from the two Surfaces for the current action. Persistent memory and active state are different quantities, and the active state can stay bounded while memory grows without limit (source: RT, Proposition 7.6 and Conjecture 8.3).

> **Definition 4.1 (Tangent plane).** For a goal, a verifier and a set of admitted operations, the *tangent plane* of a Surface is the smallest task-conditioned subgraph that keeps all and only the alternatives still compatible with the evidence and reachable within the remaining budget. Minimality is subordinate to keeping types, evidence, identifiability, verification and arrest intact.

*Mengoli* is the machine’s external attention. It queries the static and the dynamic Surface separately by roles, relations, constraints, transformations and applicability, never by the exact identity of a task, collapses logical distance without scanning the memory, and returns one tangent plane per Surface. A contraction by Mengoli preserves expansion, types, preconditions, parameters, bindings, cost, provenance, proof and causal signatures; if it only shortens a serialization without reducing the active plane, the alternatives or the work, it is descriptive compression, not Mengoli. The *here-and-now* is the intersection of the two planes: the part where elements of general knowledge bind, by type and role, to elements of the project. It is the only working context of the machine, and the functional substitute for the context window and attention cache of a transformer. Its size is set by the current action, not by the length of either memory, which is why the active cost does not grow with memory. *Osmosis* is the local reasoning inside the intersection. It brings the problem graph from the dynamic Surface into resonance with the graph of tools and knowledge from the static Surface, looking for structural correspondences, functional analogies, contradictions and instantiable procedures. It works inside the closure of the current memory release: it may find a new configuration of known elements, but it does not introduce a concept without provenance. A failure outside the closure is named as a gap of memory, representation or procedure.

Activation and cost are kept apart. Activation is relevance and resonance in the graph; cost is time, operations, memory, energy and candidates. Activation decides where cost is spent. Static weights in the graph are observed quantities only, cost, support, reuse, reliability, specificity, provenance; the task-conditioned quantities of an episode, compatibility of types and with the demonstrations, reduction of the residual, ambiguity, belong to the plane and are never written back as properties of memory. They are never fused by invented coefficients: selection and arrest use a Pareto front or an explicit, versioned lexicographic order.

##### The economic reasoner.

Tangent access, governance and the semantics of the budget together make the reasoner economic. It never scans memory: it works in the here-and-now, and if the plane is not enough it pays explicitly for a deeper activation, under the governor. It spends compute freely where the correct reference is known, a procedure or a protocol already applies, and spends the minimum where it explores without one. The Surface is the cache of what has been verified: the hot loop reads only organised structures, and the Volume is touched for writing and for deep, escalated reads. The cost that remains online is the fresh work RT places at the floor (source: RT, Conjecture 5.1).

## 5 Control

### 5.1 Refinement by DSD

The controller of Kiafura is *DSD*, discrete structural descent driven by the residual (source: RT, §7, which defines the control loop, the residual and noise shaping). The principle is to prefer many small explicit corrections, each executed and measured at once, to a few large opaque jumps whose internal error cannot be inspected:

state $\to$ execute $\to$ residual $\to$ small admissible structural action $\to$ new state $\to\ \cdots\ \to$ verified acceptance, justified abstention, or change of representation.

The name keeps the engineering intuition it came from, one-bit high-rate conversion in audio, where a simple element corrected very often replaces a large precise one. It is an intuition for design, not a law of reasoning: complexity is pushed out of each step and into a fast closed loop.

##### Noise shaping.

From the same intuition Kiafura keeps one concept as a design principle. The controller need not remove every variation at once; it should move nuisance and ambiguity out of the channel that identification and verification read, so that what they read is increasingly the structure that decides the answer. In practice this is done by canonical forms, quotients by symmetries the task does not care about, factoring out bindings, and keeping provenance separate from content. Noise shaping is never error hiding: a displaced component must be irrelevant to acceptance, or remain explicitly represented where the verifier can see it.

##### The uncontrollable residual.

DSD carries one diagnostic that matters more than speed (source: RT, Proposition 7.7). If a component of the residual is invariant under every admissible action at every reachable state, no trajectory in that action space can remove it. Searching harder in the same space is then waste; the right move is to change the representation, the grammar or the evidence interface. This is where control hands over to the generative organ (Section 10), and it is the operational form of the reachability gate of Section 2.

### 5.2 Governance

Budget is cognitive state, not an external limit added afterwards (source: RT, Theorem 5.1). The governor has two faces of one controller. The *feedforward* face estimates cost and difficulty before starting and assigns the task an orbit; the *feedback* face escalates on signal, reallocates and stops. A resource governor protects the viability of the trajectory: it never spends compute in a way that would make execution and verification impossible to complete. Work is priced in portable units, search steps and executions, invariant across hardware; at start the machine calibrates its host, work per second and watts, in the lineage of BogoMIPS, so that every task can be quoted in advance in work, seconds and joules on the machine that runs it.

### 5.3 Constraints and proposal

Before generating anything, the machine narrows the space. Grammar and types make invalid programs impossible by construction; every demonstration intersects the space of rules compatible with it, in the manner of version spaces <span class="citation" cites="Mitchell_1982">(Mitchell 1982)</span>; and when demonstrations imply conflicting rules, the synthesis of the conflict, which the constitution names Dialectikos, is the intersection of the constraints and comes from building it. All three reduce the number of compatible answers before any is generated, which is the cheapest way to lower the identification cost that RT’s source: RT, Theorem 4.2 prices.

Proposal is a single organ with several modes. Bottom-up synthesis of executable programs, with observational equivalence on the demonstrations, is the deterministic backbone. Analogy retrieves the whole solution of a similar task and adapts it; correction edits a broken candidate under the residual; both are retrieval plus residual-guided editing and differ only in where they start. Search can also run backwards from the output and meet in the middle. Test-time adaptation on the demonstrations of one task is allowed as a disposable mode: what persists passes only through sleep and the trace.

## 6 Proof and the gate

The failure Kiafura minimises is not a wrong internal hypothesis. Strong reasoning requires speculation, and false candidates are allowed inside the machine. The failure is an external claim whose asserted status is not supported by the verification, evidence and provenance available, an unsupported claim presented as fact. RT proves that a gate between candidates and claims is irreducible for any reasoner whose claims must be warranted (source: RT, Proposition 4.2).

The proof organ separates three internal states: *candidate*, *demonstration-coherent*, and *proved*. Only a proof can produce *proved*, and the design admits no false *proved*. External claims carry a status, verified, supported but incomplete, hypothesis, uncertain, or abstention, and abstention is a named output: what remains unresolved, with provenance, never a confident guess. Minimum description length <span class="citation" cites="Rissanen_1978">(Rissanen 1978)</span>, consensus among independent memories and metamorphic tests are *signals* inside this organ, not organs of their own. None of them identifies: RT shows that exact fit to the evidence does not identify the rule (source: RT, Theorem 4.1) and that agreement among samples adds no information about which compatible answer is correct (source: RT, Theorem 4.2). The gate guarantees support, not infallibility; verifier soundness and gate integrity are tested separately.

##### The identifier.

Choosing among answers that all fit the evidence is a distinct function, and RT’s identification theorem says what it is made of: prior information, of a size fixed by the number of compatible classes and the output contract. Kiafura therefore gives it an organ of its own, separate from the generator and from the gate. The identifier ranks the classes of output that survive the demonstrations, using structured features of each candidate, its family, provenance, support, residual on the demonstrations and the organ that proposed it, and the gate keeps the first $k$ distinct classes or names the abstention. The output budget is a parameter of the contract; two is the value ARC-AGI-2 allows.

> **Hypothesis 6.1 (A small decider closes the choice).** A light ranker that runs on a processor, trained only on the machine’s own verified and dreamed tasks, chooses the correct class among demonstration-compatible candidates more often than support counts, description length or chance, in both directions between independently built memories.

This is the first face of RT’s small-active-core conjecture (source: RT, Conjecture 8.2) that can be tested. If it fails, the organ is switched off and the machine falls back to the signals it uses today; it does not stop working.

## 7 Sleep, dream and the cycle

Reasoning runs on two timescales (source: RT, Proposition 5.2): an episode controls a state toward a solution with the memory it has; a lifetime changes that memory. Kiafura’s lifetime timescale is sleep.

##### Blink.

*Blink* reorganises Surfaces and only Surfaces. It never modifies a Volume and never attributes truth; it is deterministic or seeded, versioned and auditable. It works at three scales: $\mu$-Blink, frequent and local, updating relevance, weights, neighbourhoods and local coherence; $\delta$-Blink, episodic consolidation that links structures, aggregates patterns and compresses; and $\Sigma$-Blink, deep reorganisation of topology, concepts, clusters and logical distances, producing new releases of a Surface. Sleep runs in real time, at machine timescales and concurrently with work: $\mu$-Blink at every event, $\delta$-Blink at every closed episode, $\Sigma$-Blink whenever enough has changed. It is not a pause between sessions, and its cost belongs to the life-cycle account.

> **Design rule 7.1 (Reorganise while working, read one release).** The reasoner reads a committed release of each Surface while Blink builds the next one; the two are swapped only at the boundary between actions, and every event in the trace declares the release it read. Reorganisation is then continuous and the machine stays deterministic: replaying an event with its declared release reproduces it bit for bit.

##### Four depths.

Functionally, sleep has four depths: *record*, *abstract*, *reorganise and dream*, *evolve the strategies*. Its reality gate requires three things together: concepts grow, the rate of reuse grows, and the median length of programs falls. Compression without reuse is a weak link. The third condition has a precise meaning in RT: it is the generation term of the cost floor, the length of the shortest description of the answer given memory, falling as memory improves (source: RT, Conjecture 5.2). Sleep is the organ that is supposed to shorten that term.

The trace makes procedural memory possible. Because the Volume records the process and not only the outcome, every hypothesis with its provenance, every execution with its residual, the control signals, near misses and failures with their cause, sleep can distil not only solutions but strategies: when a task has this form, this move reduces the residual. Strategies are executable rules with guards and role bindings, never prose.

##### The dream.

At the third depth the machine samples executable programs from its own grammar and memory, generates compatible inputs, executes the programs to obtain demonstrations and held-out pairs, and filters out identities, constants, degenerate cases, duplicates and leakage. The result is a stream of new tasks whose answers are known by construction, in the machine’s own language, verified, and produced with no language model and no external labelling.

<figure id="fig:cycle">

<figcaption><strong>Figure 3.</strong> The cycle that feeds the machine. Every verified solution is a correct label on the right distribution; it trains the identifier, which guides search farther; sleep compresses what is found into concepts and strategies, and the reach grows. The dream adds tasks with answers known by construction, sampled from the machine’s own grammar and memory. No language model and no external labelling enter the cycle. <em>(Diagram; see the PDF: <a href="kiafura-architecture.pdf">kiafura-architecture.pdf</a>)</em></figcaption>
</figure>

##### The cycle.

The dream and the identifier are the same piece of engineering seen from two sides (Figure 3). Search on available tasks runs in machine time; each solution it verifies is a label that is correct by construction and drawn from the right distribution; those labels, and the dreamed tasks, train the identifier; the identifier guides search further; sleep compresses what is found; the reach grows, and the cycle starts again. The number that matters is the slope: how many more unseen tasks are solved at each turn. If the frontier does not move after two or three turns, the rule is to stop and reason with the failure taxonomy in hand, not to add organs to an open loop.

> **Design rule 7.2 (Dream from reuse).** The dream carries information for the identifier only to the extent that its sampling distribution resembles the source of real tasks. It must therefore sample from memory weighted by verified reuse and by the trace of tasks actually met, not uniformly from the grammar, and its reality gate, a real gain above search alone on tasks it never generated, is the test of that resemblance.

The rule follows from the identification theorem of RT. A prior helps choose only when it is correlated with the source of the tasks (source: RT, Theorem 4.2); a dream drawn uniformly from the grammar produces correct labels with no such correlation and teaches the identifier the grammar’s preferences, not the world’s. Reuse statistics are the machine’s own record of what the world has asked for, which is why they, and not the grammar, should shape what it dreams.

##### The Surface reorganiser.

The Surface is to be reorganised continuously by a model smaller than any other in the machine, an encoder that only indexes: it computes weights, neighbourhoods, relevance and links, and it may not create, modify or delete artifacts, emit claims or attribute truth. It is trained self-supervised on the machine’s own trace, with no external labels, and the Surface it produces is lossless by construction: it can be regenerated deterministically from the Volume, a seed and a release. Its exact form is still open.

## 8 Learning from experience

A deployed language model does not learn from its own work. What it knows changes when its developers collect data and retrain it, fine-tune it, or apply reinforcement learning from human feedback <span class="citation" cites="Ouyang_2022">(Ouyang et al. 2022)</span>: in batches, outside operation, by other people, and at the risk of overwriting what it knew before <span class="citation" cites="McCloskey_1989 Kirkpatrick_2017">(McCloskey and Cohen 1989; Kirkpatrick et al. 2017)</span>. Kiafura is designed so that experience itself is the update. What the machine solves and verifies while it works can become part of its static memory, additively, with provenance, and reversibly; the developer’s role moves from updating weights to setting the contracts under which the machine updates itself.

##### The chain.

The constitution fixes the path along which experience may travel, and the sources it must be anchored to (Figure 4). A machine output kept in the project’s Volume, together with its execution, outcome and verification in the audit register, is modelled in the project’s Surface as grounded experience; it is then distilled, tested for reuse, and promoted into the verified-experience layer of the static Surface. Promotion from experience to procedures needs a second, distinct proof of reuse; procedures become principles only by constitutional evolution. Knowledge distilled from the static corpus and knowledge generated from experience keep distinct provenance tags. Nothing is promoted automatically, indiscriminately or without provenance.

<figure id="fig:promotion">

<figcaption><strong>Figure 4.</strong> How experience becomes knowledge. A verified output of a project, anchored to its trace, is modelled as grounded experience, distilled into a candidate artifact across at least two episodes, and promoted into a new release of the static Surface only after a proof of reuse on episodes that did not produce it. A failed proof leaves negative knowledge; a promotion can always be rolled back by regenerating the previous release, since no Volume is ever changed. <em>(Diagram; see the PDF: <a href="kiafura-architecture.pdf">kiafura-architecture.pdf</a>)</em></figcaption>
</figure>

##### The contract.

The constitution leaves the contract of promotion as an open gate and lists what it must settle. We propose the following answers; together they make up Design rule 8.1.

1.  *The unit of experience* is the closed episode: one hash-chained transaction of the trace, from the opening of a task or sub-problem to its closing, linked by hash to the output record in the project’s Volume and to its verification. Failed episodes are units too, and yield negative knowledge.

2.  *Separating a reusable regularity from a fact of the project* is Differentiation (source: RT, Definition 7.4): invariants are separated from bindings, causal operators from implementation detail, reusable control from the source trajectory, applicability from provenance. A regularity seen in one episode stays a singleton candidate, which is evidence but not promotion (source: RT, Proposition 7.5); distillation needs at least two independent episodes, by anti-unification, and must pass the anti-copy test of typed interfaces, free parameters, applicability visible from the task, and counterfactual validity.

3.  *The proof of reuse.* A candidate enters the verified-experience layer with candidate status, visible to tangent access but tagged. It is promoted only after verified use on later episodes that did not contribute to its distillation, since reconstructing a source is not transfer (source: RT, Theorems 4.3 and 4.4), and only if those episodes cost less work with it than without it. Determinism makes the comparison exact: the same episode is replayed with and without the candidate. The gain must outweigh the cost of distillation over the expected reuses (source: RT, Proposition 5.1).

4.  *Who decides.* Sleep proposes, the verifier checks on replay, and a promotion gate with criteria frozen in the release authorises. The organ that proposes a candidate can never commit it.

5.  *Contamination and circularity.* Episodes used to distil a candidate never count as evidence of its reuse; tasks dreamed from a candidate cannot verify it; evaluation material never becomes a source (source: RT, Theorem 4.3); verification is execution, never the judgement of the identifier.

6.  *Stability, replay and rollback.* Every promotion produces a new release of the static Surface and re-runs a frozen suite of past verified episodes: what was solved stays solved. Because a Surface is regenerable from its Volume, a seed and a release, rollback is regeneration of the previous release; because no Volume is ever changed, nothing is lost. Artifacts whose reuse decays are retired by Evolve and kept as negative knowledge.

> **Design rule 8.1 (Experience is the update).** The static memory grows only by promotion of verified experience under the contract above; no component, including its developers, modifies it by any other route than a new versioned release with the same proofs.

The contract also closes a loop with identification. Real projects are the one source of prior information that is correlated with the tasks the world actually poses, by construction, which is the condition under which a prior helps (source: RT, Theorem 4.2). The identification priors of Table 2 therefore come first from verified project experience; the dream supplements them where experience is scarce.

> **Hypothesis 8.1 (Capability grows with experience).** With the code frozen, a machine that promotes verified experience under this contract solves a growing share of a stream of new tasks, with work and energy per verified result falling along the stream.

## 9 A project from start to finish

This section follows one project through the whole machine, in the ARC domain so that every step is exact. The ARC domain is used only because every step can be checked exactly; the design is not specific to it. Figure 5 shows the same steps by sphere.

1.  *Before the project.* The static sphere is at release $r$: its Volume holds the corpus, its Surface the reorganised knowledge of Table 2, including a procedure that recolours objects according to their size, with its applicability conditions, cost record and identification priors.

2.  *The project opens.* A user opens a project, a series of puzzles. A dynamic sphere is created, empty. The opening request reaches the machine through the input transducer: the raw request and its translation into the machine’s language are both stored in the project’s Volume, linked, tagged as external input.

3.  *The first task arrives.* Its demonstration pairs enter the project’s Volume. Perception produces several views of each grid, objects, symmetries, counts, relations; the project’s Surface models the task: entities, roles, and the goal of mapping each input to its output.

4.  *The here-and-now forms.* Mengoli draws from the static Surface the procedures whose applicability matches the scene, among them the size-recolouring procedure, and from the project’s Surface the part of the model that bears on the next decision. Their intersection, where the procedure’s roles bind to the task’s objects, is the only working context. The governor quotes the task in work, seconds and joules from the cost records and assigns an orbit.

5.  *Proposal and refinement.* Each demonstration narrows the space of compatible rules. Osmosis instantiates the procedure on the bound objects; proposal also retrieves a close past solution and edits it. Execution on the demonstrations yields a residual; DSD applies small edits until several candidates reach zero residual. One component of the residual, the colour of objects touching the border, does not move under any edit: DSD reports it as uncontrollable, and a change of representation, objects measured with and without the border, removes it.

6.  *The choice.* Three distinct classes of output on the test input survive the demonstrations. The identifier ranks them with the priors in the static Surface; the gate keeps the first two, the number the contract allows, with status *demonstration-coherent*, or would name the abstention if the ranking gave no ground for choice.

7.  *Recording.* The two outputs enter the project’s Volume tagged as machine output, translated for the user by the output transducer, which reasons about nothing. The episode closes in the audit register with every candidate and the class it produced (Design rule 12.1). The project’s Surface now models the task as answered and with which procedure.

8.  *Feedback.* The user reports which output was correct. The report enters the project’s Volume as external input and becomes the verification of the episode.

9.  *The second task.* The project’s plane now contains the first task. The machine binds the same procedure faster and solves the second task with less work: reuse inside the project, before anything has been learned in general.

10. *Sleep, in real time.* While the machine works, Blink reorganises both Surfaces at machine timescales: at every event, at every closed episode, and in a deeper pass when enough has changed. It anti-unifies the two episodes into a candidate regularity, recolouring by size with the border excluded, and dreams tasks around it; the identifier is retrained on the verified episodes and the dreamed tasks.

11. *The project closes.* Its Volume remains as the permanent record of the project. Its Surface stops being an operative state; its final release is kept for audit and replay. The candidate regularity sits in the verified-experience layer with candidate status.

12. *The next project.* In a later, unrelated project the candidate is used on a task that did not contribute to it, the episode is verified, and replay shows it cost less with the candidate than without. The promotion gate commits it: the static sphere moves to release $r{+}1$. If anything regresses on the frozen suite, release $r$ is regenerated.

In this design, the next project would start from a machine that knows more than the last one did, without retraining.

<figure id="fig:workflow">

<figcaption><strong>Figure 5.</strong> The project of Section 9 by sphere. Numbers match the steps in the text. The static sphere is read during the project and changes only at step 12, by promotion of a candidate the project produced; the project sphere records everything and models the work; the here-and-now exists only where the two planes meet; the transducers carry language in and out and reason about nothing. <em>(Diagram; see the PDF: <a href="kiafura-architecture.pdf">kiafura-architecture.pdf</a>)</em></figcaption>
</figure>

## 10 The generative organ

Within a fixed grammar, recombination, search and control produce retrieval, combinational and exploratory novelty. Transformational novelty, solving a case that requires extending the representation, the grammar or the action space itself, needs some organ able to propose such an extension; RT states this as a requirement of the stronger goal and as a conjecture about how far it reaches (source: RT, Conjecture 4.1). The requirement does not say what the organ is made of.

> **Hypothesis 10.1 (A small graph-native core).** Once memory, control, verification and the budget are external, a small recursive model with shared weights, sparse local activation and conditioning on the residual, operating directly on the graph state, is sufficient to propose and reweight the actions that extend the grammar: activate operators, rank bindings, propose graph edits, reweight partial trajectories, suggest analogies and families, flag regions to inspect, signal that the representation is insufficient, and propose new coordinates or operators.

The core is not trusted to own durable memory, be the final verifier, emit authoritative claims, memorise source programs, own the resource policy, or become the whole reasoner. Latent scratch is allowed; persistent causal state returns to explicit structures. Lines of small recursive models <span class="citation" cites="jolicoeurmartineau2025less">(Jolicoeur-Martineau 2025)</span> show that small shared machinery with depth at test time can reason non-trivially; what Kiafura takes from them is the control principle, not the substrate.

##### The minimum sufficient organ.

No organ enters because it is fashionable. For the generative organ the sequence is fixed: establish the baseline and diagnose its gap; distinguish inadequate search from a missing dimension of representation; compare non-neural and neural generators under matched evidence and budget; admit a neural organ only for unique verified capability or a decisive life-cycle advantage; then shrink it until the next reduction loses the function. The criterion is the minimum sufficient causal core: not weaker than the function needs, not larger. No parameter count is canonical in advance; running on a processor is the preferred outcome, and the size of the organ decides whether it is reached.

## 11 Da Vinci, TRIZ and the three rings

Kiafura has a constitution for how it is designed and how it controls itself, named after Leonardo’s method of seeing a problem from many sides before acting.

##### Da Vinci axioms.

Four axioms govern every decision: the primacy of value for the user; technological independence, so that technologies, models and implementations remain replaceable; antifragility and monotone growth, so that every verified experience increases the auditable patrimony, entering the static Surface only under the contract of its phase; and the separation of the Surface’s three layers, experience, protocols and principles.

##### Eight protocols as verbs.

Every cognitive event of the machine passes through one of eight protocols, each with a trigger, inputs, outputs, a state and proofs. *Prisma* sees from several representations; *Selector* activates what matters; *Dialectikos* synthesises conflicts; *Continuum* reuses without paying again; *Momentum* continues while the residual falls; *Pivot* changes path or stops; *Evolve* grows and retires strategies; *Reflect* names every failure. Each verb corresponds to an organ, perception, tangent access, constraints, write-once reuse, DSD, arrest, procedural memory and the failure taxonomy, and each has its own reality gate. Because every trace event declares the protocol that governed it, the behaviour of the machine becomes inspectable by verb. Procedural memory with Evolve, strategies with triggers that grow or decay, is the procedural tail of this contract; its gate is that strategies discriminate, success conditioned on the chosen strategy exceeding the baseline, and that the library improves over time.

##### TRIZ.

TRIZ <span class="citation" cites="Altshuller_1984">(Altshuller 1984)</span> is the inventive engine of Dialectikos and of the design rings: the ideal final result, contradictions, resources, separation, trimming, the nine windows, ideality, the evolution of systems, ARIZ and the forty inventive principles, operationalised. In the machine, separation by colour, condition or region and the analysis of resources act as priors on proposal; their gate is that the correct rule rises in the ranking. TRIZ and Dialectikos are the design’s candidates for the organ that extends the grammar when contradictions show that the current one cannot control the residual.

##### Three rings.

Work on the machine runs in three rings. In the first, scientific design, people and tools study the terrain, apply Da Vinci and TRIZ, preregister expectations, falsify directions and write contracts; the final solution is not known. In the second, offline compilation, the solution is known or verifiable: exact feedback, high-rate DSD, abundant compute, search and verification produce a write-once release of models, rules, programs, trajectories, errors, corrections, discriminants, proofs, activation keys and limits. In the third, the runtime, a new problem is encoded, activates both spheres, passes through Mengoli, builds and integrates its tangent planes, instantiates a few procedures, executes, verifies, and returns a solution or a named failure. The runtime is a cognitive programmable controller, not a reduced language model.

## 12 The machine languages

Three typed languages are shared by every organ and are not organs themselves. The *scene* language carries the predicates and roles that perception derives from the input. The *rule* language is a typed abstract syntax tree in static single assignment form, with reversible and executable macros; every symbol is a program that runs, never a label, because otherwise verification would fail. The *trace* language carries state, hypothesis, action, residual, control decision, evidence and provenance. The serialisation on disk is incidental. Sleep does not interpret prose: it distils structured transitions, context plus action to change in residual, and executable strategies. The alphabet is versioned in frozen releases, and every learned component declares the release it was trained for.

### 12.1 The machine as its own instrument

RT measures a reasoner by availability $C$, whether the correct answer existed anywhere in the system, and identification quality $Q_k$, whether it was chosen; their product is success, and the gaps $1-C$ and $C-S$ call for different remedies (RT). Measuring them requires knowing, for every task, which distinct classes of output the candidates produced and which of them was correct.

> **Design rule 12.1 (Record the class of every candidate).** Every candidate event in the trace carries the identifier of the output class it produces on the test input. Then the number of compatible classes $K$, availability $C$ and identification quality $Q_k$ are counted on every task as a by-product of running, and every failure is attributed to generation or to identification without a separate experiment.

The cost is one field per candidate. What it buys is that the decomposition RT proposes as an instrument becomes a property of the machine: the identifier’s gain can be predicted from $K$ before it is trained, and the generative organ’s contribution can be read directly from the change in $C$.

## 13 An admission rule for organs

The reality gates of Section 2 say that each organ must earn its place with a number. RT says which numbers matter. Its form-of-the-floor conjecture splits the irreducible work on a task into two terms: the length of the shortest description of the correct answer given what memory already holds, and the information needed to choose that answer among those the evidence leaves compatible (source: RT, Conjecture 5.2).

> **Design rule 13.1 (Two-term admission).** An organ is admitted only if, at equal coverage, it lowers one of the two terms of the floor per unit of work: it shortens what memory leaves unresolved, or it supplies or reduces the choice among compatible answers. An organ that moves neither term is overhead, whatever its local metric.

The rule places every organ of Figure 1. Memory, tangent access, sleep, the dream, proposal and DSD act on the first term. Constraints, Dialectikos, the identifier and the output contract act on the second: constraints reduce the number of compatible classes before generation, the identifier supplies the bits that remain. Governance and the trace act on neither term directly; they keep the account of both honest, which is why their gates are about calibration, replay and attribution rather than solved tasks. The generative organ is the one organ allowed to change the first term discontinuously, by changing the grammar in which descriptions are measured. The rule also explains why some popular additions are excluded: sampling more candidates and voting over them moves neither term, since RT shows it adds no information about which compatible answer is correct (source: RT, Theorem 4.2).

## 14 What exists

Kiafura is a design under construction. Roughly a fifth of it has been built. The built fragment compiles operational memory from verified solutions of source tasks, using a deterministic program-search backbone, a typed graph representation certified lossless, a verifier separate from proposal, and a fail-closed gate with global union and named abstention on conflict. Several runs, each compiling its own block of 100 source tasks, disjoint from the sources of the others, were frozen and evaluated on tasks outside their sources; the gate let nothing out that it could not verify on the demonstrations. A process trace with deterministic replay, and consolidation by hierarchical factorization, have also been exercised. The measurements, with their provenance and preregistration, are in <span class="citation" cites="fiorilla2026arc">Fiorilla (2026c)</span>.

##### Why ARC-AGI-2.

A small part of Kiafura was built for ARC Prize 2026 because ARC-AGI-2 offered the right conditions: tasks without text, and exact verification on the demonstrations. It is a testbed, not the definition of the system: it rewards per-task novelty, the opposite of the advantage Kiafura is built for, accumulation across tasks. What was measured is reported in <span class="citation" cites="fiorilla2026arc">Fiorilla (2026c)</span>.

|                          |                                                                                                                                                                                                                                                                                                                                                                                                          |
|:-------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Proved in RT             | The functions every organ serves: identification apart from fit, the gate, the evaluation boundary <span class="citation" cites="fiorilla2026rt">(Fiorilla 2026a)</span>; the two-term cost floor is stated there as a conjecture.                                                                                                                                                                       |
| Measured on the fragment | Compiled operational memory, the fail-closed gate, the process trace; transfer beyond the sources; no wrong emission on the public evaluation set <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>.                                                                                                                                                                                |
| Designed, not built      | Tangent access, the two spheres at scale, sleep and dream, the identifier, the promotion contract.                                                                                                                                                                                                                                                                                                       |
| To be shown              | A small reasoner that runs on a processor and chooses among compatible answers (Hypothesis 6.1: it beats support, description length and chance in both directions between frozen runs); a small graph-native core for grammar extension (Hypothesis 10.1); capability growing with experience at frozen code (Hypothesis 8.1); an order of magnitude less energy per verified result (Hypothesis 15.1). |

Running the reasoner on ordinary processors is an aim, not a result: whether it holds is what Hypothesis 6.1 tests first.

| Organ                                  | Reality gate                                                           | RT link                  | State      |
|:---------------------------------------|:-----------------------------------------------------------------------|:-------------------------|:-----------|
| Operational memory                     | verified artifacts with contract; transfer beyond sources              | Props 5.1, 7.2           | Built      |
| Two spheres, Volume and Surface        | lossless history; versioned Surfaces; local access                     | C10                      | Partial    |
| Volume as process trace                | every execution traced, no orphans, bitwise replay                     | Thm 4.3, A10             | Built      |
| Perception                             | the solution is expressible in at least one produced view              | —                        | Partial    |
| Tangent access (Mengoli, Osmosis)      | less work at equal solved tasks; structural, not exact-key, activation | C10                      | Designed   |
| Constraints, Dialectikos               | invalid outputs impossible; space reduced before search                | Thm 4.2 ($K$)       | Partial    |
| Proposal (search, analogy, correction) | search backbone; adaptation solves what search alone does not          | —                        | Partial    |
| Refinement (DSD)                       | error falls monotonically; gain over candidate ranking                 | definition               | Partial    |
| Governance                             | estimate correlated with outcome; less work than a uniform budget      | Thm 5.1                  | Partial    |
| Proof and gate                         | no unsupported emission; abstention named                              | Prop. 4.2, Thm 4.1       | Built      |
| Identifier                             | beats support, description length and chance on frozen labels          | Thm 4.2                  | Designed   |
| Promotion from experience              | reuse proof on independent episodes; frozen suite never regresses      | Thms 4.3, 4.4; Prop. 5.1 | Designed   |
| Identification priors in memory        | ranking improves with promoted priors                                  | Thm 4.2                  | Designed   |
| Sleep, four depths                     | concepts grow, reuse grows, programs shorten                           | Prop. 5.2, C2            | Partial    |
| Dream                                  | all verified, no leakage, real gain above search alone                 | Thm 4.2(iii)             | Designed   |
| Surface reorganiser                    | Surface regenerable bitwise; reuse rises                               | C10                      | Designed   |
| Da Vinci protocols, TRIZ               | each protocol discriminates; correct rule rises in rank                | C4                       | Designed   |
| Generative organ                       | verified extension that transfers to held-out cases                    | C4, C7                   | Hypothesis |
| Energy accounting                      | joules per verified result, falling along the stream                   | C2                       | Designed   |

**Table 3.** The organs, their reality gates and their state. *Built*: exists in the fragment run on ARC-AGI-2. *Partial*: part of the organ exists. *Designed*: specified with its gate, not built. *Hypothesis*: the realization is a conjecture to be tested.

Table 3 gives the state of every organ. What is built is the part of the machine that keeps verified control and refuses to claim what it cannot verify. What is designed but not built is, above all, the part that would make the machine cheap and farsighted: tangent access over a large memory, sleep on a growing corpus, the dream, the identifier and the generative organ.

## 15 The programme

The machine is built in order of dependence, not of priority: no organ is optional. Experiments on the existing fragment, starting with the identification experiment of RT Section 8, run before this build order; they test organs and do not replace it.

1.  Contracts and baseline: the three languages, deterministic serialisation, seeds and logical budgets; a double run must be bitwise identical.

2.  The trace and operational sleep: the process trace with classes recorded (Design rule 12.1); macros extracted from typed syntax trees, reversible and verified by round trip.

3.  Residual and actions: a structured residual that generates parameterised multi-site actions, with DSD composing trajectories of moves.

4.  The dream and the identifier, trained on the machine’s own material under Design rule 7.2.

5.  The promotion contract of Section 8, run on a stream of projects with the code frozen.

6.  The four depths of sleep, with strategies evolved from positive and negative traces.

7.  The connected machine: constraints compiled into generation, tangent access tested at growing memory sizes with a fixed active plane, governance in units of work, the two-output contract.

8.  Energy and end to end: online and offline cost accounted together, against a frozen baseline.

Only when the machine is whole and its gates are green does progression begin. The tests are four: *mastery*, every task whose rule the machine has verified is solved; *expansion*, the slope of newly solved unseen tasks at each turn of the cycle; *curve*, success against position in a stream of tasks, with joules per verified result falling; and *arena*, public evaluation.

> **Hypothesis 15.1 (Life-cycle energy).** At equal coverage, a machine built this way spends at least an order of magnitude less energy per verified result than a monolithic model, counting offline discovery, sleep and storage amortised over reuse.

The ablations that would attribute capability to organs are fixed in advance: operational memory on and off; generative organ on and off; symbolic, evolutionary, hybrid and neural generators under matched contracts; a sweep of core size; graph-native state against text serialisation of the same information; DSD on, off or substituted; verifier on and off; consolidation on and off; the generator always active against activation by residual; CPU against accelerator for the same function; the language transducer inside or outside the loop; first discovery against frozen reuse. Each can fail, and each failure constrains the design rather than being explained away.

## 16 Related work

##### Cognitive architectures and external cognition.

Soar compiles the results of subproblems into directly activatable productions <span class="citation" cites="Laird_1986">(Laird, Rosenbloom, and Newell 1986)</span>, and ACT-R organises cognition around declarative and procedural memory with explicit resource assumptions <span class="citation" cites="Anderson_2004">(Anderson et al. 2004)</span>. Hutchins showed that the unit of cognitive analysis can follow the functional circuit, tools and external representations included <span class="citation" cites="Hutchins_1995">(Hutchins 1995)</span>. Kiafura inherits this decomposition and this externalization and places them on typed, provenance-carrying structures with a language model only at the boundary and a gate that can abstain.

##### Library learning and consolidation.

DreamCoder grows a library of reusable abstractions through wake and sleep phases <span class="citation" cites="Ellis_2021">(Ellis et al. 2021)</span>; Stitch makes library learning fast <span class="citation" cites="Bowers_2023">(Bowers et al. 2023)</span> and ReGAL extracts abstractions by verified refactoring <span class="citation" cites="stengeleskin2024regal">(Stengel-Eskin, Prasad, and Bansal 2024)</span>. Explanation-based generalization <span class="citation" cites="Mitchell_1986">(Mitchell, Keller, and Kedar-Cabelli 1986)</span> and case-based reasoning <span class="citation" cites="Aamodt_1994">(Aamodt and Plaza 1994)</span> turn solved cases into procedures; offline replay during sleep is the biological counterpart <span class="citation" cites="Diekelmann_2010">(Diekelmann and Born 2010)</span>. Kiafura confines consolidation to versioned Surfaces over an append-only Volume, so that reorganisation never rewrites history or confers truth, and closes the loop through a dream that produces its own verified tasks.

##### External memory for agents.

MemGPT virtualises context with tiered memory <span class="citation" cites="packer2023memgpt">(Packer et al. 2023)</span>, Titans adds long-term memory at test time <span class="citation" cites="behrouz2024titans">(Behrouz, Zhong, and Mirrokni 2025)</span>, and Voyager grows an executable skill library <span class="citation" cites="wang2023voyager">(Wang et al. 2023)</span>; generator, executor, verifier and memory circuits also drive program search with language models <span class="citation" cites="Romera_Paredes_2023">(Romera-Paredes et al. 2023)</span>. Kiafura keeps the bounded active state as a tangent plane over a memory without a window, and removes the language model from the loop.

##### Metareasoning and selective prediction.

Treating computation as an action with a value <span class="citation" cites="Russell_1991">(Russell and Wefald 1991)</span> and resource-rational analysis <span class="citation" cites="Lieder_2019">(Lieder and Griffiths 2019)</span> are the lineage of Kiafura’s governance; selective prediction <span class="citation" cites="geifman2017selective">(Geifman and El-Yaniv 2017)</span> is the statistical counterpart of its gate. In Kiafura the remaining budget is part of the cognitive state, and abstention is the output of an organ under a fail-closed contract.

##### What is and is not new.

External memory, graph storage, iterative correction, library learning, metareasoning, selective prediction and wake–sleep consolidation are established lines, and Kiafura builds on all of them. What it adds is their composition under one constitution: each organ tied to the function it serves and to the gate it must pass; the choice among compatible answers kept as a separate organ with its own training loop; a memory without a context window that keeps raw knowledge and its reorganisation apart; a contract by which verified experience becomes knowledge without retraining; and an admission rule that tells which organs belong.

## 17 Scope

This paper describes a design. The organs marked built in Table 3 exist and were measured on one testbed; the others are specified with their gates and stated as designs or hypotheses. Their performance and efficiency are what the programme of Section 15 is built to establish. The theorems the organs refer to are in RT; the numbers are in <span class="citation" cites="fiorilla2026arc">Fiorilla (2026c)</span>.

## 18 Conclusion

Kiafura is an architecture for a machine that reasons without tokens and without text, conceived so that reasoning keeps what it has learned instead of recomputing it. Its memory has two spheres and no context window; Mengoli and Osmosis bound the active work to the here-and-now; DSD, the identifier and the gate turn candidates into verified answers or named abstentions; sleep, the dream and the promotion contract are designed to let the machine improve with use. Every organ has a reality gate, and the hypotheses that matter most, a small identifier that closes the choice among compatible answers, capability that grows with experience at frozen code, and an order of magnitude less energy per verified result, are stated in a form that can fail. A small part has been built and measured; the programme of Section 15 sets the order in which the rest is built and tested.

## Acknowledgements

Generative AI tools were used as engineering and editing assistants under the author’s direction.

## References

Aamodt, Agnar, and Enric Plaza. 1994. “Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches.” *AI Communications* 7 (1): 39–59. <https://doi.org/10.3233/aic-1994-7104>.

Altshuller, Genrich S. 1984. “Creativity as an Exact Science.” CRC Press. <https://doi.org/10.1201/9781466593442>.

Anderson, John R., Daniel Bothell, Michael D. Byrne, Scott Douglass, Christian Lebiere, and Yulin Qin. 2004. “An Integrated Theory of the Mind.” *Psychological Review* 111 (4): 1036–60. <https://doi.org/10.1037/0033-295x.111.4.1036>.

Behrouz, Ali, Pei-Lin Zhong, and V. Mirrokni. 2025. “Titans: Learning to Memorize at Test Time.” *arXiv Preprint arXiv:2501.00663*. <https://doi.org/10.48550/arXiv.2501.00663>.

Bowers, Matthew, Theo X. Olausson, Lionel Wong, Gabriel Grand, Joshua B. Tenenbaum, Kevin Ellis, and Armando Solar-Lezama. 2023. “Top-down Synthesis for Library Learning.” *Proceedings of the ACM on Programming Languages* 7 (POPL): 1182–1213. <https://doi.org/10.1145/3571234>.

Diekelmann, Susanne, and Jan Born. 2010. “The Memory Function of Sleep.” *Nature Reviews Neuroscience* 11 (2): 114–26. <https://doi.org/10.1038/nrn2762>.

Ellis, Kevin, Catherine Wong, Maxwell Nye, Mathias Sablé-Meyer, Lucas Morales, Luke Hewitt, Luc Cary, Armando Solar-Lezama, and Joshua B. Tenenbaum. 2021. “DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning.” In *Proceedings of the 42nd ACM SIGPLAN International Conference on Programming Language Design and Implementation*, 835–50. PLDI ’21. ACM. <https://doi.org/10.1145/3453483.3454080>.

Fiorilla, Carmelo. 2026c. “<span class="nocase">A Fragment of Kiafura on ARC-AGI-2: Frozen Runs, What They Transferred, and Why Static Memory Needs a Reasoner</span>.” <https://doi.org/10.5281/zenodo.24063720>.

———. 2026a. “Reasoning Theory.” <https://doi.org/10.5281/zenodo.24063714>.

Geifman, Yonatan, and Ran El-Yaniv. 2017. “Selective Classification for Deep Neural Networks.” In *Neural Information Processing Systems*. <https://doi.org/10.48550/arXiv.1705.08500>.

Hutchins, Edwin. 1995. *Cognition in the Wild*. The MIT Press. <https://doi.org/10.7551/mitpress/1881.001.0001>.

Jolicoeur-Martineau, Alexia. 2025. “Less Is More: Recursive Reasoning with Tiny Networks.” *arXiv Preprint*. <https://doi.org/10.48550/arXiv.2510.04871>.

Kirkpatrick, James, Razvan Pascanu, Neil Rabinowitz, Joel Veness, Guillaume Desjardins, Andrei A. Rusu, Kieran Milan, et al. 2017. “Overcoming Catastrophic Forgetting in Neural Networks.” *Proceedings of the National Academy of Sciences* 114 (13): 3521–26. <https://doi.org/10.1073/pnas.1611835114>.

Laird, John E., Paul S. Rosenbloom, and Allen Newell. 1986. “Chunking in Soar: The Anatomy of a General Learning Mechanism.” *Machine Learning* 1 (1): 11–46. <https://doi.org/10.1007/bf00116249>.

Lieder, Falk, and Thomas L. Griffiths. 2019. “Resource-Rational Analysis: Understanding Human Cognition as the Optimal Use of Limited Computational Resources.” *Behavioral and Brain Sciences* 43 (February). <https://doi.org/10.1017/s0140525x1900061x>.

McCloskey, Michael, and Neal J. Cohen. 1989. “Catastrophic Interference in Connectionist Networks: The Sequential Learning Problem.” In *Psychology of Learning and Motivation*, 109–65. Elsevier. <https://doi.org/10.1016/s0079-7421(08)60536-8>.

Mitchell, Tom M. 1982. “Generalization as Search.” *Artificial Intelligence* 18 (2): 203–26. <https://doi.org/10.1016/0004-3702(82)90040-6>.

Mitchell, Tom M., Richard M. Keller, and Smadar T. Kedar-Cabelli. 1986. “Explanation-Based Generalization: A Unifying View.” *Machine Learning* 1 (1): 47–80. <https://doi.org/10.1007/bf00116250>.

Ouyang, Long, Jeffrey Wu, Xu Jiang, et al. 2022. “Training Language Models to Follow Instructions with Human Feedback.” In *Advances in Neural Information Processing Systems 35*, 27730–44. NeurIPS 2022. Neural Information Processing Systems Foundation, Inc. (NeurIPS). <https://doi.org/10.52202/068431-2011>.

Packer, Charles, Sarah Wooders, Kevin Lin, Vivian Fang, Shishir G. Patil, Ion Stoica, and Joseph Gonzalez. 2023. “MemGPT: Towards LLMs as Operating Systems.” *arXiv Preprint*. <https://doi.org/10.48550/arXiv.2310.08560>.

Rissanen, J. 1978. “Modeling by Shortest Data Description.” *Automatica* 14 (5): 465–71. <https://doi.org/10.1016/0005-1098(78)90005-5>.

Romera-Paredes, Bernardino, Mohammadamin Barekatain, Alexander Novikov, Matej Balog, M. Pawan Kumar, Emilien Dupont, Francisco J. R. Ruiz, et al. 2023. “Mathematical Discoveries from Program Search with Large Language Models.” *Nature* 625 (7995): 468–75. <https://doi.org/10.1038/s41586-023-06924-6>.

Russell, Stuart, and Eric Wefald. 1991. “Principles of Metareasoning.” *Artificial Intelligence* 49 (1-3): 361–95. <https://doi.org/10.1016/0004-3702(91)90015-c>.

Stengel-Eskin, Elias, Archiki Prasad, and Mohit Bansal. 2024. “ReGAL: Refactoring Programs to Discover Generalizable Abstractions.” In *International Conference on Machine Learning*. <https://doi.org/10.48550/arXiv.2401.16467>.

Wang, Guanzhi, Yuqi Xie, Yunfan Jiang, A. Mandlekar, Chaowei Xiao, Yuke Zhu, Linxi (Jim) Fan, and Anima Anandkumar. 2023. “Voyager: An Open-Ended Embodied Agent with Large Language Models.” *Trans. Mach. Learn. Res.* <https://doi.org/10.48550/arXiv.2305.16291>.

------------------------------------------------------------------------

1.  <div id="fn1">

    Kiafura is pronounced kia-FÚ-ra, with the stress on the u.<a href="#fnref1" class="footnote-back" role="doc-backlink">↩︎</a>

    </div>
