# Bibliographie commentée autour de la preuve d'Alpöge de RH et GRH

**État de la veille : 19 décembre 2026**  
**Objet :** reconstructions mathématiques, analyses conceptuelles, audits formels et compression de la preuve.

## 0. Périmètre et précautions

Cette bibliographie rassemble les ressources repérées autour de la preuve annoncée par Alpöge, en distinguant quatre familles de travaux :

- les reconstructions mathématiques visant à s'affranchir de Lean ;
- les traductions de Lean en langage mathématique conventionnel ;
- les reconstructions conceptuelles cherchant à dégager les idées fondamentales ;
- les audits formels et les cartographies de dépendances.

RH désigne ici l'hypothèse de Riemann pour la fonction zêta ; GRH désigne son extension aux fonctions L de Dirichlet dans le périmètre de la preuve étudiée.

La plupart de ces documents sont des prépublications ou des projets évolutifs, souvent élaborés avec l'assistance d'IA. Leur existence et leurs objectifs ne constituent pas une certification de leur correction mathématique. Plusieurs dépendent de la même formalisation et de modèles d'IA similaires : la convergence de leurs conclusions ne garantit donc pas leur indépendance.

Les dates, nombres de pages, déclarations de validation et liens ci-dessous reprennent les résultats de la veille précédente. Ils n'ont pas fait l'objet d'une nouvelle vérification lors de la mise en fichier. Les jugements de priorité sont des appréciations de leur intérêt pour notre projet, non des évaluations par les pairs.

## 1. Reconstructions mathématiques détaillées

### 1.1. Baiying Liu — *On a complete written proof of the Riemann Hypothesis*

