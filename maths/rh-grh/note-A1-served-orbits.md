
*Working note, not reviewed by a third party. It is an English version of [note-A1-orbites-servies.html](note-A1-orbites-servies.html), itself extracted from an unpublished working document (`preuve-modulo-certifies.md`, §§ B.4 to B.6), which holds the details and the caveats. It concerns Alpöge's original Lean archive (17.4 million lines), not Sernau's rewriting.*

## 1. Purpose

In Alpöge's proof, the line of the bookkeeping that links the arithmetic to the geometry says that the sum over inert primes exceeds the *gain* of the lattices only by a small loss:
$$S-\Gamma\ \le\ C\,|T|\,m\,b .\tag{A1}$$
Here $S$ is the prime sum over all labels $t\in T$ and all $m$ lifts, $\Gamma$ is the total gain, and $b$ is the weight at the thick places. Two published readings of the original archive leave this line open.

- S. Slijepčević (*Outline*, § 11) calls it "the main conceptual gap": "We do not understand why the local gains of the lattices attached to theta lifts dominate the prime contributions up to a small loss, that is, how the loss bounds are proved."
- M. Rubinstein (paper on ζ, version 2 of 22 November 2026, §§ III.5–III.6) goes much further. He establishes that the inequality at one prime is an inequality between numbers and not between valuations, proves it at the signal primes and on the orbits that are not served (his Proposition L10), describes the sorting of the primes into classes, and quotes the total bound. He explicitly leaves, under "What remains": *(ii) the inequality (III.80) on the served orbits of the inertClass primes, which are good orbits in the sense of (G1)–(G3), with the terms pr(p), or(p) and τ*; and *(iv) the eleven sums over primes*.

**This note treats item (ii).** It shows that, on a served orbit, the inequality reduces to a one-line combinatorial lemma (the "kink"), to a condition on the offsets of the column heights at the tops, and to two elementary facts that the archive proves. It also says what each term of the allowance pays for. It does not treat (iv), except for four easy sums (§ 7). Section 8 says what becomes of this point in the shortened proof.

**Exact scope.** The kink lemma is not new: it is in the archive (`St.kink`), proved by Lean. What the note contributes is bringing it out, a readable proof, the explanation of its role, and the comparison with the shortened proof. It does not reprove line (A1): item (iv) remains open, and the theorem of § 4 rests on facts of the archive stated in § 5 and in the appendix, and on a condition (O) whose realization has not been traced. Finally, the inequality is bookkeeping: it uses the *formulas* of the Hecke price and threshold, not the theorem guaranteeing that the gain is realized by a divisibility.

What is due to Rubinstein and is used here with no claim of novelty: the numerical nature of the inequality, the case of the orbits that are not served, and the sorting into classes. The Lean declarations cited were read in the export of the archive published by A. Sutherland.

## 2. Setting and notation

