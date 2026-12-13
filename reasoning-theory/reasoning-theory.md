# Reasoning Theory

Carmelo Fiorilla (ORCID: https://orcid.org/0009-0008-9952-1477), Independent researcher. Preprint, 9 November 2026. License: CC BY 4.0.

- DOI: https://doi.org/10.5281/zenodo.24063714
- Zenodo record: https://zenodo.org/records/24063714
- PDF: https://asimov2011.github.io/asimov2011/reasoning-theory/reasoning-theory.pdf
- HTML page: https://asimov2011.github.io/asimov2011/reasoning-theory/

## 1 Introduction

Reasoning Theory (RT) is a theory of reasoning: it asks what is the least a system needs in order to reason, and what reasoning costs at that minimum. It has two halves. The *floor* says what cannot be removed: functions without which a system fails at a predictable point, and a cost below which a solution is not reachable. The *ceiling* says that nothing more is needed: that the floor functions, run at the floor cost, suffice. The floor of function is proved in this paper under RT’s definitions, except grammar extension, which rests on a conjecture; the floor of cost is proved where it says what cannot be reached and what reuse saves, and conjectured where it says what remains. The ceiling is stated as conjectures, with the experiments that would settle them. Where the two meet is the minimum, and a reasoner built there would have nothing left to optimise in its reasoning; what could still be improved is the substrate it runs on. Table 2 gives the status of every result.

A bound of this kind changes how systems are designed. Engines have an efficiency bound and messages a minimum length; where such a bound is known, design effort goes into approaching it, and a design that already sits at the bound has nothing left to gain. Reasoning has had no such bound: systems that reason are made cheaper by distillation, caching, pruning, early exit or plain hardware, and every gain is measured against the previous system, never against a floor. RT proposes one.

The ambition is deliberately narrow in form. RT supplies elementary separation results, an accounting of what reasoning costs, and conjectures that come with the experiments that would refute them. It does not offer an account of how people or language models reason internally, and it does not rank architectures. It states what any reasoner must contain to meet stated requirements, and what that costs at least. How this question differs from measuring intelligence, from bounded and computational rationality and from the psychology of reasoning is discussed in Section 12.

Figure 1 shows what the minimum removes. A reasoning episode, as systems usually run it, pays for reconstructing solutions it has met before, for searching without regard to budget, for sampling many candidates to choose among them by agreement, and for claims that later prove unsupported. RT assigns each of these costs to a result that removes it. What is left is fresh work on the unresolved part of the problem.

<figure id="fig:hero">

<figcaption><strong>Figure 1.</strong> What the minimum removes from a reasoning episode. Schematic, not to scale. Above each cost on the top bar is the result that targets it; on the bottom bar the removed costs are struck through. The amortised term $D/n$ is the one-time cost of distilling reusable control, shared over $n$ reuses (Proposition 5.1). What remains is fresh work on the part of the problem that no verified control covers. That this remainder is the whole of the irreducible cost is Conjecture 5.1. <em>(Diagram; see the PDF: <a href="reasoning-theory.pdf">reasoning-theory.pdf</a>)</em></figcaption>
</figure>

##### Contributions.

1.  A frame for reasoning in any substrate: an operational definition with a membership criterion, eleven axioms, the objects with which reasoners are described and built, and a reading of language models in the same terms (Sections 2, 3, 7 and 9).

2.  A minimum organised by requirement: three functions that no reasoner can drop, each with a separation theorem and a witness, and a fourth conditional on a conjecture; a rule that attributes a capability to the closure that absorbed the evidence (Section 4).

3.  A measurable form of the cost floor, which defines learning as shortening the description of answers given memory and prices identification in bits (Section 5).

4.  An instrument, $S=C\cdot Q_k$, that generalises pass@$k$ and separates failures of generation from failures of identification; a theorem that bounds identification by prior information; and a corollary on sampling and voting that explains published results on systems built by others (Section 4, Section 4.3 and Section 5).

5.  Predictions confirmed on the Kiafura fragment, the ceiling as conjectures with deciding experiments, and the conflations that most often invalidate claims about reasoning systems (Sections 6, 8, 10 and 11).

Place in the series & Reasoning Theory is a theory of reasoning: what any reasoner must contain and what reasoning costs (this paper). Kiafura is an architecture designed to overcome the limits of today’s systems and to reason with far less energy <span class="citation" cites="fiorilla2026kiafura">(Fiorilla 2026b)</span>. *A Fragment of Kiafura on ARC-AGI-2* reports the small part of Kiafura built and measured in ARC Prize 2026, whose tasks offered the right conditions <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>.  
Starting point & An open question, how little a reasoner can be, and the traditions that study reasoning and its cost (Sections 1 and 12); and the Kiafura fragment, whose behaviour shows at named points which functions a reasoner cannot do without.  
Done & The frame: definition, axioms, objects, a reading of language models (Sections 2, 3, 7 and 9). Three irreducible functions proved and a fourth conditional; a reachability bound and an amortization result. The instrument $S=C\cdot Q_k$, the bound on identification and the limit of voting, which explains the published evidence (Section 4, Section 4.3 and Section 5).  
Expected & That the floor functions, run at the floor cost, suffice; that the irreducible cost is fresh work, made of a generation term and an identification term; that a small active core over a large memory reaches it (Conjectures 5.1, 5.2, 8.1, 8.2 and 8.3).  
Unknown & Whether the floor is complete or another function is irreducible; where exactly N2 ends and N3 begins; whether the description-length form of the floor can be measured in practice; any quantitative law of the kind C3 asks for.  
Next & (1) The identification experiment: a small prior over compatible candidates added to an existing reasoner, whose gain Theorem 4.2 bounds in advance; (2) the quantitative level at which voting stops, on systems built by others; (3) the two terms of the floor measured on a fuller implementation, then the full anatomy and C3 (Section 8).  
Worth doing & For anyone evaluating a reasoner: report the items of Table 3, split failures into $1-C$ and $C-S$, freeze before evaluating. For anyone building one: spend on sampling only where a check of the claim itself exists; elsewhere, invest in the prior that chooses before investing in a larger generator.  

RT does not depend on a benchmark or an implementation. Its witnesses come from published results of others and from the Kiafura fragment, the small part of Kiafura built so far <span class="citation" cites="fiorilla2026kiafura">(Fiorilla 2026b)</span>. Its measurements are reported in <span class="citation" cites="fiorilla2026arc">Fiorilla (2026c)</span>; here each witness takes a few lines.

## 2 The object

A theory of the minimum needs a definition that excludes as much as it includes, or anything that regulates itself would count as a reasoner and the minimum would collapse to a thermostat.

> **Definition 2.1 (Reasoning).** Reasoning is the closed-loop control of an informational state toward an objective, through transformations that are selected and corrected by feedback, within finite resources. A system reasons on a task when observed consequences of its transformations can change what it continues, selects, corrects, accepts, abstains from, or stops.

A claim that some system reasons is evaluated only inside a declared *frame* $F=(\tau,\gamma,H,E_{\mathrm{ext}},I,B)$: the task or claim $\tau$, the causal granularity $\gamma$ at which components are distinguished, the horizon $H$ over which feedback and updates count, the external evidence interface $E_{\mathrm{ext}}$, the declared tools and channels $I$, and the resource contract $B$. A human, a model, a tool-using agent or a team can have different valid boundaries for different claims without contradiction.

> **Definition 2.2 (Reasoning episode).** Within a frame $F$, a causal process is a reasoning episode when it has: (R1) a task-level informational state, in any medium; (R2) at least one task-level candidate, a hypothesis, plan, program, procedure or trajectory, that is more than a raw actuator value; (R3) a consequence of that candidate that becomes causally available and can change continuation, selection, correction, strategy, acceptance, rejection, abstention or arrest; (R4) a terminal status governed by a criterion relative to the claim, so that the outcome is a verified solution, a rejection, a justified abstention or an explicitly provisional status; (R5) finite resources and a rule of arrest; (R6) an account of every non-exogenous component whose state is required for R1–R5, including components changed by evidence before the system was frozen.

> **Definition 2.3 (Reasoner).** A reasoner for a claim $q$ in frame $F$ is a minimal causal closure: a set of components that realises R1–R6 for $q$, contains every evidence-sensitive dependency that can change $q$ or its status, and has no proper subset that does the same. Minimal closures need not be unique.

Figure 2 draws the loop. The feedback that counts changes the status of candidates, not merely a physical variable, and acceptance and abstention are outputs of the loop on a par with the answer. “Closed loop” names this consequence-sensitive relation; in a time-unrolled causal graph the episode may be acyclic.

<figure id="fig:loop">

<figcaption><strong>Figure 2.</strong> The reasoning loop of Definition 2.1. State, transformation, consequence and verification form a closed loop under a finite budget, with three exits: emission, abstention and arrest. <em>(Diagram; see the PDF: <a href="reasoning-theory.pdf">reasoning-theory.pdf</a>)</em></figcaption>
</figure>

Five boundary cases fix the scope.

- *An elementary regulator.* A thermostat has state, objective, feedback and finite resources, but at ordinary device granularity it constructs no task-level candidate whose status changes. Generic feedback control is therefore not sufficient. A model-predictive controller that evaluates alternative future trajectories can satisfy R1–R5; the line is functional, not material.

- *Compiled capital.* A frozen mapping that emits a stored answer with no consequence-sensitive check executes past reasoning without reasoning now. We call its contents *compiled cognitive capital*. A system can show capability without performing a fresh episode, and this is the reason the cost floor can be low. Wrapped in a circuit that checks applicability and can reject or abstain, the same mapping becomes part of a reasoning episode again.

- *One step.* A system that constructs one candidate, verifies it and then emits or abstains does reason, though nothing iterates visibly: verification controls acceptance. Visible iteration is not necessary.

- *Delayed verification.* A verifier that acts later belongs to the episode if it can still change the status of the claim within the horizon; a check that only logs an error after an irrevocable claim does not. Inclusion is decided by causal effect, not by clock time.

- *Distributed and redundant systems.* Physical colocation is irrelevant: a person with notebook and software, or a model with tools and a verifier, can form one closure <span class="citation" cites="Hutchins_1995 Clark_1998">(Hutchins 1995; Clark and Chalmers 1998)</span>. Two independent verifier paths can give two incomparable minimal closures, so “the” reasoner is justified only when uniqueness is shown.

Two further distinctions follow. The *actual-run closure* is the set of components active in one episode; the *capability closure* is the set necessary or sufficient for a claim under declared interventions. A redundant component may be idle in a run and still belong to a capability closure. And a single episode does not require persistent cross-episode memory: a circuit that receives the whole task, evaluates candidates and verifies within one episode satisfies R1–R5. Persistent memory is central to accumulation and reuse, not to every episode.

##### Functional anatomy.

The candidate functions of a reasoner are state, objective, memory, transformations, alternatives, selection or control, feedback, verification, budget state and arrest. This list is not claimed to be minimal; reducing it is the subject of Conjecture 8.1.

> **Proposition 2.1 (Functional co-realization).** The relation between functions and physical components is many-to-many: one component may realise several functions, and one function may be spread across several components. A functional decomposition therefore does not imply that each function is a separable module; separability must be shown by intervention, substitution or ablation.

> **Proposition 2.2 (Language is not necessary).** The definitions and axioms of RT do not require the internal reasoning state to be a sequence of natural-language tokens. A graph-native, continuous, symbolic, biological or hybrid state satisfies them if it realises the causal functions.

Proposition 2.2 is a statement about the theory’s assumptions, not a claim that reasoning without language is better. It matters for the minimum: if the substrate is free, the minimum is a property of the functions, and the substrate is where the remaining optimisation lives.

## 3 Axioms

Table 1 lists the axioms. Each one is a condition the definition already presupposes, made explicit so that the theorems can cite it.

|     | Axiom                     | Statement                                                                                                                               |
|:----|:--------------------------|:----------------------------------------------------------------------------------------------------------------------------------------|
| A0  | Physical realizability    | Every realised reasoning event is a physical process and runs on finite physical resources.                                             |
| A1  | Informational state       | A reasoning process has a state $x$ carrying information causally relevant to later transformations.                               |
| A2  | Objective                 | A criterion $J$ distinguishes at least some acceptable states or trajectories from unacceptable ones.                              |
| A3  | Transformability          | A set $U(x)$ of admissible transformations exists, and at least one changes the state, the environment, or both.                      |
| A4  | Consequence observability | Some consequences of applied transformations are observed, estimated or otherwise made causally available.                              |
| A5  | Feedback causality        | Observed consequences can change continuation, selection, correction, acceptance, strategy or arrest.                                   |
| A6  | Finite budget             | At every step a finite resource state $b$ bounds compute, time, memory, observations, energy or risk.                              |
| A7  | Arrest                    | The process can terminate with a solution, a justified abstention, a change of strategy, or exhaustion.                                 |
| A8  | Persistent influence      | If the system has memory, information from earlier events can influence later reasoning without reconstructing those events.            |
| A9  | Verification relativity   | Verification is relative to a named claim and criterion; verifying source cases does not verify transfer, identification or optimality. |
| A10 | Causal attribution        | A capability is attributable only to an entity containing every component whose state was changed by the evidence relevant to it.       |

**Table 1.** The eleven axioms of RT.

RT does not assume that a reasoner needs an explicit world model, that reasoning is symbolic, that it iterates in visible time, that memory is neural or internal, that compression yields transfer, or that fitting the given examples exactly identifies a unique rule. Several of these non-assumptions become theorems below.

##### How to read the claims.

Every statement in this paper has one of six statuses, and Table 2 lists which results have which. *Proved* means a theorem or proposition proved here under RT’s definitions. *Logical* means a consequence of the definitions and axioms that needs no measurement: arithmetic, definitional statements and non-implications. *Conditional* means a statement that holds whenever its premises hold; whether a given system satisfies them is measured, not assumed. *Witnessed* means observed on the Kiafura fragment, with the measurements reported elsewhere <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>, or in published results of others. *Conjecture* means what we expect to hold, stated with the experiment that would settle it. *Programme* means what we propose to do. No statement moves between statuses by repetition.

| Status      | Results                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|:------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Proved      | exact fit does not identify (Theorem 4.1); identification requires prior information (Theorem 4.2); evidence consumption (Theorem 4.3); reconstruction and compression do not imply transfer or capacity (Theorems 4.4 and 4.5); budgeted unavailability (Theorem 5.1); availability is monotone under union (Proposition 5.3); coverage and the limit of voting (Proposition 4.1); the uncontrollable residual (Proposition 7.7); causal-closure attribution (Proposition 4.3); support is not generality (Proposition 7.5); a fixed mechanism need not give fixed outputs (Proposition 7.3) |
| Logical     | amortization (Proposition 5.1); grammar closure (Proposition 7.1); reachable-closure expansion (Proposition 7.8); language is not necessary (Proposition 2.2); co-realization (Proposition 2.1); the boundary cases of Section 2; the three consequences of Theorem 4.2; the identification, gate and boundary functions as irreducible relative to their stated requirements (Irreducible functions 4.1, 4.2 and 4.3)                                                                                                                                                                        |
| Conditional | frozen-control reuse (Proposition 7.2); generative capital (Proposition 7.4); virtualised context (Proposition 7.6); candidate–emission separation (Proposition 4.2); two timescales (Proposition 5.2)                                                                                                                                                                                                                                                                                                                                                                                        |
| Witnessed   | the witnesses of Section 4; the novelty boundary, abstention without identification and majority is not identification, on the Kiafura fragment (Predictions 6.1, 6.2, 6.3); the behaviour of sampling and voting in published results of others (Section 4.3, Prediction 6.4)                                                                                                                                                                                                                                                                                                                |
| Conjecture  | all twelve conjectures (Table 4); the form of the floor (Conjecture 5.2); grammar extension as an irreducible function (Irreducible function 4.4, conditional on Conjecture 4.1); and the thesis that a reasoner built to the minimum has nothing left to optimise, which rests on Conjectures 8.1 and 5.1                                                                                                                                                                                                                                                                                    |
| Programme   | the identification experiment, then the two terms of the floor, then the anatomy and the bandwidth law (Section 8); the quantitative level at which voting stops (Prediction 6.4); the predictions on language models (Section 9); the open problems (Appendix C)                                                                                                                                                                                                                                                                                                                             |

**Table 2.** The status of every result in this paper.

## 4 The floor of function

A function belongs to the floor when removing it makes a reasoner fail a stated requirement in a way no other part can repair. Irreducibility is always relative to a requirement: choosing correctly when the evidence leaves several answers, making only warranted claims, knowing its own transfer, producing transformational novelty. Each of the first three subsections states a separation theorem, the function it makes irreducible, and a witness: the Kiafura fragment where it lacks the function, failing where the theorem says. The fourth, grammar extension, rests on a conjecture and is marked as such. The theorems hold for every substrate.

### 4.1 Identification

> **Theorem 4.1 (Exact fit does not identify).** For any finite set of examples, if two hypotheses $h_1\neq h_2$ agree on every example and disagree on at least one admissible unseen input, then exact fit on the examples does not identify a unique hypothesis.

The proof is the construction in Figure 3. The result belongs to the family of identification in the limit <span class="citation" cites="Gold_1967">(Gold 1967)</span>, stated for the finite, one-shot setting in which reasoners are actually used. A verifier that checks candidates against the evidence cannot, by itself, choose among the candidates that pass.

<figure id="fig:fit">

<figcaption><strong>Figure 3.</strong> The construction behind Theorem 4.1, illustrated on grid puzzles. Two rules agree on every example and disagree on the query. Any verifier that checks candidates against the examples accepts both. <em>(Diagram; see the PDF: <a href="reasoning-theory.pdf">reasoning-theory.pdf</a>)</em></figcaption>
</figure>

> **Irreducible function 4.1 (Identification function).** Wherever the evidence admits more than one compatible hypothesis, a reasoner needs a function that chooses among them and is distinct from the verifier that checks them. Agreement among candidates does not perform this function.

> The Kiafura fragment has a verifier and no identification function. Wherever two complete compatible classes were preserved, the correct one was among them on every test input, and the system could not choose <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>. In a preserved counterexample three of four independently compiled runs agreed on the same wrong answer and the fourth held the correct one. A majority vote, the selection rule of self-consistency decoding <span class="citation" cites="wang2022selfconsistency">(Wang et al. 2022)</span>, would have emitted the error.

The witness also shows why this function belongs to the minimum of cost and not only of correctness. A system without it must either abstain, losing answers it already holds, or generate more candidates in the hope that agreement will settle the choice, spending work that cannot settle it.

### 4.2 What identification is made of

Theorem 4.1 says that fit cannot choose. The next result says what can, and how much of it is needed. Fix a task with evidence $D$, examples, tests or observations, and a query $x$. Let $H_D$ be the hypotheses consistent with all of $D$, and group them by their output on $x$ into $K$ distinct classes $y_1,\dots,y_K$. Tasks are drawn from some distribution; write $p_j=\Pr(y^\ast=y_j\mid
D)$ for the probability, under that distribution, that class $j$ is the correct one. A reasoner holds an internal state $R$, formed before the task, and emits a set $A$ of at most $k$ classes computed from $D$, $R$ and its own randomness. Its identification quality is $Q_k=\Pr(y^\ast\in
A)$ over tasks whose correct class is among the $K$.

> **Theorem 4.2 (Identification requires prior information).**
>
> 1.  If hypotheses are deterministic and the evidence is noise-free, every hypothesis in $H_D$ has the same likelihood on $D$, so $p_j$ is the task prior restricted to the compatible classes. For a given state $R$, $\Pr(y^\ast\in A\mid D)=\mathbb{E}\big[\sum_{j\in
A}p_j\big]$, which is at most the total mass of the $k$ most probable classes: success depends only on how well the reasoner’s ranking matches $p$.
>
> 2.  If the $p_j$ are uniform, every reasoner has $Q_k=\min(1,k/K)$, whatever it computes from $D$.
>
> 3.  Let $R$ be formed by experience that may be correlated with the source of tasks, and let the correct class be uniform given $D$ alone. A reasoner that always emits the correct class holds information about it that $D$ does not contain: $I(y^\ast;R\mid D)\ \ge\ \log_2 K-\log_2
k$ bits.
>
> 4.  More generally, under the conditions of (iii) and with $K>k$, a reasoner that emits $k$ classes (padding never lowers $Q_k$) with identification quality $Q_k=1-P_e$ holds $I(y^\ast;R\mid D)\ \ge\ \log_2
K-h(P_e)-(1-P_e)\log_2 k-P_e\log_2(K-k)$, where $h$ is the binary entropy; (iii) is the case $P_e=0$.

*Proof.* With $R$ given, the output depends only on $D$ and on randomness independent of $y^\ast$, so $A$ is independent of $y^\ast$ given $D$ and $\Pr(y^\ast\in A\mid D)=\mathbb{E}[\sum_{j\in
A}p_j]$; the bound in (i) follows by choosing the $k$ largest $p_j$, and (ii) is the uniform case. For (iii), $H(y^\ast\mid D)=\log_2 K$ under the uniform prior, and certain success means $y^\ast\in A$ with $|A|\le k$, so $H(y^\ast\mid D,R)\le\log_2 k$; the difference is $I(y^\ast;R\mid D)$. For (iv), $A$ is computed from $D$, $R$ and randomness independent of $y^\ast$, so $H(y^\ast\mid D,R)\le H(y^\ast\mid A,D)$. Let $E$ indicate $y^\ast\notin A$. As in the proof of Fano’s inequality <span class="citation" cites="Cover_2005">(Cover and Thomas 2005)</span>, $H(y^\ast\mid A,D)\le
H(E)+(1-P_e)\log_2 k+P_e\log_2(K-k)$, since given $E=0$ the answer is one of the $k$ emitted classes and given $E=1$ one of the other $K-k$; $H(E)=h(P_e)$ and $H(y^\ast\mid D)=\log_2 K$. $\square$

Theorem 4.2 turns the identification function into a quantity, and three consequences follow directly.

*Identification is a prior.* The only thing that can raise $Q_k$ above $k/K$ is information about which compatible class nature tends to choose, held by the reasoner before the task. The minimal identification organ is therefore a prior over compatible hypotheses, and $Q_k$ measures how good that prior is.

*A prior need not be a table.* Theorem 4.2 locates the information, not the mechanism: a description-length search <span class="citation" cites="liao2025arcagi">(Liao and Gu 2025)</span>, a scorer trained before the task, or weights adapted at test time from pretraining are all ways of realising $R$, and computation spent at test time can evaluate a prior that no table could store. What computation on $D$ cannot do is add information about $y^\ast$ that neither $D$ nor $R$ contains.

*Voting over samples adds no information.* Samples drawn from a generator that sees only $D$ and $R$ fall under Theorem 4.2: a majority vote over them estimates the generator’s own preference and carries no evidence about $y^\ast$ beyond what $R$ already held. More samples move the vote toward the generator’s best guess; they cannot move it past that guess. The statement concerns samples from one generator. A vote across generators whose priors differ and whose errors are independent given $y^\ast$ can add information, as in Condorcet’s jury theorem <span class="citation" cites="Grofman_1983">(Grofman, Owen, and Feld 1983)</span>; that information was held by the generators before the task, which is Theorem 4.2 again. Generators built by the same method do not meet the independence condition, and the counterexample of the Kiafura fragment shows it.

*The contract sets the price.* With $K\le k$ no prior information is needed: every compatible class can be emitted. With $K>k$ the reasoner must supply $\log_2(K/k)$ bits or accept a success rate of $k/K$. A fail-closed reasoner with one output and no prior, facing $K=2$, abstains because it has nothing to choose with. Between these extremes the price is graded: by (iv), each level of $Q_k$ above $k/K$ has a minimum number of bits.

> In the Kiafura fragment, every preserved conflict had exactly two compatible classes and the correct one among them: $K=k=2$, so a second output would have resolved all of them at no information cost, while under a single output the reasoner abstained <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>. The counterexample in which three runs agreed on a wrong answer is the voting consequence: runs built by the same method agreed through a shared bias, not through evidence.

### 4.3 What sampling can and cannot buy

Theorem 4.2 says what sampling many answers and picking one, by vote or by a learned scorer, can achieve; it is the most common way to spend more computation on a hard problem. Fix a query and suppose a generator returns output classes independently, class $j$ with probability $q_j$, where $q$ is the generator’s own preference and need not match the task prior $p$. Let $y^\ast$ be the correct class.

> **Proposition 4.1 (Coverage and the limit of voting).**
>
> 1.  The probability that at least one of $n$ samples is correct, $1-(1-q_{y^\ast})^n$, rises with $n$ toward $1$ whenever $q_{y^\ast}>0$.
>
> 2.  A majority vote over $n$ samples converges, as $n$ grows, to the generator’s most probable class; its probability of being correct tends to $1$ if $y^\ast$ is that class and to $0$ otherwise.
>
> 3.  On a query where the generator’s most probable class is wrong but $q_{y^\ast}>0$, one sample is correct with probability $q_{y^\ast}$ and a large vote almost never is: adding samples makes the vote worse.
>
> 4.  Under a contract of $k$ answers, the $k$ most frequent classes converge to the generator’s $k$ most probable classes; (ii) and (iii) hold for the $k$-set in place of the single favourite.

*Proof.* (i) The samples are independent. (ii) By the law of large numbers the empirical frequencies converge to $q$, so the most frequent class converges to the most probable one when it is unique. (iii) follows from (ii). (iv) as (ii). $\square$

Over a population of queries, then, the chance that some sample is right tends to availability $C$, the share of queries on which the generator can produce the correct class at all, while the accuracy of voting tends to the share on which the generator’s favourite is correct. The difference is the identification gap of Section 5, and it does not close with more samples. By Theorem 4.2 it closes only with information about $y^\ast$ that the samples do not contain: a check of the claim itself, such as a test suite or a proof checker, or a prior that is better than the generator’s own. A scorer trained on the same information as the generator is a second prior, and a vote over its choices converges to its own favourite in the same way.

> <span class="smallcaps">Systems built by others.</span> sample repeatedly from language models and find that the share of problems solved by at least one sample keeps rising as samples are added. Where answers can be checked automatically, by unit tests or proof checkers, that rise becomes solved problems; where they cannot, majority voting and reward-model selection level off long before the sampling budget is spent. find that the accuracy of voting can first rise and then fall as calls are added, and trace it to a mix of easy and hard queries. Both findings are what Proposition 4.1 predicts: coverage tends to availability, a vote tends to the generator’s favourite, an automatic checker supplies the missing information, and on queries where the favourite is wrong more votes make things worse.

The result separates two uses of a verifier. A verifier that checks the claim itself, that the program passes the hidden tests or that the proof is valid, carries information about $y^\ast$ and turns availability into success. A verifier that checks only consistency with the evidence, that a candidate reproduces the given examples, accepts every compatible class (Theorem 4.1) and carries none. Spending more on generation and voting is therefore worth it in the first regime and wasted in the second, and the instrument of Section 5 tells which regime a system is in.

### 4.4 The gate

> **Proposition 4.2 (Candidate–emission separation).** False internal candidates do not entail false external claims when every external claim passes a sound, claim-relative verifier that cannot be bypassed. Conversely, the quality of the candidates cannot guarantee reliability when unsupported claims can bypass verification or when the verifier is unsound for the claim.

Together with Theorem 4.1, Proposition 4.2 sets a limit: exactness on the examples is soundness for the claim “this candidate reproduces the examples”, not for the claim “this is the answer”. A gate that verifies against demonstrations certifies support, not truth.

> **Irreducible function 4.2 (Emission gate with abstention).** For a reasoner whose external claims must be warranted, generation and emission must be separate functions, connected by a gate that verifies each claim against a named criterion and cannot be bypassed, and the reasoner must be able to emit a named abstention when nothing passes. Selective prediction <span class="citation" cites="geifman2017selective">(Geifman and El-Yaniv 2017)</span> is the statistical form of this function.

> In the Kiafura fragment no emission left the gate without demonstration verification, across all frozen runs, and a small number of verified emissions were still wrong on the hidden test outputs <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>. Both halves of Proposition 4.2 appear in one system: the gate held, and support was not truth.

Without the gate, the cost of an unsupported claim is paid downstream, by whoever acts on it and has to correct it. With the gate, that cost is never incurred, which is why the gate sits on the cost floor and not above it.

### 4.5 The evaluation boundary

> **Theorem 4.3 (Evidence consumption).** If evaluation evidence $E$ causally changes the persistent state of an entity $R$, a later success of the modified entity $R'$ on $E$ is not evidence of prospective transfer by $R'$ with respect to $E$.

*Proof.* By A10 the modified state is causally downstream of $E$, so $E$ belongs to the construction history of $R'$, not to unseen evaluation evidence. $\square$

> **Theorem 4.4 (Reconstruction does not imply transfer).** A system may reconstruct every source case exactly while having no valid reuse outside those cases.

> **Theorem 4.5 (Compression does not imply capacity).** A representation can be shorter than its source corpus without enlarging the set of tasks that are reachable or identifiable.

Theorems 4.4 and 4.5 are proved by existence: a lookup table reconstructs everything and transfers nothing, and a compressed lookup table is shorter and transfers nothing either. Theorem 4.3 applies A10 to the developer.

> **Proposition 4.3 (Causal-closure attribution).** When a developer, a tool or a learning rule observes evidence and changes the policy or memory of a system, the effective reasoner for the resulting capability includes that component until the modified state is frozen and evaluated on evidence it has not seen.

*Proof.* By A10 a capability is attributable only to an entity containing every component whose state the relevant evidence changed; the developer, tool or learning rule is such a component until the state is frozen. $\square$

> **Irreducible function 4.3 (Evaluation boundary).** A reasoner must be frozen before it is evaluated, and its transfer measured on cases outside every source it was built from. Reconstruction rates and compression ratios describe construction, not capability.

> A cumulative solve count for the Kiafura fragment, 512 of 1000 tasks, included the 500 sources it was compiled from. Counted against the boundary, each frozen run, compiled from 100 tasks and allowed one answer, reached 39 to 63 tasks beyond its own sources <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>. A rehearsal set showed an emission rate that turned out to be an artifact of source overlap.

This function is on the floor for a reason that concerns the minimum directly. Without the boundary, a system cannot tell compiled capital from transfer, and so cannot know which part of its work was already paid for.

### 4.6 Grammar extension

The novelty scale of Section 7 locates this function: search, composition and correction inside a fixed grammar reach N0 to N2; N3 needs the outer loop.

> **Conjecture 4.1 (Abductive extension).** When the residual of a problem is not controllable inside the current representational closure, success requires new evidence or an extension of the hypothesis space.

> **Irreducible function 4.4 (Grammar extension (conditional on Conjecture 4.1)).** A reasoner expected to produce transformational novelty needs a function that proposes and verifies extensions of its own representation. Search inside a fixed closure stops at N1 and N2, whatever its budget.

> The Kiafura fragment has a fixed operational vocabulary and no extension function. Its external solves were all of the within-grammar type, with none on tasks designed to require new abstractions, and its transfer grew with new vocabulary rather than with more experience <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>.

## 5 The floor of cost

### 5.1 Reachability

> **Theorem 5.1 (Budgeted unavailability).** Let a solution require minimum realised cost $C^\ast$ and let the reasoner’s available budget be $B$ (A6). If $C^\ast>B$, the solution is not operationally reachable by that reasoner in that state, even when it is expressible in the reasoner’s formalism.

*Proof.* Operational reachability requires a realised trajectory to the solution whose cost fits the remaining budget; every such trajectory costs at least $C^\ast>B$. $\square$

Theorem 5.1 is the reason reachability, not expressibility, is the operative notion, and Proposition 7.8 says when a change enlarges it. The practical reading is that budget is a control variable: a reasoner that represents what it has left can stop, change strategy or abstain before spending what cannot pay off. In the Kiafura fragment, rules composed from its own operators were expressible in its vocabulary and still out of reach of its single-step controller <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>.

### 5.2 Amortization

> **Proposition 5.1 (Cognitive-capital amortization).** Let fresh solution cost be $F$, one-time distillation cost $D$ and reuse cost $R<F$. After $n$ valid reuses the average lifecycle cost per solved instance is $$\bar
C(n)=\frac{D+nR}{n}=R+\frac{D}{n},$$ which tends to $R$; reuse is cheaper over the lifecycle than fresh reconstruction once $D+nR<nF$.

> **Proposition 5.2 (Two timescales).** A reasoner may use a fixed mechanism within each episode while its lifetime capability changes through verified updates to persistent memory, grammar, policy or verification assets. Fixed episode parameters do not imply fixed lifetime capability.

Proposition 5.1 is arithmetic; whether a given memory satisfies $R<F$ is an empirical question. Its consequence for the minimum is that every solution already verified should cost, in the limit, only its reuse. Proposition 5.2 says where the saving accumulates: in what persists between episodes, without retraining the mechanism that runs inside them.

What is left after reuse is the part of a problem that no stored, verified control covers. We call it the *unresolved difference*, and the work spent on it *fresh work*.

> **Conjecture 5.1 (Fresh-work principle).** The irreducible cost of a reasoning episode is fresh work on the unresolved difference between the problem and reusable verified control. A reasoner that reuses all applicable verified control, identifies among compatible candidates without resampling, and emits only through a gate spends nothing above this cost apart from the amortised distillation term.

Conjecture 5.1 is the central claim of RT and it is not proved here. The floor results assign each cost on the top bar of Figure 1, other than fresh work, to a function that targets it. That these functions remove those costs entirely, and that what remains is exactly fresh work with nothing else irreducible, is what the conjecture asserts.

Theorem 4.2 suggests the form the floor should take. Fresh work has two parts: producing the correct hypothesis where reusable control does not reach it, and choosing it among the compatible ones.

> **Conjecture 5.2 (Form of the floor).** For a reasoner with verified memory $M$ facing a task whose correct hypothesis is $h^\ast$, under a contract of $k$ outputs with $K$ compatible classes, the minimum fresh work is of the order of $$L(h^\ast\mid
M)\;+\;\log_2\frac{K}{k},$$ where $L(h^\ast\mid M)$ is the length of the shortest description of $h^\ast$ given $M$. The first term is the generation part and is what availability $C$ measures; the second is the identification part, bounded by Theorem 4.2, and is what $Q_k$ measures.

The first term also gives Theorem 4.5 its positive counterpart. Compressing the past, $L(\text{sources})$, says nothing about capacity. What capital is worth is how much it shortens the description of future solutions, $L(h^\ast\mid
M)$ against $L(h^\ast)$. In RT, that is what learning means.

### 5.3 An instrument

To approach a floor one needs to see how far above it a system runs. For a query with correct answer $y^\ast$, let $U$ be the set of distinct answers the reasoner generates and keeps as admissible, and $A_k\subseteq U$ the answers it gives under a contract that allows $k$ of them. The contract is part of the task: $k=1$ for a system in use that must give one answer, $k$ answers in a pass@$k$ evaluation. Define $$C=\Pr\left(y^\ast\in U\right),\qquad
Q_k=\Pr\left(y^\ast\in A_k\mid y^\ast\in U\right),\qquad
S=\Pr\left(y^\ast\in A_k\right)=C\cdot Q_k .$$ $C$ is availability: whether the right answer existed anywhere in the system. $Q_k$ is identification quality: whether, once it existed, it was chosen. The gap $1-C$ is a generation deficit and the gap $C-S$ is an identification deficit. They call for different functions, and a single score cannot tell them apart. The multiplicity $K=|U|$ per query says how often the identification function is needed: where $K\ge2$ dominates, identification is structural. The decomposition generalises pass@$k$ <span class="citation" cites="chen2021evaluating">(M. Chen et al. 2021)</span>, which measures $S$ for $k$ samples and leaves $C$ and $Q_k$ confounded; in this notation the instrument used on the Kiafura fragment <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span> is the case $k=2$.

> **Proposition 5.3 (Availability is monotone under union).** If candidate sources are added without removing or altering earlier candidates, availability cannot fall: $U_m\subseteq U_{m+1}$ implies $C_{m+1}\ge C_m$. Success $S$ need not rise, since more classes, contention for budget or a destructive aggregation rule can lower $Q_k$.

*Proof.* If $y^\ast\in U_m$ then $y^\ast\in U_{m+1}$, so the indicator of availability can only rise; averaging over tasks gives $C_{m+1}\ge C_m$. $\square$

Two accounting rules follow. Evidence exposure and the number of memories it is partitioned into are different causal variables: comparing one memory built from a hundred sources with two built from two hundred changes both, and identifies neither. A partition effect is measured only by holding the evidence fixed and comparing partitions under matched procedures and budgets. And a count of agreeing memories is a probability only under assumptions of calibration and independence; memories built by the same method share primitives, conventions and biases, and can agree on the same error.

The instrument is also a test of waste. Work that raises $C$ on inputs where the correct answer was already in $U$ is spent above the floor; so is sampling that leaves $Q_k$ unchanged. In the Kiafura fragment, abstention was never empty generation: candidates were produced and checked on every task the system left unresolved. On most of them no candidate reproduced the examples, a generation deficit; where compatible classes survived and were preserved, the correct one was among them and was not chosen, an identification deficit <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>. The instrument separates the two; a single abstention count does not. Table 3 lists what an evaluation must state for its numbers to be read against the floor.

| Item         | What to state                                                                              | Result               |
|:-------------|:-------------------------------------------------------------------------------------------|:---------------------|
| Budget       | compute, time and attempts per task; whether a gain came from expressivity or reachability | Theorem 5.1          |
| Multiplicity | distribution of $K$; failures split into $1-C$ and $C-S$                     | Theorem 4.1          |
| Contract     | outputs allowed; abstention policy; coverage reported next to error                        | Proposition 4.2      |
| Boundary     | when the system was frozen; overlap between construction and test material                 | Theorems 4.3 and 4.4 |
| Lifecycle    | distillation and reuse cost of persistent memory, not only recall                          | Proposition 5.1      |
| Novelty      | N1, N2 or N3 against a stated reference grammar                                            | Conjecture 4.1       |

**Table 3.** Minimal report for reading an evaluation against the floor.

## 6 What the floor predicts

An irreducible function is also a prediction: a system without it fails where the theory says. This is what lets RT be wrong. The predictions below were stated before the measurements that checked them.

> **Prediction 6.1 (Novelty boundary).** A reasoner with a fixed compiled grammar and no extension function solves external tasks of the within-grammar type and none of the type that requires new abstractions.

Confirmed on the Kiafura fragment: every external solve beyond its sources was within-grammar, and none of the tasks designed for new abstractions was solved <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>. How the two kinds of task were told apart is stated with the measurement <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>.

> **Prediction 6.2 (Abstention without identification).** A gated reasoner without an identification function, facing fresh tasks that require new abstractions, abstains on almost all of them and emits no unsupported answer; any exact solve falls inside its operational vocabulary.

Confirmed: five predictions of this form, derived from the missing functions together with rates measured earlier, were committed to a public repository before a run of the Kiafura fragment on held-out public tasks, and the run confirmed four of them, the fifth being vacuously consistent <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>.

> **Prediction 6.3 (Majority is not identification).** In a system with several independent candidate sources, majority agreement does not certify correctness: there are cases where the majority is wrong and a minority holds the answer.

Confirmed by a preserved counterexample <span class="citation" cites="fiorilla2026arc">(Fiorilla 2026c)</span>. The prediction applies to every method that selects by voting over sampled trajectories.

> **Prediction 6.4 (Saturation of voting).** In a generative model that selects by majority vote over its own samples, the gain from adding samples saturates at the accuracy of the model’s own preference among compatible answers; on tasks where all candidates pass the available checks, a verifier that only checks consistency with the evidence does not raise $Q_k$.

Consistent with independent results on systems built by others <span class="citation" cites="brown2024large Chen_2024">(Brown et al. 2024; L. Chen et al. 2024)</span>, which Proposition 4.1 explains. Its quantitative form, that the level at which voting stops is the share of queries on which the generator’s favourite is correct, is still to be tested.

Each prediction is anchored in a missing function, each could have failed, and each locates a failure in a named part. The same reading applies to any design. For large language models used as reasoners, the floor functions most at risk are identification, when it is delegated to sampling and voting, and the evaluation boundary, when benchmark data can enter construction through pretraining.

## 7 The objects of the theory

The floor needs only the definitions of Section 2. Describing and building a reasoner that sits on it needs more: how a solution is represented, what memory keeps, how context stays bounded, what an unwarranted claim is, how control meets a residual it cannot move, and what counts as new. This section defines these objects once; the ceiling, and any architecture described in RT’s terms, uses them without redefinition.

### 7.1 Solutions

> **Definition 7.1 (Solution Vector).** An operational solution is described by seven coordinates $Z=(\Phi,H,\Theta,\Pi,R,V,B)$: the representation $\Phi$ in which the problem is expressed; the executable graph $H$ of typed operators and causal dependencies; the parameters and bindings $\Theta$ that instantiate it; the control $\Pi$ that activates, orders, branches and corrects; the residual $R$, the operational difference between current behaviour and objective; the verification and stopping contract $V$; and the resources $B$.

“Vector” is logical, not numerical. Seven disconnected buckets are not enough: the relations among coordinates are causal information, an operator consumes a representation, a binding instantiates a role, a residual attributes error to a coordinate, a verifier certifies an effect, a path consumes budget. A natural realisation is a typed hierarchical causal hypergraph. The Solution Vector describes a solution trajectory; it is not the anatomy of a reasoner.

For a candidate solution RT separates four properties. It is *expressible* if the formalism can describe it; *contained* if it lies in the closure of available memory and transformations; *identifiable* if the evidence distinguishes it from the alternatives; and *reachable* if a controller can construct it within the budget. Given examples $D=\{(x_i,y_i)\}$, the exact-fit set is $\Omega_D=\{h: h(x_i)=y_i\ \forall
i\}$; when many candidates are equivalent on the evidence they are best held as a region rather than enumerated, which saves work without pretending to identify.

> **Proposition 7.1 (Grammar closure is representational sufficiency).** If every target solution of a finite corpus has a derivation in the closure of an open typed grammar $G$, then $G$ is representationally sufficient for that corpus. This does not imply that any controller can identify or reach those derivations within budget.

### 7.2 Memory and cognitive capital

> **Definition 7.2 (Evidential and operational memory).** *Evidential memory* preserves what occurred: inputs and outputs, observations, conditions, provenance, results and failures. *Operational memory* preserves verified control in frozen form: procedures, relations between conditions and actions, invariants, corrections, exclusions, verified trajectories and conditions of applicability.

Three things can be frozen, and they are not the same. A *frozen result* maps a problem to an answer. A *frozen procedure* maps a class of problems and its visible parameters to an answer. A *frozen discovery control* generates hypotheses, derives their consequences, measures the residual, transforms hypotheses or representation, verifies and consolidates: it does not contain future ideas, it contains a policy that makes them producible and testable.

> **Definition 7.3 (Cognitive capital).** Cognitive capital is verified past reasoning kept as operational memory, so that later compatible problems cost less. It is *executive* when it applies or adapts known control; *generative* when its use produces hypotheses, compositions or representations not stored as complete artifacts; *transformational* when it proposes and validates changes to the representation, grammar or operator basis itself.

> **Proposition 7.2 (Frozen-control reuse).** If a verified trajectory can be represented as an operational artifact with open parameters, valid applicability conditions and cheaper activation and adaptation than fresh reconstruction, then storing it can reduce fresh work on later compatible tasks.

> **Proposition 7.3 (A fixed mechanism need not give fixed outputs).** If a transition or generation mechanism $F_\theta$ stays fixed while state, memory, input, evidence or seed vary, the outputs it can realise are not limited to artifacts stored as complete outputs in memory.

*Proof.* A fixed adder realises sums it has never stored; any fixed mechanism whose output depends on varying input does the same. $\square$

> **Proposition 7.4 (Generative capital).** If a frozen artifact $a$, applied to new task-visible state, generates a hypothesis $h$ not stored as a complete artifact, and $h$ is verified under a named claim, then $a$ functions as generative cognitive capital for that claim and domain.

Propositions 7.2, 7.3 and 7.4 are conditional; whether a real memory satisfies their premises is measured, not assumed. The value of an artifact can be written as its generative density, $\rho(a)$, verified capacity enabled per unit of storage, activation and adaptation cost. Only verified gains in reachable capability count as capacity enabled, not candidate counts or surface novelty. A frozen result is not generative capital; a stored discovery procedure can be, even before any of its future outputs exists.

### 7.3 Differentiation, integration and families

> **Definition 7.4 (Differentiation and integration).** *Differentiation* turns a verified experience into operational factors: it separates invariants from bindings, causal operators from implementation detail, reusable control from the source trajectory, applicability from provenance, and verification from generation. *Integration* is the forward process: task-visible evidence and operational memory are combined into a Solution Vector and a verified trajectory.

A source trajectory is not an operational factor because it has been converted into a graph or stripped of a few literals. Passing the *copy barrier* requires typed interfaces, free parameters, applicability conditions visible from the task, counterfactual validity, and the ability to take part in compositions the factor was not extracted from.

A *solution family* is a class of solution graphs that share a causal skeleton and differ in contingent parameters, bindings, orientations, counts, roles or branches: $F=(E_F,I_F,T_F,\Theta_F,\Pi_F,R_F,V_F,B_F)$, with supported experiences $E_F$, causal invariants $I_F$ and an open template $T_F$. Families form at least a specialisation graph; that they form a concept lattice, with $F_a\preceq F_b$ exactly when $E_a\subseteq E_b$ and $I_a\supseteq I_b$, holds only under explicit closure assumptions on the experience–attribute relation and is an open construction. Description length <span class="citation" cites="Rissanen_1978">(Rissanen 1978)</span> can guide splitting and merging, $C(F)=L(T_F)+\sum_{H_i\in
E_F}L(H_i\mid T_F)$, but by Theorem 4.5 it is not a proof of capacity. *Semantic Mengoli* is the minimisation that removes everything not causally necessary to preserve a target behaviour; it reduces representation, activation or search, not merely syntax.

> **Proposition 7.5 (Support is not generality).** The number of experiences that support an artifact does not by itself determine its causal role or transferability. A singleton with an open interface can transfer; a frequent artifact can be useless.

*Proof.* A lookup entry seen once can carry an open, parameterised relation that a later task instantiates, and an entry seen many times can be specific to its sources; support count is a fact about construction, not about the relation’s interface. $\square$

A singleton family is admissible as evidence; promoting it to a generative operator requires an open interface, counterfactual validity, composition, residual correction or observed transfer.

### 7.4 Context

Let $M_t$ be persistent evidential and operational memory, $q_t$ the current task state and $A_t\subseteq
M_t$ the part activated for the episode. The active working state is $W_t=q_t\cup A_t\cup\{\text{current
trajectory}\}$.

> **Definition 7.5 (Effective context).** The effective context of an episode is $C^{\mathrm{eff}}_t=W_t\cup\mathrm{Reachable}(M_t,q_t,\Pi_t,B_t)$: what can actually influence the trajectory within budget. It separates stored capacity, addressable capacity, activatable capacity and operational context. *Context virtualisation* is the use of a finite active state over persistent, selectively addressable memory whose size grows independently of the working window.

> **Proposition 7.6 (Virtualised context).** If persistent memory $M$ exceeds active state $W$, and a routing and activation mechanism can make the relevant subset $A\subseteq
M$ causally available within budget without materialising $M$, then the effective context exceeds the size of the active state.

Proposition 7.6 does not imply perfect recall, bounded routing cost under unbounded growth, or literally infinite information. It requires stable addressing, provenance, relevance routing, explicit activation cost, deactivation, detection of missing context, versioning and a check that what is retrieved applies. A long token window is one implementation of working state, not of memory: everything in it competes for compute, evidence and executable control are not distinguished, and it still ends.

### 7.5 Speculation and emission

> **Definition 7.6 (Unjustified emission).** An unjustified emission is an external claim whose asserted epistemic status is not supported by the named verification, evidence and provenance available to the reasoner.

Internal hypotheses may be wrong, incomplete or mutually inconsistent; that is speculation, not hallucination. Emitting an unverified candidate as fact, omitting known ambiguity, reporting reconstruction as transfer, or suppressing a failed verification are unjustified emissions. A justified abstention is preferable to any of them. External claims carry a status: verified, supported but incomplete, hypothesis, uncertain, or abstention.

### 7.6 Control and the residual

A generic discrete reasoning dynamics is $x_{k+1}=T(x_k,u_k)$, $o_k=E(x_k)$, $e_k=R(o_k,g)$, where $u$ is an admissible structural action, $E$ execution or prediction, $g$ the objective information available and $e$ the residual. The control problem is to drive the relevant residual into an acceptance region while keeping evidence boundaries and the budget viable. *Discrete structural descent* (DSD) is residual-driven correction of this kind in a discrete, non-differentiable space: execute or predict, measure the residual, apply an admissible structural action, execute again, until the target is within tolerance or the controller diagnoses that the action basis cannot control the residual. It requires executable consequences, observable feedback and a controllable action space, not differentiability. A design principle, not a result, accompanies it, *noise shaping*: moving nuisance and ambiguity out of the channel that identification and control read, so that what they read is increasingly the structure that decides the answer, never by hiding error that bears on acceptance. Whether a general law links error growth, feedback bandwidth and corrective authority is conjecture C3; data-rate theorems in control <span class="citation" cites="Minero_2009">(Minero et al. 2009)</span> are the bound any such law must improve on.

> **Proposition 7.7 (Uncontrollable residual).** Fix a sufficiently complete state, an admissible transition system, an initial state and an acceptance criterion, and let a residual component start outside its acceptance range. If that component is invariant under every admissible transition from every state reachable from the initial state, then no trajectory of the system reaches acceptance. If the target is reachable by a larger system, some element of the declared boundary must change: evidence, representation, action basis or another stated assumption.

*Proof.* By induction on the length of a transition sequence, the component keeps its initial value on every reachable state, which lies outside acceptance. $\square$

The quantifier over all reachable states matters. Residuals $1,1,0$ along $x_0\to x_1\to x_2$ show that a neutral first move can be necessary; a greedy plateau, sampled one-step exhaustion or a timeout is not evidence of invariance. Where invariance holds, searching harder in the same basis is waste, and the right move is to change the basis.

### 7.7 Novelty and open-ended reasoners

Let $M_t$ be operational memory, $G_t$ the current grammar, $\Pi_t$ the controller and $\mathcal{C}_B(G_t,M_t,\Pi_t)$ the hypotheses reachable within budget $B$. A hypothesis $h$ is *retrieval* (N0) if $h\in M_t$; *combinational* (N1) if $h\notin M_t$ but $h\in\mathrm{Closure}(G_t,M_t)$; *exploratory* (N2) if it is in that closure and had not been reached before; *transformational* (N3) if $h\notin\mathcal{C}_B(G_t,M_t,\Pi_t)$ and the reasoner constructs an extension $G_{t+1}=\Omega(G_t,M_t,r_t,E_t)$ under which $h$ becomes reachable; *historical* (N4) if it is new relative to the human record. The scale follows <span class="citation" cites="Boden_1998">Boden (1998)</span>. Reachability alone cannot separate N2 from N3: an N3 claim must name the changed grammar, its reference semantics, and whether the change is expressive or a conservative reorganisation.

> **Proposition 7.8 (Reachable-closure expansion).** Under the same task, evidence boundary and resource accounting, a verified change from $K_t$ to $K_{t+1}$ is capacity-expanding relative to budget $B$ when $\mathcal{C}_B(K_t)\subsetneq\mathcal{C}_B(K_{t+1})$. Better search ordering or compiled macros can produce this expansion without making anything new expressible.

Reasoning has an inner loop that searches, composes and corrects inside the current grammar, and an outer loop that changes the grammar when the current basis cannot control a persistent residual (Proposition 7.7). An *idea*, in RT, is a candidate transformation of the epistemic or operational state that generates new controllable consequences: it must be operationally novel, consequential, testable, fertile and promotable. A *bounded* reasoner works inside a fixed representational closure; an *open-ended* reasoner can detect that its basis is insufficient, propose an extension, verify it, promote it into persistent state and reuse it later. Open-endedness is not required for every episode; it is required for continuing growth across problem families that the current closure does not support. A fixed meta-mechanism can operate over a growing sequence of object-level grammars $G_0\subset G_1\subset\cdots$; new ideas do not appear from nothing, since their information is distributed across the mechanism, memory, input, environment, search and verification feedback.

## 8 The ceiling

The floor says what a reasoner cannot do without. The ceiling would say that it needs nothing more. Together they would fix the minimum, and a reasoner built there would have nothing left to optimise in its reasoning. We state the ceiling as conjectures; none is promoted by repetition.

> **Conjecture 8.1 (Minimal reasoner).** The functions of the floor, together with state, objective, transformations, feedback, budget control and arrest, form a substrate-independent basis that is necessary and sufficient for reasoning.

> **Conjecture 8.2 (Small active core).** Once durable memory, explicit state, control, execution and verification are externalised, a comparatively small neural or hybrid core suffices for the remaining generative and identification work.

> **Conjecture 8.3 (Effective indefinite context).** Persistent evidential and operational memory can grow indefinitely while active reasoning cost stays sublinear in its size, provided addressability, routing, provenance and activation remain adequate.

Conjectures 5.1 and 8.1 carry the claim that nothing is left to optimise: the first bounds the cost, the second the anatomy. Conjectures 8.2 and 8.3 say what the minimum looks like in practice: a small active core over a large passive memory whose cost of use does not grow with its size. Table 4 lists all twelve conjectures of RT with the experiment that would settle each.

|     | Conjecture                   | Deciding experiment                                                                                          |
|:----|:-----------------------------|:-------------------------------------------------------------------------------------------------------------|
| C1  | Minimal reasoner             | ablate each function on a fixed task family; show none is redundant and none missing                         |
| C2  | Fresh-work principle         | measure episode cost against the unresolved difference after full reuse                                      |
| C3  | Cognitive-bandwidth law      | derive a bound relating error growth, feedback bandwidth and corrective authority; test it across substrates |
| C4  | Abductive extension          | tasks whose residual lies outside the closure succeed only with new evidence or extension                    |
| C5  | Frozen discovery control     | a frozen generator yields an open sequence of verified novelties not stored in advance                       |
| C6  | Graph-native state           | graph state against token serialisation on relational tasks at equal budget                                  |
| C7  | Small active core            | a minimal identification core on an externalised system; measure $C-S$ before and after                  |
| C8  | Language as interface        | language confined to input and output with no loss of internal capability                                    |
| C9  | Selective general generator  | lifecycle work of selective generation against monolithic inference at equal reliability                     |
| C10 | Effective indefinite context | active cost sublinear in memory size as memory grows                                                         |
| C11 | Verified-emission frontier   | frontier-level generation with fewer unsupported claims through gating                                       |
| C12 | Open-ended accumulation      | lifetime reachable capability grows without growing the active core                                          |

**Table 4.** Conjectures of RT and the experiment that would settle each. All are open.

##### The programme.

The first experiment is already specified. In the Kiafura fragment every floor function except identification and grammar extension exists, and the identification deficit is localised. A minimal identification core, choosing among compatible candidates under the task’s output budget and the same gate, tests Conjecture 8.2 directly and gives the first measurement of Conjecture 5.1: how much of the remaining cost was identification. The experiment is designed in Kiafura <span class="citation" cites="fiorilla2026kiafura">(Fiorilla 2026b)</span>; any reasoner that exposes its compatible candidates can host it.

The conjectures are ordered by what settling them would decide. The identification experiment comes first because it is the cheapest and the most decisive: it needs no new generator and no large compute, only a small prior over compatible candidates added to the Kiafura fragment that already exists, and Theorem 4.2 says in advance how much it can gain. Conjectures 5.1 and 5.2 come next, since measuring the two terms of the floor on a fuller implementation is what would show whether anything above the floor remains. Conjecture 8.1 and C3 are the long programme: the full anatomy, and a quantitative bandwidth law (C3), which would have to improve on the data-rate theorems already known in control <span class="citation" cites="Minero_2009">(Minero et al. 2009)</span>. Each step is useful on its own, and each can fail.

## 9 Reading a language model

RT’s objects were not written for transformers, which is what makes them useful for reading one. Mapped onto a language-model system without changing their meaning (Table 5), they reject two symmetric simplifications. “The model only copies or retrieves” is false as a general account: the model constructs context-conditioned internal states and can produce programs and trajectories not stored as complete objects <span class="citation" cites="olsson2022incontext">(Olsson et al. 2022)</span>. “The model itself is the whole reasoner” is not justified either: prompts, tools, external memory, verifiers, sampling loops and developers may be causally necessary parts of the closure (Definition 2.3). A frontier language model is a densely entangled realisation of memory, transformation, routing, generation and partial control (Proposition 2.1).

| System object                         | RT function                                                                                        |
|:--------------------------------------|:---------------------------------------------------------------------------------------------------|
| Trained weights                       | executable parametric memory: persistent regularities, transformations and priors in one substrate |
| Prompt and context                    | current state, evidence, instructions and working memory                                           |
| Attention                             | routing, association and binding between parts of the state                                        |
| Feed-forward and expert blocks        | learned transformations and feature construction                                                   |
| Residual stream                       | transient computational state carried through depth                                                |
| Output distribution, sampling         | local alternatives and candidate selection                                                         |
| Autoregressive loop, chain of thought | iterated trajectory construction; externalised scratch state and added depth                       |
| Post-training, reinforcement learning | modification of generation and control policy                                                      |
| Tools, tests, verifiers               | external transformation, observation and claim-relative verification                               |
| Context limit, test-time compute      | working-state bound and resource budget                                                            |
| Fine-tuning, memory updates           | persistent consolidation                                                                           |

**Table 5.** A functional reading of a language-model system in RT’s terms. It is a decomposition for causal comparison and ablation, not a mechanistic map of any one architecture.

Three consequences follow. First, memory against intelligence is a false dichotomy for a learned model: its weights are memory that executes. Capability belongs to the circuit, $\mathrm{Capability}=F(W,C,T,E,V)$, over weights, context, inference work, tools and verification, and no single term explains it. Second, a large context makes evidence available but does not transform it: premises must still be related, selected, composed and tested. Comparisons with human reasoning must compare whole closures, a model with its context, tools and verifier against a person with notation, books, software and colleagues, not context length against unaided working memory. Third, a fixed model that appends its own output to its input is a recurrent system; a written chain of thought may be genuine intermediate state, a lossy trace or a post-hoc account, and claim-relative verification is needed in every case.

What RT adds are distinctions that the architecture alone does not show: generation against control; a concept built transiently in one inference against durable capital; reconstruction of a procedure already found against its reuse; the model boundary against the reasoner boundary; and expressibility against budgeted reachability. They lead to one diagnosis. The defensible critique is not that language models do not reason. It is that a monolithic model entangles generation, memory, representation and control, and may repeatedly pay the cost of general inference to reconstruct control that could be stored, activated and verified explicitly. With $C_g$ the cost of general generation, $C_a$ the cost of activating and adapting verified memory, $C_{\mathrm{route}}$ the cost of routing and $I_{\mathrm{new}}$ the indicator that unresolved novelty needs the general generator, a selective architecture pays $$C_{\mathrm{sel}}(x)=C_{\mathrm{route}}+C_a(x)+I_{\mathrm{new}}(x)\,C_g(x)$$ where a monolithic one pays roughly $C_g(x)$ on every episode. Whether the selective path wins over the whole lifecycle, including training, distillation, storage, verification and maintenance, is conjecture C9, the practical form of the fresh-work principle (Conjecture 5.1) for language models.

The reading yields predictions, all still to be tested, that can fail: removing operational memory raises fresh work even when source capability remains; removing the generative core keeps covered skills but loses grammar extension; removing verification raises unsupported claims; serialising a relational state into language raises ambiguity or work on structurally equivalent tasks; a repeated compatible task costs less after verified consolidation than at first discovery; the smallest high-performing closure may be a small model with external memory and control rather than a larger model alone; and long context improves the availability of evidence without replacing transformation and control. Post-training by reinforcement learning from human feedback <span class="citation" cites="Ouyang_2022">(Ouyang et al. 2022)</span> is, in these terms, a change to generation and control policy made outside the episode by developers, which is why Theorem 4.3 assigns its effects to the enlarged closure that includes them.

## 10 How claims fail

Most invalid claims about reasoning systems come from conflating quantities that RT keeps apart. Table 6 lists the twelve recurring cases with the diagnostic that separates them.

| Conflation                                         | Diagnostic                                                                                                           |
|:---------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------|
| semantic copy taken for abstraction                | remove source-specific support; test counterfactual, open reuse                                                      |
| syntactic sharing taken for causal sharing         | compare causal effect, preconditions, typed interface and residual correction                                        |
| source fit taken for transfer                      | leave one experience out; prospective transfer (Theorem 4.4)                                                         |
| exact fit taken for identification                 | hold final candidates as regions; separate reachability from selection (Theorem 4.1)                                 |
| containment taken for reachability                 | measure actual controller work and false pruning (Theorem 5.1)                                                       |
| late cost accounting                               | charge cost before each expansion, not after completion                                                              |
| frequency taken for generativity                   | open interface, counterfactual validity and transfer (Proposition 7.5)                                               |
| compression taken for reasoning                    | separate description length from reachable verified capacity (Theorem 4.5)                                           |
| developer contamination                            | causal provenance; freeze before evidence (Theorem 4.3)                                                              |
| a tool or model credited for the closure           | attribute capability to the closure that contains every evidence-sensitive dependency (Definition 2.3)               |
| complete representation taken for complete control | certify representation, reachability and identification separately (Proposition 7.1)                                 |
| energy claims without lifecycle accounting         | include construction, storage, retrieval, adaptation, verification, failed search and amortisation (Proposition 5.1) |

**Table 6.** Recurring conflations and their diagnostics.

## 11 What is new

Several ingredients of RT are established results, and RT uses them as such. That fitting finite evidence does not determine a rule is the classical problem of identification <span class="citation" cites="Gold_1967">(Gold 1967)</span> and of version spaces <span class="citation" cites="Mitchell_1982">(Mitchell 1982)</span>. That the best $k$ choices under a known posterior are the $k$ most probable classes is elementary decision theory, and the information bound of Theorem 4.2 is a standard counting argument. Evaluation leakage, selective prediction <span class="citation" cites="geifman2017selective">(Geifman and El-Yaniv 2017)</span>, the value of computation <span class="citation" cites="Russell_1991">(S. Russell and Wefald 1991)</span> and library learning <span class="citation" cites="Ellis_2021">(Ellis et al. 2021)</span> are mature lines.

What RT adds is four things.

1.  *A minimum organised by requirement.* Three functions are irreducible relative to stated requirements, and each has a separation theorem; a fourth is conditional on a stated conjecture. The organisation turns a set of known cautions into a checklist that any reasoner can be held to (Section 4, Table 3).

2.  *A rule of attribution.* A capability belongs to the closure that absorbed the evidence (Theorem 4.3 and Proposition 4.3), which turns arguments about contamination into a question about which components a claim includes.

3.  *A measurable form of the cost floor.* Conjecture 5.2 splits irreducible work into the description of the answer given memory and the bits needed to choose it, which gives learning a definition, shortening the first term, and gives the identification organ a price, the second.

4.  *An instrument for failures.* The decomposition $S=C\cdot Q_k$ with the multiplicity $K$, the bound of Theorem 4.2 applied to it, and the limit of voting in Proposition 4.1 together say, for any system, whether a failure is one of generation or of identification, how much the second can be reduced and by what kind of information. The account explains published behaviour of systems built by others (Section 4.3).

The definitions, the objects of Section 7 and the reading of language models in Section 9 are the frame in which these contributions are stated and tested.

## 12 Related work

##### Measuring intelligence.

<span class="citation" cites="chollet2019measure">Chollet (2019)</span> defines intelligence as skill-acquisition efficiency and motivates benchmarks that control for priors and experience. RT shares the view that a score is not a capability, and Theorem 4.2 adds a constructive counterpart to his treatment of priors: wherever the evidence leaves several compatible hypotheses, the least a reasoner must contain to choose among them is a prior, and the number of bits it must supply is fixed by $K$ and the output contract. Chollet asks how efficient a system is relative to its priors; RT asks how small a system can be, and finds that part of the answer is a prior of known size.

##### Bounded and computational rationality.

From bounded rationality <span class="citation" cites="Simon_1955">(Simon 1955)</span> through metareasoning <span class="citation" cites="Russell_1991 Russell_1997">(S. Russell and Wefald 1991; Stuart J. Russell 1997)</span> and bounded optimality <span class="citation" cites="Russell_1995">(S. J. Russell and Subramanian 1995)</span> to computational rationality <span class="citation" cites="Gershman_2015">(Gershman, Horvitz, and Tenenbaum 2015)</span> and resource-rational analysis <span class="citation" cites="Lieder_2019">(Lieder and Griffiths 2019)</span>, computation is a resource to allocate well. RT takes its budget axiom from this tradition. The difference is the object: resource rationality optimises a policy inside a given architecture, while RT asks which architecture is the least one that reasons.

##### Psychology of reasoning.

Mental-model theory <span class="citation" cites="Johnson_Laird_2010">(Johnson-Laird 2010)</span> and dual-process accounts <span class="citation" cites="Evans_2008">(Evans 2008)</span> explain human reasoning and its economies. Human reasoning is one case of RT’s definition. The separation of fast proposals from deliberate checks has a natural reading as the separation of generation from the gate.

##### Cybernetics, active inference and extended cognition.

The closed loop of Definition 2.1 descends from cybernetics <span class="citation" cites="Rosenblueth_1943">(Rosenblueth, Wiener, and Bigelow 1943)</span>; active inference treats reasoning as policy selection that reduces uncertainty among hypotheses <span class="citation" cites="Friston_2026">(Friston et al. 2026)</span>; and the extended-mind and distributed-cognition lines place tools and external representations inside the cognitive system <span class="citation" cites="Clark_1998 Hutchins_1995">(Clark and Chalmers 1998; Hutchins 1995)</span>. RT reuses these as prior art. RT adds a membership criterion: the feedback must change the status of claims, which separates reasoning from regulation and keeps the minimum from collapsing to a regulator.

##### Architectures and reuse.

Soar <span class="citation" cites="Laird_1986">(Laird, Rosenbloom, and Newell 1986)</span> and ACT-R <span class="citation" cites="Anderson_2004">(Anderson et al. 2004)</span> are complete designs, and chunking in Soar is an early form of compiled cognitive capital. Library learning <span class="citation" cites="Ellis_2021">(Ellis et al. 2021)</span> grows reusable abstractions, and external-memory agents <span class="citation" cites="packer2023memgpt">(Packer et al. 2023)</span> separate persistent from active context. These systems realise parts of the floor. RT supplies the claim that the parts are irreducible and the conjecture that they are enough. <span class="citation" cites="Lake_2016">Lake et al. (2016)</span> argue for machines that learn and think like people; RT asks what any machine must contain to reason at least cost, whether or not it resembles people.

##### Identification and selection.

Identification in the limit <span class="citation" cites="Gold_1967">(Gold 1967)</span> is the asymptotic ancestor of Theorem 4.1. Selective prediction <span class="citation" cites="geifman2017selective">(Geifman and El-Yaniv 2017)</span> is the statistical counterpart of the gate. Self-consistency <span class="citation" cites="wang2022selfconsistency">(Wang et al. 2022)</span> selects by majority; Proposition 4.1 says where it stops and Prediction 6.3 why it cannot replace identification. Repeated sampling <span class="citation" cites="brown2024large">(Brown et al. 2024)</span> and compound systems of many calls <span class="citation" cites="Chen_2024">(L. Chen et al. 2024)</span> supply the independent evidence of Section 4.3.

## 13 Scope

The floor of function is proved under RT’s definitions, except grammar extension; the ceiling is stated as conjecture. The theorems are separations and make no assumption about the substrate. The witnesses come from the Kiafura fragment on one family of tasks and from published results of others on sampling and voting; the quantitative level at which voting stops is the next test (Prediction 6.4). The novelty taxonomy needs an explicit reference grammar to be applied, and its boundary between N2 and N3 is open. The claim that a reasoner built to the minimum has nothing left to optimise in its reasoning rests on Conjectures 8.1 and 5.1. Settling them is the work that follows.

## 14 Conclusion

Reasoning Theory asks what is the least a system needs in order to reason, and answers in two halves. The floor is proved under its definitions: identification apart from fit, a gate between candidates and claims and an evaluation boundary cannot be dropped, grammar extension joins them where transformational novelty is required and a stated conjecture holds, and the reuse of verified control is what lowers the cost toward the floor. The ceiling is stated as conjectures, each with the experiment that would settle it. Among the consequences, the bound on identification explains how sampling and voting behave in systems built by others, and the predictions drawn from missing functions held on the Kiafura fragment. The next step is the identification experiment, whose gain the theory bounds in advance.

## Acknowledgements

Generative AI tools were used as engineering and editing assistants under the author’s direction.

## A Notation

| Symbol                          | Meaning                                       | Symbol               | Meaning                                  |
|:--------------------------------|:----------------------------------------------|:---------------------|:-----------------------------------------|
| $x_k$                       | reasoning state                               | $u_k$            | admissible structural action             |
| $T$                       | transition                                    | $E$            | execution or consequence map             |
| $g$                       | objective information available               | $R$, $e_k$ | residual map, observed residual          |
| $b_k$, $B$            | budget state, budget                          | $Z$            | Solution Vector $(\Phi,H,\Theta,\Pi,R,V,B)$                |
| $D$                       | evidence, examples                            | $\Omega_D$            | hypotheses exact on $D$            |
| $G$                       | grammar                                       | $\mathrm{Closure}(G)$            | structures generable from $G$      |
| $\mathcal{C}_B(K)$                       | reachable within budget $B$             | $F$            | solution family                          |
| $M_t$, $W_t$            | persistent memory, active state               | $K$, $k$ | compatible classes, outputs allowed      |
| $C$, $Q_k$, $S$ | availability, identification quality, success | $\rho(a)$            | generative density of artifact $a$ |

## B Canonical arguments

These are compact argument chains, not substitutes for the proofs in the text.

1.  *Feedback to controlled reasoning.* A generated candidate can be right or wrong; without consequence-sensitive feedback its correctness cannot change continuation; reasoning requires a trajectory controlled by consequences; so generation alone is not enough. Feedback may act on terminal acceptance even with a single candidate.

2.  *Memory to cognitive capital.* Solving a new problem can require costly exploration and verification; a verified control relation can persist in operational memory; reusing it avoids repeating part of that work; so verified past reasoning can become future capacity at lower marginal cost.

3.  *Finite resources to reachability.* Every realised reasoner has finite resources; some formally available solutions cost more than the budget; they cannot be reached in that run; so expressibility and containment differ from reachability.

4.  *Exact fit to non-identification.* Finite examples constrain without always determining a hypothesis; distinct hypotheses can agree on every example and disagree elsewhere; so exact fit does not guarantee identification.

5.  *Exposure to attribution.* Evaluation evidence that changes a developer or learner changes the tested system; later success depends causally on that evidence; so the capability belongs to the enlarged closure, not to the runtime as it was before exposure.

6.  *Corpus to generative memory.* Solved experiences may share causal operators while differing in bindings and composition; differentiation can separate invariants from bindings; open operators can be recombined under new bindings; so a finite corpus can yield a memory whose generative closure exceeds the stored solutions, provided the extracted artifacts are open, identifiable and reachable.

7.  *Orthogonal residual to extension.* Proposition 7.7: an invariant residual component under every admissible transition from every reachable state cannot be removed inside the system; some element of the boundary must change.

8.  *Support count to generality.* An artifact may be observed once and still have an open, parameterisable interface that a later task instantiates; singleton support does not imply task-specificity.

## C Open problems

The programme’s open problems, grouped by the part of the theory they would close.

| Area                       | Open problems                                                                                                                                                                                                                           |
|:---------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Anatomy and boundary       | necessary and sufficient functions; identifying minimal closures in distributed systems; when an explicit model is needed; separating co-realised functions by intervention                                                             |
| Reachability and control   | a law relating success to grammar size, memory, activation, feedback, branching and budget; a feedback-bandwidth law (C3); sound certificates of uncontrollability; admitting an expensive generator only when the residual requires it |
| Identification             | legitimate priors and selectors for hypotheses equivalent on the evidence without leakage; the effect of partitioning evidence across memories                                                                                          |
| Memory and capital         | valuing reusable control under differing construction, activation, verification and failure costs; safe promotion of experience into memory; automatic discovery of causal families; consolidation without loss of flexibility          |
| Novelty and open-endedness | causal measurement of N0–N4; the N2/N3 boundary; frozen generative control that keeps producing verified novelty; autonomous grammar extension that transfers; two-timescale growth with a bounded active core                          |
| Substrate and language     | graph-native state against token serialisation; confining language to transduction without moving reasoning into the transducer; leakage across the transducer boundary; the size of the smallest sufficient active core                |
| Context and emission       | effective indefinite context with bounded routing cost; preserving speculation while keeping external claims verified or honestly labelled                                                                                              |
| Lifecycle and access       | end-to-end energy after distillation and verification; comparison with monolithic inference at matched capability; reduction of the hardware, energy and capital needed for advanced reasoning                                          |
| Validity                   | comparison across symbolic, neural, biological, collective and hybrid systems; which conclusions drawn where verification is exact survive in domains with weak verification, noise, delay and language                                 |

## References

Anderson, John R., Daniel Bothell, Michael D. Byrne, Scott Douglass, Christian Lebiere, and Yulin Qin. 2004. “An Integrated Theory of the Mind.” *Psychological Review* 111 (4): 1036–60. <https://doi.org/10.1037/0033-295x.111.4.1036>.

Boden, Margaret A. 1998. “Creativity and Artificial Intelligence.” *Artificial Intelligence* 103 (1-2): 347–56. <https://doi.org/10.1016/s0004-3702(98)00055-1>.

Brown, Bradley, Jordan Juravsky, Ryan Ehrlich, Ronald Clark, Quoc V. Le, Christopher Ré, and Azalia Mirhoseini. 2024. “Large Language Monkeys: Scaling Inference Compute with Repeated Sampling.” *arXiv Preprint arXiv:2407.21787*. <https://doi.org/10.48550/arXiv.2407.21787>.

Chen, Lingjiao, Jared Davis, Boris Hanin, Peter Bailis, Ion Stoica, Matei Zaharia, and James Zou. 2024. “Are More LLM Calls All You Need? Towards the Scaling Properties of Compound AI Systems.” In *Advances in Neural Information Processing Systems 37*, 45767–90. NeurIPS 2024. Neural Information Processing Systems Foundation, Inc. (NeurIPS). <https://doi.org/10.52202/079017-1455>.

Chen, Mark, Jerry Tworek, Heewoo Jun, Qi-Ming Yuan, Henrique Pondé de Oliveira Pinto, Jared Kaplan, et al. 2021. “Evaluating Large Language Models Trained on Code.” *arXiv.org*. <https://doi.org/10.48550/arXiv.2107.03374>.

Chollet, François. 2019. “On the Measure of Intelligence.” *arXiv.org*. <https://doi.org/10.48550/arXiv.1911.01547>.

Clark, A., and D. Chalmers. 1998. “The Extended Mind.” *Analysis* 58 (1): 7–19. <https://doi.org/10.1093/analys/58.1.7>.

Cover, Thomas M., and Joy A. Thomas. 2005. *Elements of Information Theory*. 2nd ed. Wiley. <https://doi.org/10.1002/047174882x>.

Ellis, Kevin, Catherine Wong, Maxwell Nye, Mathias Sablé-Meyer, Lucas Morales, Luke Hewitt, Luc Cary, Armando Solar-Lezama, and Joshua B. Tenenbaum. 2021. “DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning.” In *Proceedings of the 42nd ACM SIGPLAN International Conference on Programming Language Design and Implementation*, 835–50. PLDI ’21. ACM. <https://doi.org/10.1145/3453483.3454080>.

Evans, Jonathan St. B. T. 2008. “Dual-Processing Accounts of Reasoning, Judgment, and Social Cognition.” *Annual Review of Psychology* 59 (1): 255–78. <https://doi.org/10.1146/annurev.psych.59.103006.093629>.

Fiorilla, Carmelo. 2026c. “<span class="nocase">A Fragment of Kiafura on ARC-AGI-2: Frozen Runs, What They Transferred, and Why Static Memory Needs a Reasoner</span>.” <https://doi.org/10.5281/zenodo.24063720>.

———. 2026b. “Kiafura: An Externalized Reasoning Architecture.” <https://doi.org/10.5281/zenodo.24063718>.

Friston, Karl, Lancelot Da Costa, Alexander Tschantz, et al. 2026. “Active Inference and Artificial Reasoning.” *Nature Communications* 17 (1). <https://doi.org/10.1038/s41467-026-77209-5>.

Geifman, Yonatan, and Ran El-Yaniv. 2017. “Selective Classification for Deep Neural Networks.” In *Neural Information Processing Systems*. <https://doi.org/10.48550/arXiv.1705.08500>.

Gershman, Samuel J., Eric J. Horvitz, and Joshua B. Tenenbaum. 2015. “Computational Rationality: A Converging Paradigm for Intelligence in Brains, Minds, and Machines.” *Science* 349 (6245): 273–78. <https://doi.org/10.1126/science.aac6076>.

Gold, E Mark. 1967. “Language Identification in the Limit.” *Information and Control* 10 (5): 447–74. <https://doi.org/10.1016/s0019-9958(67)91165-5>.

Grofman, Bernard, Guillermo Owen, and Scott L. Feld. 1983. “Thirteen Theorems in Search of the Truth.” *Theory and Decision* 15 (3): 261–78. <https://doi.org/10.1007/bf00125672>.

Hutchins, Edwin. 1995. *Cognition in the Wild*. The MIT Press. <https://doi.org/10.7551/mitpress/1881.001.0001>.

Johnson-Laird, Philip N. 2010. “Mental Models and Human Reasoning.” *Proceedings of the National Academy of Sciences* 107 (43): 18243–50. <https://doi.org/10.1073/pnas.1012933107>.

Laird, John E., Paul S. Rosenbloom, and Allen Newell. 1986. “Chunking in Soar: The Anatomy of a General Learning Mechanism.” *Machine Learning* 1 (1): 11–46. <https://doi.org/10.1007/bf00116249>.

Lake, Brenden M., Tomer D. Ullman, Joshua B. Tenenbaum, and Samuel J. Gershman. 2016. “Building Machines That Learn and Think Like People.” *Behavioral and Brain Sciences* 40 (November). <https://doi.org/10.1017/s0140525x16001837>.

Liao, Isaac, and Albert Gu. 2025. “ARC-AGI Without Pretraining.” *arXiv Preprint*. <https://doi.org/10.48550/arXiv.2512.06104>.

Lieder, Falk, and Thomas L. Griffiths. 2019. “Resource-Rational Analysis: Understanding Human Cognition as the Optimal Use of Limited Computational Resources.” *Behavioral and Brain Sciences* 43 (February). <https://doi.org/10.1017/s0140525x1900061x>.

Minero, Paolo, Massimo Franceschetti, Subhrakanti Dey, and Girish N. Nair. 2009. “Data Rate Theorem for Stabilization over Time-Varying Feedback Channels.” *IEEE Transactions on Automatic Control* 54 (2): 243–55. <https://doi.org/10.1109/tac.2008.2010887>.

Mitchell, Tom M. 1982. “Generalization as Search.” *Artificial Intelligence* 18 (2): 203–26. <https://doi.org/10.1016/0004-3702(82)90040-6>.

Olsson, Catherine, Nelson Elhage, Neel Nanda, et al. 2022. “In-Context Learning and Induction Heads.” *arXiv Preprint arXiv:2209.11895*. <https://doi.org/10.48550/arXiv.2209.11895>.

Ouyang, Long, Jeffrey Wu, Xu Jiang, et al. 2022. “Training Language Models to Follow Instructions with Human Feedback.” In *Advances in Neural Information Processing Systems 35*, 27730–44. NeurIPS 2022. Neural Information Processing Systems Foundation, Inc. (NeurIPS). <https://doi.org/10.52202/068431-2011>.

Packer, Charles, Sarah Wooders, Kevin Lin, Vivian Fang, Shishir G. Patil, Ion Stoica, and Joseph Gonzalez. 2023. “MemGPT: Towards LLMs as Operating Systems.” *arXiv.org*. <https://doi.org/10.48550/arXiv.2310.08560>.

Rissanen, J. 1978. “Modeling by Shortest Data Description.” *Automatica* 14 (5): 465–71. <https://doi.org/10.1016/0005-1098(78)90005-5>.

Rosenblueth, Arturo, Norbert Wiener, and Julian Bigelow. 1943. “Behavior, Purpose and Teleology.” *Philosophy of Science* 10 (1): 18–24. <https://doi.org/10.1086/286788>.

Russell, S. J., and D. Subramanian. 1995. “Provably Bounded-Optimal Agents.” *Journal of Artificial Intelligence Research* 2 (May): 575–609. <https://doi.org/10.1613/jair.133>.

Russell, Stuart J. 1997. “Rationality and Intelligence.” *Artificial Intelligence* 94 (1-2): 57–77. <https://doi.org/10.1016/s0004-3702(97)00026-x>.

Russell, Stuart, and Eric Wefald. 1991. “Principles of Metareasoning.” *Artificial Intelligence* 49 (1-3): 361–95. <https://doi.org/10.1016/0004-3702(91)90015-c>.

Simon, Herbert A. 1955. “A Behavioral Model of Rational Choice.” *The Quarterly Journal of Economics* 69 (1): 99. <https://doi.org/10.2307/1884852>.

Wang, Xuezhi, Jason Wei, Dale Schuurmans, Quoc Le, Ed Chi, Sharan Narang, Aakanksha Chowdhery, and Denny Zhou. 2022. “Self-Consistency Improves Chain of Thought Reasoning in Language Models.” <http://arxiv.org/abs/2203.11171v4>.

