
*Note de travail, non relue par un tiers (English version: [note-A1-served-orbits.html](note-A1-served-orbits.html)). Elle est extraite d'un document de travail non publié (`preuve-modulo-certifies.md`, §§ B.4 à B.6), qui en donne les détails et les réserves. Elle porte sur l'archive Lean d'origine d'Alpöge (17,4 millions de lignes), non sur la réécriture de Sernau.*

## 1. Objet

Dans la preuve d'Alpöge, la ligne du bilan qui relie l'arithmétique à la géométrie dit que la somme de premiers aux inertes ne dépasse le *gain* des réseaux que d'une perte petite :
$$S-\Gamma\ \le\ C\,n_T\,m\,b .\tag{A1}$$
Deux lectures publiées de l'archive d'origine la laissent ouverte.

- S. Slijepčević (*Outline*, § 11) l'appelle « the main conceptual gap » : « We do not understand why the local gains of the lattices attached to theta lifts dominate the prime contributions up to a small loss, that is, how the loss bounds are proved. »
- M. Rubinstein (texte sur ζ, version 2 du 22/11/2026, § III.5–III.6) va beaucoup plus loin. Il établit que l'inégalité par premier est une inégalité entre nombres et non entre valuations, la démontre aux premiers « signal » et sur les orbites non servies (sa proposition L10), décrit le partage des premiers en classes, et cite la borne totale. Il laisse explicitement, dans « What remains » : *(ii) the inequality (III.80) on the served orbits of the inertClass primes, which are good orbits in the sense of (G1)–(G3), with the terms pr(p), or(p) and τ* ; et *(iv) the eleven sums over primes*.

**Cette note traite le point (ii).** Elle montre que, sur une orbite servie, l'inégalité se ramène à un lemme combinatoire d'une ligne (le « coude »), à une condition sur les décalages des hauteurs aux sommets, et à deux faits élémentaires que l'archive démontre. Elle dit aussi ce que paie chaque terme de la tolérance. Elle ne traite pas (iv), sauf par quatre sommes faciles (§ 7). Le § 8 dit ce que devient ce point dans la preuve raccourcie.

**Portée exacte.** Le lemme du coude n'est pas nouveau : il est dans l'archive (`St.kink`), démontré par Lean. Ce que la note apporte est sa mise en évidence, une démonstration lisible, l'explication de son rôle, et son rapprochement avec la preuve raccourcie. Elle ne redémontre pas la ligne (A1) : le point (iv) reste ouvert, et le théorème du § 4 repose sur des faits de l'archive énoncés au § 5 et dans l'annexe, ainsi que sur une condition (O) dont la réalisation n'est pas remontée. Enfin l'inégalité est de la comptabilité : elle utilise les *formules* du prix et du seuil de Hecke, non le théorème qui garantit que le gain est réalisé par une divisibilité.

Ce qui est dû à Rubinstein et repris ici sans prétention de nouveauté : la nature numérique de l'inégalité, le cas des orbites non servies, le partage en classes. Les déclarations Lean citées ont été lues sur l'export de l'archive publié par A. Sutherland.

## 2. Cadre et notations

