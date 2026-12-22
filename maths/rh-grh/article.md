
*English version: [article_en.html](article_en.html). Texte compagnon, consacré au contenu mathématique : [synthèse](synthese.html). Depuis la version 1.4, l'[annexe technique](#annexe-technique.-lectures-de-lexport-transférées-de-la-synthèse) reçoit les lectures détaillées de l'export que la synthèse ne garde plus. Outils : [tools/](tools/). Le rôle de chacun est précisé dans la déclaration d'usage de l'IA, en fin d'article.*

> **Statut des énoncés.** La validité formelle n'est pas en cause : compilation complète, axiomes standard (`propext`, `Classical.choice`, `Quot.sound`), rejeu par plusieurs noyaux indépendants (Sutherland [Su], Rubinstein [R], état au 23/11/2026). Ce texte cherche à **comprendre**. On y distingue trois statuts :
>
> - les **énoncés de l'export**, cités par leur nom Lean (`ainsi`) et lus avec les outils de [tools/](tools/) ; ils sont parfois transcrits en notation mathématique, en abrégeant les arguments implicites ;
> - les **mesures**, calculées sur le graphe extrait, avec leurs conventions ;
> - les **interprétations**, marquées ⟦I⟧.

---

## 1. Introduction : lire une preuve qu'on ne peut pas lire

Depuis Riemann, on sait que les nombres premiers sont gouvernés par les zéros de la fonction ζ. L'hypothèse de Riemann fixe à $\tfrac12$ l'exposant de ces oscillations : le terme d'erreur du théorème des nombres premiers est $O(x^{1/2+\varepsilon})$, et aucun exposant plus petit n'est possible. En novembre 2026, L. Alpöge a annoncé une preuve de cette hypothèse, étendue aux fonctions L de Dirichlet, sous la forme d'un développement Lean de dix-sept millions de lignes, produit avec un agent d'IA et accompagné d'une note de quelques pages [A]. En quelques jours, la communauté l'a recompilé, a vérifié que seuls les trois axiomes standard sont utilisés, et l'a rejoué dans plusieurs noyaux indépendants [Su, R, Li].

Ces vérifications établissent la validité. Elles ne disent rien de la compréhension, qui progresse depuis par des lectures partielles et des réécritures (§ 9.3). Comme le note Lipponen [Li], une recompilation « n'établirait pas que quelqu'un comprend l'argument ». Une preuve formelle de cette taille ne se lit pas ligne à ligne ; elle n'a pas été écrite pour être lue. Elle se laisse pourtant interroger, à condition de la regarder comme ce qu'elle est : un **graphe**. Chaque déclaration, définition ou théorème, dépend d'autres déclarations, par son énoncé et par sa preuve. Le théorème final est une racine, et l'on peut calculer exactement tout ce dont il dépend.

La question de cet article est donc méthodologique : **que peut-on comprendre d'une preuve formelle produite avec l'aide d'un agent d'IA, à une échelle qui excède la lecture humaine ordinaire, et comment mesurer ce que l'on a compris ?** Notre réponse est qu'un graphe de dépendances devient un instrument de lecture si l'on sépare soigneusement ce qui s'y **calcule** (des fermetures, des dominateurs, des volumes, des frontières) de ce qui s'y **interprète** (le sens mathématique d'une interface, le rôle d'un nœud). La preuve d'Alpöge sert d'étude de cas. Son contenu mathématique est exposé dans un texte compagnon, la [synthèse](synthese.html), organisée par questions ; nous y renvoyons pour tous les calculs et modèles.

**Contributions.**

1. **L'arbre des dominateurs comme outil de lecture.** Il attribue à chaque nœud un volume exclusif, mesuré selon trois pondérations, et localise le mécanisme : moins de 0,5 % de la fermeture (§§ 3–4).
2. **Un graphe des interfaces**, extrait automatiquement des types des prédicats de contrat de la preuve, puis regroupé et traduit à la main. Il montre comment les grandes composantes communiquent (§§ 3, 5).
3. **Des frontières de lecture.** Nous définissons la zone qui reste accessible quand on admet des théorèmes, en gardant leurs énoncés, et nous la mesurons. L'abstraction simultanée de plusieurs composantes masque un volume que les poids individuels ne voient pas, et ce qui reste est l'infrastructure des objets (§ 6).
4. **Une échelle de validation**, qui dit, nœud par nœud, ce qui est lu, interprété ou reconstruit, et une étude de cas où le graphe, joint à un contre-exemple, réfute une lecture (§ 7).
5. **Une taxonomie des branches** non exploitées, mortes, portées ou remplaçables, avec les critères qui permettent de les établir (§ 8).
6. **Un graphe des applications instanciées**, extrait des termes de preuve, qui dit à quels objets les théorèmes sont appliqués et d'où viennent leurs arguments. Il permet de vérifier des raccords que la lecture des énoncés laisse ouverts (§§ 3.4, 5).

Le § 2 présente l'objet en deux pages. Le § 3 décrit les graphes, le § 4 les mesures. Le § 5 parcourt la preuve en huit arrêts. Les §§ 6 à 8 présentent les résultats méthodologiques, et le § 9 discute leurs limites. L'annexe dit comment tout reproduire.

---

## 2. L'objet en deux pages

### 2.1 L'énoncé

Le module `Main` contient cinq énoncés : `riemannHypothesis`, de type `RiemannHypothesis` (la définition de Mathlib), et quatre énoncés sur les fonctions L de Dirichlet. Tous descendent d'un seul nœud :
```
allChi : EveryCharacter
EveryCharacter := ∀ N [NeZero N] (χ : DirichletCharacter ℂ N) (s : ℂ),
                    1/2 < re s → (χ ≠ 1 ∨ s ≠ 1) → LFunction χ s ≠ 0
```
Pour tout caractère de Dirichlet χ et tout $s$ de partie réelle $>\tfrac12$, $L(\chi,s)\ne0$, hors du pôle $s=1$ du caractère principal. `LFunction` et `DirichletCharacter` sont celles de Mathlib : l'énoncé ne dépend d'aucune définition du projet, ce qui le rend vérifiable indépendamment du reste. Le théorème couvre donc GRH pour les fonctions L de Dirichlet, RH, et RH pour les fonctions zêta de Dedekind des corps abéliens ; il ne couvre ni les corps non abéliens, ni les fonctions L automorphes générales.

### 2.2 L'argument en un paragraphe

Une analyse classique ramène GRH à une **majoration unilatérale** : une somme de $\log p$ à coefficients positifs, lissée par le poids de Riesz et dont on a retranché le terme principal, doit être au plus $x^{1/2+O(\varepsilon)}$ sur une suite de fenêtres d'échelles (Landau en fenêtres ; synthèse, § 1). Pour majorer une somme de premiers, la preuve suit Tchebychev : un objet arithmétique très divisible, dont la taille se calcule sans les premiers, fournit par la formule du produit une inégalité « premiers ≤ taille » (synthèse, § 2). L'objet est un réseau de périodes de formes automorphes. La divisibilité vient de dérivées de séries thêta en des points à multiplication complexe, qui garantissent, en chaque premier inerte, une valuation $a\,p/(p^2-1)-O(\log a)$ (le Théorème A ; synthèse, § 3). Produire ces gains ne suffit pas : il faut encore les répartir sur assez de directions et les préserver le long des orbites de Frobenius (synthèse, §§ 3.5 et 7). Comme chez Stepanov pour les courbes sur les corps finis, ces couches de divisibilité s'empilent, ici le long d'une chaîne de $m\approx\sqrt x$ relèvements thêta dont les valuations s'additionnent (synthèse, § 4). La divisibilité devient une montée de pente d'un réseau, que plafonne une inégalité de pentes de Bost ; les tailles archimédiennes sont **calculées** (Stirling, une formule de Chowla–Selberg démontrée dans le projet, des masses de Siegel, une quasi-orthogonalité) : identités pour certaines, bornes à erreur contrôlée pour d'autres. Le terme principal se compense alors dans un théorème de comptabilité (synthèse, §§ 5 et 6.2). Il reste une erreur de la forme $x/m+m$, minimale en $m\asymp\sqrt x$ : d'où l'exposant ½ (synthèse, § 6). Les grandes théories du projet servent à rendre la division des réseaux possible et les objets constructibles (synthèse, § 7).

### 2.3 Une architecture « abstraite puis instanciée »

Ce qui rend la lecture possible est une propriété d'architecture. Sous `allChi`, on rencontre une suite de théorèmes de la forme « hypothèses ⇒ `EveryCharacter` » :
```
everyCharacter_of_row : Row0b (… IsRecT …) → EveryCharacter
every_character_of_literature_of_vWin : OpenLiteratureStatements → VWin → EveryCharacter
every_character_of_theta_integrals_local_matching :
   UnitaryGroupThirdPlaceHypotheses → ThetaLocalInputs → ThetaIntegralsAgree → LocalMatching
   → CovolumeBoundOfX → RecTExists → VWin → EveryCharacter
```
Le dernier, le **cœur automorphe**, domine 41,5 % de la fermeture. Le mécanisme y est écrit sous hypothèses, et les grandes théories sont injectées tout en haut comme arguments. L'index inverse le confirme : chacune n'a qu'**un seul référent direct**.

| Théorie | Nœud | Référents directs | Consommateur |
|---|---|:-:|---|
| Tate–Shafarevich | `vwin_of_row` | 1 | `everyCharacter_of_row` |
| Représentations galoisiennes | `galoisLocalGlobalStrong_recParameter` | 1 | `everyCharacter` |
| Covolume | `topCovolSlim2_use_alt_alt` | 1 | `every_character_of_literature_of_vWin` |
| Théorème S | `CarrierGap.offDiag` | 1 | `LocalRows.at_choice_alt` |
| Masses de Siegel | `large_unramified_exponent_bundles_exist_alt` | 1 | `hypotheses_nonempty_of_unramified_exponents_alt` |
| Langlands local | `recTExists` | 25 | galoisien, borne de Ш… |

La correspondance de Langlands locale, partielle (démontrée en profondeur zéro, arbitraire ailleurs), fait exception : elle est interrogée directement en 25 points. Cette structure explique pourquoi le mécanisme est léger dans l'arbre des dominateurs, et pourquoi on peut le lire sans lire les théories.

![Le sommet du graphe de la preuve. Les flèches sont des dépendances directes, d'un énoncé vers ce dont il dépend. En jaune, la chaîne principale ; en vert, les grandes théories, chacune injectée par un unique référent ; en pointillés, les 24 autres référents de `recTExists` ; en tirets rouges, l'échafaudage « littérature », hors de la fermeture (§ 5.1).](fig/schema_sommet.svg){width=88%}

---

## 3. Quatre graphes

La méthode distingue quatre graphes de nature différente : le premier est **extrait**, le deuxième est **calculé**, le troisième est **interprété**, le quatrième **suit les objets** dans les termes de preuve.

### 3.1 Le graphe des dépendances

Ses sommets sont les déclarations de l'export. Une arête va de $d$ à $c$ si la constante $c$ apparaît dans le type **ou** dans la valeur de $d$ : énoncé, corps de définition ou terme de preuve. Les constructeurs, récurseurs et projections d'un inductif sont rattachés à leur inductif. Le graphe est extrait en une passe sur l'export NDJSON publié par Sutherland [Su] (62 Go décompressés), lu en flux sans être décompressé sur disque, par un programme C (`deps.c`) qui persiste le DAG des expressions.

Deux propriétés de ce graphe commandent toute la suite. Il **sur-approxime** l'usage : une constante citée dans un terme de preuve compte comme dépendance, même si son rôle est accessoire. Et il est **exact** sur ce qu'il affirme : une absence de dépendance, établie sur l'export, vaut pour cet artefact et cette convention, alors qu'une recherche textuelle dans le source la manque facilement (§ 5.1).

**Un exemple réel.** Le théorème `Deduction.ch_balance`, dont l'énoncé tient en une ligne ($\mathrm{ASK}-\mathrm{MAIN}=\mathrm{De}$, § 5.3), dépend directement de 338 constantes : 24 du projet, et 314 de Lean et de Mathlib, en grande partie des structures et des instances algébriques. Sa fermeture compte 34 253 déclarations, dont 66 seulement lui appartiennent en propre. Vers le haut, il n'a qu'un utilisateur, qui n'en a qu'un, et ainsi de suite : treize liens à référent unique le relient à `allChi`. C'est, à l'échelle d'un seul nœud, la signature de l'architecture « abstraite puis instanciée » du § 2.3.