Fix a prime $p\le X''$ of class inertClass that is a candidate (that is, $p<X'$, its Frobenius step $h_p$ has order $n'\ge x^{\varepsilon/4}$ in $H$, and $p$ is not in a band), a lift $j\in\{1,\dots,m\}$, and a Frobenius orbit $\{t_0+i\,h_p:0\le i<n'\}$, with $n'$ even. The *tops* of the orbit are its elements that are labels of $T$; there are $N_v$ of them. A top is *even* or *odd* according to the parity of its position $i$. The orbit is *good* if it satisfies the regularity conditions of the archive (`IsGoodOrbit`; (G1)–(G3) in Rubinstein), of which only the density of the tops will be used; it is *served* if moreover the Hecke share of the prime is small ($\sigma_p\le x^{-\varepsilon}$).

For a top $s$: $a_s$ is the weight, $\phi_j(z)\ge1$ is the column height at a place $z$ (at a top it is $b_s$ plus an offset), $\pi(s,e)=s+e\,h_p$ is the partner, $\gamma_p=\frac p{p^2-1}=\sum_{e\ \text{odd}}p^{-e}$, $c_G=4S_c$, $\alpha_s=a_s-2c_G$, and $\mathrm{cap}_j(s,e)=\phi_j(\pi(s,e))-\kappa_j+c_G$. Put
$$\mathrm{ask}_j(s)=\sum_{e\ \text{odd}}\Big(\frac{a_s}{p^e}-\phi_j(\pi(s,e))\Big)_+,\qquad\mathrm{Mn}_j(s)=\sum_{e\ \text{odd}}\min\Big(\frac{a_s}{p^e},\phi_j(\pi(s,e))\Big),$$
so that $\mathrm{ask}_j(s)+\mathrm{Mn}_j(s)=\gamma_pa_s$. The prime sum is made of the $\mathrm{ask}$ terms; $\mathrm{Mn}$ is what it does not claim.

The gain of the orbit, when a Hecke operator is transported through the lift, is
$$g^U_j=\gamma_p\sum_{s}\alpha_s-\sum_{s\ \text{odd}}\ \sum_{e\ \text{odd}}\min\Big(\frac{\alpha_s}{p^e},\mathrm{cap}_j(s,e)\Big)-\mathrm{dl},$$
where $\mathrm{dl}$ is a digit loss. This transport has a price $\mathrm{Pr}_j$, and using the sublattice on which it is allowed costs a depth $\lceil t_v\rceil+D_p+1$ per lift.

(In the archive: `G.askP`, `Pf.St.Mn`, `G.gU`, `G.Pr`, `G.tv`, `G.Dp`, `G.dl`, `G.lo`. In Rubinstein: $V(j,t,p)$, $\mathrm{gain}_{\rm srv}$, Pr, τ.)

## 3. Dictionary with Rubinstein's paper

The notation was aligned with his § III.5 (formulas (III.77) to (III.80)) and his § III.6 (formulas (III.122) to (III.139)), read in full for these passages. The Lean declarations are common to both texts.

| Here | Rubinstein on ζ | Archive |
|---|---|---|
| $\mathrm{ask}_j(s)$ | $V(j,t,p)$, (III.77); $V_\infty=V$ when the weights are $\ge1$ | `vonMangoldtClassSum`, `G.askP` |
| $\phi_j(\pi(s,e))$ | $\mathrm{wt}_j(\mathrm{cell}(p,t,i))$ | `G.fill`, `wPart` |
| $\kappa_j$ | $\mathrm{ka}_j=\frac12\big(k+(2j-1)(t_0+1)\big)$ | `G.kaJ` |
| $c_G$ | $4\,\mathrm{Sc}$ | `G.cG` |
| $\alpha_s=a_s-2c_G$ | $a_t-8\,\mathrm{Sc}$ | `G.al` |
| $\mathrm{cap}_j$ | $\mathrm{wt}_j-\mathrm{ka}_j+4\,\mathrm{Sc}$ | `G.capU` |
| orbit, tops, $n'$, $N_v$ | orbit $Q$, $T(Q)$, $n(Q)$, $\lvert T(Q)\rvert$ | `G.reps`, `G.topsOn`, `G.nP`, `G.Nv` |
| excluded exponents | $\mathrm{Ex}(p,t)$ | `G.Excl` |
| $g^0_j$ | $\mathrm{gain}_{\rm plain}(j,Q)$, (III.123) | `G.g0` |
| $g^U_j$ | $\mathrm{gain}_{\rm srv}(j,Q)$: "with the full $(a_t-8\,\mathrm{Sc})\,p/(p^2-1)$ for the points $t$ at even positions on the orbit" | `G.gU` |
| $\mathrm{Pr}_j$, $\mathrm{dl}$, $\tau_p$ | $\mathrm{Pr}(j,Q)$, $\mathrm{dl}(Q)$ (III.124), $\tau(p)$ | `G.Pr`, `G.dl`, `G.tauP` |
| candidate, $\sigma_p$, served orbits | candidate, $\mathrm{Sig}(p)=m\sum\kappa(Q)$, $\mathrm{Srv}(p)$ | `G.Cand`, `G.Sig`, `G.VV` |
| good orbit | conditions (G1)–(G3) of his § III.3 | `G.Good`, `IsGoodOrbit` |
| $T_p$ | $T_p$, (III.135) | `G.TTP` |
| $\mathrm{lo}_p$, $\mathrm{fl}_p$; terms "pr", "or" | $\mathrm{lo}_G(p)$, $\mathrm{fl}_G(p)$, $\mathrm{pr}(p)$, $\mathrm{or}(p)$, (III.78)–(III.79) | `G.lo` $\le$ `loG` (`lo_le_loG`), `G.fl` $\le$ `flG` |
| the inequality at one prime | (III.80) | `AuxBlock8.Conclusion1`, third clause of `LinkG_at` |
| classes served, high, first, second | served, high, first, second | `PClass`, `clAt` |

Results of his paper that this note uses or overlaps: his Lemma L7 ("shifted positive parts") is the shift of thresholds used in Lemma 1 below; his Proposition L10 is the inequality on the orbits that are not served; his Proposition L11 (splitting, (III.133)–(III.134)) and his Lemmas L12 to L14 carry out the sum over the primes. On the served orbits he writes: "Since served orbits are good by definition, the conditions are also available in the proof of (III.80) on the served orbits (§4); that proof was not read", and, earlier, "That case is assumed (`AuxBlock8.Pf.stmtF`, `linkG_at_core`). The terms pr(p) and or(p) of (III.79) occur only there."

One difference of detail: the archive has two allowances, `G.lo` and `loG`, with `lo ≤ loG` up to the constant. The theorem below is stated with the first, (III.80) with the second.

## 4. The statement

> **Theorem (archive: `AuxBlock8.Pf.StarAt`, proved by `St.star_fam`).** For $x$ large enough, on every served orbit and for every $j$:
> $$\sum_{s\ \text{top}}\big(\mathrm{ask}_j(s)-\mathrm{lo}_p\big)\ \le\ g^U_j+\mathrm{dl}-\mathrm{Pr}_j-\lceil t_v\rceil-D_p-1 .$$

Summed over the served orbits and over $j$, this is Rubinstein's inequality (III.80) restricted to the served labels: the right side becomes $\sum_jg_j(p)-\tau_p$, up to the loss $m\,\mathrm{fl}_p$.

The difficulty can be read off the formulas. For $p\ge p_0$:
$$\mathrm{Pr}_j=\sum_{y\ \text{odd}}\big(\phi_j(y)-\kappa_j-b_y\big)+\mathrm{Pr}_1\,n'\,(w''+\eta_{\rm sz}+c_G+N_m),$$
$$t_v=\sum_{\substack{y\ \text{odd}\\ y^-\ \text{exists}}}\min\Big(b_y,\frac{a_{y^-}}{p^{d^-(y)}}\Big)+\kappa_1N_vN_1\Big(\frac a{p^2}+\frac{L_aa}{pk}\Big)+\kappa_2N_v\big(Q_p\,c_6+k\,Q_p+k\log_pa+c_G\big)+2n'c_G,$$
where the sums run over the tops, $y^-$ is the last even top before $y$ and $d^-(y)$ is their distance; $\mathrm{Pr}_1,\kappa_1,\kappa_2$ are constants and $N_1,Q_p,c_6,N_m,w''$ auxiliary quantities of the archive (`G.Pr`, `G.tIf`, read in full). For $p<p_0$ there is no sum over the odd tops: $\mathrm{Pr}_j=r_G\big(N_v(2b'+c_G)+n'(w''+\eta_{\rm sz}+c_G+N_m)\big)$ and $t_v=t_{II}\,r_GN_v\big(\frac{L_aa}{pk}+a\,p^{-L_1(p)}+c_0+k\,Q_p\big)+2r_Gn'c_G$ (`G.tIIf`). These terms can reach $b$ per odd top, whereas the allowance $\mathrm{lo}_p$ is of the order of $w''\log x/\delta_1+b^{o(1)}$, much smaller. **The threshold of the Hecke rank theorem is not an error term.**

## 5. The proof

**Step 1: the prime sum disappears.**

> **Lemma 1.** If $\log_p(2a)\ge1$, then $\ \sum_s\mathrm{ask}_j(s)+\sum_{s\ \text{even}}\mathrm{Mn}_j(s)-3c_G\log_p(2a)\,N_v\le g^U_j+\mathrm{dl}$.

*Proof.* At an odd top, $\gamma_p\alpha_s-\sum_e\min(\alpha_s/p^e,\mathrm{cap}_j)=\sum_e(\alpha_s/p^e-\mathrm{cap}_j)_+$, and this sum is at least $\mathrm{ask}_j(s)-3c_G\log_p(2a)$: a term of $\mathrm{ask}$ is nonzero for fewer than $\log_p(2a)$ values of $e$, and for each of them passing from $(a_s,\phi_j)$ to $(\alpha_s,\mathrm{cap}_j)$ costs at most $2c_G/p^e+c_G\le2c_G$ (this is Rubinstein's Lemma L7). At an even top, $\mathrm{ask}_j(s)+\mathrm{Mn}_j(s)=\gamma_pa_s=\gamma_p\alpha_s+2c_G\gamma_p\le\gamma_p\alpha_s+3c_G\log_p(2a)$. $\square$

*Hypotheses used.* $p\ge2$; $\log_p(2a)\ge1$; $c_G\ge0$; $\kappa_j\ge0$; $\phi_j\ge1$; and $a_s\le a$ for every top. The last one bounds the number of active exponents: a term of $\mathrm{ask}$ is non-zero only if $a_s/p^e>\phi_j\ge1$, hence if $p^e<a$. The sign of $\kappa_j$ works in the right direction: $\mathrm{cap}_j=\phi_j-\kappa_j+c_G\le\phi_j+c_G$, so that $(\alpha_s/p^e-\mathrm{cap}_j)_+\ge(a_s/p^e-\phi_j)_+-2c_G/p^e-c_G$.

So the theorem follows from
$$\mathrm{Pr}_j+\lceil t_v\rceil+D_p+1\ \le\ \sum_{s\ \text{even}}\mathrm{Mn}_j(s)+N_v\big(\mathrm{lo}_p-3c_G\log_p(2a)\big).\tag{β′}$$

**Step 2: the kink.**

> **Lemma 2 (`St.kink`).** Let $n'$ be even, $\mathcal T\subseteq\mathbb Z/n'$, $q\ge2$, $a_x\ge0$, $W_y\ge0$. Then
> $$\sum_{\substack{y\in\mathcal T\ \text{odd}\\ y^-\ \text{exists}}}\min\Big(W_y,\frac{a_{y^-}}{q^{d^-(y)}}\Big)\ \le\ \sum_{x\in\mathcal T\ \text{even}}\ \sum_{e\ \text{odd}}\min\Big(\frac{a_x}{q^e},W_{x+e}\Big).$$

*Proof.* The term of index $y$ on the left is the term of index $(x,e)=(y^-,d^-(y))$ on the right: $y^-$ is even, $d^-(y)$ is odd because $y$ is odd, and $y^-+d^-(y)=y$. The map $y\mapsto(y^-,d^-(y))$ is injective, and all the terms are nonnegative. $\square$

With $W=\phi_j$, the right side is $\sum_{s\ \text{even}}\mathrm{Mn}_j(s)$. **Each term of the Hecke threshold is a term of what the prime sum leaves at the preceding even top.**

*Precisions.* $W$ is defined at every position of the orbit, top or not; $a$ needs to be nonnegative only at the tops. The exponents $e$ run over the odd integers $\ge1$, and the series on the right converges since its term is at most $a_x/q^e$. The predecessor $y^-$ is the first even top met when going strictly back along the orbit, cyclically, and $d^-(y)\in\{1,\dots,n'-1\}$ is the number of steps; it is odd because $n'$ is even. If there is no even top, the sum on the left is empty. The statement in the archive is exactly this one: `St.kink` assumes $n'$ even, $q\ge2$, $a_x\ge0$ on $\mathcal T$, $W\ge0$ everywhere, encodes the absence of a predecessor by $d^-(y)=0$, and writes the right side as an infinite sum over the odd $e$.

*An example, fictitious.* An orbit of length 10 whose even tops are 0, 4, 8 and whose odd tops are 3, 5, 7, 9; the positions 1, 2, 6 are not tops.

![Each odd top (orange) draws a distinct term from the reserve of the preceding even top (blue). An even top may serve several odd tops, but at distinct exponents: the injective assignment prevents double counting. Dashed: positions that are not tops.](fig/coude.svg){width=85%}

| Odd top $y$ | Even predecessor $y^-$ | Distance $d^-(y)$ | Term drawn from the reserve |
|---:|---:|---:|---|
| 3 | 0 | 3 | $\min(a_0/q^3,W_3)$ |
| 5 | 4 | 1 | $\min(a_4/q,W_5)$ |
| 7 | 4 | 3 | $\min(a_4/q^3,W_7)$ |
| 9 | 8 | 1 | $\min(a_8/q,W_9)$ |

The top 4 serves two odd tops without spending the same term twice: the exponents are 1 and 3.

**Step 3: from the kink to the inequality that is used.** At the tops, the column height is $\phi_j(y)=b_y+\mathrm{off}_j(y)$ (`fill_top`), and the offset satisfies
$$\frac{b'}x\ \le\ \mathrm{off}_j(y)\ \le\ \frac{b'}x+\eta_{\rm sz}\tag{O}$$
(`Inst.off_top`: this is a data field, a condition on the chain and not a theorem; that the chain actually constructed satisfies it is not proved here). It contains the positivity $\mathrm{off}_j(y)\ge b'/x\ge0$, used below. Moreover $\kappa_j\ge0$ (`kaJ_nonneg`).

> **Lemma 3 (`St.kinkHH`).** Under (O):
> $$\sum_{y\ \text{odd}}\big(\phi_j(y)-\kappa_j-b_y\big)+\sum_{\substack{y\ \text{odd}\\ y^-\ \text{exists}}}\min\Big(b_y,\frac{a_{y^-}}{p^{d^-(y)}}\Big)\ \le\ \sum_{s\ \text{even}}\mathrm{Mn}_j(s)+N_v\Big(\frac{b'}x+\eta_{\rm sz}\Big).$$

*Proof.* For an odd top $y$: $\phi_j(y)-\kappa_j-b_y=\mathrm{off}_j(y)-\kappa_j\le\frac{b'}x+\eta_{\rm sz}$, by (O) and $\kappa_j\ge0$. And since $\mathrm{off}_j(y)\ge0$, $\min(b_y,u)\le\min(b_y+\mathrm{off}_j(y),u)=\min(\phi_j(y),u)$ for every $u$. Sum over the odd tops, of which there are at most $N_v$, and apply Lemma 2 with $W=\phi_j\ge1$. $\square$

**Step 4: two facts from the archive.**

- (D) `St.orbit_facts`. Under the first admissibility condition (`adm1`), $C_{31}>0$ and the numerical conditions of `NumStar`, for every candidate prime and every good orbit: $N_v\ge1$, $\ n'\delta_1\le N_v\,C_{31}\log x$, and $\ n'\le N_v\,C_{31}\log x/\delta_1$. The tops are dense.
- (N) `St.caseE_arith` (for $p\ge p_0$) and `St.caseD_arith` (for $p<p_0$): two inequalities between real numbers, stated and proved in full in the appendix.

**Step 5: conclusion.** For $p\ge p_0$, Lemma 3 pays for the two main terms of $\mathrm{Pr}_j+t_v$. The remaining terms are multiples of $n'$ or of $N_v$; by (D) they reduce to $N_v$, and (N) compares them with $N_v\,\mathrm{lo}_p$:

| Still to be paid | Paid by, inside $N_v\,\mathrm{lo}_p$ |
|---|---|
| $c\,n'\,w''$, in $\mathrm{Pr}$ | $N_v\cdot C\,w''\log x/\delta_1$, by (D) |
| $c\,N_vN_1\big(\frac a{p^2}+\frac{L_aa}{pk}\big)$, in $t_v$ | $N_v\cdot C\log x\,\big(\frac{L_aa}{pk}+\frac a{p^2}\big)$: the term "or" |
| $N_v(b'/x+\eta_{\rm sz})$, from Lemma 3 | the same terms of $\mathrm{lo}_p$ |
| $D_p$ and the rest | $N_v\cdot b^{x^{-\varepsilon/2}}$, which dominates every power of $x$ |

For $p<p_0$ there is no main term: $\mathrm{Pr}_j=r_GN_v\cdot2b'+\dots$, the allowance contains $C\,r_G\,b'\log x$, one bounds $\mathrm{Mn}$ below by 0, and (N) concludes. $\square$

*What this step does not spell out.* The instantiation of the variables of (N) by the quantities of the chain (appendix, "proposed reading") is done in the archive by `St.star_fam`, which we have not unfolded line by line. The roundings ($\lceil t_v\rceil\le t_v+1$, the $+1$ of the depth) are the three units on the left side of (N). The domination of $D_p$ by $N_v\,b^{x^{-\varepsilon/2}}$ is one of the size conditions of `NumStar`, not reproduced here.

## 6. What this says

- **An answer to Slijepčević's question.** The gains dominate the prime contributions for two different reasons. On the orbits that are not served, and at the signal primes, because the gain is, by its formula, the prime sum truncated to the exponents that do not lead to another top (Rubinstein, Proposition L10). On the served orbits, because what must be paid in addition for the right to use the Hecke gain is taken, term by term, from what the prime sum does not claim at the even tops.
- **The role of the terms of the allowance.** The terms "pr" and "or", which Rubinstein notes occur only on the served orbits, pay respectively for the rest of $\mathrm{Pr}$ (through the density of the tops) and for the term in $N_1$ of the threshold $t_v$.
- **What the inequality uses of the Hecke rank theorem.** Only the formulas for $t_v$ and $D_p$, not the theorem that justifies them. Like the rest of line (A1), it says nothing about a divisibility.

## 7. What remains

- (D) and (N) are taken from the archive: (D) comes from the first admissibility condition, (N) is arithmetic of real numbers. Condition (O) is a hypothesis on the data (a field of the structure `G.Inst`), not a result; we did not trace where it is supplied for the actual chain.
- Rubinstein's item (iv), the eleven sums over the primes, is not treated. Four of them (digit losses, shift of thresholds, the term "pr", the term "or") are Chebyshev and Mertens sums, done in `preuve-modulo-certifies.md`, § B.4; the count giving the constant $3C+13$ was not redone.
- The dictionary of § 3 rests on Rubinstein's formulas (III.77) to (III.80) and (III.122) to (III.135), read in full; his conditions (G1)–(G3) were not compared term by term with `IsGoodOrbit`, and his case of the signal primes (sites with two parities) is not taken up here, since a candidate prime is inertClass.

- Two junctions with Rubinstein are not checked term by term: the comparison of the allowances `G.lo` and `loG` (direction and constant), and the fact that the inequality per orbit, once summed, gives exactly the served part of (III.80).
- As it stands, the theorem of § 4 is therefore not a self-contained proof: it is proved *from* (D), (N), the condition (O) and the instantiation made by `St.star_fam`. What is proved here without reservation is Lemmas 1 to 3 and the two inequalities of the appendix.
- Nothing here has been reviewed by a third party.

## 8. The same point in the shortened proof

The shortened proof (`grh-lean`) handles this point differently. We read it in V. Liu's exposition, *The Rhythm of Primes*, § 19, of which §§ 19.1 to 19.4 were read in full. The correspondence below is ours; it is made by roles.

| Original archive (this note) | Shortened proof (V. Liu, § 19) |
|---|---|
| excluded exponent: the partner is another top | *collision*: $\tau$ and $u(-p^e)\tau$ are both $a$-places |
| orbits not served: the gain is the prime sum without the excluded exponents | Theorem 19.4, "Only collisions lose": $\beta_p(j,S)\ge g_p/m-\mathrm{col}_p(S)+\dots$ |
| primes of the first class, of small order | non-exceptional primes: the collisions cost at most $\lambda_p$ (Proposition 19.1 (d)) |
| candidate prime, served orbits | *exceptional* prime: $\chi_K(p)=-1$, $p\not\equiv\pm1\pmod m$, order $o_0(p)$ odd and small |
| even and odd tops along the orbit | the $a$-places of an orbit induce alternately a prime $\mathfrak l$ and its conjugate (Lemma 19.6 (c)); a *full mark* $\Lambda$ chooses one of each pair |
| gain $g^U$: the full $\gamma_p\alpha_s$ at the even tops | columns of height one removed at the places of $S_\Lambda$, "plus $\gamma_p$ for each removed box" |
| Hecke transport, price $\mathrm{Pr}$, depth $t_v+D_p+1$ | scaled Hecke operator $Y_\Lambda^{\,m}$, factor $p^{\nu_p}$ (Theorem 19.7), loss $\mathfrak r_p\sum_\sigma c_j(\sigma)$ (Theorem 19.8) |
| index bound for the sublattice on which the Hecke gain holds | colength of $Y_\Lambda^{\,m}\mathcal S_{\rm int}+p^{j_p}\mathcal S_{\rm int}$, at most $\lambda_p\dim\mathcal S$ (Theorem 19.9, elementary divisors, § 21) |

**The compensation is present there, in a simpler form.** In the proof of Theorem 19.4 (b), item (i): "For $\tau\in S$ and $e=1$ the bound holds even with $a/x_1$ added to the left side, because $\kappa(\tau')\ge a/x_1$ and $p<x_1$." Hence the term $+\,\#(\Phi_a\cap S)\,a/x_1$ in the lower bound for $\beta_p(j,S)$. And Lemma 19.6 (d) bounds the cost of the transport by
$$\#\Lambda\,\nu_p+\mathfrak r_p\sum_{\sigma\ \text{inducing}\ \Lambda}c_j(\sigma)\ \le\ \frac{\lambda_p}m+\#(\Phi_a\cap S_\Lambda)\,\frac a{x_1},$$
because a place inducing a marked prime is never a special place, so it carries the weight $a/x_1$. The two terms in $a/x_1$ cancel in Theorem 19.8 (c). This is the same principle as the kink lemma: **the cost of the Hecke transport at the marked places is paid by what the prime sum does not claim there**. A single term, $e=1$, with a uniform bound, suffices there, because all the weights off the special residues are equal. In the original archive the heights at the tops vary and the threshold is the sum $\sum_y\min(b_y,a_{y^-}/p^{d^-(y)})$; the injection of Lemma 2 is then needed.

What we did not check: the exact correspondence of the classes of primes (candidate against exceptional), and that of the losses ($\mathrm{lo}_p$ against $\lambda_p$, which is $fa(\log b)^2/p$).

**A common model, and its limit.** Both compensations are instances of the following elementary scheme: if $R_i\ge0$ are reserves, $C_j\ge0$ costs, $f:J\to I$ an injection and $C_j\le R_{f(j)}+\epsilon_j$, then $\sum_jC_j\le\sum_iR_i+\sum_j\epsilon_j$. The inequality is immediate; what carries the information is the choice of the reserves and of the injection.

| | Original archive | Shortened proof |
|---|---|---|
| costs, indexed by | the odd tops $y$ of a served orbit | the $a$-places σ inducing a marked prime |
| cost | $\min\big(b_y,a_{y^-}/p^{d^-(y)}\big)$, main part of the threshold | $\mathfrak r_p\,c_j(\sigma)\le a/x_1+a/(pm)$ |
| reserves, indexed by | the pairs (even top $x$, odd exponent $e$) | the pairs ($a$-place τ of $S_\Lambda$, exponent $e=1$) |
| reserve | $\min\big(a_x/p^e,\phi_j(x+e)\big)$, a term of $\mathrm{Mn}_j(x)$ | $a/x_1$, the margin of the term $e=1$ at τ |
| injection | $y\mapsto(y^-,d^-(y))$: the reserve is taken at the *preceding* even top | $\sigma\mapsto(\sigma,1)$: the reserve is taken *at the place itself* |
| remainder | $b'/x+\eta_{\rm sz}$ per top, then the terms of the appendix | $a/(pm)$ per place and $\#\Lambda\,\nu_p$, bounded by $\lambda_p/m$ |

The right column is read in V. Liu (proof of Theorem 19.4 (b), item (i), and Lemma 19.6 (d)) and, for the term $a/x_1$, in `New.Data.le_divisibilityBound`. The two proofs thus realize the same scheme with different injections: one transports the reserve along the orbit, the other does not. This correspondence can be checked on the formulas, but it is limited: it does not say that the classes of primes, the marks or the allowances coincide, and it does not explain why the uniform weights of the shortened proof make the transport unnecessary.

## Appendix. The two arithmetic inequalities

They are transcribed from the export, then proved. All letters denote real numbers.

> **(N-E) `St.caseE_arith`.** If $N\ge1$; $n\le NG$; $n_d\le N\,C_{31}\ell$; $w,\eta,c,N_m,S_2,E,\mathrm{Pr}_1\ge0$; $\mathrm{Pr}_1Gw\le C_w$; $t\le C\ell$; and
> $$\mathrm{Pr}_1G(\eta+c+N_m)+\kappa_2B_1+2Gc+40\,C_{31}\,\ell\,E+3\ \le\ b_o,$$
> then
> $$\mathrm{Pr}_1\,n\,(w+\eta+c+N_m)+\big[t\,N\,S_2+\kappa_2NB_1+2nc+1\big]+\big[40\,n_dE+1\big]+1\ \le\ N\big(C_w+b_o+C\,\ell\,S_2\big).$$

*Proof.* $\mathrm{Pr}_1nw\le N\,\mathrm{Pr}_1Gw\le NC_w$; $\mathrm{Pr}_1n(\eta+c+N_m)\le N\,\mathrm{Pr}_1G(\eta+c+N_m)$; $tNS_2\le N\,C\ell S_2$; $2nc\le2NGc$; $40n_dE\le40NC_{31}\ell E$; and $3\le3N$. The sum of the terms other than $NC_w$ and $NC\ell S_2$ is at most $N\,b_o$ by the hypothesis. $\square$

*Proposed reading* (from the formulas of § 4, not checked on the proof term of `St.star_fam`): $N=N_v$, $n=n'$, $\ell=\log x$, $G=C_{31}\log x/\delta_1$ and $n_d=n'\delta_1$ by (D), $w=w''$, $\eta=\eta_{\rm sz}$, $c=c_G$, $t\,S_2$ the term in $N_1$ of the threshold, $B_1=Q_pc_6+kQ_p+k\log_pa+c_G$, $E$ the share of the depth $D_p$.

> **(N-D) `St.caseD_arith`.** If $N\ge1$; $n,n_d\ge0$; $r,\ell,b'\ge1$; $n\le NG$; $n_d\le N\,C_{31}\ell$; $Gu\le b'$; $0\le c\le u$; $0\le c_0\le3b'$; $k_Q\le b'$; $S_1\ge0$; $0\le D_w\le b'$; $\mathrm{Pr}_2,t_c,C_{31}\ge0$; $t_cr\le C$; and $2\mathrm{Pr}_2+4t_c+160\,C_{31}+7\le C$, then
> $$\mathrm{Pr}_2\,r\,(Nb'+nu)+\big[t_c\,r\,N(S_1+c_0+k_Q)+2rnc+1\big]+\big[40\,n_dD_w+2rnc+40\,r\,n_dc_0+1\big]+1\ \le\ N\big(C\,r\,b'\ell+C\,\ell\,S_1\big).$$

*Proof.* Since $nu\le NGu\le Nb'$, the first term is at most $2\mathrm{Pr}_2\,rNb'$. Then $t_crNS_1\le CNS_1\le C\ell NS_1$; $t_crN(c_0+k_Q)\le4t_c\,rNb'$; $2rnc\le2rNGu\le2rNb'$, twice; $40n_dD_w\le40NC_{31}\ell b'$; $40rn_dc_0\le120\,rNC_{31}\ell b'$; and $3\le3Nrb'\ell$. Apart from the term in $S_1$, the total is at most $N\,r\,b'\ell\,(2\mathrm{Pr}_2+4t_c+4+160C_{31}+3)\le N\,C\,r\,b'\ell$. $\square$


## References

- L. Alpöge, Lean 4 formalization, 20 November 2026; A. Sutherland, export of the proof.
- M. O. Rubinstein (with Claude Fable 5.2, Codex Astra 6.2, Gemini Carbon), *The Alpöge–Claude proof of the Riemann hypothesis explained for the Riemann zeta function*, version 2, 22 November 2026, §§ III.5–III.6.
- S. Slijepčević, *Outline of Alpöge's proof of the generalised Riemann hypothesis*, version 1, 21 November 2026, § 11.
- J. Adriazola, *On Alpöge's Proof of the Riemann Hypothesis*, 27 November 2026, § 12.2.
- V. Liu, *The Rhythm of Primes*, version 1.0.0, 27 November 2026, § 19.
- `preuve-modulo-certifies.md`, version 0.24, §§ B.4 to B.6 (unpublished working document); notebook [`raccords.md`](analysis/raccords.md).
