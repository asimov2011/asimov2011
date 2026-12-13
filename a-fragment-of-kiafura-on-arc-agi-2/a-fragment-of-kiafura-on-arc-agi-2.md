# A Fragment of Kiafura on ARC-AGI-2: Frozen Runs, What They Transferred, and Why Static Memory Needs a Reasoner

Carmelo Fiorilla (ORCID: https://orcid.org/0009-0008-9952-1477), Independent researcher. Preprint, 9 November 2026. License: CC BY 4.0.

- DOI: https://doi.org/10.5281/zenodo.24063720
- Zenodo record: https://zenodo.org/records/24063720
- PDF: https://asimov2011.github.io/asimov2011/a-fragment-of-kiafura-on-arc-agi-2/a-fragment-of-kiafura-on-arc-agi-2.pdf
- HTML page: https://asimov2011.github.io/asimov2011/a-fragment-of-kiafura-on-arc-agi-2/

## 1 Introduction

On ARC-AGI-2 <span class="citation" cites="chollet2025arcagi2">(Francois Chollet et al. 2025)</span> a system must infer a transformation from a few demonstrations and apply it to new inputs. The system reported here compiles verified solutions of a block of training tasks into operational memory, freezes it, applies it deterministically to the demonstrations of a new task, checks every candidate against every demonstration, and emits only what passes. When nothing passes, or when it cannot choose among what passes, it says so. It runs on an ordinary processor, in plain Python, with no training, no gradient and no language anywhere in the loop.

It is a small part of Kiafura <span class="citation" cites="fiorilla2026kiafura">(Fiorilla 2026b)</span>, a design for a reasoning machine whose memory and reasoning live in explicit, inspectable structures rather than in the weights of a model. Most of the design is not built. What exists is the part that compiles verified solutions into reusable operational memory and the gate that refuses unsupported claims. The working hypothesis behind the fragment was that much of reasoning could be frozen into that static memory: compile enough verified solutions, and the reuse of what was compiled would carry the system to tasks it had never seen. This paper reports how far that hypothesis went on ARC-AGI-2, where it stopped, and the measurement that showed where it stops.

The paper is a record of a project as much as of a result. It says what was done (Section 4), what was measured outside the training pool (Section 5), what was got wrong (Section 6), what fixed rules for choosing cost (Section 7), where the remaining answers are lost (Sections 8 and 9), and how the work was to continue (Section 10). The instrument used throughout is that of Reasoning Theory <span class="citation" cites="fiorilla2026rt">(Fiorilla 2026a)</span>, hereafter RT, which separates answers that were never generated from answers that were generated and not chosen. The contributions are six.

1.  **Transfer per compiled task, with one answer** (Sections 4 and 9). Five runs, each compiling 100 tasks and frozen before evaluation, solved 39 to 63 further tasks each, about forty further tasks per hundred compiled, under a single-answer contract stricter than the benchmark’s; 237 of the 255 answers outside the sources were exact.

2.  **A preregistered public evaluation with no wrong emission** (Section 5). Five predictions were committed before the run on the ARC-AGI-2 public evaluation set; four were confirmed and the fifth was vacuously consistent.

3.  **The errors of the project, quantified** (Section 6). Five errors are documented with their effect on the numbers, including the one that turned five runs of about forty further tasks each into twelve tasks beyond all sources.

4.  **Fixed rules for choosing, measured** (Section 7). Requiring two supporting candidates, requiring agreement of all runs, and taking the majority each lost correct answers; the official second answer keeps disagreements without resolving them and, run by run, changed no result. Choice cannot be frozen into memory: this is the measurement that separates what static memory can do from what needs a reasoner.

5.  **A decomposition of the remaining losses** (Section 8). Compatible answers that were not chosen, which only information beyond the evidence can recover, against hypotheses that were never generated, which only a larger vocabulary reaches; the witnesses of Section 7 are losses of the first kind.

6.  **The boundary of transfer** (Section 9). Transfer is confined to tasks within the compiled vocabulary and grows with the vocabulary rather than with the number of examples seen, the boundary RT predicts.

Place in the series & Reasoning Theory is a theory of reasoning: what any reasoner must contain and what reasoning costs <span class="citation" cites="fiorilla2026rt">(Fiorilla 2026a)</span>. Kiafura is an architecture designed to overcome the limits of today’s systems and to reason with far less energy <span class="citation" cites="fiorilla2026kiafura">(Fiorilla 2026b)</span>. *A Fragment of Kiafura on ARC-AGI-2* reports the small part of Kiafura built and measured in ARC Prize 2026, whose tasks offered the right conditions (this paper).  
Starting point & A fragment of the Kiafura design <span class="citation" cites="fiorilla2026kiafura">(Fiorilla 2026b)</span>: compiled operational memory and a fail-closed gate, built between July and September 2026; Reasoning Theory for the instrument and the predictions <span class="citation" cites="fiorilla2026rt">(Fiorilla 2026a)</span>.  
Done & Five frozen runs of 100 compiled tasks, each measured on its complement with one answer; a preregistered public-evaluation run with four predictions confirmed and one vacuously consistent, and no wrong emission; fixed rules for choosing among compatible answers, each measured, and the official two-answer contract against one answer; the split of losses into generation and identification; a linked Kaggle entry (Sections 4, 5, 7 and 8).  
Got wrong & Recoveries counted as transfer, later corrected; an activation bug that invalidated the single large run; cohorts that did not exclude tasks already solved; no arbitration among runs; a detour into a universal compiler (Section 6).  
Unknown & What one run compiling 325 or 750 tasks would have transferred, with its expectation preregistered and never measured; how much of the generation loss is a hypothesis generated and discarded (Sections 6 and 8).  
Next & (1) Record the class of every candidate and run the identification experiment on the frozen runs, whose gain RT bounds in advance (source: RT, Theorem 4.2); (2) clean cohorts and one large run measured once; (3) vocabulary growth under verification (Section 10).  
Worth doing & For any system evaluated on ARC or with pass@$k$: measure transfer against the sources, keep sources and evaluation apart by membership, report availability and identification separately, and treat agreement among similar generators as a prior, not as evidence (Sections 3 and 8).  

## 2 The fragment

### 2.1 What was built

##### A run.

A run takes a block of source tasks from the ARC-AGI-2 training pool, solves each, verifies each solution exactly on all its demonstrations, and compiles the verified solutions into reusable operational factors: parametric programs grouped into families such as spatial transforms, object structure, recolouring by pattern, frame completion, region topology, relational repair, panel composition and counting, together with the bindings that say when they apply. The run must reproduce its own block exactly (the source gate: 100 exact, 0 wrong, 0 abstentions); it is then frozen, and only then measured on the tasks outside its block. Five runs of 100 tasks were measured in full, called A100, A2, A300, A4 and A5, 500 distinct sources in all. A100 was built family by family in eighteen versions (Figure 2); A4 by successive residuals, 23, 41, 79, 99 and 100 sources reproduced, ending with eight families and 84 graphs.

##### The gate.

On a new task the procedure is deterministic and never reads the test outputs. A run proposes candidate programs; each candidate is executed on every demonstration and kept only if it reproduces all of them exactly. A surviving candidate produces an output for each test input. One surviving output class is emitted; none, or more than one the run cannot reconcile, is an abstention. Under the official contract the classes emitted by the runs are pooled, up to two distinct classes are kept per test input, a single class fills both slots, and no class is a named abstention. Figure 1 draws the procedure.

<figure id="fig:pipeline">

<figcaption><strong>Figure 1.</strong> The fragment and where it loses answers. Frozen runs propose candidate programs; only those that reproduce every demonstration survive; at most two distinct classes are emitted per test input. RT’s instrument (Section 8) assigns every lost answer to one of the two dashed points. Nothing in the fragment occupies the second point: there is no organ that chooses. <em>(Diagram; see the PDF: <a href="a-fragment-of-kiafura-on-arc-agi-2.pdf">a-fragment-of-kiafura-on-arc-agi-2.pdf</a>)</em></figcaption>
</figure>

##### What it is not.

There is no training and no learned parameter: runs are compiled, not fitted, and are read-only once frozen. There is no language model and no text in the loop. There is no organ that chooses among compatible answers, no structural retrieval, no consolidation and no generative core; these are designed organs of Kiafura that the fragment lacks (source: Kiafura, Table 3). The fragment is roughly a fifth of the design, and every number below comes from it.

##### Who built the runs.

Source solutions and families were authored offline by the developer with coding agents, then compiled and frozen; no language model runs at test time. Under RT’s attribution rule the authoring belongs to the reasoner until the runs are frozen, which is why every transfer result is measured after freezing (source: RT, Proposition 4.3).

##### Embodiment.

Gate and runs execute in plain Python with the standard library only, on one processor, with no external service. The public-evaluation run, 120 tasks through five frozen runs, took 1,844 seconds of wall-clock time with a 120-second limit per run and task. No energy was measured; the figure is the cost of the run, not an efficiency claim.

### 2.2 Why ARC-AGI-2

An ARC task is a reasoning episode in RT’s sense in its simplest form (source: RT, Definition 2.2). The state is a set of grids; the candidates are programs; their consequences, the outputs on the demonstrations, are available before any claim; and the terminal status is either an answer that survived verification or an abstention. ARC was built to measure the efficiency with which a system acquires skill from little evidence relative to its priors <span class="citation" cites="chollet2019measure">(François Chollet 2019)</span>, which is the regime in which RT’s identification result bites: with three or four demonstrations, many rules fit, and fit alone cannot choose among them (source: RT, Figure 3).

The contract is the second reason. Two answers per test input, either of which may match, is a pass@2 contract <span class="citation" cites="chen2021evaluating">(M. Chen et al. 2021)</span>, the case $k=2$ of RT’s instrument: up to two compatible answers need no information to choose, every one beyond the second must be eliminated by information the system holds (source: RT, Theorem 4.2). A benchmark with this contract measures, without intending to, how much of a system’s loss is identification, and Section 7 uses it so.

The third reason is that nothing in an ARC task requires text. A system can be tested with no language model in any role, the condition under which Kiafura’s claim that reasoning need not be language (source: RT, Proposition 2.2) can be observed at all.

## 3 Protocol and accounting

### 3.1 The sets

Results on tasks of this kind are easy to misread, because the same task can be a source for one run and an unseen task for another, and because a set can contain sources without saying so. RT states the rule (source: RT, Irreducible function 4.3): a system is frozen before it is evaluated, and transfer is measured on cases outside every source it was built from. Table 1 lists every set used.

| Set                                | Tasks | Contains sources | What it measures                                                                                                                                    |
|:-----------------------------------|:------|:-----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------|
| ARC-AGI-2 public evaluation        | 120   | none             | the external result (Section 5); preregistered                                                                                                      |
| Kaggle leaderboard (hidden)        | —     | none             | the linked entry; score read from the leaderboard                                                                                                   |
| Training pool, complement of a run | 900   | other runs’      | transfer of one frozen run (Table 7)                                                                                                                |
| Training pool, outside all sources | 500   | none             | transfer of the five runs together                                                                                                                  |
| Fresh development set, August      | 588   | 88 later sources | prospective rate in August; fresh with respect to the sources compiled by 8 August; it also holds the 12 external solves and all 488 firewall tasks |
| Training pool, all                 | 1000  | all 500          | accounting only; never a transfer rate                                                                                                              |
| Kaggle rehearsal file              | 240   | 129              | runner check only; never a rate                                                                                                                     |

**Table 1.** Sets, their relation to the 500 compiled sources, and what each can measure. Training-pool numbers are measurements on public data with recorded exposure, not competition scores.

### 3.2 Four traps

Each of the following was met in this work and is defused here, because each turns a measurement into a misleading headline.

1.  *Transfer read against the wrong denominator.* A100 solves 140 of the 1,000 training tasks: its 100 sources and 40 more. The quantity that says what a compilation buys is further tasks per compiled task, 40 per 100. Dividing the 40 by the 900-task complement gives a share of the pool, 4.4 per cent, which answers another question and understates transfer by an order of magnitude; it was the framing of the project’s own early summaries and is not used here.

2.  *Counts that include the sources.* The five runs together solve 512 of the 1,000 training tasks, but 500 of the 512 are their own sources. The figure beyond all sources is 12 of 500, and Error 6.3 explains why it is so much smaller than five times forty.

3.  *Sets that contain sources silently.* The rehearsal file used to check the Kaggle runner contains 129 of the 500 sources; on it the fragment emitted on all 129 and on 1 of the 111 other tasks. An emission rate of about half on that file is an artifact of its composition.

4.  *The contract of the evaluator.* The historical evaluator scored complete tasks with one answer per run and collapsed any disagreement among runs to abstention; the benchmark scores each test input with two answers. Section 7 measures both on the same emissions.

The firewall of the evaluation is membership: the 488 training-pool tasks that no run solved were never sources of any run and were not run in the demonstration. In August they belonged to the fresh development set (Table 1), on which rules and vocabularies were measured, never compiled. No protected or private evaluation was performed.

## 4 What was done

Table 2 gives the history of the fragment from the project’s dated log. It is reported because the numbers of this paper are its products, and because several of its turns are results in themselves.

| When         | Line                       | What was done, and what it gave                                                                                                                                                                                                                                                        |
|:-------------|:---------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| to 27 Jul    | Prototype                  | A rule memory over the training pool: 412 of 1,000 tasks held a rule reproducing all their demonstrations, work done rather than discovery; coverage in a controlled accumulation experiment rose from 6.16 to 15.65 per cent; an autonomous composer solved 0 of 100 clean new tasks. |
| 27–31 Jul    | Rebuild, F1 and SCI series | A sealed, task-disjoint prospective curve, ending at 8 of 63 tasks with no false emission; one accounting error, found and corrected (Error 6.1).                                                                                                                                      |
| 30 Jul–1 Aug | CT-1 to CT-6               | Compiled operational memory from 100 frozen solved tasks: 24 exact on B900 (2 false); a lossless reconstruction, 100 of 100 sources and 0 of 900 outside; a causal lattice reaching 36 on B900.                                                                                        |
| 1 Aug        | CT-2\*, the A100 run       | The same 100 sources compiled family by family in eighteen versions, B900 never loaded (Figure 2); then, preregistered: **40 exact, 4 wrong, 856 abstentions on B900**.                                                                                                                |
| 2 Aug        | A2 and A200                | The second block of the same random split, compiled as a run and cumulatively with A100: 200 of 200 sources; on the 800 tasks outside both blocks, 42 exact, 3 wrong. The project records “about 40 tasks transferred for every source block of 100”.                                  |
| 2–3 Aug      | A325                       | One run on the 325 verified solutions disjoint from A100 and A2: 325 of 325 sources; expected 100 to 160 exact on its 675-task complement. Never validly measured (Error 6.2).                                                                                                         |
| Aug–Sep      | A300, A4, A5               | Further blocks of 100, each compiled, frozen and measured on its complement: 39, 51 and 63 further tasks (Table 7).                                                                                                                                                                    |
| 8–14 Sep     | Industrialisation          | Seven stages towards a universal deterministic compiler; closed as a scope error (Error 6.5).                                                                                                                                                                                          |
| Aug–Sep      | Rules for choosing         | A support threshold on the fresh set; strict consensus of the five runs; then their emissions pooled under the official contract (Section 7). Development stopped on 18 September.                                                                                                     |
| Oct–Nov      | External                   | Linked Kaggle entry; preregistered run on the public evaluation set (Section 5).                                                                                                                                                                                                       |

**Table 2.** What was done, in order. Dates are 2026. All outcomes are single-answer and whole-task unless stated; B900 is the 900-task complement of a run.

The A100 run is the reference. Its construction is drawn in Figure 2: each version added one family of operational graphs derived from the sources alone, and each was checked on the sources with the complement unloaded. It reached 100 of 100 with no false emission at any step; the measurement on its complement was then preregistered and run once.

<figure id="fig:ctstar">

<figcaption><strong>Figure 2.</strong> The A100 run, built family by family. Each version adds the operational graphs of one family, derived from the 100 sources alone; the curve counts sources reproduced exactly. The complement was not loaded during construction. <em>(Diagram; see the PDF: <a href="a-fragment-of-kiafura-on-arc-agi-2.pdf">a-fragment-of-kiafura-on-arc-agi-2.pdf</a>)</em></figcaption>
</figure>

## 5 The external result

Before running the fragment on the ARC-AGI-2 public evaluation set, five predictions were committed to the project repository on 2 November 2026, derived from the functions the fragment lacks and from rates measured earlier (source: RT, Predictions 6.1 and 6.2). The run was target-blind: test outputs were read once, by the scoring step, after all outputs had been written. The set shares no task with the 500 sources, and 114 of its 120 tasks are of the type introduced by ARC-AGI-2, those that appear in neither split of ARC-AGI-1.

|     | Prediction                                                       | Outcome                | Verdict              |
|:----|:-----------------------------------------------------------------|:-----------------------|:---------------------|
| P1  | no exact solve on ARC-AGI-2-type tasks                           | 0 of 114               | confirmed            |
| P2  | named abstention dominates                                       | 172 of 172 test inputs | confirmed            |
| P3  | exact solves sparse, of the order of 0 to 3                      | 0 of 120               | confirmed            |
| P4  | no unsupported emission; a supported emission may still be wrong | no emission; 0 wrong   | confirmed            |
| P5  | any exact solve lies inside the compiled vocabulary              | no exact solve         | vacuously consistent |

**Table 3.** Preregistered predictions and outcomes on the ARC-AGI-2 public evaluation set (120 tasks, 172 test inputs, no overlap with the sources, 114 tasks of ARC-AGI-2 type).

> **Result 5.1 (Public evaluation).** On the ARC-AGI-2 public evaluation set the fragment made no wrong emission and abstained by name on all 172 test inputs. Four of the five preregistered predictions were confirmed and the fifth was vacuously consistent; the falsifier recorded in advance, an exact solve on an ARC-AGI-2-type task, did not occur.

The result is what RT predicts for a gated reasoner with a fixed vocabulary and no extension or identification function facing tasks built to need new abstractions (source: RT, Prediction 6.2). At the external emission rates measured earlier, between about one and one and a half emissions per hundred tasks (1 in 111 and 9 in 588), a run of 120 tasks with no emission has a probability between about one in six and one in three. Its value is the zero in the wrong column: a system that does not know the answer to a task of this kind says so, on every input, and is never confidently wrong.

The linked Kaggle code submission (ID 57916827) runs the same frozen chain under the official contract; its leaderboard score is 0.00, consistent with the public-evaluation result. A demonstration of the chain on the 500 sources and the 12 external solves, with its trace, is described in Appendix B; its numbers are demonstration output, not evidence of transfer.

## 6 What was got wrong

The errors below are part of the result. Each is stated with what happened, how it was found, and what it did to the numbers.

> **Error 6.1 (Recoveries counted as transfer).** On 29 July, tasks recovered retrospectively by a later version of the system were summed into the prospective transfer curve, and the error was repeated on the tasks that had originated the recovering rules. It was found the same day; the task-disjoint curve was corrected to 8 of 23, the guardrail separating evaluation tasks from origin tasks was made executable, and the curve ended at 8 of 63.

The slip is the one RT’s boundary function exists to prevent (source: RT, Irreducible function 4.3), and it is the reason every transfer number in this paper is measured on a complement fixed before the run was built.

> **Error 6.2 (The large run was never measured).** The A325 run, 325 sources reproduced exactly and an expectation of 100 to 160 exact on its 675-task complement written in advance, was run on 3 August and returned 0 of 675. The result was declared invalid: an activation filter required equality of the full task profile and excluded all 325 compositions on 564 of the 675 tasks. A separate full-scan diagnosis, stopped at 347 of 675 tasks with 7 exact, 1 wrong and 339 abstentions, found the deeper cause: the release declared active was the lossless reconstruction of the sources, whose compositions had no bindings and support one, so nothing could be reused. The run was rebuilt as families, 632 hierarchical factors and 322 parameterised controls; its source gate was restarted and never completed. A325 was never measured on its complement.

The second cause is Result 9.2 met again: a release that reconstructs its sources exactly need not transfer anything. The cost is that the question the run was built to answer, what one compilation larger than 100 tasks transfers, has no measurement (Section 10).

> **Error 6.3 (Cohorts that contained tasks already solved).** The later runs were built on blocks of 100 that excluded earlier runs’ sources but not the tasks earlier runs had already solved outside their sources. Of each run’s 100 sources, 0, 11, 16, 17 and 24 had already been solved by an earlier run; and a growing part of each run’s transfer fell inside earlier runs’ sources. The per-run transfer stayed near forty to sixty per hundred, while the tasks new to the project fell from 40 to 4 (Figure 3).

<figure id="fig:cohorts">

<figcaption><strong>Figure 3.</strong> Transfer of each run outside its own 100 sources, in historical order, split by what was already known when it was built. The bar length, 40 to 63, is the run’s transfer; only the green part was new. The right column counts the run’s own sources that an earlier run had already solved. Of the 80 tasks that were new when found, 68 were later taken as sources of a later run, which is why the five runs together reach 12 tasks beyond all sources. <em>(Diagram; see the PDF: <a href="a-fragment-of-kiafura-on-arc-agi-2.pdf">a-fragment-of-kiafura-on-arc-agi-2.pdf</a>)</em></figcaption>
</figure>

The error is in the choice of cohorts, not in the method of the runs: each run, measured against its own sources, transferred as the first did. What it cost is visible in the union. The five runs reach 131 distinct tasks outside their own blocks, 119 of them inside another run’s block, and 12 beyond all 500 sources.

> **Error 6.4 (No arbitration among runs).** The historical evaluator turned any disagreement among runs into abstention, and the experiment that replaced it with strict consensus of all runs was stopped as an interpretation error: consensus is not availability. On its preserved log, the tasks lost to consensus are exactly the tasks on which one of two disagreeing answers was right (Result 7.2).

Section 7 measures this error together with the other fixed rules that were tried in place of a choice.

> **Error 6.5 (A detour into a universal compiler).** Between 8 and 14 September, the hand-guided compilation of runs was to be replaced by a universal deterministic compiler, in seven stages. It was closed as a scope error: what made the runs transfer was craft in the choice of families, not a generic lowering. The large single run was not resumed after it, and development stopped on 18 September.

## 7 Fixed rules for choosing

When more than one answer reproduces the demonstrations, something must choose. The fragment has no organ for it. During development the choice was delegated to fixed rules, each applied to frozen material, and each is measured here; Table 4 collects them. Every rule that asked an answer for more than one witness, more candidates supporting it or more runs agreeing on it, raised the abstentions and destroyed correct answers.

| Rule                               | Where                                     | Without the rule                     | With the rule                                                                      |
|:-----------------------------------|:------------------------------------------|:-------------------------------------|:-----------------------------------------------------------------------------------|
| At least two supporting candidates | fresh development set, 588 tasks          | 7 exact, 2 wrong, 579 abstained      | 2 exact, 0 wrong, 586 abstained: 5 of 7 correct lost                               |
| Agreement of all runs              | five runs, 863 tasks of the training pool | 448 tasks solved by at least one run | 438 exact, 2 wrong, 423 abstained: the 10 conflicts lost, one answer right in each |
| Majority of runs                   | task `aabf363d`                           | four runs, two answers               | the wrong answer, three votes to one                                               |
| Two answers per test input         | five runs, 1,076 test inputs              | conflicts abstained                  | every emitted class kept, regret 0; per run, no task added                         |

**Table 4.** Fixed rules tried in place of a choice among compatible answers. Counts are single-answer and whole-task, on frozen material; training-pool sets are public data with recorded exposure.

> **Result 7.1 (Support is not a selector).** On the fresh development set, a rule that emits only when at least two candidates reproduce the demonstrations removed both wrong emissions and five of the seven correct ones (7 exact, 2 wrong before; 2 exact, 0 wrong after).

> **Result 7.2 (Consensus abstains on the right answer).** Under strict consensus of the five runs, ten tasks ended in conflict. In all ten, exactly two distinct complete predictions existed, and one of them was correct on every test input of the task. Consensus abstained on all ten; under the official contract all ten score.

> **Result 7.3 (Majority is not identification).** On task `aabf363d`, runs A100, A4 and A5 emitted the same wrong answer, and A2 emitted the correct one. A majority vote would have emitted the error with three votes to one.

The official contract is the one rule that lost nothing, because it does not choose: with two slots, a disagreement between two complete answers is kept whole. It cannot do more. Table 5 gives, in the unit used throughout, the further tasks each run solved beyond its own 100 sources under one answer and under two.

| Run                           | One answer | Two answers |
|:------------------------------|:-----------|:------------|
| A100                          | 40         | 40          |
| A2                            | 44         | 44          |
| A300                          | 39         | 39          |
| A4                            | 51         | 51          |
| A5                            | 63         | 63          |
| Five runs, beyond all sources | 12         | 12          |

**Table 5.** Further tasks solved by each frozen run beyond its own 100 sources, under one answer and under the two answers of the official contract; and the five runs together, beyond all 500 sources.

> **Result 7.4 (Two slots keep, they do not choose).** With two answers instead of one, every run solved exactly the tasks it solved with one: about forty further tasks per hundred compiled, 39 to 63, the same tasks. No test input ever had more than two emitted classes. The second slot is filled only by another run’s disagreement, never by an alternative a run holds of its own.

Each frozen run returns at most one class per input, the class it was compiled to return. A second attempt is worth something only to a system that holds alternatives at the moment of the task and ranks them.

##### What the rules show.

The working hypothesis of the project was that reasoning could be frozen into static memory, so that compiled reuse would do the work of a reasoner. Static memory carried about forty further tasks for every hundred compiled (Result 9.1), and the gate kept almost every emission exact. Choice did not freeze. Support, consensus and majority are all functions of the same evidence the candidates were fitted to, and each of them, applied as a fixed rule, traded correct answers for abstentions or would have emitted an error. RT states why no such rule can do better: when several hypotheses fit the evidence, fit cannot choose among them, and whatever does must carry information the evidence lacks, a prior over hypotheses held before the task (source: RT, Theorems 4.1 and 4.2, Irreducible function 4.1). That is the reasoner of the Kiafura design (source: Kiafura, Hypothesis 6.1): small, on a processor, ranking compatible answers, filling the second slot with an alternative of its own, and making runs composable without consensus. On the material of this paper the answers it can recover are those of Table 4 and the conflict inside A5 of Section 8; the larger loss is in generation (Section 8). The reasoner is therefore the next organ, necessary and not sufficient, and Section 10 fixes the test it must pass.

## 8 Where the answers are lost

### 8.1 The instrument

For a test input with correct answer $y^\ast$, let $U$ be the set of distinct output classes the system generates and keeps as admissible, and $A_k\subseteq U$ the classes it emits under a contract of $k$ answers. RT defines availability $C=\Pr(y^\ast\in U)$, identification quality $Q_k=\Pr(y^\ast\in
A_k\mid y^\ast\in U)$ and success $S=C\cdot Q_k$ (source: RT, Section 5). The gap $1-C$ is a generation loss and the gap $C-S$ an identification loss; the multiplicity $K=|U|$ says how often identification is needed. Here $k=2$. The instrument applies at two levels: at the level of what the runs emitted, which is fully preserved, and at the level of the candidates inside each run, which is preserved only in part.

### 8.2 At the level of emissions

Table 6 gives the official-contract rescore as runs are added.

| Runs     | Whole tasks /1000 | Test inputs /1076 | $K=0/1/2/{>}2$           | Regret |
|:---------|:------------------|:------------------|:-------------------|:-------|
| A100, A2 | 249               | 263               | 807 / 266 / 3 / 0  | 0      |
| \+ A300  | 339               | 358               | 711 / 360 / 5 / 0  | 0      |
| \+ A4    | 432               | 457               | 616 / 451 / 9 / 0  | 0      |
| \+ A5    | 512               | 539               | 534 / 531 / 11 / 0 | 0      |

**Table 6.** The same frozen emissions under the official two-answer contract, as runs are added. Training pool, 1,076 test inputs; counts include the compiled sources. $K$ is the number of distinct emitted classes per test input; regret is the number of inputs where some run emitted the correct class and the two slots did not keep it.

At emission level $K$ never exceeds two, so the contract keeps every emitted class and regret is zero: $Q_2=1$ and $S=C$. Availability rises at every step, as it must when sets of candidates are pooled (source: RT, Proposition 5.3). Figure 4 shows where the 1,076 test inputs end: the loss is entirely in what was never emitted.

<figure id="fig:slots">

<figcaption><strong>Figure 4.</strong> Where the 1,076 training-pool test inputs end under the official contract, five runs. Every class the runs emitted was kept; the loss is entirely in what was never emitted. Interruptions and errors are resource states, kept apart from abstentions. Counts include the compiled sources. <em>(Diagram; see the PDF: <a href="a-fragment-of-kiafura-on-arc-agi-2.pdf">a-fragment-of-kiafura-on-arc-agi-2.pdf</a>)</em></figcaption>
</figure>

### 8.3 Identification: compatible answers that were not chosen

The identification loss appears one step earlier than the slots, inside the procedure that turns candidates into emissions, and the witnesses of Section 7 are its instances. The ten conflicts of Result 7.2 are the case $K=k=2$ of RT’s identification theorem: when the compatible classes are no more than the answers allowed, no information is needed (source: RT, Theorem 4.2). The same occurs inside a single run: on task `aedd82e4`, run A5 reached two distinct demonstration-compatible regions and abstained rather than choose.

A vote over generators that see the same evidence carries no information about the answer beyond what they already share; runs compiled by the same method share families, conventions and biases, and agree through them (source: RT, Proposition 4.1 and Prediction 6.3). Agreement is a prior, and a vote converges to it (Result 7.3). Any system that selects among sampled programs or answers by agreement inherits this. Support fails for a related reason: correct and incorrect emissions shared the same low-support regime, so support frequency could not tell them apart (Result 7.1; source: RT, Proposition 7.5). What the reasoner of Section 7 must use is information that neither the demonstrations, nor agreement, nor support contain.

### 8.4 Generation: answers that never survived

Most abstentions are not of this kind. An audit of A100 on its complement covers its 856 abstentions. On every one the run generated and checked candidates, 46,899 in all, a median of 39 per task and a maximum of 1,618. On 855 of the 856, no candidate reproduced the demonstrations; on one, a compatible candidate existed and was rejected in conflict.

> **Result 8.1 (Abstention was not empty generation).** On every task it left unresolved, the A100 run generated and evaluated candidates (median 39 per task). On all but one, none reproduced the demonstrations. Abstention was a failure of the generated hypotheses to fit, not an absence of generation and not a guess withheld.

A controlled measurement points to the vocabulary. Measured on the bare operator vocabulary rather than on a compiled run (A100 reaches 40 of its 900 through compiled multi-step factors), all 25 single-step operators made the correct output reachable for 35 of 900 tasks, and adding operators of the same kind did not raise that ceiling; compositions of depth two produced some gains at substantial cost and are unresolved. Rules composed from the fragment’s own operators were expressible in its vocabulary and still out of reach of its single-step procedure (source: RT, Theorem 5.1). What turns this loss into success is a larger reachable closure, by new vocabulary or by composition, not a better choice among what was generated (Section 9).

### 8.5 What could not be measured

The audit preserved, for each task, how many candidates each family produced and evaluated, but not the output each candidate gave on the test input. Without those outputs, the number of distinct classes inside a run and the presence of the correct class among rejected candidates cannot be recovered without running the programs again, which the evaluation boundary of this work excludes. The decomposition $S=C\cdot Q_2$ is therefore measured at emission level and bounded at candidate level: per unresolved task, $K$ is at most the number of candidates. The remedy costs nothing at run time: record, for every candidate, the task, the test input and an identifier of its output class. The Kiafura design makes this a rule (source: Kiafura, Design rule 12.1).

## 9 Transfer and its boundary

### 9.1 Each run on its own complement

| Run   | Source gate | Further tasks solved | Wrong | Abstained | Further per 100 compiled |
|:------|:------------|:---------------------|:------|:----------|:-------------------------|
| A100  | 100/0/0     | 40                   | 4     | 856       | 40                       |
| A2    | 100/0/0     | 44                   | 5     | 851       | 44                       |
| A300  | 100/0/0     | 39                   | 6     | 855       | 39                       |
| A4    | 100/0/0     | 51                   | 1     | 848       | 51                       |
| A5    | 100/0/0     | 63                   | 2     | 835       | 63                       |
| Total |             | 237                  | 18    |           | mean 47                  |

**Table 7.** Each frozen run on its own sources and on its 900-task complement, single-answer contract. Public training data with recorded exposure.

> **Result 9.1 (Reuse beyond the sources, under a gate).** Each of the five runs, frozen after reproducing its own 100 sources exactly and allowed a single answer per task, solved between 39 and 63 further tasks it had not been built from, 47 per hundred compiled on average. Of their 255 emissions outside their own sources, 237 were exact and 18 were wrong although they reproduced every demonstration. Of the 237 exact, 235 are tasks of ARC-AGI-1 type.

The 237 of 255 says that when the gate lets an answer out it is usually right; the 18 say that the gate certifies support, not truth (source: RT, Proposition 4.2). Read per compiled task, one compilation of 100 verified solutions carries the system to about one and a half times as many tasks, which is what reusable operational memory is for (source: RT, Proposition 5.1).

> **Result 9.2 (Compilation, not copying, carries transfer).** Two releases built for the same cohort both reproduced it exactly. The one that stored complete source trajectories transferred to no task outside its sources; the one compiled into anti-unified parametric factors did.

This is RT’s theorem that reconstruction does not imply transfer, observed on one gate (source: RT, Theorem 4.4); Error 6.2 met it a second time. A perfect source gate is a necessary check, not a measure of quality.

### 9.2 Beyond all sources: the boundary

The 500 training-pool tasks outside all five blocks are the hardest external test on the training pool, and the five runs solve 12 of them. The type of the task decides: 300 of the 500 also belong to ARC-AGI-1 and 200 do not.

| Outcome             | ARC-AGI-1 type (300) | ARC-AGI-2 type (200) |
|:--------------------|:---------------------|:---------------------|
| Exact               | 12                   | 0                    |
| Wrong               | 0                    | 2                    |
| Semantic abstention | 280                  | 185                  |
| Time limit          | 7                    | 7                    |
| Execution error     | 1                    | 6                    |

**Table 8.** Outcomes on the 500 training-pool tasks outside all compiled sources, by task type. ARC-AGI-2 type: in neither split of ARC-AGI-1.

> **Result 9.3 (The novelty boundary).** Beyond all compiled sources, every exact solve is a task of ARC-AGI-1 type (12 of 300) and none is of ARC-AGI-2 type (0 of 200). The public evaluation set, 114 of whose 120 tasks are of ARC-AGI-2 type, confirms the same boundary prospectively (Result 5.1).

RT predicted this boundary before it was measured: a reasoner with a fixed compiled grammar and no extension function transfers to tasks that recombine what it has, and not to tasks that need new abstractions (source: RT, Prediction 6.1 and Irreducible function 4.4). The boundary concerns autonomous reach, not what can be compiled: 33 ARC-AGI-2-type tasks are among the sources the runs reproduce exactly.

### 9.3 Vocabulary, not experience

> **Result 9.4 (Transfer grows with vocabulary).** With 25 operational schemas held fixed, releases compiled from 5, 12, 25 and 50 sources produced no exact solve on the fresh development set, and one compiled from 100 sources produced 3. Adding three new parametric schemas, from three further sources, raised the result from 3 to 7 exact with no new wrong emission.

More experience inside a fixed vocabulary mostly adds validation; new vocabulary adds reach. The new schemas were designed by the developer, so autonomous grammar extension is not shown; what is shown is that the variable that moves transfer is the vocabulary, the function RT’s conjecture on grammar extension names (source: RT, Conjecture 4.1).

## 10 How the work was to continue

The record fixes what the next steps were, and in what order. Each is a measurement with its outcome open; none is claimed. Steps 3 and 4 come first in time: they are the cheapest, and RT bounds their gain in advance.

1.  **Cohorts that exclude everything already solved.** Each new block of 100 is drawn from tasks that neither an earlier source nor an earlier transfer has reached, so that no source slot is spent on a solved task (Error 6.3). The project’s own projection was about 140 tasks reached per clean block, its 100 sources and about 40 beyond, which would exhaust the 1,000-task pool after about seven blocks. It is a projection from one run and the per-run law; it is the hypothesis such cohorts would test, and Figure 3 is its baseline.

2.  **One large run, measured once.** A single run compiled from 325 tasks, and then from about 750, measured on its complement with the expectation written in advance, as A325 was to be (100 to 160 exact on 675). It answers what the five runs of 100 cannot: whether one joint compilation transfers more per compiled task than separate ones, and whether it holds less ambiguity, since conflicts inside one run are resolved at compilation rather than at emission. RT’s accounting rule requires the comparison at fixed evidence, one run of 500 against five of 100 under the same procedure and budget (source: RT, Section 5).

3.  **A small reasoner that chooses.** A ranker that runs on a processor and orders compatible classes by a prior learned only from the machine’s own verified material (source: Kiafura, Hypothesis 6.1). Its protocol is fixed: learn on one run’s frozen labels, rank another run’s candidates, evaluate, reverse the roles, and compare with support counts, description length and chance; the support rule already fails it (Result 7.1). It fills the second slot with something other than another run’s answer, the use Result 7.4 showed static memory cannot make.

4.  **Both together**, with the census of Section 8 recorded from the first candidate, so that each gain is attributed to generation or to identification.

5.  **Vocabulary growth under verification.** The generation loss is a vocabulary loss (Result 9.4). An organ that proposes and verifies new families is the step after the reasoner, and the novelty boundary of Result 9.3 is its test.

RT gives the yardstick for every step: the generation term and the identification term of the cost floor (source: RT, Conjecture 5.2). An organ is worth adding when it moves one of them on fresh tasks, and the instrument of Section 8 says which.

## 11 Related work

##### ARC and its leading approaches.

ARC was introduced to measure skill-acquisition efficiency relative to priors <span class="citation" cites="chollet2019measure">(François Chollet 2019)</span>; ARC-AGI-2 raises the share of tasks that need new abstractions and keeps the two-answer contract <span class="citation" cites="chollet2025arcagi2">(Francois Chollet et al. 2025)</span>. The ARC Prize reports describe the leading approaches: program synthesis guided by language models, test-time training, and refinement loops driven by feedback <span class="citation" cites="chollet2024arc chollet2026arc">(François Chollet et al. 2024, 2026)</span>. SOAR improves a language model by evolutionary program synthesis and learning from its own search <span class="citation" cites="pourcel2025selfimproving">(Pourcel, Colas, and Oudeyer 2025)</span>. The Tiny Recursive Model reaches strong ARC results with a seven-million-parameter network trained from scratch <span class="citation" cites="jolicoeurmartineau2025less">(Jolicoeur-Martineau 2025)</span>. CompressARC solves puzzles at inference time by minimising description length with no pretraining <span class="citation" cites="liao2025arcagi">(Liao and Gu 2025)</span>, the closest in spirit to a reasoner that brings no language and no pretrained weights. All of these generate and select within one learned or searched system; none reports transfer per compiled task or its losses split into generation and identification.

##### Programs, libraries and grammars.

DreamCoder grows a library of reusable abstractions by wake and sleep <span class="citation" cites="Ellis_2021">(Ellis et al. 2021)</span>; the fragment’s families are a hand-built analogue, and its finding that transfer follows vocabulary is the empirical side of the same idea. Hand-written domain-specific languages and procedural generators for ARC <span class="citation" cites="hodel2024addressing">(Hodel 2024)</span> supply the within-grammar reference against which the novelty boundary is read.

##### Selection and abstention.

Selective prediction makes abstention a threshold on confidence <span class="citation" cites="geifman2017selective">(Geifman and El-Yaniv 2017)</span>; here it is an output of a gate that verifies claims. Self-consistency selects by majority over sampled reasoning paths <span class="citation" cites="wang2022selfconsistency">(Wang et al. 2022)</span>; repeated sampling raises coverage while voting saturates <span class="citation" cites="brown2024large Chen_2024">(Brown et al. 2024; L. Chen et al. 2024)</span>, which RT’s voting proposition explains and Result 7.3 witnesses directly. Identification from finite examples is a classical problem <span class="citation" cites="Gold_1967">(Gold 1967)</span>; the two-answer contract is a pass@$k$ instance <span class="citation" cites="chen2021evaluating">(M. Chen et al. 2021)</span>.

## 12 Scope

This paper reports a fragment of a design, not the design, and a project’s record, not a finished system. Its claims are those of Table 9; the architecture is argued in Kiafura and the theorems used here are proved in RT. Developer intervention is part of the entity to which the frozen runs’ capability is attributed. Training-pool measurements are on public data with recorded exposure and are not estimates of private ARC-AGI-2 accuracy. The fragment’s value on hidden tasks is the leaderboard entry and the public-evaluation run; its value for the field is the measurement, made possible by a design in which generation, verification and choice are separate parts that can be counted one by one.

| Status                  | Claims                                                                                                                                                                                                                                                                                                                                                                                |
|:------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Measured                | per-run transfer (Result 9.1); public evaluation and predictions (Result 5.1); fixed rules for choosing and one answer against two (Table 4, Results 7.1, 7.2, 7.3 and 7.4); emission-level instrument (Table 6); abstention atlas (Result 8.1); copy against compilation (Result 9.2); boundary (Result 9.3); vocabulary (Result 9.4); the five errors and their effects (Section 6) |
| Bounded                 | candidate-level $K$ and $C$ (Section 8)                                                                                                                                                                                                                                                                                                                                     |
| Explained by RT         | every result above is read through a proved result or a prediction of RT, cited where used                                                                                                                                                                                                                                                                                            |
| Projected, not measured | about 140 tasks reached per clean block, the pool exhausted after about seven; 100 to 160 exact for the A325 run                                                                                                                                                                                                                                                                      |
| Not shown               | that a small reasoner closes the identification gap; autonomous vocabulary extension; one joint run against five; any energy figure; accuracy on private ARC-AGI-2 tasks                                                                                                                                                                                                              |

**Table 9.** Status of the claims of this paper.

## 13 Conclusion

A small part of Kiafura, compiled operational memory behind a fail-closed gate, was built, frozen and measured on ARC-AGI-2. Each frozen run solved about forty further tasks for every hundred compiled, with one answer, and almost every answer it gave outside its sources was exact; on the public evaluation set four of five preregistered predictions were confirmed, the fifth was vacuously consistent, and no emission was wrong. Static memory carried transfer; it did not carry choice: every fixed rule that chose among compatible answers lost correct ones. Choosing needs information the demonstrations do not contain, and the next organ is the reasoner that brings it, whose gain Reasoning Theory bounds in advance.

## A Provenance

Every number above is read from a frozen artifact of the project’s repositories or from its dated log; nothing was recomputed by running a solver. Table 10 gives the source of each group. Retrospective analyses performed for this paper (the cohort decomposition, the census bounds, the type tabulation and the check of the public-evaluation run) re-read frozen files only, and their scripts and outputs are kept with the project.

| Numbers                                                                                                                   | Frozen source                                                                             |
|:--------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------|
| History, Table 2, Figure 2; Errors 6.1, 6.2 and 6.5                                                                       | the project’s dated development log, with the hashes of every release and result it names |
| Public evaluation, Table 3                                                                                                | preregistration committed 2026-11-02 before the run; outputs, trace and scores of the run |
| Per-run transfer, Table 7                                                                                                 | transfer results of each run; five-run identification audit of 2026-09-15                 |
| Cohort decomposition, Figure 3                                                                                            | source splits of the five runs and their final emissions, re-read against the targets     |
| One against two, Table 5: per-run exact sets reproduced unchanged in the two-answer audits of the runs; Table 6, Figure 4 | cumulative two-answer audit of the five runs, with deterministic replay                   |
| Consensus, conflicts, majority counterexample, Error 6.4, Table 4                                                         | preserved log of the interrupted consensus experiment (863 tasks)                         |
| Intra-run conflict `aedd82e4`                                                                                             | A5 transfer and union results                                                             |
| Abstention atlas (46,899; median 39)                                                                                      | A100 abstention atlas and family checkpoint                                               |
| Boundary, Table 8                                                                                                         | retained grids against ARC-AGI-1 membership of task identifiers                           |
| Fresh set, support rule, vocabulary, single-step ceiling                                                                  | development audit of 2026-08-14                                                           |
| Copy against compilation                                                                                                  | development audit of 2026-08-13                                                           |

**Table 10.** Where the numbers come from.

The external solves beyond all sources are the tasks `ad7e01d0`, `bc4146bd`, `c48954c1`, `ce8d95cc`, `e133d23d`, `e345f17b`, `e41c6fd3`, `e88171ec`, `e99362f0`, `ed98d772`, `f45f5ca7` and `f823c43c`, all in the ARC-AGI-1 evaluation split. The ten preserved conflicts are `1b2d62fb`, `3428a4f5`, `39a8645d`, `5582e5ca`, `6430c8c4`, `aabf363d`, `b230c067`, `bb43febb`, `d9fac9be` and `dbc1a6ce`.

## B The demonstration

The chain behind the linked entry was packaged byte for byte from the frozen inference and gate code, with light glue for input, output, the two-slot format and the trace, and with every packaged file hashed. It reads demonstrations and test inputs only. Run on the 500 sources and the 12 external solves, 512 tasks and 539 test inputs, it gave 501 tasks with a single verified class and 11 with two distinct classes, each placed in the two slots. Task `aabf363d` is among the eleven, and A5’s abstention on `aedd82e4` reproduces. These are demonstration output on tasks already solved, not evidence of transfer: they show that the chain runs end to end, target-blind, on a processor, and that the two-slot output keeps a disagreement visible instead of collapsing it into silence.

## References

Brown, Bradley, Jordan Juravsky, Ryan Ehrlich, Ronald Clark, Quoc V. Le, Christopher Ré, and Azalia Mirhoseini. 2024. “Large Language Monkeys: Scaling Inference Compute with Repeated Sampling.” *arXiv Preprint arXiv:2407.21787*. <https://doi.org/10.48550/arXiv.2407.21787>.

Chen, Lingjiao, Jared Davis, Boris Hanin, Peter Bailis, Ion Stoica, Matei Zaharia, and James Zou. 2024. “Are More LLM Calls All You Need? Towards the Scaling Properties of Compound AI Systems.” In *Advances in Neural Information Processing Systems 37*, 45767–90. NeurIPS 2024. Neural Information Processing Systems Foundation, Inc. (NeurIPS). <https://doi.org/10.52202/079017-1455>.

Chen, Mark, Jerry Tworek, Heewoo Jun, Qi-Ming Yuan, Henrique Pondé de Oliveira Pinto, Jared Kaplan, et al. 2021. “Evaluating Large Language Models Trained on Code.” *arXiv Preprint*. <https://doi.org/10.48550/arXiv.2107.03374>.

Chollet, François. 2019. “On the Measure of Intelligence.” *arXiv Preprint*. <https://doi.org/10.48550/arXiv.1911.01547>.

Chollet, Francois, Mike Knoop, Gregory Kamradt, Bryan Landers, and Henry Pinkard. 2025. “ARC-AGI-2: A New Challenge for Frontier AI Reasoning Systems.” <http://arxiv.org/abs/2505.11831v2>.

Chollet, François, Mike Knoop, Gregory Kamradt, and Bryan Landers. 2024. “ARC Prize 2024: Technical Report.” *arXiv Preprint*. <https://doi.org/10.48550/arXiv.2412.04604>.

———. 2026. “ARC Prize 2025: Technical Report.” *arXiv Preprint*. <https://doi.org/10.48550/arXiv.2601.10904>.

Ellis, Kevin, Catherine Wong, Maxwell Nye, Mathias Sablé-Meyer, Lucas Morales, Luke Hewitt, Luc Cary, Armando Solar-Lezama, and Joshua B. Tenenbaum. 2021. “DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning.” In *Proceedings of the 42nd ACM SIGPLAN International Conference on Programming Language Design and Implementation*, 835–50. PLDI ’21. ACM. <https://doi.org/10.1145/3453483.3454080>.

Fiorilla, Carmelo. 2026b. “Kiafura: An Externalized Reasoning Architecture.” <https://doi.org/10.5281/zenodo.24063718>.

———. 2026a. “Reasoning Theory.” <https://doi.org/10.5281/zenodo.24063714>.

Geifman, Yonatan, and Ran El-Yaniv. 2017. “Selective Classification for Deep Neural Networks.” In *Neural Information Processing Systems*. <https://doi.org/10.48550/arXiv.1705.08500>.

Gold, E Mark. 1967. “Language Identification in the Limit.” *Information and Control* 10 (5): 447–74. <https://doi.org/10.1016/s0019-9958(67)91165-5>.

Hodel, Michael. 2024. “Addressing the Abstraction and Reasoning Corpus via Procedural Example Generation.” *arXiv Preprint*. <https://doi.org/10.48550/arXiv.2404.07353>.

Jolicoeur-Martineau, Alexia. 2025. “Less Is More: Recursive Reasoning with Tiny Networks.” *arXiv Preprint*. <https://doi.org/10.48550/arXiv.2510.04871>.

Liao, Isaac, and Albert Gu. 2025. “ARC-AGI Without Pretraining.” *arXiv Preprint*. <https://doi.org/10.48550/arXiv.2512.06104>.

Pourcel, Julien, Cédric Colas, and Pierre-Yves Oudeyer. 2025. “Self-Improving Language Models for Evolutionary Program Synthesis: A Case Study on ARC-AGI.” In *Proceedings of the 42nd International Conference on Machine Learning*. <https://doi.org/10.48550/arXiv.2507.14172>.

Wang, Xuezhi, Jason Wei, Dale Schuurmans, Quoc Le, Ed Chi, Sharan Narang, Aakanksha Chowdhery, and Denny Zhou. 2022. “Self-Consistency Improves Chain of Thought Reasoning in Language Models.” <http://arxiv.org/abs/2203.11171v4>.