![Un extrait réel du graphe des dépendances, autour de `ch_balance`. En bas, ses 338 dépendances directes, regroupées ; en haut, la chaîne de ses utilisateurs jusqu'à `allChi`, dont chaque maillon n'a qu'un référent (les tirets abrègent plusieurs liens). Sorties de `query.py deps`, `query.py cl` et `revindex.py up`.](fig/schema_dependances.svg)

### 3.2 L'arbre des dominateurs

Fixons une racine $r$. Un sommet $u$ **domine** $v$ si tout chemin dirigé de $r$ à $v$ passe par $u$. Les dominateurs de $v$ forment une chaîne ; le plus proche est son **dominateur immédiat**, et ces liens forment un arbre, calculé ici par l'algorithme de Cooper, Harvey et Kennedy [CHK]. Le **poids dominé** de $u$ est le poids de son sous-arbre : ce qui disparaîtrait de la fermeture si l'on retirait $u$. Nous prenons pour racine un sommet virtuel relié aux cinq énoncés de `Main`.

![Les trois graphes. À gauche, un graphe de dépendances (les flèches vont d'un énoncé vers ce dont il dépend) ; au centre, son arbre des dominateurs ; à droite, un schéma d'interfaces, qui n'est pas un sous-graphe extrait de Lean. Le nœud D, partagé par A et B, est rattaché à T.](fig/trois_graphes.svg)

L'arbre n'est pas un arbre couvrant du graphe : une arête de l'arbre n'est pas nécessairement une dépendance directe. Sur l'exemple de la figure, A domine C et B domine E, mais ni A ni B ne domine D, qui est partagé. D'où quatre précautions de lecture :

- un théorème central partagé par plusieurs branches a un poids dominé faible, car il est rattaché plus haut ;
- une longue formalisation peut être conceptuellement simple, et une déclaration très courte peut porter l'idée décisive ;
- deux sous-arbres sont emboîtés ou disjoints : on additionne des poids disjoints, jamais des poids emboîtés ;
- une dépendance ne dit rien, à elle seule, de la fonction d'un nœud dans le raisonnement.

**Sur la preuve réelle.** La figure suivante montre le haut de l'arbre des dominateurs. On y lit l'**épine dorsale** : chaque nœud de la chaîne principale domine la suite, du cœur automorphe (41,5 %) à la fabrication (35,8 %), puis, sous elle, à la construction qui livre les masses de Siegel (6,8 %). Les grandes théories apparaissent comme des frères de l'épine, chacune avec son volume exclusif. La correspondance de Langlands locale n'y figure pas : partagée par 25 référents, elle est rattachée au-dessus d'eux, et son poids dominé n'est que de 0,05 % (première précaution). Comparé au schéma du sommet (§ 2.3), l'arbre ne garde qu'une arête par nœud, et ce n'est pas toujours une dépendance directe.

![Le haut de l'arbre des dominateurs réel. Une arête relie un nœud à son dominateur immédiat ; le pourcentage est le poids dominé, en lignes de l'export (`analysis/decl_spine.txt`). En jaune, l'épine dorsale ; en vert, les grandes théories. Les sous-arbres sont emboîtés : le poids d'un parent contient ceux de ses enfants.](fig/schema_dominateurs.svg){width=80%}

### 3.3 Le graphe des interfaces

La preuve contient un module, `Formalism.MainNotions`, qui définit 207 prédicats à valeur dans `Prop` (`LinkG_at`, `LinkDIV_at`, `LinkN`, `Count_at`, `ChainTied`…). Ils servent de **contrats** entre les grandes composantes. Pour chaque théorème de l'export, `interfaces.py` relève automatiquement, dans son type, les prédicats qu'il prend en hypothèse et ceux qu'il conclut : on obtient 390 arêtes. `organes.py` dit ensuite, par l'index inverse, quels producteurs d'interfaces chaque composante utilise transitivement, et où chaque grande théorie est consommée.

Trois étapes restent **humaines** : le choix de la famille de prédicats (par défaut, ceux de `MainNotions`) ; le regroupement des théorèmes en composantes nommées (« hôte », « division »…) ; et surtout la lecture de chaque énoncé, sa traduction mathématique et l'explication de son rôle. Ce troisième graphe n'est pas fourni par Lean.

**Un extrait réel.** La figure suivante montre le voisinage de `linkCore` dans ce graphe, tel que `interfaces.py` l'extrait. On le lit comme un graphe biparti : les ellipses sont des interfaces, les boîtes des théorèmes qui en consomment certaines et en produisent d'autres. `linkCore` est un **nœud d'inférence** à quatorze entrées. On y voit par exemple que la quasi-orthogonalité (`LinkS`) n'atteint l'inégalité de pentes (`FrameF`) qu'à travers `frameRealF_of''`, qui demande aussi la division (`LinkDIV`) et l'irréductibilité (`LinkIRR`), et que les gains (`LinkG`) alimentent deux interfaces distinctes, la majoration des premiers (`LossFS`) et la montée de pente (`SlopesNF`). Le graphe complet, avec les organes et les plaques tournantes, est au § 5.4.

![Le voisinage de `linkCore` dans le graphe des interfaces, extrait de `analysis/interfaces.tsv`. Ellipses : interfaces (prédicats de `MainNotions`) ; boîtes : théorèmes qui consomment et produisent des interfaces, avec leur poids dominé en lignes. Quatre entrées de `linkCore` (`NodesF`, `ChosenTT`, `ChosenQD`, `ChosenThin`) et quelques entrées secondaires des théorèmes sont omises.](fig/schema_interfaces.svg)

| Objet | Mode d'obtention | Ce qu'il apporte |
|---|---|---|
| Graphe des dépendances | extraction (`deps.c`) | les constantes que chaque déclaration référence |
| Arbre des dominateurs | calcul (`analyse_export.py`) | un volume exclusif par nœud |
| Graphe des interfaces | extraction des prédicats (`interfaces.py`, `organes.py`), puis lecture humaine | la nature des informations échangées entre composantes |
| Graphe des applications instanciées (§ 3.4) | extraction dans les termes de preuve (`trace_app.py`), sans vérification de convertibilité | les objets auxquels les théorèmes sont appliqués, et la provenance de leurs arguments |

### 3.4 Le graphe des applications instanciées

Les trois graphes précédents disent quels résultats interviennent, et quelles propriétés passent d'une composante à l'autre. Ils ne disent pas **à quoi** les théorèmes sont appliqués. Prenons trois théorèmes $T_1:\forall x,\,A(x)\Rightarrow B(x)$, $T_2:\forall x,\,B(x)\Rightarrow C(x)$, $T_3:\forall x,\,C(x)\Rightarrow D(x)$, et la preuve `final x h := T3 x (T2 x (T1 x h))`. Le graphe des dépendances retient que `final` dépend de $T_1$, $T_2$ et $T_3$. Le terme de preuve dit en outre que les trois sont appliqués **au même objet** $x$, et que chaque conclusion devient la prémisse suivante. Dans une preuve où des propriétés différentes doivent porter sur les mêmes objets, c'est cette information qui fait le raccord.

Le quatrième graphe la restitue. Ses nœuds sont les occurrences d'application d'un théorème ou d'un constructeur dans un terme de preuve. Chacune a plusieurs entrées : ses arguments, alignés sur le télescope du théorème appelé. Chaque argument a une **provenance** : variable introduite par un lieur, définition locale (`let`, `have`) produite par une autre occurrence, projection d'une structure, ou résultat d'une autre occurrence. Le script `trace_app.py` l'extrait du DAG d'expressions déjà construit, sans nouvelle passe sur l'export. Il suit la pile des lieurs, pour ne pas confondre un même sous-terme partagé dans deux contextes ; il traite les `have` comme des définitions locales ; il garde visibles les transports par égalité ; et il affiche les types attendus des arguments, instanciés par substitution. Un mode de **tranchage arrière** (`--slice`, *backward slicing*) remonte la provenance d'un seul argument d'une application, de proche en proche, jusqu'aux lieurs de la déclaration. Il ne vérifie pas la convertibilité : deux termes sont reconnus identiques s'ils sont le même nœud du DAG (l'export partage les sous-termes clos syntaxiquement égaux) ou, par construction, le même champ d'une structure.

| Représentation | Unité | Question |
|---|---|---|
| dépendances | déclaration | quels résultats sont référencés ? |
| dominateurs | sous-arbre dominé | quel volume ne sert qu'à ce nœud ? |
| interfaces | prédicat de contrat | quelles propriétés passent entre composantes ? |
| applications instanciées | occurrence d'application | à quels objets, avec quelles preuves ? |

Un premier exemple montre ce qu'apporte ce niveau. Au sommet (§ 5.1), la structure `OpenLiteratureStatements` est construite anonymement. Le graphe des applications donne ses champs : `caraianiLocalGlobalDual := h`, `localLanglandsExists := recTExists`, `galoisRepOfPolarizedPairLit := h`. **La même preuve `h`, la ligne galoisienne, remplit deux champs « littérature ».** Les résultats obtenus sur sept raccords sont rapportés au § 5 et consignés dans `analysis/raccords.md`.

---

## 4. Mesurer

### 4.1 Données et racines

L'export contient 1 468 418 déclarations et 1 065 214 335 enregistrements d'expressions, pour 1 080 769 508 lignes (Lean v4.33.1, Mathlib `0df444a3`). Une déclaration y regroupe un bloc inductif avec ses constructeurs et récurseurs ; l'environnement Lean, qui les compte séparément, contient 1 484 733 constantes utilisées sur 2 701 132. Nous travaillons dans le premier univers. La fermeture de `riemannHypothesis` compte 1 468 390 déclarations ; l'union des fermetures des cinq énoncés de `Main`, 1 468 414. Quatre déclarations de l'export (`Nat.lor`, `Nat.xor`, `String.mk` et une preuve auxiliaire) n'appartiennent à aucune. L'union est le dénominateur de tous les pourcentages. `allChi` domine à lui seul 96 % des déclarations.

### 4.2 Trois pondérations

Le poids d'une déclaration se mesure de trois façons : 1 par déclaration ; le nombre d'enregistrements d'expressions qu'elle introduit dans l'export (les « lignes », partagées dans tout l'export et attribuées à leur premier usage) ; ou le nombre de nœuds distincts de son type et de sa valeur (partage compté à l'intérieur de la déclaration seulement).

| Composante (nœud dominant) | décl. | lignes | nœuds |
|---|---:|---:|---:|
| `allChi` | 96,0 % | 99,3 % | 99,4 % |
| cœur automorphe (`every_character_of_theta_integrals_local_matching`) | 37,0 % | 41,5 % | 43,4 % |
| fabrication (`nonempty_hyps_definite_side_of_closed_bound`) | 30,8 % | 35,8 % | 38,0 % |
| Tate–Shafarevich (`vwin_of_row`) | 6,3 % | 8,2 % | 8,1 % |
| représentations galoisiennes (`galoisLocalGlobalStrong_recParameter`) | 6,5 % | 6,3 % | 6,0 % |
| covolume (`topCovolSlim2_use_alt_alt`) | 5,5 % | 7,1 % | 7,0 % |
| théorème S (`CarrierGap.offDiag`) | 1,5 % | 1,4 % | 1,5 % |
| Langlands local (`recTExists`) | 0,04 % | 0,05 % | 0,05 % |
| **mécanisme** (union de 13 sous-arbres, § 4.3) | **0,28 %** | **0,34 %** | **0,27 %** |

![Poids dominés des grandes composantes selon les trois mesures. Les composantes sont emboîtées (la fabrication est sous le cœur automorphe) : les barres ne s'additionnent pas.](fig/poids_trois_mesures.svg)

La hiérarchie des grandes composantes, et la faible part attribuable au mécanisme, sont stables sous les trois mesures. L'ordre exact peut changer entre composantes voisines : les représentations galoisiennes devancent Tate–Shafarevich en déclarations, pas en lignes ni en nœuds. La mesure en lignes dépend de l'ordre de sérialisation de l'export ; ce n'est pas une mesure intrinsèque. Sauf mention contraire, les pourcentages de cet article sont en lignes.

### 4.3 Ce que pèse le mécanisme

L'affirmation « le mécanisme pèse moins de 0,5 % » demande une définition opérationnelle. On part d'une liste explicite de 21 nœuds qui portent la réduction analytique, l'hôte, le Théorème A, la chaîne, la division et le bilan (`analysis/mecanisme.txt`). On garde ceux qu'aucun autre nœud de la liste ne domine : il en reste 13 (`analysis/mecanisme_maximal.txt`), de `zeroFreeOn_of_tiedWin_cyc` à `linkCore`. Leurs sous-arbres sont disjoints, et la somme de leurs poids dominés vaut 0,28 % des déclarations, 0,34 % des lignes, 0,27 % des nœuds.

Deux précautions. Le choix de la liste est humain : un seuil de poids ne définit pas un mécanisme. Et le nombre mesure ce qui appartient **en propre** à ces nœuds, non tout ce qu'il faut savoir pour les comprendre : leurs dépendances partagées (Mathlib, les structures communes, les grandes théories injectées en hypothèse) sont rattachées plus haut. Le § 6 mesure précisément cette différence.

### 4.4 Ce qu'un poids ne dit pas

Le contraste entre les poids et les rôles est frappant. Le Théorème A, qui porte l'idée de la divisibilité, pèse environ 0,02 % ; la fabrication des objets, 35,8 %. Une lecture ⟦I⟧ de ce contraste : une borne $p$-adique peut être grossière, puisqu'il suffit de minorer des valuations ; une taille archimédienne doit être exacte, et une division doit être sûre. Ce sont ces exigences d'exactitude et de sûreté qui coûtent. Mais l'inverse serait une erreur : un poids faible ne signale pas un nœud secondaire, et un poids fort ne signale pas une idée. Le poids localise ; il ne hiérarchise pas les idées.

---

## 5. Une traversée guidée

Cette section parcourt la preuve en huit arrêts, du sommet à la fabrication. Chaque arrêt suit le même gabarit : la **question** mathématique à laquelle le nœud répond ; le **nœud**, avec son énoncé lu sur l'export ; ce que le **graphe** montre de plus (poids, consommateurs, interfaces, chemins) ; ce qui reste **ouvert**. Le contenu mathématique est développé dans la synthèse, à laquelle chaque arrêt renvoie.

### 5.1 Le sommet, et une leçon sur les constructions anonymes

*Question.* Le sommet repose-t-il sur des énoncés admis ? Les noms le laissent craindre : `OpenLiteratureStatements`, `every_character_of_literature_of_vWin`, et dans le source un échafaudage nommé `LitN`, `published_inputs_combined`, `Published.LocalLanglandsGL`.

*Nœud.* Le chemin principal passe par
```
everyCharacter_of_row h := every_character_of_literature_of_vWin
                              ⟨h, Zero.LLC.recTExists, h⟩ (vwin_of_row h)
```
La structure `OpenLiteratureStatements` y est construite **anonymement**, par le constructeur `⟨…⟩`, à partir de théorèmes démontrés.

*Graphe.* Sur l'export, l'échafaudage « littérature » est hors de la fermeture des cinq énoncés : aucune de ses déclarations n'est atteinte. Aucun énoncé publié n'entre comme axiome. Une recherche textuelle dans le source ne permettait pas de le conclure : elle trouve les noms, mais rate le constructeur anonyme qui remplit la structure. **Toute conclusion négative doit être établie sur le graphe extrait**, et c'est la première règle de la méthode.

*Ouvert.* Rien, à ce niveau. Le sens des hypothèses du cœur automorphe est l'objet des arrêts suivants.

### 5.2 Des zéros à une inégalité : Landau en fenêtres

*Question.* Pourquoi une majoration d'une somme de premiers suffit-elle à exclure les zéros, et pourquoi seulement sur des fenêtres ? (synthèse, §§ 1.4–1.5).

*Nœud.*
```
zeroFreeOn_of_tiedWin_cyc :
  1 < λ → (∀ ψ, Q ψ → ChebyshevInequalityOnWindows core Tied (Level.cyc ψ))
        → (∀ ψ, Q ψ → Level.FormB (Level.cyc ψ))
        → (∀ ψ, Q ψ → ChebyshevInequalityAtWindowScale core Tied λ (Level.cyc ψ))
        → ZeroFreeOn Q
```
Prenons un caractère primitif $\psi$. L'hôte nous donne accès aux premiers sur certaines fenêtres $[Y,Y^\lambda]$, où $\lambda>1$ est fixé. L'énoncé `Level.FormBAt` dit ce que l'on peut en tirer. Pour $0<\theta<1$, si la somme $G_\psi(y)$ reste sous $y^\theta$ sur des fenêtres entières arbitrairement éloignées, aucune fonction L du niveau n'a de zéro de partie réelle $>\theta$. Les poids des caractères dans cette somme, $1/(3o+1)$ sur le niveau cyclique, se lisent aussi dans la fréquence des classes de Frobenius échantillonnées par l'hôte (§ 5.3).

*Graphe.* La réduction analytique pèse moins de 0,1 % du volume de la fermeture en lignes d'export (poids dominé). Le critère en fenêtres (`Comparison₂.formB`, `Deduction.zeroFree_of_rpow_window`) représente environ 140 000 lignes pour une centaine de déclarations propres. On y rencontre le noyau gamma, les bornes de Chernoff et la dichotomie sur les pôles. Le passage décisif se voit dans `landau_window_key`. Une fenêtre détermine un ordre de dérivation $k$ qui convient à **toutes** les hauteurs $\sigma+it$. On peut donc choisir ensuite $t$ pour isoler un pôle. L'estimation utilise seulement la partie positive de la somme sur la fenêtre, ce qui explique pourquoi une majoration suffit. La déduction sous les hypothèses de `PoleData` est exposée dans la [synthèse, § 1.5](synthese.html#sur-des-fenêtres-seulement).

*Raccord.* On pourrait disposer d'un hôte qui échantillonne bien les caractères et d'un autre qui vérifie la borne de Tate–Shafarevich. Lequel servirait alors à construire la chaîne ? La requête `GChi` réunit les deux propriétés sur le même hôte. Avec cette requête et $\lambda=3/2$, `zeroFreeAll_of_topG` obtient les exposants $e_D,e_L$ avant le choix de $\varepsilon$. Fixons maintenant un point $s$ à droite de la droite critique. On choisit $\varepsilon$ assez petit pour ce point, puis `level_of_tiedWin` applique la majoration à la famille fournie pour ce $\varepsilon$.[^trace-famille] Chacune de ses fenêtres assez éloignées convient à Landau. Le changement de module achève la déduction pour tous les caractères sous la garde en $s=1$. La construction arithmétique des hôtes et des chaînes reste une hypothèse de cette reconstruction. [Synthèse, § 6.4](synthese.html#le-ε-et-la-conclusion).

[^trace-famille]: Dans la trace de `level_of_tiedWin`, l'appel 507 fournit la famille, le 547 lui applique `ChebyshevInequalityOnWindows` et le 548 invoque le critère de Landau sur les fenêtres ainsi obtenues. La majoration sur la famille vient de `level_gm_le_on_family_scales` (337 déclarations propres).

*Ouvert.* Slijepčević souligne la nouveauté de la forme en fenêtres [S]. Un remplacement par un théorème d'oscillation classique [H] serait un premier candidat de court-circuit (§ 8).

### 5.3 Une identité exacte : `ch_balance`

*Question.* Qu'est-ce que la chaîne compare exactement à son terme principal ? (synthèse, partie II, « Cinq points éclaircis »).

*Nœud.* Le cœur de `ChainTied` est une quantité `gapA`, somme sur des colonnes $t$ et sur $m$ étages $j$ de différences $\mathrm{ASK}-\mathrm{MAIN}$ :
```
MAIN(a, w) = a · ( log a − 1 − γ + ℓ(χ) − (1/|Φ|) Σ_{ρ∈Φ} log w(ρ) )
```
`ASK` est une somme de von Mangoldt sur les premiers inertes d'un corps auxiliaire, l'**hôte** ; `MAIN` est son terme principal, écrit en toutes lettres. Le théorème `Deduction.ch_balance` établit l'identité $\mathrm{ASK}-\mathrm{MAIN}=\mathrm{De}$, où `De` est une combinaison, par orthogonalité des caractères du groupe de Galois de l'hôte, de sommes centrées $G_\psi$.

*Graphe.* Le voisinage de ce nœud est représenté au § 3.1. Cet arrêt illustre aussi le cycle de lecture élémentaire, en quatre commandes en bibliothèque standard :
```
python3 -I tools/show.py OUT Deduction.ch_balance          # l'énoncé
python3 -I tools/query.py OUT deps Deduction.ch_balance    # ce qu'il utilise
python3 -I tools/revindex.py OUT up Deduction.ch_balance   # qui l'utilise, jusqu'à la racine
python3 -I tools/query.py OUT cl Deduction.ch_balance      # fermeture et poids dominé
```
La première donne l'identité. La deuxième montre qu'elle repose sur `askExp` (le développement par orthogonalité) et sur les faits de ramification de l'hôte (`HostFactsS`). La troisième la situe sous `ch_core`, puis `core_gm`, sur le chemin de `allChi`. La traduction mathématique et l'explication du rôle (soustraire exactement le terme principal) restent le travail du lecteur.

*Raccord.* Une moyenne sur les colonnes semble nous éloigner de la somme précise que demande Landau. Or les caractères gardés ont exactement les poids de $G_\psi$ (`gmA_eq`). On peut majorer séparément les caractères parasites (`sigA_le`). Le profil d'échantillonnage de l'hôte est ici essentiel, avec un poids $4/(3o+1)$ pour la classe neutre et $3/(3o+1)$ ailleurs, à $x^{-1+\varepsilon}$ près.

Il reste un facteur que le simple comptage des colonnes ne révèle pas. Quand on somme sur les translatés, l'orthogonalité fait apparaître **la densité des places épaisses**, $\delta_2=|T_2|/|H|$, avec le coefficient $\delta_2/2$. Pour revenir à $G_\psi$, il faut diviser par ce coefficient. L'hôte garantit $\delta_2\ge x^{-\varepsilon}$. C'est ainsi qu'une propriété de l'échantillon intervient dans l'exposant final $1/2+(e_D+e_L+7)\varepsilon$. [Synthèse, § 6.4](synthese.html#le-ε-et-la-conclusion).

### 5.4 Le cœur : quatorze interfaces

*Question.* Comment la majoration de `gapA` est-elle obtenue ? (synthèse, §§ 5.4 et 6.2).

*Nœud.* Sous `ChainTied`, le graphe passe par un théorème de 129 déclarations propres, presque entièrement fait d'hypothèses :
```
linkCore : CountF ∧ SlopesMF ∧ SlopesNF ∧ LatF ∧ NodesF ∧ FrameF ∧ LossFS ∧ CharF ∧ WinF
           ∧ ChosenTT ∧ ChosenQD ∧ ChosenThin ∧ LinkIRR ∧ LinkDIV  ⟹  ChainTied
```
Ces quatorze hypothèses sont les interfaces de `MainNotions` du § 3.3. Lues ensemble, elles forment un bilan de pentes de réseaux hermitiens : la somme de premiers est majorée par des gains locaux (`LossFS`), ceux-ci par une montée de pente (`SlopesNF`), celle-ci par une inégalité de pentes (`FrameF`) dont le second membre est fait de tailles archimédiennes (`CountF`, `CharF`), dans une fenêtre de paramètres (`WinF`). Le théorème `Deduction.ch_top` en tire le **crochet d'erreur** mot pour mot :
```
errorBracketSizeWindows x ε n nT nT2 m b k a
  = nT·a·(1 + m²/k)  +  m·( 2·n·m·b·x^ε  +  nT2·k·b·x^ε / (n·(n·x^(−ε))) ).
```
Normalisé, il donne $x^{O(\varepsilon)}(x/m+xm/k+m+k/n^2)$, et la fenêtre `Win_at` ($x^{1/2-\varepsilon}\le m\le x^{1/2+\varepsilon/2}$, $xm\le k$) le ramène à $x^{1/2+O(\varepsilon)}$.

*Graphe.* C'est ici que le graphe des interfaces prend son sens. Neuf liens (`Link…`) dépliés depuis `HypsAlt` alimentent les quatorze interfaces ; deux **plaques tournantes**, l'hôte (`supplyChi`) et `HypsAlt`, redistribuent les grandes théories.

```{=latex}
\begin{landscape}
```

![Le graphe des interfaces, lu sur l'export. En vert, les organes ; en jaune, les plaques tournantes (l'hôte et `HypsAlt`) ; en rose, les liens ; en bleu, les interfaces de `linkCore`. Une flèche pleine est un usage établi (un théorème qui consomme l'une et produit l'autre, ou un point d'entrée) ; une flèche en tirets passe par une étape intermédiaire non détaillée.](fig/interfaces.svg)

```{=latex}
\end{landscape}
```

Quelques arêtes, lues telles quelles :

| Arête | Théorème (poids dominé) | Ce qui passe |
|---|---|---|
| `LinkS` → `FrameRealF` → `FrameF` | `frameRealF_of''`, `frameF_of` (231 k lignes) | la quasi-orthogonalité rend l'inégalité de pentes utilisable |
| `LinkG` → `LossesSmallShares` → `LossFS` | `losses_of_small_share_weight` (392 k) | premiers inertes ≤ gains locaux + perte |
| `LinkG`, `LinkMu` → `PlacesF` → `SlopesNF` | `placesF_min'` (196 k) | saut de pente = Σ longueurs locales × log N𝔭 |
| `LinkN` → `DIVinN` | `divinN_of_hypV` | la borne sur les places tordues conditionne la division |
| Galois → `LinkN` | `linkN_of_twGood_galoisPreconditions` (24,8 M) | représentations galoisiennes ⇒ `LinkN` |

*Deux niveaux de contrat.* Le graphe des interfaces fournit ici un contrat large, à quatorze entrées. Le graphe des applications en donne un second, plus proche du raisonnement numérique. `each_unit_bound_statement` démontre `PointwiseBoundVariant`, à onze hypothèses, et `Deduction.ch_top` exploite cette conclusion. L'expérience E17 du carnet apparie ces hypothèses aux entrées (A1)–(A7) et (H) du ch. 58 de l'exposition de Nelson pour la route d'origine [Ne0]. Elle les rattache aussi à leurs interfaces, en suivant dans la valeur de `linkCore` la preuve passée à chaque fabricant `Lnk.Mod.data_*`, dont le modèle `Lnk.Mod.mk` ne porte que des données. Il en ressort que trois entrées (la borne de division, les termes locaux, l'écart des hauteurs) sortent toutes d'un même lien, `LinkDIV`, et que `CountF`, `SlopesMF`, `SlopesNF`, `LatF`, `FrameF` et `LossFS` alimentent les autres. Une seule provenance passe par un choix intermédiaire que nous n'avons pas suivi : celle de la forme « cadres » de `SlopeIneq`, établie par son type. Les entrées (A1)–(A7) ne sont donc pas sept interfaces Lean, mais une lecture de onze prédicats d'un record. La synthèse (§ 6.2) en tire le bilan mathématique, avec ses trois compensations.

*Ouvert.* La correspondance entre interfaces et étapes mathématiques est une lecture ⟦I⟧, appuyée sur les énoncés, mais aucune des grandes arêtes n'a été suivie dans sa preuve.

### 5.5 Les gains : Théorème A, Behrend et `NoRel`

*Question.* D'où vient la divisibilité, et comment s'empile-t-elle ? (synthèse, §§ 3 et 4).

*Nœud.* Le Théorème A (`DworkPowerSeriesWeights.thmAGauss`) minore la valuation $p$-adique de la $a$-ième dérivée d'une série thêta renormalisée en un point CM par $a\,p/(p^2-1)-O(\log a)$, pour $p$ inerte. L'interface `LinkG_at` demande davantage : des gains de la forme $\sum_{e\text{ impair}}(a/p^e-\text{seuil})_+$, place par place, à chacun des $m$ étages. Entre les deux intervient une condition combinatoire, lue sur l'export :
```
Formalism.FrobeniusOrbits.NoRel (T : Finset ℕ) (L : ℕ) :=
  ∀ s₁ s₂ s₃ ∈ T, distincts, ∀ i j : ℤ, 0 < |i| ≤ L → 0 < |j| ≤ L → i ≠ j →
    j·(s₂ − s₁) ≠ i·(s₃ − s₁)
```
un ensemble de positions sans relation courte, plus fort que l'absence de progression arithmétique de longueur 3. La preuve l'obtient par la construction de Behrend.

*Graphe.* Le Théorème A pèse environ 0,02 %, alors que le producteur de `LinkG_at`, `linkG_fam_noKer`, compte 1,3 M de lignes. L'index inverse montre un **partage** que les dominateurs ne voient pas : `Behrend.box` alimente les orbites de Frobenius « épaisses » (`hostThickExists`), qui servent à la fois l'hôte (`supplyChi`) et le lien des gains (`linkG_fam_noKer`). Rattachée plus haut, la construction de Behrend a un poids dominé faible, bien qu'elle serve deux composantes (§ 3.2, première précaution). Un lemme élémentaire, démontré dans la synthèse (§ 3.5), explique pourquoi `NoRel` convient aux orbites : un segment d'orbite de longueur $L$ contient au plus deux points distincts de $T$. L'export contient littéralement cet énoncé (`dropping_proposition_holds`, avec un ensemble de densité de Behrend), mais il y est **inerte** : le paquet qui le contient est déstructuré par ses deux consommateurs, qui n'en projettent que d'autres clauses. Une recherche de dépendances le compte comme utilisé ; seul le suivi des projections montre le contraire. La propriété effective est portée par un champ de l'hôte et sert, par des grappes d'au plus deux lettres épaisses sur l'orbite, le lien côté Galois (`NLinkClose` → `linkN`).

*Raccord.* Le graphe des applications localise la provenance des gains. L'unique consommateur de `linkG_fam_noKer`, `link_of_local_closed`, tire ses dix hypothèses d'un seul paquet local, par projections. Les deux principales sont un « premier théorème » (`first_theorem_threshold_functions`) et un « second théorème », une borne de valuation le long des orbites (`second_theorem_absolute_constant`), construits à partir de résultats de modèle local, de platitude et de projecteurs extrémaux (`local_model_results`, `local_flatness_results`, `extremal_projector_tools_of_loc`). Les seuils de troncature `cap` sont définis par blocs de segments.

La lecture des énoncés donne la forme exacte de ce que fournissent ces deux théorèmes. Ils ont la même conclusion, `LPprime` : pour tout réseau $L$ de $\mathbb Q_q^{m+1}$ ($\mathbb Q_q$ non ramifiée sur $\mathbb Q_p$), il existe des arêtes de Hecke en $p$ aboutissant à $L$ et des fonctionnelles attachées à leurs sources, séparées modulo une puissance de l'uniformisante, dont l'accouplement avec l'espace cible est de rang au moins $(1-\kappa)\dim$ à la précision $p^D$. Ce « rang à la précision $p^D$ » a un sens exact (`GoodRankK`) : il existe $n\ge(1-\kappa)\dim$ directions et une matrice entière $M$ telles que $M\,\Phi=p^D\,I_n$ sur ces directions ; pour un accouplement entier, cela équivaut à $n$ facteurs invariants de Smith $\le D$ (synthèse, § 3.5). Le Théorème A, de son côté, minore la valuation par un gain brut diminué de l'optimum d'un **programme de flot** sur l'orbite de Frobenius, dont les variables sont les couches impaires ; sous des capacités équilibrées, cet optimum se calcule exactement (`LemmaFe`, reconstruit ; synthèse, § 3.5). C'est une propriété de **rang $p$-adique**, sous une condition de pavage des orbites de Frobenius (`IsGoodOrbit`), là où interviennent les ensembles sans relation courte. Elle est assemblée place par place par une entrée de programmation linéaire (`OrbitLatticeBounds`) et un sandwich de réseaux. **Le Théorème A n'est pas dans la fermeture de ces deux théorèmes** (`revindex.py path`) : il atteint `LinkG` par une autre hypothèse, l'admissibilité des lignes servies (`Adm2F`), sous la forme d'une borne uniforme (`SplitConstantsUniformBound 11 1` : la conclusion du Théorème A avec une perte de constante 1). Le gain combine donc deux ingrédients distincts : la divisibilité du Théorème A, qui rend les lignes admissibles, et une propriété de rang le long des arêtes de Hecke, qui la propage aux réseaux.

La preuve de `LPprime` a deux étages. L'assemblage est reconstruit : tout réseau reçoit au moins $\frac{q^k-1}{q-1}$ arêtes de type 1, et les rangs fournis par les arêtes s'additionnent parce que la séparation rend la matrice globale congrue à une matrice diagonale par blocs inversible (`rho_lower_bound_of_edge_count`, `isUnit_det_of_one_add`, `goodRank_core`). Le rang par arête est obtenu par une récurrence sur le plus haut poids d'un module de Weyl de $\mathrm{GL}_{m+1}$, avec la formule de dimension de Weyl.

Ce cœur est lu : le module de Weyl dual y est réalisé par des polynômes invariants par addition de colonnes, tordus par les puissances du Frobenius le long de l'orbite, et le modèle local fournit pour chaque arête une base commune aux deux réseaux, d'exposants $\pi_i$ (`elementary_divisor_basis`) ; le rang par arête revient à compter les vecteurs de poids dont l'exposant tient dans la précision.

Le lemme sur les mots est un énoncé de l'export, le Théorème B des arcs (`thmB_at`). Il borne l'exposant d'un morphisme de réseaux cristallins tant qu'il n'y a jamais trois lettres épaisses consécutives. Sans cette condition, la borne d'une suite de $R$ lettres épaisses est en $R^2$ : la propriété de fenêtre sert à éviter cette majoration quadratique.

*Recoupement.* La reconstruction d'Adriazola [Ad, §§ 7 à 12] donne, pour ζ et sous hypothèses, le contenu mathématique que ces lectures encadrent sans l'atteindre : le gain tronqué sort du calcul de hauteur 2, avec pour seuil le nombre de colonnes du diagramme de Young à la position qu'atteint le Frobenius, c'est-à-dire le nœud du plus haut poids ; la somme de premiers lui est comparée terme à terme, avec un reste logarithmique ; et le gain renforcé se paie par un indice de réseaux de Hecke (synthèse, §§ 3.5 et 4.3). Le programme de flot (`lpF`), le rang à précision (`GoodRankK`) et l'assemblage des arêtes, reconstruits à partir de l'export, sont détaillés dans l'annexe technique (T.1). Le rapprochement entre son hypothèse de non-dégénérescence de Hecke et `LPprime` est une conjecture d'appariement (§ 9.5).

*Ouvert.* Ce comptage (`cloud_count`), et les relèvements d'arcs (modules de Wach) qui démontrent le Théorème B. C'est la première des trois articulations ouvertes (§ 7.2).

### 5.6 La division et Ш

*Question.* Pourquoi la division des réseaux par les gains est-elle sûre, et à quel prix ? (synthèse, § 7).

*Nœud.* La borne de Tate–Shafarevich est lue exactement (`VAt`, via `VVle`) :
$$\sum_\ell\log\ell\sum_{1\le e<x^{401}}\operatorname{len}\,\mathrm{Sha}^1_\ell\big(E,\mathbb Q_\ell/\mathbb Z_\ell(-e)\big)\;\le\;\exp(x^\varepsilon/2).$$
Le nœud `LinkN` borne, à chaque étage, la masse pondérée des places **tordues** (où la donnée locale `muAt` diffère de sa valeur de base) par une taille plus une somme de longueurs de Ш ; `DIVinN` en déduit que cette masse tient dans le budget par étage $B_0$, lui-même imposé par `BNBoundsU` ($B_0\le2\,n\,m\,b\,x^\varepsilon$) ; l'erreur de division `EDiv` contient exactement le coût marginal $c_{\mathrm{Div}}\,m\,(B_0+N_c)\,x^{e_{\mathrm{Div}}\varepsilon}$.

*Graphe.* La borne de Ш (8,2 %) a un unique référent direct (§ 2.3). Elle est consommée exactement à la construction de l'hôte : `zero_free_all_of_green_v_win` applique `supplyChi ψ (hV ψ)`. Le **même** corps $E$ porte la sélection des premiers inertes et la borne de Ш. Le chemin se lit donc : Ш borne ce que les places tordues coûtent à chaque étage, et ce coût entre dans le budget linéaire de la division.

*Raccord.* Le terme de preuve précise la forme de la borne (`etaSum_le`). La masse des places tordues de l'étage $j$ est majorée par des termes de taille, par une somme sur les caractéristiques résiduelles des places tordues, où chaque premier ℓ n'est compté qu'une fois, et par $d_{Z_0}(j)\sum_\ell\mathrm{vvTerm}(\ell)$, avec $\mathrm{vvTerm}(\ell)=\log\ell\sum_{1\le e<t}\operatorname{len}\text{Ш}(\ell,e)$. Ш entre donc une fois par premier, avec un **facteur de multiplicité explicite** $d_{Z_0}(j)$ : ce n'est pas une injection conjointe des défauts locaux dans un groupe de Tate–Shafarevich. Les places concernées sont celles dont la caractéristique est l'un des deux **premiers de niveau** de l'hôte, $g_0\ne g_1$ (`Host.g`, `Host.g_level`, `Host.g_ne`), et non $q$ ou $d$ : l'hypothèse de `PairedCharacterConditionAlt` est `NData.l i = Host.g host k`, avec `k : Fin 2` (relu sur l'export le 28/11/2026 ; la formulation antérieure, « l'un des deux premiers de l'hôte », était ambiguë). Cette condition de « caractères appariés » exige la finitude des longueurs de Ш. C'est aussi ce que dit la reconstruction d'Adriazola, où Ш n'intervient qu'aux deux « premiers générateurs » $g_0,g_1$ [Ad, § 17.2].

La fiche de la donnée locale (`NData`) et la définition du défaut vont plus loin. Le défaut local `etaLoc` est la longueur du quotient de la projection du réseau de Hecke sur les espaces propres « bons » par la trace du réseau sur ces espaces : c'est **le module de congruences** de Ribet et Wiles, qui mesure les dénominateurs du projecteur de Hecke. L'analogie des dénominateurs de projection, présentée jusqu'ici comme une motivation, est donc la **définition** même de la quantité bornée. La condition de caractères appariés borne ce module par $\sum_\pi\mathrm{mult}(\pi)\,(\sum_{e<t}\operatorname{len}\text{Ш}(\ell,e)+\text{termes locaux})$, et le facteur $d_{Z_0}(j)$ est la dimension de l'espace de formes de l'étage, qui majore la multiplicité totale.

*Ouvert.* La preuve de cette borne, qui passe par la théorie de Hodge $p$-adique (`conclusion41_of_pAdicHodge_alt`, 4,7 M lignes) et la réciprocité d'Artin. Son schéma est celui de la méthode de Ribet ⟦I⟧ : des congruences produisent des classes de cohomologie galoisienne dans des torsions de Tate, dont Ш majore la taille. C'est la deuxième articulation ouverte, désormais réduite à ce transfert.

### 5.7 La formule CM et son chemin dans le graphe

*Question.* D'où viennent les constantes $-\gamma+\ell(\chi)$ du terme principal, côté archimédien ? (synthèse, atelier 5 et § 5.5).

*Nœud.* Le théorème `CM.DegSt`, démontré dans le projet (`CM.PureDeg.degSt`, fermeture de 114 806 déclarations), énonce :
```
CM.DegSt := ∀ E (corps CM) H χ (caractère de Kronecker) … ,
    2 · deg h (eigLat …)  =  CM.logOm E χ
CM.logOm E χ := γ + log (2π / rootDiscr E) − deriv (LFunction χ) 1 / LFunction χ 1
```
une formule de Chowla–Selberg pour le degré d'Arakelov d'une droite propre d'un objet CM. L'identité algébrique `key_identity5` vérifie que Stirling, cette formule et les termes Γ de `Count5` reconstituent exactement `MAIN`.

*Graphe.* L'index inverse donne le chemin de la formule jusqu'à l'inégalité de division :

1. `CM.DegSt` alimente `ArcCM.Known` (`known_holds`), puis `lamDegSt_logOm₂`, qui affirme que le degré normalisé de chaque droite CM de l'hôte vaut $\tfrac12\log\Omega$ ;
2. `numGood_of_famQ` (1,65 M lignes) et `cmArcDatumFamily_functional_bounded_linear_on_cuspForms` en déduisent une borne sur une fonctionnelle linéaire sur les formes paraboliques, un coefficient du jet en un point CM ;
3. ces bornes remontent par des bornes de réseaux « par pages » (`recursive_page_lattice_bound`) jusqu'à la fabrication (`ontoX`, puis `HypsAlt`) ;
4. de là, elles reviennent dans les enregistrements numériques de la division (`RecNums.logOm`, `HtNums.logOmτ`), puis dans `LinkDIV_at`.

La lecture des normalisations sur l'export a corrigé une interprétation : le $v$ de $\log\Omega=\gamma+\log(\pi/v)-\ell(\chi)$, d'abord pris pour un réel libre, est **défini** comme $\mathrm{rd}_E/2$ (`Host.v`), la moitié du discriminant racine du grand corps hôte (§ 7.4 ; tableau complet dans la synthèse, § 5.5).

*Raccords.* Rubinstein [R2] signale que, pour appliquer son inégalité de pentes, trois applications distinctes doivent coïncider : l'une porte l'intégralité, une autre la hauteur, la troisième le rang. Dans Lean, la question se pose autrement. L'énoncé général `TheoremF` exige les trois propriétés **d'une même famille** $B_i$ : l'intégralité ($B_i(N_i)$ contenu dans le réseau cible), la hauteur ($h(B_i)\le h_i$) et le rang, par une matrice définie comme $Y'^{-1}\,\mathrm{Mat}(B_i)\,Y_i$. Là où la donnée réelle entre, dans `frame_at_of`, $B$ est instancié par **un seul champ** de la structure de division, `DivData.Bk`, l'accouplement des périodes $V(N_u)\to V(R)^\vee$. Le raccord est assuré par construction, c'est-à-dire par le typage ; ce qui reste à comprendre est pourquoi le `Bk` fabriqué possède ces propriétés.

![Le raccord des trois propriétés, lu dans les termes de preuve. L'énoncé général `TheoremF` les exige d'une même famille $B$ ; dans `frame_at_of`, $B$ est instancié par l'unique champ `DivData.Bk` (sortie de `trace_app.py`).](fig/schema_raccord.svg){width=85%}

Deux autres lectures précisent le chemin. Les « bornes par pages » sont des bornes de réseau étage par étage : une page est un étage $j<m$ de la chaîne, et `recursive_page_lattice_bound` transforme, à chaque étage, une condition de réseau en une borne de quotient. Le squelette de sa preuve permet d'aller plus loin. À chaque étage, l'espace des formes paraboliques contient un sous-espace $W$ qui est **exactement** le noyau commun des fonctionnelles « coefficient du jet en un point CM » (`KillQ` et `DetectQ`) ; et la borne de quotient se démontre par un argument classique de déterminant (formule du produit, inégalité de Hadamard), à partir de fonctionnelles « numériquement bonnes » à valeurs dans des droites hermitiennes de degré borné (`NumGood`). Cette étape est **reconstruite** (niveau 4 ; synthèse, § 5.5) : les constantes de Lean coïncident avec celles de la démonstration, jusqu'à la perte de Hadamard $\tfrac12\log\rho$ par vecteur. Et l'identité `key_identity5` n'est qu'une réécriture de `Data.key_identity` : après dépliage des définitions, un terme apparaît des deux côtés et s'annule, et la vérification est faite par `linear_combination`, sans lemme d'identification nommé.

Le tranchage arrière (`trace_app.py --slice`), qui remonte la provenance d'un argument précis, montre la forme de ces fonctionnelles : le jet, en un point CM, d'une section d'un fibré en droites sur une variété abélienne polarisée, à valeurs dans une droite produit tensoriel de droites propres de degré $\log\Omega/2$, dont le degré est borné linéairement en l'ordre du jet (`valLine_ndeg_le`).

*Ouvert.* La troisième articulation se réduit ainsi à l'**existence** de fonctionnelles CM numériquement bonnes, dont le degré est relié à $\tfrac12\log\Omega$ par le théorème CM (`cmArcDatumFamily_functional_bounded_linear_on_cuspForms`, 1,65 M lignes, et `numGood_of_famQ`), et à l'identification du degré d'Arakelov à l'opposé d'une hauteur de Faltings ⟦I⟧.

### 5.8 La fabrication

*Question.* Qui construit les objets qui satisfont toutes ces interfaces à la fois ?

*Nœud.* Au fond de la descente, les flèches convergent vers `UpperTheory.Lit.nonempty_hyps_definite_side_of_closed_bound`. Il domine 35,8 % de la fermeture et produit une structure `HypsAlt` de 46 champs : familles d'espaces hermitiens définis aux signatures prescrites, paramètres de séries discrètes, noyaux thêta à coefficients entiers, périodes rationnelles, et une sélection de réalisations compatibles avec la division. `HypsAlt` reçoit le théorème S (champs `sO`, `sLp`), les masses de Siegel (`hG`, `hU`), le Théorème A (par les lignes servies, `hServ`), le covolume et la correspondance de Langlands locale ; les 46 champs sont dépliés en neuf liens par `goal_of_shape_of_hyps`, puis `topDesWin`.

*Graphe.* Chacun des 46 champs est lu par une projection, toujours dans le même consommateur, `goal_of_shape_of_hyps`. Au niveau syntaxique, aucun champ n'est mort ; savoir si la valeur projetée sert réellement demanderait une analyse de vivacité (§ 8).

*Raccord.* Le graphe des applications montre comment ces champs atteignent le mécanisme. `goal_of_shape_of_hyps` est un branchement pur : une hypothèse `t` se déplie en une fonction à 53 paramètres, appliquée aux champs de `HypsAlt`. 42 champs passent tels quels, sous leur nom ; trois sont transformés ; huit paramètres sont construits à partir des champs de données, surtout la classe de familles `𝒜` et la sélection `σ`. Sur les 46 champs, six sont des **données** (`𝒜`, `σ`, une sélection dépendante `selJ` et trois constantes ou fonctions numériques) et 40 sont des **certificats**, dont le type est une proposition. Le témoin de `t`, `shape_closed_link_n_of_green`, les distribue aux théorèmes de liaison : les champs du théorème S à celui qui produit `LinkS`, les masses à celui qui produit `LinkGLOBAL`, les lignes servies du Théorème A à celui qui produit les parties quadratiques admissibles, et ainsi de suite. On y trouve aussi une condition explicite de carte unique sur les réalisations (`SingleMapCondition`). Le tableau complet est dans `analysis/raccords.md`.

*Ouvert.* Presque tout ce qui reste opaque est ici : la réalisation des gains, les preuves du transport CM, la raison pour laquelle Ш borne les places tordues, et les preuves internes de la quasi-orthogonalité (5,1 M de lignes) et du covolume. C'est la part de la preuve qu'on ne comprend pas en descendant. Elle est massive, mais sa **fonction** n'est plus mystérieuse : elle fabrique des objets qui satisfont des interfaces dont on connaît maintenant le sens.

---

## 6. Frontières de lecture

Un lecteur ne mesure pas des volumes exclusifs. Il choisit des résultats qu'il accepte provisoirement, et cherche à comprendre comment leurs conclusions suffisent. Cette section transforme ce geste en mesure.

### 6.1 Définition

Pour une cible $T$ et un ensemble $B$ de résultats admis, la zone à examiner est l'ensemble des sommets atteints depuis $T$ par un chemin qui ne traverse pas $B$. Pour une preuve Lean, il faut cependant séparer les arêtes de **type** et de **valeur** : admettre un théorème coupe sa preuve, pas les définitions qui servent à lire son énoncé. Notons $E_{\mathrm{type}}$ et $E_{\mathrm{val}}$ ces deux familles d'arêtes. La fermeture accessible sous la frontière $B$ est celle de $T$ dans
$$G_B=\big(V,\;E_{\mathrm{type}}\cup\{(u,v)\in E_{\mathrm{val}}:u\notin B\}\big).$$
Les autres déclarations gardent toutes leurs arêtes, et une définition n'est jamais rendue opaque.

### 6.2 Une frontière n'est pas une somme de dominateurs

Notons $D(b)$ l'ensemble des sommets dominés par $b$, et $C_B$ celui des sommets qui deviennent inaccessibles depuis $T$ quand on **supprime** les sommets de $B$. Alors
$$\bigcup_{b\in B}D(b)\;\subseteq\;C_B :$$
si tout chemin de $T$ à $v$ passe par $b$, aucun ne survit à la suppression de $B$. L'inclusion peut être stricte. Dans le losange $T\to A$, $T\to B$, $A\to D$, $B\to D$, ni A ni B ne domine D, mais D disparaît quand on supprime A et B ensemble. **Une abstraction collective peut masquer un volume que les poids dominés individuels ne voient pas.** La proposition porte sur la suppression de sommets ; la frontière $G_B$, qui garde les énoncés, peut en principe réintroduire des sommets. Notons $R$ la fermeture, $R_{\mathrm{del}}$ la zone atteinte quand on supprime $B$, et $R_{\mathrm{cut}}$ celle de $G_B$ : on a toujours $R_{\mathrm{del}}\subseteq R_{\mathrm{cut}}$, et l'expérience mesure l'écart.

### 6.3 L'expérience

Il suffit de recalculer les constantes du **type** des théorèmes admis, en parcourant leur énoncé dans le DAG des expressions déjà extrait. Le script `frontiere.py` le fait, après un test sur le losange. Les frontières sont emboîtées : le cœur automorphe ; puis sept grandes théories ; puis les mêmes et quatre liens du mécanisme ; puis la même chose avec la formule CM rouverte. Racine : `riemannHypothesis`.

| Théorèmes admis | $\lvert B\rvert$ | décl. | lignes | nœuds | $100\,\%-$ ∪ dom. |
|------------------------------|:--:|------:|------:|------:|----------:|
| aucun | 0 | 100 % | 100 % | 100 % | 100 % |
| le cœur automorphe | 1 | 63,0 % | 58,6 % | 56,6 % | 63,0 % |
| sept grandes théories¹ | 7 | 45,7 % | 36,8 % | 35,0 % | 50,9 % |
| les mêmes + quatre liens² | 11 | 45,6 % | 36,5 % | 34,8 % | 50,8 % |
| les mêmes, `CM.DegSt` ouvert | 10 | 45,6 % | 36,5 % | 34,8 % | 50,8 % |

¹ Fabrication, Ш, Galois, covolume, théorème S, Langlands local, `CM.DegSt`. ² `linkG_fam_noKer`, `linkDIVt_of_rowsF`, `linkN_of_twGood_galoisPreconditions`, `thmAGauss`. Colonnes : part de la fermeture encore accessible sous la frontière, selon les trois mesures ; dernière colonne : ce que laisserait l'union des poids dominés.

![Part de la fermeture encore accessible sous des frontières emboîtées. Le trait noir marque ce que laisserait l'union des poids dominés : l'écart avec la barre « déclarations » est l'effet collectif de l'abstraction.](fig/frontieres.svg)

### 6.4 Trois constats

**L'effet collectif est réel.** Admettre les sept grandes théories cache 54,3 % des déclarations, alors que l'union de leurs poids dominés n'en cache que 49,1 %. Avec la racine virtuelle des cinq énoncés et les sept théories admises, les comptes exacts sont : $|R\setminus R_{\mathrm{cut}}|=797\,042$, contre $720\,807$ pour l'union des poids dominés. **Environ 76 000 déclarations (exactement 76 235) ne servent qu'à l'ensemble de ces théories**, sans appartenir à aucune en propre. Les pourcentages sont identiques, à l'arrondi, avec la racine `riemannHypothesis` seule.

**Garder les énoncés ne réintroduit presque rien.** On trouve $|R_{\mathrm{cut}}\cap B|=5$ (deux théorèmes de $B$ ne sont atteints qu'à travers les autres) et $|(R_{\mathrm{cut}}\setminus B)\setminus R_{\mathrm{del}}|=3$ : les énoncés des grandes théories ne parlent, à trois déclarations près, que d'objets déjà nécessaires ailleurs. La différence entre couper les preuves et supprimer les sommets, essentielle en principe, est négligeable ici.

**Ouvrir un lien du mécanisme ne change presque rien.** Admettre en plus les quatre liens du mécanisme, ou rouvrir la formule CM, déplace les parts d'au plus 0,2 point environ. Leurs preuves partagent l'essentiel de leurs dépendances avec le reste. C'est un constat de partage, non d'inactivité : une dépendance partagée peut être indispensable (§ 8).

### 6.5 Ce qui reste : l'infrastructure

Le plus instructif est ce qui **reste**. Même quand toutes les grandes théories sont admises, la fermeture accessible compte encore 45,6 % des déclarations, dont environ 568 000 du projet et 101 000 des bibliothèques (Lean, Mathlib). Le mécanisme propre pèse 0,3 % ; mais les objets dont parlent ses énoncés (groupes unitaires, réseaux hermitiens, séries thêta, données d'hôte) et les lemmes qui les relient forment une infrastructure massive. Lire la preuve au niveau du squelette ne demande pas les grandes théories ; cela demande cette infrastructure, au moins au niveau de ses définitions. **Le mécanisme est petit ; son vocabulaire ne l'est pas.**

Cette mesure est une mesure de dépendances, non d'effort cognitif. Une déclaration accessible n'est pas une déclaration qu'il faut lire, et une infrastructure bien conçue se lit par ses interfaces. Mais elle donne une borne honnête à l'affirmation « le mécanisme pèse 0,3 % » : ce chiffre dit ce qui appartient au mécanisme, non ce qu'il faut maîtriser pour le comprendre.

---

## 7. Valider une lecture

Une dépendance n'est pas une explication. Pour dire ce qui a été compris, il faut une échelle, des pièces justificatives, et la possibilité d'être réfuté.

### 7.1 Une échelle de reconstruction

| Niveau | Signification | Pièce justificative |
|---|---|---|
| 1 | une dépendance est identifiée | un chemin explicite dans le graphe |
| 2 | l'énoncé est lu | une transcription, avec ses hypothèses |
| 3 | le rôle mathématique est identifié | une interprétation argumentée |
| 4 | le passage est reconstruit | une déduction écrite, avec hypothèses, normalisations et erreurs |

La relecture externe est un indicateur distinct : à ce jour, elle n'a eu lieu pour aucun nœud. L'échelle n'est pas une mesure de la compréhension, et nous ne calculons aucune moyenne. Le niveau peut varier le long d'un même chemin ; un niveau 4 ne vaut que pour ce qui est effectivement reconstruit (une identité, par exemple), pas pour les hypothèses qu'il faut réaliser pour l'appliquer.

Pour un **raccord** entre deux énoncés, le graphe des applications (§ 3.4) permet une échelle plus fine : **localisation** (un chemin est identifié), **instanciation** (les arguments effectifs sont extraits), **identification** (les objets sont reconnus identiques, comme même nœud ou même champ, avec une compatibilité apparente des types ; un indicateur distinct dirait si Lean l'a vérifié, ce que l'outil ne fait pas), **reconstruction** (la déduction est écrite), **explication** (on sait ce qui échouerait sans lui), **transformation** (une alternative est démontrée et recertifiée). Les sept raccords étudiés au § 5 atteignent les niveaux 2 à 4 de cette échelle (`analysis/raccords.md`).

Au-delà de la reconstruction, deux critères complètent ces échelles sans en créer une nouvelle. **Expliquer les contraintes**, c'est dire pourquoi une hypothèse est nécessaire au mécanisme, par un contre-exemple ou un calcul de coût : la condition $H+F\ge0$ du bilan court, ou l'unicité du certificat de comptabilité dans le modèle relaxé (*Démêler la preuve*, § 10.7), en sont des exemples. **Transformer de façon vérifiée**, c'est modifier la preuve formelle et la faire revérifier ; l'expérience E22 (§ 8) en est un premier exemple, modeste. Une transformation réussie ne démontre pas à elle seule une compréhension complète : elle établit seulement qu'un fragment peut être modifié sans casser la preuve.

### 7.2 Le squelette annoté

Si l'on ne devait garder qu'une poignée d'énoncés pour raconter la preuve, ce seraient ceux-ci.

| Nœud | Ce qu'il dit | § | Niveau |
|---|---|:-:|:-:|
| `zeroFreeOn_of_tiedWin_cyc` | familles et majoration sur leurs fenêtres, critère de Landau ⇒ non-annulation pour $\operatorname{Re}s>\tfrac12$ | 5.2 | 4 pour la déduction sous ces trois hypothèses |
| `Comparison₂.formB` | critère analytique de Landau sur des fenêtres arbitrairement éloignées | 5.2 | 4 sous les données de croissance, de prolongement et de résidus de `PoleData` |
| `level_gm_le_on_family_scales` | chaîne et hôte compatibles à chaque échelle ⇒ $G_\psi(x)\le x^{1/2+(e_D+e_L+7)\varepsilon}$ | 5.2–5.3 | 4 sous les certificats de pentes et de caractères |
| `ch_balance` | $\mathrm{ASK}-\mathrm{MAIN}=\mathrm{De}$ | 5.3 | 4 (l'identité) |
| `core_gm`, `gmA_eq` | la somme gardée donne `Level.Gm` après normalisation, avec $\delta_2\ge x^{-\varepsilon}$ et contrôle des parasites | 5.3 | 4 pour cette déduction |
| `frame_at_of`, `DivData.Bk` | intégralité, hauteur et rang portent sur un même champ | 5.7 | 3 |
| `HostFactsS`, `HostRaw` | ramification de l'hôte hors d'un ensemble $S$ | 7.3 | 2 |
| `ch_top` | `gapA` ≤ crochet d'erreur | 5.4 | 3 |
| `linkCore` | quatorze interfaces ⇒ le bilan de pentes | 5.4 | 3 |
| `each_unit_bound_statement` | onze prédicats du record ⇒ $\mathrm{ASK}\le\mathrm{MAIN}+$ erreurs (E17) | 5.4 | 3 (appariement et provenances) ; 4 pour la dérivation, sous la forme moyennée de (A3) |
| `key_identity5` | taille archimédienne = `MAIN` + erreur | 5.7 | 4 (l'identité) |
| `LinkG_at` | premiers ≤ gains, place par place | 5.5 | 2 |
| `thmAGauss` | $v_p(D^a\Theta)\ge a\,p/(p^2-1)-O(\log a)$ | 5.5 | 3 |
| `VWin`, `LinkN` | Ш borné ; places tordues dans le budget | 5.6 | 2 (le défaut, module de congruences : 4) |
| `LinkDIV_at` | pente du réseau divisé ≤ `MAIN` + erreurs | 5.7 | 2 (l'étape des pages : 4) |
| `CM.DegSt` | $2\widehat{\deg}=\gamma+\log(2\pi/\mathrm{rd}_E)-L'/L(1,\chi)$ | 5.7 | 3 |
| `HypsAlt` | existence des objets | 5.8 | 1 |

Ce tableau se lit comme une carte de ce qui reste à faire, non comme un score : une seule articulation indispensable non comprise suffit à bloquer la reconstruction. Les trois niveaux 2 du milieu, `LinkG_at`, `VWin`/`LinkN` et `LinkDIV_at`, sont précisément les trois **articulations ouvertes** : la réalisation des gains, le mécanisme par lequel Ш borne les places tordues, et le transport de la formule CM jusqu'à la division. Le raccord de trois applications distinctes, que Rubinstein [R2] signale comme nécessaire à son argument par propagation des pentes, est en revanche assuré dans Lean par construction (§ 5.7).

### 7.3 Quand une lecture est réfutée : une étude de cas

Le graphe ne sert pas seulement à illustrer une lecture ; joint à un argument mathématique, il permet de la réfuter et de la corriger. Deux opérations distinctes y interviennent : un contre-exemple mathématique réfute la transcription, puis l'exploration de l'export identifie ce qui avait été oublié.

*La première lecture.* Une version antérieure de notre lecture transcrivait `HostFactsS` ainsi : hors de $\{2,q\}$ et de $d$, tout premier est non ramifié dans l'hôte.

*Le test.* L'hôte doit contenir le corps découpé par le caractère ψ étudié. Prenons $\psi=(\frac\cdot5)$ : son corps est $\mathbb Q(\sqrt5)$, où 5 est ramifié, donc 5 est ramifié dans l'hôte. Or les congruences $q\equiv3\pmod8$ et $d\equiv7\pmod{16}$ interdisent $q=5$ et $d=5$. La transcription est donc fausse, ou l'énoncé dit autre chose.

*Le retour à l'export.* La réimpression de `HostFactsS.mk` montre un paramètre oublié : un ensemble fini $S$ de premiers, qui contient 2 et $q$ mais pas $d$. La non-ramification n'est affirmée que hors de $S\cup\{d\}$. L'index inverse mène à `hostFactsS`, qui instancie $S$ par les premiers divisant $Q_Sq$, et `HostRaw.mk` impose que tout facteur impair de $Q_S$ soit décomposé dans $\mathbb Q(\sqrt{-d})$. Le premier 5 est dans $S$ : ramifié dans l'hôte, décomposé dans $\mathbb Q(\sqrt{-d})$, absent des sommes. Les énoncés cités sont reproduits dans `analysis/extraits/`.

### 7.4 D'autres corrections, même cycle

Le même cycle (lire, interpréter, tester, revenir aux énoncés) a corrigé plusieurs autres lectures, que nous consignons parce qu'elles montrent où se glissent les erreurs :

- **une normalisation** : le paramètre $v$ de $\log\Omega$, d'abord lu comme un réel libre, est défini par $v=\mathrm{rd}_E/2$ (`Host.v`) ;
- **une égalité qui n'en était pas une** : `Count5` encadre la taille d'une colonne ; il ne l'égale pas, et seule la minoration sert ;
- **un décompte** : une version affirmait que chaque grande théorie était utilisée par 11 à 35 déclarations ; l'index inverse donne un unique référent direct (§ 2.3) ;
- **une unité** : les poids sont en lignes de l'export (enregistrements d'expressions), non en lignes de source ;
- **le rôle de Ш**, révisé deux fois avant d'être lu sur le chemin `VWin` → `supplyChi` → `LinkN` → `DIVinN` (§ 5.6) ;
- **le changement de corps des pages**, une troisième étude de cas, où le sens de la méthode s'inverse. Ce n'est plus le graphe qui réfute une lecture : c'est un raisonnement mathématique qui révèle une obligation oubliée et oriente l'exploration du graphe. Notre reconstruction de l'étape des pages par un déterminant (synthèse, § 5.5) supposait des fonctionnelles à valeurs dans le corps de base. Or une forme à valeurs dans une extension peut détecter tous les vecteurs rationnels sans que son prolongement soit injectif : $x+\sqrt2\,y$ sur $\mathbb Q^2$. La lecture de `NumGood` a confirmé que les valeurs vivent dans des extensions quelconques. Elle a aussi conduit au lemme qui répare le défaut, `FreeQuotientRank.kerCore_holds` (19 621 lignes propres), qui passe à un corps commun par clôture normale et descente galoisienne, à partir de la stabilité de `NumGood` par plongement. La reconstruction est maintenant énoncée sur ce corps commun.
- **le rôle de `NoRel`**, une deuxième étude de cas complète. Première lecture : la densité de Behrend et la propriété de fenêtre, démontrées par `dropping_proposition_holds`, servent aux gains, puisque l'index inverse les place sur le chemin `field_lemmas_except_seven` → `linkG_fam_noKer`. Test : on suit les projections dans les deux consommateurs du paquet ; ils n'en extraient que deux autres clauses, et la clause de Behrend n'est jamais lue. Correction : la propriété utile est portée par un champ de l'hôte, `Host.second_set_no_relation`, et sert, par des grappes d'au plus deux lettres épaisses, le lien côté Galois `LinkN`, non `LinkG` (carnet, E12 → E13). Cette correction a motivé l'analyse systématique des clauses inertes (§ 8).
- **une hypothèse portée mais non lue, puis une normalisation**, en confrontant l'archive à l'article de Banks [Bk]. Question : pourquoi la paire $(q,d)$ dépend-elle de l'échelle ? Première lecture : le théorème B en $q$ et $d$ reçoit une hypothèse dont la première clause repose sur l'annulation d'un invariant cyclotomique, que seule la taille de $q$ et $d$ assure ; nous en avions fait le noyau de la réponse (carnet, E40). Test : dans le terme de `theoremB_of_admitted`, cette hypothèse n'a qu'une occurrence, qui en extrait la seconde clause ; la première n'est pas lue. La contrainte est ailleurs, dans l'énoncé du théorème local A : un terme $r\,b/l$ à faire tenir sous $m\,b$ (E42, E43). La correction contenait elle-même une erreur : elle comparait une perte par unité de rang à une perte totale, et concluait à un écart de coefficient qui disparaît à normalisation égale (E43).

Aucune de ces erreurs n'aurait été détectée par la seule cohérence du récit. Toutes l'ont été par un retour à l'énoncé exact.

---

## 8. Branches mortes, portées, remplaçables

Une preuve de dix-sept millions de lignes produite avec l'IA n'a aucune raison d'être économe. Mais « non exploité » a trois sens, qui ne se vérifient pas de la même façon.

![Trois sens de « non exploité », et ce qu'il faut établir pour passer de l'un à l'autre.](fig/branches.svg){width=62%}

**Des branches jamais atteintes.** Une partie du projet n'est pas dans la fermeture. Lipponen [Li] compte 146 437 modules du projet utilisés sur 175 187 : environ 16 % des modules source ne servent pas aux énoncés de `Main`. Ce décompte porte sur les modules ; au niveau des déclarations, l'export ne contient que les constantes utilisées, et quatre seulement y sont hors de toute fermeture (§ 4.1). L'échafaudage « littérature » du § 5.1 en fait partie. Ce sont des branches mortes au sens strict, pour cet artefact et ces cibles ; les retirer du source demanderait encore de contrôler les imports, la compilation et les métaprogrammes.

**Des branches atteintes mais seulement portées.** Une déclaration peut être dans la fermeture parce qu'un énoncé la mentionne, sans que son contenu serve. Rubinstein [R2, III.13] recense 195 déclarations et signale des champs de structures qu'aucune projection ne semble lire, ainsi qu'un champ de type `True` ; jae-63 [B] relève que 191 théorèmes `*_of_literature` sur 195 n'utilisent jamais leur paquet d'hypothèses (sur l'espace de noms `UpperTheory.LiteratureTheorems`, nous comptons 4 déclarations sur 259 qui en lisent un champ : les populations diffèrent) ; [G] trouve dix définitions de corps `True`, dont neuf dans la fourniture de `HypsAlt`. Notre propre test est plus prudent : chacun des 46 champs de `HypsAlt` est lu par une projection (§ 5.8). Une projection lue ne suffit pourtant pas ; il faut savoir si la valeur projetée sert. Nous avons fait cette analyse pour les conclusions conjonctives. Pour chaque théorème du projet dont la conclusion est une conjonction (après les quantificateurs), `inertes.py` suit dans tous ses référents les projections effectivement appliquées. Il traite les éliminateurs, les β-rédex et la transmission aux paramètres des théorèmes appelés, sur huit niveaux au plus. L'analyse se veut conservatrice : tout usage non suivi (fonction non analysée, budget de huit niveaux épuisé, cas inconnu) compte comme une lecture. C'est une propriété de conception, non un théorème, et elle était fausse dans deux cas : un théorème passé comme argument fonctionnel à un éliminateur (`And.elim f h`), ou un éliminateur appliqué à plus d'arguments que prévu, perdait sa trace. Le défaut a été trouvé en préparant la transformation décrite plus bas (carnet, E22) et corrigé ; les chiffres ci-dessus sont ceux de l'outil corrigé, qui retire 18 cas sur l'original et 13 sur l'édition compacte de la preuve courte. Le script n'a pas été audité indépendamment. Neuf candidats restent non résolus. Sur 89 056 candidats, **5 729 théorèmes (6,43 %) livrent au moins une conclusion que personne ne lit** ; ces théorèmes totalisent 19 107 composantes, dont 8 525 inertes (une proportion de 44,6 %, propre à ces seuls théorèmes, non un taux global), et 707 sont entièrement inertes. Le cas le plus lourd, `member_exists_baseLattice_alt` (48,8 M lignes dominées), ne voit jamais lue sa clause `ExBL`. Le paquet de densité de Behrend (`field_lemmas_except_seven`) est démontré, puis déstructuré par ses deux consommateurs, qui n'en projettent que d'autres clauses. Les théorèmes qui ne servent qu'à une composante inerte pèsent au moins 1,45 M lignes, soit 0,14 % de l'export. C'est une borne inférieure, parce que ces preuves passent souvent par des sous-paquets partagés, et c'est un volume attribué, non un gain obtenu après une transformation recertifiée. Les 48,8 M lignes dominées par `member_exists_baseLattice_alt` ne sont pas le poids de sa clause `ExBL`.

**Une géométrie vide.** Nielsen a relevé des anomalies réelles : un prédicat `anyGeometry` défini par `fun _ _ _ => True`, un modèle géométrique dégénéré dont une application est nulle, des identifications de réseaux par `rfl`, et une « hauteur » définie par la quantité à laquelle on la compare. Les treize objets signalés (liste de Zeng [Z]) sont tous dans la fermeture. Deux critères, calculés sur l'export, en précisent le statut.

- **Les projections.** Le prédicat Γ est rangé dans un champ `geo`, rempli par `trivial`, puis relevé et recopié. Ses deux seuls lecteurs servent à reconstruire la structure ; le seul consommateur de contenu ne lit que l'autre champ.
- **La frontière en données.** On remonte depuis les treize objets en ne traversant que des définitions. On atteint 21 définitions, toutes internes ou à valeurs propositionnelles, et 52 théorèmes. Toutes les sorties sont des propositions (`∃`, `Nonempty`), sauf Γ, qui est porté sans être lu. Un consommateur n'accède au témoin d'un `∃` que par élimination vers une proposition ou par `Classical.choose`, qui est opaque : dans les deux cas, il n'en connaît que les propriétés énoncées. Celles-ci disent seulement que le témoin recopie les données de lignes. La frontière en données est un résultat syntaxique, non un théorème de non-interférence.

La hauteur est une expression explicite, et la borne utile (`hExpl6_lower`) en élimine le seul terme géométrique. Pour les inégalités centrales, nous avons calculé exactement ceci : la fermeture de `divClausesR_of` ne contient aucun des treize objets examinés (`revindex.py path`, selon nos conventions d'extraction), ce qui confirme [Z]. C'est une absence de dépendance syntaxique, non une indépendance sémantique générale ; les réserves sur le choix classique et les types dépendants demeurent. L'ensemble pèse 0,02 % des lignes. Ces objets sont des branches **portées** (Γ, un champ jamais lu) ou **vides** (un témoin d'existence sans contenu), non des failles ; ici « mort » est réservé à ce qui est hors de la fermeture. Remplacer ces objets par une structure minimale et recertifier reste une expérience à faire. Une dépendance partagée peut d'ailleurs être indispensable : que l'ouverture de `CM.DegSt` change à peine la fermeture accessible (§ 6.4) traduit un partage de dépendances, non une inactivité.

**Des branches utilisées mais remplaçables.** C'est le sens fort du **court-circuit** : réaliser la même interface par un chemin plus court ou plus clair. Plusieurs candidats sont proposés dans la littérature :

- le remplacement de Landau en fenêtres par un théorème d'oscillation de Kaczorowski–Pintz [H] ;
- une variante de Behrend **en dimension fixe** [R2, III.3], qui suffit si les clients de `hostThickExists` n'exigent qu'une densité de type $x^{-\varepsilon}$ ;
- une preuve de l'inégalité de pente moyenne par **propagation des pentes** [R2, proposition M4], distincte du chemin Lean `TheoremF`, qui relit le rôle du théorème S comme un contrôle de rang des images ;
- des hypothèses qui ne servent que sommées ou en moyenne [R2, H2, H7].

Aucun de ces candidats n'est un court-circuit tant qu'il n'a pas été substitué dans la preuve formelle et recertifié : il faut vérifier les types exacts et tous les consommateurs, exclure toute circularité, et mesurer la fermeture réellement remplacée. Ces indices suggèrent des détours ; seule une substitution recertifiée l'établirait.

**Une substitution recertifiée existe.** Le 25/11/2026, L. Sernau a publié une réécriture complète [Se], démontrant les cinq mêmes énoncés, textuellement identiques, et vérifiée par plusieurs noyaux [Su2, R3]. Nous avons passé l'export de son édition lisible (574 Mo, empreinte conforme à celle publiée) dans nos outils : 17 s d'extraction, une minute pour la fermeture et les dominateurs.

- **La taille.** La fermeture de `riemannHypothesis` compte 216 559 déclarations, contre 1 468 390, soit 6,8 fois moins ; celle des cinq énoncés, 216 567 contre 1 468 414. Elle a 80,7 M enregistrements d'expressions contre 1 065 M ; ce rapport de 13 est indicatif, l'édition compacte, au source quatre fois plus court, en ayant 93,3 M.
- **Les noms.** Aucune déclaration du projet d'origine ne survit sous son nom complet, hors des énoncés.
- **Les concepts.** On les cherche par le dernier composant du nom. Les noms de tout ce que nos contrôles désignaient comme inerte, porté ou vide n'y sont pas retrouvés : `anyGeometry`, le modèle dégénéré, le paquet de Behrend, `ExBL`, `hExpl6`. Ni ceux de `LPprime`, du Théorème B des arcs (modules de Wach) et de `divClausesR_of`. La route courte peut remplacer ou internaliser les propriétés correspondantes : une absence de nom n'est pas une absence de concept. Siegel–Weil, Selmer et les représentations galoisiennes restent ; la sélection des places éparses y utilise directement la construction de Behrend de Mathlib (`Behrend.map`), que la preuve d'origine utilisait aussi.
- **Les clauses inertes.** La même analyse (`inertes.py` corrigé, 769 s, avec le filtre « projet » `New.*`) trouve 106 théorèmes concernés sur 2 354 candidats (4,50 %, contre 6,43 %) et 165 composantes inertes, contre 8 525 : le nombre absolu baisse d'un facteur 52, la fréquence beaucoup moins. L'inertie mesurée n'explique pas la compression globale.
- **La structure.** L'épine dorsale est lisible : `New.grh` → `star_inequality` (l'inégalité principale $m\cdot\mathrm{rem}\le fa\log^5b$, 72 % des déclarations) → `integral_forms_long` (une borne inférieure sur le logarithme du déterminant de Gram augmenté de deux fois le coût d'intégralité, 45 %) → bornes de dénominateurs de Selmer → construction de représentations galoisiennes (19 %).

Le mot « indice » invite ici à un rapprochement trompeur. Chez Sernau, `IndexLe` mesure ce que coûtent, premier par premier, les combinaisons qui rendent les formes entières pour toutes les torsions admises. Dans la preuve d'origine, `IndefSide.boundsMu` part d'une majoration du covolume de chaque module et utilise les corrections de recollement pour borner la pente du dual. On sait suivre chaque quantité jusqu'à son emploi. Pour passer d'une preuve à l'autre, il faudrait encore identifier les réseaux, leurs métriques et les directions que Sernau doit ajouter quand la famille est de rang incomplet. Le cas de deux réseaux rationnels de même rang permet de faire le calcul à la main. [Synthèse, atelier 5](synthese.html#atelier-5.-la-comparaison-dans-un-réseau).

**Une transformation locale, recompilée.** Sur l'édition compacte, compilée localement (2 h 15, 6,6 Go, axiomes standard), nous avons retiré du Théorème B court (`Data.enough_forms`) ses deux clauses de positivité, que son unique consommateur ignore. Le projet recompile (5 min), ce qui fait vérifier chaque déclaration par le noyau de Lean ; les axiomes sont inchangés et les fichiers d'énoncés identiques. Ce n'est pas une recertification au sens de [Su2, R3] : aucun noyau indépendant n'a rejoué la preuve modifiée, et le comparateur officiel, qui demande 64 Go, n'a pas été lancé. Le gain net est nul selon l'analyse des dépendances de l'export d'origine (aucun nouvel export n'a été produit), parce que les preuves retirées servent ailleurs. C'est le cas d'école de la distinction entre clause inerte et preuve morte : une clause inerte ne raccourcit la preuve que si sa démonstration n'est pas partagée (carnet, E22).

Une réécriture établit qu'on peut se passer d'un ingrédient, non que cet ingrédient était vide dans l'original : le Théorème B des arcs y est remplacé par d'autres arguments, et sa disparition ne dit rien de son rôle dans la route d'origine. Chercher les courts-circuits de cette route et comprendre ce qu'ils révèlent est l'objet d'un travail distinct, en préparation.

---

## 9. Discussion

### 9.1 Ce que le graphe ne peut pas décider

Un graphe de dépendances « ne peut pas décider » de la validité d'un argument [G] ; il ne décide pas davantage de son sens. Nos mesures ont trois limites structurelles. Le graphe **sur-approxime** l'usage, puisque toute constante citée dans un terme de preuve compte. La mesure en **lignes** dépend de l'ordre de sérialisation. Et trois étapes restent **humaines** : le choix des prédicats d'interface, le regroupement en composantes, la traduction. Ce que l'on peut garantir, c'est la séparation : chaque affirmation de cet article est soit un calcul reproductible sur l'export, soit une lecture d'énoncé citée, soit une interprétation marquée ⟦I⟧.

Les conclusions négatives demandent une précaution particulière. « X n'est pas utilisé » est une assertion sur cet artefact, cette convention d'extraction et ces racines ; elle ne dit rien d'une nécessité logique, ni de toute autre formalisation de la même mathématique.

### 9.2 Vers un graphe d'inférences

Un graphe de dépendances ne code pas une conjonction. Un théorème qui demande à la fois A, B et C se représente mieux par un nœud d'inférence à trois entrées, ce qui est le cas de `linkCore` avec ses quatorze interfaces. Encore faut-il garder les paramètres : des preuves indépendantes de $\exists x\,P(x)$ et de $\exists x\,Q(x)$ ne donnent pas $\exists x\,(P(x)\land Q(x))$. Un tel graphe ferait apparaître l'une des vraies difficultés de la preuve, qui est de satisfaire **simultanément**, sur les mêmes objets, des exigences presque contradictoires. C'est précisément ce que fait `HypsAlt`, et c'est pourquoi la fabrication ne se remplace pas par un inventaire d'analogies locales.

**Découper, raccorder, transformer.** La méthode a désormais trois temps. **Découper** : dominateurs, interfaces et frontières délimitent les composantes et mesurent leur poids. **Raccorder** : le graphe des applications suit les objets à travers les termes de preuve, et établit ou réfute l'identité de ce que plusieurs énoncés supposent. **Transformer** : chercher des preuves plus courtes ou plus claires des mêmes interfaces, ce qui est l'objet du travail sur les courts-circuits (§ 8). Le deuxième temps était le moins outillé ; il a suffi à régler deux raccords que la lecture des énoncés laissait ouverts, celui des trois cartes et celui de la moyenne sur les colonnes.

### 9.3 Travaux connexes

Plusieurs travaux ont paru dans les jours qui ont suivi l'annonce ; les descriptions qui suivent reprennent ce que chacun dit de lui-même, consulté le 24/11/2026.

**Vérifications de l'artefact.** Sutherland [Su] publie l'export et ses rejeux par plusieurs noyaux. Rubinstein [R] et Lipponen [Li] recompilent l'archive et en auditent les axiomes et les dépendances. Ces travaux certifient ; ils ne cherchent pas à expliquer.

**Reconstructions mathématiques.** La version 2 du texte de Rubinstein [R2] (265 pages, écrite avec plusieurs modèles d'IA) explique la preuve dans le cas de ζ en **redémontrant** des implications : l'inégalité principale découle d'hypothèses H0–H11, l'application globale demande H12, et la construction de données satisfaisant simultanément ces contrats n'est pas reconstruite. Slijepčević [S] donne une esquisse complète, comparée au source ; Adriazola [Ad] remonte depuis `riemannHypothesis` et réécrit chaque mécanisme en mathématiques usuelles ; sa version du 27/11/2026 (73 pages, cas de ζ) démontre la réduction analytique et énonce un théorème conditionnel, sous vingt-deux hypothèses qu'il nomme *landmines* et qu'il dit ne pas avoir encore appariées aux déclarations Lean (§ 9.5). Ces textes sont plus complets que le nôtre sur le contenu ; ils suivent l'ordre déductif ou celui du code source.

**Analyses du graphe.** Le « blueprint » de jae-63 [B] indexe le source et dessine les déclarations à profondeur au plus 4 de l'énoncé. Le dépôt de sounkou-bioinfo [G] lit l'export avec un outil en C, comme nous, pour tester une objection de vacuité : seules 85 déclarations dépendent des quatre témoins incriminés. Ces analyses mesurent et localisent ; elles ne traduisent pas les interfaces.

**Depuis le 24/11.** Les lectures se sont multipliées.

- **Des expositions.** Le classeur d'exercices dirigé par Nelson [Ne] expose la preuve en fiches ; il suit la réécriture de Sernau, et un instantané figé suit la route d'origine en citant ses déclarations [Ne0]. Le manuscrit de [M] est une autre exposition de la réécriture. L'article de Banks [Bk] en expose l'organisation et démontre en entier la réduction analytique, l'identité du reste et l'inégalité principale ; nous l'avons confronté à l'archive (carnet, E38 à E50).
- **Une objection et sa contre-expertise.** Nielsen a objecté que la géométrie de la preuve est vide ; Zeng [Z] a montré, par le graphe de dépendances, que les inégalités centrales n'en dépendent pas (§ 8).
- **Une preuve courte.** Sernau a publié une réécriture [Se], vérifiée par Sutherland [Su2] et Rubinstein [R3].

Le passage de la validité à la compréhension est désormais un travail collectif. Il se fait par des lectures partielles, dont celle-ci, et par des réécritures.

**Notre position.** Cet article part du graphe calculé sur l'export, comme [G], mais cherche, comme [S] et [Ad], le sens mathématique, en se limitant aux interfaces entre composantes. Ce qu'il apporte en propre tient aux six contributions du § 1. Nous ne revendiquons pas la nouveauté de la méthode en général : une comparaison avec la littérature sur la reconstruction et l'explicabilité des preuves formelles, et sur leur compression, reste à faire.

### 9.4 Trois lectures d'une même preuve

Il y a désormais trois manières de tenir cette preuve. La première est l'artefact : dix-sept millions de lignes que Lean certifie. La deuxième est sa structure : quatorze interfaces dans `linkCore`, quelques grandes composantes, un arbre des dominateurs, des frontières. La troisième est un récit : une multiplicité de Stepanov devenue divisibilité, des couches empilées par des relèvements thêta, une pente plafonnée par des tailles exactes, un terme principal qui se compense, un équilibre qui donne ½. Passer de la première à la deuxième est un calcul ; cet article l'a fait. Passer de la deuxième à la troisième est une lecture ; la synthèse l'a tentée.

Ce passage n'est pas à sens unique. Chaque lecture est confrontée aux énoncés et à des contre-exemples, et la structure est réinterprétée quand une lecture tombe (§ 7.3). La dernière étape de la figure ci-dessous est un objectif : aucune relecture extérieure n'a encore eu lieu. Le récit ne remplace pas les conditions dont dépend la validité du mécanisme, et trois articulations restent à comprendre. Mais la méthode dit déjà où elles sont, ce qu'elles pèsent, et ce qu'il faudrait lire pour les franchir.

![Une reconstruction itérative. Le repérage des interfaces se calcule ; leur regroupement, leur traduction et leur interprétation sont des opérations sémantiques.](fig/reconstruction_iterative.svg){width=60%}

### 9.5 Apparier une reconstruction conditionnelle à l'export

La reconstruction d'Adriazola [Ad] et la lecture par le graphe ont des forces complémentaires. La première démontre, sous hypothèses, le contenu de l'étage de fabrication que nous n'atteignons pas ; la seconde sait dire si un énoncé figure dans l'artefact, sous quelle forme, et qui le consomme. Son auteur pose lui-même la condition : une hypothèse admise hérite du contrôle de Lean dès qu'on l'a **appariée** à une déclaration, ce qui demande que l'énoncé Lean dise ce que dit le texte et que les objets soient les mêmes. C'est un raccord au sens du § 7.1, et les outils du § 3.4 s'y appliquent. Trois issues sont possibles pour chaque hypothèse :

1. **appariée** : énoncé équivalent, objets identifiés (niveau « identification » de l'échelle des raccords) ;
2. **écart** : la différence est documentée, et l'on sait laquelle des deux formulations corriger ;
3. **absente** : l'énoncé n'existe pas dans l'export, et l'hypothèse reste à démontrer.

Le tableau qui suit est un point de départ, non un résultat (il suit une lecture complète de [Ad]). Toutes les lignes ont été confrontées énoncé contre énoncé, sauf les quatre énoncés de budget et d'existence (29/11/2026 : carnet, E23 à E29) ; l'état de chacune est indiqué. Ailleurs, les déclarations indiquées sont des **candidates**, repérées par leur rôle dans nos lectures.

| Hypothèse de [Ad] | Contenu | Déclarations candidates | État |
|---|---|---|---|
| 17.3, théorème 17.10 | borne du défaut aux deux premiers générateurs par des longueurs de Ш, le nombre de classes et des termes de taille ; borne du défaut total par étage | `TwistedPlaces.GeneratorPrimeEtaBound`, `etaAt_le_g`, `etaLoc_le_rhs_alt` ; `etaSum_le`, `vvTerm`, `gset` | **appariés** (carnet, E28) : $\eta_{j,l}\le\log l\cdot d_j^0(Cx^C\eta_{\rm sz}+2/l^2+VV_r+v_{hE})$, terme pour terme ; `etaSum` $=H_j$, `vvTerm` $=V_l$. Lean somme `vvTerm` sur tous les premiers et remplace son $R_j^{\rm tw}$ par une table par classes de premiers |
| 17.9, corollaire 17.19 | $V_{g_0}+V_{g_1}$ et le défaut hors des générateurs dans le budget par étage | `VVle`, `VWin` (toutes les longueurs finies, somme sur tout ensemble fini de premiers) ; table `lamB` et clauses de `AdmT` ; `LinkN_at`, `DIVinN_at` | première moitié **appariée** par un énoncé plus fort ; seconde moitié de forme différente (E28) ; le corollaire est `DIVinN_at` |
| 8.3 | intégralité du noyau thêta renormalisé en coordonnées de groupe formel | `normalisedFamily_standardBases_integrality` (qui conclut `ThetaExpansionAllPlaces`) ; forme locale `Loc.B0`, dans `Loc.AdmB` | **appariée** (carnet, E23) : même énoncé, mêmes objets (idéal premier à $2d$, $\delta^{12}=\Delta$, signe $-1$), théorème démontré, sur le chemin de `allChi` par `hServ`. Les facteurs de cadre relèvent de 11.3 |
| 10.1, 11.3 | des coefficients de jets aux réseaux de formes entières, sur un modèle local commun | `FormalGroupSystem.adm7` (10.1) et le groupe `adm2`–`adm7` de `FormalGroupSystem.admitted` ; pour la chaîne réelle : `admissible_at_each_site`, sous `AdmAtEnt2`, démontré par `inert_theta_admissibility_of_complex_multiplication` | **appariées dans leur forme, producteur identifié** (carnet, E25 et E26) : théorème sur le chemin de `allChi` par `servH_row` ; contenu non lu (environ 2 M de lignes) |
| 10.3, lemme 10.4 | transport d'un opérateur de Hecke à travers un relèvement | `KernelCommutationUpToUnits` | **appariés** (E25) : même relation, mêmes polynômes symétriques élémentaires en $t_r+1$ variables ; démontré |
| 12.3, et proposition 12.4 | non-dégénérescence locale de Hecke avec des parts $\kappa_v$ ; borne de l'indice de la source | `SelectionLemmas.Conclusion1`, démontré par `theta_kernel_expansion` à partir de `LPprime` (étape élémentaire : `RestJ`) ; instance réelle `LemmaVVolumeGeneral`, d'où les deux premières clauses de `admG1` | **appariées** (carnet, E23 et E24) : mêmes énoncés et mêmes constantes, $p^{\tau+\beta S}M\subseteq P+\operatorname{span}C_\beta$ avec $\lvert C_\beta\rvert\le d\,m^{\beta+1}e_{\beta+1}(\kappa)$, puis longueur $\le e(d\tau+2S\sigma d)$ ; `NP` est sa source $\Lambda$, `yProd` son $y_C^m$ |
| 10.5 (démontré chez lui), corollaire 9.2 | divisibilité de la chaîne sur la source | `LowTermBound` (abstrait), `UAt` (chaîne tordue réelle), `Pend.LowAt` ; théorème `prv_and_kernel_commutation_up_to_units_of_rests` | **appariés** (E25), sur le chemin de `allChi` par les lignes servies. Sur la branche `LinkG`, la clause correspondante de `admG1` est satisfaite par une chaîne nulle (`zeroCh`, `vKge_zero`) : elle y est portée, non exploitée |
| (théorème 9.1, démontré chez lui) | gain tronqué $g_A$ | `ThmAGauss`, `topTerm`, `capL`, `Fnum`, `split_bound_eleven_one` | **appariée dans sa forme** (E23) : même seuil (`capL` $=C_s$) ; Lean ajoute un terme de flot et retranche $\gamma\,\mathrm{Wcap}$ |
| 10.6 | inclusions aux deux extrémités de la chaîne | source : `G.NP` (E24) ; cible, côté chaîne : `TwU.CmpLite` (E26) | **en partie** ; l'auteur signale qu'aucune déclaration ne correspond exactement |
| 13.1 | l'application de périodes est entière, de hauteur bornée | `DivData.OneMapIntoCC` et la clause `htMap … ≤ h` de `LatGeom` ; clauses de `LinkDIV_at` | **appariée dans sa forme** (E26) ; producteur non remonté |
| (théorème 13.4, démontré chez lui) | inégalité de pente moyenne pour une famille | `Formalism.HN.TheoremF`, `Lnk.Frame_at` | **apparié** hypothèse par hypothèse (E26) ; son reste est plus fort que celui de Lean |
| 14.5 | bornes de Gram des périodes de Bessel | `LinkS_at` (conclusion du théorème S), `InputSG` | **appariée** (E26) : mêmes trois bornes, même normalisation par $D^*$, même $\sigma=x^{-C_H}$ ; sur le chemin de `allChi` |
| 14.2, lemme 14.4 | colonnes de Bessel représentant les applications de périodes ; restriction par isométries | `BesselId` (clause de `LinkDIV_at`) ; `Lnk.MatReal_at`, `frame_at_of` | **appariée** (E27) : `Bu u φ F = a · besS u (U φ) (V F)`, $a\ne0$, une identification commune de la cible |
| 15.1, théorème 15.2 | hauteur de l'application de périodes et pente de la cible | septième et neuvième clauses de `LinkDIV_at` (borne (3.5), variation de $h_u+A\log T_u$) ; producteur `linkDIVt_of_rowsF` | conséquence **appariée** (E27) ; l'hypothèse elle-même (normes des noyaux, facteurs de cadre) non confrontée ; producteur non lu |
| théorème 16.5 (démontré chez lui) | correction finie par étage | huitième clause de `LinkDIV_at` | **apparié** (E27) : $\lvert E_{uj}-A\log(g_0g_1)\rvert\le C\,B_0$ |
| 15.3, proposition 15.4 | formule de masse ; premier auxiliaire $T_u$ | `SiegelMassRatioCM`, théorème `massRatio_all_unramified_cmFields` ; `Lnk.Count_at`, `count_at_of` | **appariées** (E27) : même rapport de masses, avec $c=1$ ; `IsCMUnram` ne pose aucune condition en 2, ce qui tranche le point laissé ouvert par l'auteur ; mêmes encadrements de $\log T_u$ |
| 15.5, proposition 15.6 | réseau de base ; minoration de sa pente | `Lnk.SlopesM_at`, `slopesMF_of_count` | conséquence **appariée** (E27), même erreur $N_TaL(1+m/k)$ ; la description du réseau par invariants non confrontée |
| 17.16, proposition 17.17, 17.18 | cadre hermitien des réseaux de Hecke ; le discriminant du réseau projeté est le défaut plus un multiple du rang ; il entre dans la pente de la cible | `BlockDat.etaW` (longueur locale de `Tl` par `cutZ`) ; `DefFam.jw_le` ; `Indef.IndefSide.boundsMu` | **localisées et appariées dans leur forme** (carnet, E29) : `jw ≤ etaJW + dZ·(…)`, puis $\mu(R^\vee)\le\mathrm{meanLog}\,\kappa+\sum l_3+\dots+\sum_jE_2(j)$ où $E_2$ est la somme pondérée des indices tordus divisée par le rang. Réseaux et forme non dépliés |
| 17.2, 17.5 | élagage des réseaux de Hecke ; comparaisons Hecke–Galois aux autres premiers | `restRowsFiniteGroupCard` ; hypothèses de `PairedCharacterConditionAlt`, `NLink.Hypotheses₂` | candidates, non comparées |
| (16.4), (16.5), définitions | exposants de la correction finie, dont le programme de flot sur l'orbite | `EatC`, `EatI`, `EatX`, `EatT` (cités par l'auteur), `lpF`, `LemmaFe` | transcrites de la source par l'auteur ; un terme d'orbite non encore énoncé chez lui |
| 18.3 | une même famille en chaque point de chaque fenêtre | `nonempty_hyps_definite_side_of_closed_bound`, `HypsAlt`, `GChi` | **écart** : un décalage par point chez lui, tous les décalages dans la source |
| (§ 7, écart de nœuds) | $c_h\ge755$ pour coïncider avec la source | l'enregistrement standard cité par l'auteur ($T_O=\lceil x^{377}\rceil$, $4T_O^2+2t_r\le h_0$) | **écart** corrigé par l'auteur |

La proposition 3.1 de [Ad] (le bilan des sept inégalités) n'est pas une hypothèse : elle est démontrée chez lui, et son analogue est `each_unit_bound_statement` (§ 5.4 ; annexe technique, T.5). Les deux dérivations ont le même certificat.

**Bilan au 29/11/2026** (carnet, E23 à E28). Sur les vingt-deux hypothèses de [Ad], sept sont appariées (8.3, 10.3, 12.3, 14.2, 14.5, 15.3, 17.3), trois le sont dans leur forme avec un producteur identifié ou localisé (10.1, 11.3, 13.1), deux en partie (10.6, 17.9), deux ne le sont que par leur conséquence (15.1 par le théorème 15.2, 15.5 par la proposition 15.6), deux ont des candidates non comparées (17.2, 17.5), et quatre sont des énoncés de budget ou d'existence, non confrontés (6.1, 12.6, 13.5, 18.3). Les hypothèses 17.16 et 17.18 (le cadre hermitien des réseaux de Hecke, l'entrée du discriminant dans la pente de la cible) rejoignent le groupe « forme appariée », qui compte donc cinq hypothèses. Onze de ses théorèmes ont un analogue démontré dans l'export : 3.1, 9.1, 10.4, 10.5, 12.4, 13.4, 15.4, 15.6, 16.5, 17.10, 17.17. **Aucune hypothèse confrontée n'est absente de l'export.** Dans un cas l'appariement tranche une question que l'auteur laissait ouverte : la formule de masse est certifiée sans condition au premier 2 (`IsCMUnram` n'en contient pas). Aucune hypothèse confrontée ne s'est révélée absente.

**Quand la reconstruction affirme plus que l'export.** L'appariement a un sens précis : il transfère la certification de Lean à l'énoncé de la reconstruction, pas à sa démonstration, et seulement dans la mesure où les énoncés coïncident. Deux cas montrent la limite. Le théorème 13.4 de [Ad] conclut avec un reste $4\min\{U,H\}$, sans terme $\log\lvert\mathcal W\rvert$ ; `TheoremF` conclut avec $4u\log(1+H/u)+\log\lvert\mathcal W\rvert$, qui est plus faible dès que $H\ge(e-1)u$. Sa proposition 12.4 borne l'indice par $d_u\tau_p+d_MJ$ ; `Conclusion1`, appliqué au sous-réseau ramifié, donne $d_M(\tau+\mathrm{io})$. Dans les deux cas l'énoncé de la reconstruction est plus fort : il n'est pas certifié, et sa preuve doit être relue pour elle-même. L'issue « écart » du début de ce paragraphe a donc deux sens, qu'il faut distinguer : l'export contient un énoncé différent (les nœuds, le décalage), ou un énoncé plus faible.

Un troisième enseignement touche au § 8. La clause de divisibilité de `admG1` est satisfaite, sur la branche des gains, par une chaîne nulle (`zeroCh`, `vKge_zero`), parce que la conclusion de `linkG_at_core` ne dépend pas de la chaîne. Un appariement qui se serait arrêté à l'énoncé de `LatticeGrowthBound` aurait pris cette clause pour le théorème de composition ; c'est en remontant à son producteur qu'on trouve le vrai (`LowTermBound`, `UAt`), sur une autre branche. **Apparier un énoncé ne suffit pas : il faut suivre l'instance.**

Un quatrième concerne les conclusions négatives. Les hypothèses 17.16 et 17.18 ont d'abord été déclarées « non localisées », après une recherche par nom sur « discriminant » et « congruence » (carnet, E28). C'était faux : dans l'export, l'indice local s'appelle `jw` et le défaut `etaW`. En remontant les consommateurs depuis un énoncé déjà apparié (`DIVinN_at` → `InEta` → `jw_le` → `boundsMu`), on les trouve en quatre étapes (E29). C'est la règle du § 5.1 appliquée à l'appariement : **une absence ne s'établit pas par une recherche textuelle, même sur l'export ; elle s'établit en suivant le graphe.**

Ce programme a un intérêt de méthode, au-delà de ce cas. Une reconstruction en langue ordinaire et une preuve formelle ne se valident pas l'une l'autre globalement ; elles se raccordent énoncé par énoncé, et chaque raccord a un statut. Les écarts sont aussi instructifs que les appariements : celui des nœuds a été trouvé par l'auteur en confrontant sa chaîne à un enregistrement de la source, et il aurait rendu fausse, telle qu'énoncée, l'identification de ses objets à ceux de Lean.

---

## Annexe. Reproductibilité

**Les données.** L'export `solution.ndjson.zst` publié par Sutherland [Su] (7,7 Go, 62 Go décompressés) a été lu en flux le 21/11/2026, sans être décompressé sur disque. Nous n'en avons pas conservé d'empreinte, et nous ne lui substituons pas celle d'une version ultérieure. La passe d'extraction se lance par `zstd -dc --long=30 solution.ndjson.zst | tools/deps OUT` (environ 13 Go de sortie, quelques heures sur un portable) ; tout le reste se calcule sur `OUT`. L'empreinte SHA-256 de `challenge.ndjson.zst` (les énoncés) commence par `c24ef99d`, et celle de l'arbre des dominateurs publié (`decl_domtree.tsv.gz`) par `3f73fa59`. Ce que nous décrivons est la preuve contenue dans cet export, rejoué par trois noyaux. Son lien avec les fichiers `.lean` repose sur la chaîne d'export de Sutherland, et aucune ré-exportation indépendante, en bac à sable, n'en a encore confirmé l'empreinte. L'export de l'édition lisible de la preuve courte (`readable-solution.ndjson.zst`, [Su2]) a été vérifié en flux : l'empreinte SHA-256 du flux décompressé commence par `baf221c8`, comme celle publiée.

**Les empreintes SHA-256.** « Vérifiée » signifie recalculée par nous sur le fichier lu ; « publiée » signifie relevée dans la liste de Sutherland, sans recalcul de notre part.

| Artefact | SHA-256 | Statut |
|---|---|---|
| `solution.ndjson.zst` (preuve originale, lue en flux le 21/11) | `61a8938ad5f5e57397c1c0e3b954916af546d9004ade01c3555744a681b05381` | publiée ; **la nôtre n'a pas été conservée** |
| `solution.ndjson` (décompressé) | `5ea74b912147c5c93cc2b6d70cc727cf908df2f62ac6a20480a3fa02f6be244e` | publiée |
| `challenge.ndjson.zst` (énoncés, original) | `c24ef99dab3556a52c7fb886e03cf22a242f3b96f82ae4cc40539e5d2f678ac6` | vérifiée, identique à la publiée |
| `challenge.ndjson` (décompressé) | `bd484ac9886a96f26b1d9a7a59ebd45b7a70d102c015d4f31f9302bbdd6ab2b9` | publiée |
| `decl_domtree.tsv.gz` (arbre des dominateurs, notre sortie) | `3f73fa5917627b00baa809b46fb59f6db4d3582b0366936d376b5fa11768ecaf` | vérifiée |
| `readable-solution.ndjson.zst` (Sernau, lisible) | `7e99e474ecb7351f8ae2dbca76acab33eb5bfe5e626af34a4f298306762ac09d` | vérifiée ; flux décompressé `baf221c81749bf4bcbd6cd56238adfb4e8e780c38ef92d6a7ab458d57df36fc1`, identique au publié |
| `compact-solution.ndjson.zst` (Sernau, compacte) | `d558294b0c2c659b76118cc8af8aa24c42464a22e1c0180440fa46997a4518c3` | vérifiée ; flux décompressé `ab7b4223b9bd748a1aa68bdb63afb6d6264121fc834aadba7ba3d3796c32115b`, identique au publié |
| `challenge.ndjson.zst` (Sernau) | `ddc9f046c1f4f60954fad7e903075016488385fdccd3f571495a6250b7a15a05` | vérifiée ; flux décompressé `20eb99a04b40f6afe1b44931e7ee82b15208542517dc588ace9634acffc41694`, identique au publié |
| `rh-check-outils-v1.2-2026-11-27.tar.gz` (notre instantané) | `7573002fbb88efd5bf23e254c50ba91535b4767f01bacb4724af044c1daf21ff` | vérifiée ; manifeste fichier par fichier joint |

**Les calculs.** Le tableau suivant indique, pour chaque résultat, le script et les fichiers d'entrée.

| Résultat | Script | Entrées et sorties |
|---|---|---|
| graphe, fermetures, dominateurs | `deps.c`, `analyse_export.py` | `OUT`, `decl_domtree.tsv.gz` |
| index inverse, référents (§ 2.3) | `revindex.py` | `analysis/points_entree.txt` |
| énoncés réimprimés | `show.py` | `analysis/extraits/` |
| interfaces (§§ 3.3, 5.4) | `interfaces.py`, `organes.py` | `analysis/interfaces.tsv`, `organes.tsv` |
| trois pondérations, mécanisme (§ 4) | `poids.py`, `fig_poids.py` | `composantes.txt`, `mecanisme.txt`, `poids_*.csv` |
| frontières (§ 6) | `frontiere.py`, `fig_frontieres.py` | `frontieres.txt`, `frontieres_resultats*.txt` |
| schémas réels (§§ 2.3, 3, 5.7) | `fig_schemas.py` | `decl_spine.txt`, `interfaces.tsv`, `points_entree.txt` |
| applications instanciées (§§ 3.4, 5) | `trace_app.py`, `lexpr.py` | `analysis/raccords.md` |
| clauses inertes (§ 8) | `inertes.py` | `analysis/inertes.tsv` (22 h sur un M1 de 16 Go) |
| objets de Nielsen, frontière en données (§ 8) | `occ.py`, `frontiere_donnees.py`, `poids.py` | `analysis/nielsen_objets.txt`, `raccords.md` (E16) |
| preuve courte (§ 8) | `deps.c`, `analyse_export.py`, `query.py` | `export_short/out_read`, `raccords.md` (E18) |

L'exemple de descente du § 5.3 montre l'usage de `show.py`, `query.py` et `revindex.py`.

**Instantané et tests.** Les scripts, listes et résultats cités dans cette version sont figés dans `analysis/instantanes/rh-check-outils-v1.2-2026-11-27.tar.gz` (archive déterministe, empreinte SHA-256 commençant par `7573002f`, manifeste fichier par fichier). Les archives `v1.0-2026-11-25` et `v1.1-2026-11-26` ont été régénérées au fil des mises à jour et ne doivent pas être prises pour l'état de leur date ; `tools/tests.py` en vérifie le fonctionnement sans l'export, notamment en recalculant les poids publiés à partir de l'arbre des dominateurs. Le dossier `analysis/` contient aussi les empreintes des fichiers analysés (`checksums.sha256`).

**Historique des correctifs.** 1.6.1 (30/11/2026) : annexe technique, T.9 ajoutée (vingt et un noms de déclarations retirés de la synthèse lors de son allègement) ; renvoi à l'atelier de la synthèse renuméroté (ancien atelier 6, maintenant atelier 5) ; la référence [Syn] désigne la version 5.6. 1.3 (26/11/2026) : version publiée. 1.3.1 (27/11/2026) : E22 décrite comme une transformation **recompilée** (non recertifiée par un noyau indépendant), gain de fermeture présenté comme une prévision ; caractère conservateur de `inertes.py` décrit comme un objectif de conception, faux positifs corrigés ; empreintes SHA-256 complètes des artefacts ; critères « expliquer les contraintes » et « transformer de façon vérifiée » au § 7.1.

La révision de travail du 28/11/2026 précise le choix commun de l'hôte, le rôle de la densité des places épaisses et la localisation de Landau (§§ 5.2–5.3). La comparaison des covolumes figure au § 8.

1.6.2 (19/12/2026, révision de travail) : confrontation à l'article de Banks [Bk] (carnet, E38 à E50) : § 7.4, une hypothèse portée mais non lue et une erreur de normalisation ; § 9.3, mention de [Bk] ; annexe T.2, les six classes de premiers et la taille de la paire.

1.6 (29/11/2026) : § 9.5, appariement des tailles archimédiennes et de Ш (carnet, E27 à E29) : la formule de masse certifiée sans condition en 2 ; le lien de division comme porteur de 13.1, 14.2, 15.2, 16.5 ; la borne du défaut aux deux premiers générateurs ; l'entrée du défaut dans la pente de la cible, d'abord dite non localisée après une recherche par nom, puis trouvée en remontant les consommateurs.

1.5 (29/11/2026) : § 9.5, appariement des hypothèses de [Ad] sur les premiers inertes et sur les pentes (carnet, E23 à E26) ; bilan sur les vingt-deux hypothèses ; deux cas où la reconstruction affirme plus que l'export ; la clause portée par une chaîne nulle.

1.4 (28/11/2026, révision de travail) : l'annexe technique reçoit, sans changement de fond, les lectures de l'export que la synthèse 4.5 ne garde plus (T.1 à T.8) ; § 5.5, recoupement avec la reconstruction d'Adriazola ; § 5.6, les deux premiers où Ш intervient sont les premiers de niveau $g_0,g_1$ de l'hôte, relu sur l'export ; § 9.5, programme d'appariement des hypothèses de [Ad] aux déclarations ; premiers appariements : 8.3, 12.3, proposition 12.4, 10.3, 10.5, et la forme de 10.1 et 11.3 (29/11/2026, E23 à E25) ; la clause de divisibilité de `admG1` est portée par une chaîne nulle sur la branche `LinkG`.

## Annexe technique. Lectures de l'export transférées de la synthèse

*Cette annexe reçoit, sans changement de fond, les passages de la synthèse (version 4.4.1) qui citent les déclarations Lean : la synthèse 4.5 n'en garde que le contenu mathématique et renvoie ici. Sauf mention contraire, les renvois « § n », « atelier n » et « partie I » y désignent les paragraphes de la [synthèse](synthese.html), dans sa numérotation inchangée ; « carnet » désigne `analysis/raccords.md`. Les statuts (lu sur l'export, reconstruit, ⟦I⟧) sont ceux de la synthèse.*

### T.1 La chaîne des gains : admissibilité, flot, rang à précision, assemblage, comptage (synthèse, § 3.5)

**La chaîne des gains, lue sur l'export.** Le gain exigé par `LinkG_at` combine cinq éléments, que l'on lit séparément.

*Admissibilité.* Le premier ingrédient est le Théorème A de la route d'origine, noté ici $A_{\rm orig}$ pour le distinguer des Théorèmes A, B, C de la réécriture de Sernau. Sous la forme d'une borne uniforme (sa conclusion avec une perte de constante 1, `SplitConstantsUniformBound 11 1`), il rend **admissibles** les lignes « servies » de la construction. Il n'est pas dans la fermeture des deux théorèmes de famille qui concluent `LPprime` : la divisibilité qu'il fournit et sa propagation aux réseaux sont démontrées séparément.

*Le flot.* Le coût de troncature a, sur l'export, la forme exacte d'un **programme de flot** sur l'orbite de Frobenius. Sur une orbite de longueur $d$, avec des capacités $D_s\ge0$ aux positions $s\in\mathbb Z/d$ et un premier $l$, avec $d\ge2$, un flot attribue des quantités $x_{s,i}\ge0$ aux couches **impaires** $i<d$. Une couche lancée en $s$ pèse $l^i$ en $s$ et $1$ en $s+i$, d'où les contraintes $\sum_il^ix_{s,i}+\sum_ix_{s-i,i}\le D_s$. Le corollaire du Théorème A minore la valuation par le gain brut $\frac l{l^2-1}\sum_sD_s$ diminué du flot maximal $F^*$ (`lpF`). En sommant les contraintes, $\sum_{s,i}(l^i+1)x_{s,i}\le\sum_sD_s$, d'où $F^*\le\frac{\sum_sD_s}{l+1}$, puisque $l^i+1\ge l+1$ ; le certificat dual est la constante $y_s=\frac1{l+1}$. **Il y a égalité si et seulement si** la solution unique du système cyclique $l\,x_s+x_{s-1}=D_s$ est non négative, car l'égalité force la saturation de toutes les contraintes et l'annulation des couches $i\ge3$. Cette solution vaut
$$x_s=\frac{\sum_{k=0}^{d-1}(-1)^kl^{d-1-k}D_{s-k}}{l^d-(-1)^d}.$$
La condition locale $D_{s-1}\le l\,D_s$ pour tout $s$ suffit, en groupant les termes deux par deux. Elle n'est pas nécessaire : pour $l=3$ et $D=(3,1,0,0)$, la solution $x=(1,0,0,0)$ est non négative sans que l'équilibre ait lieu. Le lemme lu sur l'export (`LemmaFe`) suppose $d$ pair et $D_{a'}\le l\,D_a$ pour tous $a,a'$, ce qui est un cas particulier. Dans le cas saturé, le gain restant vaut $\frac l{l^2-1}\sum_sD_s-\frac{\sum_sD_s}{l+1}=\frac{\sum_sD_s}{l^2-1}$. Si la solution cyclique a une composante négative, la borne n'est pas atteinte, et il faut résoudre le programme général. Le théorème nommé `linear_programming_input_of_hypotheses` n'utilise pas ce programme : il empaquette les deux théorèmes de famille (E8). Les deux « programmations linéaires » ne doivent pas être confondues, et le lien entre les capacités $D_s$, les seuils `cap` et les gains effectifs reste à établir.

*Le rang à précision.* Le second ingrédient est une propriété de **rang $p$-adique**, `LPprime`, que concluent les deux théorèmes de famille. Pour tout réseau $L$ de $\mathbb Q_q^{m+1}$, avec $\mathbb Q_q$ non ramifiée sur $\mathbb Q_p$, il existe des arêtes de Hecke en $p$ aboutissant à $L$ et des fonctionnelles attachées à leurs sources, séparées modulo une puissance de l'uniformisante, dont l'accouplement avec l'espace cible est de rang au moins $(1-\kappa)\dim$ à la précision $p^D$. Cette propriété est exigée sous une condition de pavage des orbites de Frobenius. Le « rang à la précision $p^D$ » a un sens exact. `GoodRankK` demande une application $O$-linéaire $u:O^n\to A$ et une matrice $M$ à coefficients dans $O$ telles que $M\,\Phi(u(x))=p^Dx$ pour tout $x\in O^n$, où $\Phi$ rassemble les fonctionnelles. Pour la matrice entière $B=\Phi\circ u$, cela **équivaut** à : $B$ est injective et ses $n$ facteurs invariants vérifient $s_i\le D$. En effet, si $B=U\,\big[\mathrm{diag}(p^{s_i});0\big]\,V$ (forme de Smith), $M=V^{-1}\big[\mathrm{diag}(p^{D-s_i})\mid0\big]U^{-1}$ convient quand tous les $s_i\le D$. Réciproquement, $MB=p^DI_n$ force l'injectivité, et la colonne $i$ de $MU$, restreinte aux $n$ premières composantes, vaut $p^{D-s_i}$ fois la colonne $i$ de $V^{-1}$, qui a un coefficient inversible : d'où $D-s_i\ge0$. Comme la longueur de l'image de $B$ modulo $p^{D'}$ est $\sum_i(D'-s_i)_+$, on en tire $\operatorname{len}\ge n(D'-D)$ pour $D'\ge D$ : le rang à précision est une borne inférieure sur une longueur tronquée, de la même forme que les profils ci-dessus. C'est une caractérisation de la restriction $B=\Phi\circ u$, non du rang de $\Phi$ en général ; et que l'accouplement réel soit entier n'a pas été vérifié.

*L'assemblage des arêtes.* La preuve de `LPprime` a deux étages, et le premier est élémentaire et reconstruit. Tout réseau de rang $k$ reçoit au moins $\frac{q^k-1}{q-1}$ arêtes de Hecke de type 1, avec $q=p^{n'}$ : c'est le nombre d'hyperplans de $\mathbb F_q^k$. Si chaque arête fournit, à la précision $p^D$, un rang au moins égal à $(1-\kappa)\dim V$ divisé par ce nombre, les rangs s'additionnent. Le lemme qui le permet tient en deux lignes. Soit $R$ un anneau de valuation discrète d'uniformisante $\pi$. Si les blocs diagonaux vérifient $M_jB_j=\pi^DI_{r_j}$ et si les blocs croisés de $MB$, pour $M=\operatorname{diag}(M_j)$, sont dans $\pi^{D+1}R$, alors $MB=\pi^D(I+\pi C)$ avec $C$ entière. Comme $I+\pi C$ est inversible sur $R$, $M'=(I+\pi C)^{-1}M$ vérifie $M'B=\pi^DI$. C'est la matrice **normalisée** qui est inversible, non nécessairement la matrice brute. Sur l'export, la séparation se fait modulo $w^{c^*}$ avec $c^*>8D$ (`isUnit_det_of_one_add`, `goodRank_core`) ; les unités relatives de $w$, $p$, $D$ et $c^*$ sont à vérifier.

*Le comptage des poids.* Le second étage, le rang par arête, est obtenu par une récurrence sur le plus haut poids $\lambda$ d'un module de Weyl de $\mathrm{GL}_{m+1}$. Elle part des poids « plats » $(A,0,\dots,0,-B)$, avec une perte de précision explicite et logarithmique en $a$ à chaque pas, et compare les dimensions par la formule de dimension de Weyl. Les poids de base portent, aux positions retenues, des coefficients $a_s$ en tête et $-b_s$ en queue, qui rappellent la paire $(a,b)$ de la troncature de Riesz ⟦I⟧. Lu sur l'export, le cœur de cette récurrence est un énoncé classique de théorie des représentations. Le module de Weyl dual est réalisé comme espace de polynômes en les coefficients d'une matrice, homogènes d'un poids donné et invariants par addition de colonnes (`dualWeyl`). Le réseau attaché à un réseau $L$ est le produit tensoriel, sur les positions de l'orbite de Frobenius, de ces modules tordus par les puissances de σ (`HL`). Pour chaque arête, le modèle local fournit une base commune aux deux réseaux de l'arête, $(x_i)$ pour la source et $(p^{\pi_i}x_i)$ pour le but (`elementary_divisor_basis`) : la dilatation de l'arête agit diagonalement sur des vecteurs de poids ⟦I⟧. Le rang par arête revient alors à compter les vecteurs de cette base dont l'exposant tient dans la précision. La formule de dimension de Weyl ne contrôle pas, à elle seule, la distribution de ces exposants : ce comptage (`cloud_count`) et la base de produit tensoriel (`ten_basis`) ne sont pas lus.

### T.2 L'hôte : conditions exactes (synthèse, § 3.4)

**Les conditions exactes, lues sur l'export.**

- **La paire.** Elle vérifie `HostHyp` : $q$ et $d$ premiers, $q\equiv3\pmod8$, $d\equiv7\pmod{16}$ et $\left(\frac{-d}q\right)=1$.
- **Une condition plus forte** (`Top.pairHyp`) : tout premier impair $p\le Y^{\varepsilon/5}$ est décomposé dans $\mathbb Q(\sqrt{-d})$. S'y ajoutent les identités de réciprocité $\left(\frac{-q}a\right)=\left(\frac aq\right)$ et $\left(\frac{-d}a\right)=\left(\frac ad\right)$ pour $a$ impair, qui reflètent $q,d\equiv3\pmod4$.
- **La structure galoisienne.** Le groupe est modélisé comme $E_0\times H$, avec $E_0=\mathbb Z/2\times\mathbb Z/2$ et un sous-groupe Φ d'indice 2 (`D5.InPhi`). Un premier est inerte (`IsInert`) s'il diffère de 2, $q$ et $d$, et si son Frobenius sort de Φ.
- **Les faits de ramification** (`HostFactsS`). Ils portent sur un **ensemble exceptionnel** fini $S$, qui contient 2 et $q$ mais pas $d$. Hors de $S\cup\{d\}$, tout est non ramifié ; $d$ est ramifié avec une inertie d'ordre 2 ; pour $p\in S$, l'inertie et le Frobenius restent dans Φ, et ces premiers ne sont jamais comptés comme inertes. La construction (`HostRaw.mk`, `hostFactsS`) prend $S$ égal à l'ensemble des premiers divisant $Q_Sq$, où le module $Q_S$ est premier à $qd$, divisible par $2^{e+2}$, et n'a que des facteurs impairs $\ell$ avec $\left(\frac{-d}\ell\right)=1$. Pour les premiers du conducteur de ψ (par exemple 5 pour $\psi=(\frac\cdot5)$), deux raisons distinctes jouent : ils sont ramifiés dans le corps découpé par ψ, que $E$ contient, donc dans $E$ ; et, comme facteurs de $Q_S$, ils sont décomposés dans $\mathbb Q(\sqrt{-d})$ par hypothèse de construction, donc absents des sommes. Le sous-groupe Φ est exactement $\mathrm{Gal}(E/\mathbb Q(\sqrt{-d}))$ (`toE` en fait la coordonnée testée par `InPhi`). La version 3.2 écrivait « hors de $\{2,q\}$ et de $d$, tout est non ramifié » : c'était une transcription erronée.
- **Six classes de premiers** (`primeClass`), testées dans cet ordre : `ram2` (premiers divisant $Q_S$), `ramQ` ($l=q$), `ramD` ($l=d$), `splitK` ($\left(\frac{-d}l\right)=1$), `signal`, `inertClass`. Le premier $q$ reçoit sa propre classe avant que le symbole de Jacobi soit testé, bien que $\left(\frac{-d}q\right)=1$. Cette classe décide du traitement local : aux premiers de classe `splitK`, la longueur portée par la table n'est non nulle qu'en certaines places (les colonnes de `Decl`) ; `SplitRowPrime` écarte nommément $q$, $d$ et les deux premiers de niveau, où la répartition canonique n'a aucune colonne (carnet, E44, E50).
- **La taille de la paire.** `Host.qd_big` : $q,d>4tr+1$. Treize de ses 77 référents directs utilisent la taille ; sur le chemin du théorème B, c'est `SpecialSmall.at_one`, qui en tire l'inégalité $2r\le l$ de `SpecialSmall.midG_alg` et fait tenir le terme $r\,b/l$ du théorème local A (`boundA`) sous le budget $2C\,f\,m\,b$. `V.JointWin` demande en outre $q,d>2X^{401}+1$ pour la borne de Ш (carnet, E39 à E43).
- **Les sommes tronquées** (`askExp`). `ASK` se développe par orthogonalité en sommes $\sum_n\Lambda(n)\psi(n)\,(a/n-w)_+$ : la troncature de Riesz est écrite dans la définition même.

### T.3 Les normalisations de la période Ω (synthèse, § 5.5)

**Les normalisations, lues sur l'export.** Le $\log\Omega$ du bilan (atelier 5) et le `logOm` du théorème CM sont la même quantité, à condition de bien lire trois définitions. Le corps $E$ n'est pas le corps quadratique : c'est le **grand corps hôte**, de degré environ $x^{2+8\varepsilon}$, et $\mathrm{rd}_E$ est son discriminant racine.

| Objet | Expression | Déclaration |
|---------------------|-----------------------------------------|------------------------|
| discriminant racine de l'hôte | $\mathrm{rd}_E=\lvert d_E\rvert^{1/[E:\mathbb Q]}$ | `Host.rdE`, `NumberField.rootDiscr` |
| paramètre $v$ | $v=\mathrm{rd}_E/2$, par définition | `Host.v` |
| caractère | $\chi_{-d}$, caractère quadratique modulo $d$ premier, $d\equiv3\pmod4$ | `chiK`, `IsKroneckerChar` |
| constante $\ell$ | $\ell=\operatorname{Re}\,L'/L(1,\chi_{-d})$ | `dlogL D 1`, `logDerivativeAtOne` |
| $\log\Omega$ du bilan | $\gamma+\log(\pi/v)-\ell$ | `SizeData₂.logOm`, `NumDatum.logOm` |
| `logOm` du théorème CM | $\gamma+\log(2\pi/\mathrm{rd}_E)-L'/L(1,\chi)$ | `CM.logOm` |
| raccord | $\operatorname{Re}\,\mathtt{CM.logOm}(E,\chi_{-d})=\log\Omega$, par dépliage des définitions | `exists_kronecker_logOm_re`, `exists_kronecker_cmLogPeriod_eq` |
| degré d'une droite propre | $2\deg_h=\mathtt{CM.logOm}(E,\chi)$ | `CM.DegSt` (`eigLat`) |
| degré normalisé | $\mathrm{ndeg}=\deg/[K:\mathbb Q]=\tfrac12\log\Omega$ | `MLine.ndeg`, `LamDegSt`, `lamDegSt_logOm₂` |
| usage dans le bilan | $-a\log\Omega$, par colonne et par étage | `SizeData₂.MAIN`, `RecNums.logOm`, `HtNums.logOmτ` |

Pour $E=\mathbb Q(i)$, $\mathrm{rd}_E=2$ et $v=1$ : on retrouve la ligne $\frac12(\gamma+\log\frac{2\pi}2-L'/L(1,\chi_{-4}))$ du tableau précédent. Deux points restent non lus. Le passage du degré $\deg_h$ de `CM.DegSt` au degré normalisé de `LamDegSt` se fait par `lam_ind_len_deg` et `cmLieStatements_iff_library`, dont nous n'avons lu que les énoncés. Et l'identification du degré d'Arakelov à l'opposé d'une hauteur de Faltings reste une interprétation ⟦I⟧ : un degré n'est pas, en général, le logarithme d'une période individuelle.

### T.4 L'étape des pages dans l'export (synthèse, § 5.5)

**Ce que fait l'export.** C'est un argument de déterminant à la Siegel, où les fonctionnelles sont des dérivées en des points CM. `NumGood` porte sur une forme `φ : V →ₗ[K] K₁` à valeurs dans un corps de nombres $K_1$ quelconque, avec des longueurs comptées aux places de $K_1$ (indice de ramification compris) et des degrés normalisés par $[K_1:\mathbb Q]$ ; `DetectQ` quantifie sur tous ces $K_1$. Le lemme de séparation est `FreeQuotientRank.kerCore_holds` (19 621 lignes propres), démontré par clôture normale du compositum et descente galoisienne (`GaloisDescentStatement`). Le pont `qbridge_of_numGood` démontre la condition (3) pour `NumGood` (témoin `comp (AlgHom.toLinearMap e) f`) et conclut `QBridgeAt`, qui contient exactement les hypothèses de la proposition sur un corps commun. Les constantes coïncident : l'hypothèse du pont est « hauteur de $t_i$ $+\,C_{\rm arch}+B_{\rm deg}+\frac12\log\rho\le$ borne visée », et la constante finale de `qat_of_kill_detect` est $C_c=C_h+3C_0+C_d$ ($C_h$ pour les hauteurs des $t_i$, $3C_0$ pour les trois bornes archimédiennes de `RoomAt`, $C_d$ pour $\log\dim$). Le lemme et la proposition sont des reconstructions indépendantes : les preuves Lean de `kerCore_holds` et de l'étape du déterminant (`qat_of_bridge'`) ne sont pas lues ligne à ligne. Une première version de cette reconstruction avait omis le changement de corps ; le contre-exemple ci-dessus l'a révélé, et l'export montrait que le lemme de séparation y pourvoit (article, § 7.4). Ce qui reste est l'**existence** de fonctionnelles CM numériquement bonnes, avec $B_{\rm deg}$ relié à $\frac12\log\Omega$ par le théorème CM (`cmArcDatumFamily_functional_bounded_linear_on_cuspForms`, `numGood_of_famQ`).

### T.5 Le contrat de comptabilité : prédicats et interfaces (synthèse, § 6.2)

| Nelson | Prédicat Lean | Ce qu'il borne | Interface de `linkCore` |
|---|---|---|---|
| A1 | `LossBounds` | $S-\Gamma$ et l'excès de colongueur $I$ | `LossFS` |
| A2, A2⁺ | `QuotientSlopeBoundsWith` | pente moyenne de $N_u$ minorée, pente maximale majorée | `SlopesNF` |
| A3 | `SlopeIneq`, `HHBound`, `FParams` | théorème des cadres : $\mu_R$ minorée par la pente moyenne des sources | `FrameF`, `LatF`, `LinkDIV`, `LinkIRR` |
| A4 | `DIV` | $\mu_R+h_u-\mathcal L$ majorée par Stirling, la période CM et $\log T_u$ | `LinkDIV` |
| A5, A5⁻ | `EComp5` | $\lvert E_u-mAg\rvert\le c\,mB_0$ | `LinkDIV` |
| A6, A6′ | `Count5` | $\log T_u$ minoré ; ses variations et sa majoration | `CountF` |
| A7, A7⁺ | `Slopes` | $\mu(M_u)$ minorée ; $\mu_{\max}(M_u)$ majorée | `SlopesMF` |
| H | `HComp` | écart des $h_u+A\log T_u$ entre mots | `LinkDIV` |
| signes | `HidaSetting` | positivité des paramètres | — |

Le `HidaSetting` du record n'est qu'un paquet de conditions de signe, sans rapport avec le cadre de Hida du Théorème B des arcs. Trois entrées, la borne de division, les termes locaux et l'écart des hauteurs, sortent du même lien, `LinkDIV`.

### T.6 Anatomie : les trois étages et les quatorze interfaces (synthèse, ancienne partie II)


L'arbre des dominateurs donne le **poids** des organes. Il ne dit pas comment ils communiquent. Pour cela, on lit sur l'export un second graphe, celui des **interfaces**.

- **Les nœuds** sont les prédicats à valeur dans `Prop` de `Formalism.MainNotions`, comme `Count_at`, `LinkG_at` ou `ChainTied` : 207 interfaces.
- **Les arêtes** sont les théorèmes de l'export qui prennent certaines interfaces en hypothèse et en concluent d'autres. Il y en a 390, extraites automatiquement des types par [`tools/interfaces.py`](tools/interfaces.py) (sortie : `analysis/interfaces.tsv`).
- **Les points d'entrée des organes**, c'est-à-dire la déclaration où chaque gros théorème est consommé, sont établis par remontée dans l'index inverse ([`tools/organes.py`](tools/organes.py), `revindex.py`).

**Une architecture en trois étages**

**1. Les organes sont branchés comme hypothèses.** Chaque gros théorème (Ш, covolume, théorème S, masses, Galois) n'est consommé qu'en **un seul point d'entrée** : il a un unique référent direct dans l'export (`analysis/points_entree.txt`). Langlands local fait exception : `recTExists` est interrogé directement par 25 déclarations, dans les représentations galoisiennes et la borne de Ш. Le mécanisme ne les appelle pas : il est écrit **sous hypothèses**, et les organes sont injectés tout en haut. Le cœur a pour type
```
every_character_of_theta_integrals_local_matching :
  UnitaryGroupThirdPlaceHypotheses → ThetaLocalInputs → ThetaIntegralsAgree → LocalMatching
  → CovolumeBoundOfX → RecTExists → VWin → EveryCharacter
```
Ce sont sept entrées, dont le covolume, Langlands local et Ш. C'est la structure d'un argument « abstrait puis instancié ». Elle explique pourquoi ce qui appartient en propre au mécanisme est si léger dans l'arbre des dominateurs (§§ 2 à 6, moins de 0,5 %) : son sous-arbre dominé ne contient ni les grandes théories injectées en hypothèse, ni ses dépendances partagées, rattachées plus haut.

**2. Deux plaques tournantes redistribuent les organes.**

- **Le corps hôte** (`supplyChi`, § 3.4) reçoit les paires $(q,d)$ choisies en moyenne (`QH.pair_share` → `pairEx` → `supplyOfAdmOf`), les orbites de Frobenius « épaisses » de **Behrend** (`hostThickExists` → `hostOfFieldOf`) et la borne de **Ш**. Celle-ci est consommée exactement là : `zero_free_all_of_green_v_win` applique `supplyChi ψ (hV ψ)`.
- **La structure `HypsAlt`** (46 champs, produite par `nonempty_hyps_definite_side_of_closed_bound`, 35,8 %) reçoit le théorème S (champs `sO`, `sLp`), les masses (`hG`, `hU`), le Théorème A (par les lignes servies, `hServ`), le covolume (bornes `L3` des termes, `eventual_L3_of_covolume_alt`) et Langlands local.

**3. Les Link transmettent des inégalités au cœur du mécanisme.** `HypsAlt` est dépliée en neuf Link (`goal_of_shape_of_hyps`, puis `topDesWin`). Ceux-ci alimentent les quatorze interfaces de `linkCore`, qui conclut `ChainTied`. `level_gm_le_on_family_scales` en déduit l'inégalité de Tchebychev sur les fenêtres, et Landau conclut.

**Les quatorze interfaces de `linkCore`, lues comme un bilan de pentes.** Elles se lisent comme un seul raisonnement. Les réseaux en jeu sont, pour chaque mot $u$, un réseau « membre » `lat_u` de formes automorphes, et le réseau $N_u$ obtenu en l'**agrandissant par division** : il contient `lat_u`.

- **`PlacesF` puis `SlopesNF` : la pente monte.** Passer de `lat_u` à $N_u$ change la pente par une somme sur les places finies, longueurs locales fois $\log N(w)$. Le saut principal s'appelle `Ga` :
  $$\mathrm{Ga}=\sum_w\mathrm{sz}\Big(w,\ \sum_j\mathrm{gainD}(j,w)-\tau(w)\Big),$$
  c'est la somme, sur les places $w$, des **gains locaux de tous les étages $j$** moins un exposant de division $\tau(w)$. Le lemme `placesF_min'` (196 000 lignes) organise ce calcul.
- **`FrameF` : la pente est plafonnée.** C'est l'inégalité de pentes, appliquée aux accouplements de périodes $B_u:N_u\to R^\vee$, à valeurs dans un réseau cible entier. Elle n'est utile que si la hauteur des $B_u$ est petite, donc si les $B_u$ sont presque des isométries. C'est le rôle d'une condition de **quasi-orthogonalité** : les périodes de formes différentes doivent être presque orthogonales (le théorème S, § 5.4).
- **`LatF` et `SlopesMF` : les réseaux de départ sont sous contrôle.** Rangs positifs, dualité du réseau cible, et pentes des réseaux membres encadrées par $\pm C|TT|a\,L_a$. C'est le coût fixe du § 6.2.
- **`CountF` : les tailles archimédiennes.** La taille $\log T(u)$ d'une colonne est encadrée par une somme de termes de type Γ, $\sum_j\frac1f\sum_\tau\log(w_{j,\tau}v/\pi)$, un terme par étage et par place CM.
- **`LossFS` : premiers ≤ gains.** La somme de von Mangoldt `ASK` est majorée par `Ga` plus une perte $C|TT|\,m\,b\,x^{e_L\varepsilon}$.
- **`WinF` : la fenêtre des paramètres**, avec $x^{1/2-\varepsilon}\le m\le x^{1/2+\varepsilon/2}$, $x\,m\le k$, etc.
- **`CharF` : la constante du terme principal**, $\ell(\psi)=(L'/L)(1,\chi)$, fournie inconditionnellement par `Lnk.char_at`.

Mis bout à bout, cela donne :
$$\mathrm{ASK}\;\lesssim\;\mathrm{Ga}\;\lesssim\;\Delta\widehat\mu\;\lesssim\;\text{(plafond de Bost)}\;=\;\text{(termes archimédiens)}+\text{pertes}.$$
Le premier membre est la somme de premiers ; le dernier est calculable sans les premiers. C'est la structure de Tchebychev, $\sum v_p\log p=\log|M|\le\log H$, réalisée par des pentes.

*(Figure : le graphe des interfaces, § 5.4.)*

Quelques arêtes, lues telles quelles :

| Arête | Théorème (poids dominé) | Ce qui passe |
|---|---|---|
| `LinkS` → `FrameRealF` → `FrameF` | `frameRealF_of''`, `frameF_of` (231 k) | la quasi-orthogonalité rend le repère presque unitaire, donc l'inégalité de pentes utilisable |
| `LinkS` → `RRRankF`, `MatKF` | `rrRankF_of`, `matKF_of` | rangs et matrices de la division : la **non-dégénérescence** |
| `LinkG` → `LossesSmallShares` → `LossFS` | `losses_of_small_share_weight` (392 k) | premiers inertes ≤ gains locaux + perte |
| `LinkG`, `LinkMu` → `PlacesF` → `SlopesNF` | `placesF_min'` (196 k), `slopesNF_of` | Δ pente = Σ longueurs locales × log N𝔭 |
| `LinkDIV` → `LinkMu` | `linkMu_of_linkDIV` | la division fixe les sauts de pente |
| `LinkN` → `DIVinN` | `divinN_of_hypV` | la borne sur les places tordues conditionne la division |
| Galois → `LinkN` | `linkN_of_twGood_galoisPreconditions` (24,8 M lignes) | représentations galoisiennes ⇒ `LinkN` |
| `ColChain.fact` → `LinkDIVt` | `height_chain_atR` → `divClausesR_of` → … → `linkDIVt_of_bridge_kernel` | la factorisation par la chaîne sert la **division** |
| Behrend → `LinkG` | `field_lemmas_except_seven` → `linkG_fam_noKer` (1,3 M) | les orbites de Frobenius épaisses servent les **gains** |


### T.7 Interprétations soutenues, corrigées ou encore ouvertes


La partie I contient plusieurs interprétations, marquées ⟦I⟧. Le graphe des interfaces permet d'en tester certaines. « Soutenue » signifie qu'un chemin de dépendances est établi et que les énoncés lus sont compatibles avec l'interprétation ; cela ne démontre pas que le rôle est exactement celui décrit (niveaux 1 à 3 de l'échelle de validation de l'article). Les flèches de la dernière colonne suivent le flux des résultats vers leur usage, c'est-à-dire le sens inverse du graphe de dépendances.

| Interprétation (partie I) | Verdict | Sur l'export |
|---|---|---|
| La non-nullité passe par la quasi-orthogonalité (§§ 2.4, 5.4) | **soutenue** | théorème S → `LinkS` → conditions de rang (`RRRankF`, `MatKF`) et repère presque unitaire (`FrameRealF`) → inégalité de pentes |
| Behrend sert les couches impaires des gains (§ 3.5) | **soutenue** | `Behrend.box` → orbites de Frobenius épaisses → `LinkG` (les gains) et l'hôte |
| La chaîne sert la division (§§ 4.3, 5.4) | **soutenue** | `ColChain.fact` → `divClausesR_of` → `LinkDIVt` |
| Les masses donnent des tailles exactes (§ 5) | **soutenue** | `SiegelMassRatioCM` (une égalité) → `HypsAlt` (`hG`, `hU`) → `NuFull ∧ MuRank`, `LinkGLOBAL` |
| Ш contrôle le profil, et par là les pertes (§§ 2.5, 3.6, 6.5, 7) | **précisée** | Ш entre en deux points : il est fourni avec l'**hôte** (`supplyChi`), et il apparaît comme terme `vvTerm` dans `LinkN` (« somme sur les places tordues ≤ taille + Ш »), qui conditionne la **division** (`DIVinN`). Par `DIVinN`, cette masse doit tenir, pour chaque relèvement, dans le budget $x^\varepsilon(B_0+N_c)$, celui-là même qui forme le coût marginal du § 6 (voir ci-dessous). Ш n'entre pas dans `LossFS`. La lecture « Ш borne les dénominateurs de Hecke » reste ⟦I⟧ |
| Le covolume donne la taille calculable sans les premiers (§ 2.5) | **précisée** | les bornes `L3` sur chaque module contribuent, avec les corrections de recollement et de places finies, à la borne de pente duale utilisée dans (A4) (atelier 6) |
| Théorème A ⇒ gains (§ 3) | **précisée** | le Théorème A entre par les lignes servies de la sélection (`hServ_of_linkR` → `allRows_of_open0_alt`) et par le lien admissible tordu de la forme de Green (`closed_family_admissible_twist_link_alt`), pas directement par `LinkG` |

La correction principale porte sur Ш : dans l'export, il accompagne le **corps hôte** et protège la **division**, en bornant la masse des places tordues dans le budget par relèvement. La section suivante suit ce chemin jusqu'au lien de division.


### T.8 Cinq points éclaircis sur l'export


La version 3.0 signalait plusieurs zones obscures : pourquoi la chaîne aide vraiment, d'où vient le terme principal côté archimédien, ce que sont les « places tordues », ce que dit exactement le lien entre premiers et gains, et comment la formule CM atteint la division. Les choix fins de l'hôte, la preuve de Landau en fenêtres et la présence de Rallis sont traités aux §§ 3.4, 1.5 et 5.3. Les énoncés de l'export y répondent en grande partie.

**1. L'amortissement.** La quantité que borne `Deduction.ch_top` est
```
gapA = Σ_{t ∈ TT} Σ_{j < m} ( ASK(a_t, t, w_j) − Re MAIN(a_t, w_j) )
MAIN(a, w) = a · ( log a − 1 − γ + ℓ(χ) − (1/|Φ|) Σ_{ρ∈Φ} log w(ρ) )
```
- **Le terme principal est écrit en toutes lettres.** $a(\log a-1-\gamma)$ est exactement le terme principal de Riesz $y\log y-(1+\gamma)y$ de l'atelier 5. $\ell(\chi)=(L'/L)(1,\chi)$ est la constante du § 1.2. La moyenne des $\log w(\rho)$ vient de ce que la somme est prise aux échelles $a/w(\rho)$.
- **Côté premiers, la soustraction est une identité exacte.** `ch_balance` établit $\mathrm{ASK}-\mathrm{MAIN}=\mathrm{De}$, où `De` est une combinaison, par orthogonalité des caractères de l'hôte, de sommes de Riesz centrées $G_\psi$ aux échelles $a/w$. `gapA` est donc une somme de $n_T\,m$ valeurs de $G_\psi$ : une par colonne $t$ et **une par relèvement $j$**. Borner une somme ne borne pas chacun de ses termes : $\frac12(u_1+u_2)\le1$ n'exclut pas $u_1=100$, $u_2=-98$. Le terme de preuve de `core_gm` montre comment l'écueil est évité. Le lemme `gmA_eq` établit que la combinaison produite par la somme sur les colonnes, pondérée par $1/(3o+1)$ sur les caractères gardés du niveau, est **identiquement** `Level.Gm`, la quantité du § 1.3 : la cible est cette combinaison à coefficients positifs, celle sur laquelle Landau opère. Les caractères parasites sont bornés **un par un** (`sigA_le`, par l'hypothèse ponctuelle `EAtH.bdG` que fournit le choix des paires, § 3.4), et l'échantillonnage des colonnes respecte le profil 4 : 3 à $x^{-1+\varepsilon}$ près (`EAtH.shares`).
- **Côté pentes, les erreurs sont payées une fois.** `LErr.core_ineq` énumère les restes, chacun avec sa constante. Ceux qui sont en $n_T\,a$, sans facteur $m$, viennent de la division (`cDiv`), de la pente des réseaux de départ (`cSlope`), de la taille des colonnes (`cCount`) et des arrondis : ce sont des propriétés **du réseau**. Ceux qui portent un facteur $m$ viennent des pertes par relèvement.

C'est le mécanisme de Stepanov, lu sur l'export. La somme de premiers est comparée $m$ fois, mais l'inégalité de pentes ne s'applique qu'une fois au réseau divisé, dont le saut de pente additionne les gains des $m$ couches ($\mathrm{Ga}=\sum_w\mathrm{sz}(w,\sum_j\mathrm{gainD}(j,w)-\tau(w))$). Le coût fixe se répartit donc sur $m$ termes : c'est le $x/m$ du § 6.

**2. La compensation du terme principal : Stirling plus Chowla–Selberg.** Côté archimédien, l'hypothèse `DIV` borne la pente du réseau divisé par
$$\sum_t\Big[m\big(\mathrm{ph}(a_t)-a_t\log\Omega\big)-a_t\log T(u)\Big]+\mathrm{EDiv},\qquad\mathrm{ph}(y)=y\log y-y,\qquad\log\Omega:=\gamma+\log\frac{\pi}{v}-\ell(\chi).$$
Ici $v=\mathrm{rd}_E/2$, la moitié du discriminant racine du grand corps hôte (par définition, `Host.v`), et ℓ porte sur le caractère quadratique modulo $d$ ; le tableau complet des normalisations est au § 5.5. Trois ingrédients se lisent dans cette expression.

- **$\mathrm{ph}(a)$ est le terme principal de Stirling**, $\log a!\approx a\log a-a$. C'est la taille archimédienne de la factorielle $a!$ qui fournit aussi la divisibilité de Legendre (§ 3).
- **$-a\log\Omega$ est la contribution d'une période** élevée à la puissance $a$ : la taille de « $D^a\,\Omega\cdot\theta(0)$ », selon la formule même de la note d'Alpöge.
- **$\log T(u)$ porte les termes de type Γ** des colonnes. `Count5` n'est pas une égalité : il minore $\log T(u)$ par $\sum_j\frac1f\sum_\rho\log(w_{j\rho}v/\pi)+m\,\mathrm{lg}-c_{\mathrm{Count}}(L_a+m^2L_a/k)$ (la quantité `Lam5`), et le majore par $c_{\mathrm{Count}}\,m\,L$. La minoration suffit, puisque $\log T(u)$ entre avec le signe moins.

L'identité algébrique `key_identity5` vérifie alors
$$\mathrm{SDiv}-\mathrm{sumA}\cdot\mathrm{Lam5}+m\cdot\mathrm{sumA}\cdot\mathrm{lg}\;=\;\mathrm{Main}+\mathrm{sumA}\cdot c_{\mathrm{Count}}\big(L_a+m^2L_a/k\big) :$$
la taille archimédienne reproduit **exactement** le terme principal, à une erreur près. Reste à savoir pourquoi $\log\Omega$, défini comme ci-dessus, est bien la taille d'une période. C'est le contenu de `GlobalTheory.CM.DegSt`, démontré dans le projet (`CM.PureDeg.degSt`, fermeture de 114 806 déclarations) :
$$2\,\widehat{\deg}\big(\text{droite propre d'un objet CM de type }(1,0)\big)\;=\;\gamma+\log\frac{2\pi}{\mathrm{rd}_E}-\frac{L'(1,\chi)}{L(1,\chi)},$$
où χ est le caractère de Kronecker du corps CM et $\mathrm{rd}_E$ son discriminant racine. Le second membre est `CM.logOm`, écrit avec `LFunction` et `deriv` de Mathlib. **C'est une formule de Chowla–Selberg pour la hauteur** : le degré d'Arakelov d'une droite CM s'exprime par la dérivée logarithmique de $L(s,\chi)$ en 1. Elle est construite à partir d'une courbe elliptique à multiplication complexe par $\mathbb Q(\sqrt{-d})$, $d\equiv3\pmod4$ (`CMCurve`, réseau $\mathbb Z+\frac{1+i\sqrt d}2\mathbb Z$), et elle entre dans le cœur par `ArcCM.known_holds`, sur la branche `ontoX` de la fabrication.

Le terme principal $a\log a-(1+\gamma)a+a\,\ell(\chi)$ de la somme de premiers est donc reproduit, côté archimédien, par trois sources indépendantes : **Stirling** pour $a\log a-a$, **Chowla–Selberg** pour $-\gamma+\ell(\chi)$ (à $\log(\pi/v)$ près, compensé par les termes Γ), et **les termes Γ des colonnes** pour la moyenne des $\log w$. C'est la réponse précise à la question 4, au niveau de la compensation **symbolique** : les preuves de `numGood_of_famQ` et des bornes par pages ne sont pas lues.

**3. Le budget par relèvement, les places tordues et Ш.** Le coût marginal a une source explicite : `BNBoundsU` impose $B_0\le2\,n\,m\,b\,x^{\varepsilon}$, où $B_0$ est le **budget de pertes par relèvement**. Plusieurs familles de pertes doivent y tenir :

- les valuations « mangées » aux premiers spéciaux (`OtherLoss.inertLoss_primeSum` : $\sum_p2\log p\,|\mathrm{EatI}(j,p)|\le C\,B_0$) ;
- les termes ramifiés hors diagonale et de niveau ;
- la masse des places tordues.

En chaque place $w$ du support, la donnée locale $\mu_w$ (`Rows.Data.muAt`) vaut soit la valeur de base $\mu_0$, soit une valeur tordue (`muAt_or`), et ce choix est stable par conjugaison. Une place est **tordue** (`TwistedAt`) si $\mu_w\neq\mu_0$. En une telle place, la composante locale des données thêta est tordue par un caractère ψ qui doit vérifier `IntegralHeckeForms.TwOK` : ψ est autodual conjugué, de noyau ouvert, ramifié exactement en un ensemble de places décomposées, à valeurs dans des racines de l'unité, et trivial au-dessus de ℓ (`BlochKatoReduction.Gen.TrivAbove`). `LinkN` borne la masse pondérée de ces places,
$$\mathrm{etaSum}(j)=\sum_{w\ \text{tordue}}\mathrm{lwP}(w)\,e_w\,\eta_j(w)\;\le\;d_{Z_0}(j)\Big(C\,(f\,m\,b\,L^2+\log^2x\cdot N_c)+\sum_\ell\log\ell\sum_{1\le e<t}\mathrm{len}\,\text{Ш}(\ell,e)\Big),$$
`DIVinN` en déduit $\mathrm{etaSum}(j)\le D_0\,C\,x^\varepsilon(B_0+N_c)$, et `DIVinN` est consommé par `linkDIVt_of_rowsF`, qui produit le lien de division `LinkDIVt`. L'erreur de division `EDiv` contient précisément le terme $c_{\mathrm{Div}}\,m\,(B_0+N_c)\,x^{e_{\mathrm{Div}}\varepsilon}$.

Le chemin complet est donc : **Ш borne la masse des places tordues, et cette masse doit tenir dans le budget par relèvement de la division, qui forme le coût marginal en $m$.** Le rôle de Ш est plus central que ne le disait la version 2.0. La lecture « Ш borne les dénominateurs de Hecke » reçoit un appui : les places tordues sont celles où l'intégralité de formes de Hecke tordues (`IntegralHeckeForms`) est exigée. Le mécanisme cohomologique précis (pourquoi des longueurs de Ш bornent ces masses) n'a pas été lu ⟦I⟧.

**4. Ce que dit `LinkG_at`.** C'est l'inégalité « premiers ≤ gains », place par place. Pour toute place inerte $w$ de caractéristique $p\le X''$, et pour chaque relèvement $j$, on a $0\le\mathrm{gain}(j,w)\le4\,|TT|\,a/p$, et
$$\sum_{j}\sum_{t}\mathrm{vonMangoldtClassSum}(j,t,p)\;-\;\mathrm{loG}(p)\;-\;m\,\mathrm{flG}(p)\;\le\;\sum_{j}\mathrm{gain}(j,w)\;-\;\tau(w),$$
où $\mathrm{flG}(p)=C f N^2\log_pa+Cf(\log_pa)^2$ est la **perte logarithmique par premier et par relèvement** : le $O(\log a)$ du Théorème A (§ 3.5), payé une fois par couche. S'y ajoutent des conditions de division ($\mathrm{lenMN}\le\mathrm{duS}\,(\tau+\mathrm{io})$, et aucune division aux places non servies). La contribution d'un premier à la somme de von Mangoldt, sommée sur les $m$ relèvements, est donc majorée par les gains locaux moins l'exposant de division $\tau(w)$. Le lien est produit par `linkG_fam_noKer` (1,3 M lignes), qui utilise Behrend.

**5. Le transport de la formule CM jusqu'à la division.** Le chemin se lit dans l'index inverse.

1. `CM.DegSt` alimente `ArcCM.Known` (`known_holds`), puis `lamDegSt_logOm₂` : pour les objets CM de l'hôte, le degré normalisé de chaque droite vaut $\tfrac12\log\Omega$.
2. `numGood_of_famQ` (1,65 M lignes) et `cmArcDatumFamily_functional_bounded_linear_on_cuspForms` en déduisent une borne sur une **fonctionnelle linéaire sur les formes paraboliques**. Cette fonctionnelle est un coefficient du jet de F **en un point CM** (`cfOf` d'une donnée `ArcDatum`), c'est-à-dire une dérivée au point CM. Elle est « numériquement bonne » (`NumGood`) : bornée aux places infinies, avec un terme de degré `BdegAt` qui fait intervenir $\log\Omega$, et contrôlée en valuation aux places finies.
3. Ces bornes remontent par des bornes de réseaux par pages (`quotientBound_of_kill_detect_constantRoom`, `recursive_page_lattice_bound`) jusqu'à la fabrication (`ontoX`, `HypsAlt`).
4. Elles reviennent dans les enregistrements numériques de la division (`RecNums.logOm`, `HtNums.logOmτ`, `HtNums.le_hu`), puis dans `LinkDIV_at`, qui exige $\widehat\mu_{\mathrm{dual}}(R)+h(u)-\mathrm{Fo}\le\texttt{SizeData₂.MAIN}(u)+\text{erreurs}$, avec $\texttt{SizeData₂.MAIN}(u)=\sum_t\big[m(\mathrm{ph}(a_t)-a_t\log\Omega)-a_t\log T(u)\big]$.

`Lnk.Mod.data_DIV` n'est qu'une traduction de cette inégalité dans les données du bilan. **La taille archimédienne qui plafonne la pente est celle des fonctionnelles « dérivée en un point CM », et le théorème CM la calcule** : le graphe appuie ainsi le schéma $a!\,\Omega^{-a}$, sans le démontrer. L'étape du déterminant est reconstruite indépendamment à partir des hypothèses lues (§ 5.5) ; le terme Lean de `qat_of_bridge'` n'a pas été lu en entier. La construction des fonctionnelles `NumGood` et le transport des normalisations restent ouverts.

**Ce qui reste ouvert.**

- Pourquoi des longueurs de Ш bornent la masse des places tordues.
- La réalisation des gains $\mathrm{gain}(j,w)$ par les relèvements.

**Faits établis sur l'export.**

- **Fermeture.** L'environnement de `Main` compte 2 701 132 constantes ; 1 484 733 sont utilisées (55 %), dont 86 % appartiennent au projet. L'export ne contient que celles-là, regroupées en 1 468 418 déclarations (un bloc inductif, avec ses constructeurs et récurseurs, compte pour une) : c'est ce dernier univers qui sert de dénominateur dans tout le texte. Les axiomes sont standard.
- **Échafaudage « littérature » hors du chemin.** `LitN`, `published_inputs_combined`, `Published.LocalLanglandsGL` n'apparaissent pas dans l'export. La structure `OpenLiteratureStatements` est construite **anonymement** à partir de théorèmes démontrés ; sur les 259 déclarations de l'espace de noms `UpperTheory.LiteratureTheorems`, 4 seulement lisent un champ du paquet d'hypothèses. Ce décompte ne porte pas sur la même population que celui de [B] (191 sur 195 théorèmes de suffixe `_of_literature`) : les deux chiffres ne se contredisent pas, mais ne sont pas interchangeables. Un seul énoncé `Published.*` est vide : `UnusedSlot72 := True`, sous le nom « pôle simple de Siegel–Eisenstein ».
- **Aucun énoncé de la littérature n'entre comme axiome.** Tout est démontré dans le projet.

**Ce que chaque étape lit sur l'export** (détails dans la [carte de la preuve](carte.html), § 11).

- **Le gain de Legendre.** `gam p = p/(p^2−1)` ; `gB = gam(p)·Σα − Σ_e min(α/p^{2e+1}, cap) − de`.
- **La perte d'automorphismes.** `dG_spec : v_p(|Stab_Γ(L)|) ≤ dG j`.
- **La chaîne de relèvements.** `lifts D = Icc 1 m` ; `yProd` itère `yv` m fois ; `ColChain` factorise la période par `chainMat K_1 … K_m`.
- **L'arrondi de la division.** `round_le` : $|\Delta\widehat\mu-\sum_w$ `sz w (sg u w)`$|\le 2\sum_{w:\,\mathrm{sg}\neq0}$ `lwP w` ; `nprimeMu_at` majore le membre de droite par $2(X''\log4+\log T+\log g_0+\log g_1+\log d+\log D_\Gamma)$ ; d'où `NprimeMuR L C` (erreur $\le C\cdot X''$), exigée par `LinkMu` et utilisée dans `places_at_of`. Échelles (`Scale`) : $b=e^{x^\varepsilon}$, $a=x\,b$, $b'=a/e^{x^{\varepsilon/3}}$, $w''=b'/(x\,n)$, donc $X''=a/w''=x\,n\,e^{x^{\varepsilon/3}}$, avec `n = Frame.ord`. Taille de $n$ : `HC.Der.finrank_E` donne $[E:\mathbb Q]=4\,$`ord` (le groupe de Galois est $(\mathbb Z^\times)^2\times\mathbb Z/\mathrm{ord}$, `card_GG`) ; `Ranks.mk` impose $2\,$`ord`$\le k$, et `size_window_at_five` établit `Win_at L 5`, donc $k\le x^5$ et $n\le x^5/2$. Plus précisément, la construction de la famille (`T3.supplyOfAdmOf`, sur le chemin de `riemannHypothesis` via `supplyOfAdm` → `supplyChi` → … → `everyCharacter`) appelle `Top.winPairs` et pose `hord : ord = c·2^e`, où `WinDatum` impose $x^{2+8\varepsilon}\le c\cdot2^e\le2x^{2+8\varepsilon}$ ; sa conclusion (`HostExW`) contient la borne de Ш `VVle` pour **le même** corps `E`. Dans `Lnk.Places_at`, le défaut d'arrondi vérifie `Rd ≤ RX ≤ C·X''`, à côté de `LT ≤ C·|TT|·m·(a/k + b')·log T` ; avec $k\ge x\,m$ (`Win_at`), $m\,a/k\le b$ : `LT` est d'ordre $b$.
- **La condition de taille.** `Win_at` impose `x^{1/2−ε} ≤ m ≤ x^{1/2+ε/2}` et `x·m ≤ k`.
- **La factorisation par la chaîne, mot pour mot** (synthèse, § 4.3).

```
chainMat Kj i  :=  Fin.induction 1 (fun j A => Kj j * A)      -- K_i ⋯ K_1
ColChain.fact  :  Pt(φ)(F) = PtL( chainMat Kj (last) · φ )(F)
```

### T.9 Noms de déclarations retirés de la synthèse (versions 5.0 à 5.6)

En s'allégeant, la synthèse a cessé de citer les déclarations Lean ci-dessous, qui ne figuraient dans aucun autre document. Elles sont consignées ici pour que chaque énoncé reste retrouvable dans l'export. Les sections sont celles de la synthèse ; les rôles sont ceux que la synthèse 4.9 leur donnait, sans relecture nouvelle de l'export.

| Déclaration | Section de la synthèse | Rôle |
|---|---|---|
| `UpperTheory.Top.imprimitive` | § 1.1 | identité de changement de niveau, sous la garde $\chi^\ast\ne1$ ou $s\ne1$ |
| `BernoulliSumsFrobeniusOrbits.topsFrame` | § 1.3 | consommateur du profil 4 : 3, lu sur les orbites de Frobenius de l'hôte |
| `landau_tails_chernoff`, `landau_tails` | § 1.5 | queues de la transformée hors de la fenêtre, $O_\delta(\sigma^{-k})$ |
| `Level.mem_cyc` | § 1.6 | ψ appartient à son propre niveau |
| `DivIntoDualShift` | § 2.5 | la division du réseau de formes (avec `divClausesR_of`) |
| `mu_diff` | § 2.5 | une différence de pentes est une somme de $\log p$ |
| `ramifiedPrimeTerm_eq_zero_of_lt_ramifiedPrime` | § 3.3 | la part du premier ramifié $d$ dans la somme est nulle dès que les échelles $a/w(\rho)$ restent sous $d$ |
| `QH.meanSqK` | § 3.4 | moyenne quadratique de type grand crible |
| `QH.count_bad` | § 3.4 | estimation de densité de zéros |
| `excBound` | § 3.4 | théorème de Siegel, $\beta\le1-c\,q^{-\varepsilon}$ |
| `theorem_A_one_monomial_log_loss` | §§ 3.5, 3.6 | le Théorème A pour un monôme, avec sa perte logarithmique |
| `FormalGroupSystem.Pf.sx_dwork` | §§ 3.5, 3.6 | l'entrée « lemme de Dwork » du Théorème A |
| `FormalGroupSystem.LowTermBound` | § 4 | borne des termes bas du système de groupes formels, à l'origine de la divisibilité de la chaîne |
| `St.kink` | § 4.3 | le lemme du coude (voir aussi la note sur les orbites servies) |
| `New.Data.le_divisibilityBound` | § 4.3 | son pendant dans la preuve raccourcie : minoration de la borne de divisibilité, avec le terme en $a/x_1$ |
| `rallis_of_dm` | § 5.3 | convergence du produit scalaire de Rallis par la méthode du doublement |
| `LowerLiftsZero` | § 5.3 | propriété de tour : les relèvements vers des rangs inférieurs sont nuls |
| `ArchimedeanRallisFirst` à `Fifth` | § 5.3 | facteurs archimédiens de la formule de Rallis |
| `trivPar_euler` | § 5.3 | facteurs de normalisation, produits de fonctions L de Hecke en convergence absolue |

## Outils et déclaration d'usage de l'IA

**Outils.** L'export a été lu en flux par [`tools/deps.c`](tools/deps.c). Le graphe des déclarations, les dominateurs et l'index inverse sont calculés par [`analyse_export.py`](tools/analyse_export.py), [`revindex.py`](tools/revindex.py) et [`query.py`](tools/query.py). Les énoncés sont réimprimés par [`show.py`](tools/show.py), et le graphe des interfaces est extrait par [`interfaces.py`](tools/interfaces.py) et [`organes.py`](tools/organes.py). Les trois pondérations et l'union du mécanisme sont calculées par [`poids.py`](tools/poids.py), les frontières de lecture par [`frontiere.py`](tools/frontiere.py), et les figures par [`fig_poids.py`](tools/fig_poids.py), [`fig_frontieres.py`](tools/fig_frontieres.py) et [`fig_schemas.py`](tools/fig_schemas.py). Le graphe des applications instanciées est extrait par [`trace_app.py`](tools/trace_app.py), qui s'appuie sur [`lexpr.py`](tools/lexpr.py). Des tests de non-régression ([`tests.py`](tools/tests.py)) et un instantané reproductible ([`instantane.py`](tools/instantane.py)) accompagnent cette version. Tous les scripts Python utilisent la seule bibliothèque standard. Les affirmations d'absence de dépendance sont vérifiées sur le graphe extrait, et non par recherche textuelle.

**Licences.** Textes et figures : [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.fr), soit reproduction et adaptation libres avec attribution, sans usage commercial. Outils de `tools/` et données de `analysis/` : licence MIT. Les sources Lean de L. Sernau, utilisées pour l'expérience E22, restent sous leur propre licence (Apache-2.0).

**Usage de l'IA.** Claude (Anthropic) a écrit les outils, lu les énoncés de l'export et rédigé le texte, sous la direction de l'auteur, qui a fixé les questions, l'organisation et les exigences de rigueur, et relu chaque version. ChatGPT (OpenAI) a relu les versions successives et proposé des corrections ; chacune a été vérifiée sur l'export ou sur les sources avant d'être adoptée. Les erreurs trouvées en cours de route sont consignées au § 7.4. Les critères de vérification sont ceux de l'échelle du § 7.1. Aucun énoncé n'a été vérifié indépendamment par un spécialiste à ce jour.

## Références

- [A] L. Alpöge, note d'annonce, 20/11/2026 : <https://alpo.ge/remark.pdf>
- [Su] A. Sutherland, vérification et export de la preuve : <https://math.mit.edu/~drew/grh/>
- [R] M. Rubinstein, page du projet et vérification Lean, 2026 : <https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/>
- [R2] M. Rubinstein, avec l'aide de plusieurs modèles d'IA, *The Alpöge–Claude proof of the Riemann hypothesis explained for the Riemann zeta function*, version 2, 22 novembre 2026, 265 p. : <https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/zeta-paper_v2.pdf>
- [S] S. Slijepčević, *Outline of Alpöge's proof of the generalised Riemann hypothesis*, hexagon:2611.00812.
- [H] twinheterodox, *Three simplifications in the Alpöge–Claude argument for Dirichlet GRH*, hexagon:2611.00828.
- [Li] A. Lipponen, *Independent check of Alpöge's Lean formalization of RH/GRH, run on the LUMI supercomputer*, 2026 : <https://github.com/aapolipponen/rh-lean-check-lumi>
- [Ad] J. Adriazola, *On Alpöge's Proof of the Riemann Hypothesis*, 73 p., 27/11/2026, dans le dépôt *RH-Alpoge-Reconstruction* : <https://github.com/jimjamzola/RH-Alpoge-Reconstruction>. Cas de ζ ; théorème conditionnel sous vingt-deux hypothèses non encore appariées aux déclarations Lean.
- [Bk] W. D. Banks, *The Alpöge–Claude proof of the Riemann hypothesis*, 39 p., 5/12/2026, arXiv:2612.09198 : <https://arxiv.org/abs/2612.09198>
- [Ne] P. D. Nelson (dir.), *GRH via exercises*, 26/11/2026 : <https://ultronozm.github.io/grh-workbook/>
- [Ne0] P. D. Nelson (dir.), *GRH via exercises*, instantané « original-route » du 25/11/2026 : <https://ultronozm.github.io/grh-workbook/original-route/>
- [M] mjtb49, *The Alpöge–Claude argument for Dirichlet GRH*, 2026 : <https://github.com/mjtb49/GRH>
- [Se] L. Sernau (avec Anthropic et Claude), *A short Lean 4 proof of the Generalized Riemann Hypothesis*, commit `72fead1`, 25/11/2026 : <https://github.com/lsernau/grh-lean>
- [Su2] A. Sutherland, vérification de la preuve courte et exports : <https://math.mit.edu/~drew/shortgrh/>
- [R3] M. Rubinstein, contrôle de l'édition compacte : <https://mrubinst.github.io/grh-lean-compact-check/>
- [Z] Z. Zeng, *The Invalidity of "The Invalidity of Alpöge's Proof of the Riemann Hypothesis"*, 23–24/11/2026 : <https://github.com/ArtificialZeng/Riemann-hypothesis-Auditing>
- [B] jae-63, *Human-readable blueprint of the Alpöge RH Lean formalization*, 2026 : <https://github.com/jae-63/rh-alpoge-blueprint>
- [G] sounkou-bioinfo, *Dependency graph of the compiled Lean proof of the Riemann Hypothesis*, 2026 : <https://github.com/sounkou-bioinfo/rh-claude-alpoge-graphs>
- [CHK] K. D. Cooper, T. J. Harvey, K. Kennedy, *A Simple, Fast Dominance Algorithm*, Rice University, Computer Science, rapport technique TR06-33870, 2006 (texte diffusé dès 2002) : <https://hdl.handle.net/1911/96345>. L'attribution fréquente à *Software Practice and Experience* (2001) n'a pas pu être vérifiée.
- [Syn] G. Rozsavolgyi, avec Claude (Anthropic), *Comprendre la preuve formelle d'Alpöge de l'hypothèse de Riemann généralisée — une exposition en cinq questions*, version 5.7, 30 novembre 2026 : [synthèse](synthese.html).