On fixe un premier $p\le X''$ de la classe inerte, candidat (c'est-à-dire $p<X'$, de pas de Frobenius $h_p$ d'ordre $n'\ge x^{\varepsilon/4}$ dans $H$, hors bande), un relèvement $j\in\{1,\dots,m\}$, et une orbite du Frobenius $\{t_0+i\,h_p:0\le i<n'\}$, avec $n'$ pair. Les *sommets* de l'orbite sont ses éléments qui sont des colonnes ; il y en a $N_v$. Un sommet est *pair* ou *impair* selon la parité de sa position $i$. L'orbite est *bonne* si elle vérifie les conditions de régularité de l'archive (`IsGoodOrbit` ; (G1)–(G3) chez Rubinstein), dont on n'utilisera que la densité des sommets ; elle est *servie* si de plus la part de Hecke du premier est petite ($\sigma_p\le x^{-\varepsilon}$).

Pour un sommet $s$ : $a_s$ est le poids, $\phi_j(z)\ge1$ la hauteur de colonne en une place $z$ (elle vaut $b_s$ plus un décalage aux sommets), $\pi(s,e)=s+e\,h_p$ le partenaire, $\gamma_p=\frac p{p^2-1}=\sum_{e\ \text{impair}}p^{-e}$, $c_G=4S_c$, $\alpha_s=a_s-2c_G$, $\mathrm{cap}_j(s,e)=\phi_j(\pi(s,e))-\kappa_j+c_G$. On pose
$$\mathrm{ask}_j(s)=\sum_{e\ \text{impair}}\Big(\frac{a_s}{p^e}-\phi_j(\pi(s,e))\Big)_+,\qquad\mathrm{Mn}_j(s)=\sum_{e\ \text{impair}}\min\Big(\frac{a_s}{p^e},\phi_j(\pi(s,e))\Big),$$
de sorte que $\mathrm{ask}_j(s)+\mathrm{Mn}_j(s)=\gamma_pa_s$. La somme de premiers est faite des $\mathrm{ask}$ ; $\mathrm{Mn}$ est ce qu'elle ne réclame pas.

Le gain de l'orbite, quand on transporte un opérateur de Hecke à travers le relèvement, est
$$g^U_j=\gamma_p\sum_{s}\alpha_s-\sum_{s\ \text{impair}}\ \sum_{e\ \text{impair}}\min\Big(\frac{\alpha_s}{p^e},\mathrm{cap}_j(s,e)\Big)-\mathrm{dl},$$
où $\mathrm{dl}$ est une perte de chiffres. Ce transport a un prix $\mathrm{Pr}_j$, et utiliser le sous-réseau où il est permis coûte une profondeur $\lceil t_v\rceil+D_p+1$ par relèvement.

(Dans l'archive : `G.askP`, `Pf.St.Mn`, `G.gU`, `G.Pr`, `G.tv`, `G.Dp`, `G.dl`, `G.lo`. Chez Rubinstein : $V(j,t,p)$, $\mathrm{gain}_{\rm srv}$, Pr, τ.)

## 3. Dictionnaire avec le texte de Rubinstein

Les notations ont été alignées sur son § III.5 (formules (III.77) à (III.80)) et son § III.6 (formules (III.122) à (III.139)), lus en entier pour ces passages. Les déclarations Lean sont communes aux deux textes.

| Ici | Rubinstein sur ζ | Archive |
|---|---|---|
| $\mathrm{ask}_j(s)$ | $V(j,t,p)$, (III.77) ; $V_\infty=V$ quand les poids sont $\ge1$ | `vonMangoldtClassSum`, `G.askP` |
| $\phi_j(\pi(s,e))$ | $\mathrm{wt}_j(\mathrm{cell}(p,t,i))$ | `G.fill`, `wPart` |
| $\kappa_j$ | $\mathrm{ka}_j=\frac12\big(k+(2j-1)(t_0+1)\big)$ | `G.kaJ` |
| $c_G$ | $4\,\mathrm{Sc}$ | `G.cG` |
| $\alpha_s=a_s-2c_G$ | $a_t-8\,\mathrm{Sc}$ | `G.al` |
| $\mathrm{cap}_j$ | $\mathrm{wt}_j-\mathrm{ka}_j+4\,\mathrm{Sc}$ | `G.capU` |
| orbite, sommets, $n'$, $N_v$ | orbite $Q$, $T(Q)$, $n(Q)$, $\lvert T(Q)\rvert$ | `G.reps`, `G.topsOn`, `G.nP`, `G.Nv` |
| exposants exclus | $\mathrm{Ex}(p,t)$ | `G.Excl` |
| $g^0_j$ | $\mathrm{gain}_{\rm plain}(j,Q)$, (III.123) | `G.g0` |
| $g^U_j$ | $\mathrm{gain}_{\rm srv}(j,Q)$ : « with the full $(a_t-8\,\mathrm{Sc})\,p/(p^2-1)$ for the points $t$ at even positions on the orbit » | `G.gU` |
| $\mathrm{Pr}_j$, $\mathrm{dl}$, $\tau_p$ | $\mathrm{Pr}(j,Q)$, $\mathrm{dl}(Q)$ (III.124), $\tau(p)$ | `G.Pr`, `G.dl`, `G.tauP` |
| candidat, $\sigma_p$, orbites servies | candidate, $\mathrm{Sig}(p)=m\sum\kappa(Q)$, $\mathrm{Srv}(p)$ | `G.Cand`, `G.Sig`, `G.VV` |
| bonne orbite | conditions (G1)–(G3) de son § III.3 | `G.Good`, `IsGoodOrbit` |
| $T_p$ | $T_p$, (III.135) | `G.TTP` |
| $\mathrm{lo}_p$, $\mathrm{fl}_p$ ; termes « pr », « or » | $\mathrm{lo}_G(p)$, $\mathrm{fl}_G(p)$, $\mathrm{pr}(p)$, $\mathrm{or}(p)$, (III.78)–(III.79) | `G.lo` $\le$ `loG` (`lo_le_loG`), `G.fl` $\le$ `flG` |
| l'inégalité par premier | (III.80) | `AuxBlock8.Conclusion1`, troisième clause de `LinkG_at` |
| classes servi, haut, premier genre, second genre | served, high, first, second | `PClass`, `clAt` |

Résultats de son texte que cette note utilise ou recoupe : son lemme L7 (« shifted positive parts ») est le décalage des seuils employé dans le lemme 1 ci-dessous ; sa proposition L10 est l'inégalité sur les orbites non servies ; sa proposition L11 (partage, (III.133)–(III.134)) et ses lemmes L12 à L14 font la somme sur les premiers. Sur les orbites servies il écrit : « Since served orbits are good by definition, the conditions are also available in the proof of (III.80) on the served orbits (§4); that proof was not read », et, plus haut, « That case is assumed (`AuxBlock8.Pf.stmtF`, `linkG_at_core`). The terms pr(p) and or(p) of (III.79) occur only there. »

Une différence de détail : l'archive a deux tolérances, `G.lo` et `loG`, avec `lo ≤ loG` à constante près. Le théorème ci-dessous est énoncé avec la première, (III.80) avec la seconde.

## 4. L'énoncé

> **Théorème (archive : `AuxBlock8.Pf.StarAt`, démontré par `St.star_fam`).** Pour $x$ assez grand, sur toute orbite servie et pour tout $j$ :
> $$\sum_{s\ \text{sommet}}\big(\mathrm{ask}_j(s)-\mathrm{lo}_p\big)\ \le\ g^U_j+\mathrm{dl}-\mathrm{Pr}_j-\lceil t_v\rceil-D_p-1 .$$

Sommée sur les orbites servies et sur $j$, c'est l'inégalité (III.80) de Rubinstein restreinte aux labels servis : le membre de droite devient $\sum_jg_j(p)-\tau_p$ à la perte $m\,\mathrm{fl}_p$ près.

La difficulté est visible sur les formules. Pour $p\ge p_0$ :
$$\mathrm{Pr}_j=\sum_{y\ \text{impair}}\big(\phi_j(y)-\kappa_j-b_y\big)+\mathrm{Pr}_1\,n'\,(w''+\eta_{\rm sz}+c_G+N_m),$$
$$t_v=\sum_{\substack{y\ \text{impair}\\ y^-\ \text{existe}}}\min\Big(b_y,\frac{a_{y^-}}{p^{d^-(y)}}\Big)+\kappa_1N_vN_1\Big(\frac a{p^2}+\frac{L_aa}{pk}\Big)+\kappa_2N_v\big(Q_p\,c_6+k\,Q_p+k\log_pa+c_G\big)+2n'c_G,$$
où les sommes portent sur les sommets, $y^-$ est le dernier sommet pair avant $y$ et $d^-(y)$ leur distance ; $\mathrm{Pr}_1,\kappa_1,\kappa_2$ sont des constantes et $N_1,Q_p,c_6,N_m,w''$ des quantités auxiliaires de l'archive (`G.Pr`, `G.tIf`, lus en entier). Pour $p<p_0$ il n'y a pas de somme sur les sommets impairs : $\mathrm{Pr}_j=r_G\big(N_v(2b'+c_G)+n'(w''+\eta_{\rm sz}+c_G+N_m)\big)$ et $t_v=t_{II}\,r_GN_v\big(\frac{L_aa}{pk}+a\,p^{-L_1(p)}+c_0+k\,Q_p\big)+2r_Gn'c_G$ (`G.tIIf`). Ces termes peuvent atteindre $b$ par sommet impair, alors que la tolérance $\mathrm{lo}_p$ est de l'ordre de $w''\log x/\delta_1+b^{o(1)}$, bien plus petite. **Le seuil du rang de Hecke n'est pas une erreur.**

## 5. La démonstration

**Pas 1 : la somme de premiers disparaît.**

> **Lemme 1.** Si $\log_p(2a)\ge1$ : $\ \sum_s\mathrm{ask}_j(s)+\sum_{s\ \text{pair}}\mathrm{Mn}_j(s)-3c_G\log_p(2a)\,N_v\le g^U_j+\mathrm{dl}$.

*Démonstration.* En un sommet impair, $\gamma_p\alpha_s-\sum_e\min(\alpha_s/p^e,\mathrm{cap}_j)=\sum_e(\alpha_s/p^e-\mathrm{cap}_j)_+$, et cette somme est au moins $\mathrm{ask}_j(s)-3c_G\log_p(2a)$ : un terme de $\mathrm{ask}$ n'est non nul que pour moins de $\log_p(2a)$ valeurs de $e$, et pour chacune le passage de $(a_s,\phi_j)$ à $(\alpha_s,\mathrm{cap}_j)$ coûte au plus $2c_G/p^e+c_G\le2c_G$ (c'est le lemme L7 de Rubinstein). En un sommet pair, $\mathrm{ask}_j(s)+\mathrm{Mn}_j(s)=\gamma_pa_s=\gamma_p\alpha_s+2c_G\gamma_p\le\gamma_p\alpha_s+3c_G\log_p(2a)$. $\square$

*Hypothèses utilisées.* $p\ge2$ ; $\log_p(2a)\ge1$ ; $c_G\ge0$ ; $\kappa_j\ge0$ ; $\phi_j\ge1$ ; et $a_s\le a$ pour tout sommet. La dernière borne le nombre d'exposants actifs : un terme de $\mathrm{ask}$ n'est non nul que si $a_s/p^e>\phi_j\ge1$, donc si $p^e<a$. Le signe de $\kappa_j$ sert dans le bon sens : $\mathrm{cap}_j=\phi_j-\kappa_j+c_G\le\phi_j+c_G$, de sorte que $(\alpha_s/p^e-\mathrm{cap}_j)_+\ge(a_s/p^e-\phi_j)_+-2c_G/p^e-c_G$.

Le théorème résulte donc de
$$\mathrm{Pr}_j+\lceil t_v\rceil+D_p+1\ \le\ \sum_{s\ \text{pair}}\mathrm{Mn}_j(s)+N_v\big(\mathrm{lo}_p-3c_G\log_p(2a)\big).\tag{β′}$$

**Pas 2 : le coude.**

> **Lemme 2 (`St.kink`).** Soit $n'$ pair, $\mathcal T\subseteq\mathbb Z/n'$, $q\ge2$, $a_x\ge0$, $W_y\ge0$. Alors
> $$\sum_{\substack{y\in\mathcal T\ \text{impair}\\ y^-\ \text{existe}}}\min\Big(W_y,\frac{a_{y^-}}{q^{d^-(y)}}\Big)\ \le\ \sum_{x\in\mathcal T\ \text{pair}}\ \sum_{e\ \text{impair}}\min\Big(\frac{a_x}{q^e},W_{x+e}\Big).$$

*Démonstration.* Le terme d'indice $y$ à gauche est le terme d'indice $(x,e)=(y^-,d^-(y))$ à droite : $y^-$ est pair, $d^-(y)$ est impair puisque $y$ est impair, et $y^-+d^-(y)=y$. L'application $y\mapsto(y^-,d^-(y))$ est injective, et tous les termes sont positifs. $\square$

Avec $W=\phi_j$, le membre de droite est $\sum_{s\ \text{pair}}\mathrm{Mn}_j(s)$. **Chaque terme du seuil de Hecke est un terme de ce que la somme de premiers laisse au sommet pair qui précède.**

*Précisions.* $W$ est défini en toute position de l'orbite, sommet ou non ; $a$ n'a besoin d'être positif qu'aux sommets. Les exposants $e$ parcourent les entiers impairs $\ge1$, et la série de droite converge puisque son terme est au plus $a_x/q^e$. Le prédécesseur $y^-$ est le premier sommet pair rencontré en remontant strictement l'orbite, cycliquement, et $d^-(y)\in\{1,\dots,n'-1\}$ est le nombre de pas ; il est impair parce que $n'$ est pair. S'il n'y a aucun sommet pair, la somme de gauche est vide. L'énoncé de l'archive est exactement celui-ci : `St.kink` suppose $n'$ pair, $q\ge2$, $a_x\ge0$ sur $\mathcal T$, $W\ge0$ partout, code l'absence de prédécesseur par $d^-(y)=0$, et écrit le membre de droite comme une somme infinie sur les $e$ impairs.

*Un exemple, fictif.* Une orbite de longueur 10 dont les sommets pairs sont 0, 4, 8 et les sommets impairs 3, 5, 7, 9 ; les positions 1, 2, 6 ne sont pas des sommets.

![Chaque sommet impair (orange) prélève un terme distinct dans la réserve du sommet pair (bleu) qui le précède. Un même sommet pair peut servir plusieurs sommets impairs, mais avec des exposants différents : l'injection interdit le double comptage. En pointillé, les positions sans sommet.](fig/coude.svg){width=85%}

| Sommet impair $y$ | Prédécesseur pair $y^-$ | Distance $d^-(y)$ | Terme de réserve prélevé |
|---:|---:|---:|---|
| 3 | 0 | 3 | $\min(a_0/q^3,W_3)$ |
| 5 | 4 | 1 | $\min(a_4/q,W_5)$ |
| 7 | 4 | 3 | $\min(a_4/q^3,W_7)$ |
| 9 | 8 | 1 | $\min(a_8/q,W_9)$ |

Le sommet 4 sert deux sommets impairs sans dépenser deux fois le même terme : les exposants sont 1 et 3.

**Pas 3 : du coude à l'inégalité utilisée.** Aux sommets, la hauteur de colonne est $\phi_j(y)=b_y+\mathrm{off}_j(y)$ (`fill_top`), et le décalage vérifie
$$\frac{b'}x\ \le\ \mathrm{off}_j(y)\ \le\ \frac{b'}x+\eta_{\rm sz}\tag{O}$$
(`Inst.off_top` : c'est un champ de données, une condition sur la chaîne et non un théorème ; que la chaîne effectivement construite la vérifie n'est pas démontré ici). Elle contient la positivité $\mathrm{off}_j(y)\ge b'/x\ge0$, utilisée ci-dessous. De plus $\kappa_j\ge0$ (`kaJ_nonneg`).

> **Lemme 3 (`St.kinkHH`).** Sous (O) :
> $$\sum_{y\ \text{impair}}\big(\phi_j(y)-\kappa_j-b_y\big)+\sum_{\substack{y\ \text{impair}\\ y^-\ \text{existe}}}\min\Big(b_y,\frac{a_{y^-}}{p^{d^-(y)}}\Big)\ \le\ \sum_{s\ \text{pair}}\mathrm{Mn}_j(s)+N_v\Big(\frac{b'}x+\eta_{\rm sz}\Big).$$

*Démonstration.* Pour un sommet impair $y$ : $\phi_j(y)-\kappa_j-b_y=\mathrm{off}_j(y)-\kappa_j\le\frac{b'}x+\eta_{\rm sz}$, par (O) et $\kappa_j\ge0$. Et comme $\mathrm{off}_j(y)\ge0$, $\min(b_y,u)\le\min(b_y+\mathrm{off}_j(y),u)=\min(\phi_j(y),u)$ pour tout $u$. On somme sur les sommets impairs, au nombre d'au plus $N_v$, et l'on applique le lemme 2 avec $W=\phi_j\ge1$. $\square$

**Pas 4 : deux faits de l'archive.**

- (D) `St.orbit_facts`. Sous la première condition d'admissibilité (`adm1`), $C_{31}>0$ et les conditions numériques de `NumStar`, pour tout premier candidat et toute bonne orbite : $N_v\ge1$, $\ n'\delta_1\le N_v\,C_{31}\log x$, et $\ n'\le N_v\,C_{31}\log x/\delta_1$. Les sommets sont denses.
- (N) `St.caseE_arith` (pour $p\ge p_0$) et `St.caseD_arith` (pour $p<p_0$) : deux inégalités entre réels, énoncées et démontrées en entier dans l'annexe.

**Pas 5 : conclusion.** Pour $p\ge p_0$, le lemme 3 paie les deux termes principaux de $\mathrm{Pr}_j+t_v$. Les termes restants sont des multiples de $n'$ ou de $N_v$ ; par (D) ils se ramènent à $N_v$, et (N) les compare à $N_v\,\mathrm{lo}_p$ :

| Reste à payer | Payé par, dans $N_v\,\mathrm{lo}_p$ |
|---|---|
| $c\,n'\,w''$, dans $\mathrm{Pr}$ | $N_v\cdot C\,w''\log x/\delta_1$, par (D) |
| $c\,N_vN_1\big(\frac a{p^2}+\frac{L_aa}{pk}\big)$, dans $t_v$ | $N_v\cdot C\log x\,\big(\frac{L_aa}{pk}+\frac a{p^2}\big)$ : le terme « or » |
| $N_v(b'/x+\eta_{\rm sz})$, du lemme 3 | les mêmes termes de $\mathrm{lo}_p$ |
| $D_p$ et le reste | $N_v\cdot b^{x^{-\varepsilon/2}}$, qui domine toute puissance de $x$ |

Pour $p<p_0$ il n'y a pas de terme principal : $\mathrm{Pr}_j=r_GN_v\cdot2b'+\dots$, la tolérance contient $C\,r_G\,b'\log x$, on minore $\mathrm{Mn}$ par 0 et (N) conclut. $\square$

*Ce que ce pas ne détaille pas.* L'instanciation des variables de (N) par les quantités de la chaîne (annexe, « lecture proposée ») est faite dans l'archive par `St.star_fam`, que nous n'avons pas dépliée ligne à ligne. Les arrondis ($\lceil t_v\rceil\le t_v+1$, le $+1$ de la profondeur) sont les trois unités du membre de gauche de (N). La domination de $D_p$ par $N_v\,b^{x^{-\varepsilon/2}}$ est une des conditions de taille de `NumStar`, non reproduite.

## 6. Ce que cela dit

- **Réponse à la question de Slijepčević.** Les gains dominent les contributions des premiers pour deux raisons distinctes. Sur les orbites non servies et aux premiers signal, parce que le gain est, par sa formule, la somme de premiers tronquée aux exposants qui ne mènent pas à un autre sommet (Rubinstein, proposition L10). Sur les orbites servies, parce que ce qu'il faut payer en plus pour avoir le droit d'utiliser le gain de Hecke est pris, terme à terme, sur ce que la somme de premiers ne réclame pas aux sommets pairs.
- **Rôle des termes de la tolérance.** Les termes « pr » et « or » que Rubinstein signale comme propres aux orbites servies paient respectivement le reste de $\mathrm{Pr}$ (par la densité des sommets) et le terme en $N_1$ du seuil $t_v$.
- **Ce que l'inégalité utilise du rang de Hecke.** Seulement les formules de $t_v$ et de $D_p$, pas le théorème qui les justifie. Comme le reste de la ligne (A1), elle ne dit rien d'une divisibilité.

## 7. Ce qui reste

- (D) et (N) sont pris dans l'archive : (D) vient de la première condition d'admissibilité, (N) est de l'arithmétique sur les réels. La condition (O) est une hypothèse sur les données (un champ de la structure `G.Inst`), non un résultat ; qui la fournit pour la vraie chaîne n'a pas été remonté.
- Le point (iv) de Rubinstein, les onze sommes sur les premiers, n'est pas traité. Quatre d'entre elles (pertes de chiffres, décalage des seuils, terme « pr », terme « or ») sont des sommes de Tchebychev et de Mertens, faites dans `preuve-modulo-certifies.md`, § B.4 ; le décompte de la constante $3C+13$ n'est pas refait.
- Le dictionnaire du § 3 est établi sur les formules (III.77) à (III.80) et (III.122) à (III.135) de Rubinstein, lues en entier ; ses conditions (G1)–(G3) n'ont pas été comparées terme à terme à `IsGoodOrbit`, et son cas des premiers « signal » (sites à deux parités) n'est pas repris ici, puisqu'un premier candidat est inerte.

- Deux raccords avec Rubinstein ne sont pas vérifiés terme à terme : la comparaison des tolérances `G.lo` et `loG` (sens et constante), et le fait que l'inégalité par orbite, sommée, donne exactement la partie servie de (III.80).
- En l'état, le théorème du § 4 n'est donc pas une démonstration autonome : il est démontré *à partir de* (D), de (N), de la condition (O) et de l'instanciation faite par `St.star_fam`. Ce qui est démontré ici sans réserve, ce sont les lemmes 1 à 3 et les deux inégalités de l'annexe.
- Rien ici n'a été relu par un tiers.

## 8. Le même point dans la preuve raccourcie

La preuve raccourcie (`grh-lean`) traite ce point autrement. On le lit dans l'exposition de V. Liu, *The Rhythm of Primes*, § 19, lue en entier pour les §§ 19.1 à 19.4. La correspondance ci-dessous est la nôtre ; elle est faite par les rôles.

| Archive d'origine (cette note) | Preuve raccourcie (V. Liu, § 19) |
|---|---|
| exposant exclu : le partenaire est un autre sommet | *collision* : $\tau$ et $u(-p^e)\tau$ sont deux $a$-places |
| orbites non servies : le gain est la somme de premiers privée des exposants exclus | théorème 19.4, « Only collisions lose » : $\beta_p(j,S)\ge g_p/m-\mathrm{col}_p(S)+\dots$ |
| premiers du premier genre, d'ordre petit | premiers non exceptionnels : les collisions coûtent au plus $\lambda_p$ (proposition 19.1 (d)) |
| premier candidat, orbites servies | premier *exceptionnel* : $\chi_K(p)=-1$, $p\not\equiv\pm1\pmod m$, ordre $o_0(p)$ impair et petit |
| sommets pairs et impairs le long de l'orbite | les $a$-places d'une orbite induisent alternativement un premier $\mathfrak l$ et son conjugué (lemme 19.6 (c)) ; une *marque pleine* $\Lambda$ en choisit un de chaque paire |
| gain $g^U$ : $\gamma_p\alpha_s$ entier aux sommets pairs | colonnes de hauteur un retirées aux places de $S_\Lambda$, « plus $\gamma_p$ for each removed box » |
| transport de Hecke, prix $\mathrm{Pr}$, profondeur $t_v+D_p+1$ | opérateur de Hecke mis à l'échelle $Y_\Lambda^{\,m}$, facteur $p^{\nu_p}$ (théorème 19.7), perte $\mathfrak r_p\sum_\sigma c_j(\sigma)$ (théorème 19.8) |
| borne d'indice du sous-réseau où le gain de Hecke vaut | colongueur de $Y_\Lambda^{\,m}\mathcal S_{\rm int}+p^{j_p}\mathcal S_{\rm int}$, au plus $\lambda_p\dim\mathcal S$ (théorème 19.9, diviseurs élémentaires, § 21) |

**La compensation y est présente, sous une forme plus simple.** Dans la preuve du théorème 19.4 (b), point (i) : « For $\tau\in S$ and $e=1$ the bound holds even with $a/x_1$ added to the left side, because $\kappa(\tau')\ge a/x_1$ and $p<x_1$. » D'où le terme $+\,\#(\Phi_a\cap S)\,a/x_1$ dans la minoration de $\beta_p(j,S)$. Et le lemme 19.6 (d) borne le coût du transport par
$$\#\Lambda\,\nu_p+\mathfrak r_p\sum_{\sigma\ \text{induisant}\ \Lambda}c_j(\sigma)\ \le\ \frac{\lambda_p}m+\#(\Phi_a\cap S_\Lambda)\,\frac a{x_1},$$
parce qu'une place qui induit un premier marqué n'est jamais une place spéciale, donc porte le poids $a/x_1$. Les deux termes en $a/x_1$ se détruisent dans le théorème 19.8 (c). C'est le même principe que le lemme du coude : **le coût du transport de Hecke aux places marquées est payé par ce que la somme de premiers n'y réclame pas**. Il y suffit d'un seul terme, $e=1$, avec une borne uniforme, parce que tous les poids hors des résidus spéciaux sont égaux. Dans l'archive d'origine les hauteurs aux sommets varient et le seuil est la somme $\sum_y\min(b_y,a_{y^-}/p^{d^-(y)})$ ; il faut alors l'injection du lemme 2.

Ce que nous n'avons pas vérifié : la correspondance exacte des classes de premiers (candidat contre exceptionnel), et celle des pertes ($\mathrm{lo}_p$ contre $\lambda_p$, qui vaut $fa(\log b)^2/p$).

**Un modèle commun, et sa limite.** Les deux compensations sont des cas du schéma élémentaire suivant : si $R_i\ge0$ sont des réserves, $C_j\ge0$ des coûts, $f:J\to I$ une injection et $C_j\le R_{f(j)}+\epsilon_j$, alors $\sum_jC_j\le\sum_iR_i+\sum_j\epsilon_j$. L'inégalité est immédiate ; ce qui porte l'information est le choix des réserves et de l'injection.

| | Archive d'origine | Preuve raccourcie |
|---|---|---|
| coûts, indexés par | les sommets impairs $y$ d'une orbite servie | les $a$-places σ qui induisent un premier marqué |
| coût | $\min\big(b_y,a_{y^-}/p^{d^-(y)}\big)$, part principale du seuil | $\mathfrak r_p\,c_j(\sigma)\le a/x_1+a/(pm)$ |
| réserves, indexées par | les couples (sommet pair $x$, exposant impair $e$) | les couples ($a$-place τ de $S_\Lambda$, exposant $e=1$) |
| réserve | $\min\big(a_x/p^e,\phi_j(x+e)\big)$, un terme de $\mathrm{Mn}_j(x)$ | $a/x_1$, la marge du terme $e=1$ en τ |
| injection | $y\mapsto(y^-,d^-(y))$ : la réserve est prise au sommet pair *précédent* | $\sigma\mapsto(\sigma,1)$ : la réserve est prise *à la place elle-même* |
| reste | $b'/x+\eta_{\rm sz}$ par sommet, puis les termes de l'annexe | $a/(pm)$ par place et $\#\Lambda\,\nu_p$, bornés par $\lambda_p/m$ |

La colonne de droite est lue dans V. Liu (preuve du théorème 19.4 (b), point (i), et lemme 19.6 (d)) et, pour le terme $a/x_1$, dans `New.Data.le_divisibilityBound`. Les deux preuves réalisent donc le même schéma avec des injections différentes : l'une transporte la réserve le long de l'orbite, l'autre non. C'est une correspondance vérifiable sur les formules, mais limitée : elle ne dit pas que les classes de premiers, les marques ou les tolérances coïncident, et elle n'explique pas pourquoi l'uniformisation des poids de la preuve raccourcie rend le transport inutile.

## Annexe. Les deux inégalités arithmétiques

Elles sont transcrites de l'export, puis démontrées. Toutes les lettres désignent des réels.

> **(N-E) `St.caseE_arith`.** Si $N\ge1$ ; $n\le NG$ ; $n_d\le N\,C_{31}\ell$ ; $w,\eta,c,N_m,S_2,E,\mathrm{Pr}_1\ge0$ ; $\mathrm{Pr}_1Gw\le C_w$ ; $t\le C\ell$ ; et
> $$\mathrm{Pr}_1G(\eta+c+N_m)+\kappa_2B_1+2Gc+40\,C_{31}\,\ell\,E+3\ \le\ b_o,$$
> alors
> $$\mathrm{Pr}_1\,n\,(w+\eta+c+N_m)+\big[t\,N\,S_2+\kappa_2NB_1+2nc+1\big]+\big[40\,n_dE+1\big]+1\ \le\ N\big(C_w+b_o+C\,\ell\,S_2\big).$$

*Démonstration.* $\mathrm{Pr}_1nw\le N\,\mathrm{Pr}_1Gw\le NC_w$ ; $\mathrm{Pr}_1n(\eta+c+N_m)\le N\,\mathrm{Pr}_1G(\eta+c+N_m)$ ; $tNS_2\le N\,C\ell S_2$ ; $2nc\le2NGc$ ; $40n_dE\le40NC_{31}\ell E$ ; et $3\le3N$. La somme des termes autres que $NC_w$ et $NC\ell S_2$ est au plus $N\,b_o$ par l'hypothèse. $\square$

*Lecture proposée* (d'après les formules du § 4, non vérifiée sur le terme de preuve de `St.star_fam`) : $N=N_v$, $n=n'$, $\ell=\log x$, $G=C_{31}\log x/\delta_1$ et $n_d=n'\delta_1$ par (D), $w=w''$, $\eta=\eta_{\rm sz}$, $c=c_G$, $t\,S_2$ le terme en $N_1$ du seuil, $B_1=Q_pc_6+kQ_p+k\log_pa+c_G$, $E$ la part de la profondeur $D_p$.

> **(N-D) `St.caseD_arith`.** Si $N\ge1$ ; $n,n_d\ge0$ ; $r,\ell,b'\ge1$ ; $n\le NG$ ; $n_d\le N\,C_{31}\ell$ ; $Gu\le b'$ ; $0\le c\le u$ ; $0\le c_0\le3b'$ ; $k_Q\le b'$ ; $S_1\ge0$ ; $0\le D_w\le b'$ ; $\mathrm{Pr}_2,t_c,C_{31}\ge0$ ; $t_cr\le C$ ; et $2\mathrm{Pr}_2+4t_c+160\,C_{31}+7\le C$, alors
> $$\mathrm{Pr}_2\,r\,(Nb'+nu)+\big[t_c\,r\,N(S_1+c_0+k_Q)+2rnc+1\big]+\big[40\,n_dD_w+2rnc+40\,r\,n_dc_0+1\big]+1\ \le\ N\big(C\,r\,b'\ell+C\,\ell\,S_1\big).$$

*Démonstration.* Comme $nu\le NGu\le Nb'$, le premier terme est au plus $2\mathrm{Pr}_2\,rNb'$. Ensuite $t_crNS_1\le CNS_1\le C\ell NS_1$ ; $t_crN(c_0+k_Q)\le4t_c\,rNb'$ ; $2rnc\le2rNGu\le2rNb'$, deux fois ; $40n_dD_w\le40NC_{31}\ell b'$ ; $40rn_dc_0\le120\,rNC_{31}\ell b'$ ; et $3\le3Nrb'\ell$. Hors le terme en $S_1$, le total est au plus $N\,r\,b'\ell\,(2\mathrm{Pr}_2+4t_c+4+160C_{31}+3)\le N\,C\,r\,b'\ell$. $\square$


## Références

- L. Alpöge, formalisation Lean 4, 20/11/2026 ; A. Sutherland, export de la preuve.
- M. O. Rubinstein (avec Claude Fable 5.2, Codex Astra 6.2, Gemini Carbon), *The Alpöge–Claude proof of the Riemann hypothesis explained for the Riemann zeta function*, version 2, 22/11/2026, § III.5–III.6.
- S. Slijepčević, *Outline of Alpöge's proof of the generalised Riemann hypothesis*, version 1, 21/11/2026, § 11.
- J. Adriazola, *On Alpöge's Proof of the Riemann Hypothesis*, 27/11/2026, § 12.2.
- V. Liu, *The Rhythm of Primes*, version 1.0.0, 27/11/2026, § 19.
- `preuve-modulo-certifies.md`, version 0.24, §§ B.4 à B.6 (document de travail non publié) ; carnet [`raccords.md`](analysis/raccords.md).
