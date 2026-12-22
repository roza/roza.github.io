# Lectures et contrôles sur l'export (expériences E1–E37, 25–29/11/2026)

Outil : `tools/trace_app.py` (graphe des applications instanciées), sur la base `export/out_sol` extraite de l'export du 21/11/2026. Chaque résultat se reproduit par la commande indiquée. Niveaux de raccord : 1 localisation, 2 instanciation, 3 typage (identité syntaxique ou égalité explicite), 4 reconstruction écrite, 5 explication. Aucune conversion définitionnelle n'est vérifiée par l'outil ; les identités annoncées sont des identités de nœuds ou de champs.

Les expériences E15 à E18 sont des **contrôles** plus que des raccords. Elles utilisent aussi `inertes.py` (clauses inertes), `occ.py` et `frontiere_donnees.py` (frontière en données), et `modmap_src.py` (fichiers source d'un export). E18 porte sur un autre export, celui de la preuve courte.

**Sommaire.**

| | Objet | Résultat en une ligne |
|---|---|---|
| Contrôle | `everyCharacter_of_row` | la même preuve remplit deux champs « littérature » |
| E1 | `key_identity5` | conversion par dépliage : les trois compensations |
| E2 | `goal_of_shape_of_hyps` | `HypsAlt` branche 40 certificats et 6 données |
| E3 | trois cartes | identité par construction (un seul champ `Bk`) |
| E4 | `gapA` → $G_\psi$ | identité `gmA_eq` et bornes individuelles |
| E5, bis, ter | gains `LinkG` | admissibilité (Théorème A) et rang $p$-adique `LPprime` |
| E6, bis | pages | étape « tuer, détecter » reconstruite |
| E7, bis | Ш → `LinkN` | le défaut local est un module de congruences |
| E8 | programme de flot | couches impaires |
| E9 | fonctionnelles CM | droite cible lue par tranchage arrière |
| E10, E11 | `LPprime` | assemblage reconstruit ; modules de Weyl et bases de poids |
| E12, E13 | `NoRel` | le paquet de Behrend est inerte ; l'hôte porte la propriété |
| E14 | Théorème B des arcs | coût quadratique des suites de lettres épaisses |
| E15 | clauses inertes | 5 729 théorèmes livrent une conclusion jamais lue |
| E16 | objections de Nielsen | géométrie vide, isolée derrière des propositions |
| E17 | record de comptabilité | les onze hypothèses = (A1)–(A7), (H) de Nelson ; (A4), (A5), (H) sortent de `LinkDIV` |
| E18 | preuve courte de Sernau | même architecture, noms nouveaux ; carte et poids par dossier |
| E19 | bilan original exact | la pente cible se compense ; `ErrX5at` est la somme des erreurs des entrées |
| E20 | bilan court exact | `star_inequality` est le modèle à trois réels de l'Atelier 6, nom pour nom |
| E21 | divergence | même rôle (covolume cible), deux producteurs : Arakelov contre déterminant de chaîne et Selmer |
| E22 | transformation recompilée | `Data.enough_forms` allégé de deux clauses inertes, recompilé par `lake` ; défaut de `inertes.py` corrigé |
| E23, E24 | hypothèses 8.3, 12.3 et proposition 12.4 d'[Ad] | appariées : intégralité du noyau, non-dégénérescence de Hecke, borne d'indice (`SelectionLemmas.Conclusion1`) |
| E25, E26 | divisibilité de la chaîne ; pentes | 10.3 à 10.5 identifiées ; 10.1, 11.3, 13.1, 14.2 dans leur forme ; 13.4, 14.5 identifiées |
| E27 | tailles archimédiennes | 15.3, 15.4, 15.6, 16.5 identifiées ; la formule de masse est un théorème de l'export |
| E28, E29 | Ш et places tordues | 17.3 et 17.10 identifiées ; l'entrée du défaut dans la pente de la cible localisée |
| E30 | dictionnaire des objets | échelles, rangs, places et poids d'[Ad] contre l'export |
| E31, E32 | budget, existence, renvois | structure des quantificateurs des quatre énoncés de budget ; inventaire des renvois d'[Ad] à son manuscrit |
| E33 | correction de E23 | le théorème 9.1 d'[Ad] est `kvalGe_gainA`, non `ThmAGauss` |
| E34 | types de l'inégalité des diviseurs | ce sont des caractères de torsion : ordre fini, triviaux sur $F$, modérés |
| E35 | définitions de l'inégalité des diviseurs | `idx`, `jw`, `lcv`, faits de base certifiés ; démonstration par une identité ([PMC] B.15) |
| E36 | énoncés de V. Liu | relus sur l'export raccourci et trouvés fidèles |
| E37 | divergence | torsion du $j$-ième relèvement : ξ dans l'archive, $\xi^j$ dans `grh-lean` |

Le tableau « Synthèse », en fin de document, donne le niveau atteint pour chaque raccord.

## Cas de contrôle : `everyCharacter_of_row`

`python3 -I tools/trace_app.py export/out_sol UpperTheory.FinalTheorems.everyCharacter_of_row --types`

Trois occurrences. Le constructeur anonyme de `OpenLiteratureStatements` reçoit `caraianiLocalGlobalDual := h`, `localLanglandsExists := recTExists`, `galoisRepOfPolarizedPairLit := h` : **la même preuve `h` (la ligne galoisienne) remplit deux champs « littérature »**, et `vwin_of_row h` en tire la borne de Ш. Niveau 3.

## E1. `key_identity5` (témoin)

`python3 -I tools/trace_app.py export/out_sol Formalism.LFunctionChainParameters.WeightedSlopeBounds.key_identity5 --types`

Le terme pose `h := Data.key_identity D C hv hf u0 hw`, puis conclut par `linear_combination h`. La conclusion de `key_identity` contient `abelian₂` et `L`, et un terme `2·logGam/(f·k)` ; celle de `key_identity5` contient `Lam5` et `La`. Après dépliage de `Lam5` et `abelian₂` (définitions lues par `show.py --value`), le terme `cCount·(La + m²La/k)` figure des deux côtés de `key_identity5` et s'annule : l'identité vaut pour toute valeur du champ `La` (champ 8 de `Data`, distinct de `L`, champ 7). La compensation effective est dans `key_identity` ; le passage est une **conversion par dépliage**, sans lemme d'identification nommé (cas 1 de suggestions7bis). Niveau 4.

## E2. `goal_of_shape_of_hyps` : comment `HypsAlt` instancie le mécanisme

`python3 -I tools/trace_app.py export/out_sol GlobalTheory.Fc.goal_of_shape_of_hyps --all --json …` puis `UpperTheory.Top.shape_closed_link_n_of_green`.

`goal_of_shape_of_hyps : TopShapeAlt V NR N G → V → NR → HypsAlt N … → G` est un **branchement pur** : l'hypothèse `t : TopShapeAlt …` se déplie en une fonction à 53 paramètres, appliquée aux champs de `HypsAlt`. 42 champs passent tels quels, sous leur nom ; `hDivG` et `hServ` passent par `Iff.mp`, `rRows` par `Closed.imp` ; 8 paramètres (`sel`, `selS`, `selP`, `selDH`, `selC`, `selB`, `hVC`, `nR`) sont construits à partir des deux champs de données `σ` et `𝒜` (sélections de familles). Le témoin de `TopShapeAlt` est fourni par `UpperTheory.Top.shape_closed_link_n_of_green : Green → TopShapeAlt True True (Closed LinkN) TopG`, qui distribue les paramètres aux théorèmes de liaison :

| Théorème de liaison | Conclusion (`Closed …`) | Champs de `HypsAlt` consommés |
|---|---|---|
| `link_alt_alt_bis` | `LinkS` | `sTy`, `sNG`, `sM`, `sLp`, `sO`, `h30`, `c30`, `hc30`, `hWu`, `hRF`, `hTF`, `hInstR` (théorème S) |
| `link_gl` | `LinkGLOBAL` | `hU`, `hG` (masses), `tie`, `hduty` |
| `closed_family_admissible_twist_link_alt` | `adm2` (parties quadratiques locales admissibles) | `aPt0`, `aPtTw`, `aPer0`, `aPerTw`, `aP10`, `aAtG`, `hServ` (lignes servies du Théorème A) |
| `closed_linkIRR_of_join_count` | `LinkIRR` | `cIc`, `hcI`, `irrC` |
| `closed_linkEta_of_duty` | `LinkEta` | `hduty` |
| `link_alt_alt_alt` | `SmallLevelRankEq` | `hLamP`, `hDivG`, `zL`, sélections |
| `link_brest_alt` | `RemainingDivisionBounds` | `rRows`, `tie`, `hRB`, `hDivG`, `hDcPtG`, sélections |
| `selection_closed_of_wu_decay_alt` | `ComplementCountFamily` | `hWu`, `hRF`, `jOn`, `selJ`, `rRows` |
| `wire_sel_alt` | `SingleMapCondition` | `hTw`, `hPA`, `hDivG`, `hDcPtG`, `selB` |
| `designExists_of_tuSize_aux4n_litThin` | `DesignExists` | `cT`, `hEx`, `hLit`, `hduty` |
| `Pk.Closed.sub`, `topDesWin` | — | `hTu`, `hn4` ; `nRest` |

Les champs se répartissent, d'après la sorte de leur type (`Prop` ou `Type`, lue sur le télescope de `HypsAlt.mk`), en **6 données** (`𝒜`, la classe de familles ; `σ`, la sélection ; `cT : ℝ → ℝ → ℝ` ; `c30 : List ℝ → CountingConstants` ; `selJ`, une sélection dépendante ; `cIc : ℝ`) et **40 certificats** (39 propositions, plus `nRest : N(…)` avec `N` à valeurs dans `Prop`). Correction (suggestions8, § 5) : une version antérieure annonçait 2 données et 44 certificats. Niveau 2 (instanciation complète) ; le sens de chaque lien reste à lire.

## E3. Le raccord des trois cartes (intégralité, hauteur, rang)

`show.py Formalism.HN.TheoremF` ; `revindex.py up Formalism.LFunctionChainParameters.MatrixLatticeEstimates.flat_lattice_theorem_holds` ; `trace_app.py … Formalism.MainNotions.Lnk.frame_at_of --callee joint_a_ramified_holds --implicit`.

Dans l'énoncé de `TheoremF`, **la même famille `B i : V i →ₗ W`** porte les trois propriétés : intégralité (`Submodule.map (B i) (N i) ≤ cc`), hauteur (`htMap (b i) (X i) b' X' (B i) ≤ h i`) et rang (la matrice `Ball i` est définie comme `Y'⁻¹ · toMatrix(B i) · Y i` en la place v, et entre dans la condition de corang `frK`/`frQ`). Le chemin d'usage est `TheoremF` ← `theoremF` ← `flat_lattice_theorem_holds` ← `ramification_condition_holds` ← `joint_a_ramified_holds` ← `frame_at_of` ← `frameF_of` ← … ← `link_gl`. Là où la donnée réelle entre (`frame_at_of`), `B` est instancié par **`DivData.Bk (D7.div D)`**, les réseaux sources par `HLat.L (DivData.Nu …)`, le réseau cible par `HLat.dualL (DivData.RR …)`, les hauteurs par `DivData.h`. `DivData.mk` a un seul champ d'applications : `Bk u : V(Nu u) →ₗ Dual(V RR)`, l'accouplement des périodes. Le raccord des trois cartes de [R2] est donc, dans Lean, **une identité par construction**, garantie par le typage (cas 1). La question mathématique restante n'est pas de raccorder trois cartes, mais de montrer que le `Bk` fabriqué satisfait les trois propriétés (`FrameReal_at`, `Lat_at`, `NuFull`). Par ailleurs, la fabrication impose explicitement une condition de carte unique sur les réalisations (`SingleMapCondition`, `IndefiniteRealisationBoundedRows.oneMap`, E2). Niveau 3.

## E4. De `gapA` à la majoration de $G_\psi$

`show.py UpperTheory.Comparison₂.core_gm Formalism.HC.EAtH.mk UpperTheory.Comparison₂.gmA_eq UpperTheory.Comparison₂.sigA_le UpperTheory.Comparison₂.charsA` ; `trace_app.py … core_gm`.

`core_gm` déduit `Level.Gm Λ x ≤ x^{1/2+(eD+eL+7)ε}` de `CoreAtH` (la borne de chaîne) et de `EAtH`, dont le constructeur exige : `o_eq` ; `KeptInXp`, `ExceptionalCharacterKept` (les caractères gardés du niveau sont dans le groupe de caractères de l'hôte) ; `Shares φ TT (x^{-1+ε})` (échantillonnage des classes par les colonnes selon `Frame.lam`, profil 4 : 3) ; `BoundedCharsPointwise` (bornes ponctuelles des caractères non gardés) ; `bdL` ($|L'/L(1,\chi)|\le C\log x$). La déduction tient en trois lemmes : `gmA_eq` établit que la combinaison produite par la somme sur les colonnes, pondérée par $1/(3o+1)$ sur les caractères gardés, est **identiquement** `Level.Gm Λ y` ; `sigA_le` borne les caractères parasites **un par un** par `EAtH.bdG` puis somme ($\le 4o\,x^{1/2+\varepsilon}$) ; `charsA` contrôle les caractères gardés. Il n'y a pas d'erreur de moyenne : la cible est la combinaison positive elle-même, sur laquelle Landau opère, et les parasites sont bornés individuellement. Niveau 3, avec une reconstruction écrite possible.

## E5. La fabrication des gains (`LinkG`)

`show.py Formalism.L2.G.linkG_fam_noKer Formalism.MainNotions.G.gam Formalism.MainNotions.G.cap Formalism.MainNotions.G.FirstTheoremAtFamily Formalism.MainNotions.G.SecondTheoremAtFamily --value` ; `trace_app.py … Formalism.L2.G.link_of_local_closed --callee …`.

`gam p = p/(p²−1)` ; `cap` est un seuil défini par blocs de segments, `A0 + Σ_{i<l}(coarseA − oEff)`. `linkG_fam_noKer` conclut `LinkG` de dix hypothèses : `SecondTheoremAtFamily` (une borne de valuation le long des orbites, `OrbitValuationBound`), `FirstTheoremAtFamily` (`Conclusion2Family`), `La > 0`, `Ce ≥ 1`, `CbLarge`, `TrivialStabiliserFiniteClasses`, `StdSubAt`, `Adm2F` (alimenté par les lignes servies du Théorème A, E2), `NPDescF`, `FamilyWindowLogBound`. Son unique consommateur, `link_of_local_closed`, les tire toutes d'**un seul paquet local `h`** par projections `And.left`/`And.right` ; les deux théorèmes viennent de `second_theorem_absolute_constant (extremal_projector_tools_of_loc h) (local_model_results h)` et de `first_theorem_threshold_functions (…, loc8All_of (…, local_model_results h, local_flatness_results h))`. Provenance établie (niveau 2) ; la réalisation mathématique des profils tronqués reste à lire dans ces trois familles de résultats locaux.

## E6. Les « pages »

`show.py GlobalTheory.T.recursive_page_lattice_bound GlobalTheory.RunJoin.PageOK Formalism.L2.Pj.recPJ --value`.

Une page est un **étage $j<m$** de la chaîne (`InR D j`, avec $j<$ `Ranks.m (D7.R D)`). `recPJ h j` construit la donnée d'étage (`PJ`) à partir d'un système `Pj.Top` : familles de poids `Wt D j`, points `PtA T j` au-dessus des places d'un corps de coefficients, images `imgV`, valuations `vAtV`. `recursive_page_lattice_bound` transforme, étage par étage, une condition de réseau `LatAt` en une borne de quotient `QAt` (constantes 7 et 4), sous `PageOK` ; la construction est récursive (`recB`). Niveau 2.

## E5 bis. La chaîne des gains, lue jusqu'au bout (niveau 2–3)

Outils : `show.py --value` (`OrbitValuationBound`, `aux₃`, `Conclusion2Family`, `Conclusion2`, `LPprime`, `LPprimeAt`, `OrbitHyp`, `IsGoodOrbit`, `UnramifiedQuadraticSetting`, `OrbitLatticeBounds`, `LatticeSandwich`, `LPBaseChange`, `SplitConstantsUniformBound`) ; `trace_app.py --reading` (`linkG_fam_noKer`) ; `revindex.py up` et `path` (`thmAGauss`).

**Les deux théorèmes de famille ont la même conclusion, `LPprime`.** Le second (`OrbitValuationBound`, via `aux₃`) et le premier (`Conclusion2Family`, via `Conclusion2`) concluent `LPprime p n' ι σ w r lam0 t D κ cStar`, dans un cadre `UnramifiedQuadraticSetting` (extension non ramifiée de $\mathbb Q_p$ de Frobenius σ, anneau $O$ d'uniformisante $w$ avec $|O/w|=p^{2n'}$). `LPprime` dit : pour tout réseau $L$ de $\mathbb Q_q^{m+1}$, il existe des **arêtes** $e_i$ aboutissant à $L$ (`IsEdge p n' r` : voisins de Hecke en $p$) et des fonctionnelles $F_i$ attachées à leurs sources, telles que (séparation) pour toute autre arête $e'$ de même source, `Re(e')` multipliée par $w^{c^*}$ tombe dans $F_i$, et (rang) l'accouplement entre les $F_i$ et l'espace cible est de rang $\ge(1-\kappa)\dim$ à la précision $p^D$ (`GoodRankK`). Les paramètres : troncature $t$, précision $D$, proportion κ, poids `lam0` sur $m+1$ étages, positions `TT`. Les hypothèses d'orbite (`OrbitHyp`, `IsGoodOrbit`) sont une condition de **pavage d'intervalles** le long de l'orbite de Frobenius (`GoodOrbitIntervalTileCondition`, `orbitWindowCount`), là où interviennent les ensembles sans relation courte.

**L'assemblage.** `OrbitLatticeBounds` affirme `LPprime` pour chaque mot $u$, chaque place $w$ de caractéristique $p$ et chaque position retenue $t_0$, avec $t=\lceil t_v\rceil$, $D=D_p$, $\kappa=\kappa_v$ ; il est produit par une **entrée de programmation linéaire** (`linear_programming_input_of_hypotheses`, à partir des deux théorèmes, `HypIAt`, `HypIIAt`) ; `LatticeSandwich` encadre le réseau, $\ell^{e_p}M_{\rm na}\subset M\subset M_{\rm na}$ ; `LPBaseChange` rend `LPprime` stable par extension finie des coefficients.

**Où entre le Théorème A.** `revindex.py path` : ni `local_model_results`, ni les deux théorèmes de famille n'utilisent `thmAGauss`. Son unique référent, `thmA_of`, sert `split_bound_eleven_one : SplitConstantsUniformBound 11 1` (pour toute donnée locale admissible, la conclusion du Théorème A avec une perte uniforme de constante 1, et un corollaire de constante 11). Cette borne est consommée par `sum_over_primes_service` → `closed_servF_of_servT_of_dGamSize` → `closed_family_admissible_twist_link_alt` (l'admissibilité `adm2` des lignes servies, qui alimente l'hypothèse `Adm2F` de `linkG_fam_noKer`), et par `rowTwU` → … → `hServ_of_linkR` (le champ `hServ` de `HypsAlt`). **Le Théorème A atteint donc `LinkG` par l'admissibilité, non par les théorèmes de rang.**

**Ce qui reste.** Les preuves de `LPprime` (premier et second théorèmes de famille, `local_model_results`, 1,26 M lignes en propre) et de l'entrée de programmation linéaire. Leur reconstruction demande la théorie des réseaux dans l'immeuble et des correspondances de Hecke en $p$.

## E5 ter. Le sens exact de `LPprime` (suggestions8, § 2)

`show.py --value --explicit` sur `GoodRankK`, `IsEdge`, `be`, `Re`, `Nsrc`, `Ntgt`, `Vsp`.

**Les arêtes.** `IsEdge p n' r e` : `src ⊂ tgt` sont deux réseaux, $p\cdot\mathrm{tgt}\subset\mathrm{src}$ et $[\mathrm{tgt}:\mathrm{src}]=p^{n'r}$. Ce sont des voisins de Hecke en $p$ (si le corps résiduel de $W$ a $p^{n'}$ éléments, ce que suggère le cadre sans que cela ait été vérifié, ce sont les sous-réseaux de codimension $r$ de $\mathrm{tgt}/p\,\mathrm{tgt}$ : les arêtes de type $r$ de l'immeuble de $\mathrm{GL}_{m+1}$).

**Les fonctionnelles.** Les $F_i$ vivent dans `Nsrc` (un réseau de polynômes en coordonnées de Weyl graduées, `Vsp`, dilaté par $w^{-t}$ et intersecté avec les `Re` des arêtes) ; la séparation demande $F_i\in w^{c^*}\mathrm{Re}(e')$ pour toute autre arête $e'$ de même source. L'accouplement est $\varphi_i(G)=G(p^{A_r}F_i)$ (`be`), pour $G$ dans le réseau dual cible `Ntgt(L)`.

**Le rang à précision.** `GoodRankK π A φ n D` : il existe $u:O^n\to A$ $O$-linéaire et $M$ à coefficients dans $O$ avec $M\,\Phi(u(x))=\pi^Dx$ pour tout $x$ ($\pi=p$ ici). **Lemme (démontré, niveau 4).** Pour $B=\Phi\circ u$ à coefficients entiers, la condition équivaut à : $B$ injective et ses $n$ facteurs invariants $s_i\le D$. Preuve par la forme de Smith (synthèse, § 3.5). Corollaire : $\operatorname{len}(\operatorname{im}B\bmod p^{D'})=\sum_i(D'-s_i)_+\ge n(D'-D)$ pour $D'\ge D$. `LPprime` demande $n\ge(1-\kappa)\dim$. **Non vérifié :** l'intégralité de l'accouplement réel ; sans elle, le lemme s'applique après mise à l'échelle.

**Ce qui reste.** La preuve de `LPprime` (rôle de `NoRel` et du pavage des orbites dans la séparation), et le programme linéaire d'`OrbitLatticeBounds` (variables, contraintes, certificat).

## E6 bis. Reconstruction de l'étape des pages (niveau 4, sur le corps commun ; voir la réserve et sa résolution)

Outils : `trace_app.py --outline --reading` (squelette et liste de lecture), `fiche.py`, `show.py --value`.

**Chaîne lue.** `recursive_page_lattice_bound := RunJoin.qAt_run` (alias). **Réserve (26/11).** La reconstruction suppose les fonctionnelles à valeurs dans des droites sur le corps de coefficients $K$. Si elles sont à valeurs dans des droites sur des extensions $K_{1,k}/K$, le noyau d'une fonctionnelle peut être de codimension $>1$ et l'argument du déterminant ne s'applique plus tel quel (contre-exemple : $x+\sqrt2\,y$ sur $\mathbb Q^2$). Il faut alors un corps commun avec détection après extension des scalaires, ou une famille stable par Galois. Voir la synthèse, § 5.5.

**Résolution (26/11).** `show.py --value` : `ArcCM.NumGood`, `DetectQ`, `KillQ`, `qbridge_of_numGood`, `Pj.QAt.QBridgeAt`, `FreeQuotientRank.KerCoreStatement`, `GaloisDescentStatement` ; `query.py deps` ; parcours de la valeur de `qbridge_of_numGood`. L'export fait la seconde réparation. `NumGood K₁ φ` porte sur `φ : V →ₗ[K] K₁`, $K_1$ quelconque, avec longueurs aux places $w$ de $K_1$ (indice de ramification) et normalisation par $[K_1:\mathbb Q]$. L'hypothèse de `qbridge_of_numGood` est : pour tout $F\notin W$, il existe $K_1$ et φ avec $W\le\ker\varphi$, $\varphi(F)\ne0$ et `NumGood`. Sa conclusion `QBridgeAt` fournit un $K_1$ **commun** et $\rho$ formes $K_1$-linéaires sur $K_1\otimes V$, de noyau commun exactement `baseSpan K₁ W`, avec les bornes locales et archimédiennes. Le passage se fait par `kerCore_holds : KerCoreStatement` (19 621 lignes propres). Pour une famille `Fam` de formes $V\to K_1$ qui s'annulent sur $W$, détectent sur $K$ et sont stables par plongement $e:K'\to K_1$, il existe $K_1$, $\rho$ et des $g_i\in$ `Fam` dont les extensions ont pour noyau commun $K_1\otimes W$, avec $\dim W+\rho=\dim V$. Ses dépendances : `IntermediateField.normalClosure`, `IsGalois.normalClosure`, `finiteDimensional_iSup_of_finite`, séparabilité, et `galoisDescent_holds : GaloisDescentStatement` (un sous-espace de $K_2\otimes V$ stable par Galois est `baseSpan` de ses $K$-points). La stabilité par plongement est démontrée dans `qbridge_of_numGood` (témoin `LinearMap.comp (AlgHom.toLinearMap e) f`). La reconstruction vaut donc sur le corps commun ; niveau 4 rétabli, sous cette forme. Non lus ligne à ligne : les preuves de `kerCore_holds`, `galoisDescent_holds` et `qat_of_bridge'`.

Le squelette de `qAt_run` montre que l'étape clé `key : QAt …` est justifiée par `quotientBound_of_kill_detect_constantRoom := ArcCM.qat_of_kill_detect` (alias), avec en entrée `ArcCM.Known` (le théorème CM, `arithmeticCMKnownTheorems_proof`). La liste de lecture de `qat_of_kill_detect` donne en propre `cmArcDatumFamily_functional_bounded_linear_on_cuspForms` (1,65 M lignes), `qbridge_of_numGood`, `qat_of_bridge'`, `room_of_bounds`, `log₂`, `NumGood`.

**Les objets, lus sur les définitions.** Un corps de nombres $K$ (`KO`) de degré $\delta$ ; l'espace $V$ des formes paraboliques de l'étage $j$ (`Cusp B j ka`) ; un réseau $M\subset V$ (`Mlat`, `LatAt` = `Submodule.IsLattice`) ; des tailles $S_\sigma(F)$ (`supN`) aux plongements $\sigma$, et $\mathrm{meanLogSup}(F)=\frac1\delta\sum_\sigma\log S_\sigma(F)$ ; un sous-espace $W$ (`MggK`) ; le quotient $Q$ (`Qm`), de rang $\rho$ (`rhoP`). `KillQ` et `DetectQ` disent ensemble que $W$ est **exactement** le noyau commun des fonctionnelles « coefficient du jet en un point CM » (`cfOf` d'une donnée d'arc). `NumGood(M,S,\mathfrak b,C_{\rm arch},B_{\rm deg},K_1,\varphi)` dit qu'il existe une droite hermitienne $N$ sur $K_1\supset K$, de degré normalisé $\le B_{\rm deg}$, telle que $\varphi(M)\subset\mathfrak b^{-1}I_N$ (en chaque place finie, avec l'indice de ramification) et $\|\varphi(F)\|_{N,\sigma}\le e^{C_{\rm arch}}S_\sigma(F)$.

**Proposition.** Supposons : (i) pour tout $F\in V\setminus W$, il existe $\varphi$ nulle sur $W$, avec $\varphi(F)\ne0$, satisfaisant `NumGood` pour les mêmes $\mathfrak b=\prod\lambda^{b(\lambda)}$, $C_{\rm arch}$, $B_{\rm deg}$ ; (ii) $\frac1\delta\sum_\lambda b(\lambda)\log N\lambda$ est borné. Alors, pour toute famille $t_1,\dots,t_\rho\in M$ dont les images engendrent $V/W$, le quotient $Q/\langle t_i\rangle$ a des longueurs locales $\ell_\lambda\le n(\lambda)+\rho\,b(\lambda)$, avec
$$\frac1\delta\sum_\lambda n(\lambda)\log N\lambda\;\le\;\sum_{i=1}^\rho\Big(\mathrm{meanLogSup}(t_i)+C_{\rm arch}+B_{\rm deg}+\tfrac12\log\rho\Big).$$

*Démonstration.* Choisissons, par (i) et par récurrence, $\varphi_1,\dots,\varphi_\rho$ nulles sur $W$ et linéairement indépendantes sur $V/W$ (si $\rho=0$ il n'y a rien à démontrer ; sinon, prendre $F_k\in\big(\bigcap_{l<k}\ker\varphi_l\big)\setminus W$, non vide par le théorème du rang, et la fonctionnelle que (i) lui associe ; correction suggestions8, § 4.3). L'application $\Phi=(\varphi_k)$ est injective sur $V/W$, donc sur $Q$, et la matrice $A=(\varphi_k(t_i))$ est inversible. Soit $\Delta=\det A$, section non nulle de la droite $\bigotimes_kN_k$ (sur un corps $K'$ contenant les $K_{1,k}$), de degré normalisé $\le\rho B_{\rm deg}$. Aux places finies, $\Phi(Q)\subset\bigoplus_k\mathfrak b^{-1}I_{N_k}$, donc la longueur de $Q/\langle t\rangle$ en $\lambda$ est au plus celle de $\bigoplus_k\mathfrak b^{-1}I_{N_k}/\Phi\langle t\rangle$, c'est-à-dire $\mathrm{ord}_\lambda(\Delta)-\mathrm{ord}_\lambda(\bigotimes I_{N_k})+\rho\,b(\lambda)$ ; on pose $n(\lambda)$ égal aux deux premiers termes. La formule du produit pour la section $\Delta$ donne $\frac1\delta\sum_\lambda n(\lambda)\log N\lambda=\widehat{\deg}_n(\textstyle\bigotimes N_k)+\frac1\delta\sum_\sigma\log\|\Delta\|_\sigma$. Le premier terme est $\le\rho B_{\rm deg}$. Pour le second, l'inégalité de Hadamard majore $|\det A|_\sigma$ par le produit des normes euclidiennes des colonnes, chacune au plus $\sqrt\rho\max_k\|\varphi_k(t_i)\|_\sigma\le\sqrt\rho\,e^{C_{\rm arch}}S_\sigma(t_i)$ ; en moyennant sur $\sigma$, $\frac1\delta\sum_\sigma\log\|\Delta\|_\sigma\le\sum_i(\mathrm{meanLogSup}(t_i)+C_{\rm arch})+\frac\rho2\log\rho$. $\square$

**Correspondance avec Lean.** L'hypothèse de `qbridge_of_numGood` est exactement $\mathrm{PPv}(C_h)\,\mathrm{size}+C_{\rm arch}+B_{\rm deg}+\frac12\log\rho\le\mathrm{PPv}(C_c)\,\mathrm{size}$ (borne par vecteur de la proposition), avec la borne des dénominateurs $\frac1\delta\sum b\log N\lambda\le\mathrm{PPv}(C_c)\,\mathrm{size}$ ; la conclusion de `QAt` est la forme intégrée, $\frac1\delta\sum n\log N\lambda\le\rho\,\mathrm{PPv}(C_c)\,\mathrm{size}$. Dans `qat_of_kill_detect`, $C_c=C_h+3C_0+C_d$ : $C_h$ pour les hauteurs des $t_i$, $3C_0$ pour les trois bornes de `RoomAt` ($C_{\rm arch}$, $B_{\rm deg}$, et discriminant plus $\log n$), $C_d$ pour $\log\dim$ (la perte de Hadamard). **La preuve Lean de l'étape déterminant (`qat_of_bridge'`, 186 k lignes) n'a pas été lue** : la proposition démontre la même conclusion à partir des mêmes hypothèses, ce qui suffit pour un niveau 4, sans affirmer que Lean suit ce chemin.

**Ce qui reste.** L'existence de fonctionnelles CM numériquement bonnes, avec $B_{\rm deg}$ relié à $\tfrac12\log\Omega$ par le théorème CM : c'est `cmArcDatumFamily_functional_bounded_linear_on_cuspForms` (1,65 M lignes) et `numGood_of_famQ`. La troisième articulation se réduit donc à cette existence.

## E7. Comment Ш entre dans `LinkN`

`show.py UpperTheory.GalC.linkN_of_twGood_galoisPreconditions GlobalTheory.NLink.ExtraAlt Formalism.MainNotions.PairedCharacterCondition.PairedCharacterConditionAlt Formalism.MainNotions.TwistedPlaces.vvTerm Formalism.MainNotions.TwistedPlaces.etaSum_le`.

μ_w est le champ 15 de `Rows.Data` (`muAt`, un uplet par place). `linkN_of_twGood_galoisPreconditions` prend le paquet `NLink.Hypotheses₂` et construit, pour chaque donnée coupée par un caractère (`cut D c`), une borne `ExtraAlt` = `CommutingEndomorphismCondition` ∧ `PairedCharacterConditionAlt`. Cette dernière porte sur les places locales dont la caractéristique ℓ est l'un des deux premiers de l'hôte $g(k)$, avec des représentations à valeurs dans GL, une décomposition semi-simple, des conditions de taille et la **finitude de `shaLen`** pour toutes les torsions $e<t$. `vvTerm(D, ℓ) = Σ_{e=1}^{t−1} shaLen(ℓ, e)·log ℓ` est indexé par **le premier ℓ**. La conclusion de `etaSum_le` majore la masse des places tordues de l'étage $j$ par des termes de taille, une somme sur l'**image** des places tordues par la caractéristique résiduelle (chaque ℓ compté une fois, avec `log ℓ · lamG(ℓ)`), et **`dZ0(j) · Σ_ℓ vvTerm(D, ℓ)`**. Ш entre donc une fois par premier, avec un **facteur de multiplicité explicite** `dZ0(j)` : ce n'est pas une injection conjointe des défauts locaux, mais un regroupement par caractéristique résiduelle avec multiplicité payée (deuxième scénario de suggestions7, § 4.1). Niveau 2 ; le lien entre un défaut local et les longueurs de Ш reste dans la preuve de `PairedCharacterConditionAlt`.

## E7 bis. Le défaut local est un module de congruences

Outils : `fiche.py Formalism.BasicNotions.NData`, `show.py --value` (`NData.etaLoc`, `MtUp`, `MtLow`, `mult`, `PairedCharacterConditionAlt`, `rhs`, `SizeData₂.dZ0`, `TwistedPlaces.etaSum`), `trace_app.py --reading` (`exists_const_tieChi_bound_of_facts`, alias `ExtraFromFacts.main_alt_alt` ; `exists_bound_tieChi_of_prints`, alias `NormFromFacts.main_alt_alt`).

**La donnée locale (`NData`, 81 champs).** Chaque indice local `i` est une place tordue $w(i)$ d'un étage $j(i)$, de caractéristique $\ell(i)$ (`w_l`, `mu_w`, `w_tw`). Il porte un anneau de valuation discrète complet $O$ fini sur $\mathbb Z_\ell$ ; une algèbre de Hecke locale $T\subset O^X$ ($X$ fini : les systèmes propres), engendrée par des opérateurs aux places décomposées hors de $S\cup Q$ et de ℓ ; un $O$-module libre $M_t$ sur lequel $T$ agit fidèlement, avec un réseau $L$ (`MtIn`) comparé à celui de la ligne tordue (`prMt`) ; des caractères galoisiens $\chi_c=\chi_1\cdot\mathrm{cyc}^{-(c-1)}$, $1\le c\le t$ (torsions de Tate) ; des ensembles $Z\supset Z_{\rm good}\subset X$ et des multiplicités de Hecke `mult`.

**Le défaut (niveau 4).** `etaLoc(i)` est la longueur de `MtUp/MtLow`, avec `MtLow` $=L\cap E_{\rm good}$ et `MtUp` $=E_{\rm good}\cap(L+E_{\rm bad})$, où $E_{\rm good}$ et $E_{\rm bad}$ sont les sommes d'espaces propres des systèmes de $Z_{\rm good}$ et de son complémentaire. `MtUp` est l'image de $L$ par le projecteur sur $E_{\rm good}$ parallèlement à $E_{\rm bad}$ : `etaLoc` est le **module de congruences** de Ribet et Wiles, qui mesure les dénominateurs de ce projecteur. Modèle : pour $T=\begin{pmatrix}0&1\\0&\ell\end{pmatrix}$ sur $L=\mathbb Z^2$, $E_{\rm good}=\mathbb Q(1,\ell)$, $E_{\rm bad}=\mathbb Q(1,0)$, la projection de $L$ est $\mathbb Z(1/\ell,1)$, $L\cap E_{\rm good}=\mathbb Z(1,\ell)$, et le quotient est $\mathbb Z/\ell$ : $\eta=1=v_\ell(\ell-0)$.

**La borne locale (niveau 3).** `PairedCharacterConditionAlt` conclut $\mathrm{etaLoc}(i)\le\sum_{\pi\in Z_{\rm good}}\mathrm{mult}(\pi)\cdot\mathrm{rhs}(\pi)$, où `rhs` contient $\sum_{0<e<t}\operatorname{len}\text{Ш}(\ell,e)$ et des termes locaux (`sPi`, $v_\ell(h_E)$, `vdel`, une somme sur $Q(i)$, des termes en $f$, $n_V$, $r$). Les hypothèses : ℓ est l'un des deux premiers de l'hôte, représentations galoisiennes $\rho$ attachées aux systèmes propres, décomposition semi-simple, conditions de taille, finitude des longueurs de Ш. **Comptabilité** : `etaSum(j)` $=\sum_{w\ \text{tordue}}\mathrm{lwP}(w)\,e_w\,\mathrm{etaJ}(j,w)$, et `dZ0(j)` est la dimension de l'espace de formes de l'étage $j$, qui majore la multiplicité totale : d'où le facteur $d_{Z_0}(j)$ devant $\sum_\ell\mathrm{vvTerm}(\ell)$ dans `etaSum_le`. Les normalisations des poids `lwP` n'ont pas toutes été vérifiées.

**Le mécanisme (niveau 1–2).** La preuve de la borne passe par `conclusion41_of_pAdicHodge_alt` (4,7 M lignes : comparaison de Wach et Bhatt–Scholze, Fontaine, « congruences de type premier ») et `no_cut_passes_of_artin_reciprocity` (1,2 M). C'est le schéma de la méthode de Ribet ⟦I⟧ : des congruences entre systèmes propres produisent des classes de cohomologie galoisienne dans des torsions de Tate, dont la théorie de Hodge p-adique contrôle les conditions locales en ℓ ; la borne de Ш (`VWin`) majore alors le module de congruences. Non reconstruit.

## E8. Le programme de flot des couches impaires (niveau 4)

`show.py --value` : `Formalism.BasicNotions.lpFeasible`, `lpF`, `FactLpF`, `Formalism.IncomingBounds.{IsFlow, maxFlow, flowVal, Fnum, gam, rho, oddLevels}`, `Formalism.L2.FormalSeriesBounds.LemmaFe` ; `revindex.py refs lpF`.

**Le programme.** Sur une orbite de Frobenius de longueur $d$ (positions $s\in\mathbb Z/d$), avec des capacités $D_s\ge0$ et un premier $l$, un flot est une famille $x_{s,i}\ge0$ indexée par la position et une **couche impaire** $i<d$, telle qu'en chaque position $\sum_i l^ix_{s,i}+\sum_ix_{s-i,i}\le D_s$ : une couche $i$ lancée en $s$ pèse $l^i$ en $s$ et $1$ en $s+i$. `maxFlow` est le supremum de $\sum x$ ; `lpF` $=\gamma(l)\sum_sD_s-\text{maxFlow}$, avec $\gamma(l)=l/(l^2-1)$, le taux du Théorème A.

**Son rôle.** Dans le corollaire du Théorème A (`Loc.Cor2`, consommé par `corollary_split_eleven_one`), la conclusion `KvalGe` minore une valuation par $\sum\mathrm{baseTerm}+\mathrm{lpF}(l,d,s\mapsto(k-1)w_s)-\text{pertes}$ : `lpF` est un **gain**, le gain brut diminué d'un coût de troncature qui est **exactement l'optimum d'un programme de flot** sur l'orbite. `lpF` sert aussi de « contenu inerte » (`InertContent.orbit`, `FInert_le`). Le théorème nommé `linear_programming_input_of_hypotheses` est, lui, un simple empaquetage des deux théorèmes de famille ; il n'utilise pas `lpFeasible`.

**Lemme (`LemmaFe`, reconstruit).** Si $l\ge2$, $d\ge2$ pair et $D_{a'}\le l\,D_a$ pour tous $a,a'$, alors $\text{maxFlow}=\frac{\sum_sD_s}{l+1}$, donc `Fnum` $=$ `lpF` $=\frac{\sum_sD_s}{l^2-1}$. *Démonstration.* Majoration : en sommant les contraintes, $\sum_{s,i}(l^i+1)x_{s,i}\le\sum D$, et $l^i+1\ge l+1$. Égalité : on n'utilise que la couche 1 et l'on sature, $l\,x_s+x_{s-1}=D_s$ sur le cycle ; pour $d$ pair, $x_s=(1-l^{-d})^{-1}\sum_{k<d}(-1)^kD_{s-k}l^{-(k+1)}$, somme alternée de termes décroissants exactement sous la condition d'équilibre, donc $\ge0$ en groupant par paires. Vérifié en fractions exactes sur 400 cas aléatoires ; sans équilibre ($D=(10,1,10,1)$, $l=2$), la construction donne des $x_s<0$.

## E9. La droite cible des fonctionnelles CM (niveau 3)

`trace_app.py --reading` et `--slice` sur `GlobalTheory.ArcCM.numGood_of_famQ` ; `show.py --value` : `CMIn.valLine`, `valLine_ndeg_le`, `Formalism.L2.LamCM.pDeg`, `GlobalTheory.LamF.LamDegSt`.

**Les obligations de `NumGood`** (liste de lecture de `numGood_of_famQ`) : la droite cible (`CMIn.valLine`, `valLine_ndeg_le`, `lamDegSt_logOm₂`, `cmValueLine_length_conj_eq`) ; l'intégralité aux places finies (`cmArcDatum_functional_finite_integrality_bound`, 1,14 M lignes) ; la norme archimédienne (`RunNum.arch_all`, 318 k).

**La fonctionnelle** (tranchage du témoin) : $\varphi=\psi\circ\iota$, où $\psi$ est définie sur un espace de **sections** (`sec`) et $\iota$ l'inclusion des formes paraboliques (`cutR ≤ cusp ≤ sec`) ; les sections sont celles d'un fibré en droites sur une variété abélienne polarisée (`Semi.LB.Sec (PolAV.L …)`), évaluées en jet le long d'un « arc » en un point CM (`ArcIn`).

**La droite cible.** $\mathrm{valLine}(s,\mathrm{mo},n)=(T_l^\vee)^{\otimes n}\otimes\big(\bigotimes_v\mathrm{line}(s,v)^{\otimes\mathrm{mo}(v)}\big)^\vee$, où `mo` est le multi-indice du jet sur les directions $v$ et `line(s, v)` les droites propres. **Borne** (`valLine_ndeg_le`, sous `LamDegSt` et $La\ge1$) : $\mathrm{ndeg}\le\big(\mathrm{pDeg}(\log\Omega)+\tfrac12\log La\big)\big(\sum_v\mathrm{mo}(v)+\tfrac{[E:\mathbb Q]}2(p+q)\,n\big)$, avec $\mathrm{pDeg}(\log\Omega)=\frac{1+|\log\Omega|}2$ ; `LamDegSt` donne à chaque droite élémentaire le degré normalisé exact $\log\Omega/2$. La structure de la borne suit des identités de tensorisation (additivité) et de dualité (signe) ; la borne n'utilise que la **taille** $|\log\Omega|$, la compensation exacte du terme principal étant faite ailleurs (`MAIN`). Non lu : `ndeg_line_option_le`, l'intégralité et la norme.

## E10. La preuve de `LPprime` (assemblage : niveau 4 ; rang par arête : niveau 2)

`revindex.py refs LPprime LPprimeAt RhoL RhoLowerBoundLargeConductor RestEdgeCount` ; `show.py --value` : `RestEdgeCount`, `RhoLowerBoundLargeConductor`, `RhoL`, `dL`, `gaussianNumber`, `RhoGE`, `JSmith`, `isUnit_det_of_one_add`, `goodRank_core`, `CloudLowerBoundWeyl`, `CloudWeightLowerBound`, `ResidueClassCount`, `WeylV`, `IsBaseWeight`, `flatW`, `kappaOneExponent` ; `trace_app.py --reading rho_lower_bound_of_edge_count`.

**Trivialités.** `lpprime_of_one_le` : si $\kappa\ge1$, `LPprime` vaut ; `LPprime_mono_kappa` : monotonie en κ. `jSmith` : `LPprime` entraîne `JSmith` — pour tout réseau $L_v$, une base $b$ du réseau dual cible et un ensemble « mauvais » d'au plus $\kappa\dim V$ indices tels que $p^Db_a$ soit dans le span des fonctionnelles pour tout $a$ hors de cet ensemble.

**Assemblage (`rho_lower_bound_of_edge_count : RestEdgeCount → RhoLowerBoundLargeConductor`, reconstruit).** (1) `RestEdgeCount` : tout réseau $L$ de rang $k$ reçoit au moins $\frac{q^k-1}{q-1}$ arêtes de type 1 (`gaussianNumber`), $q=p^{n'}$ — le nombre d'hyperplans de $\mathbb F_q^k$, classique. (2) `RhoL` demande, **pour chaque arête**, un accouplement de rang $\ge X=(1-\kappa)\,d_L$ à la précision $D$, avec $d_L=\dim V/\frac{q^{m+1}-1}{q-1}$ (`dL`) ; `RhoGE` : il existe $n\ge X$ facteurs invariants $\le D$ (`FactorsLE`). (3) Les rangs s'additionnent : si les blocs diagonaux s'écrivent $P_e\,\mathrm{diag}(z)$ avec $P_e$ inversible et $v(z)\le D$, et si la séparation rend les blocs croisés divisibles par $w^{c^*}$ avec $c^*>8D$, la matrice globale est $P\,\mathrm{diag}(z)$ avec $P$ congrue modulo l'idéal maximal à une matrice diagonale par blocs inversible, donc $\det P$ inversible (`isUnit_det_of_one_add`) ; `goodRank_core` donne alors `GoodRankK` avec $M=\mathrm{diag}(z')P^{-1}$, $z'z=p^D$. Le rang total est $\ge\frac{q^{m+1}-1}{q-1}\cdot(1-\kappa)d_L=(1-\kappa)\dim V$.

**Rang par arête (niveau 2).** Il est obtenu par une **récurrence sur le plus haut poids** λ (`CloudWeightLowerBound`, `CloudLowerBoundWeyl`, `ResidueClassCount`, à partir de `cloud_prop_of_maps_retraction_basis` et de `tensor_bound_of_order_bound`) : on passe de poids « plats » $\lambda_s=(A_s,0,\dots,0,-B_s)$ (`flatW`) et de leurs translatés par $2c$ aux poids de base (`IsBaseWeight` : en $s\in TT$, $\lambda_s=(a_s,\text{coefficients}\le c,-b_s)$ ; hors de $TT$, coefficients $\le c$), au prix d'une précision $D\mapsto2D+|TT|\lceil r^2\,\mathrm{lgA}(p,a,r)\rceil$ (`kappaOneExponent`) et d'une séparation $c\mapsto c-2|TT|c_{\rm cl}$. Les dimensions sont comparées par la **formule de dimension de Weyl** pour $\mathrm{GL}_{m+1}$ (`WeylV` : $\dim V(\lambda)=\prod_s\prod_{i<j}\frac{\lambda_{s,i}-\lambda_{s,j}+j-i}{j-i}$). Les grands coefficients $a_s$, $-b_s$ du plus haut poids, aux positions retenues, rappellent la paire $(a,b)$ de la troncature de Riesz ⟦I⟧ (non suivi jusqu'aux paramètres d'échelle). Le rôle de `NoRel` n'apparaît pas sur ce chemin ; `TT` y est le support du poids.

**Ce qui reste.** Les lemmes du « nuage » (`cloud_prop_of_maps_retraction_basis`, 98 k lignes ; `tensor_bound_of_order_bound`, 46 k) : la divisibilité des accouplements sur les modules de Weyl entiers.

## E11. Le rang par arête : modules de Weyl et bases de poids (niveau 3)

`show.py` : `cloud_prop_of_maps_retraction_basis`, `tensor_bound_of_order_bound`, `BePerfect`, `DualHeightBasis`, `DualHeightInclusion`, `LatRetract`, `RestOrdBound`, `elementary_divisor_basis`, `HL`, `dualWeyl`, `edgeLat`, `order` ; `revindex.py refs DualHeightBasis BePerfect` ; listes de lecture.

**Les deux lemmes du « nuage » sont conditionnels** : ils réduisent le rang par arête à des hypothèses nommées (`RestCloudMaps`, `LatRetract`, `BePerfect`, `DualHeightBasis`, `RestTensor`, `RestOrdBound`, `DualHeightInclusion`), et ne possèdent en propre qu'un comptage (`cloud_count`) et des changements d'échelle (`nu_scale`, `mu_scale`, `dual_bases`). Ces hypothèses sont fournies par le **modèle local** (`Formalism.L2.G.Model.dualHeightBasis`, `Model.bePerfect`, regroupés dans `Loc6`, `Loc8All` : les `local_model_results` de E5).

**Les objets.** `dualWeyl R r n ν` est le sous-module des polynômes en les coefficients d'une matrice, homogènes de poids ν, **invariants par les opérations d'addition de colonnes** (`colAddGen`) : la réalisation classique du module de Weyl dual $H^0(\nu)$ par invariants unipotents, valable sur tout anneau. `HL(L)` est le produit tensoriel, sur les positions $s$ de l'orbite de Frobenius, de ces modules tordus par $\sigma^s$ (`extO … s`) : $V(\lambda)=\bigotimes_sH^0(\lambda_s)^{\sigma^s}$, réalisé sur le réseau $L$.

**La base commune d'une arête** (`DualHeightBasis`, prouvé par `elementary_divisor_basis` à partir d'une base adaptée à l'arête, `edgeLat`, et d'une base de produit tensoriel, `ten_basis`) : il existe une base $(x_i)$ de `HL(src)` et des exposants $\pi_i$ tels que $(p^{\pi_i}x_i)$ soit une base de `HL(tgt)`, $(w^{\pi_i}x_i)$ une base de `HLe(e)`, et $(w^{\pi_i-A_r}x_i)$ une base de `Re(e)` (`order` $=A_r-\pi$). Lecture ⟦I⟧ : dans une base de tgt adaptée, src $=\mathrm{diag}(p^{\varepsilon_j})\cdot$tgt, la dilatation agit diagonalement sur des vecteurs de poids, d'exposant l'accouplement du poids avec $\varepsilon$.

**Le rang par arête** revient alors à compter les vecteurs de cette base dont l'exposant tient dans la précision (`cloud_count`), et à comparer ce nombre à la dimension par la formule de Weyl ; l'accouplement entre réseaux duaux est parfait (`BePerfect`). Non lus : `cloud_count` et `ten_basis`.

## E12. Le rôle de `NoRel` : pas trois places épaisses consécutives (niveau 4 pour l'énoncé)

`revindex.py refs NoRel`, `up dropping_proposition_holds` ; `show.py` : `Host.second_set_no_relation`, `UnusedSlot33.no_three`, `Conclusion5`.

**Où.** `NoRel` sert à la construction de l'hôte (`hostOfFieldOf`, `hostThickExists`, champ `Host.second_set_no_relation : NoRel T2 Lw`), aux orbites épaisses du repère, et à `dropping_proposition_holds`, dont la chaîne d'usage est `field_lemmas_except_seven` → `linkG_fam_noKer`. *Corrigé en E13 : cette dernière chaîne est formelle, la clause n'y est jamais projetée.*

**Quoi.** `Conclusion5` fournit, pour tout $L_w\ge2$, un ensemble $T_2$ de positions : (i) majorées par $n_0/(4L_w)$ ; (ii) de **densité de Behrend**, $|T_2|\ge n_0\exp(-C\sqrt{\log n_0\log L_w})/L_w$ ; (iii) sans relation à trois termes ; (iv) pour tout translaté de $T_2$ et toute orbite $t+i\,h$ : si l'ordre de $h$ dépasse $4L_w$, **toute fenêtre de $L_w$ pas consécutifs contient au plus deux points** ; sinon, l'orbite entière en contient au plus un. `no_three` le dit négativement : trois puissances consécutives $\varphi^i\tau$, $\varphi^{i+1}\tau$, $\varphi^{i+2}\tau$ ne tombent pas toutes sur des places épaisses. La clause (iv) est exactement le lemme d'orbite de la synthèse (§ 3.5), dont la démonstration est celle que la synthèse donne.

**Ce qui reste.** Voir E13.

## E13. Où sert vraiment `NoRel` : le paquet de Behrend est inerte, l'hôte porte la propriété (niveau 3)

`trace_app.py --all --json linkG_fam_noKer`, `stabF`, `stabiliser_family_of_column_lemma` ; `show.py --value stabiliser_family_of_definite` ; `revindex.py refs Conclusion5 Host.second_set_no_relation`, `up LongWindow.main long_clusters inert_nothree_nonthick NLinkClose.main_alt_alt` ; `fiche.py WordsB`.

**Le paquet `field_lemmas_except_seven` est déstructuré mais presque pas lu.** Ses deux consommateurs sont `linkG_fam_noKer` et `stabF` (aucun autre consommateur de `Conclusion5`, établi par `revindex`). Dans `linkG_fam_noKer`, la locale `h59` qui le porte n'a **qu'une** occurrence : `And.left (And.right³ (h59 D sc))`, soit `Conclusion4 D 100`, qui devient `hO : FamilyGlobalOrderEstimate Fm 100` (ordres 2-adiques des `hOf l`, sommes $\sum\log l/l^2$). Dans `stabF`, le paquet est reconditionné en `Conclusion₂` (avec `division_rows_rational_lattice`) et transmis, par `stabiliser_family_of_column_lemma`, à `stabiliser_family_of_definite`, qui n'en extrait **que** `division_rows_rational_lattice` (`And.left (And.right⁷ (h x hx1 i))`). **`Conclusion5` (Behrend, `NoRel`, fenêtres) et `TorusPairsWithVariant` sont démontrés, dans la fermeture, mais jamais projetés** : leur contenu ne sert pas. Ceci corrige E12, qui plaçait `dropping_proposition_holds` sur le chemin des gains.

**Le canal effectif est le champ de l'hôte.** `Host.second_set_no_relation : NoRel T2 Lw` est consommé par `LongWindow.main` : sur toute orbite $\tau\varphi^i$ d'ordre $>4L_w$, le prédicat « place épaisse » vérifie `WindowTwo` (pas trois points dans une fenêtre de $L_w$). De là, deux lemmes :

- `long_clusters` (orbite longue) : pour $1\le j$, $2j+2\le L_w$, les lettres épaisses se groupent en **grappes** (`Clusters`) : chaque lettre épaisse appartient à une unique paire $\{x,\,x+\mathrm{sp}(x)\}$ (ou singleton), avec $\mathrm{sp}(x)\le j$, aucune lettre épaisse strictement entre, et **aucune dans les $j$ lettres qui précèdent** $x$ ;
- `inert_nothree_nonthick` (premier inerte, signe $-1$) : `NoThree` et au moins une lettre non épaisse.

Ces propriétés deviennent les hypothèses des **mots de page** (`pageWord` : sur l'orbite, une lettre par place avec un marquage et une taille `szT`) et des **mots récursifs** (`recWord`, `WordsB` : grappes de profondeur $j_A$, marge $C(j_A+1)(w+S+\eta+1)\le b$) ; la profondeur vaut $\mathrm{depth}(l)=\min\{j : l_A\le(l-1)^j\}$, et `HypA` exige $40(j+1)(G+1)\le b$ dès qu'une lettre est épaisse. La chaîne d'usage remonte par les jonctions B, C, D (`RecS.fam_jointBCD_closed_alt`) à **`NLinkClose.main_alt_alt`** (conclusion `ConclF`), puis à `GalC.linkN_of_twGood_galoisPreconditions` et à `nonempty_hyps_definite_side_of_closed_bound` → cœur. **La propriété de fenêtre sert donc la branche `LinkN` (côté Galois), non `LinkG`.**

**Ce qui reste.** La correspondance entre le marquage des lettres du mot (`pos ε`) et les places épaisses de l'hôte, et le lemme combinatoire sur les mots qui convertit grappes et marge en borne (consommateur de `WordsB`).

## E14. Le lemme sur les mots : le Théorème B (niveau 3)

`revindex.py refs WordsB Clusters HidaSetting`, `up thmB_at` ; `show.py` : `jointB_of_large`, `JointB`, `WordBase` (`fiche.py`), `wordConditions_common_natural_representation`, `cyclicWordMarkedClusters_letterwise`, `thmB_at`, `ThmB`, `arcOf`, `Thick`, `Alt`, `Sg`, `arc_proposition_alternative`.

**Conditionnement.** `jointB_of_large` produit `JointB` : pour toute place inerte $l\ge11$ de l'hôte et toute place $w\mid l$, $K_w$ est non ramifié, et il existe un mot `Wd` sur l'orbite du Frobenius (`recWord`) avec sa base (`WordBase` : non-ramification, degré, scindage, réseaux $T_1$ ⊂ sommes de duaux tordus, $T_2$ dual tordu de la représentation galoisienne), la marge $C_2(j_A+1)(w+S+\eta+1)\le b$, et les grappes de profondeur $j_A$. Le mot est produit par `wordConditions_common_natural_representation` ; les grappes viennent de `long_clusters` (E13) par `cyclicWordMarkedClusters_letterwise` (une lettre marquée est isolée sur $j$ pas, ou bien a une seule voisine marquée à distance $d\le j$, isolée sur $d+j$ pas).

**Le Théorème B** (`N.Ln17.thmB_at`, 2,7 M lignes ; énoncé `ThmB`). Une lettre est *épaisse* si sa taille tombe dans la bande $[b,\,b+\eta]$ (`Thick`). Pour un morphisme $F:T_1\to T_2$ de réseaux cristallins dans le cadre de Hida (modules de Wach), $l\ge11$, $20w,20\eta,20S\le b$ et au moins une lettre non épaisse, avec $h=h_B$, $r=\operatorname{rg}T_2$, $\mathrm{lg}=\log_l(2h)$ :

- si les orientations alternent (`up`) et qu'il n'y a jamais **trois lettres épaisses consécutives** (`Alt`), l'exposant de $F$ (`ColLeR`) est au plus $C(n+1)\,r\,\big(h/l^2+(w+\eta)/l+S+1+\mathrm{lg}+\eta\cdot\mathrm{band}\big)+C\,n\,m\,e'$ ;
- si l'orientation est constante et qu'il n'y a jamais **$R$ lettres épaisses consécutives**, même borne avec $R^2(S+1+\mathrm{lg})$ à la place de $S+1+\mathrm{lg}$.

**Mécanisme.** L'orbite est découpée en **arcs** (`arcOf`) : un arc se termine à une lettre $c$ suivie d'une lettre non épaisse et remonte jusqu'à la lettre non épaisse précédente ; sa longueur est donc 1 + le nombre de lettres épaisses consécutives. La proposition des arcs (`arc_proposition_alternative`, avec les cas de longueur 1–2, 3 et 4 : `arc_length_*`) relève $F$ le long d'un arc avec une perte $e_1\le40\,\mathrm{Sg}+\eta\cdot\mathrm{bandI}$, si l'arc a longueur $\le2$ ou si la marge $40\,\mathrm{Sg}\le b/4$ est disponible. **Le coût d'un passage épais croît comme le carré de sa longueur** ; la propriété de fenêtre de `NoRel` (au plus deux places épaisses par fenêtre, E13) borne cette longueur, donc rend le coût par lettre uniforme et la borne linéaire en $n$.

**Chaîne.** `thmB_at` → `frobenius_statement_of_inputs` → `theoremB_of_admitted_inputs` → `theoremB_closing` → `localLiftingTheoremB_of_blochKato_tateDuality_eulerChar` → `NLink.InertStep.main_alt_alt` → `adm_at_inert_of_range` : le Théorème B est l'étape « premiers inertes » du lien `LinkN`.

**Ce qui reste.** La preuve des relèvements d'arcs (théorie des modules de Wach, 2,7 M lignes) ; la provenance exacte de la bande $[b,b+\eta]$ à partir des places épaisses de l'hôte.

## E15. Les clauses inertes sur tout l'export (contrôle, niveau 3)

`python3 -I tools/inertes.py export/out_sol > analysis/inertes.tsv` (22 h 17 sur un Mac M1 de 16 Go ; journal : `# fin : {'résolu': 89047, 'non résolu': 9, 'inerte': 5747}`).

**La question.** E13 a montré, à la main, qu'un paquet de conclusions peut être démontré, être dans la fermeture, et n'être lu qu'en partie : `field_lemmas_except_seven` contient la densité de Behrend, que ses deux consommateurs ne projettent jamais. `inertes.py` systématise ce contrôle. Pour chaque théorème de la fermeture dont la conclusion est une conjonction (après les `∀` et les `∃`), il suit dans tous ses référents les projections effectivement appliquées. Il traite les projections `And.left`/`And.right`/`proj`, les éliminateurs (`And.casesOn`, `And.rec`, `Exists.casesOn`…), les β-rédex et `letFun`, et la transmission interprocédurale aux paramètres des théorèmes appelés, sur au plus 8 niveaux. Une composante est **inerte** si aucun référent ne la lit.

**Fiabilité.** L'outil est conservateur : tout usage qu'il ne sait pas suivre (passage à une fonction non analysée, budget épuisé) compte comme une lecture. Une composante déclarée inerte n'est donc lue nulle part. La réciproque ne vaut pas : il existe des clauses inutiles qu'il ne détecte pas. Le résultat manuel de E13 est retrouvé. **Correctif du 27/11 (E22).** Deux défauts faisaient perdre la trace d'un théorème passé comme argument fonctionnel à un éliminateur, ou dont l'éliminateur était appliqué à plus d'arguments ; l'outil n'était donc pas conservateur dans ces cas. Les chiffres ci-dessous sont ceux de l'outil corrigé, relancé sur les 5 747 théorèmes d'abord marqués (`--from`) : 18 en sortent (−0,3 %). Les 9 cas non résolus de la première passe n'ont pas été relancés.

**Résultats.**

- 89 056 théorèmes candidats, ceux du projet dont la conclusion a au moins deux composantes. 89 047 sont résolus et 9 ne le sont pas (budget épuisé). Les 9 non résolus sont `evLaws_genFr_atlas`, `liftIdentifications_of_liftsComparison`, `rowIdentifications_realRowSide_of_chainComparison`, `pol_pull_of_relAmple_local`, `exists_prime_residueField_eq_zero`, `exists_levi_mul_unip`, `LocalDualityAll.exists_prime_mem`, `Rw.Hd.stdPsi` et `exists_identification_typeRepresentatives_classes`.
- **5 729 théorèmes (6,43 %) ont au moins une composante inerte.** Ils totalisent 19 107 composantes, dont **8 525 inertes** (44,6 % : proportion conditionnelle, propre à ces seuls théorèmes, non un taux global). 2 675 de ces théorèmes ont deux composantes, 1 264 en ont trois.
- **707 théorèmes sont entièrement inertes** : ils sont référencés, mais aucune de leurs composantes n'est lue. Exemples : `exists_twistRings_characters_classGroups`, `series_representation_weight_lower_bound`, `PositivityTheory.Xgp.W.core`.
- **Têtes des composantes inertes.** Ce sont surtout des énoncés auxiliaires : `Eq` (2 702), `LE.le` (743), `Membership.mem` (710), `Exists` (532), `Ne` (288), `LT.lt` (221), `Iff` (205), `Continuous` (172). Ce sont des égalités de normalisation, des bornes et des appartenances livrées en même temps que la conclusion utile, puis jamais relues.
- **Répartition.** Le phénomène est concentré dans les grands théorèmes de raccord de `GlobalTheory.T` (1 694 cas), puis dans `UpperTheory.V` (314), `PositivityTheory` (229), `GlobalTheory.CompanionTheory` (225), `ReciprocityTheory` (194) et `GroundTheory` (192). 770 cas sont des auxiliaires (`_proof_`, `_private`).

**Les cas les plus lourds** (poids dominé du théorème, en lignes) :

| Théorème | Poids | Composantes | Inertes |
|---|---:|:-:|---|
| `GlobalTheory.T.member_exists_baseLattice_alt` | 48,8 M | 2 | `Fc.ExBL` |
| `T.all_stages_at_member_of_specializations_alt` | 4,2 M | 10 | 4 : `First/Second/ThirdIntermediateLevelExists`, `FinitenessStatement` |
| `T.twistedPlace_selmerLengthBound_of_localDuality` | 2,6 M | 3 | `EmbeddingTypeJumps.Conclusion0/1` |
| `T.theoremE_corollaryA_closing_all_data` | 2,3 M | 2 | `WachCoordinates.Conclusion1` |
| `T.slope_bound_of_line_large_degree` | 2,1 M | 2 | `Ar.Prov.LemmaS` |
| `UpperTheory.Et.purAll` | 1,6 M | 3 | `CohomologicalPurity.LeafTube`, `Goal` |

Deux recoupements. `member_exists_baseLattice_alt` passe par `exists_baseLattice_of_prime_alt`, qui instancie `anyGeometry` (E16), et sa clause `ExBL` n'est pas lue. Dans `theoremE_corollaryA_closing_all_data`, une des deux conclusions de coordonnées de Wach est inerte (comparer E14).

**Le poids mort mesurable.** On compte les théorèmes qui ne servent qu'à démontrer une composante inerte, c'est-à-dire dont l'unique référent est le théorème lui-même. Ils pèsent **1,45 M lignes** (250 cas), soit 0,14 % des lignes de l'export (un volume attribué, non un gain recertifié). Les plus lourds se trouvent dans `satAgree` (141 k, `inert_satake_parameters_agree_under_dictionary`), `unfoldings_of_chain` (133 k), `EndPullNu.main` (89 k) et `frame_of_cut` (81 k). **C'est une borne inférieure** : les preuves des composantes inertes passent le plus souvent par des sous-paquets partagés, que ce critère ne compte pas. Les dégager exigerait de propager l'inertie à travers les valeurs de retour.

**Lecture.** « Dans la fermeture » ne veut pas dire « utilisé ». Environ un théorème de raccord sur quinze livre des conclusions que personne ne lit. C'est la signature d'un développement par accumulation : on démontre un paquet large, puis le consommateur n'en prend que ce dont il a besoin. Le paquet de Behrend (E13) et le champ Γ (E16) en sont deux cas lus en détail. En volume, ce qui est mesurable reste faible (0,14 %). La conséquence porte sur la lecture : une recherche de dépendances surestime ce qui sert, et toute affirmation du type « la preuve utilise X » doit être établie en suivant les projections.

**Comparaison avec la preuve courte.** Sur l'édition lisible de la réécriture de Sernau (`export_short/out_read`, avec `decl2mod` construit par la règle « projet = `New.` ou `_private` contenant `.New.` »), la même analyse prend 769 s (outil corrigé). Elle trouve 2 354 candidats, dont 1 non résolu, et 106 théorèmes inertes (4,5 %). Ils totalisent 165 composantes inertes sur 277, dont 39 entièrement inertes, et le poids mort mesurable est de 1,3 k lignes. Les inertes y sont surtout des `Eq` (69) ; le cas le plus lourd est `New.Selmer.exists_operator_ellVal_le_liftValuationBound` (3,6 M lignes, clause `PreservesHeckeEigenspaces`). La compression a presque éliminé les clauses inertes : 49 fois moins en absolu.

**Ce qui reste.** Propager l'inertie à travers les valeurs de retour, pour obtenir le poids mort complet ; vider les mémos par lots dans `inertes.py`, ajouter des points de reprise et un journal à intervalles fixes ; trancher les 9 cas non résolus avec un budget plus grand.

## E16. Les objections de Nielsen : une géométrie vide, isolée derrière des propositions (contrôle, niveau 3)

Sources : la critique de Nielsen, et la contre-expertise de Z. Zeng, *The Invalidity of "The Invalidity of Alpöge's Proof of the Riemann Hypothesis"* (23–24/11/2026, dépôt `ArtificialZeng/Riemann-hypothesis-Auditing`), dont nous reprenons les noms des objets signalés (`analysis/nielsen_objets.txt`) ; tout est revérifié sur l'export. `show.py --value` : `anyGeometry`, `GeoP`, `geoCl`, `GeoCl`, `Parameters`, `Parameters.s`, `OX`, `OAt`, `geoDegenerate`, `algDegenerate`, `padDegenerate`, `mdlJunk`, `cxJunk`, `divXFl`, `exists_divT`, `geoOver_stages`, `x0`, `hExpl6`, `hExpl6_lower`, `setDiv` ; `revindex.py refs` et `path` ; `tools/occ.py` (pour une preuve, les applications qui englobent les constantes cherchées, sur le DAG complet) ; `tools/frontiere_donnees.py OUT analysis/nielsen_objets.txt` (remontée par les seules définitions) ; `poids.py --set`.

**Les constats de Nielsen sont exacts.** Les treize objets signalés sont tous dans la fermeture de `riemannHypothesis` (`decl_domtree`) :

- (1) `GlobalTheory.Mem.Top.Bl.anyGeometry := fun _ _ _ => True`, un prédicat `GeoP` sur les triplets $(D,J,X)$ ;
- (2) le modèle dégénéré `Formalism.L2.Geo.geoDegenerate` : un `DV.Geo` dont les prédicats valent `True`, les sections `PUnit`, une application `fun _ => 0` ; ses compagnons `algDegenerate` (identité, rang 0), `padDegenerate` et `mdlJunk` (`… => 0`), `cxJunk` (`Bot.bot`, $e^1$, 0) ; `divXFl` en fait une donnée de diviseur `DivX` ;
- (3) les identifications par `rfl` : la graine `DivRec.x0` pose `MjH := mjH Z`, `logLam := logLamOf Z`, `kapR := fun _ => kapSharp D` ;
- (4) la « hauteur » : `setDiv` la remplace par `hExpl6`.

**(1) Γ est un champ porté, jamais lu.** Le cœur `nonempty_hyps_definite_side_of_closed_bound` fixe les paramètres par `parametersOfDependence hL c = parametersOfExtension (extensionWithList hL c) SExt.none (geoCl anyGeometry)`. Γ descend par `Parameters.Γ` → `Parameters.s` → `Slots.mk … (OX Γ)` jusqu'à la structure `OAt Γ t X`, qui a deux champs : `geo : Γ(D,J,X)` et `lam : LamAre … X`. Dans tout l'export, `OAt.geo` n'a que deux référents, et `occ.py` montre ce qu'ils en font :

- `divEx_geoCl` : `OAt.geo` → `geoCl_of` → `OAt.mk` (relèvement de Γ en `GeoCl Γ`) ;
- `oAt_setDiv` : `OAt.geo` → `GeoCl.step` → `OAt.mk` (transport le long de `setDiv`).

Le champ est rempli par `trivial` (`divEx_prov`), relevé, recopié, **jamais consommé**. Les quatre autres référents du groupe `OAt` (`movable_prmR_nel_alt`, `slot_mv_extension_with_list_geo_cl`, `divisionGeometryScalars_transfer_setDivision`, `divEx_prov`) ne le projettent pas. Le seul lecteur de contenu, `parameter_of_discrete_series_ray_alt`, ne projette que `OAt.lam` (vers `logLam_twArgs_pz`). C'est le phénomène de E13 : une hypothèse transportée, jamais lue.

**(2)–(3) Le modèle dégénéré et les `rfl` : un témoin existentiel.** Les objets dégénérés convergent vers `DivRec.exists_divT` : il existe $Y$ tel que `DivT … Y`, `MjAre Z Y`, $\kappa_R(Y)=\kappa^\sharp(D)$ et `LamAre Z Y`. Ces conditions demandent que $Y$ **recopie** les données de lignes $Z$. La graine $Y$ est donc un conteneur de $Z$, d'où les `rfl` (`exists_mjHTie … rfl HEq.rfl`, `lamAre_of_eq … rfl`). Le contenu est dans $Z$ (réseaux `mjLat`, lemmes `mjH_good`, `jM_lat`, `jM_metric`). `geoOver_stages` énonce même `GeoOver (fun _ => True) X₀`.

**La dégénérescence ne fuit pas.** `frontiere_donnees.py` remonte depuis les treize objets en ne traversant que des définitions (des données). On atteint 21 définitions et 52 théorèmes :

- **Définitions atteintes :**
  - `famFlJ`, `formsFl`, `shimUFl`, `shimXFl`, internes à `Formalism.L2.Geo`. Les théorèmes qui les lisent (`isoInv_famFlJ`, `levInTie_famFlJ`, `md_heq`, `shimXFl_congr`, `toShimX_fl`, `tiedX_fl`) n'ont qu'un débouché, `geoOver_stages`, qui alimente `exists_divT`, puis `divEx_prov` ;
  - `GeoOver`, `Keeps`, `NLink.Final.mainTheorem`, à valeurs dans `Prop` ;
  - `parametersOfDependence`, qui porte Γ, champ mort.
- **Toutes les autres sorties sont des propositions :**
  - `exists_divT` (`∃ Y, …`) et `DivEx` ;
  - `exists_geo` ($\exists\,G\,Y,\ H^0(G,Y,0)\neq\bot$) ;
  - `nonempty_divX` (`Nonempty (DivX D)`) ;
  - `exists_divisor_eigenvalueIndex_labeling_alt` (`∃ Xd E, …`) ;
  - `idx_zero_off_twisted(_anyEta)` (des égalités).

Un consommateur n'accède au témoin d'un `∃` ou d'un `Nonempty` que par élimination vers `Prop` ou par `Classical.choose`, qui est opaque : il ne voit pas la définition du témoin et ne dispose que des propriétés énoncées, qui sont vraies du témoin dégénéré. Cette frontière en données est un résultat syntaxique, non un théorème de non-interférence. La dégénérescence ne sert qu'à l'intérieur des preuves de ces propositions.

**(4) La hauteur : un nom pour une expression explicite.** On a

$$\texttt{hExpl6}(D,L,X,C,u)=\mathrm{SZbP}+\sum_j\mathrm{kernelPlaceMeanBound}_j-\sum_j\mathrm{L6lo}_j-\operatorname{moy}_e\log\kappa_R(X)(e).$$

Le lemme utile, `hExpl6_lower`, borne $-\big(\texttt{hExpl6}+\operatorname{moy}_e\log\kappa_R(X)(e)\big)$ par $(500+2|C_{Tu}|+30|C_{sz}|)\,\mathrm{szPol}^9\,b$. **Le seul terme qui dépend de $X$ s'y simplifie**, et la borne porte sur les termes de taille. Ce n'est ni une branche morte ni une branche vide : on ignore l'habillage « hauteur géométrique » et on garde la borne. `hExpl6` a 32 référents (`linkDIVt_of_rowsF`, `hhRest_of_parts`, `hExpl6_lower(_pow,_at)`, `pkg_of_rowsK_alt`…).

**Indépendance des inégalités centrales.** `Formalism.L2.DIV.divClausesR_of`, qui démontre les deux inégalités de `WordFacts` (un seul référent : `linkDIV_L2R_face`), n'utilise ni `anyGeometry`, ni `GeoP`, ni `geoDegenerate`, ni `x0`, ni `exists_mjHTie`, ni `hExpl6`, ni `hExpl6_lower` (`revindex.py path` : NON pour chacun). Cela confirme Zeng.

**Poids.** `poids.py --set` sur les sous-arbres de `exists_divT`, `geoOver_stages`, `x0`, `provisionalDivX`, `pointGeo`, `graft`, `anyGeometry`, `padDegenerate`, `geoDegenerate` donne une union de 5 sous-arbres maximaux. Ils pèsent **0,051 %** des déclarations, **0,019 %** des lignes et **0,021 %** des nœuds. La plomberie de Γ (`OAt`, `GeoCl`, `oAt_setDiv`) est partagée avec le champ utile `lam` et n'est pas comptée.

**Bilan.**

| Objet | Statut | Pour la lecture |
|---|---|---|
| Γ = `anyGeometry` | branche portée (champ jamais lu) | retirable en principe, après recertification |
| modèle dégénéré, `rfl` | branche vide : témoin d'un `∃` dont les conditions recopient $Z$ | se résume à « on emballe $Z$ » |
| hauteur `hExpl6` | nom d'une expression explicite | garder `hExpl6_lower`, ignorer l'habillage |

Les objections portent sur l'interprétation, non sur la validité. La couche nommée « géométrie » est une coquille, et le contenu passe par les données de lignes et les bornes de taille. Le critère de la **frontière en données** (un objet qui ne sort que derrière des propositions ne peut influencer le reste que par ce qu'elles énoncent) complète le suivi des projections de E13.

**Ce qui reste.** Le dénombrement de Zeng (30 dépendants de `anyGeometry`, 124 des objets signalés) n'est pas refait ; nous comptons 14 référents directs de `anyGeometry` et 168 de `GeoP`. Le contenu de `DivT` n'est pas lu.

## E17. Le record de comptabilité : les entrées (A1)–(A7) de Nelson, nom par nom (niveau 3)

Source : l'instantané `original-route` du classeur de Nelson [Ne0], ch. 58 (« Assembly at one scale ») et 59 (« The accounting in the Lean formalization »), téléchargés et lus en entier. Sur l'export : `show.py --value` sur `each_unit_bound_statement`, `PointwiseBoundVariant`, les champs de `RankGapBounds.WeightedMeanData.Data` et les prédicats ci-dessous ; `revindex.py refs` ; parcours de la valeur de `linkCore` avec `lexpr` (arguments des fabricants `Lnk.Mod.data_*`).

**Le théorème de comptabilité.** `Formalism.LFunctionChainParameters.WeightedSlopeBounds.each_unit_bound_statement` démontre `PointwiseBoundVariant D C X''`. Ce prédicat a onze hypothèses, les « onze inégalités du record » dont parle Nelson, et conclut, pour chaque translaté $u_0$ :
$$\texttt{ASK}(u_0)\;\le\;\texttt{Main}(u_0)+\texttt{ErrX5at}(u_0),$$
où `ASK` $=S=\sum_{t,j}P_{t,w_j}(a_t)$ est un champ du record, et $\texttt{Main}=\sum_j\sum_ta_t\big(\log a_t-1-\gamma+\texttt{LpL}-\tfrac1f\sum_\rho\log w_j(\rho)\big)=\sum_{t,j}M_{w_j}(a_t)$. C'est le Théorème 58.1.1 de Nelson, $\sum_{t,j}(P-M)\le e$. Son seul référent est `Deduction.ch_top`, le théorème qui produit le crochet d'erreur (article, § 5.4).

**L'appariement.** Les notations du record sont `muCC` $=\mu(R^\vee)$, `h` $=h_u$, `Fo` $=\mathcal L$, `T` $=T_u$, `Ga` $=\Gamma$, `Ee` $=E_u$, `muN`/`muMaxN` $=\mu(N_u)$/$\mu_{\max}(N_u)$, `muM`/`muMaxM` $=\mu(M_u)$/$\mu_{\max}(M_u)$, `IO` $=I$, `HH` $=Z$, `del`, `η`, `e` $=\delta_F,\eta_F,e_F$.

| Entrée (Nelson, ch. 58) | Hypothèse de `PointwiseBoundVariant` | Énoncé lu sur l'export | Fabricant dans `linkCore` | Interface (§ 5.4 de l'article) |
|---|---|---|---|---|
| (A1) $S\le\Gamma+e_1$ ; et $I\le e_1$ | `LossBounds` | `ASK − Ga ≤ LoP` et `IO ≤ LoP` | — (lemme local `L8`, à partir de `hloss`, `hask`, `hio`) | `LossFS` (par `hLo`) |
| (A2), (A2⁺) | `QuotientSlopeBoundsWith` | $\mu(M)+\Gamma+\mathcal L-E-\mathrm{Lo5}\le\mu(N)$ ; $\mu_{\max}(N)\le\mu_{\max}(M)+\Gamma+\mathcal L-E+c\,mB_0$ | `model_slopes_five` | `SlopesNF` (par `SlopesN_at`, établi) |
| (A3), forme du théorème des cadres | `SlopeIneq`, `HHBound`, `FParams` | $s-\log\lvert\mathcal W\rvert-(1-\delta_F)^{-1}\big(4u_F\log(1+Z/u_F)+(\eta_F+4\sqrt{e_F})Z\big)\le\mu(R^\vee)$ si $s-\mu_{\min}\le Z$ ; $0<Z\le x^{c}b$ ; bornes sur $\delta_F,\eta_F,e_F$ | `data_SlopeIneq`, `data_HHBound` | `FrameF` (`Frame_at`, par le type) ; `LatF` pour `HHBound` (par `Lat_at`, établi) |
| (A4) | `DIV` | $\mu(R^\vee)+h_u-\mathcal L\le\sum_t\big(m\varphi(a_t)-ma_t\log\Omega-a_t\log T_u\big)+c\,n_TaL_a+c\,m(B_0+N_c)x^{e_D\varepsilon}$ | `data_DIV` | `LinkDIV` (par `LinkDIV_at`, établi) |
| (A5), (A5⁻) | `EComp5` | $\lvert E_u-mAg\rvert\le c\,mB_0$ | `data_EComp5` | `LinkDIV` (par `LinkDIV_at`, établi) |
| (A6), (A6′) | `Count5` | $\log T_u\ge\sum_j\frac1f\sum_\rho\log\frac{w_j(\rho)v}\pi+mg-c(L_a+m^2L_a/k)$ ; $\log T_u\le c\,mL$ ; $\lvert\log T_u-\log T_{u'}\rvert\le c\log k$ | `data_Count5` | `CountF` (par `Count_at`, établi) |
| (A7), (A7⁺) | `Slopes` | $-c\,n_TaL_a(1+m/k)\le\mu(M_u)$ ; $\mu_{\max}(M_u)\le c\,n_TaL_a$ | `data_Slopes` | `SlopesMF` (par `SlopesM_at`, établi) |
| (H) | `HComp` | $\lvert(h_u+A\log T_u)-(h_{u'}+A\log T_{u'})\rvert\le c(n_TaL_a+mB_0)$ | `data_HComp` | `LinkDIV` (par `LinkDIV_at`, établi) |
| conditions de signe | `HidaSetting` | positivité de $x,b,a,b',k,v,f,a_t,w,d_u,T_u$ ; $\mu\le\mu_{\max}$ ; $\bar\delta_F<1$, $\bar e_F\le\frac14$ | — | — |

Les erreurs lues sur l'export ont exactement la forme que donne le ch. 59 de Nelson, par exemple $e_4=c\,n_TaL_a+c\,m(B_0+N_c)x^{e_D\varepsilon}$ et $e_6=c(L_a+m^2L_a/k)$. Deux remarques.

- **Un nom trompeur.** Le `HidaSetting` de ce record ne contient que des conditions de signe. Il n'a rien de commun avec le cadre de Hida du Théorème B des arcs (E14).
- **Les fabricants.** `Lnk.Mod.mk` ne contient que des données : un point de base `i0`, des tailles `av`, `bv`, et un choix de point `pt` par translaté, avec deux égalités de compatibilité. Il ne porte aucune interface. Celles-ci entrent par les preuves passées aux fabricants. Dans la valeur de `linkCore`, la dernière preuve passée à chaque fabricant ne cite qu'une locale. `data_DIV`, `data_EComp5` et `data_HComp` citent `hDu := fun u0 => hD x hxD (pt u0)`, où `hD` provient de la déstructuration de `lD : LinkDIV` (`LinkDIV_at`). `data_Count5` cite `hC`, issu de `hCount : CountF` (`Count_at`). `data_Slopes` cite `hS`, issu de `hSM : SlopesMF` (`SlopesM_at`). `data_HHBound` cite `hL`, issu de `hLat : LatF` (`Lat_at`). `data_SlopeIneq` cite une locale dont le type est l'inégalité du théorème des cadres, avec $\eta_F,e_F$ bornés par `etaB`, `eB`, c'est-à-dire le contenu de `Frame_at` (`hFr : FrameF`) ; sa provenance exacte passe par un choix et n'a pas été suivie. `QuotientSlopeBoundsWith` vient de `model_slopes_five`, qui prend `SlopesN_at` (`SlopesNF`). `LossBounds` vient d'un lemme local qui utilise `hloss`, `hask` (lecture des sommes de caractères) et `hio`, issus de `hLo`, la déstructuration de `LossFS`.
- **Lecture.** Trois entrées, (A4) la borne de division, (A5) les termes locaux et (H) l'écart des hauteurs, sortent toutes du **même lien**, `LinkDIV`. La branche de division porte donc à la fois la hauteur des applications de périodes et la comptabilité des places de niveau et tordues. `CharF` n'alimente directement aucune de ces onze hypothèses.

**D'où vient le contenu des entrées** (Nelson [Ne0], ch. 47, 51, 52, 57, lus dans l'instantané ; chaque chapitre donne un « statut » dans la formalisation). On rapproche ces indications des provenances établies ci-dessus.

- **(A4), la borne de division.** Elle vient du Théorème 47.2.2, une estimation de covolume pour les réseaux de formes $M_j$ des $m$ relèvements : $\mathrm{lcv}(M_j)/D\le\sum_\rho(p_j-q_j)w_{j\rho}\log\Omega+CB_0\log\log x$. Elle s'obtient par géométrie d'Arakelov sur les variétés de Shimura (ch. 51). On passe à un revêtement, on change le poids, on applique une inégalité de Hilbert–Samuel arithmétique effective sur chaque composante, puis on redescend. Les outils sont Kawamata–Viehweg et Nadel, la compactification toroïdale, le théorème de Moriwaki, un lemme de Siegel absolu, Hodge–Tate et l'astuce de Zarhin. Selon Nelson, certains énoncés y sont admis comme théorèmes publiés. À cela s'ajoutent la période CM $\log\Omega=\gamma+\log(\pi/v)-c_{\chi_d}$ (Théorème 47.1.1, Chowla–Selberg ; synthèse, § 5.5) et le terme $m\,N_c$, coût des défauts de congruence aux places tordues (Théorème 52.4.5). Ce terme est borné grâce à la **borne de Selmer sur les fenêtres d'échelles**, $V(E,t)\le\sqrt b$ pour $t=\lfloor x^{401}\rfloor$ (Théorèmes 52.4.1 et 57.1.1), qui est un théorème dans la formalisation : c'est notre `VAt`, la borne de Ш de E7. Que (A4) sorte de `LinkDIV` concorde avec l'arête `LinkN` → `DIVinN` de l'article (§ 5.4) : la borne sur les places tordues conditionne la division.
- **(A5), les termes locaux.** Théorème 52.1.1 : $\lvert E_{u,j}-Ag\rvert\le CB_0$, à partir de formules explicites pour les exposants locaux (ch. 53). Il est prouvé dans la formalisation pour la famille qu'elle construit.
- **(A6), le budget de dimension et le premier auxiliaire $T_u$.** Théorème 47.3.1 : les rangs sont donnés exactement par la formule de masse et les degrés formels de Harish-Chandra, et la minoration de $T_u$ vient des lemmes sur les niveaux critiques.
- **(A7), la pente du réseau de base.** Théorème 47.4.1 : $\mu(M_u)=-\frac{\log T_u}k\sum_\rho\lvert\lambda_\rho\rvert+\sum_\rho\mu_{\rm std}(\nu_\rho)\ge-e_7$.

Pour chaque entrée, Nelson signale l'écart avec l'exposition d'Adriazola [Ad], qui suppose comme hypothèses (Hyp. 15.16, 17.11, 18.10…) ce que la formalisation démontre. C'est le sens de « The formalization proves the final theorem; the corresponding step in [Adr] is this hypothesis ».

**Les trois compensations** du ch. 58 sont celles de E1 (`key_identity5`) : les hauteurs entre (A3) et (A4), les termes de niveau entre (A5) et (A6), et les termes linéaires. `u_function_le_mean` majore l'étalement des $u_F$, et la condition (H) y est nécessaire : sans elle, l'étalement n'est pas borné (Nelson, exercice 59.1.6).

**Ce qui reste.** Suivre la provenance exacte de la locale du théorème des cadres et de `hLo` ; situer `CharF`, `NodesF`, `WinF` et les choix (`ChosenTT`, `ChosenQD`, `ChosenThin`, `LinkIRR`), qui servent ailleurs dans `linkCore`, par exemple aux contraintes de fenêtre et au crochet d'erreur.

## E18. La preuve courte de Sernau : une carte de lecture (contrôle, niveau 2–3)

Données : `export_short/readable-solution.ndjson.zst` (édition lisible de `lsernau/grh-lean`, commit `72fead1`), empreinte conforme à [Su2] ; `tools/deps` puis `analyse_export.py export_short/out_read` ; `query.py cl`, `show.py`, `inertes.py`. Guide : `grh/GUIDE.md` du dépôt, lu en entier.

**Taille.** La fermeture de `riemannHypothesis` compte 216 559 déclarations et 80,7 M lignes d'expressions, contre 1 468 390 et 1 065 M (celle des cinq énoncés : 216 567 contre 1 468 414). Le projet vit sous `New.` (48 922 déclarations avec les auxiliaires `_private`). Hors de `New.`, il n'ajoute que quelques dizaines d'auxiliaires `_private.Lib.*` ; les autres noms nouveaux viennent de la version plus récente de Mathlib. **Aucune déclaration du projet d'origine n'y survit sous son nom**, hors des énoncés.

**L'épine dorsale** suit exactement le plan du guide :

`New.grh` (91,6 % des déclarations) → `eventually_primeRemainder_le_rpow` → `Data.primeRemainder_le` (72 %) → `star_inequality` (72 %) → `Data.integral_forms_long` (45 %) → `exists_hasSmallRatios_heightLe_liftDeterminant_div` (39 %) → `exists_isRegularFamily` (35 %) → `Selmer.exists_mFoldTwist_hasDenominatorsLe` (32 %) → `GaloisRep.exists_rep_of_cuspidal_type` (19 %) → `Variety.Model.exists_galois_rep` (9 %).

Les trois théorèmes et l'inégalité principale sont ceux du classeur de Nelson [Ne], nom pour nom (voir aussi la synthèse, Atelier 6) :

| Rôle (Nelson, ch. 35) | Déclaration | Énoncé | Fermeture | Dominé |
|---|---|---|---:|---:|
| inégalité principale (Th. 35.2.1) | `New.star_inequality` | $m\cdot\mathrm{rem}\le f\,a\,(\log b)^5$ | 80,2 M l. | 58,1 M (72 %) |
| Théorème C (54.2.1) | `New.Data.integral_forms_long` | $(1-4/b^2)d_T\le n$, indice $\le\delta$, covolume $\le c$ ⇒ $d_T(h_{\rm main}-3fa\log^4b)\le c+2\delta$ | 75,3 M | 36,3 M (45 %) |
| (B) | `New.Data.enough_forms` | $d_T>0$ ; ∃ $t$, $\#t\cdot\dim S_{\rm ram}\le5d_T\log(1+2b^2)$ et $\dim\bigvee_s\mathrm{im}\ge(1-4/b^2)d_T$ | 43,3 M | 0,9 M |
| (A1) | `New.Data.span_short_integralRamified_eq_top` | les formes entières courtes ($\|\Theta_1A_s\varphi\|^2_\sigma\le e^{h_{\rm main}-m\,\mathrm{rem}+F}$) engendrent | 39,6 M | 0,1 M |
| (A2) | `New.Data.indexLe_normalizedPoincare` | indice $\le\#t\cdot\dim S_{\rm ram}\cdot U$ | 39,3 M | 0,02 M |

Le Théorème C porte l'essentiel, par la chaîne Selmer → `GaloisRep`. A et B partagent un socle d'environ 39 M lignes, qui ne leur est donc pas attribué.

**Reproduire.** Les empreintes sont celles de `exports.sha256` de [Su2], vérifiées sur le flux décompressé (`zstd -dc … | shasum -a 256`).
```
zstd -dc --long=30 export_short/readable-solution.ndjson.zst | tools/deps export_short/out_read   # 17 s
python3 -I tools/analyse_export.py export_short/out_read                                          # 54 s
python3 -I tools/revindex.py export_short/out_read build
python3 -I tools/inertes.py export_short/out_read > export_short/inertes_read.tsv                 # 769 s (outil corrigé)
python3 -I tools/modmap_src.py export_short/src_sernau/<dépôt>/grh export_short/out_read/domtree.tsv export_short/modmap_read.tsv
```
Pour `inertes.py`, `export_short/decl2mod.tsv` classe comme « projet » les noms `New.*` et les `_private` qui contiennent `.New.`. L'édition compacte se traite de même dans `export_short/out_comp`.

**Le plan du guide**, dossier par dossier, dans l'ordre de l'argument, avec l'élément de notre lecture de l'original qui lui correspond. Cette correspondance est une lecture ⟦I⟧ : les noms ont tous changé.

| Dossier (`New/…`) | Contenu selon le guide | Dans la preuve d'origine |
|---|---|---|
| `Reduction` | borne unilatérale → zéros ; données ; réseaux, indice, covolume, hauteurs (`HeightLe`, `TwistedLattice`) ; Théorèmes A, B, C ; `MainInequality` ; `OneSidedBound` | Landau en fenêtres, `gapA`, crochet d'erreur (§§ 1, 6 de la synthèse) |
| `Derivatives` | dérivées de fonctions thêta qui comptent les premiers ; corps et caractères ; groupe formel et facteur exponentiel ; vide entier ; optimalité | Théorème A (`DworkPowerSeriesWeights`, § 3) |
| `UpperBound` | noyaux thêta entre espaces définis ; formes source et cible, chaînes de relèvements ; identité de bascule (*seesaw*) ; divisibilité et taille du relèvement composé ; diviseurs élémentaires d'un opérateur de Hecke | la chaîne de relèvements, les gains `LinkG`, `LPprime` (E5, E10–E11) |
| `Spanning` | second moment et théorème d'engendrement ; multiplicités ; Bessel ; dépliage ; terme principal ; deux cadres en une place | la quasi-orthogonalité (`LinkS`, `FrameF`) |
| `Determinant` | une torsion par premier ; normes de relèvements thêta ; identité d'échange ; norme d'une chaîne ; formes auxiliaires | les covolumes, la borne inférieure de pente |
| `OneLift` | un relèvement et les valeurs de Hecke ; opérateur de comparaison ; périodes des faux relèvements ; valeurs L de Hecke comme normes | Rallis, les périodes |
| `Congruences` | choix des torsions ; représentations galoisiennes ; Selmer anticyclotomique ; perte locale ; relèvement de classes d'extension cristallines en grand poids | Ш → `LinkN`, Théorème B des arcs (E7, E14) |

Les places b éparses sont construites d'après Behrend (`Parameters.IsSparse`), avec la construction de Mathlib (`Behrend.map`) que l'original utilisait aussi.

**Ce que `Lib` reconstruit, en version affaiblie.** Le guide le dit explicitement : `Lib` démontre des morceaux de théories classiques, « souvent sous une forme plus faible qui suffit ici ». En voici des exemples :

- des représentations galoisiennes compatibles aux polynômes de Hecke pour la plupart des Frobenius seulement (`GaloisRep.Attached`), sans représentation de Weil–Deligne ;
- la théorie du corps de classes et la dualité ;
- la cohomologie ℓ-adique et de Hodge ;
- la théorie de Hodge $p$-adique, les modules de Kisin (`frame_theorem`) et les variétés de Shimura (`Variety.Model.exists_galois_rep`) ;
- Siegel–Weil et Rallis, une formule des traces simple, Chowla–Selberg ;
- les premiers en progression, et un comptage de densité de zéros par Pólya–Vinogradov pour le choix de $d$.

C'est le même trait que dans l'original : une correspondance de Langlands locale partielle (`recTExists`), vraie là où elle sert.

**Clauses inertes.** `inertes.py` en trouve 165 (106 théorèmes sur 2 354), contre 8 525 dans l'original (E15).

**Lecture.** La preuve courte n'est pas une simple élagage de l'original. Ses noms sont nouveaux, et plusieurs ingrédients y sont remplacés : les modules de Kisin au lieu des modules de Wach, un second moment pour l'engendrement, des Théorèmes A, B, C au lieu de sept inégalités de pentes. Elle garde pourtant l'architecture : divisibilité par les dérivées thêta aux premiers inertes, chaîne de relèvements, borne de taille, borne inférieure arithmétique par Selmer et représentations galoisiennes, et équilibre en $\sqrt x$. Comme carte de lecture, elle a sur l'original trois avantages : une épine dorsale franche, un guide qui suit l'ordre de l'argument, et un glossaire qui relie chaque nom Lean à son équivalent standard.

**L'édition compacte** (environ 76 000 lignes de source, quatre fois moins que l'édition lisible) a été passée dans les mêmes outils. Son empreinte `ab7b4223…` est conforme. Elle compte 204 570 déclarations dans la fermeture, mais **93,3 M lignes d'expressions, plus que l'édition lisible (80,7 M)**. Compresser le source ne compresse pas les termes de preuve : une preuve plus courte à écrire peut être plus longue à vérifier. Les noms y sont pour la plupart hors de `New.` (16 seulement en `New.`, dont 7 communs). L'épine dorsale est la même : `New.grh` (91,6 %) → `eventually_primeError_le_rpow` → `star_inequality` (74 %) → `sphericalCompat_of_odd/split` → `exists_rep_of_cuspidal_type` (20 %). Une différence : `Data.integral_forms_long` n'y domine plus que 14 %, car la branche galoisienne y est rattachée directement à l'inégalité principale.

**Le poids par dossier.** L'export ne dit pas de quel fichier vient chaque déclaration. `tools/modmap_src.py` reconstruit cette correspondance à partir du source publié (commit `72fead1`, téléchargé dans `export_short/src_sernau`). Il lit le texte des 805 fichiers `.lean` (espaces de noms, déclarations, noms privés), sans rien compiler ni exécuter, et rattache les auxiliaires à leur déclaration parente. 46 040 déclarations, soit 58,4 % du poids, sont rattachées à un fichier du projet. Mathlib et le noyau pèsent environ 31 M lignes (38 %). 3 116 auxiliaires du projet, surtout des instances anonymes, restent non rattachés (2,4 M lignes, 3 %). En lignes d'expressions et en part de la fermeture :

| Dossier | Décl. | Poids | Part |
|---|---:|---:|---:|
| `New/Congruences` (choix des torsions, Selmer, représentations galoisiennes, relèvement cristallin) | 3 116 | 5,53 M | 6,9 % |
| `New/Spanning` (second moment, Bessel, dépliage) | 5 341 | 4,81 M | 6,0 % |
| `New/UpperBound` (noyaux thêta, bascule, relèvement composé) | 4 073 | 4,24 M | 5,3 % |
| `New/Determinant` (torsions, normes, échange, chaîne) | 1 961 | 2,63 M | 3,3 % |
| `New/OneLift` (valeurs de Hecke, faux relèvements) | 1 697 | 2,17 M | 2,7 % |
| `New/Derivatives` (dérivées thêta, groupe formel : le Théorème A de l'original) | 1 140 | 0,75 M | 0,9 % |
| `New/Reduction` (données, réseaux, Théorèmes A/B/C, inégalité principale) | 1 015 | 0,39 M | 0,5 % |
| `New/Appendix` | 441 | 0,33 M | 0,4 % |
| **`New`, total** | 18 790 | 20,9 M | 25,9 % |
| `Lib/Weil`, `Shimura`, `DiscreteSeries`, `Cohomology`, `ClassField`, `General`, `Adelic`, `GaloisRep`, `SiegelWeil`, `PadicHodge`, `PadicComparison`, `LocalGL`, `GLn`, `CM`, `Cyclotomic`, `Analytic` | 27 250 | 26,2 M | 32,5 % |

L'argument propre (`New`) pèse donc environ un quart de la fermeture, et les théories d'arrière-plan reconstruites (`Lib`) un tiers. Les plus lourdes sont la représentation de Weil (4,4 %), les variétés de Shimura (3,7 %), les séries discrètes (3,4 %), la cohomologie (2,7 %) et le corps de classes (2,6 %). Comme dans l'original, la réduction et l'inégalité principale ne coûtent presque rien (0,5 %). La divisibilité par les dérivées thêta, cœur conceptuel du Théorème A, pèse moins de 1 %. Le gros du coût est dans les congruences, l'engendrement et la borne supérieure.

**Ce qui reste.** Apparier précisément ses Théorèmes A, B, C aux interfaces de `linkCore` (E17) ; lire le Théorème C, qui porte 45 % du poids.

## E19. Le bilan original exact : la pente cible se compense (niveau 3–4)

`trace_app.py --outline` sur `each_unit_bound_statement` et `Ga_bound5` ; `show.py --value` : `s_lower5`, `u_function_le_mean`, `K5v5`, `K0v5`, `Data.K3`, `Lo5`, `Data.s`, `uF`, `ErrX5at`, `Data.LoP`.

**Structure.** `each_unit_bound_statement` ne fait que deux pas. Il prend (A1), `ASK − Ga ≤ LoP` (projection de `LossBounds`), et une borne sur le gain total, `Ga_bound5`, qui porte tout le bilan (55 k lignes dominées) :
$$\Gamma\;\le\;\mathrm{Main}+\log\lvert\mathcal W\rvert+K_0+\langle\mathrm{Lo5}\rangle+(1-\bar\delta)^{-1}\Big(4\log(1+x^{c_{HH}})\big(K_3+\langle\mathrm{Lo5}\rangle+b\big)+(\bar\eta+4\sqrt{\bar e})\,x^{c_{HH}}b\Big),$$
où $\langle\cdot\rangle$ est la moyenne sur les mots pondérée par les rangs $d_u$ (`wmean`).

**Le squelette de `Ga_bound5`.** Il n'y a pas d'inégalité « R3 » séparée : Lean fait **se compenser la pente cible $\mu_R$** entre deux bornes sur le seuil $s=\langle\mu(N)-h\rangle$ (`Data.s`).

1. `s_lower5`, à partir de `DIV`, `EComp5`, `Count5`, `Slopes`, `QuotientSlopeBoundsWith` et `HidaSetting` (A2, A4, A5, A6, A7) : $\Gamma+\mu_R-K_5-\langle\mathrm{Lo5}\rangle\le s$. Ici $\mathrm{Lo5}_u=c_{Sl1}I+c_{Sl1}n_Tm(a/k+b')\log T_u+c_{Sl1}X''+1$ est la perte de (A2) mot par mot, et $K_5$ regroupe les erreurs de (A7), (A5) et (A4) avec le terme $S_{\rm Div}-A\,\Lambda_5$.
2. `SlopeIneq` appliqué avec $Z=$ `HH`, donc sous `HHBound` (A3) : $s-\log\lvert\mathcal W\rvert-(1-\delta)^{-1}\big(4u_F\log(1+Z/u_F)+(\eta+4\sqrt e)Z\big)\le\mu_R$.
3. `u_function_le_mean`, à partir de (A2⁺), (A5), `HComp` (H), (A6), (A7) : l'étalement $u_F=\max_u(\mu_{\max}(N_u)-h_u)-s$ vérifie $u_F\le K_3+\langle\mathrm{Lo5}\rangle$, avec $K_3=c_{\rm Sl}n_TaL_a(2+m/k)+V_{\rm var}+c_{Sl1}mB_0$.
4. `phi_bound` : la monotonie de $v\mapsto v\log(1+Z/v)$ et $Z\le x^{c_{HH}}b$ remplacent $u_F$ et $Z$ par leurs majorants (Nelson, exercice 59.1.4) ; $\delta\le\bar\delta$, $\eta\le\bar\eta$, $e\le\bar e$ par `FParams`.
5. `key_identity5` (E1) : $S_{\rm Div}-A\Lambda_5+mA\lg=\mathrm{Main}+A\,c_{\rm Count}(L_a+m^2L_a/k)$, d'où $K_5=\mathrm{Main}+K_0$ : **le terme principal apparaît**.

En combinant 1 et 2, $\mu_R$ disparaît, et 3 à 5 donnent la borne.

**Les coefficients exacts.** La conclusion de `each_unit_bound_statement` est $\mathrm{ASK}\le\mathrm{Main}+\mathrm{ErrX5at}$, et `ErrX5at` est la somme, terme à terme, des erreurs de chaque entrée :

| Terme de `ErrX5at` | Entrée | Multiplicateur |
|---|---|---|
| $A\,c_{\rm Count}(L_a+m^2L_a/k)$ | (A6) | $A$ |
| $c_{\rm Div}n_TaL_a+c_{\rm Div}m(B_0+N_c)x^{e_D\varepsilon}$ | (A4) | 1 |
| $m\,c_EB_0$ | (A5) | 1 |
| $c_{\rm Sl}n_TaL_a(1+m/k)$ | (A7) | 1 |
| $\log\lvert\mathcal W\rvert+(1-\bar\delta)^{-1}\big(4\log(1+x^{c_{HH}})(\bar U+b)+(\bar\eta+4\sqrt{\bar e})x^{c_{HH}}b\big)$ | (A3), avec $\bar U$ (`UBar5`) majorant de l'étalement | 1 |
| `LoP` $=c_{\rm Loss}n_Tmb\,x^{e_L\varepsilon}$ | (A1) | 1 |
| `MLo5` (majorant de $\langle\mathrm{Lo5}\rangle$) | (A2) | 1 |

C'est le certificat $(1,1,1,1,1,A,1)$ du modèle relaxé, avec la forme moyennée de (A3) de Nelson : sous $\bar\delta\le\frac12$ et $(\bar\eta+4\sqrt{\bar e})x^{c_{HH}}\le6$, le terme de (A3) est au plus $\log\lvert\mathcal W\rvert+8\log(1+x^{c_{HH}})(\bar U+b)+12b$, son $e_3$ (exercice 59.1.5).

**Statut.** La dérivation est lue au niveau des énoncés intermédiaires (squelette `--outline`, chaque étape avec son énoncé et le lemme qui la justifie), et elle concorde avec la reconstruction de la synthèse (§ 6.2). Les preuves de `s_lower5` et de `u_function_le_mean` (8,7 k lignes) ne sont pas lues ligne à ligne ; ce sont des combinaisons de moyennes pondérées des entrées.

## E20. Le bilan court exact : trois réels, nom pour nom (niveau 4)

Export lisible de Sernau (`export_short/out_read`). `trace_app.py --outline New.star_inequality` ; valeurs des `let` lues avec `lexpr`.

**Les quantités.** La preuve de `New.star_inequality` pose
$$F=\texttt{loss}=f\,a\,(\log b)^4,\qquad \texttt{logNormSq}=\texttt{mainAmount}-m\cdot\mathrm{rem}+F,\qquad I=\texttt{indexPerDim}=10\log(1+2b^2)\cdot U,$$
avec $U=$ `errorUnit` $=f\,a\,(\log b)^3$, et `err` $=4F+2I$.

**Le squelette.**

1. `span_short_integralRamified_eq_top` (A1) : les formes entières courtes engendrent. Leurs images par les translatés normalisés de l'application de Poincaré engendrent la même chose que les images de toutes les formes (`span_eq`). On en extrait une base $y_1,\dots,y_n$, avec $n\le d_T$.
2. `covolumeLe_of_normSqAt_le` (Hadamard) : covolume logarithmique $c\le n\cdot$`logNormSq`.
3. `indexLe_normalizedPoincare` (A2), avec le $J$ de `enough_forms` (B) : indice logarithmique $\delta\le d_T\cdot I$.
4. `integral_forms_long` (Théorème C) : $d_T(\texttt{mainAmount}-3F)\le c+2\delta$.
5. `h_main` : $n(\texttt{mainAmount}+F)\le d_T(\texttt{mainAmount}+F)$, puisque $n\le d_T$ et $\texttt{mainAmount}+F\ge0$ (`mainAmount_nonneg`). C'est le pas « $H+F\ge0$ » de l'Atelier 6, sans lequel la conclusion tombe.
6. `h_both` : $n\,m\,\mathrm{rem}\le d_T\cdot$`err`.
7. `h_half` : $d_T\le2n$, de $(1-4/b^2)d_T\le n$ (B) et $4/b^2\le\frac12$.
8. `h_err` : $\lvert2\,\mathrm{err}\rvert\le f\,a\,(\log b)^5$, d'où $m\cdot\mathrm{rem}\le fa(\log b)^5$.

**Lecture.** C'est exactement le modèle à trois réels de l'Atelier 6 de la synthèse, avec $H=$ `mainAmount`, $\rho=m\cdot\mathrm{rem}$, $F$ et $I$ ci-dessus, et les exercices 35.2.1 à 35.2.4 de Nelson. Les quantités $c$ et $\delta$ sont bien logarithmiques : `CovolumeLe` borne le logarithme du déterminant de Gram, et `IndexLe` une somme $\sum\delta_\ell\log\ell$ (guide de Sernau, glossaire). L'indice est pris dans le réseau cible des formes tordues, `targetLattice`. Lu au niveau des énoncés intermédiaires ; les quatre théorèmes appelés sont ceux du tableau A, B, C de E18.

## E21. Une divergence entre les deux routes : la minoration du covolume cible (niveau 2–3)

Les deux exports. `show.py` sur `SelfIntersectionVolumeEstimates.topCovolSlim2_use_alt_alt` (original) et `New.Data.integral_forms_long` (route courte) ; `revindex.py refs` ; comptage des noms par motif dans les deux fermetures (`decl_domtree.tsv.gz`, `export_short/out_read/domtree.tsv`).

**Le rôle commun.** Dans les deux bilans, le terme principal entre par une inégalité **arithmétique du côté de la cible**, qui minore son covolume ou, de façon équivalente, majore sa pente, puisque $\mu=-\log\mathrm{covol}/\mathrm{rang}$. Dans l'original, c'est (A4), $\mu_R+h_u-\mathcal L\le P-A\log T_u+e_4$, où $P=m\sum_t\varphi(a_t)-mA\log\Omega$ porte le terme principal (E17, E19). Dans la route courte, c'est le Théorème C, $d_T(\texttt{mainAmount}-3F)\le c+2\delta$ (E20). Même rôle au sens N1–N2 de *Démêler la preuve* (§ 10.2) : une borne du volume cible par le terme principal. Les objets diffèrent toutefois : la pente d'un réseau de formes dans un cas, le covolume et l'indice d'une famille de formes tordues dans l'autre.

**Deux producteurs.**

- *Original : géométrie d'Arakelov sur les variétés de Shimura.* Le producteur est `topCovolSlim2_use_alt_alt`, qui domine 80 720 déclarations et 75,1 M lignes (7,1 % de la fermeture) ; son unique référent est `every_character_of_literature_of_vWin`. Il prend en hypothèse quinze énoncés « publiés » : `ResolutionCharZero`, `PrincipalisationCharZero`, `PoincareLelongInv`, `HSUse` (Hilbert–Samuel), `MoriwakiBigStatement`, `FarguesExact`, `ZarhinStatement`, `NefRR`, `SiegelToroidalIntegral`, `ToroidalForFanKS`, `SemiAbelianLieSeminegative`, `PointSeparationPair`, `ArDegree`, `PublishedHodgeBundleTheorems`, `GrothendieckDeformation`. Il conclut `CovolumeBoundOfX`. C'est l'estimation de covolume du Théorème 47.2.2 de Nelson et du ch. 51 (revêtement, changement de poids, Hilbert–Samuel arithmétique effectif, descente).
- *Route courte : déterminant d'une chaîne de relèvements.* Le producteur est `integral_forms_long`, qui domine 54 563 déclarations et 36,3 M lignes (45 % de la fermeture). Selon son guide, il passe par une torsion par premier, les normes des relèvements thêta, l'identité d'échange, la norme d'une chaîne, les valeurs de Hecke comme normes, les congruences et les bornes de Selmer anticyclotomiques (dossiers `Determinant`, `OneLift`, `Congruences`).

**Les théories mobilisées**, par le nombre de déclarations de chaque fermeture dont le nom contient le motif :

| Motif | Original | Route courte |
|---|---:|---:|
| Hilbert–Samuel | 5 962 | 0 |
| Arakelov, degré arithmétique | 1 105 | 0 |
| compactification toroïdale | 190 | 0 |
| Moriwaki | 14 | 0 |
| résolution (Hironaka…) | 10 918 | 149 |
| Rallis | 302 | 47 |
| Chowla–Selberg | 3 | 13 |
| Selmer | 1 101 | 1 969 |

**Lecture.** C'est une première divergence mathématique caractérisée : même rôle, deux producteurs, deux familles de théories. La route courte se passe entièrement de la géométrie d'Arakelov sur les modèles entiers de variétés de Shimura, qui était dans l'original l'un des deux plus gros organes archimédiens (synthèse, § 5.6). Elle la remplace par une borne inférieure obtenue par des normes de relèvements thêta et le contrôle de leurs dénominateurs, où Selmer, déjà présent dans l'original pour les places tordues, prend la place centrale. En coût absolu, le producteur court est environ deux fois plus léger, mais il porte une part bien plus grande de sa preuve.

**Limites.** Le comptage par motif de nom est indicatif (statut N0 pour les noms, N1 pour les rôles) : un concept peut être présent sous un autre nom. Les deux énoncés ne portent pas sur les mêmes objets, et nous n'avons pas démontré d'implication entre eux (N3). Le lien exact entre la pente de (A4) et le couple covolume–indice du Théorème C reste à écrire.

## E22. Une transformation recompilée : deux clauses inertes retirées du Théorème B court (niveau 4)

Édition compacte de `lsernau/grh-lean` (commit `72fead1`), compilée localement : la contrainte « ne rien exécuter qui vienne de l'archive » a été levée par l'auteur pour ce seul projet, dans `export_short/build_sernau/`. Lean v4.35.0, Mathlib `56a00585` (cache officiel). Patch : `analysis/patches/patch_enough_forms.py`, diff dans `analysis/patches/enough_forms.diff`.

**Le choix de la clause.** `inertes.py`, corrigé (voir ci-dessous), trouve 35 théorèmes concernés dans l'édition compacte. Les candidats `_proof_*` sont engendrés par le compilateur et absents du source. Parmi les déclarations nommées :

- `map_restrict_haar_eq` : sa clause inerte, une égalité de mesures, sert à démontrer l'autre (`E ▸ inferInstance`). La retirer de l'énoncé ne retirerait aucune preuve : **une clause inerte n'est pas une preuve morte**.
- `Data.enough_forms`, le Théorème B court : l'énoncé est $0<\dim(\text{colonnes})\wedge0<\dim(\text{lignes})\wedge\exists t,\dots$, et l'unique consommateur, `exists_family_covolumeSq_le`, déstructure en `-, -, t, ht, big` en ignorant les deux premières clauses. Leurs preuves (`finrank_pos`, `D.finrank_rows_ne_zero.pos`) sont indépendantes de la troisième.

**Le patch.** L'énoncé de `Data.enough_forms` devient la seule clause $\exists t,\dots$ ; sa preuve perd les deux preuves de positivité ; le motif du consommateur devient `t, ht, big`. Deux fichiers, sept lignes changées.

**La vérification.** Ce qui a été fait est une **recompilation** : `lake build` fait vérifier chaque déclaration par le noyau de Lean. Aucun noyau indépendant (`leanchecker`, `nanoda`, `lean4lean`) n'a rejoué la preuve modifiée, et le comparateur n'a pas été lancé ; ce n'est donc pas une recertification au sens des vérifications de Sutherland et de Rubinstein.

- Référence non modifiée : `lake build` réussit (9 843 tâches, 2 h 15, pic de 6,6 Go sur un Mac M1 de 16 Go), et `#print axioms` donne `propext`, `Classical.choice`, `Quot.sound` pour les cinq théorèmes. Le résultat de Sutherland et de Rubinstein est reproduit en local.
- Projet patché : recompilation incrémentale réussie en 5 min 23 s (quatre modules refaits : `New.Endgame.ShortAndEnough`, `New.Endgame.LongForms`, `New.Main`, `Main`), mêmes axiomes.
- `Statements.lean` et `Main.lean` sont identiques à l'original, octet pour octet : les cinq énoncés n'ont pas changé. Le comparateur officiel (`comparator.json`), qui demande Linux et environ 64 Go, n'a pas été lancé.

**Le gain net.** Il est à peu près nul, et c'est attendu. Aucun nouvel export n'a été produit après la modification : ce qui suit est une **prévision** tirée des dépendances de l'export d'origine, non une mesure. `finrank_rows_ne_zero` reste utilisé par `star_inequality` et `exists_comparison_forms`, et le caractère non trivial des colonnes par d'autres preuves : aucune déclaration ne devrait sortir de la fermeture. Il faut distinguer la taille du source (sept lignes changées), la taille du terme élaboré de `Data.enough_forms` (réduite), le nombre de déclarations de la fermeture (inchangé, selon cette prévision) et le temps de vérification (non mesuré à part). Le gain se limite au terme de preuve de `Data.enough_forms` et à son énoncé, plus simple. La leçon : une clause inerte ne raccourcit la preuve que si sa démonstration n'est pas partagée. C'est la distinction de *Démêler la preuve* (§ 11) entre clause inerte, preuve morte et gain de fermeture.

**Un défaut corrigé dans `inertes.py`.** En cherchant ce candidat, nous avons trouvé un faux positif : `exists_lie_exponential` était déclaré entièrement inerte, alors que son consommateur utilise ses six composantes. Le théorème y est passé **comme argument fonctionnel** à `And.elim`, dont le résultat, une fonction, est ensuite appliqué à d'autres arguments. L'outil jetait le résultat dans ces deux situations : la conclusion d'une fonction non λ appliquée par un éliminateur (`lams`), et le résultat d'un éliminateur appliqué à plus d'arguments que prévu (sept branches). Il n'était donc **pas conservateur** dans ces cas : le caractère conservateur de l'outil est un objectif de conception (tout usage non suivi compte comme une lecture), non une garantie démontrée. Corrigé le 27/11, et les analyses de E15 et E18 ont été refaites (voir E15). **Cas de non-régression**, sur l'édition compacte : `exists_lie_exponential` ne doit plus être déclaré inerte (ses six composantes sont lues), et `map_restrict_haar_eq` doit le rester (sa clause d'égalité n'est lue que dans sa propre preuve). La commande `inertes.py export_short/comp_run/out_comp --only NOM` les vérifie ; elle demande l'export de Sernau, et n'est donc pas dans `tests.py`.

## E23. Appariement de deux hypothèses d'Adriazola : 8.3 et 12.3 (niveau « identification » pour 8.3, « forme » pour 12.3)

Outils, sur `export/out_sol`, le 29/11/2026 : `show.py --grep`, `show.py [--value]`, `revindex.py refs` et `up`, `query.py cl`, `fiche.py`. Texte de référence : [Ad], *On Alpöge's Proof of the Riemann Hypothesis*, version du 27/11/2026.

### 8.3 — intégralité du noyau thêta renormalisé : **appariée**

**L'énoncé local abstrait.** `Formalism.MainNotions.product_zeroth_first_parts.Loc.B0 L ep be` : il existe `sg = ±1` et une série `U` dont tous les coefficients sont de norme ≤ 1 telle que
`Loc.Tht L ep = U * subst (jetLogG l d) (expS (sg • Loc.beSum L be))`,
où `Loc.Tht L ep = subst (v ↦ C ep * jetLogG l d v) (Loc.Th L)` est le noyau lu dans les coordonnées du groupe formel, à l'unité `ep` près, et `Loc.beSum L be = Σ_{a,b} be(X_{·,a,b})`. C'est, mot pour mot, « $\exp(\sum_i\beta(x_i,y_i))\,\Theta\in\mathcal O[[x,y]]$ » avec $z=a_pL_p(\kappa(t))$, $|a_p|_p=1$ ([Ad], (8.1), (8.2) avec $c=1$, hypothèse 8.3). `OrbitPlaces.OrbitThetaExpansion` est le même énoncé pour un `Loc` d'orbite, `OrbitPlaces.ThetaExpansionAllPlaces` le même pour toutes les places à la fois.

**Les propriétés de β.** `B1` (coefficients dans `Wfrac l`), `B2` (invariance par le tore des racines $(l^d-1)$-ièmes de l'unité, tordue par Frobenius), `B3` (pas de bidegré $(0,\cdot)$, $(\cdot,0)$ ni $(1,1)$), `B4` (les exponentielles des deux cobords sont entières sur $W$, de terme constant 1). Ce sont les propriétés de l'accouplement β de [Ad], § 8.2 (coefficients dans $W_p[1/p]$, nullité sur les axes, additivité et relation de Frobenius à $\equiv_\theta$ près ; son renvoi : manuscrit antérieur, théorème 8.12). `Loc.AdmB L := ∃ ep, ‖ep‖ = 1 ∧ ∃ be, B0 ∧ B1 ∧ B2 ∧ B3 ∧ B4`.

**Le théorème démontré pour le noyau réel.** `GlobalTheory.KerStd.normalisedFamily_standardBases_integrality` (fermeture 75 680 déclarations, 118 587 lignes dominées) : pour l'hôte `D`, un idéal `cc` de $\mathcal O_K$ non nul de norme première à $2d$ (`IsCurveIdeal`), un complexe `δ` avec `δ ^ 12 = discr (lamOf D cc 1)` (`IsDiscriminantTwelfthRootOfIdealLattice`), un premier `p` et un plongement `lam : Qbar → Cp p` tels que `HostAt B χ p lam` (données de la courbe `g2 g3 s2 ε σ F`, base locale orthonormale, `HostLog`), sous `OrbOK D p` et `(IsResidueClassZero D p ∧ hP D p ≠ 0) ∨ IsSg D p` : il existe `ep` de norme 1 et `be` standard (`BeStd`) tels que, pour tous réseaux admis `L, L'`, toutes bases standard `P, P'` et toute série `G` qui est une combinaison à coefficients $p$-entiers de translatés de torsion d'ordre premier à $p$ (`IsComb`),
`ThetaExpansionAllPlaces D p R ep (fun _ => -1) (fun _ => be) (stdSer D lam 1 P P' G)`.
Les objets sont ceux de [Ad], § 8.1 : l'idéal $\mathfrak c$ premier à $2d$, $\delta^{12}=\Delta(\mathfrak c)$, $\Lambda=\delta\mathfrak c$, la quasi-période $s_2$, les translatés de Heisenberg d'ordre premier à $p$, le signe $-1$ de l'exponentielle.

**Sa place.** `revindex.py up` : `normalisedFamily_standardBases_integrality` → `exists_beFam_evenConditionsInert_of_kerEnt` (qui conclut `OrbitPlaces.EvenConditionsInert`, pour $p\ge5$ et sous la parité `Even (N i * N (i+1))`) → `admissibleKernelSeries_inertPrime_nonConjugateFrobenius` → … → `hServ_of_linkR` → `allRows_of_open0_alt` → `hypotheses_nonempty_of_unramified_exponents_alt` → `nonempty_hyps_definite_side_of_closed_bound` → `every_character_of_theta_integrals_local_matching` → … → `allChi` (23 étapes, un seul référent à chaque étape). C'est le champ `hServ` de `HypsAlt`, les « lignes servies » de E5 bis.

**Verdict.** Appariée au niveau « identification » : même énoncé, mêmes objets, théorème démontré et sur le chemin de `riemannHypothesis`. Réserves : (i) l'énoncé Lean porte sur la série standard `stdSer` en bases standard ; les facteurs de cadre, de déterminant et de longueur que 8.3 inclut dans « the prescribed kernel » relèvent chez Lean d'énoncés distincts (`OrbitPlaces.KForm`, perte `vDG`), donc de l'hypothèse 11.3 ; (ii) les classes de premiers (`IsResidueClassZero`, `IsSg`) n'ont pas été comparées à $P_C$, $P_I$ de [Ad], § 16 ; (iii) aucune vérification de convertibilité.

### Sous-produit : le théorème 9.1 de [Ad] est `ThmAGauss`

`Formalism.DworkPowerSeriesWeights.ThmAGauss` (démontré : `thmAGauss`, puis `split_bound_eleven_one : SplitConstantsUniformBound 11 1`, où les trois hypothèses du pont, `TieB`, `KernelFromExponentialTwist`, `TieFrame`, sont déchargées) : pour `thetaZ g U ε be = subst … (subst g U) * mvExp (ε • bSum be)` avec `U` entière, `be` vérifiant `BHyp` et `g` inverse du logarithme `entLog` (coefficient $l^{-e}$ en degré $l^{2e}$, décalage de position $-2e$ : la hauteur 2), tout coefficient du jet de cadre est de norme au plus $l^{-v}$ avec
$$v=\sum_{s\in TT}\big(\mathrm{topTerm}(s)-\gamma_l\,\mathrm{Wcap}(s)\big)+\mathrm{Fnum}(\mathrm{Dl})-d\,N_0N_1(\log_la+1).$$
- `topTerm l d TT nu1 nu2 s` $=\sum_{e\ \text{impair},\,e<\mathrm{dTop}(s)}\big(\nu_1(s)/l^e-\mathrm{capL}(s+e)\big)_++\sum_{e\ \text{impair},\,e>\mathrm{dTop}(s)}\nu_1(s)/l^e$ ;
- `capL` $=\nu_2(s)$ si $s\in TT$, $\nu_1(s)$ sinon, où $\nu_1$ est le nombre de colonnes du diagramme et $\nu_2$ le nombre de colonnes de hauteur ≥ 2 : c'est le $C_s$ de [Ad] (« remaining columns ») ;
- `Fnum l d D = gam l * Σ D − maxFlow l d D`, avec `Dl` $=$ taille $-\nu_1$ aux sommets, taille ailleurs : le programme de flot porte sur les colonnes **hautes** ;
- `gam p = p/(p²−1)`.

Comparaison avec $g_A$ de [Ad], (9.1) : même forme $(\alpha_sp^{-d}-C_{s+d})_+$ sur les $d$ impairs, même seuil, même perte en $r_0r_1\log_p$. Écarts : Lean a $\nu_1$ au numérateur (toutes les colonnes) là où [Ad] a $\alpha_s=\nu_1-\nu_2$ ; Lean exclut $e=\mathrm{dTop}(s)$ et ne tronque plus au-delà, là où [Ad] exclut l'ensemble $E_s$ ; Lean ajoute le terme de flot `Fnum` et retranche $\gamma_l\,\mathrm{Wcap}$, absents de (9.1). La variante $g_B$ et le terme $N_J$ n'ont pas été cherchés (candidats : `Loc.Cor2`, `Loc1.ThmOne`).

### 12.3 — non-dégénérescence locale de Hecke : **appariée dans sa forme** (verdict corrigé en E24 : pas d'écart d'assemblage)

**L'énoncé.** `Formalism.MainNotions.G.LatticeSystems.RestJ G VV t Dd κ` : pour tout ensemble non vide `B ⊆ VV` d'orbites, il existe un ensemble fini `C` contenu dans le réseau `latSys G t (vertexLabel B)`, avec
`card C ≤ (∏ v ∈ B, κ v) * dna G`,
tel que, pour tout `x` de ce réseau, `p ^ (Dd+1) • x` soit dans
`(⨆ v, span (yv G v '' latSys G t (… v ↦ ball))) ⊔ span C`.
Soit : $p^{D+1}M_B\subseteq\sum_vy_v(\cdot)+\operatorname{span}C$, $|C|\le\prod_{v\in B}\kappa_v\cdot\dim$. C'est la forme de l'hypothèse 12.3 de [Ad], $p^{\tau_p+ks_*}M\subseteq P+\operatorname{span}C_k$, $|C_k|\le d_Mm^{k+1}e_{k+1}(\kappa)$, avec les mêmes acteurs : l'opérateur `yv` (son $y_v=p^{A_v}T^{\rm raw}_{v,r}$ ; `Places.ArV = G.Ar r lam0 = Σ_s Σ_{i<r} lamAt lam0 s i`, la somme des $r$ premières entrées du poids), les seuils `t`, la profondeur `Dd`, les parts `κ`.

**D'où il vient.** `restJAll : RestJAll G`, c'est-à-dire `TrivStab G → FinClasses G → (∀ v ∈ VV, LPprime … (t v) Dd (κ v) cStar) → RestJ G VV t Dd κ` : **`RestJ` est démontré à partir de `LPprime`**, sous stabilisateurs triviaux. Étapes : `jSmith` (`LPprime ⇒ JSmith` : pour tout réseau $L_v$, une base $b$ du réseau dual et un ensemble mauvais d'au plus $\kappa\dim V$ indices hors duquel $p^{D}b_a$ est dans le span des $p^{A_v}F_k$, les $F_k$ venant des sources des arêtes de Hecke de type $r$ aboutissant à $L_v$) ; `jLocal` (`JDelta`, `JStep1`, `JSmith` en chaque $v\in B$, `JBase` ⇒ `JLocal G t B Dd κ`) ; `restJAll_of`, `ja_restJ`. `LPprime` lui-même est fourni, pour chaque mot, place et position retenue, par `OrbitLatticeBounds`, avec $t=\lceil t_v\rceil$, $D=D_p$, $\kappa=\kappa_v$ (`G.tv`, `G.Dp`, `G.kapv`), et consommé avec `LatticeSandwich` dans `GrowthHypotheses`, d'où `gluing_statement_holds : LatticeGrowthOfGrowthHypotheses` (borne de croissance des réseaux, `admG1`), puis `admissible_family_no_kernel` et `linkG_fam_noKer`.

**Verdict.** La conjecture d'appariement « 12.3 ↔ `LPprime` » est précisée : l'analogue direct est `RestJ`, conséquence démontrée de `LPprime`. Écart : `RestJ` donne, pour chaque $B$, **une** étape de profondeur $D+1$ avec la borne $\prod_{v\in B}\kappa_v$ ; 12.3 demande une filtration en $k$ avec des puissances $m$-ièmes $y_C^m$ et la borne $m^{k+1}e_{k+1}(\kappa)$. Le passage de l'un à l'autre (itération sur les $m$ étages, somme sur les sous-ensembles de taille $k+1$) est attribué par [Ad] à son manuscrit antérieur (proposition 12.16, théorème 12.18) et correspond vraisemblablement, dans Lean, à `gluing_statement_holds` ; il n'a pas été confronté. L'hypothèse `TrivStab` correspond à la trivialité des stabilisateurs que [Ad] démontre en 15.4 (vi) à partir de $g_0\ge(kb)^8$.

**Ce qui reste.** Pour 8.3 : comparer les classes de premiers, et suivre `KForm` pour la partie « cadre » (11.3). Pour 12.3 : lire `LatticeGrowthBound` (`AuxBlock8.admG1`) et le confronter à la proposition 12.4 de [Ad] (longueur $\le d_u\tau_p+d_MJ_{uw}$). Pour 9.1 : chercher $g_B$ dans `Loc.Cor2`.

## E24. La proposition 12.4 d'Adriazola, et son hypothèse 12.3 : `SelectionLemmas.Conclusion1` (niveau « identification »)

Outils, sur `export/out_sol`, le 29/11/2026 : `show.py --value` (`AuxBlock8.admG1`, `G.NP`, `G.tauP`, `G.ioP`, `G.Sig`, `G.Sv`, `G.gU`, `G.g0`, `G.Pr`, `G.gainP`, `G.VV`, `G.yProd`, `CornerGLContinuity.GrowthHypotheses` et ses huit composantes, `FormalGroupSystem.LemmaVVolumeGeneral`, `SelectionLemmas.Conclusion1`, `prodIdeal`, `tau`, `esymmOn`, `G0.AllButLE`), `revindex.py refs`, `up`, `path`, `query.py cl` et `deps`. Suite de E23, qu'elle corrige sur un point.

**L'énoncé abstrait.** `SelectionLemmas.Conclusion1 D G` : pour un ensemble `VV` d'orbites, des seuils `t`, des exposants `Sv ≤ S`, une profondeur `Dd`, un entier `m ≥ 1` et des parts `κ`, si `LPprime … (t v) Dd (κ v) cStar` vaut en chaque `v ∈ VV`, alors, avec `M = Mna G`, `d = dna G`, `N = prodIdeal G VV m Sv M` et `τ = tau VV m Dd t = Σ_{v∈VV} m·(t v + Dd + 1)` :

1. pour tout β, `AllButLE p M N ⌊d · m^(β+1) · esymmOn VV κ (β+1)⌋ (τ + β·S)`, où `AllButLE π M P g E` signifie : il existe $C\subseteq M$ fini, $|C|\le g$, avec $\pi^EM\subseteq P+\operatorname{span}C$ ; et `esymmOn VV κ k` $=\sum_{B\subseteq VV,|B|=k}\prod_{v\in B}\kappa_v$. Soit
   $$p^{\tau+\beta S}M\subseteq N+\operatorname{span}C_\beta,\qquad|C_\beta|\le d\,m^{\beta+1}e_{\beta+1}(\kappa).$$
   **C'est l'hypothèse 12.3 de [Ad], terme pour terme** ($k=\beta$, $s_*=S$, $d_M=d$, $P=N$) ;
2. `AllButLE p M N 0 (Σ_{v∈VV} Sv v)` : $p^{\sum_vs_v}M\subseteq P$, sa remarque après la définition de $P$ ;
3. si $\sigma:=m\sum_v\kappa_v\le\frac12$ : $d\,m^{\beta+1}e_{\beta+1}(\kappa)\le d\,\sigma^{\beta+1}/(\beta+1)!$, et, avec `Nst = N ⊓ p^τ M`,
   $$\operatorname{len}(M/N_{\rm st})\le e\,\big(d\,\tau+2S\sigma\,d\big),$$
   où $e$ est la longueur de $O/p$. **C'est la proposition 12.4**, avec sa borne $J\le2s_*\sigma$ ;
4. pour tout sous-module saturé `M'` de `M` : `Nst ⊓ M' ≤ p^τ M'`, l'application $M'/(N_{\rm st}\cap M')\to M/N_{\rm st}$ est injective, et toute inclusion de l'image de `N` passe à `Nst ⊓ M'`. C'est le passage à $L=M\cap V^{\rm ram}$, $\Lambda=P\cap p^{\tau}L$ de sa preuve.

**Il est démontré.** `G.LatticeSystems.theta_kernel_expansion : SelectionLemmas.admitted D G → Conclusion1 D G` (243 déclarations propres, 225 654 lignes ; le nom est trompeur). Il utilise `restJAll` (E23), donc `jSmith` et `jLocal`. Puis `stability_of_trivial_stabilisers : TrivialStabiliserFiniteClasses D → MLatticeCond D`, où `MLatticeCond` est `Conclusion1` pour chaque mot et chaque place.

**L'instance réelle.** `FormalGroupSystem.LemmaVVolumeGeneral` (alias `ServiceLatticeCondition`) applique cet énoncé aux données de la chaîne : sous le sandwich $p^{e_p}M_{\rm na}\subseteq M\subseteq M_{\rm na}$, $m\ge1$, `LPprime` en chaque orbite retenue avec $(\lceil t_v\rceil,D_p,\kappa_v)$, la saturation de `Mram = M ⊓ Vram` et $m\sum\kappa_v\le\frac12$, il conclut les deux premières clauses de `admG1` :
- `NP ≤ p^⌈tauP⌉ • Mram` ;
- `length (Mram / NP) ≤ vUnit · d · (tauP + ioP)`.

Les définitions se lisent sur [Ad], § 12.3 :

| Lean | [Ad] |
|---|---|
| `G.VV X K a b p` (orbites retenues ; vide si `Sig > x^(−ε)`) | $B$ |
| `G.yProd Y u w hg VV'` $=\prod_{t_0\in VV'}$ `yv`$^m$ | $y_C^{\,m}$ |
| `G.NP` $=\operatorname{span}\{y_{VV'}^{\,m}(p^{\sum_{VV\setminus VV'}\lceil S_v\rceil}F)\}\ \sqcap\ p^{\lceil\tau\rceil}M\ \sqcap\ V_{\rm ram}$ | $\Lambda=P\cap p^{\tau_p}L$, $P=\sum_{C\subseteq B}y_C^m(p^{\sum_{B\setminus C}s_v}M)$, $L=M\cap V^{\rm ram}$ |
| `G.Sv` $=\lceil\sum_j\max(0,g_U-\mathrm{Pr}-\max(g_0,0))\rceil$ | $S_v=\sum_j(g_{B,vj}-\delta_{vj}-g_{A,vj})_+$ |
| `G.gU` $=\gamma_p\sum_{\rm sommets}\alpha-\sum_{\rm sommets\ non\ V}\sum_{e\ \rm impair}\min(\alpha/p^e,\mathrm{capU})-\mathrm{dl}$ | $g_B$, écrit par $(x-w)_+=x-\min(x,w)$ |
| `G.g0` $=\sum_{\rm sommets}\sum_{e\ \rm impair,\ \neg Excl}(\alpha/p^e-\mathrm{capU})_+-\mathrm{dl}$ | $g_A$ ; `Excl` $\leftrightarrow E_s$, `dl` $\leftrightarrow\Delta$ |
| `G.Pr` | $\delta_{vj}$ (non comparé) |
| `G.Sig` $=m\sum_{v}\kappa_v$ | $\sigma$ |
| `G.tauP` $=e_p+\sum_{v\in VV}m(\lceil t_v\rceil+D_p+1)$ | $\tau_p$, avec le décalage $c$ de sa remarque sur $p^cM_0\subseteq M\subseteq M_0$ |
| `G.ioP` $=2\,\mathrm{Sig}\cdot\sup_vS_v$ | $2s_*\sigma\ge J_{uw}$ |
| `G.gainP j` $=\sum_{v\in VV}\max(g_U-\mathrm{Pr},\max(g_0,0))+\sum_{v\notin VV}\max(g_0,0)$ | le terme d'étage de $G_B$ (théorème 10.5), hors $-d_j$ |
| `LargeScaleSmallness` : $x^{-\varepsilon}\le\frac12$ | $\sigma\le\frac12$ |

La troisième clause de `admG1`, `∀ F ∈ NP, vKge F (Σ_j gainP j + lowFE)`, est la divisibilité de la chaîne sur la source (son théorème 10.5 joint à l'inclusion de l'extrémité source de 10.6). Dans `gluing_statement_holds` elle n'est pas démontrée mais **recopiée d'une hypothèse**, `ServiceLowerValuation`, composante de `GrowthHypotheses`.

**Le recollement.** `gluing_statement_holds : GrowthHypotheses → LatticeGrowthBound ∧ LatticeGrowthBound'` ne possède que 5 déclarations en propre : c'est un assemblage. `revindex.py path` : il **n'utilise pas** `restJAll`. Le contenu passe par l'hypothèse `ServiceLatticeCondition`, que fournit `service_statement_of_stability` à partir de `TrivialStabiliserFiniteClasses`. Chemin vers la racine : `gluing_statement_holds` → `admissible_family_no_kernel` → `linkG_without_kernels` → `linkG_fam_noKer` → `link_of_local_closed` → … → `closed_linkG`.

**Verdict.** L'hypothèse 12.3 et la proposition 12.4 de [Ad] sont appariées au niveau « identification » : mêmes énoncés, mêmes objets, mêmes constantes ($m^{\beta+1}e_{\beta+1}(\kappa)$, $2s_*\sigma$), théorèmes démontrés et sur le chemin de `LinkG`. **Correction de E23** : l'« écart d'assemblage » n'existe pas ; `RestJ` est l'étape élémentaire, `Conclusion1` l'énoncé assemblé, et la conjecture « passe par `gluing_statement_holds` » était fausse. Écarts restants, mineurs : (i) la borne Lean sur `Mram` est $e\,d\,(\tau+\mathrm{io})$ avec $d=\operatorname{rang}M$, moins fine que $d_u\tau_p+d_MJ_{uw}$ ; (ii) chez Lean τ est calculé, $\sum_vm(t_v+D+1)$, alors que 12.3 le laisse libre ; (iii) `Pr` n'est pas comparé à $\delta_{vj}$ ; (iv) pas de vérification de convertibilité.

**Ce qui reste, pour la chaîne aux premiers inertes.** `ServiceLowerValuation` : qui la démontre, et sous quelles hypothèses (c'est là que se trouvent 10.1, 11.3 et l'extrémité source de 10.6). `SelectionLemmas.admitted` (`adm1`, `adm2`, `adm3`), non lus. `OrbitLatticeBounds`, c'est-à-dire `LPprime` pour la chaîne réelle : toujours les deux théorèmes de famille de E5 bis.

## E25. D'où vient la divisibilité de la chaîne : `ServiceLowerValuation`, la chaîne nulle, et `LowTermBound` (niveau « identification » pour 10.3, 10.4, 10.5 ; « forme » pour 10.1)

Outils, sur `export/out_sol`, le 29/11/2026 : `show.py [--value]`, `trace_app.py --callee`, `revindex.py refs` et `up`, `query.py cl`. Suite de E24. Abréviation : `FGS` pour `Formalism.MainNotions.FormalGroupSystem`.

**1. Sur la branche des gains, la clause est satisfaite par une chaîne nulle.** `admissible_family_no_kernel` conclut `admG1 … (zeroCh (Gy …))`, où `Formalism.L2.G.zeroCh Y` remplace la chaîne de `Y` par `G.Chain.mk (fun _ => 0)` en gardant places, niveaux et `Vram`. Dans son terme de preuve (`trace_app.py --callee vKge_zero`), la composante `ServiceLowerValuation` de `GrowthHypotheses` est fournie par `vKge_zero : 1 ≤ m → ∀ u w hg F g, vKge (zeroCh Y) u w hg F g` : la valuation de zéro dépasse toute borne. C'est licite, et non un défaut : `linkG_at_core : … → admG1 D L X Y K → LinkG_at X K C bo` a une conclusion qui ne dépend que de `X` et `K`, pas de la chaîne de `Y`. `LinkG` n'a besoin que du réseau source `NP`, de la borne d'indice (E24) et d'inégalités numériques ; d'où les noms `linkG_without_kernels`, `linkG_fam_noKer`. La troisième clause de `admG1` y est donc **portée, non exploitée** (au sens du § 8 de l'article).

**2. La divisibilité de la vraie chaîne est démontrée ailleurs, sous forme abstraite puis instanciée.**

*Énoncé abstrait.* `FGS.LowTermBound D X Y`, pour un système local `X : FGS.Sys p` (groupes, niveaux, chaîne, stabilisateurs `dG`) : pour des bornes `Gn v j ≤ gv X v j`, des bornes `G0n` vérifiées par les jets (`Pend.LowAt`), des `PRn v j ≥ Conclusion₂ X v j`, des `S v ≥ Σ_j max(Gn − PRn − G0n, 0)` et tout `F ∈ Iprod X S VV`,
$$v\big(K_m\cdots K_1F\big)\ \ge\ \sum_{j=1}^m\Big(\sum_{v\in VV}\max(G_n-PR_n,\,G_{0n})+\sum_{v\notin VV}G_{0n}\Big)-\sum_{j}dG_j .$$
C'est le théorème 10.5 de [Ad], $K^mD_B\subseteq p^{G_B}I_m$ avec $G_B=\sum_j(\sum_vg_{A,vj}-d_j)+\sum_{v\in B}\sum_j(g_{B,vj}-\delta_{vj}-g_{A,vj})_+$ : `Iprod` $=D_B$, `Gn` $=g_B$, `G0n` $=g_A$, `PRn` $=\delta$, `dG` $=d_j$.

*Ce qu'est une borne sur les jets.* `FGS.Pend.LowAt Y j v g` : pour **toute** série entière `U` dans les paramètres formels, tout choix de colonnes `I` et tout coefficient, la valuation du coefficient de `applyD (PIv X j I v) (ThZA … (expS (−PhAt Y j v) * U))` est au moins `g`. C'est l'énoncé du corollaire 9.2 de [Ad] : une borne sur les coefficients de cadre de $\langle P,\exp(-\beta)U\rangle$, uniforme en $U$ entière. `FGS.VolumeRatio₂` est cette borne avec $g=g_{0v}$ (son $g_A$), `FGS.adm11` avec $g=0$.

*La relation de transport.* `FGS.KernelCommutationUpToUnits D X` : il existe des unités $u_l$ et des scalaires $m_l$ de valuation `vm X v l` tels que, pour tout $i$,
`ecal X v i (j+1) (Kz X j F) = u(j+1)^i • Kz X j (Σ_{l≤i} esymm_l(m(j+1)·qh X v x, x ∈ Fin (t+1)) • ecal X v (i−l) j F)`,
et `Zop X v u (mHat u m) (j+1) (chainK X (j+1) F) = p^(PrZ …) • chainK X (j+1) (yv X v F)`. La première est la relation (10.2) de l'hypothèse 10.3 de [Ad], avec ses polynômes symétriques élémentaires en $t_r+1$ variables $\eta q^{t_r-2a}$ ; la seconde est son lemme 10.4, $Z_{vj}K^j=\rho_{vj}K^jy_v$ avec $v_p(\rho_{vj})=\delta_{vj}$ (`PrZ`, donc `G.Pr` de E24).

*Le théorème.* `FGS.Pf.prv_and_kernel_commutation_up_to_units_of_rests : FGS.admitted D X Y → FGS.Pf.Rests D X Y → FGS.Conclusion₂ D X Y ∧ FGS.KernelCommutationUpToUnits D X` (484 422 lignes dominées), avec `FGS.Pf.rests` (366 460) et `FGS.Pf.stmt_proved`. `FGS.Conclusion₂` contient `VolumeRatio₂`, `MassRatio₂`, `PointsLemma`, `Conclusion4` et `LowTermBound`. Étape nommée : `FGS.Pf.lift_bound_of_integrality : LinD → FormB → EntCondition → Conclusion4 → (∀ v F, F ∈ Int 0 → yv v F ∈ Int 0) → LowTermBound` (64 753 lignes).

**3. Les hypothèses du théorème : `FGS.admitted`, treize conditions sur le système local.**

| Condition | Contenu lu | Chez [Ad] |
|---|---|---|
| `adm1` | lemme de Dwork en tout $p$ | — (outil) |
| `adm2`, `adm2b`, `adm2c` | le noyau, place par place puis globalement, vérifie une condition d'extension relative à β (`ExtensionLocalCondition`, `ExtensionGeneratorCondition`) ; propriétés de β (`BeProp`) | hypothèse 8.3 et propriétés de β (E23) |
| `adm3` | les jets du noyau, sans arête, sont de valuation ≥ 0 | intégralité des jets |
| `adm3b` | chaque relèvement envoie la structure rationnelle `FQ j` dans `FQ (j+1)` | « models over a number field » (§ 7.2) |
| `ArchimedeanSignatureMatching` | égalité et décomposition des développements d'un étage au suivant | non comparé |
| `adm5` | le noyau dépend des réseaux par un indicateur, à des facteurs $u^{\rm len}u'^{\rm len'}p^{-(n'/2)\rm volE}$ près, $u,u'$ unités | propositions 11.4 et 11.5 : $s_j(L,L')/s_j(L_0,L_0')=a^{\ell-\ell_0}a'^{\ell'-\ell_0'}$, $a,a'$ unités |
| `MinkowskiCounting` | équivariance du noyau sous le groupe de niveau (le nom est trompeur) | covariance de $A_j$, proposition 7.3 |
| `adm6` | la somme sur les classes, pondérée par les inverses des stabilisateurs, se calcule par les arêtes de la source ou du but | « one may sum the source edges from either end », preuve de 11.5 |
| `adm7` | si tous les coefficients de jets d'une série, pour des types d'arêtes $i_0$, sont de valuation ≥ $g$, l'application associée envoie le réseau source dans le réseau but, décalé de $g$ | **hypothèse 10.1**, inclusion (10.1) |
| `adm8` | `yv` préserve le réseau `M` ; `SelectionLemmas.adm3` | $y_vI_0\subseteq I_0$ |
| `adm11` | bornes de jets ≥ 0 | — |

Les conditions `adm2` à `adm7` jouent le rôle de l'hypothèse 11.3 de [Ad] (« one local coefficient model for the prescribed lifts »). `adm7` n'a été lue que tronquée.

**4. L'instanciation, et le chemin vers la racine.** `G.Joints.unit_bound_of_sum_over_primes : FGS.Stmt D → (∀ μ u w hg …, ∃ système, FGS.admitted D Sys Y5 ∧ bornes basses) → … → unitBoundAtTwistedPlaces`, où le système est construit sur la chaîne **tordue réelle** `TwLoc.Yt W μ` ; `unitBoundAtTwistedPlaces` est `UAt` en chaque place, et
`UAt X Y' K low u w hg` : pour `VV' ⊆ VVs ⊆ reps` et `F ∈ M`, `vKge Y' (yProd VV' F) (Σ_j (Σ_{VV'} max(gU − Pr, g0⁺) + Σ_{VVs∖VV'} g0⁺ + Σ_{reps∖VVs} g0⁺) + low)`,
c'est-à-dire le théorème 10.5 terme par terme de $D_B$. Puis `first_in_local_models : unitBoundAtTwistedPlaces → TupleLatticeValuation` (la borne sur tout `NP` : la troisième clause de `admG1`, cette fois pour la vraie chaîne), `kernel_valuation_served` (avec `CmpV`, d'où une borne `ColGe` sur les colonnes des formes tordues), et, par `revindex.py up` : → `stmt_proved` → `Pk.sum_over_primes_service` → `closed_servF_of_servT_of_dGamSize` → `closed_family_admissible_twist_link_alt` → `shape_closed_link_n_of_green` → `zero_free_all_of_green_v_win` → … → `allChi` (15 étapes). C'est le chemin des lignes servies de E5 bis.

**5. Qui démontre l'admissibilité du système réel.** Référents de `FGS.admitted` : `GlobalTheory.TwV.admissible_at_each_site` (1 892 755 lignes ; module `…SatakeParameters.JointSiteChainComparedCarriesAdmittedSystem`), `GlobalTheory.TwV.site_cmpLite_siteAdm` (2 903 894), `FGS.Pf.packet_statements_hold` (856 475), `Formalism.L2.KerInert.AdmLoc2.admissible_general_of_kernel_law : TranslatesOfInertKernelAtPlace → AdmGen2` (364 603), `admissible_entries_of_kernel_law`, `admissible_place_of_kernel_law`, `GlobalTheory.TwU.SiteSys.sysTw_sites` (217 734). Non lus.

**Verdict.**
- Hypothèse 10.3 et lemme 10.4 de [Ad] : **appariés** à `KernelCommutationUpToUnits` (démontré).
- Théorème 10.5 : **apparié** à `LowTermBound` (abstrait, démontré) et à `UAt` (instance sur la chaîne tordue, sur le chemin de `allChi`).
- Corollaire 9.2 : **apparié** à `Pend.LowAt` / `VolumeRatio₂`.
- Hypothèses 10.1 et 11.3 : **appariées dans leur forme** à `adm7` et au groupe `adm2`–`adm7` de `FGS.admitted` ; ce sont des hypothèses du théorème abstrait, démontrées pour le système réel par un bloc de deux à trois millions de lignes, localisé et non lu.
- Extrémité source de 10.6 : c'est `NP` (E24). Extrémité cible : `CmpV`, `ColGe`, non lus.
- La clause de divisibilité de `LatticeGrowthBound` sur la branche `LinkG` est portée par une chaîne nulle : à ne pas lire comme un énoncé sur la chaîne.

**Ce qui reste.** Lire `adm7` en entier et `admissible_at_each_site` (énoncés) ; comparer `ArchimedeanSignatureMatching` ; `CmpV` et l'extrémité cible ; et toujours `LPprime` pour la chaîne réelle.

## E26. Fermeture de 10.1 et 11.3, puis les pentes : 13.1, 13.4, 14.2, 14.5 (niveau « identification » pour 13.4, 14.5 ; « forme » pour 13.1, 14.2)

Outils, sur `export/out_sol`, le 29/11/2026 : `show.py [--value]`, `revindex.py refs` et `up`, `query.py cl`. Suite de E25 ; les pentes reprennent E3 et E19.

### A. Qui démontre l'admissibilité du système réel (10.1, 11.3)

- `GlobalTheory.TwV.admissible_at_each_site : TwV.Lt.AdmAtEnt2 → TwV.AllSites (… DV.Used D μ → OrbitPlaces.Stab0 D → FGS.admitted D (TwV.sysS H X std) (TwV.Joint.At.Y S))` (1 892 755 lignes dominées) : en chaque « site » (mot, uplet tordu μ, place, niveaux, données jointes), le système local réel est admissible, sous stabilisateurs triviaux.
- Son hypothèse `AdmAtEnt2` est un théorème : `TwV.Lt.inert_theta_admissibility_of_complex_multiplication : Formalism.L2.Th1.CM.CM2 → AdmAtEnt2` (928 759 lignes dominées, fermeture 119 167 déclarations). L'admissibilité du noyau thêta aux premiers inertes est donc tirée d'un énoncé de multiplication complexe (`CM2`, non lu).
- `TwV.site_cmpLite_siteAdm : AdmAtEnt2 → CurveEx → … → CmpLite … (chainAt H hT) ∧ SiteAdm …` (2 903 894 lignes) joint à l'admissibilité la comparaison `TwU.CmpLite` : une famille d'applications `cmp j` des réseaux de formes tordues vers les réseaux de coefficients, compatible aux relèvements (`cmp (j+1) y = Kz Ch j (cmp j x)` dès que `y` est l'image de `x` par la chaîne globale), et telle qu'au dernier étage `vGeLat (Int Lv m) (cmp m y) s → VGe D w (réseau global) y s`. C'est le passage de la divisibilité locale à la divisibilité dans le réseau global de l'étage $m$ : l'extrémité **cible** de l'hypothèse 10.6, du côté de la chaîne. `CurveEx` (existence des données de courbe CM en tout $p\ge5$ inerte, pour l'idéal `cc` et δ de E23) est fourni par `curveEx_of_cm`.
- Chemin : → `jointSite_chain_compared_carries_admittedSystem` → `modelsOK_of_joints` → … → `Svd.servH_row` (6 925 505 lignes dominées) → `servH_row_of_artin` → … : le même chemin `hServ` que 8.3 (E23). `servH_row` prend encore `AdmAtEnt2`, `CurveEx`, `AlgTAll`, `GenusOneModelExistsLattice`, `CurveDict`, `IntInert` en hypothèses ; elles sont déchargées plus haut (la preuve est sans axiome), points de décharge non relevés.

**Verdict.** Pour 10.1 et 11.3 : la forme est appariée (E25, `adm7` et le groupe `adm2`–`adm7`), le producteur pour la chaîne réelle est identifié et c'est un théorème. Restent non lus : son contenu (`CM2`, 0,9 M de lignes) et `adm7` en entier. Ces deux hypothèses passent de « écart possible » à « énoncé certifié, démonstration non lue ».

### B. Les pentes

**Théorème 13.4 de [Ad] = `Formalism.HN.TheoremF`** (démontré : `theoremF`). Hypothèses, dans l'ordre de l'énoncé Lean, et leur correspondant :

| `TheoremF` | [Ad], § 13 |
|---|---|
| `map (B i) (N i) ≤ cc` | $B_u(N_u)\subseteq C$ (hypothèse 13.1) |
| `B i ≠ 0 → htMap … (B i) ≤ h i` | $\operatorname{ht}(B_u)\le h_u$ « when $B_u\ne0$ » (13.1) |
| `s * Σ card (ι i) ≤ Σ card (ι i) * (muDef (N i) − h i)` | $s=\langle\mu(N_u)-h_u\rangle$ |
| `muMaxDef (N i) − h i ≤ s + u` | $U=\max_u(\mu_{\max}(N_u)-h_u)-s$ |
| `s − muMinDef cc ≤ HH` | $H\ge(s+\mu_{\max}(R))_+$ |
| `(1−δ) * card (κ ⊕ κ₁) ≤ card κ` | $\delta=1-D/D'$ |
| `Ball i (inl k) j = (Y'⁻¹ * Mat(B i) * Y i) k j` en la place `v` | $\rho A_u=B_{u,v}J_u$ (13.1) |
| `Σ hs2 (frK (γ i) (Ball i) − id) ≤ e * Σ card (ι i)`, `e ≤ 1/4` | $\sum_u\lVert A_u^*A_u-\mathrm{Id}\rVert_{HS}^2\le e\Delta$ |
| `re tr (frQ ∘ frQ) ≤ (1+η) (re tr frQ)² / card (κ ⊕ κ₁)` | $\operatorname{tr}(Q^2)\le(1+\eta)(\operatorname{tr}Q)^2/D'$ (13.2) |
| conclusion : `s − log (card I) − (1−δ)⁻¹ (4 u log (1 + HH/u) + (η + 4√e) HH) ≤ muDef cc` | $s-\mu(C)\le\big((\eta+4\sqrt e)H+4\min\{U,H\}\big)/(1-\delta)$ |

Seul écart : le reste. Lean a $4u\log(1+H/u)$ et un terme $\log|I|$ ; [Ad] a $4\min\{U,H\}$ et pas de $\log|I|$. Comme $u\log(1+H/u)\le H$ et dépasse $u$ dès que $H\ge(e-1)u$, **la borne de [Ad] est plus forte que celle que Lean démontre**. Sa preuve (intégrer la proportion des directions manquées, $\int_0^Hp(t)\,dt\le\min\{U,H\}$) n'est donc pas certifiée par cet appariement ; elle est à relire pour elle-même. L'inégalité (3.4) instanciée est `Lnk.Frame_at D etaB eB` (E19).

**Hypothèse 13.1 = deux clauses de `LatGeom`, fournies par le lien de division.** `Lnk.frameReal_at_of : RRFull → NuFull → rangs > 0 → DivData.OneMapIntoCC (D7.div D) → (∀ u, Bk u ≠ 0 → htMap … (Bk u) ≤ h u) → … → MatReal_at D sg de eB → FrameReal_at D sg de eB`. `DivData.OneMapIntoCC` est `∀ u, map (Bk u) (L (Nu u)) ≤ cc` : l'intégralité de l'application de périodes sur le réseau source agrandi. Elle figure dans la définition de `LinkDIV_at`. L'intégralité et la hauteur sont donc des clauses de l'interface de division, comme chez [Ad] où 13.1 renvoie aux inclusions de 10.6 et aux hauteurs de 15.1. Producteurs non remontés (`linkDIV_at_words`, `muZero_of_linkDIV`).

**Hypothèse 14.5 = `LinkS_at`, la conclusion du théorème S.** `LinkS_at L C0 Gam eta0 eta1 e0` : sous $C_0^{-1}\le d_u\Gamma^2/D^*\le C_0$,
- `hsSq L u u' ≤ (1+eta0) * duS u * duS u' / Dstar` pour $u\ne u'$ : la borne par paire $\lVert K_{uw}\rVert_{HS}^2\le(1+\alpha)n_un_w/D^*$ de (14.4) ;
- `hsDiagFull D u ≤ e0 * duS u` : (14.3) ;
- `Dall ≤ (1+eta1) * Dstar` : $D'\le(1+\beta)D^*$.

Mêmes trois bornes, même normalisation par le degré formel $D^*$, même condition $n_u\Gamma_0^2\asymp D^*$ ([Ad], proposition 15.4 (vi)). Dans `frame_at_of`, `sg = x^(−CH)` et `sg ≤ 1/20`, `de ≤ 1/4` : c'est son $\sigma=x^{-C_H}$. Producteur : `S.linkS_of_standing_hypotheses : StandingHypothesesWithConstants → ThmSOwn → CountOwn → LinkS Fm C0`, puis `theoremS_link_of_evaluation` → `theoremS_link_concrete` → `theoremS_transport_link_zero` → `link_alt_alt_bis` → `shape_closed_link_n_of_green` → … → `allChi`.

**Hypothèse 14.2 et lemme 14.4 = `MatReal_at` et `frame_at_of`.** `Lnk.MatReal_at D sg de eB` : il existe une place `v`, des matrices `Y`, `Y'`, `Ball`, des poids `γ > 0`, des colonnes complètes `Bf` et des matrices `Vr` avec `Ball u = Bf u * Vr u`, `Vrᴴ * Vr = 1`, `card (ιf u) = duS u`, la restriction de `Ball u` aux lignes de la cible égale à `Y'⁻¹ * Mat(Bk u) * Y u`, le défaut de restriction `Σ (card ιf u − card ι (Nu u)) ≤ de * RsG`, et `InputSG Bf γ Dstar η0 η1 e0` (les trois bornes ci-dessus pour les colonnes complètes). C'est l'hypothèse 14.2 ($\rho A_u=\kappa_uB_{u,v}I_u$, colonnes complètes $P_u$, identification $i_u$ isométrique sur le type prescrit) et le cadre du lemme 14.4 (compression par des isométries, $\vartheta=\Delta/\Delta_S$, $1-\vartheta\leftrightarrow$ `de`). `frame_at_of : FrameReal_at D sg de eB → ChProviso_at → ChCode_at → NuFull → Lat_at → Frame_at D (5*sg + 3*√de) eB` fait le passage du lemme 14.4 et du corollaire 14.6. L'identité de bascule (seesaw) qui, chez [Ad], justifie $\rho A_u=\kappa_uB_uI_u$ n'apparaît pas à ce niveau : elle est dans le producteur de `MatReal_at` (`matRealF_of`, non lu).

**Verdict pour les pentes.**
- Théorème 13.4 : **apparié** à `TheoremF`, hypothèse par hypothèse ; écart sur le reste, où [Ad] affirme plus que Lean.
- Hypothèse 14.5 : **appariée** à `LinkS_at` (théorème S), sur le chemin de `allChi`.
- Hypothèse 14.2 : **appariée dans sa forme** à `MatReal_at` ; son producteur n'est pas lu.
- Hypothèse 13.1 : **appariée dans sa forme** à `OneMapIntoCC` et à la clause de hauteur ; ce sont des clauses de `LinkDIV_at`, producteur non remonté.
- Hypothèse 13.5 (budget) : non confrontée ; elle correspond aux bornes `FParams`, `HHBound` de E19.

**Bilan au 29/11/2026 sur les vingt-deux hypothèses de [Ad].** Appariées : 8.3, 10.3, 12.3, 14.5. Appariées dans leur forme, producteur identifié ou localisé : 10.1, 11.3, 13.1, 14.2. En partie : 17.3, 10.6 (source : `NP` ; cible côté chaîne : `CmpLite`). Non confrontées : 6.1, 12.6, 13.5, 15.1, 15.3, 15.5, 17.2, 17.5, 17.9, 17.16, 17.18, 18.3. Théorèmes de [Ad] retrouvés dans l'export : 9.1 (`ThmAGauss`), 10.4 et 10.5 (`KernelCommutationUpToUnits`, `LowTermBound`), 12.4 (`Conclusion1`), 13.4 (`TheoremF`), 3.1 (`each_unit_bound_statement`, E17). Deux endroits où [Ad] affirme plus que l'export : le reste de 13.4, et la borne $d_u\tau_p$ de 12.4.

## E27. Les tailles archimédiennes : 15.3, 15.4, 15.6, 15.2, 16.5, et retour sur 14.2 (niveau « identification » pour 15.3, 15.4, 15.6, 16.5 ; « forme » pour 15.2 et 14.2)

Outils, sur `export/out_sol`, le 29/11/2026 : `show.py [--value]`, `revindex.py refs` et `up`, `query.py cl`. Suite de E26 ; reprend E17 et E19 pour les lignes A4 à A7.

**Hypothèse 15.3 (formule de masse) = `SiegelMassRatioCM`, et c'est un théorème.** `StandardLattice.SiegelMassRatioCM` : pour tout corps `K` avec `IsCMUnram K` et tout $M\ge3$,
`mass (stdForm K M) (stdLat K M) / mass (stdForm K (M−1)) (stdLat K (M−1)) = massRatioRightSide K M`,
avec `massRatioRightSide K M = ((M−1)! · (vInv K/π)^M)^(fDeg K) / √((2·vInv K)^(fDeg K)) · lValEta K M`, `vInv K = |disc K|^(1/(2 f))/2`, et `lValEta K M` le produit sur les idéaux maximaux de `K` de `eulerFac K M P` : $(1-(-1)^MN(P)^{-M/2})^{-1}$ si $P=\bar P$, $(1-N(P)^{-M})^{-1/2}$ sinon. C'est $L_F(M,\chi^M)$ écrit sur les premiers de $K$, donc exactement la proposition 15.4 (ii) de [Ad] avec $c=1$ : $\frac{\mathrm{mass}(M)}{\mathrm{mass}(M-1)}=\frac{((M-1)!(v/\pi)^M)^f}{(2v)^{f/2}}L_F(M,\chi^M)$.
- **Démontré** : `GlobalTheory.Mass.massRatio_all_unramified_cmFields : SiegelMassRatioCM`, à partir de `GlobalTheory.Mass.siegelMassRatio_holds : HermitianLatticesTheory.SiegelMassRatio` (fermeture 87 607 déclarations), énoncé plus général pour deux réseaux quelconques à base orthonormale de rangs $M$ et $M-1$ (`IsOrthoLattice`). La preuve passe par des densités locales de représentation (`HermRepUnram`, `LIStat`), non lues.
- **Le point laissé ouvert par [Ad] est tranché par l'export.** `IsCMUnram K` demande : `K` totalement complexe, `star` égal à la conjugaison dans tout plongement, et pour tout idéal maximal $P$ un entier $\theta$ avec $\theta-\bar\theta\notin P$. Aucune condition en 2. La formule est donc certifiée pour l'hôte, où 2 est totalement ramifié dans le sous-corps réel : la question de [Ad] (« whether [Gan–Yu, 10.20] covers these places ») ne porte plus que sur la littérature. Lean ne certifie que les **rapports**, pour $M\ge3$ ; c'est tout ce que 15.4 utilise ($k<M\le r$).
- Chemin : `massRatio_all_unramified_cmFields` → `compatibleSystem_hypotheses_of_localInputs` → … → `hypotheses_nonempty_of_unramified_exponents_alt` → `nonempty_hyps_definite_side_of_closed_bound`.

**Proposition 15.4 (iv), (v), (vii) = `Lnk.Count_at`** (ligne A6). `Count_at L C` : pour tout mot $u$, avec $T_u$ = `ColumnsAtT.T (Member.A (D7.mem D u))`,
$$\sum_j\frac1f\sum_\tau\log\frac{w_j(\tau)v}{\pi}+m\,\mathrm{lgG}-C\Big(L_a+\frac{m^2L_a}{k}\Big)\le\log T_u\le C\,m\,L,\qquad|\log T_u-\log T_{u'}|\le C\log k .$$
Soit (3.7) avec $e_6\ll L(1+m^2/k)$ [Ad, 15.4 (vii)], $\log T_u\le22mL$ [15.4 (v)] et la borne de variation $\log(\max T/\min T)\ll\log k$ qu'il demande au § 18.1. Producteur : `count_at_of`, dont les hypothèses se lisent sur la preuve de 15.4 : `VandermondeVariationBound` (ses produits de différences `vand`), `FactDuStar` et `FactDstar` (ses formules pour $d_u^*$ et $D^*$, points (iii) et (vi)), et `log (GamP …) / (f·k) ≤ 1`, qui est son point (i), $\log\Gamma_0\le fk$.

**Proposition 15.6 = `Lnk.SlopesM_at`** (ligne A7). $-C\,N_T\,a\,L_a(1+m/k)\le\mu(M_u)$ et $\mu_{\max}(M_u)\le C\,N_T\,a\,L_a$ : son $e_7\ll_\varepsilon N_TaL(1+m/k)$, terme pour terme, et la borne (K7) du § 18.1. Dans Lean, `slopesMF_of_count` déduit `SlopesMF` de `CountF` et de données numériques, comme sa preuve utilise $\log T_u\ll mL$. L'hypothèse 15.5 elle-même (le réseau de base comme somme orthogonale d'invariants dans des réseaux de Weyl $W_\lambda$) n'est pas confrontée ; seule sa conséquence l'est.

**Théorèmes 15.2 et 16.5, et hypothèses 13.1, 14.2 : les neuf clauses de `LinkDIV_at`.** Dans l'ordre de la définition :

| Clause de `LinkDIV_at L C Cabs CH` | [Ad] |
|---|---|
| `DivData.OneMapIntoCC` | 13.1, intégralité |
| `sFrame + muMax RR ≤ x^CH · b` | la coupure $H\le b/\sigma$, $\sigma=x^{-C_H}$ (14.5 ; § 18.2 : « a bound on $s+\mu_{\max}(R)$ ») |
| `ZeroAbove` | corrections nulles au-delà du seuil (§ 16) |
| `BesselId D` : `BuRational`, et il existe `V` tel que pour tout mot `u` il existe `a ≠ 0` et `U` avec `Bu u φ F = a * besS u (U φ) (V F)` | **14.2 et proposition 14.3** : $\rho A_u=\kappa_uB_{u,v}I_u$, une identification commune de la cible, une par mot pour la source, un scalaire non nul |
| `RRFull` | $R$ est un réseau |
| `Bk u ≠ 0 → htMap (Bk u) ≤ h u` | 13.1, hauteur |
| `muDual RR + h u − Fo ≤ MAIN u + C·N_T·a·La + C·m·(B0+Nc)·x^(Cabs·ε)` | (3.5), théorème 15.2 : $\mu^C+h_u-\mathcal L\le H_\Omega-A\log T_u+e_4$ |
| `∣Σ_w sz w (E u j w) − A·log (g 0 · g 1)∣ ≤ C·B0`, pour chaque étage `j` | théorème 16.5, sous sa forme par étage : $\lvert E_{uj}-Ag\rvert\le C_\varepsilon B_0$ |
| `∣(h u + A·log T_u) − (h u' + A·log T_u')∣ ≤ C·(N_T·a·La + m·B0)` | 15.2 : « $h_u+A\log T_u$ independent of $u$ » ; Lean demande seulement une variation bornée |

Corrige E26 sur un point : l'identité de bascule de 14.2 n'est pas enfouie dans `matRealF_of`, c'est la clause `BesselId` du lien de division. Producteur de `LinkDIVt` : `Formalism.L2.DIV.linkDIVt_of_rowsF : BridgeRowsF Fm Rw Cabs CH → LinkDIVt Fm Cabs CH` (446 008 lignes dominées), à partir de `DivisionRowsFace` ; non lu. L'hypothèse 15.1 de [Ad] (normes des noyaux, norme de l'accouplement final, facteurs de cadre, pente de la cible) est ce qui démontre la septième clause : elle n'est pas confrontée morceau par morceau.

**Verdict.**
- 15.3 : **appariée**, démontrée, et le doute de [Ad] sur le premier 2 est levé du côté de la preuve formelle.
- Propositions 15.4 et 15.6, théorème 16.5 : **retrouvés** (`Count_at`, `SlopesM_at`, clause 8 de `LinkDIV_at`), mêmes termes d'erreur.
- 14.2 : **appariée** à `BesselId` (révise E26, où elle n'était appariée que dans sa forme).
- 13.1 et 15.2 : clauses de `LinkDIV_at` ; l'énoncé est certifié, le producteur est localisé (`linkDIVt_of_rowsF`) et non lu.
- 15.1 et 15.5 : non confrontées en propre ; leurs conséquences (15.2, 15.6) le sont.

**Bilan au 29/11/2026, après E27.** Appariées : 8.3, 10.3, 12.3, 14.2, 14.5, 15.3. Forme appariée, producteur identifié ou localisé : 10.1, 11.3, 13.1. En partie : 10.6, 17.3. Conséquence appariée, hypothèse non confrontée : 15.1 (par 15.2), 15.5 (par 15.6). Non confrontées : 6.1, 12.6, 13.5, 17.2, 17.5, 17.9, 17.16, 17.18, 18.3. Théorèmes de [Ad] retrouvés : 3.1, 9.1, 10.4, 10.5, 12.4, 13.4, 15.4, 15.6, 16.5.

## E28. Ш et les places tordues : 17.3, 17.9, 17.10, 17.19 (niveau « identification » pour 17.3 et 17.10 ; 17.2, 17.5, 17.16, 17.18 non confrontées)

Outils, sur `export/out_sol`, le 29/11/2026 : `show.py [--value]`, `revindex.py refs`. Reprend E7 et E7 bis. Abréviation : `TP` pour `Formalism.MainNotions.TwistedPlaces`.

**Les quantités sont les mêmes.**
- `TP.etaSum L j = Σ_{w ∈ supp, muAt w ≠ mu0} lwP w · ramIdx w · etaJ j w` : c'est $H_j=\sum_w\ell_we_w\eta_j(w)$ de [Ad], (17.1), sur le support tordu.
- `TP.vvTerm D l = (Σ_{e ∈ Ico 1 t} shaLen l e) · log l` pour $l$ premier : c'est $V_l=\log l\sum_{e=1}^{t-1}\operatorname{len}\text{Ш}_l(E,e)$.
- `TP.gset D = {Host.g 0, Host.g 1}` : ses deux « generator primes ».
- `SizeData₂.dZ0 L j` : son $d_j^0$ ; `Rows.Data.D0` : son $D_0$.

**Hypothèse 17.3 = `TP.GeneratorPrimeEtaBound`, terme pour terme.** Pour tout étage $j$ et tout $l\in$ `gset` : `etaAt L j l ≤ log l · dZ0 L j · (gcost + gs + VVr D l + vhE D l + epsL l)` et `gcost ≤ C · x^C · etaSz`. Le lemme `TP.etaAt_le_g` en tire
$$\eta_{j,l}\ \le\ \log l\cdot d_j^0\Big(C\,x^C\eta_{\rm sz}+\frac2{l^2}+VV_r(l)+v_{hE}(l)\Big),$$
soit la borne de [Ad], $H_{j,l}\le d_j^0\big[Cx^C\eta_{\rm sz}+2/l^2+v_l(h_E)\log l+V_l\big]$, avec le même $2/l^2$, le même terme de nombre de classes et le même paramètre de taille. Producteur : `GlobalTheory.NLinkTyp.etaLoc_le_rhs_alt` (pour un indice local de caractéristique `Host.g k`, `etaLoc i ≤ Σ_{π ∈ Zgood} mult π · rhs …`), à partir de `PairedCharacterConditionAlt`, elle-même démontrée par `conclusion41_of_pAdicHodge_alt` (4 723 601 lignes dominées) et la réciprocité d'Artin (E7 bis) ; puis `typePrimeBound_of_etaBound_alt`, `localBoundTableAllPrimes_ramified_typePrimes`.

**Théorème 17.10 = `TP.etaSum_le`.** Sous `TP.AdmT L tb C P`, `∀ l ∈ gset, l ≠ 2` et la sommabilité de `vvTerm` :
$$\mathrm{etaSum}(j)\ \le\ d_j^0\Big(6+\nu+\log h_E+\log|G_{\rm rest}|+\sum_{l}\log l\cdot\lambda_G(l)\Big)+d_j^0\sum_l\mathrm{vvTerm}(l),$$
où la première somme porte sur les caractéristiques résiduelles des places tordues, et `lamG l = C·x^C·etaSz` si $l\in$ `gset`, `lamB l` sinon. Chez [Ad] : $H_j\le R_j^{\rm tw}+d_j^0(V_{g_0}+V_{g_1}+O_\varepsilon(b))$. Même structure : le facteur $d_j^0$, le terme $\log h_E$ (sa proposition 17.4 : « their class-number terms sum to at most $\log h_E$ »), la condition « $l$ impair ». Deux différences :
- Lean somme `vvTerm` sur **tous** les premiers ; [Ad] ne garde que $g_0,g_1$. La borne de Lean est plus faible et suffit, puisque `VVle` borne la somme sur tout ensemble fini de premiers. Cela confirme E7 bis et la formulation retenue au § 7 (a) de la synthèse : la borne **locale** n'est invoquée qu'en $g_0,g_1$, mais la borne **sommée** porte sur tous les ℓ.
- Hors de `gset`, Lean ne laisse pas un terme $R_j^{\rm tw}$ abstrait : `lamB` est une table par classes de premiers, et `AdmT` (dix-sept conditions) contient une borne par classe. Lus : `LargePrimeLengthVanishing` (pour $l>l^*$ hors d'un ensemble exceptionnel `exc`, les longueurs et le terme `BB` sont **nuls**, et $|{\rm exc}|\le(|TT|+2)(S_c+3\eta_{\rm sz}+t+8b/l^*+9)$), `RamifiedPrimeLengthBound` (en $l=q,d$, au plus $2C\,f\,m\,b$), et, d'après `lamB`, les petits premiers et 3 ($C\,f\,m\,b\log x+Cx^C\,\mathrm{large}_2^2$). Non lus : `MediumInertPrimeLengthBound`, `SmallInertPrimeSmallOrderLengthBound`, `SmallPrimeLengthBound`, `ExceptionalPrimesBounded`, `BandPlaceWeightApproximation`.

**Hypothèse 17.9.** Première moitié ($V_{g_0}+V_{g_1}\ll yB_0$) : `UpperTheory.Top.VVle E t B` dit que toutes les longueurs `shaLen` sont finies pour $0<e<t$ et que $\sum_{l\in S}\log l\sum_{e<t}\operatorname{len}\le B$ pour tout ensemble fini $S$ de premiers ; avec $B=\exp(x^\varepsilon/2)=\sqrt b$ (`VAt`, `VWin`, E7), c'est plus fort que ce qu'il demande. Seconde moitié ($R_j^{\rm tw}\ll d_j^0yB_0$) : c'est, dans Lean, la table `lamB` et les clauses de `AdmT` ci-dessus ; la forme diffère (une table par classes contre une borne globale admise), la conclusion est la même.

**Corollaire 17.19 (ce qui entre dans le budget) = `DIVinN_at` et `LinkN_at`.** `LinkN_at L j C : Summable vvTerm → etaSum L j ≤ dZ0 L j · (C·(f·m·b·L² + log²x·Nc) + Σ_l vvTerm l)` ; `DIVinN_at L j C : etaSum L j ≤ D0 · C · x^ε · (B0 + Nc)`. C'est « $H_j\ll_\varepsilon d_j^0\,yB_0$ » avec $d_j^0\le D_0$, la forme sous laquelle [Ad] l'injecte dans la borne de la cible. Consommateurs de `DIVinN_at` : `divinN_of_hypV`, `wire4F_alt`, `inpAt_of_alt`, `inEta_num`, vers la division (E7, E27).

**Non confrontées.**
- 17.2 (les « trims » et l'entier $a_0$) : candidat non vérifié, le terme `log (restRowsFiniteGroupCard)` de `etaSum_le`.
- 17.5 (comparaisons Hecke–Galois aux autres premiers) : candidates, les hypothèses de `PairedCharacterConditionAlt` (`GoodR`, `SemisimpleDecomposition`, `HostJ`) et `GlobalTheory.NLink.Hypotheses₂` ; non comparées.
- 17.16 et 17.18 (cadre hermitien des réseaux de Hecke ; le discriminant du réseau projeté dans la pente de la cible) : **non localisées**. Une recherche par nom ne donne que `GlobalTheory.IndefiniteRowSideFullHecke.CongruenceModuleMatrices.InMatrixCongruenceModule`, non lu. Fausse piste à ne pas reprendre : `PeriodLatticeAgreement.DiscrEta` est la formule $\Delta(\Lambda)=(2\pi/\omega_1)^{12}\eta(\tau)^{24}$, sans rapport avec le défaut η (elle confirme en passant la normalisation $\Delta(\Lambda)=1$ de E23).

**Verdict** (17.16 et 17.18 : corrigé en E29, elles sont localisées). 17.3 et le théorème 17.10 : **appariés**. 17.9 : appariée pour sa première moitié, par un énoncé plus fort ; forme différente pour la seconde. Corollaire 17.19 : retrouvé (`DIVinN_at`). 17.2, 17.5 : candidates. 17.16, 17.18 : non localisées ; c'est le seul endroit, à ce jour, où une hypothèse de [Ad] n'a pas de candidat identifié dans l'export, et l'auteur lui-même dit ouverte l'existence du cadre.

**Bilan au 29/11/2026, après E28.** Appariées : 8.3, 10.3, 12.3, 14.2, 14.5, 15.3, 17.3. Forme appariée, producteur identifié ou localisé : 10.1, 11.3, 13.1. En partie : 10.6, 17.9. Par leur conséquence : 15.1, 15.5. Candidates non comparées : 17.2, 17.5. Non localisées : 17.16, 17.18. Énoncés de budget et d'existence, non confrontés : 6.1, 12.6, 13.5, 18.3. Théorèmes de [Ad] retrouvés : 3.1, 9.1, 10.4, 10.5, 12.4, 13.4, 15.4, 15.6, 16.5, 17.10.

## E29. Par où le défaut entre dans la pente de la cible : 17.16, 17.17, 17.18 localisées (niveau « forme »)

Outils, sur `export/out_sol`, le 29/11/2026 : `show.py [--value]`, `revindex.py refs`, en remontant depuis `DIVinN_at`. Corrige E28, où ces hypothèses étaient dites non localisées : la recherche par nom avait échoué parce que Lean n'emploie ni « discriminant » ni « congruence » ; l'indice s'appelle `jw`. Abréviations : `DIV` pour `Formalism.L2.DIV`, `Indef` pour `Formalism.L2.Indef`.

**La remontée.** `DIVinN_at L j Ce` → `DIV.inEta_num` (et `inEta3_num`) : `(∀ j, DIVinN_at L j Ce) → … → DIV.InEta fam P0 ψ0 Zs μ Tw (fun _ => divSize L Ce)`, où
`InEta … bd := ∀ j, Σ_{w ∈ Tw} lw w · etaJW … j (μ w) w ≤ bd j · dZ`
et `divSize L C = C·x^ε·(B0 + Nc)`. C'est « $\frac1{D_0}\sum_w\ell_w\eta_j(w)\le C\,yB_0$ » du corollaire 17.19 de [Ad], avec `dZ` $=D_0$. → `DIV.twisted_place_eta_sum_le_extended` (la somme, divisée par le rang, de `lw · etaYOf` sur les places tordues est au plus `etaSumBound bd dg s j`) → champ `DivInputsDef3.hN` → `Indef.IndefSide.boundsMu`.

**Le défaut est une longueur de quotient de deux réseaux (17.16).** `DIV.DefFam.etaJW … j t w = BlockDat.etaW (L j t) (lvlA) (Zl j t) w`, et
`BlockDat.etaW B ℓ Z w := locLen w (BlockDat.Tl B ℓ Z) (BlockDat.cutZ B ℓ Z)`,
la longueur, localisée en $w$, du quotient du réseau `Tl` par le réseau `cutZ`, pour un bloc `B`, un niveau `ℓ` et un sous-espace `Z` de formes. C'est $\operatorname{len}_w(\Pi/\Pi^\circ)$ avec $\Pi$ la projection et $\Pi^\circ=M\cap W$ : le cadre de l'hypothèse 17.16 (un réseau, une forme hermitienne `HT`, un sous-espace des formes relevées). Les noms `Tl`, `cutZ` n'ont été lus que par leur rôle dans ces énoncés, pas dépliés.

**Proposition 17.17 = `DIV.DefFam.jw_le`.** `jw (HT j t) w (Tl j t) ≤ etaJW … j t w + dZ j t · (JJW … j t w + vw w (DG …) + vw w s)`, où `Formalism.DivisionValues.jw H w A = jIdx (hform H) w A` est l'indice local, en $w$, du réseau $A$ pour la forme $H$. Soit
$$\operatorname{disc}_w(\Pi)\ \le\ \operatorname{len}_w(\Pi/\Pi^\circ)+\operatorname{rang}\cdot\big(J+v_w(D_\Gamma)+v_w(s)\big),$$
l'inégalité (17.5)–(17.6) de [Ad] : $\operatorname{disc}_w(\Pi)=\operatorname{len}_w(\Pi/\Pi^\circ)+[\Pi^\circ:\Pi^\#]_w\le e_w\eta+D_0\,v_w(a_\#)$. Le terme en $a_\#$ (« $M$ autodual à un facteur près ») est ici la somme de trois valuations, dont celle de l'ordre des stabilisateurs `DG`. C'est ce que [Ad] dit de la source après sa proposition 17.17 : « the formal source works with the same three lattices … and bounds $\operatorname{disc}_w(\Pi)$ by $\operatorname{len}_w(\Pi/\Pi^\circ)$ plus a multiple of the rank ». Variante sous hypothèse d'exposant de relèvement : `DIV.lift_index_bound_extended`.

**Hypothèse 17.18 = `Indef.IndefSide.boundsMu`.** Sous cinq hypothèses générales (`DivisorInequality.BoundsMu`, `SpecDet`, `GramDeterminantQuotientMetric`, `LatticeGlue`, `RamBasic`) et pour un côté indéfini bien formé, si
- hors d'un ensemble fini `Sy` contenant les places tordues, la valuation du déterminant de Gram `Gm` est nulle, et sur `Sy` elle est au plus `D · gy y` avec `Σ_{Sy} lw · gy ≤ LG` ;
- en chaque place tordue $y$ et chaque étage $j$, `jw (HT j (μ y)) y (Tl j (μ y)) ≤ ramw y · J0 · D + ηy y j`, avec `Σ_{y ∈ Tw} lw y · ηy y j / D ≤ E2 j` ;
- `Σ_{Sy} lw y · 2/ℓ_y² ≤ E3` ;

alors
$$\mu(R^\vee)\ \le\ \mathrm{meanLog}(\kappa)+\sum_jl_3(j)+2\sum_j\sum_{y\in Tw}\ell_y\,\mathrm{ram}_y\,F_0(y,j)+L_G+\sum_j\big(E_1(j)+E_2(j)\big)+E_3 .$$
C'est l'hypothèse 17.18 de [Ad], $\mu(C)-c-\mathcal L\le\ell\sum(p_j-q_j)w_{j\rho}+e_{\rm geo}+\frac1{D_0}\sum_j\sum_{w\in S}\ell_w\operatorname{disc}_w(\Pi_{j,w})$ : `meanLog κ` est son $c=\mathbb E_\sigma\log\kappa_\sigma$ ; les `l3` sont les bornes de covolume par module (E21) ; `E2` est la somme pondérée des discriminants tordus divisée par le rang ; `LG` et `E3` forment son $e_{\rm geo}$. Sa remarque « in the formal source these local terms vanish by hypothesis » est la première condition (`vw y (Gm …) = 0` hors de `Sy`). Le $2/\ell^2$ de `E3` est celui de 17.3 (E28).

**Verdict.** 17.16, la proposition 17.17 et 17.18 sont **localisées et appariées dans leur forme**. Le mécanisme « une congruence relève la pente de la cible » est bien celui de la preuve formelle : le défaut est une longueur de quotient de réseaux, il majore un indice local, et la somme pondérée de ces indices entre dans la borne de la pente du réseau dual. Réserves : (i) `Tl`, `cutZ`, `HT` et `jIdx` ne sont pas dépliés, donc l'identification à $\Pi$, $\Pi^\circ$, à la forme et au discriminant repose sur la forme des énoncés ; (ii) les cinq hypothèses générales de `boundsMu` et leur décharge ne sont pas relevées ; (iii) le raccord entre `Rows.Data.etaJ` (dans `etaSum`, E28) et `DefFam.etaJW` passe par `NumTie`, non lu ; (iv) pas de vérification de convertibilité.

**Leçon de méthode.** Une recherche par nom a conclu à tort à l'absence (E28). La remontée par les consommateurs, depuis un énoncé déjà apparié, a trouvé en quatre étapes. Pour les conclusions négatives de l'appariement, la règle de l'article (§ 5.1) vaut aussi : « non localisée » n'est établi qu'après avoir suivi le graphe, pas après un `--grep`.

**Bilan au 29/11/2026, après E29.** Appariées : 8.3, 10.3, 12.3, 14.2, 14.5, 15.3, 17.3. Forme appariée, producteur identifié ou localisé : 10.1, 11.3, 13.1, 17.16, 17.18. En partie : 10.6, 17.9. Par leur conséquence : 15.1, 15.5. Candidates non comparées : 17.2, 17.5. Budget et existence, non confrontées : 6.1, 12.6, 13.5, 18.3. Aucune hypothèse confrontée n'est absente de l'export. Théorèmes de [Ad] retrouvés : 3.1, 9.1, 10.4, 10.5, 12.4, 13.4, 15.4, 15.6, 16.5, 17.10, 17.17.

## E30. Dictionnaire des objets : les paramètres de la chaîne chez [Ad] et dans l'export (niveau « identification » pour les échelles, les rangs, les places et les poids)

Outils, sur `export/out_sol`, le 29/11/2026 : `fiche.py` (`Scale`, `Ranks`, `HCParam`, `Frame`), `show.py --value`. Texte de référence : [Ad], §§ 4, 5 et 7. C'est la seconde condition de l'appariement selon [Ad] : que les objets soient les mêmes. Préfixe omis : `Formalism.BasicNotions`.

### Échelles (`Scale`)

| [Ad] | Export | Remarque |
|---|---|---|
| $x$, $0<\varepsilon<1/52$ | `Scale.x`, `Scale.eps`, champs `one_lt`, `eps_pos`, `eps_lt : eps < 1/52` | même borne $1/52$ |
| exposant de fenêtre $J$ | `Scale.J`, `one_le_J` | |
| $L=y=x^\varepsilon$ | `Scale.L = x ^ eps` | |
| $b=\exp(x^\varepsilon)$ | `Scale.b = exp (L)` | |
| $a=xb$ | `Scale.a = x * b` | |
| $Z=\exp(x^{\varepsilon/3})$ | `Scale.X' = exp (x ^ (eps/3))` | |
| $b'=xb/Z$ | `Scale.b' = a / X'` | |
| $\lceil b'/(xn)\rceil$ (nœud aux places ordinaires) | `Scale.w'' n = b' / (x * n)` | sans partie entière |
| $Y_0=xnZ$ (coupure des exposants finis) | `Scale.X'' n = a / w'' n` $=x\,n\,X'$ | |
| $p=x^{-\varepsilon/8}$ (probabilité de tirage des colonnes) | `Scale.delta1 = x ^ (−eps/8)` | |
| — | `Scale.A = 26`, `Scale.p0 k = k² · x^26` | seuil entre « petits » et « grands » premiers dans `G.tv`, `G.Dp`, `G.Pr` (E24) ; sans équivalent relevé chez [Ad] |

### Rangs (`Ranks`)

| [Ad] | Export | Remarque |
|---|---|---|
| $k$, $m$ pairs, $t_r$ impair | `Ranks.k`, `m`, `t` ; `k_even`, `m_even`, `t_odd` | identique |
| $N_j=k+j(t_r+1)$ | `Ranks.N j = k + j * (t + 1)` | identique |
| $r=k+m-1$, $n_V=r+t$ | `Ranks.r`, `Ranks.nV` | identique |
| $t\ge r+5$ (§ 17.3) | `rank_add_five_le : (k + m − 1) + 5 ≤ t` | identique |
| $f=|\Phi|=2n$ | `Ranks.f = 2 * n`, `n = Frame.ord` | |
| $x^{1/2-\varepsilon}\le m\le x^{1/2+\varepsilon/2}$, $xm\le k$ (6.1) | clauses de `Lnk.Win_at` | identique ; `Win_at` ajoute $k\le n^2x^{1/2-\varepsilon}$, $k\le x^{e_K}$, $k\,b'\le a$ |
| — | `two_le_m`, `m + 3 ≤ k`, `3 m < t`, `m ≤ f ≤ k`, `m² ≤ N m` | contraintes de structure, absentes de (6.1) |

### Groupe, type CM, places

| [Ad] | Export | Remarque |
|---|---|---|
| $\mathcal G=(\mathbb Z/2)^2\times H$, éléments $(i,j,h)$ | `Formalism.D5.E0 × H`, `E0 = ZMod 2 × ZMod 2` | |
| $\Phi=\{(0,j,h)\}$ | `D5.InPhi g := g.1.1 = 0` | identique |
| $H$ cyclique d'ordre $n=2^e$ (cas de ζ) | `Frame` : `e`, `ord`, groupe `Idx ord`, surjection `h0` sur `HGrp e`, générateur `gen0` | Lean est plus général : `ord = c·2^e` (caractère quelconque) |
| places épaisses $(0,1,s)$, $s\in T_2+u_0$ | `D5.thickPl t = ((0,1), t)` ; `Host.thickPlaces = {tau2 (dig s + u0) : s ∈ T2}` ; `D5.IsThickAt T2 u0` | identique |
| sommets $(0,0,t)$, $t\in T$ | `Host.topPlaces = tau1 '' TT` | identique |
| places minces | `Host.IsThin` : dans `Psi`, ni sommet ni épaisse | |
| décalage $u_0$ | `Host.u0` | **un champ de l'hôte** : voir « Écarts » |
| $T_2$, $|T_2|\ge nx^{-\varepsilon}$ | `Host.T2` ; clause de `Win_at` : `x^(−eps) ≤ card T2 / n` | identique ; s'y ajoutent `second_set_no_relation` (E13) et la minoration de Behrend `secondSet_card_lower_bound` |
| $T$, $pn/2\le N_T\le2pn$ (lemme 5.1) | `Host.TT` ; `ChTT_at : delta1·n/2 ≤ card TT ≤ 2·delta1·n` | identique |
| $q\equiv3\ (8)$, $d\equiv7\ (16)$, petits premiers décomposés | `HostRaw.q`, `HostRaw.d`, `Host.split_small` (symbole de Jacobi $(-d/p)=1$ pour $p\le$ `splitBound`), `qd_big : 4·t·r + 1 < q, d` | `qd_big` sans équivalent relevé |
| premiers générateurs $g_0\ne g_1$ | `Host.g`, `g_prime`, `g_ne`, `g_level` | E28 |
| premier auxiliaire $T_u$ | `ColumnsAtT.T (Member.A (D7.mem D u))` | E27 |

### Poids et nœuds (`HCParam`, `wj`, `Lnk.Nodes_at`)

| [Ad] | Export | Remarque |
|---|---|---|
| $u_1(\rho)>\dots>u_k(\rho)$ dans $\frac12+\mathbb Z$ | `HCParam.u : Fin k → ℚ`, `u_half` | identique |
| $v_i\in\mathbb Z$, $v_i<u_i(\rho)<v_{i-1}$ | `HCParam.v : Fin (k−1) → ℚ`, `v_int`, `u_gt_v`, `v_gt_u` | identique (entrelacement) |
| paramètres de ligne $w_l^\circ(\rho)=b_1(\rho)+lh_0$, $0\le l\le m-1$ | `HCParam.b : Fin m → ℚ`, `b_int` | Lean ne suppose pas de progression arithmétique |
| nœuds $w_j(\rho)=w_{j-1}^\circ(\rho)+\frac12h_0$ | `HCParam.e : Fin m → ℚ`, `e_int` ; `wj D j τ = (D7.hc D τ).e (j−1)` | **le nœud est un champ du paramètre de Harish-Chandra** |
| $\frac12h_0\ge\frac12(t_r+3)$ (condition (P4)) | `gap_be : (t+3)/2 ≤ e j − b j`, `gap_eb : (t+3)/2 ≤ b (j+1) − e j` | Lean demande seulement ces écarts minimaux |
| $u_k(\rho)>-b$ au dernier rang | `u_last_gt : −b 0 < u (k−1)` | |
| (5.2), places épaisses : $b\le w_j\le b(1+x^{-2})$ | `Nodes_at` : `b ≤ w j ρ ≤ b + etaSz + 1` | fenêtre additive chez Lean |
| (5.2), autres places : $w_j\le2xb/Z$ | `Nodes_at` : `w j ρ ≤ 2 * b'` pour `InPhi ρ` non épaisse | identique |
| — | `Nodes_at` : `1 ≤ w j ρ` sur Φ | |
| (5.2), poids : $\lvert a_t/b-x\rvert\le x^{-1}$ | `Win_at` : `∣aT t / b − x∣ ≤ 1` ; `aT t ≤ 2 a` | **Lean demande moins** |
| mots $u\in\mathcal W$ | `Rows.Data.Word` ; `Win_at` : `log (card Word) ≤ (k − 3) · log 2` | borne sur le nombre de mots sans équivalent relevé |

### Estimations analytiques attachées à l'hôte

| [Ad] | Export |
|---|---|
| (4.3) : $\lvert G_\eta(y)\rvert\le y^{1/2+\varepsilon}$ sur la fenêtre, pour $\eta=\chi_{-q},\chi_{-d},\chi_{-q}\chi_{-d}$ | `ChQD_at D x eps C` : `BoundsAtX` pour `psDir q`, `chDir d` et leur produit, de module $8qd$ |
| (4.4) : $\lvert G_{\chi_\psi}(y)\rvert/y\le\exp(-x^{\varepsilon/8})$ pour $y\ge\frac13\exp(x^{\varepsilon/3})$ | `ChThin_at D x eps c` : pour tout caractère de $E$ (`IsCharED`) et $y\ge\exp(x^{\varepsilon/3})/3$, `‖gChi χ y‖ ≤ y · exp (−c · x^(eps/8))` |
| l'usage de (4.4) dans la proposition 5.2 | clause de `Win_at` : `2 f (x+1) exp (−c6 · x^(eps/8)) ≤ 1/x` |

### Écarts et points à reprendre

1. **Les nœuds.** Lean n'impose pas $w_j=b_1+(j-\frac12)h_0$ : `HCParam` demande seulement des entiers avec des écarts d'au moins $(t+3)/2$ entre paramètres de ligne et nœuds, et `Nodes_at` leurs tailles. La chaîne de [Ad] en est un cas particulier. L'écart $c_h\ge755$ qu'il signale concerne un enregistrement particulier de la source ($T_O=\lceil x^{377}\rceil$, $4T_O^2+2t_r\le h_0$), que je n'ai pas localisé ; il ne touche pas l'interface.
2. **Les poids.** (5.2) demande $\lvert a_t/b-x\rvert\le x^{-1}$, `Win_at` seulement $\le1$. La proposition 5.2 de [Ad] utilise $x^{-1}$ pour remplacer l'échelle $y=a_t/w$ par $x$ à $2/x$ près ; avec la tolérance de Lean l'échelle n'est fixée qu'à $O(1)$ près. Comme $G$ est lipschitzienne ([Ad], § 2.1), cela coûte $O(1)$ par terme, mais la rédaction de la preuve lisible doit suivre l'un ou l'autre.
3. **Le décalage.** `Host.u0` est un champ de l'hôte : chaque hôte porte **un** décalage. [Ad] écrit que la preuve formelle établit sa borne « for every shift in its family » alors que lui en fixe un par point. À ce niveau, l'export ressemble à sa version ; la quantification sur les décalages, si elle existe, est dans la famille des hôtes (`FamP`, `supplyChi`), non lue ici. **L'écart « un seul décalage » relevé au § 4.3 de la synthèse est à réexaminer** avant d'être maintenu. (Tranché en E31 : l'écart est réel ; la famille contient un hôte par décalage, et `TiePts` les demande tous.)
4. **La fenêtre des nœuds épais** est additive chez Lean ($b+\eta_{\rm sz}+1$) et multiplicative chez [Ad] ($b(1+x^{-2})$) ; les deux sont compatibles dès que $\eta_{\rm sz}+1\le b\,x^{-2}$, ce que donne `Win_at` (`6 f (x+1)(etaSz+1) ≤ b/x`) à un facteur près, non vérifié.
5. **Non couverts par ce dictionnaire** : les réseaux (`Nu`, `RR`, `M`, `Mna`, `Vram`), les niveaux (`Levels`, `Lvl`), les mots et leurs poids de niveau zéro, le corps de coefficients `LL`, et la comparaison des translatés (5.1) avec le profil d'échantillonnage (`EAtH.shares`).

**Verdict.** Les échelles, les rangs, le type CM, les places épaisses et minces, les ensembles $T$ et $T_2$, les paramètres de Harish-Chandra et les deux estimations analytiques de l'hôte sont **les mêmes objets**, à trois écarts près (progression des nœuds, tolérance sur les poids, statut du décalage), dont aucun n'empêche de voir la chaîne de [Ad] comme une instance de celle de Lean. Les appariements E23 à E29 portent donc bien sur la même chaîne, sous réserve du point 5.

## E31. Les quatre énoncés de budget et d'existence de [Ad] (6.1, 12.6, 13.5, 18.3) face au sommet de la preuve (niveau « identification » pour la structure des quantificateurs)

Outils, sur `export/out_sol`, le 29/11/2026 : `fiche.py` (`FamCore`, `FamP`, `EAtH`), `show.py --value` (`ChainTied`, `TiePts`, `HasWindows`, `FamCore.Windows`, `ChebyshevInequalityOnFamilyWindows`, `ChebyshevInequalityOnWindows`, `ChebyshevInequalityAtWindowScale`, `EFamC`, `GChi`, `TopG`, `Lnk.Loss_at`, `Lnk.SlopesN_at`), `show.py Lnk.linkCore`. Reprend E4, E17, E19 et la séance 1 de `travail/fenetres/`. Tranche le point 3 de E30.

**La famille.** `FamCore eps` : un seuil `x1`, un ensemble d'échelles `Win` non borné, et **pour chaque échelle `x` un type d'indices `Ix x`**, non vide si `x ∈ Win`, avec une donnée `D x i : D7` et des tailles `L x i`. Les champs `R_eq`, `TT_eq`, `realisedChain_torus_eq`, `q_eq`, `d_eq`, `QS_eq`, `rd_eq`, `g_eq`, `pde_eq` disent que tous les membres d'une même échelle partagent les rangs, l'ensemble de colonnes $T$, l'ensemble épais $T_2$, les premiers $q$, $d$, le module, le discriminant racine et les premiers générateurs. **Ce qui varie avec l'indice est donc, pour l'essentiel, le décalage `Host.u0`.** `FamP eps` y ajoute les paramètres, les instances de réseaux et des constantes communes.

**Ce que le sommet demande : la chaîne pour tous les décalages.** `ChainTied Fm eD eL K cHH eK CL x := ∃ i0 m f pt av bv … , TiePts Fm x φ m f q d pt av bv ∧ …`, où
`TiePts … pt av bv := ∀ u0 : Frame.A φ, [le membre pt u0 a le cadre φ, les mêmes m, f, q, d] ∧ Host.u0 (… (pt u0)) = u0 ∧ ∀ t ∈ TT, aT t = av t ∧ bT t = bv t`.
`pt` est une application **des décalages $u_0\in H$ vers les indices de la famille** : il faut un membre pour chaque décalage, avec les mêmes poids $a_t$, $b_t$. La sommation sur les translatés qui fait apparaître $\delta_2/2$ (synthèse, § 6.4 ; `core_gm`) porte sur ces membres. [Ad] procède autrement : un seul décalage $u_0$, et un ensemble $T$ tiré au hasard dont tous les translatés $T_2+s$ sont également représentés (lemme 5.1, proposition 5.2). **L'écart « un décalage contre tous » est donc réel et structurel** : Lean moyenne sur $u_0\in H$ et doit construire la chaîne à chaque décalage ; [Ad] remplace cette moyenne par l'équirépartition de $T$ et n'a besoin que d'une chaîne. Les deux arguments sont valides ; celui de [Ad] demande moins à la fabrication. E30, point 3, est tranché : `Host.u0` est bien un champ unique par hôte, et la famille contient un hôte par décalage.

**Ce que le sommet conclut.**
- `linkCore : CountF → SlopesMF → SlopesNF → LatF → NodesF → FrameF CH → LossFS eL → CharF → WinF → ChosenTT → ChosenQD C5 → ChosenThin c6 → LinkIRR → LinkDIV Cabs CH → ∃ K cHH eK CL x0, ∀ x ≥ x0, x ∈ Win → ChainTied Fm Cabs eL K cHH eK CL x`. Chaque interface est de la forme « ∃ x0, ∀ x ≥ x0, ∀ i : Ix x, … » : vraie pour **tous** les membres.
- `ChebyshevInequalityOnFamilyWindows core Tied Fm eD eL := ∃ K cHH eK CL x0, ∀ x ≥ x0, x ∈ Win → Tied Fm eD eL K cHH eK CL x`.
- `ChebyshevInequalityOnWindows` : sous `EFamC Λ` (échantillonnage du niveau par tous les membres), `∃ x1, ∀ x ≥ x1, x ∈ Win → Level.Gm Λ x ≤ x^(1/2 + (eD + eL + 7)·eps)`.
- `ChebyshevInequalityAtWindowScale … la Λ := ∃ eD eL ε₁ > 0, ∀ eps ∈ (0, ε₁), ∃ Fm, EFamC Λ ∧ FamCore.Windows la ∧ OnFamilyWindows Fm eD eL`, avec `Windows la := ∀ y, ∃ Y ≥ y, ∀ x ∈ [Y, Y^la], x ∈ Win`.

**Confrontation.**

| [Ad] | Export | Écart |
|---|---|---|
| 6.1, 18.3 : pour ε arbitrairement petit, des $Y$ arbitrairement grands, une paire $(q,d)$ sur une fenêtre $\supseteq[Y,Y^{3/2}]$ | `ChebyshevInequalityAtWindowScale` avec `la = 3/2` : $\exists\varepsilon_1$, $\forall\varepsilon<\varepsilon_1$, une famille avec `Windows la` | Lean : tout $\varepsilon$ petit, exposants $e_D,e_L$ fixés **avant** ε ; [Ad] : ε « arbitrairement petit », exposant fixe $8\varepsilon$. Même logique (son corollaire 2.5) |
| un maillage $x_{i+1}-x_i\le Kx_i^{3/4}$, puis interpolation par convexité | `∀ x ∈ [Y, Y^la]` : tout point de la fenêtre | Lean en demande plus (synthèse, § 6.4) |
| en chaque point : rangs (6.1), $T_2$, $T$, **un** décalage $u_0$, poids et nœuds (5.2) | en chaque `x` : un membre par décalage (`TiePts`), mêmes rangs, $T$, $T_2$, $q$, $d$ (champs `_eq`), nœuds (`Nodes_at`), fenêtre (`Win_at`) | **un décalage contre tous** |
| conclusion : $D_{u_0}\le x^{5\varepsilon}\mathcal B$, $\mathcal B=N_Ta(1+m^2/k)+2nm^2bx^\varepsilon$ | `ChainTied` contient `ErrWindows`, `BNBounds`, `RestSize` ; `ch_top` : `gapA ≤ x^(C·ε) · errorBracketSizeWindows`, dont les deux premiers termes sont $\mathcal B$ (E19) | Lean garde un troisième terme, $n_{T2}\,k\,b\,x^\varepsilon/(n\cdot nx^{-\varepsilon})$, et un exposant $C\varepsilon$ dépendant de $e_D$, $e_L$ |
| 12.6 : les réseaux locaux et la source (12.4) sont réalisés, et $e_1+\max_ue_{2,u}$ tient dans le budget | `LossFS` (`Loss_at` : `ΣΣ ASK − Ga ≤ C·N_T·m·b·x^(eL·eps)`, et `IOsum ≤` la même borne) ; `SlopesNF` (`SlopesN_at` : $\mu(M_u)+Ga+Fo-Ee_u-\mathrm{LoU}_u\le\mu(N_u)$ et la majoration de $\mu_{\max}(N_u)$ à $C\,m\,B_0$ près) | ce sont les lignes A1 et A2 avec leurs erreurs (E17) ; producteurs `losses_of_small_share_weight` (à partir de `LinkG`) et `slopesNF_of`, démontrés. [Ad] a $e_1$ et $e_{2,u}$ explicites (12.3), (12.5) ; non comparés terme à terme |
| 13.5 : les colonnes de Bessel réalisent (13.1)–(13.2) et $e_3$ tient dans le budget | `FrameF Fm CH` (`Frame_at`, E26), avec `FParams`, `HHBound` (E19) | apparié par E26 ; même $\sigma=x^{-C_H}$ |
| 18.3, budget final : $e_1+9\bar e_2+8V_M\le(1-\delta_\varepsilon)x^{5\varepsilon}\mathcal B$ | `each_unit_bound_statement` puis `ch_top` : la perte de source entre comme terme additif et à travers $U$ (E19) | même structure ; coefficients non comparés |
| l'échantillonnage : translatés de $T$ équirépartis (5.1) ; parasites $\le x^{1/2+\varepsilon}$ (4.3) | `EAtH` : `shares : Frame.Shares φ TT (x^(−1+eps))` (profil 4 : 3), `bdG` (caractères parasites bornés point par point), `bdL` ($\lvert L'/L(1,\chi)\rvert\le C\log x$), `kept`, `ps` | Lean traite un niveau de caractères quelconque ; [Ad] seulement ζ, où le profil est trivial |
| la borne de Ш accompagne la même famille | `GChi ψ s x H TT t := EAtH (Level.cyc ψ) H TT s.x s.eps 4 ∧ VVle (H.E) t (√(s.b))` | un seul témoin pour l'échantillonnage et pour Ш (synthèse, § 6.4) ; chez [Ad], 17.9 est une hypothèse séparée |

**Verdict.** Les quatre énoncés de budget et d'existence ont leur analogue : 6.1 et 18.3 dans `ChebyshevInequalityAtWindowScale` et `ChainTied`, 12.6 dans `LossFS` et `SlopesNF`, 13.5 dans `FrameF`. Ils ne sont pas « appariés » au sens strict, parce que les deux preuves organisent différemment le sommet. Trois écarts, tous documentés et dans le même sens (Lean en demande plus à la fabrication, [Ad] en demande moins) : tous les décalages contre un seul ; tout point de la fenêtre contre un maillage ; un niveau de caractères contre ζ. Conséquence pour la preuve lisible : on a le choix. Suivre [Ad] donne un sommet plus léger, mais alors la conclusion de `linkCore` ne s'applique pas telle quelle et il faut redémontrer la proposition 5.2 pour un niveau quelconque. Suivre Lean donne un sommet certifié de bout en bout, déjà rédigé pour tous les caractères (`travail/fenetres/preuve-conditionnelle.md`, synthèse §§ 1.5 et 6.4), au prix de la famille indexée par les décalages.

**Bilan au 29/11/2026, après E31 : les vingt-deux hypothèses de [Ad] sont toutes confrontées.** Appariées (7) : 8.3, 10.3, 12.3, 14.2, 14.5, 15.3, 17.3. Forme appariée, producteur identifié ou localisé (5) : 10.1, 11.3, 13.1, 17.16, 17.18. En partie (2) : 10.6, 17.9. Par leur conséquence (2) : 15.1, 15.5. Analogue de structure différente (4) : 6.1, 12.6, 13.5, 18.3. Candidates non comparées (2) : 17.2, 17.5. Aucune n'est absente de l'export.

## E32. Inventaire des renvois de [Ad] à son manuscrit non publié, et ce qu'ils deviennent sur la route de Lean

Source : extraction automatique des motifs `[1, …]` dans le texte de [Ad] (version du 27/11/2026), le 29/11/2026 ; 86 renvois entre crochets, plus 2 écrits en toutes lettres (« Proposition 11.27 of [1] », « Proposition 15.25 of [1] »). Classement à la main, d'après le contexte de chaque renvoi. Décision de méthode (29/11/2026) : la preuve lisible suit la route de Lean et compare conceptuellement avec [Ad] ; un renvoi est donc **résolu** dès qu'il est remplacé par une définition ou une déclaration de l'export, même si [Ad] ne le démontre pas.

### Répartition

| Catégorie | Renvois | Ce que c'est | Devenir sur la route de Lean |
|---|---:|---|---|
| A. Définitions, conventions, renvois à ses propres hypothèses | 31 | 11.1, 11.3, 11.9, 11.23, 12.20, 16.5, 17.1, 18.9, 6.1 et la condition (D5), l'équation (15.5), les §§ 7.3, 11.1.2, 13, 14.2.1, 15.1, 15.6 (P1)–(P4), 15.14, 18, 18.7, les hypothèses 11.22, 11.38, 11.42, 14.71–14.76, 15.10–15.18, 17.36 | remplacés par les définitions de l'export. Fait pour les échelles, rangs, places, poids (E30) ; à faire pour les réseaux, les niveaux, les mots, les facteurs de cadre |
| B. Réduction et existence des paramètres | 19 | théorèmes 5.10 et 5.12 (choix de $q$, $d$), proposition 5.3 (grande hauteur), 5.15 (rangs, ×2), 5.16 et « Theorem A(i) » (tailles des nœuds, ×2), 5.17 ($T_2$), 5.20 ($T$ et orbites), 3.3 (contribution des places finies), 6.2 (existence de $g_0,g_1$), 18.7 (paramètres initiaux), lemme 16.10 ($t_r\le x^{401}$, $N_m\le x^{402}$, ×5), énoncé (C9) du § 5.8 (premiers dans les classes de rayon, ×4) | remplacés par les interfaces de l'hôte et de la fenêtre : `ChQD_at`, `ChThin_at`, `ChTT_at`, `Nodes_at`, `Win_at`, `EAtH`, champs de `Host` (E30, E31) ; `askExp`, `ch_balance` pour 3.3. **Non localisés** : le lemme 16.10 et (C9) |
| C. Théorie locale aux premiers inertes (§§ 8–9) | 8 | 8.4 (modèle CM à bonne réduction), le lemme 15.4 avec la définition 15.5 (droite de coordonnées), les §§ 8.2 et 8.5 (coefficients dans $W_p[1/p]$), 8.12 (additivité et relation de Frobenius de β), 8.16, 8.19, 8.21 (coefficients bornés, changement de coordonnées), 9.5 (calcul de hauteur 2), 9.6 (estimation d'orbite) | remplacés par `normalisedFamily_standardBases_integrality`, `B1`–`B4`, `ThmAGauss` (E23). 9.6 est redémontré dans [Ad] (son théorème 9.1) |
| D. Chaîne et réseaux (§§ 7, 10–12) | 18 + 1 | 7.1 (différente relative), 7.9 (iii) (covariance), 10.13 (comptage des réseaux décomposés), 11.4 et 11.8 ($y_vI_0\subseteq I_0$), 11.13 (Minkowski, ×2), 11.20 (×2), 11.25, 11.27, 11.30 (facteurs de cadre unités), 11.33 (estimation des coefficients), 11.35 et 11.37 (transferts), 11.36, 11.43 (×2), 12.16 et 12.18 (×2), 12.19 | remplacés par les conditions de `FormalGroupSystem.admitted` (`adm5` à `adm8`, `MinkowskiCounting`), `KernelCommutationUpToUnits`, `LowTermBound`, `Conclusion1`, `dG_spec` (E24, E25) |
| E. Places archimédiennes (§§ 13–15) | 9 + 1 | 13.12 et 13.19 (défaut de restriction des colonnes), 14.4 (quotients compacts), 14.65 (développement de Gram), 15.3 et 15.6 (formule d'aire CM), 15.21 (indices de niveau), 15.25 (encadrement de $X_u$), 15.27, 15.29 et 15.30 (déterminant des crochets, borne de Gram entière), 15.53, 15.70 (covolume signé) | remplacés par `CM.DegSt`, le théorème S (`LinkS_at`), `count_at_of`, `slopesMF_of_count`, `IndefSide.boundsMu` et les bornes `L3` (E26 à E29). 13.12–13.19 : candidat `MatReal_at` (borne `de`), non comparé |
| F. Ш (§ 17) | 1 | 17.32–17.35 (élagage des réseaux de Hecke) | non comparé (E28) |
| **Total** | **86 + 2** | | |

### Ce qui reste sans correspondant localisé

1. **Le lemme 16.10** ($t_r\le x^{401}$, $N_m\le x^{402}$), cité cinq fois. Candidats : la constante 401 de `VWinAt ψ 401`, et la clause `k ≤ x^eK` de `Win_at`. Aucune borne de `Ranks.t` en puissance de $x$ n'a été lue.
2. **L'énoncé (C9)** (existence du premier auxiliaire $T_u$ dans une classe de rayon, dans un intervalle court), cité quatre fois ; [Ad] le dit conséquence de théorèmes publiés. Candidats : les hypothèses `TorusPairsWithVariant` et `DataB` de `count_at_of` (E27), non lues.
3. **La proposition 5.20** (choix de $T$ avec une borne pondérée sur les orbites de Frobenius exceptionnelles). Candidat : `EAtH.shares` et `Host.card_bad_*`, non comparés.
4. **Les lemmes 13.12 et 13.19** et **les propositions 17.32–17.35**, candidats indiqués ci-dessus.

Cinq points à localiser, donc, sur quatre-vingt-huit renvois. Le reste est soit une définition, soit un énoncé que l'export contient sous une forme identifiée.

### Ce que [Ad] démontre en entier, et qui sert de matériau lisible

Ces passages ne dépendent du manuscrit que par des définitions ; ils sont réutilisables tels quels ou adaptables à la route de Lean.

| Passage de [Ad] | Contenu | Analogue certifié |
|---|---|---|
| § 2, théorème 2.4 | critère en fenêtres (coefficients de Taylor, paire de pôles la plus proche) | `Comparison₂.formB` ; synthèse § 1.5 |
| proposition 3.1 | la comptabilité des sept inégalités | `each_unit_bound_statement` |
| proposition 4.1, lemme 5.1, proposition 5.2 | le groupe de Galois de l'hôte ; tirage de $T$ ; l'excès comme combinaison de quatre sommes | `HostFactsS`, `ChTT_at`, `ch_balance`, `gmA_eq` (un seul décalage chez lui) |
| théorème 6.2 | maillage et convexité | sans analogue (Lean traite tout point) |
| théorème 9.1 | gain tronqué : trois comptes | `ThmAGauss` |
| lemmes 10.2, 10.4, théorème 10.5 | composition le long de la chaîne | `LowTermBound`, `KernelCommutationUpToUnits` |
| propositions 11.1, 11.4, 11.5, lemme 11.2 | transferts par Cauchy–Binet et Jacobi ; caractère d'étape ; relation de Hecke par le théorème binomial de Gauss | conditions `adm5`–`adm7` |
| proposition 12.1, lemme 12.2, proposition 12.4, théorème 12.5 | premiers d'ordre petit ; comparaison terme à terme ; borne d'indice ; pente de la source | `Conclusion1`, `SlopesN_at` |
| lemmes 13.2, 13.3, théorème 13.4 | pente moyenne par comptage des directions manquées | `TheoremF` (reste plus faible) |
| lemmes 14.1, 14.4 | dépliage de la période ; compression par isométries | `BesselId`, `frame_at_of` |
| théorème 15.2, propositions 15.4, 15.6 | hauteur ; rapport des masses et premier auxiliaire ; pente du réseau de base | `LinkDIV_at`, `SiegelMassRatioCM`, `Count_at`, `SlopesM_at` |
| § 16, théorème 16.5 | correction finie | huitième clause de `LinkDIV_at` |
| lemmes 17.1, 17.6a–c, 17.8, 17.12–17.15, proposition 17.17 | élagage ; opérateurs de Hecke entiers tirés des représentations galoisiennes ; défaut comme différence de valuations de mineurs ; discriminant et module de congruences | `jw_le`, `etaSum_le` |

### Premières pistes pour la phase « preuves lisibles »

Quatre énoncés certifiés ont, chez [Ad] ou dans la forme même de l'énoncé Lean, un argument court dont on voit le ressort :

- **Le gain tronqué** (`ThmAGauss` ; [Ad], 9.1) : trois comptes, et l'identité $(x-w)_+=x-\min(x,w)$ qui fabrique le poids de Riesz.
- **La relation de Hecke à travers un relèvement** (`KernelCommutationUpToUnits` ; [Ad], 11.5) : on compte des sous-réseaux par des coefficients binomiaux de Gauss, et le théorème binomial de Gauss fait apparaître les polynômes symétriques élémentaires en $q^{g-1},q^{g-3},\dots,q^{1-g}$.
- **La borne d'indice** (`Conclusion1` ; [Ad], 12.4) : une filtration dont le $k$-ième cran est engendré par $d\,m^{k+1}e_{k+1}(\kappa)$ éléments, et $\prod_v(1+m\kappa_v)-1\le2\sigma$.
- **Le discriminant d'un réseau projeté** (`jw_le` ; [Ad], 17.13) : $\operatorname{disc}(\Pi)=\operatorname{len}(\Pi/\Pi^\circ)+[\Pi^\circ:\Pi^\#]$, démontré en six lignes, avec un exemple sur $\mathbb Z^2$.

## E33. Le théorème 9.1 d'Adriazola est `kvalGe_gainA`, non `ThmAGauss` (correction de E23)

Outils, sur `export/out_sol`, le 29/11/2026 : `show.py [--value]`, `revindex.py refs`, `up`, `path`, `query.py cl` et `deps`. Détail dans `preuve-modulo-certifies.md`, § B.9.

- `GlobalTheory.KerGaussA.kvalGe_gainA : BeStd be → OrbitThetaExpansion Lc ep (-1) be → KvalGe … (KerStd.gainA Lc)`, 229 déclarations en propre, 116 944 lignes ; `revindex.py path` : n'utilise pas `thmAGauss` ; sur le chemin de `riemannHypothesis` (32 étapes, par `orbit_bound_rec`, `servH_row`). `KerStd.gainA` est $g_A$ de [Ad], (9.1), terme pour terme : exposants exclus `e < d ∧ s+e ∈ TT`, numérateur `alLoc` = différence des deux premières lignes, seuil `cap`, perte `N1·lgN(α) + N0·N1·lgN(taille−α) + lgN(α)²` = Δ. Lemme source `KerGaussA.kernel_bound` (hypothèses `IsLawOfLog`, `Th1.D.F1`, `F2`, `OwOK`, `TrDual`, non dépliées).
- `OrbitBoundStdRec.orbit_bound_rec : Shape → … → OrbitBoundWithoutOperator`, qui conclut `OrbGe … (max (G.g0 …) 0)` : c'est de là que vient la formule `G.g0`.
- `ThmAGauss` / `Loc.Cor2` (théorème de flot) sert à autre chose : `TwU.LowF.kval_orbit` conclut `FOrb − errF`, avec `FOrb = lpF p nP ((k−1)·wPl)` ; `FInert = (Σ_z FOrb)/nP` ; les pertes $\gamma W_c$ et $\frac{11}l\sum w$ de `Loc.Cor2` sont dans `errF` et `EatI` (`FInert_sub_EatI`).
- Origine des deux pertes : `local_bound_eleven_comparison` (perturbation du flot) et les rayons `rowRad` des lignes spécialisées en arrière d'un sommet (déduction, preuve de `ThmAAssembly` non suivie).

**Complément (même jour) : (H), la seconde borne et le lemme 10.2.** Dans `FormalGroupSystem` (FGS) : `Pf.ea_InClassA R' j h F` = « il existe des $g_i$ entières avec $F=\sum p^{-i}h^ig_i$ » ; `Sys.hhA` $=\sum_su_s\sum_{a,b}S^p_{s}S_{s+1}$ ; `Pf.ea_RestSU` = le noyau à l'échelle `vp` (`vp^(p²−1)=p`) est de classe A relativement à `hhA u`, $u$ entier : c'est la condition $\Theta(\varpi X)\in\mathcal C(h_\upsilon)$ de [Ad]. `Pf.RestGc` (prouvé par `Pf.restGc`, 99 975 lignes, `path` depuis `riemannHypothesis` : oui, 27 étapes) = (9.5). `G7.kernel_a_one_generic` = théorème 9.1 sous classe A. `gv = FGS.gB`, `g0v = FGS.gA`, `Conclusion₂ = FGS.Pr` ; `FGS.Pr` = $\delta_{vj}$ de [Ad] terme pour terme. `Pf.PlacewiseLowerBoundEvenShift` (jets ≥ `gv − alEven`) et `Pf.RestBU` (jets avec arête de type $1\le i\le r$ ≥ `gv`) = seconde borne avec $J=\emptyset$ et $J=[i]$. `MassRatio₂`, `PointsLemma` = lemme 10.2 ($b_{vj}(0)$, $b_{vj}(i)$). `Pf.FormB` = hypothèse 10.1. Tous sont des composantes de `FGS.Conclusion₂` ou de sa preuve.

**Verdict.** Théorème 9.1, première borne : **apparié** (identification) à `kvalGe_gainA`. E23 avait apparié par la forme à `ThmAGauss`, qui est un second théorème, absent de [Ad]. Seconde borne ($g_B$), condition de classe (H), (9.5) et lemme 10.2 : **appariés** (identification), voir le complément.

## Synthèse

| Raccord | Cas (suggestions7bis) | Niveau |
|---|---|:-:|
| trois cartes (E3) | identité par construction (un seul champ `Bk`) | 3 |
| `gapA` → $G_\psi$ (E4) | identité `gmA_eq` + bornes individuelles | 3 |
| `key_identity5` (E1) | conversion par dépliage | 4 |
| `HypsAlt` → liens (E2) | branchement par application, 40 certificats + 6 données | 2 |
| gains `LinkG` (E5, E10) | `LPprime` : assemblage des arêtes reconstruit (4) ; rang par arête par récurrence sur le plus haut poids, formule de Weyl (2) ; admissibilité (Théorème A) | 2–4 |
| clauses inertes (E13, E15) | 5 729 théorèmes (6,43 %) livrent au moins une composante jamais lue ; 8 525 composantes inertes sur 19 107 ; poids mort mesurable ≥ 1,45 M lignes | 3 |
| comptabilité (E17) | onze hypothèses de `PointwiseBoundVariant` ↔ (A1)–(A7), (H) de Nelson ; conclusion = Théorème 58.1.1 ; chaque hypothèse rattachée à son interface de `linkCore` ; (A4), (A5), (H) sortent toutes de `LinkDIV` | 3 |
| preuve courte de Sernau (E18) | même architecture, noms tous nouveaux ; épine dorsale `grh` → `star_inequality` → Théorème C → Selmer → `GaloisRep` ; 165 composantes inertes | 2–3 |
| bilan original exact (E19) | `Ga_bound5` : $\mu_R$ se compense entre `s_lower5` et `SlopeIneq` ; `ErrX5at` = somme des erreurs, certificat $(1,1,1,1,1,A,1)$ | 3–4 |
| bilan court exact (E20) | `star_inequality` = modèle à trois réels : $H$ = `mainAmount`, $F=fa\log^4b$, $\rho=m\,\mathrm{rem}$, $I=10\log(1+2b^2)\,fa\log^3b$ | 4 |
| divergence (E21) | minoration du covolume cible : Arakelov sur Shimura (original, 75 M lignes) contre déterminant de chaîne et Selmer (court, 36 M) | 2–3 |
| transformation recompilée (E22) | deux clauses inertes du Théorème B court retirées ; recompilation et axiomes contrôlés ; gain net nul (preuves partagées) | 4 |
| objections de Nielsen (E16) | Γ = champ porté, jamais lu ; modèle dégénéré = témoin d'un `∃` recopiant $Z$ ; hauteur = expression explicite ; aucune dépendance de `divClausesR_of` | 3 |
| pages (E6) | étages de la chaîne ; étape « tuer, détecter » reconstruite (proposition) | 4 |
| Ш → `LinkN` (E7) | défaut = module de congruences (4) ; borne locale et multiplicité `dZ0(j)` = dimension (3) ; mécanisme par Hodge p-adique (1–2) | 3 |

## E34. Les types de l'inégalité des diviseurs sont des caractères de torsion

Chaîne lue sur l'export : `Indef.DefBase.mk` prend un type abstrait `Tup` et un élément de base ; `DIV.DefFam.base` y met le paramètre `T` de `DefFam` et `DefFam.μ0` ; `DIV.colFam` $=$ `FamIn.fam (colIn …)` fixe `T` $=$ `DIV.TupF TU`.

- `DIV.Chr F E L` $=$ `MonoidHom (Units (AfE F E)) (Units L)`.
- `DIV.Tup F E L S` $=$ sous-type de `Chr` donné par `tupGrp` $=$ `finChar` $\sqcap$ `kills (range idF)` $\sqcap$ $\bigsqcap_v$ `kills (wildAt E v)` $\sqcap$ $\bigsqcap_v$ `kills (inertAt E v)`.
- `DIV.mu0` $=1$. `TupF TU` $=\{\tau : \tau=\mu_0\ \text{ou}\ \tau\in TU\}$.
- `colIn` : valeur du caractère du $j$-ième relèvement $=$ `Chars.muVal Ch j P * xiVal τ P`.

Conséquence : les « types » de [PMC] B.15 sont les torsions anticyclotomiques modérées de la preuve raccourcie (V. Liu, § 2.3), et le type de base est la chaîne non tordue. Non vérifié : si `xiVal` reçoit $\xi$ ou $\xi^j$ au site d'appel. Voir `correspondance-deux-preuves.md`, § 8.

## E35. Définitions de l'inégalité des diviseurs, et sens de `jw`

Lues sur l'export (`DivisionValues`, `HermitianLatticesTheory`, `HN`) :

- `idx w A B` $=$ `lidx` $=\mathrm{long}_w(A/A\cap B)-\mathrm{long}_w(B/A\cap B)$.
- `jw H w A` $=$ `jIdx (hform H) w A` $=$ `lidx w A (dual h A)`, avec `dual` $=$ `E.hdual` $=\{x:\ h(y,x)\in\mathcal O\ \forall y\in A\}$. C'est donc $\mathrm{idx}_w(A,A^\#)$, le $\operatorname{disc}_w$ de [PMC] B.2 ; il vaut l'opposé de la valuation du déterminant de Gram d'une base locale (`JwGramW`, certifié).
- `lcv X L` $=\frac2{[K:\mathbb Q]}\log$ `HN.ht`, et `HN.ht` $=2^{n_\infty\,\mathrm{rk}}\lvert d_K\rvert^{-\mathrm{rk}/2}\operatorname{covol}$.
- `HN.muDef` $=2\cdot$`slope` $-\log2+\log\lvert d_K\rvert/[K:\mathbb Q]$ ; la seconde conclusion de `BoundsMu` est `lcv/D = -muDef`.
- `IsLocBasis` utilise `loc` (complément de $\mathfrak p\cup\bar{\mathfrak p}$), alors que le recollement utilise `localization₂` (complément de $\mathfrak p$).
- `detRatio XS XT φ v` $=\det\mathrm{Gram}^{XT}_v(\varphi s)/\det\mathrm{Gram}^{XS}_v(s)$, $s$ la base canonique.
- `IsRatHerm K0 H X` : coefficients dans $K_0$ et $X_v^{-*}X_v^{-1}=\sigma_v(H)$ pour tout $v$ ; `IsHermAt v0` : en $v_0$ seulement.
- Factorisation pour un type $t\ne\mu_0$ : en $v_0$ seulement, avec $\kappa_{v_0}\rho_t$, où `ρr t` $=\sigma_{v_0}$(`ρt t`) et $v_y(\rho_{\mu_y})=0$.

Faits de base certifiés dans `DivisionValues` : `LcvBasis` (covolume par une base), `ImageLcv`, `IdxLcv`, `IdxChange`, `ProdFormula`, `JwGram`/`JwGramW`, `RatHermLcv`, `DualMu`, `FinsumConj`. Métrique : `majAt b X v x y` $=\sum_i\overline{(X_v^{-1}x)_i}(X_v^{-1}y)_i$. `GramDeterminantQuotientMetric` ne donne l'égalité des déterminants de Gram qu'en $v_0$.

Démonstration rédigée en [PMC] B.15 (version 0.27), par une identité exacte ; un seul point admis, (Q), sur le log-covolume du réseau de base.

## E36. Les énoncés de V. Liu relus sur l'export raccourci

`export_short/out_read` (édition lisible de `grh-lean`), outils habituels. Trouvés identiques à l'exposition : `New.star_inequality`, `New.Data.span_short_integralRamified_eq_top` (A), `enough_forms` (B), `integral_forms_long` (C), `totalRemainder`, `primeSum`, `mainPrimeSum`, `mainAmount`, `directionAmount`, `jetSize`, `gain`, `loss`, `allowedLoss`, `IsExceptional`, `IsCollision`, `collisionSum`, `le_divisibilityBound` (terme $a/x_1$ présent), `liftLoss`, `IsChainDatum.gaugeLe_compositeLift_of_isFullMark`, `IsMarked.isOntoUpToColength_prod_scaledHeckeOperator_pow`, `mainAmount_sub_add_two_mul_sum_gain`, `TwistedLattice` (`IndexLe`, `integralVectors`, `covolume_add_index_nonneg`), `exists_hasSmallRatios_heightLe_liftDeterminant_div`, `heightLe_chainDeterminant_one_div`.

Torsions : `TameChar` (caractère de poids 0, part modérée, module $Q$ disjoint de son conjugué, premier à $MN$), `Twist` (part modérée non triviale sur $Q$), `MFoldTwist` (puissances $1..m$ non triviales). `liftDeterminant D ϑ j` utilise `TameChar.pow ϑ j` : le $j$-ième relèvement porte $\xi^j$. À comparer à E34, où `colIn` n'a pas de puissance visible. Détail : `correspondance-deux-preuves.md`, § 9.

## E37. Torsion du $j$-ième relèvement : ξ dans l'archive, $\xi^j$ dans `grh-lean`

Question laissée ouverte en E34 et E36, tranchée sur les deux exports.

- Archive : `DIV.colIn` passe `fun j τ P => Chars.muVal Ch j P * xiVal τ P` ; `GlobalTheory.Mem.R3.xiValOf I τ P` est la valeur en $P$ du caractère d'hôte `ColIn.xi I a` pour un $a$ tel que `tup I a = τ` (1 sinon) : aucun argument $j$. `Col.mtTyKK Ch sel mu j = glue (mtTyK Ch j) (mtTyQ R mu (QE sel mu))` : la part aux places de la torsion, `mtTyQ`, ne prend pas $j$ ; `lamQP ξ P n a b = lamQ (resChar ξ P) n a b`. `Col.rowTyQ` : inverse de `lamQP ξ P (N_m − 1) r (m·t)`. `Col.Chars.mk` : `muVal : Fin m → Pl → Units K`, indépendant du type.
- `grh-lean` : `liftChar D ϑ j = untwistedLiftChar D j * ϑ.toAutChar` ; `chainChar D ϑ j = liftChar D (TameChar.pow ϑ j) j` ; `TameChar.pow ϑ n` élève le caractère et sa part modérée à la puissance $n$ ; `liftDeterminant D ϑ j` utilise `goodLift D (TameChar.pow ϑ j) j` ; `MFoldTwist` exige $\xi^n\ne1$ sur le module pour $n$ dans `LiftIndex`.

Conclusion : même caractère aux $m$ relèvements dans l'archive, puissance $j$-ième dans `grh-lean`. Non examiné : si un changement de variables relie les deux, et la forme du facteur croisé (`ρt` chez nous, $\varrho_{i,j}$ chez V. Liu). Détail : `correspondance-deux-preuves.md`, § 9.


## E38. L'article de W. Banks confronté à l'archive (niveau « formule » pour deux lignes, « forme » pour deux autres)

19 décembre 2026. Question : que dit de l'archive l'exposition de Banks (arXiv:2612.09198v1), qui décrit la réécriture ? Lecture seule sur `export/out_sol` et `export_short/out_read` (commit `72fead1`), outils `show.py` et `revindex.py refs`. Détail, tables et commandes : `travail/banks/archive-et-banks.md`.

- **Constantes du terme principal : identiques.** `characterSumData.MAIN` $=a\big((\log a-1)-\gamma+\texttt{ell}(\texttt{chC})-\frac1{\lvert\Phi\rvert}\sum\log w\big)$ ; `New.re_logDerivMean_one_eq_add_re_logDeriv` : $\operatorname{Re}\texttt{logDerivMean}\,d\,1\,1=-1-\gamma+\operatorname{Re}\frac{L'}L(1,\chi_d)$. D'où $x\,R_1(x)=G(x)-g(x,\chi_d)$ entre le reste `primeRemainder` et nos sommes centrées. Réserve : l'instanciation de `ell` n'est pas retracée.
- **Le lemme 6.1 de Banks (`Data.totalRemainder_eq`) est le cas à deux poids de `ch_balance`.** Niveau formule pour D5a, rôle pour D5b et D5c.
- **Pertes par relèvement : même expression.** `LinkN_at` : $\texttt{etaSum}(j)\le d_{Z0}(j)\big(C(f\,m\,b\,L^2+\log^2x\,N_c)+\sum\texttt{vvTerm}\big)$ ; `BNBounds` : $B_0\le2\lvert H\rvert m\,b\,x^\varepsilon$ ; `New.Selmer.sum_localDefectBound_mul_log_le` : $\le4\cdot10^6e^{180}f\frac mk\,b\,L$. L'archive les porte en erreur ($m\,B_0$ dans A4, A5, A2⁺, H) et obtient $x/m+m$ ; la réécriture les absorbe dans `denominatorBudget` $=$ `errorUnit`$/(mk)$, d'où $m\le2\sqrt x$. La remarque 9.1 de Banks, donnée comme heuristique, décrit la forme de [PMC] D8b. Non vérifié : si la borne supérieure de (P1) sur $m$ sert ailleurs dans l'archive.
- **`NoRel` est la forme additive de `Parameters.IsSparse`** (logarithme discret sur un groupe cyclique, positions bornées par $n/(4L)$). Consommateurs du même côté : `Selmer.notMem_bPlaces_of_short_arc` et `Data.notMem_bPlaces_of_two_partners` dans la réécriture, `LongWindow.main` → `LinkN` dans l'archive (E13).
- **Forme normale.** `New.HasNormalForm` ($F(\varpi z)=W\cdot\exp(\frac{\varpi^{p+1}}p\,\texttt{couplingSum})$, `coupling` $=\sum X_x^{p^e}X_{\mathrm{pr}_e x}$) a la forme de `Loc.B0` (E23). L'accouplement β n'est pas identifié à `couplingSum`.
- **Écart d'instantané.** Banks cite `eventually_primeRemainder_le_mul_rpow` avec la constante $128\varphi(q_0)+32$ ; notre export a `eventually_primeRemainder_le_rpow`, sans constante.

Contrôle négatif : aucun. Limites : aucune convertibilité vérifiée ; les rapprochements de la réduction analytique (torsions de mauvais signe, $d$ fixé avant $x$ contre paire $(q,d)$ par échelle) s'appuient, côté archive, sur la synthèse § 3.4 et [PMC] A.2, non relus sur l'export dans cette séance. Prochain test : X1 de la note (ce qui force $(q,d)$ à dépendre de l'échelle).

## E39. Ce qui lie la paire $(q,d)$ à l'échelle : les fenêtres viennent de la route de Ш (niveau « énoncé lu » ; usages par projection seulement)

19 décembre 2026. Question (X1 de E38) : dans l'archive, qu'est-ce qui force $(q,d)$ à dépendre de l'échelle, et d'où viennent les fenêtres ? Trois candidats : borne des parasites, petits premiers décomposés, borne de type Ш. Lecture seule sur `export/out_sol` : `show.py`, `fiche.py`, `revindex.py refs`. Détail et commandes : `travail/banks/archive-et-banks.md`, § 10.

- **Trois conditions distinctes.** `Top.WinPair eps Y q d` : tailles ($\log q\asymp Y^{\varepsilon/5}$, $\log d\asymp Y^{\varepsilon/5}\log^2Y$), $q\mid d+1$, $p\mid d+1$ pour $p$ impair $\le Y^{\varepsilon/5}$ ; aucune condition analytique. `Top.PairGood` y ajoute `bounds` ($\lvert g_\chi(y)\rvert\le y^{1/2+\varepsilon/2}$ pour les torsions, sur tout $[Y,X]$) et `boxes` (`ZeroBox` pour les torsions des caractères réels). `V.JointWin 401` suppose $q,d>2X^{401}+1$ et $\log(qd)\le X^{\varepsilon/(4J)}$, et fournit une fenêtre $[Y,Y^2]\subseteq[X^{1/J},X]$.
- **Parasites.** Sur le chemin (`PairGood` : 22 référents, dont `hostOfFieldOf`, `supplyOfAdmOf`, `QH.pairEx`), mais `bounds` vaut sur toute la plage : ils ne créent pas de fenêtre.
- **Petits premiers.** `Host.split_small` : 19 référents directs. Dix consomment un seuil constant (3, 4, 5, 10, 13) ; `InertPrimeLarge.lt_prime` n'a qu'un référent, qui en tire $l\ge11$. Une seule chaîne dépend de l'échelle : `inert_primes_lower_bound` → `EstimatedPrimesExceedScale` → `window_length_le_ceil_at_scale` ($L_2\le2\lceil620/\varepsilon\rceil$, avec $L_1(p)=\lceil\log_p((kx^A)^4)\rceil$, $L_2=2\sup L_1$) → `window_length_lt_tile_length` ($L_2<\lceil x^{\varepsilon/8}\rceil$). Les seuils 11 et 13 sont ceux de la réécriture ($18480=2^4\cdot3\cdot5\cdot7\cdot11$).
- **Ш.** `Host.qd_big` ($q,d>4tr+1$) : 77 référents directs. `V.Win.window` : la fenêtre est un argument de tiroirs, pour éviter un ensemble `Exc` d'au plus $R$ entiers dans $]x^\eta,x^{C_t}]$, avec $J=2^{R+2}(C_t/\eta)^R$.

Résultat : les fenêtres viennent de la route de Ш, non de la réduction analytique. Corrige la lecture de E38 sur ce point.

Contrôle : `Host.rec` a 6 042 référents ; les usages par éliminateur échappent aux décomptes ci-dessus, qui sont des minorants. Limites : aucune preuve lue ; origine de `Exc` non lue ; `G.L2` a 48 référents non examinés, donc on ne peut pas dire qu'un seuil constant sur les premiers inertes suffirait. Prochains tests : X1a à X1d de la note.

## E40. Ce que les consommateurs de `Host.qd_big` en tirent : 13 usages réels sur 77 (niveau « preuve lue » pour le classement, partiel)

19 décembre 2026. Question (X1a de E39) : pourquoi $q,d>4tr+1$ ? Protocole : liste complète des 77 référents directs de `Host.qd_big`, impression des 77 preuves en une passe (`show.py --value --max 1500000`, 8 s), lecture de l'inégalité déduite à chaque occurrence. Détail : `travail/banks/archive-et-banks.md`, § 10.8.

- **Classement.** 7 transports de champ ; 57 n'en tirent que la positivité, la non-nullité ou une constante ($\ge2$, 3, 4, 16, $>21$, $\ge100$) ; 13 utilisent la taille relativement aux rangs. **Corrige E39**, qui présentait les 77 comme autant de consommateurs de la minoration.
- **Les 13, tous sur le chemin de `riemannHypothesis`.** (a) Tour cyclotomique : `Mu.half_not_dvd` ($\frac{l-1}2\nmid tr$) → `Mu.nu_eq_zero_of_qd` → `Mu.sum_nu_le` ; `CycDegRam.tr_lt_finrank_cyclotomic` ($tr<[E(\zeta_l):E]$). (b) Profondeurs aux premiers ramifiés : `localDelta_le_cuspTwistDepth` ($t<l$), `leafDepthRam_run` ($k\le l-1$), `SpecialSmall.at_one` ($2r\le l$), `szRow_primes_conductor` ($t\le q$). (c) Tailles : `hostSize_sqrt_gt`, `Ram.two_fm_le_rdE`, `NumSizes.numAt`. (d) Premier auxiliaire $g_k\equiv1\ (Q_Sqd)$ minoré par $q$ : `NeatUni.exists_trivial_stabiliser` ($2n_V\le g_k$), `DzType.big_of_le_nV`, `typePrime_large_and_ok`, `first_type_prime_large_of_record`.
- **Calcul.** L'hypothèse $q,d>2X^{C_t}+1$ de `JointWin` est la condition (a) à l'échelle de la fenêtre, puisque `admitted` donne $t(x)\le x^{C_t}$.

Lecture ⟦I⟧ : (a) et (b) sont le noyau, (d) est contournable (un $g_k$ choisi grand), (c) est de la comptabilité.

Limites : lecture des premières déductions seulement ; les preuves qui nomment la conjonction entière peuvent la réutiliser plus loin ; trois lignes de (d) lues sur l'énoncé ; usages par `Host.rec` non couverts. Prochain test (X1e) : l'analogue de `half_not_dvd` et de `tr_lt_finrank_cyclotomic` dans la réécriture.

## E41. Le même invariant cyclotomique dans les deux preuves : l'archive l'annule, la réécriture le paie (niveau « formule » pour l'invariant, « énoncé lu » pour le reste)

19 décembre 2026. Question (X1e de E40) : que suppose la réécriture sur les premiers ramifiés relativement aux rangs, et quel y est l'analogue de `Mu.half_not_dvd` ? Lecture seule sur les deux exports. Détail : `travail/banks/archive-et-banks.md`, § 10.9.

- **Hôtes.** Archive : $E\subset\mathbb Q(\zeta_{Q_Sqd})$, $2^{e+2}\mid Q_S$, indice de ramification 2 en $q$ et $d$ (`Conclusion1`). Réécriture : $E=\mathbb Q(\sqrt{-d})(\zeta_{q_1})$, $q_1=q_0\cdot3^{\lfloor\log_3s\rfloor+5}2^s$, $s=22\log_2m$ ; $m\asymp\sqrt x$, $r\asymp x^5$, $t=5r$, $k=r+1-m$ ; `constantBound_le` : $10^{12}(2d+6+q_0+\dots)\le\log\log B$. Même tour 2-cyclotomique ; régimes opposés pour les premiers ramifiés hors tour.
- **Invariant.** `KStar.Tree.nuOf l (cyc l E Ω) n` $=\min_{g\in G_E}v_l(\chi_l(g)^n-1)$, en $n=tr$. Réécriture : `New.Selmer.exists_cyclotomicChar_pow_sub_one_dvd`, $\exists\gamma\in G_E$, $\chi_\ell(\gamma)^a-1\mid\ell^h$ pour tout $0<a<t$, avec $h\le v_\ell(\texttt{chosenGroupOrder})$, et $h=0$ si $\ell>r^{16}$.
- **Comptabilité.** Archive : $\nu_l(tr)=0$ pour $l\nmid Q_S$, budget `nuBudget` $=\log Q_S+\log(tr)$. Réécriture : `clearingBound`, `twistError`, `crystallineLoss`, sommés sous `denominatorBudget` $=f\,a\log^3B/(mk)$.
- **Calcul.** $\nu_l(n)=0$ équivaut à $(l-1)\nmid n$ si $l$ est non ramifié, à $\frac{l-1}2\nmid n$ si $l\in\{q,d\}$. $tr$ impair règle le premier cas ; $q\equiv3\ (8)$, $d\equiv7\ (16)$ rendent $\frac{l-1}2$ impair, d'où le recours à la taille. `nu_eq_zero_of_not_dvd` appelle bien `nuLe` avec `tr_odd` et `nu_eq_zero_of_qd` (lu par `occ.py`).
- **Premiers auxiliaires.** `levelPrime` $\in[B^{10},B^{11}]$ : la famille (d) de E40 est contournable, comme conjecturé.

Résultat : la dépendance d'échelle de $(q,d)$ dans l'archive vient du choix d'annuler ce que la réécriture budgète. Limites : aucune preuve lue ; origine de $h\le v_\ell(\texttt{chosenGroupOrder})$ conjecturée ; usage de `nuL_eq_zero_of_qd` dans `TheoremBQD.main_of_alt` non lu, donc on ne sait pas si l'archive pourrait payer $\nu_q,\nu_d>0$ ; premiers de la tour non comparés. Prochains tests : X1f à X1h de la note.

## E42. Théorème B en $q,d$ : l'annulation de $\nu$ n'est pas lue ; la contrainte de taille est $r\,b/l\le m\,b$ (niveau « preuve lue », suivi textuel des lieurs)

19 décembre 2026. Question (X1f de E41) : $\nu_l=0$ en $l\in\{q,d\}$ est-il nécessaire au théorème B ? Protocole : termes de preuve imprimés en entier (`show.py --value --max 4000000`), recherche des lieurs et de leurs occurrences. Détail : `travail/banks/archive-et-banks.md`, § 10.10.

- **Clause non lue.** `KillingTwistedPlaces ρ` a deux clauses : $s_\Pi\le l^{-2}$ et $t\sum_{v\in Q}\mathrm{len}(O/(\zeta_v-1))\le l^{-2}$. `nuL_eq_zero_of_qd` (un seul référent, `TheoremBQD.main_of_alt`) ne sert qu'à la première. Dans `TheoremB.theoremB_of_admitted`, `hKill` n'apparaît qu'une fois hors lieur, sous `And.right`. La précondition cyclotomique ($tr<[E(\zeta_l):E]$, par `cycDegree_gt`) a 0 occurrence dans le corps de `hKill`.
- **$s_\Pi$ est porté additivement** dans `Conclusion2` ($\dots+s_\Pi+l^{-2}$) et borné en aval par $\nu_l+l^{-2}$ (`starG_of_thmB`).
- **Hypothèse non lue.** $x^{2C_t+5}<l$ dans `Conclusion2` : un lieur, 0 usage dans `theoremB_of_admitted` ; fournie par `ParameterChoice'.qd_pow`. `TheoremB.closingIneq` ne demande que $l\ge3$.
- **Contrainte réelle.** `bndB(l)` $=Cf(r(b/l+S_c+t+\eta+\log b)+mb)+P\log b$. `NLink.Small` exige `midG(l)` $\le2Cfmb$ ; `SpecialSmall.midG_alg` l'obtient de $2r\le l$, tiré de `qd_big` par `SpecialSmall.at_one`.
- **Calcul.** Il suffit de $rb/l\lesssim mb$, soit $l\gtrsim r/m$. Reste d'usage réel de $\nu=0$ : `Mu.nuSum` → `etaSum_le`, où ne pas annuler coûterait au plus $\log(qd)+2\log(tr)$.

Résultat : corrige E40, qui faisait de la famille (a) le noyau. La dépendance d'échelle de $(q,d)$ sur ce chemin tient à la perte $f\,r\,b/l$. Dans la réécriture, `localDefectBound` a la forme $f\frac mk B/\ell$ (définition lue ; raccord conjecturé).

Limites : suivi textuel, aveugle aux conversions ; six autres référents de `qd_pow` non lus ; origine du facteur $r$ non lue ; marge du budget en aval de `nuSum` non vérifiée. Prochain test (X1h) : remonter `Rw` de `closingIneq` à son producteur, et lire le producteur de `New.Selmer.defectBound`.

## E43. Le facteur $r$ de la perte en $q,d$ est dans l'énoncé du théorème local A (niveau « énoncés lus » ; un appel lu dans un terme)

19 décembre 2026. Question (X1h de E42) : $f\,r\,b/l$ est-il une majoration de comptabilité ? Protocole : remonter `hRw` de `TheoremB.closingIneq` à son producteur ; lire en face les producteurs de `New.Selmer.defectBound`. Détail et tables : `travail/banks/archive-et-banks.md`, § 10.11.

- **Chaîne archive.** `theoremB_of_admitted` appelle `TheoremB.rowBound` (une occurrence), alias de `RowBoundB.row_bound`, qui applique `ElementDenominator.thmA` en $e=2$, $h=\lfloor2b\rfloor$ (`rowAt_of_thmA`, `boundA_le`). `boundA` $=C(ne+1)\,r\,(eh/l+eS+e\log_lh+1+\eta)+n\,e(e+1)\,m\,C(h+1)$. `thmA_of_claim` et `claimA_of_steps` sont sur le chemin de `riemannHypothesis`.
- **Origine.** `claimA` : structure `TwoStep`, $\le2(ne+1)r$ générateurs tués par $l^{Y_A}$ ($Y_A\ni\lceil2eh'/(l-1)\rceil$) modulo $\le n\,e(e+1)\,m$ générateurs tués par $l^{\texttt{expLift}}$ ($\asymp h$).
- **Table de l'archive** (`TwistedPlaces.AdmT`) : décomposé $m\,e_P(l)$, sans terme de rang ; inerte $r\,h_B/l^2+m\,e_P(l)$ ; $q,d$ : $r\,b/l+m\,b$ ; petits premiers $m\,b\log x$ ; $l>l^\ast$ : $0$. Seuil $l_A=k\,x^\varepsilon/(m\cdot\texttt{de2})$. Budget `point_bound` : $2000(C+1)^3f\,m\,b\,L^2$. `log_qd_le` : $\log q,\log d\le L$.
- **Réécriture.** `dualDefect_le_of_few_low_weights` : $11f(m(a+1)+\operatorname{rg}(W+1))$, $a\approx b/p$, sous `NoMultipleNear`. `normLength_dualDefect_le_of_crystallineSizes` : $10^5(\operatorname{rg}\cdot\frac{2c_L}Q m+\mu\,c_L)$ ; branche ramifiée de `LettersReadThick` : $\ell\le Q$. `summand_defect_le_at_place` : $\operatorname{rg}\cdot$`defectBound` à tout premier. Sommes : `sum_localDefectBound_mul_log_le`, `sum_clearingBound_add_padicValNat_le` ($\le f\,a\log^3B/(mk)$).
- **Correction de E42.** `localDefectBound` est par unité de rang (`liftValuationBound` le multiplie par $\lvert r\rvert$). À normalisation égale, le coefficient de $B/\ell$ est $1$ (archive, ramifié) contre $m/k$ (réécriture), et non « $r$ contre $m/k$ ».

Résultat : le terme de rang plein de l'archive est dans son théorème local, et seulement aux places non décomposées. La réécriture a un théorème local plus fin sous des hypothèses du même type, et n'a aucun premier ramifié grand. ⟦I⟧ La minoration de $q,d$ tient à ce que l'archive les veut ramifiés et hors de sa classe « petits premiers ».

Limites : énoncés comparés, preuves locales non lues ; `IsUnramified` non relié à la ramification dans $E$ ; sort des inertes $l<l_A$ dans le budget non lu. Prochain test (X1i) : producteurs de `SmallPrimeLengthBound` et de `TwistedPlaces.admA`.

## E44. Deux mécanismes locaux dans l'archive : colonnes aux premiers décomposés, lignes en $q,d$ (niveau « énoncés lus »)

19 décembre 2026. Question (X1i de E43) : pourquoi $q,d$ ne passent-ils pas par la borne des petits premiers ? Protocole : producteurs de `SmallPrimeLengthBound`, lemmes appelés dans le terme de `UT.N.n_at_bounds_of_setup`. Détail : `travail/banks/archive-et-banks.md`, § 10.12.

- `HostRaw.small` = premiers divisant $Q_S$ ; `condN` $=Q_S\,q\,d$ ; `Host.small_le` : $4l\le$ `splitBound`.
- Borne des petits premiers : `costC` $=A\,f\,m\,h_B\,s_l+B\,f^2t^2n_V(s_l+\log_l(2h_B)+1)$, $s_l=\max(1,v_l(\texttt{condN}))$. Aucun terme de rang.
- Voie : `decl_split` (exige $(\frac{-d}l)=1$), `conclusion_split_alt` (bornes sur les colonnes), `bound_smallPrime_of_splitBound_cyclotomic`.
- En $q,d$ : `TheoremB.declNoColumns`, déclaration sans colonne ; borne par lignes = théorème A (E43).
- `Conclusion1` : le groupe de décomposition en $q$ préserve le type CM ; l'inertie en $d$ l'échange avec son complémentaire.
- Calcul : $(\frac{-d}q)=1$ car $q\mid d+1$.

Résultat : ⟦I⟧ le terme de rang en $d$ est structurel dans l'archive ($d$ ramifié dans le corps CM, pas de colonnes). En $q$, l'hypothèse de décomposition est satisfaite et l'absence de colonnes n'est pas expliquée.

Bilan de X1 : deux sources indépendantes de la dépendance d'échelle de $(q,d)$, la route de Ш (E39) et le théorème A appliqué aux lignes en $q,d$ (E42 à E44).

Limites : `declNoColumns` lu comme énoncé seulement ; producteur de `TwistedPlaces.admA` non lu ; champ de `Hypotheses₂` consommé non identifié. Prochain test (X1j) : lire `declNoColumns` et l'usage de `Conclusion1` en $l=q$.

## E45. Rien de lu n'interdit les colonnes en $q$ (niveau « preuve lue », suivi textuel des lieurs ; conclusion ⟦I⟧)

19 décembre 2026. Question (X1j de E44) : $q$ est-il traité par lignes par nécessité ? Protocole : terme de `declNoColumns` ; suivi du lieur de `hypL` dans les cinq termes de la voie par colonnes ; énoncés des entrées de cette voie. Détail : `travail/banks/archive-et-banks.md`, § 10.13.

- `Decl` est une partition nue ; `declNoColumns` met tout en lignes (un référent, `theoremB_of_admitted`).
- `hypL` : (1) $2\le l$ ; (2) `splitK` ou petit ; (3) non petit ⟹ non ramifié ; (4) $l\ne g_0,g_1$. $q$ viole (3).
- Dans `conclusion_split_alt`, `splitCase_bound_at_point_of_admitted_items`, `jump_and_length_of_admitted`, `jump_bound_of_admitted`, `length_bound_of_admitted`, seule la clause (4) est lue.
- Entrées disponibles en $q$ par leurs énoncés : `cycAt_of` (tout $i$), `locAll` (tout $l$), `decl_split` ($(\frac{-d}l)=1$, vrai en $q$ par calcul ; `HostAx.splitK_of_dvd` : deux places de $K$ au-dessus de tout $l\mid Q_Sq$), $s_0=s_l$ (`restNLevelExponent_of_odd`, calcul : $1=1$).

Résultat : ⟦I⟧ le traitement de $q$ par lignes est un choix. La minoration $q\ge2r$ issue du théorème A serait évitable ; celle de $d$ non ($(\frac{-d}d)=0$). $q$ garde ses autres usages de taille (E40, familles (b) à (d)) et la contrainte de la route de Ш (E39).

Limites : suivi textuel ; inductif `UT.N.Cyc` non déplié ; composantes de `ET.admitted` non examinées une à une ; insertion de `costC` dans `RamifiedPrimeLengthBound` non vérifiée ; `l ∉ gset` en $q$ non vérifié.

## E46. Réécriture : origine de $h\le v_\ell(\texttt{chosenGroupOrder})$ (niveau « preuve lue » pour le cas $\ell\le r^{16}$ ; lemmes appelés et énoncés pour le cas $\ell>r^{16}$)

19 décembre 2026. Question (X1g de E41) : la conjecture « $\gamma$ est un Frobenius en un premier de niveau » est-elle exacte ? Protocole : termes de `New.Selmer.exists_cyclotomicChar_pow_sub_one_dvd` et de ses deux lemmes. Détail : `travail/banks/archive-et-banks.md`, § 10.14.

- $g_0$ : générateur de $G_E$ modulo $\ker\chi_\ell$ (`exists_isGeneratorModKer`, par $\chi_\ell\equiv1\pmod4$). `IsGeneratorModKer.pow_sub_one_dvd` : $\chi_\ell(g_0)^a-1\mid\chi_\ell(\gamma)^a-1$ pour tout $\gamma$. C'est le minimum sur $G_E$, pour tout $0<a<t$.
- $\ell>r^{16}$ : témoin dans l'inertie en $\ell$ (`OddPart.exists_inertia_cyclotomicChar_eq`, $E\subset\mathbb Q(\zeta_{q_1d})$) ; $h=0$.
- $\ell\le r^{16}$ : témoin = Frobenius en une place choisie au-dessus d'un premier de niveau $p_i\ne\ell$ ; $\chi_\ell(\varphi)=p_i$ ; `levelPrime_pow_sub_one_dvd_chosenGroupOrder` : $p_i^a-1\mid\lvert\prod\mathrm{GL}_{rt}(k_v)\rvert$ pour $1\le a\le rt$.
- Un seul consommateur : `exists_ellVal_le_and_diagOp_mem_ellIntegralForms` (non lu).

Résultat : conjecture confirmée, avec la précision que $\gamma$ est le générateur et le Frobenius le témoin. Calcul : l'archive n'a qu'un exposant, $tr$, impair, donc $l-1\nmid tr$ pour tout $l$ impair non ramifié ; en $q,d$ l'image est d'ordre $\frac{l-1}2$ impair, d'où le recours à la taille. La réécriture a $t-1$ exposants, donc un invariant inévitablement positif pour $\ell\le t$, qu'elle paie.

Limites : usage des exposants $a<t$ non lu. Prochain test : `occ.py` sur le consommateur, pour voir où $h$ et $\gamma$ entrent.

## E47. La voie par colonnes en $q$, entrée par entrée (niveau « énoncés et définitions lus » ; conclusion ⟦I⟧)

19 décembre 2026. Question : lever les limites de E45. Protocole : déplier `UT.N.Cyc` ; lire les trois énoncés locaux ; balayer les énoncés des lemmes appelés par `conclusion_split_alt`. Détail : `travail/banks/archive-et-banks.md`, § 10.15.

- `Cyc N K LL` : $K\subset\mathbb Q_l(\mu_{\operatorname{ppcm}(l,N)})$, $LL\supset\mu_{\operatorname{ppcm}(l,N)}$, $N>0$, et $4\mid N$ si $l=2$. Aucune condition de ramification.
- `LiftK`, `InvariantsKilledOverCyclotomic`, `TBK` : pour tout $K$ vérifiant `Cyc`. Exposant de relèvement $e_L=32(2h\,s_N+1)+\lambda_N$, sans division par $l$.
- `hypL` : les cinq termes de E45 sont tous ceux qui le reçoivent ; clauses (1) à (3) jamais projetées.
- $q\notin$ `gset` par calcul sur `NTypes.g_cond` ($g_k\equiv1\pmod{Q_Sqd}$).
- $q$ a deux places dans $K=\mathbb Q(\sqrt{-d})$ (`HostAx.splitK_of_dvd`) ; la forme Jacobi exigée par `decl_split` n'est un fait de l'hôte que pour $l\mid Q_S$ (`QS_split`).
- Calcul : `costC`$(q)\le C'f\,m\,b$ sous l'hypothèse $(frt)^CL\le b/4$ de `midG_alg`.

Résultat : le constat de E45 tient. ⟦I⟧ Le traitement de $q$ par le théorème A est un choix de présentation ; non vérifiable sans réélaboration.

Limites : suivi textuel ; balayage par mots-clés ; champs de `Hypotheses₂` et `SetupAlt` non examinés.

## E48. Réécriture : les exposants $a<t$ séparent les torsions de Tate (niveau « preuve lue » pour l'usage ; énoncés pour le reste)

19 décembre 2026. Question (suite de E46) : à quoi servent $h$, $\gamma$ et tous les exposants $0<a<t$ ? Protocole : terme de `exists_ellVal_le_and_diagOp_mem_ellIntegralForms` (11 798 nœuds en propre) imprimé en entier, lieurs suivis ; champs de `IsPrimeTriangle`. Détail : `travail/banks/archive-et-banks.md`, § 10.16.

- Le générateur et sa divisibilité vont à un seul lemme, `exists_taylorWilesPlaces_hasRootChain`, qui fournit `IsPrimeTriangle ν w τ φ (g₁⁻¹) (rankDiff O) exponent (halfGap·h) (halfGap²²·h)` pour des places de Taylor–Wiles.
- `rankDiff O` $=\lvert n\rvert-\lvert r\rvert\le t$, impair.
- Champs : `prod_dvd` ($\prod_{k\ne e}(\chi^e-\chi^k)\mid\ell^h$ pour tout $e<\texttt{rankDiff}$), `four_mul_sq_dvd` ($4(\chi^{-e}-1)^2\mid\ell^h$), `pow_smul_eq_zero`, `exists_test_points` (Selmer des `tateTwist`).

Résultat : les exposants sont les différences $e-k$ entre torsions de Tate. ⟦I⟧ Dénominateur de type Vandermonde pour séparer les torsions par un seul élément ; l'archive ne manipule que $\chi^{tr}$, ce qui lui permet la parité.

Limites : preuve de `exists_taylorWilesPlaces_hasRootChain` non lue ; origine de l'exposant $tr$ dans l'archive non lue.

## E49. Levée des limites de E47 et E48 (niveau « énoncés lus en entier » pour A ; « preuve lue » aux sites d'appel pour B)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 10.17.

**A (archive, voie par colonnes en $q$).** Les 21 énoncés appelés par `conclusion_split_alt` sont lus en entier : hypothèses dépendant de la place limitées à $l\notin$ `gset`, $l\ne g_0,g_1$, `CycAt` avec un des trois énoncés locaux, $\pi\in$ `Zgood`. `Hypotheses₂` : sept énoncés publiés globaux. `SetupAlt` : huit champs, aucun indexé par une place ; de `Canon`, seuls `fam` et `cB` sont lus (pas `Canon.dc`, conditionné par « non inerte »). `DeRhamFamilyAwayAlt` = `G2a` : cristallin en toute place au-dessus de $l\ne g_0,g_1$. Pas de lemme $(\frac{-d}q)=1$ (`split_prime_jacobi_neg_d` porte sur un premier auxiliaire `q0 D`). Conclusion ⟦I⟧ de E47 inchangée.

**B (réécriture, exposants $a<t$).** Chaîne lue : `exists_taylorWilesPlaces_hasRootChain` → `exists_isPrimeTriangle` → `mul_prod_pow_sub_pow_dvd` ($n\prod_{k\ne a}(u^a-u^k)\mid\ell^{yh}$ si $t+2\le y$, $n\mid\ell^{3h}$) → champ `prod_dvd` → `ribet_columns`, qui pose $\chi_e=\chi_{\rm cyc}^{-e}$ et en tire `h_sep` → `exists_isCommonRibetElement_addVal_le`, avec la forme par blocs `fromBlocks T 0 0 (diagonal χ)`. L'interprétation de E48 (séparation des caractères diagonaux par un seul élément) devient un constat.

Limites : A, suivi textuel, pas de réélaboration, $\log b\lesssim L$ non lu ; B, preuve de `exists_isCommonRibetElement_addVal_le` non lue ; origine de l'exposant $tr$ dans l'archive non lue.

## E50. Trois lectures avant intégration (énoncés lus ; preuve lue par étapes nommées pour (b))

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 10.18.

**(a) Réécriture.** `exists_isCommonRibetElement_addVal_le` : représentation par blocs $\rho\oplus\mathrm{diag}(\xi_e)$, hypothèse $\prod_{k\ne e}(\xi_e(a)-\xi_k(a))\mid C$, conclusion : élément de Ribet commun de valuation $\le b_0+\sum b_e+t(\dots+2\lvert s\rvert v(C))+(\lvert J\rvert+1)v(C)$. La constante de séparation entre linéairement dans le dénominateur.

**(b) Archive.** L'exposant $tr$ : dans `NewPrime.FormVanish.two_mul_values_eq_zero` (seul référent de `exists_eps_eq_pow_nu`), l'autodualité conjuguée a pour multiplicateur $\chi=\varepsilon^t$ (`sd`, `hχ`), et $(\chi(g_0)^r-1)$ tue les valeurs de la forme bilinéaire des cocycles. $tr$ = multiplicateur fois rang. ⟦I⟧ puissance $r$ = déterminant ; étape `key` non lue. Le lien avec les $t$ caractères de la réécriture reste non établi.

**(c) Archive.** `lenA` : aux premiers décomposés, seules les places de `Decl.col` coûtent, $(2\deg\lambda\cdot m+1)\,e_A$ ; conjecture de E44 confirmée. `primeClass` : six classes, `ramQ` testée avant le symbole de Jacobi ; `SplitRowPrime` écarte nommément $l=q$, $l=d$, $l=g_k$ ; `dcOf` = `allRows` hors `SplitRowPrime`. L'exclusion de $q$ des colonnes est définitionnelle. Que la voie par colonnes fonctionnerait en $q$ reste ⟦I⟧ (E45, E47, E49).

Limites : (b) étape `key` non lue ; (c) aucune réélaboration.

## E51. Le trou sur Ш par la route courte (réécriture ; énoncés et définitions lus, preuves non lues)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 11.

Chaîne à référent unique du théorème C (`integral_forms_long`) à `exists_ellVal_le_and_diagOp_mem_ellIntegralForms`. Deux branches :

- **Ribet** (`ribet_columns`) : la représentation d'un relèvement est réductible ($\operatorname{tr}u=\psi\operatorname{tr}R+\sum_{e<n-r}\chi_{\rm cyc}^{-e}$) ; conclusion : élément de Ribet commun $d$ avec $v_\ell(d)+2v_\ell(G)\le\texttt{sel}+2(n-r)\texttt{ram}+r\cdot\texttt{localDefectBound}+\texttt{denominatorError}$. Trois lots : Selmer cristallin du bloc, `shaOdd` des torsions de Tate, perte locale (`Lift.dualDefect`).
- **Torsion** (`exists_mFoldTwist_hasDivisibleSelmerLengthLe`) : $\texttt{sel}\le\texttt{twistError}=(4f+3)\,r\,v_\ell(G)+2^{-\ell}$. Quatre étages : `SelmerDatum` et son invariant β (congruences vers la duale conjuguée, termes locaux) ; premiers liés ; polynômes de torsion (`TwistPolynomials.length_le`) ; racines de l'unité valables pour les $m$ premières puissances (`exists_rootsOfUnity_ellVal_eval_le`).

**Borne de type Ш** : `exists_length_shaOdd_le`, $X\le2^{4(N+t+3)^{27}}h(E)$, par Stickelberger (`OddPart.*`) et le nombre de classes ; partie impaire seulement ; uniforme en $e$ et ℓ.

Limites : aucune preuve longue lue (premiers liés, défauts duaux, attachement des représentations, systèmes de Stickelberger pour les valeurs $L$). Le rapprochement avec `TwSys.ThmC` de l'archive est ⟦I⟧.

## E52. Origine de l'ensemble exceptionnel et des fenêtres (archive ; énoncés lus, terme de `Win.exc` lu)

19 décembre 2026. Détail : même note, § 12. Lève la limite de E39.

`shaInv(L₁,l,e)` $=\operatorname{len}\operatorname{coker}((u^e\gamma)^{l^m}-1)$ sur le module d'Iwasawa (`Descends.eq_twLen`), engendré par $R$ éléments sous `Published.FerreroWashington` (démontré dans l'archive : `V.FW.ferreroWashington`) ; $R$ uniforme en $(q,d)$ pour $l=2$ (`baseRk`). `exists_centres_norm` : $R$ centres $s_i$ ; loin d'eux, $\texttt{twLen}\le R(\max(m,j_0)+c+B)$. `Win.exc` : `Exc` = entiers $e\le Z$ à distance $<l^{-\lfloor\log_lZ\rfloor}$ d'un centre, au plus un par centre. `Win.Good` : aucun exceptionnel dans $]x^\eta,x^{C_t}]$.

⟦I⟧ : centres = zéros de la série caractéristique ; la fenêtre exclut les exposants que ni la borne d'Iwasawa ni la borne de `LemmaK` (exponentielle en une puissance de $e$) ne couvrent. `HasMu` signifie « contient $\mu_l$ », non « μ = 0 ».

Limites : preuves de `exists_centres_norm`, `partA`, `partB`, `thmBab_of` non lues.

## E53. L'existence des objets par la route courte (réécriture ; énoncés et structures lus, preuves non lues)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 13. Guide : manuscrit `mjtb49/GRH` (commit `7fcfd68898`, produit par un agent d'IA, non relu) ; chaque point est relu sur `export_short/out_read`.

- `Data P` : 42 champs, tous arithmétiques (échelles, $m$, $r$, un ensemble de places, deux premiers de niveau, un premier $N$, deux entiers algébriques de norme prescrite). Espaces, formes et relèvements sont des fonctions de `D`.
- `eventually_exists_data` : existence pour tout $x$ assez grand, sans fenêtre ; seule hypothèse arithmétique : des premiers $\equiv1\pmod{M^k}$ dans des intervalles logarithmiques courts (`exists_prime_modEq_one_log_mem`).
- Théorème B (`enough_forms`) : $D>0$ et $O(\log b)$ translatés remplissent $(1-4/b^2)D$. Squelette : presque-isométrie de $e\circ P$ (défaut $5b^{-4}$) ; second moment $D\sum_g\lVert P^*\rho(g)P\rVert^2\le|\Gamma|(1+9b^{-4})(\dim S)^2$ ; $D\le|\Gamma|\cdot$ degré de Bessel $\cdot$ masse, par égalité des traces de Hecke entre signatures (`trace_heckeOnGood_eq`) ; algorithme glouton (`IsSpread`).
- Simultanéité : A engendre la source par des formes courtes et entières pour tous les translatés et conjugués à la fois ; B choisit ; C vaut pour toute famille presque pleine.
- Poids dominés : `star_inequality` 58,1 M ; C 36,3 M (62 %) ; B 0,89 M (1,5 %) ; données 0,17 M ; A 0,11 M (contenu partagé non compté).

⟦I⟧ : le second moment de B tient le rôle du théorème S de l'archive. Limites : aucune preuve longue lue (crible orbital, périodes de Bessel, comparaison de traces, engendrement par formes courtes).

## E54. La réalité des gains par la route courte (réécriture ; énoncés lus, preuves non lues)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 14. Guide : manuscrit `mjtb49/GRH`, § 4.1 ; relu sur `export_short/out_read`.

- `gain` est une définition, et $2\sum_p\texttt{gain}(p)\log p$ **égale** la somme de premiers pondérée (`two_mul_sum_gain_mul_log`).
- `exists_colengthDvd_gaugeLe_compositeLift` : en chaque $p$, sur un sous-module de colongueur $\le\texttt{allowedLoss}(p)\cdot\dim$, tout relèvement composé (toute torsion première à $p$) a une valuation $\ge\texttt{gain}(p)-\texttt{allowedLoss}(p)$. Quatre cas : gain nul ; collisions $\le$ `loss` ; premier exceptionnel (marque pleine, opérateurs de Hecke mis à l'échelle) ; $p=N$.
- Encaissement : `invGainFactor` $=\prod l^{-\lfloor\texttt{gain}-\texttt{err}\rfloor}\in\mathbb Q$, de norme $l$-adique exacte et de logarithme $\le-\sum\texttt{gain}\log p+\texttt{errorUnit}+b$ ; rationnel, donc commun à tous les conjugués.
- Poids dominé de l'énoncé central : 1,69 M (2,9 % de `star_inequality`).

⟦I⟧ : schéma de Tchebychev littéral ; la surjectivité à colongueur près des opérateurs de Hecke marqués tient le rôle du rang le long des arêtes de Hecke de l'archive. Limites : le trou correspondant de l'archive n'est pas fermé ; divisibilité des dérivées thêta, opérateurs d'arêtes, bascule et estimation complexe non lus.

## E55. Quatre recoupements de l'esquisse de Rubinstein 1.5.15 (réécriture ; énoncés lus, preuves non lues)

19 décembre 2026. Détail : `analysis/biblio-grh.md`, § 10.10. Texte : `analysis/sources_externes/rubinstein_outline_v1.5.15/rh-outline.pdf` (61 p., 11/12/2026).

- `New.Data.log_classNumber_le` : $\log h(E)\le x^{30}$, identique à son § 14.
- `New.CMLattice.chowla_selberg` : $\exists u$ de norme 1 en tout $p$, et pour tout $\sigma$, aire du réseau conjugué $\cdot\lvert\sigma u\rvert^2=\pi e^{\texttt{chowlaSelbergConst}\,d}\cdot2\pi/\sqrt d$ ; conforme à son § 7.
- `New.Data.IsExceptional` : $\chi_K(p)=-1$, non `IsPlusMinusOneModLifts`, `o₀` impair et $\le$ `ceilLogLifts` ; compatible avec sa définition du § 12, identité des deux formulations non établie.
- `Behrend.exists_large_sphere` a pour seul référent `New.exists_three_term_free` (poids dominé 13 272) : conforme à « a set of Behrend's type ». Chaîne à référent unique jusqu'au théorème final : `exists_large_isSparse` ← `exists_isSparse` ← `exists_isSparse_of_ranks` ← `IsLargeScale.exists_isAdmissibleData` ← `eventually_exists_data` ← … ← `New.grh` ← `riemannHypothesis`. L'ensemble clairsemé est donc une des données dont E53 lit l'existence.

Concordances avec E51, E53, E54 relevées dans la note. Limites : le reste de l'esquisse n'est pas recoupé (tour de Rallis, domaine de Siegel–Weil, représentations « graines », origine du couplage (12.12) à (12.14)) ; la recompilation avec $Q=1680$ est son affirmation.

## E56. Indice, covolume et inégalité abstraite du théorème C (réécriture ; énoncés et définitions lus)

19 décembre 2026. Détail : `analysis/biblio-grh.md`, § 10.11. Occasion : note de Pratt (`analysis/sources_externes/pratt_grh_from_abc/grh_from_abc.pdf`, 5 p., 4/12/2026) et remarque de Sawin rapportée par Rubinstein.

- `TwistedLattice` : 13 champs. Par torsion $\xi$ : un espace hermitien, une application `lift ξ` ; par $(\xi,\iota)$ : un réseau local sur les $\iota$-entiers, $\iota$ = (premier $\ell$, isomorphisme $\mathbb C\simeq$ `PadicAlgCl ℓ`). Aucun réseau global. `norm_inner_le_one` : le réseau en $\bar\iota$ s'accouple entièrement avec le réseau en $\iota$.
- `integralVectors L ι` $=\bigcap_\xi$ (torsions permises en $\ell$) des images réciproques de `lattice ξ ι` par `lift ξ`.
- `IndexLe L y δ` : $\exists e\ge0$, $\sum_{\ell\in U}e_\ell\log\ell\le\delta$ pour tout ensemble fini $U$ de premiers, et pour tout $\iota$ une matrice $u$ avec `Carries` : $\ell^{-e_\ell}\le\lvert\det u\rvert_\iota$ et $u\cdot y\subset$ `integralVectors`.
- `indexLe_of_colengthDvd` : `ColengthDvd M (integralVectors L ι) ℓ^j` avec $y\subset M$ et $j\le e_\ell$ entraîne `IndexLe`. Un seul sens.
- `CovolumeLe L y c` : pour tout $\sigma$, $\lvert\det$ `formGram` $\rvert\le e^c$ sur les coordonnées conjuguées de `lift 1 ∘ y`.
- `covolume_add_index_nonneg` : $0\le c+2\delta+n'(b_{\rm short}+b_{\rm denom})+b_{\rm volume}$, avec `HeightLe b_volume (ι ↦ volume L 1 / volume L (θ ι))` et `volume L ξ` $=$ `normDet (lift ξ)`$^2$. Seul référent : `integral_forms_long`. Poids dominés : 36 658 contre 36 279 722.
- En-tête de la preuve de `integral_forms_long` : `exists_hasSmallRatios_heightLe_liftDeterminant_div` donne, pour $1\le j\le m$, une hauteur $\le D(fa\log^4b/m-k\cdot$`directionAmount`$)$ pour `liftDeterminant 1 j / liftDeterminant (θ ι) j` ; `mainAmount` $=mk\cdot$`directionAmount` ; `directionAmount` $=\sum_\sigma($`jetSize` $-$ `primeSum`$)$.
- `star_inequality` : $m\cdot$`totalRemainder` $\le fa\log^5b$.

⟦I⟧ : le contenu de réseau du théorème C se réduit à la formule du produit (0,1 % du poids) ; le terme $Dh$ est la hauteur du rapport des déterminants non tordu et tordus. Limites : réciproque indice-colongueur non cherchée ; suite de la preuve de C non lue ; commentaires de Sawin non lus de première main.

## E57. Le théorème C : assemblage, poids et origine du terme principal (réécriture ; énoncés lus, preuves non lues)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 15. Guide : esquisse de Rubinstein 1.5.15, § 14.

- Assemblage de `integral_forms_long` : torsions et rapports à un pas (`exists_hasSmallRatios_heightLe_liftDeterminant_div`) ; formes auxiliaires engendrant la cible, entières après multiplication par $\gamma(\vartheta)$ et de norme $\le\exp(2x_1^2b^2)$ ; hauteur de $1/\gamma$ au plus $m^2tx_1$ ; rapport de la chaîne (`heightLe_chainDeterminant_one_div`) ; formule du produit (E56).
- Poids dominés sous C (36 279 722) : torsions et rapports 31 444 346 (86,7 %), dont `exists_isRegularFamily` 28 066 124, `Selmer.exists_mFoldTwist_hasDenominatorsLe` 25 436 840, `GaloisRep.sphericalCompat_of_odd` 16 023 511 (44,2 %) ; `heightLe_liftDeterminant_ratio` 2 706 844 ; `Exchange.exchange_identity` 2 171 545 ; formes auxiliaires 1 047 429.
- `exists_chainDeterminant_one_div_eq` : égalité entre le rapport de la chaîne et le produit des $m$ rapports à un pas, à $\binom m2$ facteurs `quotientRatio` près.
- `IsComparisonOperator.exists_normDet_sq_mul_det_eq` : $\texttt{normDet}^2\cdot\det(\texttt{liftCompression})=C\,(\texttt{heckeValueProd}(j,\vartheta)/\texttt{heckeValueProd}(j,1))^D$.
- `exists_heckeValueProd_eq_mul_prod_ratio` (lu dans le terme de `heightLe_inv_heckeValueProd_div`) : $k/2$ paires principales et $5m$ paires ramifiées, au carré. `heightLe_inv_ratio` : hauteur $\le6\cdot$`denominatorBudget` $-$ `directionAmount` par paire principale.
- Origine de `directionAmount` : taille exacte (`exists_log_norm_map_norm_sq_trivialLift_eq_add_sum_jetSize`, $\lvert r\rvert\le4f$) moins divisibilité plafonnée (`exists_rpow_neg_localPrimeSumTotal_le_norm_coeff`, `sum_localPrimeSumTotal_mul_log_le`).

⟦I⟧ : C exige une borne **supérieure** de divisibilité pour un relèvement explicite depuis $U(1)$, là où A exige une borne inférieure ; $h$ est la différence de deux quantités connues exactement, d'où son annulation. Limites : aucune preuve lue sous ces énoncés ; `SphericalCompat`, `IsMainPair`, `ClearsProjection`, `liftCompression` non lus ; pendant dans l'archive non cherché.

**Commentaires de Sawin** : non retrouvés. Essais : cinq recherches web, une page de forum (rstation.ai, post 103, lue en partie par un sous-agent), les sources LaTeX de l'esquisse (versions 1.5.13 et 1.5.15), qui citent « comments in an online discussion » sans adresse. La remarque reste de seconde main.

## E58. Le bloc galoisien du théorème C et la théorie de Hodge $p$-adique (réécriture ; énoncés lus, preuves non lues)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 16.

- `GaloisRep.SphericalCompat` : existence d'une représentation attachée à toute forme propre, et compatibilité aux places sphériques (bonne, sauts `jumps κ N`, polynôme de Hecke annulant le Frobenius). `Attached` : attachement approché, à $\eta$ près pour tout $\eta>0$, sur presque tous les Frobenius.
- Chaîne : `sphericalCompat_of_odd` 16 023 511 (44,2 % de C ; 27,6 % de `star_inequality`) ← `sphericalCompat_of_split` ← `exists_rep_of_cuspidal_type` ← `exists_padicRep_of_cuspidal_type_at_embedding` ← `exists_padicRep_of_pel` 14 837 590 ← `Variety.Model.exists_galois_rep` 6 980 000, `ThetaNull.nonempty_universalFamily` 1 245 776, `Variety.exists_model` 490 802.
- Tous rangs : `exists_attached_mul_prod_X_sub_C` ($n+t$ impair, facteurs $X-c_l$).
- Hodge $p$-adique construite dans le projet (`Period.Ainf`, `BPlus`, `Bmax`, `IsCrystalline := IsAdmissible ρ ⊤`). Entrées : `Variety.ellAdicCohom.isCrystalline_and_linearFrob_rel` (519 385) ; `Variety.Model.jumpsRelAt_of_isEigenQuotient` (1 710 165) sur `ellAdicCohom.woods_hole` (1 105 097) ; `Period.isCrystalline_of_trace_limit`.
- Usage pour Ш : `Lift.uniform_period_bound` (élément $a$ indépendant du réseau) et `Selmer.IsConjSelfDualOfLevel.inClass_localLattice` ; `IsCrystalline` a 35 référents.

⟦I⟧ : la perte locale en $\ell$ est bornée parce que la condition locale est cristalline à sauts bornés, avec des périodes à dénominateur uniforme. Limites : aucune preuve lue ; lien `uniform_period_bound` ↔ `localDefectBound` non suivi ; rien de comparé à l'archive.

## E59. L'existence dans la preuve d'origine : trois étages, un faisceau (archive ; énoncés lus, preuves non lues)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 17. Outil : `domsub.py` du scratchpad, étendu à `analysis/decl_domtree.tsv.gz`.

- Sommet : `allChi` 1 057 828 107 ; `everyCharacter_of_row` 816 218 138 ; `every_character_of_theta_integrals_local_matching` 441 562 352 ; `nonempty_hyps_definite_side_of_closed_bound` 381 136 356 (36,0 %) ; mécanisme `every_character_of_green_v_win` 16 637 584 (1,6 %) ; `vwin_of_row` 87 475 880 ; ligne `galoisLocalGlobalStrong_recParameter` 67 231 355.
- Hypothèses du théorème : `UnitaryGroupThirdPlaceHypotheses` (60 champs, fournie par `published_results_eigen` à partir d'`OpenLiteratureStatements`), trois énoncés thêta, `CovolumeBoundOfX`, `RecTExists`, lien `BoundAtTwoThreeFamilyFonAlt`.
- 48 093 enfants directs ; 22 de poids ≥ 1 M portent 268 004 275 (70 %).
- Étages : `open0_of_unitary_group_hypotheses` 24 387 810 (`OpenParameterStatements`, 12 champs) ; `ontoX_and_lamLow_of_unitaryGroupHypotheses'` 30 848 972 ; `hypotheses_nonempty_of_unramified_exponents_alt` 160 181 750, dont `large_unramified_exponent_bundles_exist_alt` 72 839 993, `allRows_of_open0_alt` 37 459 903 (`AllRowsAlt`, 26 champs homonymes de `HypsAlt`), `UT.GalC.final_alt_alt` 26 454 770 (`NLink.Final.mainTheorem`).
- `BundleCondition` : 7 champs (`R`, `S`, `P`, `pin`, `DH`, `C`, `B`).
- Galois : `Geo.geoOne_holds` 58 558 127, rang impair, type en $w_0$, modèle PEL, Lefschetz, comparaison cristalline ; pendant de `exists_padicRep_of_pel` (14 837 590) dans la réécriture.

⟦I⟧ : l'existence simultanée est une seule construction (un faisceau), les certificats en sont des propriétés. Appariement par rôle avec `Data`, A, B, C : § 17.5. `LinkIRR` non apparié.

## E60. Le couplage et la rampe sur l'export (réécriture ; définitions et énoncés lus, preuves non lues)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 18. Guide : esquisse de Rubinstein 1.5.15, (12.12)–(12.14).

- (12.12) ↔ `IsResolution`, `IsResolution.sum_smul_linearSeries`, `Parameters.IsResolutionProduct`.
- (12.13) ↔ `coupling`, `couplingSum`, `Parameters.partner` $=(-p^e)\cdot\tau$, `piPrimeInt_dvd_sum_linearSeries_sub_coupling` ; forme normale `HasNormalForm`.
- (12.14) ↔ `Data.localPrimeSum` (rampe), `Data.partnerMinTerm` (minimum), identité `Data.mul_sum_weight_sub_localPrimeSumTotal` ; `primeSum_eq_sum_localPrimeSum`.
- Coût : `CongruenceChoice.cost`, `exists_congruenceChoice_cost_eq_and_covers`, `exists_newDirection_dvd`.
- Plancher (A) : `Data.le_divisibilityBound` ← `IsWeakChainDatum.gaugeLe_restrictedChain_*`. Plafond (C) : `CMLattice.LeastValLE`, `leastValLE_partnerDegree_of_isCouplingFamily`, `IsCouplingFamily.isLowestTerm_pderiv_couplingSum` (coefficient unité) → `leastValLE_six_of_isCouplingFamily` → `Data.leastValLE_twelve_of_lt`.

⟦I⟧ : plancher et plafond sont deux lectures de la même forme normale. Limites : `HasNormalForm` pour les thêta du projet non suivi ; aucun pendant trouvé par noms dans l'archive (non conclusif).

## E61. `IsTiedPrimes` contre `TaylorWilesPlaces` ; plafond dans l'archive (énoncés lus)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 19.

- `Selmer.IsTiedPrimes` (8 champs) sert `exists_twistPolynomials` → `exists_anticyclotomic_twist` → `exists_mFoldTwist_hasDivisibleSelmerLengthLe`.
- `Patching.TaylorWilesPlaces` (3 champs, $m\mid q-1$) sert `exists_ellVal_le_and_diagOp_mem_ellIntegralForms` (3 226 288) → `exists_linearMap_eq_smul_mem_integralForms` → `exists_operator_ellVal_le_liftValuationBound` → `exists_operator_det_clearingBound` → `denominatorLe_clearingBound`.
- Réponse à la question laissée ouverte après E51 : les relations de type Taylor–Wiles de l'esquisse sont les secondes, non les premières. Aucune entrée antérieure n'affirmait le contraire.
- Archive : `Formalism.ExponentWindows.E.LevelData.Partner` est une autre notion (chemin `theorem_E_final_form` → `crystalline_lifting_second_form` → `Ln03.local_theorem_of_inputs`). Plafond de divisibilité : non trouvé ; par rôle, la cible y est minorée par Arakelov (E21).

## E62. La comparaison cristalline de la réécriture (définitions et énoncés lus, preuves non lues)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 20. Guide : manuscrit `mjtb49/GRH`, ch. 17.

- Cohomologie : `Variety.H N F n := Ext^n(N, F)` de foncteurs abéliens sur des anneaux test ; `ellAdicCohom` en dérive. Pas la cohomologie étale des schémas.
- Périodes : `Ainf = W(OFlat)`, `mu = [ε]−1`, `xi`, `Amax` (complété de $A_{\inf}[X]/(pX-\xi)$), `Bmax` ; `CrysPeriodAlgebra` ($p^3\mid\mu$ ; $\mu$ inversible dans $B_{\max}$) ; `IsAdmissible`, `IsCrystalline := IsAdmissible ρ ⊤`, `IsCrystallineUpTo`.
- Étapes et poids : `proper_base_change` 324 414 ; `isAcyclicOnPerfect_almostCoeff` 252 818 ; `finite_and_primitive_comparison` 51 213 ; `compatibleRootsAreLines_crysTest` 120 930 et `_padicTest` 65 520 ; `hasCrysComparison_chart` 314 352 (par `hasCrysComparison_of_etale`, `_of_witt`, `exists_etale_lift`) ; `mem_of_isClosedClass_of_isCharting` 266 396 ; `span_range_crysComparison_pull_eq_top` 384 303 ; `isCrystalline_and_linearFrob_rel` 519 385.
- Énoncé final : `CongruenceRelation` (identité entre points de la fibre spéciale) + `IsWeilPair` ⟹ cristallinité et relation $\sum m_i(u_i^*\otimes B_{\max})\circ$`linearFrob`$=0$.

⟦I⟧ : tours perfectoïdes sur cartes toriques, menées sur une cohomologie définie pour l'occasion. Total des nœuds cités ≈ 1,4 M (2,4 % de la réécriture). Limites : preuves non lues ; côté archive non lu.

## E63. Forme logique de l'existence d'origine : `LargeBaseCondition` et les deux passes (définitions et énoncés lus)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 21. Corrige le § 17.7 de la note.

- `LargeBaseCondition KP Q R` : implication « à grande échelle, tout cœur $Q$ est $R$ » ; non une existence. `ExBL := ∃R, LargeBaseCondition ∧ ExB (Q' ∧ R) Lk` ; `ExB` : un faisceau par point bon ; `BundleWitness` 16 champs.
- Contenu existentiel : `HostExW` (hôtes sur un ensemble d'échelles) ; `BaseCond.ex` (base de corps de coefficients contenant tout ensemble fini prescrit) ; `FirstG` (cœur construit, non tordu) ; `ExportF` ; `SecondG` (base agrandie, torsion évitant $A$, cœur construit, tordu partout, bon) ; `classSel` ; `DesignChoices`. `MemberE` = les quatre conditions de retordage. `TwDat` 10 champs.
- Poids sous `large_unramified_exponent_bundles_exist_alt` (72 839 993) : `exists_baseLattice_of_prime_alt` 48 786 377, dont `sFino_and_secondNo_of_rat_cusp_finl` 28 701 610, `exists_baseLattice_of_pair_alt` 11 066 126, `all_stages_of_specializations_alt` 4 249 693 ; `datExt0_of_hypotheses` 11 014 428 ; `exBL_isLinked_prmR_alt` 4 697 483. Assemblage : `memberE_of_steps2` 2 390 043, `baseCond_KPx` 152 260.

⟦I⟧ : les deux passes de retordage tiennent le rôle des torsions du théorème C de la réécriture, placées avant et non dedans. Limites : preuves non lues ; nœud de 28,7 M non lu ; `KPx` non interprété.

## E64. Nœud de 28,7 M, base, Hodge $p$-adique d'origine ; correction de E58 (énoncés lus, preuves non lues)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 22.

- `HeightCounting.Up.sFino_and_secondNo_of_rat_cusp_finl` (28 701 610 ; 1 735 déclarations) conclut `SpectralFiniteness ∧ SecondNonvanishing` ; `SecondNonvanishing` = la `Pass` de la seconde passe. Poids propres : `lam_copy` 5 288 919, `sigSpan_copy` 4 099 232, `heckeTie_of_same` 2 176 473, `goodTw_transfer` 2 039 565, `fullRk_basisOf_transfer` 1 869 439, `same_basic` 1 699 268, `move_xd` 1 660 156, `listPin_copy` 1 398 644 ; quatorze déclarations = 85,7 %. Énoncés de transport sous `HEq`.
- `Mem.Base` : corps de coefficients `LL` galoisien, sous-corps `Ks ≤ LL0`, racines de l'unité, capitulation (`capit`). `Enl`, `KsExact`, `PrePin` lus. `baseCond_KPx` 152 260.
- Archive, géométrique : `UT.Ru.crystallineComparison.phiStep` 1 283 373 démontre `Geo.PhiStep` (`CongAt`, `HasRoots` ⟹ `PhiK` : cristalline, polynôme caractéristique de Frobenius divisant une puissance du polynôme des racines de Hecke). Pendant de `isCrystalline_and_linearFrob_rel`.
- Archive, entier : `BSP.bhattScholzeIntegral` 972 130, théorème sans hypothèse (réseaux cristallins ↔ $F$-cristaux prismatiques, existence et unicité des morphismes) ; sert Wach, Breuil–Kisin, théorème T, borne d'exposants.
- Décomptes de noms : archive `Prism` 1 669, `BreuilKisin`/`BK` 2 316, `Wach` 1 991 ; réécriture 0, 0, 0, `Kisin` 166, `KummerChart` 1 359.
- **Correction de E58.** `Lift.uniform_period_bound` a pour référents `isCrystalline_of_trace_limit`, `exists_uniform_trace_sum_eq_jump`, `IsTraceLimit.isKilledBy` : il sert la limite de traces, non le défaut de Selmer. Les bornes de défaut dual viennent de `Lift.KummerChart` (`Selmer.normLength_dualDefect_le_of_isSummandClass` 1 537 010, `…_of_crystallineSizes` 574 900).

⟦I⟧ : le nœud de 28,7 M est un coût de formalisation ; la réécriture supprime l'étage « corps de coefficients » et remplace prismes et Wach par des cartes de Kummer. Limites : décomptes de noms non conclusifs ; `Lift.KummerChart` non lu.

## E65. Cartes de Kummer ; `Prism.Realises`, `Cover.Cong`, `SpectralFiniteness` (énoncés lus, preuves non lues)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 23.

- Réécriture. `Lift.Chart` : $W(\mathbb F_{p^f})[[X]]\to A_{\inf}$, $X\mapsto[\varpi^\flat]$, $E=X^e u+p\sim\xi$ (cadre de Breuil–Kisin). `Lift.exists_kummerChart` (70 187) : existence sans hypothèse ; six référents, dont `isCrystalline_and_linearFrob_rel` et `uniform_period_bound`. `JumpLattice.frame_theorem` (55 026) : repère de Kisin (`FrameProperties`, 9 champs).
- Bornes : `hasCupExponent_sparse_thick` (jamais trois lettres épaisses sur une fenêtre $J$), `hasCupExponent_any_pattern`, `dualDefect_eq_zero_and_dualDefect_le`. Chaîne : → `Selmer.normLength_dualDefect_le_of_crystallineSizes` → `summand_defect_le_at_place` (1 539 347) → `ribet_columns` (2 517 226) → `exists_ellVal_le_and_diagOp_mem_ellIntegralForms`. Perte : `crystallineLoss h b ℓ`.
- Archive. `bhattScholzeIntegral` → `HWL.exists_hw_fon_cmp_of_integral` → `NLink.exists_setup_large_alt`, `NLinkE.main_alt_alt`. `Ln17.thmB_at` prend `HW`, `F`, `Cm` en paramètres : `path thmB_at → bhattScholzeIntegral` = non.
- `Prism.Obj` 9 champs (prisme borné), `Prism.FCrys` ($F$-cristal), `Prism.Realises` 4 conditions (réalisation étale sur $A_{\inf}$) : `BhattScholzeIntegral` est l'énoncé publié.
- `Geo.Cover` 17 champs ; `Cover.Cong` = congruence d'Eichler–Shimura point par point (`PtId`, `AltId`, `Lies`).
- `SpectralFiniteness` : `ListSt ∧ SatU` ⟹ objet de niveau 3 de mêmes poids, `Kept`.

⟦I⟧ : les cartes de Kummer tiennent le rôle de la chaîne prismes → Wach → théorème B (même combinatoire de lettres épaisses rares, E14). Corrections à E64 : la carte sert aussi l'usage géométrique ; la réécriture ne redémontre pas Bhatt–Scholze ; pendant du théorème T non identifié.

## E66. Relever ou annuler ; le théorème T est le cas modéré (énoncés lus, preuves non lues)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 24.

- Cocycles finis : même définition des deux côtés (`finiteCocycles` ; `crysCocycles`) : $c\otimes1=gx-x$ dans $V\otimes B$.
- Archive : `LatHom.col F` $=\lg(Z^1_f(T_2)/(F Z^1_f(T_1)+B^1))$ ; `ColLeR` (théorème B), `LiftF F e` (théorème T). Dualité exacte séparée : `Published.BlochKato.IntegralDuality`. Fermetures sous `BlochKatoLocal`, `LocalTateDualityK`, `LocalEulerCharK`.
- Réécriture : `Lift.Pairing`, `IsCupCoboundary`, `cupOrthogonal`, `dualDefect`, `HasCupExponent`. Raccord : `Selmer.crystallineColength_le_sum_dualDefect` (319 418) : colongueur cristalline des cocycles de Ribet $\le\sum_{v\mid\ell}$ `dualDefect` du dual de Tate. Aucun nom `TateDuality`, `Poitou`, `EulerChar`, `BlochKato` (non conclusif).
- Théorème T : `ElementDenominator.thmT` (surjection de réseaux potentiellement cristallins, inertie par $\le N$ caractères, $C(HN^2+N^3)<l$ ⟹ `LiftF F (C(Nr'+η(N+r')))`). Pendant : `Lift.hasCupExponent_of_isTameType` (119 027 ; `IsTameType p r N` ; exposant $3r^2(N+1)^2+150(\eta+W+1)$), appliqué aux premiers de niveau par `Selmer.normLength_dualDefect_le_defectBound_of_isTameType` (142 207).
- Partage commun : non ramifié à lettres épaisses (théorème B ↔ § 23) ; modérément ramifié (théorème T ↔ type modéré).

⟦I⟧ : deux faces d'une même perte, échangées par la dualité locale de Tate. Correspondance terme à terme de $F$ et de la classe $\mathcal Q$ non établie.

## E67. Bloch–Kato local, Tate, Euler : démontrés sans hypothèse ; théorème T aux seuls premiers de niveau (énoncés lus ; trois termes lus, un terme suivi textuellement)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 25.

- `Published.BlochKatoLocal` : théorème `GT.CompanionTheory.Hypotheses₂.BK.blochKatoLocal` (597 605), sans hypothèse ; `Hypotheses₂.BK` est un espace de noms, non la structure conditionnelle.
- `LocalTateDualityK`, `LocalEulerCharK` : `CompanionTheory.LocalTateOrthogonality.Gcoh.top_tate`, `top_euler`, sans hypothèse, par `GroundTheory.ProfCoh.localDualityHypotheses` et `finite_cohomology_localField`. `GroundTheory.ProfCoh` : 10 089 déclarations, 5 232 133 lignes propres ; `bijective_localDualityPairing` (dualité locale, $r+s=2$), `eulerChar_galois` 232 855.
- Termes lus en entier : `local_tate_duality_k_of_literature := fun O => Gcoh.top_tate` ; idem `local_euler_char_k_of_open`, `bloch_kato_local_of_literature`. L'hypothèse `OpenLiteratureStatements` est ignorée.
- Théorème T : référents de `thmT`, `CorollaryALocal`, `Conclusion2`, `admT`, `StepLift`, `NoCutStatement` listés. Seul consommateur de `StepLift` : `Pass.cutBound_of_steps_alt` (85 323), de conclusion `CongruenceAtTypePrimes'`, quantifiée sur $l_i=$ `Host.g H k`, $k\in$ `Fin 2`. Dans le terme (653 490 caractères) : `hLift` lié une fois, appliqué deux fois (`rTwO`, `rDuO`), à l'indice $i$ et à une place de degré 1.

Résultat : les trois entrées locales des fermetures sont démontrées dans le projet ; le théorème T ne sert qu'aux deux premiers de niveau $g_0,g_1$, comme son pendant de la réécriture. Limite : suivi textuel, aveugle au masquage de variables.

## E68. Le couplage dans la preuve d'origine : même forme normale, même plancher, pas de plafond (énoncés lus, preuves non lues ; correction de E60)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 26. Suite de E23, E25, E33.

- Origine : `FGS.Pf.RestSExpA` : à l'échelle $v_p$ ($v_p^{p^2-1}=p$), noyau $=\prod_v\exp(-\tfrac{v_p^{p+1}}p\,\texttt{hhA})\cdot V$, $V$ entière ; `Sys.hhA` $=\sum_su_s\sum_{a,b}S_s^{\,p}S_{s+1}$. Démontré par `Pf.restSExpA_of`, `path` depuis `riemannHypothesis` : oui, 26 étapes. Variantes : `ea_RestSU` (classe A), `ExpansionsMultiply` (par étage).
- Réécriture : `HasNormalForm` : $F(\varpi\cdot)=W\exp(\tfrac{\varpi^{p+1}}p\,\texttt{couplingSum})$ ; `varpiValuation` $=$ `piPrimeValuation`/(`primeNorm` − 1), soit $1/(p^2-1)$ pour $p$ inerte. Producteur : `Parameters.exists_hasNormalForm` (150 109), par `CMLattice.exists_exponent_tsum` (120 102 ; congruence $\pi\mid Y-Y^q-X$ du paramètre formel, équation fonctionnelle de la série exposante).
- Plancher : `KerStd.gainA` et `Data.localPrimeSum` ont la même rampe, $\sum_{e\ \text{impair}}(\text{poids}/p^e-\text{capacité au partenaire})_+$.
- Plafond : `IsUnit`/`Units` absents des six énoncés `RestGcA`, `RestSExpA`, `ea_RestSU`, `ea_BrClass`, `ea_RestSExpV`, `ea_RestGcV` ; dans la réécriture, $l(e,0)$ unité pour $e$ impair. Cohérent avec E21 (Arakelov).
- `TwV.admissible_at_each_site` (1 892 755) : `AdmAtEnt2 →` en tout site, `FGS.admitted` ; au-dessus `site_cmpLite_siteAdm` 2 903 894.

**Correction de E60.** E60 concluait « aucun pendant trouvé par recherche de noms » : les noms cherchés étaient ceux de la réécriture. Le pendant existe (`hhA`, `RestSExpA`).

⟦I⟧ : même objet, même source (équation fonctionnelle du logarithme de thêta, lemme de Dwork). Limites : positions consécutives seulement dans l'origine ; le cas ramifié n'y est pas cherché.

## E69. Gains d'origine : exposants impairs, admissibilité déchargée, recherche bornée d'un plafond (énoncés lus ; un calcul à la main)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 27. Suite de E68.

- **Exposants impairs.** `Sys.sSA` : $S_s=\sum_l(-1)^lX_{s-2l}^{p^{2l}}$ (coordonnée de Lubin–Tate de hauteur 2 ; `G7.lgF`). Calcul modulo $p$ : $S_s^pS_{s+1}$ se développe en monômes $(X_{t-e}^{p^e}X_t)^{p^i}$, $e$ impair : le monôme de `couplingSum`. `Pf.RestBeta` : $\beta\simeq c\,A-\sigma(c)A'$, `G7.Aser` $=\sum_{i\le j}x^{p^{2i}}y^{p^{2j+1}}/p^{i+j+1}$.
- **Admissibilité.** `AdmAtEnt2` (cinq hypothèses ⟹ `FGS.admitted`) ⇐ `CM2` ; `CurveEx` ⇐ `CM2`, `CM3`. `CM2` (bon modèle de la courbe CM en $l\ge5$, $l\nmid d$) ⇐ `Published.GlobalArtinReciprocity`, démontrée sans hypothèse (`CompanionTheory.FamInh.globalArtin`). `CM3` (isomorphisme avec Lubin–Tate aux inertes) : `HondaCM3.cm3`, sans hypothèse. `servH_row` : six hypothèses ; `servH_row_of_artin` : une seule.
- **Plafond.** Balayage 1 : 530 déclarations (norme + coefficient de série + `PadicComplex`), 48 théorèmes retenus, aucun ne minore un coefficient du noyau en fonction du gain. Balayage 2 : 163 référents des prédicats d'intégralité de FGS, six clauses d'unité ou de non-nullité, toutes en hypothèse. Témoin sur la réécriture : 13 minorations trouvées, dont le plafond.
- **Outil.** `revindex.py refs` tronque à 25 référents par nom. Les listes « (n) » des entrées antérieures sont exactes, les lignes affichées peuvent être partielles quand n > 25.

Limites : énoncés mentionnant directement les constantes ; pas les valuations ; calcul des exposants non confronté à un lemme.

## E70. Preuves de la forme normale et du plancher : squelettes lus des deux côtés (énoncés des lemmes et lemmes appelés)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 28. Suite de E68, E69.

- **Réécriture, forme normale** (6 étapes) : $\theta(\pi z)=\theta(z)^qR(x)$ (`exists_rescale_theta_eq_pow_mul_aeval`) → $qL-L(\pi\cdot)=\pi H$ → composante de degré $\equiv p+1$ mod $q-1$, $\exp(L'-L)$ entière → équation pour $L'$ → mise à l'échelle, $\Xi\equiv l\sum(X^{p^e}X)^{p^i}$, $l$ unité (`norm_coeff_exponentSeries_eq_one`) → plusieurs variables (`IsResolution`, conjugaison∘Frobenius = partenaire). Pas de lemme de Dwork (noms : 0 ; lemmes appelés : aucun).
- **Archive, forme normale** (5 étapes) : bi-extension (`Th1.D.b0`) → lemme de Dwork à plusieurs variables (`G7.dwork_multivariable`, démontré) → classification `G7.Top.betaIsG` (154 203 ; `LemmaOne` : logarithme et quasi-logarithme) : $\beta\simeq cA-\sigma(c)A'$, $|c|\le1$ → `TwoSumsCondition` → `restSExpA_of`.
- **Plancher.** Réécriture : changement de direction qui tue le couplage, gain = déterminant (`exists_newDirection_dvd`, `norm_jet_columnDetProd_subst`). Archive : classe $F=\sum p^{-i}h^iU_i$ (`G7.ThmSUniform`), puis borne de jets (`kernel_a_one_generic`, non lu).
- **Cause de l'absence de plafond** : la classification de l'archive vaut pour tout $\beta$, d'où $|c|\le1$ ; la réécriture calcule un coefficient de thêta, d'où une unité.
- **§ 27.1 confronté** : `C_dvd_pow_sub_primePowerSeries_odd_mul_even` (réécriture) énonce le développement impair × pair.

**Correction de E68.** « Même source (équation fonctionnelle, lemme de Dwork) des deux côtés » : faux pour la réécriture, qui part de l'identité de multiplication complexe et n'emploie pas le lemme de Dwork ; l'archive part d'une bi-extension et d'une classification.

Limites : aucun raisonnement interne aux termes ; plafond et cas ramifié de la réécriture non lus à ce niveau.

## E71. Plafond de la réécriture, comptage de l'archive, entrée de l'archive (squelettes lus)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 29. Suite de E70.

- **Plafond (réécriture).** `IsCouplingFamily` : exposants impairs, non-collision des partenaires. `isLowestTerm_pderiv_couplingSum` : plus bas terme $\bar l(e_\tau,0)X_\tau^{p^{e_\tau}}$. `norm_coeff_pairExponent` : égalité $|\prod n!|\cdot|\text{coeff}|=|\kappa|^{\sum j}$, $\kappa=\varpi^{p+1}/p$. Le plafond est la norme exacte d'un coefficient.
- **Comptage (archive).** `G7.KernelValuationBoundUltrametric` : classe `InClass p (hhS u)` ⟹ jets de cadre de norme $\le p^{-\texttt{excessGain}}$ ; `excessGain` $=\sum_s\sum_{e\ \text{impair}}(\alpha_s/p^e-\mathrm{cap}(s+e))_+-$ perte. Squelette : `charge_exists` (chaque facteur de $h$ porte une charge $(s,e)$, $e$ impair), `level_le` (budget à la source), `excessGainBound`.
- **Entrée (archive).** `Th1.D.FAux.ffs` : $\beta_0=$ cobord de `phFF` $=-\log\sigma(\varepsilon\,\mathrm{lg}X)+\tfrac{s_2}2(\varepsilon\,\mathrm{lg}X)^2-\dots$ ; hypothèses `CurveExponentCoboundaryCocycle` et `NormRel` ($\varphi([\alpha]X)\simeq\alpha\sigma(\alpha)\varphi(X)$ pour les unités $\alpha$). `Th1.D.b0` n'est qu'un changement de coordonnées.

**Correction de E70.** « Archive : bi-extension → … » : l'entrée géométrique est `ffs` (logarithme de sigma, relation de norme), non `b0`. Les deux preuves partent donc du même objet et d'une relation de norme sous la multiplication complexe ; elles diffèrent par l'élément ($\pi$ contre les unités) et par ce qu'elles en tirent.

Limites : squelettes ; preuves de `NormRel` et du cocycle non lues.

## E72. Fin des squelettes du trou 2 : relation de norme et bi-additivité (archive), six copies et cas ramifié (réécriture)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 30. Suite de E71.

- **Relation de norme (archive), quatre marches.** `CurveNormEndomorphisms.curveNorm` : pour un endomorphisme $\alpha$ de la courbe, $|\alpha|=1$, noyau entier, $\alpha(\alpha-\bar\alpha)s_2=\sum x(P)$ ⟹ $\varphi([\alpha]X)\simeq\alpha\bar\alpha\varphi(X)$. `NRDense_of` (20 332) : pour $\alpha=m+n\omega_K$, $l\nmid N\alpha$ (hypothèses `CM4`, `SqrtKur`). `NormUnits` : passage à l'adhérence. `SecondLevelOfNorm` : `F2`, puis `NormRel` pour tout $\alpha$ entier.
- **Bi-additivité (archive).** `first_level_curve_holds` (13 717) par `Th1.B.f1O : LogSigmaPullbackCocycle` (22 592, énoncé non lu) et `transport_first_level`.
- **Six copies (réécriture).** `exists_prod_rescale_rescale_thetaProd_eq` : $\prod_{c<6}\Theta(\delta_c\varpi\cdot)=U$ entière, $\delta_0=1$ ; seule la copie 0 porte la seconde variable (`couplingSubst`).
- **Cas ramifié (réécriture).** $\Xi\equiv l(Y^2-\tfrac12X^2)$ ; tous les exposants $e\ge0$ ; pas de clause d'unité ; le plafond suppose $p$ inerte.

**Nuance sur E71.** « $\pi$ contre les unités » décrit le point de départ : `SecondLevelOfNorm` donne aussi à l'archive la relation pour les non-unités.

Limites : squelettes ; `LogSigmaPullbackCocycle`, `IsEndoCurve`, origine des $\delta_c$ non lus.

## E73. Trou 3 : squelettes des deux bornes de Ш ; les deux « théorèmes C » terme à terme

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 31. Suite de E51 et E52.

- **Réécriture** (`exists_length_shaOdd_le`, 321 164). Composantes par caractères ; `IsStickelbergerBound N e X` (deux champs, lus) ; $4X^2$ tue chaque composante impaire (sommes de Gauss, réciprocité) ; la longueur vient de points détecteurs, $v_\ell(X)+1$ par composante pour $\ell>y^2$, par `exists_isKolyvaginSystem` (54 268). **Corrige E51** : pas « Stickelberger et nombre de classes » seulement.
- **Archive, tour** (`FW.ferreroWashington`, 338 640). `stickH`, `nonvan` (appelle `sinnott`), `memZ`, `core`, `amb`, `reflOdd`. Centres : `lift`, `detBound` (déterminant $R\times R$).
- **Archive, petits exposants** (`ZK.lemmaK`, 941 905). $\log\#H^2(\mathbb Z_\ell(e+1))\le(2D)^{(2en)^{C}}$ : **E52 l'écrivait avec un logarithme de moins.** 21 étapes ; `STors` porte sur la torsion de l'homologie de $\mathrm{GL}_{4E+6}(\mathcal O_L)$. Hypothèse `BOdd` (rang $\le r_2$ en degré impair) démontrée : `KB.bOdd_zk` (1 640 804), par opérateurs de Hecke.
- **Théorèmes C.** Archive : un coefficient de degré borné de tout relevé de $\det\Phi$, de valuation $\le v(\ell^\nu)$. Réécriture : un point où $v(P_i)\le\beta_i+s_0r$. Budget mesuré des deux côtés par un élément $g_0$.
- `path riemannHypothesis →` `ZK.lemmaK` OUI (20), `KB.bOdd_zk` OUI (20), `FW.sinnott` OUI (44), `FW.stickH` OUI (42).

⟦I⟧ Sinnott, Soulé, Borel : identifications de méthode, non lues dans les énoncés (seul `sinnott` est un nom de l'export).

Limites : squelettes ; quinze étapes du lemme K, `tc`, `exists_detecting_points_cocycles`, `Start`/`Grow`/`Step` non lus ; défaut local inchangé.

## E74. Trou 1 : squelettes de l'existence, des deux côtés

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 32. Suite de E58, E59, E63.

- **Réécriture, données** (`eventually_exists_data`, 168 837). Quatre lemmes : ensemble sans relation courte (`exists_three_term_free`, par une somme de carrés) ; tiroirs sur les classes d'idéaux (`exists_ne_isPrincipal_mul`) ; premier $\equiv1\pmod4$ comme norme ; premiers en progression à logarithme prescrit (58 484, dérivée logarithmique de fonctions $L$ près de 1).
- **Réécriture, théorème B** (891 044). Le poids est le second moment sur un groupe résiduel (824 546) : éléments ouverts (crible, grosse cellule, 746 214) et non ouverts (positivité, 55 327).
- **Archive, `DesignChoices`.** Les quatorze clauses sont arithmétiques : paire $(q,d)$ avec conditions de résidus jusqu'à $x^{\varepsilon/5}$, cardinal de `TT`, masse des mauvais sommets, taille du code, constante de Minkowski, caractères modérés distincts, sommes de caractères. Pendant de `Data`.
- **Archive, hôtes.** `DesignChoices` est conditionnel à `HostExW` ; `Scales la` a un champ `windows` ($[Y,Y^{la}]$) ; `supplyChi : VWinAt ψ 401 → HostExW (3/2) …` (2 447 994) ; la conclusion de `supplyOfAdm` contient `VVle`.
- **Archive, étages.** `Has3`, `Has4` : non-vacuité de `Lv3`, `Lv4`, couches d'une même construction.
- **Archive, 2 et 3.** `BoundAtTwoThree` : la borne de `KillAt` plus `midF` $=C\,f\,m\,b\log x+C\,x^C\,\texttt{large₂}^2$ ; producteur `at23_family_alt` sous `Hypotheses₂`.

Limites : squelettes ; `BoundsAtX`, `GoodAllFor`, `HostGood`, emplacements des étages, lemmes « prints » non lus ; absence d'un cas à part en 2 et 3 dans la réécriture non cherchée.

## E75. Six points laissés ouverts par E73 et E74

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 33.

- **Défaut local.** Réécriture : un énoncé par place pour tout ℓ (1 537 010), branches cristalline (574 900, cartes de Kummer) et modérée (142 207) ; `crystallineLoss` $=v_\ell((2b)!\cdot\prod a^{h^3})$. Archive : `theoremB_closing` (4 257 653), `TheoremTClosing.main` (4 303 690, modules de Breuil–Kisin d'après les noms).
- **Théorème C d'origine.** `SelPoly` : la longueur de Selmer tordue **égale** la valuation de $F(u-1)$. `TwistChoice.exists_level` (71 553) passe d'un coefficient borné à une valeur bornée en $\zeta^{\ell^{e_q}}-1$. Confirme le ⟦I⟧ de E73.
- **Caractères de l'hôte.** `GoodFor Q χ` : pas de zéro pour $\operatorname{Re}s>1-1/400$, $\lvert\operatorname{Im}s\rvert\le Q$ ; `Boxes_at` le demande pour six caractères réels, à hauteur $8X_1$ ou $8X_1X_2$, $X_1=\exp(x^{\varepsilon/5})$.
- **2 et 3, archive.** `RowOnAt L ρ Q 6000 30000` ; lemmes de la voie des petits premiers.
- **2 et 3, réécriture.** Pas de cas à part : énoncés pour tout ℓ ; balayage de 4 927 théorèmes (52 retenus, aucun n'isole 2 ou 3 dans la chaîne) ; les petits premiers paient par $v_\ell((2b)!)$ et $v_\ell(\#\prod\mathrm{GL}_{rt}(k_v))$.
- **Kato.** Espace `UpperTheory.V.Z.Kato` (1 391 déclarations) ; `katoTwoW_of_printsH` (11 773 628) : annulation du Selmer de Bloch–Kato d'une représentation de rang 2 attachée à une forme de poids $2e+1$. Un seul référent par étage jusqu'à `allChi`, par `vwin_of_hypotheses_H_E_alt` (78 604 756) : Kato sert à l'énoncé de fenêtres, 15 % de son poids.

Limites : squelettes ; balayage borné (cinq espaces de noms, constantes jusqu'à 13) ; existence de la paire non suivie.

## E76. Trois preuves lues en entier (archive)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 34. Première lecture de termes de preuve, et non de squelettes.

- **Méthode.** Le bruit de normalisation arithmétique fait l'essentiel de la longueur ; filtré par `tools/squash.py`, `Win.window1` passe de 166 153 à 5 918 caractères.
- **`Th1.D.norm_units_alt`.** La relation de norme est une condition fermée en $(a,\sigma a)$ ; σ est continue ; un fermé contenant $S$ contient son adhérence. Le contenu est dans `logNormClosed'` (non lu).
- **`Win.window`, `window1`.** Passage aux logarithmes, puis récurrence sur $R$ : si un point exceptionnel est dans $]U/(2B),U]$, on l'ôte et on descend à $U/(2B)$ ; sinon $y=U/2$. Tiroirs par descente ; d'où $J=2^{R+2}(C_t/\eta)^R$.
- **`PropA.lift`, `detBound`, `detFactor`, `ball`, `helly`.** $\operatorname{coker}(cg-1)$ est un quotient de $\operatorname{coker}(cS-1)$ pour une matrice $S$ relevant $g$ ; $\det(cS-1)=\prod(cz_i-1)$ ; pour chaque valeur propre $z_i$, un centre $s_i$ commun à des boules ultramétriques qui se rencontrent deux à deux, par compacité.

**Lève le ⟦I⟧ de E52**, avec une nuance : les centres sont attachés aux valeurs propres d'un relèvement matriciel de γ, qui dépend d'un choix ; ce ne sont pas les zéros de la série caractéristique, et leur nombre est le nombre de générateurs.

Limites : six lemmes appelés lus par leur énoncé ; blocs de normalisation non lus.

## E77. Trois preuves lues en entier (réécriture)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 35. Sept déclarations lues en entier, filtrées par `tools/squash.py`.

- **`OddPart.length_le_of_detecting_points`.** L'évaluation aux points $q_i$ plonge $Z$ dans le noyau de $\operatorname{diag}(n_i)$ sur $(O/p)^m$ ; longueur $\le v(\prod n_i)$. Pendant de `PropA.lift` (E76).
- **`exists_three_term_free`, `eq_of_add_mul_eq_of_sum_sq_eq`.** Sphère de Behrend de Mathlib dans $[0,H[^n$, écrite en base $LH$ ; pas de retenue car $\alpha+\alpha'\le L$ ; puis $\alpha\alpha'\sum(u-w)^2=0$ sur une sphère. **Lève le ⟦I⟧ de E74** (« c'est Behrend »).
- **`IsSpread.exists_few_le_finrank_iSup_range`** et ses trois lemmes. Formule du rang ; un pas multiplie la codimension par $1-\rho$, $\rho=2\dim V/(5\dim W)$, tant qu'elle dépasse $16\varepsilon\dim W$ ; itération avec $1-\rho\le e^{-\rho}$ ; $l=\lceil\log\frac1{16\varepsilon}/\rho\rceil$. $\rho\le1$ est tiré de l'hypothèse elle-même.

Tailles : après filtrage, 4 à 8 milliers de caractères par preuve (tableau au § 35.4).

Limites : trois lemmes appelés lus par leur énoncé ; une identité auxiliaire et les inégalités numériques refaites à la main, non lues dans les blocs ; aucune preuve arithmétique lue en entier.

## E78. Deux preuves lues en entier : tiroirs sur les classes, transport de la relation de norme

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 36.

- **`exists_ne_isPrincipal_mul`** (réécriture). $h+1$ couples $(I_i,J_i)$ de produit principal ; deux $I_i$ dans la même classe ; donc $I_iJ_j$ principal avec $i\ne j$.
- **`Th1.D.transport_norm_relation`** (archive). Avec $N=\alpha\sigma(\alpha)$ et $\lambda=\varphi-\varphi_E\circ\theta\simeq0$ : $\lambda\circ[\alpha]\simeq0\simeq N\lambda$ ; $(\varphi_E\circ\theta)\circ[\alpha]=\varphi_E\circ e_E\circ\theta\simeq N\varphi_E\circ\theta$ ; somme.
- **`Th1.D.simeq_fixed`** (archive). $f\simeq0$, $\lvert c\rvert\le1$, $\sigma c=c$ entraînent $cf\simeq0$, par le critère de Dwork : $(cf)^\sigma(X^l)-l\,cf=c\,(f^\sigma(X^l)-lf)$.

⟦I⟧ La forme « norme » du multiplicateur vient de là : $\simeq$ n'est stable que par les scalaires fixés par σ, et $\alpha\sigma(\alpha)$ l'est dès que $\sigma^2\alpha=\alpha$.

Limites : dix lemmes appelés lus par leur énoncé, dont le critère de Dwork ; trois blocs de normalisation non lus.

## E79. Le critère de Dwork lu en entier (archive)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 37. Douze déclarations lues en entier, filtrées par `tools/squash.py`.

- **Énoncé** (`G7.dwork_multivariable`, poids dominé 20 367) : pour Ψ sans terme constant, $\exp\Psi$ entière $\iff$ $\Phi\Psi-p\Psi$ a tous ses coefficients de norme $\le1/p$, avec $\Phi f=f^\sigma(X^p)$. Seule hypothèse sur σ : $\lvert\sigma a-a^p\rvert\le1/p$ sur la boule unité.
- **Squelette.** $\Phi F=F^p\exp D$ avec $F=\exp\Psi$, $D=\Phi\Psi-p\Psi$. Direct : $F^p-\Phi F$ petit, division par l'unité $F^p$, puis logarithme. Réciproque : exponentielle, puis le lemme de Dwork proprement dit (`int_of_frob`).
- **`int_of_frob`.** Récurrence sur le degré : $pF-(Y+pT)$ commence en degré $d+1$, avec $T$ la partie de degré $<d$ et $Y$ petit ; donc $pF_m=Y_m$ et $\lvert F_m\rvert\le1$.
- **Congruence de Frobenius** (`frob_congr`, 4 883) : seul endroit où sert l'hypothèse sur σ ; réduite aux sommes finies de monômes.

C'est la preuve classique, degré par degré. Le plus long terme (`int_of_frob`) passe de 173 426 à 16 864 caractères.

Limites : quatre lemmes lus par leur énoncé, une quinzaine appelés et non lus (rôle déduit du nom) ; seize blocs de normalisation non lus, trois identités refaites à la main. Une comparaison de poids avec les consommateurs du critère, d'abord écrite, a été retirée faute de vérification.

## E80. Le lemme de fermeture `logNormClosed'` lu en entier (archive)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 38. Six termes lus en entier, sans bloc de normalisation.

- **Énoncé.** $K$ corps de caractéristique nulle avec topologie d'anneau, $R$ sous-anneau fermé : l'ensemble des $(a,b)$ où $\exp(\varphi([a]X)-ab\,\varphi)$ est à coefficients dans $R$ est fermé.
- **Preuve.** Chaque coefficient de $\varphi([a]X)-ab\,\varphi$, puis de son exponentielle, est une somme finie de produits, donc continu en $(a,b)$ ; « coefficients dans $R$ » est une intersection d'images réciproques d'un fermé.

**Corrige la portée de E76** : le « contenu » de `norm_units_alt`, renvoyé à ce lemme, est nul. La relation de norme passe à l'adhérence sans analyse ; ⟦I⟧ le contenu arithmétique est dans la relation sur l'ensemble dense et dans la densité.

Limites : onze petits lemmes lus par leur énoncé ; deux définitions lues sur leur usage.

## E81. `NRDense_of` et `curveNorm` : deux assemblages (archive)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 39. `curveNorm` lu en entier ; `NRDense_of` lu par son squelette interne (trente étapes nommées), début et fin en entier.

- **`NRDense` n'est pas un énoncé de densité** : c'est la relation de norme pour $\alpha=m+n\omega$ de norme première à $l$. Corrige le vocabulaire de E72 et E80.
- **`NRDense_of`, sept pas** : donnée complexe (`cdata`) ; intégralité des points de torsion (`CM4`) ; points de la courbe ; transport le long de ι ; $\sigma\alpha=\bar\alpha$ (`SqrtKur`), d'où $\sigma^2\alpha=\alpha$ et $\lvert\alpha\rvert=1$ ; `curveNorm` ; `transportNorm`.
- **`curveNorm`, quatre appels** : `curveFrame`, `curveEndoR`, `phOIsPh`, `phNormFromDatum`.
- **`IsEndoZ` lu** : formule d'isogénie $\alpha^2\wp(\alpha z)=\wp(z)+\sum_P(\wp(z+P)-\wp(P))$ et une dérivée logarithmique seconde par point du noyau. Lève « `IsEndoCurve` non lu » de E72.

Le contenu arithmétique n'est dans aucune des deux : il est dans `cdata` (5 759), `phi_norm_from_datum` (9 531) et quatre pièces de poids non relevé (alias).

Méthode : sur un assemblage, le filtre de normalisation réduit peu (130 651 à 55 285) ; on lit le squelette des étapes nommées.

Limites : `NRDense_of` non lu linéairement ; énoncé de densité proprement dit non localisé ; six preuves de fond non lues.

## E82. De la donnée à la relation de norme (archive)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 40. `phi_norm_from_datum` lu en entier ; `phNormUnit_of` lu par son squelette interne complet, début et fin en entier.

- **Objets.** `sgStar` $=z\,e^{-\lambda}$ avec $\lambda=\iint e+\frac{s_2}2z^2$ ; φ défini par $t\,e^{-\varphi(t)}=\sigma^*(l(t))$ ; `IsogenyFormula` : $\sigma^*(\alpha z)^2=\alpha^2\sigma^*(z)^{2N}\prod_P(\wp(z)-\wp(P))$.
- **`phi_norm_from_datum`** : intégralité de $[\alpha]$ (16 470) ; équivalence formule d'isogénie ⟺ relation de quasi-période (`isogenyIffBar`, 28 370) ; `phNormUnit` (8 886).
- **`phNormUnit_of`** : la formule d'isogénie en coordonnée formelle s'écrit $e^{-2D}v^2=Q$ avec $D=\varphi\circ[\alpha]-N\varphi$, $v=[\alpha](t)/(\alpha t)$, $Q=\prod_P(A-x_Pt^2)$. $Q$ entière et $v^2$ unité entière donnent $e^{\pm2D}$ entière ; $\frac12\in R$ donne $e^D$ entière.

La relation de norme est donc la formule d'isogénie de σ lue en coordonnée formelle. Trois intégralités : $[\alpha]$, les abscisses du noyau, $\frac12$.

Limites : quatre preuves de fond non lues (environ 50 000 de poids, somme) ; `phNormUnit_of` non lu linéairement ; identification de `sgStar` à $\sigma e^{-s_2z^2/2}$ de moi.

## E83. La quasi-période et l'intégralité de $[\alpha]$ (archive)

19 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 41. `isogenyIffBar_of` et `integral_endomorphism_from_datum` lus en entier ; `isogenyIff_of` lu par son squelette complet.

- **`isogenyIffBar`** (28 370). La formule d'isogénie équivaut à $e^\Phi=W$ avec $\Phi=2N\lambda(z)-2\lambda(\alpha z)$, $W=\prod_P(1+z^2(e-c_P))$. Les deux ont la même dérivée logarithmique seconde à la constante $2(\sum_Pc_P-(\alpha^2-N)s_2)$ près ; unicité par terme constant et dérivée en 0. La relation de quasi-période est l'annulation de cette constante. **Lève le ⟦I⟧ de E82** sur le rôle de $s_2$.
- **`integral_endomorphism_from_datum`** (16 470). $[\alpha]=\alpha tg$ ; formule de Vélu pour l'abscisse, $A(\alpha tg)=g^2V$ avec $V$ unité entière ; $g$ entière coefficient par coefficient, avec $\frac12$.

Les deux intégralités de la chaîne ont la même forme : carré d'une série fois unité entière égale série entière. La formule d'isogénie ne demande aucune intégralité ; $s_2$ n'entre que là.

Limites : seize lemmes lus par leur énoncé ; calculs de $\Phi''$ refaits à la main ; identification avec la formule de Vélu classique de moi.

## E84. La donnée complexe et la relation de quasi-période sur $\mathbb C$ (archive)

Lecture du 19 décembre 2026, consignée le 21. Détail : `travail/banks/archive-et-banks.md`, § 42. Lus en entier : `quasiPeriodConstIsogeny_of`, `psi_const`, `integer_endomorphism_instance` ; par squelette : `cdata`, `eta_rel`, `isogeny_formula_instance`.

- **`cdata`** (5 759) est un assemblage de `hasCMByIsogeny` et `endoZInstance`, plus l'arithmétique de $\bar\alpha$. La formule d'isogénie de $\sigma^*$ qu'il reçoit n'y est pas utilisée (une seule occurrence, le lieur).
- **Relation de quasi-période** (5 696). $\psi(z)=\alpha\zeta(\alpha z)-\zeta(z)-\sum_P\zeta(z+P)-(\sum_P\wp(P))z$ est de dérivée nulle (isogénie de $\wp$), donc constante ; sa périodicité donne $\alpha\eta(\alpha\omega)-N\eta(\omega)=(\sum_P\wp(P))\omega$ ; avec $\eta(x)=s_2x+\frac\pi A\bar x$ et $N=|\alpha|^2$, les termes antiholomorphes s'annulent.
- **$s_2$** est la partie $\mathbb C$-linéaire de $\eta$ ; **$\sigma^*=\sigma\,e^{-s_2z^2/2}$** est lu sur la définition complexe (**lève le ⟦I⟧ de E82**, sauf `wSigma` lu sur son nom).
- La multiplication complexe n'entre ici que par $\alpha\Lambda\subset\Lambda$ et $\#\ker[\alpha]=|\alpha|^2$.
- Deux routes vers la formule d'isogénie de $\sigma^*$ : directe sur $\mathbb C$ (`isogenySigma`, 16 133, quatre référents dont trois hors de cette chaîne) et formelle (E83). La relation de norme emprunte la seconde.

Limites : preuves de fond non lues (isogénie de $\wp$, Legendre, cardinal du noyau, `isogenySigma`). La non-utilisation de `left` est vérifiée sur le terme brut : un lieur, aucune autre occurrence.

## E85. Les quatre dernières pièces de la relation de norme (archive)

21 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 43. Lus en entier : `curveEndoR_of`, `curveEndoZ_of`, `phi_comparison`, `integral_V`, `tor_x_mem` ; par squelette : `sqrt_in_unramified_completion`.

- **Intégralité des translatés** : intégralité de la loi d'addition (`coeffMem`, 5 258) ; le poids est dans l'identité algébrique de la dérivée logarithmique seconde (`plusZCleared_of`, 25 203 propre), démontrée sans analyse complexe.
- **Comparaison avec Lubin–Tate** (3 970) : $\varphi_{FF}-\varphi_E\circ\theta=-\log(\theta/\varepsilon X)$, logarithme d'une unité entière, donc $\simeq0$.
- **Intégralité de la torsion** (`cm4`, 179 060, 224 déclarations) : la plus lourde. Relèvement $Q$ modulo le groupe formel, $n_k=l^{\varphi(N)k}\equiv1\pmod N$, $x(P)=\lim x(n_kQ)$, corps fermé. **N'utilise pas la multiplication complexe** (lieur de `HasCMBy` sans autre occurrence, terme brut).
- **Conjugaison = Frobenius** (11 662) : l'hypothèse « $-d_K$ non carré » est dans `ZMod l` (**lève le ⟦I⟧ « inerte » de E81**) ; $\sqrt{-d_K}$ est dans le corps, et $\sigma$ le change de signe.
- **Trouvaille** : l'énoncé de densité proprement dit est `DenseOK` (`dense_criterion`, 16 506), non localisé en E81. Preuve non lue.

Bilan : la multiplication complexe n'entre dans la relation de norme que par $\alpha\Lambda\subset\Lambda$ avec $\#\ker[\alpha]=|\alpha|^2$, par l'inertie de $l$, et par l'isomorphisme de Honda.

Limites : douze lemmes lus par leur énoncé ; `formal_group_points_hom` (115 647) non lu ; lecture « même objet dans deux coordonnées » de moi.

## E86. La preuve de densité (archive)

21 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 44. `dense_criterion` (16 506) et `fixed_is_limit` (5 083) lus par leur squelette complet.

- **Décomposition.** Pour α de norme 1 fixé par $\sigma^2$ : $n_0=(\alpha-\sigma\alpha)/R$, $m_0=\alpha-n_0w$, avec $R=2w-1=\sqrt{-d_K}$ ; $m_0,n_0$ sont entiers et fixés par σ.
- **`fixed_is_limit`.** Un entier fixé par σ est limite d'entiers naturels : $|x^l-x|\le1/l$, et $X^l-X\equiv\prod_{n<l}(X-n)\pmod l$, donc un $|x-n_0|<1$ ; récurrence sur $(x-n_0)/l$.
- **Conclusion.** $\beta=m+nw$ est proche de α, donc de norme 1 ; $\beta\sigma\beta=N(m,n)$, donc $l\nmid N(m,n)$.

La densité est élémentaire ; l'inertie y sert deux fois ($\sigma w=1-w$, $l\nmid d_K$). La chaîne de la relation de norme est lue de bout en bout au niveau des mécanismes.

Limites : aucune lecture linéaire, 25 blocs de normalisation non lus ; pas 2 vérifié à la main ; `homothetic_lattice_integral_s2` non lu.

## E87. Vérification des points en suspens de E82 à E86 ; correction de E85

21 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 45.

- **Correction de E85.** La multiplication complexe entre par **quatre** faits, non trois. Le quatrième : l'intégralité de $s_2$ (`homothetic_lattice_integral_of`, 5 605), obtenue en appliquant la relation de quasi-période à $\alpha=\sqrt{-d_K}$ : $-2d_Ks_2=\sum_P\wp(P)$, les $P$ étant de $d_K$-torsion, entiers par `CM4`.
- **`NRCM_of`** lu en entier : intégralité de $s_2$, relation sur $S=\{m+n\omega_K,\ l\nmid N\}$, densité, adhérence par `norm_units_alt`. Un seul référent : `DIV.C.integralFree_holds`.
- **`sigma_neg`** : critère d'Euler lu (`ZMod.euler_criterion`). Lève le ⟦I⟧ de E85.
- **Les deux φ** : $\varphi=\lambda(l)-\log(l/X)$ lu sur `phO` ; l'écart $-\log(\theta/\varepsilon X)$ refait par le calcul. Lève le ⟦I⟧ de E85.
- **σ** : `wSigma` est le produit de Weierstrass (facteur élémentaire non affiché).

Restent ⟦I⟧ : $s_2$ comme série d'Eisenstein presque holomorphe ; raison du détour par la formule formelle.

## E88. Où sert la relation de norme : `DIV.C.integralFree_holds` (archive)

21 décembre 2026. Détail : `travail/banks/archive-et-banks.md`, § 46. `integralFree_holds` (67 756) lu sur ses points d'appel ; `GeneralIntOf_of` lu en entier ; `unitary_inverse_identity` par squelette.

- **Énoncé** (`HostIntFree`) : pour un réseau hermitien autodual stable par la multiplication complexe, une fonction thêta θ et un point $t$ de torsion première à $l$, la série $e^{\sum_i\varphi(X_i)}\cdot\Theta_t$ est entière.
- **Assemblage** : relation de norme (8 394), normalisation (5 419), forme de $\theta^{\otimes4}$ avec κ (44 854), repère unitaire (144 633, partagé), puis `kappa_integral` (9 027). La relation de norme n'est consommée que par ce dernier.
- **Mécanisme.** La relation de norme, étendue des unités à tous les entiers fixes par $\sigma^2$ (`normAdjAll`), fait de φ une forme hermitienne modulo $\simeq$ ; d'où l'invariance unitaire $\sum_w\varphi(X_w)\simeq(\sum_w\varphi)\circ[\gamma^*]$, réduite à un lemme d'algèbre pure (504). Avec la forme $\Theta^{\otimes4}\circ[\gamma]=\sum r_k\prod e^{-\varphi}V_{k,w}$, on obtient $(e^{\sum\varphi}\Theta)^{\otimes4}$ entière, puis la racine quatrième.
- **Explique** pourquoi la relation est demandée pour toutes les unités (les coefficients du repère ne sont pas dans $\mathcal O_K$), donc pourquoi il faut densité et adhérence.

Un référent : `KerInert.scale_lattice_bound` (92 306).

Limites : onze lemmes lus par énoncé ; définitions de l'hôte (`Th`, `kernel4`, `thetaU`…) non lues ; lecture « polarisation » de `normAdjAll` de moi.

## E89. Les quantificateurs de (F) ; décharge de `VWin` et de `TopG` (original ; énoncés et termes lus)

21 décembre 2026. Ferme le trou 3 de `preuve-modulo-certifies.md`. Lus en entier sur `export/out_sol` : les définitions `TopG`, `FamilyClassConnected`, `FReq.cls`, `FamCore.Windows`, `HostExW`, `Scales`, `GChi`, `VWin`, `VWinAt`, `HypV`, `EFamC`, `ChainTied`, `TiePts`, `ChebyshevInequalityOnWindows`, `ChebyshevInequalityAtWindowScale`, `ChebyshevInequalityOnFamilyWindows`, `Level.FormBAt` ; les termes de `zeroFreeAll_of_topG`, `zero_free_all_of_green_v_win`, `supplyChi`, `hypV_of_cls`, `eFamC_of_cls`, `zeroFreeOn_of_tiedWin(_cyc)`, et des six théorèmes au-dessus jusqu'à `allChi`. `level_of_tiedWin` lu jusqu'au choix de ε.

**L'énoncé (F), mot pour mot.** C'est `ChebyshevInequalityAtWindowScale core ChainTied (3/2) (Level.cyc ψ)`, construit dans `zeroFreeAll_of_topG` :
$$\exists e_D\,e_L\,\varepsilon_1>0\ \ \forall\,0<\varepsilon<\varepsilon_1\ \ \exists F:\texttt{FamP}\ \varepsilon\ \Big[\texttt{EFamC}\ \wedge\ \texttt{Windows}(F,\tfrac32)\ \wedge\ \exists K\,c_{HH}\,e_K\,C_L\,x_0\ \forall x\ge x_0,\ x\in F.\mathrm{Win}\Rightarrow\texttt{ChainTied}\ F\ e_D\ e_L\ K\ c_{HH}\ e_K\ C_L\ x\Big].$$

- `Windows F λ` : $\forall y\ \exists Y\ge y$, $[Y,Y^\lambda]\subseteq F.\mathrm{Win}$. Le $\lambda=\frac32$ est fixé par `zero_free_all_of_green_v_win` ($1<3\cdot2^{-1}$ par `norm_num`).
- `EFamC` : $\exists C\,x_E\ \forall x\ge x_E\ \forall i$, `EAtH (cyc ψ) hôte_i TT_i x ε C`. Le témoin est $C=4$, $x_E=F.x_1+1$ (`eFamC_of_cls`). L'échantillonnage vaut pour **tout** indice de la famille, pas seulement pour celui de la chaîne.
- `ChainTied` à l'échelle $x$ : il existe un indice $i_0$, $m$, $f$, un choix `pt` d'un membre par décalage $u_0\in H$ (`TiePts` : même cadre, mêmes $m,f,q,d$, mêmes poids, $u_0$ de l'hôte $=u_0$), un record `Dd` et des constantes `C` avec $\texttt{eDiv}\le e_D$, $\texttt{eLoss}\le e_L$, $\texttt{cHH}\le c_{HH}$, puis `Ident`, `SizeData₂` (les onze prédicats, E17), `ErrWindows Dd C X'' e_K K`, `BNBounds`, `GrowthInequalityRemainingHyps … C_L`, `CostWindows`, `RestSize`.
- Ordre des dépendances : $e_D,e_L,\varepsilon_1$ avant ε ; la famille après ε ; $K,c_{HH},e_K,C_L,x_0$ après la famille et avant $x$ ; le record `Dd`, les constantes `C` et tous les témoins de `ChainTied` après $x$. Les exposants de `C` dépendent donc de l'échelle ; seules leurs bornes sont uniformes.
- $\varepsilon<\frac1{52}$ n'est pas dans l'énoncé : il vient du champ `eps_lt` de `Scale`, dès que la famille a un indice.

La conclusion tirée par Lean est celle de D8 et D4 du document : `ChebyshevInequalityOnWindows` donne $G_\Lambda(x)\le x^{1/2+(e_D+e_L+7)\varepsilon}$ sur $F.\mathrm{Win}$ au-delà d'un seuil (`level_gm_le_on_family_scales`), et `level_of_tiedWin` choisit ε avec $(e_D+e_L+7)\varepsilon\le\frac12\min(\operatorname{Re}s-\frac12,\frac12)$.

**D'où vient (F).** `TopG` $:=\forall\lambda\ G,\ 1<\lambda\to\texttt{HostExW}\ \lambda\ G.\mathrm{req}\to(\forall F,\ G.\mathrm{cls}\ \lambda\ F\to\texttt{HypV}\ F)\to\texttt{FamilyClassConnected}(G.\mathrm{cls}\ \lambda)$, appliqué à $G=\texttt{GChi}\ \psi$ :

- première prémisse : `supplyChi ψ (hV ψ)`, de type `VWinAt ψ 401 → HostExW (3/2) (GChi ψ).req` ;
- seconde prémisse : `hypV_of_cls`, qui lit la seconde composante de la requête (`VVle … √b`) au-delà de $x_1+1$ ;
- `G.cls λ F` $=$ `Windows F λ` ∧ (la requête vaut en tout indice au-delà de $x_1$) ; la requête `GChi ψ` $=$ `EAtH (cyc ψ) … 4` ∧ `VVle E t √b`.

**Les fenêtres en amont.** `HostExW λ P` : pour tout $0<\varepsilon<\frac1{52}$, des constantes, un seuil et un `Scales λ` (un $J\ge1$ et un ensemble à fenêtres $[Y,Y^\lambda]$) tels que toute échelle du `Scales` au-delà du seuil porte des rangs et un hôte vérifiant `HostGood` et $P$. `VWinAt ψ 401` : pour tout ε et toute fonction de pages $e$, il existe $J\ge1$ et $X_0$ tels que, pour $X\ge X_0$ et toute paire $(q,d)$ avec `WinPair ε (X^{1/J}) q d`, il existe $Y$ avec $X^{1/J}\le Y$, $Y^2\le X$ et `VAt ψ ε 401 q d (e x) x` sur $[Y,Y^2]$. La borne de Ш vaut donc sur des fenêtres $[Y,Y^2]$ ; `supplyChi` en tire des fenêtres $[Y,Y^{3/2}]$.

**Décharge.** Chaîne de référents uniques, termes lus : `allChi` $=$ `everyCharacter` $=$ `everyCharacter_of_row galoisLocalGlobalStrong_recParameter` → `every_character_of_literature_of_vWin` → `every_character_of_theta_integrals_local_matching` → `every_character_of_green_v_win` (`imprimitive`) → `zero_free_all_of_green_v_win` → `zeroFreeAll_of_topG`.

- `VWin` $=$ `vwin_of_row h` $=$ `One.Join.automorphic_window_of_inputs (OpenImageCondition.mk h) baseChangeN h`, avec $h=$ `galoisLocalGlobalStrong_recParameter`.
- `TopG` $=$ `forall_goal_of_shape_of_hyps True True N TopG (shape_closed_link_n_of_green hG) trivial trivial h₁`, avec $N=$ `Closed (LinkN)`. Deux prémisses : `Green`, fourni par `green_of_regular P.greenRegularCharacters` ; un témoin de `HypsAlt N DefiniteSideCondition`, fourni par `nonempty_hyps_definite_side_of_closed_bound P F hA hM hX hL (…)`. Les deux paramètres propositionnels `V` et `NR` de `TopShapeAlt` sont instanciés par `True`.
- Les six arguments de ce dernier sortent de `OpenLiteratureStatements.mk h recTExists h` : `published_results_eigen`, `published_results_first`, les deux moitiés de `theta_integrals_agree_and_local_matching_of_literature`, `topCovolSlim2_use_alt_alt` (quinze arguments, dont deux `…_outright`), `local_langlands_gl_recT_exists_of_literature`.

**Conformité de (F) dans le document.** L'énoncé (F) de la partie A est conforme, à trois précisions près, reportées dans la version 0.28 : une quatrième constante uniforme $C_L$ ; les exposants du record sont majorés par $e_D,e_L,c_{HH}$ et non égaux à eux (E90) ; un membre de la famille par décalage $u_0\in H$, à arithmétique d'hôte partagée (champs `R_eq`, `q_eq`, `d_eq`, `art_eq`, `TT_eq`… de `FamCore`), là où le document dit « un hôte ».

Limites : `TopShapeAlt` lu sur ses premières hypothèses seulement ; `HostGood`, `RankVal`, `WinPair`, `PageN`, `VAt` non dépliés ; la preuve de `supplyChi` au-delà de son premier appel (`supplyOfAdm`) non lue.

~~~sh
python3 -IB tools/show.py export/out_sol UpperTheory.Top.TopG UpperTheory.Top.VWin UpperTheory.Top.VWinAt UpperTheory.Top.GChi GlobalTheory.EX.HostExW UpperTheory.Top.FamilyClassConnected UpperTheory.Top.zeroFreeAll_of_topG UpperTheory.Top.zero_free_all_of_green_v_win UpperTheory.Top.supplyChi --value
python3 -IB tools/show.py export/out_sol UpperTheory.Top.FReq.cls UpperTheory.Top.HypV UpperTheory.Top.hypV_of_cls UpperTheory.Top.eFamC_of_cls Formalism.HC.zeroFreeOn_of_tiedWin_cyc Formalism.HC.ChebyshevInequalityOnWindows Formalism.HC.ChebyshevInequalityAtWindowScale Formalism.HC.ChebyshevInequalityOnFamilyWindows Formalism.HC.EFamC Formalism.MainNotions.ChainTied Formalism.MainNotions.TiePts Formalism.HC.level_of_tiedWin --value | python3 -IB tools/squash.py
python3 -IB tools/fiche.py export/out_sol Formalism.MainNotions.FamCore
python3 -IB tools/revindex.py export/out_sol up UpperTheory.Top.zero_free_all_of_green_v_win
python3 -IB tools/show.py export/out_sol UpperTheory.Top.every_character_of_green_v_win UpperTheory.Lit.every_character_of_theta_integrals_local_matching UpperTheory.LiteratureTheorems.every_character_of_literature_of_vWin UpperTheory.FinalTheorems.everyCharacter_of_row UpperTheory.One.vwin_of_row --value
~~~

## E90. Conformité de (B) aux onze prédicats, champ par champ ; le caractère réel distingué ; la ligne « R3 » (original ; définitions lues)

21 décembre 2026. Ferme le trou 17 de `preuve-modulo-certifies.md` et la réserve de `RESEARCH.md` § 4.6. Lus en entier : `LChain.SizeData₂`, `PointwiseBoundVariant`, les onze prédicats, `Lo5`, `LoP`, `Main`, `ErrX5at`, `Data.s`, `Data.uF`, `Data.logOm`, `ErrWindows`, `ErrWindows0`, `ConstsBound`, `BNBounds`, `RestSize`, `CostWindows`, `GrowthInequalitySizes`, `NodeSizes`, `ThinScales`, `ValuesAtX`, `Ident`, `TieGlobal`, `TieLocal`, `TieArith`, les fiches de `Data` (39 champs) et de `Consts` (10 champs).

**Le record.** `Data U0 W Top m f` est indexé par les décalages ($U_0=H$) et, pour chaque $u_0$, par les mots $W(u_0)$ : $\Gamma,\mathcal L,\mu_R,\mu_{\min},I,Z,\delta,\eta,e$ dépendent de $u_0$ ; $\mu(N),\mu_{\max}(N),h,\mu(M),\mu_{\max}(M),E,T,d$ de $(u_0,u)$ ; le reste est scalaire. `TieGlobal` identifie les scalaires à l'échelle : $a=x\,b$, $b=e^{x^\varepsilon}$, $b'=a/X'$ avec $X'=e^{x^{\varepsilon/3}}$, $L=x^\varepsilon$, $g=\log(g_0g_1)$. Donc $a_E=a_0$ exactement ; les clauses $xb\le a$ de `ErrWindows0` et $a\le2xb$ de `RestSize` en sont des affaiblissements.

**Table.** Les lignes de (B) (partie A, A.2) contre l'export :

| (B) | Export | Verdict |
|---|---|---|
| A1 | `LossBounds` : $\texttt{ASK}-\Gamma\le\texttt{LoP}$, $I\le\texttt{LoP}$ ; $\texttt{LoP}=c_{\rm Loss}n_Tmb\,x^{e_{\rm Loss}\varepsilon}$ | conforme |
| A2, A2⁺ | `QuotientSlopeBoundsWith` ; $\texttt{Lo5}=c\,I+c\,n_Tm(a/k+b')\log T_u+c\,X''+1$, même constante `cSl1` partout | conforme |
| A3 | `SlopeIneq` : l'inégalité vaut pour $Z=$ `HH` $u_0$, un champ du record, sous cinq prémisses | **écart** : le document quantifie sur tout $Z>0$ |
| A3′ | `HHBound` : $s-\mu_{\min}\le Z_0$, $0<Z_0\le x^{c'}b$ ; `ErrWindows` : $(\bar\eta+4\sqrt{\bar e})x^{c'}b\le Kx^\varepsilon n_Ta$, avec $c'=$ `C.cHH` $\le c_{HH}$ | **écart** : exposant $c'$, non $c_{HH}$ |
| A4 | `DIV`, avec $x^{e_{\rm Div}\varepsilon}$, $e_{\rm Div}\le e_D$ | conforme ($x\ge1$) |
| A5 | `EComp5`, $E_u=\sum_j\texttt{EeJ}$ | conforme |
| A6 | `Count5` (trois clauses) | conforme |
| A7 | `Slopes` (deux clauses) | conforme |
| H | `HComp` | conforme |
| signes | `HidaSetting` (17 clauses) ; `FParams` ; `ConstsBound` : sept constantes dans $[0,K]$, trois exposants $\ge0$ | conforme ; $I\ge0$ n'y figure pas |
| (T) | `ErrWindows0` (28 clauses) et `BNBounds` | conforme |
| $\log\Omega$, MAIN | `Data.logOm` $=\gamma+\log(\pi/v)-\texttt{LpL}$ ; `Ident` : $\texttt{LpL}=\operatorname{Re}\ell(\chi_C)$, `ASK` $=\sum_{t,j}$ | conforme |

**Trois corrections au document** (faites en 0.28) :

1. A3 n'est fournie qu'en un point $Z_0$. La déduction D6 l'appliquait en $Z=x^{c_{HH}}b$ ; il faut d'abord la monotonie en $Z$ de $4u\log(1+Z/u)+(\eta+4\sqrt e)Z$. C'est ce que fait Lean (`phi_bound`, E19, pas 4).
2. L'exposant de A3′ est celui du record, $c'\in[0,c_{HH}]$, qui dépend de l'échelle. La borne $(\eta+4\sqrt e)\,x^{c}b\le Kx^\varepsilon n_Ta$ n'est donnée qu'avec $c'$ ; avec $c_{HH}$ elle ne suit pas.
3. $I\ge0$ n'est pas dans le record. La déduction ne s'en sert pas.

Remarques. Les prémisses de `SlopeIneq` ($0\le\delta<1$, $0\le\eta$, $0\le e\le\frac14$, $s-\mu_{\min}\le Z_0$, $0<Z_0$) sont déchargées par `FParams`, `HidaSetting` ($\bar\delta<1$, $\bar e\le\frac14$) et `HHBound`. $\delta\le\frac12$ vient de `ErrWindows0`. Le seuil θ de `ThinScales` et `CostWindows` est un témoin de `ChainTied` ; la forme $e^{-cx^{\varepsilon/8}}$ de (E4) et (P5) est celle de C4, plus précise que ce que demande la déduction.

**Le caractère réel distingué.** `Level` $=$ (`KSet`, $o$) ; `KSet` porte `psK : Option PChar`, avec `psK = some ψ` seulement si ψ est gardé, impair et réel. `Level.wt Λ ψ` vaut 1 si `psK = some ψ`, et $\frac1{3o+1}$ sinon ; `Level.Gm` $=G+\sum_{\psi\ne1}\texttt{wt}\cdot\operatorname{Re}g$. Dans `EAtH`, le champ `ps` attache ce caractère au caractère `psC` $=$ `chQ` du cadre ; si `psK = none`, il dit au contraire que `psC` n'est pas gardé. Côté sommes, `ThickSetMeanBounds.psC` vaut $-1$ sur la seconde coordonnée de $(\mathbb Z/2)^2$ et `chC` sur la première ; ce sont, avec leur produit, les trois caractères de `ValuesAtX`. L'identification des deux `psC` et la lecture « caractère quadratique en $q$ » reposent sur les noms ⟦I⟧.

- `Level.cyc ψ` $=$ `Level.ofSub (zpowers ψ.χ)`, et `ofSub` pose `psK := none`. Tous les poids valent $\frac1{3o+1}$ : c'est $G_\psi$.
- **Négatif établi sur l'export** : le constructeur `KSet.mk` a sept référents, `Level.ofSub`, `Level.mem_ofSub` et cinq déclarations structurelles (`Level`, `KSet.one_mem`, `KSet.KEPT`, `Level.toKSet`, `KSet.psK`). Aucun niveau avec `psK = some` n'est construit dans l'export. Le cas du caractère réel distingué est donc prévu par les définitions et jamais instancié.
- (E1) : `Frame.Shares φ TT δ` avec $\delta=x^{-1+\varepsilon}$ est la forme physique, $\big|\#\{t\in T:t-\gamma\in A_0\}-\lambda(\gamma)n_T\big|\le\delta n_T$ pour tout γ, où $\lambda(\gamma)=\frac4{3o+1}$ si $\gamma\in A_0$ et $\frac3{3o+1}$ sinon. La forme de Fourier du document s'en déduit en sommant sur les $o$ classes, avec l'erreur $o\,\delta\,n_T\le4o\,\delta\,n_T$.

**La ligne « R3 ».** `RESEARCH.md` § 4.6 demandait si le passage de `SlopeIneq`, `HComp`, `HHBound`, `FParams`, `u_function_le_mean` à `each_unit_bound_statement` et `ErrX5at` était vérifié. Réponse : oui, par E19, relu ici sur les énoncés. `Ga_bound5` a pour hypothèses exactement dix des onze prédicats (tous sauf `LossBounds`) et rien d'autre ; son terme applique une fois chacun `s_lower5`, la locale `hSI`, `u_function_le_mean`, `phi_bound`, `key_identity5` (5 715 applications, 5 retenues). `each_unit_bound_statement` y ajoute `LossBounds` et `weighted_mean_lower_bound_le`. Il n'y a pas de ligne R3 séparée dans Lean, et aucune hypothèse en dehors du record. Restent non lues ligne à ligne les preuves de `s_lower5` et de `u_function_le_mean`, ce qui ne touche pas la conformité des énoncés.

Limites : la correspondance entre l'ensemble `Bounded` de l'hôte (`Xp` non gardés, `Xm`) et les $3o$ parasites de (E2) n'est pas reprise ici (énoncé C2, état ◐) ; `IsPrimOf`, `Frame.Char`, `chQ` non dépliés ; `revindex.py refs` tronque à 25 lignes, la liste des 47 référents de `Level.mk` n'est donc pas complète, celle de `KSet.mk` (7) l'est.

~~~sh
D=Formalism.RankGapBounds.WeightedMeanData ; W=Formalism.LFunctionChainParameters.WeightedSlopeBounds ; P=Formalism.LFunctionChainParameters
python3 -IB tools/show.py export/out_sol $W.PointwiseBoundVariant $D.Data.HidaSetting $D.Data.DIV $W.EComp5 $D.Data.HComp $W.Count5 $D.Data.Slopes $W.QuotientSlopeBoundsWith $W.LossBounds $D.Data.SlopeIneq $D.Data.HHBound $D.Data.FParams --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol $D.Data.s $D.Data.uF $D.Data.LoP $W.Lo5 $D.Data.Main $W.ErrX5at $D.Data.logOm $P.LErr.ErrWindows $P.LErr.ErrWindows0 $P.LErr.ConstsBound $P.LChain.BNBounds $P.LChain.RestSize $P.LChain.CostWindows $P.LChain.GrowthInequalitySizes $P.LChain.Ident --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.TieGlobal Formalism.MainNotions.TieLocal Formalism.MainNotions.TieArith Formalism.BasicNotions.Scale.a Formalism.BasicNotions.Scale.b Formalism.BasicNotions.Scale.b\' Formalism.BasicNotions.Scale.X\' --value
python3 -IB tools/fiche.py export/out_sol $D.Data ; python3 -IB tools/fiche.py export/out_sol $D.Consts
python3 -IB tools/show.py export/out_sol Formalism.HC.Level.wt Formalism.HC.Level.Gm Formalism.HC.Level.cyc Formalism.HC.Level.ofSub Formalism.HC.Frame.Shares Formalism.HC.Frame.lam Formalism.HC.HostRaw.ExceptionalCharacterKept --value
python3 -IB tools/fiche.py export/out_sol Formalism.HC.KSet ; python3 -IB tools/fiche.py export/out_sol Formalism.HC.EAtH
python3 -IB tools/revindex.py export/out_sol refs Formalism.HC.KSet.mk Formalism.HC.Level.ofSub Formalism.HC.Level.cyc
python3 -IB tools/trace_app.py export/out_sol $W.Ga_bound5 --callee 's_lower5$|u_function_le_mean$|phi_bound$|key_identity5$|hSI' --width 110
~~~

## E91. Les parasites de (E2) et l'ensemble `Bounded` ; les gardés ne sont pas triviaux sur $(\mathbb Z/2)^2$ (original ; énoncés et définitions lus)

21 décembre 2026. Règle la réserve laissée par E89 et E90 (énoncé C2). Lus en entier : `Frame` (7 champs), `Frame.GG`, `Char`, `Xp`, `Xm`, `TrivialOnFirstFactor`, `iod`, `cc`, `chQ`, `psC`, `A0`, `o` ; `HostRaw` (26 champs), `dir`, `condN`, `IsPrimOf`, `Kept`, `KeptInXp`, `Bounded`, `BoundedCharsPointwise` ; `Comparison₂.toE`, `chr`, `keptA`, `HostAddCharCompatible`, `koOf` ; `Deduction.CH.CharsA`, `PsiA`, `GmA`, `SigA`, `wtA` ; `Top.TwistForm`, `tw`, `KerChi`, `PairGood` ; les énoncés de `charsA`, `gmA_eq`, `sigA_le`, `core_gm`, `ch_core`, `boundedTw`, `fieldChi`.

**Dictionnaire.** Le groupe du cadre est $\{\pm1\}^2\times A$, avec $A_0=\langle a_0\rangle$ d'indice $o$. `toE` l'envoie sur $(\mathbb Z/2)^2\times A$ en **échangeant** les deux signes : la première coordonnée additive est le signe sur $\sqrt{-d}$ (champ `gal_sqd`), la seconde est `chQ`. Ainsi `iod` $=(1,-1;1)\mapsto(1,0,0)$, la conjugaison complexe `cc` $=(-1,-1;1)\mapsto(1,1,0)$, et $\Phi=\{(0,\cdot,\cdot)\}$. `TrivialOnFirstFactor` θ signifie, malgré son nom, « θ trivial sur $A_0$ ».

- $\widehat{\mathcal G}_{A_0}$ $=$ `PsiA A0` $\leftrightarrow$ `Xp` ∪ `Xm` : $4o$ caractères, partagés selon $\theta(1,0,0)=\pm1$.
- gardés $=$ `keptA` $=\{\theta:\exists\psi'\in\texttt{KEPT},\ \chi_\theta=\psi'\}$, où $\chi_\theta$ est le primitif induisant $\theta\circ\texttt{art}$ ; `KeptInXp` les place dans `Xp`.
- parasites $=$ `PsiA \ keptA` $=$ `Bounded` $=(\texttt{Xp}\setminus\text{gardés})\cup\texttt{Xm}$.

**Ce que sont les $4o$ caractères.** `TwistForm ψ H` : pour tout θ trivial sur $A_0$, il existe $\xi\in\langle\psi\rangle$ et $i,j\in\{0,1\}$ avec $\theta(\texttt{iod})=(-1)^j$ et $\chi_\theta=\xi\cdot(\tfrac\cdot q)^i(\tfrac\cdot d)^j$ hors du conducteur. Les gardés sont les $(i,j)=(0,0)$ ; les $3o$ parasites sont les tordus par $\chi_{-q}$ ($o$ caractères, dans `Xp`), par $\chi_{-d}$ et par $\chi_{-q}\chi_{-d}$ ($2o$ caractères, dans `Xm`). `fieldChi` fournit `TwistForm`, `KerChi`, `KeptInXp` et `ExceptionalCharacterKept` pour le niveau `cyc ψ`, avec $o$ du cadre $=o$ du niveau.

**D'où vient (E2).** `PairGood M ε Y X q d`, champ `bounds` : pour tout ξ modulo $M$, tout $(i,j)\ne(0,0)$ et tout $y\in[Y,X]$, $|g(y,\chi)|\le y^{1/2+\varepsilon/2}$ et $|\ell(\chi)|\le4\log y$, pour le primitif χ induisant le tordu. `boundedTw` en tire `BoundedCharsPointwise` (champ `bdG` de `EAtH`) et la borne `bdL`.

**Le passage est un théorème Lean.** `charsA`, `gmA_eq` et `sigA_le` ont chacun un seul référent, `core_gm` :

- `charsA` : `EAtH` ⟹ `CharsA ell A0 keptA TT c M Ko CE ε x` avec $c=\frac1{3o+1}$, $M=4o$, $K_o=\sum_{\psi'\in\texttt{KEPT}}|\ell(\psi')|$, $C_E=4$. `CharsA` dit : $0$ gardé ; tout gardé est dans `PsiA` et vaut 1 en $(1,0,0)$ ; $|\texttt{PsiA}|\le M$ ; pour un gardé non trivial sur $H$, $\big|\sum_{t\in T}\theta(0,0,t)-c\,n_T\big|\le M\,x^{-1+\varepsilon}n_T$ ; $|\ell|\le K_o$ sur les gardés non nuls ; $|\ell|\le C_E\log x$ sur les parasites. C'est (E1) et la moitié de (E2), mot pour mot. Son terme utilise les champs `o_eq`, `kept`, `shares`, `bdL` de `EAtH` (une application chacun).
- `gmA_eq` : $\sum_{\theta\ \text{gardé}}\texttt{wtA}(\theta)\operatorname{Re}G_\theta(y)=$ `Level.Gm Λ y`, où `wtA` vaut 1 si θ est trivial sur $H$ et $c$ sinon.
- `sigA_le` : $\sum_{\theta\ \text{parasite}}|G_\theta(x)|\le4o\,x^{1/2+\varepsilon}$.
- `ch_core` (le D5–D8 de Lean) : sous `CharsA` et les tailles, si $\mathrm{gap}(u_0)\le x^{C\varepsilon}E_T$ pour tout $u_0\in A_0$, alors $\texttt{GmA}\le x^{1/2+(C+3)\varepsilon}+\texttt{SigA}$.

Lean ne compte pas les parasites : il majore leur nombre par $|\texttt{PsiA}|\le4o$. Le « $3o$ » du document est exact mais ne sert pas.

**Correction au document.** A.1 disait les gardés « triviaux sur $(\mathbb Z/2)^2$ ». C'est faux si $\chi_j$ est impair. Par le champ `art_neg_one`, $\chi_\theta(-1)=\theta(\texttt{cc})=\theta(1,1,0)$ ; un gardé vaut 1 en $(1,0,0)$, donc $\theta_j(0,1,0)=\chi_j(-1)$ ⟦déduit des champs, pas un lemme lu⟧. Sans conséquence : D5 n'évalue les caractères qu'aux points $(1,0,s+u_0-t)$ et n'utilise que $\theta_j(1,0,0)=1$, ce que `CharsA` fournit.

**Retour sur E90.** Un gardé trivial sur $H$ est 1 ou le caractère de la seconde coordonnée, qui est `psC`. Avec `psK = none`, le champ `ps` exclut `psC` des gardés : tous les gardés non triviaux sont non triviaux sur $H$ et de poids $c$ ⟦déduit⟧. Par `TwistForm`, $\chi_{\texttt{psC}}=\xi\cdot\chi_{-q}$ avec $\xi\in\langle\psi\rangle$ ; l'égalité exacte avec $\chi_{-q}$ n'est pas lue ⟦I⟧.

Limites : `PairEx` (existence des paires $(q,d)$ vérifiant `PairGood`) non suivi ici, voir E30 ; les termes de `gmA_eq`, `sigA_le`, `ch_core` non lus ; la surjectivité de `art` n'est pas un champ de `HostRaw`.

~~~sh
python3 -IB tools/show.py export/out_sol Formalism.HC.HostRaw.Bounded Formalism.HC.HostRaw.Kept Formalism.HC.HostRaw.KeptInXp Formalism.HC.HostRaw.BoundedCharsPointwise Formalism.HC.Frame.Xp Formalism.HC.Frame.Xm Formalism.HC.Frame.iod Formalism.HC.Frame.cc Formalism.HC.Frame.chQ Formalism.HC.Frame.psC UpperTheory.Comparison₂.toE UpperTheory.Comparison₂.chr UpperTheory.Comparison₂.keptA Deduction.CH.CharsA Deduction.CH.PsiA Deduction.CH.GmA Deduction.CH.SigA Deduction.CH.wtA UpperTheory.Top.TwistForm UpperTheory.Top.tw UpperTheory.Top.KerChi --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol UpperTheory.Comparison₂.charsA UpperTheory.Comparison₂.gmA_eq UpperTheory.Comparison₂.sigA_le UpperTheory.Comparison₂.core_gm Deduction.ch_core UpperTheory.Top.boundedTw UpperTheory.Top.fieldChi
python3 -IB tools/fiche.py export/out_sol Formalism.HC.Frame ; python3 -IB tools/fiche.py export/out_sol Formalism.HC.HostRaw ; python3 -IB tools/fiche.py export/out_sol UpperTheory.Top.PairGood
python3 -IB tools/revindex.py export/out_sol refs UpperTheory.Comparison₂.charsA UpperTheory.Comparison₂.sigA_le UpperTheory.Comparison₂.gmA_eq Deduction.CH.CharsA
python3 -IB tools/trace_app.py export/out_sol UpperTheory.Comparison₂.charsA --callee 'EAtH\.(kept|ps|shares|bdL|bdG|o_eq)$' --width 150
~~~

## E92. Définitions dépliées autour de (F) : paires, pages, rangs, borne de Ш, hôte, forme du sommet (original ; définitions lues)

21 décembre 2026. Complète E89, dont les limites citaient `TopShapeAlt`, `HostGood`, `RankVal`, `WinPair`, `PageN`, `VAt` et la preuve de `supplyChi`.

**La borne de type Ш.** `VAt ψ ε Ct q d e x` : pour tout corps $E$ vérifiant `IsChiField ψ e q d E`, `VVle E ⌊x^{Ct}⌋ √(exp x^ε)`. `VVle E t B` : pour toute clôture algébrique et toute donnée locale, (i) `shaLen` est fini en tout premier $p$ et tout degré $0<e<t$ ; (ii) pour tout ensemble fini $S$ de premiers, $\sum_{l\in S}\log l\sum_{1\le e<t}\texttt{shaLen}(l,e)\le B$. Ici $B=\sqrt b$ et $t=\lfloor x^{401}\rfloor$. `IsChiField` : $E$ est le sous-corps d'un corps cyclotomique fixé par les $a$ tels que $a\equiv\pm1\ (2^{e+2})$, $\psi(a)=1$, $(\frac aq)=(\frac ad)=1$ ; c'est le noyau de `KerChi` (E91).

**Paires et pages.** `WinPair ε Y q d` (10 champs) : $q\equiv3\ (8)$ et $d\equiv7\ (16)$ premiers ; $\frac12Y^{\varepsilon/5}<\log q\le Y^{\varepsilon/5}$ ; $\frac12Y^{\varepsilon/5}\log^2Y<\log d\le Y^{\varepsilon/5}\log^2Y$ ; $q\mid d+1$ ; tout premier impair $p\le Y^{\varepsilon/5}$ divise $d+1$. `PageN ε x e` : $x^{2+8\varepsilon}\le2^e\le2x^{2+8\varepsilon}$. `PairGood` (4 champs) : `WinPair`, $\gcd(M,qd)=1$, les bornes `bounds` de E91, et des boîtes sans zéro `boxes` pour les tordus des caractères réels de conducteur divisant $8M$.

**Rangs.** `RankVal s R` : $n\in[x^{2+8\varepsilon},2x^{2+8\varepsilon}]$ ; $m\in[\sqrt{x\delta_1},2\sqrt{x\delta_1}]$ ; $k\in[x^{9/2+10\varepsilon},2x^{9/2+10\varepsilon}]$ ; $r+t=8fr+4+\texttt{TOv}\cdot\texttt{nWv}$.

**Hôte.** `HostGood s C8 C5 c6 Cb H q0` est une conjonction, lue en entier : `HostVal`, `HostArith`, minoration de l'ensemble épais, $4\,L_w|T_2|\le n_0$, `QDq`, `BoxW`, $|\texttt{dlogH}|\le x^\varepsilon$, `ThinOK`, `BadOK`, disjonction des deux boîtes `BB`, existence pour $i=0,1$ d'un entier π du corps $K$ avec $\pi\bar\pi=g_i$ et $\pi\equiv1$ modulo $Q_Sqd$, congruences de `pde` et `pde'` modulo $\operatorname{lcm}(15,Q_Sqd)$, et un premier auxiliaire $q_0\equiv1\ (Q_Sqd)$, $q_0\le(Q_Sqd)^{C_8}$, avec `levelPrimes` $=\{g_0,g_1,\texttt{pde},\texttt{pde'},q_0\}$.

**La fourniture.** `supplyChi` $=$ `supplyOfAdm` $=$ `T3.supplyOfAdmOf` appliqué à trois arguments. Ce dernier prend : (a) un constructeur d'hôtes uniforme, qui d'un squelette `HostAx` admis, d'une paire `PairGood` et de `FieldRows` tire un `Host` avec `HostGood … 4 …` et `Frame.Shares` à $x^{-1+\varepsilon}$ ; (b) `VWinAt ψ 401` ; (c) `admissibleClassesTwistedChar`, qui donne les rangs `RankVal` et l'admissibilité pour tout squelette d'ordre $\in[x^{2+8\varepsilon},2x^{2+8\varepsilon}]$. Son terme applique `fieldChi` (le corps et son squelette, E91) et `winPairs`. `winPairs` : sous `VWinAt ψ 401` et `PairEx`, il existe $J\ge1$ tel que toute fenêtre $[Z,Z^{3/2}]$ assez loin porte, en chaque $x$, un `WinDatum` : $Y\in[x^{1/J},x]$, une paire `PairGood N_ψ ε Y x q d`, une page $e$, et la borne `VVle E ⌊x^{400}⌋ √b`. C'est là que les fenêtres $[Y,Y^2]$ de `VWinAt` deviennent $[Z,Z^{3/2}]$, et l'exposant 401 devient 400.

**La forme du sommet.** `TopShapeAlt V NR N G` $:=\forall\,\mathcal A\ c_T,\ (\dots)\to G$ : une longue implication (19 595 caractères). Ses prémisses lues, soit le début, la fin et un extrait du milieu, reprennent les champs du record `HypsAlt N DR` (46 champs : cinq données $\mathcal A,\sigma,c_T,c_{30},c_{Ic}$ et 41 propositions), plus le paramètre $V$ ; la correspondance une à une n'est pas vérifiée. `forall_goal_of_shape_of_hyps` applique la forme à un témoin du record. Les champs propres à l'instance : `rRows : SelectionDefiniteRows DR 𝒜 σ` (champ 30), où `DR` $=$ `DefiniteSideCondition`, et `nRest : N (D3 3 𝒜)` (champ 46), où $N=$ `Closed … LinkN`. Les autres portent les énoncés du côté indéfini (`hRB`, `hTw`, `hPA`), les formules de masse (`hU`, `hG`, `hn4`), le comptage (`c30`, `h30`, `irrC`) et les entrées analytiques (`hLit`, `hWu`, `aPt0` à `aC2`). `Green` : pour tout premier $g$ et tout $d>0$, une bijection $P\mapsto\tau_P$ des polynômes « premiers » de degré $d$ sur les caractères cuspidaux de $\mathrm{GL}_d(\mathbb F_g)$, avec $\tau_P(1)=\prod_{i=1}^{d-1}(g^i-1)$.

Limites : aucune des 41 propositions de `HypsAlt` n'est dépliée ; `HostVal`, `HostArith`, `QDq`, `BoxW`, `ThinOK`, `BadOK`, `FieldRows`, `PairEx`, `shaLen`, `LData` non dépliés ; le terme de `supplyOfAdmOf` n'est lu que par ses têtes d'application.

~~~sh
python3 -IB tools/show.py export/out_sol GlobalTheory.Fc.TopShapeAlt GlobalTheory.Fc.DefiniteSideCondition GlobalTheory.GLq.Green GlobalTheory.EX.HostGood GlobalTheory.EX.RankVal UpperTheory.Top.PageN UpperTheory.Top.VAt UpperTheory.Top.VVle UpperTheory.Top.IsChiField UpperTheory.Top.admitted --value | python3 -IB tools/squash.py
python3 -IB tools/fiche.py export/out_sol UpperTheory.Top.WinPair ; python3 -IB tools/fiche.py export/out_sol UpperTheory.Top.WinDatum ; python3 -IB tools/fiche.py export/out_sol GlobalTheory.Fc.HypsAlt
python3 -IB tools/show.py export/out_sol UpperTheory.Top.supplyOfAdm UpperTheory.T3.supplyOfAdmOf UpperTheory.Top.admissibleClassesTwistedChar UpperTheory.Top.winPairs UpperTheory.One.Join.automorphic_window_of_inputs
python3 -IB tools/trace_app.py export/out_sol UpperTheory.T3.supplyOfAdmOf --callee '(Top|T3)\.[A-Za-z_0-9₂]+$' --width 100
~~~

## E93. Inventaire de `HypsAlt` : qui fournit chacun des 46 champs (original ; termes lus)

21 décembre 2026. Suite de E92. Le constructeur `HypsAlt.mk` a 55 référents, dont trois théorèmes qui le construisent ; ils s'emboîtent. Lus : les termes de `nonempty_hyps_definite_side_of_closed_bound`, `hypotheses_nonempty_of_unramified_exponents_alt`, `nonempty_hyps_of_allRows_alt` (application du constructeur) et `allRows_of_open0_alt` (application de `AllRowsAlt.mk`) ; les fiches de `AllRowsAlt` (26 champs) et de `OpenParameterStatements` (12 champs).

**Étage 3 : `nonempty_hyps_of_allRows_alt`.** Il tire `HypsAlt N DR` de neuf énoncés et d'un record `AllRowsAlt` (26 lignes, chacune de la forme `Lg1 KP Q Q' (…)` : « vraie pour les fibrés construits »).

| Champs de `HypsAlt` | Source |
|---|---|
| `hLit`, `hWu`, `hRF`, `sTy`, `sNG`, `sM`, `hU`, `hG` | huit arguments directs (ci-dessous) |
| `hn4`, `jOn`, `aPt0`, `aPtTw`, `aPer0`, `aPerTw`, `aP10`, `aAtG`, `aC2`, `tie` | lignes de même nom de `AllRowsAlt`, restreintes par `Closed.sub` |
| `hRB`, `hTw`, `hPA`, `hLamP`, `hDivG`, `hDcPtG`, `hInstR`, `selJ` | lignes de même nom, instanciées au fibré |
| `sLp`, `sO`, `hTF`, `hServ`, `zL`, `h30`, `irrC`, `c30`, `hc30`, `cIc`, `hcI`, `rRows`, `nRest` | lignes de même nom (`c30` porte les constantes et `h30`, `irrC`) |
| `hTu` | `hTu_cTmin_of_genusMass` (la ligne `R1.H_hTu` sert ensuite de garde à toutes les autres) |
| `hEx` | `working_classes_frozen` |
| `hduty`, `hMt` | `workingFamClass_copies_eq_frozen` et la donnée `hD` du fibré |
| `𝒜`, `σ` | la classe et la sélection du fibré ; `cT` $=$ `HarishChandraReduction.cTmin` |

**Étage 2 : `hypotheses_nonempty_of_unramified_exponents_alt`.** Les huit arguments directs sont : `litThin`, `wuDecayOfGap`, `rowsFinDim_link`, `rowsPos_typeP`, `genusMassAt_two` (cinq théorèmes sans hypothèse) et `rowNGP_of_siegelWeil`, `rowMainEqP_of_siegelWeil`, `volumeRatio`, tous trois appliqués à `P.siegelWeilUnitaryConvergent2`. L'existence des fibrés (`hP`, `hMem`, `hEx`) vient de `large_unramified_exponent_bundles_exist_alt P hRat hL cDep A hEv`. `AllRowsAlt` vient de `allRows_of_open0_alt`, qui prend sept énoncés publiés de $P$ (`globalArtinReciprocity`, `siegelWeilUnitaryConvergent2`, `discreteSeriesCover`, `harishChandraModules`, `cuspRapidDecay`, `casselmanWallach`, `discreteSeriesClassification`), la surjectivité et la minoration de λ (`ontoX_and_lamLow_of_unitaryGroupHypotheses' P`), `hL`, et quatre familles de lignes :

| Entrée de `allRows_of_open0_alt` | Lignes de `AllRowsAlt` qu'elle fournit |
|---|---|
| `o : OpenParameterStatements` (12 champs) | `hPA`, `hLamP`, `hDivG`, `hDcPtG`, `selJ` directement ; `jOn` et `zL` par `hPA` ; `hTw` par `tie` ; `c30` par `lab` |
| `hl3 : CovolumeBoundThirdPlaceSeries` | `rRows`, avec `hfun` et `o.hPA`, `o.hDivG`, `o.good`, `o.geo`, `o.mi`, `o.kap`, `o.df` |
| `hfun : FunctionalCondition` | `rRows` |
| `hN : SlotNormCondition … NL` | `nRest` |
| sans entrée de fabrication | `hn4` (`classCountBound_paramsLambda_constructedPoints`), `hInstR` (`hU`), `aC2`, `aAtG`, `hRB` (quatre énoncés publiés), `hServ` (`hServ_of_linkR`, réciprocité d'Artin), `sLp`, `sO`, `hTF` (`lg1_sLp_sO_hTF`, Siegel–Weil), `aPt0`, `aPtTw`, `aPer0`, `aPerTw`, `tie`, `aP10` (`period_entries_tie_and_level_valuations_at_built`) |

**Étage 1 : `nonempty_hyps_definite_side_of_closed_bound P F hA hM hX hL hN`.** Il fabrique les quatre familles :

- `o` $=$ `open0_of_unitary_group_hypotheses P hL C_F`, transporté par `open_and_linked_of_stronger_extension_alt` ;
- `hl3` $=$ `linked_bundles_l3_of_open_alt` appliqué à cinq énoncés de $P$, à **`hX : CovolumeBoundOfX`**, à `hL` et à `o` : c'est par là que la borne de covolume entre (E94) ;
- `hfun` $=$ `rowFun_at_gridA_alt` appliqué à cinq énoncés de $P$ et à `hFit`, où `hFit` $=$ `fourier_coefficient_fit_of_join_alt F C.join C.fe hA hM hS …` : c'est par là qu'entrent les intégrales thêta (`hA`), l'appariement local (`hM`) et les entrées locales $F$ ;
- `hN` : la relation de norme, passée telle quelle, puis transformée à l'étage 2 par `GalC.final_alt_alt` (`P.nLink`, les quatre énoncés galoisiens locaux de $P$, `hL`) en `nRest` ;
- la grille `hEv` $=$ `evaluation_grid_of_join …`, et `hRat` $=$ `rowRatW_of_rowTest (test_vector_assembly_holds …)`.

**Lecture.** Des 41 propositions de `HypsAlt`, trois seulement dépendent des entrées « lourdes » : `rRows` (covolume, intégrales thêta, appariement local), `nRest` (relation de norme, Galois) et, par `o`, le groupe `hPA`, `hLamP`, `hDivG`, `hDcPtG`, `selJ`, `jOn`, `zL`, `hTw`, `c30`. `RecTExists` (`hL`) entre partout comme paramètre des fibrés (`parametersOfExtension hL …`), et comme hypothèse de `GalC.final_alt_alt`. Les lignes archimédiennes et de masse (`hn4`, `hU`, `hG`, `sLp`…) ne dépendent que de Siegel–Weil et de théorèmes sans hypothèse.

Limites : aucune des 26 conditions de ligne (`R1.Slot…`, `R0.…`) n'est dépliée ; les termes de `open0_of_unitary_group_hypotheses`, `rowFun_at_gridA_alt`, `linked_bundles_l3_of_open_alt`, `GalC.final_alt_alt` ne sont pas lus ; le record $P$ (`UnitaryGroupThirdPlaceHypotheses`) n'est connu que par les champs cités.

~~~sh
python3 -IB tools/revindex.py export/out_sol refs GlobalTheory.Fc.HypsAlt.mk
python3 -IB tools/show.py export/out_sol UpperTheory.Lit.nonempty_hyps_definite_side_of_closed_bound GlobalTheory.Fc.S0.StageU.hypotheses_nonempty_of_unramified_exponents_alt GlobalTheory.Fc.AllAtMemberStage0.allRows_of_open0_alt --value | python3 -IB tools/squash.py
python3 -IB tools/trace_app.py export/out_sol GlobalTheory.Fc.nonempty_hyps_of_allRows_alt --callee 'HypsAlt\.mk$' --width 260
python3 -IB tools/trace_app.py export/out_sol GlobalTheory.Fc.S0.StageU.hypotheses_nonempty_of_unramified_exponents_alt --callee 'nonempty_hyps_of_allRows_alt$' --width 600
python3 -IB tools/trace_app.py export/out_sol GlobalTheory.Fc.AllAtMemberStage0.allRows_of_open0_alt --callee 'AllRowsAlt\.mk$' --width 420
python3 -IB tools/fiche.py export/out_sol GlobalTheory.Fc.AllRowsAlt ; python3 -IB tools/fiche.py export/out_sol GlobalTheory.Fc.S0.OpenParameterStatements
~~~

## E94. La borne de covolume par module (C33) : énoncé exact et chemin jusqu'au sommet (original ; définitions lues)

21 décembre 2026. Ferme le trou 7 de `preuve-modulo-certifies.md`. Lus : `IndefData.L3`, `DivisionValues.lcv`, `HN.ht`, `IndefNum` (8 champs), `IndefScale` (11 champs), `IndefScale.num`, `Fc.zsc`, `DIV.ZscOfNum3`, `DIV.ZscOfNum`, `NumDatum.logOm`, `w`, `B0`, `unitE`, `logHook`, `Lp` ; `CovTop.CovolumeBoundOfX`, `EventuallyAtAllPoints`, `BigTop.FamHyp`, `Fc.S0.CovolumeBoundThirdPlaceSeries` ; l'énoncé et le terme de `topCovolSlim2_use_alt_alt`, l'énoncé de `linked_bundles_l3_of_open_alt`.

**L'énoncé.** `L3 S N` $:=\forall j,\ \texttt{lcv}(X_{W_j},M_j)/D\le l_3(j)$, où

- `lcv X L` $=\frac2{[K:\mathbb Q]}\log\texttt{ht}(L)$ et `ht` $=2^{n_\infty\operatorname{rg}}\,|d_K|^{-\operatorname{rg}/2}\operatorname{covol}(L)$ : le log-covolume normalisé de B.15 ;
- $l_3(j)=l_{3m}(j)+C\,l_{3u}$ (`IndefScale.num`), et pour la chaîne (`ZscOfNum`), avec $j\in\{1,\dots,m\}$ :
$$l_{3m}(j)=\sum_\rho\big(k+2j-1-m\big)\,w_j(\rho)\,\log\Omega,\qquad l_{3u}=B_0\log\log x,\qquad B_0=f\,m\,b\,x^\varepsilon,$$
  où $\log\Omega=\gamma+\log(\pi/v)-\frac{L'}L(1)$ est la constante de `Data.logOm` (E90) et $w_j(\rho)$ le nœud rationnel `eQ`.

`CovolumeBoundOfX` : pour toute famille de la classe `FamHyp` (quatorze conditions), fermée au sens de `Closed`, il existe $C_0\ge0$ tel que, pour $x$ assez grand, en tout point de la famille vérifiant `RowsTAlt`, et pour tout $C\ge C_0$, `L3` vaut pour les données du point. Donc :
$$\frac{c(X_{W_j},M_j)}D\ \le\ (k+2j-1-m)\sum_\rho w_j(\rho)\log\Omega\ +\ C\,f\,m\,b\,x^\varepsilon\log\log x .$$
C'est une **majoration** du log-covolume du module du $j$-ième relèvement, donc une minoration de sa pente : $-\mu(M_j)\le l_3(j)$.

**Conséquence pour B.12.** L'énoncé (C2) de B.12, $\sum_jl_3(j)\le\sum_{j,\rho}\tilde p_jw_{j\rho}\log\Omega+E_{l3}$, est une égalité par définition, avec $\tilde p_j=k+2j-1-m$ et $E_{l3}=m\,C\,B_0\log\log x$. On a bien $|\tilde p_j-k|\le m-1$. Les autres champs de l'échelle : $E_1(j)=C\,x^\varepsilon(B_0+N_c)$ ; $l_6(j)=\sum_\rho\log\texttt{hookProd}-C\,f\,n_V^2L_p$ (une borne dans l'autre sens, non suivie) ; $h_h=x^{C_H}b$ ; $\lambda_a=\log|G|$ ; $\delta_e=8fr/\min(g_0,g_1)$.

**Le chemin.** `topCovolSlim2_use_alt_alt` : quinze énoncés publiés ⟹ `CovolumeBoundOfX`. Son terme regroupe ces énoncés en `HypothesesX`, `HypothesesH`, `HSCore.Quoted` et `deep_slim_use`, et applique `topCovolG_alt_alt`. Puis (E93) `linked_bundles_l3_of_open_alt` ⟹ `CovolumeBoundThirdPlaceSeries` (la même propriété `L3`, en ligne sur les fibrés) ⟹ `rRows` ⟹ `HypsAlt.rRows`, de type `SelectionDefiniteRows DefiniteSideCondition`. Le terme de `topCovolSlim2_use_alt_alt` emploie `green_of_regular greenRegularCharacters_holds`, sans hypothèse.

**Ce qu'est $M_j$.** Pour un point, les données sont `CxData.data (RealDat3.toCx3 R F) cr false` ; $M_j$ est le champ `M` de `CxData` (un sous-$\mathcal O$-module de $K^{d_W(j)}$), tiré du record de réalisation `RealDat` (57 champs : modèles de séries discrètes `MY`, `MX`, `MW`, représentations de Weil `ωY`, `ωX`, `ωP`, vecteurs du vide, formes arithmétiques `FW`…). Je n'ai pas déplié `toCx3` : l'identification de $M_j$ au réseau `FW` des formes arithmétiques du $j$-ième espace est probable, non lue ⟦I⟧.

Limites : `RowsTAlt`, les quatorze conditions de `FamHyp`, `topCovolG_alt_alt` et la preuve (80 720 déclarations, E21) non lus ; le sens de la borne `l6` non suivi.

~~~sh
python3 -IB tools/show.py export/out_sol Formalism.L2.Indef.IndefData.L3 Formalism.DivisionValues.lcv Formalism.HN.ht Formalism.L2.Indef.IndefScale.num Formalism.L2.DIV.ZscOfNum GlobalTheory.Fc.zsc GlobalTheory.CovTop.CovolumeBoundOfX GlobalTheory.CovTop.EventuallyAtAllPoints GlobalTheory.BigTop.FamHyp GlobalTheory.Fc.S0.CovolumeBoundThirdPlaceSeries --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol Formalism.L2.DIV.NumDatum.logOm Formalism.L2.DIV.NumDatum.w Formalism.L2.DIV.NumDatum.B0 Formalism.L2.DIV.NumDatum.unitE Formalism.L2.DIV.NumDatum.logHook --value
python3 -IB tools/show.py export/out_sol SelfIntersectionVolumeEstimates.topCovolSlim2_use_alt_alt --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol GlobalTheory.Glob.CovolRow.linked_bundles_l3_of_open_alt
python3 -IB tools/fiche.py export/out_sol Formalism.L2.Indef.IndefScale ; python3 -IB tools/fiche.py export/out_sol Formalism.IndefR.Cx.CxData ; python3 -IB tools/fiche.py export/out_sol Formalism.IndefR.Links.RealDat
~~~

## E95. Les réseaux du défaut dépliés ; le point (Q) est une inégalité (original ; définitions et énoncés lus)

21 décembre 2026. Ferme le trou 6 et règle le point (Q) du trou 9 de `preuve-modulo-certifies.md`. Lus : `BlockDat.Tl`, `cutZ`, `etaW`, `lPr`, `fE` ; `DivisionValues.matLat`, `cutLat`, `jw`, `hform`, `vw`, `lw`, `quotGram`, `gramR`, `IsQuotMetric`, `IsRatHerm`, `IsHermAt`, `IsConjAt`, `IsCMSub` ; `HermitianLatticesTheory.locLen`, `jIdx` ; `CSD` (18 champs), `nabLat`, `lvlNab` ; les énoncés `BoundsMu`, `StepBRW`, `LemmaRa`, `LemmaRb`, `DetCS`, `GramDeterminantQuotientMetric`, `RatHermLcv`, `LcvBasis`, `Rb.place_ineq`, `Rb.Qd_place_re`, `lemmaRb_of`.

**Les réseaux (réserve (i) de E29).** Le cadre est un record `CSD` : un ensemble fini de classes `Cl`, un espace de coefficients $V$ muni d'un accouplement sesquilinéaire `pair`, des groupes finis `Gam c` agissant sur $V$, et deux réseaux `Nab c`, `Del c` de $V$ par classe. `Forms` est l'espace des fonctions $\texttt{Cl}\to V$ invariantes : des formes automorphes algébriques.

- `nabLat` : les formes à valeurs dans `Nab` ; `lvlNab` : leur trace sous l'idempotent de niveau $(P,\psi)$.
- `Tl B ℓ Z` $=$ `matLat (lPr) (lvlNab)` : l'**image** du réseau de niveau par la projection `lPr` $=P_q\cdot v_{Pr}\cdot e_{\rm lvl}$ sur les coordonnées de $Z$. C'est $\Pi$.
- `cutZ B ℓ Z` $=$ `cutLat (fE) (nabLat)` : l'**image réciproque** du réseau des formes par le plongement `fE` de $Z$. C'est $\Pi^\circ=M\cap Z$.
- `etaW` $=$ `locLen w Tl cutZ` $=\operatorname{long}_w\big(\texttt{Tl}_w/(\texttt{Tl}\cap\texttt{cutZ})_w\big)$.
- `jw H w A` $=$ `jIdx (hform H) w A` $=\operatorname{lidx}_w(A,A^\#)$, l'indice local de $A$ dans son dual pour la forme de matrice $H$.

L'identification de E29 est donc confirmée sur les définitions : le défaut est $\operatorname{long}_w(\Pi/\Pi^\circ)$ pour un réseau de formes automorphes algébriques projeté, et `jw` est le défaut d'autodualité. Le champ `HT` (la forme) reste une donnée du record `DefSide`.

**Le point (Q).** B.15 admettait $c(X_Q,Q_{\mu_0})=\sum_y\ell_yv_y(G_{\mu_0}(y))$ et notait que l'export ne donne l'égalité des déterminants de Gram qu'en $v_0$. Lean ne démontre pas cette égalité. Il démontre l'**inégalité**

`LemmaRb` : $\ \texttt{lcv}(X_Q,P(M))\ \le\ \sum_w\ell_w\,v_w\big(\texttt{gramR}(\texttt{quotGram}\ P\ H)(e_w)\big)$,

sous les hypothèses mêmes de l'énoncé : $H$ à coefficients dans $K_0$, définie positive en toute place, $P$ surjective, $X_Q$ métrique quotient en toute place, $e_w$ base locale. `IsCMSub K0` dit seulement que l'involution agit comme la conjugaison **sur $K_0$**, dans tout plongement ; sur $K$ elle n'est la conjugaison qu'en $v_0$ (`IsConjAt`).

Le mécanisme est `Rb.place_ineq` : pour chaque place archimédienne $v$, en notant $v^c$ la place $v\circ{*}$,
$$\det\nolimits_v(X_Q)\cdot\det\nolimits_{v^c}(X_Q)\ \le\ \big|\sigma_v\det(PH^{-1}P^*)\big|^{-2},$$
par l'inégalité de Cauchy–Schwarz pour les déterminants (`DetCS` : $|\det(AH_cB^*)|^2\le\det(AH_cA^*)\det(BH_cB^*)$). L'élément algébrique $\det(PH^{-1}P^*)$, où $P^*$ est pris pour l'involution de $K$, est un déterminant « croisé » entre les places $v$ et $v^c$ ; la formule du produit fait le reste. `lemmaRb_of` : `ProdFormula`, `DetCS`, `LcvBasis`, `IdxChange`, `ValBasic`, `GramChange`, `FinsumConj` ⟹ `LemmaRb`.

**Conséquences pour B.15.** (a) L'« identité des diviseurs » n'est une égalité que si l'involution est la conjugaison dans tous les plongements ; sous les hypothèses de l'export c'est une inégalité $\le$, et c'est ce qu'énonce `StepBRW` : $c(X_E,R)\le D\,c+\sum_jc(X_{W_j},M_j)+\sum_w\ell_wB_w(\mu_w)$. Le sens est le bon pour majorer $\mu(R^\vee)$. (b) Il n'y a plus de point admis dans la démonstration de l'inégalité des diviseurs : (Q) devient (Q$_\le$), certifié. (c) `LemmaRa` borne le terme de Gram : si $l^g$ annule $M^\#/M$, alors $v_w(G)\le g\,D\,v_w(l)$ ; c'est l'origine de $L_G$.

Limites : les termes de `lemmaRb_of`, `second_step_refined_weak`, `weak_form_b` non lus (seulement leurs têtes d'application) ; l'instanciation de `CSD` pour la chaîne (quels groupes, quels réseaux `Nab`, `Del`) non suivie ; `lPr`, `fE` lus à un niveau.

~~~sh
python3 -IB tools/show.py export/out_sol Formalism.L2.DIV.BlockDat.Tl Formalism.L2.DIV.BlockDat.cutZ Formalism.L2.DIV.BlockDat.etaW Formalism.L2.DIV.BlockDat.lPr Formalism.L2.DIV.BlockDat.fE Formalism.DivisionValues.matLat Formalism.DivisionValues.cutLat Formalism.DivisionValues.jw Formalism.HermitianLatticesTheory.locLen Formalism.HermitianLatticesTheory.jIdx Formalism.L2.DIV.CSD.nabLat Formalism.L2.DIV.CSD.lvlNab --value | python3 -IB tools/squash.py
python3 -IB tools/fiche.py export/out_sol Formalism.L2.DIV.CSD
python3 -IB tools/show.py export/out_sol Formalism.DivisionValues.LemmaRa Formalism.DivisionValues.LemmaRb Formalism.DivisionValues.DetCS Formalism.DivisionValues.IsCMSub Formalism.DivisionValues.IsQuotMetric Formalism.DivisionValues.GramDeterminantQuotientMetric Formalism.DivisionValues.StepBRW Formalism.DivisorInequality.BoundsMu --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol Formalism.DivisionValues.lemmaRb_of Formalism.DivisionValues.Rb.place_ineq Formalism.DivisionValues.Rb.Qd_place_re
python3 -IB tools/revindex.py export/out_sol refs Formalism.DivisionValues.IsQuotMetric Formalism.DivisionValues.quotGram
~~~


## E96. La borne de type Ш : ce qu'elle mesure et comment elle est produite (original ; définitions et énoncés lus)

21 décembre 2026. Lève la limite de E92 sur `shaLen` et `LData`, et descend `VWin` jusqu'à ses lemmes de comptage. Lus : les définitions `GaloisCohomology.Sha`, `shaLen`, `qzTw`, `zlTw`, `LData` (6 champs), `Gal.Sha1`, `locFam`, `GS`, `H1`, `Above`, `cycZ` ; `VVle`, `VVat`, `VVminusLe`, `VVplusLe`, `ShaMinus`, `minusLen`, `minusBound`, `JointWin`, `ThmHV`, `HVAt`, `ThmBab`, `BShape`, `IsBWindow`, `BaAt`, `BbAt`, `ThmBc`, `ThmBcFree`, `LemmaK`, `kBound`, `admitted`, `PrimePair`, `IsCompField` ; `HV.Host` (6 champs), `Coef`, `Host.N`, `Big`, `X`, `IsChar`, `CaseI` à `CaseV`, `CaseZ`, `CountShape`, `CountI` à `CountV`, `CountZ`, `PropZ`, `Bchi`, `Vlen`, `Vn`, `VLe`, `Chr.VS` ; les termes de `automorphic_window_of_inputs`, `v_window_of_depth_zero_residual_bc_cm`, `vwin_of_hypotheses_H_E_alt`, `published_hypotheses_from_patching_alt`, `Core.of_four_alt`, `vwin_of_counts`, `jointWin_of_counts` ; les énoncés des producteurs des comptes.

**Ce que mesure `shaLen`.** Pour un corps de nombres $F$, un premier $l$ et une donnée `LData` ($S$ $=$ les places de $F$ au-dessus de $l$, un anneau de valuation par place, le caractère cyclotomique $\chi$ factorisé par $G_S$) :
$$\texttt{shaLen}(l,e)=\operatorname{long}_{\mathbb Z_l}\ \text{Ш}^1_S\big(G_{F,S},\ \mathbb Q_l/\mathbb Z_l(-e)\big),\qquad \text{Ш}^1_S=\bigcap_{v\in S}\ker\Big(H^1(G_{F,S},\cdot)\to H^1(D_v,\cdot)\Big),$$
où $G_{F,S}$ est le quotient `GS` du groupe de Galois absolu par `NS` (non déplié ; d'après le nom, le groupe non ramifié hors de $S$ ⟦I⟧), $H^1=Z^1/B^1$, et le module est $\mathbb Q_l/\mathbb Z_l$ tordu par $\chi^{-e}$. C'est donc un groupe de Tate–Chafarevitch de la torsion cyclotomique, localement trivial en $l$. `VVle E t B` (E92) borne $\sum_l\log l\sum_{1\le e<t}\texttt{shaLen}(l,e)$ par $B=\sqrt b$ pour le corps abélien $E$ de la page.

**L'assemblage.** `VWin` $\Leftarrow$ `vwin_of_joint (JointWin 401) (ThmBc 401)`. La borne est partagée en trois :

| Part | Énoncé | Borne | Source |
|---|---|---|---|
| $l=2$ | `BaAt` : `VVat 2 E t` | $\exp(x^{4\varepsilon/5})$ | `ThmBab` |
| $l$ impair, partie moins | `VVminusLe` (`ShaMinus` $=$ Ш $\cap$ espace propre $(-1)^{e+1}$ de la conjugaison) | `minusBound` : $3nt^2\log(tN)+C\sum_{l\mid o}l\,n^2t^2\log^2(tlN)$, polynomiale | `ThmBcFree` |
| $l$ impair, partie plus | `HVAt` : `VVplusLe` | $(\operatorname{cond}(E)\,t)^C+C\exp(x^{4\varepsilon/5})$ | `ThmHV` |

Les trois sont $\le\exp(x^\varepsilon/2)$ pour $x$ grand : d'où $\sqrt b$. `JointWin` porte les fenêtres : pour $X\ge X_0$ et toute paire $(q,d)$ avec $q,d>2X^{C_t}+1$ et $\log(qd)\le X^{\varepsilon/(4J)}$, il existe $Y$ avec $X^{1/J}\le Y$, $Y^2\le X$, tel que les bornes valent pour tout $x\in[Y,Y^2]$. C'est la forme de `VWinAt` (E89).

**La partie plus : six comptes.** `Core.of_four_alt` : `LemmaK`, `CountI`, `CountII`, `CountIII`, `CountV` (et `CountZ`, `ThmBab`, `ThmBcFree`, fournis dans le terme) ⟹ `VWin`. La partie plus est décomposée selon les caractères de Dirichlet $\psi$ de conducteur divisant $N=\operatorname{ppcm}(2^{ex+2},N_\chi)\,q\,d$, à valeurs dans un anneau de valuation discrète $\mathcal O$ fini sur $\mathbb Z_l$, triviaux sur le sous-groupe de l'hôte et de parité $\psi(-1)=(-1)^e$ (`Host.X`). `Vlen` est la longueur sur $\mathcal O$ d'un groupe de Selmer `ShaU` sur $\mathbb Q$ du module $(\mathcal O\otimes\mathbb Q/\mathbb Z)(\psi^{-1}\chi_{\rm cyc}^{-e})$. `CountShape P` : sous le cas $P$, `Vlen` est finie et $\texttt{Vn}\cdot\log l\le(l\,N\,e)^C$, avec $C$ ne dépendant que de $\chi$. Soit `Bchi` l'ensemble fini $\{3\}\cup\{$premiers impairs divisant $\operatorname{ord}(\chi)\,N_\chi\,p_K\,h^*\,p_1\}$.

| Cas | Condition sur $(l,e,\psi)$ | Producteur | Ingrédient |
|---|---|---|---|
| I | $l\notin$ `Bchi`, $(l-1)\nmid2e$ ; forme sommée sur $l$ et $\psi$, $\le(Nt)^C$ | `count_i_of_printed_bound_k_kato_automorphy` | `KatoTwoW` : annulation du Selmer de Bloch–Kato pour une forme nouvelle de poids $2e+1$ ; automorphie à coefficients non ramifiés |
| II | $e\ge2$, ordre de `chiP l ψ` pair, et ($l\in$ `Bchi` ou $(l-1)\mid2e$) | `countII_and_countIII_of_printsH_of_sp4In` | `SymplecticFourImageDense` : automorphie en rang 4 (`IsAut4Alt`) |
| III | $l\notin$ `Bchi`, $(l-1)\mid2e$, $\psi\ne1$ d'ordre impair | idem | idem |
| V | $l\in$ `Bchi`, $e=1$ | `count_v_of_printed_bound_k_reduced_unitary_lift` | `ThmS6Core_s` : anneau de déformation fini et automorphie de ses points, pour $U(3)$ |
| Z | $l\notin$ `Bchi`, $(l-1)\mid2e$, $\psi=1$ | `countZ propZ` | le groupe est nul (`zOne`, `zQuad`) ; $C=0$ |
| IV | $l\in$ `Bchi`, $e\ge2$, ordre impair | n'entre pas dans `of_four_alt` | traité par les couches cyclotomiques (`BbAt`, `ThmBab`) |

**Les autres ingrédients.**
- `LemmaK CK` : pour $L$ totalement complexe contenant $\mu_l$ (ou $\mu_4$), et $e\ge1$, $H^2(G_S,\mathbb Z_l(e+1))$ est fini et $\log|H^2|\le(2D_L)^{(2en)^{C_K}}$. Producteur : `lemmaK_litN_alt`.
- `ThmBab` $\Leftarrow$ `thmBab_of_lemmaK` : dualité de Poitou–Tate, finitude et dualité locales, `LemmaK`, et **Ferrero–Washington** (`ferreroWashington`, théorème sans hypothèse : pour $K$ abélien, le $l$-rang des groupes de classes est borné le long de la tour cyclotomique). `BbAt` borne `VVat l` sur une couche de degré $l^j$.
- `ThmBcFree` $\Leftarrow$ `thmBcFree_of (ML.iv …)` avec `Odd.stickBound` (Stickelberger, d'après le nom ⟦I⟧) : `PsiBound` majore la longueur de la $\psi$-partie par la valuation d'un élément `alN (e+1) χ`.

**Les entrées.** Tout vient de `LiteratureRankNHypothesis` (quatre records : 18 énoncés locaux, 15 automorphes, 12 de cohomologie galoisienne, 11 de multiplication complexe) et de `DescWeak` (descente aux groupes unitaires, rangs 2 à 4 ; théorème `descWeak`). Parmi les 15 automorphes : `bc` $=$ `BaseChangeIsobaricN` (théorème `baseChangeN`) et `gal` $=$ `RowT`, la ligne galoisienne. `OpenImageCondition` est un record à **un seul champ**, de type `RowT` : c'est par lui que `galoisLocalGlobalStrong_recParameter` entre. `vwin_of_row` n'a donc qu'un paramètre, la ligne galoisienne ; tout le reste y est déchargé par des théorèmes nommés.

Limites : aucun terme de producteur de compte n'est lu ; `NS`, `Base.ShaU`, `shaFam`, `plusLen`, `chiP`, `alN`, `LayerLe`, `U3.Dat`, `Raw` non dépliés ; le passage de la décomposition par caractères à Ш du corps $E$ (`thmHV_of_counts`) non lu ; que les cas I à V et Z recouvrent tous les triplets n'est pas vérifié ; l'usage réel de l'argument `O` dans les théorèmes `…_of_open O` non contrôlé.

~~~sh
python3 -IB tools/show.py export/out_sol Formalism.GaloisCohomology.Sha Formalism.GaloisCohomology.shaLen Formalism.GaloisCohomology.qzTw ReciprocityTheory.Gal.Sha1 ReciprocityTheory.Gal.locFam ReciprocityTheory.Gal.GS --value | python3 -IB tools/squash.py
python3 -IB tools/fiche.py export/out_sol Formalism.GaloisCohomology.LData ; python3 -IB tools/fiche.py export/out_sol UpperTheory.LiteratureTheorems.OpenImageCondition ; python3 -IB tools/fiche.py export/out_sol UpperTheory.V.HV.Host
python3 -IB tools/show.py export/out_sol UpperTheory.One.Join.automorphic_window_of_inputs UpperTheory.One.Join.v_window_of_depth_zero_residual_bc_cm UpperTheory.V.HV.DescentVanishingReductions.vwin_of_hypotheses_H_E_alt UpperTheory.V.HV.DescentVanishingReductions.published_hypotheses_from_patching_alt UpperTheory.V.HV.Core.of_four_alt UpperTheory.V.HV.vwin_of_counts UpperTheory.V.HV.jointWin_of_counts --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol UpperTheory.V.HV.CountShape UpperTheory.V.HV.CountI UpperTheory.V.HV.Host.CaseI UpperTheory.V.HV.Host.CaseII UpperTheory.V.HV.Host.CaseIII UpperTheory.V.HV.Host.CaseIV UpperTheory.V.HV.Host.CaseV UpperTheory.V.HV.Host.CaseZ UpperTheory.V.Bchi UpperTheory.V.HV.Vlen UpperTheory.V.Chr.VS --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol UpperTheory.V.JointWin UpperTheory.V.ThmHV UpperTheory.V.HVAt UpperTheory.V.VVminusLe UpperTheory.V.minusBound UpperTheory.V.ShaMinus UpperTheory.V.BaAt UpperTheory.V.BbAt UpperTheory.V.LemmaK UpperTheory.V.kBound UpperTheory.V.ThmBcFree UpperTheory.V.Published.FerreroWashington --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol UpperTheory.V.Z.Kato.WeilSphericalRecords.KatoTwoW UpperTheory.V.Aut.SymplecticFourImageDense UpperTheory.V.Aut.ThmS6Core_s UpperTheory.V.Pr.GdEndAlt UpperTheory.V.Z.Desc.DescWeak --value | python3 -IB tools/squash.py
~~~

## E97. Les douze « énoncés ouverts » sur les fibrés : contenu et producteurs (original ; définitions et terme lus)

21 décembre 2026. Suite de E93, qui montrait que neuf champs de `HypsAlt` sortent de `OpenParameterStatements`. Lus : la fiche du record (12 champs) ; `LinkedAt`, `Lg1`, `Row`, `AtAll`, `Ind.EvW`, `Ind.EvWC`, `LkT` ; la fiche de `BundleCondition` (7 champs) ; les douze conditions de ligne et, un niveau plus bas, `PrimitivityBundleCondition`, `LambdaPrimeBundleCondition`, `DivisorBundleCondition`, `DecompositionPointBundle`, `SelectionJumpBundleCondition`, `HasCompatibility`, `GoodFTAll`, `goodRow`, `RowsHoldKap3`, `RowsHoldLam3`, `DcPtG`, `MIstar2`, `TypesSep3`, `DefiniteSideCondition` ; le terme de `open_orbit_of_unramified_exponents_alt` ; la fiche de `UnitaryGroupThirdPlaceHypotheses` (60 champs).

**La forme commune.** Un « fibré » en un point de la famille est un `BundleCondition D O c` : le record de réciprocité `R`, les liens spectraux `S`, la famille côté lignes `P`, un couple d'entiers $(\Delta,h_0)$ avec $\eta_{\rm sz}=m\,h_0$, les colonnes de carré intégrable `C`, et la réalisation réelle `B`, à l'échelle `zsc` de E94. Chaque énoncé ouvert est `LinkedAt p r`, soit : il existe une condition de base $R$ assez large (`Lg1`) et un ensemble exceptionnel $E$ (`Row`) tels que, pour toute sélection de fibrés compatible, la propriété vaut

- en **tout** point de toute famille de la classe (`AtAll`), ou
- pour $x$ assez grand, au sens fermé de `Closed` (`EvW`), ou
- pour $x$ assez grand et toute constante $C\ge C_0$ (`EvWC`).

**Les douze.**

| Champ | Portée | Propriété du fibré | Producteur | Dépend de |
|---|---|---|---|---|
| `hPA` | tout point | `PrimRows3` et séparation des types `TypesSep3` | `linkedAt_hPA_prmR` | `hL` seul |
| `hDcPtG` | tout point | `DcPtG` : les points de la décomposition sont les colonnes de périodes `perCol` | `linkedAt_hDcPtG_prmR` | `hL` seul |
| `tie` | tout point | une comparaison `Comparison₂` existe | `linkedAt_tie_of_nonempty_extensionWithLaw` | 7 énoncés publiés |
| `selJ` | tout point | une jonction `IndefiniteRealisationJoin R S Q` existe | `entries_combined_real_alt` | 7 publiés ; `hPA`, `hDcPtG`, `tie` |
| `mi` | $x$ grand | `MIstar2` : il existe $d$ avec `MIUnit2`, `MIid`, `AuNZ` | `main_theorem_published_inputs_third_alt_alt` | 14 publiés, dont Siegel–Weil, la méthode de doublement, l'approximation forte |
| `hDivG` | tout point | `DivRows3G` | `bk_law_entries_alt` | 7 publiés ; `mi` ; la loi `BkLaw` du témoin |
| `hLamP` | tout point | `RowsHoldLam3` : les composantes isotypiques engendrent l'image de `Wp`, et $\lambda'$ égale le `lam` des données en $v_0$ | `real_group_inputs_combined_alt_alt` | 12 publiés (Harish-Chandra, Dixmier–Malliavin, Flath, Zelevinsky…) |
| `kap` | $x$ grand | `RowsHoldKap3` : $\kappa_R(e)=\kappa(\text{place de }e)$ pour tout plongement | `harish_chandra_inputs_combined_alt_alt` | 13 publiés ; `hLamP` |
| `good` | $x$ grand | `GoodFTAll` : `IsGood` pour les étiquettes et les caractères aux deux premiers générateurs | `linked_bundles_good_of_local_langlands_alt_alt` | Green, Zelevinsky, `hL` |
| `lab` | tout point | il existe un cadre de Hida avec `AutTie`, `RowDictTie`, `LabTie` | `good_ft_entries_alt_alt` | Green, Zelevinsky ; `good` |
| `geo` | tout point | il existe $t$ avec `IotaPointSummands`, `ClassSumPin`, `CompatibilityConditions`, `BigOn.More` | `linkedAt_geometricWeakTies_of_tie` | `rayClassFieldSt` ; `hDivG`, `tie` |
| `df` | $x$ grand, $C\ge C_0$ | `DefiniteSideCondition` | `weil_unitary_entries'` | 4 publiés |

**Lecture.**
- Les douze ne dépendent que du record $P$ (60 énoncés, presque tous `Published.…`) et de `hL : RecTExists`. Ni le covolume, ni les intégrales thêta, ni la relation de norme n'y entrent : ces trois entrées n'atteignent `HypsAlt` que par `rRows` et `nRest` (E93).
- `DefiniteSideCondition` est une **implication** : sous `Ok3`, `TypesSep3`, les conditions de covolume `CovolumeOntoIsometryConditions`, `PassIn3`, les faits numériques `NumFacts` et un lien `DivTied3`, elle donne `RowsU` pour chaque mot $u$. La ligne `df` fournit donc la forme ; ses prémisses de covolume sont déchargées dans `rRows` par `hl3` et `hfun` (E93). C'est là que se fait l'« existence simultanée ».
- Deux lignes n'ont besoin de rien d'autre que `hL` : la primitivité et les points de décomposition ; vraisemblablement vrais par construction des fibrés (`parametersOfExtension`) ⟦I⟧.

Limites : `RowE`, `IsSel`, `LargeBaseCondition`, `Ind.Ev`, `W3`, `Closed` non dépliés ; `PrimRows3` et `DivRows3G` sont des inductifs non lus ; `RowsHoldLam3` lu aux deux tiers ; aucun terme de producteur n'est lu ; l'interprétation des noms (`Comparison₂`, cadre de Hida, jonction) est ⟦I⟧.

~~~sh
python3 -IB tools/fiche.py export/out_sol GlobalTheory.Fc.S0.OpenParameterStatements ; python3 -IB tools/fiche.py export/out_sol GlobalTheory.Fc.BundleCondition ; python3 -IB tools/fiche.py export/out_sol GlobalTheory.Fc.S0.UnitaryGroupThirdPlaceHypotheses
python3 -IB tools/show.py export/out_sol GlobalTheory.Fc.RL.LinkedAt GlobalTheory.Fc.Lg1 GlobalTheory.Fc.Row GlobalTheory.Fc.AtAll GlobalTheory.Fc.Ind.EvW GlobalTheory.Fc.Ind.EvWC --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol GlobalTheory.Fc.R1.SlotPrimitivityCondition GlobalTheory.Fc.R1.SlotLambdaPrimeCondition GlobalTheory.Fc.R1.SlotDivisorCondition GlobalTheory.Fc.R1.SlotDecompositionPointCondition GlobalTheory.Fc.R1.SlotSelectionJumpCondition GlobalTheory.Fc.RL.Row_tie_alt GlobalTheory.Fc.RL.RowLabelCondition GlobalTheory.Fc.RL.RowGoodnessCondition "GlobalTheory.Fc.S0.GeometricWeakCompatibility'" GlobalTheory.Fc.RL.RowMultiplicityCondition GlobalTheory.Fc.RL.RowKappaCondition GlobalTheory.Fc.RL.RowDefectCondition --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol Formalism.L2.Rows.RowsHoldLam3 GlobalTheory.Cp.DcPtG Formalism.L2.Rows.RowsHoldKap3 Formalism.BasicNotions.GoodFTAll Formalism.IndefR.Cx.CxData.MIstar2 GlobalTheory.Fc.DefiniteSideCondition --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol GlobalTheory.Fc.S0.Open0ProofU.open_orbit_of_unramified_exponents_alt --value | python3 -IB tools/squash.py
~~~

## E98. Trois trous de lecture : le raccord des défauts, les développements d'un étage au suivant, le dictionnaire (original ; définitions lues)

21 décembre 2026. Ferme les trous 14, 5 et 1 de `preuve-modulo-certifies.md`. Lus : la fiche de `DIV.NumTie` (3 champs), `DefFam.etaJ`, `BlockDat.etaU`, `TieTwRec`, les énoncés de `sum_le_etaSum_num`, `inEta_num`, `numTie_of_read` ; `FormalGroupSystem.ArchimedeanSignatureMatching`, `ExpansionEquality`, `ExpansionDecomposition` ; les fiches de `DivData` (10 champs), `HLat` (11), `MemberForms` (59), `Member` (3), `G.Levels` (3), `G.Level`, `D7` (141 champs, noms et types) ; `sFrame`, `HLat.mu`, `HLat.muMax`.

**1. Le raccord des défauts (trou 14 ; réserve (iii) de E29).** `NumTie D A S0 tup` est un record de trois égalités entre les nombres du registre `Rows.Data` et ceux des réseaux, pour tout étage $i$, tout type $t$ et toute place $w$ (transportée par `plEq`) :

- `Ij (tup t) (i+1) w = IndefData.Iw S0 i t w` ;
- `jw (tup t) (i+1) w = DivisionValues.jw (HT i t) w (Tl i t)` : l'indice local du registre est celui du réseau projeté de E95 ;
- `etaJ (i+1) w = DefFam.etaJ … i (μ w) w` si $w$ est une place tordue, $0$ sinon, où `DefFam.etaJ` est `BlockDat.etaU`, la version rationnelle (`lenUW`) de la longueur `etaW` de E95.

Conséquence certifiée, `sum_le_etaSum_num` : sous `NumTie` et `TieTwRec` (les places tordues sont dans le support et de type $\ne\mu_0$), $\sum_{y\in Tw}\ell_y\cdot\texttt{etaJW}(i,\mu_y,y)\le\texttt{etaSum}(i+1)$. C'est le pont entre la borne du défaut total (`etaSum_le`, E28) et l'hypothèse $E_2$ de l'inégalité des diviseurs ; `inEta_num` en tire `InEta` avec la borne `divSize L Ce`. Producteur : `Mem.ReadIndexNumerics.numTie_of_read`, à partir de la lecture `R3.Read` du registre sur la réalisation.

**2. `ArchimedeanSignatureMatching` (trou 5).** Le nom est trompeur, comme `MinkowskiCounting` (E25). C'est la conjonction de deux conditions sur le système local `Sys p` et son pendant `Pend` :

- pour $j+1<m$, `ExpansionEquality j` : il existe une unité $c_K$ de l'anneau `Oc` telle que, pour toute forme rationnelle $F\in$ `FQ j`, toute composante $c'$ du niveau $j+1$ et tout uplet de réseaux $L'$,
$$(K_jF)(c',L')=c_K\sum_{\Lambda\in\mathrm{Rep}_j}\frac1{|\mathrm{stab}(\Lambda)|}\ \ker\nolimits_j\big(\Lambda;(c',L')\big)\,F(\Lambda).$$
  Le relèvement est donc donné par son noyau, somme sur les représentants des classes pondérée par les inverses des stabilisateurs, à une unité près.
- pour $j+1=m$, `ExpansionDecomposition j` : la même formule, les représentants étant indexés par un produit `Cl × Yb` avec des poids $wt$ tels que $v_p(wt)\le$ `dG j` ; et une compatibilité aux opérateurs de Hecke : sommer le noyau sur les arêtes de type $i$ issues du réseau source en la place $v$ revient à appliquer le noyau à `Tm v i j F`.

Chez [Ad], je n'ai pas d'hypothèse numérotée à lui apparier dans nos notes : c'est la description du relèvement par un noyau, que [Ad] prend comme définition ⟦I⟧, et, au dernier étage, la relation de transport des opérateurs de Hecke.

**3. Le dictionnaire (trou 1).**

| Notation | Objet de l'export | Contenu |
|---|---|---|
| réseau hermitien | `HLat K` | espace $V$, base $b$, métrique $X_v$ en chaque place infinie, réseau $L\subseteq V$ ; pentes `mu`, `muMax` (`HN.muDef`) |
| corps des coefficients | `Rows.Data.LL` | corps de nombres totalement complexe, galoisien sur $\mathbb Q$, muni d'une involution qui est la conjugaison dans `embLL` ; `embE` y plonge le corps hôte $E$ |
| places | `Rows.Places.Pl`, `plEq` | en bijection avec les idéaux premiers de l'anneau des entiers de `LL` |
| mots $u\in\mathcal W$ | `Rows.Data.Word` | type fini abstrait ; mot de base `u₀` ; à chaque mot des paramètres de Harish-Chandra `hcW u`, égaux à ceux de la base en $v$, $b$, $e$ et aux deux coordonnées extrêmes |
| membre du mot $u$ | `D7.mem u : Member` | la chaîne de colonnes `C`, les colonnes en $T$ (`A`), l'application de périodes `P` ; `T_level` : $T_u$ est un premier de niveau |
| cible $R$, sources $N_u$, $B_u$, $h_u$ | `D7.div : DivData` | `RR`, `Nu u` (des `HLat`), `Bk u : V(N_u)→V(R)^*`, `h u` ; `HH` avec $s_{\rm frame}+\mu_{\max}(R)\le HH$, où $s_{\rm frame}=\sum_ud_u(\mu(N_u)-h_u)/\sum_ud_u$ |
| base $M_u$, étages | `D7.fm u : MemberForms` | `lat i` : réseau hermitien de l'étage $i$, plongé par `emb i` dans les fonctions sur les classes, d'image engendrant `Fi i` ; norme $=$ somme sur les classes pondérée par `wt` |
| lien $N_u\leftrightarrow M_u$ | `nuIn u` | injection de $V(N_u)$ dans $V(\texttt{lat }0)$, d'image `ramSub` |
| classes | `ColumnChain.cls C i`, `clsLat`, `stab` | classes de réseaux de l'étage $i$, leur réseau dans $E^N$, leur stabilisateur |
| types | `Rows.Data.Tup`, `mu0`, `muAt w` | uplets locaux ; type de base et type en une place tordue |
| étiquettes | `Rows.Data.FT` | indices σ des composantes isotypiques |
| niveaux | `G.Levels`, `G.Level` | pour chaque étage, un ensemble fini de composantes ; pour chacune, un groupe Γ agissant en chaque place par $GL_{m+1}$ et un caractère $\chi:\Gamma\to\mathcal O^\times$ |

Limites : le lien entre les **réseaux** de `Nu u` et de `lat 0` n'est pas dans ces champs (seuls les espaces sont comparés par `nuIn`) ; `Member`, `ColumnChain`, `ColumnsAtT`, `PeriodMap` ne sont pas dépliés ; `D7` lu en noms et types, sans les champs 85 à 141 en détail ; `lenUW` non déplié ; l'appariement de la condition 2 à [Ad] n'est pas fait sur son texte.

~~~sh
python3 -IB tools/fiche.py export/out_sol Formalism.L2.DIV.NumTie
python3 -IB tools/show.py export/out_sol Formalism.L2.DIV.sum_le_etaSum_num Formalism.L2.DIV.inEta_num GlobalTheory.Mem.ReadIndexNumerics.numTie_of_read
python3 -IB tools/show.py export/out_sol Formalism.L2.DIV.DefFam.etaJ Formalism.L2.DIV.BlockDat.etaU Formalism.L2.DIV.TieTwRec Formalism.MainNotions.FormalGroupSystem.ArchimedeanSignatureMatching Formalism.MainNotions.FormalGroupSystem.ExpansionEquality Formalism.MainNotions.FormalGroupSystem.ExpansionDecomposition --value | python3 -IB tools/squash.py
python3 -IB tools/fiche.py export/out_sol Formalism.BasicNotions.DivData
python3 -IB tools/fiche.py export/out_sol Formalism.BasicNotions.HLat
python3 -IB tools/fiche.py export/out_sol Formalism.BasicNotions.MemberForms
python3 -IB tools/fiche.py export/out_sol Formalism.BasicNotions.D7
python3 -IB tools/fiche.py export/out_sol Formalism.MainNotions.G.Levels
~~~

## E99. L'assemblage de `rRows` : neuf bornes par point et la condition du côté défini (original ; énoncés et définitions lus)

21 décembre 2026. Suite de E93 et E97 ; règle le reste du trou 9 (producteur de `ON`). Lus : le passage du terme de `allRows_of_open0_alt` qui construit `rRows` ; l'énoncé et le début du terme de `row_rRows_stage0_alt` ; l'énoncé de `row_rRows_of_parts_alt` ; `SlotDefiniteRowsCondition`, `SelectionDefiniteRows`, `DefiniteSideType` ; la fiche de `Cp.IndefiniteRealisationConstantBounds` (9 champs) ; `IndefData.FUN`, `ON`, `L6`, `Untwisted`, `muMaxRR` ; `Ind.SmallPointSummands`, `summandL3Bound`, `summandNormBound`, `summandL6Bound`, `summandFunctionalBound`, `DivisorPointSummands` ; `CxData.W1`, `PassIn3` ; `BigOn.SurjectiveOntoX`, `BigTop.LambdaLowerBound₂` ; la fiche de `Cp.DivRows3G` (début).

**Ce que dit `rRows`.** `SelectionDefiniteRows DR` : pour toute famille de la classe, il existe $C\ge0$ tel que, pour $x$ assez grand le long de la sélection, en chaque point,

`IndefiniteRealisationConstantBounds Q C CH (DIVinN Fm) (LeafUniqueMap …)` $\wedge$ `DR … C CH`.

Le premier facteur est un record de neuf champs sur la réalisation $Q$ du fibré, à l'échelle $(C,C_H)$ :

| Champ | Contenu | Source dans `row_rRows_stage0_alt` |
|---|---|---|
| `covol` | `L3` : $c(X_{W_j},M_j)/D\le l_3(j)$ (E94) | `hL3`, donc `CovolumeBoundOfX` |
| `fun0` | sous `DIVinN` : `FUN`, soit $\mu_{\max}(R)\le h_h-\operatorname{meanLog}\kappa$, avec $h_h=x^{C_H}b$ | `hFun`, donc les intégrales thêta et l'appariement local (E93) |
| `onto` | sous `DIVinN` : `ON` (ci-dessous) | `SurjectiveOntoX` et `geo` (`BigOn.More`) |
| `lamLow` | sous l'unicité des feuilles : `L6`, soit $l_6(j)\le\log\lambda_j(\mu_0,p,v)$ pour tout $j,p,v$ | `LambdaLowerBound₂` |
| `w1` | toute place où un indice, un `jw` ou un $F_0$ est non nul est une place tordue | `geo`, `hPA`, `hDivG` (non suivi en détail) |
| `seeIso`, `pass` | `SEEIso` ; `PassIn3` | idem |
| `miStar` | `MIstar2` | `mi` (E97) |
| `kap` | `RowsHoldKap3` | `kap` (E97) |

Le second facteur, `DR` $=$ `DefiniteSideCondition`, vient de `df` (E97). `row_rRows_of_parts_alt` fait la conjonction : cinq bornes « par sommande » (`SmallPointSummands`, `L3`, `ON`, `L6`, `FUN`), puis `MIstar2`, `RowsHoldKap3` et `DR`.

**Correction de E93 et E97.** J'y appelais `hfun` « la ligne fonctionnelle » sans en connaître le contenu. `FUN` est une **majoration de la pente maximale de la cible** : `muMaxRR S` est `HN.muMaxDef` du réseau `RR` pour la métrique `XE`. Les intégrales thêta et l'appariement local servent donc, dans `HypsAlt`, à borner $\mu_{\max}(R)$ : c'est l'ingrédient de la hauteur $HH$ (`DivData.HH_ge` : $s_{\rm frame}+\mu_{\max}(R)\le HH$, E98).

**`ON` et son producteur (reste du trou 9).** `ON S N` est la conjonction de :

- en chaque place tordue $w$ : $\sum_j\big(I_w(j)+I_{\bar w}(j)\big)\le D\cdot\big(\sum_j(2\,\mathrm{ram}_w F_0(w,j)+\mathrm{ram}_w\,\mathrm{err}_0(w,j))+\mathrm{ram}_w\cdot2/\ell_w^2\big)$ ;
- $\mathrm{err}_0\ge0$ ;
- pour chaque $j$ : $\sum_{w\in Tw}\ell_w\,\mathrm{ram}_w\big(\mathrm{err}_0(w,j)+J_0(\mu_w,w,j)\big)\le E_1(j)$.

Ce sont les hypothèses « indices aux places tordues » et $E_1$ de l'inégalité des diviseurs (B.15). Producteur : `SurjectiveOntoX`, de la forme « pour toute famille de `FamHyp`, sous `DIVinN`, il existe $C_0$ tel que, pour $x$ grand, en tout point vérifiant `BigOn.More` et pour tout $C\ge C_0$, `ON` vaut ». Il est fourni à l'étage 2 par `ontoX_and_lamLow_of_unitaryGroupHypotheses' P`, à partir du seul record $P$ (E93), avec `LambdaLowerBound₂`. `Untwisted` complète : hors des places tordues, $A_w(j)=0$ et $F_0(w,j)=0$.

**`DivRows3G`.** Ses premiers champs : `sharpRR`, `baseRR` (le réseau cible abstrait du côté lignes est celui des données, `HLatTie`), `divisionRows_rationalLift`, `thTheta`, `num : NumTieG` (le raccord de E98), `colsBk`. Le raccord des défauts entre donc dans `rRows` par l'énoncé ouvert `hDivG`.

**Bilan.** L'« existence simultanée » se lit ainsi : en un même point de la famille et pour une même constante $C$, valent à la fois les bornes de covolume, de pente maximale de la cible, d'indices tordus, de minoration des λ, et les lignes du côté défini ; chacune vient d'une entrée distincte, et la conjonction est faite par `Row.and` sur un même ensemble exceptionnel.

Limites : le terme de `row_rRows_stage0_alt` (25 559 caractères) n'est lu qu'au début, et la production de `w1`, `seeIso`, `pass` n'est pas suivie ; `row_rRows_of_parts_alt` lu en énoncé ; le terme de `ontoX_and_lamLow_of_unitaryGroupHypotheses'` non lu ; `LeafUniqueMap`, `CxPassIn3`, `SEEIso`, `BigOn.More`, `Cp.D3` non dépliés ; `DivRows3G` lu sur six champs.

~~~sh
python3 -IB tools/show.py export/out_sol GlobalTheory.Fc.StageZeroRow.row_rRows_stage0_alt GlobalTheory.Fc.row_rRows_of_parts_alt GlobalTheory.Fc.R1.SlotDefiniteRowsCondition GlobalTheory.Fc.R1.SelectionDefiniteRows --value | python3 -IB tools/squash.py
python3 -IB tools/fiche.py export/out_sol GlobalTheory.Cp.IndefiniteRealisationConstantBounds
python3 -IB tools/fiche.py export/out_sol GlobalTheory.Cp.DivRows3G
python3 -IB tools/show.py export/out_sol Formalism.L2.Indef.IndefData.FUN Formalism.L2.Indef.IndefData.ON Formalism.L2.Indef.IndefData.L6 Formalism.L2.Indef.IndefData.Untwisted Formalism.L2.Indef.IndefData.muMaxRR GlobalTheory.BigOn.SurjectiveOntoX GlobalTheory.BigTop.LambdaLowerBound₂ --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol GlobalTheory.Fc.Ind.SmallPointSummands GlobalTheory.Fc.Ind.summandNormBound GlobalTheory.Fc.Ind.summandFunctionalBound Formalism.IndefR.Cx.CxData.W1 --value | python3 -IB tools/squash.py
~~~

## E100. Borne de Ш, partie plus : le recouvrement des cas est certifié (original ; énoncés lus)

21 décembre 2026. Lève deux limites de E96. Lus : le terme de `thmHV_of_counts` et de `pointHV_of_counts` ; les énoncés de `HV.cases`, `sumIn`, `sumOut`, `point`, `thmHV`, `countIV`, `countVs` ; les définitions `PointHV`, `SumIn`, `SumOut`, `CountVs`, `ShaPlus`, `Host.H`.

**Le recouvrement.** `HV.cases` : pour un hôte $h$, $t$ avec `Big h t`, un caractère $\psi$ de l'hôte, $l$ premier impair et $0<e<t$ :

- si $l\notin$ `Bchi` : $l\nmid\operatorname{ord}\psi$, quatre identités sur les parties de $\psi$ (`comp`, `th0`, `kap`, `chiP`), et **`CaseI` ou `CaseZ` ou `CaseII` ou `CaseIII`** ;
- si $l\in$ `Bchi` : **`CaseII` ou `CaseIV` ou `CaseV`**.

Les six cas de E96 recouvrent donc tous les triplets : c'est un théorème de l'export, non une lecture.

**L'assemblage.** `pointHV_of_counts` $=$ `point (sumIn h2 h5 (countVs …) countIV) (sumOut h1 hZ h2 h3)`.

- `SumOut` (premiers hors de `Bchi`) : pour le corps $E$ de la page et tout ensemble fini $S$ de premiers impairs hors de `Bchi`, la partie plus de Ш sommée sur $S$ est $\le(Nt)^C$. Vient des comptes I, Z, II, III.
- `SumIn` (un premier $l\in$ `Bchi`) : sous la borne de couche `LayerLe χ l j t B`, la partie plus en $l$ est $\le(Nt)^C+C\,B$. Vient des comptes II, V, `CountVs` et `CountIV`.
- `CountIV` est un **théorème sans hypothèse** (`countIV`) : sa prémisse `LayerLe` est dans son énoncé. `CountVs` est le complément de `CountV` dans le cas V ($2^{c_2(\psi)}<R_1$), tiré de `LemmaK` et de Poitou–Tate. Le cas V est donc couvert des deux côtés.
- `PointHV` : la conjonction, avec deux premiers auxiliaires $r_1,r_2$ que $q$ et $d$ doivent dépasser ; `thmHV` en tire `ThmHV` sur les fenêtres.

`SumOut` et `SumIn` portent sur Ш$^+$ du corps $E$ (`PlusLe ld S t`), les comptes sur les caractères : le passage de l'un à l'autre est dans les preuves de `sumOut` et `sumIn`. `ShaPlus` $=$ Ш $\cap$ espace propre $(-1)^e$ de la conjugaison, complémentaire de `ShaMinus` (E96). `Host.H` : le sous-groupe de $(\mathbb Z/N)^\times$ des $a\equiv\pm1\ (2^{ex+2})$, dans le noyau de χ, carrés modulo $q$ et modulo $d$ ; c'est le sous-groupe de `IsChiField` (E92).

Limites : les preuves de `sumIn` (148 831 lignes dominées) et `sumOut` non lues ; `PlusLe`, `LayerLe` non dépliés.

~~~sh
python3 -IB tools/show.py export/out_sol UpperTheory.V.HV.thmHV_of_counts UpperTheory.V.HV.pointHV_of_counts --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol UpperTheory.V.HV.cases UpperTheory.V.HV.sumIn UpperTheory.V.HV.sumOut UpperTheory.V.HV.point UpperTheory.V.HV.countIV UpperTheory.V.HV.countVs
python3 -IB tools/show.py export/out_sol UpperTheory.V.HV.PointHV UpperTheory.V.HV.SumIn UpperTheory.V.HV.SumOut UpperTheory.V.HV.CountVs UpperTheory.V.ShaPlus UpperTheory.V.HV.Host.H --value | python3 -IB tools/squash.py
python3 -IB tools/revindex.py export/out_sol refs UpperTheory.V.HV.Host.CaseZ UpperTheory.V.HV.CountIV
~~~

## E101. Les six hypothèses de la pente de la source ; le record des bornes de hauteur (original ; définitions lues)

21 décembre 2026. Ferme le trou 20 et réduit le trou 24 de `preuve-modulo-certifies.md`. Lus : l'énoncé de `Places.placesF_min'` ; `LevelTFamily`, `adm26`, `TuSize`, `TuGe`, `NuCommensF`, `NuCommens`, `J.MuRank`, `LinkMu`, `NprimeMuR`, `Lnk.PlacesF` ; la fiche de `DIV.HtNums` (50 champs).

**1. D'où viennent (N1) à (N6) (trou 20).** `placesF_min' : LevelTFamily → NuCommensF → TuSize → MuRank → LinkG → LinkMu → PlacesF`, chacune « pour $x$ assez grand, en tout point de la famille ». Contenu, par mot $u$, avec $T=T_u$ :

| Hypothèse | Contenu | Fournit |
|---|---|---|
| `LevelTFamily` (`adm26 L C`), 1 | $d_u=\big(1-\frac1{T-1}\big)^f\,d^S_u$ | $1-\delta$, donc $\delta\le\frac{2f}T$ dans (N5) |
| `adm26`, 2 | $\mu(\texttt{MuH})=\mu(M_u)-\frac{f\log(T-1)}{T-2}$ | la pente $\mu'$ de (N5) |
| `adm26`, 3 | $\mu_{\max}(\texttt{MuH})\le\mu_{\max}(M_u)$ | (N6), seconde moitié |
| `adm26`, 4 | aux places au-dessus de $T$ : `LocLe w 0 NuLat MramL` | (N3), $\tau_w=0$ |
| `adm26`, 5 | $\sum_{w\mid T}\texttt{sz}(\texttt{lenMN})/d_u\le C\,n_T\,m\big(\frac ak+b'\big)\log T$ | (N3), la borne $P_T$ |
| `TuSize` | $T_u\ge b^{m/2}$ et $\log T_u\le C_{Tu}\,m\,L$ | (N5) : $\frac{4f}Tb^2$ petit |
| `NuCommensF` | `NuLat` de type fini, et $c\cdot\texttt{MramL}\subseteq\texttt{NuLat}$ pour un $c\ne0$ | commensurabilité, pour l'identité (N1) |
| `MuRank` | $\operatorname{rg}N_u>0$ | les quotients par $d_u$ |
| `LinkMu` (`NprimeMuR L C`) | $\big\lvert\mu(N_u)-\mu(\texttt{NuH})-\sum_{w\in\rm supp}\texttt{sz}(w,\texttt{sg}_u(w))\big\rvert\le C\,X''$ | (N1) et (N4) : l'identité de la pente, arrondis $\le CX''$ |
| `LinkG` | première clause | (N2) |

Les valeurs explicites de B.7 sont donc celles de l'export : le facteur $(1-\frac1{T-1})^f$, le décalage $\frac{f\log(T-1)}{T-2}$, la borne en $(\frac ak+b')\log T$, l'erreur $CX''$.

**2. Le record `HtNums` (trou 24, partie « bornes de hauteur »).** 26 données et **24 inégalités**, en trois groupes :

- *Hauteurs archimédiennes* (`i1` à `i10`) : la moyenne sur les plongements de `logOmτ` est `logOm` ; `MAIN j s` $\le C_2fm^2N^2(\log g+\log T)+\dots$ ; moyenne de $\log\theta_0\le C_{th}L$ ; $\log h_j,\log h'_j\le C_4fN^2(L+\log T+\log g)$ ; $0\le g_0(j)\le N^2$ ; deux logarithmes $\le c_5\Lambda$, $c_6\Lambda$ ; $\log g\le C_8L$ ; constantes $\ge0$.
- *Place $T$* (`t1` à `t11`) : $h_{Pn}\le-\sum_\tau n_\tau\log T+\sum_\tau(2\log c_\tau+\log\xi_\tau)+e_v$ ; $\log c_\tau\le(N-1)D_1(\tau)\log(2a)$ ; $\log\xi_\tau\le\frac{N(N-1)}2\log(2a)$ ; $n_\tau=\lambda_1(\tau)-D_0(\tau)$ ; $\lambda_1(\tau)=a_T(\tau)-\frac{N-k}2$ sur $TT$, et $\lambda_1(\tau)\ge S-\frac{N-1}2$ hors de $TT$ ; $D_0\le S+m\eta+b_T$ ; $D_1\le3D_0+S+\eta$ ; $b_T\le2b'$ ; $0\le\log T\le C_TmL$ ; $e_v\le C_{ev}fN^2\Lambda$.
- *Constante* (`k1` à `k3`) : $C_h$ domine $2(16+C_T+C_{ev})$, $C_{th}+c_5+2c_6+1+2C_4+2C_eC_8$ et $2(C_2+C_4)(C_T+C_8)$.

Limites : `NuH`, `MuH`, `MramL`, `NuLat`, `LocLe`, `sz`, `lenMN`, `sg` non dépliés ; la preuve de `placesF_min'` non lue, donc la correspondance de la colonne « Fournit » est faite sur la forme des énoncés ; pour le trou 24, le rattachement de (W1), (W2) aux diagrammes et le décompte des erreurs de `divIneq` ne sont pas faits ; `divClausesR_of`, `ColChain`, `CBData` non lus.

~~~sh
python3 -IB tools/show.py export/out_sol "Formalism.L2.GlobalTheoryTheory.Places.placesF_min'"
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.J.MuRank Formalism.MainNotions.LinkMu Formalism.MainNotions.Lnk.NuCommensF Formalism.MainNotions.LocalQuadraticParts.LevelTFamily Formalism.MainNotions.TuSize Formalism.MainNotions.Lnk.PlacesF Formalism.MainNotions.NprimeMuR Formalism.MainNotions.Lnk.NuCommens Formalism.MainNotions.LocalQuadraticParts.adm26 --value | python3 -IB tools/squash.py
python3 -IB tools/fiche.py export/out_sol Formalism.L2.DIV.HtNums
~~~

## E102. Dictionnaire de la pente de la cible ; les instances de `servH_row` et de `MatReal_at` (original ; définitions et énoncés lus)

22 décembre 2026. Ferme les trous 27 et 11 de `preuve-modulo-certifies.md`. Lus : `CxData.data`, la fiche de `DefSide` (12 champs) et de `DefSide.WF` ; `DefFam.side`, `DefSide.abelian₂`, `BlockDat.nV`, `HV`, `Mt`, `dZ`, `Pq`, `XQ`, `part`, `HZ`, `zE`, `partF`, `CSD.Mt`, `goodPartHermitianForm` ; le passage de `RealDat3.toCx3` qui pose `M` ; `FormsL` (11 champs), `Mcoord`, `Mj`, `Mall`, `MK`, `typeP`, `good`, `eOp` ; l'énoncé de `IndefRows.detId` ; le terme de `servH_row` et de `servH_row_of_artin` ; `MatReal_at`, les énoncés de `matRealF_of`, `matSF_of`, `frameRealF_of'`.

**1. Les objets abstraits de B.15 (trou 27).** `DefSide` est fabriqué par `DefFam.side` à partir de deux familles de blocs (`BlockDat`), `R F t` pour la cible et `L F j t` pour chaque relèvement, au niveau $(P,\psi)$.

| Objet de B.15 | Dans l'export | Définition |
|---|---|---|
| espace du type $t$, forme | `nV`, `HV` | la partie « bonne » de niveau des formes (`CSD.BaseDimension`), munie de $\lvert P\rvert^{-1}$ fois la forme coupée (`cutH`) |
| réseau avant projection | `Mt` | `CSD.cutNab` : le réseau `Nab` coupé sur cette partie |
| projection | `Pq` | projection orthogonale (pour `HV`) sur le sous-espace $Z$, `orthPr HV (zE Z)` |
| $Q_t$ | `DefSide.abelian₂` | `matLat Pq Mt` : l'**image** de `Mt` par `Pq` ; métrique `XQ` $=$ `quotFrame Pq HV`, la métrique quotient |
| $T_{j,t}$, $H_{j,t}$ | `Tl`, `HT` | le réseau de E95 pour le bloc `L F j t` ; $H=z_E^*\,H_V\,z_E$ (`HZ`), la **restriction** de la forme à $Z$ |
| parts de $Q_{\mu_0}$, de $T_{j,\mu_0}$ | `Qp`, `Zp` | `BlockDat.part` : image réciproque dans $Z$ de la somme d'espaces propres des opérateurs du bloc (`partF` $=$ `Col.eigSum op (HasRes Sg)`), une part par famille de polynômes `Sg` |
| $M_j$ | `CxData.M` $=$ `FormsL.Mcoord (FW j) …` | voir ci-dessous |

Le champ `HT` n'est donc pas une donnée libre (limite de E95 levée) : c'est la restriction de la forme de la partie bonne. `WF` demande : `HV` à coefficients dans $K_0$ et définie positive en toute place, `Pq` surjective, `XQ` métrique quotient, les trois réseaux de rang plein, et les parts en somme directe égale au tout.

**$M_j$.** `FormsL` est un espace $W_L$ sur $LL$ avec une $K_s$-structure `WK`, des normes ultramétriques `nrm lp y` indexées par les places finies `lp` de $K_s$ et des points `Pt lp`, une représentation ρ d'un groupe fini et un caractère `chi`. Alors

- `MK` $=\{f\in\texttt{WK}:\ \texttt{nrm}\ lp\ y\ f\le1\ \text{pour tous }lp,\ y\}$ : les formes $K_s$-rationnelles **entières en tout point** ;
- `Mall` $=\operatorname{span}_{\mathcal O_{LL}}(\texttt{MK})\cap\texttt{typeP}$, où `typeP` est la partie où le sous-groupe $J_0$ agit par $\chi\cdot\lambda_0$ ;
- `Mj` $=$ `Mall` $\cap$ l'image du projecteur `eOp` $=\sum_g e_C(g)\chi(g)^{-1}\rho(g)$ ;
- `Mcoord` : `Mj` lu dans les coordonnées de la base choisie de $W_j$.

L'identification « probable » de E94 est confirmée : $M_j$ est le réseau des formes arithmétiques du $j$-ième espace, de type et de niveau prescrits.

**`detId`.** Sous `SpecDet`, pour $t=\mu_0$ ou $v=v_0$ : $\texttt{detRatio}(X_Q,X_E,\iota_t)_v=\kappa_v^{D}\prod_j\texttt{detRatio}(X_{T_j},X_{W_j},\theta_{j,t})_v$. C'est l'hypothèse de factorisation (F) de B.15, tirée des parts par le lemme du déterminant spectral (`specDet_rect`, avec `Qpart_decomp`, `Zpart_decomp`, `part_dim`).

**2. `servH_row` (trou 11).** Énoncé : six hypothèses sur la courbe CM (`AlgTAll`, `GenusOneModelExistsLattice`, `CurveDict`, `IntInert`, `AdmAtEnt2`, `CurveEx`), puis un noyau `ker`, la position de la case (`hQ`) et la ligne `StdTie`, donnent `Row Q Lk (ServH ker)`. Les six sont déchargées dans `servH_row_of_artin` à partir d'**un seul** énoncé publié, `Published.GlobalArtinReciprocity`, par `CM2` (`cmGoodModel_of_globalArtinReciprocity`) : les trois premières par `torsionTaylorAlgebraic_latticeExists_of_cm`, les autres par trois lemmes de même source. Le service ne dépend donc d'aucun énoncé de la liste hors la réciprocité d'Artin.

**3. `MatReal_at` (trou 11).** `MatReal_at D sg de eB` : il existe des changements de base inversibles $Y_u$, $Y'$ tels que la matrice de $B_u$ en $v$ soit un bloc de `Ball u` ; `Ball u` $=B^f_u\,V_u$ avec $V_u^*V_u=1$ ; $(1-\delta')$ fois la dimension agrandie est au plus le rang de la cible ; trois tolérances $\eta_0,\eta_1,\sqrt{e_0}\le sg/2$ ; l'excès de dimension des sources est $\le de\cdot$`RsG` ; et `InputSG`. Producteur : `matRealF_of` $\Leftarrow$ `MatSF` $\Leftarrow$ `matSF_of` (`LinkS`, `ChosenProviso`, `LinkIRR`, `MatKF`, `RamShareF`). La partie `boundsMu` du trou est celle de B.15.

Limites : `cutNab`, `cutH`, `goodAt`, `HasRes`, `inV0` non dépliés ; l'instanciation de `CSD` pour la chaîne reste non suivie (limite de E95) ; `InputSG`, `MatKF`, `RamShareF` non dépliés.

~~~sh
python3 -IB tools/fiche.py export/out_sol Formalism.L2.Indef.DefSide
python3 -IB tools/fiche.py export/out_sol Formalism.L2.Indef.DefSide.WF
python3 -IB tools/show.py export/out_sol Formalism.L2.DIV.DefFam.side Formalism.L2.Indef.DefSide.abelian₂ Formalism.L2.DIV.BlockDat.Mt Formalism.L2.DIV.BlockDat.HV Formalism.L2.DIV.BlockDat.Pq Formalism.L2.DIV.BlockDat.XQ Formalism.L2.DIV.BlockDat.part Formalism.L2.DIV.BlockDat.HZ Formalism.L2.DIV.CSD.Mt Formalism.L2.DIV.CSD.goodPartHermitianForm --value | python3 -IB tools/squash.py
python3 -IB tools/fiche.py export/out_sol Formalism.IndefR.Arith.FormsL
python3 -IB tools/show.py export/out_sol Formalism.IndefR.Arith.FormsL.Mcoord Formalism.IndefR.Arith.FormsL.Mj Formalism.IndefR.Arith.FormsL.Mall Formalism.IndefR.Arith.FormsL.MK Formalism.IndefR.Arith.FormsL.typeP Formalism.IndefR.Arith.FormsL.eOp --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol GlobalTheory.Svd.servH_row GlobalTheory.Svd.servH_row_of_artin Formalism.MainNotions.Lnk.MatReal_at --value | python3 -IB tools/squash.py
python3 -IB tools/revindex.py export/out_sol refs Formalism.MainNotions.Lnk.MatReal_at Formalism.MainNotions.Lnk.MatSF
~~~

## E103. Poids et degrés à leur source : (W1), (W2), les deux formules de degré, la ligne H (original ; définitions et énoncés lus)

22 décembre 2026. Ferme le trou 26 et réduit le trou 24. Lus : `RecNums.ofNum` (terme) ; `NumDatum.nuPad`, `nu`, `srcPar`, `uW`, `eQ`, `w`, `logHook`, `apDiag`, `dN`, `eEN`, `LatticeIndexTer.ph`, `hookProd` ; les énoncés de `ofNum._proof_5`, `_proof_26`, `_proof_27` ; `fockDeg`, `nuAbs`, `vNN`, `DV.nuRow`, `Ranks.N`, `DV.KapDef`, `aPlusQ`, `aMinusQ`, `DegreeCountBound`, `errG`, `FockDegTie` ; `DV.hExpl6`, `Compl3` ; les énoncés de `exists_degreeCountBound_of_eps_lt_one_div_52`, `rbCompl3`, `fockDeg_eq`.

**1. (W1), (W2) (trou 24).** Le registre de la chaîne est `RecNums.ofNum`. Il pose, avec $N_j=k+j(t+1)$ :

- $\nu_{j\rho i}=\texttt{srcPar}_i(\rho)+w_j(\rho)-\frac12\big(N_{j-1}+N_j-1-2i\big)$ pour $i<N_{j-1}$, et $0$ au-delà (`nuPad`) ;
- `srcPar` : pour $i<k$ les entrées du mot (`uW` : $u_0$, $u_{k-1}$ aux bords ; $v_{i-1}-\frac12$, moins `Del` si le code du mot le demande, entre les deux) ; pour $i\ge k$, dans le bloc $b=\lfloor(i-k)/(t+1)\rfloor$ à la position $p$ : $-e_b(\rho)+\frac12(t-2p)$ ;
- $w_j(\rho)=e_{j-1}(\rho)$, la coordonnée `e` du paramètre de Harish-Chandra de la place (`eQ`) ;
- $\log H_{j\rho}=\log$ du **produit des équerres** (`hookProd`) du diagramme de Young `apDiag` ;
- $\varphi(y)=y\log y-y$ ;
- $\delta_{j\rho}$ (`dN`) et $e^E_{j\rho}$ (`eEN`) sont **définis** comme les différences des deux membres.

(W1) et (W2) sont donc vrais par définition, avec égalité. Le contenu est dans les deux bornes `sδ` et `sE` : $\lvert\delta_{j\rho}\rvert\le C_0\big(w_j+k(N+S)+m(t+1)\eta+\mathbf 1_T\,k\,b'\big)$ et $e^E_{j\rho}\le C_0\big(w_j+S+N^2+m(t+1)\eta\big)\Lambda$, démontrées dans `ofNum` sous `NumFacts`.

**2. Le degré de ligne (trou 26).** `nuAbs D u j τ` $=\sum_{i<N_{j-1}}$`nuRow`, de même forme que `nu`. En sommant (calcul fait sur ces définitions, non certifié) :
$$n_{uj}(\rho)=\sum_{i<k}\texttt{uW}_i(\rho)+k\,w_j(\rho)+(t+1)\sum_{i<j}\big(w_j-w_i\big)(\rho)-\tfrac12N_{j-1}N_j.$$
La formule de B.14 omettait le troisième terme : $P_j$ ne dépend pas que des rangs, il contient les différences de nœuds, d'où le terme $m(t+1)\eta$ de `sδ`.

**3. Le degré de Fock.** `fockDeg D j` $=\sum_\tau\big(\sum_a\lvert\texttt{kaBig}\rvert+\sum_c\lvert\texttt{kaSmall}\rvert\big)$, deux champs de `Rows.Data`. `KapDef` les fixe : `kaBig` $=a^+$, `kaSmall` $=-a^-$, avec $a^+_{j\tau i}=\texttt{sigPar}_i+e_j-\frac12(n_V-1-2i)-\frac12\big((k+j-1)-(m-j)\big)$ et $a^-_{j\tau c}=b_{j+c}-e_j-\frac12(t+1+2c)$. `fockDeg_eq` : sous `KapDef`, il ne dépend pas du niveau choisi.

**4. L'identité des degrés est certifiée.** `DegreeCountBound L C` : pour tout mot et tout relèvement,
$$\Big\lvert\sum_\tau n_{uj}(\tau)-\Delta_j-A\Big\rvert\le2\sum_\tau w_j(\tau)+C\Big(f\big(kS_c+m\,t\,\eta+k\,N_m\big)+\lvert T\rvert\,b'/x\Big),$$
démontré le long de la famille pour $\varepsilon<\frac1{52}$ (`exists_degreeCountBound_of_eps_lt_one_div_52`). C'est l'identité de B.14, avec son reste d'un $w_j$ par place.

**5. La ligne H.** `Compl3` : $\lvert(h_u+A\log T_u)-(h_{u'}+A\log T_{u'})\rvert\le C\big(\lvert T\rvert\,a\,\Lambda+m\,B_0\big)$, où $h_u=$ `hExpl6` $=$ `SZbP` $+\sum_j$`kernelPlaceMeanBound` $-\sum_j$`L6lo` $-$ moyenne de $\log\kappa$. `rbCompl3` le donne le long de la famille, **sans hypothèse**.

Limites : `DV.srcPar`, `DV.wSz` supposés de même forme que leurs homologues de `NumDatum`, seuls lus ; `apN`, `sigPar`, les quatre termes de `hExpl6` non dépliés ; preuves de `rbCompl3` et du compte des degrés non lues ; pour le trou 24, le décompte des erreurs de `divIneq` reste à refaire.

~~~sh
python3 -IB tools/show.py export/out_sol Formalism.L2.DIV.RecNums.ofNum --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol Formalism.L2.DIV.NumDatum.nuPad Formalism.L2.DIV.NumDatum.nu Formalism.L2.DIV.NumDatum.srcPar Formalism.L2.DIV.NumDatum.uW Formalism.L2.DIV.NumDatum.logHook Formalism.L2.DIV.NumDatum.w Formalism.L2.DIV.NumDatum.dN Formalism.L2.DIV.NumDatum.eEN --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol Formalism.BasicNotions.fockDeg Formalism.BasicNotions.nuAbs Formalism.BasicNotions.DV.nuRow Formalism.BasicNotions.DV.KapDef Formalism.BasicNotions.DV.aPlusQ Formalism.BasicNotions.DV.aMinusQ Formalism.MainNotions.WeightDegreeSizes.DegreeCountBound Formalism.MainNotions.WeightDegreeSizes.errG Formalism.L2.DIV.Compl3 Formalism.BasicNotions.DV.hExpl6 --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol GlobalTheory.T.exists_degreeCountBound_of_eps_lt_one_div_52 Formalism.MainNotions.DIV.HookProducts.RBCompl3.rbCompl3
~~~

## E104. De l'étape élémentaire aux inclusions filtrées ; des vecteurs tests à l'inclusion entière (original ; énoncés lus)

22 décembre 2026. Réduit les trous 18 et 21. Lus : `JLocal`, `RestJ`, `RestJAll`, `RestWalk`, `RestNat`, `RestLocChain`, `G0.AllButLE`, `SelectionLemmas.tau`, `prodIdeal` ; les énoncés de `jLocal`, `ja_restJ`, `restJAll_of`, `restWalk_of_concrete`, `restWalk_of_local_J`, `walk_clause`, `walk_allBut_bound` ; `ColData.PairingFactorsThroughPeriods`, `IndefData.BaseTypeSubspacesMapOnto` ; l'énoncé de `wordFacts_of_face`.

**1. La chaîne de (I1) (trou 18).** Les trois noms cités par le trou (`jLocal`, `ja_restJ`, `restJAll_of`) sont **en amont** de l'étape élémentaire, non en aval. La chaîne exacte :

`JLocal` (énoncé local, sur les uplets de réseaux) $\Rightarrow$ `RestJ` (`ja_restJ`) $\Rightarrow$ `RestWalk` (`restWalk_of_concrete`, avec `RestLocChain` et `RestNat`) $\Rightarrow$ **(I1)** (`walk_clause`).

- `RestJ G VV t D κ` : pour toute partie non vide $B\subseteq VV$, il existe $C$ fini dans le réseau d'étiquette $B$, $\lvert C\rvert\le\prod_{v\in B}\kappa_v\cdot d$, tel que $p^{D+1}x\in\sum_vy_v(\text{réseau où }v\text{ passe en « boule »})+\operatorname{span}C$. C'est l'étape élémentaire de B.1.
- `RestWalk` : il existe un système de réseaux $L(\sigma)$, indexé par les étiquetages $\sigma:V\to\{$base, boule, dual$\}$, avec $L(\text{base})=M$ ; base $\subseteq$ boule ; dual $\subseteq$ base ; $\varpi^{t_v}\cdot$boule $\subseteq$ base ; $\varpi^{t_v}\cdot$base $\subseteq$ dual ; $y_v($boule$)\subseteq$ dual ; et l'étape élémentaire.
- `walk_clause` : si les $y_v$ commutent, $\varpi^2=p$, $m\ge1$, $S_v\le S$, alors `RestWalk` donne, pour tout $\beta$, `AllButLE p M P g E` avec $P=$ `prodIdeal` (engendré par les monômes en les $y_v$), $g=\lfloor d\,m^{\beta+1}e_{\beta+1}(\kappa)\rfloor$, $E=\tau+\beta S$, $\tau=\sum_vm(t_v+D+1)$. `AllButLE` : il existe $C\subseteq M$, $\lvert C\rvert\le g$, avec $\pi^EM\subseteq P+\operatorname{span}C$. C'est (I1) terme pour terme.

Lecture de la forme des énoncés, non vérifiée sur la preuve : une marche de longueur $m$ consomme ces propriétés, chaque pas $y_v$ envoyant boule dans dual, et le coût par orbite est $m(t_v+D+1)$. La démonstration lisible de l'itération (`walk_allBut_bound`, 70 000 lignes dominées) n'est pas rédigée.

**2. Des vecteurs tests à l'inclusion entière (trou 21, premier point).** `PairingFactorsThroughPeriods` : pour tout mot $u$, tout type $t$, $\varphi$ dans la source et $F$ dans l'espace du type,
$$P_{u,t}(\varphi)(F)=\zeta_{u,t}\cdot B_u(\varphi)\big(\iota_t\,P_q\,F\big),\qquad\zeta_{u,\mu_0}=1,\quad\zeta_{u,t}\ne0,\quad v_w\big(\zeta_{u,\mu_w}\big)=0.$$
La période de type $t$ se factorise donc par l'accouplement final, à un scalaire près qui est une unité à la place dont $t$ est le type. Avec le recollement de B.15 (`glueLat`), qui dit que la cible est en $w$ le réseau $\iota_{\mu_w}Q_{\mu_w}$, et $Q_t=P_q(M_t)$ (E102) : si les périodes de $N_u$ sur le réseau test $M_{\mu_w}$ sont entières en $w$, alors $B_u(N_u)$ est entier en $w$ sur $R$. C'est le passage de (V) à $B_u(N_u)\subseteq C$, fait place par place (déduction faite ici sur les énoncés ; la chaîne certifiée est `wordFacts_of_face`). `BaseTypeSubspacesMapOnto` : $\iota_{\mu_0}$ envoie les parts de $Q_{\mu_0}$ sur les parts `Ep` de $V_E$.

Limites : pour le trou 21, l'identification de $F$ et $E$ dans `famU` et le passage de la composition au service (`kernel_valuation_served`, `CmpLite`) ne sont pas repris ; `JSmith`, `JStep1`, `JDelta`, `monoN` non dépliés.

~~~sh
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.G.LatticeSystems.JLocal Formalism.MainNotions.G.LatticeSystems.RestJ Formalism.MainNotions.G.LatticeSystems.RestWalk Formalism.MainNotions.G.LatticeSystems.RestNat Formalism.G0.AllButLE Formalism.MainNotions.SelectionLemmas.tau Formalism.MainNotions.SelectionLemmas.prodIdeal --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.G.LatticeSystems.jLocal Formalism.MainNotions.G.LatticeSystems.ja_restJ Formalism.MainNotions.G.LatticeSystems.restJAll_of Formalism.MainNotions.G.LatticeSystems.restWalk_of_concrete Formalism.MainNotions.G.LatticeSystems.walk_clause
python3 -IB tools/revindex.py export/out_sol refs Formalism.MainNotions.G.LatticeSystems.RestJ Formalism.MainNotions.G.LatticeSystems.RestWalk
python3 -IB tools/show.py export/out_sol Formalism.L2.Indef.ColData.PairingFactorsThroughPeriods Formalism.L2.Indef.IndefData.BaseTypeSubspacesMapOnto --value | python3 -IB tools/squash.py
~~~

## E105. Le champ `nRest` : c'est le lien `LinkN`, non la relation de norme (original ; énoncés et termes lus)

22 décembre 2026. Complète l'inventaire de `HypsAlt` (E93) et corrige une étiquette de E93 et E97. Lus : `SlotNormCondition`, `S0.NL`, `Closed`, `LinkN`, `LinkN_at`, `ShaFinOdd`, `NLink.Final.mainTheorem`, `BoundAtTwoThreeFamilyFonAlt`, `BoundAtTwoThree` ; le terme de `GalC.final_alt_alt` ; les énoncés de `final_of_alt`, `at23_family_alt`, `boundAtTwoThree_linked_of_recT`, `nonempty_hyps_definite_side_of_closed_bound` ; la fiche de `NLink.Hypotheses₂` ; les points d'appel dans `hypotheses_nonempty_of_unramified_exponents_alt` et `every_character_of_theta_integrals_local_matching`.

**Correction.** E93 et E97 appelaient `hN` et `nRest` « la relation de norme ». C'est faux : la relation de norme de E72 à E88 est un objet de l'archive (logarithmes de groupes formels). Dans l'original, `nRest : SlotNormCondition Q Lk NL` avec `NL 𝒞` $=$ `Closed 𝒞 LinkN` : le **lien N**, c'est-à-dire la borne du défaut total par Ш (E7, E7 bis, C35).

**L'énoncé.** `LinkN Fm` : il existe $C$, $x_0$ tels que, pour $x\ge x_0$, en tout point de la famille où toutes les longueurs de Ш sont finies (`ShaFinOdd` : `shaLen` $\ne\top$ pour tout $p$ et $0<e<t$), et pour tout relèvement $j$ : si $\sum_l$`vvTerm` converge,
$$\texttt{etaSum}(j)\ \le\ d_{Z_0}(j)\Big(C\big(f\,m\,b\,L^2+\log^2x\cdot N_c\big)+\sum_l\texttt{vvTerm}(l)\Big).$$
`Closed 𝒞 P` : pour ε assez petit, tout membre de la classe assez grand vérifie $P$.

**La production.** Au point d'appel :

`nRest` $=$ `final_alt_alt P.nLink prN P.toHypothesesX serN P.depthZeroSupport' P.localFiniteness P.localTateDuality P.localEulerChar hL cDep hN`.

- `final_alt_alt` transforme la **borne aux premiers 2 et 3** (`BoundAtTwoThreeFamilyFonAlt`) en `LinkN`, par `final_of_alt` (faits de coupe `exists_good_cut_facts_tie4`, préconditions galoisiennes `galois_preconditions_at_mem`).
- `BoundAtTwoThree L ρ C` : pour tout indice local tordu de caractéristique 2, ou 3 hors de l'ensemble `small` de l'hôte, et tout système propre de `Zgood` : `Bd ρ i π (midF L C)`. Les autres premiers sont traités dans `final_of_alt`.
- La prémisse `hN` est fournie au cœur par `boundAtTwoThree_linked_of_recT P.nLink`, c'est-à-dire `at23_family_alt : Hypotheses₂ → ∀ Fm, BoundAtTwoThreeFamilyFonAlt Fm`.
- `NLink.Hypotheses₂` est un record de **sept énoncés publiés** : `FontaineBcris`, `GlobalArtinReciprocity`, `BlochKatoLocal`, `LocalTateDualityK`, `LocalEulerCharK`, `LocalFinitenessK`, `BhattScholzeIntegral`. Il est **sur le chemin** : c'est le champ `nLink` du record $P$ des énoncés publiés.

Le champ dépend donc de $P$ (par `nLink`, `toHypothesesX` et quatre énoncés galoisiens locaux), de `hL` et de deux locales `prN`, `serN`. Ni le covolume ni les intégrales thêta n'y entrent.

Limites : origine de `prN` (`PublishedInputsThirdLayerAlt`) et de `serN` non suivie ; `Bd`, `midF`, `SetupAlt` non dépliés ; preuve de `final_of_alt` non lue (E7 bis en décrit le mécanisme).

~~~sh
python3 -IB tools/show.py export/out_sol GlobalTheory.Fc.R1.SlotNormCondition GlobalTheory.Fc.S0.NL Formalism.MainNotions.Closed Formalism.MainNotions.LinkN Formalism.MainNotions.LinkN_at Formalism.MainNotions.ShaFinOdd GlobalTheory.NLink.Final.mainTheorem GlobalTheory.NLink.BoundAtTwoThree --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol UpperTheory.GalC.final_alt_alt --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol UpperTheory.GalC.final_of_alt UpperTheory.N.at23_family_alt UpperTheory.N.boundAtTwoThree_linked_of_recT UpperTheory.Lit.nonempty_hyps_definite_side_of_closed_bound
python3 -IB tools/fiche.py export/out_sol GlobalTheory.NLink.Hypotheses₂
python3 -IB tools/trace_app.py export/out_sol GlobalTheory.Fc.S0.StageU.hypotheses_nonempty_of_unramified_exponents_alt --callee '^UpperTheory\.GalC\.final_alt_alt$' --width 400
~~~

## E106. Le décompte des erreurs de `divIneq`, refait (original ; définitions lues, calcul à la main)

22 décembre 2026. Ferme le trou 24. Lus : la fiche de `RecNums` (82 champs) ; `hA`, `hB`, `hX`, `hu`, `rhs`, `errB` ; l'énoncé de `divIneq`.

**Énoncé.** Si $\mu_C\le\mu_0+L_{\rm pass}$, $\mu_0\le\sum_{j,\rho}\tilde p_jw_{j\rho}\omega+2F_o+E_b$, $L_{\rm pass}\le1+C_0m\lambda_0$ et $E_b\le c_e\,m\,x^\varepsilon(B_0+N_c)$, alors $\mu_C+h_u-2F_o\le$ `rhs`, avec $\omega=\log\Omega$ et
$$\texttt{rhs}=\sum_{t\in T}\Big(m\big(\varphi(a_t)-a_t\omega\big)-a_t\log T\Big)+(50C_0+10)\,U+60\,c_e\,V,\qquad U=n_T\,a\,\Lambda,\quad V=m\,x^\varepsilon(B_0+N_c).$$

**Les trois hauteurs.** $h_u=h^A+\sum_j(h^B_j-h^X_j)$, avec les erreurs explicites
$$h^A=-\sum_{t\in T}a_t\log T+C_h\big(n_Tb'N+f(m\eta+S)N+fN^2\big)\Lambda,$$
$$h^B_j=\sum_\rho\Big(\sum_i\varphi(\nu_{j\rho i})-\big(\textstyle\sum_i\nu_{j\rho i}\big)\omega\Big)+C_hfN^2(\Lambda+m^3L),\qquad h^X_j=\sum_\rho\log H_{j\rho}-C_hf\,n_V^2L_p.$$

**Le décompte.** Par (W2), (W1) et la sommation sur $j$ (B.12), le reste est
$$\mathrm{Err}=\sum_{j,\rho}(\tilde p_j-k)w_{j\rho}\omega+\sum_{j,\rho}\big(e^E_{j\rho}-\delta_{j\rho}\omega\big)+E_A+m(E_B+E_X)+E_b+L_{\rm pass}.$$
Tailles utiles : $L=x^\varepsilon>1$, $b=e^L$, $\Lambda=\log(a\cdot rd)\le3L$, $\lvert\omega\rvert\le\Lambda$, $B_0=f\,m\,b\,L$, donc $V\ge f\,m^2bL^2$ ; $N\ge k+m\ge2$, d'où $w''\le b/2$ et $S\le w''$ (`p29`, `p31`).

| Terme | Borne | Champs utilisés |
|---|---|---|
| $\sum(\tilde p_j-k)w\,\omega$ | $2m^2fb\Lambda\le6V$ | `p21`, `p22`, `p23` |
| $\sum e^E$ | $C_0mf\cdot4b\cdot\Lambda\le12C_0V$ | `sE`, `p25`, `p29`–`p31` |
| $-\sum\delta\,\omega$ | $12C_0V+C_0U$ | `sδ`, `p28`, `p33` |
| $E_A$ | $C_h(U+9V)\le C_0U+9C_0V$ | `p27`, `p25`, `p32`, `c4` |
| $mE_B$ | $4C_0V$ | `p25`, `p26` |
| $mE_X$ | $3C_0V$ | `p37`, `c5` |
| $E_b$ | $c_eV$ | hypothèse |
| $L_{\rm pass}$ | $1+C_0b\le(1+C_0)V$ | `p24` |

Total : $\mathrm{Err}\le2C_0\,U+(41C_0+c_e+7)\,V\le(50C_0+10)\,U+60\,c_e\,V$, puisque $1\le C_0\le c_e$. La borne de l'export passe avec marge ; les termes en $U$ ne viennent que des sommets (les $k\,b'$ de `sδ` et le $n_Tb'N$ de $h^A$).

Limites : calcul fait à la main sur les définitions, non comparé à la preuve de `divIneq` ; le rattachement des 24 inégalités de `HtNums` aux trois erreurs $E_A$, $E_B$, $E_X$ (dans `divClausesR_of`) n'est pas fait.

~~~sh
python3 -IB tools/fiche.py export/out_sol Formalism.L2.DIV.RecNums
python3 -IB tools/show.py export/out_sol Formalism.L2.DIV.RecNums.divIneq Formalism.L2.DIV.RecNums.hA Formalism.L2.DIV.RecNums.hB Formalism.L2.DIV.RecNums.hX Formalism.L2.DIV.RecNums.hu Formalism.L2.DIV.RecNums.rhs Formalism.L2.DIV.RecNums.errB --value | python3 -IB tools/squash.py
~~~

## E107. Le premier auxiliaire et le réseau de base à leur source (original ; énoncés lus)

22 décembre 2026. Réduit le trou 25. Lus : les énoncés de `count_at_of`, `countF_of`, `tuSize_of`, `slopesMF_of_count`, `part_five_all_of_explicit`, `variation_bound_of_explicit` ; `Lnk.Count_at`, `TorusPairsWithVariant`, `VandermondeVariationBound`, `DataB`, `PartFiveFamilyBounds`, `FactDstar`, `FactDuStar` ; la fiche de `ColumnsAtT` (22 champs), `Tstar` ; les champs `T_win`, `T_norm`, `T_modEq`, `T_level` de `D7` ; `flipTwoThree.Conclusion5`, `Conclusion6`.

**1. La ligne A6.** `Count_at L C` est l'énoncé de B.13 : $\sum_j\frac1f\sum_\tau\log\frac{w_j(\tau)v}\pi+m\,g-C\big(\Lambda+\frac{m^2\Lambda}k\big)\le\log T_u\le C\,m\,L$ et $\lvert\log T_u-\log T_{u'}\rvert\le C\log k$. `count_at_of` le tire de deux énoncés, sous la grille `DataB` :

- `TorusPairsWithVariant` : pour $\Gamma\ge1$, si $X_u\Gamma^{-2/(fk)}\le T_u\le(1+\frac1{fk})X_u\Gamma^{-2/(fk)}$, alors $\big\lvert\log\frac{d^*_u(T_u^k-1)^f}{D^*\Gamma^{-2}}\big\rvert\le C$, $\log T_u\le C\,m\,L$ et `lowB` $-\frac{2\log\Gamma}{fk}\le\log T_u$ ;
- `VandermondeVariationBound` : $\lvert\log\texttt{vand}(u,\rho)-\log\texttt{vand}(u',\rho)\rvert\le C\,k\log k$ et $\lvert\log X_u-\log X_{u'}\rvert\le C\log k$.

Les deux estimations que B.13 cite sont donc des énoncés de l'export, démontrés (`vandermonde_variation_holds`, `part_five_explicit_of_propositions`, `part_five_all_of_explicit` avec $C\ge11$ et $C\ge16+3C_Y$).

`DataB` fixe la grille : $v\ge\pi$, $\log v\le L$, $m^2L\le k$, $g_i\ge(kb)^8$, les paramètres $v_i$ espacés de $4\Delta$, les entrées du mot égales à $v_{l-1}-\frac12$ ou à cette valeur moins Δ, les nœuds $w_j$ à $b_j/x$ près de $b_j$ et entrelacés.

**2. Le premier dans l'intervalle court.** Il n'est pas une hypothèse de A6 : c'est une **donnée du record** `D7`, avec quatre champs.

- `T_win` : $T^*\le T_u\le(1+\frac1{fk})T^*$, où $T^*=X_u\cdot\Gamma_P^{-2/(fk)}$ (`Tstar`) et $\Gamma_P>1$ est un champ de `ColumnsAtT` ;
- `T_norm` : $T_u=\pi\bar\pi$ avec $\pi\equiv1$ modulo $Q_S\,q\,d\,(g_0g_1)^2$ ;
- `T_modEq`, `T_level` : $T_u\equiv1$ modulo `modT`, et $T_u$ est un premier de niveau de l'hôte.

`count_at_of` demande seulement $\log\Gamma_P/(fk)\le1$. L'existence d'un tel premier est donc à la charge de qui construit `D7`, c'est-à-dire de la fabrication. Je n'ai pas localisé ce producteur : une recherche par noms n'a rien donné, ce qui ne prouve rien.

**3. La ligne A7.** Sous `Nums`, `Wts` et la description `ColVal u` :

- `Conclusion5` : $\mu(M_u)\ge-\sum_{t\in{\rm tops}}\frac{a_t}k\log T_u-C\,n_T\,x\,b\log k-C\,f\,k(b'+S_c)\log k-C\,f\,S_c\log T_u-C\,f\,k^2L$ ;
- `Conclusion6` : $\mu_{\max}(M_u)\le C\,n_T\,x\,b\log(kv)+C\,f(b'+S_c)\big(k\log(kv)+\log T_u\big)+C\,f\,k^2L$.

Le terme principal de la minoration est celui de la proposition de B.13, $-\frac{\log T_u}k\sum\lvert\lambda_\rho\rvert$ réduit aux sommets ; la majoration est transcrite. `slopesMF_of_count` en tire A7 avec A6.

Limites : preuves non lues ; les trois démonstrations lisibles que demande le trou (encadrement du produit de différences, minoration des indices, majoration de $\mu_{\max}$) ne sont pas rédigées ; `lowB`, `vand`, `uColR`, `Nums`, `Wts`, `ColVal` non dépliés ; producteur de `T_win` non localisé.

~~~sh
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.GlobalTheoryTheory.count_at_of Formalism.MainNotions.GlobalTheoryTheory.countF_of Formalism.MainNotions.GlobalTheoryTheory.slopesMF_of_count Formalism.MainNotions.StandardLattice.part_five_all_of_explicit Formalism.MainNotions.StandardLattice.variation_bound_of_explicit
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.Lnk.Count_at Formalism.MainNotions.StandardLattice.TorusPairsWithVariant Formalism.MainNotions.StandardLattice.VandermondeVariationBound Formalism.MainNotions.StandardLattice.DataB Formalism.BasicNotions.ColumnsAtT.Tstar Formalism.MainNotions.flipTwoThree.Conclusion5 Formalism.MainNotions.flipTwoThree.Conclusion6 --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol Formalism.BasicNotions.D7.T_win Formalism.BasicNotions.D7.T_norm Formalism.BasicNotions.D7.T_modEq Formalism.BasicNotions.D7.T_level
python3 -IB tools/fiche.py export/out_sol Formalism.BasicNotions.ColumnsAtT
~~~

## E108. Le premier auxiliaire est produit sans hypothèse ; variation du produit de différences et indices, démontrés (original ; énoncés lus, deux démonstrations à la main)

22 décembre 2026. Réduit encore le trou 25 (trois points sur cinq) ; donne un candidat pour le renvoi (C9) du trou 12. Lus : `Mem.assemble` (terme), `assemble._proof_16`, `_18`, `_24` ; la fiche de `Mem.LevCh` (15 champs) ; les énoncés de `LevelChoice.exists_levCh`, `EX.OB.exists_levCh_of_levelPrime` ; `EX.LevelPrime`, le début du terme de `levelPrime_unconditional` ; `T3.levelPrimeN`, `T3.ShortNorm`, `T3.ModAt`, `Mem.An.NormOne` ; les énoncés de `exists_lFam_normOne_of_mod_four_eq_three`, `Hk.sqrt_le_short_main`, `Hk.sum_lam_zero_le_card_normPrimes` ; `vand`, `dimV`, `uColR`, `uN`, `vN`, `duStarP`, `DstarP`, `logXu`, `RowsA`, `VandermondeVariationExplicitBound` ; les fiches de `HCParam` (13 champs) et les champs `hcW_*` de `D7` ; `idxLoc`, `idxColLoc`, `idxRowLoc`, `IsUnitri`, `IndexProductFormulasAndRatio`, `LocalIndexFormulasAndBounds`.

**1. D'où vient le premier (limite de E107 levée).** Chaîne de production :

`D7.T_win`, `T_norm`, `T_level` $\Leftarrow$ `Mem.Pre` (`Mem.assemble`) $\Leftarrow$ `Mem.LevCh` $\Leftarrow$ `exists_levCh_of_levelPrime` $\Leftarrow$ **`EX.LevelPrime`** $\Leftarrow$ `levelPrime_unconditional` $=$ `T3.levelPrimeN T3.shortNorm`.

- `EX.LevelPrime` : pour $0<\varepsilon<\frac1{52}$ et $c>0$, il existe $x_0$ tel que, pour $x\ge x_0$, des rangs et un module admissibles, $g_0,g_1\le b^9$ et tout $T^*>0$ avec $\log T^*\ge c\,m\,L$ : il existe un premier $T$ avec $T^*\le T\le(1+\frac1{fk})T^*$ et `NormOne d (N(g₀g₁)²) T`.
- `NormOne d M p` : il existe des entiers $A,B$ avec $A^2+dB^2=4p$, $M\mid B$ et $2M\mid A-2-B$. Autrement dit $p$ est la norme d'un entier de $\mathbb Q(\sqrt{-d})$ congru à 1 modulo $M$.
- `T3.ShortNorm`, **théorème sans hypothèse** (`shortNorm`) : il existe $A,c,c'>0$ tels que, pour $d\ge100$ premier, $d\equiv3\ (4)$, $M\ge3$, $X\ge1$, si $\log(4dM^2)\le c\sqrt{\log X}$ et $e^{-c\sqrt{\log X}}\le h\le1$, alors le nombre de premiers `NormOne` dans $(X,X(1+h)]$ est $\ge c'hX/\big((4dM^2)^A\log X\big)$.

Ce n'est pas un énoncé de type Linnik. Lecture du régime, sur la forme des énoncés : `levelPrimeN` demande $m\ge x^{1/3}$, donc $\log T^*\ge c\,x^{1/3+\varepsilon}$, alors que le logarithme du module est $O(x^\varepsilon)$ et que la longueur relative de l'intervalle est $\ge x^{-12}$. On est dans le domaine de la région sans zéro classique pour les caractères de Hecke de $\mathbb Q(\sqrt{-d})$ (famille `Hk.LFam`, de conducteur $4dM^2$), la perte $(4dM^2)^{-A}$ absorbant un éventuel zéro exceptionnel. Le renvoi (C9) de [Ad] a donc un candidat : `EX.LevelPrime`.

**2. Variation du produit de différences (démonstration).** En une place, les paramètres d'un mot vérifient (`HCParam`, `DataB`, `RowsA`, `D7.hcW_*`) :

- entrelacement $u_0>v_0>u_1>\dots>v_{k-2}>u_{k-1}$, avec $v_i-v_{i+1}=4\Delta$, $\Delta\ge1$ ;
- $u_l=v_{l-1}-\frac12-\epsilon_l\Delta$ pour $1\le l\le k-2$, $\epsilon_l\in\{0,1\}$ ; ce sont les seules entrées qui dépendent du mot ($u_0$, $u_{k-1}$ et les $v_i$ n'en dépendent pas) ;
- $u_0-v_0\ge4k\Delta$ ; hors des sommets $u_{k-1}=v_{k-2}-\frac12$, aux sommets $u_{k-1}\le-4k\Delta$ ; $v_i\ge0$.

Soient $u,u'$ deux mots. On compare les facteurs de $\texttt{vand}=\prod_{i<i'}(u_i-u_{i'})$ :

- *paires intérieures* $1\le l<l'\le k-2$, $n=l'-l$ : $u_l-u_{l'}=(4n+\epsilon_{l'}-\epsilon_l)\Delta\in[(4n-1)\Delta,(4n+1)\Delta]$, donc $\lvert\log\text{rapport}\rvert\le\log\frac{4n+1}{4n-1}\le\frac2{3n}$ ; au plus $k$ paires par valeur de $n$ : total $\le\frac23k(1+\log k)$ ;
- *paires $(0,l)$* : $u_0-u_l\ge4k\Delta$ et varie d'au plus Δ : total $\le(k-2)\log(1+\frac1{4k})\le\frac14$ ;
- *paires $(l,k-1)$* : hors des sommets $u_l-u_{k-1}=(4n-\epsilon_l)\Delta$, $n=k-1-l$, d'où un total $\le\frac13(1+\log k)$ ; aux sommets $u_l-u_{k-1}\ge(4k-2)\Delta$, total $\le\frac12$ ;
- *paire $(0,k-1)$* : inchangée.

Donc $\lvert\log\texttt{vand}(u)-\log\texttt{vand}(u')\rvert\le k(1+\log k)+2$ : c'est la borne explicite de l'export (`VandermondeVariationExplicitBound`). Comme $d^*_u=\mathrm{mass}(k)\,I_\Pi\prod_\rho\texttt{vand}(u,\rho)/\texttt{facProd}(k)$ et que $D^*$ ne dépend pas du mot, $\lvert\log X_u-\log X_{u'}\rvert\le\frac1{fk}\cdot f\big(k(1+\log k)+2\big)=1+\log k+\frac2k$ : la seconde borne de l'export, à l'identique.

**3. Les indices (formule certifiée, minoration démontrée).** `idxLoc F n P` $=\lvert GL_n(F)\rvert/\lvert\{A:P(A)\}\rvert$ ; $I_\Pi$ est l'indice du groupe unitriangulaire dans $GL_k(\mathbb Z/g_i)$, puissance $f$, pour $i=0,1$, et $I_\Sigma$ celui d'un sous-groupe par blocs (`IsRowLev`) dans $GL_r$. `index_product_formulas_and_ratio` :
$$\frac{I_\Sigma}{I_\Pi}=(g_0g_1)^{f\,m(2k+m-1)/2}\prod_{i}\prod_{j=k+1}^{r}\big(1-g_i^{-j}\big)^f.$$
Pour $I_\Pi$ c'est le calcul usuel : $\lvert GL_k(\mathbb F_g)\rvert=g^{k(k-1)/2}\prod_{j\le k}(g^j-1)$ et le groupe unitriangulaire a $g^{k(k-1)/2}$ éléments. Le produit est $\le1$, et $\ge1-\sum_{j>k}g_i^{-j}\ge1-2g_i^{-(k+1)}$ : la majoration et la minoration « du même ordre » de B.13, la majoration étant sans le facteur $2^{2f}$.

**Ce qui reste du trou 25.** L'encadrement du rapport des produits de différences ligne sur colonne (`VandermondeCountExplicit`, `Conclusion5Sharp`), et la majoration de $\mu_{\max}(M_u)$ (`Conclusion6`) : énoncés lus, démonstrations non rédigées. La seconde demande la théorie du réseau des mineurs, hors de portée d'une lecture d'énoncés.

Limites : la formule de l'indice par blocs n'est pas redémontrée ; la preuve de `shortNorm` n'est lue que par ses têtes d'application ; l'identification de (C9) est faite sur le contenu de l'énoncé, le manuscrit de [Ad] n'étant pas sous les yeux ; `ModRow`, `RankVal`, `ChOK` non dépliés.

~~~sh
python3 -IB tools/show.py export/out_sol GlobalTheory.Mem.assemble --value | python3 -IB tools/squash.py
python3 -IB tools/fiche.py export/out_sol GlobalTheory.Mem.LevCh
python3 -IB tools/show.py export/out_sol GlobalTheory.Mem.LevelChoice.exists_levCh GlobalTheory.EX.OB.exists_levCh_of_levelPrime UpperTheory.T3.levelPrimeN UpperTheory.T3.shortNorm
python3 -IB tools/show.py export/out_sol GlobalTheory.EX.LevelPrime UpperTheory.T3.ShortNorm GlobalTheory.Mem.An.NormOne UpperTheory.T3.ModAt --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.StandardLattice.vand Formalism.MainNotions.StandardLattice.dimV Formalism.MainNotions.StandardLattice.duStarP Formalism.MainNotions.StandardLattice.DstarP Formalism.MainNotions.StandardLattice.RowsA Formalism.MainNotions.StandardLattice.VandermondeVariationExplicitBound Formalism.MainNotions.StandardLattice.IndexProductFormulasAndRatio Formalism.MainNotions.StandardLattice.LocalIndexFormulasAndBounds Formalism.MainNotions.StandardLattice.idxLoc --value | python3 -IB tools/squash.py
python3 -IB tools/fiche.py export/out_sol Formalism.BasicNotions.HCParam
~~~

## E109. Taille du premier auxiliaire : minoration fine et majoration grossière redémontrées ; la dimension de la cible est une donnée encadrée (original ; énoncés lus, deux démonstrations à la main)

22 décembre 2026. Réduit le trou 25 à un seul point ; corrige B.13 de [PMC]. Lus : `VandermondeCountExplicit`, `Conclusion5Sharp`, `LogXuLowerBoundOfWeightFloor`, `DataA`, `DataB`, `lowS`, `volY0`, `facProd` ; les champs `vol`, `vol_pos`, `dsig`, `dsig_pos` de `D7` ; `FactDstar`, `FactDuStar` ; les énoncés de `part_five_explicit_of_propositions`, `division_level_prime_family`, `part_five_bound_of_explicit`, `part_five_all_of_explicit` ; `MassRatio₂`, `BaseVolumeEqualsMass`, `SigmaDegreeTwoSidedBoundOfGap` ; `rowLam`, `rowSgn`, `dTau`, `rhoN`, `nPlus`, `nMinus`, `pY`, `qY`, `lamAbs`, `spectralGapLowerBound`, `GapAtLeast` ; dans `LogVandermondeBounds.StandardLattice` : `PlaceData`, `VandPlace`, `UpperPlace`, `rowPar`, `dimVN`, `vandN`, `dTau`, `plusSign`, `nBetween`, `LogRatioLowerBound`, et les énoncés de `place_bound`, `log_dimVN`, `sum_log_factorial` ; `FamilyVandermondeCountExplicit` ; les énoncés des producteurs `siegel_mass_ratio_family`, `volume_eq_mass_rank_two`, `theorem_three_family_of_gapped_multiplicity`, `GlobalTheory.hermRepUnram`, `lowKMultOneG_of_cas` ; `Scale` (champs `x`, `eps`, `J` ; `L = x^eps`, `b = exp L`, `a = x·b`).

**1. Ce que l'export définit (correction de B.13).** $D^*=\mathrm{vol}(Y_0)\cdot I_\Sigma\cdot\prod_\rho d_\sigma(\rho)$ (`DstarP`, `volY0`, `D7.dsig`). Le volume et le degré `dsig` sont des **champs du record**, sans autre contrainte que leur positivité. [PMC] écrivait $D^*=\mathrm{mass}(r)\,I_\Sigma\prod\dim\lambda^{\rm row}$ : c'est faux tel quel. Trois hypothèses de famille font le lien, et `division_level_prime_family` en tire l'énoncé de comptage pour $x\ge x_0$ (`FamilyVandermondeCountExplicit`) :

- `MassRatio₂` : $\mathrm{mass}(M)/\mathrm{mass}(M-1)$ = le membre de droite de la formule de Siegel ; produite par `siegel_mass_ratio_family` à partir de `HermRepUnram`, lui-même théorème sans hypothèse (`GlobalTheory.hermRepUnram`) ;
- `BaseVolumeEqualsMass` : $\mathrm{vol}(Y_0)=\mathrm{mass}(r)$ ; produite par `volume_eq_mass_rank_two` à partir de `HermRepUnram`, `Conclusion2 D` et `volumeAtLevelZero D 2` ;
- `SigmaDegreeTwoSidedBoundOfGap` : pour $e^{-r}\le\varepsilon_0<\frac12$, si les paramètres de signes opposés de `rowLam` sont écartés d'au moins $8192\min(p,q)(pq)^3\log r/\varepsilon_0^2$, alors $(1-\varepsilon_0)\,\texttt{dimV}(\texttt{rowLam})\le\texttt{dsig}\le4\,\texttt{dTau}\cdot(3pq\,\texttt{lamAbs})^{pq}$ ; produite par `theorem_three_family_of_gapped_multiplicity` à partir de `LowKMultOneG`.

Signature de la cible : `rowSgn` met le signe $+$ sur les $k-1$ premiers indices et sur les nœuds d'indice pair, donc $(p,q)=(k-1+\frac m2,\frac m2)$ pour $m$ pair. `dTau` est le produit, sur les paires de même signe, de $\lambda_a-\lambda_b+{}$(nombre d'indices de signe opposé entre $a$ et $b$), divisé par `facProd p · facProd q` : la dimension du plus petit type compact.

**2. Ce que l'export certifie sur $\log X_u$.** `Conclusion5Sharp` : $\texttt{lowS}\le\log X_u\le(15+3C_Y)\,m\,L$, avec $\texttt{lowS}=\sum_j\frac1f\sum_\rho\log\frac{w_j(\rho)v}\pi+m\sum_i\log g_i-11L$. **Seule la minoration est fine.** La proposition de B.13 énonçait un encadrement à $C(L+m^2L/k)$ près des deux côtés : la majoration fine n'est pas dans l'export, et ne peut pas se déduire de (S), dont la borne supérieure passe par le plus petit type compact. Par place, les deux énoncés certifiés sont `VandPlace` (minoration : $(k-1)\sum_j\log b_j-2k\log(8a)-2k(1+\log k)$) et `UpperPlace` (majoration : $km(\log C_3+5\log(2k)+5x^\varepsilon+10)$).

**3. Démonstrations à la main** (rédigées dans [PMC], B.13, lemmes A et B).

- *Lemme A.* $\log V^{\rm row}-\log V^{\rm col}\ge k\sum_j\log w_j-(k+m-1)\log(2b)-(2k-3)\log(8a)$. Le produit des différences des $v_i$ compense exactement la borne des paires intérieures de la colonne (quotient $(4\Delta)^{k-2}$) ; les $2k-3$ paires de bord sont au plus $8a$ ; le passage des $b_j$ aux $w_j$ est télescopique par l'entrelacement des nœuds. La borne obtenue est meilleure que `VandPlace` de $2k(1+\log k)$.
- *Lemme B.* $\log(4\dim\tau\,(3pq\Lambda)^{pq})-\log\dim\lambda^{\rm col}\le km(3L+3\log(2k)+5)\le11kmL$.
- *Assemblage.* Minoration : erreur totale $\le6L+2\log x+7$, donc $\le11L$ dès que $2\log x+7\le5L$. Majoration : $4mL$ (masses) $+\,3C_YmL$ (indices) $+\,11mL$ (lemme B) $=(15+3C_Y)mL$. Les deux constantes de l'export sont retrouvées.

**4. La fenêtre.** `VandermondeCountExplicit` : si $X_u\Gamma^{-2/(fk)}\le T\le(1+\frac1{fk})X_u\Gamma^{-2/(fk)}$, $T\ge2$ et $f\le2^{k-1}$, alors $\frac12D^*\Gamma^{-2}\le d^*_u(T^k-1)^f\le e\,D^*\Gamma^{-2}$ et $\log T\le\log X_u+1$. Vérifié à la main : $(1+\frac1{fk})^{fk}\le e$, et $(1-T^{-k})^f\ge1-f2^{-k}\ge\frac12$.

**Ce qui reste du trou 25.** La majoration de $\mu_{\max}(M_u)$ (`Conclusion6`), qui demande la théorie du réseau des mineurs.

Limites : la décharge de `LowKMultOneG`, de `Conclusion2` et de `volumeAtLevelZero` n'est pas suivie ; la valeur $\varepsilon_0=\frac13$ est déduite du facteur $(\frac23)^f$ de `LogRatioLowerBound`, pas lue dans une preuve ; la vérification que l'écart `GapA` suffit pour (S) est faite à la main ($576\,r^7\log r\le r^{19}f^5L/C_0$ pour $r$ grand) ; la nature exacte de `dsig` (degré de quoi) n'est pas établie, seul son encadrement est lu ; preuves de l'export non lues.

~~~sh
P=Formalism.MainNotions.StandardLattice; Q=Formalism.LogVandermondeBounds.StandardLattice
python3 -IB tools/show.py export/out_sol $P.VandermondeCountExplicit $P.Conclusion5Sharp $P.DataA $P.DataB $P.lowS $P.volY0 --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol $P.division_level_prime_family $P.part_five_explicit_of_propositions
python3 -IB tools/show.py export/out_sol $P.MassRatio₂ $P.BaseVolumeEqualsMass $P.SigmaDegreeTwoSidedBoundOfGap $P.rowLam $P.rowSgn $P.dTau $P.rhoN $P.lamAbs $P.spectralGapLowerBound $P.GapAtLeast --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol $Q.PlaceData $Q.VandPlace $Q.UpperPlace $Q.rowPar $Q.dimVN $Q.vandN $Q.dTau $Q.plusSign $Q.nBetween $Q.LogRatioLowerBound --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol $P.FamilyVandermondeCountExplicit --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol Formalism.L2.GlobalTheoryTheory.GenusMassVolumes.siegel_mass_ratio_family Formalism.L2.GlobalTheoryTheory.GenusMassVolumes.volume_eq_mass_rank_two Formalism.MainNotions.GappedMultiplicityBounds.theorem_three_family_of_gapped_multiplicity GlobalTheory.hermRepUnram
python3 -IB tools/fiche.py export/out_sol Formalism.BasicNotions.Scale
~~~

## E110. Majoration de la pente maximale du réseau de base : repère court du dual, plongement dans les monômes (original ; énoncés lus, chaîne de preuve relevée, démonstration à la main)

22 décembre 2026. Comble le trou 25. Lus : `flipTwoThree.Conclusion6`, `ConclusionF6`, `familySlopeMax_of_open`, `FamilySlopeMaxOpenPart`, `SlopeMaxOpenPart`, `SlopeMax`, `SlopeMaxC`, `SlopeMaxGiven`, `Wts`, `ShortAt`, `ShortDual`, `LatT`, `dualSub`, `HookBound`, `cNu`, `colAbsP`, `firstColumnSpread`, `lamCol`, `Tu` ; les énoncés de `slopeMaxOpen_of_hook`, `slopeMaxOpen_of_hook_two_le_v`, `slopeMaxC_of`, `classMap_estimate_of_partial`, `shortDual_holds`, `hookBound_holds`, `two_le_half_rootDiscr`, `exists_short_basis_dual`, `exists_short_basis_of_dual_lower`, `trace_form_lower_bound_dual` ; `PI.TransferenceMinima`, `transference_successive_minima` ; dans `TraceIntegrality` : `SlopeMaxClass`, `ClassMap`, `ClassMapT`, `QFrameDeg`, `NC`, `monCnu`, et les énoncés de `slopeMaxGiven_free`, `slopeMaxGiven_of_class`, `slopeMaxClass_of_map`, `classMapT_of`, `class_map_of_archimedean`, `class_map_archimedean`, `shortAt_mean_log`, `muMax_le_mon`, `monW_ge_cNu`, `log_monCnu` ; `L2.Col.MonI`, `MonOK`, `monW`, `monD`, `dW`. Têtes d'application relevées pour `slopeMaxGiven_free`, `shortDual_holds`, `exists_short_basis_dual`, `class_map_archimedean`, `slopeMaxClass_of_map`.

**1. La chaîne de l'export.** Tout est démontré sans hypothèse, sauf la description `ColVal` du réseau de base, qui est l'hypothèse de l'énoncé.

`Conclusion6` $\Leftarrow$ `classMap_estimate_of_partial` $\Leftarrow$ `SlopeMaxOpenPart D 4` $\Leftarrow$ `slopeMaxOpen_of_hook` (`hookBound_holds`, `two_le_half_rootDiscr`) $\Leftarrow$ **`SlopeMaxC`** $\Leftarrow$ `slopeMaxC_of` (`shortDual_holds`, `slopeMaxGiven_free`).

- `SlopeMaxC` : $\mu_{\max}(M_u)\le\sum_\tau\big(\texttt{colAbsP}_\tau\log(4k^4v^2)+\log c_\nu(\lambda_\tau)\big)-\sum_\tau\lambda_{\tau,k-1}\log T_u$, où `colAbsP` $=\sum_i(\lambda_{\tau,i}-\lambda_{\tau,k-1})=|\nu_\tau|$ et `cNu` $=$ norme de Fock du vecteur de plus haut poids divisée par $\prod_l\nu_l!$.
- `ShortAt D u c y` : $k$ vecteurs $y_a$ du dual du réseau de la classe $c$, $E$-indépendants, avec $\frac1{2f}\operatorname{Tr}h(y_a,y_a)\le k^2(2v)^2$. `dualSub` est le dual pour $h$ à valeurs dans $O_E$, pas le dual pour la trace.
- `shortDual_holds` $\Leftarrow$ `exists_short_basis_dual` : si $L\subseteq L^\#$, le dual contient $k$ vecteurs indépendants avec $\operatorname{Tr}h(y,y)\le n\,k^2\,\mathrm{rd}_E^2$. Deux ingrédients : `trace_form_lower_bound_dual` ($\operatorname{Tr}h(x,x)\ge n/\mathrm{rd}_E^2$ sur le dual euclidien) et `PI.TransferenceMinima`, le théorème de transférence de Banaszczyk $\lambda_i(M)\lambda_{N+1-i}(M^*)\le N$, **démontré** (`transference_successive_minima`).
- `slopeMaxGiven_free` $=$ `slopeMaxGiven_of_class` $\circ$ `slopeMaxClass_of_map` $\circ$ `class_map_of_archimedean` $\circ$ `class_map_archimedean`. `ClassMapT` : pour un repère court $y$, une application $\varphi$ du bloc de la classe vers $I^{\texttt{MonI}}$, injective, de distorsion $\prod_\tau(\sum_ah(y_a,y_a))^{|\nu_\tau|}D_v$, avec $-\frac{2\log N(I)}{[K:\mathbb Q]}+\operatorname{moy}\log D_v\le-\sum_\tau\lambda_{\tau,k-1}\log T_u$. `muMax_le_mon` : $\mu_{\max}\le-\log c_0-\frac{2\log N(I)}{[K:\mathbb Q]}+\operatorname{moy}\log B_v$ dès que les poids des monômes sont $\ge c_0$. `log_monCnu` : $-\log c_0=\sum_\tau(|\nu_\tau|\log k+\log c_\nu)$. `shortAt_mean_log` : la moyenne de $\log\sum_ah_w(y_a,y_a)$ est $\le\log(k^3(2v)^2)$.

**2. Démonstration à la main** (rédigée dans [PMC], B.13, lemmes C et D, proposition, corollaire). Lemme C : inégalité de pentes pour un plongement dans un réseau diagonal, par puissance extérieure et formule du produit. Lemme D : intégralité de $L$, inégalité des moyennes, transférence en $i=N$. Proposition : coordonnées dans le repère dual, coefficients entiers des produits de mineurs, poids de Fock des monômes minorés par un coefficient multinomial ($\sum_am_{as}=\nu_s$, lu dans `MonOK`), distorsion par $\operatorname{tr}G$, torsion par le déterminant de degré $-\log T_u$. Les constantes de l'export sont retrouvées exactement : $k\cdot k^3(2v)^2=4k^4v^2$.

**3. Remarques.** Le premier $T_u$ n'intervient dans la majoration que par la torsion du déterminant : le repère court ne dépend que de l'intégralité de $L$. La borne inférieure de `trace_form_lower_bound_dual` est $n/\mathrm{rd}^2$ et non $n/\mathrm{rd}$ parce que le dual euclidien de $L^\#$ est $\mathfrak d^{-1}L$.

Limites : la construction du plongement dans l'export (`classMapT_of`, `q_frame_degree`) n'est pas lue, seul son énoncé l'est ; la démonstration à la main de ses propriétés est faite dans le modèle (M1), (M2) de [PMC], dont l'accord avec `ColVal` est admis depuis E107 ; $\mathrm{rd}_E\le2v$ est déduit de la forme des énoncés, la définition de `Host.v` n'étant pas relue ; la borne des crochets est citée ; le décompte des places-sommets dans le corollaire n'est pas vérifié contre `host.TT` ; `Nums` non déplié.

~~~sh
P=Formalism.MainNotions.flipTwoThree; T=Formalism.L2.GlobalTheoryTheory.TraceIntegrality
python3 -IB tools/show.py export/out_sol $P.Conclusion6 $P.SlopeMax $P.SlopeMaxC $P.SlopeMaxGiven $P.ShortAt $P.ShortDual $P.LatT $P.dualSub $P.HookBound $P.cNu $P.colAbsP $P.Wts --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol $P.familySlopeMax_of_open $P.classMap_estimate_of_partial $P.slopeMaxOpen_of_hook $P.slopeMaxC_of $P.shortDual_holds $P.hookBound_holds $P.exists_short_basis_dual $P.exists_short_basis_of_dual_lower $P.trace_form_lower_bound_dual transference_successive_minima
python3 -IB tools/show.py export/out_sol PI.TransferenceMinima $T.SlopeMaxClass $T.ClassMap $T.ClassMapT $T.QFrameDeg $T.monCnu Formalism.L2.Col.MonOK Formalism.L2.Col.monW --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol $T.slopeMaxGiven_free $T.slopeMaxClass_of_map $T.class_map_archimedean $T.muMax_le_mon $T.monW_ge_cNu $T.log_monCnu $T.shortAt_mean_log
python3 -IB tools/trace_app.py export/out_sol $T.slopeMaxGiven_free --callee 'TraceIntegrality\.[a-z][A-Za-z0-9_]*$' --width 100
~~~

## E111. Les renvois de [Ad] à son manuscrit long, lus dans ce manuscrit et retrouvés dans l'export ; hypothèses 17.2 et 17.5 (appariement d'énoncés ; aucune preuve relue)

22 décembre 2026. Trous 12 et 13 de [PMC] ; reprend E28 et E32.

**0. Fait nouveau : le manuscrit long est public.** Le dépôt de [Ad] (`jimjamzola/RH-Alpoge-Reconstruction`), dans son état du 20/12/2026 (révision `4c433b1`), contient un dossier `manuscript/` : *The Alpöge Proof of the Riemann Hypothesis*, dix-huit sections, sources LaTeX. C'est le « [1] » que [Ad] citait comme non publié : la numérotation recalculée depuis les sources coïncide avec ses renvois sur tous les points contrôlés (16.10, 5.20, 13.12, 13.19, 15.25, 11.27, 17.32 à 17.36). Il est noté [Ad1] ci-dessous. [Ad] lui-même est le dossier `JustRH/` ; ses hypothèses 17.2 et 17.5 sont lues dans l'état du 29/11/2026 (révision `7bb26c7`). Seules les sources LaTeX ont été téléchargées, hors du dépôt de travail ; rien n'en est exécuté. Le même dépôt contient aussi un manuscrit de 730 pages daté du 19/12/2026 (`Unified_Manuscript/`), non lu.

**1. Les cinq renvois du trou 12.**

| Renvoi de [Ad] | Énoncé dans [Ad1] | Dans l'export | Accord |
|---|---|---|---|
| lemme 16.10 (iii) | $t_r\le x^{401}$, $N_m\le x^{402}$ pour $\varepsilon<\frac1{52}$, tirés de $t_r=8fr+4+T_On_W-r$, $T_O=\lceil x^{377}\rceil$, $n_W\le10r(f+f^2k^3L^2)+8$ ; démontré | `EX.rank_basic_bounds` : sous `EX.RankVal`, $t\le x^{401}$ et $N(m)\le x^{402}$, avec $N(j)=k+j(t+1)$. `EX.RankVal` : $r+t=8fr+4+T_O\,n_W$ ; `EX.TOv` $=\lceil x^{377}\rceil$ ; `EX.nWv` $=8\lceil10r(f+f^2(k-1)^3L^2/m)/8\rceil$ | terme pour terme, mêmes exposants |
| lemme 16.10 (i) | $\log g_i\le9L$ | hypothèse $g_i\le b^9$ de `EX.LevelPrime` | même borne, comme hypothèse du consommateur |
| énoncé (C9), § 5.8 | théorème des nombres premiers en intervalles courts pour les normes $g=\pi\bar\pi$, $\pi\equiv1\pmod M$ dans $\mathbb Z[\frac{1+\sqrt{-d}}2]$, sous $\log(4dM^2)\le c\sqrt{\log X}$, $e^{-c\sqrt{\log X}}\le h\le1$ : au moins $c'hX/((4dM^2)^{A_1}\log X)$. Déduit de Thorner–Zaman (théorème 1.4) et de la borne de Stark | `UpperTheory.T3.ShortNorm`, démontré (`T3.shortNorm`, E108) ; `Mem.An.NormOne d M p` : $A^2+dB^2=4p$, $M\mid B$, $2M\mid A-2-B$ | terme pour terme ; Lean ajoute $d\ge100$, $M\ge3$. La condition de congruence est la même : $\pi=\frac{A+B\sqrt{-d}}2$ |
| proposition 5.20 | il existe $T$ avec $\frac12\delta_1n\le\lvert T\rvert\le2\delta_1n$, vérifiant l'hypothèse de partage en $\delta=x^{-1+\varepsilon}$, et $\sum_p\frac{\log p}p\beta_p(T)\le4C_bx^{-2}\delta_1n\sum_p\frac{\log p}p$ ; démontré | `UpperTheory.BernoulliSumsFrobeniusOrbits.topsChoiceH` : un `TT` avec les mêmes bornes de cardinal, `Frame.Shares TT x^(−1+ε)` et `EX.BadOK s Cb`, qui est la même inégalité pondérée | terme pour terme ; Lean fixe l'ensemble des premiers ($p<X'$, classe résiduelle nulle, ordre de $h_p$ au moins $x^{\varepsilon/4}$), [Ad1] le laisse libre |
| lemme 13.12 | si $d=d^S(1-\frac1{T-1})^f$ alors $d^S-d\le\frac{2f}Td^S$ ; démontré | `Lnk.RamRank_at` (l'identité) et `Lnk.ramShare_at_of` : $d^S_u-d_u\le\frac{2f}b\,d^S_u$ sous `TuGe` ($T_u\ge b^{m/2}$) | même énoncé, pris en $T=b$ |
| lemme 13.19 | conditions de taille du théorème de pente : avec $\omega=\exp(-x^{\varepsilon/8})$, $\sigma=x^{-C_H}$, $\delta'=2f/b$ : $\eta_0,\eta_1,\sqrt{e_0}\le\sigma/2$, $\delta'\le\frac14$, $(3\sqrt{\delta'}+4\sqrt{2e_0})x^{C_H}\le1$ ; démontré | `Lnk.MatSF` ($\eta_0,\eta_1,\sqrt{e_0},\sqrt{\texttt{de}}\le\exp(-x^{\varepsilon/8})$) et `Lnk.matRealF_of : MatSF → MatRealF` ($\texttt{de},\texttt{eB}\le\frac14$, $(3\sqrt{\texttt{de}}+4\sqrt{\texttt{eB}})x^{C_H}\le1$, avec $2e_0\le\texttt{eB}$ dans `MatReal_at`) | mêmes constantes |
| propositions 17.32 à 17.35 | voir § 2 | voir § 2 | mécanisme |

Compléments. L'export donne aussi $x^{377}\le t$, $n_W\le x^{22,9}$ ([Ad1] : $x^{23,5}$) et, par `eventually_rank_le_rpow_of_lt_one_div_fiftytwo`, $t\le x^{400}$. Pour 16.10 (ii), seule une borne d'une autre forme a été vue (`NormSum.Compare.log_d_le` : $\log d\le2\log\mathrm{rd}_E$) ; 16.10 (iv) n'a pas été cherché. Dans 13.19, la première conclusion ($D^*\le\sigma\sum_ud^S_u$) n'est pas comparée.

**2. Les propositions 17.32 à 17.35 et l'hypothèse 17.2 (l'élagage).**

Dans [Ad1] : 17.32 est le lemme 17.1 de [Ad], démontré en six lignes (si un endomorphisme entier vaut $A$ sur $V_G$ et 0 hors de $S\supset G$, alors $\eta(M,G)\le\eta(\bar M,G)+v_l(A)\sum_G\mathrm{mult}$) ; 17.33 est un lemme de descente le long d'un morphisme d'algèbres de Hecke ; 17.34 déduit la borne de congruence (son hypothèse 17.24) de trois conditions, en **supposant** donnés les ensembles $S_i$ et des endomorphismes avec $A=\lvert\Gamma\rvert$ ; 17.35 est $d_j^0\le D_0$. L'existence des élagages n'y est donc pas démontrée non plus, et [Ad1] dit de son hypothèse 17.36 qu'elle « n'est pas démontrée ici ».

L'hypothèse 17.2 de [Ad] affirme trois choses. Leurs correspondants :

- *La somme des $\dim V_G$ à une place est au plus $d_j^0$* (17.34 (a)) : `TP.adm3`, avec égalité (`zeroSpaceRankAtPlace L j w = dZ0 L j` aux places tordues).
- *Il existe des élagages, avec un entier commun $a_0$.* L'entier est `Rows.Data.restRowsFiniteGroupCard`, l'ordre d'un groupe fini $\Gamma$ (`IdemAlg.card_eq` : c'est `Nat.card (G0g N)`). L'endomorphisme est `IntegralHeckeForms.AO` $=\lvert\Gamma\rvert\cdot e_O$, un idempotent de l'algèbre du groupe multiplié par l'ordre du groupe. `IntegralHeckeForms.GroupAlgebraIntegrality` réunit : l'intégralité de $\lvert\Gamma\rvert\cdot e$ dans $O[\Gamma]$ ; la commutation de $\Gamma$ aux opérateurs de Hecke ; et le fait que l'idempotent vaut 1 ou 0 sur chaque partie $\Gamma$-irréductible d'un espace propre de Hecke. Producteur : `IdemAlg.admALG_of_commG`, à partir de la seule commutation (`LiftLeaf.CommG`). Le réseau élagué est l'image par `AO` (`IntegralHeckeForms.FullRk` : elle engendre `V0`).
- *$\log a_0\ll x^C$* (17.34 (b) : $\log\lvert\Gamma\rvert\le C_1x^{C_1}L$) : `GZeroLogBound`, théorème : $\log\lvert\Gamma\rvert\le2fr^2\log(2Y)$ dès que $g_0,g_1\le2Y$.

Le coût de l'élagage est le terme $\log\lvert\Gamma\rvert$ de `TP.etaSum_le` (E28). L'origine de l'entier $a_0$, que [Ad] ne précise pas, est donc l'ordre d'un groupe fini dont un idempotent découpe la partie retenue. L'inégalité de 17.32 et le lemme 17.33 n'ont pas été trouvés comme énoncés autonomes de l'export.

**3. L'hypothèse 17.5 (comparaisons Hecke–Galois aux autres premiers).** Elle a trois volets. Ce qui est lu dans l'export :

- (ii), *semi-simplification résiduelle $\bar\rho\oplus\bigoplus_h\bar C_h$ avec $\bar\rho$ absolument irréductible de rang $r$ ; au-dessus de $g_0$, le complément évite la valeur de χ sur un générateur modéré* : `N.ResidualIrreducibleRankR`, qui dit les deux choses ($\bar\rho$ de rang $r$ irréductible sur la clôture ; pour $l\ne g_k$ et $v\mid g_k$, $\chi^1(\gamma_{0,v})$ n'est pas racine du polynôme caractéristique de $\bar\rho(\gamma_{0,v})$). `TruncatedSeriesCountingIdentities.SemisimpleDecomposition` donne la forme $r_\pi\cong\rho_\pi\oplus\bigoplus_{c=1}^t\chi^c$, en rang $n_V=r+t$, la notation de [Ad].
- (iii), première phrase, *aux places décomposées admissibles le polynôme de Hecke est celui de Frobenius* : troisième clause de `N.IsHeckeGalois` (avec la continuité et la semi-simplicité).
- (i), *modération aux premiers de niveau* : `HubX.DepthZeroG` (l'inertie sauvage y agit trivialement). *Non-ramification* : `HubX.MuUnr`, pour le caractère de torsion seulement.
- Tout est réuni dans l'enregistrement `UpperTheory.GalC.GaloisPreconditions` (dix-huit champs, dont `rhoBar`, `g3p`, `weight`, `block`, `muUnr`, `depthG`). Consommateur : `GalC.linkN_of_twGood_galoisPreconditions`, qui en tire `LinkN`, la borne de congruence (hypothèse 17.24 de [Ad1]). Producteur : `GalS.galois_preconditions_at_mem`, sous sept entrées nommées et `RecTExists`.

Non trouvés ou non lus : la pureté et les racines des chaînes de (iii) ($\alpha q^{(u-1)/2-a}$, $q^{-1/2}<\lvert\alpha\rvert<q^{1/2}$) ; les places-tests au-dessus d'un premier totalement décomposé ; les poids cristallins communs de (i) (candidat `JumpDictionary.WeightParam`, non lu) ; les caractères propres de l'inertie exceptionnelle (candidats `BlockCharParam`, `AdmissibleResidualTameEigenvalues`, dont seul l'en-tête est lu).

**Verdict.** Trou 12 : les cinq renvois ont un correspondant ; quatre sont appariés terme pour terme (16.10 (iii), (C9), 5.20, 13.12 avec 13.19), le cinquième par son mécanisme. Trou 13 : 17.2 appariée dans ses trois affirmations ; 17.5 appariée en partie. Bilan des hypothèses de [Ad] (E28) : 17.2 rejoint les appariées, 17.5 passe de « candidate » à « en partie ».

Limites : appariement d'énoncés, sans lecture de preuves ; `Loc.Good`, `bsH`, `InputSG`, `ResidualTameEigenvalueCondition`, `WeightParam`, `BlockCharParam` non dépliés ; la décharge des entrées nommées de `galois_preconditions_at_mem` et de `NLink.Hypotheses₂` sur le chemin du théorème final n'est pas relue ici ; la coïncidence de numérotation entre [Ad1] et les renvois de [Ad] est contrôlée sur douze numéros, pas sur les quatre-vingt-huit ; [Ad1] a pu changer entre le 27/11 et le 20/12.

~~~sh
python3 -IB tools/show.py export/out_sol GlobalTheory.EX.RankVal GlobalTheory.EX.TOv GlobalTheory.EX.nWv UpperTheory.T3.ShortNorm GlobalTheory.Mem.An.NormOne GlobalTheory.EX.BadOK --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol GlobalTheory.EX.rank_basic_bounds UpperTheory.BernoulliSumsFrobeniusOrbits.topsChoiceH Formalism.MainNotions.Lnk.ramShare_at_of Formalism.MainNotions.Lnk.matRealF_of
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.Lnk.RamRank_at Formalism.MainNotions.Lnk.MatSF Formalism.MainNotions.Lnk.MatRealF Formalism.MainNotions.Lnk.MatReal_at --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.IntegralHeckeForms.GroupAlgebraIntegrality Formalism.MainNotions.IntegralHeckeForms.AO Formalism.MainNotions.IntegralHeckeForms.FullRk Formalism.MainNotions.TwistedPlaces.adm3 PI.GZeroLogBound.Conclusion0 Formalism.BasicNotions.lam0 --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol GlobalTheory.IdemAlg.idem_integral GlobalTheory.IdemAlg.admALG_of_commG GlobalTheory.IdemAlg.card_eq GZeroLogBound
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.N.ResidualIrreducibleRankR Formalism.MainNotions.N.IsHeckeGalois GlobalTheory.HubX.DepthZeroG GlobalTheory.HubX.MuUnr --value | python3 -IB tools/squash.py
python3 -IB tools/fiche.py export/out_sol UpperTheory.GalC.GaloisPreconditions
python3 -IB tools/show.py export/out_sol UpperTheory.GalC.linkN_of_twGood_galoisPreconditions UpperTheory.GalS.galois_preconditions_at_mem
~~~

## E112. L'hypothèse 17.5 de [Ad], clause par clause : les conditions G1 à G4 de l'export, et ce qui appartient à un autre argument (appariement d'énoncés ; aucune preuve relue)

22 décembre 2026. Trou 13 de [PMC] ; suite de E111. Lus : `SumRepresentations.At.provisionFortyOne`, `At.G1`, `At.G4`, `At.Conclusion42`, `At.ConclusionZ`, `At.OLarge`, `provisionFirst` ; `UpperTheory.GalS.G2a`, `G3`, `G3a`, `ResidualCharpolyIndependent`, `DistinctAbsIrredConstituents`, `ResidualTameEigenvalueCondition`, `AutomorphicGaloisAdmissible`, `UnusedSlot55`, `Parts.HeckeGaloisFamilyProperties` ; les énoncés de `Parts.heckeGaloisFamilyProperties_of_admissible` et `Parts.crys_unram_of_lgc` ; `JumpDictionary.WeightParam`, `BlockCharParam` ; `Pass.TieInePoly` (début) ; `GalC.Tie4`, `GalC.CutGivesAlt` ; les champs `lam`, `c2`, `large`, `trip`, `same`, `good`, `bc`, `z` de `GaloisPreconditions`. Dans [Ad] : son § 17 en entier (état du 29/11). Dans [Ad1] : 17.24 à 17.36.

**1. Deux arguments différents pour les premiers $l\notin\{g_0,g_1\}$.**

- [Ad] (propositions 17.6 et lemmes 17.6a à 17.6c, corollaire 17.7, lemme 17.8) analyse les *chaînes* de caractères des représentations galoisiennes : il sépare les classes d'inertie modérée, supprime les étiquettes mauvaises par des éléments de l'algèbre du groupe à dénominateur borné, et il lui reste un terme $R_j^{\rm tw}$, admis (17.9). L'hypothèse 17.5 fournit ce qu'il faut à cette analyse.
- [Ad1] (17.25 à 17.36) suit trois pas : le défaut d'un réseau est borné par des nombres de congruence (17.25), ceux-ci par des longueurs de Fitting d'un module de cocycles (17.27, sous quatre conditions (F1) à (F4)), celles-ci par des longueurs de Selmer et des termes locaux (hypothèse 17.36, non démontrée). C'est la route de l'export : la table de l'hypothèse 17.36 est celle de `TP.AdmT` lue en E28 (nulle aux grands premiers hors d'un ensemble exceptionnel d'au plus $(N_T+2)(S_c+3\eta+t_r+8b/l_*+9)$ éléments ; $2Cfmb$ en $q$ et $d$ ; une borne polynomiale aux petits premiers), et les entrées publiées qu'il cite recoupent celles de `NLink.Hypotheses₂` (anneaux de Fontaine, Bloch–Kato, dualité et caractéristique d'Euler locales, réciprocité d'Artin).

Les clauses de 17.5 se partagent donc entre celles que les deux arguments ont en commun, qui ont un correspondant dans l'export, et celles qui ne servent qu'à l'analyse des chaînes.

**2. Les clauses communes.** Dans l'export, ce que l'on demande aux représentations $r_x$ attachées aux systèmes propres $x$ d'une composante $i$ tient en quatre conditions, réunies dans `GalS.Parts.HeckeGaloisFamilyProperties` (et dans `provisionFortyOne`) :

| Clause de 17.5 | Dans l'export | Accord |
|---|---|---|
| (i) *les traces appartiennent à l'algèbre de Hecke entière* | `At.G1` : pour tout $g$ et tout $k$, le $k$-ième coefficient du polynôme caractéristique de $r_x(g)$, comme fonction de $x$, est un élément d'une sous-algèbre | même énoncé ; c'est aussi (F1) de [Ad1] |
| (i) *cristallines au-dessus de $l$, à poids étiquetés communs* | `GalS.G2a` : pour $l\ne g_0,g_1$ et $w\mid l$, `IsCrysW` et sauts de Hodge–Tate égaux à `locAutHodgeTateWeightsLevelZero`, indépendants de $x$ | terme pour terme, y compris l'exclusion de $g_0,g_1$ |
| (i) *non ramifiées hors de $l$ et des places exceptionnelles* | `At.G4` : `UnramAt (r x) w` hors des places au-dessus de $l$, de `S` et de `Q` | terme pour terme |
| (i) *modérées aux premiers de niveau* | `HubX.DepthZeroG` (E111) | même énoncé |
| (i) *coefficients des polynômes d'inertie aux premiers de niveau* | `ResidualTameEigenvalueCondition` : pour $l\ne g_k$ et $v\mid g_k$, le polynôme caractéristique résiduel d'un générateur modéré est le produit sur les racines du type local, et la conjugaison par un Frobenius l'élève à la puissance $g_k$ | forme résiduelle seulement |
| (ii) *même semi-simplification résiduelle dans une composante* | `GalS.ResidualCharpolyIndependent` : le polynôme caractéristique de la réduction de $r_x(g)$ ne dépend pas de $x$ | même énoncé (Brauer–Nesbitt) |
| (ii) *$\bar\rho$ absolument irréductible de rang $r$ ; condition au générateur modéré au-dessus de $g_0$* | `N.ResidualIrreducibleRankR` (E111) | terme pour terme |
| (iii) *aux places décomposées, polynôme de Hecke = polynôme de Frobenius* | `N.IsHeckeGalois`, troisième clause (E111) | même énoncé |

`G3` ajoute une condition que [Ad] n'énonce pas ainsi : `DistinctAbsIrredConstituents` (constituants absolument irréductibles et deux à deux non isomorphes, pour $l\notin\{g_0,g_1\}$). C'est ce qu'il faut pour la surjectivité résiduelle conjointe (F3) de [Ad1].

Producteurs. `Parts.crys_unram_of_lgc` déduit `G2a` et `G4` de `IsHeckeGaloisQ` : la cristallinité et la non-ramification viennent de la compatibilité local-global. `Parts.heckeGaloisFamilyProperties_of_admissible` déduit les quatre conditions de `GalS.AutomorphicGaloisAdmissible`, qui est l'énoncé d'existence des représentations galoisiennes attachées aux représentations automorphes cuspidales autoduales conjuguées et algébriques régulières, avec compatibilité à toutes les places : l'entrée publiée que [Ad1] cite. Chez [Ad] ce sont des hypothèses ; dans l'export, des conséquences de cette entrée.

Un détail : `provisionFirst` contient un emplacement `CuspidalGaloisUnramified'`, défini par `UnusedSlot55`, qui vaut `True`. La condition qu'il portait a été vidée.

**3. Les clauses propres à l'analyse des chaînes.** Aucun correspondant n'a été trouvé pour :

- (i) *aux groupes d'inertie exceptionnels hors de $l,g_0,g_1$, les caractères propres sont 1 ($r$ fois) et χ ($t$ fois)* ;
- (ii) *les bonnes étiquettes contiennent la chaîne désignée ; une étiquette retenue avec une droite globale en χ est bonne* ;
- (iii) *module de $C_0$, racines $\alpha q^{(u-1)/2-a}$ des chaînes avec $q^{-1/2}<\lvert\alpha\rvert<q^{1/2}$* (pureté), et *places-tests au-dessus d'un premier totalement décomposé*.

Ce que l'export permet d'affirmer : aucune des quatre conditions G1 à G4, aucun des dix-huit champs de `GaloisPreconditions` lus (quinze sur dix-huit), ni `AutomorphicGaloisAdmissible`, n'est une condition archimédienne sur les valeurs propres de Frobenius, et aucun ne parle de chaînes. Chez [Ad], ces clauses servent aux lemmes 17.6a à 17.6c ; l'argument de [Ad1] et de l'export n'a pas ces lemmes. Ce n'est pas la preuve qu'aucune démonstration de l'export n'utilise la pureté : une recherche par nom ne le montrerait pas, et je ne l'ai pas établi.

**Verdict.** L'hypothèse 17.5 se sépare en deux. Huit clauses, communes aux deux arguments, ont un correspondant dans l'export, sept avec le même énoncé et une sous forme résiduelle ; elles y sont des conséquences d'une entrée publiée, non des hypothèses. Trois clauses n'ont de rôle que dans l'analyse des chaînes de [Ad], que ni [Ad1] ni l'export ne suivent. Avec E111 (17.2), la comparaison demandée par le trou 13 est faite. Bilan des hypothèses de [Ad] : 17.5 passe à « appariée pour sa partie commune ».

Limites : énoncés lus, aucune preuve ; le type du témoin de `G1` n'est pas relu (la sous-algèbre attendue est `NData.T i`, sous-algèbre de $X_i\to O_i$) ; `GaloisPreconditions.what₂`, `adm` et `nct` non dépliés ; `RelW`, `IsCrysW`, `CuspA`, `IsBCV` non dépliés ; la condition (F2) de [Ad1] (application de type Ribet) n'est pas cherchée ; la table de 17.36 est comparée à la lecture de E28, sans relecture.

~~~sh
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.SumRepresentations.At.provisionFortyOne Formalism.MainNotions.SumRepresentations.At.G1 Formalism.MainNotions.SumRepresentations.At.G4 UpperTheory.GalS.G2a UpperTheory.GalS.G3 UpperTheory.GalS.G3a UpperTheory.GalS.ResidualCharpolyIndependent UpperTheory.GalS.DistinctAbsIrredConstituents --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol UpperTheory.GalS.Parts.HeckeGaloisFamilyProperties UpperTheory.GalS.AutomorphicGaloisAdmissible UpperTheory.GalS.ResidualTameEigenvalueCondition UpperTheory.GalS.UnusedSlot55 GlobalTheory.IndefiniteRowSideFullHecke.JumpDictionary.WeightParam --value | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol UpperTheory.GalS.Parts.heckeGaloisFamilyProperties_of_admissible UpperTheory.GalS.Parts.crys_unram_of_lgc
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.SumRepresentations.provisionFirst UpperTheory.GalC.Tie4 UpperTheory.GalC.CutGivesAlt GlobalTheory.CoefDuty.Large GlobalTheory.PtCore.TriplesGood --value | python3 -IB tools/squash.py
~~~

## E113. La borne d'indice par une marche sur les orbites : (I1) démontrée à partir de `RestWalk` (démonstration à la main ; énoncés lus sur l'export)

22 décembre 2026. Trou 18 de [PMC] ; suite de E104. Lus, avec leur valeur : `Formalism.MainNotions.G.LatticeSystems.RestWalk`, `RestJ`, `walk_clause`, `walk_allBut_bound` (énoncé seul) ; `SelectionLemmas.prodIdeal`, `monoN`, `tau`, `esymmOn` ; `G0.AllButLE`, `G0.vertexLabel`.

**1. Les énoncés.** `RestWalk` donne un système de réseaux $L(\sigma)$, $\sigma:\mathcal V\to\{\text{base},\text{boule},\text{dual}\}$, avec six propriétés : $L(\text{base})=M$ ; dual ⊆ base ⊆ boule en chaque orbite ; $\varpi^{t_v}$ envoie boule dans base et base dans dual ; $y_v$ envoie boule dans dual ; et l'étape élémentaire, pour toute partie non vide $B$ : $p^{D+1}L_B\subseteq\sum_{v\in B}y_v(L_B^{\,v:\text{boule}})+\operatorname{span}C_B$, $|C_B|\le d\prod_B\kappa_v$. La conclusion de `walk_clause` est `AllButLE` : $p^{\tau+\beta S}M\subseteq P+\operatorname{span}C$ avec $|C|\le\lfloor d\,m^{\beta+1}e_{\beta+1}(\kappa)\rfloor$, $\tau=\sum_vm(t_v+D+1)$, et $P$ engendré par les $p^{\sum_{v\notin B}S_v}\prod_{v\in B}y_v^m(M)$.

**2. Un point vérifié.** Dans l'étape élémentaire, la somme porte sur $v\in B$ et non sur toutes les orbites : l'affichage par défaut de `show.py` masque le type du second indice du supremum ; `--explicit --max 900000` le montre (`Membership.mem … B v`). La démonstration en dépend.

**3. La démonstration.** Elle est dans [PMC], B.1 (lemme de la marche). Un état est une partie $B$ de $\beta+1$ orbites en cours avec un avancement $\alpha\in[0,m)^B$ ; on applique l'étape élémentaire à $L_B$ ; chaque terme $y_vb_v$ fait avancer l'orbite $v$ d'un cran, et une orbite arrivée à $m$ est remplacée par la suivante. Le poids en $\varpi$ est $2t_v$ par pas intérieur, $t_v$ à l'entrée et à la sortie ; il y a au plus $nm-\beta$ pas, chacun coûtant $p^{D+1}$ ; les exceptions sont indexées par les états, d'où $m^{\beta+1}e_{\beta+1}(\kappa)$.

**4. Limite.** Je n'ai pas comparé cette démonstration à celle de l'export (`walk_allBut_bound`, 70 000 lignes dominées) ; elle redonne ses constantes.

Commande : `python3 -IB tools/show.py export/out_sol Formalism.MainNotions.G.LatticeSystems.RestWalk --value | python3 -IB tools/squash.py`.

## E114. Le décompte $3C+13$ refait ; la hauteur de colonne est le poids ; les hypothèses de rareté à leur source (calcul à la main ; énoncés lus sur l'export)

22 décembre 2026. Trou 19 de [PMC]. Lus : `SmallOrderPrimeLosses.WindowsD`, `LossBoundsEventually`, `joint_discriminant_eventually`, `ExcessAndPrimeLogSumUnitBounds`, `ExplicitLossAndPrimeLogSumBounds`, `tDetD`, `tOutD`, `tSecondD`, `lhsW`, `badPrimeLogWeightedCount`, `size_core` ; `PrimeWindowSizeBounds.Par` (22 champs), `Windows`, `LargeX`, `sg`, `unitU`, `ParametersHyp`, `FirstHyp`, les neuf termes `tFloors` … `tPrLow` et leurs bornes `SizeFloors` … `SizePrLow` ; `LErr.aTx`, `bTx`, `bpTx`, `XpTx`, `XppTx`, `wppTx` ; `DeficitSplitLemmas.flF`, `loF` ; `G.fill`, `G.Inst` (9 champs), `Refill.inst`, `Refill.offC`, `offC_top` ; `ChW_at`, `ChBadp_at`, `ChBad_at`, `ChTT_at`, `G.Sig`, `G.ioP`, `G.Sv`, `G.Cand`, `G.MeanKappaBound`, `LinkG_at` ; `AuxBlock8.WReq`, `admW`, `WeightVectorExists`, `PointsLemma`, `adm1`.

**1. D'où vient 13.** La conclusion fine est $S-\Gamma\le(2\log4\cdot C+13\sigma)\,n_Tmb$ avec $\sigma=100Kx^{4\varepsilon-1}$ (`sg`). Le membre de gauche est majoré par onze termes (`tDetD`) ; dix sont $\le\sigma U$, et `tPrHigh` est $\le(2\log4\cdot C+3\sigma)U$. Comme $2\log4<3$ et $\sigma\le1$, on obtient $3C+13$.

**2. Le calcul.** Les tailles sont $b=e^{x^\varepsilon}$, $a=xb$, $X'=e^{x^{\varepsilon/3}}$, $b'=a/X'$, $w''=b'/(xn)$, $X''=xnX'$. Les onze majorations sont refaites à la main dans [PMC], B.4, avec les fenêtres (`Windows`) et les trois inégalités de `LargeX`. Le seul terme qui ne soit pas petit est $X'\cdot C\,b'/x=Cb$ : la perte $b'/x$ par sommet, sommée sur les premiers $p<X'$.

**3. Le décalage.** `Inst.off_top` est un champ de la structure `G.Inst`. Dans l'instance de la preuve, `Refill.offC L j z = wPl D j z −` ($b$ si $z$ est un sommet), donc $\phi_j(z)=w_j(\tau_z)$, et la borne est la fenêtre `SizeData₂.win_top` (champ 47). `kinkHH` est alors démontré dans [PMC], B.6.

**4. Les raretés.** Second genre : l'hypothèse est `WReq`, mot pour mot, sur le vecteur de poids choisi (`admW`) ; son existence est `WeightVectorExists`, par `weight_condition_of_mean_excess` (non relu). Colonnes mauvaises : `ChBadp_at`, mot pour mot. Premier genre : `FirstHyp`. Perte d'indice : `G.ioP` $=2\sigma_p\max S_v$ et $S_v\le2mN_va/p$ (clause de `LinkG_at`).

**5. Limites.** Je n'ai lu ni le calcul de moyenne qui donne le vecteur de poids, ni la source de `ChosenBadp`. Les onze majorations sont les miennes ; l'export les certifie séparément (`size_floors_bound`, etc.), par des preuves que je n'ai pas lues.

## E115. Les corrections $F$ et $E$ : formules explicites, compensation de l'accouplement final, comparaison local-global (énoncés lus ; une déduction d'une ligne)

22 décembre 2026. Trou 21 de [PMC]. Lus : `L2.G.Adm2InU.famU` (énoncé), `TwistedPeriodAdmissible` ; `LocalQuadraticParts.adm2` ; `WeilJacquetShalikaLaw.Serv`, `ServF`, `kernel_valuation_served` (énoncé et début de preuve), `lowS`, `lowS_eq_lowFE` ; `GlobalTheory.TwU.CmpLite` ; `SizeData₂.FDef`, `EDef`, `gTypes` ; `Fval`, `FvalP`, `FInert`, `FOrb`, `Eval`, `EatT`, `EatG`, `EatD`, `EatC`, `EatI`.

**1. Formules.** $F$ et $E$ sont des champs de `SizeData₂`, fixés par `FDef` et `EDef` : $F_j(w)=$ `FvalP L j p_w`, $E_{u,j}(w)=$ `Eval`. Tableau dans [PMC], B.8. Hors du premier auxiliaire, $E$ contient $v_p(D_\Gamma)$ ; aux premiers de type et au ramifié, $E$ contient $F$.

**2. Compensation.** `kernel_valuation_served` conclut `ColGe … (totS …)` avec `totS` $=\sum_j\mathrm{gainS}_j+\mathrm{lowS}$ et `lowS` $=\sum_j(F_j-E_{u,j})+\mathrm{sp}\cdot v_{D\Gamma}$, où $\mathrm{sp}=1$ dans `Serv`. `TwistedPeriodAdmissible` donne une période de valuation $\ge-e_wv_{D\Gamma}$. La somme est $e_w\sigma_w$, qui est la borne de `adm2`.

**3. `CmpLite`.** Quatre clauses : accord à l'étage 0, compatibilité aux relèvements, rationalité, transfert de valuation à l'étage $m$. La déduction « composition ⟹ service » tient en trois lignes ([PMC], B.8).

**4. Limite.** Le corps de `famU` et `TupleLatticeValuation` ne sont pas lus : je n'ai pas vérifié que l'exposant de la composition est bien $\sum_jg_j+\mathrm{lowS}$ sur l'instance.

## E116. Le transport de Hecke : (M) et le caractère de pas, le passage aux classes, l'intégralité des coefficients (appariement à [Ad1] ; deux démonstrations vérifiées)

22 décembre 2026. Trou 23 de [PMC]. Lus : `FormalGroupSystem.adm5`, `adm6` ; [Ad1], `sec11_lifts.tex`, définitions 11.7, 11.9, 11.23, lemmes 11.24 à 11.26, propositions 11.27, 11.28, 11.31, 11.32, théorème 11.33, avec leurs démonstrations.

**1. (M).** `adm5` : $\Theta_j(L,L')=u^{\mathrm{len}}u'^{\,\mathrm{len}'}p^{-(n'_v/2)\mathrm{volE}}\cdot\Xi_v(\mathrm{ind})$, $u,u'$ de valuation nulle. C'est la proposition 11.28 de [Ad1]. Sa démonstration passe par le caractère de pas (11.23), la valuation $\operatorname{ord}_p\mu_{j+1}(\pi_v)=\mu_v(j+1)$ (11.25, vérifiée), l'idèle déterminant (11.26), la proposition (N1) (11.27, vérifiée), le volume (11.21) et la linéarité en l'indicatrice (11.20, **non vérifiée**).

**2. Classes.** `adm6` est l'identité « sommer les arêtes par l'une ou l'autre extrémité », pour toute φ invariante. Démontrée dans [PMC], B.10, par le décompte des orbites d'arêtes.

**3. Coefficients.** Théorème 11.33 de [Ad1], dont la numérotation est celle que cite [Ad]. Démonstration vérifiée et transcrite dans les notations de [PMC] ; j'y remplace l'étape 4 par une minoration plus courte (le seul terme $a=1$ suffit, pour tout $r\ge1$).

**4. Limites.** Je n'ai pas vérifié que les objets de [Ad1] (réseaux, longueurs, `Ξ_v`) sont ceux de l'export au-delà de la forme de `adm5` ; ni la proposition 11.20.

## E117. La relation (9.5) : la série β en hauteur 2, d'après [Ad1] (démonstration relue ; trois pas sur quatre vérifiés)

22 décembre 2026. Trou 22 de [PMC], en partie. Lus : [Ad1], `sec8_gain.tex`, lemmes 9.1 et 9.2, théorèmes 9.3 et 9.4, proposition 9.5, avec leurs démonstrations.

**1. L'énoncé.** Proposition 9.5 : si β vérifie les trois propriétés du théorème 9.3 et si $U$ est entière, $\exp(-\sum\beta)\,U$, à l'échelle $\varpi$, est dans la classe $\mathcal C(h_\upsilon)$. L'étape intermédiaire, $\exp(-\sum\beta)(\varpi X)=\exp(-\frac{\varpi^{p+1}}ph_\upsilon)\cdot V$, est `RestGc` mot pour mot ([PMC], B.9).

**2. Vérifié.** Le lemme de Dwork à plusieurs variables (9.1 (i)) ; les valuations du changement d'échelle ($\frac1{p-1}-1$ pour $i=j=0$, $\ge\frac1{p-1}+p-2$ sinon) ; $\lambda\equiv T+T^{p^2}$ et $\mu\equiv\sum(-1)^lT^{p^{2l}}$ modulo $p$ ; l'appartenance finale à la classe.

**3. Lu sans tout refaire.** Le théorème 9.3 ($\beta\simeq Q_{c,\sigma c}$), en cinq étapes.

**4. Restent** pour le trou 22 : le théorème de flot ; l'identité `XMid` et la dualité (passage des jets aux réseaux ; [Ad1], 11.34 à 11.40, où la position impaire est une hypothèse (N2)).

## E118. La marche sur les orbites : la démonstration de l'export est la même, état pour état (réserve de E113 levée)

22 décembre 2026. Trou 18 de [PMC]. E113 démontrait (I1) à la main sans avoir lu la preuve de l'export.

```sh
python3 -IB tools/query.py export/out_sol deps Formalism.MainNotions.G.LatticeSystems.walk_allBut_bound
python3 -IB tools/show.py export/out_sol Formalism.G0.WalkSharp --value --max 12000
P=Formalism.G0.WalkSharpP
python3 -IB tools/show.py export/out_sol $P.idx $P.accT $P.expo $P.top --value
python3 -IB tools/show.py export/out_sol $P.accT_step $P.accT_move $P.accT_stop_le $P.accT_le $P.expo_step $P.expo_move $P.card_idx $P.enter_positionAt
```

**1. La chaîne.** `walk_allBut_bound` applique `G0.Top.walkSharp`, c'est-à-dire l'énoncé abstrait `G0.WalkSharp`, prouvé par `G0.WalkSharpP.main` (poids dominé 45 209). L'énoncé abstrait porte sur un anneau commutatif et un module quelconques, avec quatre exposants : $a_v$ (boule vers base), $b_v$ (base vers dual), $c_v$ (boule vers dual), $c_0$ (étape élémentaire). L'étape élémentaire n'est demandée que pour $|B|=\beta+1$, et la somme y porte sur $v\in B$ (vérifié avec `--explicit`). Conclusion : `AllButLE` avec $\sum_{|B|=\beta+1}m^{\beta+1}g_B$ exceptions et l'exposant $\sum_v(a_v+b_v+(m-1)c_v+mc_0)+\beta S$ ; puis (I2).

**2. Les états.** `idx m B` $=\prod_{u\in B}[0,m)$, de cardinal $m^{|B|}$. `expo` et `accT` distinguent trois cas pour une orbite $u$ : d'indice $<\max B$ et hors de $B$ (finie : exposant $m$, coût $a_u+b_u+(m-1)c_u+mc_0$) ; dans $B$ (en cours : exposant $i_u$, coût $b_u+i_u(c_u+c_0)$) ; sinon (intacte : 0). Ce sont les états $(B,\alpha)$ de E113 et son poids $w$.

**3. Les pas.** `accT_step` : avancer $v\in B$ coûte $c_v+c_0$. `accT_move` : si $i_v+1=m$, $v$ sort de $B$ au coût $a_v+c_0$ et l'orbite $w$ d'indice $\max B+1$ entre au coût $b_w$. `accT_stop_le` : l'arrêt, quand il n'y a plus d'orbite intacte. Les exceptions sont comptées par réunion sur les états (`Finset.card_biUnion_le`).

**4. L'instanciation.** `walk_allBut_bound` prend $\pi=\varpi$, $a=b=t$, $c=2t$, $c_0=2(D+1)$, $S\mapsto2S$ : l'exposant est $2\tau+2\beta S$ en $\varpi$, soit $\tau+\beta S$ en $p$.

**5. Écarts.** L'export compte $c_0$ pour $nm$ pas ; la marche en fait au plus $nm-\beta$. Il garde $c_v$ distinct de $a_v+b_v$. Aucun effet sur les constantes de `walk_clause`.

## E119. La linéarité du noyau en l'indicatrice : [Ad1] 11.19 et 11.20 vérifiées, et retrouvées dans l'export (`modelXi`, `movesCompose`) (réserve de E116 levée)

22 décembre 2026. Trou 23 de [PMC]. Lus : [Ad1], `sec11_lifts.tex`, définition 11.17, propositions 11.18 et 11.20, lemmes 11.16, 11.19 et 11.21 ; `sec7_chain.tex`, lemmes 7.3 (formule du triple), 7.4 (idempotent) et 7.5 (indépendance du chemin), avec leurs démonstrations.

```sh
python3 -IB tools/query.py export/out_sol refs Formalism.MainNotions.FormalGroupSystem.adm5
python3 -IB tools/show.py export/out_sol Formalism.L2.G.Pend.XiEx Formalism.L2.G.Pend.IsXi --value --max 9000
python3 -IB tools/show.py export/out_sol Formalism.L2.G.Pend.condition_iff_additive_maps GlobalTheory.XiGen.xiEx_theta_general
G=Formalism.MainNotions.GL3Theta
python3 -IB tools/show.py export/out_sol $G.modelXi $G.movesCompose $G.volP $G.YP $G.EqOff $G.EqOffSplit $G.SplitP --value --max 7000
python3 -IB tools/show.py export/out_sol Formalism.L2.PairingIndexBounds.Rec.model_at_split_places_holds Formalism.L2.PairingIndexBounds.Rec.split_place_moves_compose
```

**1. [Ad1], 11.20.** Démonstration vérifiée ligne à ligne et transcrite dans [PMC], B.10 : modèle fini $X\oplus Y$ autour de $\Lambda_0$, application injective $\mathcal S$ des fonctions sur $X$ vers les fonctions thêta, $\theta_i=k_i\mathcal S(\mathbf 1_{X_i})$, puis $I_{\Lambda_i\to\Lambda_l}\mathcal S(\mathbf 1_{X_i})=(\operatorname{vol}Y_i/\operatorname{vol}Y_l)^{1/2}\mathcal S(\mathbf 1_{X_l})$. **Coquille** dans [Ad1] : la relation entre les constantes y est écrite avec l'exposant $-\frac12$ ; c'est $k_i\operatorname{vol}(Y_i)^{1/2}=k_l\operatorname{vol}(Y_l)^{1/2}$. La conclusion énoncée est la bonne.

**2. [Ad1], 11.19.** Indépendance du chemin pour des paires qui varient en une place décomposée. Refaits : le point (i) de la formule du triple, et le calcul en $w$ avec l'idempotent $(1,0)$. Lus sans tout refaire : les points (ii) à (iv), le lemme de l'idempotent adapté à deux réseaux (cas inerte par récurrence sur le rang) et la factorisation selon les premiers.

**3. Dans l'export.** `GL3Theta.modelXi D` est l'énoncé du pas 3, avec $\Xi=k_0\mathcal S$ : $I_{\Lambda_0\to\Lambda}\vartheta=\operatorname{vol}_P(Y_0,Y)^{-1/2}\,\Xi(\mathbf 1_{Y_P(L,L')})$, où `volP` $=[Y:Y_0\cap Y]/[Y_0:Y_0\cap Y]$. `GL3Theta.movesCompose D` est l'indépendance du chemin, pour des paires qui ne diffèrent qu'aux places décomposées (`EqOffSplit` : un multiplicateur dont tous les diviseurs premiers sont décomposés). Tous deux démontrés pour tout $D$ (`model_at_split_places_holds`, `split_place_moves_compose`), sur le chemin (poids dominés 17 028 et 29 977).

**4. Le raccord à `adm5`.** `xiEx_theta_general` (poids 237 381) prend `modelXi` et `movesCompose` en hypothèses et conclut `XiEx` pour la série de la preuve. `XiEx` $=\exists\,\Xi$, `IsXi`, et `IsXi` a le second membre de `adm5` : mêmes $u$, $u'$, `len`, `volE`, `ind`. `condition_iff_additive_maps` et `invariance_iff_additive_maps_exist` : `adm5` $\iff\forall v,j$, `XiEx`.

**5. Limites.** Le fait que $\Theta(\Lambda)$ est une droite est cité (classique). Je n'ai pas comparé `len`, `volE`, `ind` aux objets de [Ad1] au-delà de leur place dans la formule.

## E120. Le vecteur de poids : calcul de moyenne refait, à partir de la clause de moyenne du théorème I (trou 19 réduit)

22 décembre 2026. Trou 19 de [PMC]. E114 laissait ce calcul non relu.

```sh
A=Formalism.MainNotions.AuxBlock8
python3 -IB tools/show.py export/out_sol $A.Pf.MeanEx $A.Pf.ZZ $A.WReq $A.WeightVectorExists $A.Pf.weight_condition_of_mean_excess --value --max 4500
python3 -IB tools/show.py export/out_sol $A.Pf.meanEx_of $A.Pf.ZZ_le $A.Pf.sum_Sig_le $A.Pf.sum_kapv_le $A.Pf.sum_Nv_le $A.Pf.sum_cand_le $A.Pf.sum_box_product_eq_mean
python3 -IB tools/fiche.py export/out_sol $A.Pf.NumMean
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.G.MeanKappaBound Formalism.MainNotions.G.meanLoc Formalism.MainNotions.G.kapLoc Formalism.MainNotions.G.kapIIf Formalism.MainNotions.G.box Formalism.MainNotions.G.winA Formalism.MainNotions.G.winB --value
python3 -IB tools/show.py export/out_sol $A.adm8 Formalism.MainNotions.G.Joints.type_one_hypothesis_of_bounds Formalism.MainNotions.flipOneThree.Conclusion2 Formalism.MainNotions.G.KapIDef --value --max 5000
```

**1. `weight_condition_of_mean_excess` est une ligne.** `MeanEx` $=$ ($\sigma\ge0$) et ($\exists(a,b)$ dans les boîtes, $Z(a,b)\le\frac14x^{-9}$), où $Z=\sum_p\frac{\log p}p(\mathbf 1_{\sigma_p>\theta}+\sigma_p)$ (`Pf.ZZ`). La déduction de `WReq` est $2\cdot\mathbf 1+4\sigma\le4(\mathbf 1+\sigma)$. Le calcul est dans `meanEx_of`.

**2. Le calcul, en cinq pas** ([PMC], B.4) : moyenne d'une part sur la boîte, égale à la moyenne locale parce que la boîte est un produit (`sum_box_product_eq_mean`) et $\le N_vx^{-12}$ (`MeanKappaBound`) ; somme sur les orbites, $\sum N_v\le n_T$ (`sum_Nv_le`), d'où $\mathbb E[\sigma_p]\le mn_Tx^{-12}$ (`sum_Sig_le`) ; Markov (`ZZ_le`) ; $\sum_{p<X'}\frac{\log p}p\le L(2+L)$, $L=x^{\varepsilon/3}$ (`sum_cand_le`) ; choix d'un couple sous la moyenne.

**3. Les entrées.** `MeanKappaBound` (`Conclusion2`) vient de `adm8` et de `NumMean` (`slopeEstimate_of_lemmaB_slopeLine`) : pour $p\ge p_0$, moyenne locale de $\kappa_{\rm I}\le C_mN_vN_1x^{-A/2}\le N_vx^{-12}$ ; pour $p<p_0$, $\kappa$ est la constante $\min(1,\kappa_{\rm II}N_vr_G^2kx^{-A})$. `adm8` vient du théorème I : `flipOneThree.Conclusion2` fournit $\kappa\ge0$, de moyenne $\le C\,|TT|\,N_1/Y$, pour lequel `LPprime` vaut dès que $t\ge t_{\rm I}$ ; `KapIDef` définit $\kappa_{\rm I}$ comme la borne inférieure des taux admissibles. La borne de moyenne fait donc partie de l'énoncé certifié C23.

**4. `NumMean`.** Sept champs : `kII`, `kI`, `second_level_lt_good_bound`, `Gp`, `winA`, `winB`, `tot`. Le dernier est $(x^\varepsilon+1)\,m\,n_T\,x^{-12}\cdot L(2+L)\le\frac14x^{-9}$. Certifiée pour $x$ grand (`numMean_ev`, à partir de `SizesAt` et de `adm5` avec $\delta=\varepsilon/48$). Non refaite à la main.

**5. Reste** du trou 19 : le choix des colonnes (`ChosenBadp`).

## E121. Le choix des colonnes : `ChosenBadp` déduit en une ligne, et la proposition 5.20 de [Ad1] vérifiée (trou 19 comblé)

22 décembre 2026. Trou 19 de [PMC]. E120 laissait ce point.

```sh
M=Formalism.MainNotions
python3 -IB tools/show.py export/out_sol $M.ChBadp_at $M.ChBad_at $M.ChTT_at $M.badTops $M.largeOrderResiduePrimes $M.DesignChoices --value --max 6000
python3 -IB tools/show.py export/out_sol $M.Lnk.chosenBadp_of_old Formalism.L2.GlobalTheoryTheory.Places.mertens
python3 -IB tools/show.py export/out_sol $M.G.IsGoodOrbit Formalism.G0.GoodOrbitIntervalTileCondition $M.G.KG $M.G.hG $M.G.goodU $M.G.orbitSmallMultiplicity $M.G.orbitWindowCount --value
python3 -IB tools/show.py export/out_sol UpperTheory.BernoulliSumsFrobeniusOrbits.topsChoiceH
```

**1. La déduction.** `chosenBadp_of_old : 0 ≤ Cb → ChosenTT → ChosenBad Cb → ChosenBadp`. `ChBad_at` : $\sum_{p\in\mathcal P}\frac{\log p}p\#\mathrm{badTops}(p)\le4C_bx^{-2}\delta_1n\sum_{p\in\mathcal P}\frac{\log p}p$ ; `ChTT_at` : $\frac12\delta_1n\le n_T\le2\delta_1n$ ; `mertens` : $\sum_{p<y}\frac{\log p}p\le2\log y$. D'où $16C_bx^{-2+\varepsilon/3}n_T\le n_Tx^{-2+\varepsilon}$ pour $x$ grand. $\mathcal P$ = `largeOrderResiduePrimes` : $p<X'$, classe inerte, $h_p$ d'ordre $\ge x^{\varepsilon/4}$. `ChosenBad` et `ChosenTT` sont des clauses de `DesignChoices`.

**2. La source.** [Ad1], proposition 5.20 (choix de l'ensemble des sommets), appariée en E111 à `topsChoiceH`. Démonstration vérifiée : ensemble aléatoire, probabilité $\delta_1$ sur $A_0$ et $\frac34\delta_1$ ailleurs ; taille et parts par Tchebychev ; pour une orbite, conditionnée par $t\in T$, les trois conditions de bonne orbite échouent avec probabilité $\le x^{-2}$, $x^{-3}$, $2x^{-3}$ ; Markov avec le facteur 4. Rédigée dans [PMC], B.4.

**3. La définition de bonne orbite** ([Ad1], 5.19) est celle de l'export terme pour terme : `IsGoodOrbit` = `GoodOrbitIntervalTileCondition` = trois conditions (fenêtres de $L_2$, fenêtres de $G'$, tuiles), avec $K=\lceil8(h+2)/\varepsilon\rceil$, $h=2+8\varepsilon$, $r=K+1$, $u=\lceil1/\delta_1\rceil$, $M_0=\lceil(h+3)\log x\cdot10^{6r+1}\rceil$, $N_1=\lceil\max(6eG'\delta_1,(h+3)\log_2x)\rceil+1$.

**4. Limites.** La démonstration de `topsChoiceH` dans l'export n'est pas lue : la vérification porte sur le texte de [Ad1]. Les inégalités « pour $x$ grand » ne sont pas chiffrées.

## E122. L'exposant sur l'instance : `TupleLatticeValuation` ne porte que sur les places inertes d'ordre pair ; la clause de bornes basses, et son arithmétique refaite (trou 21 comblé)

22 décembre 2026. Trou 21 de [PMC]. E115 laissait l'égalité entre l'exposant de la composition et $\sum_j(g_j+F_j-E_{u,j})+v_{D\Gamma}$.

```sh
W=Formalism.MainNotions.WeilJacquetShalikaLaw
python3 -IB tools/show.py export/out_sol $W.TupleLatticeValuation $W.LatticeGrowthAtPlace $W.lowS Formalism.BasicNotions.GIdx Formalism.BasicNotions.HNeZero --value --max 900000 | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.G.Joints.unit_bound_of_sum_over_primes GlobalTheory.TwU.SiteSys.sysTw_sites GlobalTheory.TwU.SiteAdm --max 900000 | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol GlobalTheory.SecondOrbits.places_off_first_orbits GlobalTheory.T.local_model_bound_place_over_second_embedding GlobalTheory.T.low_term_le_second_real_place_bounds --max 900000 | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol Formalism.BasicNotions.EatI Formalism.BasicNotions.EatX Formalism.BasicNotions.FInert Formalism.MainNotions.OrbitPlaces.errF Formalism.MainNotions.OrbitPlaces.topsOrb Formalism.BasicNotions.lpFeasible --value
```

**1. Le domaine.** `TupleLatticeValuation` est quantifié sur les places $w$ munies de `GIdx` : $p\ge5$ premier, classe inerte, `HNeZero`, hors du niveau, $p\nmid T$. Et `HNeZero` dit que l'ordre de $h_p$ est **pair** (pas seulement $h_p\ne0$). Les autres lignes du tableau de $F$ et $E$ (E115) ne passent donc pas par cet énoncé.

**2. La chaîne.** `LatticeGrowthAtPlace` (valuation $\ge\sum_jg_j+\mathrm{low}$ sur `G.NP`) vient de `unitBoundAtTwistedPlaces` (`first_in_local_models`), lui-même conclusion de `unit_bound_of_sum_over_primes` à partir d'un système admissible et de bornes basses : des $\mathrm{Fn}(v,j)$ aux places hors de l'image des représentants, avec `LowAt` et $\mathrm{low}\le\sum_j\sum_v\mathrm{Fn}(v,j)-\sum_{l<m}d_\Gamma(l)$. `sysTw_sites` les fournit par trois lemmes : `places_off_first_orbits` (ces places sont les orbites du second plongement : $n'=n_P$, aucun sommet, en bijection avec les représentants) ; `local_model_bound_place_over_second_embedding` ($\mathrm{Fn}=\mathrm{FOrb}-\mathrm{errF}$ si $p\le X''$) ; `low_term_le_second_real_place_bounds` (l'inégalité entre nombres).

**3. L'inégalité, refaite à la main** ([PMC], B.8, lemme des bornes basses). $F_j=F^A_j+F^B_j$ selon le plongement ; $E_{u,j}=v_{D\Gamma}+\max(0,F^A_j)+\sum_t\mathrm{errF}_j(t)$, les quatre termes de `EatI` étant les sommes sur les orbites de ceux de `errF` ($\sum$ `topsOrb` $=\#$ `topsBC`, $\#\mathrm{reps}\cdot n_P=\#$ `kindBC`) ; `EatX` est nul car l'ordre est pair. Les $m$ termes $-v_{D\Gamma}$ et le $+v_{D\Gamma}$ de `lowS` laissent $-(m-1)v_{D\Gamma}\le-\sum_{l<m}d_\Gamma(l)$, par $d_\Gamma(0)=0$ et $d_\Gamma\le v_{D\Gamma}$ (`SiteAdm`).

**4. Limites.** Les énoncés du pas 2 sont lus, non leurs preuves. `OrbitPlaces.Shape` et `CLarge` ne sont pas dépliés. Le rôle de $F-E$ aux autres places (bilan A5) n'est pas repris.

## E123. Le théorème de flot dans le cas utile (orbite sans sommet, longueur paire), par dualité ; le transfert de Cauchy–Binet aux positions paires, d'après [Ad1] (trou 22 réduit)

22 décembre 2026. Trou 22 de [PMC].

```sh
python3 -IB tools/show.py export/out_sol Formalism.DworkPowerSeriesWeights.LemmaS Formalism.DworkPowerSeriesWeights.IsBiPower --value --max 6000
python3 -IB tools/show.py export/out_sol --grep 'strongDuality$|lpF_eq_Fnum$|\.kval_orbit$|split_bound_eleven_one$|Ent\.XMid$|WeylComplementInDetCoeffSpan$'
```

**1. Le théorème de flot, cas sans sommet.** Sous (H) ($\Theta(\varpi X)=\sum p^{-i}h^iU_i$, relation (9.5), E117) et (B) (les monômes de $h$ sont des bipuissances), la valuation d'un jet de degrés $D_s$ par position est $\ge\mathrm{Fnum}(D)-\text{chiffres}$ : la forme duale ([PMC], B.9) donne $\sum_sD_s(\gamma-\sigma_s)$ pour tout σ admissible, et le maximum sur σ est $\mathrm{Fnum}(D)$ par dualité des programmes linéaires. Pour $D=(k-1)w+E$, $0\le E\le4w$ : $\ge\mathrm{Fnum}((k-1)w)-\frac4l\sum w$. Rédigé dans [PMC], B.9.

**2. (B) sur l'export.** `IsBiPower d l n` : $n=l^\alpha e_s+l^\beta e_{s'}$, $s$ pair, $s'$ impair, $\alpha$ ou $\beta$ non nul, $s+\alpha=s'+\beta$ dans $\mathbb Z/d$. `LemmaS` ($d$ pair, $d\ge2$, sous `BHyp`) : tout β est de poids $\ge\frac1{l-1}-1$, et ses monômes hors bipuissances de poids $\ge\frac1{l-1}$. La contrainte duale $l^\alpha\sigma_s+l^\beta\sigma_{s'}\ge1$ suit de $l^i\sigma_s+\sigma_{s+i}\ge1$ ($i$ impair $<d$), dans les deux sens de parcours du cercle.

**3. Le cas est celui de E122.** Aux places `GIdx`, l'ordre est pair et les orbites du second plongement n'ont pas de sommet : c'est exactement le cas démontré. La lecture « seconde sorte = sans sommet », laissée en suspens en B.9, est donc confirmée.

**4. Jets et réseaux, positions paires.** [Ad1], 11.34 (transfert par Cauchy–Binet), 11.35 (arête de type $i_0$ : exposant $\sum_c(\min(h_c,i_0)-|S_c\cap[i_0]|)$) et 11.37 (équivariance) sont vérifiés et rédigés dans [PMC], B.11. Aux positions impaires, [Ad1] pose l'énoncé en hypothèse ((N2), 11.38) ; l'export le démontre (`XMid`, `WeylComplementInDetCoeffSpan`). Seul le mécanisme est donné : inverse transposé, mineurs complémentaires par Jacobi, exposant d'arête de signe opposé.

**5. Limites.** Non suivi : le pont entre l'énoncé local et le noyau de la chaîne (`split_bound_eleven_one`, `kval_orbit`), donc ni la constante $c_6$ ni les termes de chiffres. Non redémontré : le théorème de flot avec sommets ou en longueur impaire (certifié ; il sert au gain, déjà comparé à $g_A$). Non vérifié : les positions impaires du transfert ; `DualBases` ; `inLatC`.

## E124. Le pont entre l'énoncé local de flot et le noyau de la chaîne : trois pas, dont l'arithmétique est refaite (constantes raccordées)

22 décembre 2026. Trou 22 de [PMC]. E123 laissait ce pont non suivi.

```sh
O=Formalism.MainNotions.OrbitPlaces; P=Formalism.MainNotions.product_zeroth_first_parts
python3 -IB tools/show.py export/out_sol GlobalTheory.TwU.LowF.kval_orbit GlobalTheory.T.orbitBound_overSecondEmbedding_anyBasePoint GlobalTheory.T.exists_letterCoordinates_series_onePlace_alt --max 900000 | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol $O.Cor2 $O.OrbitLetterBoundsAll $O.OrbGe $O.orbLoc $O.OrbitThetaExpansion $P.Loc.AdmB $P.Loc.HidaSetting $P.KvalGe $P.B1 $P.B2 $P.B3 $P.B4 --value --max 900000 | python3 -IB tools/squash.py
python3 -IB tools/fiche.py export/out_sol $O.Shape $O.CLarge
python3 -IB tools/show.py export/out_sol Formalism.MainNotions.DIV.Bridge.DworkPowerSeriesWeights.split_bound_eleven_one Formalism.BasicNotions.Ranks.N --value
python3 -IB tools/query.py export/out_sol deps GlobalTheory.TwU.LowF.kval_orbit
python3 -IB tools/query.py export/out_sol deps GlobalTheory.TwU.orbitBound_overSecondEmbedding_anyBasePoint_alt
```

**1. `kval_orbit`.** Hypothèses : `OrbitLetterBoundsAll 11 1`, `Shape`, `CLarge 11 1 K ce`, `OrbOK` ($p\ge5$, $n_P$ pair et $\ge2$), classe inerte, $h_p\ne0$, $p\le X''$, $i<m$ ; noyau `inLetters (thOne B be U)` avec `BeProp` et $U$ entière. Conclusion : `KvalGe` le long de l'orbite de `(true, t)` à $\mathrm{FOrb}_{i+1}-\mathrm{errF}_{i+1}$. Deux dépendances : `exists_letterCoordinates_series_onePlace_alt` et `orbitBound_overSecondEmbedding_anyBasePoint`.

**2. Le développement.** `exists_letterCoordinates_series_onePlace_alt` : pour $p\ge5$, $n'$ pair, il existe `bv` avec `B1` à `B4` tel que le noyau, après la substitution `jetLogG`, soit $U'\cdot\exp(-\sum_{a,b}\mathrm{bv})\circ$ `jetLogG`, $U'$ de norme $\le1$. C'est `OrbitThetaExpansion`, soit la clause `B0` de `Loc.AdmB`.

**3. L'énoncé local.** `OrbitLetterBoundsAll C6 Cd` = pour toute donnée `Loc` avec `AdmB` : `ThmA` et `Cor2` (et `ThmOne` pour `Loc1`). `split_bound_eleven_one` le fournit avec $(11,1)$ à partir de `tieB`, `kernel_from_twist_holds`, `tieFrame`. `Cor2` : sous `HidaSetting a` ($l\le a$, tailles $\le a$, $2\log_la+2\le N_0-1$), $k\ge3$, $w>0$, $0\le E\le4w$, `Dl` $=(k-1)w+E$ hors sommets : `KvalGe` à $\sum_{TT}$ `baseTerm` $+$ `lpF` $((k-1)w)-C_6\sum w/l-\gamma\sum_{TT}W_c-C_d\,d\,N_0N_1(\log_la+1)$.

**4. L'arithmétique, refaite** ([PMC], B.9, lemme du pont). `orbLoc` : $l=p$, $d=n_P$, $N_0=N_i$, $N_1=N_{i+1}$, `TT` = positions de l'orbite qui sont des sommets, vide ici. Avec le paramètre $a^2$ : `Shape.xa`, `sizeA`, `rankA` ($N_i=k+i(t+1)$), `wpos`, `low` donnent les hypothèses ; `CLarge` ($C_6\le c_6$, $3C_d\le1+\mathrm{dl}_1$) et $N_iN_{i+1}\le N_m^2$ donnent $\frac{11}p\sum w+d\,N_iN_{i+1}(2\log_pa+1)\le\mathrm{errF}$. `KvalGe` porte sur les coefficients, en variables de cadre, des jets contre les produits de mineurs (`Gxz`, `ColChoice`).

**5. Raccord.** La proposition du flot de [PMC] (E123) redonne `Cor2` sans sommet avec 4 au lieu de 11 et le même terme de chiffres.

**6. Limites.** Non lus : la preuve du développement (pas 2 ; sa source est (9.5), E117) ; la traduction de `KvalGe` en `LowAt` (`local_model_bound_place_over_second_embedding`). Le paramètre $a^2$ est mon choix pour la démonstration à la main ; je n'ai pas lu celui du terme de preuve.

## E125. Le transfert des jets aux positions impaires : l'identité `odd_block`, redémontrée ; les exposants d'arête de l'export sont ceux de (N2)

22 décembre 2026. Trou 22 de [PMC]. [Ad1] pose ce cas en hypothèse (11.38).

```sh
E=Formalism.L2.PairingIndexBounds.Ent; Q=Formalism.L2.G.Pend; S=Formalism.MainNotions.FormalGroupSystem.Sys
python3 -IB tools/show.py export/out_sol $E.XMid $E.WeylComplementInDetCoeffSpan --value --max 900000 | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol $E.HgX $E.hvO $E.hvE $E.nuT $E.szT $E.DgX $E.numericalIdentityScalar $S.PI $S.colFac $S.colExp --value --max 900000 | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol $Q.polDel $Q.subD $Q.numD $Q.denD $Q.ySub $Q.YtMat $Q.dyMat $Q.yMat $Q.dMat $Q.shiftI $Q.xd $Q.catM $Q.hvOdd "$Q.hvOdd'" $Q.exY $Q.exT $Q.cMu $Q.szMu --value --max 900000 | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol $Q.odd_block $Q.polDel_hv --max 900000 | python3 -IB tools/squash.py
```

**1. Les exposants.** `colExp` : en position impaire $\#(I_c\cap[i_0])$, en position paire $\min(h_c,i_0)-\#(I_c\cap[i_0])$. Ce sont (N2)(a) et le théorème 11.35 de [Ad1]. `PI` $=\prod p^{\mathrm{colExp}}\cdot$ `colFac`, et `colFac` $=\det\big(\sum_ax_{a,i}D_{a,I(i')}\big)$, le même aux deux parités.

**2. Le modèle impair.** `HgX` impair = `hvO` $=\prod_k\det$ `catM` $(h_k,y,x)$, où `catM l A x` a pour colonnes les $n-l$ premières de $A$ puis $l$ colonnes de $x$. Poids du but `nuT` $=c-\mu\circ$ `rev`, tailles `szT` $=N_{j+1}-h_k$ : le dual est réalisé comme représentation polynomiale de poids complémentaire, sans inverse. `WeylComplementInDetCoeffSpan` : le réseau de Weyl de ce poids est dans l'espace des coefficients de `hvO`.

**3. Le transfert.** `polDel` $=$ `divD` $\circ(\cdot\,$ `numD` $)\circ$ `subD`. En position impaire `ySub` $=\mathrm{adj}($ `YtMat` $)$, `YtMat` $=\mathrm{adj}(Y)_{\text{shiftI},\cdot}\,D^{\mathsf T}$, `shiftI` $(t)=(N_{j+1}-N_j)+t$ ; exposants `exY` $=c-|\mu|$, `exT` $=c-nc+|\mu|$. `odd_block` : $\prod_k\det[\mathrm{adj}(A)\mid x]_{h_k}\cdot\det(Y)^{\rm exY}\det(A)^{\rm exT}=\prod_k\det[Y\mid D^{\mathsf T}x]_{h_k}$ (écrit avec parties positives et négatives). `polDel_hv` en déduit l'image du générateur.

**4. Redémontré** ([PMC], B.11) : l'identité par colonne, en multipliant à gauche par $A$ puis par $\mathrm{adj}(Y)$ ; le développement de Laplace qui fait apparaître `colFac` et les mineurs complémentaires ; l'exposant d'arête ; la proposition du cadre partagé pour `hvO` (monôme antidiagonal).

**5. Le scalaire** (`numericalIdentityScalar`) : impair $\det(g)^{-c}\det(g'\,\mathrm{Dg})^{c}$ ; pair $\det(g)^{e}\,p^{-\sum_k\min(h_k,i_0)}$. C'est (N2)(b) et la normalisation de 11.35. Lu, non redémontré : le changement de cadre aux positions impaires.

## E126. La dualité entre réseau de Weyl et réseau des bidéterminants : démonstration en cinq pas, d'après l'export ; `inLatC` est bâti sur le réseau de Weyl (trou 22 comblé)

22 décembre 2026. Trou 22 de [PMC]. B.11 laissait `DualBases` non rédigée et `inLatC` non déplié.

```sh
E=Formalism.L2.PairingIndexBounds.Ent; T=Formalism.L2.G.Model.TS; W=Formalism.GradedWeylDivisibility
python3 -IB tools/show.py export/out_sol $E.DualBases $E.tgt_abs $E.Reorder $E.FockProd $E.XBrS $E.XBrT --value --max 900000 | python3 -IB tools/squash.py
python3 -IB tools/show.py export/out_sol $W.weyl $W.dualWeyl $W.hw $W.bideterminant $W.rowAct Formalism.MainNotions.G.deltaL Formalism.MainNotions.G.Places.HtupW Formalism.MainNotions.FormalGroupSystem.Pend.inLatC --value
python3 -IB tools/show.py export/out_sol $T.DualWeylIn $T.NondegK $T.FockRWordAdj $T.FockPairingHighestWeight $T.HWNorm $T.LowerTriK $W.WeylLeDual $W.CoeffWord --value
python3 -IB tools/query.py export/out_sol deps $E.dual_bases_holds
python3 -IB tools/query.py export/out_sol deps $T.dual_weyl_inclusion
python3 -IB tools/query.py export/out_sol deps $E.tgt_bidet
```

**1. Les deux réseaux.** `weyl` : engendré par les mots en puissances divisées appliqués à `hw`. `dualWeyl` : polynômes de poids ν pour les colonnes, invariants par les additions de colonnes (`colAddGen`). `deltaL R K k ν g` : image réciproque du réseau de Weyl par `rowAct g`, soit le réseau de Weyl dans le cadre $g$.

**2. `DualBases`** (sur un anneau principal) : il existe $e_i\in W_O$, $e'_i\in S_O$, $\langle e_i,e'_k\rangle=\delta_{ik}\langle\mathrm{hw},\mathrm{hw}\rangle$, et $S_K\subseteq\mathrm{Vect}(e)$. `dual_bases_holds` prend une base de $W_O$ (`weylK_fg`), sa base duale (`nondegK`, `sw_weyl_eq`), et conclut par `DualWeylIn` : si $Q\in S_K$ et $\langle W_O,Q\rangle\subseteq N\cdot O$, alors $Q\in S_O$.

**3. `DualWeylIn`** vient de cinq énoncés (`dualWeylIn_of`) : `FockRWordAdj` (adjonction avec le mot transposé), `FockPairingHighestWeight` ($\langle\mathrm{hw},F\rangle=F(\mathrm{id})\cdot N$ pour $F\in S_K$), `HWNorm` ($N$ entier $>0$), `CoeffWord` (pour $F$ de poids ν en colonnes et $e$ triangulaire inférieur de sommes de colonnes ν : le coefficient de $e$ dans $F$ est la valeur en l'identité de `applyWord (wordOf e) F`), `LowerTriK` ($Q\in S_K$ est déterminé par ses coefficients triangulaires inférieurs, et entier s'ils le sont). Démonstration rédigée dans [PMC], B.11, sur ce plan.

**4. L'usage** (`tgt_bidet`, par `tgt_abs`) : $y$ dans le produit des $S_K$, d'accouplements dans $M\cdot\prod N$ avec tous les bidéterminants en cadre $h$, est dans $M$ fois le produit des `deltaL`. Dépend de `standardMonomialSpanDomain` ($S_O$ engendré par les bidéterminants ; 2 298 déclarations en propre), de `Reorder` et de `FockProd`.

**5. `inLatC`** : groupe engendré par les $a\cdot z$, `geC a g`, $z\in$ `HtupW` $(L)$. `XBrS` : `HtupW` $(L)$ est contenu dans tout sous-module qui contient les $s\cdot\prod_bF_b$, $F_b\in$ `deltaL` ; `XBrT` : ces produits sont dans `HtupW` $(L)$. Le réseau du but est donc de type Weyl, comme celui de la source.

**6. Limites.** Cités sans démonstration : le théorème de la base standard ; `Reorder`. Les preuves des cinq énoncés du point 3 ne sont pas lues : la démonstration de [PMC] est la mienne, sur leur plan.
