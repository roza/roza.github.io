
*French version (original): [article.html](article.html). Companion text, devoted to the mathematical content: [synthesis](synthese_en.html). Since version 1.4, the [technical appendix](#technical-appendix.-readings-of-the-export-transferred-from-the-synthesis) receives the detailed readings of the export that the synthesis no longer keeps. Tools: [tools/](tools/). The role of each is specified in the AI-use statement, at the end of the article.*

> **Status of the statements.** Formal validity is not in question: complete compilation, standard axioms (`propext`, `Classical.choice`, `Quot.sound`), replay by several independent kernels (Sutherland [Su], Rubinstein [R], state as of 23/11/2026). This text seeks to **understand**. Three statuses are distinguished in it:
>
> - the **statements of the export**, cited by their Lean name (`ainsi`) and read with the tools of [tools/](tools/); they are sometimes transcribed into mathematical notation, abbreviating the implicit arguments;
> - the **measurements**, computed on the extracted graph, with their conventions;
> - the **interpretations**, marked ⟦I⟧.

---

## 1. Introduction: reading a proof that cannot be read

Since Riemann, it has been known that the prime numbers are governed by the zeros of the function ζ. The Riemann hypothesis fixes at $\tfrac12$ the exponent of these oscillations: the error term of the prime number theorem is $O(x^{1/2+\varepsilon})$, and no smaller exponent is possible. In November 2026, L. Alpöge announced a proof of this hypothesis, extended to Dirichlet L-functions, in the form of a Lean development of seventeen million lines, produced with an AI agent and accompanied by a note of a few pages [A]. Within a few days, the community recompiled it, verified that only the three standard axioms are used, and replayed it in several independent kernels [Su, R, Li].

These verifications establish validity. They say nothing about understanding, which has since progressed through partial readings and rewrites (§ 9.3). As Lipponen [Li] notes, a recompilation “would not establish that anyone understands the argument”. A formal proof of this size is not read line by line; it was not written to be read. It can nevertheless be questioned, provided one looks at it as what it is: a **graph**. Each declaration, definition or theorem, depends on other declarations, through its statement and through its proof. The final theorem is a root, and one can compute exactly everything it depends on.

The question of this article is therefore methodological: **what can be understood of a formal proof produced with the help of an AI agent, at a scale that exceeds ordinary human reading, and how can one measure what has been understood?** Our answer is that a dependency graph becomes a reading instrument if one carefully separates what is **computed** in it (closures, dominators, volumes, frontiers) from what is **interpreted** in it (the mathematical meaning of an interface, the role of a node). Alpöge's proof serves as a case study. Its mathematical content is presented in a companion text, the [synthesis](synthese_en.html), organized by questions; we refer to it for all computations and models.

**Contributions.**

1. **The dominator tree as a reading tool.** It assigns to each node an exclusive volume, measured according to three weightings, and locates the mechanism: less than 0.5% of the closure (§§ 3–4).
2. **An interface graph**, extracted automatically from the types of the proof's contract predicates, then grouped and translated by hand. It shows how the large components communicate (§§ 3, 5).
3. **Reading frontiers.** We define the zone that remains accessible when theorems are admitted, keeping their statements, and we measure it. The simultaneous abstraction of several components hides a volume that the individual weights do not see, and what remains is the infrastructure of the objects (§ 6).
4. **A validation scale**, which says, node by node, what is read, interpreted or reconstructed, and a case study in which the graph, together with a counterexample, refutes a reading (§ 7).
5. **A taxonomy of the unexploited branches**, dead, carried or replaceable, with the criteria that make it possible to establish them (§ 8).
6. **A graph of instantiated applications**, extracted from the proof terms, which says to which objects the theorems are applied and where their arguments come from. It makes it possible to verify junctions that the reading of the statements leaves open (§§ 3.4, 5).

§ 2 presents the object in two pages. § 3 describes the graphs, § 4 the measurements. § 5 walks through the proof in eight stops. §§ 6 to 8 present the methodological results, and § 9 discusses their limits. The appendix says how to reproduce everything.

---

## 2. The object in two pages

### 2.1 The statement

The module `Main` contains five statements: `riemannHypothesis`, of type `RiemannHypothesis` (the Mathlib definition), and four statements on Dirichlet L-functions. All descend from a single node:
```
allChi : EveryCharacter
EveryCharacter := ∀ N [NeZero N] (χ : DirichletCharacter ℂ N) (s : ℂ),
                    1/2 < re s → (χ ≠ 1 ∨ s ≠ 1) → LFunction χ s ≠ 0
```
For every Dirichlet character χ and every $s$ of real part $>\tfrac12$, $L(\chi,s)\ne0$, away from the pole $s=1$ of the principal character. `LFunction` and `DirichletCharacter` are those of Mathlib: the statement depends on no definition of the project, which makes it verifiable independently of the rest. The theorem therefore covers GRH for Dirichlet L-functions, RH, and RH for the Dedekind zeta functions of abelian fields; it covers neither non-abelian fields nor general automorphic L-functions.

### 2.2 The argument in one paragraph

A classical analysis reduces GRH to a **one-sided upper bound**: a sum of $\log p$ with positive coefficients, smoothed by the Riesz weight and from which the main term has been subtracted, must be at most $x^{1/2+O(\varepsilon)}$ on a sequence of windows of scales (Landau in windows; synthesis, § 1). To bound a sum over primes from above, the proof follows Chebyshev: a highly divisible arithmetic object, whose size is computed without the primes, provides through the product formula an inequality “primes ≤ size” (synthesis, § 2). The object is a lattice of periods of automorphic forms. The divisibility comes from derivatives of theta series at points with complex multiplication, which guarantee, at each inert prime, a valuation $a\,p/(p^2-1)-O(\log a)$ (Theorem A; synthesis, § 3). Producing these gains is not enough: they must also be distributed over enough directions and preserved along the Frobenius orbits (synthesis, §§ 3.5 and 7). As with Stepanov for curves over finite fields, these layers of divisibility stack up, here along a chain of $m\approx\sqrt x$ theta lifts whose valuations add up (synthesis, § 4). The divisibility becomes a slope increase of a lattice, which is capped by a slope inequality of Bost; the archimedean sizes are **computed** (Stirling, a Chowla–Selberg formula proved in the project, Siegel masses, a quasi-orthogonality): identities for some, bounds with controlled error for others. The main term then cancels in a bookkeeping theorem (synthesis, §§ 5 and 6.2). There remains an error of the form $x/m+m$, minimal at $m\asymp\sqrt x$: hence the exponent ½ (synthesis, § 6). The large theories of the project serve to make the division of lattices possible and the objects constructible (synthesis, § 7).

### 2.3 An “abstract then instantiated” architecture

What makes the reading possible is a property of the architecture. Under `allChi`, one encounters a sequence of theorems of the form “hypotheses ⇒ `EveryCharacter`”:
```
everyCharacter_of_row : Row0b (… IsRecT …) → EveryCharacter
every_character_of_literature_of_vWin : OpenLiteratureStatements → VWin → EveryCharacter
every_character_of_theta_integrals_local_matching :
   UnitaryGroupThirdPlaceHypotheses → ThetaLocalInputs → ThetaIntegralsAgree → LocalMatching
   → CovolumeBoundOfX → RecTExists → VWin → EveryCharacter
```
The last one, the **automorphic core**, dominates 41.5% of the closure. The mechanism is written there under hypotheses, and the large theories are injected at the very top as arguments. The reverse index confirms it: each of them has only **a single direct referrer**.

| Theory | Node | Direct referrers | Consumer |
|---|---|:-:|---|
| Tate–Shafarevich | `vwin_of_row` | 1 | `everyCharacter_of_row` |
| Galois representations | `galoisLocalGlobalStrong_recParameter` | 1 | `everyCharacter` |
| Covolume | `topCovolSlim2_use_alt_alt` | 1 | `every_character_of_literature_of_vWin` |
| Theorem S | `CarrierGap.offDiag` | 1 | `LocalRows.at_choice_alt` |
| Siegel masses | `large_unramified_exponent_bundles_exist_alt` | 1 | `hypotheses_nonempty_of_unramified_exponents_alt` |
| Local Langlands | `recTExists` | 25 | Galois, bound on Ш… |

The local Langlands correspondence, partial (proved in depth zero, arbitrary elsewhere), is an exception: it is queried directly at 25 points. This structure explains why the mechanism is light in the dominator tree, and why one can read it without reading the theories.

![The top of the graph of the proof. The arrows are direct dependencies, from a statement to what it depends on. In yellow, the main chain; in green, the large theories, each injected by a unique referrer; dotted, the 24 other referrers of `recTExists`; in red dashes, the “literature” scaffolding, outside the closure (§ 5.1).](fig/schema_sommet_en.svg){width=88%}

---

## 3. Four graphs

The method distinguishes four graphs of different natures: the first is **extracted**, the second is **computed**, the third is **interpreted**, the fourth **follows the objects** in the proof terms.

### 3.1 The dependency graph

Its vertices are the declarations of the export. An edge goes from $d$ to $c$ if the constant $c$ appears in the type **or** in the value of $d$: statement, definition body or proof term. The constructors, recursors and projections of an inductive type are attached to their inductive type. The graph is extracted in one pass over the NDJSON export published by Sutherland [Su] (62 GB uncompressed), read as a stream without being decompressed to disk, by a C program (`deps.c`) that persists the DAG of expressions.

Two properties of this graph govern everything that follows. It **over-approximates** usage: a constant cited in a proof term counts as a dependency, even if its role is incidental. And it is **exact** about what it asserts: an absence of dependency, established on the export, holds for this artifact and this convention, whereas a textual search in the source easily misses it (§ 5.1).

**A real example.** The theorem `Deduction.ch_balance`, whose statement fits on one line ($\mathrm{ASK}-\mathrm{MAIN}=\mathrm{De}$, § 5.3), depends directly on 338 constants: 24 from the project, and 314 from Lean and Mathlib, largely algebraic structures and instances. Its closure contains 34,253 declarations, of which only 66 belong to it exclusively. Going upward, it has only one user, which has only one, and so on: thirteen single-referrer links connect it to `allChi`. This is, at the scale of a single node, the signature of the “abstract then instantiated” architecture of § 2.3.

![A real excerpt of the dependency graph, around `ch_balance`. At the bottom, its 338 direct dependencies, grouped; at the top, the chain of its users up to `allChi`, each link of which has only one referrer (the dashes abbreviate several links). Outputs of `query.py deps`, `query.py cl` and `revindex.py up`.](fig/schema_dependances_en.svg)

### 3.2 The dominator tree

Fix a root $r$. A vertex $u$ **dominates** $v$ if every directed path from $r$ to $v$ passes through $u$. The dominators of $v$ form a chain; the closest one is its **immediate dominator**, and these links form a tree, computed here by the algorithm of Cooper, Harvey and Kennedy [CHK]. The **dominated weight** of $u$ is the weight of its subtree: what would disappear from the closure if $u$ were removed. We take as root a virtual vertex connected to the five statements of `Main`.

![The three graphs. On the left, a dependency graph (the arrows go from a statement to what it depends on); in the center, its dominator tree; on the right, a diagram of interfaces, which is not a subgraph extracted from Lean. The node D, shared by A and B, is attached to T.](fig/trois_graphes_en.svg)

The tree is not a spanning tree of the graph: an edge of the tree is not necessarily a direct dependency. In the example of the figure, A dominates C and B dominates E, but neither A nor B dominates D, which is shared. Hence four reading precautions:

- a central theorem shared by several branches has a low dominated weight, because it is attached higher up;
- a long formalization can be conceptually simple, and a very short declaration can carry the decisive idea;
- two subtrees are nested or disjoint: one adds disjoint weights, never nested weights;
- a dependency says nothing, by itself, about the function of a node in the reasoning.

**On the real proof.** The following figure shows the top of the dominator tree. One reads in it the **spine**: each node of the main chain dominates what follows, from the automorphic core (41.5%) to the construction (35.8%), then, beneath it, to the construction that delivers the Siegel masses (6.8%). The large theories appear as siblings of the spine, each with its exclusive volume. The local Langlands correspondence does not appear there: shared by 25 referrers, it is attached above them, and its dominated weight is only 0.05% (first precaution). Compared with the diagram of the top (§ 2.3), the tree keeps only one edge per node, and it is not always a direct dependency.

![The top of the real dominator tree. An edge connects a node to its immediate dominator; the percentage is the dominated weight, in lines of the export (`analysis/decl_spine.txt`). In yellow, the spine; in green, the large theories. The subtrees are nested: the weight of a parent contains those of its children.](fig/schema_dominateurs_en.svg){width=80%}

### 3.3 The interface graph

The proof contains a module, `Formalism.MainNotions`, which defines 207 predicates with values in `Prop` (`LinkG_at`, `LinkDIV_at`, `LinkN`, `Count_at`, `ChainTied`…). They serve as **contracts** between the large components. For each theorem of the export, `interfaces.py` automatically records, in its type, the predicates it takes as hypotheses and those it concludes: one obtains 390 edges. `organes.py` then says, through the reverse index, which interface producers each component uses transitively, and where each large theory is consumed.

Three steps remain **human**: the choice of the family of predicates (by default, those of `MainNotions`); the grouping of the theorems into named components (“host”, “division”…); and above all the reading of each statement, its mathematical translation and the explanation of its role. This third graph is not provided by Lean.

**A real excerpt.** The following figure shows the neighborhood of `linkCore` in this graph, as `interfaces.py` extracts it. It is read as a bipartite graph: the ellipses are interfaces, the boxes are theorems that consume some of them and produce others. `linkCore` is an **inference node** with fourteen inputs. One sees there, for example, that the quasi-orthogonality (`LinkS`) reaches the slope inequality (`FrameF`) only through `frameRealF_of''`, which also requires the division (`LinkDIV`) and the irreducibility (`LinkIRR`), and that the gains (`LinkG`) feed two distinct interfaces, the upper bound on the primes (`LossFS`) and the slope increase (`SlopesNF`). The complete graph, with the organs and the hubs, is in § 5.4.

![The neighborhood of `linkCore` in the interface graph, extracted from `analysis/interfaces.tsv`. Ellipses: interfaces (predicates of `MainNotions`); boxes: theorems that consume and produce interfaces, with their dominated weight in lines. Four inputs of `linkCore` (`NodesF`, `ChosenTT`, `ChosenQD`, `ChosenThin`) and a few secondary inputs of the theorems are omitted.](fig/schema_interfaces_en.svg)

| Object | How it is obtained | What it provides |
|---|---|---|
| Dependency graph | extraction (`deps.c`) | the constants that each declaration references |
| Dominator tree | computation (`analyse_export.py`) | an exclusive volume per node |
| Interface graph | extraction of the predicates (`interfaces.py`, `organes.py`), then human reading | the nature of the information exchanged between components |
| Graph of instantiated applications (§ 3.4) | extraction from the proof terms (`trace_app.py`), without convertibility checking | the objects to which the theorems are applied, and the provenance of their arguments |

### 3.4 The graph of instantiated applications

The three preceding graphs say which results are involved, and which properties pass from one component to another. They do not say **to what** the theorems are applied. Take three theorems $T_1:\forall x,\,A(x)\Rightarrow B(x)$, $T_2:\forall x,\,B(x)\Rightarrow C(x)$, $T_3:\forall x,\,C(x)\Rightarrow D(x)$, and the proof `final x h := T3 x (T2 x (T1 x h))`. The dependency graph records that `final` depends on $T_1$, $T_2$ and $T_3$. The proof term says in addition that all three are applied **to the same object** $x$, and that each conclusion becomes the next premise. In a proof where different properties must bear on the same objects, it is this information that makes the junction.

The fourth graph restores it. Its nodes are the occurrences of application of a theorem or of a constructor in a proof term. Each has several inputs: its arguments, aligned with the telescope of the called theorem. Each argument has a **provenance**: variable introduced by a binder, local definition (`let`, `have`) produced by another occurrence, projection of a structure, or result of another occurrence. The script `trace_app.py` extracts it from the DAG of expressions already built, without a new pass over the export. It tracks the stack of binders, so as not to confuse one and the same subterm shared in two contexts; it treats the `have`s as local definitions; it keeps the transports along equalities visible; and it displays the expected types of the arguments, instantiated by substitution. A **backward slicing** mode (`--slice`, *backward slicing*) traces back the provenance of a single argument of an application, step by step, up to the binders of the declaration. It does not check convertibility: two terms are recognized as identical if they are the same node of the DAG (the export shares syntactically equal closed subterms) or, by construction, the same field of a structure.

| Representation | Unit | Question |
|---|---|---|
| dependencies | declaration | which results are referenced? |
| dominators | dominated subtree | what volume serves only this node? |
| interfaces | contract predicate | which properties pass between components? |
| instantiated applications | occurrence of application | to which objects, with which proofs? |

A first example shows what this level provides. At the top (§ 5.1), the structure `OpenLiteratureStatements` is constructed anonymously. The graph of applications gives its fields: `caraianiLocalGlobalDual := h`, `localLanglandsExists := recTExists`, `galoisRepOfPolarizedPairLit := h`. **The same proof `h`, the Galois line, fills two “literature” fields.** The results obtained on seven junctions are reported in § 5 and recorded in `analysis/raccords.md`.

---

## 4. Measuring

### 4.1 Data and roots

The export contains 1,468,418 declarations and 1,065,214,335 expression records, for 1,080,769,508 lines (Lean v4.33.1, Mathlib `0df444a3`). A declaration there groups an inductive block with its constructors and recursors; the Lean environment, which counts them separately, contains 1,484,733 used constants out of 2,701,132. We work in the first universe. The closure of `riemannHypothesis` has 1,468,390 declarations; the union of the closures of the five statements of `Main`, 1,468,414. Four declarations of the export (`Nat.lor`, `Nat.xor`, `String.mk` and an auxiliary proof) belong to none of them. The union is the denominator of all percentages. `allChi` alone dominates 96% of the declarations.

### 4.2 Three weightings

The weight of a declaration is measured in three ways: 1 per declaration; the number of expression records it introduces into the export (the “lines”, shared across the whole export and attributed to their first use); or the number of distinct nodes of its type and of its value (sharing counted inside the declaration only).

| Component (dominating node) | decl. | lines | nodes |
|---|---:|---:|---:|
| `allChi` | 96.0% | 99.3% | 99.4% |
| automorphic core (`every_character_of_theta_integrals_local_matching`) | 37.0% | 41.5% | 43.4% |
| construction (`nonempty_hyps_definite_side_of_closed_bound`) | 30.8% | 35.8% | 38.0% |
| Tate–Shafarevich (`vwin_of_row`) | 6.3% | 8.2% | 8.1% |
| Galois representations (`galoisLocalGlobalStrong_recParameter`) | 6.5% | 6.3% | 6.0% |
| covolume (`topCovolSlim2_use_alt_alt`) | 5.5% | 7.1% | 7.0% |
| Theorem S (`CarrierGap.offDiag`) | 1.5% | 1.4% | 1.5% |
| local Langlands (`recTExists`) | 0.04% | 0.05% | 0.05% |
| **mechanism** (union of 13 subtrees, § 4.3) | **0.28%** | **0.34%** | **0.27%** |

![Dominated weights of the large components under the three measures. The components are nested (the construction lies under the automorphic core): the bars do not add up.](fig/poids_trois_mesures_en.svg)

The hierarchy of the large components, and the small share attributable to the mechanism, are stable under the three measures. The exact order may change between neighbouring components: the Galois representations come ahead of Tate–Shafarevich in declarations, but not in lines or in nodes. The measure in lines depends on the serialization order of the export; it is not an intrinsic measure. Unless stated otherwise, the percentages in this article are in lines.

### 4.3 What the mechanism weighs

The claim “the mechanism weighs less than 0.5%” requires an operational definition. We start from an explicit list of 21 nodes that carry the analytic reduction, the host, Theorem A, the chain, the division and the balance (`analysis/mecanisme.txt`). We keep those that no other node of the list dominates: 13 remain (`analysis/mecanisme_maximal.txt`), from `zeroFreeOn_of_tiedWin_cyc` to `linkCore`. Their subtrees are disjoint, and the sum of their dominated weights is 0.28% of the declarations, 0.34% of the lines, 0.27% of the nodes.

Two precautions. The choice of the list is human: a weight threshold does not define a mechanism. And the number measures what belongs **properly** to these nodes, not everything one needs to know in order to understand them: their shared dependencies (Mathlib, the common structures, the large theories injected as hypotheses) are attached higher up. § 6 measures precisely this difference.

### 4.4 What a weight does not say

The contrast between weights and roles is striking. Theorem A, which carries the idea of divisibility, weighs about 0.02%; the construction of the objects, 35.8%. A reading ⟦I⟧ of this contrast: a $p$-adic bound can be crude, since it suffices to bound valuations from below; an archimedean size must be exact, and a division must be safe. It is these requirements of exactness and safety that are costly. But the converse would be a mistake: a small weight does not indicate a secondary node, and a large weight does not indicate an idea. Weight localizes; it does not rank ideas.

---

## 5. A guided traversal

This section walks through the proof in eight stops, from the top to the construction. Each stop follows the same template: the mathematical **question** that the node answers; the **node**, with its statement read from the export; what the **graph** shows in addition (weights, consumers, interfaces, paths); what remains **open**. The mathematical content is developed in the synthesis, to which each stop refers.

### 5.1 The top, and a lesson on anonymous constructions

*Question.* Does the top rest on admitted statements? The names give cause for concern: `OpenLiteratureStatements`, `every_character_of_literature_of_vWin`, and in the source a scaffolding named `LitN`, `published_inputs_combined`, `Published.LocalLanglandsGL`.

*Node.* The main path goes through
```
everyCharacter_of_row h := every_character_of_literature_of_vWin
                              ⟨h, Zero.LLC.recTExists, h⟩ (vwin_of_row h)
```
The structure `OpenLiteratureStatements` is constructed there **anonymously**, by the constructor `⟨…⟩`, from proved theorems.

*Graph.* On the export, the “literature” scaffolding is outside the closure of the five statements: none of its declarations is reached. No published statement enters as an axiom. A textual search in the source did not allow this conclusion: it finds the names, but misses the anonymous constructor that fills the structure. **Every negative conclusion must be established on the extracted graph**, and this is the first rule of the method.

*Open.* Nothing, at this level. The meaning of the hypotheses of the automorphic core is the subject of the following stops.

### 5.2 From zeros to an inequality: Landau in windows

*Question.* Why does an upper bound on a sum over primes suffice to exclude zeros, and why only on windows? (synthesis, §§ 1.4–1.5).

*Node.*
```
zeroFreeOn_of_tiedWin_cyc :
  1 < λ → (∀ ψ, Q ψ → ChebyshevInequalityOnWindows core Tied (Level.cyc ψ))
        → (∀ ψ, Q ψ → Level.FormB (Level.cyc ψ))
        → (∀ ψ, Q ψ → ChebyshevInequalityAtWindowScale core Tied λ (Level.cyc ψ))
        → ZeroFreeOn Q
```
Take a primitive character $\psi$. The host gives us access to the primes on certain windows $[Y,Y^\lambda]$, where $\lambda>1$ is fixed. The statement `Level.FormBAt` says what can be drawn from this. For $0<\theta<1$, if the sum $G_\psi(y)$ stays below $y^\theta$ on entire windows arbitrarily far out, no L-function of the level has a zero of real part $>\theta$. The weights of the characters in this sum, $1/(3o+1)$ on the cyclic level, can also be read in the frequency of the Frobenius classes sampled by the host (§ 5.3).

*Graph.* The analytic reduction weighs less than 0.1% of the volume of the closure in export lines (dominated weight). The window criterion (`Comparison₂.formB`, `Deduction.zeroFree_of_rpow_window`) represents about 140,000 lines for about a hundred proper declarations. One meets there the gamma kernel, the Chernoff bounds and the dichotomy on the poles. The decisive step is seen in `landau_window_key`. A window determines an order of differentiation $k$ that suits **all** heights $\sigma+it$. One can therefore choose $t$ afterwards to isolate a pole. The estimate uses only the positive part of the sum on the window, which explains why an upper bound suffices. The deduction under the hypotheses of `PoleData` is set out in the [synthesis, § 1.5](synthese_en.html#bounds-on-windows-of-scales-only).

*Junction.* One could have one host that samples the characters well and another that satisfies the Tate–Shafarevich bound. Which one would then be used to build the chain? The request `GChi` brings the two properties together on the same host. With this request and $\lambda=3/2$, `zeroFreeAll_of_topG` obtains the exponents $e_D,e_L$ before the choice of $\varepsilon$. Now fix a point $s$ to the right of the critical line. One chooses $\varepsilon$ small enough for this point, then `level_of_tiedWin` applies the upper bound to the family supplied for this $\varepsilon$.[^trace-famille] Each of its windows far enough out is suitable for Landau. The change of modulus completes the deduction for all characters under the guard at $s=1$. The arithmetic construction of the hosts and of the chains remains a hypothesis of this reconstruction. [Synthesis, § 6.4](synthese_en.html#the-ε-and-the-conclusion).

[^trace-famille]: In the trace of `level_of_tiedWin`, call 507 supplies the family, call 547 applies `ChebyshevInequalityOnWindows` to it and call 548 invokes the Landau criterion on the windows thus obtained. The upper bound on the family comes from `level_gm_le_on_family_scales` (337 proper declarations).

*Open.* Slijepčević emphasizes the novelty of the window form [S]. A replacement by a classical oscillation theorem [H] would be a first candidate for a shortcut (§ 8).

### 5.3 An exact identity: `ch_balance`

*Question.* What exactly does the chain compare with its main term? (synthesis, part II, “Five points clarified”).

*Node.* The core of `ChainTied` is a quantity `gapA`, a sum over columns $t$ and over $m$ levels $j$ of differences $\mathrm{ASK}-\mathrm{MAIN}$:
```
MAIN(a, w) = a · ( log a − 1 − γ + ℓ(χ) − (1/|Φ|) Σ_{ρ∈Φ} log w(ρ) )
```
`ASK` is a von Mangoldt sum over the inert primes of an auxiliary field, the **host**; `MAIN` is its main term, written out in full. The theorem `Deduction.ch_balance` establishes the identity $\mathrm{ASK}-\mathrm{MAIN}=\mathrm{De}$, where `De` is a combination, by orthogonality of the characters of the Galois group of the host, of centred sums $G_\psi$.

*Graph.* The neighbourhood of this node is represented in § 3.1. This stop also illustrates the elementary reading cycle, in four commands using the standard library:
```
python3 -I tools/show.py OUT Deduction.ch_balance          # the statement
python3 -I tools/query.py OUT deps Deduction.ch_balance    # what it uses
python3 -I tools/revindex.py OUT up Deduction.ch_balance   # who uses it, up to the root
python3 -I tools/query.py OUT cl Deduction.ch_balance      # closure and dominated weight
```
The first gives the identity. The second shows that it rests on `askExp` (the expansion by orthogonality) and on the ramification facts of the host (`HostFactsS`). The third places it under `ch_core`, then `core_gm`, on the path to `allChi`. The mathematical translation and the explanation of the role (subtracting the main term exactly) remain the reader's work.

*Junction.* An average over the columns seems to take us away from the precise sum that Landau requires. Yet the characters kept have exactly the weights of $G_\psi$ (`gmA_eq`). The parasitic characters can be bounded separately (`sigA_le`). The sampling profile of the host is essential here, with a weight $4/(3o+1)$ for the neutral class and $3/(3o+1)$ elsewhere, up to $x^{-1+\varepsilon}$.

There remains a factor that the mere counting of columns does not reveal. When one sums over the translates, orthogonality brings out **the density of the thick places**, $\delta_2=|T_2|/|H|$, with the coefficient $\delta_2/2$. To return to $G_\psi$, one must divide by this coefficient. The host guarantees $\delta_2\ge x^{-\varepsilon}$. This is how a property of the sample enters the final exponent $1/2+(e_D+e_L+7)\varepsilon$. [Synthesis, § 6.4](synthese_en.html#the-ε-and-the-conclusion).

### 5.4 The core: fourteen interfaces

*Question.* How is the upper bound on `gapA` obtained? (synthesis, §§ 5.4 and 6.2).

*Node.* Under `ChainTied`, the graph goes through a theorem of 129 proper declarations, made almost entirely of hypotheses:
```
linkCore : CountF ∧ SlopesMF ∧ SlopesNF ∧ LatF ∧ NodesF ∧ FrameF ∧ LossFS ∧ CharF ∧ WinF
           ∧ ChosenTT ∧ ChosenQD ∧ ChosenThin ∧ LinkIRR ∧ LinkDIV  ⟹  ChainTied
```
These fourteen hypotheses are the interfaces of `MainNotions` of § 3.3. Read together, they form a balance of slopes of Hermitian lattices: the sum over primes is bounded above by local gains (`LossFS`), these by a rise in slope (`SlopesNF`), this in turn by a slope inequality (`FrameF`) whose right-hand side is made of archimedean sizes (`CountF`, `CharF`), in a window of parameters (`WinF`). The theorem `Deduction.ch_top` derives from it the **error bracket** word for word:
```
errorBracketSizeWindows x ε n nT nT2 m b k a
  = nT·a·(1 + m²/k)  +  m·( 2·n·m·b·x^ε  +  nT2·k·b·x^ε / (n·(n·x^(−ε))) ).
```
Normalized, it gives $x^{O(\varepsilon)}(x/m+xm/k+m+k/n^2)$, and the window `Win_at` ($x^{1/2-\varepsilon}\le m\le x^{1/2+\varepsilon/2}$, $xm\le k$) reduces it to $x^{1/2+O(\varepsilon)}$.

*Graph.* It is here that the interface graph takes on its meaning. Nine links (`Link…`) unfolded from `HypsAlt` feed the fourteen interfaces; two **hubs**, the host (`supplyChi`) and `HypsAlt`, redistribute the large theories.

```{=latex}
\begin{landscape}
```

![The interface graph, read from the export. In green, the organs; in yellow, the hubs (the host and `HypsAlt`); in pink, the links; in blue, the interfaces of `linkCore`. A solid arrow is an established use (a theorem that consumes the one and produces the other, or an entry point); a dashed arrow goes through an intermediate step that is not detailed.](fig/interfaces_en.svg)

```{=latex}
\end{landscape}
```

A few edges, read as they stand:

| Edge | Theorem (dominated weight) | What passes |
|---|---|---|
| `LinkS` → `FrameRealF` → `FrameF` | `frameRealF_of''`, `frameF_of` (231 k lines) | quasi-orthogonality makes the slope inequality usable |
| `LinkG` → `LossesSmallShares` → `LossFS` | `losses_of_small_share_weight` (392 k) | inert primes ≤ local gains + loss |
| `LinkG`, `LinkMu` → `PlacesF` → `SlopesNF` | `placesF_min'` (196 k) | slope jump = Σ local lengths × log N𝔭 |
| `LinkN` → `DIVinN` | `divinN_of_hypV` | the bound on the twisted places conditions the division |
| Galois → `LinkN` | `linkN_of_twGood_galoisPreconditions` (24.8 M) | Galois representations ⇒ `LinkN` |

*Two levels of contract.* The interface graph provides here a broad contract, with fourteen entries. The graph of applications gives a second one, closer to the numerical reasoning. `each_unit_bound_statement` proves `PointwiseBoundVariant`, with eleven hypotheses, and `Deduction.ch_top` exploits this conclusion. Experiment E17 of the notebook matches these hypotheses with the entries (A1)–(A7) and (H) of ch. 58 of Nelson's exposition for the original route [Ne0]. It also attaches them to their interfaces, by following in the value of `linkCore` the proof passed to each maker `Lnk.Mod.data_*`, whose model `Lnk.Mod.mk` carries only data. It emerges that three entries (the division bound, the local terms, the height gap) all come out of a single link, `LinkDIV`, and that `CountF`, `SlopesMF`, `SlopesNF`, `LatF`, `FrameF` and `LossFS` feed the others. A single provenance goes through an intermediate choice that we have not followed: that of the “frames” form of `SlopeIneq`, established by its type. The entries (A1)–(A7) are therefore not seven Lean interfaces, but a reading of eleven predicates of a record. The synthesis (§ 6.2) draws the mathematical balance from it, with its three compensations.

*Open.* The correspondence between interfaces and mathematical steps is a reading ⟦I⟧, supported by the statements, but none of the large edges has been followed in its proof.

### 5.5 The gains: Theorem A, Behrend and `NoRel`

*Question.* Where does the divisibility come from, and how does it stack up? (synthesis, §§ 3 and 4).

*Node.* Theorem A (`DworkPowerSeriesWeights.thmAGauss`) bounds from below the $p$-adic valuation of the $a$-th derivative of a renormalized theta series at a CM point by $a\,p/(p^2-1)-O(\log a)$, for $p$ inert. The interface `LinkG_at` asks for more: gains of the form $\sum_{e\text{ odd}}(a/p^e-\text{threshold})_+$, place by place, at each of the $m$ stages. Between the two comes a combinatorial condition, read from the export:
```
Formalism.FrobeniusOrbits.NoRel (T : Finset ℕ) (L : ℕ) :=
  ∀ s₁ s₂ s₃ ∈ T, distinct, ∀ i j : ℤ, 0 < |i| ≤ L → 0 < |j| ≤ L → i ≠ j →
    j·(s₂ − s₁) ≠ i·(s₃ − s₁)
```
a set of positions with no short relation, stronger than the absence of an arithmetic progression of length 3. The proof obtains it by Behrend's construction.

*Graph.* Theorem A weighs about 0.02%, whereas the producer of `LinkG_at`, `linkG_fam_noKer`, has 1.3 M lines. The reverse index shows a **sharing** that the dominators do not see: `Behrend.box` feeds the “thick” Frobenius orbits (`hostThickExists`), which serve both the host (`supplyChi`) and the link of the gains (`linkG_fam_noKer`). Attached higher up, Behrend's construction has a small dominated weight, although it serves two components (§ 3.2, first precaution). An elementary lemma, proved in the synthesis (§ 3.5), explains why `NoRel` is suited to orbits: an orbit segment of length $L$ contains at most two distinct points of $T$. The export literally contains this statement (`dropping_proposition_holds`, with a set of Behrend density), but it is **inert** there: the bundle that contains it is destructured by its two consumers, which project only other clauses out of it. A dependency search counts it as used; only tracking the projections shows the contrary. The effective property is carried by a field of the host and serves, through clusters of at most two thick letters on the orbit, the link on the Galois side (`NLinkClose` → `linkN`).

*Junction.* The graph of applications locates the provenance of the gains. The unique consumer of `linkG_fam_noKer`, `link_of_local_closed`, draws its ten hypotheses from a single local bundle, by projections. The two main ones are a “first theorem” (`first_theorem_threshold_functions`) and a “second theorem”, a valuation bound along the orbits (`second_theorem_absolute_constant`), built from results on the local model, on flatness and on extremal projectors (`local_model_results`, `local_flatness_results`, `extremal_projector_tools_of_loc`). The truncation thresholds `cap` are defined by blocks of segments.

Reading the statements gives the exact form of what these two theorems provide. They have the same conclusion, `LPprime`: for every lattice $L$ of $\mathbb Q_q^{m+1}$ ($\mathbb Q_q$ unramified over $\mathbb Q_p$), there exist Hecke edges at $p$ ending at $L$ and functionals attached to their sources, separated modulo a power of the uniformizer, whose pairing with the target space has rank at least $(1-\kappa)\dim$ at precision $p^D$. This “rank at precision $p^D$” has an exact meaning (`GoodRankK`): there exist $n\ge(1-\kappa)\dim$ directions and an integer matrix $M$ such that $M\,\Phi=p^D\,I_n$ on these directions; for an integral pairing, this is equivalent to $n$ Smith invariant factors $\le D$ (synthesis, § 3.5). Theorem A, for its part, bounds the valuation from below by a raw gain minus the optimum of a **flow program** on the Frobenius orbit, whose variables are the odd layers; under balanced capacities, this optimum is computed exactly (`LemmaFe`, reconstructed; synthesis, § 3.5). It is a property of **$p$-adic rank**, under a tiling condition on the Frobenius orbits (`IsGoodOrbit`), which is where the sets with no short relation come in. It is assembled place by place by a linear programming input (`OrbitLatticeBounds`) and a sandwich of lattices. **Theorem A is not in the closure of these two theorems** (`revindex.py path`): it reaches `LinkG` through another hypothesis, the admissibility of the served rows (`Adm2F`), in the form of a uniform bound (`SplitConstantsUniformBound 11 1`: the conclusion of Theorem A with a loss of constant 1). The gain therefore combines two distinct ingredients: the divisibility of Theorem A, which makes the lines admissible, and a rank property along the Hecke edges, which propagates it to the lattices.

The proof of `LPprime` has two stages. The assembly is reconstructed: every lattice receives at least $\frac{q^k-1}{q-1}$ edges of type 1, and the ranks provided by the edges add up because the separation makes the global matrix congruent to an invertible block-diagonal matrix (`rho_lower_bound_of_edge_count`, `isUnit_det_of_one_add`, `goodRank_core`). The rank per edge is obtained by an induction on the highest weight of a Weyl module of $\mathrm{GL}_{m+1}$, with the Weyl dimension formula.

This core is read: the dual Weyl module is realized there by polynomials invariant under column addition, twisted by the powers of the Frobenius along the orbit, and the local model provides for each edge a basis common to the two lattices, with exponents $\pi_i$ (`elementary_divisor_basis`); the rank per edge comes down to counting the weight vectors whose exponent fits within the precision.

The lemma on words is a statement of the export, Theorem B on arcs (`thmB_at`). It bounds the exponent of a morphism of crystalline lattices as long as there are never three consecutive thick letters. Without this condition, the bound for a sequence of $R$ thick letters is of order $R^2$: the window property serves to avoid this quadratic bound.

*Cross-check.* Adriazola's reconstruction [Ad, §§ 7 to 12] gives, for ζ and under hypotheses, the mathematical content that these readings frame without reaching it: the truncated gain comes out of the height 2 computation, with as threshold the number of columns of the Young diagram at the position reached by the Frobenius, that is, the node of the highest weight; the sum over primes is compared to it term by term, with a logarithmic remainder; and the strengthened gain is paid for by an index of Hecke lattices (synthesis, §§ 3.5 and 4.3). The flow program (`lpF`), the rank at precision (`GoodRankK`) and the assembly of the edges, reconstructed from the export, are detailed in the technical appendix (T.1). The correspondence between his Hecke non-degeneracy hypothesis and `LPprime` is a matching conjecture (§ 9.5).

*Open.* This count (`cloud_count`), and the arc lifts (Wach modules) that prove Theorem B. This is the first of the three open articulations (§ 7.2).

### 5.6 The division and Ш

*Question.* Why is the division of the lattices by the gains safe, and at what price? (synthesis, § 7).

*Node.* The Tate–Shafarevich bound is read exactly (`VAt`, via `VVle`):
$$\sum_\ell\log\ell\sum_{1\le e<x^{401}}\operatorname{len}\,\mathrm{Sha}^1_\ell\big(E,\mathbb Q_\ell/\mathbb Z_\ell(-e)\big)\;\le\;\exp(x^\varepsilon/2).$$
The node `LinkN` bounds, at each stage, the weighted mass of the **twisted** places (where the local datum `muAt` differs from its base value) by a size plus a sum of lengths of Ш; `DIVinN` deduces from it that this mass fits within the per-stage budget $B_0$, itself imposed by `BNBoundsU` ($B_0\le2\,n\,m\,b\,x^\varepsilon$); the division error `EDiv` contains exactly the marginal cost $c_{\mathrm{Div}}\,m\,(B_0+N_c)\,x^{e_{\mathrm{Div}}\varepsilon}$.

*Graph.* The Ш bound (8.2%) has a unique direct referrer (§ 2.3). It is consumed exactly at the construction of the host: `zero_free_all_of_green_v_win` applies `supplyChi ψ (hV ψ)`. The **same** field $E$ carries the selection of the inert primes and the Ш bound. The path therefore reads: Ш bounds what the twisted places cost at each stage, and this cost enters the linear budget of the division.

*Junction.* The proof term makes the form of the bound precise (`etaSum_le`). The mass of the twisted places of stage $j$ is bounded above by size terms, by a sum over the residue characteristics of the twisted places, where each prime ℓ is counted only once, and by $d_{Z_0}(j)\sum_\ell\mathrm{vvTerm}(\ell)$, with $\mathrm{vvTerm}(\ell)=\log\ell\sum_{1\le e<t}\operatorname{len}\text{Ш}(\ell,e)$. Ш therefore enters once per prime, with an **explicit multiplicity factor** $d_{Z_0}(j)$: this is not a joint injection of the local defects into a Tate–Shafarevich group. The places concerned are those whose characteristic is one of the two **level primes** of the host, $g_0\ne g_1$ (`Host.g`, `Host.g_level`, `Host.g_ne`), and not $q$ or $d$: the hypothesis of `PairedCharacterConditionAlt` is `NData.l i = Host.g host k`, with `k : Fin 2` (reread on the export on 28/11/2026; the earlier formulation, “one of the two primes of the host”, was ambiguous). This “paired characters” condition requires the finiteness of the lengths of Ш. This is also what Adriazola's reconstruction says, where Ш intervenes only at the two “generating primes” $g_0,g_1$ [Ad, § 17.2].

The record of the local datum (`NData`) and the definition of the defect go further. The local defect `etaLoc` is the length of the quotient of the projection of the Hecke lattice onto the “good” eigenspaces by the trace of the lattice on these spaces: it is **the congruence module** of Ribet and Wiles, which measures the denominators of the Hecke projector. The analogy of projection denominators, presented so far as a motivation, is therefore the very **definition** of the bounded quantity. The paired characters condition bounds this module by $\sum_\pi\mathrm{mult}(\pi)\,(\sum_{e<t}\operatorname{len}\text{Ш}(\ell,e)+\text{local terms})$, and the factor $d_{Z_0}(j)$ is the dimension of the space of forms of the stage, which bounds the total multiplicity from above.

*Open.* The proof of this bound, which goes through $p$-adic Hodge theory (`conclusion41_of_pAdicHodge_alt`, 4.7 M lines) and Artin reciprocity. Its scheme is that of Ribet's method ⟦I⟧: congruences produce Galois cohomology classes in Tate twists, whose size Ш bounds from above. This is the second open articulation, now reduced to this transfer.

### 5.7 The CM formula and its path in the graph

*Question.* Where do the constants $-\gamma+\ell(\chi)$ of the main term come from, on the archimedean side? (synthesis, workshop 5 and § 5.5).

*Node.* The theorem `CM.DegSt`, proved in the project (`CM.PureDeg.degSt`, closure of 114,806 declarations), states:
```
CM.DegSt := ∀ E (CM field) H χ (Kronecker character) … ,
    2 · deg h (eigLat …)  =  CM.logOm E χ
CM.logOm E χ := γ + log (2π / rootDiscr E) − deriv (LFunction χ) 1 / LFunction χ 1
```
a Chowla–Selberg formula for the Arakelov degree of an eigenline of a CM object. The algebraic identity `key_identity5` verifies that Stirling, this formula and the Γ terms of `Count5` reconstitute `MAIN` exactly.

*Graph.* The reverse index gives the path from the formula to the division inequality:

1. `CM.DegSt` feeds `ArcCM.Known` (`known_holds`), then `lamDegSt_logOm₂`, which asserts that the normalized degree of each CM line of the host equals $\tfrac12\log\Omega$;
2. `numGood_of_famQ` (1.65 M lines) and `cmArcDatumFamily_functional_bounded_linear_on_cuspForms` deduce from it a bound on a linear functional on cusp forms, a coefficient of the jet at a CM point;
3. these bounds go back up through “page-by-page” lattice bounds (`recursive_page_lattice_bound`) to the construction (`ontoX`, then `HypsAlt`);
4. from there, they come back into the numerical records of the division (`RecNums.logOm`, `HtNums.logOmτ`), then into `LinkDIV_at`.

Reading the normalizations on the export corrected an interpretation: the $v$ of $\log\Omega=\gamma+\log(\pi/v)-\ell(\chi)$, first taken for a free real number, is **defined** as $\mathrm{rd}_E/2$ (`Host.v`), half the root discriminant of the large host field (§ 7.4; full table in the synthesis, § 5.5).

*Junctions.* Rubinstein [R2] points out that, in order to apply his slope inequality, three distinct maps must coincide: one carries the integrality, another the height, the third the rank. In Lean, the question arises differently. The general statement `TheoremF` requires the three properties **of one and the same family** $B_i$: the integrality ($B_i(N_i)$ contained in the target lattice), the height ($h(B_i)\le h_i$) and the rank, through a matrix defined as $Y'^{-1}\,\mathrm{Mat}(B_i)\,Y_i$. Where the actual datum enters, in `frame_at_of`, $B$ is instantiated by **a single field** of the division structure, `DivData.Bk`, the period pairing $V(N_u)\to V(R)^\vee$. The junction is ensured by construction, that is, by typing; what remains to be understood is why the fabricated `Bk` has these properties.

![The junction of the three properties, read in the proof terms. The general statement `TheoremF` requires them of one and the same family $B$; in `frame_at_of`, $B$ is instantiated by the single field `DivData.Bk` (output of `trace_app.py`).](fig/schema_raccord_en.svg){width=85%}

Two other readings make the path more precise. The “page-by-page bounds” are lattice bounds stage by stage: a page is a stage $j<m$ of the chain, and `recursive_page_lattice_bound` transforms, at each stage, a lattice condition into a quotient bound. The skeleton of its proof allows one to go further. At each stage, the space of cusp forms contains a subspace $W$ which is **exactly** the common kernel of the functionals “coefficient of the jet at a CM point” (`KillQ` and `DetectQ`); and the quotient bound is proved by a classical determinant argument (product formula, Hadamard's inequality), starting from “numerically good” functionals with values in hermitian lines of bounded degree (`NumGood`). This step is **reconstructed** (level 4; synthesis, § 5.5): the Lean constants coincide with those of the proof, down to the Hadamard loss $\tfrac12\log\rho$ per vector. And the identity `key_identity5` is only a rewriting of `Data.key_identity`: after unfolding the definitions, a term appears on both sides and cancels, and the verification is done by `linear_combination`, with no named identification lemma.

Backward slicing (`trace_app.py --slice`), which traces back the provenance of a specific argument, shows the form of these functionals: the jet, at a CM point, of a section of a line bundle on a polarized abelian variety, with values in a line that is a tensor product of eigenlines of degree $\log\Omega/2$, whose degree is bounded linearly in the order of the jet (`valLine_ndeg_le`).

*Open.* The third articulation thus reduces to the **existence** of numerically good CM functionals, whose degree is related to $\tfrac12\log\Omega$ by the CM theorem (`cmArcDatumFamily_functional_bounded_linear_on_cuspForms`, 1.65 M lines, and `numGood_of_famQ`), and to the identification of the Arakelov degree with the negative of a Faltings height ⟦I⟧.

### 5.8 The construction

*Question.* Who builds the objects that satisfy all these interfaces at once?

*Node.* At the bottom of the descent, the arrows converge on `UpperTheory.Lit.nonempty_hyps_definite_side_of_closed_bound`. It dominates 35.8% of the closure and produces a structure `HypsAlt` with 46 fields: families of definite hermitian spaces with prescribed signatures, discrete series parameters, theta kernels with integer coefficients, rational periods, and a selection of realizations compatible with the division. `HypsAlt` receives Theorem S (fields `sO`, `sLp`), the Siegel masses (`hG`, `hU`), Theorem A (through the served rows, `hServ`), the covolume and the local Langlands correspondence; the 46 fields are unfolded into nine links by `goal_of_shape_of_hyps`, then `topDesWin`.

*Graph.* Each of the 46 fields is read by a projection, always in the same consumer, `goal_of_shape_of_hyps`. At the syntactic level, no field is dead; knowing whether the projected value is actually used would require a liveness analysis (§ 8).

*Junction.* The graph of applications shows how these fields reach the mechanism. `goal_of_shape_of_hyps` is pure wiring: a hypothesis `t` unfolds into a function with 53 parameters, applied to the fields of `HypsAlt`. 42 fields pass through as they are, under their own name; three are transformed; eight parameters are built from the data fields, chiefly the class of families `𝒜` and the selection `σ`. Of the 46 fields, six are **data** (`𝒜`, `σ`, a dependent selection `selJ` and three numerical constants or functions) and 40 are **certificates**, whose type is a proposition. The witness of `t`, `shape_closed_link_n_of_green`, distributes them to the linking theorems: the fields of Theorem S to the one that produces `LinkS`, the masses to the one that produces `LinkGLOBAL`, the served rows of Theorem A to the one that produces the admissible quadratic parts, and so on. One also finds there an explicit single-map condition on the realizations (`SingleMapCondition`). The full table is in `analysis/raccords.md`.

*Open.* Almost everything that remains opaque is here: the realization of the gains, the proofs of the CM transport, the reason why Ш bounds the twisted places, and the internal proofs of quasi-orthogonality (5.1 M lines) and of the covolume. This is the part of the proof that one does not understand by descending. It is massive, but its **function** is no longer mysterious: it fabricates objects that satisfy interfaces whose meaning is now known.

---

## 6. Reading frontiers

A reader does not measure exclusive volumes. They choose results that they accept provisionally, and try to understand how their conclusions suffice. This section turns that gesture into a measurement.

### 6.1 Definition

For a target $T$ and a set $B$ of admitted results, the zone to be examined is the set of vertices reached from $T$ by a path that does not cross $B$. For a Lean proof, however, one must separate **type** edges from **value** edges: admitting a theorem cuts its proof, not the definitions needed to read its statement. Write $E_{\mathrm{type}}$ and $E_{\mathrm{val}}$ for these two families of edges. The closure accessible under the frontier $B$ is that of $T$ in
$$G_B=\big(V,\;E_{\mathrm{type}}\cup\{(u,v)\in E_{\mathrm{val}}:u\notin B\}\big).$$
The other declarations keep all their edges, and a definition is never made opaque.

### 6.2 A frontier is not a sum of dominators

Write $D(b)$ for the set of vertices dominated by $b$, and $C_B$ for the set of vertices that become inaccessible from $T$ when the vertices of $B$ are **deleted**. Then
$$\bigcup_{b\in B}D(b)\;\subseteq\;C_B :$$
if every path from $T$ to $v$ passes through $b$, none survives the deletion of $B$. The inclusion may be strict. In the diamond $T\to A$, $T\to B$, $A\to D$, $B\to D$, neither A nor B dominates D, but D disappears when A and B are deleted together. **A collective abstraction can hide a volume that the individual dominated weights do not see.** The proposition concerns the deletion of vertices; the frontier $G_B$, which keeps the statements, may in principle reintroduce vertices. Write $R$ for the closure, $R_{\mathrm{del}}$ for the zone reached when $B$ is deleted, and $R_{\mathrm{cut}}$ for that of $G_B$: one always has $R_{\mathrm{del}}\subseteq R_{\mathrm{cut}}$, and the experiment measures the gap.

### 6.3 The experiment

It suffices to recompute the constants of the **type** of the admitted theorems, by traversing their statement in the DAG of expressions already extracted. The script `frontiere.py` does this, after a test on the diamond. The frontiers are nested: the automorphic core; then seven large theories; then the same plus four links of the mechanism; then the same thing with the CM formula reopened. Root: `riemannHypothesis`.

| Admitted theorems | $\lvert B\rvert$ | decl. | lines | nodes | $100\,\%-$ ∪ dom. |
|------------------------------|:--:|------:|------:|------:|----------:|
| none | 0 | 100% | 100% | 100% | 100% |
| the automorphic core | 1 | 63.0% | 58.6% | 56.6% | 63.0% |
| seven large theories¹ | 7 | 45.7% | 36.8% | 35.0% | 50.9% |
| the same + four links² | 11 | 45.6% | 36.5% | 34.8% | 50.8% |
| the same, `CM.DegSt` open | 10 | 45.6% | 36.5% | 34.8% | 50.8% |

¹ Construction, Ш, Galois, covolume, Theorem S, local Langlands, `CM.DegSt`. ² `linkG_fam_noKer`, `linkDIVt_of_rowsF`, `linkN_of_twGood_galoisPreconditions`, `thmAGauss`. Columns: share of the closure still accessible under the frontier, according to the three measures; last column: what the union of the dominated weights would leave.

![Share of the closure still accessible under nested frontiers. The black line marks what the union of the dominated weights would leave: the gap with the “declarations” bar is the collective effect of abstraction.](fig/frontieres_en.svg)

### 6.4 Three observations

**The collective effect is real.** Admitting the seven large theories hides 54.3% of the declarations, whereas the union of their dominated weights hides only 49.1%. With the virtual root of the five statements and the seven theories admitted, the exact counts are: $|R\setminus R_{\mathrm{cut}}|=797\,042$, against $720\,807$ for the union of the dominated weights. **About 76,000 declarations (exactly 76,235) serve only the set of these theories as a whole**, without belonging to any one of them in particular. The percentages are identical, up to rounding, with the root `riemannHypothesis` alone.

**Keeping the statements reintroduces almost nothing.** One finds $|R_{\mathrm{cut}}\cap B|=5$ (two theorems of $B$ are reached only through the others) and $|(R_{\mathrm{cut}}\setminus B)\setminus R_{\mathrm{del}}|=3$: the statements of the large theories speak, up to three declarations, only of objects already needed elsewhere. The difference between cutting the proofs and deleting the vertices, essential in principle, is negligible here.

**Opening a link of the mechanism changes almost nothing.** Admitting the four links of the mechanism in addition, or reopening the CM formula, shifts the shares by at most about 0.2 point. Their proofs share most of their dependencies with the rest. This is an observation of sharing, not of inactivity: a shared dependency may be indispensable (§ 8).

### 6.5 What remains: the infrastructure

The most instructive part is what **remains**. Even when all the large theories are admitted, the accessible closure still counts 45.6% of the declarations, of which about 568,000 from the project and 101,000 from the libraries (Lean, Mathlib). The mechanism proper weighs 0.3%; but the objects its statements speak of (unitary groups, Hermitian lattices, theta series, host data) and the lemmas that connect them form a massive infrastructure. Reading the proof at the level of the skeleton does not require the large theories; it requires this infrastructure, at least at the level of its definitions. **The mechanism is small; its vocabulary is not.**

This measure is a measure of dependencies, not of cognitive effort. An accessible declaration is not a declaration that must be read, and a well-designed infrastructure is read through its interfaces. But it gives an honest bound on the claim “the mechanism weighs 0.3%”: that figure says what belongs to the mechanism, not what must be mastered in order to understand it.

---

## 7. Validating a reading

A dependency is not an explanation. To say what has been understood, one needs a scale, supporting evidence, and the possibility of being refuted.

### 7.1 A reconstruction scale

| Level | Meaning | Supporting evidence |
|---|---|---|
| 1 | a dependency is identified | an explicit path in the graph |
| 2 | the statement is read | a transcription, with its hypotheses |
| 3 | the mathematical role is identified | an argued interpretation |
| 4 | the passage is reconstructed | a written deduction, with hypotheses, normalizations and errors |

External review is a separate indicator: to date, it has not taken place for any node. The scale is not a measure of understanding, and we compute no average. The level may vary along a single path; a level 4 holds only for what is actually reconstructed (an identity, for example), not for the hypotheses that must be realized in order to apply it.

For a **junction** between two statements, the graph of applications (§ 3.4) allows a finer scale: **localization** (a path is identified), **instantiation** (the actual arguments are extracted), **identification** (the objects are recognized as identical, as the same node or the same field, with an apparent compatibility of types; a separate indicator would say whether Lean has checked it, which the tool does not do), **reconstruction** (the deduction is written), **explanation** (one knows what would fail without it), **transformation** (an alternative is proved and recertified). The seven junctions studied in § 5 reach levels 2 to 4 of this scale (`analysis/raccords.md`).

Beyond reconstruction, two criteria complete these scales without creating a new one. **Explaining the constraints** means saying why a hypothesis is necessary to the mechanism, by a counterexample or a cost computation: the condition $H+F\ge0$ of the short balance, or the uniqueness of the bookkeeping certificate in the relaxed model (*Démêler la preuve*, § 10.7), are examples. **Transforming in a verified way** means modifying the formal proof and having it rechecked; experiment E22 (§ 8) is a first, modest example. A successful transformation does not by itself demonstrate a complete understanding: it only establishes that a fragment can be modified without breaking the proof.

### 7.2 The annotated skeleton

If one had to keep only a handful of statements to tell the story of the proof, it would be these.

| Node | What it says | § | Level |
|---|---|:-:|:-:|
| `zeroFreeOn_of_tiedWin_cyc` | families and upper bound on their windows, Landau's criterion ⇒ non-vanishing for $\operatorname{Re}s>\tfrac12$ | 5.2 | 4 for the deduction under these three hypotheses |
| `Comparison₂.formB` | Landau's analytic criterion on windows arbitrarily far apart | 5.2 | 4 under the growth, continuation and residue data of `PoleData` |
| `level_gm_le_on_family_scales` | chain and host compatible at each scale ⇒ $G_\psi(x)\le x^{1/2+(e_D+e_L+7)\varepsilon}$ | 5.2–5.3 | 4 under the slope and character certificates |
| `ch_balance` | $\mathrm{ASK}-\mathrm{MAIN}=\mathrm{De}$ | 5.3 | 4 (the identity) |
| `core_gm`, `gmA_eq` | the guarded sum gives `Level.Gm` after normalization, with $\delta_2\ge x^{-\varepsilon}$ and control of the parasitic terms | 5.3 | 4 for this deduction |
| `frame_at_of`, `DivData.Bk` | integrality, height and rank bear on one and the same field | 5.7 | 3 |
| `HostFactsS`, `HostRaw` | ramification of the host outside a set $S$ | 7.3 | 2 |
| `ch_top` | `gapA` ≤ error bracket | 5.4 | 3 |
| `linkCore` | fourteen interfaces ⇒ the slope balance | 5.4 | 3 |
| `each_unit_bound_statement` | eleven predicates of the record ⇒ $\mathrm{ASK}\le\mathrm{MAIN}+$ errors (E17) | 5.4 | 3 (matching and provenances); 4 for the derivation, under the averaged form of (A3) |
| `key_identity5` | archimedean size = `MAIN` + error | 5.7 | 4 (the identity) |
| `LinkG_at` | primes ≤ gains, place by place | 5.5 | 2 |
| `thmAGauss` | $v_p(D^a\Theta)\ge a\,p/(p^2-1)-O(\log a)$ | 5.5 | 3 |
| `VWin`, `LinkN` | Ш bounded; twisted places within the budget | 5.6 | 2 (the defect, congruence module: 4) |
| `LinkDIV_at` | slope of the divided lattice ≤ `MAIN` + errors | 5.7 | 2 (the pages step: 4) |
| `CM.DegSt` | $2\widehat{\deg}=\gamma+\log(2\pi/\mathrm{rd}_E)-L'/L(1,\chi)$ | 5.7 | 3 |
| `HypsAlt` | existence of the objects | 5.8 | 1 |

This table is to be read as a map of what remains to be done, not as a score: a single indispensable articulation that is not understood is enough to block the reconstruction. The three level-2 entries in the middle, `LinkG_at`, `VWin`/`LinkN` and `LinkDIV_at`, are precisely the three **open articulations**: the realization of the gains, the mechanism by which Ш bounds the twisted places, and the transport of the CM formula down to the division. The junction of three distinct applications, which Rubinstein [R2] points out as necessary to his argument by slope propagation, is by contrast ensured in Lean by construction (§ 5.7).

### 7.3 When a reading is refuted: a case study

The graph does not serve only to illustrate a reading; combined with a mathematical argument, it makes it possible to refute and correct it. Two distinct operations are involved: a mathematical counterexample refutes the transcription, then the exploration of the export identifies what had been forgotten.

*The first reading.* An earlier version of our reading transcribed `HostFactsS` as follows: outside $\{2,q\}$ and $d$, every prime is unramified in the host.

*The test.* The host must contain the field cut out by the character ψ under study. Take $\psi=(\frac\cdot5)$: its field is $\mathbb Q(\sqrt5)$, where 5 is ramified, so 5 is ramified in the host. Now the congruences $q\equiv3\pmod8$ and $d\equiv7\pmod{16}$ forbid $q=5$ and $d=5$. The transcription is therefore false, or the statement says something else.

*The return to the export.* Reprinting `HostFactsS.mk` shows a forgotten parameter: a finite set $S$ of primes, which contains 2 and $q$ but not $d$. Non-ramification is asserted only outside $S\cup\{d\}$. The reverse index leads to `hostFactsS`, which instantiates $S$ by the primes dividing $Q_Sq$, and `HostRaw.mk` requires that every odd factor of $Q_S$ be split in $\mathbb Q(\sqrt{-d})$. The prime 5 is in $S$: ramified in the host, split in $\mathbb Q(\sqrt{-d})$, absent from the sums. The statements cited are reproduced in `analysis/extraits/`.

### 7.4 Other corrections, same cycle

The same cycle (read, interpret, test, return to the statements) has corrected several other readings, which we record because they show where errors creep in:

- **a normalization**: the parameter $v$ of $\log\Omega$, first read as a free real number, is defined by $v=\mathrm{rd}_E/2$ (`Host.v`);
- **an equality that was not one**: `Count5` bounds the size of a column from both sides; it does not equate it, and only the lower bound is used;
- **a count**: one version claimed that each large theory was used by 11 to 35 declarations; the reverse index gives a single direct referent (§ 2.3);
- **a unit**: the weights are in lines of the export (expression records), not in lines of source;
- **the role of Ш**, revised twice before being read on the path `VWin` → `supplyChi` → `LinkN` → `DIVinN` (§ 5.6);
- **the change of field of the pages**, a third case study, in which the direction of the method is reversed. It is no longer the graph that refutes a reading: it is a mathematical argument that reveals a forgotten obligation and directs the exploration of the graph. Our reconstruction of the pages step by a determinant (synthesis, § 5.5) assumed functionals with values in the base field. Now a form with values in an extension can detect all rational vectors without its extension being injective: $x+\sqrt2\,y$ on $\mathbb Q^2$. Reading `NumGood` confirmed that the values live in arbitrary extensions. It also led to the lemma that repairs the defect, `FreeQuotientRank.kerCore_holds` (19,621 lines of its own), which passes to a common field by normal closure and Galois descent, starting from the stability of `NumGood` under embedding. The reconstruction is now stated over this common field.
- **the role of `NoRel`**, a second complete case study. First reading: Behrend's density and the window property, proved by `dropping_proposition_holds`, serve the gains, since the reverse index places them on the path `field_lemmas_except_seven` → `linkG_fam_noKer`. Test: one follows the projections in the two consumers of the package; they extract from it only two other clauses, and the Behrend clause is never read. Correction: the useful property is carried by a field of the host, `Host.second_set_no_relation`, and serves, through clusters of at most two thick letters, the Galois-side link `LinkN`, not `LinkG` (notebook, E12 → E13). This correction motivated the systematic analysis of inert clauses (§ 8).
- **a hypothesis carried but not read, then a normalization**, when comparing the archive with Banks's article [Bk]. Question: why does the pair $(q,d)$ depend on the scale? First reading: Theorem B at $q$ and $d$ receives a hypothesis whose first clause rests on the vanishing of a cyclotomic invariant, which only the size of $q$ and $d$ ensures; we had made it the core of the answer (notebook, E40). Test: in the term of `theoremB_of_admitted`, this hypothesis has a single occurrence, which extracts its second clause; the first is not read. The constraint lies elsewhere, in the statement of the local Theorem A: a term $r\,b/l$ that must fit under $m\,b$ (E42, E43). The correction itself contained an error: it compared a loss per unit of rank with a total loss, and concluded that there was a gap in the coefficient, which disappears once both are normalized the same way (E43).

None of these errors would have been detected by the coherence of the narrative alone. All were detected by a return to the exact statement.

---

## 8. Dead, carried, replaceable branches

A seventeen-million-line proof produced with AI has no reason to be economical. But “not exploited” has three meanings, which are not verified in the same way.

![Three meanings of “not exploited”, and what must be established to pass from one to another.](fig/branches_en.svg){width=62%}

**Branches never reached.** Part of the project is not in the closure. Lipponen [Li] counts 146,437 modules of the project used out of 175,187: about 16% of the source modules do not serve the statements of `Main`. This count concerns modules; at the level of declarations, the export contains only the constants used, and only four of them are outside every closure (§ 4.1). The “literature” scaffolding of § 5.1 is among them. These are dead branches in the strict sense, for this artifact and these targets; removing them from the source would still require checking the imports, the compilation and the metaprograms.

**Branches reached but only carried.** A declaration may be in the closure because a statement mentions it, without its content being used. Rubinstein [R2, III.13] lists 195 declarations and points out structure fields that no projection seems to read, as well as a field of type `True`; jae-63 [B] notes that 191 `*_of_literature` theorems out of 195 never use their package of hypotheses (on the namespace `UpperTheory.LiteratureTheorems`, we count 4 declarations out of 259 that read a field of it: the populations differ); [G] finds ten definitions with body `True`, nine of them in the supply of `HypsAlt`. Our own test is more cautious: each of the 46 fields of `HypsAlt` is read by a projection (§ 5.8). A projection being read is nevertheless not enough; one must know whether the projected value is used. We have carried out this analysis for conjunctive conclusions. For each theorem of the project whose conclusion is a conjunction (after the quantifiers), `inertes.py` follows, in all its referents, the projections actually applied. It handles eliminators, β-redexes and transmission to the parameters of the theorems called, over at most eight levels. The analysis is meant to be conservative: every use that is not followed (function not analysed, budget of eight levels exhausted, unknown case) counts as a read. This is a design property, not a theorem, and it was false in two cases: a theorem passed as a functional argument to an eliminator (`And.elim f h`), or an eliminator applied to more arguments than expected, lost its trace. The defect was found while preparing the transformation described below (notebook, E22) and corrected; the figures above are those of the corrected tool, which removes 18 cases on the original and 13 on the compact edition of the short proof. The script has not been independently audited. Nine candidates remain unresolved. Out of 89,056 candidates, **5,729 theorems (6.43%) deliver at least one conclusion that nobody reads**; these theorems total 19,107 components, of which 8,525 are inert (a proportion of 44.6%, specific to these theorems alone, not a global rate), and 707 are entirely inert. The heaviest case, `member_exists_baseLattice_alt` (48.8 M dominated lines), never has its clause `ExBL` read. The Behrend density package (`field_lemmas_except_seven`) is proved, then destructured by its two consumers, which project only other clauses from it. The theorems that serve only an inert component weigh at least 1.45 M lines, that is, 0.14% of the export. This is a lower bound, because these proofs often go through shared sub-packages, and it is an attributed volume, not a gain obtained after a recertified transformation. The 48.8 M lines dominated by `member_exists_baseLattice_alt` are not the weight of its clause `ExBL`.

**An empty geometry.** Nielsen noted real anomalies: a predicate `anyGeometry` defined by `fun _ _ _ => True`, a degenerate geometric model one of whose maps is zero, identifications of lattices by `rfl`, and a “height” defined by the quantity to which it is compared. The thirteen objects reported (Zeng's list [Z]) are all in the closure. Two criteria, computed on the export, make their status precise.

- **The projections.** The predicate Γ is stored in a field `geo`, filled by `trivial`, then lifted and copied. Its only two readers serve to rebuild the structure; the only consumer of content reads only the other field.
- **The data frontier.** One goes upward from the thirteen objects, crossing only definitions. One reaches 21 definitions, all internal or propositionally valued, and 52 theorems. All the outputs are propositions (`∃`, `Nonempty`), except Γ, which is carried without being read. A consumer accesses the witness of an `∃` only by elimination into a proposition or by `Classical.choose`, which is opaque: in both cases, it knows only its stated properties. These say only that the witness copies the row data. The data frontier is a syntactic result, not a non-interference theorem.

The height is an explicit expression, and the useful bound (`hExpl6_lower`) eliminates its only geometric term. For the central inequalities, we computed exactly this: the closure of `divClausesR_of` contains none of the thirteen objects examined (`revindex.py path`, according to our extraction conventions), which confirms [Z]. This is an absence of syntactic dependency, not a general semantic independence; the reservations about classical choice and dependent types remain. The whole weighs 0.02% of the lines. These objects are **carried** branches (Γ, a field never read) or **empty** ones (an existence witness without content), not flaws; here “dead” is reserved for what is outside the closure. Replacing these objects by a minimal structure and recertifying remains an experiment to be done. A shared dependency may moreover be indispensable: that opening `CM.DegSt` barely changes the accessible closure (§ 6.4) reflects a sharing of dependencies, not an inactivity.

**Branches used but replaceable.** This is the strong sense of the **short-circuit**: realizing the same interface by a shorter or clearer path. Several candidates are proposed in the literature:

- the replacement of Landau in windows by an oscillation theorem of Kaczorowski–Pintz [H];
- a variant of Behrend **in fixed dimension** [R2, III.3], which suffices if the clients of `hostThickExists` require only a density of type $x^{-\varepsilon}$;
- a proof of the mean slope inequality by **slope propagation** [R2, proposition M4], distinct from the Lean path `TheoremF`, which rereads the role of Theorem S as a control of the rank of the images;
- hypotheses that are used only summed or on average [R2, H2, H7].

None of these candidates is a short-circuit as long as it has not been substituted into the formal proof and recertified: one must check the exact types and all the consumers, exclude any circularity, and measure the closure actually replaced. These indications suggest detours; only a recertified substitution would establish it.

**A recertified substitution exists.** On 25/11/2026, L. Sernau published a complete rewrite [Se], proving the same five statements, textually identical, and verified by several kernels [Su2, R3]. We ran the export of its readable edition (574 MB, fingerprint matching the published one) through our tools: 17 s of extraction, one minute for the closure and the dominators.

- **The size.** The closure of `riemannHypothesis` counts 216,559 declarations, against 1,468,390, that is, 6.8 times fewer; that of the five statements, 216,567 against 1,468,414. It has 80.7 M expression records against 1,065 M; this ratio of 13 is indicative, since the compact edition, whose source is four times shorter, has 93.3 M.
- **The names.** No declaration of the original project survives under its full name, apart from the statements.
- **The concepts.** They are searched for by the last component of the name. The names of everything our checks designated as inert, carried or empty are not found there: `anyGeometry`, the degenerate model, the Behrend package, `ExBL`, `hExpl6`. Nor are those of `LPprime`, of Theorem B of the arcs (Wach modules) and of `divClausesR_of`. The short route may replace or internalize the corresponding properties: an absence of name is not an absence of concept. Siegel–Weil, Selmer and the Galois representations remain; the selection of the sparse places there uses directly Mathlib's Behrend construction (`Behrend.map`), which the original proof also used.
- **The inert clauses.** The same analysis (corrected `inertes.py`, 769 s, with the “project” filter `New.*`) finds 106 theorems concerned out of 2,354 candidates (4.50%, against 6.43%) and 165 inert components, against 8,525: the absolute number drops by a factor of 52, the frequency much less. The measured inertness does not explain the global compression.
- **The structure.** The spine is readable: `New.grh` → `star_inequality` (the main inequality $m\cdot\mathrm{rem}\le fa\log^5b$, 72% of the declarations) → `integral_forms_long` (a lower bound on the logarithm of the Gram determinant increased by twice the integrality cost, 45%) → bounds on Selmer denominators → construction of Galois representations (19%).

The word “index” invites a misleading comparison here. In Sernau's proof, `IndexLe` measures what the combinations that make the forms integral for all admitted twists cost, prime by prime. In the original proof, `IndefSide.boundsMu` starts from an upper bound on the covolume of each module and uses the gluing corrections to bound the slope of the dual. One can follow each quantity up to its use. To pass from one proof to the other, one would still have to identify the lattices, their metrics and the directions that Sernau must add when the family is of incomplete rank. The case of two rational lattices of the same rank allows the computation to be done by hand. [Synthesis, workshop 5](synthese_en.html#workshop-5.-the-comparison-in-a-lattice).

**A local transformation, recompiled.** On the compact edition, compiled locally (2 h 15, 6.6 GB, standard axioms), we removed from the short Theorem B (`Data.enough_forms`) its two positivity clauses, which its sole consumer ignores. The project recompiles (5 min), which has every declaration checked by the Lean kernel; the axioms are unchanged and the statement files identical. This is not a recertification in the sense of [Su2, R3]: no independent kernel has replayed the modified proof, and the official comparator, which requires 64 GB, has not been run. The net gain is zero according to the dependency analysis of the original export (no new export was produced), because the removed proofs are used elsewhere. This is the textbook case of the distinction between inert clause and dead proof: an inert clause shortens the proof only if its proof is not shared (notebook, E22).

A rewrite establishes that one can do without an ingredient, not that this ingredient was empty in the original: Theorem B of the arcs is replaced there by other arguments, and its disappearance says nothing about its role in the original route. Searching for the short-circuits of this route and understanding what they reveal is the subject of a separate work, in preparation.

---

## 9. Discussion

### 9.1 What the graph cannot decide

A dependency graph “cannot decide” the validity of an argument [G]; nor does it decide its meaning. Our measurements have three structural limits. The graph **over-approximates** usage, since every constant cited in a proof term counts. The measurement in **lines** depends on the serialization order. And three steps remain **human**: the choice of the interface predicates, the grouping into components, the translation. What can be guaranteed is the separation: each claim of this article is either a reproducible computation on the export, or a cited reading of a statement, or an interpretation marked ⟦I⟧.

Negative conclusions call for particular care. “X is not used” is an assertion about this artifact, this extraction convention and these roots; it says nothing about a logical necessity, nor about any other formalization of the same mathematics.

### 9.2 Towards an inference graph

A dependency graph does not encode a conjunction. A theorem that requires A, B and C at once is better represented by an inference node with three inputs, which is the case of `linkCore` with its fourteen interfaces. The parameters must still be kept: independent proofs of $\exists x\,P(x)$ and of $\exists x\,Q(x)$ do not give $\exists x\,(P(x)\land Q(x))$. Such a graph would bring out one of the real difficulties of the proof, which is to satisfy **simultaneously**, on the same objects, almost contradictory requirements. This is precisely what `HypsAlt` does, and it is why the construction cannot be replaced by an inventory of local analogies.

**Cutting, joining, transforming.** The method now has three phases. **Cutting**: dominators, interfaces and frontiers delimit the components and measure their weight. **Joining**: the graph of applications follows the objects through the proof terms, and establishes or refutes the identity of what several statements assume. **Transforming**: looking for shorter or clearer proofs of the same interfaces, which is the object of the work on short-circuits (§ 8). The second phase was the least well equipped; it was enough to settle two junctions that the reading of the statements left open, that of the three maps and that of the average over the columns.

### 9.3 Related work

Several works appeared in the days following the announcement; the descriptions below repeat what each says of itself, consulted on 24/11/2026.

**Verifications of the artifact.** Sutherland [Su] publishes the export and its replays by several kernels. Rubinstein [R] and Lipponen [Li] recompile the archive and audit its axioms and dependencies. These works certify; they do not seek to explain.

**Mathematical reconstructions.** Version 2 of Rubinstein's text [R2] (265 pages, written with several AI models) explains the proof in the case of ζ by **re-proving** implications: the main inequality follows from hypotheses H0–H11, the global application requires H12, and the construction of data simultaneously satisfying these contracts is not reconstructed. Slijepčević [S] gives a complete sketch, compared with the source; Adriazola [Ad] works back from `riemannHypothesis` and rewrites each mechanism in ordinary mathematics; his version of 27/11/2026 (73 pages, case of ζ) proves the analytic reduction and states a conditional theorem, under twenty-two hypotheses that he calls *landmines* and that he says he has not yet matched to the Lean declarations (§ 9.5). These texts are more complete than ours on the content; they follow the deductive order or that of the source code.

**Analyses of the graph.** The “blueprint” of jae-63 [B] indexes the source and draws the declarations at depth at most 4 from the statement. The repository of sounkou-bioinfo [G] reads the export with a tool in C, as we do, to test a vacuity objection: only 85 declarations depend on the four incriminated witnesses. These analyses measure and locate; they do not translate the interfaces.

**Since 24/11.** The readings have multiplied.

- **Expositions.** The exercise workbook directed by Nelson [Ne] presents the proof in sheets; it follows Sernau's rewrite, and a frozen snapshot follows the original route, citing its declarations [Ne0]. The manuscript of [M] is another exposition of the rewrite. Banks's article [Bk] presents its organization and proves in full the analytic reduction, the remainder identity and the main inequality; we have compared it with the archive (notebook, E38 to E50).
- **An objection and its counter-assessment.** Nielsen objected that the geometry of the proof is empty; Zeng [Z] showed, by the dependency graph, that the central inequalities do not depend on it (§ 8).
- **A short proof.** Sernau published a rewrite [Se], verified by Sutherland [Su2] and Rubinstein [R3].

The passage from validity to understanding is now a collective work. It proceeds by partial readings, of which this is one, and by rewrites.

**Our position.** This article starts from the graph computed on the export, like [G], but seeks, like [S] and [Ad], the mathematical meaning, restricting itself to the interfaces between components. What it contributes of its own lies in the six contributions of § 1. We do not claim the novelty of the method in general: a comparison with the literature on the reconstruction and explainability of formal proofs, and on their compression, remains to be done.

### 9.4 Three readings of one proof

There are now three ways of holding this proof. The first is the artifact: seventeen million lines that Lean certifies. The second is its structure: fourteen interfaces in `linkCore`, a few large components, a dominator tree, frontiers. The third is a narrative: a Stepanov multiplicity turned into divisibility, layers stacked by theta lifts, a slope capped by exact sizes, a main term that cancels, a balance that gives ½. Passing from the first to the second is a computation; this article has done it. Passing from the second to the third is a reading; the synthesis has attempted it.

This passage is not one-way. Each reading is confronted with the statements and with counterexamples, and the structure is reinterpreted when a reading falls (§ 7.3). The last step of the figure below is an objective: no external review has yet taken place. The narrative does not replace the conditions on which the validity of the mechanism depends, and three articulations remain to be understood. But the method already says where they are, what they weigh, and what would have to be read to get across them.

![An iterative reconstruction. Locating the interfaces is a computation; grouping, translating and interpreting them are semantic operations.](fig/reconstruction_iterative_en.svg){width=60%}

### 9.5 Matching a conditional reconstruction to the export

Adriazola's reconstruction [Ad] and the reading by the graph have complementary strengths. The former proves, under hypotheses, the content of the construction stage that we do not reach; the latter can say whether a statement appears in the artifact, in what form, and who consumes it. Its author himself sets the condition: an admitted hypothesis inherits Lean's check as soon as it has been **matched** to a declaration, which requires that the Lean statement say what the text says and that the objects be the same. This is a junction in the sense of § 7.1, and the tools of § 3.4 apply to it. Three outcomes are possible for each hypothesis:

1. **matched**: equivalent statement, objects identified (“identification” level of the scale of junctions);
2. **discrepancy**: the difference is documented, and one knows which of the two formulations to correct;
3. **absent**: the statement does not exist in the export, and the hypothesis remains to be proved.

The table below is a starting point, not a result (it follows a complete reading of [Ad]). All rows have been confronted statement against statement, except the four budget and existence statements (29/11/2026: notebook, E23 to E29); the state of each is indicated. Elsewhere, the declarations indicated are **candidates**, located by their role in our readings.

| Hypothesis of [Ad] | Content | Candidate declarations | State |
|---|---|---|---|
| 17.3, theorem 17.10 | bound on the defect at the first two generators by lengths of Ш, the class number and size terms; bound on the total defect per stage | `TwistedPlaces.GeneratorPrimeEtaBound`, `etaAt_le_g`, `etaLoc_le_rhs_alt`; `etaSum_le`, `vvTerm`, `gset` | **matched** (notebook, E28): $\eta_{j,l}\le\log l\cdot d_j^0(Cx^C\eta_{\rm sz}+2/l^2+VV_r+v_{hE})$, term by term; `etaSum` $=H_j$, `vvTerm` $=V_l$. Lean sums `vvTerm` over all primes and replaces his $R_j^{\rm tw}$ by a table by classes of primes |
| 17.9, corollary 17.19 | $V_{g_0}+V_{g_1}$ and the defect outside the generators within the per-stage budget | `VVle`, `VWin` (all finite lengths, sum over any finite set of primes); table `lamB` and clauses of `AdmT`; `LinkN_at`, `DIVinN_at` | first half **matched** by a stronger statement; second half of a different form (E28); the corollary is `DIVinN_at` |
| 8.3 | integrality of the renormalized theta kernel in formal group coordinates | `normalisedFamily_standardBases_integrality` (which concludes `ThetaExpansionAllPlaces`); local form `Loc.B0`, in `Loc.AdmB` | **matched** (notebook, E23): same statement, same objects (ideal prime to $2d$, $\delta^{12}=\Delta$, sign $-1$), proved theorem, on the path of `allChi` through `hServ`. The frame factors belong to 11.3 |
| 10.1, 11.3 | from jet coefficients to lattices of integral forms, on a common local model | `FormalGroupSystem.adm7` (10.1) and the group `adm2`–`adm7` of `FormalGroupSystem.admitted`; for the real chain: `admissible_at_each_site`, under `AdmAtEnt2`, proved by `inert_theta_admissibility_of_complex_multiplication` | **matched in their form, producer identified** (notebook, E25 and E26): theorem on the path of `allChi` through `servH_row`; content not read (about 2 M lines) |
| 10.3, lemma 10.4 | transport of a Hecke operator through a lift | `KernelCommutationUpToUnits` | **matched** (E25): same relation, same elementary symmetric polynomials in $t_r+1$ variables; proved |
| 12.3, and proposition 12.4 | local Hecke non-degeneracy with parts $\kappa_v$; bound on the index of the source | `SelectionLemmas.Conclusion1`, proved by `theta_kernel_expansion` from `LPprime` (elementary step: `RestJ`); real instance `LemmaVVolumeGeneral`, whence the first two clauses of `admG1` | **matched** (notebook, E23 and E24): same statements and same constants, $p^{\tau+\beta S}M\subseteq P+\operatorname{span}C_\beta$ with $\lvert C_\beta\rvert\le d\,m^{\beta+1}e_{\beta+1}(\kappa)$, then length $\le e(d\tau+2S\sigma d)$; `NP` is his source $\Lambda$, `yProd` his $y_C^m$ |
| 10.5 (proved in his text), corollary 9.2 | divisibility of the chain on the source | `LowTermBound` (abstract), `UAt` (real twisted chain), `Pend.LowAt`; theorem `prv_and_kernel_commutation_up_to_units_of_rests` | **matched** (E25), on the path of `allChi` through the served rows. On the `LinkG` branch, the corresponding clause of `admG1` is satisfied by a zero chain (`zeroCh`, `vKge_zero`): it is carried there, not exploited |
| (theorem 9.1, proved in his text) | truncated gain $g_A$ | `ThmAGauss`, `topTerm`, `capL`, `Fnum`, `split_bound_eleven_one` | **matched in its form** (E23): same threshold (`capL` $=C_s$); Lean adds a flow term and subtracts $\gamma\,\mathrm{Wcap}$ |
| 10.6 | inclusions at the two ends of the chain | source: `G.NP` (E24); target, chain side: `TwU.CmpLite` (E26) | **partly**; the author points out that no declaration corresponds exactly |
| 13.1 | the period map is integral, of bounded height | `DivData.OneMapIntoCC` and the clause `htMap … ≤ h` of `LatGeom`; clauses of `LinkDIV_at` | **matched in its form** (E26); producer not traced back |
| (theorem 13.4, proved in his text) | mean slope inequality for a family | `Formalism.HN.TheoremF`, `Lnk.Frame_at` | **matched** hypothesis by hypothesis (E26); his remainder is stronger than Lean's |
| 14.5 | Gram bounds for the Bessel periods | `LinkS_at` (conclusion of Theorem S), `InputSG` | **matched** (E26): same three bounds, same normalization by $D^*$, same $\sigma=x^{-C_H}$; on the path of `allChi` |
| 14.2, lemma 14.4 | Bessel columns representing the period maps; restriction by isometries | `BesselId` (clause of `LinkDIV_at`); `Lnk.MatReal_at`, `frame_at_of` | **matched** (E27): `Bu u φ F = a · besS u (U φ) (V F)`, $a\ne0$, a common identification of the target |
| 15.1, theorem 15.2 | height of the period map and slope of the target | seventh and ninth clauses of `LinkDIV_at` (bound (3.5), variation of $h_u+A\log T_u$); producer `linkDIVt_of_rowsF` | consequence **matched** (E27); the hypothesis itself (norms of the kernels, frame factors) not confronted; producer not read |
| theorem 16.5 (proved in his text) | finite correction per stage | eighth clause of `LinkDIV_at` | **matched** (E27): $\lvert E_{uj}-A\log(g_0g_1)\rvert\le C\,B_0$ |
| 15.3, proposition 15.4 | mass formula; first auxiliary $T_u$ | `SiegelMassRatioCM`, theorem `massRatio_all_unramified_cmFields`; `Lnk.Count_at`, `count_at_of` | **matched** (E27): same ratio of masses, with $c=1$; `IsCMUnram` imposes no condition at 2, which settles the point left open by the author; same two-sided bounds on $\log T_u$ |
| 15.5, proposition 15.6 | base lattice; lower bound on its slope | `Lnk.SlopesM_at`, `slopesMF_of_count` | consequence **matched** (E27), same error $N_TaL(1+m/k)$; the description of the lattice by invariants not confronted |
| 17.16, proposition 17.17, 17.18 | Hermitian frame of the Hecke lattices; the discriminant of the projected lattice is the defect plus a multiple of the rank; it enters the slope of the target | `BlockDat.etaW` (local length of `Tl` by `cutZ`); `DefFam.jw_le`; `Indef.IndefSide.boundsMu` | **located and matched in their form** (notebook, E29): `jw ≤ etaJW + dZ·(…)`, then $\mu(R^\vee)\le\mathrm{meanLog}\,\kappa+\sum l_3+\dots+\sum_jE_2(j)$ where $E_2$ is the weighted sum of the twisted indices divided by the rank. Lattices and form not unfolded |
| 17.2, 17.5 | pruning of the Hecke lattices; Hecke–Galois comparisons at the other primes | `restRowsFiniteGroupCard`; hypotheses of `PairedCharacterConditionAlt`, `NLink.Hypotheses₂` | candidates, not compared |
| (16.4), (16.5), definitions | exponents of the finite correction, including the flow program on the orbit | `EatC`, `EatI`, `EatX`, `EatT` (cited by the author), `lpF`, `LemmaFe` | transcribed from the source by the author; an orbit term not yet stated in his text |
| 18.3 | one and the same family at each point of each window | `nonempty_hyps_definite_side_of_closed_bound`, `HypsAlt`, `GChi` | **discrepancy**: one shift per point in his text, all the shifts in the source |
| (§ 7, node discrepancy) | $c_h\ge755$ to coincide with the source | the standard record cited by the author ($T_O=\lceil x^{377}\rceil$, $4T_O^2+2t_r\le h_0$) | **discrepancy** corrected by the author |

Proposition 3.1 of [Ad] (the balance of the seven inequalities) is not a hypothesis: it is proved in his text, and its analogue is `each_unit_bound_statement` (§ 5.4; technical appendix, T.5). The two derivations have the same certificate.

**Balance as of 29/11/2026** (notebook, E23 to E28). Of the twenty-two hypotheses of [Ad], seven are matched (8.3, 10.3, 12.3, 14.2, 14.5, 15.3, 17.3), three are matched in their form with a producer identified or located (10.1, 11.3, 13.1), two partly (10.6, 17.9), two only through their consequence (15.1 through theorem 15.2, 15.5 through proposition 15.6), two have candidates not compared (17.2, 17.5), and four are budget or existence statements, not confronted (6.1, 12.6, 13.5, 18.3). Hypotheses 17.16 and 17.18 (the Hermitian frame of the Hecke lattices, the entry of the discriminant into the slope of the target) join the “matched form” group, which therefore counts five hypotheses. Eleven of his theorems have a proved analogue in the export: 3.1, 9.1, 10.4, 10.5, 12.4, 13.4, 15.4, 15.6, 16.5, 17.10, 17.17. **No confronted hypothesis is absent from the export.** In one case the matching settles a question that the author left open: the mass formula is certified without condition at the prime 2 (`IsCMUnram` contains none). No confronted hypothesis turned out to be absent.

**When the reconstruction asserts more than the export.** Matching has a precise meaning: it transfers Lean's certification to the statement of the reconstruction, not to its proof, and only to the extent that the statements coincide. Two cases show the limit. Theorem 13.4 of [Ad] concludes with a remainder $4\min\{U,H\}$, without a term $\log\lvert\mathcal W\rvert$; `TheoremF` concludes with $4u\log(1+H/u)+\log\lvert\mathcal W\rvert$, which is weaker as soon as $H\ge(e-1)u$. His proposition 12.4 bounds the index by $d_u\tau_p+d_MJ$; `Conclusion1`, applied to the ramified sublattice, gives $d_M(\tau+\mathrm{io})$. In both cases the statement of the reconstruction is stronger: it is not certified, and its proof must be reread for its own sake. The “discrepancy” outcome from the beginning of this section therefore has two meanings, which must be distinguished: the export contains a different statement (the nodes, the shift), or a weaker statement.

A third lesson bears on § 8. The divisibility clause of `admG1` is satisfied, on the branch of the gains, by a zero chain (`zeroCh`, `vKge_zero`), because the conclusion of `linkG_at_core` does not depend on the chain. A matching that had stopped at the statement of `LatticeGrowthBound` would have taken this clause for the composition theorem; it is by tracing back to its producer that one finds the real one (`LowTermBound`, `UAt`), on another branch. **Matching a statement is not enough: one must follow the instance.**

A fourth concerns negative conclusions. Hypotheses 17.16 and 17.18 were first declared “not located”, after a search by name for “discriminant” and “congruence” (notebook, E28). This was false: in the export, the local index is called `jw` and the defect `etaW`. By tracing the consumers back from an already matched statement (`DIVinN_at` → `InEta` → `jw_le` → `boundsMu`), one finds them in four steps (E29). This is the rule of § 5.1 applied to matching: **an absence is not established by a textual search, even on the export; it is established by following the graph.**

This program is of methodological interest, beyond this case. A reconstruction in ordinary language and a formal proof do not validate each other globally; they are joined statement by statement, and each junction has a status. The discrepancies are as instructive as the matchings: that of the nodes was found by the author by confronting his chain with a record of the source, and it would have made false, as stated, the identification of his objects with those of Lean.

---

## Appendix. Reproducibility

**The data.** The export `solution.ndjson.zst` published by Sutherland [Su] (7.7 GB, 62 GB decompressed) was read as a stream on 21/11/2026, without being decompressed to disk. We did not keep a hash of it, and we do not substitute for it that of a later version. The extraction pass is launched by `zstd -dc --long=30 solution.ndjson.zst | tools/deps OUT` (about 13 GB of output, a few hours on a laptop); everything else is computed on `OUT`. The SHA-256 hash of `challenge.ndjson.zst` (the statements) begins with `c24ef99d`, and that of the published dominator tree (`decl_domtree.tsv.gz`) with `3f73fa59`. What we describe is the proof contained in this export, replayed by three kernels. Its link with the `.lean` files rests on Sutherland's export chain, and no independent, sandboxed re-export has yet confirmed its hash. The export of the readable edition of the short proof (`readable-solution.ndjson.zst`, [Su2]) was verified as a stream: the SHA-256 hash of the decompressed stream begins with `baf221c8`, like the published one.

**The SHA-256 hashes.** “Verified” means recomputed by us on the file read; “published” means taken from Sutherland's list, without recomputation on our part.

| Artifact | SHA-256 | Status |
|---|---|---|
| `solution.ndjson.zst` (original proof, read as a stream on 21/11) | `61a8938ad5f5e57397c1c0e3b954916af546d9004ade01c3555744a681b05381` | published; **ours was not kept** |
| `solution.ndjson` (decompressed) | `5ea74b912147c5c93cc2b6d70cc727cf908df2f62ac6a20480a3fa02f6be244e` | published |
| `challenge.ndjson.zst` (statements, original) | `c24ef99dab3556a52c7fb886e03cf22a242f3b96f82ae4cc40539e5d2f678ac6` | verified, identical to the published one |
| `challenge.ndjson` (decompressed) | `bd484ac9886a96f26b1d9a7a59ebd45b7a70d102c015d4f31f9302bbdd6ab2b9` | published |
| `decl_domtree.tsv.gz` (dominator tree, our output) | `3f73fa5917627b00baa809b46fb59f6db4d3582b0366936d376b5fa11768ecaf` | verified |
| `readable-solution.ndjson.zst` (Sernau, readable) | `7e99e474ecb7351f8ae2dbca76acab33eb5bfe5e626af34a4f298306762ac09d` | verified; decompressed stream `baf221c81749bf4bcbd6cd56238adfb4e8e780c38ef92d6a7ab458d57df36fc1`, identical to the published one |
| `compact-solution.ndjson.zst` (Sernau, compact) | `d558294b0c2c659b76118cc8af8aa24c42464a22e1c0180440fa46997a4518c3` | verified; decompressed stream `ab7b4223b9bd748a1aa68bdb63afb6d6264121fc834aadba7ba3d3796c32115b`, identical to the published one |
| `challenge.ndjson.zst` (Sernau) | `ddc9f046c1f4f60954fad7e903075016488385fdccd3f571495a6250b7a15a05` | verified; decompressed stream `20eb99a04b40f6afe1b44931e7ee82b15208542517dc588ace9634acffc41694`, identical to the published one |
| `rh-check-outils-v1.2-2026-11-27.tar.gz` (our snapshot) | `7573002fbb88efd5bf23e254c50ba91535b4767f01bacb4724af044c1daf21ff` | verified; file-by-file manifest attached |

**The computations.** The following table indicates, for each result, the script and the input files.

| Result | Script | Inputs and outputs |
|---|---|---|
| graph, closures, dominators | `deps.c`, `analyse_export.py` | `OUT`, `decl_domtree.tsv.gz` |
| reverse index, referrers (§ 2.3) | `revindex.py` | `analysis/points_entree.txt` |
| reprinted statements | `show.py` | `analysis/extraits/` |
| interfaces (§§ 3.3, 5.4) | `interfaces.py`, `organes.py` | `analysis/interfaces.tsv`, `organes.tsv` |
| three weightings, mechanism (§ 4) | `poids.py`, `fig_poids.py` | `composantes.txt`, `mecanisme.txt`, `poids_*.csv` |
| frontiers (§ 6) | `frontiere.py`, `fig_frontieres.py` | `frontieres.txt`, `frontieres_resultats*.txt` |
| real diagrams (§§ 2.3, 3, 5.7) | `fig_schemas.py` | `decl_spine.txt`, `interfaces.tsv`, `points_entree.txt` |
| instantiated applications (§§ 3.4, 5) | `trace_app.py`, `lexpr.py` | `analysis/raccords.md` |
| inert clauses (§ 8) | `inertes.py` | `analysis/inertes.tsv` (22 h on a 16 GB M1) |
| Nielsen's objects, frontier in data (§ 8) | `occ.py`, `frontiere_donnees.py`, `poids.py` | `analysis/nielsen_objets.txt`, `raccords.md` (E16) |
| short proof (§ 8) | `deps.c`, `analyse_export.py`, `query.py` | `export_short/out_read`, `raccords.md` (E18) |

The descent example of § 5.3 shows the use of `show.py`, `query.py` and `revindex.py`.

**Snapshot and tests.** The scripts, lists and results cited in this version are frozen in `analysis/instantanes/rh-check-outils-v1.2-2026-11-27.tar.gz` (deterministic archive, SHA-256 hash beginning with `7573002f`, file-by-file manifest). The archives `v1.0-2026-11-25` and `v1.1-2026-11-26` were regenerated in the course of the updates and must not be taken for the state of their date; `tools/tests.py` checks that they work without the export, in particular by recomputing the published weights from the dominator tree. The `analysis/` folder also contains the hashes of the analysed files (`checksums.sha256`).

**History of corrections.** 1.6.1 (30/11/2026): technical appendix, T.9 added (twenty-one declaration names removed from the synthesis when it was lightened); reference to the workshop of the synthesis renumbered (formerly workshop 6, now workshop 5); the reference [Syn] designates version 5.6. 1.3 (26/11/2026): published version. 1.3.1 (27/11/2026): E22 described as a **recompiled** transformation (not recertified by an independent kernel), closure gain presented as a forecast; conservative character of `inertes.py` described as a design objective, false positives corrected; complete SHA-256 hashes of the artifacts; criteria “explain the constraints” and “transform in a verified way” in § 7.1.

The working revision of 28/11/2026 clarifies the common choice of the host, the role of the density of the thick places and the localization of Landau (§§ 5.2–5.3). The comparison of the covolumes appears in § 8.

1.6.2 (19/12/2026, working revision): comparison with Banks's article [Bk] (notebook, E38 to E50): § 7.4, a hypothesis carried but not read and a normalization error; § 9.3, mention of [Bk]; Appendix T.2, the six classes of primes and the size of the pair.

1.6 (29/11/2026): § 9.5, matching of the archimedean sizes and of Ш (notebook, E27 to E29): the mass formula certified without condition at 2; the division link as carrier of 13.1, 14.2, 15.2, 16.5; the bound on the defect at the first two generators; the entry of the defect into the slope of the target, first said to be not located after a search by name, then found by tracing back the consumers.

1.5 (29/11/2026): § 9.5, matching of the hypotheses of [Ad] on the inert primes and on the slopes (notebook, E23 to E26); balance over the twenty-two hypotheses; two cases where the reconstruction asserts more than the export; the clause carried by a zero chain.

1.4 (28/11/2026, working revision): the technical appendix receives, without change of substance, the readings of the export that synthesis 4.5 no longer keeps (T.1 to T.8); § 5.5, cross-check with Adriazola's reconstruction; § 5.6, the two primes where Ш intervenes are the primes of level $g_0,g_1$ of the host, reread on the export; § 9.5, program of matching the hypotheses of [Ad] to the declarations; first matchings: 8.3, 12.3, proposition 12.4, 10.3, 10.5, and the form of 10.1 and 11.3 (29/11/2026, E23 to E25); the divisibility clause of `admG1` is carried by a zero chain on the `LinkG` branch.

## Technical appendix. Readings of the export transferred from the synthesis

*This appendix receives, with no change of substance, the passages of the synthesis (version 4.4.1) that cite the Lean declarations: synthesis 4.5 keeps only their mathematical content and refers here. Unless stated otherwise, the references “§ n”, “workshop n” and “part I” here designate the paragraphs of the [synthesis](synthese_en.html), in its unchanged numbering; “notebook” designates `analysis/raccords.md`. The statuses (read on the export, reconstructed, ⟦I⟧) are those of the synthesis.*

### T.1 The chain of gains: admissibility, flow, rank at precision, assembly, counting (synthesis, § 3.5)

**The chain of gains, read on the export.** The gain required by `LinkG_at` combines five elements, which are read separately.

*Admissibility.* The first ingredient is Theorem A of the original route, denoted here $A_{\rm orig}$ to distinguish it from Theorems A, B, C of Sernau's rewrite. In the form of a uniform bound (its conclusion with a constant loss of 1, `SplitConstantsUniformBound 11 1`), it makes the “served” rows of the construction **admissible**. It is not in the closure of the two family theorems that conclude `LPprime`: the divisibility it provides and its propagation to lattices are proved separately.

*The flow.* The truncation cost has, on the export, the exact form of a **flow program** on the Frobenius orbit. On an orbit of length $d$, with capacities $D_s\ge0$ at the positions $s\in\mathbb Z/d$ and a prime $l$, with $d\ge2$, a flow assigns quantities $x_{s,i}\ge0$ to the **odd** layers $i<d$. A layer launched at $s$ weighs $l^i$ at $s$ and $1$ at $s+i$, whence the constraints $\sum_il^ix_{s,i}+\sum_ix_{s-i,i}\le D_s$. The corollary of Theorem A bounds the valuation from below by the raw gain $\frac l{l^2-1}\sum_sD_s$ minus the maximal flow $F^*$ (`lpF`). Summing the constraints, $\sum_{s,i}(l^i+1)x_{s,i}\le\sum_sD_s$, whence $F^*\le\frac{\sum_sD_s}{l+1}$, since $l^i+1\ge l+1$; the dual certificate is the constant $y_s=\frac1{l+1}$. **There is equality if and only if** the unique solution of the cyclic system $l\,x_s+x_{s-1}=D_s$ is non-negative, because equality forces the saturation of all the constraints and the vanishing of the layers $i\ge3$. This solution equals
$$x_s=\frac{\sum_{k=0}^{d-1}(-1)^kl^{d-1-k}D_{s-k}}{l^d-(-1)^d}.$$
The local condition $D_{s-1}\le l\,D_s$ for all $s$ suffices, by grouping the terms two by two. It is not necessary: for $l=3$ and $D=(3,1,0,0)$, the solution $x=(1,0,0,0)$ is non-negative without the balance holding. The lemma read on the export (`LemmaFe`) assumes $d$ even and $D_{a'}\le l\,D_a$ for all $a,a'$, which is a special case. In the saturated case, the remaining gain equals $\frac l{l^2-1}\sum_sD_s-\frac{\sum_sD_s}{l+1}=\frac{\sum_sD_s}{l^2-1}$. If the cyclic solution has a negative component, the bound is not attained, and the general program must be solved. The theorem named `linear_programming_input_of_hypotheses` does not use this program: it packages the two family theorems (E8). The two “linear programmings” must not be confused, and the link between the capacities $D_s$, the thresholds `cap` and the effective gains remains to be established.

*The rank at precision.* The second ingredient is a **$p$-adic rank** property, `LPprime`, which the two family theorems conclude. For every lattice $L$ of $\mathbb Q_q^{m+1}$, with $\mathbb Q_q$ unramified over $\mathbb Q_p$, there exist Hecke edges at $p$ ending at $L$ and functionals attached to their sources, separated modulo a power of the uniformizer, whose pairing with the target space has rank at least $(1-\kappa)\dim$ at precision $p^D$. This property is required under a tiling condition on the Frobenius orbits. The “rank at precision $p^D$” has an exact meaning. `GoodRankK` asks for an $O$-linear map $u:O^n\to A$ and a matrix $M$ with coefficients in $O$ such that $M\,\Phi(u(x))=p^Dx$ for all $x\in O^n$, where $\Phi$ gathers the functionals. For the integral matrix $B=\Phi\circ u$, this **is equivalent** to: $B$ is injective and its $n$ invariant factors satisfy $s_i\le D$. Indeed, if $B=U\,\big[\mathrm{diag}(p^{s_i});0\big]\,V$ (Smith form), $M=V^{-1}\big[\mathrm{diag}(p^{D-s_i})\mid0\big]U^{-1}$ works when all the $s_i\le D$. Conversely, $MB=p^DI_n$ forces injectivity, and column $i$ of $MU$, restricted to the first $n$ components, equals $p^{D-s_i}$ times column $i$ of $V^{-1}$, which has an invertible coefficient: whence $D-s_i\ge0$. Since the length of the image of $B$ modulo $p^{D'}$ is $\sum_i(D'-s_i)_+$, one derives $\operatorname{len}\ge n(D'-D)$ for $D'\ge D$: the rank at precision is a lower bound on a truncated length, of the same form as the profiles above. This is a characterization of the restriction $B=\Phi\circ u$, not of the rank of $\Phi$ in general; and that the actual pairing is integral has not been verified.

*The assembly of the edges.* The proof of `LPprime` has two stages, and the first is elementary and reconstructed. Every lattice of rank $k$ receives at least $\frac{q^k-1}{q-1}$ Hecke edges of type 1, with $q=p^{n'}$: this is the number of hyperplanes of $\mathbb F_q^k$. If each edge provides, at precision $p^D$, a rank at least equal to $(1-\kappa)\dim V$ divided by this number, the ranks add up. The lemma that allows this takes two lines. Let $R$ be a discrete valuation ring with uniformizer $\pi$. If the diagonal blocks satisfy $M_jB_j=\pi^DI_{r_j}$ and if the cross blocks of $MB$, for $M=\operatorname{diag}(M_j)$, are in $\pi^{D+1}R$, then $MB=\pi^D(I+\pi C)$ with $C$ integral. Since $I+\pi C$ is invertible over $R$, $M'=(I+\pi C)^{-1}M$ satisfies $M'B=\pi^DI$. It is the **normalized** matrix that is invertible, not necessarily the raw matrix. On the export, the separation is done modulo $w^{c^*}$ with $c^*>8D$ (`isUnit_det_of_one_add`, `goodRank_core`); the relative units of $w$, $p$, $D$ and $c^*$ are to be verified.

*The counting of the weights.* The second stage, the rank per edge, is obtained by an induction on the highest weight $\lambda$ of a Weyl module of $\mathrm{GL}_{m+1}$. It starts from the “flat” weights $(A,0,\dots,0,-B)$, with an explicit loss of precision, logarithmic in $a$, at each step, and compares the dimensions by the Weyl dimension formula. The base weights carry, at the retained positions, coefficients $a_s$ at the head and $-b_s$ at the tail, which recall the pair $(a,b)$ of the Riesz truncation ⟦I⟧. Read on the export, the core of this induction is a classical statement of representation theory. The dual Weyl module is realized as a space of polynomials in the coefficients of a matrix, homogeneous of a given weight and invariant under addition of columns (`dualWeyl`). The lattice attached to a lattice $L$ is the tensor product, over the positions of the Frobenius orbit, of these modules twisted by the powers of σ (`HL`). For each edge, the local model provides a basis common to the two lattices of the edge, $(x_i)$ for the source and $(p^{\pi_i}x_i)$ for the target (`elementary_divisor_basis`): the dilation of the edge acts diagonally on weight vectors ⟦I⟧. The rank per edge then amounts to counting the vectors of this basis whose exponent fits within the precision. The Weyl dimension formula does not control, by itself, the distribution of these exponents: this counting (`cloud_count`) and the tensor product basis (`ten_basis`) are not read.

### T.2 The host: exact conditions (synthesis, § 3.4)

**The exact conditions, read on the export.**

- **The pair.** It satisfies `HostHyp`: $q$ and $d$ prime, $q\equiv3\pmod8$, $d\equiv7\pmod{16}$ and $\left(\frac{-d}q\right)=1$.
- **A stronger condition** (`Top.pairHyp`): every odd prime $p\le Y^{\varepsilon/5}$ is split in $\mathbb Q(\sqrt{-d})$. To this are added the reciprocity identities $\left(\frac{-q}a\right)=\left(\frac aq\right)$ and $\left(\frac{-d}a\right)=\left(\frac ad\right)$ for $a$ odd, which reflect $q,d\equiv3\pmod4$.
- **The Galois structure.** The group is modelled as $E_0\times H$, with $E_0=\mathbb Z/2\times\mathbb Z/2$ and a subgroup Φ of index 2 (`D5.InPhi`). A prime is inert (`IsInert`) if it differs from 2, $q$ and $d$, and if its Frobenius falls outside Φ.
- **The ramification facts** (`HostFactsS`). They concern a finite **exceptional set** $S$, which contains 2 and $q$ but not $d$. Outside $S\cup\{d\}$, everything is unramified; $d$ is ramified with an inertia of order 2; for $p\in S$, the inertia and the Frobenius remain in Φ, and these primes are never counted as inert. The construction (`HostRaw.mk`, `hostFactsS`) takes $S$ equal to the set of primes dividing $Q_Sq$, where the modulus $Q_S$ is coprime to $qd$, divisible by $2^{e+2}$, and has only odd factors $\ell$ with $\left(\frac{-d}\ell\right)=1$. For the primes of the conductor of ψ (for example 5 for $\psi=(\frac\cdot5)$), two distinct reasons are at play: they are ramified in the field cut out by ψ, which $E$ contains, hence in $E$; and, as factors of $Q_S$, they are split in $\mathbb Q(\sqrt{-d})$ by hypothesis of the construction, hence absent from the sums. The subgroup Φ is exactly $\mathrm{Gal}(E/\mathbb Q(\sqrt{-d}))$ (`toE` makes it the coordinate tested by `InPhi`). Version 3.2 wrote “outside $\{2,q\}$ and $d$, everything is unramified”: this was an erroneous transcription.
- **Six classes of primes** (`primeClass`), tested in this order: `ram2` (primes dividing $Q_S$), `ramQ` ($l=q$), `ramD` ($l=d$), `splitK` ($\left(\frac{-d}l\right)=1$), `signal`, `inertClass`. The prime $q$ receives its own class before the Jacobi symbol is tested, although $\left(\frac{-d}q\right)=1$. This class decides the local treatment: at the primes of class `splitK`, the length carried by the table is nonzero only at certain places (the columns of `Decl`); `SplitRowPrime` excludes $q$, $d$ and the two level primes by name, and there the canonical distribution has no column (notebook, E44, E50).
- **The size of the pair.** `Host.qd_big`: $q,d>4tr+1$. Thirteen of its 77 direct referents use the size; on the path of Theorem B, it is `SpecialSmall.at_one`, which draws from it the inequality $2r\le l$ of `SpecialSmall.midG_alg` and makes the term $r\,b/l$ of the local Theorem A (`boundA`) fit under the budget $2C\,f\,m\,b$. `V.JointWin` requires in addition $q,d>2X^{401}+1$ for the bound on Ш (notebook, E39 to E43).
- **The truncated sums** (`askExp`). `ASK` expands by orthogonality into sums $\sum_n\Lambda(n)\psi(n)\,(a/n-w)_+$: the Riesz truncation is written in the definition itself.

### T.3 The normalizations of the period Ω (synthesis, § 5.5)

**The normalizations, read on the export.** The $\log\Omega$ of the balance (workshop 5) and the `logOm` of the CM theorem are the same quantity, provided three definitions are read correctly. The field $E$ is not the quadratic field: it is the **large host field**, of degree about $x^{2+8\varepsilon}$, and $\mathrm{rd}_E$ is its root discriminant.

| Object | Expression | Declaration |
|---------------------|-----------------------------------------|------------------------|
| root discriminant of the host | $\mathrm{rd}_E=\lvert d_E\rvert^{1/[E:\mathbb Q]}$ | `Host.rdE`, `NumberField.rootDiscr` |
| parameter $v$ | $v=\mathrm{rd}_E/2$, by definition | `Host.v` |
| character | $\chi_{-d}$, quadratic character modulo $d$ prime, $d\equiv3\pmod4$ | `chiK`, `IsKroneckerChar` |
| constant $\ell$ | $\ell=\operatorname{Re}\,L'/L(1,\chi_{-d})$ | `dlogL D 1`, `logDerivativeAtOne` |
| $\log\Omega$ of the balance | $\gamma+\log(\pi/v)-\ell$ | `SizeData₂.logOm`, `NumDatum.logOm` |
| `logOm` of the CM theorem | $\gamma+\log(2\pi/\mathrm{rd}_E)-L'/L(1,\chi)$ | `CM.logOm` |
| junction | $\operatorname{Re}\,\mathtt{CM.logOm}(E,\chi_{-d})=\log\Omega$, by unfolding the definitions | `exists_kronecker_logOm_re`, `exists_kronecker_cmLogPeriod_eq` |
| degree of an eigenline | $2\deg_h=\mathtt{CM.logOm}(E,\chi)$ | `CM.DegSt` (`eigLat`) |
| normalized degree | $\mathrm{ndeg}=\deg/[K:\mathbb Q]=\tfrac12\log\Omega$ | `MLine.ndeg`, `LamDegSt`, `lamDegSt_logOm₂` |
| use in the balance | $-a\log\Omega$, per column and per stage | `SizeData₂.MAIN`, `RecNums.logOm`, `HtNums.logOmτ` |

For $E=\mathbb Q(i)$, $\mathrm{rd}_E=2$ and $v=1$: one recovers the line $\frac12(\gamma+\log\frac{2\pi}2-L'/L(1,\chi_{-4}))$ of the preceding table. Two points remain unread. The passage from the degree $\deg_h$ of `CM.DegSt` to the normalized degree of `LamDegSt` is made through `lam_ind_len_deg` and `cmLieStatements_iff_library`, of which we have read only the statements. And the identification of the Arakelov degree with the opposite of a Faltings height remains an interpretation ⟦I⟧: a degree is not, in general, the logarithm of an individual period.

### T.4 The pages step in the export (synthesis, § 5.5)

**What the export does.** It is a determinant argument in the manner of Siegel, where the functionals are derivatives at CM points. `NumGood` concerns a form `φ : V →ₗ[K] K₁` with values in an arbitrary number field $K_1$, with lengths counted at the places of $K_1$ (ramification index included) and degrees normalized by $[K_1:\mathbb Q]$; `DetectQ` quantifies over all these $K_1$. The separation lemma is `FreeQuotientRank.kerCore_holds` (19,621 own lines), proved by normal closure of the compositum and Galois descent (`GaloisDescentStatement`). The bridge `qbridge_of_numGood` proves condition (3) for `NumGood` (witness `comp (AlgHom.toLinearMap e) f`) and concludes `QBridgeAt`, which contains exactly the hypotheses of the proposition over a common field. The constants coincide: the hypothesis of the bridge is “height of $t_i$ $+\,C_{\rm arch}+B_{\rm deg}+\frac12\log\rho\le$ target bound”, and the final constant of `qat_of_kill_detect` is $C_c=C_h+3C_0+C_d$ ($C_h$ for the heights of the $t_i$, $3C_0$ for the three archimedean bounds of `RoomAt`, $C_d$ for $\log\dim$). The lemma and the proposition are independent reconstructions: the Lean proofs of `kerCore_holds` and of the determinant step (`qat_of_bridge'`) are not read line by line. A first version of this reconstruction had omitted the change of field; the counterexample above revealed it, and the export showed that the separation lemma provides for it (article, § 7.4). What remains is the **existence** of numerically good CM functionals, with $B_{\rm deg}$ related to $\frac12\log\Omega$ by the CM theorem (`cmArcDatumFamily_functional_bounded_linear_on_cuspForms`, `numGood_of_famQ`).

### T.5 The bookkeeping contract: predicates and interfaces (synthesis, § 6.2)

| Nelson | Lean predicate | What it bounds | Interface of `linkCore` |
|---|---|---|---|
| A1 | `LossBounds` | $S-\Gamma$ and the colength excess $I$ | `LossFS` |
| A2, A2⁺ | `QuotientSlopeBoundsWith` | mean slope of $N_u$ bounded below, maximal slope bounded above | `SlopesNF` |
| A3 | `SlopeIneq`, `HHBound`, `FParams` | frame theorem: $\mu_R$ bounded below by the mean slope of the sources | `FrameF`, `LatF`, `LinkDIV`, `LinkIRR` |
| A4 | `DIV` | $\mu_R+h_u-\mathcal L$ bounded above by Stirling, the CM period and $\log T_u$ | `LinkDIV` |
| A5, A5⁻ | `EComp5` | $\lvert E_u-mAg\rvert\le c\,mB_0$ | `LinkDIV` |
| A6, A6′ | `Count5` | $\log T_u$ bounded below; its variations and its upper bound | `CountF` |
| A7, A7⁺ | `Slopes` | $\mu(M_u)$ bounded below; $\mu_{\max}(M_u)$ bounded above | `SlopesMF` |
| H | `HComp` | gap of the $h_u+A\log T_u$ between words | `LinkDIV` |
| signs | `HidaSetting` | positivity of the parameters | — |

The `HidaSetting` of the record is only a bundle of sign conditions, unrelated to the Hida framework of Theorem B of the arcs. Three entries, the division bound, the local terms and the gap of the heights, come out of the same link, `LinkDIV`.

### T.6 Anatomy: the three stages and the fourteen interfaces (synthesis, former part II)


The dominator tree gives the **weight** of the organs. It does not say how they communicate. For that, one reads on the export a second graph, that of the **interfaces**.

- **The nodes** are the `Prop`-valued predicates of `Formalism.MainNotions`, such as `Count_at`, `LinkG_at` or `ChainTied`: 207 interfaces.
- **The edges** are the theorems of the export that take certain interfaces as hypotheses and conclude others from them. There are 390 of them, extracted automatically from the types by [`tools/interfaces.py`](tools/interfaces.py) (output: `analysis/interfaces.tsv`).
- **The entry points of the organs**, that is, the declaration where each big theorem is consumed, are established by tracing back through the reverse index ([`tools/organes.py`](tools/organes.py), `revindex.py`).

**An architecture in three stages**

**1. The organs are plugged in as hypotheses.** Each big theorem (Ш, covolume, Theorem S, masses, Galois) is consumed at **a single entry point** only: it has a unique direct referent in the export (`analysis/points_entree.txt`). Local Langlands is an exception: `recTExists` is queried directly by 25 declarations, in the Galois representations and the bound on Ш. The mechanism does not call them: it is written **under hypotheses**, and the organs are injected at the very top. The core has type
```
every_character_of_theta_integrals_local_matching :
  UnitaryGroupThirdPlaceHypotheses → ThetaLocalInputs → ThetaIntegralsAgree → LocalMatching
  → CovolumeBoundOfX → RecTExists → VWin → EveryCharacter
```
These are seven inputs, among them the covolume, local Langlands and Ш. This is the structure of an “abstract then instantiated” argument. It explains why what belongs properly to the mechanism is so light in the dominator tree (§§ 2 to 6, less than 0.5%): its dominated subtree contains neither the large theories injected as hypotheses, nor its shared dependencies, attached higher up.

**2. Two hubs redistribute the organs.**

- **The host field** (`supplyChi`, § 3.4) receives the pairs $(q,d)$ chosen on average (`QH.pair_share` → `pairEx` → `supplyOfAdmOf`), the “thick” Frobenius orbits of **Behrend** (`hostThickExists` → `hostOfFieldOf`) and the bound on **Ш**. The latter is consumed exactly there: `zero_free_all_of_green_v_win` applies `supplyChi ψ (hV ψ)`.
- **The structure `HypsAlt`** (46 fields, produced by `nonempty_hyps_definite_side_of_closed_bound`, 35.8%) receives Theorem S (fields `sO`, `sLp`), the masses (`hG`, `hU`), Theorem A (through the served rows, `hServ`), the covolume (bounds `L3` on the terms, `eventual_L3_of_covolume_alt`) and local Langlands.

**3. The Links transmit inequalities to the core of the mechanism.** `HypsAlt` is unfolded into nine Links (`goal_of_shape_of_hyps`, then `topDesWin`). These feed the fourteen interfaces of `linkCore`, which concludes `ChainTied`. `level_gm_le_on_family_scales` deduces from it the Chebyshev inequality on the windows, and Landau concludes.

**The fourteen interfaces of `linkCore`, read as a balance of slopes.** They read as a single argument. The lattices involved are, for each word $u$, a “member” lattice `lat_u` of automorphic forms, and the lattice $N_u$ obtained by **enlarging it by division**: it contains `lat_u`.

- **`PlacesF` then `SlopesNF`: the slope rises.** Passing from `lat_u` to $N_u$ changes the slope by a sum over the finite places, local lengths times $\log N(w)$. The main jump is called `Ga`:
  $$\mathrm{Ga}=\sum_w\mathrm{sz}\Big(w,\ \sum_j\mathrm{gainD}(j,w)-\tau(w)\Big),$$
  it is the sum, over the places $w$, of the **local gains of all the stages $j$** minus a division exponent $\tau(w)$. The lemma `placesF_min'` (196,000 lines) organizes this computation.
- **`FrameF`: the slope is capped.** This is the slope inequality, applied to the period pairings $B_u:N_u\to R^\vee$, with values in an integral target lattice. It is useful only if the height of the $B_u$ is small, hence if the $B_u$ are almost isometries. This is the role of a **quasi-orthogonality** condition: the periods of different forms must be almost orthogonal (Theorem S, § 5.4).
- **`LatF` and `SlopesMF`: the starting lattices are under control.** Positive ranks, duality of the target lattice, and slopes of the member lattices bounded on both sides by $\pm C|TT|a\,L_a$. This is the fixed cost of § 6.2.
- **`CountF`: the archimedean sizes.** The size $\log T(u)$ of a column is bounded on both sides by a sum of terms of Γ type, $\sum_j\frac1f\sum_\tau\log(w_{j,\tau}v/\pi)$, one term per stage and per CM place.
- **`LossFS`: primes ≤ gains.** The von Mangoldt sum `ASK` is bounded above by `Ga` plus a loss $C|TT|\,m\,b\,x^{e_L\varepsilon}$.
- **`WinF`: the window of the parameters**, with $x^{1/2-\varepsilon}\le m\le x^{1/2+\varepsilon/2}$, $x\,m\le k$, etc.
- **`CharF`: the constant of the main term**, $\ell(\psi)=(L'/L)(1,\chi)$, supplied unconditionally by `Lnk.char_at`.

Put end to end, this gives:
$$\mathrm{ASK}\;\lesssim\;\mathrm{Ga}\;\lesssim\;\Delta\widehat\mu\;\lesssim\;\text{(Bost ceiling)}\;=\;\text{(archimedean terms)}+\text{losses}.$$
The leftmost term is the sum over primes; the rightmost is computable without the primes. This is the Chebyshev structure, $\sum v_p\log p=\log|M|\le\log H$, realized by slopes.

*(Figure: the interface graph, § 5.4.)*

A few edges, read as they stand:

| Edge | Theorem (dominated weight) | What passes |
|---|---|---|
| `LinkS` → `FrameRealF` → `FrameF` | `frameRealF_of''`, `frameF_of` (231 k) | quasi-orthogonality makes the frame almost unitary, hence the slope inequality usable |
| `LinkS` → `RRRankF`, `MatKF` | `rrRankF_of`, `matKF_of` | ranks and matrices of the division: the **non-degeneracy** |
| `LinkG` → `LossesSmallShares` → `LossFS` | `losses_of_small_share_weight` (392 k) | inert primes ≤ local gains + loss |
| `LinkG`, `LinkMu` → `PlacesF` → `SlopesNF` | `placesF_min'` (196 k), `slopesNF_of` | Δ slope = Σ local lengths × log N𝔭 |
| `LinkDIV` → `LinkMu` | `linkMu_of_linkDIV` | the division fixes the slope jumps |
| `LinkN` → `DIVinN` | `divinN_of_hypV` | the bound on the twisted places conditions the division |
| Galois → `LinkN` | `linkN_of_twGood_galoisPreconditions` (24.8 M lines) | Galois representations ⇒ `LinkN` |
| `ColChain.fact` → `LinkDIVt` | `height_chain_atR` → `divClausesR_of` → … → `linkDIVt_of_bridge_kernel` | the factorization through the chain serves the **division** |
| Behrend → `LinkG` | `field_lemmas_except_seven` → `linkG_fam_noKer` (1.3 M) | the thick Frobenius orbits serve the **gains** |


### T.7 Interpretations supported, corrected or still open


Part I contains several interpretations, marked ⟦I⟧. The interface graph makes it possible to test some of them. “Supported” means that a dependency path is established and that the statements read are compatible with the interpretation; this does not prove that the role is exactly the one described (levels 1 to 3 of the validation scale of the article). The arrows in the last column follow the flow of results towards their use, that is, the direction opposite to that of the dependency graph.

| Interpretation (Part I) | Verdict | On the export |
|---|---|---|
| Non-vanishing goes through quasi-orthogonality (§§ 2.4, 5.4) | **supported** | Theorem S → `LinkS` → rank conditions (`RRRankF`, `MatKF`) and almost unitary frame (`FrameRealF`) → slope inequality |
| Behrend serves the odd layers of the gains (§ 3.5) | **supported** | `Behrend.box` → thick Frobenius orbits → `LinkG` (the gains) and the host |
| The chain serves the division (§§ 4.3, 5.4) | **supported** | `ColChain.fact` → `divClausesR_of` → `LinkDIVt` |
| The masses give exact sizes (§ 5) | **supported** | `SiegelMassRatioCM` (an equality) → `HypsAlt` (`hG`, `hU`) → `NuFull ∧ MuRank`, `LinkGLOBAL` |
| Ш controls the profile, and thereby the losses (§§ 2.5, 3.6, 6.5, 7) | **refined** | Ш enters at two points: it is supplied with the **host** (`supplyChi`), and it appears as the term `vvTerm` in `LinkN` (“sum over the twisted places ≤ size + Ш”), which conditions the **division** (`DIVinN`). By `DIVinN`, this mass must fit, for each lift, within the budget $x^\varepsilon(B_0+N_c)$, the very one that forms the marginal cost of § 6 (see below). Ш does not enter `LossFS`. The reading “Ш bounds the Hecke denominators” remains ⟦I⟧ |
| The covolume gives the size computable without the primes (§ 2.5) | **refined** | the `L3` bounds on each module contribute, together with the gluing and finite-place corrections, to the dual slope bound used in (A4) (workshop 6) |
| Theorem A ⇒ gains (§ 3) | **refined** | Theorem A enters through the served rows of the selection (`hServ_of_linkR` → `allRows_of_open0_alt`) and through the twisted admissible link of the Green form (`closed_family_admissible_twist_link_alt`), not directly through `LinkG` |

The main correction concerns Ш: in the export, it accompanies the **host field** and protects the **division**, by bounding the mass of the twisted places within the per-lift budget. The next section follows this path up to the division link.


### T.8 Five points clarified on the export


Version 3.0 pointed out several obscure areas: why the chain really helps, where the main term comes from on the archimedean side, what the “twisted places” are, what exactly the link between primes and gains says, and how the CM formula reaches the division. The fine choices of the host, Landau's proof in windows and the presence of Rallis are treated in §§ 3.4, 1.5 and 5.3. The statements of the export largely answer these questions.

**1. The amortization.** The quantity bounded by `Deduction.ch_top` is
```
gapA = Σ_{t ∈ TT} Σ_{j < m} ( ASK(a_t, t, w_j) − Re MAIN(a_t, w_j) )
MAIN(a, w) = a · ( log a − 1 − γ + ℓ(χ) − (1/|Φ|) Σ_{ρ∈Φ} log w(ρ) )
```
- **The main term is written out in full.** $a(\log a-1-\gamma)$ is exactly the Riesz main term $y\log y-(1+\gamma)y$ of workshop 5. $\ell(\chi)=(L'/L)(1,\chi)$ is the constant of § 1.2. The mean of the $\log w(\rho)$ comes from the fact that the sum is taken at the scales $a/w(\rho)$.
- **On the primes side, the subtraction is an exact identity.** `ch_balance` establishes $\mathrm{ASK}-\mathrm{MAIN}=\mathrm{De}$, where `De` is a combination, by orthogonality of the characters of the host, of centred Riesz sums $G_\psi$ at the scales $a/w$. `gapA` is therefore a sum of $n_T\,m$ values of $G_\psi$: one per column $t$ and **one per lift $j$**. Bounding a sum does not bound each of its terms: $\frac12(u_1+u_2)\le1$ does not exclude $u_1=100$, $u_2=-98$. The proof term of `core_gm` shows how the pitfall is avoided. The lemma `gmA_eq` establishes that the combination produced by the sum over the columns, weighted by $1/(3o+1)$ on the retained characters of the level, is **identically** `Level.Gm`, the quantity of § 1.3: the target is this combination with positive coefficients, the one on which Landau operates. The parasitic characters are bounded **one by one** (`sigA_le`, by the pointwise hypothesis `EAtH.bdG` supplied by the choice of the pairs, § 3.4), and the sampling of the columns respects the 4:3 profile up to $x^{-1+\varepsilon}$ (`EAtH.shares`).
- **On the slopes side, the errors are paid once.** `LErr.core_ineq` enumerates the remainders, each with its constant. Those that are of order $n_T\,a$, without a factor $m$, come from the division (`cDiv`), from the slope of the starting lattices (`cSlope`), from the size of the columns (`cCount`) and from the roundings: these are properties **of the lattice**. Those that carry a factor $m$ come from the per-lift losses.

This is Stepanov's mechanism, read on the export. The sum over primes is compared $m$ times, but the slope inequality is applied only once to the divided lattice, whose slope jump adds up the gains of the $m$ layers ($\mathrm{Ga}=\sum_w\mathrm{sz}(w,\sum_j\mathrm{gainD}(j,w)-\tau(w))$). The fixed cost is therefore spread over $m$ terms: this is the $x/m$ of § 6.

**2. The compensation of the main term: Stirling plus Chowla–Selberg.** On the archimedean side, the hypothesis `DIV` bounds the slope of the divided lattice by
$$\sum_t\Big[m\big(\mathrm{ph}(a_t)-a_t\log\Omega\big)-a_t\log T(u)\Big]+\mathrm{EDiv},\qquad\mathrm{ph}(y)=y\log y-y,\qquad\log\Omega:=\gamma+\log\frac{\pi}{v}-\ell(\chi).$$
Here $v=\mathrm{rd}_E/2$, half the root discriminant of the large host field (by definition, `Host.v`), and ℓ refers to the quadratic character modulo $d$; the complete table of normalizations is in § 5.5. Three ingredients can be read in this expression.

- **$\mathrm{ph}(a)$ is the Stirling main term**, $\log a!\approx a\log a-a$. It is the archimedean size of the factorial $a!$ which also supplies the Legendre divisibility (§ 3).
- **$-a\log\Omega$ is the contribution of a period** raised to the power $a$: the size of “$D^a\,\Omega\cdot\theta(0)$”, according to the very formula of Alpöge's note.
- **$\log T(u)$ carries the Γ-type terms** of the columns. `Count5` is not an equality: it bounds $\log T(u)$ from below by $\sum_j\frac1f\sum_\rho\log(w_{j\rho}v/\pi)+m\,\mathrm{lg}-c_{\mathrm{Count}}(L_a+m^2L_a/k)$ (the quantity `Lam5`), and from above by $c_{\mathrm{Count}}\,m\,L$. The lower bound suffices, since $\log T(u)$ enters with a minus sign.

The algebraic identity `key_identity5` then verifies
$$\mathrm{SDiv}-\mathrm{sumA}\cdot\mathrm{Lam5}+m\cdot\mathrm{sumA}\cdot\mathrm{lg}\;=\;\mathrm{Main}+\mathrm{sumA}\cdot c_{\mathrm{Count}}\big(L_a+m^2L_a/k\big) :$$
the archimedean size reproduces **exactly** the main term, up to an error. It remains to see why $\log\Omega$, defined as above, is indeed the size of a period. This is the content of `GlobalTheory.CM.DegSt`, proved in the project (`CM.PureDeg.degSt`, closure of 114,806 declarations):
$$2\,\widehat{\deg}\big(\text{eigenline of a CM object of type }(1,0)\big)\;=\;\gamma+\log\frac{2\pi}{\mathrm{rd}_E}-\frac{L'(1,\chi)}{L(1,\chi)},$$
where χ is the Kronecker character of the CM field and $\mathrm{rd}_E$ its root discriminant. The right-hand side is `CM.logOm`, written with `LFunction` and `deriv` from Mathlib. **It is a Chowla–Selberg formula for the height**: the Arakelov degree of a CM line is expressed by the logarithmic derivative of $L(s,\chi)$ at 1. It is built from an elliptic curve with complex multiplication by $\mathbb Q(\sqrt{-d})$, $d\equiv3\pmod4$ (`CMCurve`, lattice $\mathbb Z+\frac{1+i\sqrt d}2\mathbb Z$), and it enters the core through `ArcCM.known_holds`, on the `ontoX` branch of the construction.

The main term $a\log a-(1+\gamma)a+a\,\ell(\chi)$ of the sum over primes is therefore reproduced, on the archimedean side, by three independent sources: **Stirling** for $a\log a-a$, **Chowla–Selberg** for $-\gamma+\ell(\chi)$ (up to $\log(\pi/v)$, compensated by the Γ terms), and **the Γ terms of the columns** for the mean of the $\log w$. This is the precise answer to question 4, at the level of the **symbolic** compensation: the proofs of `numGood_of_famQ` and of the page-wise bounds have not been read.

**3. The per-lift budget, the twisted places and Ш.** The marginal cost has an explicit source: `BNBoundsU` imposes $B_0\le2\,n\,m\,b\,x^{\varepsilon}$, where $B_0$ is the **per-lift loss budget**. Several families of losses must fit within it:

- the valuations “eaten” at the special primes (`OtherLoss.inertLoss_primeSum`: $\sum_p2\log p\,|\mathrm{EatI}(j,p)|\le C\,B_0$);
- the off-diagonal and level ramified terms;
- the mass of the twisted places.

At each place $w$ of the support, the local datum $\mu_w$ (`Rows.Data.muAt`) equals either the base value $\mu_0$ or a twisted value (`muAt_or`), and this choice is stable under conjugation. A place is **twisted** (`TwistedAt`) if $\mu_w\neq\mu_0$. At such a place, the local component of the theta data is twisted by a character ψ which must satisfy `IntegralHeckeForms.TwOK`: ψ is conjugate self-dual, with open kernel, ramified exactly at a set of split places, with values in roots of unity, and trivial above ℓ (`BlochKatoReduction.Gen.TrivAbove`). `LinkN` bounds the weighted mass of these places,
$$\mathrm{etaSum}(j)=\sum_{w\ \text{twisted}}\mathrm{lwP}(w)\,e_w\,\eta_j(w)\;\le\;d_{Z_0}(j)\Big(C\,(f\,m\,b\,L^2+\log^2x\cdot N_c)+\sum_\ell\log\ell\sum_{1\le e<t}\mathrm{len}\,\text{Ш}(\ell,e)\Big),$$
`DIVinN` deduces from it $\mathrm{etaSum}(j)\le D_0\,C\,x^\varepsilon(B_0+N_c)$, and `DIVinN` is consumed by `linkDIVt_of_rowsF`, which produces the division link `LinkDIVt`. The division error `EDiv` contains precisely the term $c_{\mathrm{Div}}\,m\,(B_0+N_c)\,x^{e_{\mathrm{Div}}\varepsilon}$.

The complete path is therefore: **Ш bounds the mass of the twisted places, and this mass must fit within the per-lift budget of the division, which forms the marginal cost in $m$.** The role of Ш is more central than version 2.0 said. The reading “Ш bounds the Hecke denominators” receives some support: the twisted places are those where the integrality of twisted Hecke forms (`IntegralHeckeForms`) is required. The precise cohomological mechanism (why lengths of Ш bound these masses) has not been read ⟦I⟧.

**4. What `LinkG_at` says.** It is the inequality “primes ≤ gains”, place by place. For every inert place $w$ of characteristic $p\le X''$, and for each lift $j$, one has $0\le\mathrm{gain}(j,w)\le4\,|TT|\,a/p$, and
$$\sum_{j}\sum_{t}\mathrm{vonMangoldtClassSum}(j,t,p)\;-\;\mathrm{loG}(p)\;-\;m\,\mathrm{flG}(p)\;\le\;\sum_{j}\mathrm{gain}(j,w)\;-\;\tau(w),$$
where $\mathrm{flG}(p)=C f N^2\log_pa+Cf(\log_pa)^2$ is the **logarithmic loss per prime and per lift**: the $O(\log a)$ of Theorem A (§ 3.5), paid once per layer. To this are added division conditions ($\mathrm{lenMN}\le\mathrm{duS}\,(\tau+\mathrm{io})$, and no division at the unserved places). The contribution of a prime to the von Mangoldt sum, summed over the $m$ lifts, is therefore bounded above by the local gains minus the division exponent $\tau(w)$. The link is produced by `linkG_fam_noKer` (1.3 M lines), which uses Behrend.

**5. The transport of the CM formula up to the division.** The path can be read in the reverse index.

1. `CM.DegSt` feeds `ArcCM.Known` (`known_holds`), then `lamDegSt_logOm₂`: for the CM objects of the host, the normalized degree of each line equals $\tfrac12\log\Omega$.
2. `numGood_of_famQ` (1.65 M lines) and `cmArcDatumFamily_functional_bounded_linear_on_cuspForms` deduce from it a bound on a **linear functional on cusp forms**. This functional is a coefficient of the jet of F **at a CM point** (`cfOf` of an `ArcDatum` datum), that is, a derivative at the CM point. It is “numerically good” (`NumGood`): bounded at the infinite places, with a degree term `BdegAt` which involves $\log\Omega$, and controlled in valuation at the finite places.
3. These bounds propagate upward through page-wise lattice bounds (`quotientBound_of_kill_detect_constantRoom`, `recursive_page_lattice_bound`) up to the construction (`ontoX`, `HypsAlt`).
4. They come back in the numerical records of the division (`RecNums.logOm`, `HtNums.logOmτ`, `HtNums.le_hu`), then in `LinkDIV_at`, which requires $\widehat\mu_{\mathrm{dual}}(R)+h(u)-\mathrm{Fo}\le\texttt{SizeData₂.MAIN}(u)+\text{errors}$, with $\texttt{SizeData₂.MAIN}(u)=\sum_t\big[m(\mathrm{ph}(a_t)-a_t\log\Omega)-a_t\log T(u)\big]$.

`Lnk.Mod.data_DIV` is merely a translation of this inequality into the data of the balance. **The archimedean size that caps the slope is that of the “derivative at a CM point” functionals, and the CM theorem computes it**: the graph thus supports the scheme $a!\,\Omega^{-a}$, without proving it. The determinant step is reconstructed independently from the hypotheses read (§ 5.5); the Lean term of `qat_of_bridge'` has not been read in full. The construction of the `NumGood` functionals and the transport of the normalizations remain open.

**What remains open.**

- Why lengths of Ш bound the mass of the twisted places.
- The realization of the gains $\mathrm{gain}(j,w)$ by the lifts.

**Facts established on the export.**

- **Closure.** The environment of `Main` has 2,701,132 constants; 1,484,733 are used (55%), of which 86% belong to the project. The export contains only those, grouped into 1,468,418 declarations (an inductive block, with its constructors and recursors, counts as one): it is this last universe that serves as the denominator throughout the text. The axioms are standard.
- **“Literature” scaffolding off the path.** `LitN`, `published_inputs_combined`, `Published.LocalLanglandsGL` do not appear in the export. The structure `OpenLiteratureStatements` is built **anonymously** from proved theorems; of the 259 declarations of the namespace `UpperTheory.LiteratureTheorems`, only 4 read a field of the hypothesis bundle. This count does not bear on the same population as that of [B] (191 out of 195 theorems with suffix `_of_literature`): the two figures do not contradict each other, but are not interchangeable. A single `Published.*` statement is empty: `UnusedSlot72 := True`, under the name “simple pole of Siegel–Eisenstein”.
- **No statement from the literature enters as an axiom.** Everything is proved in the project.

**What each step reads on the export** (details in the [map of the proof](carte.html), § 11).

- **The Legendre gain.** `gam p = p/(p^2−1)`; `gB = gam(p)·Σα − Σ_e min(α/p^{2e+1}, cap) − de`.
- **The loss of automorphisms.** `dG_spec : v_p(|Stab_Γ(L)|) ≤ dG j`.
- **The chain of lifts.** `lifts D = Icc 1 m`; `yProd` iterates `yv` m times; `ColChain` factors the period through `chainMat K_1 … K_m`.
- **The rounding of the division.** `round_le`: $|\Delta\widehat\mu-\sum_w$ `sz w (sg u w)`$|\le 2\sum_{w:\,\mathrm{sg}\neq0}$ `lwP w`; `nprimeMu_at` bounds the right-hand side above by $2(X''\log4+\log T+\log g_0+\log g_1+\log d+\log D_\Gamma)$; hence `NprimeMuR L C` (error $\le C\cdot X''$), required by `LinkMu` and used in `places_at_of`. Scales (`Scale`): $b=e^{x^\varepsilon}$, $a=x\,b$, $b'=a/e^{x^{\varepsilon/3}}$, $w''=b'/(x\,n)$, hence $X''=a/w''=x\,n\,e^{x^{\varepsilon/3}}$, with `n = Frame.ord`. Size of $n$: `HC.Der.finrank_E` gives $[E:\mathbb Q]=4\,$`ord` (the Galois group is $(\mathbb Z^\times)^2\times\mathbb Z/\mathrm{ord}$, `card_GG`); `Ranks.mk` imposes $2\,$`ord`$\le k$, and `size_window_at_five` establishes `Win_at L 5`, hence $k\le x^5$ and $n\le x^5/2$. More precisely, the construction of the family (`T3.supplyOfAdmOf`, on the path of `riemannHypothesis` via `supplyOfAdm` → `supplyChi` → … → `everyCharacter`) calls `Top.winPairs` and sets `hord : ord = c·2^e`, where `WinDatum` imposes $x^{2+8\varepsilon}\le c\cdot2^e\le2x^{2+8\varepsilon}$; its conclusion (`HostExW`) contains the Ш bound `VVle` for **the same** field `E`. In `Lnk.Places_at`, the rounding defect satisfies `Rd ≤ RX ≤ C·X''`, alongside `LT ≤ C·|TT|·m·(a/k + b')·log T`; with $k\ge x\,m$ (`Win_at`), $m\,a/k\le b$: `LT` is of order $b$.
- **The size condition.** `Win_at` imposes `x^{1/2−ε} ≤ m ≤ x^{1/2+ε/2}` and `x·m ≤ k`.
- **The factorization through the chain, word for word** (synthesis, § 4.3).

```
chainMat Kj i  :=  Fin.induction 1 (fun j A => Kj j * A)      -- K_i ⋯ K_1
ColChain.fact  :  Pt(φ)(F) = PtL( chainMat Kj (last) · φ )(F)
```

### T.9 Declaration names removed from the synthesis (versions 5.0 to 5.6)

As it was lightened, the synthesis stopped citing the Lean declarations below, which did not appear in any other document. They are recorded here so that each statement remains retrievable in the export. The sections are those of the synthesis; the roles are those that synthesis 4.9 gave them, without a new reading of the export.

| Declaration | Section of the synthesis | Role |
|---|---|---|
| `UpperTheory.Top.imprimitive` | § 1.1 | level-change identity, under the guard $\chi^\ast\ne1$ or $s\ne1$ |
| `BernoulliSumsFrobeniusOrbits.topsFrame` | § 1.3 | consumer of the 4:3 profile, read on the Frobenius orbits of the host |
| `landau_tails_chernoff`, `landau_tails` | § 1.5 | tails of the transform outside the window, $O_\delta(\sigma^{-k})$ |
| `Level.mem_cyc` | § 1.6 | ψ belongs to its own level |
| `DivIntoDualShift` | § 2.5 | the division of the lattice of forms (with `divClausesR_of`) |
| `mu_diff` | § 2.5 | a difference of slopes is a sum of $\log p$ |
| `ramifiedPrimeTerm_eq_zero_of_lt_ramifiedPrime` | § 3.3 | the share of the ramified prime $d$ in the sum is zero as soon as the scales $a/w(\rho)$ stay below $d$ |
| `QH.meanSqK` | § 3.4 | large-sieve-type mean square |
| `QH.count_bad` | § 3.4 | zero-density estimate |
| `excBound` | § 3.4 | Siegel's theorem, $\beta\le1-c\,q^{-\varepsilon}$ |
| `theorem_A_one_monomial_log_loss` | §§ 3.5, 3.6 | Theorem A for a monomial, with its logarithmic loss |
| `FormalGroupSystem.Pf.sx_dwork` | §§ 3.5, 3.6 | the “Dwork lemma” input of Theorem A |
| `FormalGroupSystem.LowTermBound` | § 4 | bound on the low terms of the system of formal groups, at the origin of the divisibility of the chain |
| `St.kink` | § 4.3 | the kink lemma (see also the note on the served orbits) |
| `New.Data.le_divisibilityBound` | § 4.3 | its counterpart in the shortened proof: lower bound on the divisibility bound, with the term in $a/x_1$ |
| `rallis_of_dm` | § 5.3 | convergence of the Rallis inner product by the doubling method |
| `LowerLiftsZero` | § 5.3 | tower property: the lifts to lower ranks are zero |
| `ArchimedeanRallisFirst` to `Fifth` | § 5.3 | archimedean factors of the Rallis formula |
| `trivPar_euler` | § 5.3 | normalization factors, products of Hecke L-functions in absolute convergence |

## Tools and AI-use statement

**Tools.** The export was read as a stream by [`tools/deps.c`](tools/deps.c). The graph of declarations, the dominators and the reverse index are computed by [`analyse_export.py`](tools/analyse_export.py), [`revindex.py`](tools/revindex.py) and [`query.py`](tools/query.py). The statements are reprinted by [`show.py`](tools/show.py), and the interface graph is extracted by [`interfaces.py`](tools/interfaces.py) and [`organes.py`](tools/organes.py). The three weightings and the union of the mechanism are computed by [`poids.py`](tools/poids.py), the reading frontiers by [`frontiere.py`](tools/frontiere.py), and the figures by [`fig_poids.py`](tools/fig_poids.py), [`fig_frontieres.py`](tools/fig_frontieres.py) and [`fig_schemas.py`](tools/fig_schemas.py). The graph of instantiated applications is extracted by [`trace_app.py`](tools/trace_app.py), which relies on [`lexpr.py`](tools/lexpr.py). Non-regression tests ([`tests.py`](tools/tests.py)) and a reproducible snapshot ([`instantane.py`](tools/instantane.py)) accompany this version. All the Python scripts use only the standard library. The claims of absence of dependency are verified on the extracted graph, and not by textual search.

**Licences.** Texts and figures: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.en), that is, free reproduction and adaptation with attribution, without commercial use. Tools in `tools/` and data in `analysis/`: MIT licence. The Lean sources of L. Sernau, used for experiment E22, remain under their own licence (Apache-2.0).

**Use of AI.** Claude (Anthropic) wrote the tools, read the statements of the export and drafted the text, under the direction of the author, who set the questions, the organization and the requirements of rigour, and reread each version. ChatGPT (OpenAI) reread the successive versions and proposed corrections; each was verified on the export or on the sources before being adopted. The errors found along the way are recorded in § 7.4. The verification criteria are those of the scale of § 7.1. No statement has been independently verified by a specialist to date.

## References

- [A] L. Alpöge, announcement note, 20/11/2026: <https://alpo.ge/remark.pdf>
- [Su] A. Sutherland, verification and export of the proof: <https://math.mit.edu/~drew/grh/>
- [R] M. Rubinstein, project page and Lean verification, 2026: <https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/>
- [R2] M. Rubinstein, with the help of several AI models, *The Alpöge–Claude proof of the Riemann hypothesis explained for the Riemann zeta function*, version 2, 22 November 2026, 265 pp.: <https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/zeta-paper_v2.pdf>
- [S] S. Slijepčević, *Outline of Alpöge's proof of the generalised Riemann hypothesis*, hexagon:2611.00812.
- [H] twinheterodox, *Three simplifications in the Alpöge–Claude argument for Dirichlet GRH*, hexagon:2611.00828.
- [Li] A. Lipponen, *Independent check of Alpöge's Lean formalization of RH/GRH, run on the LUMI supercomputer*, 2026: <https://github.com/aapolipponen/rh-lean-check-lumi>
- [Ad] J. Adriazola, *On Alpöge's Proof of the Riemann Hypothesis*, 73 pp., 27/11/2026, in the repository *RH-Alpoge-Reconstruction*: <https://github.com/jimjamzola/RH-Alpoge-Reconstruction>. Case of ζ; conditional theorem under twenty-two hypotheses not yet matched to the Lean declarations.
- [Bk] W. D. Banks, *The Alpöge–Claude proof of the Riemann hypothesis*, 39 pp., 5/12/2026, arXiv:2612.09198: <https://arxiv.org/abs/2612.09198>
- [Ne] P. D. Nelson (ed.), *GRH via exercises*, 26/11/2026: <https://ultronozm.github.io/grh-workbook/>
- [Ne0] P. D. Nelson (ed.), *GRH via exercises*, “original-route” snapshot of 25/11/2026: <https://ultronozm.github.io/grh-workbook/original-route/>
- [M] mjtb49, *The Alpöge–Claude argument for Dirichlet GRH*, 2026: <https://github.com/mjtb49/GRH>
- [Se] L. Sernau (with Anthropic and Claude), *A short Lean 4 proof of the Generalized Riemann Hypothesis*, commit `72fead1`, 25/11/2026: <https://github.com/lsernau/grh-lean>
- [Su2] A. Sutherland, verification of the short proof and exports: <https://math.mit.edu/~drew/shortgrh/>
- [R3] M. Rubinstein, check of the compact edition: <https://mrubinst.github.io/grh-lean-compact-check/>
- [Z] Z. Zeng, *The Invalidity of "The Invalidity of Alpöge's Proof of the Riemann Hypothesis"*, 23–24/11/2026: <https://github.com/ArtificialZeng/Riemann-hypothesis-Auditing>
- [B] jae-63, *Human-readable blueprint of the Alpöge RH Lean formalization*, 2026: <https://github.com/jae-63/rh-alpoge-blueprint>
- [G] sounkou-bioinfo, *Dependency graph of the compiled Lean proof of the Riemann Hypothesis*, 2026: <https://github.com/sounkou-bioinfo/rh-claude-alpoge-graphs>
- [CHK] K. D. Cooper, T. J. Harvey, K. Kennedy, *A Simple, Fast Dominance Algorithm*, Rice University, Computer Science, technical report TR06-33870, 2006 (text circulated as early as 2002): <https://hdl.handle.net/1911/96345>. The frequent attribution to *Software Practice and Experience* (2001) could not be verified.
- [Syn] G. Rozsavolgyi, with Claude (Anthropic), *Comprendre la preuve formelle d'Alpöge de l'hypothèse de Riemann généralisée — une exposition en cinq questions*, version 5.7, 30 November 2026: [synthesis](synthese_en.html).
