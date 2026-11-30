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