- **Date :** 26–28 novembre 2026.
- **Volume :** 604 pages.
- **Périmètre :** RH.
- [Article sur Hexagon](https://hexagonmath.org/2611.01134v1)
- [PDF](https://hexagonmath.org/pdf/2611.01134v1)

Baiying Liu, professeur associé à Purdue et spécialiste de théorie des nombres et de théorie des représentations, propose une démonstration écrite complète de RH fondée sur la littérature mathématique, sans devoir invoquer la formalisation Lean pour justifier les résultats.

L'article s'appuie sur la réorganisation de la preuve par Luke Sernau. Il comporte 78 références et a été élaboré avec l'assistance de Codex et Claude.

**Intérêt pour le projet :** examiner en priorité la possibilité d'une preuve autonome, vérifier la nature des résultats importés et identifier les éventuelles obligations mathématiques résiduelles. L'autonomie et la complétude restent des revendications à auditer.

*Mise à jour (29/11/2026).* Le PDF porte la date du 26 novembre. Le texte suit l'arrangement de Sernau (déterminant de Gram mixte, § 23) et se veut indépendant de la formalisation. Lu par nous : introduction, § 3, § 5 en entier, débuts des §§ 7, 21 et 28, liste des références ; soit une faible part des 604 pages. Question restante, décisive pour sa prétention d'autonomie : les références publiées couvrent-elles les énoncés dans la généralité requise ? Voir § 10.9.

*Mise à jour (19/12/2026).* Une version GRH est déposée sur arXiv : [arXiv:2611.38136](https://arxiv.org/abs/2611.38136), v2 du 1er décembre. D'après sa page de présentation, elle suit l'arrangement de Sernau, sans le code Lean. Non lue ; la notice ci-dessus décrit toujours la version RH de Hexagon.

### 1.2. Vincent Liu — *The Rhythm of Primes*

- **Date :** 28 novembre 2026.
- **Volume :** 496 pages.
- **Périmètre :** GRH pour les fonctions L de Dirichlet.
- [Article sur Hexagon](https://hexagonmath.org/2611.01236v1)
- [Dépôt GitHub](https://github.com/AlienMuse/the-rhythm-of-primes)
- [Zenodo](https://doi.org/10.5281/zenodo.24593828)

La reconstruction conserve un lien systématique avec les déclarations Lean de la version raccourcie de Sernau. L'auteur rapporte avoir recompilé la formalisation et contrôlé ses axiomes ainsi que son acceptation par le noyau. Une annexe établit une correspondance entre les énoncés mathématiques du manuscrit et les déclarations Lean.

**Intérêt pour le projet :** comparer le graphe formel et le graphe des idées mathématiques ; obtenir une table de correspondance exploitable dans les recherches de courts-circuits.

*Mise à jour (29/11/2026).* Version 1.0.0 du 27 novembre, 497 pages. Lu par nous : §§ 1, 2, 7, 9 ; §§ 19.1 à 19.4, 19.7, 20.5 ; § 32.5 et § 36 ; énoncés de quelques théorèmes des parties II et V. Les énoncés utilisés ont été relus sur l'export de `grh-lean` et trouvés fidèles (`correspondance-deux-preuves.md`, § 9). Non lus : parties IV et VI.

### 1.3. Yutian Li — *Alpöge's proof of the generalized Riemann hypothesis for Dirichlet L-functions: A detailed exposition*

- **Date :** 28 novembre 2026.
- **Volume :** 665 pages.
- [Article sur Hexagon](https://hexagonmath.org/2611.01264v1)

Reconstruction détaillée cherchant également des arguments plus courts. Elle met en avant les déterminants de Gram, les congruences entre formes propres de Hecke et les propriétés de divisibilité des dérivées CM.

Le texte est présenté comme principalement généré par IA, ce qui impose une prudence particulière quant à sa valeur de validation indépendante.

**Intérêt pour le projet :** troisième corpus mathématique à confronter à ceux de Baiying Liu et Vincent Liu ; repérage de variantes et de simplifications possibles.

### 1.4. Michael O. Rubinstein — *The Alpöge–Claude proof of the Riemann hypothesis explained for the Riemann zeta function*

- **Date :** 23 novembre 2026 (première version citée).
- **Volume :** 265 pages.
- **Périmètre :** RH.
- [Article sur Hexagon](https://hexagonmath.org/2611.00832v1)
- [Version de Waterloo, v2 (PDF)](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/zeta-paper_v2.pdf)

La démarche sépare la réduction analytique de l'inégalité arithmétique centrale (M). La reconstruction de cette dernière reste en cours dans le document recensé : il ne s'agit pas encore d'une démonstration intégrale autonome.

**Intérêt pour le projet :** consolider les interfaces entre les parties analytiques et arithmétiques, examiner l'inégalité centrale et ses formulations alternatives.

*Mise à jour (29/11/2026).* Il y a **deux** documents de nature différente. Le texte sur ζ (v2, 22/11, 265 p.) suit l'archive d'origine et réduit RH à treize hypothèses ; il est signé « Claude Fable 5.2, Codex Astra 6.2, and Gemini Carbon, at the behest of Michael O. Rubinstein ». L'esquisse (v1.5.6, 29/11, 48 p.) suit la preuve raccourcie de Sernau. Lus par nous : du premier, les §§ III.5 et III.6 en entier ; de la seconde, les §§ 0 à 4 et 9 à 14.

*Mise à jour (19/12/2026).* D'après [la page de l'auteur](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/) : le texte sur ζ (v2, 265 p.) a été révisé le 9 décembre ; l'esquisse est passée à la version 1.5.15 (11 décembre, 61 p.). L'esquisse 1.5.15 est lue (§§ 0 à 15 et références en entier, appendice survolé) : compte rendu au § 10.10 ; copie locale en lecture seule dans `analysis/sources_externes/rubinstein_outline_v1.5.15/`. La révision du texte sur ζ n'est pas relue.

### 1.5. Jeremy Rodgers — *The ordinary Riemann Hypothesis argument in the supplied Lean source*

- **Date :** 22 novembre 2026, version 2.
- **Volume :** 1 061 pages.
- [Manuscrit sur Zenodo](https://doi.org/10.5281/zenodo.24473551)

Reconstruction très détaillée destinée à faciliter un examen par des rapporteurs. Elle cherche à expliciter les obligations de preuve et les interfaces entre les différentes branches du raisonnement. L'auteur expose les limites de sa vérification.

**Intérêt pour le projet :** encyclopédie technique et outil de contrôle ponctuel plutôt que texte de référence pour une première compréhension globale.

*Mise à jour (3/12/2026).* O. Holtz, *The Riemann Hypothesis for humans*, [arXiv:2612.03144](https://arxiv.org/abs/2612.03144) (v1, 2/12/2026, 6 pages ; produit avec ChatGPT, rédaction comprise, d'après sa mention finale) : lu en entier. Le texte suit la réécriture de Sernau. Il redémontre la réduction analytique et l'identité à deux échelles déjà présentes dans l'esquisse de Rubinstein (§ 10.6). L'estimation arithmétique reste en hypothèse (borne (A) sur la contribution des places finies), et les inégalités (10) et (11) renvoient à un « supplément » qui n'est ni cité ni joint. Deux variantes lui sont propres : l'hypothèse est affaiblie en une moyenne unilatérale sur les $j^4$, pour une famille dense de $d$ ; la comparaison des volumes est énoncée sous une forme invariante par changement de base. Calculs refaits par nous : formule (4) et signe du résidu, exposants des lemmes 2.1 et 3.1, algèbre du lemme 4.1 ; énoncés cités non vérifiés. **Intérêt pour le projet :** faible, pas d'entrée dédiée.

### 1.6. William D. Banks — *The Alpöge–Claude proof of the Riemann hypothesis*

- **Date :** 5 décembre 2026 (v1).
- **Volume :** 39 pages.
- **Périmètre :** GRH pour les fonctions $L$ de Dirichlet, tous les caractères à la fois.
- [arXiv:2612.09198](https://arxiv.org/abs/2612.09198)

Exposition de l'organisation de la preuve, d'après la branche `main` du dépôt communautaire (instantané du 27 novembre), donc d'après la réécriture de Sernau. L'archive d'origine n'y est pas décrite. Sont démontrés en entier : le critère unilatéral et la structure polaire (§ 3, la proposition 3.2 étant esquissée), le formalisme des hauteurs et des réseaux tordus (§ 4), l'identité du reste (lemme 6.1) et l'inégalité principale (§ 8). Les théorèmes A, B, C sont énoncés avec une esquisse de preuve donnée comme heuristique. Le § 9 localise les inégalités qui imposent $m\asymp\sqrt x$ et montre que l'exposant ne peut être abaissé. L'auteur précise que Claude a lu la source et rédigé l'essentiel du texte, et qu'il n'a étudié ligne à ligne que les déductions complètes.

**Intérêt pour le projet :** texte court de référence pour la route raccourcie ; il explicite le signe des torsions par $\chi_d$ dans la réduction analytique et l'origine de la contrainte sur $m$, deux points où la réécriture diffère de l'archive.

*Lecture (19/12/2026).* Lu en entier. Les déclarations citées que nous avons relues sur `export_short/out_read` concordent, à deux écarts d'instantané près (constante du théorème 1.2, constante $A$ de la proposition 3.2). Confrontation à l'archive : `travail/banks/archive-et-banks.md`, `correspondance-deux-preuves.md` § 11, carnet E38 et E39. Cette entrée a été ajoutée avant la veille d'ensemble du 19 décembre.

### 1.7. Dépôt `mjtb49/GRH` — *The Alpöge–Claude argument for Dirichlet GRH. From theta derivatives to a zero-free half-plane*

- **Version consultée :** commit `7fcfd68898`, consulté le 19 décembre 2026 ; date de première mise en ligne non relevée.
- **Volume :** 436 pages (PDF), source LaTeX de 1,9 Mo.
- **Périmètre :** GRH pour les fonctions $L$ de Dirichlet, par la réécriture de Sernau (`grh-lean`, commit `72fead1`).
- [Dépôt GitHub](https://github.com/mjtb49/GRH)

Exposition linéaire de la réécriture, avec des notes « Comparison with Lean ». D'après sa propre notice, le texte est rédigé avec un agent d'IA et n'est pas relu. Il ne décrit pas l'archive d'origine.

**Intérêt pour le projet :** guide de lecture de l'export `export_short/out_read`, non une source. Il donne les noms des énoncés à relire et l'ordre des dépendances.

*Lecture (19/12/2026).* Lus : les passages sur l'existence des données et le théorème B, et le § 4.1 sur les gains. Chaque point retenu est relu sur l'export (`travail/banks/archive-et-banks.md`, §§ 13 et 14 ; carnet E53 et E54). Le reste des 436 pages n'est pas lu. Copie locale en lecture seule dans `analysis/sources_externes/mjtb49_GRH_7fcfd68898/`.

## 2. Synthèses et reconstructions conceptuelles

| Auteur | Document | Volume annoncé | Intérêt principal |
|---|---|---:|---|
| Robin Zhang | [A preliminary note on Alpöge's proposed proof](https://hexagonmath.org/2611.00809v2) | 76 p. | Généalogie des idées, contexte historique, 113 références. |
| Siniša Slijepčević | [Outline of Alpöge's proof of the generalised Riemann hypothesis](https://hexagonmath.org/2611.00812) | 94 p. | Reconstruction globale, notation unifiée, étapes encore mal comprises. |
| Yan Ru Pei | [A roadmap of the claimed Lean proof (PDF)](https://peabrane.github.io/files/pei-2026-claimed-lean-proof-rh-roadmap.pdf) | 23 p. | Moteur mathématique et difficultés essentielles. |
| Manvir Jaswal | [The Riemann hypothesis for Dirichlet L-functions](https://manvirjaswal.github.io/papers/rh-dirichlet-after-alpoge/) | — | Comparaison entre les vingt étapes historiques et le chemin réellement emprunté dans Lean. |
| Taylor Dupuy | [Notes on Alpöge's Proof](https://tdupu.github.io/riemann-public/) | Livre évolutif | Notes exploratoires, rapprochements avec d'autres approches de RH. |
| Ishaan | [RH Lean Reproduction](https://github.com/ishaan2006/rh-lean-reproduction) | 34 + 24 p. | Séparation entre réduction analytique et construction arithmétique, cette dernière restant conditionnelle. |

*Mise à jour (19/12/2026).* Six textes repérés depuis le 3 décembre ; seule la note de Pratt est lue :

- Askianakis, *Recombining earlier mathematics in an AI-assisted proof: the Alpöge–Claude Lean…* (titre relevé incomplet), [arXiv:2612.00887](https://arxiv.org/abs/2612.00887), 1er décembre. D'après son résumé : relevé des dépendances de la preuve envers la littérature antérieure.
- K. Pratt, *GRH from A, B, C*, note du 4 décembre, 5 pages : <https://mathdept.byu.edu/~kpratt/grh_from_abc_high_level_overview.pdf>. Reformulation des théorèmes A, B, C en algèbre linéaire, et déduction de l'inégalité principale. **Lue en entier** le 19 décembre (§ 10.11) ; copie locale en lecture seule dans `analysis/sources_externes/pratt_grh_from_abc/`.
- W. Sawin, commentaires de décembre sur la note de Pratt, sans référence stable ; une recherche web ne les a pas retrouvés. Connus seulement par Rubinstein (esquisse 1.5.15, § 9) : le théorème C lu comme une borne inférieure sur les covolumes de sous-réseaux saturés. Voir §§ 10.10 et 10.11.
- Deux textes sans auteur indiqué, sur le site ulam.ai, datés du 26 novembre d'après les métadonnées des PDF : [*A covolume criterion for GRH*](https://www.ulam.ai/research/rh_compact.pdf) (19 p.) et [*Covolumes and Dirichlet zeros*](https://www.ulam.ai/research/grh_complete.pdf) (289 p.). Trouvés en cherchant les commentaires de Sawin ; ils ne citent ni Sawin ni Pratt. Du premier, seule la première page est lue : un critère conditionnel, où A, B, C sont des hypothèses, d'après les deux éditions de `grh-lean`. Copies locales dans `analysis/sources_externes/ulam_covolume/`.
- Axiom Math, *The extended Riemann hypothesis for Dedekind zeta functions of totally real fields*, [Hexagon 2611.01389v1](https://hexagonmath.org/2611.01389v1). Rubinstein le cite comme « unrefereed report » qui propose une extension aux corps totalement réels.

### 2.1. Yan Ru Pei : la méthode de Stepanov comme fil directeur

Pei cherche à dégager une transposition de la méthode de Stepanov des corps finis vers les entiers. Le rapprochement conceptuel relevé dans la veille est le suivant :

| Méthode de Stepanov | Preuve d'Alpöge |
|---|---|
| Action du Frobenius | Divisibilité aux premiers inertes |
| Borne sur le degré | Inégalité de pente de Bost |
| Multiplicité des zéros | Chaîne de relèvements thêta |
| Comptage des points | Estimation des sommes sur les nombres premiers |

Ce dictionnaire est une grille de lecture heuristique : il ne faut pas le considérer comme une correspondance formelle établie sans examiner les arguments précis.

**Intérêt pour le projet :** retrouver une esthétique de la preuve, un principe organisateur et des raisons mathématiques pour les différentes constructions.

*Mise à jour (29/11/2026).* Dans cette même section 2, pour Slijepčević : version 1 du 21 novembre, 94 pages ; son § 11 est une liste précise de ce qui n'est pas compris, utile comme liste de questions.

### 2.2. Manvir Jaswal : genèse et nécessité logique

Jaswal relève que deux des vingt étapes décrites dans la note originale d'Alpöge ne semblent pas avoir de correspondant direct dans le chemin de dépendances menant aux théorèmes finaux : notamment le déterminant de Stepanov et un déterminant intervenant dans un argument de positivité.

Cela ne constitue pas en soi une faille. Une construction peut avoir été remplacée, intégrée à un autre argument ou être présente sous une forme non immédiatement reconnaissable.

**Intérêt pour le projet :** distinguer la genèse historique de la preuve de sa nécessité logique finale. Vérifier les chemins transitifs de dépendances avant de conclure à l'élimination d'une étape.

*Mise à jour (29/11/2026).* Version 2 du 21 novembre, 55 pages. Trois pas sans correspondant (1, 3, 4), non deux, plus le pas 14.

## 3. Cartographie et reconstruction de Lean

### 3.1. Luke Sernau — *grh-lean*

- [Dépôt GitHub](https://github.com/lsernau/grh-lean)

Le dépôt propose deux éditions, l'une lisible et l'autre compacte, avec les mêmes cinq théorèmes finaux annoncés.

| Formalisation | Nombre approximatif de lignes |
|---|---:|
| Archive originale d'Alpöge | 17 400 000 |
| Version lisible de Sernau | 300 000 |
| Version compacte de Sernau | 76 000 |

La réduction brute du nombre de lignes est d'environ un facteur 229 entre l'archive originale et l'édition compacte. Cette comparaison doit être relativisée : les périmètres, dépendances, imports et techniques de formalisation peuvent différer. Elle ne signifie pas que la preuve mathématique est 229 fois plus courte.

La compilation annoncée nécessite une à deux heures sur douze cœurs avec 24 Go de mémoire, hors éventuel téléchargement du cache Mathlib.

**Intérêt pour le projet :** base de travail nettement plus accessible pour extraire les graphes de dépendances, comparer les déclarations, vérifier les axiomes et rechercher des courts-circuits.

### 3.2. Bartosz Naskręcki — *The announced proof of the Riemann hypothesis, read as mathematics*

- [Site du projet](https://nasqret.github.io/riemann-rev/)
- **Mise à jour recensée :** 28 novembre 2026.

Le projet propose :

- un document intégral de 1 374 pages ;
- une version de lecture de 1 155 pages ;
- une synthèse de 22 pages ;
- un catalogue de 2 944 résultats mathématiques utilisés ;
- des liens entre les énoncés mathématiques et les lignes du code Lean.

**Intérêt pour le projet :** infrastructure documentaire, identification des résultats importés et comparaison systématique des énoncés. La reconstruction reste à auditer.

### 3.3. Autres outils de cartographie

| Projet | Particularité |
|---|---|
| [RH Lean Roadmap](https://github.com/rh-lean-roadmap/rh-lean-roadmap) | Guide de 7 pages et ouvrage de 1 687 pages, avec index des déclarations Lean. |
| [Riemann Proof Atlas](https://rlankenau.github.io/rh/alpoge/) | Cartographie conceptuelle en six niveaux. |
| [The Riemann Hypothesis after Alpöge](https://github.com/antieau/rh-after-alpoge) | Livre navigable avec explorateur des dépendances entre énoncés. |

*Mise à jour (29/11/2026).* À ajouter : Epstein (`rh-alpoge-blueprint`) et Brox (`GRH_distillation`, qui suit Sernau et déclare sa reconstruction incomplète), présents sur la page de recension.

### 3.4. leanprover-community — *riemann-hypothesis*

- [Dépôt GitHub](https://github.com/leanprover-community/riemann-hypothesis) ; statistiques non officielles : [rh-shrink.github.io](https://rh-shrink.github.io).
- **Consulté le :** 3 décembre 2026 (jusqu'à la PR #14421).

Nettoyage communautaire de la formalisation. Trois branches : `original` (l'archive telle que publiée le 20/11), `alpoge` (nettoyage de cette archive, arrêté le 26/11) et `main`, repartie le 25/11 de l'édition lisible de `grh-lean` (commit `72fead1`) et passée depuis à Lean 4.37.0-rc1.

| État | Fichiers | Lignes | Lignes de code | Théorèmes | Énoncés répétés |
|---|---:|---:|---:|---:|---:|
| Archive d'origine (20/11) | 175 187 | 17 374 215 | 14 621 937 | 818 755 | 85 992 |
| Branche `alpoge` (26/11) | 58 947 | 13 710 054 | 11 000 328 | 569 590 | 21 460 |
| `main`, édition lisible (25/11) | 803 | 477 124 | 298 160 | 18 227 | 47 |
| `main` (3/12) | 806 | 485 911 | 297 823 | 18 354 | 62 |

Ces chiffres viennent de `rh-shrink` : recherche textuelle dans les sources, sans exécuter Lean, donc sans les déclarations engendrées par des commandes ou des macros. Les lignes de code excluent lignes vides, commentaires et imports. Nous ne les avons pas recalculés.

Toute la réduction vient du remplacement du 25/11. Depuis, environ 300 commits sur `main` ont laissé la taille inchangée (−0,1 % de lignes de code) : le travail porte sur le style, la modularité (1 733 → 4 722 instructions d'import) et la chaîne d'outils.

**Intérêt pour le projet :** version vivante de la preuve raccourcie. Nos lectures de celle-ci (E22, E36, E37) restent épinglées sur `grh-lean` `72fead1`, dont les noms vont diverger. L'archive d'origine, notre objet principal, n'y est plus travaillée.

## 4. Adriazola et sa reconstruction condensée

### 4.1. Adriazola — *RH-Alpoge-Reconstruction*

- [Dépôt GitHub original](https://github.com/jimjamzola/RH-Alpoge-Reconstruction/)
- **Version recensée :** 28 novembre 2026, 73 pages.

Point de comparaison initial de cette bibliographie : reconstruction relativement courte, particulièrement pertinente pour un travail de compression et de compréhension mathématique.

*Mise à jour (22/12/2026).* Dans son état du 20 décembre, le dépôt contient : `JustRH/`, l'article de 73 pages recensé ci-dessus ; `manuscript/`, le manuscrit long *The Alpöge Proof of the Riemann Hypothesis* (dix-huit sections), que l'article citait comme non publié et dont la numérotation est celle de ses renvois ; `Unified_Manuscript/`, un manuscrit de 730 pages daté du 19 décembre, *Theta lifts, automorphic covolumes and the Riemann hypothesis*, dont la notice dit qu'il n'est pas relu par des pairs et que sa certification en Lean est en cours ; deux articles (`Paper_1_Arithmetic_Criterion`, `Paper_2_Automorphic_Periods`) ; un audit des sources publiées (`literature/`). Seul le manuscrit long a été lu, pour les énoncés des renvois (carnet, E111). Les trois autres ne le sont pas.

### 4.2. *RH-Alpoge-Condensed*

- [Dépôt GitHub](https://github.com/OIerYangJZ/RH-Alpoge-Condensed)

| Indicateur | Valeur annoncée |
|---|---:|
| Article original | 73 pages |
| Condensation | 58 pages |
| Hypothèses restantes | 9 |

Le projet prétend notamment résoudre une difficulté concernant la formule de masse des réseaux hermitiens et le traitement des places dyadiques. Il supprime aussi des sections présentées comme n'intervenant pas dans la démonstration du théorème principal.

La correction proposée n'a pas été vérifiée par Adriazola dans l'état recensé. La reconstruction demeure conditionnelle.

**Intérêt pour le projet :** démarche proche de notre notion de court-circuit ; comparer les deux versions, examiner les neuf hypothèses résiduelles, valider le traitement dyadique et contrôler que les suppressions préservent les dépendances nécessaires.

*Mise à jour (29/11/2026).* Les neuf hypothèses sont des étiquettes (`inert-kernel-integrality`, `true-jet-model`, `chain-endpoints`, `loss-hecke-layers`, `period-maps`, `bessel-transfer`, `bessel-estimates`, `height-norms`, `height-base`) ; le § 17 est supprimé ; aucune n'est appariée à Lean.

*Mise à jour (19/12/2026).* Adriazola, *An Arithmetic Criterion for the Riemann Hypothesis*, [arXiv:2612.19682](https://arxiv.org/abs/2612.19682), 12 décembre. D'après sa page de présentation : un critère pour ζ seulement. Non lu ; son rapport avec les neuf hypothèses ci-dessus n'est pas examiné.

## 5. Ordre de lecture recommandé

Ce classement mesure l'intérêt pour notre recherche, et non le degré de validité mathématique établi des travaux.

| Priorité | Document | Exploitation envisagée |
|---:|---|---|
| 1 | Baiying Liu | Examiner la possibilité d'une preuve autonome. |
| 2 | Vincent Liu | Extraire les correspondances Lean–mathématiques. |
| 3 | Yan Ru Pei | Dégager le noyau conceptuel. |
| 4 | Adriazola et sa version condensée | Étudier les courts-circuits et les hypothèses résiduelles. |
| 5 | Luke Sernau | Recalculer les graphes de dépendances. |
| 6 | Rubinstein | Consolider la réduction analytique et l'inégalité centrale. |
| 7 | Jaswal | Distinguer genèse et nécessité logique. |
| 8 | Robin Zhang | Enrichir la généalogie des concepts. |
| 9 | Naskręcki | Constituer une base documentaire de référence. |

Pour une première lecture conceptuelle rapide, commencer par Pei (23 pages), puis Adriazola, avant d'entreprendre la lecture des reconstructions de plusieurs centaines de pages.

## 6. Conséquences pour notre programme de recherche

La multiplication des reconstructions modifie le positionnement de notre projet. La traduction de Lean en mathématiques conventionnelles étant désormais poursuivie par de nombreux auteurs, notre contribution pourrait se concentrer sur cinq axes complémentaires.

### 6.1. Triangulation mathématique

Comparer les reconstructions pour identifier ce qu'elles ont réellement en commun et ce qui relève de choix de présentation. Ne pas confondre convergence de textes issus de la même source avec validation indépendante.

### 6.2. Compression structurelle et courts-circuits

Rechercher des chemins de preuve alternatifs plutôt que seulement raccourcir les démonstrations existantes. Distinguer les réductions de code Lean, les condensations éditoriales et les véritables simplifications mathématiques.

### 6.3. Identification des innovations

Séparer les résultats classiques, les adaptations techniques et les idées authentiquement nouvelles. Pour chaque résultat importé, vérifier que les hypothèses de la référence correspondent aux besoins de la preuve.

### 6.4. Généralisation

Déterminer ce qui est spécifique à l'arithmétique des fonctions L de Dirichlet et ce qui pourrait être transféré à d'autres classes de fonctions L. Il s'agit d'une piste de recherche, non d'une implication déjà démontrée.

### 6.5. Reconstruction explicative

Retrouver un récit mathématique dans lequel chaque construction apparaît comme une réponse naturelle à une difficulté précédente. Chercher à dégager une architecture conceptuelle sans masquer les obligations de preuve.

## 7. Proposition d'expérience : l'invariant conceptuel de la preuve

Construire et comparer les graphes de dépendances mathématiques des reconstructions de Baiying Liu, Vincent Liu, Rubinstein et Adriazola, en utilisant la formalisation de Sernau comme point d'ancrage.

Étapes proposées :

1. Extraire les énoncés principaux et leurs dépendances explicites dans chaque reconstruction.
2. Associer, lorsque cela est possible, ces énoncés aux déclarations Lean correspondantes.
3. Normaliser les notations, en distinguant les énoncés équivalents, les spécialisations et les généralisations.
4. Contracter les sous-graphes techniques selon des critères explicites, sans perdre les obligations de preuve aux interfaces.
5. Comparer les graphes obtenus et identifier leurs structures communes ainsi que les branches alternatives.
6. Tester les courts-circuits candidats par des démonstrations mathématiques et, si possible, par une formalisation locale indépendante.

L'objectif serait d'approcher ce que l'on pourrait appeler **l'invariant conceptuel de la preuve d'Alpöge** : une structure commune aux reconstructions, au-delà de leurs différences de notation, de granularité et d'organisation.

Il ne s'agit pas pour autant d'un invariant mathématique déjà défini ou démontré. Sa définition et ses critères d'équivalence font partie du programme de recherche.

## 8. Veille et ressources transversales

- Álvaro Lozano-Robledo, [Updates on the claims about the Riemann Hypothesis](https://mathandcobb.org/rh-claims/) — page de suivi des annonces et publications, mise à jour recensée le 28 novembre 2026.
- [Hexagon](https://hexagonmath.org/) — prépublications mathématiques.
- [Zenodo](https://zenodo.org/) — archivage et versionnage de manuscrits.
- [Notre projet de reconstruction](https://aleph1.fr/maths/) — travaux de synthèse et de compression conceptuelle.

Pour les prochaines mises à jour de cette bibliographie, conserver les numéros de versions ou identifiants de commits, noter la date de consultation, distinguer les affirmations des auteurs des résultats effectivement vérifiés et documenter les hypothèses ouvertes.

*Mise à jour (29/11/2026).* La page de recension, à la date du 28 novembre, ne mentionne ni Slijepčević, ni Pei, ni les trois reconstructions de Hexagon ; elle ne porte aucun jugement sur la validité. Plus généralement : plusieurs de ces reconstructions sont assistées par IA et partent du même corpus ; leur convergence n'est pas une suite de validations indépendantes.

*Mise à jour (19/12/2026).* Veille refaite par recherche web le 19 décembre. La page de Lozano-Robledo s'arrête au 6 décembre ; sa seule nouveauté est la réaction de l'institut Clay (4 décembre), non consultée par nous. Textes nouveaux ou révisés : §§ 1.1, 1.4, 1.7, 2 et 4.2. Lus : l'esquisse de Rubinstein 1.5.15 (§ 10.10) et, en partie, le manuscrit `mjtb49/GRH` (§ 1.7). Rien de trouvé sur une comparaison des deux preuves au-delà de Banks (§ 1.6) et de la remarque de Sawin.

## 9. Conclusion

Baiying Liu constitue la première nouvelle ressource à examiner en profondeur pour la question de l'autonomie mathématique. Vincent Liu et Sernau sont particulièrement prometteurs pour la correspondance avec Lean ; Pei, Jaswal et la condensation d'Adriazola le sont pour la compréhension conceptuelle et la compression structurelle. Rubinstein demeure un point de référence pour la réduction analytique.

Aucun classement ni recoupement bibliographique ne se substitue à un audit des arguments. Il faudra notamment vérifier les énoncés centraux, les hypothèses implicites, les résultats importés et l'indépendance effective des reconstructions avant d'en tirer une conclusion sur la validité mathématique de la preuve annoncée.

## 10. Mise en regard avec nos documents

**État : 29 novembre 2026.** Cette section confronte les travaux recensés à nos trois textes : la synthèse (4.7), l'article (1.6) et surtout `preuve-modulo-certifies.md` (0.21), noté ici [PMC], avec le carnet `raccords.md` (E1 à E33).

**Ce qui a été lu pour cette section.** En entier ou par larges extraits : la page de recension de Lozano-Robledo ; l'esquisse de Rubinstein (v1.5.6, 29/11, 48 p.) ; la feuille de route de Pei (23 p.) ; le § 11 de Slijepčević (« What is not yet understood ») et son résumé ; l'introduction et le § 7 de Jaswal (v2, 55 p.) ; les README et notes d'état de Brox, d'Epstein et de la version condensée d'Adriazola ; la table d'ancres Lean de V. Liu (début). Par sondage seulement (sommaire, recherche de mots) : le texte de Rubinstein sur ζ (v2, 265 p.), B. Liu (604 p.), Y. Li (665 p.). Non lus : Rodgers, Zhang, Naskręcki, Dupuy, Ishaan, les trois atlas du § 3.3. Tout ce qui suit est donc une première mise en regard, pas un audit.

### 10.1. Le fait structurant : deux preuves, pas une

Les travaux se répartissent selon la formalisation qu'ils suivent, et les deux formalisations **n'organisent pas la même démonstration**.

| | Archive d'origine (Alpöge, 17,4 M lignes) | Réécriture de Sernau (`grh-lean`, 76 000 à 300 000 lignes) |
|---|---|---|
| Réduction analytique | fenêtres $[Y,Y^{3/2}]$, hôtes à groupe $(\mathbb Z/2)^2\times H$, niveau de ψ, profil 4 : 3, moyenne sur les décalages | module fixe $Q=18480$, un corps $\mathbb Q(\sqrt{-d})$, non-circularité par un théorème de densité de zéros pour les torsions quadratiques |
| Inégalité globale | inégalité de pentes de Bost, moyennée sur une famille de mots (Harder–Narasimhan) | déterminant de Gram : Hadamard par le haut, formule du produit par le bas |
| Découpage | sept lignes de bilan (A1 à A7) et une ligne H | trois théorèmes : A (formes courtes), B (assez de formes), C (les formes entières sont longues) |
| Travaux qui la suivent | **nous**, Adriazola, Pei, Jaswal, Slijepčević, Rubinstein sur ζ (v2), Epstein | Rubinstein (esquisse), B. Liu, V. Liu, Y. Li, Brox |

Conséquences :

- Les trois grandes reconstructions récentes (B. Liu, V. Liu, Y. Li) et l'esquisse de Rubinstein ne sont **pas** des traductions de l'objet que nous lisons. Leurs énoncés ne s'apparient pas terme à terme aux nôtres ; la comparaison passe par les rôles.
- Correspondance des rôles, à vérifier : le théorème A de Sernau joue celui de nos lignes A1, A2 et des hauteurs de A4 ; B celui de A3 (théorème S, famille presque tendue) ; C celui de la pente de la cible et du défaut de congruence (A4, [PMC] B.2, B.12, B.15).
- La question « quelle route suivre pour une preuve lisible » (tranchée chez nous en faveur de Lean d'origine) se repose : la réécriture de Sernau est quarante à deux cents fois plus courte et cinq travaux s'y appuient.

### 10.2. Recoupements, point par point

« Antérieur » signifie : publié avant notre rédaction du même point, d'après les dates portées par les documents.

| Notre résultat | Où chez nous | Qui d'autre | Rapport |
|---|---|---|---|
| Réduction : identité d'équilibre sans erreur, moyenne sur les décalages d'un sous-groupe $A_0$, places épaisses et minces, inégalité à démontrer | synthèse §§ 3, 6 ; [PMC] partie A | Pei § 2.6–2.7 (mêmes déclarations : `ch_balance`, `ch_core`, `ThinScales`), Jaswal § 3, Slijepčević §§ 2–4, Rubinstein sur ζ, parties I–II | même contenu ; antérieur chez Pei, Jaswal, Slijepčević. Notre apport : une démonstration complète avec constantes (A.4 à A.6) ; Slijepčević dit ne connaître le Landau en fenêtres et le déplacement des coupures que par leurs énoncés |
| Le bilan en inégalités de pentes | [PMC] (B), D6 à D8 | Rubinstein sur ζ : treize hypothèses (H0) à (H12) « stated in classical terms », aucune démontrée ; Adriazola, prop. 3.1 ; Slijepčević, conditions (S1) à (S5) | même découpage sous trois numérotations ; à aligner. Notre D6 (étalement) et D8a (décompte) sont à comparer aux propositions M4 à M7 de Rubinstein |
| Sur la branche des gains la chaîne est nulle ; la divisibilité réelle est `adm2` | carnet E25 ; [PMC] B.7, B.8 | Pei § 6, point 1 (`linkG_without_kernels`, `adm2`, `SelectionServed`) ; Jaswal, table 3, pas 2 (« LinkG, proved without the theta kernels ») | **même constat, antérieur chez les deux**. Notre apport : la route en cinq étages jusqu'à `OneMapIntoCC` |
| Pourquoi la somme de premiers est dominée par le gain (ligne A1) | [PMC] B.4, B.5, B.6 : quatre classes de premiers, comparaisons α et β, lemme du coude | Slijepčević § 11 : « the main conceptual gap… We do not understand why the local gains… dominate the prime contributions up to a small loss, that is, how the loss bounds are proved » ; Jaswal, pas 14 : « no computation of the cost of each lift, only an allowance fixed in advance » ; Rubinstein : (H7), citée | **c'est le point où nous répondons à une question posée ailleurs.** À relire en priorité, puis à communiquer |
| Gain tronqué | [PMC] B.9 | Adriazola th. 9.1 ; Jaswal (`IntInert`, `kernel_bounds_generic`) ; Rubinstein sur ζ § III.5 | même théorème ; nous avons établi l'appariement terme pour terme avec `kvalGe_gainA` et la condition de classe (H) avec `ea_RestSU` |
| Terme de flot, programme linéaire, dualité faible | [PMC] B.9 | **Rubinstein sur ζ, § III.5 (22/11)** : même programme, « Weak duality, proved here », $F(D)=\gamma\sum D-\mathrm{maxFlow}(D)$, citations `IsFlow`, `Fnum`, `IsDual`, `lpF_eq_Fnum`, `asmA_top` ; il écrit le gain comme $G_{\rm top}+F_0$ | **antérieur d'une semaine**. Notre « découverte » de B.9 n'en est pas une. Sa citation de `lpF_eq_Fnum` lève la réserve que j'avais laissée sur l'égalité des deux formes. Reste peut-être propre à nous : que $F$ sert deux fois avec des signes opposés ([PMC] B.15) ; à vérifier chez lui |
| Deux réseaux, Weyl et mineurs ; le passage des jets aux réseaux | [PMC] B.11 | Adriazola § 15.4 (il distingue $V_\lambda$ et $W_\lambda$ et corrige son manuscrit) ; B. Liu § 7 (« integral generators with bounded Weyl norm », « dual Weyl space ») et Y. Li parlent de modules de Weyl | la distinction est connue. Notre apport : `adm7` est démontré pour toute série, et le contre-exemple d'Adriazola porte sur le réseau des mineurs |
| Formule de masse au premier 2 | carnet E27 ; [PMC] B.13 | Adriazola (doute) ; version condensée : démonstration autonome par Kottwitz et volumes de Tamagawa, avec la remarque que le résultat suit de Shimura (CBMS 93, th. 24.4) et Gan–Hanke–Yu | trois lectures concordantes : Lean le démontre sans condition en 2, la version condensée aussi, et la littérature le contiendrait |
| Défaut de congruence et Ш dans la pente de la cible | [PMC] B.2, B.15 | Pei § 4.1 (module de congruences, méthode de Ribet, `VWin`) ; la version condensée **supprime** le § 17 d'Adriazola comme non utilisé par son théorème A | **tension à examiner** : dans l'export, la somme des indices tordus entre bien dans la borne de la pente ($E_2$, `boundsMu`). La suppression n'est licite que parce que l'hypothèse « height-norms » est admise en bloc |
| Covolumes des modules $=$ périodes CM ; c'est la fabrication | [PMC] B.12, B.15 | Pei § 4.2 (`CovolumeBoundOfX` : $(p_j-q_j)\sum_\rho w_j(\rho)\log\Omega$, `VolumeTheoremX`, constantes inconnues qui se compensent) | même lecture, antérieure chez Pei ; il confirme notre interprétation de $\tilde p_j$, que j'avais donnée comme non vérifiée |
| Proportion de l'archive utile | article (fermetures, dominateurs, au niveau des déclarations) | Pei : 81 % de fond standard, 19 % d'argument candidat, 5 % de cœur, par dossiers ; Epstein : 191 des 195 théorèmes `*_of_literature` n'utilisent pas leur faisceau d'hypothèses ; Brox : 753 261 arêtes d'import | mesures différentes (dossiers, imports, déclarations) ; les nôtres sont sur l'export, donc sur types et valeurs |
| Pas de la note d'Alpöge sans correspondant | — | Jaswal : pas 1, 3, 4 non trouvés (déterminant de Stepanov, quadrique des chemins, positivité), pas 14 par une tolérance ; Epstein : points 2, 4, 17, 19 non résolus | hors de notre travail ; nos outils (`revindex.py path`) permettraient de trancher par la fermeture plutôt que par les noms |
| Principe organisateur | synthèse (cinq questions) | Pei § 3 : méthode de Stepanov sur $\mathbb Z$ (Frobenius, borne de degré, multiplicité, pigeonnier) | complémentaires |

### 10.3. Ce qui paraît propre à nos documents

À ma connaissance, et dans la limite de ce que j'ai lu :

- la démonstration complète de la frontière 1 à partir de seize énoncés certifiés ([PMC], partie A) ;
- sur la ligne A1, le seul cas des orbites servies (B.5, B.6 ; note A1) : la mise en évidence du lemme du coude, qui est dans l'archive, et le fait que le seuil du rang de Hecke est compensé terme à terme. Le reste de la ligne est dû à Rubinstein ou reste ouvert (voir § 10.8) ;
- la séparation « formule du gain » contre « gain réalisé », avec la route complète de la clause d'intégralité (B.7, B.8) ;
- l'appariement systématique des hypothèses d'Adriazola à l'export (carnet E23 à E33), dont le constat que (H), (9.5), le lemme 10.2 et le passage des jets aux réseaux sont des théorèmes de Lean ;
- l'inégalité des diviseurs transcrite et la liste des six compensations exactes (B.12, B.15) ;
- la méthode : conclusions négatives établies sur la fermeture des dépendances, non sur les noms.

Chacun de ces points est à confronter au texte de Rubinstein sur ζ avant d'être revendiqué : c'est, de tout ce qui est recensé, le travail le plus proche du nôtre par la méthode (archive d'origine, énoncés classiques, déclarations Lean citées, partage explicite entre « proved here », « quoted » et « assumed »).

### 10.4. Corrections à apporter aux sections 1 à 9

Les sept correctifs relevés ici le 29 novembre sont maintenant portés dans les notices concernées (§§ 1.1, 1.2, 1.4, 2.1, 2.2, 3.3, 4.2 et 8), sous la mention « Mise à jour (29/11/2026) ». Chaque mise à jour indique aussi la version consultée et les passages effectivement lus. Une absence constatée par recherche de mots-clés dans un texte n'y est pas donnée pour une absence démontrée.

### 10.5. Suites proposées

1. Lire le texte de Rubinstein sur ζ, § III.5 à III.8 et les propositions M4 à M7, contre [PMC] B.3, B.9 et D6 : c'est le recoupement le plus serré.
2. Reprendre le § 11 de Slijepčević question par question et noter celles auxquelles [PMC] répond (au moins : le « bridge », le Landau en fenêtres, le déplacement des coupures, l'origine de (ON)).
3. Dresser la table de correspondance entre nos lignes A1 à A7, les (H0) à (H12) de Rubinstein, les (S1) à (S5) de Slijepčević et les neuf hypothèses de la version condensée.
4. Décider si la preuve lisible doit suivre l'archive d'origine ou la réécriture de Sernau ; pour cela, lire l'esquisse de Rubinstein en entier (48 pages) et en tirer la correspondance des théorèmes A, B, C avec notre bilan.
5. Vérifier sur l'export la suppression du § 17 par la version condensée.

### 10.6. Lecture de l'esquisse de Rubinstein (preuve raccourcie de Sernau)

Lue en entier pour les §§ 0 à 4 et 9 à 14, par extraits pour les §§ 5 à 8 (version 1.5.6, 29/11/2026). Tout ce qui est marqué « [from the Lean] » chez lui est rapporté ici comme tel, sans vérification de notre part : nous n'avons pas consulté ici l'export (il existe dans le dépôt, `export_short/out_read` ; correction du 29/11 : une version antérieure de cette phrase disait à tort que nous ne l'avions pas) de la preuve raccourcie.

**La structure.** Elle tient en une page, là où notre partie A en prend douze.

- *Réduction analytique.* Module fixe $Q=18480$, un premier $d\equiv Q/2-1\pmod Q$, la somme $S_d(y)=\sum_{n\le y,\ n\equiv1\ (Q)}\Lambda(n)(1-\chi_d(n))(\frac1n-\frac1y)$ et son reste $R(y)$. Les zéros des $L(s,\psi)$ et ceux des torsions $L(s,\psi\chi_d)$ entrent avec des signes opposés ; un théorème de densité de zéros, démontré par Pólya–Vinogradov, fournit un $d$ sans zéro de torsion dans une boîte fixée. Il suffit alors de $R(y)\le y^{-1/2+\varepsilon}$ pour tout $d$ de la classe. Ni fenêtres, ni hôtes dépendant de l'échelle, ni profil 4 : 3.
- *Identité à deux échelles* (sa prop. 9.2, démontrée) : $\mathrm{rem}=a\,[B_0(R(x)-R(x_1))+A_0R_1(x_1)]$. Les résidus de $\Phi_b$ lisent la somme à l'échelle $x$, les autres à l'échelle $x_1=\exp(x^{\varepsilon/6})$ où le théorème des nombres premiers suffit. C'est notre partage épais/mince ([PMC] D5b).
- *Trois théorèmes*, relatifs à un même terme principal $h$ jamais évalué :
  - (A) les formes sources entières dont les relèvements ont une norme $\le e^{h-m\cdot\mathrm{rem}+E}$ engendrent la source ; et une borne d'indice ;
  - (B) un nombre contrôlé de translatés de leurs images engendre une proportion $1-4/b^2$ de la cible ;
  - (C) pour une famille qui remplit presque la cible : $D(h-3E)\le c+2\delta$, covolume plus deux fois l'indice.
- *Déduction* : Hadamard donne $c=n(h-m\cdot\mathrm{rem}+E)$ ; avec (C), $n\,m\,\mathrm{rem}\le(n-D)h+(3D+n)E+2\delta$ ; comme $n\le D$ et $h\ge0$, **$h$ disparaît**, et $m\cdot\mathrm{rem}\le fa(\log b)^5$.

**Correspondance avec notre bilan** (proposée, par les rôles).

| Sernau, d'après Rubinstein | Chez nous (archive d'origine) |
|---|---|
| $R(x)\le x^{-1/2+\varepsilon}$ pour tout $d$, puis choix de $d$ par densité de zéros | $G_\psi(x)\le x^{1/2+C\varepsilon}$ sur des fenêtres, familles d'hôtes, parasites bornés ([PMC] A.4, A.5) |
| identité à deux échelles | D5a, D5b, D5c |
| (A)(a) : taille moins divisibilité, normalisation $c_B$, premier $N$ | A1 (B.4 à B.6), A2 (B.7), hauteurs de A4 (B.12), A6 (B.13) |
| (A)(b) : indice des familles translatées | borne d'indice (B.1), pertes d'arrondi |
| (B) : second moment, translatés | A3 : théorème S, pente moyenne (B.3) |
| (C) : formule du produit, torsions, valeurs $L$ de Hecke, dénominateurs | pente de la cible (B.15), défaut de congruence (B.2), Ш |
| $h_{\rm main}=mk\sum_\sigma(s_\infty(\kappa(\sigma))-s_{\rm fin}(\kappa(\sigma),\sigma))$, qui disparaît | la réunion de trois de nos compensations : $\mathcal L$ (terme de flot), les termes $k\,w_j\log\Omega$, les hauteurs $h_u$ |
| premier $N$, $\log N\approx m\log\bar\kappa+(m-1)G_0$, « pinned from below by (A) and from above by (B) » | premier auxiliaire $T_u\approx X_u$ (B.13) |
| rampe $(a/p^h-\kappa(-p^h\tau))_+$ par le choix du moins cher de deux changements de directions, chacun au prix d'un déterminant | gain tronqué par l'alternance du déterminant (B.9) |
| « between two residues outside $\Phi_a$ the same choice costs $k\min(\kappa(\sigma)/p^h,\kappa(\sigma'))$ » | terme de flot sur les colonnes hautes (B.9) |
| premiers exceptionnels, réparés par des opérateurs de Hecke | orbites retenues, $g^U$, lemme du coude (B.5, B.6) |
| ensemble $\Phi_b$ de type Behrend | ensemble épais $T_2$, exposants exclus |

**Ce que la réécriture change vraiment.** D'après son § « Background and status » : une formule explicite en un paramètre local remplace les estimations de divisibilité ; la sommation de Poisson remplace l'estimation de crible ; la formule du produit pour un déterminant de Gram remplace la comparaison des pentes ; la densité de zéros raccourcit la fin ; **la borne cohomologique de type Vandiver est évitée**, mais représentations galoisiennes, théorie de Hodge $p$-adique et systèmes d'Euler restent dans le contrôle des dénominateurs.

**Ce qu'il démontre et ce qu'il ne démontre pas.** Démontrés ou esquissés : la réduction analytique, l'identité à deux échelles, la déduction de (M) à partir de (A), (B), (C), et la borne finale. Énoncés et commentés, non démontrés : (A), (B), (C), « where the length of the Lean development lies ». Il conclut : « Whether the proof can be simplified, for instance with classical theta series of quadratic forms or a more transparent proof of Theorem C, is open. »

### 10.7. Le texte de Rubinstein sur ζ contre notre bilan

Son tableau d'état (p. 196–197) donne treize hypothèses. La correspondance avec nos lignes se lit sur les libellés :

| Rubinstein sur ζ | Notre ligne | Son statut | Chez nous |
|---|---|---|---|
| (H0) tailles, densités de $T_2$, $T$ | (P) | démontré depuis une hypothèse admise | admis (C5 à C7) |
| (H1) taille de l'accouplement | A4, pente et hauteurs | démontré depuis onze énoncés cités | comptabilité B.12, pente B.15 |
| (H2) correction de niveau | A5 | **admis** | **rédigé** (B.14) |
| (H3) hauteurs de deux mots | H | **admis** | situé, non suivi |
| (H4) premier de niveau, nombre de formes | A6 | mixte | terme principal (B.13) |
| (H5) premier réseau de la chaîne | A7 | **admis** | **minoration démontrée** (B.13) |
| (H6)(i) intégralité sur le réseau recollé | A4, intégralité | démontré depuis des énoncés nommés | route en cinq étages (B.8 à B.11) |
| (H6)(ii), (iii) pente du réseau recollé | A2, A2⁺ | démontré depuis des énoncés nommés | B.1, B.7 |
| (H7) le gain contre la somme de premiers | A1 | **cité** | **rédigé** (B.4 à B.6) |
| (H8) pente moyenne | A3 | démontré (sa prop. M4) | B.3 |
| (H9), (H10), (H11) | A3′, $\delta\le\frac12$, rangs | admis, démontré, démontré | admis |
| (H12) offre sur les fenêtres | (F) | **admis** | admis (C1) |

Les deux textes sont donc complémentaires presque ligne à ligne : là où il admet ou cite (H2, H5, H7), nous avons une rédaction ; là où il démontre depuis des énoncés nommés (H1, H8), nous avons une comptabilité ou une preuve à comparer. Aucun des deux ne démontre (H12)/(F).

### 10.8. Après lecture du § III.6 de Rubinstein sur ζ et sondage des textes de B. Liu et Y. Li

**Rubinstein sur ζ, § III.5–III.6 (22/11).** Il a déjà, avec les mêmes déclarations Lean : que l'inégalité par premier (sa (III.80), `AuxBlock8.Conclusion1`) est une inégalité entre nombres et non entre valuations ; sa démonstration aux premiers « signal » et sur les orbites non servies (proposition L10) ; le partage des premiers en classes et `unserved_bad` ; la route `adm2` → `val2AllAtRF` (`Tied`, `CutUp`) ; la borne totale $(3C+13)\lvert T\rvert mb$ avec $e_L=0$, citée. Nos sections [PMC] B.4, B.5 et l'étage 2 de B.8 recoupent donc son texte, antérieur d'une semaine. Il laisse ouverts, dans « What remains » : (ii) l'inégalité sur les orbites servies, avec les termes pr, or et τ ; (iv) les onze sommes sur les premiers. **Notre B.6 (lemme du coude) répond à (ii)** ; B.4 ne traite que quatre des sommes de (iv).

Après lecture complète de ses formules (III.77) à (III.80) et (III.122) à (III.135) : nos lemmes de B.4 et B.5 ont chez lui des équivalents exacts (partage : sa proposition L11 ; borne d'un premier : son lemme L12 ; décalage des seuils : son lemme L7 ; orbites non servies : sa proposition L10). Sur les orbites servies il écrit « that proof was not read » et « that case is assumed ». Le dictionnaire des notations est dans la note, § 3.

La ligne correspondante du tableau 10.2 est à lire avec cette restriction : ce qui nous est propre sur A1 est le cas des orbites servies, non la ligne entière. La note `note-A1-orbites-servies.md` est rédigée dans ce cadre.

**B. Liu et Y. Li (sondage).** Tous deux suivent l'arrangement de Sernau. Les « premiers exceptionnels » y sont réparés par des opérateurs de Hecke (B. Liu, § 21 ; une dizaine de mentions chacun), dans un autre formalisme que celui de l'archive d'origine ; je n'y ai trouvé ni l'inégalité par orbite servie sous la forme de l'archive, ni une correspondance avec le bilan en pentes. Sondage par sommaire et mots-clés seulement : cela ne vaut pas constat d'absence. Le manuscrit de V. Liu n'a pas été lu au-delà du début de sa table d'ancres Lean.

### 10.9. Relecture de B. Liu et de V. Liu

**Ce qui a été lu.** B. Liu : introduction, § 3 (« Outlines of proofs », quatre pages) et § 5 en entier ; débuts des §§ 7, 21 et 28 ; liste des références. V. Liu : introduction et § 2.1 en entier ; table des sections avec modules Lean ; repérage des §§ 19 à 21 ; début de la table d'ancres. Les deux PDF sont extraits localement. Cela représente une trentaine de pages lues sur 1 100 : assez pour dire ce que chaque texte prétend et comment il est construit, pas pour juger de sa correction.

**V. Liu, *The Rhythm of Primes* (497 p., v1.0.0 du 27/11).**

- *Nature* : exposition de la preuve raccourcie, énoncé par énoncé. « It introduces no new step: every theorem, proposition and lemma below corresponds to declarations of that development. » La table d'ancres relie chaque énoncé numéroté à ses déclarations Lean.
- *Statut annoncé* : la correction est celle que la vérification formelle établit ; l'exposition n'est pas arbitrée ; « where it and the Lean text differ the Lean text is authoritative ». Les auteurs de `grh-lean` disent, selon lui, « that no mathematician has read the proof through and that no paper accompanies it ».
- *Partage* : `grh-lean` a deux parties, environ 177 000 lignes de résultats de la littérature absents de Mathlib, « often in a weaker form that suffices here », et environ 122 000 lignes d'argument. Son texte démontre la seconde partie en entier ; pour la première, l'appendice B énonce chaque résultat sous la forme utilisée, avec sa source.
- *Provenance* : il attribue `grh-lean` à un travail « produced at Anthropic in collaboration with Claude » (référence [Ant26]), là où les autres textes écrivent « Sernau and collaborators ».
- *Structure* : celle de l'esquisse de Rubinstein (§ 10.6) : théorèmes A, B, C, inégalité principale $m\cdot\mathrm{rem}\le fa\log^5b$ (son théorème 9.4). Les premiers exceptionnels sont définis au § 19 ($\chi_K(p)=-1$, $p\not\equiv\pm1\pmod m$, ordre impair petit) et traités par des opérateurs de Hecke marqués, avec une borne de colongueur (théorème 19.9) et un sous-réseau source de la forme $Y_\Lambda^{\,m}\mathcal S_{\rm int}+\dots$ : c'est le rôle que jouent chez nous les orbites servies, le sous-réseau $D_B$ et la borne d'indice ([PMC] B.1, B.5, B.8).
- *Comparaison avec l'archive d'origine* : aucune. Il note seulement que beaucoup d'étapes sont démontrées par d'autres arguments.

**B. Liu, *On a complete written proof of the Riemann Hypothesis* (604 p., daté du 26/11).**

- *Prétention* : une démonstration complète de RH (ζ seulement), qui « cite the published results on which they depend », sans recours à la formalisation. C'est plus fort que V. Liu, qui s'adosse à Lean.
- *Structure* : six parties qui suivent l'arrangement de Sernau. Ses propositions 5.1 à 5.3 sont exactement les théorèmes A et B réunis, le théorème C, et la compensation : $\mathrm{Cov}(y)\le n(A-mR+L)$, $\mathrm{Ind}(y)\le DI_0$, puis $D(A-3L)\le c+2\delta$, d'où $mR\le faB^5$. Les notations diffèrent de celles de Rubinstein et de V. Liu ($A$ pour $h_{\rm main}$, $R$ pour $\mathrm{rem}$), les inégalités sont les mêmes.
- *Ce que j'ai pu contrôler* : la cohérence de ce squelette avec les deux autres lectures de la preuve raccourcie ; l'identité à deux échelles du § 5, qui est démontrée dans le texte et correcte à la lecture ; la présence, pour les entrées profondes, de références publiées (Caraiani, Clozel, Labesse, Harris–Labesse pour les représentations galoisiennes ; Gan–Qiu–Takeda, Yamana, Ichino pour Siegel–Weil et Rallis ; Rubin et Bloch–Kato pour les groupes de Selmer ; Bhatt–Morrow–Scholze pour la théorie de Hodge $p$-adique entière).
- *Ce que je n'ai pas pu contrôler* : si ces références couvrent bien les énoncés dans la généralité requise (rangs de l'ordre de $x^5$, corps de degré $x^{11}$, niveaux prescrits). C'est le point décisif pour une preuve qui se veut indépendante de Lean : V. Liu signale que la formalisation ne démontre souvent ces résultats que « in a weaker form that suffices », ce qui laisse entendre que la forme forte publiée n'est pas toujours celle dont on a besoin, ou pas toujours disponible telle quelle.
- *Indices de statut* : la page Hexagon porte « A mix of human-written and AI-generated text » et « Human understanding: some parts » ; version révisée à la demande d'un modérateur ; pas d'arbitrage.

**Ce que cela change pour nous.**

- Sur la route de Sernau, l'objectif « une preuve lisible complète » est déjà visé par deux textes longs, l'un adossé à Lean, l'autre non. Un troisième n'aurait pas d'intérêt.
- Aucun des deux ne fait le pont avec l'archive d'origine. La correspondance entre le bilan en pentes et les théorèmes A, B, C reste à écrire, et elle a maintenant un texte de référence précis du côté raccourci : V. Liu, dont chaque énoncé est ancré dans Lean.
- La note sur les orbites servies concerne l'archive d'origine ; elle n'est ni contredite ni rendue caduque. Son pendant du côté raccourci est le traitement des premiers exceptionnels (V. Liu §§ 19 à 21, B. Liu §§ 20 et 21). *Lu ensuite pour V. Liu, §§ 19.1 à 19.4* : la compensation y est présente sous une forme plus simple (un seul terme, $e=1$, de taille $a/x_1$, dans la preuve de son théorème 19.4 (b) et son lemme 19.6 (d)) ; le dictionnaire « collision / exposant exclu », « marque pleine / sommets pairs », « premier exceptionnel / orbites servies » est au § 8 de la note.
- La table de correspondance est rédigée dans `correspondance-deux-preuves.md` (version 0.5 : les énoncés de V. Liu utilisés sont relus sur l'export `export_short/out_read` et trouvés fidèles, § 9) ; elle remplace et étend celle du § 10.6, avec V. Liu comme référence.
- Le travail utile sur B. Liu serait un audit ciblé de ses appels à la littérature, non une relecture linéaire : une liste des énoncés importés avec, pour chacun, la référence invoquée et la généralité requise. V. Liu fournit le point de comparaison (son appendice B).

### 10.10. Relecture de l'esquisse de Rubinstein, version 1.5.15

**Ce qui a été lu** (19/12/2026). Version 1.5.15 du 11 décembre, 61 pages : §§ 0 à 15, « What is classical and what is new » et références en entier ; appendice A (exemples numériques) survolé, A.7 lu. Comme au § 10.6, ce qu'il marque « [from the Lean] » est rapporté comme son affirmation. Quatre points sont recoupés sur `export_short/out_read` (carnet E55) ; ils sont signalés plus bas.

**Ce que le texte dit de lui-même.** Il diffère de la 1.5.14 par l'étape 14 (théorème C) et les paragraphes du § 8 qui décrivent ses outils. L'argument n'est pas raccourci ; la liste des outils est allégée :

- identités d'échange : l'argument de tour de Rallis (le terme constant d'une intégrale thêta est une intégrale de Tate fois une intégrale thêta plus petite), avec approximation forte en rang égal ; pas de formule de Siegel–Weil régularisée ;
- Siegel–Weil : seulement dans le domaine de convergence absolue de Weil ($m>2n$), démontrée par théorie de la réduction et un principe du maximum de Hecke ; classiquement, le théorème de Siegel sur les nombres de représentations ;
- produit scalaire de Rallis : dans ce même domaine, par la méthode de doublement, et employé comme identité d'opérateurs (« No L-function of an eigenform is evaluated ») ;
- valeurs $L$ : elles viennent des relèvements auxiliaires de la constante 1 depuis $U(1)$, aux entiers $1\le z\le t$ ; le cas $z=1$ passe par une identité d'échange en rang deux ;
- choix des torsions : torsions d'ordre une puissance de $\ell$ en des premiers de Chebotarev, relation de norme de Stickelberger et lemme sur les normes de Gauss ; borne **relative**, et « the conductor of the twist is never charged » ;
- dénominateurs : inchangés. La seule entrée non classique est la construction des représentations galoisiennes, à partir de représentations « graines » prises dans la cohomologie de variétés de Shimura de signature $(1,n-1)$, puis étendues par limites $\ell$-adiques de pseudo-caractères, changement de base quadratique et deux relèvements thêta qui remplacent le transfert endoscopique.

Trois outils attendus ne servent pas : Siegel–Weil régularisée, formules de périodes toriques, non-annulation modulo $\ell$ ($\mu=0$).

**Ce qui est nouveau pour nous depuis le § 10.6.**

1. *Le théorème C en six étapes* (§ 14). La formule du produit est appliquée à **un seul** déterminant, celui des relèvements non tordus d'une base complétée de la cible. Les déterminants tordus ne servent que de comparaison locale, une torsion par plongement $\ell$-adique. Le terme $Dh$ vient des valeurs $L$ de Hecke des relèvements à un pas.
2. *Dénominateurs* (§ 14, point 5). Ce sont des nombres de congruence entre relèvements et « faux relèvements ». Classes impaires : système d'Euler à niveau fini (Stickelberger, méthode de Kolyvagin), sans la conjecture principale. Classes paires en torsion positive : pas de borne uniforme, mais des relations linéaires de type Taylor–Wiles en des premiers auxiliaires, à perte bornée. Cas non tordu : le nombre de classes de $E$, avec $\log h_E\le x^{30}$.
3. *La remarque de Sawin* (§ 9 ; faite en commentaire de la note de Pratt, absente de la note elle-même ; « not used in the Lean »). Dans un modèle de réseau, l'indice $\delta$ est une colongueur, et une borne inférieure sur les covolumes des sous-réseaux saturés de rang $\ge(1-4/b^2)D$ donnerait le théorème C. Les covolumes minimaux de sous-réseaux définissent les pentes (Stuhler, Grayson, Bost), « which, as Sawin remarks, occurred in the earlier proof ». L'équivalence ne vaut que sur $\mathbb Q$ : sur un corps de nombres, le covolume global est une moyenne sur les plongements, alors que le théorème C borne chaque plongement.
4. *L'analogie avec la formule du nombre de classes* (§ 9, d'après le rapport Axiom Math). Il la déclare non utilisée : aucun entier jouant le rôle du nombre de classes n'est identifié, et l'indice $\delta$ n'est pas l'indice du réseau engendré.
5. *Les contraintes sur $Q$* (§ 6). Il faut $1680\mid Q$ ; le facteur 11 de 18480 est inutile. Il dit avoir recompilé les deux éditions de la réécriture avec 1680, sans erreur et avec les trois mêmes axiomes ; le nombre 5040 vient de $\mathrm{lcm}(80,63)$, par un comptage de places. Nous n'avons rien recompilé.
6. *L'origine du couplage et de la rampe* (§ 12, (12.12) à (12.14)). Une résolution de l'identité par des vecteurs $p$-entiers donne $\sum_jw_j(u_j^*z)^{p^h}(u_j^*z)\equiv\sum_{\tau,i}z_{\tau,i}^{p^h}z_{-p^h\tau,i}\pmod p$ : les termes de degré $p^h+1$ de l'exposant couplent $\tau$ à son partenaire. Le couplage se supprime de deux façons, au prix $\kappa(\tau')$ ou $a/p^h$ ; le moins cher laisse la rampe $(a/p^h-\kappa(-p^h\tau))_+$. Trois sortes de premiers demandent plus : exceptionnels, le ramifié $d$, et $N$.
7. *Volumes* : environ 300 000 lignes pour la réécriture, 76 000 pour son édition compacte.

**Recoupements sur l'export de la réécriture** (carnet E55 ; énoncés lus, preuves non lues).

| Affirmation de l'esquisse | Déclaration lue | Constat |
|---|---|---|
| $\log h_E\le x^{30}$ (§ 14) | `New.Data.log_classNumber_le` | identique |
| aire de chaque réseau CM conjugué fixée, à une unité près en tout premier (§ 7) | `New.CMLattice.chowla_selberg` | conforme : $\exists u$ de norme 1 en tout $p$, et pour tout $\sigma$, aire $\cdot\lvert\sigma u\rvert^2=\pi e^{c_d}\cdot2\pi/\sqrt d$ |
| premiers exceptionnels : inertes, $p\not\equiv\pm1\pmod m$, une puissance impaire $p^h$ avec $p^{h-1}<m$ (§ 12) | `New.Data.IsExceptional` | compatible : $\chi_K(p)=-1$, non $\pm1$ modulo le nombre de relèvements, ordre `o₀` impair et borné ; l'identité des deux formulations n'est pas établie |
| $\Phi_b$ de type Behrend (§ 11) | `New.exists_three_term_free`, seul référent de `Behrend.exists_large_sphere` | la construction de Behrend est sur le chemin |

Les lectures antérieures concordent aussi : constantes $9/b^4$ et $5b^{-4}$ et algorithme glouton du théorème B (E53) ; $c_B$ et (12.6) sont `invGainFactor` et `log_invGainFactor_le`, la perte $2mfb$ en $N$ est `allowedLoss` (E54) ; Stickelberger et nombre de classes pour les classes impaires (E51). Tout le reste de l'esquisse n'est pas recoupé, en particulier l'argument de tour de Rallis, le domaine de Siegel–Weil et la construction des représentations galoisiennes.

**Portée pour les trois trous du récit.**

- *Ш et le défaut.* L'esquisse confirme la lecture E51 et la complète : la partie paire n'a pas de borne uniforme, elle est traitée par des relations de type Taylor–Wiles. Que ces relations soient les « premiers liés » (`IsTiedPrimes`) de E51 est une conjecture de notre part, non vérifiée.
- *Existence des objets.* Rien de plus que E53 : « that they exist is part of the Lean development ».
- *Gains.* Le point 6 donne l'explication que E54 laissait au guide. Elle reste à relire sur l'export.
- *Pont entre les deux preuves.* La remarque de Sawin est le premier texte recensé qui relie le théorème C aux pentes de l'archive d'origine. Elle est à confronter à `correspondance-deux-preuves.md` (ligne « (C) » contre « pente de la cible »), avec sa limite : équivalence dans le modèle rationnel seulement.

**Suites possibles.** Lire la note de Pratt ; confronter la remarque de Sawin à notre table de correspondance ; relire sur l'export le point 6. Le § 10.6 reste valable pour la structure d'ensemble.

### 10.11. La note de Pratt et la remarque de Sawin, contre l'export

**Ce qui a été lu** (19/12/2026). La note de Pratt en entier (5 pages, datée du 4 décembre). Les commentaires de Sawin ne sont pas retrouvés ; ils ne sont connus que par le § 9 de l'esquisse de Rubinstein. Les définitions en jeu sont relues sur `export_short/out_read` (carnet E56).

**Ce que dit la note.** Elle se déclare écrite à la main, d'après l'esquisse de Rubinstein. Elle met la construction en boîte noire : deux espaces $S$ et $T$, un groupe fini $G$, des applications $P_g:S\to T$, une norme $c(y)^*A\,c(y)$ à matrice $A$ rationnelle définie positive. Deux mesures seulement : le covolume carré en chaque automorphisme $\sigma$ de $\mathbb C$, et l'« indice logarithmique », dont elle ne donne pas la définition (« need not concern us at this point »). Son théorème 4.1 réunit A, B et C en un seul énoncé ; ses propositions 5.1 et 5.2 en tirent $mR\le faL^5$ puis $R_{Q,d}(x)\le x^{-1/2+O(\varepsilon)}$.

Sur C, elle dit : « the part where I have the hardest time understanding how I should intuitively think about the conclusion ». Elle en propose deux lectures : on ne peut avoir à la fois un petit covolume en chaque plongement et un petit coût de dénominateurs ; et C dit plus que « $n\ne0$ implique $\lvert n\rvert\ge1$ ». Elle compare l'ensemble aux preuves récentes d'absence de zéros de Siegel (A : taille par Hadamard ; B : non-singularité ; C : intégralité).

**Elle ne contient ni pentes ni sous-réseaux.** La lecture en réseaux est de Sawin, rapportée par Rubinstein. Pour nous, la note n'ajoute rien au § 9 de l'esquisse, sinon un énoncé unique et propre de A, B, C.

**Confrontation à l'export** (énoncés et définitions lus ; preuves non lues, sauf l'en-tête de celle du théorème C).

| Chez Pratt ou Sawin | Déclaration | Constat |
|---|---|---|
| covolume carré en chaque $\sigma$ | `New.TwistedLattice.CovolumeLe` | identique : pour tout $\sigma\in\mathrm{Aut}(\mathbb C)$, $\lvert\det\rvert$ de la matrice de Gram des coordonnées conjuguées, à matrice rationnelle, $\le e^c$ |
| indice logarithmique | `New.TwistedLattice.IndexLe`, `New.PrimePadicIso.Carries` | des exposants $e_\ell\ge0$ avec $\sum e_\ell\log\ell\le\delta$ et, pour tout $\iota$, une matrice $u$ à coefficients $\iota$-entiers, $\lvert\det u\rvert_\iota\ge\ell^{-e_\ell}$, qui envoie la famille dans les vecteurs entiers ; c'est la définition de Rubinstein |
| « one local lattice » (hypothèse de Sawin) | `New.TwistedLattice.integralVectors` | vraie par définition : intersection, sur les torsions permises en $\ell$, des images réciproques des réseaux locaux |
| l'indice est une colongueur | `New.TwistedLattice.indexLe_of_colengthDvd`, `New.ColengthDvd` | un sens seulement dans Lean : colongueur divisant $\ell^j$ entraîne indice $\le$ ; la réciproque (forme de Smith) est de Sawin et Rubinstein |
| un réseau global $\bar T$ sur $\mathcal O_F$ | `New.TwistedLattice` (13 champs) | **absent** : des réseaux locaux par torsion et par $\iota$, où $\iota$ est un isomorphisme de corps de $\mathbb C$ sur une clôture algébrique de $\mathbb Q_\ell$ ; aucun champ ne les fait venir d'un réseau global ; seule compatibilité, `norm_inner_le_one` |
| $mR\le faL^5$ | `New.star_inequality` | identique |

**Où est le contenu du théorème C.** L'inégalité abstraite `covolume_add_index_nonneg` dit, pour une famille $y$ complétée par $n'$ vecteurs auxiliaires $z$ et un choix de torsions $\theta(\iota)$ permises :

$$0\le c+2\delta+n'(b_{\rm court}+b_{\rm dén})+b_{\rm vol},$$

où $b_{\rm vol}$ borne la hauteur du rapport des déterminants $\det(\Theta_1^*\Theta_1)/\det(\Theta_{\theta(\iota)}^*\Theta_{\theta(\iota)})$. C'est la formule du produit, et rien de plus. Son seul référent est le théorème C ; son poids dominé est 36 658, contre 36 279 722 pour C, soit 0,1 %. Tout le reste de C sert à borner $b_{\rm vol}$ : l'en-tête de la preuve de `integral_forms_long` obtient, pour chaque pas $j\le m$, une hauteur $\le D\,(fa\log^4b/m-k\cdot\texttt{directionAmount})$ pour le rapport des déterminants à un pas, et `mainAmount` $=m\,k\cdot$`directionAmount`. Le terme $Dh$ est donc, au signe près, la hauteur du rapport entre déterminant non tordu et déterminants tordus.

**Ce que cela dit du pont avec l'archive** (interprétation de notre part).

- La remarque de Sawin est juste comme *forme* de l'énoncé : C borne par en dessous le covolume de familles presque pleines, à dénominateurs payés en colongueur. Le premier de ses présupposés est une définition de Lean.
- Elle ne décrit pas la *preuve*. La réécriture n'utilise aucune géométrie de réseau au-delà de la formule du produit : la borne vient de la comparaison d'une même chaîne de relèvements sous des torsions différentes, une par place. Il n'y a ni réseau global, ni filtration, ni pente.
- Dans l'archive, la pente de la cible est bornée directement, par le défaut de congruence et Ш ([PMC] B.2, B.15). Les deux preuves partagent le contrôle des dénominateurs par des groupes de Selmer ; elles diffèrent par l'origine du terme principal : pentes de deux réseaux reliés par une application de hauteur bornée d'un côté, rapport de déterminants tordus de l'autre.

**Limites.** Les commentaires de Sawin ne sont pas lus de première main : recherchés le 19 décembre sans succès (cinq recherches web, une page de forum, les sources LaTeX de l'esquisse, qui les citent sans adresse). La réciproque « indice = colongueur » n'est pas cherchée dans l'export. La preuve de `integral_forms_long` est lue ensuite au niveau des énoncés : `travail/banks/archive-et-banks.md`, § 15 (carnet E57). La ligne « théorème 7.14 » de `correspondance-deux-preuves.md` (§ 9), qui dit l'énoncé non relu en détail, n'est pas mise à jour.
