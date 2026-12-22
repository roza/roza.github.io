
*Document de travail. La partie A est une démonstration complète du théorème à partir de seize énoncés certifiés. La partie B, en cours, démontre ces énoncés à partir d'énoncés plus profonds ; chaque section y dit ce qui est démontré, ce qui est lu sur l'export et ce qui reste admis. Textes liés : [synthèse](synthese.html) (récit et modèles), [article](article.html) (méthode), carnet `raccords.md` (lectures de l'export, entrées E1 à E33, E89 à E126).*

## 0. Ce que ce document doit devenir

**But.** Une démonstration, lisible d'un bout à l'autre par un mathématicien, du théorème

> Pour tout caractère de Dirichlet χ de module $N\ge1$ et tout $s$ avec $\operatorname{Re}s>\tfrac12$, si $\chi\ne1$ ou $s\ne1$, alors $L(s,\chi)\ne0$.

à partir d'une liste finie d'**énoncés certifiés** : des énoncés mathématiques dont chacun est apparié à une déclaration de la preuve formelle d'Alpöge, vérifiée par Lean. Le lecteur sait qu'ils sont vrais sans lire le code ; il peut se demander pourquoi.

**Route.** On suit la preuve formelle (tous les caractères, tout point des fenêtres, une famille d'hôtes indexée par les décalages), et l'on compare conceptuellement avec la reconstruction d'Adriazola [Ad], qui traite ζ avec un seul décalage et un maillage (§ 6).

**Critère d'achèvement.** Le document est complet quand :

1. chaque déduction du § 4 est écrite, ou citée de la littérature publiée ;
2. chaque énoncé du § 3 est apparié au niveau « identification », objets compris, et son instance est suivie jusqu'à `allChi` ;
3. aucun renvoi ne pointe vers une source non publiée ;
4. la liste des trous du § 5 est vide.

**Conventions d'état.**

| Marque | Sens |
|----------|------------------------------------------------------------------------------------------|
| ● | fait : déduction rédigée, ou énoncé apparié au niveau « identification » |
| ◐ | partiel : déduction rédigée ailleurs et à intégrer, ou énoncé apparié dans sa forme |
| ○ | à faire |
| ▢ *n* | trou numéroté, décrit au § 5 |

**Deux frontières.** La preuve est un arbre, et l'on peut couper à deux profondeurs.

- **Frontière 1** : le théorème à partir de l'existence des familles d'hôtes et des quatorze interfaces du bilan (énoncés C1 à C16). C'est la partie « squelette » : réduction, comptabilité, équilibre.
- **Frontière 2** : chaque interface de la frontière 1 à partir d'énoncés plus profonds (C17 à C36), par une déduction lisible. C'est la partie « mécanisme ».

En deçà de la frontière 2 se trouve la fabrication, sans version lisible à ce jour.

**État (version 0.20).** Frontière 1 : démontrée en entier (partie A), sous trois réserves de conformité (A.7). Frontière 2 : chaque ligne du bilan a sa section en partie B ; sur les quinze déductions numérotées D9 à D23, onze sont marquées ● et quatre ◐, la plupart modulo des énoncés admis nommés dans leur section ; la pente de la cible reste admise. Sur vingt-sept trous numérotés, six sont comblés. Le tableau B.16 donne le détail, le § 5 la liste des trous.

**État (version 0.46).** Frontière 1 : démontrée en entier (partie A) ; les trois réserves de conformité de A.7 sont levées. Frontière 2 : sur les quinze déductions D9 à D23, treize sont marquées ● et deux ◐ (D20, pour les hauteurs et les covolumes ; D23, non rédigée), toujours modulo des énoncés admis nommés dans leur section ; la pente de la cible est démontrée (B.15). Les vingt-sept trous sont comblés, au sens où chacun est rédigé ou ramené à des énoncés certifiés nommés. Des quatre critères d'achèvement, le quatrième est donc rempli ; le troisième l'est pour les renvois de [Ad], dont le manuscrit long est public depuis le 20/12/2026 ([Ad1]) ; le premier ne l'est pas (D23) ; le deuxième non plus : au § 3, dix-sept énoncés sur quarante-six restent appariés dans leur forme (◐). Le tableau B.16 donne le détail par ligne du bilan.

**Version 0.28.** Trous 3 et 17 comblés : huit sur vingt-sept. Deux des trois réserves de conformité de A.7 sont levées, la troisième est réduite ; la ligne A3 et son exposant sont corrigés d'après l'export.

**Version 0.29.** Les trois réserves de A.7 sont levées. L'énoncé C2 est lu en entier ; la description des caractères gardés en A.1 est corrigée (ils ne sont pas triviaux sur $(\mathbb Z/2)^2$ quand le caractère est impair).

**Version 0.42.** Trous 18 et 23 comblés, trous 19, 21 et 22 réduits : vingt-quatre sur vingt-sept (carnet, E113 à E117). La borne d'indice se démontre par une marche sur les orbites à partir de l'énoncé certifié `RestWalk` (B.1). Le décompte $3C+13$ est refait : onze termes, dont un seul n'est pas petit (B.4). La hauteur de colonne est le poids du relèvement (B.6). Les corrections $F$ et $E$ sont données par des formules explicites, et le terme $v_{D\Gamma}$ du service compense exactement l'accouplement final (B.8). L'hypothèse (M), le passage aux classes et l'intégralité des coefficients du transport sont rédigés d'après le manuscrit long d'Adriazola (B.10), ainsi que le calcul de la série β en hauteur 2 (B.9).

**Version 0.43.** Deux réserves levées, un trou réduit (carnet, E118 à E120). La marche de B.1 est celle de l'export, état pour état (`G0.WalkSharpP`). La linéarité du noyau en l'indicatrice, citée en B.10, est vérifiée dans [Ad1] et retrouvée dans l'export sous la forme de deux énoncés certifiés (`GL3Theta.modelXi`, `GL3Theta.movesCompose`). L'existence du vecteur de poids (B.4) se démontre par un calcul de moyenne en cinq lignes, à partir de la clause de moyenne du théorème I (C23). Du trou 19, il ne reste que le choix des colonnes.

**Version 0.44.** Trous 19 et 21 comblés, trou 22 réduit : vingt-six sur vingt-sept (carnet, E121 à E123). Le choix des colonnes (B.4) est la proposition 5.20 de [Ad1], dont la démonstration, par un ensemble aléatoire, est vérifiée et transcrite. L'égalité laissée ouverte en B.8 est une clause de « bornes basses » du système admissible ; elle ne porte que sur les places inertes où $h_p$ est d'ordre pair, et se ramène à la borne de flot aux orbites du second plongement et à une inégalité entre $F$, $E$ et les termes de flot, refaite à la main. Le théorème de flot est démontré en B.9 dans ce cas (orbite sans sommet, de longueur paire), à partir de la forme duale et de la dualité des programmes linéaires. Le transfert des jets aux positions paires est rédigé en B.11 d'après [Ad1].

**Version 0.45.** Trou 22 comblé : vingt-sept sur vingt-sept (carnet, E124 à E126). Le pont entre l'énoncé local de flot et le noyau de la chaîne est refait, constantes comprises (B.9). Le transfert des jets aux positions impaires, que [Ad1] posait en hypothèse, est démontré par deux calculs de déterminants, d'après l'export (B.11). La dualité entre le réseau de Weyl et celui des bidéterminants est démontrée (B.11). Restent cités, et certifiés : le théorème de la base standard, le développement du noyau en coordonnées de lettres, le changement de cadre aux positions impaires.

**Version 0.46.** Aucun contenu mathématique nouveau. Les tableaux d'état (§ 0, § 3, § 4, B.16) et le bilan de B.8 dataient d'avant les versions 0.30 à 0.45 ; ils sont remis d'accord avec les sections et avec le § 5.

**Version 0.41.** Trou 13 comblé : vingt-deux sur vingt-sept (carnet, E112). L'hypothèse 17.5 de [Ad] se sépare en deux : les clauses que demande aussi l'export (conditions G1 à G4), où elles sont des conséquences de l'existence des représentations galoisiennes avec compatibilité local-global ; et trois clauses propres à son analyse des chaînes de caractères, que l'export ne suit pas.

**Version 0.40.** Trou 12 comblé, trou 13 réduit : vingt et un sur vingt-sept (carnet, E111). Le manuscrit long d'Adriazola, que [Ad] citait sans le donner, est public depuis le 20/12/2026 ; ses énoncés sont lus et retrouvés dans l'export, quatre sur cinq terme pour terme. L'entier $a_0$ de l'hypothèse 17.2 de [Ad] est l'ordre d'un groupe fini.

**Version 0.39.** Trou 25 comblé : vingt sur vingt-sept. La majoration de $\mu_{\max}(M_u)$ est rédigée, avec les constantes de l'export ; elle repose sur le théorème de transférence de Banaszczyk, que l'export démontre (carnet, E110).

**Version 0.38.** Trou 25 réduit à une démonstration (la majoration de $\mu_{\max}(M_u)$). La taille de $X_u$ est redémontrée ; *correction* : la dimension de la cible est une donnée encadrée, et l'export ne certifie de fin que la minoration (carnet, E109).

**Version 0.37.** Trou 25 réduit à deux démonstrations ; aucun trou fermé (dix-neuf sur vingt-sept). Le premier auxiliaire est produit sans hypothèse, et ce n'est pas un énoncé de type Linnik (carnet, E108).

**Version 0.36.** Trou 24 comblé, trou 25 réduit : dix-neuf sur vingt-sept (carnet, E105 à E107). Le champ `nRest` de `HypsAlt` est identifié : c'est le lien `LinkN`, non une relation de norme.

**Version 0.35.** Trous 11, 26 et 27 comblés ; trous 18, 21 et 24 réduits : dix-huit sur vingt-sept (carnet, E102 à E104). La formule du degré de ligne de B.14 est corrigée.

**Version 0.34.** Trou 20 comblé, trou 24 réduit : quinze sur vingt-sept (carnet, E100 et E101).

**Version 0.33.** Trou 9 comblé : quatorze sur vingt-sept. L'assemblage du champ `rRows` de `HypsAlt` est lu (carnet, E99).

**Version 0.32.** Trous 1, 5 et 14 comblés : treize sur vingt-sept (carnet, E98).

**Version 0.31.** Aucun trou numéroté ne change (dix sur vingt-sept). Les deux prémisses du sommet sont décrites d'un niveau de plus : ce que mesure la borne de type Ш et l'architecture de sa preuve (carnet, E96) ; le contenu et les producteurs des douze énoncés ouverts sur les fibrés (E97). Voir A.2, « D'où vient (F) ».

**Version 0.30.** Trous 6 et 7 comblés, trou 9 réduit : dix sur vingt-sept. La borne de covolume (C33) est transcrite avec sa valeur explicite ; le point (Q) de B.15 est certifié sous forme d'inégalité, de sorte que l'inégalité des diviseurs n'a plus de point admis ; les 46 champs du record de fabrication `HypsAlt` sont rattachés à leurs sources (carnet, E93).

## 1. Notations

*À reprendre de la synthèse (prémisses, §§ 1.1 à 1.3, annexe D) et du dictionnaire E30. Liste minimale.*

- $\psi$ primitif d'ordre $o$ ; niveau $K_\psi=\{\chi_0=1,\chi_1,\dots,\chi_{o-1}\}$ ; $G_\psi(y)=G(y)+\frac1{3o+1}\sum_{j=1}^{o-1}\operatorname{Re}g(y,\chi_j)$.
- Échelles : $x$, $0<\varepsilon<\frac1{52}$, $L=x^\varepsilon$, $b=e^{L}$, $a=xb$, $Z=e^{x^{\varepsilon/3}}$, $b'=a/Z$.
- Rangs : $k,m$ pairs, $t$ impair, $N_j=k+j(t+1)$, $r=k+m-1$, $f=2n$.
- Hôte : corps CM $E$ de groupe $(\mathbb Z/2)^2\times H$, type CM Φ, premiers $q$, $d$, premiers de niveau $g_0\ne g_1$, colonnes $T$, ensemble épais $T_2$, décalage $u_0\in H$.
- Chaîne : nœuds $w_j(\rho)$, poids $a_t$, mots $u\in\mathcal W$, réseaux $M_u\subseteq N_u$ (base, source), cible $R^\vee$, applications de périodes $B_u:N_u\to R^\vee$, hauteurs $h_u$, premier auxiliaire $T_u$.
- Bilan : $S$ (somme de premiers), Γ (gain), $\mathcal L$, $E_u$ (corrections finies), $\mathrm{MAIN}$, $\log\Omega=\gamma+\log(\pi/v)-\ell(\chi)$.

▢ 1, *comblé (0.32)* : le dictionnaire entre ces notations et les records de l'export (`HLat`, `DivData`, `MemberForms`, `Member`, `Rows.Data.Word`, `G.Levels`) est dans le carnet, E98, § 3. À retenir : $R$ et les $N_u$ sont les champs `RR` et `Nu u` de `DivData` ; $M_u$ est le réseau `lat 0` de `MemberForms` ; l'espace de $N_u$ s'injecte dans celui de $M_u$ (`nuIn`, d'image `ramSub`) ; un mot est un élément d'un type fini abstrait, qui ne change que les paramètres de Harish-Chandra intermédiaires.

## 2. Plan de la démonstration

1. **Réduction analytique** (D1 à D4). Du théorème à une majoration $G_\psi(x)\le x^{1/2+C\varepsilon}$ sur des fenêtres $[Y,Y^{3/2}]$ arbitrairement éloignées, avec $C$ fixé avant ε.
2. **De la somme de premiers à la chaîne** (D5). Pour une famille d'hôtes, $G_\psi(x)$ est, à des parasites bornés près, une moyenne sur les décalages et les colonnes de l'excès $S-\mathrm{MAIN}$ d'une somme de premiers aux inertes.
3. **Comptabilité** (D6, D7). Sept inégalités sur les pentes de $M_u$, $N_u$, $R^\vee$ donnent $S-\mathrm{MAIN}\le$ somme d'erreurs ; le terme principal se compense.
4. **Équilibre** (D8). Les erreurs sont $x^{O(\varepsilon)}(x/m+m+\sqrt x)$ par terme ; avec $m\asymp\sqrt x$, on obtient l'exposant $\tfrac12$.
5. **Les lignes du bilan, une par une** (partie B). Le tableau donne la section de chaque ligne.

| Ligne | Ce qu'elle dit | Sections | Déductions |
|----------------|-------------------------------------------------------|--------------|---------------|
| A1 | la somme de premiers ne dépasse le gain que d'une perte $O(n_Tmb)$ | B.4, B.5, B.6 | D13 |
| A2 | la pente de la source dépasse celle de la base de Γ | B.1, B.7 | D12, D14 |
| A3 | la pente de la cible n'est pas loin sous la pente moyenne des sources | B.3 | D15, D16 |
| A4, intégralité | l'application de périodes envoie la source agrandie dans la cible | B.8, B.9, B.10, B.11 | D9, D10, D11 |
| A4, pente et hauteurs | pente de la cible plus hauteur ≤ terme archimédien | B.2, B.12, B.15 | D20, D22, D23 |
| A5, H | correction finie ; variation des hauteurs | B.14 | D21 |
| A6, A7 | premier auxiliaire ; réseau de base | B.13 | D17, D18 |

**Où le gain est réalisé.** Les lignes A1 et A2 n'utilisent du gain que sa formule ; il n'est réalisé que dans la clause d'intégralité de A4 (B.7, B.8).

**Six compensations exactes.** La preuve tient par des termes qui se détruisent sans erreur : les hauteurs $h_u$ entre A3 et A4 (D6) ; le niveau $mA\log(g_0g_1)$ entre A5 et A6 (D6, B.14) ; le terme principal avec les sommes centrées (D7) ; le terme principal du seuil de Hecke contre ce que la somme de premiers laisse aux sommets pairs (B.6) ; les termes $k\,w_j\log\Omega$ entre la pente de la cible et les hauteurs des relèvements (B.12) ; la correction $\mathcal L$ entre A2 et A4 (B.15).

## 3. Énoncés certifiés

*Chaque ligne : l'énoncé en une phrase ; la déclaration de l'export ; l'état de l'appariement ; l'entrée du carnet. Les énoncés complets seront écrits ici en langage mathématique, avec leurs hypothèses.*

### Frontière 1

| N° | Énoncé | Déclaration | État | Carnet |
|-------|---------------------------------------|--------------------------------|--------|--------------|
| C1 | Pour chaque ψ, il existe $e_D,e_L$ et $\varepsilon_1>0$ tels que, pour tout $\varepsilon<\varepsilon_1$, il existe une famille d'hôtes sur des fenêtres $[Y,Y^{3/2}]$ arbitrairement éloignées, qui échantillonne le niveau de ψ | `supplyChi`, `HostExW`, `GChi`, `TopG`, `FamilyClassConnected`, `ChebyshevInequalityAtWindowScale` | ● | E31, E89 ; fenêtres |
| C2 | Échantillonnage : profil 4 : 3 à $x^{-1+\varepsilon}$ près ; parasites bornés un par un ; $\lvert L'/L(1,\chi)\rvert\le C\log x$ | `EAtH` (`shares`, `bdG`, `bdL`, `kept`, `ps`), `charsA`, `sigA_le`, `gmA_eq`, `TwistForm`, `PairGood` | ● | E4, E31, E91 |
| C3 | Les trois caractères $\chi_{-q}$, $\chi_{-d}$, $\chi_{-q}\chi_{-d}$ tordus ont des sommes centrées $\le y^{1/2+\varepsilon}$ sur la fenêtre | `ChQD_at`, `QH.pair_share`, `QH.bad_share` | ● | E30 |
| C4 | Aux hauteurs $y\ge\frac13e^{x^{\varepsilon/3}}$, toute somme centrée d'un caractère de $E$ est $\le y\,e^{-cx^{\varepsilon/8}}$ | `ChThin_at` | ● | E30 |
| C5 | Colonnes : $\frac12x^{-\varepsilon/8}n\le\lvert T\rvert\le2x^{-\varepsilon/8}n$ | `ChTT_at` | ● | E30 |
| C6 | Nœuds : $b\le w_j\le b+\eta_{\rm sz}+1$ aux places épaisses, $w_j\le2b'$ ailleurs sur Φ | `Nodes_at` | ● | E30 |
| C7 | Fenêtre des paramètres : $x^{1/2-\varepsilon}\le m\le x^{1/2+\varepsilon/2}$, $xm\le k\le n^2x^{1/2-\varepsilon}$, $\lvert a_t/b-x\rvert\le1$, $\lvert T_2\rvert\ge nx^{-\varepsilon}$, … | `Win_at` | ● | E30 |
| C8 | Un membre de la famille pour chaque décalage $u_0\in H$, de mêmes poids | `TiePts` (dans `ChainTied`) | ● | E31 |
| C9 | (A1) $S\le\Gamma+C\lvert T\rvert\,m\,b\,x^{e_L\varepsilon}$ | `LossFS`, `Loss_at` | ◐ | E17, E31 |
| C10 | (A2) $\mu(M_u)+\Gamma+\mathcal L-E_u-\mathrm{LoU}_u\le\mu(N_u)$ ; majoration de $\mu_{\max}(N_u)$ | `SlopesNF`, `SlopesN_at` | ◐ | E17, E31 |
| C11 | (A3) $s-\log\lvert\mathcal W\rvert-\frac{4U\log(1+H/U)+(\eta+4\sqrt e)H}{1-\delta}\le\mu(R^\vee)$ | `FrameF`, `Frame_at` | ● | E19, E26 |
| C12 | (A4, A5, H) Lien de division : intégralité et hauteur de $B_u$ ; $\mu(R^\vee)+h_u-\mathcal L\le\mathrm{MAIN}$-côté archimédien $+$ erreurs ; $\lvert E_{uj}-A\log(g_0g_1)\rvert\le CB_0$ ; variation de $h_u+A\log T_u$ ; identité de Bessel | `LinkDIV`, `LinkDIV_at` (neuf clauses) | ◐ | E27 |
| C13 | (A6) $\sum_j\overline{\log(w_jv/\pi)}+m\log(g_0g_1)-C(L_a+m^2L_a/k)\le\log T_u\le CmL$ | `CountF`, `Count_at` | ● | E27 |
| C14 | (A7) $-C\lvert T\rvert aL_a(1+m/k)\le\mu(M_u)$, $\mu_{\max}(M_u)\le C\lvert T\rvert aL_a$ | `SlopesMF`, `SlopesM_at` | ● | E27 |
| C15 | Il existe une fonction $\ell$ sur les caractères de $\mathcal G$ avec $\ell(\theta)=(L'/L)(1,\chi_\theta)$ pour $\theta\ne1$ ; C3 et C4 se transportent aux sommes de la chaîne. Rangs $>0$, $\mu\le\mu_{\max}$, $\mu_{\min}(R^\vee)=-\mu_{\max}(R)$. Défaut de rang $0\le\delta'\le\exp(-x^{\varepsilon/(7J)})$ | `CharF` (`Char_at`), `LatF` (`Lat_at`), `LinkIRR` | ● | squelette 0.2 |
| C16 | Propriétés analytiques de la transformée de $G_\psi$ : croissance, prolongement, pôles et résidus | `PoleData`, `Level.FormBAt` | ◐ | fenêtres, séance 3 |

▢ 3, *comblé (0.28)* : l'énoncé exact de C1 et la décharge de `VWin` et de `TopG` sont en A.2, d'après E89.

### Frontière 2

| N° | Énoncé | Déclaration | État | Carnet |
|-------|--------------------------------------|--------------------------------|----------|-------------|
| C17 | Intégralité du noyau thêta renormalisé : $\Theta(\text{unité}\cdot\log)=U\cdot\exp(-\sum\beta)$, $U$ entière | `normalisedFamily_standardBases_integrality` | ● | E23 |
| C18 | Propriétés de β : coefficients dans $W[1/p]$, équivariance sous le tore, bidegrés, cobords entiers | `B1`–`B4`, `BeStd` | ◐ | E23 |
| C19 | Gain tronqué : jets $\ge g_A$ ; avec arête, $\ge g_B$ | `KerGaussA.kvalGe_gainA`, `VolumeRatio₂`, `G7.kernel_a_one_generic` ; non `ThmAGauss` | ● (B.9, E33) | E23 |
| C20 | Admissibilité du système local de la chaîne réelle (treize conditions, dont le passage des jets aux réseaux) | `FormalGroupSystem.admitted`, `admissible_at_each_site`, `inert_theta_admissibility_of_complex_multiplication` | ◐ ; `adm5`, `adm6` et `adm7` lus, les deux premiers en B.10, le troisième en B.11 | E25, E26, E116, E125 |
| C21 | Transport d'un opérateur de Hecke à travers un relèvement, à des unités près | `KernelCommutationUpToUnits` | ● (B.10) | E25 |
| C22 | Composition : $v(K_m\cdots K_1F)\ge\sum_j(\dots)-\sum_jd_j$ sur le sous-réseau $D_B$ | `LowTermBound`, `UAt` | ● (B.8) | E25 |
| C23 | Rang $p$-adique le long des arêtes de Hecke, proportion $1-\kappa$ | `LPprime`, `OrbitLatticeBounds` | ◐ | E5 bis, E10 |
| C24 | Borne d'indice : $p^{\tau+\beta S}M\subseteq P+\operatorname{span}C_\beta$, $\lvert C_\beta\rvert\le d\,m^{\beta+1}e_{\beta+1}(\kappa)$ ; longueur $\le e(d\tau+2S\sigma d)$ | `SelectionLemmas.Conclusion1`, `LemmaVVolumeGeneral` | ● (B.1) | E24 |
| C25 | Passage de la divisibilité locale au réseau global du dernier étage | `TwU.CmpLite` | ◐ | E26 |
| C26 | Pente moyenne pour une famille d'applications | `Formalism.HN.TheoremF` | ● (B.3) | E26 |
| C27 | Théorème S : trois bornes de Gram des périodes de Bessel | `LinkS_at`, `InputSG` | ● | E26 |
| C28 | $B_u=a\cdot$(accouplement de Bessel), $a\ne0$ ; colonnes complètes et restriction par isométries | `BesselId`, `MatReal_at` | ● | E27 |
| C29 | Rapport des masses de réseaux hermitiens unimodulaires, pour tout corps CM non ramifié sur son sous-corps réel | `SiegelMassRatioCM`, `massRatio_all_unramified_cmFields` | ● | E27 |
| C30 | Formule de Chowla–Selberg pour le degré d'une droite CM | `CM.DegSt`, `lamDegSt_logOm₂` | ◐ | synthèse § 5.5 |
| C31 | Borne de réseau par déterminant à partir de fonctionnelles CM numériquement bonnes | `qat_of_kill_detect`, `kerCore_holds`, `numGood_of_famQ` | ◐ | E6 |
| C32 | Pente de la cible : $\mu(R^\vee)\le\mathrm{meanLog}\,\kappa+\sum l_3+\dots+\sum_jE_2(j)$, où $E_2$ porte les indices tordus | `IndefSide.boundsMu` | ◐ (B.12) ; démontrée en B.15 | E29 |
| C33 | Bornes de covolume par module : $c(X_{W_j},M_j)/D\le(k+2j-1-m)\sum_\rho w_j(\rho)\log\Omega+C\,B_0\log\log x$ | `L3`, `CovolumeBoundOfX`, `topCovolSlim2_use_alt_alt` | ◐ | E21, E94 |
| C34 | Indice local $\le$ défaut $+$ rang $\times$ (valuations) | `DefFam.jw_le` | ◐ | E29 |
| C35 | Défaut aux deux premiers de niveau : $\eta_{j,l}\le\log l\cdot d_j^0(Cx^C\eta_{\rm sz}+2/l^2+V_l/\log l+v_l(h_E))$ ; table des autres premiers ; défaut total | `GeneratorPrimeEtaBound`, `AdmT`, `etaSum_le`, `DIVinN_at` | ● | E28 |
| C36 | Longueurs de Ш finies et $\sum_\ell\log\ell\sum_{e<t}\operatorname{len}\le\sqrt b$, où $\operatorname{len}=\operatorname{long}_{\mathbb Z_\ell}\text{Ш}^1_S(G_{E,S},\mathbb Q_\ell/\mathbb Z_\ell(-e))$, $S$ les places au-dessus de $\ell$ | `VWin`, `VVle`, `shaLen` | ● | E7, E28, E96 |
| C37 | (H) : le noyau à l'échelle $\varpi$ est de classe A relativement à $h_u$ ; calcul de β en hauteur 2 | `FGS.Pf.ea_RestSU`, `ea_InClassA`, `RestGc` | ● | B.9, E33 |
| C38 | Un relèvement, sans et avec opérateur de Hecke | `FGS.MassRatio₂`, `PointsLemma`, `Pf.FormB` | ● | B.9 |
| C39 | Des jets aux réseaux, pour toute série ; le réseau de Weyl est dans le module des coefficients en cadre partagé | `Ent.pending_tuple_admissible`, `WeylLatticeInDetCoeffSpan`, `DualBases` | ● | B.11 |
| C40 | Terme de flot sur les colonnes hautes ; c'est la correction $\mathcal L$ | `ThmAGauss`, `Loc.Cor2`, `FOrb`, `FInert` | ◐ ; `Cor2` lu en entier, démontré pour une orbite sans sommet de longueur paire (B.9) | B.9, E33, E123, E124 |
| C41 | Inégalité par premier servi ; comparaison β par orbite | `AuxBlock8.Conclusion1`, `Pf.St.star_fam` | ● | B.5, B.6 |
| C42 | Pertes aux premiers : quatre classes, hypothèses de rareté, borne $(3C+13)n_Tmb$ | `DeficitSplitLemmas.loss_bound`, `PrimeClassLossHypotheses`, `LossBoundsEventually` | ● | B.4 |
| C43 | Six énoncés par mot sur la source agrandie (identité de pente, indice, arrondis, premier auxiliaire) | `Lnk.Places_at` (`HypLow`, `HypLow2`, `HypHigh`) | ◐ | B.7 |
| C44 | Divisibilité finale des périodes ; service ; accouplement final | `LocalQuadraticParts.adm2`, `Adm2InU.famU`, `ServF` | ◐ | B.8 |
| C45 | Registre par mot et inégalité de division | `DIV.RecNums`, `RecNums.divIneq`, `HtNums`, `DivClausesR` | ◐ | B.12 |
| C46 | Correction finie par étage ; variation des hauteurs | `LocalQuadraticParts.adm11`, `Eval`, `DIV.Compl3` | ● | B.14 |

▢ 5, *comblé (0.32)* : `ArchimedeanSignatureMatching` est lu en entier (carnet, E98, § 2). Malgré son nom, il dit que chaque relèvement est donné par son noyau, somme sur les classes pondérée par les inverses des stabilisateurs, à une unité près, et qu'au dernier étage ce noyau commute aux opérateurs de Hecke.
▢ 6, *comblé (0.30)* : pour C32 et C34, `Tl`, `cutZ`, `etaW` et `jw` sont dépliés ; la forme `HT` est une donnée du record (B.15, E95).
▢ 7, *comblé (0.30)* : C33 est transcrit avec sa valeur explicite (B.12, B.15, E94).

## 4. Déductions

*Chaque déduction : ce qu'elle établit, à partir de quoi, où elle est déjà écrite. « À intégrer » signifie qu'un texte existe et doit être recopié ici, vérifié contre l'énoncé de Lean.*

### Réduction analytique

| N° | Déduction | À partir de | État | Où |
|------|-------------------------------------------|----------|----------|------------------------------|
| D1 | Passage d'un caractère à son primitif, sous la garde $\chi\ne1$ ou $s\ne1$ | — | ● partie A | synthèse § 1.1 ; fenêtres, séance 1 |
| D2 | $G_\psi$ est à coefficients positifs ; ses pôles ont des résidus de même signe | — | ● partie A | synthèse §§ 1.2, 1.3 |
| D3 | Critère de Landau en fenêtres | C16 | ● partie A | synthèse § 1.5 ; séance 3 ; [Ad, théorème 2.4] |
| D4 | Du choix de ε à la non-annulation | C1, D3 | ● partie A | synthèse § 6.4 ; `preuve-conditionnelle.md` |

### De la somme de premiers à la chaîne

| N° | Déduction | À partir de | État | Où |
|-------|------------------------------------------|-----------------|----------|------------------------|
| D5a | $S-\mathrm{MAIN}$ est une combinaison de sommes centrées, par orthogonalité des caractères de l'hôte | C7, faits de ramification | ● partie A | E4 (`ch_balance`, `askExp`) ; [Ad, propositions 4.1, 5.2] pour ζ |
| D5b | Places épaisses et minces : seules les premières voient les fluctuations | C4, C6 | ● partie A | synthèse § 3.4 (cas de ζ) |
| D5c | Somme sur les décalages et les colonnes : $\frac{\delta_2}2(G_*-4X)\le\dots$ ; les caractères gardés ont les poids de $G_\psi$ | C2, C5, C8 | ● partie A | synthèse § 6.4 ; séance 2 (`core_gm`, `gmA_eq`, `sigA_le`) |


### Comptabilité et équilibre

| N° | Déduction | À partir de | État | Où |
|------|------------------------------------------------|----------|----------|-------------------------|
| D6 | Les sept inégalités donnent $S\le\mathrm{MAIN}+e_1+\dots+Ae_6+e_7$ | C9 à C14 | ● partie A | synthèse § 6.2 ; E17, E19 ; [Ad, proposition 3.1] |
| D7 | Compensation : Stirling, Chowla–Selberg et termes Γ redonnent $\mathrm{MAIN}$ | C12, C13 | ● partie A | synthèse atelier 5, § 5.5 |
| D8 | Le crochet d'erreur vaut $x^{O(\varepsilon)}(x/m+xm/k+m+k/n^2)$ par terme ; conclusion $G_\psi(x)\le x^{1/2+(e_D+e_L+7)\varepsilon}$ | C7, D5c, D6 | ● partie A | synthèse §§ 6.2, 6.4 ; séance 2 |

**La frontière 1 est rédigée en entier dans la partie A.**

### Les interfaces, une par une

| N° | Déduction | Établit | À partir de | État | Où |
|-------|---------------------|-----------|----------------|-------------------------|--------------------|
| D9 | Gain tronqué : factorielles, coût par facteur, comptage par colonnes | C19 | C17, C18 | ● $g_A$, $g_B$ démontrés sous (H) ; (H) et les deux bornes certifiées sous ces formes (`ea_RestSU`, `VolumeRatio₂`, `RestBU`) (B.9) | [Ad, théorème 9.1] ; synthèse § 3.5. |
| D10 | Relation de Hecke : comptage de sous-réseaux, théorème binomial de Gauss | C21 | conditions de C20 | ● partie B (B.10) ; la forme (M) du noyau est rédigée d'après [Ad1] et l'estimation des coefficients est démontrée (0.42, 0.43) ; reste cité le fait classique que $\Theta(\Lambda)$ est une droite | [Ad, proposition 11.5] |
| D11 | Composition le long de la chaîne | C22 | C19, C20, C21 | ● partie B (B.8) | [Ad, lemmes 10.2, 10.4, théorème 10.5] ; synthèse § 4.3 |
| D12 | Borne d'indice par filtration | C24 | C23 | ● partie B | [Ad, proposition 12.4] ; la version fine est démontrée (B.1) |
| D13 | Comparaison terme à terme de la somme de premiers et du gain ; premiers d'ordre petit | C9 | C22, C6 | ● partie B (B.4 à B.6) : décompte final refait, hypothèses de rareté établies (0.42 à 0.44) ; modulo la clause de moyenne du théorème I (C23), les inégalités numériques de `NumMean`, la borne du premier genre et les faits certifiés nommés en B.5 et B.6 | [Ad, proposition 12.1, lemme 12.2] ; synthèse § 4.3 |
| D14 | Pente de la source agrandie, arrondi compris | C10 | C22, C24, C25 | ● partie B (B.7), modulo (N1)–(N6) | [Ad, théorème 12.5] ; synthèse § 5.4 |
| D15 | Pente moyenne : comptage des directions manquées | C26 | — | ● partie B | [Ad, lemmes 13.2, 13.3, théorème 13.4] ; le reste démontré est plus fin que celui de Lean |
| D16 | Des colonnes complètes aux colonnes retenues | C11 | C26, C27, C28 | ● partie B | [Ad, lemme 14.4, corollaire 14.6] |
| D17 | Premier auxiliaire, tailles de la source et de la cible, rapport des masses | C13 | C29 | ● rédigé (B.13), modulo (V) et (S) | [Ad, proposition 15.4] |
| D18 | Pente du réseau de base | C14 | C13 | ● partie B (B.13), modulo (M1), (M2) et la borne de $\mu_{\rm std}$ | [Ad, proposition 15.6] |
| D19 | Étape des pages : borne de réseau par déterminant | partie de C12 | C30, C31 | ● | synthèse § 5.5 (lemme de séparation, proposition) |
| D20 | Hauteur de $B_u$ et pente de la cible | C12 | C30, C32, C33 | ◐ comptabilité rédigée (B.12) ; pente de la cible démontrée (B.15, 0.33) ; covolumes des modules (C33) et bornes de hauteur admis | [Ad, théorème 15.2], sous son hypothèse 15.1 |
| D21 | Correction finie par étage | partie de C12 | définitions | ● partie B (B.14) pour A5, tailles citées ; ligne H certifiée sans hypothèse (`rbCompl3`), preuve non lue | [Ad, § 16] |
| D22 | Discriminant d'un réseau projeté et module de congruences | C34 | — | ● partie B | [Ad, lemmes 17.12 à 17.15] ; synthèse § 7 (a) |
| D23 | Du défaut local au défaut total par étage, dans le budget | partie de C12 | C35, C36 | ◐ non rédigée | [Ad, théorème 17.10, corollaire 17.19] |

▢ 9, *comblé (0.33)* : pour D20, la comptabilité est rédigée (B.12) et la pente de la cible est démontrée en B.15, sans point admis ; la preuve des covolumes (C33) est la fabrication, hors du périmètre.

Déductions de la partie B qui n'ont pas de numéro ci-dessus : l'inégalité par premier servi et la comparaison β (B.5, B.6), le théorème de flot dans le cas utilisé et le pont vers le noyau de la chaîne (B.9), le passage des jets aux réseaux et la dualité (B.11), l'inégalité des diviseurs (B.15).

# Partie A. Démonstration à partir de la frontière 1

*Cette partie est rédigée en entier. Elle démontre le théorème à partir des énoncés C1 à C16, repris ci-dessous en clair sous les noms (F), (E), (P), (B), (An).*

## A.1 Le cadre à une échelle

On fixe un caractère primitif ψ d'ordre $o$, son niveau $K_\psi=\{\chi_0=1,\dots,\chi_{o-1}\}$ ($\chi_j$ est le primitif qui induit $\psi^j$), et
$$G_\psi(y)=G(y)+\frac1{3o+1}\sum_{j=1}^{o-1}\operatorname{Re}g(y,\chi_j),$$
où, pour un caractère primitif χ, $S(y,\chi)=\sum_{n\le y}\Lambda(n)\chi(n)(y/n-1)$, $g(y,\chi)=S(y,\chi)+y\,\frac{L'}{L}(1,\chi)$ si $\chi\ne1$, et $G(y)=S(y,1)-y\log y+(1+\gamma)y$. On note $G_\chi$ la fonction $g(\cdot,\chi)$ ou $G$ selon le cas, et $\ell(\chi)=\frac{L'}{L}(1,\chi)$.

Une **échelle** est un couple $(x,\varepsilon)$ avec $x>1$, $0<\varepsilon<\frac1{52}$. On pose $L=x^\varepsilon$, $b=e^{L}$, $a_0=xb$, $Z=e^{x^{\varepsilon/3}}$, $b'=a_0/Z$.

Un **hôte** à cette échelle est la donnée suivante.

- Un groupe abélien fini $H$ d'ordre $n$, un sous-groupe $A_0\subseteq H$ d'indice $o$, et $\mathcal G=(\mathbb Z/2)^2\times H$. On note $\Phi=\{(0,j,h)\}$, sous-groupe d'indice 2 ; $f=|\Phi|=2n$.
- Un corps abélien $E$ de groupe de Galois $\mathcal G$, CM, dont Φ est le sous-groupe fixant $\sqrt{-d}$, pour deux premiers $q\equiv3\ (8)$, $d\equiv7\ (16)$. À tout caractère θ de $\mathcal G$ est attaché le caractère de Dirichlet primitif $\chi_\theta$ qui lui correspond par la théorie du corps de classes. On note $\theta_C$ le caractère non trivial de $\mathcal G/\Phi$ : $\chi_{\theta_C}=\chi_{-d}$.
- Des entiers pairs $k,m$, un entier impair $t$, un ensemble de colonnes $T\subseteq H$ de cardinal $n_T$, un ensemble épais $T_2\subseteq H$ de cardinal $n_2$, et $\delta_2=n_2/n$.
- L'ensemble épais est contenu dans $A_0$. Pour chaque décalage $u_0\in A_0$ : des nœuds $w_j^{u_0}(\rho)>0$, $1\le j\le m$, $\rho\in\Phi$ ; et des poids $a_t>0$, $t\in T$, **indépendants de $u_0$**. Une place $\rho\in\Phi$ est *épaisse pour $u_0$* si $\rho=(0,1,s+u_0)$ avec $s\in T_2$.
- On note $\widehat{\mathcal G}_{A_0}$ l'ensemble des caractères de $\mathcal G$ triviaux sur $\{0\}\times A_0$ ; il a $4o$ éléments. Parmi eux, les **gardés** sont $\theta_0=1,\theta_1,\dots,\theta_{o-1}$, avec $\chi_{\theta_j}=\chi_j$ ; ils valent 1 en $(1,0,0)$ et, pour $j\ge1$, ne sont pas triviaux sur $H$. Les $3o$ autres sont les **parasites** : leurs caractères sont les $\chi_j\chi_{-q}$, $\chi_j\chi_{-d}$, $\chi_j\chi_{-q}\chi_{-d}$. (Un gardé n'est pas toujours trivial sur $(\mathbb Z/2)^2$ : $\theta_j(0,1,0)=\chi_j(-1)$. La démonstration n'utilise que $\theta_j(1,0,0)=1$.)

Pour $t\in H$, on note $p_t$ la bijection du complémentaire de Φ sur Φ, $p_t(1,j,h)=(0,j+1,h+t)$.

## A.2 Ce que l'on admet

Chacun des énoncés suivants est certifié (§ 3). On les écrit sous la forme où ils servent.

**(F) Familles.** Il existe des réels $e_D,e_L$ et $\varepsilon_1>0$ tels que, pour tout $0<\varepsilon<\varepsilon_1$, il existe un ensemble non borné $\mathrm{Win}\subseteq\mathbb R$ et un seuil $x_0$ avec :

- (F1) pour tout $y$, il existe $Y\ge y$ tel que $[Y,Y^{3/2}]\subseteq\mathrm{Win}$ ;
- (F2) pour tout $x\ge x_0$ dans $\mathrm{Win}$, il existe un hôte à l'échelle $(x,\varepsilon)$ qui vérifie (E), (P) et, pour **chaque** décalage $u_0\in A_0$, (B), avec des constantes $K$, $c_{HH}$, $e_K$, $C_L$ indépendantes de $x$ et de $u_0$. (La preuve formelle fournit (B) pour tout $u_0\in H$ ; seuls ceux de $A_0$ servent.)

Les exposants $e_D,e_L$ ne dépendent pas de ε ; l'ensemble, le seuil et les constantes implicites de (E), (P), (B) peuvent en dépendre. *(C1, C8.)*

*Forme exacte dans l'export (carnet, E89).* (F) est l'énoncé `ChebyshevInequalityAtWindowScale` au niveau `Level.cyc ψ`, pour $\lambda=\frac32$ :
$$\exists e_D\,e_L\,\varepsilon_1>0\ \ \forall\,0<\varepsilon<\varepsilon_1\ \ \exists F\ \Big[\texttt{EFamC}(F)\ \wedge\ \texttt{Windows}(F,\tfrac32)\ \wedge\ \exists K\,c_{HH}\,e_K\,C_L\,x_0\ \ \forall x\ge x_0,\ x\in F.\mathrm{Win}\Rightarrow\texttt{ChainTied}\ F\ e_D\ e_L\ K\ c_{HH}\ e_K\ C_L\ x\Big].$$
`Windows` est (F1). `EFamC` donne (E1), (E2) en tout indice de la famille au-delà d'un seuil, avec la constante 4. `ChainTied` donne, à l'échelle $x$, un membre de la famille par décalage $u_0\in H$ (mêmes $m,f,q,d$, mêmes poids, arithmétique d'hôte partagée), le record de comptabilité et ses constantes, puis (B) (`SizeData₂`), (T) (`ErrWindows`, `BNBounds`), (P) (`RestSize`, `CostWindows`, `GrowthInequalitySizes`) et (E3), (E4) (`ThinScales`, `ValuesAtX`). Le record et ses constantes sont choisis après $x$ : ses exposants $e_{\rm Div}\le e_D$, $e_{\rm Loss}\le e_L$, $c'\le c_{HH}$ dépendent de l'échelle, seules leurs bornes sont uniformes. Comme $x\ge1$, les lignes A1 et A4 s'écrivent avec $e_L$ et $e_D$ ; pour A3′ il faut garder $c'$. La constante $C_L$ borne $|\ell|/\log x$ pour les trois caractères $\chi_{-q}$, $\chi_{-d}$, $\chi_{-q}\chi_{-d}$ ; elle fait double emploi avec (E2).

*D'où vient (F).* Par `TopG` appliqué à la requête `GChi ψ`, dont les deux prémisses sont la fourniture des hôtes `HostExW (3/2)`, tirée par `supplyChi` de la borne de type Ш `VWinAt ψ 401` (valable sur des fenêtres $[Y,Y^2]$), et le transfert de cette borne aux membres de la famille (`hypV_of_cls`). Dans la preuve formelle, `VWin` est `vwin_of_row` appliqué à `galoisLocalGlobalStrong_recParameter`, et `TopG` est `forall_goal_of_shape_of_hyps` appliqué à `shape_closed_link_n_of_green` et à un témoin de `HypsAlt`, fourni par `nonempty_hyps_definite_side_of_closed_bound` : c'est la fabrication. Ses deux branches sont décrites dans le carnet. Pour `VWin` (E96) : la borne est partagée entre $\ell=2$, la partie moins (borne polynomiale) et la partie plus, celle-ci décomposée par caractères de Dirichlet et réduite à six comptes (Kato, automorphie en rang 4, déformations pour $U(3)$, annulation, Ferrero–Washington pour les premiers exceptionnels) ; le recouvrement de tous les triplets $(\ell,e,\psi)$ par ces cas est un théorème de l'export (`HV.cases`, E100) ; son seul paramètre est la ligne galoisienne `RowT`, déchargée au sommet par `galoisLocalGlobalStrong_recParameter`. Pour `HypsAlt` (E93, E97) : 46 champs rattachés à leurs sources ; douze « énoncés ouverts » sur les fibrés, qui ne dépendent que des énoncés publiés et de `RecTExists` ; le covolume, les intégrales thêta et le lien `LinkN` n'entrent que par deux champs. Le second, `nRest`, est `LinkN` le long de la classe : la borne du défaut total par Ш, $\texttt{etaSum}(j)\le d_{Z_0}(j)\big(C(f\,m\,b\,L^2+\log^2x\cdot N_c)+\sum_l\texttt{vvTerm}(l)\big)$ ; `final_alt_alt` le tire de la borne aux premiers 2 et 3 (`at23_family_alt`), sous le paquet `Hypotheses₂` de sept énoncés publiés, qui est un champ du record des énoncés publiés et se trouve donc sur le chemin (carnet, E105 ; les versions précédentes l'appelaient à tort « relation de norme »). Le champ `rRows` réunit en chaque point neuf bornes (carnet, E99) : covolume, pente maximale de la cible $\mu_{\max}(R)\le x^{C_H}b-\operatorname{meanLog}\kappa$ (c'est à cela que servent les intégrales thêta), indices tordus, minoration des $\lambda$, et les lignes du côté défini.

**(E) Échantillonnage.** Avec $X=x^{1/2+\varepsilon}$ :

- (E1) pour $1\le j<o$ : $\big|\sum_{t\in T}\theta_j(0,0,t)-\frac{n_T}{3o+1}\big|\le4o\,x^{-1+\varepsilon}n_T$, et $|\ell(\chi_j)|\le K_o$ pour une constante $K_o$ ne dépendant que de ψ ;
- (E2) pour tout parasite θ : $|G_{\chi_\theta}(x)|\le X$ et $|\ell(\chi_\theta)|\le4\log x$ ;
- (E3) les faits de ramification : hors d'un ensemble fini $\Sigma$ de premiers contenant 2 et $q$ et ne contenant pas $d$, $E$ est non ramifié en tout $p\ne d$ ; pour $p\in\Sigma$, l'inertie et le Frobenius sont dans Φ ; en $d$, l'inertie est d'ordre 2 et n'est pas contenue dans Φ ;
- (E4) pour tout caractère θ de $\mathcal G$ et tout $y\ge Z/3$, $|G_{\chi_\theta}(y)|\le y\,e^{-c\,x^{\varepsilon/8}}$.

*(C2, C3, C4. (E1) est la forme de Fourier du profil 4 : 3 : si les colonnes tombent dans la classe neutre de $H/A_0$ avec la fréquence $\frac4{3o+1}$ et dans chaque autre avec la fréquence $\frac3{3o+1}$, la somme d'un caractère non trivial de $H/A_0$ sur $T$ vaut $\frac{4-3}{3o+1}n_T$. (E2) vient du choix de la paire $(q,d)$ ; (E4) de la région sans zéro classique. Dans la preuve formelle : `CharsA`, `EAtH`, `HostFactsS`, `ValuesAtX`, `ThinScales`.)*

**(P) Paramètres.**

- (P1) $x^{1/2-\varepsilon}\le m\le x^{1/2+\varepsilon/2}$, $xm\le k\le n^2x^{1/2-\varepsilon}$ ;
- (P2) $\frac12x^{-\varepsilon/8}n\le n_T$, $\delta_2\ge x^{-\varepsilon}$ ;
- (P3) $|a_t/b-x|\le1$ et $a_t\le2a_0$ pour tout $t\in T$ ;
- (P4) pour tout $u_0$, tout $j$ et tout $\rho\in\Phi$ : $w_j^{u_0}(\rho)\ge1$ ; $b\le w_j^{u_0}(\rho)\le b+\eta+1$ si ρ est épaisse pour $u_0$ ; $w_j^{u_0}(\rho)\le2b'$ sinon ; avec $6f(x+1)(\eta+1)\le b/x$ ;
- (P5) $2f(x+1)e^{-c\,x^{\varepsilon/8}}\le1/x$.

*(C5, C6, C7.)*

**(B) Bilan.** Pour un décalage $u_0\in A_0$ fixé, on écrit $w_j$ pour $w_j^{u_0}$. Il existe un ensemble fini non vide de mots $\mathcal W$ et, pour chaque $u\in\mathcal W$, des réels $\mu(M_u)$, $\mu_{\max}(M_u)$, $\mu(N_u)$, $\mu_{\max}(N_u)$, $h_u$, $E_u$, $T_u>0$ et un rang $d_u>0$ ; des réels Γ, $\mathcal L$, $\mu_R$, $\mu_{\min}$, $I$, $Z_0$ ; un exposant $0\le c'\le c_{HH}$ ; des paramètres $0\le\delta\le\frac12$, $\eta_F,e_F\ge0$ ; des quantités $B_0,N_c,L_a,X''\ge0$ ; et des constantes $c\in[0,K]$ (une par ligne, toutes notées $c$), telles que les inégalités suivantes valent. On note $S=\sum_{t\in T}\sum_{j\le m}S_t(a_t,w_j)$ (défini en D5a), $A=\sum_ta_t$, $g=\log(g_0g_1)$, $\varphi(y)=y\log y-y$, $\log\Omega=\gamma+\log(\pi/v)-\ell(\chi_{-d})$, $Q_w=\sum_{j\le m}\frac1f\sum_{\rho\in\Phi}\log\frac{w_j(\rho)v}\pi$, $\langle y\rangle=\sum_ud_uy_u/\sum_ud_u$, $s=\langle\mu(N)-h\rangle$ et $u_F=\max_u(\mu_{\max}(N_u)-h_u)-s\ge0$.

| | Inégalité |
|-------|---------------------------------------------------------------------------------------------|
| A1 | $S\le\Gamma+P_1$ et $I\le P_1$, où $P_1=c\,n_Tmb\,x^{e_L\varepsilon}$ |
| A2 | $\mu(M_u)+\Gamma+\mathcal L-E_u-\ell_u\le\mu(N_u)$, où $\ell_u=c\,I+c\,n_Tm\big(\frac{a_0}k+b'\big)\log T_u+c\,X''+1$ |
| A2⁺ | $\mu_{\max}(N_u)\le\mu_{\max}(M_u)+\Gamma+\mathcal L-E_u+c\,mB_0$ |
| A3 | $s-\log\lvert\mathcal W\rvert-\frac{4u_F\log(1+Z_0/u_F)+(\eta_F+4\sqrt{e_F})Z_0}{1-\delta}\le\mu_R$ |
| A3′ | $s-\mu_{\min}\le Z_0$, $0<Z_0\le x^{c'}b$ et $(\eta_F+4\sqrt{e_F})\,x^{c'}b\le K\,x^\varepsilon n_Ta_0$ |
| A4 | $\mu_R+h_u-\mathcal L\le m\sum_t\big(\varphi(a_t)-a_t\log\Omega\big)-A\log T_u+c\,n_Ta_0L_a+c\,m(B_0+N_c)x^{e_D\varepsilon}$ |
| A5 | $\lvert E_u-mA\,g\rvert\le c\,mB_0$ |
| A6 | $Q_w+m\,g-c\big(L_a+\frac{m^2L_a}k\big)\le\log T_u\le c\,m\,L$ et $\lvert\log T_u-\log T_{u'}\rvert\le c\log k$ |
| A7 | $-c\,n_Ta_0L_a\big(1+\frac mk\big)\le\mu(M_u)$ et $\mu_{\max}(M_u)\le c\,n_Ta_0L_a$ |
| H | $\big\lvert(h_u+A\log T_u)-(h_{u'}+A\log T_{u'})\big\rvert\le c\,(n_Ta_0L_a+mB_0)$ |

(Dans A3, le terme $u_F\log(1+Z_0/u_F)$ est lu comme 0 si $u_F=0$.) S'y ajoutent les tailles
$$L_a\le2x^\varepsilon,\quad B_0\le2nmb\,x^\varepsilon,\quad N_c\le\frac{n_2\,k\,b\,x^{2\varepsilon}}{n^2},\quad X''\le a_0,\quad k\,b'\le a_0,\quad k\le a_0,\quad k\le x^{e_K},\quad\log\lvert\mathcal W\rvert\le(k-3)\log2,\tag{T}$$
et $0\le e_D$, $0\le e_L$.

*(Ce sont les onze prédicats du record de comptabilité de la preuve formelle, avec leurs erreurs explicites ; carnet, E17 et E19, et E90 pour la conformité champ par champ. La ligne A3 n'est fournie qu'en un point $Z_0$, le champ `HH` du record, et l'exposant $c'$ de A3′ est celui du record à l'échelle considérée. L'exposant $e_L$ de A1 est nul dans l'export, voir B.4. Ils proviennent des interfaces C9 à C15 : A1 de `LossFS`, A2 et A2⁺ de `SlopesNF`, A3 et A3′ de `FrameF` et `LinkDIV`, A4, A5 et H de `LinkDIV`, A6 de `CountF`, A7 de `SlopesMF`, (T) de `ErrWindows` et de `BNBounds`.)*

**(An) Analyse.** Soit $g(u)=G_\psi(e^u)$. Alors $g$ est réelle, mesurable, $|g(u)|\le C_0e^{2u}$ pour $u\ge0$, et $\Phi(s)=\int_0^\infty g(u)e^{-su}\,du$, définie pour $\operatorname{Re}s>2$, se prolonge en une fonction méromorphe sur $\operatorname{Re}s>0$ dont les pôles sont simples, forment un ensemble localement fini $\mathcal Z$ et vérifient :

- (An1) $\mathcal Z$ est l'ensemble des zéros de partie réelle $>0$ de $\zeta$ et des $L(s,\chi_j)$, $1\le j<o$ ;
- (An2) le résidu en $\rho\in\mathcal Z$ est non nul, et strictement positif si ρ est réel ;
- (An3) $\mathcal Z$ ne rencontre pas $\operatorname{Re}s\ge1$.

*(C16. Ce sont des faits classiques : la transformée vaut $-D_\psi(s)/(s(s-1))$ plus une fraction rationnelle qui compense le pôle en 1, le résidu en un zéro ρ est $w_\rho/(\rho(1-\rho))$ avec $w_\rho>0$ une combinaison à coefficients positifs de multiplicités, et (An3) est le théorème de Hadamard et de la Vallée Poussin.)*

## A.3 Le théorème

> **Théorème.** Sous (F), (E), (P), (B), (An) pour chaque primitif ψ : pour tout caractère de Dirichlet χ de module $N\ge1$ et tout $s$ avec $\operatorname{Re}s>\frac12$, si $\chi\ne1$ ou $s\ne1$, alors $L(s,\chi)\ne0$.

La démonstration occupe D1 à D8. D1 ramène aux primitifs ; D5 à D8 établissent, pour chaque ε petit, $G_\psi(x)\le x^{1/2+(e_D+e_L+7)\varepsilon}$ sur $\mathrm{Win}$ au-delà d'un seuil ; D3 et D4 concluent.

## A.4 Réduction analytique

**D1. Passage au primitif.** Soit χ de module $N$, induit par le primitif $\chi^*$ de conducteur $f_\chi\mid N$. Pour $\operatorname{Re}s>0$ et hors du pôle,
$$L(s,\chi)=L(s,\chi^*)\prod_{p\mid N}\big(1-\chi^*(p)p^{-s}\big).$$
Chaque facteur du produit est non nul, puisque $|\chi^*(p)p^{-s}|\le p^{-\operatorname{Re}s}<1$ ; le produit vide vaut 1. Si $\chi\ne1$ ou $s\ne1$, alors $\chi^*\ne1$ ou $s\ne1$, car le caractère induit par le caractère trivial est principal. Il suffit donc de montrer $L(s,\chi^*)\ne0$ pour $\chi^*$ primitif, $\operatorname{Re}s>\frac12$, et $s\ne1$ si $\chi^*=1$. Or $\chi^*=\chi_1\in K_{\chi^*}$. Il suffit donc de montrer :

> (∗) pour tout primitif ψ, ni ζ ni aucun $L(\cdot,\chi_j)$, $\chi_j\in K_\psi$, n'a de zéro de partie réelle $>\frac12$.

**D2. Positivité.** Elle est contenue dans (An2) : au zéro ρ, le résidu de Φ est $w_\rho/(\rho(1-\rho))$, où $w_\rho=m_\rho(\zeta)+\frac1{3o+1}\sum_{j\ge1}m_\rho(\chi_j)>0$ puisque $K_\psi$ est stable par conjugaison et que tous les poids sont positifs. Pour $0<\rho<1$ réel, $\rho(1-\rho)>0$. Aucun zéro d'une des fonctions ne peut donc être masqué par une autre.

**D3. Critère en fenêtres.**

> **Proposition.** Soient $0<\theta<1$ et $\lambda>1$. Supposons que, pour tout $y$, il existe $Y\ge y$ avec $G_\psi(x)\le x^\theta$ pour tout $x\in[Y,Y^\lambda]$. Alors, sous (An), tout $\rho\in\mathcal Z$ vérifie $\operatorname{Re}\rho\le\theta$.

*Démonstration.* Posons $\delta=\lambda-1$, $U=\log Y$, $V=\lambda U$ ; sur $[U,V]$, $g(u)\le e^{\theta u}$.

*Étape 1 : un noyau concentré dans la fenêtre.* Pour $\sigma>2$ et $k\ge0$, soit $w_k(u)=u^ke^{-\sigma u}/k!$ et $A_k(z)=(-1)^k\Phi^{(k)}(z)/k!$. Par dérivation sous l'intégrale, $A_k(\sigma+it)=\int_0^\infty g(u)w_k(u)e^{-itu}\,du$. On fixe
$$l=2+\frac6\delta,\qquad M=l(1+\delta),\qquad\sigma=M(2+l),\qquad k=\big\lceil(1+\tfrac\delta2)\sigma U\big\rceil\quad(U\ge1).$$
Pour $a>0$, $\int_0^\infty u^ke^{-au}du/k!=a^{-k-1}$. Sur $u>V$ on majore $1\le e^{l(u-V)}$, sur $u<U$ on majore $1\le e^{l(U-u)}$ ; avec $|g(u)|\le C_0e^{2u}$,
$$\int_{[0,\infty)\setminus[U,V]}|g|\,w_k\ \le\ C_0\Big(e^{-lV}(\sigma-2-l)^{-k-1}+e^{lU}(\sigma-2+l)^{-k-1}\Big).$$
Posons $a_\pm=\sigma-2\pm l$. Comme $\sigma^ka_\pm^{-k-1}\le a_\pm^{-1}\exp\big(k(\sigma-a_\pm)/a_\pm\big)$, et que $(\sigma-a_-)/a_-=1/(M-1)$ avec $(1+\frac\delta2)\sigma=M(M-1)$, on a $-lV+k/(M-1)\le1$ ; de même $(1+\frac\delta2)(l-2)=l+1$ et $la_+\le(l+1)\sigma$ donnent $lU-k(l-2)/a_+\le0$. Donc l'intégrale hors fenêtre est au plus $C_0C_T\sigma^{-k}$, avec $C_T=e/a_-+1/a_+$.

*Étape 2 : une borne unilatérale contrôle un coefficient complexe.* Pour tout $t\in\mathbb R$, par l'inégalité triangulaire,
$$|A_k(\sigma+it)|+\operatorname{Re}A_k(\sigma)\le\int_0^\infty\big(|g|+g\big)w_k .$$
Sur la fenêtre, $|g|+g=2\max(g,0)\le2e^{\theta u}$. D'autre part $v^k/k!\le e^v$ en $v=(\sigma-\theta)u$ donne $u^k/k!\le(\sigma-\theta)^{-k}e^{(\sigma-\theta)u}$, donc $w_k(u)\le(\sigma-\theta)^{-k}e^{-\theta u}$. L'intégrande est au plus $2(\sigma-\theta)^{-k}$ sur la fenêtre, de longueur $\delta U$ : l'intégrale y est au plus $2\delta U(\sigma-\theta)^{-k}$. Hors de la fenêtre, $|g|+g\le2|g|$ et l'étape 1 s'applique. Avec $E:=\sigma-\theta\le\sigma$ et $\delta U\le e^{\eta U}$ pour $U$ grand, on obtient, pour tout $\eta>0$ et tout $U$ assez grand, **avec le même $k$ pour tout $t$** :
$$|A_k(\sigma+it)|+\operatorname{Re}A_k(\sigma)\ \le\ C\,e^{\eta U}E^{-k}.\tag{1}$$

*Étape 3 : un pôle à droite de θ contredit (1).* Supposons $\rho_0\in\mathcal Z$, $\operatorname{Re}\rho_0>\theta$. Par (An3), tous les pôles sont à gauche de σ. Le disque fermé de centre σ et de rayon $E$ en contient un nombre fini ; soit $D\le E$ la plus petite distance de σ à l'un d'eux.

- *Premier cas : il existe un pôle $\rho_1$ avec $\sigma-\operatorname{Re}\rho_1<D$.* On choisit $t$ près de $\operatorname{Im}\rho_1$ de sorte qu'un seul pôle ρ soit le plus proche de $z=\sigma+it$, à une distance $d<D$ (pour deux pôles distincts, l'égalité des distances n'a lieu qu'à une hauteur au plus), puis $r\in\,]d,D[$ excluant les autres pôles. En retranchant la partie polaire $c_\rho/(s-\rho)$, les inégalités de Cauchy donnent $A_k(z)=c_\rho(z-\rho)^{-k-1}+O(r^{-k})$ et $A_k(\sigma)=O(r^{-k})$. Le membre de gauche de (1) est au moins $|c_\rho|d^{-k-1}-O(r^{-k})$.
- *Second cas : tout pôle vérifie $\sigma-\operatorname{Re}\rho\ge D$.* L'existence de $\rho_0$ donne $D<E$, et un pôle à distance $D$ de σ ne peut être que le point réel $\beta=\sigma-D$. Par (An2) son résidu $c_\beta$ est $>0$, et pour $r\in\,]D,E[$ convenable, $\operatorname{Re}A_k(\sigma)=c_\beta D^{-k-1}+O(r^{-k})$. On prend $t=0$ dans (1).

Dans les deux cas, (1) donne $c\,d^{-k}\le C'r^{-k}+C\,e^{\eta U}E^{-k}$ avec $c>0$ et $0<d<r<E$. On choisit $0<\eta<\log(E/d)$ ; en multipliant par $d^k$, le membre de droite tend vers 0 le long des fenêtres, puisque $k\ge U\to\infty$. Contradiction. $\square$

*Remarque.* La largeur de la fenêtre ne peut pas être remplacée par un point : $g(u)=e^{\beta u}\cos u$ est négative sur $[\pi+2\pi j,\pi+2\pi j+1]$ pour tout $j$, alors que sa transformée a deux pôles en $\beta\pm i$.

**D4. Du choix de ε à (∗).** Soit ρ un zéro de ζ ou d'un $L(\cdot,\chi_j)$ avec $\beta=\operatorname{Re}\rho>\frac12$. Par (An3), $\beta<1$. On fixe $\frac12<\theta<\beta$, on pose $C=e_D+e_L+7$ et
$$\varepsilon=\min\Big(\frac{\varepsilon_1}2,\ \frac{\theta-\frac12}{|C|+1}\Big),$$
de sorte que $0<\varepsilon<\varepsilon_1$ et $C\varepsilon\le\theta-\frac12$. Pour ce ε, D8 fournit un seuil $x_*$ tel que $G_\psi(x)\le x^{1/2+C\varepsilon}\le x^\theta$ pour tout $x\ge\max(x_*,1)$ dans $\mathrm{Win}$. Par (F1), il existe des fenêtres $[Y,Y^{3/2}]\subseteq\mathrm{Win}$ avec $Y$ arbitrairement grand. La proposition D3, avec $\lambda=\frac32$, donne $\operatorname{Re}\rho\le\theta<\beta$ : contradiction. D'où (∗), et le théorème par D1.

*Remarque.* Il est essentiel que $C$ soit fixé avant ε. Avec $C(\varepsilon)=1/\varepsilon$, la borne $G(x)\le x^{1/2+C(\varepsilon)\varepsilon}=x^{3/2}$ serait vraie de $G(x)=x$, qui ne vérifie $G(x)\le x^\theta$ pour aucun $\theta<1$.

## A.5 De la somme de premiers à la chaîne

On fixe une échelle $x\in\mathrm{Win}$, $x\ge x_0$, et l'hôte de (F2).

**D5a. L'identité d'équilibre.** Pour un premier $p$ et $k\ge1$, soit $\sigma_p\in\mathcal G/I_p$ le Frobenius ($I_p$ le groupe d'inertie), et $\mu_{p^k}(g)=\mathbf 1_{g\in k\sigma_p+I_p}/|I_p|$. Pour $a>0$, $t\in H$ et $w:\Phi\to\,]0,\infty[$, on pose
$$S_t(a,w)=\frac{|\mathcal G|}{|\Phi|}\sum_{g\notin\Phi}\ \sum_{r=p^k}\Lambda(r)\,\mu_r(g)\Big(\frac ar-w(p_tg)\Big)_+ ,\qquad\mathrm{MAIN}(a,w)=a\Big(\log a-1-\gamma+\ell(\chi_{-d})-\frac1f\sum_{\rho\in\Phi}\log w(\rho)\Big).$$
La somme est finie. Hors de la ramification, $\mu_r(g)\in\{0,1\}$ et $k\sigma_p\notin\Phi$ exactement quand $p$ est inerte dans $\mathbb Q(\sqrt{-d})$ et $k$ impair : $S_t$ est une somme de $2\log p$ sur des puissances impaires de premiers inertes, plus un terme en $d$.

> **Lemme.** $\displaystyle S_t(a,w)-\mathrm{MAIN}(a,w)=\frac1{|\Phi|}\sum_{g\notin\Phi}\ \sum_{\theta\in\widehat{\mathcal G}}\overline{\theta(g)}\;w(p_tg)\;G_{\chi_\theta}\!\Big(\frac{a}{w(p_tg)}\Big).$

*Démonstration.* Notons $w_g=w(p_tg)$ et $y_g=a/w_g$. On développe $G_{\chi_\theta}(y_g)$ en ses trois parties.

*(i) Les sommes de premiers.* La moyenne de θ sur la classe $k\sigma_p+I_p$ vaut $\theta(k\sigma_p)$ si θ est trivial sur $I_p$ et 0 sinon ; c'est $\chi_\theta(p^k)$, y compris quand $p$ divise le conducteur. Par inversion de Fourier, $\sum_\theta\overline{\theta(g)}\chi_\theta(r)=|\mathcal G|\,\mu_r(g)$. Comme $w_g\,(y_g/r-1)_+=(a/r-w_g)_+$, la contribution des sommes $S(y_g,\chi_\theta)$ est exactement $S_t(a,w)$.

*(ii) Le terme principal de $\theta=1$.* Il vaut $-\frac1{|\Phi|}\sum_{g\notin\Phi}w_g\big(y_g\log y_g-(1+\gamma)y_g\big)=-\frac1{|\Phi|}\sum_{g\notin\Phi}a\big(\log a-\log w_g-1-\gamma\big)$. Comme $p_t$ est une bijection du complémentaire de Φ sur Φ et que les deux ont $|\Phi|$ éléments, c'est $-a(\log a-1-\gamma)+\frac af\sum_{\rho\in\Phi}\log w(\rho)$.

*(iii) Les constantes $\ell$.* Pour $\theta\ne1$, la contribution est $\frac{a\,\ell(\chi_\theta)}{|\Phi|}\sum_{g\notin\Phi}\overline{\theta(g)}$. Le complémentaire de Φ est une classe de Φ ; la somme est nulle si θ n'est pas trivial sur Φ, et vaut $-|\Phi|$ pour $\theta=\theta_C$. Il reste $-a\,\ell(\chi_{-d})$.

En réunissant : le membre de droite vaut $S_t-a(\log a-1-\gamma)+\frac af\sum_\rho\log w(\rho)-a\,\ell(\chi_{-d})=S_t-\mathrm{MAIN}$. $\square$

C'est une identité exacte, sans terme d'erreur. Elle vaut pour tout corps abélien de groupe $\mathcal G$ muni d'un sous-groupe Φ d'indice 2 ; l'arithmétique de l'hôte n'y entre que par (i).

*Forme concrète de $S_t$.* Sous (E3), $\mu_{p^k}(g)=\mathbf 1_{g=k\sigma_p}$ pour $p\notin\Sigma\cup\{d\}$ ; les $p\in\Sigma$ ne contribuent pas, puisque $k\sigma_p+I_p\subseteq\Phi$ ; et en $d$ chaque classe $k\sigma_d+I_d$ a un élément hors de Φ, de masse $\frac12$. Comme $|\mathcal G|/|\Phi|=2$,
$$S_t(a,w)=\sum_{\substack{p\notin\Sigma\cup\{d\}\\ \sigma_p\notin\Phi}}2\log p\sum_{\substack{k\ge1\\k\sigma_p\notin\Phi}}\Big(\frac a{p^k}-w(p_t(k\sigma_p))\Big)_++\log d\sum_{k\ge1}\ \sum_{\substack{g\in k\sigma_d+I_d\\g\notin\Phi}}\Big(\frac a{d^k}-w(p_tg)\Big)_+ .$$
C'est, terme pour terme, la quantité `ASK` de la preuve formelle (`askP`, `askD`, avec `partner t g = (1,1,0) + g + (0,0,t)` $=p_tg$), et le lemme est son `ch_balance`.

**D5b. Les places minces ne voient que le terme principal.** On applique le lemme à $a=a_t$ et $w=w_j^{u_0}$, pour $t\in T$, $j\le m$, $u_0\in H$. Soit $g\notin\Phi$ tel que $p_tg$ ne soit pas épaisse pour $u_0$. Par (P4) et (P3), $w_g\le2b'$ et $a_t\ge(x-1)b$, donc $y_g=a_t/w_g\ge(x-1)Z/(2x)\ge Z/3$ pour $x\ge3$. Par (E4), $|w_g\,G_{\chi_\theta}(y_g)|\le a_t\,e^{-c\,x^{\varepsilon/8}}$. En sommant sur les $|\mathcal G|=2f$ caractères et en moyennant sur $g$, la contribution de ces places à $S_t-\mathrm{MAIN}$ est au plus $2f\,a_t\,e^{-c\,x^{\varepsilon/8}}\le2f\cdot2xb\cdot e^{-c\,x^{\varepsilon/8}}\le2b/x$ par (P5).

Si $p_tg$ est épaisse pour $u_0$, alors $b\le w_g\le b+\eta+1$ et $y_g=a_t/w_g$ est à distance $O(1)$ de $x$ : par (P3) et (P4), $|y_g-x|\le1+x(\eta+1)/b\le2$. Seules ces places portent une information à l'échelle $x$.

**D5c. Somme sur les décalages et sur les colonnes.** Pour $u_0\in A_0$, posons $\mathrm{gap}(u_0)=\sum_{t\in T}\sum_{j\le m}\big(S_t(a_t,w_j^{u_0})-\mathrm{MAIN}(a_t,w_j^{u_0})\big)$, $Q=n_Tmb$ et
$$G_*(x)=G_\psi(x)-\sum_{\theta\ \text{parasite}}|G_{\chi_\theta}(x)|.$$

> **Proposition.** Sous (E), (P), il existe $x_2$, dépendant de ε et de ψ, tel que pour $x\ge x_2$ :
> $$Q\,\frac{\delta_2}2\,\big(G_*(x)-4X\big)\ \le\ \frac1{|A_0|}\sum_{u_0\in A_0}\mathrm{gap}(u_0)+\frac{2Q}x .\tag{2}$$

*Démonstration.* Par D5a, $\mathrm{gap}(u_0)$ est la partie réelle de $\frac1{|\Phi|}\sum_{t,j}\sum_{g\notin\Phi}\sum_\theta\overline{\theta(g)}\,w_g\,G_{\chi_\theta}(a_t/w_g)$, avec $w_g=w_j^{u_0}(p_tg)$.

*(a) Places minces.* Par D5b, les $g$ tels que $p_tg$ n'est pas épaisse pour $u_0$ contribuent au plus $2b/x$ en valeur absolue pour chaque $(t,j)$, soit $2Q/x$ au total.

*(b) Places épaisses : on remplace l'argument par $x$.* On ne peut pas le faire caractère par caractère : il y a $2f$ caractères, et l'erreur serait trop grande. On passe donc dans l'espace physique. Pour $y\ge1$ et $g\in\mathcal G$, posons
$$F_y(g)=\frac1{|\mathcal G|}\sum_\theta\overline{\theta(g)}\,G_{\chi_\theta}(y),\qquad K_y(g)=\frac{F_y(g)}y=\sum_r\Lambda(r)\mu_r(g)\Big(\frac1r-\frac1y\Big)_++c_g-\frac{\log y}{|\mathcal G|},$$
où $c_g$ ne dépend pas de $y$ (calcul de D5a). Alors $K_\cdot(g)$ est continue, dérivable hors des puissances de premiers, et, puisque $\sum_g\mu_r(g)=1$,
$$\sum_g\big|K_y'(g)\big|\le\frac1{y^2}\sum_{r\le y}\Lambda(r)+\frac1y\le\frac{C_2}y$$
par l'estimation de Tchebychev. Les constantes $c_g$, où se cachent les $\ell(\chi_\theta)$, ont disparu de la dérivée. De plus, par (E4) et (P5), $\sum_g|K_Z(g)|\le2f\,e^{-c\,x^{\varepsilon/8}}\le1$, d'où en intégrant de $x$ à $Z$ : $\sum_g|K_x(g)|\le1+C_2\log(Z/x)\le1+C_2x^{\varepsilon/3}$.

Le terme de D5a attaché à $g$ s'écrit $\frac1{|\Phi|}\sum_\theta\overline{\theta(g)}\,w_gG_{\chi_\theta}(y_g)=2w_gF_{y_g}(g)=2a_tK_{y_g}(g)$. La place $p_tg$ est épaisse pour $u_0$ exactement quand $g=g_s:=(1,0,s+u_0-t)$ avec $s\in T_2$ ; alors $|y_{g_s}-x|\le2$ (D5b) et $|a_t-bx|\le b$ (P3). Donc, pour $x\ge5$,
$$\Big|\sum_{s\in T_2}2a_tK_{y_{g_s}}(g_s)-\sum_{s\in T_2}2b\,F_x(g_s)\Big|\le2a_t\int_{x-2}^{x+2}\frac{C_2}v\,dv+2b\sum_g|K_x(g)|\le b\,C_3\,x^{\varepsilon/3},$$
avec $C_3=18C_2+2$. C'est une erreur par couple $(t,j)$, soit $Q\,C_3\,x^{\varepsilon/3}$ au total, uniformément en $u_0$.

*(c) Somme sur les décalages.* Après ce remplacement, le terme épais de $\mathrm{gap}(u_0)$ est $\sum_{t,j}\sum_{s\in T_2}2b\,F_x(g_s)$, c'est-à-dire, puisque $2/|\mathcal G|=1/|\Phi|$, la partie réelle de
$$\frac b{|\Phi|}\sum_{t,j}\sum_\theta G_{\chi_\theta}(x)\sum_{s\in T_2}\overline{\theta(1,0,s+u_0-t)} .$$
On somme sur $u_0\in A_0$. Comme $\sum_{u_0\in A_0}\overline{\theta(0,0,u_0)}$ vaut $|A_0|$ si θ est trivial sur $A_0$ et 0 sinon, seuls les $\theta\in\widehat{\mathcal G}_{A_0}$ subsistent ; pour ceux-là, $s\in T_2\subseteq A_0$ donne $\overline{\theta(1,0,s-t)}=\overline{\theta(1,0,0)}\,\theta(0,0,t)$. Avec $|\Phi|=2n$ et la somme sur $j$, on obtient
$$\frac1{|A_0|}\sum_{u_0\in A_0}(\text{terme épais})=m\,b\,\frac{\delta_2}2\ \operatorname{Re}\sum_{\theta\in\widehat{\mathcal G}_{A_0}}\overline{\theta(1,0,0)}\Big(\sum_{t\in T}\theta(0,0,t)\Big)G_{\chi_\theta}(x).$$
*(d) Somme sur les colonnes.* Pour $\theta=1$ la somme sur $t$ vaut $n_T$. Pour un gardé $\theta_j$, $j\ge1$, on a $\theta_j(1,0,0)=1$ et, par (E1), $\sum_t\theta_j(0,0,t)=\frac{n_T}{3o+1}+r_j$ avec $|r_j|\le4o\,x^{-1+\varepsilon}n_T$. Pour un parasite, $|\sum_t\theta(0,0,t)|\le n_T$. Comme $G_\psi=G+\frac1{3o+1}\sum_{j\ge1}\operatorname{Re}G_{\chi_j}$, la somme de (c) est au moins
$$n_T\Big(G_\psi(x)-\sum_{\theta\ \text{parasite}}|G_{\chi_\theta}(x)|\Big)-\sum_{j\ge1}|r_j|\,|G_{\chi_j}(x)|\ \ge\ n_T\Big(G_*(x)-4o^2x^{-1+\varepsilon}\cdot x\Lambda\Big),$$
avec $\Lambda=\log(x+2)+C_1+K_o$.

*(e) Bilan des erreurs.* En réunissant (a) à (d), et en écrivant $Q\,C_3x^{\varepsilon/3}=Q\frac{\delta_2}2\cdot\frac{2C_3x^{\varepsilon/3}}{\delta_2}\le Q\frac{\delta_2}2\cdot2C_3x^{4\varepsilon/3}$ par (P2) :
$$\frac1{|A_0|}\sum_{u_0}\mathrm{gap}(u_0)\ \ge\ Q\,\frac{\delta_2}2\Big(G_*(x)-4o^2x^\varepsilon\Lambda-2C_3x^{4\varepsilon/3}\Big)-\frac{2Q}x .$$
Pour $x$ assez grand, $4o^2x^\varepsilon\Lambda+2C_3x^{4\varepsilon/3}\le4x^{1/2+\varepsilon}=4X$. $\square$

Ce calcul montre où sert chaque hypothèse. La somme sur les décalages de $A_0$ élimine tous les caractères qui ne sont pas triviaux sur $A_0$ : il n'en reste que $4o$. La densité $\delta_2$ des places épaisses est le facteur qui reste devant $G_*$ ; c'est pourquoi il faudra diviser par elle. Et la somme sur les colonnes donne aux caractères du niveau les poids $1$ et $\frac1{3o+1}$ de $G_\psi$, à condition que les colonnes échantillonnent les classes de $H/A_0$ selon le profil 4 : 3. Dans la preuve formelle, la conclusion de `ch_core` est (2) combinée à la borne de D8.

## A.6 Comptabilité et équilibre

**D6. Le bilan.** On fixe $u_0\in A_0$ et l'on suppose (B).

> **Lemme (étalement).** $u_F\le\bar U:=c\,n_Ta_0L_a\big(2+\frac mk\big)+V+c\,mB_0+\bar\ell$, où $V=2c\,mB_0+c\,(n_Ta_0L_a+mB_0)+A\,c\log k$ et $\bar\ell=c\,P_1+c^2n_Tm^2\big(\frac{a_0}k+b'\big)L+c\,X''+1$. De plus $\ell_u\le\bar\ell$ pour tout $u$.

*Démonstration.* Par A1 et A6, $I\le P_1$ et $\log T_u\le c\,mL$, d'où $\ell_u\le\bar\ell$. Soient $u,u'\in\mathcal W$. Par A2⁺ et A7, $\mu_{\max}(N_u)\le c\,n_Ta_0L_a+\Gamma+\mathcal L-E_u+c\,mB_0$. Par A2 et A7, $\mu(N_{u'})\ge-c\,n_Ta_0L_a(1+\frac mk)+\Gamma+\mathcal L-E_{u'}-\ell_{u'}$. Le terme $\Gamma+\mathcal L$ disparaît par soustraction :
$$\big(\mu_{\max}(N_u)-h_u\big)-\big(\mu(N_{u'})-h_{u'}\big)\le c\,n_Ta_0L_a\Big(2+\frac mk\Big)+c\,mB_0+\ell_{u'}+(E_{u'}-E_u)+(h_{u'}-h_u).$$
Par A5, $E_{u'}-E_u\le2c\,mB_0$. Par H et A6, $h_{u'}-h_u=\big[(h_{u'}+A\log T_{u'})-(h_u+A\log T_u)\big]+A(\log T_u-\log T_{u'})\le c\,(n_Ta_0L_a+mB_0)+A\,c\log k$. La somme de ces deux bornes est $V$. À $u$ fixé, on prend la moyenne en $u'$ pondérée par les rangs : $\mu_{\max}(N_u)-h_u\le s+\bar U$. On prend le maximum en $u$. $\square$

Le rôle de H se voit déjà avec deux mots : si l'on augmente la hauteur du seul mot $u'$ de $\tau>0$, $s$ baisse de $\tau d_{u'}/\sum d$ alors que $\mu_{\max}(N_u)-h_u$ ne bouge pas. Sans contrôle de cette variation, l'étalement n'est pas borné.

> **Proposition (bilan).** Sous (B),
> $$S\ \le\ P-A\,Q_w+\mathrm{Err},\qquad P=m\sum_t\varphi(a_t)-mA\log\Omega,$$
> $$\mathrm{Err}=A\,c\Big(L_a+\frac{m^2L_a}k\Big)+c\,n_Ta_0L_a+c\,m(B_0+N_c)x^{e_D\varepsilon}+c\,mB_0+c\,n_Ta_0L_a\Big(1+\frac mk\Big)+P_1+\bar\ell+e_3,$$
> $$e_3=\log\lvert\mathcal W\rvert+\frac{4\log(1+x^{c_{HH}})(\bar U+b)+(\eta_F+4\sqrt{e_F})\,x^{c'}b}{1-\delta}.$$

*Démonstration.* *La ligne A3 avec ses majorants.* A3 est donnée en $Z_0$. La fonction $Z\mapsto4u_F\log(1+Z/u_F)+(\eta_F+4\sqrt{e_F})Z$ est croissante, et $Z_0\le Z:=x^{c'}b$ par A3′ : l'inégalité A3 vaut donc aussi avec $Z$ à la place de $Z_0$. La fonction $v\mapsto v\log(1+Z/v)$ est croissante ; comme $x\ge1$ et $c'\le c_{HH}$, si $v\ge b$, $\log(1+Z/v)\le\log(1+x^{c_{HH}})$, et si $v<b$, $v\log(1+Z/v)\le b\log(1+x^{c_{HH}})$. Donc $u_F\log(1+Z/u_F)\le(\bar U+b)\log(1+x^{c_{HH}})$ par le lemme, et $s-e_3\le\mu_R$.

*La combinaison.* Par A1, A2 et A7, pour chaque mot $u$ : $S\le\Gamma+P_1\le\mu(N_u)-\mu(M_u)-\mathcal L+E_u+\ell_u+P_1\le\mu(N_u)-\mathcal L+E_u+\bar\ell+P_1+c\,n_Ta_0L_a(1+\frac mk)$. On écrit $\mu(N_u)=(\mu(N_u)-h_u)+h_u$, on prend la moyenne pondérée par les rangs, et l'on utilise $s\le\mu_R+e_3$ :
$$S\le\mu_R+\langle h\rangle-\mathcal L+\langle E\rangle+e_3+\bar\ell+P_1+c\,n_Ta_0L_a\Big(1+\frac mk\Big).$$
La moyenne de A4 remplace $\mu_R+\langle h\rangle-\mathcal L$ par $P-A\langle\log T\rangle+c\,n_Ta_0L_a+c\,m(B_0+N_c)x^{e_D\varepsilon}$ : **les hauteurs ont disparu**. Enfin A5 et $A$ fois A6 donnent, pour chaque $u$, $E_u-A\log T_u\le mAg+c\,mB_0-A\,Q_w-mAg+A\,c\,(L_a+m^2L_a/k)$ : **le terme de niveau $mAg$ a disparu**. $\square$

Le certificat est la combinaison $(1,1,1,1,1,A,1)$ des lignes A1 à A7 ; les lignes A2⁺, A3′, H et les secondes moitiés de A6 et A7 ne servent qu'à borner l'étalement. La perte de la source $\bar\ell$ entre deux fois : directement, et à travers $\bar U$ dans $e_3$.

**D7. Compensation du terme principal.**

> **Lemme.** $P-A\,Q_w=\sum_{t\in T}\sum_{j\le m}\mathrm{MAIN}(a_t,w_j)$.

*Démonstration.* Par définition de Ω, $-\log\Omega-\log(v/\pi)=-\gamma+\ell(\chi_{-d})$. Donc
$$P-AQ_w=\sum_{j\le m}\sum_ta_t\Big(\log a_t-1-\log\Omega-\log\frac v\pi-\frac1f\sum_\rho\log w_j(\rho)\Big)=\sum_{j,t}a_t\Big(\log a_t-1-\gamma+\ell(\chi_{-d})-\frac1f\sum_\rho\log w_j(\rho)\Big).\ \square$$

Les trois origines du terme principal se lisent dans ce calcul : $a\log a-a$ vient de $\varphi$ (Stirling, côté A4) ; $-\gamma+\ell(\chi_{-d})$ vient de $\log\Omega$ (la formule de Chowla–Selberg, C30) ; la moyenne des $\log w$ vient de A6, et $\log(v/\pi)$ s'élimine entre A4 et A6.

De D6 et D7 : pour chaque décalage $u_0\in A_0$,
$$\mathrm{gap}(u_0)=\sum_{t,j}\Big(S_t(a_t,w_j^{u_0})-\mathrm{MAIN}(a_t,w_j^{u_0})\Big)\ \le\ \mathrm{Err}.\tag{3}$$

**D8a. Taille des erreurs.** Posons $E_T=n_Ta_0\big(1+\frac{m^2}k\big)+m(B_0+N_c)$ et $\mathcal B=n_Ta_0\big(1+\frac{m^2}k\big)+m\big(2nmb\,x^\varepsilon+\frac{n_2kb\,x^{2\varepsilon}}{n^2}\big)$.

> **Lemme.** Sous (B), (P), si $\log x\le x^\varepsilon$ et $200\,(1+K)^2(1+c_{HH})(1+e_K)\le x^\varepsilon$, alors $\mathrm{Err}\le x^{(e_D+e_L+3)\varepsilon}E_T\le x^{(e_D+e_L+3)\varepsilon}\mathcal B$.

*Démonstration.* La seconde inégalité est (T). Pour la première, on majore chaque terme de $\mathrm{Err}$ par un multiple de $E_T$, avec $c\le K$, $A\le2n_Ta_0$ (P3), $L_a,L\le2x^\varepsilon$, $m\le k$ et $m\le x$ (P1), donc $mb\le a_0$.

- $A\,c\,(L_a+m^2L_a/k)\le4K\,x^\varepsilon\,n_Ta_0(1+m^2/k)$.
- $c\,n_Ta_0L_a\le2K\,x^\varepsilon n_Ta_0$ ; $c\,m(B_0+N_c)x^{e_D\varepsilon}\le K\,x^{e_D\varepsilon}\,m(B_0+N_c)$ ; $c\,mB_0\le K\,mB_0$.
- $c\,n_Ta_0L_a(1+m/k)\le4K\,x^\varepsilon n_Ta_0$.
- $P_1=c\,n_Tmb\,x^{e_L\varepsilon}\le K\,x^{e_L\varepsilon}n_Ta_0$.
- $\bar\ell$ : par (T), $b'\le a_0/k$, donc $c^2n_Tm^2(a_0/k+b')L\le4K^2x^\varepsilon n_Ta_0\,m^2/k$ ; et $c\,X''+1\le(K+1)n_Ta_0$. Ainsi $\bar\ell\le(1+K)^2\big(x^{e_L\varepsilon}+5x^\varepsilon\big)E_T$.
- $\log|\mathcal W|\le k\le a_0\le n_Ta_0$.
- $V\le3K\,mB_0+2K\,x^\varepsilon n_Ta_0+2K\,e_K\,x^\varepsilon n_Ta_0$, puisque $\log k\le e_K\log x\le e_Kx^\varepsilon$. Donc $\bar U+b\le\big(6K\,x^\varepsilon+2K(1+e_K)x^\varepsilon+1\big)n_Ta_0+4K\,mB_0+\bar\ell\le15\,(1+K)^2(1+e_K)\,x^{(e_L+1)\varepsilon}E_T$.
- $\log(1+x^{c_{HH}})\le\log2+c_{HH}\log x\le(1+c_{HH})x^\varepsilon$, et $(1-\delta)^{-1}\le2$. Avec A3′ : $e_3-\log|\mathcal W|\le8(1+c_{HH})x^\varepsilon(\bar U+b)+2K\,x^\varepsilon n_Ta_0\le122\,(1+K)^2(1+c_{HH})(1+e_K)\,x^{(e_L+2)\varepsilon}E_T$.

Les sept premiers termes totalisent au plus $20\,(1+K)^2x^{(e_D+e_L+1)\varepsilon}E_T$. Au total $\mathrm{Err}\le142\,(1+K)^2(1+c_{HH})(1+e_K)\,x^{(e_D+e_L+2)\varepsilon}E_T\le x^{(e_D+e_L+3)\varepsilon}E_T$. $\square$

Les termes en $n_Ta_0$, sans facteur $m$, sont payés une fois par colonne : division, pente des réseaux de base, taille des colonnes, arrondis. Les termes en $m(B_0+N_c)$ sont payés à chaque relèvement. C'est la séparation entre coût fixe et coût marginal. Dans la preuve formelle, la proposition de D6 est `each_unit_bound_statement`, ce lemme est `errX5at_le`, et leur réunion `ch_top`.

**D8b. Normalisation et conclusion.** On divise (B8) par $Q=n_Tmb$ :
$$\frac{\mathcal B}{Q}=\frac{a_E}{mb}+\frac{a_Em}{kb}+\frac{2n}{n_T}\,m\,x^\varepsilon+\frac{n_2}{n_T}\cdot\frac{k}{n^2}\,x^{2\varepsilon}.$$
Par (P1), (P2) et $a_E\le2xb$ : le premier terme est au plus $2x/m\le2x^{1/2+\varepsilon}$ ; le deuxième au plus $2xm/k\le2$ ; le troisième au plus $4x^{\varepsilon/8}\cdot x^{1/2+\varepsilon/2}\cdot x^\varepsilon=4x^{1/2+13\varepsilon/8}$ ; le quatrième au plus $2x^{\varepsilon/8}\cdot x^{1/2-\varepsilon}\cdot x^{2\varepsilon}=2x^{1/2+9\varepsilon/8}$, puisque $n_2\le n$. Donc $\mathcal B/Q\le10\,x^{1/2+13\varepsilon/8}$.

Par (3) et D8a, $\mathrm{gap}(u_0)\le x^{C_1\varepsilon}\mathcal B$ pour tout $u_0\in A_0$, avec $C_1=e_D+e_L+3$ et $a_E=a_0=xb$. On reporte dans (2), avec $\delta_2\ge x^{-\varepsilon}$ :
$$G_*\le4X+\frac2{\delta_2}\Big(10\,x^{C_1\varepsilon}x^{1/2+13\varepsilon/8}+\frac2x\Big)\le26\,x^{1/2+(C_1+21/8)\varepsilon}\le x^{1/2+(C_1+3)\varepsilon}$$
dès que $26\le x^{3\varepsilon/8}$. Enfin, par (E2), les $3o$ parasites coûtent au plus $3oX\le4oX$, et $1+4o\le x^\varepsilon$ pour $x$ grand :
$$G_\psi(x)\le x^{1/2+(C_1+3)\varepsilon}+4o\,x^{1/2+\varepsilon}\le x^{1/2+(e_D+e_L+7)\varepsilon}.$$
C'est la majoration utilisée en D4. Les trois pertes d'exposant sont : $e_D+e_L+3$ dans le bilan, $+3$ en divisant par la densité $\delta_2$ des places épaisses, $+1$ pour les parasites.

*D'où vient le ½.* Les deux premiers termes de $\mathcal B/Q$ sont le coût fixe $x/m$, payé une fois par colonne et amorti sur $m$ relèvements ; le troisième est le coût marginal $m$, payé à chaque relèvement. Leur somme est minimale pour $m\asymp\sqrt x$, et (P1) impose cette fenêtre. Le quatrième terme est tenu sous $\sqrt x$ par $k\le n^2x^{1/2-\varepsilon}$.

## A.7 Ce que cette partie établit

Sous les énoncés (F), (E), (P), (B), (An), le théorème est démontré en entier : D1 à D8 ne laissent aucune esquisse. Les seuils en $x$ dépendent de ε, de ψ et des constantes $K$, $c_{HH}$, $e_K$ de la famille, ce que D4 autorise.

Trois réserves subsistent, qui ne portent pas sur les déductions mais sur la conformité des énoncés admis à ceux de la preuve formelle :

- *levée (0.28, carnet E90)* : la forme (B) est conforme aux onze prédicats du record, champ par champ, une fois corrigées la ligne A3 (fournie en un seul point $Z_0$) et la ligne A3′ (exposant $c'$ du record). La seule lettre $c$ recouvre sept constantes du record, toutes dans $[0,K]$ ;
- *levée (0.28 et 0.29, carnet E90 et E91)* : (E1) suppose que les caractères gardés valent 1 en $(1,0,0)$ et sont non triviaux sur $H$ pour $j\ge1$ ; la version 0.27 les disait à tort triviaux sur $(\mathbb Z/2)^2$. Les définitions de la preuve formelle prévoient en plus un caractère réel impair distingué, de poids 1, attaché au caractère `psC` du cadre (`psK` ; d'après les noms, le caractère quadratique en $q$) ; mais le seul niveau construit dans l'export est le niveau cyclique, où `psK = none`. (E1) est la forme de Fourier de `Frame.Shares`, qui compte les colonnes par classe de $H/A_0$ ;
- *levée (0.28 et 0.29, carnet E89 et E91)* : (F) est écrit avec ses quantificateurs d'après l'export (A.2). Les $3o$ parasites de (E2) sont l'ensemble `Bounded` de l'hôte, et (E1), (E2) sont l'énoncé `CharsA` de la preuve formelle, tiré de `EAtH` par le théorème `charsA`.

La partie B (frontière 2) devra démontrer A1 à A7 à partir d'énoncés plus profonds.

# Partie B. Les interfaces, à partir d'énoncés plus profonds

*Cette partie est en cours. Elle doit démontrer les lignes A1 à A7 de (B) à partir des énoncés C17 à C36. Quatre déductions sont rédigées : la borne d'indice (D12), la pente moyenne (D15), la compression des colonnes (D16), le discriminant d'un réseau projeté (D22). Les autres sont listées au § 4 avec leur état.*

## B.1 La borne d'indice (D12)

C'est la ligne A2, pour la part qui mesure ce que coûte le passage au sous-réseau où la chaîne est très divisible.

**Cadre.** Soit $O$ un anneau de valuation discrète, $p\in O$ non nul et non inversible, et $e=\operatorname{len}_O(O/pO)$. Soit $M$ un $O$-module libre de rang $d$, $P\subseteq M$ un sous-module, $\mathcal V$ un ensemble fini (les orbites retenues), $(\kappa_v)_{v\in\mathcal V}$ des réels $\ge0$, $m\ge1$, $S\ge0$ et $\tau\ge0$ des entiers. On note $e_k(\kappa)$ le $k$-ième polynôme symétrique élémentaire des $\kappa_v$, et $\sigma=m\sum_v\kappa_v$.

**Énoncé certifié (C24, première moitié).** On suppose :

- (I1) pour tout $\beta\ge0$, il existe $C_\beta\subseteq M$ fini, $|C_\beta|\le d\,m^{\beta+1}e_{\beta+1}(\kappa)$, avec $p^{\tau+\beta S}M\subseteq P+\operatorname{span}_O C_\beta$ ;
- (I2) $p^{|\mathcal V|S}M\subseteq P$.

Dans la preuve formelle, $P$ est le réseau engendré par les images $y_C^{\,m}\big(p^{\sum_{v\notin C}S_v}M\big)$, $C\subseteq\mathcal V$, des puissances $m$-ièmes des opérateurs de Hecke ; $\tau=\sum_vm(t_v+D+1)$ ; $S\ge\max S_v$ ; et (I1), (I2) sont démontrés à partir du rang $p$-adique le long des arêtes de Hecke (`SelectionLemmas.Conclusion1`, `theta_kernel_expansion` ; carnet, E24).

> **Proposition.** Sous (I1) et (I2), si $\sigma\le\frac12$, alors pour tout sous-module saturé $M'\subseteq M$ de rang $d'$, avec $\Lambda'=P\cap p^\tau M'$ :
> $$\operatorname{len}_O\big(M'/\Lambda'\big)\ \le\ e\,\big(d'\,\tau+2S\,\sigma\,d\big).$$
> En particulier $\operatorname{len}_O\big(M/(P\cap p^\tau M)\big)\le e\,(d\,\tau+2S\sigma d)$.

*Démonstration.* Pour $k\ge0$, posons $Q_k=(P+p^{\tau+kS}M)/P$. C'est une suite décroissante de sous-modules de $M/P$, et $Q_k=0$ pour $k\ge|\mathcal V|$ par (I2).

*Chaque cran est petit.* On a $p^SQ_k\subseteq Q_{k+1}$, donc $Q_k/Q_{k+1}$ est annulé par $p^S$. Par (I1), $Q_k\subseteq(P+\operatorname{span}C_k)/P$, qui est engendré par $|C_k|$ éléments ; sur un anneau principal, un sous-module d'un module engendré par $g$ éléments est engendré par au plus $g$ éléments. Donc $Q_k/Q_{k+1}$ est un quotient de $(O/p^SO)^{|C_k|}$, et $\operatorname{len}(Q_k/Q_{k+1})\le e\,S\,|C_k|$.

*La somme.* En additionnant les longueurs le long de la filtration,
$$\operatorname{len}(Q_0)\le e\,S\sum_{k\ge0}|C_k|\le e\,S\,d\sum_{k\ge0}m^{k+1}e_{k+1}(\kappa)=e\,S\,d\Big(\prod_{v\in\mathcal V}(1+m\kappa_v)-1\Big)\le e\,S\,d\,(e^\sigma-1)\le2\sigma\,e\,S\,d,$$
la dernière inégalité par convexité de l'exponentielle sur $[0,\frac12]$.

*Le sous-module saturé.* Comme $M'$ est saturé, $M'/p^\tau M'$ est libre de rang $d'$ sur $O/p^\tau O$ : sa longueur est $e\,d'\,\tau$. L'application $p^\tau M'\to(P+p^\tau M)/P=Q_0$ a pour noyau $P\cap p^\tau M'=\Lambda'$, donc $p^\tau M'/\Lambda'$ s'injecte dans $Q_0$. D'où $\operatorname{len}(M'/\Lambda')=\operatorname{len}(M'/p^\tau M')+\operatorname{len}(p^\tau M'/\Lambda')\le e\,d'\tau+2\sigma\,e\,S\,d$. $\square$

*Remarques.* (1) Le produit $\prod_v(1+m\kappa_v)$ est la raison d'être des polynômes symétriques dans (I1) : le cran $k$ de la filtration coûte ce que coûtent les parties à $k+1$ orbites. (2) La borne obtenue est celle de [Ad, proposition 12.4], avec $d'\tau$ pour le sous-réseau ramifié ; la preuve formelle énonce la borne un peu plus faible $e\,d\,(\tau+2S\sigma)$ (deuxième clause de `admG1`), que celle-ci implique. La version fine est donc elle aussi une conséquence de l'énoncé certifié (I1)–(I2). (3) L'hypothèse $\sigma\le\frac12$ est assurée dans la preuve formelle par le choix des orbites retenues : elles ne le sont que si $\sigma\le x^{-\varepsilon}$.

**D'où viennent (I1) et (I2) (version 0.42).** (I2) est immédiat : $P$ contient $p^{\sum_vS_v}M$, son générateur d'indice $\emptyset$, et $\sum_vS_v\le|\mathcal V|S$. (I1) se déduit de l'énoncé certifié `RestWalk` par une marche sur les orbites, que voici.

*Ce que donne `RestWalk`.* Un système de réseaux $L(\sigma)$, indexé par les étiquetages $\sigma:\mathcal V\to\{\text{base},\text{boule},\text{dual}\}$, avec $L(\text{base partout})=M$, une uniformisante $\varpi$ avec $\varpi^2=p$, des entiers $t_v,D\ge0$, des opérateurs $y_v$ qui commutent, et pour toute orbite $v$ et tout contexte σ (on n'écrit que la case $v$) :

- (R1) $L(v{:}\text{dual})\subseteq L(v{:}\text{base})\subseteq L(v{:}\text{boule})$ ;
- (R2) $\varpi^{t_v}L(v{:}\text{boule})\subseteq L(v{:}\text{base})$ et $\varpi^{t_v}L(v{:}\text{base})\subseteq L(v{:}\text{dual})$ ;
- (R3) $y_v\,L(v{:}\text{boule})\subseteq L(v{:}\text{dual})$ ;
- (R4) *étape élémentaire* : pour toute partie non vide $B\subseteq\mathcal V$, en notant $L_B$ le réseau « dual sur $B$, base ailleurs », il existe $C_B\subseteq L_B$ fini, $|C_B|\le d\prod_{v\in B}\kappa_v$, avec
$$p^{D+1}L_B\ \subseteq\ \sum_{v\in B}y_v\big(L_B^{\,v:\text{boule}}\big)+\operatorname{span}C_B .$$

Conséquences immédiates : $L_B\subseteq M$ ; chaque $y_v$ préserve $M$, et préserve $L_B$ si $v\in B$ ; $\varpi^{2t_v}L_B^{\,v:\text{boule}}\subseteq L_B$ et $\varpi^{t_v}L_B^{\,v:\text{boule}}\subseteq L_{B\setminus v}$ ; $\varpi^{t_u}L_B\subseteq L_{B\cup u}$.

> **Lemme (marche).** Soient $m\ge1$, $\beta\ge0$, $n=|\mathcal V|$, $a_v=y_v^m$, $a_F=\prod_{v\in F}a_v$ et $\tau=\sum_vm(t_v+D+1)$. Il existe $C_\beta\subseteq M$ fini, $|C_\beta|\le d\,m^{\beta+1}e_{\beta+1}(\kappa)$, tel que
> $$p^{\tau}M\ \subseteq\ \sum_{A\subseteq\mathcal V,\ |A|\le\beta}a_{\mathcal V\setminus A}(M)\ +\ \operatorname{span}C_\beta .$$

*Démonstration.* Si $n\le\beta$ le terme $A=\mathcal V$ donne $M$. Sinon on ordonne les orbites, $v_1<\dots<v_n$. Un *état* est un couple $s=(B,\alpha)$ : $B$ une partie à $\beta+1$ éléments (les orbites en cours) et $\alpha\in[0,m)^B$ (leur avancement). Les orbites avant $\max B$ et hors de $B$ sont *finies* (ensemble $F$), celles après $\max B$ sont *intactes*. On pose
$$w(s)=\sum_{v\in B}\big(2(m-\alpha_v)-1\big)t_v+\sum_{u\ \text{intacte}}2m\,t_u,\qquad G(s)=\varpi^{w(s)}\,y^{\alpha}a_F\,(L_B),\qquad y^\alpha=\prod_{v\in B}y_v^{\alpha_v}.$$

*Départ.* $s_0=(\{v_1,\dots,v_{\beta+1}\},0)$. Par (R2), $\varpi^{\sum_{B}t_v}M\subseteq L_B$, donc $\varpi^{2m\sum_vt_v}M\subseteq G(s_0)$.

*Un pas.* Soit $g=\varpi^{w(s)}y^\alpha a_Fz$ avec $z\in L_B$. Par (R4), $p^{D+1}z=\sum_{v\in B}y_vb_v+c$, $b_v\in L_B^{\,v:\text{boule}}$, $c\in\operatorname{span}C_B$. Alors $p^{D+1}g$ est la somme de trois sortes de termes.

- *L'exception* $\varpi^{w(s)}y^\alpha a_Fc$, dans l'espace engendré par $E_s=\{\varpi^{w(s)}y^\alpha a_Fc':c'\in C_B\}\subseteq M$, qui a au plus $d\prod_{B}\kappa_v$ éléments.
- *Un pas intérieur*, si $\alpha_v+1<m$ : $\varpi^{2t_v}b_v\in L_B$, et le terme est dans $G(B,\alpha+e_v)$, dont le poids est $w(s)-2t_v$.
- *Une orbite finie*, si $\alpha_v+1=m$ : $z'=\varpi^{t_v}b_v\in L_{B\setminus v}$. S'il reste une orbite intacte, soit $u$ la première : $\varpi^{t_u}z'\in L_{B'}$ avec $B'=(B\setminus v)\cup u$, et le terme est dans $G(B',\alpha')$, de poids $w(s)-t_v-t_u$. S'il n'en reste pas, les orbites non finies forment $A=B\setminus v$, de cardinal β, et le terme est dans $a_{\mathcal V\setminus A}(M)$.

Chaque pas augmente de 1 l'avancement total $\sum_B\alpha_v+m|F|$, qui vaut au plus $nm-\beta-1$ dans un état. Après $nm-\beta$ multiplications par $p^{D+1}$, il ne reste que des termes finaux et des exceptions :
$$p^{(D+1)(nm-\beta)}\,\varpi^{2m\sum_vt_v}M\ \subseteq\ \sum_{|A|\le\beta}a_{\mathcal V\setminus A}(M)+\operatorname{span}\bigcup_sE_s .$$
L'exposant de $p$ est $(D+1)(nm-\beta)+m\sum_vt_v\le\tau$. Un état est déterminé par $B$ et $\alpha$ : il y en a $m^{\beta+1}$ par partie $B$, d'où $|C_\beta|\le\sum_{|B|=\beta+1}m^{\beta+1}d\prod_B\kappa_v=d\,m^{\beta+1}e_{\beta+1}(\kappa)$. $\square$

*Le lemme donne (I1).* On multiplie par $p^{\beta S}$. Pour $|A|\le\beta$, $p^{\beta S}a_{\mathcal V\setminus A}(M)\subseteq a_{\mathcal V\setminus A}\big(p^{\sum_{v\in A}S_v}M\big)\subseteq P$, puisque $S_v\le S$ ; c'est le générateur de $P$ d'indice $\mathcal V\setminus A$. Donc $p^{\tau+\beta S}M\subseteq P+\operatorname{span}C_\beta$. $\square$

*Lecture.* L'orbite $v$ paie $\varpi^{t_v}$ pour entrer (base vers dual), $\varpi^{2t_v}$ à chacun de ses $m-1$ pas intérieurs (boule vers dual) et $\varpi^{t_v}$ au dernier (boule vers base) : en tout $p^{mt_v}$. Chaque pas coûte aussi $p^{D+1}$. C'est la valeur de τ. Une exception ne se produit que si les $\beta+1$ orbites en cours échouent ensemble : d'où le produit $\prod_B\kappa_v$, puis le polynôme symétrique. Les orbites abandonnées sont payées plus tard par $p^{S}$.

**Comparaison avec la démonstration de l'export (version 0.43).** L'export déduit `walk_allBut_bound` d'un énoncé abstrait, `G0.WalkSharp` : un anneau commutatif, un module, des endomorphismes $y_v$ qui commutent, un système $L(\sigma)$ avec les inclusions (R1) à (R3) et quatre exposants par orbite, $a_v$ (boule vers base), $b_v$ (base vers dual), $c_v$ (boule vers dual) et $c_0$ (étape élémentaire). L'étape élémentaire n'y est demandée que pour $|B|=\beta+1$. La conclusion a deux clauses : (I1), avec $\sum_{|B|=\beta+1}m^{\beta+1}g_B$ exceptions et l'exposant $\sum_v\big(a_v+b_v+(m-1)c_v+mc_0\big)+\beta S$ ; et (I2). Sa démonstration (`G0.WalkSharpP.main`) est la marche ci-dessus :

| Ici | Dans l'export |
|------------------------------|------------------------------------------------|
| état $(B,\alpha)$, $\alpha\in[0,m)^B$ | `idx m B`, de cardinal $m^{|B|}$ (`card_idx`) |
| orbites finies, intactes | celles d'indice $<\max B$ hors de $B$ ; les autres hors de $B$ (`top`, `expo`) |
| poids $w(s)$ | `accT` : $b_u+\alpha_u(c_u+c_0)$ en cours, $a_u+b_u+(m-1)c_u+mc_0$ finie |
| départ | `enter_positionAt` : $\pi^{\sum_Bb_v}M\subseteq L_B$ |
| pas intérieur | `accT_step`, `expo_step` : coût $c_v+c_0$ |
| orbite finie, entrée de la suivante | `accT_move`, `expo_move` : coût $a_v+c_0$, puis $b_w$ pour $w$ d'indice $\max B+1$ |
| arrêt, borne de l'exposant | `accT_stop_le`, `accT_le` |
| décompte des exceptions | réunion sur les états (`Finset.card_biUnion_le`) |

Deux écarts, sans effet. L'export compte $c_0$ pour $nm$ pas, alors que la marche en fait au plus $nm-\beta$. Il garde un exposant $c_v$ propre au passage de la boule au dual, que j'obtiens en composant (R2) : $c_v=a_v+b_v$. L'export l'applique avec $a_v=b_v=t_v$, $c_v=2t_v$ et $c_0=2(D+1)$, en puissances de $\varpi$ : l'exposant est $2\tau+\beta\cdot2S$, celui de `walk_clause`.

**Ce qui reste admis ici.** L'énoncé `RestWalk` : l'existence du système de réseaux avec (R1) à (R4). Il est certifié (`restWalk_of_concrete`, à partir de l'énoncé local `JLocal` ; carnet, E104). Le lemme de la marche ci-dessus redonne la conclusion de `walk_clause` avec ses constantes, et la démonstration de l'export est la même marche (version 0.43).

## B.2 Le discriminant d'un réseau projeté (D22)

C'est le mécanisme par lequel une congruence entre formes relevées et formes parasites entre dans la pente de la cible, donc dans la ligne A4.

**Cadre.** Soit $F$ un corps de nombres muni d'une involution $x\mapsto\bar x$ (éventuellement triviale), $(V,h)$ un espace hermitien non dégénéré de dimension finie sur $F$. Un *réseau* de $V$ est un sous-$\mathcal O_F$-module de type fini qui engendre $V$ ; son dual est $A^\#=\{v\in V:h(v,a)\in\mathcal O_F\ \forall a\in A\}$. Pour une place finie $w$ et deux réseaux $A,B$ d'un même espace, on pose
$$[A:B]_w=\operatorname{len}_w\frac{A}{A\cap B}-\operatorname{len}_w\frac{B}{A\cap B},\qquad\operatorname{disc}_w(A)=[A:A^\#]_w .$$
Pour tout réseau $N\subseteq A\cap B$, $[A:B]_w=\operatorname{len}_w(A/N)-\operatorname{len}_w(B/N)$ ; d'où l'additivité $[A:B]_w+[B:C]_w=[A:C]_w$, et $[A:B]_w\ge0$ si $B\subseteq A$.

Soit $W\subseteq V$ un sous-espace sur lequel $h$ est non dégénérée, π la projection orthogonale sur $W$, et $M$ un réseau de $V$. On pose
$$\Pi=\pi(M),\qquad\Pi^\circ=M\cap W,\qquad\Pi^\#=\text{dual de }\Pi\text{ dans }W .$$

> **Proposition.** (i) Π est un réseau de $W$, $\Pi^\circ\subseteq\Pi$, et $\Pi^\#=M^\#\cap W$.
> (ii) Pour toute place finie $w$ : $\operatorname{disc}_w(\Pi)=\operatorname{len}_w(\Pi/\Pi^\circ)+[\Pi^\circ:\Pi^\#]_w$.
> (iii) Si un entier $a\ge1$ vérifie $aM\subseteq M^\#$, alors $[\Pi^\circ:\Pi^\#]_w\le\dim W\cdot v_w(a)$. En particulier, si $M$ est unimodulaire, $\operatorname{disc}_w(\Pi)=\operatorname{len}_w(\Pi/\Pi^\circ)$.

*Démonstration.* (i) $\pi(M)$ est de type fini et engendre $\pi(V)=W$. La projection fixe $W$, donc $\Pi^\circ=\pi(\Pi^\circ)\subseteq\Pi$. Pour $v\in W$ et $a\in M$, $a-\pi(a)$ est orthogonal à $W$, donc $h(v,\pi(a))=h(v,a)$ : ainsi $h(v,\Pi)\subseteq\mathcal O_F$ si et seulement si $v\in M^\#$.

(ii) Par additivité, $[\Pi:\Pi^\#]_w=[\Pi:\Pi^\circ]_w+[\Pi^\circ:\Pi^\#]_w$, et $[\Pi:\Pi^\circ]_w=\operatorname{len}_w(\Pi/\Pi^\circ)$ puisque $\Pi^\circ\subseteq\Pi$.

(iii) Si $aM\subseteq M^\#$, alors $a\Pi^\circ\subseteq M^\#\cap W=\Pi^\#$. Donc $[\Pi^\circ:\Pi^\#]_w=[\Pi^\circ:a\Pi^\circ]_w-[\Pi^\#:a\Pi^\circ]_w\le[\Pi^\circ:a\Pi^\circ]_w=\dim W\cdot v_w(a)$, car $\Pi^\circ$ est de rang $\dim W$. $\square$

**Le module de congruences.** Supposons qu'un anneau commutatif $\mathbb T$ d'endomorphismes de $V$, stable par adjonction, préserve $M$ et agisse de façon semi-simple, et que, après extension des scalaires à un corps de décomposition $K$, $W\otimes K$ soit la somme $V_G$ des espaces propres d'un ensemble $G$ de systèmes propres. Alors $W^\perp\otimes K=V_{X\setminus G}$ : en effet $W^\perp$ est stable par $\mathbb T$ (si $u\perp W$ et $t\in\mathbb T$, $h(v,tu)=h(t^*v,u)=0$ pour $v\in W$), le projecteur sur $W$ parallèlement à $W^\perp$ commute donc à $\mathbb T$ et préserve chaque espace propre, et les dimensions concordent. Par conséquent $\pi$ est le projecteur spectral $\pi_G$, et
$$\Pi/\Pi^\circ=\pi_GM\big/(M\cap V_G)$$
est le **module de congruences** de $G$ dans $M$ : il mesure les dénominateurs du projecteur sur les formes relevées. Sur $M=\mathbb Z^2$, avec l'échange des coordonnées et $W=\mathbb Q(1,1)$ : $\Pi=\frac12\mathbb Z(1,1)$, $\Pi^\circ=\Pi^\#=\mathbb Z(1,1)$, et $\operatorname{disc}_2(\Pi)=1$, qui est la congruence $1\equiv-1\pmod2$ entre les deux valeurs propres.

**Ce que cela donne pour la preuve.** La proposition dit que le discriminant local du réseau des formes relevées dépasse celui qu'on attendrait d'exactement la longueur du module de congruences, à un terme d'autodualité près. Dans la preuve formelle, c'est l'inégalité « indice local ≤ défaut + rang × (valuations) » (`DefFam.jw_le`, C34), et ces indices figurent dans la borne de la pente du réseau dual de la cible (`IndefSide.boundsMu`, C32) : une congruence relève le plafond de l'inégalité de pentes. Il reste à déplier les objets de Lean pour passer de « même forme » à « même énoncé » (▢ 6).

## B.3 La pente moyenne (D15) et la compression des colonnes (D16)

C'est la ligne A3.

**Rappels sur les pentes.** Soit $F$ un corps de nombres. Un réseau hermitien $L$ sur $F$, de rang $r$, a un degré d'Arakelov $\widehat{\deg}L$ et une pente $\mu(L)=\widehat{\deg}L/(r[F:\mathbb Q])$. On note $\lambda_1(L)\ge\dots\ge\lambda_r(L)$ ses pentes de Harder–Narasimhan, répétées selon les rangs ; leur moyenne est $\mu(L)$, $\lambda_1=\mu_{\max}$, $\lambda_r=\mu_{\min}$. Pour tout réel $a$, il existe un sous-réseau saturé $L_{\ge a}$ de rang $\#\{i:\lambda_i(L)\ge a\}$ tel que : tout quotient non nul de $L_{\ge a}$ a une pente $\ge a$, et tout sous-réseau non nul de $L/L_{\ge a}$ a une pente $<a$ (sous-réseaux et quotients munis des métriques induites et quotients). Pour une application linéaire non nulle $B:L_F\to L'_F$, on pose $\operatorname{ht}(B)=\frac1{[F:\mathbb Q]}\sum_{\sigma:F\hookrightarrow\mathbb C}\log\|B_\sigma\|_{\rm op}$. Si $B(L)\subseteq L'$ et si $B$ induit un isomorphisme de $L_F$ sur $L'_F$, alors $\mu(L)\le\mu(L')+\operatorname{ht}(B)$ : c'est l'inégalité de Hadamard appliquée à $\det B$, entier aux places finies. *(Références : Bost ; Chen. Dans la convention de la preuve formelle, pentes et hauteurs sont doublées ; les énoncés sont les mêmes.)*

> **Lemme 1 (transport des filtrations).** Soient $N$, $C$ deux réseaux hermitiens, $B:N_F\to C_F$ avec $B(N)\subseteq C$ et $\operatorname{ht}(B)\le h$ si $B\ne0$. Alors $B(N_{\ge a+h})\subseteq C_{\ge a}$ pour tout réel $a$.

*Démonstration.* Soit $I$ l'image de $N_{\ge a+h}$ dans $C/C_{\ge a}$. Si $I\ne0$, soit $L$ le quotient de $N_{\ge a+h}$ par le noyau, muni de la métrique quotient : $\mu(L)\ge a+h$. L'application induite $L\to I$ est un isomorphisme sur les espaces vectoriels, entière, de norme au plus $\|B_\sigma\|_{\rm op}$ en chaque plongement. Donc $\mu(I)\ge\mu(L)-\operatorname{ht}(B)\ge a$, ce qui contredit la propriété des sous-réseaux de $C/C_{\ge a}$. $\square$

> **Lemme 2 (comptage des directions manquées).** Soient $A_u:\mathbb C^{d_u}\to\mathbb C^{D'}$, $u\in\mathcal W$, des matrices, $\Delta=\sum_ud_u$, $Q=\sum_uA_uA_u^*$. Supposons, pour $0\le e\le\frac14$ et $\eta\ge0$,
> $$\sum_u\|A_u^*A_u-\mathrm{Id}\|_{HS}^2\le e\,\Delta,\qquad\operatorname{tr}(Q^2)\le(1+\eta)\frac{(\operatorname{tr}Q)^2}{D'} .$$
> Alors, pour des sous-espaces $V_u\subseteq\mathbb C^{d_u}$, avec $\mathfrak p=\frac1\Delta\sum_u\operatorname{codim}V_u$ :
> $$\frac1{D'}\operatorname{codim}\Big(\sum_uA_uV_u\Big)\ \le\ \eta+4\sqrt e+4\mathfrak p .$$

*Démonstration.* Soit $P$ le projecteur orthogonal sur $(\sum_uA_uV_u)^\perp$, $y=\operatorname{tr}P/D'$ et $t=\operatorname{tr}Q$. Écrivons $A_u^*A_u=\mathrm{Id}+E_u$.

*Taille de $t$.* $|t-\Delta|=|\sum_u\operatorname{tr}E_u|\le\sum_u\sqrt{d_u}\,\|E_u\|_{HS}\le\sqrt\Delta\sqrt{e\Delta}=\Delta\sqrt e$, donc $t\ge\Delta/2$.

*Majoration de $\operatorname{tr}(PQ)$.* Comme $PA_u$ s'annule sur $V_u$, $\operatorname{tr}(PA_uA_u^*)=\|PA_u\|_{HS}^2\le\|A_u|_{V_u^\perp}\|_{HS}^2=\operatorname{codim}V_u+\operatorname{tr}(E_u|_{V_u^\perp})\le c_u+\sqrt{c_u}\,\|E_u\|_{HS}$, avec $c_u=\operatorname{codim}V_u$. En sommant et par Cauchy–Schwarz, $\operatorname{tr}(PQ)\le\Delta(\mathfrak p+\sqrt{\mathfrak pe})$.

*Minoration de $\operatorname{tr}(PQ)$.* $\|Q-\frac t{D'}\mathrm{Id}\|_{HS}^2=\operatorname{tr}(Q^2)-\frac{t^2}{D'}\le\eta\frac{t^2}{D'}$, donc $\operatorname{tr}(PQ)\ge\frac t{D'}\operatorname{tr}P-\|P\|_{HS}\,\|Q-\frac t{D'}\mathrm{Id}\|_{HS}\ge t\,(y-\sqrt{\eta y})$.

*Conclusion.* $y-\sqrt{\eta y}\le\frac\Delta t(\mathfrak p+\sqrt{\mathfrak pe})\le2\mathfrak p+2\sqrt e$, puisque $\mathfrak p\le1$. Avec $2\sqrt{\eta y}\le y+\eta$, il vient $\frac y2\le\frac\eta2+2\mathfrak p+2\sqrt e$. $\square$

La seconde hypothèse dit que $Q$ est presque scalaire : $\operatorname{tr}(Q^2)\ge(\operatorname{tr}Q)^2/D'$ toujours, avec égalité exactement quand $Q$ est un multiple de l'identité. Les images des $A_u$ remplissent alors $\mathbb C^{D'}$ presque uniformément, et retirer une proportion $\mathfrak p$ des directions sources ne peut faire manquer qu'une proportion $O(\mathfrak p)$ des directions cibles.

> **Théorème (pente moyenne).** Soient $N_u$, $u\in\mathcal W$, et $C$ des réseaux hermitiens sur $F$, de rangs $d_u$ et $D$, et $B_u:(N_u)_F\to C_F$ avec $B_u(N_u)\subseteq C$ et $\operatorname{ht}(B_u)\le h_u$ si $B_u\ne0$. Supposons qu'en un plongement complexe il existe $D'\ge D$, une surjection $\rho:\mathbb C^{D'}\to C\otimes\mathbb C$, des isomorphismes $J_u:\mathbb C^{d_u}\to N_u\otimes\mathbb C$ et des matrices $A_u$ vérifiant les hypothèses du lemme 2, avec $\rho A_u=B_uJ_u$. Posons $\delta=1-D/D'$, $s=\frac1\Delta\sum_ud_u(\mu(N_u)-h_u)$, $U=\max_u(\mu_{\max}(N_u)-h_u)-s$, et soit $H\ge s-\mu_{\min}(C)$, $H\ge0$. Alors
> $$s-\mu(C)\ \le\ \frac{(\eta+4\sqrt e)\,H+4\min\{U,H\}}{1-\delta}.$$

*Démonstration.* Posons $a_{u,i}=\lambda_i(N_u)-h_u$ ; la moyenne des $a_{u,i}$ sur les $\Delta$ couples $(u,i)$ est $s$. Pour $t\ge0$, soit $\mathfrak p(t)=\frac1\Delta\#\{(u,i):a_{u,i}<s-t\}$.

*À un seuil $t$ fixé.* Soit $V_u=J_u^{-1}\big((N_u)_{\ge s-t+h_u}\otimes\mathbb C\big)$, de codimension $\#\{i:a_{u,i}<s-t\}$. Par le lemme 1, $\rho(A_uV_u)=B_u\big((N_u)_{\ge s-t+h_u}\big)\otimes\mathbb C\subseteq C_{\ge s-t}\otimes\mathbb C$. Une surjection n'augmente pas la codimension : $D-\operatorname{rang}C_{\ge s-t}\le\operatorname{codim}\sum_uA_uV_u$. Par le lemme 2,
$$\frac1D\#\{i:\lambda_i(C)<s-t\}\le\frac{D'}D\big(\eta+4\sqrt e+4\mathfrak p(t)\big)=\frac{\eta+4\sqrt e+4\mathfrak p(t)}{1-\delta}.$$
*On intègre en $t$.* Toutes les pentes de $C$ sont $\ge s-H$, donc $(s-\lambda_i(C))_+=\int_0^H\mathbf 1_{\lambda_i(C)<s-t}\,dt$. D'autre part $\int_0^H\mathfrak p(t)\,dt\le\frac1\Delta\sum_{u,i}(s-a_{u,i})_+=\frac1\Delta\sum_{u,i}(a_{u,i}-s)_+\le U$, l'égalité centrale parce que la moyenne des $a_{u,i}$ est $s$ ; et cette intégrale est aussi $\le H$. Donc
$$s-\mu(C)=\frac1D\sum_i\big(s-\lambda_i(C)\big)\le\frac1D\sum_i\big(s-\lambda_i(C)\big)_+\le\frac{(\eta+4\sqrt e)H+4\min\{U,H\}}{1-\delta}.\ \square$$

*Comparaison avec l'énoncé certifié.* La preuve formelle démontre (`TheoremF`, C26) la même conclusion avec le reste $\log|\mathcal W|+\frac{4U\log(1+H/U)+(\eta+4\sqrt e)H}{1-\delta}$. Les hypothèses sont les mêmes, ligne pour ligne (carnet, E26). Le théorème ci-dessus, qui est [Ad, théorème 13.4], n'est donc pas certifié sous cette forme ; mais il est démontré ici en entier à partir des rappels sur les pentes, et il suffit à la partie A : dans D6, on peut remplacer $e_3$ par $\frac{4\bar U+(\eta_F+4\sqrt{e_F})x^{c_{HH}}b}{1-\delta}$, plus petit que celui de D6, et D8a vaut a fortiori.

**La compression (D16).** Les matrices $A_u$ viennent de colonnes « complètes » de périodes de Bessel, dont on ne retient qu'une partie.

> **Lemme 3.** Soient $P_u:\mathbb C^{n_u}\to\mathbb C^{D'}$ des matrices, $K_{uw}=P_u^*P_w$, $\Delta_S=\sum_un_u$, et supposons, pour un réel $D^*>0$ et $\tau,\alpha,\beta\ge0$ :
> $$\sum_u\|K_{uu}-\mathrm{Id}\|_{HS}^2\le\tau^2\Delta_S,\qquad\sum_{u\ne w}\|K_{uw}\|_{HS}^2\le(1+\alpha)\frac{\Delta_S^2}{D^*},\qquad D'\le(1+\beta)D^* .$$
> Soient $V_u:\mathbb C^{d_u}\to\mathbb C^{n_u}$ des isométries, $A_u=P_uV_u$, $\Delta=\sum_ud_u$, $\vartheta=\Delta/\Delta_S$, $\lambda=D^*/\Delta_S$, et $e=\tau^2/\vartheta\le\frac14$. Alors les $A_u$ vérifient les hypothèses du lemme 2 avec ce $e$ et
> $$1+\eta=\frac{1+\beta}{(1-\sqrt e)^2}\Big(\frac{1+\alpha}{\vartheta^2}+\frac{\lambda(1+\sqrt e)^2}{\vartheta}\Big).$$

*Démonstration.* $A_u^*A_w=V_u^*K_{uw}V_w$, et la compression par des isométries diminue la norme de Hilbert–Schmidt ; de plus $V_u^*V_u=\mathrm{Id}$. Donc $\sum_u\|A_u^*A_u-\mathrm{Id}\|_{HS}^2\le\sum_u\|K_{uu}-\mathrm{Id}\|_{HS}^2\le\tau^2\Delta_S=e\,\Delta$. Ensuite $\operatorname{tr}(Q^2)=\sum_{u,w}\|A_u^*A_w\|_{HS}^2$. Les termes diagonaux : par l'inégalité triangulaire sur les matrices diagonales par blocs, $\big(\sum_u\|A_u^*A_u\|_{HS}^2\big)^{1/2}\le\sqrt\Delta+\sqrt{e\Delta}$. Les termes croisés sont au plus $(1+\alpha)\Delta_S^2/D^*$. Enfin $\operatorname{tr}Q\ge\Delta(1-\sqrt e)$ (preuve du lemme 2). Donc
$$\frac{D'\operatorname{tr}(Q^2)}{(\operatorname{tr}Q)^2}\le\frac{(1+\beta)D^*}{\Delta^2(1-\sqrt e)^2}\Big((1+\sqrt e)^2\Delta+(1+\alpha)\frac{\Delta_S^2}{D^*}\Big),$$
qui est la formule annoncée. $\square$

Si $\tau,\alpha,\beta$ et $1-\vartheta$ sont $o(\sigma)$ et $\lambda\le\sigma$ pour un petit paramètre σ, alors $\eta\le\lambda+o(\sigma)$ et $\sqrt e=o(\sigma)$ : avec $H\le b/\sigma$, le terme $(\eta+4\sqrt e)H$ du théorème est $O(b)$.

**Ce qui reste admis pour A3.** Les trois bornes du lemme 3 pour les périodes de Bessel de la chaîne, avec $\sigma=x^{-C_H}$ : c'est le théorème S (`LinkS_at`, C27). L'existence de ρ et des $J_u$ avec $\rho A_u=B_uJ_u$ à un scalaire non nul près : c'est l'identité de Bessel (`BesselId`, C28). L'intégralité $B_u(N_u)\subseteq C$ et la hauteur $\operatorname{ht}(B_u)\le h_u$ : ce sont deux clauses du lien de division (C12). Et la borne $H\le x^{C_H}b$ (A3′).

## B.4 La somme de premiers contre le gain (D13, ligne A1)

La ligne A1 dit que la somme de premiers $S$ ne dépasse le gain Γ de la chaîne que d'une perte $O(n_Tmb)$. Dans la preuve formelle, elle se décompose en deux étages : une inégalité **par premier**, qui vient de la chaîne, et une **comptabilité** de théorie analytique élémentaire, qui est rédigée ici. Le module correspondant de l'export (`DeficitSplitLemmas`, `SmallOrderPrimeLosses`) est de taille humaine : 56 déclarations en propre pour le lemme abstrait.

**Cadre.** $\mathcal P$ est un ensemble fini de premiers impairs (les premiers inertes de D5a jusqu'à la borne $N$), $J=\{1,\dots,m\}$ l'ensemble des relèvements, $T$ celui des colonnes, $a>0$ une taille avec $0\le a_t\le a(1+\vartheta)$, $0\le\vartheta\le\frac12$. Pour $p\in\mathcal P$, $j\in J$, $t\in T$, soit
$$F_{jt}(p)=\sum_{i\in I_{jtp}}\Big(\frac{a_t}{p^i}-w_{jtp}(i)\Big)_+,\qquad F(p)=\sum_{j,t}F_{jt}(p),$$
où $I_{jtp}$ est un ensemble d'entiers **impairs** et $w_{jtp}(i)\ge w''>0$. Dans D5a, $I_{jtp}=\{i\le N:i\sigma_p\notin\Phi\}$, formé d'impairs puisque $\sigma_p\notin\Phi$ et que Φ est d'indice 2, et $w_{jtp}(i)=w_j(p_t(i\sigma_p))$. De même $R_d=\sum_{j,t}\log d\sum_{i\in I^d_{jt}}(a_t/d^i-w^d_{jt}(i))_+$ avec $i\ge1$. Ainsi $S=\sum_{p\in\mathcal P}2\log p\,F(p)+R_d$.

**Le gain.** Γ est une somme sur les places finies $w$ du corps des coefficients : $\Gamma=2\sum_w\ell_w\big(\sum_jg_j(w)-\tau_w\big)$, où $\ell_w=e_w\log\mathrm N\mathfrak p_w/[F:\mathbb Q]$. La *règle des unités* (`UnitRule`) dit trois choses : $\sum_{w\mid p}\ell_w=\log p$ pour $p\in\mathcal P$ ; $g_j(w)=g_j(p)$ et $\tau_w=\tau_p$ ne dépendent que du premier $p\in\mathcal P$ sous $w$ ; et $g_j(w)=\tau_w=0$ si $w$ n'est au-dessus d'aucun $p\in\mathcal P$. Donc
$$\Gamma=2\sum_{p\in\mathcal P}\log p\,\Big(\sum_jg_j(p)-\tau_p\Big),\qquad S-\Gamma=\sum_{p\in\mathcal P}2\log p\cdot\mathrm{def}(p)+R_d,\quad\mathrm{def}(p)=F(p)-\Big(\sum_jg_j(p)-\tau_p\Big).$$
C'est (12.2) de [Ad] : $g_j(p)$ est la divisibilité acquise au $j$-ième relèvement, $\tau_p$ la profondeur payée à la source (B.1).

**Quatre classes de premiers.** Chaque $p\in\mathcal P$ est d'une des classes *servi*, *haut*, *premier genre*, *second genre* (`PClass`).

- (S) Si $p$ est servi : $p\le X''$, et il existe $T_p\subseteq T$ et des pertes $\mathrm{lo}_p,\mathrm{fl}_p$ avec
  $$\sum_j\sum_{t\in T_p}\big(F_{jt}(p)-\mathrm{lo}_p\big)-m\,\mathrm{fl}_p\ \le\ \sum_jg_j(p)-\tau_p .$$
- (N) Sinon $g_j(p)=0$ pour tout $j$ et $\tau_p=0$ : la chaîne n'est pas utilisée en $p$. Si $p$ est haut, $p>X''$, où $X''w''=a$.

> **Lemme 1 (partage).** $\mathrm{def}(p)\le\sum_j\sum_{t\notin T_p}F_{jt}(p)+m\,|T_p|\,\mathrm{lo}_p+m\,\mathrm{fl}_p$ si $p$ est servi, et $\mathrm{def}(p)=F(p)$ sinon.

*Démonstration.* On coupe la somme sur $t$ selon $T_p$ et l'on applique (S) ; le second cas est (N). $\square$

> **Lemme 2 (bornes triviales).** (i) $F_{jt}(p)\le\frac43\frac{a_t}p$, donc $2\log p\,F_{jt}(p)\le4a\frac{\log p}p$. (ii) Le terme en $d$ de $R_d$ pour $(j,t)$ est $\le2a\frac{\log d}d$ si $d\ge4$. (iii) Pour tout $(j,t)$ : $\sum_{p\ \text{haut}}2\log p\,F_{jt}(p)\le2\log(2X'')\,(a\vartheta^2+w''\vartheta)$.

*Démonstration.* (i) $\sum_{i\ \text{impair}}p^{-i}=\frac p{p^2-1}\le\frac4{3p}$ pour $p\ge2$, et $a_t\le\frac32a$. (ii) $\sum_{i\ge1}d^{-i}=\frac1{d-1}\le\frac4{3d}$. (iii) Un terme est non nul seulement si $p^i<a_t/w''\le X''(1+\vartheta)$ ; comme $p>X''\ge2$, cela force $i=1$ et $X''<p\le X''(1+\vartheta)$. Il y a au plus $X''\vartheta+1$ tels entiers, chaque terme vaut au plus $a_t/p-w''\le w''\vartheta$, et $\log p\le\log(2X'')$. Le produit est $2\log(2X'')(X''\vartheta+1)w''\vartheta$. $\square$

En réunissant les deux lemmes :
$$S-\Gamma\ \le\ \underbrace{\sum_{p\ \text{servi}}2\log p\,\big(m|T_p|\mathrm{lo}_p+m\,\mathrm{fl}_p\big)}_{\text{pertes de la chaîne}}+4am\underbrace{\sum_{p\ \text{servi}}\frac{\log p}p\,|T\setminus T_p|}_{\text{colonnes mauvaises}}+4amn_T\underbrace{\sum_{p\ \text{1er ou 2nd genre}}\frac{\log p}p}_{\text{premiers écartés}}+mn_T\Big(2\log(2X'')(a\vartheta^2+w''\vartheta)+\frac{2a\log d}d\Big).\tag{4}$$

**Ce qui rend chaque terme petit.** On vise $O(n_Tmb)$, avec $a\asymp xb$ : il faut donc que chaque somme en $\frac{\log p}p$ soit $O(1/x)$. Les hypothèses certifiées (`PrimeClassLossHypotheses`, `WindowsD`) sont :

| Terme de (4) | Hypothèse | Ce qu'elle dit |
|--------------|----------------------------------------|-----------------------------------------------|
| second genre | $\sum_p\frac{\log p}p\big(2\cdot\mathbf 1_{\sigma_p>\theta}+4\sigma_p\big)\le x^{-9}$, et $p$ du second genre $\Rightarrow\sigma_p>\theta$ | les premiers où la part de Hecke $\sigma_p=m\sum_v\kappa_v$ est trop grande pour B.1 sont rares |
| premier genre | $p\le\max(Y,X'')$ et l'ordre de $h_p$ dans $H$ est $<x^{\varepsilon/4}$ ; ou $p\ge p_0$ et une puissance $p^i$ est à $\rho\le x^{-2}$ près de $X'$ | premiers d'ordre petit ([Ad], proposition 12.1) ; premiers dont une puissance tombe sur la frontière épais/mince |
| colonnes mauvaises | $\sum_p\frac{\log p}p\,\#\{t:\mathrm{BAD}(p,t)\}\le n_Tx^{-2+\varepsilon}$, et $t\notin T_p\Rightarrow\mathrm{BAD}(p,t)$ | pour un premier servi, presque toutes les colonnes sont bonnes |
| haut, $d$ | $\vartheta\le1/x$, $d\ge x^2$ | — |

Pour le premier genre, la borne certifiée (`FirstKindBucket`) est : si $s$ est un ensemble de premiers impairs dont chacun est soit $\le Y$ avec $h_p$ d'ordre $\le J_0$ dans le groupe cyclique d'ordre $2^e$, soit $\ge p_0$ et dans l'un de $I_0$ intervalles $[P_i(1-c),P_i(1+c)]$ avec $P_i\le X'$, alors
$$\sum_{p\in s}\frac{\log p}p\le C\,\frac{J_0\log^2(2^eY)}{2^e}+I_0\Big(4c+\frac1{p_0}\Big)\log(2X').$$
Le premier terme est la somme sur les entiers de $J_0$ classes modulo $2^e$, comme dans [Ad] ; avec $2^e\ge x^2$ et $J_0<x^{\varepsilon/4}$ il est $\ll x^{-2+\varepsilon}$. Le second compte les entiers d'un intervalle court.

**Les pertes de la chaîne.** Pour un premier servi, la preuve formelle impose $\mathrm{fl}_p\le C f\big(N^2\log_pa+\log_p^2a\big)$ et $\mathrm{lo}_p\le C\,S_k\log_p(2a)+\mathbf 1_{p<X'}\big(Q(p)+C\,l_x\big(\frac{L_aa}{pk}+r(p)\big)\big)$, avec $Q(p)=Q_1$ ou $Q_2$ selon que $p<p_0$ ou non, et $r(p)=a\,p^{-L_1(p)}$ ou $a/p^2$ de même. Les sommes sur $p$ sont alors élémentaires (`FloorBucket`, `CpBucket`, `PrBucket`, `OrBucket`) :

- $\sum_p2\log p\cdot Cf(N^2\log_pa+\log_p^2a)\le2Cf\,X''\,(N^2\log a+2\log^2a)$, puisque $\log p\cdot\log_pa=\log a$, $1/\log p\le2$, et qu'il y a au plus $X''$ premiers servis ;
- $\sum_p2\log p\cdot C\,S_k\log_p(2a)\le2C\,S_k\log(2a)\,X''$, de même ;
- $\sum_{p<X'}2\log p\,Q(p)\le2\log4\,(p_0Q_1+X'Q_2)$, par $\sum_{p<y}\log p\le y\log4$ ;
- $\sum_{p<X'}2\log p\cdot C\,l_x\big(\frac{L_aa}{pk}+r(p)\big)\le2C\,l_x\,a\Big(\big(\frac{L_a}k+\frac1{K_0}\big)(\log X'+\log4)+\frac{2(\log(p_0-1)+1)}{p_0-1}\Big)$, par $\sum_{p<y}\frac{\log p}p\le\log y+\log4$, l'hypothèse $p^{L_1(p)-1}\ge K_0$ pour $p<p_0$, et $\sum_{p\ge p_0}\frac{\log p}{p^2}\le\frac{\log(p_0-1)+1}{p_0-1}$.

La perte $\mathrm{fl}_p$ a exactement la forme de la perte de chiffres Δ du théorème du gain tronqué ([Ad], § 9.1 : $r_1d_p(\alpha_s)+r_0r_1d_p(B_s)+d_p(\alpha_s)^2$, avec $d_p(n)=1+\lfloor\log_pn\rfloor$). Les composantes de $\mathrm{lo}_p$ sont identifiées en B.5.

**Conclusion certifiée.** Sous ces hypothèses et les fenêtres de tailles (`WindowsD`), pour $x$ assez grand (`LossBoundsEventually`) :
$$S-\Gamma\le(3C+13)\,n_Tmb,\qquad\sum_p\log p\cdot\mathrm{io}_p\le n_Tmb .$$
C'est la ligne A1 avec $e_L=0$ : l'exposant $e_L$ de la partie A est nul dans la preuve formelle (`lossF_of_7 : … → LossFS Fm 0`). La seconde inégalité se démontre en une ligne : la perte d'indice vérifie $\mathrm{io}_p\le2\sigma_p\cdot\frac{2mn_Ta}p$ (hypothèse certifiée ; elle a la forme du $2S\sigma$ de B.1 avec $S\le2mn_Ta/p$, lecture non vérifiée), donc $\sum_p\log p\cdot\mathrm{io}_p\le mn_Ta\sum_p\frac{\log p}p4\sigma_p\le mn_Ta\,x^{-9}\le n_Tmb$.

**Ce qui est démontré ici, et ce qui reste admis.** Sont démontrés : le partage (4) ; les bornes du lemme 2 ; les quatre sommes de pertes ; la borne de la perte d'indice. Sont admis :

- l'inégalité (S) par premier servi : elle est lue à sa source et réduite à une comparaison par orbite en B.5 ; contrairement à ce que je supposais, elle ne fait pas intervenir la chaîne, seulement la formule du gain ;
- les quatre hypothèses de rareté du tableau, fournies par `loss_setting_family` à partir de `ChosenTT`, `ChosenBadp` et `LinkG` ;
- la borne du premier genre ;
- *(version 0.42)* l'arithmétique finale est refaite ci-dessous ; des hypothèses de rareté, il restait admis l'existence du vecteur de poids et le choix des colonnes ; *(version 0.43)* la première est démontrée plus bas, à partir de la clause de moyenne du théorème I ; *(version 0.44)* le second l'est aussi, d'après [Ad1], proposition 5.20.

**Le décompte $3C+13$ (version 0.42).** Les tailles sont explicites dans l'export (`LErr`, `PrimeWindowSizeBounds.Par`) :
$$b=e^{x^{\varepsilon}},\quad a=xb,\quad X'=e^{x^{\varepsilon/3}},\quad b'=\frac a{X'},\quad w''=\frac{b'}{xn},\quad X''=\frac a{w''}=xnX',\quad\delta_1=x^{-\varepsilon/8},\quad\theta=x^{-\varepsilon}.$$
L'unité est $U=n_Tmb$, et l'on pose $\sigma=100K\,x^{4\varepsilon-1}$. Les paramètres abstraits sont $f=2n$, $S_k=S_c+k+\eta$, $l_x=\log x$, $Q_1=C\,r_G\,b'\log x$, $Q_2=C\big(\frac{b'}x+\eta+S_c+\frac{(w''+t)\log x}{\delta_1}\big)+b^{o(1)}$, $J_0=\lfloor x^{\varepsilon/4}\rfloor$, $I_0=\lfloor x^{\varepsilon/3}\rfloor$.

*Fenêtres* (`Windows`, avec $0<\varepsilon\le1$, $e\ge0$, $K\ge1$) : $x^2\le2^{e_2}\le n\le x^e$ ; $x^2\le k\le x^e$ ; $N,t,r_G\le x^e$ ; $x^4+1\le p_0\le x^e$ ; $L_a\le x^{2\varepsilon}$ ; $S_c,\eta\le e^{x^{\varepsilon/4}}$ ; $\rho\le x^{-2}$ ; $\vartheta\le x^{-1}$ ; $K_0,d\ge x^2$ ; $C,C_{\rm ord}\le K$ ; $1\le Y\le2X'$ ; $b^{o(1)}\le\sqrt b$.

*« $x$ assez grand »* (`LargeX`) : (L1) $100K\,x^{4\varepsilon}\le x$, soit $\sigma\le1$ ; (L2) $100K\,x^{4e+4}\le X'$ ; (L3) $100K\,x^{4e+4}X'e^{x^{\varepsilon/4}}\le\sqrt b$. De (L2) on tire $4(e+1)\log x+\log100\le x^{\varepsilon/3}$, donc $\log x\le\frac14x^{\varepsilon/3}$.

La majoration (4), jointe aux quatre sommes de pertes, est une somme de onze termes (`tDetD`). Chacun est comparé à $\sigma U=100K\,x^{4\varepsilon-2}\cdot n_Tma$.

| Terme | Origine dans (4) | Valeur, divisée par $n_Tma$ | Majoration |
|----------|----------------------|------------------------------------------|----------------------------|
| `tFloors` | $\mathrm{fl}_p$ | $2Cf\,\frac{nX'}b\,(N^2\log a+2\log^2a)$ (sans le facteur $n_T$) | $40K\,x^{4e+2}X'/b\le x^{-2}$, par (L3) et $\log a\le2x$ |
| `tCp` | $\mathrm{lo}_p$, première | $2C\,S_k\log(2a)\,\frac{nX'}b$ | $18K\,x^{2e+1}X'e^{x^{\varepsilon/4}}/b\le x^{-2}$, par (L3) |
| `tPrLow` | $\mathrm{lo}_p$, $p<p_0$ | $2\log4\cdot p_0\,C\,r_G\log x/X'$ | $2{,}8K\,x^{2e+1}/X'\le x^{-2}$, par (L2) |
| `tPrHigh` | $\mathrm{lo}_p$, $p\ge p_0$ | $2\log4\cdot X'Q_2/a$ | terme principal et trois restes, voir plus bas |
| `tOr` | $\mathrm{lo}_p$, troisième | $2C\log x\big[(\frac{L_a}k+\frac1{K_0})(\log X'+\log4)+\frac{2(\log(p_0-1)+1)}{p_0-1}\big]$ | $3K\,x^{8\varepsilon/3-2}$ |
| `tOutD` | colonnes mauvaises | $4x^{\varepsilon-2}$ | — |
| `tOrders` | premier genre, ordre petit | $4C_{\rm ord}J_0\log^2\!\big(2^{e_2}\max(Y,X'')\big)/2^{e_2}$ | $16K\,x^{11\varepsilon/12-2}$, car le logarithme est $\le2x^{\varepsilon/3}$ par (L2) |
| `tBand` | premier genre, bande | $4I_0(4\rho+\frac1{p_0})\log(2X')$ | $40x^{2\varepsilon/3-2}$ |
| `tHigh` | premiers hauts | $2\log(2X'')(\vartheta^2+\vartheta/X'')$ | $8x^{\varepsilon/3-2}$ |
| `tD` | terme en $d$ | $2\log d/d$ | $x^{\varepsilon/3-2}$ |
| `tSecondD` | second genre | $2x^{-9}$ | — |

Pour `tPrHigh` : $X'\cdot C\frac{b'}x=Cb$, donc le terme vaut $2\log4\cdot C\cdot U$ plus trois restes, chacun $\le\sigma U$ :

- $2\log4\cdot CX'(\eta+S_c)\le5{,}6K\,X'e^{x^{\varepsilon/4}}\le\sqrt b$, par (L3) ;
- $2\log4\cdot CX'(w''+t)\log x/\delta_1$ : comme $X'w''=b/n\le b\,x^{-2}$, c'est au plus $K\,b\,x^{\varepsilon/2-2}+\sqrt b$ ;
- $2\log4\cdot X'b^{o(1)}\le2{,}8X'\sqrt b\le b\,x^{-4}$, par (L3).

Et $\sqrt b\le b/(100x^4)$, toujours par (L3). C'est **le seul terme qui ne soit pas petit** : la perte $\frac{b'}x$ par sommet, sommée sur les $\asymp X'$ premiers $p<X'$ avec le poids $2\log p$, redonne $b$. Les dix autres termes sont $\le\sigma U$. Donc
$$S-\Gamma\ \le\ \big(2\log4\cdot C+13\,\sigma\big)\,n_Tmb\ \le\ (3C+13)\,n_Tmb,$$
puisque $2\log4<3$ et $\sigma\le1$. Le nombre 13 est $10+3$ ; l'export procède de même (`size_core`, à partir de `SizeFloors`, …, `SizePrHigh`), et donne aussi la forme fine avec σ (`ExplicitLossAndPrimeLogSumBounds`).

**Les quatre hypothèses de rareté, à leur source (version 0.42).**

- *Second genre.* L'hypothèse est, mot pour mot, la condition `WReq` sur le vecteur de poids $(a,b)$ choisi : $\sum_{p\ \text{candidat}}\frac{\log p}p\big(2\cdot\mathbf 1_{\sigma_p>\theta}+4\sigma_p\big)\le x^{-9}$, avec $\sigma_p=m\sum_{t_0\ \text{bonne}}\kappa_v(a,b)$ (`G.Sig`). Elle fait partie de l'admissibilité des poids (`admW` : $a$ et $b$ dans leurs boîtes, et `WReq`). Un premier du second genre vérifie $\sigma_p>\theta$ par la définition des orbites retenues (B.5). L'existence d'un tel vecteur dans les boîtes est `WeightVectorExists`, obtenue par moyenne (`weight_condition_of_mean_excess`) : la moyenne sur la boîte de $\kappa_v$ est $\le N_v\,x^{-12}$ (`MeanKappaBound`), et $\mathbf 1_{\sigma>\theta}\le\sigma/\theta$. *(Version 0.43.)* Ce calcul est refait plus bas.
- *Colonnes mauvaises.* L'hypothèse est `ChBadp_at`, mot pour mot : $\sum_p\frac{\log p}p\,\#\mathrm{badTops}(p)\le n_T\,x^{-2+\varepsilon}$, où un sommet est mauvais si son orbite n'est pas bonne. Comme $T_p$ est formé des colonnes des bonnes orbites, $t\notin T_p$ entraîne $\mathrm{BAD}(p,t)$. C'est une propriété du choix des colonnes (`ChosenBadp`) ; *(version 0.44)* elle est démontrée plus bas.
- *Premier genre.* C'est la clause `FirstHyp`, qui reprend la définition de « candidat » (B.5) : un premier inerte $p<X'$ non candidat est d'ordre $<x^{\varepsilon/4}$ ou dans la bande.
- *Perte d'indice.* Elle se démontre : $\mathrm{io}_p=2\sigma_p\cdot\max_{t_0}S_v(t_0)$ (`G.ioP`), et $S_v\le2mN_va/p\le2mn_Ta/p$ (deuxième clause de `LinkG_at`).

**Le vecteur de poids, par moyenne (version 0.43).** Les boîtes sont des produits sur les sommets : $\mathcal A=W_A^{\,T}$ et $\mathcal B=W_B^{\,T}$, avec $W_A=[a,\,a+\frac a{k\,x^{A/2}}]\cap\mathbb Z$ et $W_B=[b',\,b'+\frac{N^*x^\varepsilon\Lambda b'}k]\cap\mathbb Z$, où $N^*=2n\delta_1$ et $\Lambda=\Lambda_KN_1^2\log a$ (`G.box`, `winA`, `winB`). Pour un premier candidat $p$ et une bonne orbite de représentant $t_0$, la part $\kappa_v(a,b)$ ne dépend de $(a,b)$ que par leurs restrictions à l'orbite $t_0+\mathbb Zh_p$ (`G.kapv`, `wPos`). Elle vaut $\kappa_{\rm I}$, le taux d'exception du théorème I, si $p\ge p_0$ ; et la constante $\min(1,\kappa_{\rm II}N_vr_G^2k\,x^{-A})$ si $p<p_0$ (`kapLoc`, `kapIIf`). On note $L=x^{\varepsilon/3}=\log X'$ et $\theta=x^{-\varepsilon}$.

> **Lemme (vecteur de poids).** On suppose :
>
> - (M1) $\kappa_{\rm I}\ge0$ et, pour tout candidat $p\ge p_0$ et toute bonne orbite, la moyenne de $\kappa_{\rm I}$ sur la boîte de l'orbite est $\le C_mN_vN_1\,x^{-A/2}$ ;
> - (M2) $C_mN_1x^{-A/2}\le x^{-12}$, $\ \kappa_{\rm II}r_G^2k\,x^{-A}\le x^{-12}$, $W_A$ et $W_B$ non vides, et $(x^\varepsilon+1)\,m\,n_T\,x^{-12}\cdot L(2+L)\le\frac14x^{-9}$.
>
> Alors il existe $(a,b)\in\mathcal A\times\mathcal B$ avec $\sum_{p\ \text{candidat}}\frac{\log p}p\big(2\cdot\mathbf 1_{\sigma_p>\theta}+4\sigma_p\big)\le x^{-9}$.

*Démonstration.* On note $\mathbb E$ la moyenne sur $\mathcal A\times\mathcal B$.

*1. Moyenne d'une part.* $\mathbb E[\kappa_v]\le N_v\,x^{-12}$. Si $p<p_0$, $\kappa_v$ est une constante $\le\kappa_{\rm II}N_vr_G^2k\,x^{-A}\le N_vx^{-12}$. Si $p\ge p_0$, la restriction à l'orbite envoie $\mathcal A$ sur la boîte de l'orbite, et ses fibres ont toutes $|W_A|^{\,n_T-N_v}$ éléments ; de même pour $\mathcal B$. Donc $\mathbb E[\kappa_v]$ est la moyenne de $\kappa_{\rm I}$ sur la boîte de l'orbite, qui est $\le C_mN_vN_1x^{-A/2}\le N_vx^{-12}$ par (M1) et (M2).

*2. Somme sur les orbites.* $N_v(t_0)$ compte les sommets de représentant $t_0$ ; ces ensembles sont disjoints, donc $\sum_{t_0}N_v\le n_T$. Comme $\sigma_p=m\sum_{t_0\ \text{bonne}}\kappa_v$, on a $\mathbb E[\sigma_p]\le m\,n_T\,x^{-12}$.

*3. Markov.* $\sigma_p\ge0$, donc $\mathbf 1_{\sigma_p>\theta}\le\sigma_p/\theta=x^\varepsilon\sigma_p$. En posant $Z=\sum_p\frac{\log p}p(\mathbf 1_{\sigma_p>\theta}+\sigma_p)$, on a $Z\le(x^\varepsilon+1)\sum_p\frac{\log p}p\,\sigma_p$.

*4. Somme sur les premiers.* Un candidat vérifie $p<X'$, donc $\log p\le L$ et $\sum_p\frac1p\le\sum_{2\le n<X'}\frac1n\le L$. Donc $\sum_p\frac{\log p}p\le L^2\le L(2+L)$.

*5. Conclusion.* $\mathbb E[Z]\le(x^\varepsilon+1)\,m\,n_Tx^{-12}\cdot L(2+L)\le\frac14x^{-9}$. Les boîtes sont non vides : un couple $(a,b)$ réalise $Z\le\frac14x^{-9}$. Enfin $2\cdot\mathbf 1+4\sigma\le4(\mathbf 1+\sigma)$, d'où la somme $\le4Z\le x^{-9}$. $\square$

L'export procède de même, pas pour pas : `sum_box_product_eq_mean` et `MeanKappaBound` (pas 1), `sum_Nv_le` et `sum_Sig_le` (pas 2), `ZZ_le` (pas 3), `sum_cand_le` (pas 4), `meanEx_of` puis `weight_condition_of_mean_excess` (pas 5).

*D'où viennent les hypothèses.* (M1) est la clause `adm8` de l'admissibilité. Elle se déduit du théorème I (`type_one_hypothesis_of_bounds`, à partir de `flipOneThree.Conclusion2`, C23), dont l'énoncé contient la borne de moyenne : il fournit un taux $\kappa\ge0$, de moyenne $\le C\,N_vN_1/Y$ sur la boîte, pour lequel la borne de rang vaut dès que $t\ge t_{\rm I}$ ; et $\kappa_{\rm I}$ est la borne inférieure des taux admissibles (`KapIDef`). Je n'ai lu de cette déduction que les énoncés. (M2) est la structure `NumMean`, certifiée pour $x$ grand (`numMean_ev`) ; je n'ai pas refait ces quatre inégalités numériques.

**Les colonnes mauvaises, à leur source (version 0.44 ; d'après [Ad1], 5.19 et 5.20).**

*La déduction.* `ChBadp_at` vient de trois faits (`chosenBadp_of_old`). Le choix des sommets donne (`ChBad_at`)
$$\sum_{p\in\mathcal P}\frac{\log p}p\,\#\mathrm{badTops}(p)\ \le\ 4C_b\,x^{-2}\,\delta_1n\sum_{p\in\mathcal P}\frac{\log p}p,$$
où $\mathcal P$ est l'ensemble des premiers $p<X'$ de classe inerte avec $h_p$ d'ordre $\ge x^{\varepsilon/4}$. La taille de $T$ donne $\delta_1n\le2n_T$ (`ChTT_at`). Enfin $\sum_{p<X'}\frac{\log p}p\le2\log X'=2x^{\varepsilon/3}$ (`mertens`). Le second membre est donc $\le16C_b\,x^{-2+\varepsilon/3}\,n_T\le n_T\,x^{-2+\varepsilon}$ dès que $16C_b\le x^{2\varepsilon/3}$.

*Bonne orbite.* On rappelle $\delta_1=x^{-\varepsilon/8}$ (`Scale.delta1`). Soit $h$ d'ordre $n_h$ et $P_t\subseteq\mathbb Z/n_h$ l'ensemble des résidus $i$ tels que $t_0+ih\in T$. On pose $K=\lceil8(4+8\varepsilon)/\varepsilon\rceil$, $r_0=K+1$, $u=\lceil1/\delta_1\rceil$, $M_0=\lceil(5+8\varepsilon)\,10^{6r_0+1}\log x\rceil$, $G'=(M_0+5)(6r_0+1)u$ et $N_1=\lceil\max(6eG'\delta_1,(5+8\varepsilon)\log_2x)\rceil+1$. L'orbite est *bonne* si : (i) toute fenêtre de $L_2$ résidus consécutifs contient au plus $K$ éléments de $P_t$ ; (ii) toute fenêtre de $G'$ résidus en contient au plus $N_1$ ; (iii) parmi $M_0+1$ tuiles consécutives de longueur $(6r_0+1)u$, découpées en cellules de longueur $u$, l'une a ses cellules de rang impair vides et, dans chaque cellule de rang pair, exactement un élément de $P_t$, qui est pair. L'export a la même définition, avec les mêmes paramètres (`IsGoodOrbit`, `KG`, `rG`, `goodU`, `orbitSmallMultiplicity`, `goodG'`, `orbitWindowCount`).

> **Proposition (choix des sommets).** Soit $0<\varepsilon<\frac1{52}$, $x$ assez grand, $H$ d'ordre $n$ avec $x^{2+8\varepsilon}\le n\le2x^{2+8\varepsilon}$, $A_0$ un sous-groupe d'indice $o$ fixé, $\mathcal P$ un ensemble fini de premiers, et pour $p\in\mathcal P$ un élément $h_p$ d'ordre $\ge x^{\varepsilon/4}$ et un entier $L_{2,p}\le400\log x$. Il existe $T\subseteq H$ avec $\frac12\delta_1n\le|T|\le2\delta_1n$, dont les parts dans les classes de $A_0$ sont à $x^{-1+\varepsilon}|T|$ près celles voulues, et tel que le nombre $\beta_p(T)$ de sommets d'orbite non bonne vérifie $\sum_p\frac{\log p}p\beta_p(T)\le4C_b\,x^{-2}\delta_1n\sum_p\frac{\log p}p$, avec $C_b=2$.

*Démonstration.* On tire chaque élément de $H$ indépendamment, avec la probabilité $\delta_1$ sur $A_0$ et $\frac34\delta_1$ ailleurs. L'espérance du cardinal est $\mu=\frac{3o+1}{4o}\delta_1n\in[\frac34\delta_1n,\delta_1n]$.

*Taille et parts.* Soit $\delta=x^{-1+\varepsilon}$ et $\eta=\frac{\delta\delta_1n}{2(o+1)}$. Le nombre $X_i$ d'éléments tirés dans la classe $i$ a une variance $\le\mathbb E X_i$. Par Tchebychev, la probabilité qu'un $X_i$ s'écarte de sa moyenne de plus de η est $\le\mu/\eta^2\le4(o+1)^2/(\delta^2\delta_1n)$, qui tend vers 0 car $\delta^2\delta_1n\ge x^{10\varepsilon-\varepsilon/8}$. Sinon $\big||T|-\mu\big|\le o\eta$, d'où l'encadrement de $|T|$, et chaque part est à $(1+o)\eta\le\delta|T|$ près.

*Une orbite.* On fixe $p$ et $t$, et l'on conditionne par $t\in T$ : les autres résidus de l'orbite restent indépendants, de probabilités $\le\delta_1$ et $\ge\frac34\delta_1$. Pour $x$ grand, $L_2$ et $G'$ sont $<n_h$.

- (i) Une fenêtre en défaut contient $K+1$ succès, ou $K$ si elle contient le résidu de $t$. La probabilité est $\le n_h(L_2\delta_1)^{K+1}+L_2(L_2\delta_1)^K\le x^{-2}$, car $\delta_1^K\le x^{-4-8\varepsilon}$ par le choix de $K$, et $n_h\le2x^{2+8\varepsilon}$.
- (ii) Une fenêtre en défaut contient $N_1$ succès hors de $t$ : probabilité $\le\binom{G'}{N_1}\delta_1^{N_1}\le(eG'\delta_1/N_1)^{N_1}\le2^{-N_1}$. Comme $2^{-N_1}\le\frac12x^{-5-8\varepsilon}$, sur $n_h$ fenêtres : $\le x^{-3}$.
- (iii) Une cellule est vide avec probabilité $\ge(1-\delta_1)^u\to e^{-1}$ ; elle contient un seul élément, pair, avec probabilité $\ge\lfloor\frac u2\rfloor\frac34\delta_1(1-\delta_1)^{u-1}\to\frac3{8e}$. Les deux dépassent $\frac1{10}$ : une tuile qui évite $t$ a le motif avec probabilité $\ge\rho=10^{-(6r_0+1)}$. Une suite de $M_0+1$ tuiles en contient $M_0$ qui évitent $t$ ; elle échoue avec probabilité $\le e^{-\rho M_0}\le x^{-5-8\varepsilon}$. Sur $n_h$ suites : $\le2x^{-3}$.

La probabilité qu'une orbite soit mauvaise, sachant $t\in T$, est donc $\le x^{-2}+3x^{-3}\le2x^{-2}$, et $\mathbb E\,\beta_p(T)\le2x^{-2}\mu\le2x^{-2}\delta_1n$. Par Markov, la somme pondérée dépasse quatre fois sa borne avec probabilité $\le\frac14$. Les deux exigences sont donc compatibles. $\square$

C'est `topsChoiceH` dans l'export (carnet, E111), dont je n'ai pas lu la démonstration. Avec la moyenne plus haut, les quatre hypothèses de rareté sont établies ; il reste admis la clause de moyenne du théorème I (C23) et les inégalités numériques de `NumMean`.

## B.5 L'inégalité par premier servi, à sa source

L'hypothèse (S) de B.4 est la quatrième clause de `LinkG_at`. Elle y arrive depuis `AuxBlock8.Conclusion1`, première des six composantes de `Conclusion₂`, démontrée par `AuxBlock8.Pf.stmtF` à partir des douze conditions d'admissibilité (360 déclarations en propre). La lecture de cet énoncé et de ses lemmes donne trois résultats.

**Premier résultat : l'inégalité est purement numérique.** (Ce constat, le cas des orbites non servies et le partage des premiers en classes figurent déjà chez M. Rubinstein, texte sur ζ du 22 novembre 2026, § III.5–III.6 ; il laisse ouvert le cas des orbites servies, qui est B.6. Voir `biblio-grh.md`, § 10.8, et la note `note-A1-orbites-servies.md`.) Elle compare deux sommes explicites, la somme de premiers et une *formule* de gain. Aucun réseau, aucune forme, aucun opérateur n'y figure. Le fait que la chaîne réalise ce gain est un énoncé séparé (la divisibilité, C22 et le lien de division). La ligne A1 ne dépend donc de la chaîne que par la forme de la formule.

**Les objets.** On fixe un premier $p\le X''$, de l'une des deux classes « inerte » ou « signal » de l'hôte (les seules pour lesquelles l'énoncé est posé), et un relèvement $j$. Le Frobenius agit sur $H$ par un pas $h_p$ ; les colonnes $s\in T$ se répartissent en orbites, chacune représentée par un $t_0$, de sommets $\mathrm{tops}(t_0)$, au nombre de $N_v(t_0)$. Pour un sommet $s$ et $e\ge1$, le *partenaire* est la place $\pi(s,e)=(\cdot,\,s+e\,h_p)$ ; $\phi_j(z)\ge1$ est la hauteur de colonne en $z$ (`fill` : elle vaut $b_s$ plus un décalage aux sommets). On pose $\gamma_p=\frac p{p^2-1}$, $c_G=4S_c$, $\alpha_s=a_s-2c_G$, $\mathrm{cap}_j(s,e)=\phi_j(\pi(s,e))-\kappa_j+c_G$, et
$$\mathrm{ask}_j(s)=\sum_{e\ \text{impair}}\Big(\frac{a_s}{p^e}-\phi_j(\pi(s,e))\Big)_+ .$$
Un exposant $e$ est *exclu* en $s$ si $\pi(s,e)$ est un autre sommet, atteint pour la première fois. Un sommet est de type V si son orbite revient sur lui après un nombre pair de pas. Les deux gains par orbite sont
$$g^0_j(t_0)=\sum_{s\in\mathrm{tops}(t_0)}\ \sum_{\substack{e\ \text{impair}\\ \text{non exclu}}}\Big(\frac{\alpha_s}{p^e}-\mathrm{cap}_j(s,e)\Big)_+-\mathrm{dl}(t_0),\qquad g^U_j(t_0)=\gamma_p\sum_{s}\alpha_s-\sum_{s\ \text{non V}}\ \sum_{e\ \text{impair}}\min\Big(\frac{\alpha_s}{p^e},\mathrm{cap}_j(s,e)\Big)-\mathrm{dl}(t_0),$$
où $\mathrm{dl}(t_0)=c\,n_pN_m^2\log_p(2a)+c\,N_v(t_0)\log_p^2(2a)$ est la perte de chiffres. Ce sont, par leur forme, $g_A$ et $g_B$ de [Ad], (9.1) et (9.2) ; les sommets de type V sont ses sommets pairs (vérifié en B.6). Le gain en $p$ est
$$g_j(p)=\sum_{t_0\in\mathcal V}\max\big(g^U_j(t_0)-\mathrm{Pr}_j(t_0),\,g^0_j(t_0),\,0\big)+\sum_{t_0\notin\mathcal V}\max\big(g^0_j(t_0),0\big),$$
où $\mathcal V$ est l'ensemble des orbites *retenues* : toutes les bonnes orbites si $p$ est candidat (inerte, $p<X'$, $h_p$ d'ordre $\ge x^{\varepsilon/4}$, hors bande) et si $\sigma_p\le x^{-\varepsilon}$, aucune sinon. La profondeur est $\tau_p=e_p+\sum_{t_0\in\mathcal V}m\,(\lceil t_v(t_0)\rceil+D_p+1)$ si $\mathcal V\ne\emptyset$, et 0 sinon. Enfin $T_p=T$ si $p$ est signal ou $p\ge X'$, et sinon $T_p$ est l'ensemble des colonnes des orbites retenues.

**Deuxième résultat : deux comparaisons par orbite suffisent.**

> **Lemme 1 (identité).** Pour $p\ge2$, $y\ge0$ et $w(e)\ge0$ : $\sum_{e\ \text{impair}}\big(\frac y{p^e}-w(e)\big)_++\sum_{e\ \text{impair}}\min\big(\frac y{p^e},w(e)\big)=\gamma_p\,y$.

*Démonstration.* $(u-w)_++\min(u,w)=u$ pour $u,w\ge0$, et $\sum_{e\ \text{impair}}p^{-e}=\gamma_p$. $\square$

> **Lemme 2 (décalage des seuils).** Soient $p\ge2$, $c\ge0$, $2c\le y\le A$, $w(e)\ge1$, $0\le w'(e)\le w(e)+c$, et $Q$ un ensemble d'impairs. Alors
> $$\sum_{e\in Q}\Big(\frac y{p^e}-w(e)\Big)_+-3c\log_pA\ \le\ \sum_{e\in Q}\Big(\frac{y-2c}{p^e}-w'(e)\Big)_+ .$$

*Démonstration.* Un terme de gauche est non nul seulement si $p^e<y/w(e)\le A$, donc pour moins de $\log_pA$ valeurs de $e$. Pour chacune, $\big(\frac y{p^e}-w\big)-\big(\frac{y-2c}{p^e}-w'\big)\le\frac{2c}{p^e}+c\le2c$. $\square$

> **Lemme 3 (comparaison α).** Si, pour tout sommet $s$ de l'orbite et tout $e$ exclu, $a_s/p^e\le\phi_j(\pi(s,e))$, alors
> $$\sum_{s\in\mathrm{tops}(t_0)}\big(\mathrm{ask}_j(s)-3c_G\log_p(2a)\big)-\mathrm{dl}(t_0)\ \le\ g^0_j(t_0).$$
> L'hypothèse vaut pour toute orbite si $p\ge X'$ ou si $p$ est signal.

*Démonstration.* Les termes exclus de $\mathrm{ask}_j(s)$ sont nuls par hypothèse. On applique le lemme 2 aux autres, avec $y=a_s$, $c=c_G$, $w=\phi_j$, $w'=\mathrm{cap}_j$ et $A=2a$ ; ses hypothèses $2c_G\le a_s\le2a$ et $\kappa_j\ge0$ valent dans les fenêtres (`a_bounds`, `kaJ_nonneg`). Pour la dernière phrase : si $p\ge X'$, alors $a_s/p^e\le b'(1+1/x)$, qui est sous la hauteur d'un sommet (`top_small`, `excl_small_of_ge`) ; si $p$ est signal, aucun exposant n'est exclu (`not_excl_of_sg`). $\square$

**Énoncé admis (comparaison β, `StarAt`).** Pour $p$ candidat, $t_0$ bonne orbite, et $x$ assez grand :
$$\sum_{s\in\mathrm{tops}(t_0)}\big(\mathrm{ask}_j(s)-\mathrm{lo}_p\big)\ \le\ g^U_j(t_0)+\mathrm{dl}(t_0)-\mathrm{Pr}_j(t_0)-\lceil t_v(t_0)\rceil-D_p-1 .$$
Par le lemme 1 appliqué à chaque sommet, cette inégalité équivaut à
$$\mathrm{Pr}_j(t_0)+\lceil t_v(t_0)\rceil+D_p+1+2c_G\gamma_pN_v(t_0)\ \le\ \sum_{s\ \text{de type V}}\sum_{e\ \text{impair}}\min\Big(\frac{a_s}{p^e},\phi_j\Big)+\sum_{s\ \text{non V}}\sum_{e\ \text{impair}}\Big[\min\Big(\frac{a_s}{p^e},\phi_j\Big)-\min\Big(\frac{\alpha_s}{p^e},\mathrm{cap}_j\Big)\Big]+N_v(t_0)\,\mathrm{lo}_p .$$
Elle dit donc ceci : **ce que la somme de premiers ne demande pas aux sommets de type V** (le premier terme de droite, le $K_{vj}$ de [Ad]) **paie, avec la tolérance $\mathrm{lo}_p$, la profondeur de la source** $t_v+D_p+1$ **et la perte $\mathrm{Pr}$ du transport de Hecke**. C'est le compromis de [Ad], § 12.2, $\min\{X_{vj},\delta_{vj}-K_{vj}\}$, sous une forme où l'on voit qui paie quoi.

> **Proposition.** Si $g_j(p)\ge0$, si $\sum_{t_0}\mathrm{dl}(t_0)+e_p\le\mathrm{fl}_p$, si $\mathrm{lo}_p\ge3c_G\log_p(2a)$, et si la comparaison β vaut pour les orbites retenues, alors
> $$\sum_j\sum_{s\in T_p}\big(\mathrm{ask}_j(s)-\mathrm{lo}_p\big)-m\,\mathrm{fl}_p\ \le\ \sum_jg_j(p)-\tau_p .$$

*Démonstration.* *Cas $p$ signal ou $p\ge X'$.* Alors $p$ n'est pas candidat, $\mathcal V=\emptyset$, $\tau_p=0$, $T_p=T$. Le lemme 3 pour chaque orbite donne $\sum_{s\in T}(\mathrm{ask}_j(s)-\mathrm{lo}_p)\le\sum_{t_0}(g^0_j(t_0)+\mathrm{dl}(t_0))\le g_j(p)+\mathrm{fl}_p$. On somme sur $j$.

*Cas $p$ inerte, $p<X'$, $\mathcal V=\emptyset$.* Alors $T_p=\emptyset$ et $\tau_p=0$ ; le membre de gauche est $-m\,\mathrm{fl}_p\le0\le\sum_jg_j(p)$.

*Cas $\mathcal V\ne\emptyset$.* La somme sur $T_p$ est la somme sur les orbites retenues de la somme sur leurs sommets. Par β, pour chaque $j$,
$$\sum_{s\in T_p}\big(\mathrm{ask}_j(s)-\mathrm{lo}_p\big)\le\sum_{t_0\in\mathcal V}\big(g^U_j(t_0)-\mathrm{Pr}_j(t_0)\big)-\sum_{t_0\in\mathcal V}\big(\lceil t_v(t_0)\rceil+D_p+1\big)+\sum_{t_0\in\mathcal V}\mathrm{dl}(t_0)\le g_j(p)-\frac{\tau_p-e_p}m+\sum_{t_0}\mathrm{dl}(t_0).$$
On somme sur les $m$ relèvements : le membre de droite devient $\sum_jg_j(p)-\tau_p+e_p+m\sum_{t_0}\mathrm{dl}(t_0)\le\sum_jg_j(p)-\tau_p+m\,\mathrm{fl}_p$. $\square$

(La preuve formelle énonce l'inégalité avec une variante $\mathrm{ask}^G$ où les hauteurs sont diminuées de $\kappa_j$ ; elle vérifie $\mathrm{ask}\le\mathrm{ask}^G\le\mathrm{ask}+N_m\log_p(2a)$, et l'écart est absorbé par $\mathrm{lo}_p$ puisque $N_m\le S_c$.)

**Troisième résultat : les pertes de B.4 sont identifiées.** La lecture de `G.lo` et `G.fl` donne le sens des composantes laissées ouvertes en B.4 :

| Composante | Formule | Ce qu'elle paie |
|------------------|-----------------------------|-----------------------------------------------------|
| $\mathrm{fl}_p$ | $C f\,(N_m^2\log_pa+\log_p^2a)$ | $\sum_{t_0}\mathrm{dl}(t_0)+e_p$ : pertes de chiffres de toutes les orbites, et exposant du sandwich de réseaux |
| $\mathrm{lo}_p$, première | $C\,(c_G+\eta_{\rm sz})\log_p(2a)$ | le décalage des seuils du lemme 2 et l'écart $\mathrm{ask}^G-\mathrm{ask}$ |
| $\mathrm{lo}_p$, deuxième (inertes, $p<X'$) | $C\,r_G\,b'\log x$ si $p<p_0$ ; $\frac{b'}x+\eta_{\rm sz}+\frac{C\,w''\log x}{\delta_1}+b^{o(1)}$ sinon | la perte $\mathrm{Pr}$ et la profondeur, dans la comparaison β |
| $\mathrm{lo}_p$, troisième (inertes, $p<X'$) | $C\log x\,\big(\frac{L_aa}{pk}+a\,p^{-L_1(p)}\ \text{ou}\ \frac a{p^2}\big)$ | le terme en $N_1$ du seuil $t_v$ du rang de Hecke (B.6) |

Les paramètres abstraits de B.4 se lisent alors : $S_k=S_c+k+\eta_{\rm sz}$, $l_x=\log x$, $f$ le nombre de places, $N=N_m$, et $L_1(p)=\lceil\log_p(k^2x^{3A})\rceil+1$, de sorte que $p^{L_1(p)-1}\ge k^2x^{3A}=:K_0$.

**Ce qui reste admis pour A1, après cette lecture.**

- La comparaison β : réduite en B.6 à un lemme démontré (le coude) et à trois faits certifiés élémentaires. Elle n'utilise des théorèmes de rang de Hecke (C23) que les *formules* de $t_v$ et $D_p$, pas leur contenu.
- Les quatre hypothèses de rareté de B.4. Deux d'entre elles sont des composantes de `Conclusion₂` : la borne moyenne des parts $\kappa_v\le N_v\,x^{-12}$ (`MeanKappaBound`) et la somme pondérée des pertes d'indice. *(Version 0.43.)* L'existence du vecteur de poids est démontrée en B.4 à partir de cette borne moyenne, qui vient du théorème I (C23). *(Version 0.44.)* Le choix des colonnes est démontré en B.4, d'après [Ad1], proposition 5.20.
- Les trois inégalités de taille de la proposition ($g_j\ge0$ est immédiat ; $\sum\mathrm{dl}+e_p\le\mathrm{fl}_p$ est `sum_dl_add_ep_le`, sous une borne certifiée de $e_p$).
- *(version 0.42)* Le décompte final $3C+13$ est refait en B.4.

## B.6 La comparaison β

C'est l'énoncé admis de B.5. Dans l'export il est démontré par `AuxBlock8.Pf.St.star_fam` (115 déclarations en propre), en deux régimes selon que $p<p_0$ ou $p\ge p_0$. On garde les notations de B.5, avec $p$ candidat (donc inerte, $p<X'$) et $t_0$ une bonne orbite. On pose, pour un sommet $s$,
$$\mathrm{Mn}_j(s)=\sum_{e\ \text{impair}}\min\Big(\frac{a_s}{p^e},\phi_j(\pi(s,e))\Big),\qquad\text{de sorte que}\quad\mathrm{ask}_j(s)+\mathrm{Mn}_j(s)=\gamma_pa_s\quad\text{(lemme 1 de B.5)}.$$
$\mathrm{Mn}_j(s)$ est la part de $\gamma_pa_s$ que la somme de premiers ne réclame pas.

**Positions.** Pour $p$ inerte, le partenaire est $\pi(s,e)=s+e\,h_p$ (`partner_of_central`). L'orbite de $t_0$ est $\{t_0+i\,h_p:0\le i<n'\}$, où $n'$ est l'ordre de $h_p$, supposé pair (hypothèse de `kinkHH` ; $H$ est un 2-groupe) ; un sommet est de type V si sa position $i$ est paire (`IsTypeV`, `isV_phi`). Ce sont donc bien les sommets pairs de [Ad], § 9 : la réserve de B.5 sur ce point est levée. Comme $e$ est impair, le partenaire d'un sommet pair est en position impaire, et inversement.

> **Lemme 4 (minoration de $g^U$).** Si $\log_p(2a)\ge1$,
> $$\sum_{s\in\mathrm{tops}(t_0)}\mathrm{ask}_j(s)+\sum_{s\ \text{pair}}\mathrm{Mn}_j(s)-3c_G\log_p(2a)\,N_v(t_0)\ \le\ g^U_j(t_0)+\mathrm{dl}(t_0).$$

*Démonstration.* Par définition, $g^U_j+\mathrm{dl}=\sum_s\gamma_p\alpha_s-\sum_{s\ \text{impair}}\sum_e\min(\alpha_s/p^e,\mathrm{cap}_j(s,e))$. *Sommet impair.* Le lemme 1 donne $\gamma_p\alpha_s-\sum_e\min(\alpha_s/p^e,\mathrm{cap}_j)=\sum_e(\alpha_s/p^e-\mathrm{cap}_j)_+$, et le lemme 2 minore cette somme par $\mathrm{ask}_j(s)-3c_G\log_p(2a)$. *Sommet pair.* $\mathrm{ask}_j(s)+\mathrm{Mn}_j(s)=\gamma_pa_s=\gamma_p\alpha_s+2c_G\gamma_p\le\gamma_p\alpha_s+3c_G\log_p(2a)$, car $\gamma_p\le\frac23$. On somme. $\square$

La comparaison β résulte donc de l'inégalité suivante, où la somme de premiers a disparu :
$$\mathrm{Pr}_j(t_0)+\lceil t_v(t_0)\rceil+D_p+1\ \le\ \sum_{s\ \text{pair}}\mathrm{Mn}_j(s)+N_v(t_0)\big(\mathrm{lo}_p-3c_G\log_p(2a)\big).\tag{β′}$$

**Les trois quantités à payer.** Elles viennent des théorèmes de rang le long des arêtes de Hecke (C23), où $t_v$ est le seuil et $D_p$ la profondeur, et du transport de Hecke, dont $\mathrm{Pr}$ est la perte. Leurs formules, lues sur l'export, diffèrent selon le régime.

| | $p\ge p_0$ (théorème I) | $p<p_0$ (théorème II) |
|-----------|-----------------------------------------------------|-----------------------------------|
| $\mathrm{Pr}_j(t_0)$ | $\sum_{y\ \text{impair}}\big(\phi_j(y)-\kappa_j-b_y\big)+c\,n'(w''+\eta_{\rm sz}+c_G+N_m)$ | $r_G\big(N_v(2b'+c_G)+n'(w''+\eta_{\rm sz}+c_G+N_m)\big)$ |
| $t_v(t_0)$ | $\sum_{y\ \text{impair}}\min\big(b_y,\frac{a_{y^-}}{p^{d^-(y)}}\big)+c\,N_vN_1\big(\frac a{p^2}+\frac{L_aa}{pk}\big)+c\,N_v(\dots)+2n'c_G$ | $c\,r_GN_v\big(\frac{L_aa}{pk}+a\,p^{-L_1(p)}+\dots\big)+2r_Gn'c_G$ |
| $D_p$ | $\lceil c\,N^+x^A(N_1^5+k^3)\log_pa\rceil$ | $\lceil c\,N^+(N_1^3+r_G^5+k^2)\log_pa+\dots\rceil$ |

Ici $y$ parcourt les sommets impairs de l'orbite, $y^-$ est le dernier sommet pair avant $y$ et $d^-(y)$ leur distance, impaire (`dMinus`, `dMinus_odd`) ; le terme est omis s'il n'y a pas de sommet pair.

**Le régime $p\ge p_0$ : le lemme du coude.** Le seuil $t_v$ et la perte $\mathrm{Pr}$ ont chacun un terme principal, de l'ordre de $b$ par sommet impair, que la tolérance $\mathrm{lo}_p$ ne peut pas payer. C'est $\mathrm{Mn}$ qui le paie.

> **Lemme 5 (coude ; `kink`).** Soit $n'$ pair, $\mathcal T\subseteq\mathbb Z/n'$, $q\ge2$, $a_x\ge0$, $W_y\ge0$. Alors
> $$\sum_{\substack{y\in\mathcal T\ \text{impair}\\ d^-(y)\ne0}}\min\Big(W_y,\frac{a_{y^-}}{q^{d^-(y)}}\Big)\ \le\ \sum_{x\in\mathcal T\ \text{pair}}\ \sum_{e\ \text{impair}}\min\Big(\frac{a_x}{q^e},W_{x+e}\Big).$$

*Démonstration.* Le terme d'indice $y$ à gauche est le terme d'indice $(x,e)=(y^-,d^-(y))$ à droite : $y^-$ est pair et dans $\mathcal T$, $d^-(y)$ est impair, et $y^-+d^-(y)=y$. L'application $y\mapsto(y^-,d^-(y))$ est injective puisque $y$ se retrouve comme $x+e$. Les termes de droite sont positifs. $\square$

Le membre de droite, avec $W=\phi_j$, est $\sum_{s\ \text{pair}}\mathrm{Mn}_j(s)$. L'export en tire (`kinkHH`), en tenant compte de l'écart entre $b_y$ et la hauteur $\phi_j(y)$ :
$$\sum_{y\ \text{impair}}\big(\phi_j(y)-\kappa_j-b_y\big)+\sum_{y\ \text{impair}}\min\Big(b_y,\frac{a_{y^-}}{p^{d^-(y)}}\Big)\ \le\ \sum_{s\ \text{pair}}\mathrm{Mn}_j(s)+N_v\Big(\frac{b'}x+\eta_{\rm sz}\Big).$$
*Démonstration.* Aux sommets, $\phi_j(y)=b_y+\mathrm{off}_j(y)$ avec $\frac{b'}x\le\mathrm{off}_j(y)\le\frac{b'}x+\eta_{\rm sz}$ (`fill_top` ; `Inst.off_top`), et $\kappa_j\ge0$. *(Version 0.42.)* Dans l'instance de la preuve (`Refill.inst`), le décalage est $\mathrm{off}_j(z)=w_j(\tau_z)-b_z\mathbf 1_{z\ \text{sommet}}$ (`Refill.offC`) : **la hauteur $\phi_j(z)$ est le poids $w_j(\tau_z)$ du $j$-ième relèvement** au plongement attaché à la place $z$. La borne du décalage est donc la fenêtre des poids aux sommets, $b_s+\frac{b'}x\le w_j(\tau_1(s))\le b_s+\frac{b'}x+\eta_{\rm sz}$, qui est une clause des données de taille (`SizeData₂.win_top`) ; de même aux places minces et épaisses (`offC_thin`, `offC_thick`). Donc $\phi_j(y)-\kappa_j-b_y\le\frac{b'}x+\eta_{\rm sz}$, et $\min(b_y,u)\le\min(\phi_j(y),u)$ puisque le décalage est positif. On somme sur les sommets impairs et l'on applique le lemme 5 avec $W=\phi_j$. $\square$

Les termes principaux étant payés, il reste des termes d'erreur. Deux faits certifiés les ramènent à $N_v$ :

- *une bonne orbite est dense en sommets* : $n'\,\delta_1\le N_v\,C_{31}\log x$ (`orbit_facts`, à partir de la première condition d'admissibilité) ;
- une inégalité entre réels (`caseE_arith`), sans contenu arithmétique.

On voit alors ce que paie chaque composante de $\mathrm{lo}_p$, ce qui complète le tableau de B.5 :

| Reste à payer | Payé par |
|-----------------------------------|-----------------------------------------------------------------|
| $c\,n'\,w''$, dans $\mathrm{Pr}$ | $N_v\cdot\frac{C\,w''\log x}{\delta_1}$, grâce à la densité des sommets |
| $c\,N_vN_1\big(\frac a{p^2}+\frac{L_aa}{pk}\big)$, dans $t_v$ | $N_v\cdot C\log x\big(\frac{L_aa}{pk}+\frac a{p^2}\big)$ : c'est la troisième composante de $\mathrm{lo}_p$ |
| $N_v(b'/x+\eta_{\rm sz})$, du lemme du coude | les mêmes termes de $\mathrm{lo}_p$ |
| $D_p$, le reste de $t_v$ et de $\mathrm{Pr}$ | $N_v\cdot b^{o(1)}$, avec $b^{o(1)}=b^{x^{-\varepsilon/2}}=e^{x^{\varepsilon/2}}$, qui domine toute puissance de $x$ |

**Le régime $p<p_0$.** Il n'y a pas de terme principal à compenser : $\mathrm{Pr}$ vaut $r_G\cdot N_v\cdot2b'$ plus des erreurs, et $\mathrm{lo}_p$ contient $C\,r_G\,b'\log x$. On minore $\mathrm{Mn}$ par 0, et (β′) est une inégalité entre réels (`caseD_arith`), avec la même densité des sommets.

**Bilan pour la comparaison β.** Sont démontrés ici : la réduction à (β′) (lemme 4) et le lemme du coude. Est démontré aussi le passage du coude à `kinkHH`, sous la condition `off_top` sur les décalages. Sont admis, certifiés et de nature élémentaire : la densité des sommets d'une bonne orbite ; les deux inégalités entre réels, avec les conditions de taille sur les constantes (`NumStar`).

Ce que cette lecture apporte, au-delà de A1 : **le seuil $t_v$ du théorème I n'est pas petit**. Son terme principal, $\sum_y\min(b_y,a_{y^-}/p^{d^-(y)})$, peut atteindre $b$ par sommet impair, hors de portée de la tolérance $\mathrm{lo}_p$. La preuve tient parce que ce terme est, terme à terme, une partie de ce que la somme de premiers ne réclame pas aux sommets pairs. C'est une compensation exacte de plus, après celles du bilan (D6) et du terme principal (D7), et elle est peu visible dans [Ad], où la profondeur $\tau_p$ est un paramètre libre et où le compromis apparaît sous la forme $\min\{X_{vj},\delta_{vj}-K_{vj}\}$.

## B.7 La pente de la source agrandie (D14, ligne A2)

La ligne A2 minore la pente du réseau source $N_u$, qui est le réseau de base $M_u$ agrandi aux places finies par les exposants du gain. Dans l'export elle vient de `Lnk.slopesNF_of` (17 déclarations en propre), qui applique un lemme abstrait (`UnitWeightPartition`) à trois hypothèses par mot (`Places_at`). Comme pour A1, la lecture sépare ce qui est comptabilité de ce qui est contenu.

**Cadre.** On fixe un mot $u$. $\mathcal S$ est l'ensemble fini des places finies $w$ du corps des coefficients qui portent une correction, $\ell_w\ge0$ leurs poids (ceux de B.4), et $\mathcal S_T\subseteq\mathcal S$ les places au-dessus du premier auxiliaire $T=T_u$. À chaque place sont attachés : les gains $g_j(w)$, les corrections $F_j(w)$ et $E_{u,j}(w)$, la profondeur $\tau_w\ge0$, la perte d'indice $\mathrm{io}_w\ge0$, et la longueur $\mathrm{len}_w$ du quotient local du réseau de base par le sous-réseau très divisible (celle de B.1). On pose
$$\sigma_w=\sum_j\big(g_j(w)+F_j(w)-E_{u,j}(w)\big),\qquad\Gamma=2\sum_w\ell_w\Big(\sum_jg_j(w)-\tau_w\Big),\quad\mathcal L=2\sum_{w,j}\ell_wF_j(w),\quad E_u=2\sum_{w,j}\ell_wE_{u,j}(w),$$
de sorte que $2\sum_w\ell_w(\sigma_w-\tau_w)=\Gamma+\mathcal L-E_u$. Soient $d_M$ le rang de $M_u$ et $d_u=(1-\delta)d_M$ celui de $N_u$, avec $0\le\delta<1$ : la source ne garde que le sous-espace du type prescrit en $T$.

**Énoncés admis (`HypLow`, `HypLow2`, `HypHigh`).**

- (N1) *Identité de la pente.* Il existe des exposants $\sigma'_w\le\sigma_w$ (les arrondis entiers de $\sigma_w$) et une pente $\mu'$ tels que
  $$\mu(N_u)=\mu'+2\sum_{w\in\mathcal S}\ell_w(\sigma'_w-\tau_w)-2\sum_{w\in\mathcal S}\ell_w\,\frac{\mathrm{len}_w-d_u\tau_w}{d_u}.$$
- (N2) *Places hors de $T$.* $\mathrm{len}_w\le d_M(\tau_w+\mathrm{io}_w)$ pour $w\notin\mathcal S_T$ : c'est la borne d'indice de B.1.
- (N3) *Places au-dessus de $T$.* $\tau_w=0$ pour $w\in\mathcal S_T$, et $2\sum_{w\in\mathcal S_T}\ell_w\mathrm{len}_w/d_u\le P_T\le c\,n_Tm\big(\frac{a_0}k+b'\big)\log T$.
- (N4) *Arrondis.* $2\sum_w\ell_w(\sigma_w-\sigma'_w)\le R\le c\,X''$.
- (N5) *Premier auxiliaire.* $\mu'=\mu(M_u)-\frac{f\log(T-1)}{T-2}$, $\delta\le\frac{2f}T\le\frac12$, $2\sum_w\ell_w\tau_w\le b^2$, et $\frac{4f}Tb^2+\frac{f\log(T-1)}{T-2}\le1$.
- (N6) *Pente maximale.* $\mu_{\max}(N_u)\le\mu'_{\max}+2\sum_w\ell_w(\sigma'_w-\tau_w)$ avec $\mu'_{\max}\le\mu_{\max}(M_u)$.

(N1) est l'identité de [Ad], théorème 12.5 : « taking determinants in (12.4) ». Le réseau $N_u$ est défini place par place comme $\pi_w^{-\sigma'_w}$ fois le sous-réseau très divisible, et une longueur un dans un quotient coûte $\ell_w/d_u$ sur la pente.

> **Proposition.** Sous (N1) à (N5), avec $I=\sum_w\ell_w\,\mathrm{io}_w$ :
> $$\mu(M_u)+\Gamma+\mathcal L-E_u-\big(4I+P_T+R+1\big)\ \le\ \mu(N_u).$$
> Sous (N6), $\mu_{\max}(N_u)\le\mu_{\max}(M_u)+\Gamma+\mathcal L-E_u$.

*Démonstration.* Dans (N1), les termes en $\tau_w$ se simplifient : $\mu(N_u)=\mu'+2\sum_w\ell_w\sigma'_w-2\sum_w\ell_w\,\mathrm{len}_w/d_u$. Par (N4), $2\sum\ell_w\sigma'_w\ge2\sum\ell_w\sigma_w-R$. Par (N3), la part de $\mathcal S_T$ dans le dernier terme est $\le P_T$. Par (N2), pour $w\notin\mathcal S_T$, $\mathrm{len}_w/d_u\le(\tau_w+\mathrm{io}_w)/(1-\delta)$. Donc
$$\mu(N_u)\ \ge\ \mu'+2\sum_w\ell_w(\sigma_w-\tau_w)-R-P_T-\frac\delta{1-\delta}\cdot2\sum_w\ell_w\tau_w-\frac{2I}{1-\delta}.$$
Par (N5), $\frac\delta{1-\delta}\le\frac{4f}T$ et $\frac1{1-\delta}\le2$, donc les deux derniers termes sont $\le\frac{4f}Tb^2+4I$ ; et $\mu'-\frac{4f}Tb^2\ge\mu(M_u)-1$. La seconde assertion : (N6), $\sigma'_w\le\sigma_w$ et $\ell_w\ge0$. $\square$

C'est la ligne A2 de (B), avec $\ell_u=c\,I+c\,n_Tm(\frac{a_0}k+b')\log T_u+c\,X''+1$ et $c\ge4$ ; et A2⁺. On voit d'où vient chaque terme de la perte : $c\,I$ de la borne d'indice, le terme en $\log T_u$ des places au-dessus du premier auxiliaire, $c\,X''$ des arrondis (un par premier servi, d'où la taille $X''$), et 1 du défaut de rang en $T$.

**Où est le contenu.** Dans cette ligne, **le gain n'est pas démontré, il est posé** : les $g_j(w)$ sont les exposants par lesquels on *définit* $N_u$. Plus on prend $g$ grand, plus la pente de $N_u$ monte, et A2 le constate. Avec B.5, cela donne une image nette de la moitié « source » de la preuve :

| Ligne | Ce qu'elle dit du gain $g$ | Nature |
|-------------|---------------------------------------------------|-------------------------------------|
| A1 | la formule de $g$ est presque aussi grande que la somme de premiers | comparaison de deux sommes explicites (B.4 à B.6) |
| A2 | la pente de $N_u$ dépasse celle de $M_u$ de $\Gamma$ | identité de déterminants, borne d'indice (B.1) |
| A4, première clause | l'application de périodes envoie $N_u$ dans la cible : $B_u(N_u)\subseteq C$ | **divisibilité de la chaîne** |

Le gain n'est donc *réalisé* qu'en un seul endroit : la clause d'intégralité du lien de division (C12 ; `OneMapIntoCC`, hypothèse 13.1 de [Ad]). C'est là, et seulement là, que servent le gain tronqué (D9), la relation de Hecke (D10) et la composition (D11). A1 et A2 n'en utilisent que la formule.

**Ce qui reste admis pour A2.** (N1) à (N6), fournis par `placesF_min'` à partir de `LinkG` (pour (N2), c'est sa première clause), du niveau en $T$ (`LevelTFamily`, `TuSize`), de la commensurabilité de $N_u$ et $M_u$ (`NuCommensF`) et de deux énoncés sur les pentes (`J.MuRank`, `LinkMu`). Ces six hypothèses sont lues (version 0.34 ; carnet, E101) : `LevelTFamily` donne le rang $d_u=(1-\frac1{T-1})^fd^S_u$, la pente $\mu'$, la comparaison des pentes maximales et les deux assertions de (N3) ; `TuSize` donne $b^{m/2}\le T_u$ et $\log T_u\le C\,m\,L$ ; `LinkMu` donne l'identité de la pente à $C\,X''$ près, soit (N1) et (N4). La correspondance est faite sur la forme des énoncés, la preuve de `placesF_min'` n'étant pas lue.

## B.8 La clause d'intégralité, à sa source (D11, première clause de A4)

C'est l'énoncé $B_u(N_u)\subseteq C$, première des neuf clauses du lien de division (`OneMapIntoCC`). B.7 a montré que c'est le seul endroit où le gain est réalisé. Sa route dans l'export, lue de haut en bas, a cinq étages.

**Étage 1 : du global au local.** Le réseau source est $N_u=\mathfrak a_u^{-1}N^0_u$, où $N^0_u$ est le réseau avant agrandissement et $\mathfrak a_u=\prod_w\mathfrak p_w^{\lfloor e_w\sigma_w\rfloor}$, avec $\sigma_w=\sum_j(g_j(w)+F_j(w)-E_{u,j}(w))$ (`shiftLat`, `sgRec`). Cela confirme la définition de $N_u$ supposée en B.7 pour (N1). L'hypothèse locale (`DivInputsR.val2`) est :

> (V) pour toute place finie $w$, tout $\varphi\in N^0_u$ et tout $F$ dans le réseau test $M^t(\mu_w)$ : la période $P_u(\varphi)(F)$ est nulle ou de valuation $v_w\ge\lfloor e_w\sigma_w\rfloor$.

Ici $\mu_w$ est le type attaché à la place $w$, et $M^t(\mu)$ un réseau de formes de ce type au dernier étage. Sur les vecteurs tests le passage est immédiat : si $x\in N_u$, alors $v_w(P_u(x)(F))\ge-\lfloor e_w\sigma_w\rfloor+\lfloor e_w\sigma_w\rfloor=0$. Le passage de (V) à $B_u(N_u)\subseteq C$ en entier (`linkDIV_L2R_face`, `wordFacts_of_face`) demande que la cible $C$, duale de $R$, soit décrite place par place par ces réseaux tests ; les énoncés correspondants (`PairingFactorsThroughPeriods`, `BaseTypeSubspacesMapOnto`) ne sont pas lus.

**Étage 2 : le dictionnaire.** (V) vient de l'énoncé `adm2`, qui est le même sur les modèles de la chaîne : pour $\varphi$ dans le réseau source et $F\in\widetilde M(\mu_w)\cap V_0(\mu_w)$, la période par colonnes est nulle ou de valuation $\ge\lfloor e_w\sigma_w\rfloor$ (`val2AllAtRF`). Le passage utilise un dictionnaire entre les deux descriptions (`Tied`) et un fait de saturation : $\widetilde M\cap V_0$ est engendré par des éléments de $\widetilde M$ qui sont dans $V_0$ (`CutUp`).

**`adm2` est la divisibilité de la chaîne sous sa forme finale** : c'est l'inclusion $B_u(\Lambda_{uw})\subseteq\pi_w^{\lfloor e_wz_{uw}\rfloor}C_w$ que [Ad] écrit après son hypothèse 13.1.

**Étage 3 : d'où vient `adm2`.** Il est démontré par `Adm2InU.famU` à partir de dix hypothèses. Par leurs énoncés, elles se rangent ainsi :

| Hypothèse de `famU` | Ce qu'elle dit | Chez [Ad] |
|--------------------------------|---------------------------------------------------|-----------------|
| `ServF` (« service ») | valuation des colonnes de la chaîne, hors des premiers de type : c'est la sortie de la chaîne | théorème 10.5 et extrémité source de 10.6 |
| `PeriodClassSumWeyl`, `TwistedPeriodAdmissible` | l'accouplement final : pour $x$ dans le réseau des points et $F\in\widetilde M\cap V_0$, la période est de valuation $\ge-e_w\,v_{D\Gamma}(u,w)$ | extrémité cible de 10.6 : $P_u(I_m)\subseteq p^{-b}R^\vee$ |
| `Conclusion6` | injectivité, stabilisateurs, la période envoie les formes du dernier étage dans le réseau des points, borne archimédienne | hypothèses de modèle, § 7 |
| `Conclusion5Sharp`, `TwistedColumnBoundAtT` | colonnes aux places au-dessus du premier auxiliaire $T$ | § 15, premier auxiliaire |
| `LevelPrimeCoprimeStabiliser`, bornes de taille | les stabilisateurs sont premiers au niveau ; tailles | 15.4 (vi) |

La valuation d'une période est donc bornée par celle de la colonne (la chaîne) plus celle de l'accouplement final : c'est $B_u=P_uK_m\cdots K_1$. L'arithmétique qui montre que la somme atteint $\lfloor e_w\sigma_w\rfloor$, c'est-à-dire que $F_j(w)$ et $E_{u,j}(w)$ sont exactement les corrections de l'accouplement final et du niveau, est dans le corps de `famU` (49 000 lignes), non lu.

**Étage 4 : le service.** `ServF` vient de la borne par place `UAt` sur la vraie chaîne tordue, par `kernel_valuation_served` et `sum_over_primes_service` (carnet, E25). Et `UAt` est l'instance de l'énoncé abstrait `LowTermBound`, qui est le théorème de composition.

**Étage 5 : la composition (D11).** On l'énonce et on la démontre sous forme abstraite. Soit $O$ un anneau de valuation discrète, $p\in O$ ; pour $0\le j\le m$ un $O$-réseau $I_j$ dans un espace $V_j$, des applications linéaires $K_j:V_{j-1}\to V_j$, et $K^j=K_j\cdots K_1$. Soit $\mathcal V$ un ensemble fini (les orbites), et pour $v\in\mathcal V$ des opérateurs $y_v$ sur $V_0$, qui commutent et préservent $I_0$ ; pour $1\le j\le m$ des opérateurs $Z_{vj}$ sur $V_j$, qui commutent entre eux à $j$ fixé. On note $y_C=\prod_{v\in C}y_v$. On se donne des réels $g^A_{vj}$, $g^B_{vj}$, $\delta_{vj}$, $d_j$, et l'on suppose :

- (T) *transport* : $Z_{vj}K^j=\rho_{vj}K^jy_v$ avec $\rho_{vj}\ne0$ de valuation $\delta_{vj}$ ;
- (L) *un relèvement* : pour toute partie $V\subseteq\mathcal V$, $\big(\prod_{v\in V}Z_{vj}\big)K_jI_{j-1}\subseteq p^{\sum_{v\in V}g^B_{vj}+\sum_{v\notin V}g^A_{vj}-d_j}I_j$.

> **Théorème (composition).** Soit $B\subseteq\mathcal V$, $h_{vj}=(g^B_{vj}-\delta_{vj}-g^A_{vj})_+$, $S_v=\sum_jh_{vj}$ et $D_B=\sum_{C\subseteq B}y_C^{\,m}\,p^{\sum_{v\in B\setminus C}S_v}I_0$. Alors
> $$K^mD_B\subseteq p^{G_B}I_m,\qquad G_B=\sum_{j=1}^m\Big(\sum_{v\in\mathcal V}g^A_{vj}-d_j\Big)+\sum_{v\in B}S_v .$$

*Démonstration.* On fixe $C\subseteq B$ et l'on pose $a_j=\sum_vg^A_{vj}-d_j+\sum_{v\in C}h_{vj}$. On montre par récurrence sur $j$ que $K^jy_C^{\,j}I_0\subseteq p^{a_1+\dots+a_j}I_j$ ; c'est trivial pour $j=0$. Soit $V_j=\{v\in C:h_{vj}>0\}$ et $F\in I_0$. On écrit $y_C^{\,j}F=y_{V_j}W$ avec $W=y_C^{\,j-1}\,y_{C\setminus V_j}F$. Par (T), appliqué une fois pour chaque $v\in V_j$,
$$K^jy_{V_j}W=\Big(\prod_{v\in V_j}\rho_{vj}^{-1}\Big)\Big(\prod_{v\in V_j}Z_{vj}\Big)K_j\big(K^{j-1}W\big).$$
Comme $y_{C\setminus V_j}F\in I_0$, l'hypothèse de récurrence donne $K^{j-1}W\in p^{a_1+\dots+a_{j-1}}I_{j-1}$. Par (L) avec $V=V_j$, le dernier relèvement ajoute $\sum_{v\in V_j}g^B_{vj}+\sum_{v\notin V_j}g^A_{vj}-d_j$, et les scalaires retirent $\sum_{v\in V_j}\delta_{vj}$. Le total est $\sum_vg^A_{vj}-d_j+\sum_{v\in V_j}(g^B_{vj}-\delta_{vj}-g^A_{vj})=a_j$, puisque $h_{vj}=0$ pour $v\in C\setminus V_j$.

Pour $j=m$ : $K^my_C^{\,m}I_0\subseteq p^{\sum_ja_j}I_m$ et $\sum_ja_j=\sum_j(\sum_vg^A_{vj}-d_j)+\sum_{v\in C}S_v$. Le terme d'indice $C$ de $D_B$ porte en plus le scalaire $p^{\sum_{v\in B\setminus C}S_v}$ : l'exposant total est $G_B$ pour chaque $C$. $\square$

C'est la démonstration de [Ad], théorème 10.5, et l'énoncé est celui de `LowTermBound` (E25) : l'exposant par relèvement y est $\sum_{v\in VV}\max(G_n-PR_n,G_{0n})+\sum_{v\notin VV}G_{0n}-dG_j$, qui est $a_j$ avec $C=B=VV$. On reconnaît la formule du gain de B.5 : **le $\max(g^U-\mathrm{Pr},g^0)$ de la formule vient du choix, relèvement par relèvement, entre transporter un opérateur de Hecke (coût $\delta$, gain $g^B$) et ne rien faire (gain $g^A$)**. Et $D_B$ est le sous-réseau $P$ de B.1, dont l'indice est payé par $\tau_p$.

L'hypothèse (L) est le lemme 10.2 de [Ad] : elle réunit la borne sur les jets (le gain tronqué, C19) et le passage des jets aux réseaux (C20, `adm7`). L'hypothèse (T) est son lemme 10.4, conséquence de la relation de Hecke (C21). Ce sont D9 et D10, non rédigées.

**La route entière.**

$$\underbrace{\text{jets}}_{\text{C19, D9}}+\underbrace{\text{jets}\to\text{réseaux}}_{\text{C20}}\Rightarrow(\mathrm L)\ ;\quad\underbrace{\text{relation de Hecke}}_{\text{C21, D10}}\Rightarrow(\mathrm T)\ ;\quad(\mathrm L)+(\mathrm T)\ \overset{\text{D11}}\Longrightarrow\ \text{composition}\ \Rightarrow\ \text{service}\ \overset{+\ \text{accouplement final}}\Longrightarrow\ \texttt{adm2}\ \Rightarrow\ (\mathrm V)\ \Rightarrow\ B_u(N_u)\subseteq C .$$

**Ce qui est démontré ici, et ce qui reste admis.** Démontrés : la composition (D11) sous (L) et (T) ; l'intégralité sur les vecteurs tests sous (V). Fait en version 0.35 (carnet, E104) : le passage de (V) à l'inclusion entière, par la factorisation $P_{u,t}(\varphi)(F)=\zeta_{u,t}\,B_u(\varphi)(\iota_tP_qF)$ avec $\zeta_{u,\mu_w}$ unité en $w$ (`PairingFactorsThroughPeriods`) et le recollement de la cible. Lus et situés, mais admis : le dictionnaire de l'étage 2 ; l'assemblage de `famU`, c'est-à-dire l'identification des corrections $F$ et $E$ ; le passage de la composition au service (comparaison des réseaux aux deux extrémités, `CmpLite`, hypothèse 10.6 de [Ad]). Non rédigés : (L) et (T). *(Version 0.46.)* Depuis : (L) est traité en B.9 (bornes sur les jets, théorème de flot dans le cas utilisé) et en B.11 (des jets aux réseaux), (T) en B.10 ; l'identification des corrections et le passage au service sont repris ci-dessous (versions 0.42 et 0.44). Restent admis de cette liste : le dictionnaire de l'étage 2, les formules de $F$ et $E$ et l'énoncé de comparaison `CmpLite`, certifiés.

**Les corrections $F$ et $E$, et le passage au service (version 0.42).** Trois points de l'étage 3 et de l'étage 4 sont lus sur l'export (carnet, E115).

*Les formules.* $F$ et $E$ ne sont pas des données libres : deux clauses (`FDef`, `EDef`) les fixent par des formules explicites (`Fval`, `Eval`), selon le premier $p$ sous $w$. On note $v_{D\Gamma}$ la valuation en $p$ du dénominateur $D_\Gamma$ des ordres de stabilisateurs du mot $u$.

| Premier $p$ sous $w$ | $F_j(w)$ | $E_{u,j}(w)$ |
|--------------------|------------------------|--------------------------------------------------|
| premier auxiliaire $T$ | selon sa classe (lignes suivantes) | $2\sum_\tau W_\tau+fN_m+\frac14N_{\rm tops}(t+1)(m+1)$ si la place est vue, 0 sinon |
| de type, $g_0$ ou $g_1$ | $F^{\rm type}_j$ | $v_{D\Gamma}+F^{\rm type}_j+v_{NN}+c_gf\,(N_m^2+m^2\eta_{\rm sz})$ |
| ramifié $d$ | $F^{\rm ram}_j$ | $v_{D\Gamma}+F^{\rm ram}_j+\frac12\max_u\sum_tc_D(u,j,t)$ |
| inerte ou signal, $p\le X''$, $h_p=0$ | $\sum_\tau\frac{(k-1)w_j(\tau)}{p^2-1}$ | $v_{D\Gamma}+c\,fN_m^2\log_pa+\sum_\tau\frac{w_j(\tau)}{p^2-1}$ |
| inerte ou signal, $p\le X''$, $h_p\ne0$ | $\frac1{n'}\sum_z\mathrm{FOrb}_j(p,z)$ | $v_{D\Gamma}+\big(\frac1{n'}\sum_{z\ \text{de sorte A}}\mathrm{FOrb}_j(p,z)\big)_++\gamma_pN_{BC}\,(b+\eta_{\rm sz}+1+3S_c)+\frac{c_6}p\sum_{z\ \text{de sorte B, C}}w_j(z)+\text{pertes de chiffres}$ |
| autre | $0$ | $v_{D\Gamma}$ |

Aux premiers de type et au premier ramifié, $F$ figure dans $E$ et s'en va : on n'y réclame aucun gain, seulement une perte bornée. Aux premiers inertes, $F$ est le terme de flot de B.9 (`FOrb`), et $E$ en retire la part des places de sorte A et les deux pertes de B.9.

*La compensation de l'accouplement final.* L'énoncé du service (`kernel_valuation_served`) dit : hors du premier auxiliaire et des premiers exceptionnels, si l'image locale de $x$ est dans le sous-réseau $P$ de B.1, les colonnes de $K^mx$ sont de valuation au moins
$$\sum_jg_j(p_w)+\sum_j\big(F_j(w)-E_{u,j}(w)\big)+v_{D\Gamma}(u,w)=\sigma_w+v_{D\Gamma}(u,w).$$
L'accouplement final (`TwistedPeriodAdmissible`) perd au plus $e_w\,v_{D\Gamma}(u,w)$. La période est donc nulle ou de valuation $\ge e_w\sigma_w$, donc $\ge\lfloor e_w\sigma_w\rfloor$ : c'est `adm2`. **Le terme $v_{D\Gamma}$ que le service ajoute est exactement ce que l'accouplement final retire.** L'identification des corrections, laissée ouverte à l'étage 3, se réduit à cette ligne, une fois les formules du tableau admises.

*Du local au global.* La composition (étage 5) vit sur une chaîne locale de réseaux $I_j$ ; le service porte sur la chaîne tordue globale. Le lien est l'énoncé `CmpLite` : il existe des applications de comparaison $c_j$, des réseaux globaux d'étage $j$ vers les espaces locaux, telles que (i) $c_0$ prolonge la comparaison à la source ; (ii) si $y=K_jx$, alors $c_{j+1}(y)=K^{\rm loc}_j\,c_j(x)$ ; (iii) à l'étage $m$, une valuation $\ge s$ de $c_m(y)$ dans $I_m$ entraîne une valuation $\ge s$ de $y$ dans le réseau global. Alors, si $c_0(x)\in D_B$ : par (ii), $c_m(K^mx)=(K^{\rm loc})^m\,c_0(x)$ ; par le théorème de composition, ce vecteur est dans $p^{G_B}I_m$ ; par (iii), $K^mx$ est de valuation $\ge G_B$. Les clauses (i) et (iii) sont les deux extrémités de l'hypothèse 10.6 de [Ad].

*L'exposant sur l'instance (version 0.44).* L'égalité cherchée se lit sur quatre énoncés de l'export (carnet, E122).

1. `TupleLatticeValuation` ne porte que sur les *places d'indice* (`GIdx`) : $p\ge5$ inerte, hors du niveau et de $T$, avec $h_p$ d'ordre pair (`HNeZero` ; en particulier $h_p\ne0$). Il dit, en chacune de ces places $w$ non exceptionnelle : tout $F$ du sous-réseau $P$ de B.1 est de valuation $\ge\sum_jg_j(p_w)+\mathrm{low}$, avec $\mathrm{low}=\sum_j(F_j-E_{u,j})+v_{D\Gamma}$ (`LatticeGrowthAtPlace`, `lowS`). Il vient du théorème de composition, appliqué au système de la chaîne tordue (`first_in_local_models`, `unit_bound_of_sum_over_primes`).
2. La composition demande, outre l'admissibilité, une clause de *bornes basses* : des réels $\mathrm{Fn}(v,j)$ aux places $v$ du système qui ne sont pas des orbites servies, tels que les jets y soient de valuation $\ge\mathrm{Fn}(v,j)$ (`LowAt`), et
$$\mathrm{low}\ \le\ \sum_{j=1}^m\ \sum_{v\ \text{non servie}}\mathrm{Fn}(v,j)\ -\ \sum_{l<m}d_\Gamma(l),$$
où $d_\Gamma(l)$ majore la valuation des ordres de stabilisateurs au niveau $l$ : c'est ce que coûte le passage aux classes de B.10.
3. Les places non servies sont les orbites du *second plongement* : mêmes longueurs, aucun sommet, en bijection avec les orbites servies (`places_off_first_orbits`). La borne de jets y est le terme de flot diminué de son erreur : $\mathrm{Fn}=\mathrm{FOrb}_j-\mathrm{errF}_j$ pour $p\le X''$ (`local_model_bound_place_over_second_embedding`). C'est le théorème de flot de B.9, sans terme de sommet.
4. Reste une inégalité entre nombres (`low_term_le_second_real_place_bounds`), que voici.

> **Lemme (bornes basses).** Soit $p$ une place d'indice. Si $d_\Gamma(0)=0$ et $d_\Gamma(l)\le v_{D\Gamma}$, alors
> $$\sum_{j=1}^m\big(F_j-E_{u,j}\big)+v_{D\Gamma}\ \le\ \sum_{j=1}^m\ \sum_{t}\big(\mathrm{FOrb}_j(t)-\mathrm{errF}_j(t)\big)-\sum_{l<m}d_\Gamma(l),$$
> où $t$ parcourt les orbites du second plongement, et où les termes en $t$ sont remplacés par 0 si $p>X''$.

*Démonstration.* Si $p>X''$, alors $F_j=0$ et $E_{u,j}=v_{D\Gamma}$ : le premier membre vaut $-(m-1)v_{D\Gamma}$, et l'on conclut comme à la fin. Soit $p\le X''$ et $j$ fixé. Les positions sont les couples (plongement, élément de $H$), et l'orbite d'une position reste dans son plongement. Par `FDef`, $F_j=\frac1{n'}\sum_z\mathrm{FOrb}_j(z)$, somme sur toutes les positions ; comme $\mathrm{FOrb}_j$ est constant le long d'une orbite (`FOrb_step`), c'est la somme sur les orbites. On la coupe selon le plongement : $F_j=F^A_j+F^B_j$, et $F^B_j=\sum_t\mathrm{FOrb}_j(t)$. Par définition (`Eval`, `EatI`), $E_{u,j}=v_{D\Gamma}+\max(0,F^A_j)+R_j$, où $R_j$ réunit quatre termes portant sur le second plongement $B$ : $\gamma_p\,\#\mathrm{sommets}_B\,(b+\eta_{\rm sz}+1+3S_c)$, $\frac{c_6}p\sum_{z\in B}w_j(z)$, les chiffres $\#B\cdot N_{j-1}N_j(\log_p(4n'N_ma)+1)$, et $\mathrm{dl}_1\#B\cdot N_m^2\log_p2a+\mathrm{dl}_2\#\mathrm{sommets}_B\log_p^22a$. (Un cinquième terme, `EatX`, n'existe que pour un ordre impair.) L'erreur $\mathrm{errF}_j(t)$ a les mêmes quatre termes, restreints à l'orbite de $t$ ; en sommant sur les orbites, $\sum_t\mathrm{errF}_j(t)=R_j$. Donc
$$F_j-E_{u,j}=\big(F^A_j-\max(0,F^A_j)\big)+\sum_t\big(\mathrm{FOrb}_j(t)-\mathrm{errF}_j(t)\big)-v_{D\Gamma}\ \le\ \sum_t\big(\mathrm{FOrb}_j(t)-\mathrm{errF}_j(t)\big)-v_{D\Gamma}.$$
En sommant sur $j$ et en ajoutant $v_{D\Gamma}$, il reste $-(m-1)v_{D\Gamma}$, et $\sum_{l<m}d_\Gamma(l)=\sum_{l=1}^{m-1}d_\Gamma(l)\le(m-1)v_{D\Gamma}$. $\square$

*Lecture.* $E$ retire de $F$ exactement ce que la preuve ne sait pas payer : la part $F^A$ des orbites servies, que le gain $g_j$ remplace, et l'erreur du théorème de flot. Le terme $v_{D\Gamma}$ de chaque étage paie un passage aux classes ; il y en a $m-1$, et le dernier $v_{D\Gamma}$ est celui que l'accouplement final retire. Les deux hypothèses sur $d_\Gamma$ font partie de l'admissibilité au site (`SiteAdm`).

*Ce qui reste.* Le théorème de flot aux orbites du second plongement : il est démontré en B.9 sous deux hypothèses lues sur l'export, avec une constante raccordée à $c_6$ en version 0.45 (B.9, lemme du pont). Le théorème de composition avec bornes basses est certifié ; sa lecture est en B.9 et B.10. Les autres lignes du tableau ($h_p=0$, ordre impair, premiers signaux, ramifiés, types $g$) n'entrent pas dans `TupleLatticeValuation` : $F$ et $E$ n'y servent qu'au bilan global (A5).

## B.9 Le gain tronqué (D9)

C'est la borne sur les jets qui entre dans l'hypothèse (L) de B.8. On démontre ici les deux bornes du théorème 9.1 de [Ad], en détaillant sa preuve, que j'ai vérifiée pas à pas. Elles valent sous une hypothèse (H) sur le noyau. La comparaison avec l'export, faite à la fin en plusieurs étapes dont les premières étaient erronées, aboutit à ceci : (H) et les deux bornes sont certifiées sous ces formes mêmes, et l'export contient en plus un second théorème, de flot, qui donne la correction $\mathcal L$ du bilan.

**Cadre.** $p$ est un premier impair, $v$ la valuation $p$-adique sur $\mathbb C_p$, $\mathcal O$ son anneau d'entiers, $\varpi$ une racine de $\varpi^{p^2-1}=p$. On pose $\gamma_p=\frac p{p^2-1}=\frac1{p-1}-\frac1{p^2-1}$.

Les *positions* sont les $s\in\mathbb Z/2\nu$. À chaque position sont attachées une matrice de variables $X_s=(X_{s,a,b})$, de taille $r_0\times r_1$, et une matrice de variables de cadre $Y_s$, de taille $r_0\times r_0$. Pour une suite $I$ de $h$ indices de colonnes distincts, $M_{s,I}=\det\big((Y_sX_s)_{[h],I}\big)$ est un mineur de hauteur $h$. On fixe un produit $P$ de tels mineurs : un par colonne du diagramme de poids en chaque position.

On fixe un ensemble $T$ de positions, les *sommets*. Pour $s\in T$, $\alpha_s$ est le nombre de colonnes de hauteur 1 en $s$ ; on pose $\alpha_s=0$ hors de $T$. Une fois ces colonnes retirées, il reste en $s$ un nombre $C_s$ de colonnes, de hauteur totale $B_s$. Le degré de $P$ en $X$ est $D=\sum_s(\alpha_s+B_s)$. Pour $s\in T$, $E_s$ est l'ensemble des $j\in\{1,3,\dots,2\nu-1\}$ tels que $s+j\in T$. Enfin $d_p(0)=0$, $d_p(n)=1+\lfloor\log_pn\rfloor$, et
$$\Delta=\sum_s\big(r_1d_p(\alpha_s)+r_0r_1d_p(B_s)\big)+\sum_{s\in T}d_p(\alpha_s)^2,\qquad g_A=\sum_{s\in T}\ \sum_{\substack{d\ge1\ \text{impair}\\ d\notin E_s}}\Big(\frac{\alpha_s}{p^d}-C_{s+d}\Big)_+-\Delta .$$

Pour une série Θ en les $X$, l'accouplement est $\langle P,\Theta\rangle=(P(\partial_X)\Theta)(0)$, polynôme en les variables de cadre.

**L'hypothèse sur le noyau.** Soit $S_{s,a,b}=\sum_{l\ge0}(-1)^lX_{s-2l,a,b}^{\,p^{2l}}$ et, pour des $\upsilon_s\in\mathcal O$, $h=\sum_{s,a,b}\upsilon_s\,S_{s,a,b}^{\,p}\,S_{s+1,a,b}$. On suppose
$$\Theta(\varpi X)=\sum_{i\ge0}p^{-i}\,h^i\,U_i,\qquad U_i\in\mathcal O[[X]].\tag{H}$$
$S$ est le logarithme d'un groupe formel de hauteur 2, à l'échelle $\varpi$ : le décalage de position $-2l$ et l'exposant $p^{2l}$ sont l'action du Frobenius. (H) dit que le noyau, à cette échelle, est une exponentielle de $h/p$ à des facteurs entiers près.

> **Théorème.** Sous (H), tout coefficient $c$ de $\langle P,\Theta\rangle$ en les variables de cadre vérifie $v(c)\ge g_A$.

*Démonstration.* Toutes les bornes sont coefficient par coefficient en $Y$.

*1. Les colonnes de hauteur 1 deviennent des dérivées en une variable.* Soit $\xi_{s,a}=(Y_s)_{1a}$. Une colonne de hauteur 1 en $s$, d'indice $b$, contribue à $P$ le facteur $\sum_a\xi_{s,a}X_{s,a,b}$ ; soit $e_{s,b}$ le nombre de ces colonnes, de sorte que $\sum_be_{s,b}=\alpha_s$, et $Q$ le produit des mineurs restants. On introduit des variables $t_{s,b}$, nulles hors des sommets, et $(\xi t)_{s,a,b}=\xi_{s,a}t_{s,b}$. Comme $(\sum_a\xi_a\partial_{X_{a,b}})^e\,\Theta=e!\,[t^e]\,\Theta(X+\xi t)$ et que $P$ est homogène de degré $D$,
$$\varpi^D\langle P,\Theta\rangle=e!\ \Big(Q(\partial_X)\,[t^e]\,\widetilde\Theta(X+\xi t)\Big)\Big|_{X=0},\qquad\widetilde\Theta(X)=\Theta(\varpi X),\quad e!=\prod_{s,b}e_{s,b}! .$$

*2. Développement de $h$ modulo $p$.* Modulo $p$, l'élévation à la puissance $p$ est additive. Donc $S_{s}^{\,p}(X+\xi t)\equiv\sum_l\pm\big(X_{s-2l}^{p^{2l+1}}+\xi^{p^{2l+1}}t_{s-2l}^{p^{2l+1}}\big)$ et $S_{s+1}(X+\xi t)\equiv\sum_k\pm\big(X_{s+1-2k}^{p^{2k}}+\xi^{p^{2k}}t_{s+1-2k}^{p^{2k}}\big)$. Dans le produit, les termes de degré $<p$ en $X$ sont de deux sortes, à coefficients entiers près, avec $d=2l+1$ impair et la position $s$ renommée :

- *purs* : $t_{s,b}^{\,p^d}\,t_{s+d-2k,b}^{\,p^{2k}}$, $k\ge0$ ;
- *linéaires* : $t_{s,b}^{\,p^d}\,L_{s,d,b}(X)$, où $L_{s,d,b}$ est une forme linéaire en les $X_{s+d,a,b}$, $a$ variable, de coefficients $\ell_{s,d}=(\xi_{s,a}^{\,p^d})_a$ **indépendants de $b$**.

En effet un facteur $S^p$ qui fournit un $X$ est de degré $\ge p$ en $X$, et un facteur $S$ qui fournit un $X$ n'est de degré 1 que pour $k=0$. Ainsi $h(X+\xi t)=h'+pV$, où $h'$ est la somme de ces termes et d'une série entière $Z$ de degré $\ge p$ en $X$, et $V$ est entière sans terme constant. Alors $p^{-i}h^i=(h'/p+V)^i$ est une combinaison entière des $(h'/p)^{i'}$, $i'\le i$, à coefficients séries entières. Il suffit de borner la contribution d'un terme
$$p^{-i}\cdot(\text{produit de }A\text{ facteurs purs, }B\text{ facteurs linéaires, }z\text{ facteurs de }Z)\cdot W,\qquad i=A+B+z,$$
avec $W$ entière, affecté du coefficient multinomial de son choix dans $(h')^i$.

*3. Les facteurs linéaires passent sur $Q$.* Pour une forme linéaire $L=\sum_x\ell_xX_x$, $\langle Q,L\,G\rangle=\langle D_\ell Q,G\rangle$ avec $D_\ell=\sum_x\ell_x\partial_{X_x}$. Si $k_{s,d,b}$ est la multiplicité de $L_{s,d,b}$, le produit des facteurs linéaires remplace donc $Q$ par
$$\prod_{s,d,b}k_{s,d,b}!\ \cdot\ [\tau^k]\,Q\Big(X+\sum_{s,d,b}\tau_{s,d,b}\,\ell_{s,d,b}\Big)=:\prod k!\cdot Q' .$$
Le coefficient multinomial, multiplié par $\prod k!$, est divisible par $B!$ : c'est $\binom i{A,B,z}$ fois deux multinomiaux fois $B!$. Le polynôme $Q'$ est à coefficients entiers, de degré $\sum_sB_s-B$ en $X$, et $\langle X^n,G\rangle=n!\,[X^n]G$. La contribution du terme est donc de valuation au moins
$$v(e!)+v(B!)+v(n!)-(A+B+z),$$
pour un multi-indice $n$ avec $|n|=\sum_sB_s-B$, de degré $\le B_s$ en chaque position, et $pz\le|n|$ puisque chaque facteur de $Z$ est de degré $\ge p$ en $X$.

*4. Les factorielles.* Par la formule de Legendre, $v(m!)\ge\frac m{p-1}-d_p(m)$. Pour $e!$ : les $e_{s,b}$ ont pour somme $\alpha_s$ et sont au plus $r_1$ par position, d'où $v(e!)\ge\frac{\sum\alpha_s}{p-1}-\sum_sr_1d_p(\alpha_s)$. Pour $n!$ : au plus $r_0r_1$ entrées par position, d'où $v(n!)\ge\frac{\sum B_s-B}{p-1}-\sum_sr_0r_1d_p(B_s)$. Pour $B!$ : soit $b_{s,d}=\sum_bk_{s,d,b}$ ; $\prod_{s,d}b_{s,d}!$ divise $B!$, et le degré disponible en $t_s$ donne $p^db_{s,d}\le\alpha_s$, donc en chaque sommet au plus $d_p(\alpha_s)$ valeurs de $d$ ont $b_{s,d}>0$, chacune perdant au plus $d_p(\alpha_s)$ ; d'où $v(B!)\ge\frac B{p-1}-\sum_{s\in T}d_p(\alpha_s)^2$. La somme des trois est $\ge\frac D{p-1}-\Delta$.

On retire $\varpi^D$, de valuation $\frac D{p^2-1}$ : il reste $\gamma_pD-\Delta-A-B-z$. Comme $z\le\frac1p\sum B_s\le\gamma_p\sum B_s$, chaque terme contribue avec une valuation au moins
$$\gamma_p\sum_s\alpha_s-A-B-\Delta .\tag{5}$$
*Chaque facteur de $h/p$ coûte 1, et la dérivation rapporte $\gamma_p$ par unité de degré.* Il reste à compter les facteurs.

*5. Le comptage.* Un facteur pur $t_{s,b}^{p^d}t_{s',b}^{p^{2k}}$, $s'=s+d-2k$, n'est non nul que si $s$ et $s'$ sont des sommets. Les exposants $p^d$ et $p^{2k}$ sont distincts ; on affecte le facteur au sommet de plus grand exposant. De ce sommet, l'autre est à une distance impaire positive $|d-2k|$ vers l'avant ; son plus petit résidu positif $j$ modulo $2\nu$ est impair, donc dans $E_{\cdot}$ du sommet d'affectation, et l'exposant y est au moins $p^j$. Soit $a_{s,j}$ le nombre de facteurs purs affectés à $s$ avec le résidu $j$. Pour tout impair $j\ge1$ :
$$a_{s,j}+b_{s,j}\le\frac{\alpha_s}{p^j},\qquad a_{s,j}=0\ \text{si}\ j\notin E_s,\qquad b_{s,j}\le C_{s+j}.$$
La première inégalité compte le degré en $t_s$, qui vaut $\alpha_s$. La troisième est le point clé. Fixons $(s,j)$. Les translations $\tau_{s,j,b}\,\ell_{s,j}$ changent, à la position $s+j$, la colonne $b$ de $Y_{s+j}X_{s+j}$ en lui ajoutant $\tau_{s,j,b}\,w$, où $w=Y_{s+j}\,\ell_{s,j}$ est **le même vecteur pour tous les $b$**. Un déterminant est multilinéaire et alterné en ses colonnes : deux colonnes remplacées par $w$ l'annulent. Chaque mineur est donc de degré au plus 1 en l'ensemble des variables $\tau_{s,j,\cdot}$, et il y a $C_{s+j}$ mineurs en $s+j$.

En sommant, avec $\sum a_{s,j}=A$, $\sum b_{s,j}=B$ :
$$A+B\le\sum_{s\in T}\Big(\sum_{j\in E_s}\frac{\alpha_s}{p^j}+\sum_{j\ \text{impair},\ j\notin E_s}\min\Big(\frac{\alpha_s}{p^j},C_{s+j}\Big)\Big).$$
Comme $\sum_{j\ \text{impair}}p^{-j}=\gamma_p$ et $u-\min(u,C)=(u-C)_+$, (5) donne $v(c)\ge\sum_{s\in T}\sum_{j\notin E_s}(\alpha_sp^{-j}-C_{s+j})_+-\Delta=g_A$. $\square$

**Lecture.** La dérivation d'ordre $\alpha_s$ en un sommet rapporte $\gamma_p\alpha_s$. Le noyau peut reprendre ce gain de deux façons, à raison de 1 par facteur de $h/p$ :

- en appariant le sommet $s$ à un autre sommet à distance $j\in E_s$ : rien ne limite ces facteurs, et le gain à cette distance est perdu ;
- en appariant $s$ à une position $s+j$ qui n'est pas un sommet, par un facteur linéaire : mais les mineurs en $s+j$ n'absorbent chacun qu'un seul de ces facteurs. Le gain à la distance $j$ est donc ce qui dépasse le nombre de colonnes, $(\alpha_sp^{-j}-C_{s+j})_+$.

**Le seuil de la troncature est un nombre de colonnes**, et il vient de ce qu'un déterminant est alterné. Dans la preuve, $C_{s+j}$ est la hauteur de colonne $w_j$ au partenaire (B.5) : c'est le nœud de la quadrature de Riesz.

**La seconde borne.** Pour une partie $J$ d'indices de colonnes, soit $N_J$ le nombre de colonnes de hauteur 1 d'indice hors de $J$ aux sommets pairs, ou dans $J$ aux sommets impairs, augmenté de la somme des $|I\cap J|$ sur les mineurs restants aux positions impaires. Soit
$$g_B=\gamma_p\sum_{s\in T\ \text{pair}}\alpha_s+\sum_{s\in T\ \text{impair}}\ \sum_{d\ge1\ \text{impair}}\Big(\frac{\alpha_s}{p^d}-C_{s+d}\Big)_+-\Delta .$$

> **Théorème (suite).** Sous (H), $v(c)+N_J\ge g_B$ pour toute partie $J$.

*Démonstration.* On repart de (5). Aux sommets impairs on garde $b_{s,j}\le\min(\alpha_sp^{-j},C_{s+j})$. Il suffit de montrer que $A+\sum_{s\ \text{pair}}\sum_jb_{s,j}\le N_J$ ; alors $v(c)\ge\gamma_p\sum\alpha_s-\sum_{s\ \text{impair}}\sum_j\min(\alpha_sp^{-j},C_{s+j})-N_J-\Delta=g_B-N_J$. Un facteur pur relie deux sommets à distance impaire, donc un pair et un impair, avec le même indice $b$ ; il consomme au moins une unité de degré en $t_{s,b}$ au sommet pair et une au sommet impair. On lui fait payer celle du sommet pair si $b\notin J$, celle du sommet impair si $b\in J$. Un facteur linéaire issu d'un sommet pair avec $b\notin J$ consomme une unité de $t_{s,b}$ en ce sommet. Le degré total disponible dans ces variables est le nombre de colonnes de hauteur 1 comptées dans $N_J$. Restent les facteurs linéaires issus d'un sommet pair avec $b\in J$ : chacun agit sur la colonne $b$ d'un mineur en position impaire, et un mineur de colonnes $I$, linéaire en chaque colonne, en absorbe au plus $|I\cap J|$. $\square$

Avec $J=\emptyset$ : $v(c)\ge g_B-\sum_{s\ \text{pair}}\alpha_s$. Le terme $N_J$ est ce que rattrape l'exposant d'arête $E_v$ de l'hypothèse (L) (B.8) quand on transporte un opérateur de Hecke de type $J=[i_v]$.

**D'où vient (H).** De l'intégralité du noyau thêta renormalisé (C17) : $\Theta=U\cdot\exp(-\sum\beta)$ avec $U$ entière, jointe au calcul de la série β en hauteur 2, qui donnerait $\exp(-\sum\beta)(\varpi X)\in\mathcal C(h_\upsilon)$ ([Ad], (9.5), qui renvoie à son manuscrit). Ce calcul est rédigé ci-dessous (version 0.42) ; sa contrepartie certifiée est `LemmaS`, décrite plus bas.

**(9.5), rédigée (version 0.42 ; d'après [Ad1], § 9.1 et 9.2).** On note $\operatorname{lg}(X)=\sum_{j\ge0}X^{p^{2j}}/p^j$ le logarithme du groupe formel de hauteur 2, $\mathcal A(X,Y)=\sum_{0\le i\le j}X^{p^{2i}}Y^{p^{2j+1}}/p^{\,i+j+1}$, $Q_{c,c'}=c\,\mathcal A(X,Y)-c'\mathcal A(Y,X)$, et $f\simeq g$ si $\exp(f-g)$ est entière. Le calcul a quatre pas.

1. *La forme de β* ([Ad1], théorème 9.3). Si tout monôme de β contient les deux variables, si β et sa transposée sont des cocycles à une série entière près pour la loi de groupe ($d_F\beta\simeq0$), et si $\beta(\zeta X,Y)\simeq\beta(X,\zeta^pY)$ pour $\zeta^{p^2-1}=1$, alors $\beta\simeq Q_{c,\sigma c}$ avec $|c|\le1$ et $\sigma^2c=c$. Ce sont les quatre propriétés `BHyp` de l'export. Les outils sont le lemme de Dwork ($\exp\Psi$ est entière si et seulement si $\Psi^\sigma(X^p)\equiv p\Psi$ modulo $p$) et la description des séries à cobord entier.
2. *Le changement d'échelle.* Avec $\varpi^{p^2-1}=p$, le terme $(i,j)$ de $\mathcal A$ reçoit le coefficient $\varpi^{p^{2i}+p^{2j+1}}/p^{\,i+j+1}$, de valuation
$$\frac{p^{2i}+p^{2j+1}}{p^2-1}-(i+j+1)\ =\ \frac1{p-1}-1\ \ (i=j=0),\qquad\ge\frac1{p-1}+p-2\ \ (j\ge1).$$
L'exponentielle d'une série à coefficients de valuation $\ge\frac1{p-1}$ est entière. Il ne reste donc que le terme $XY^p/p$ : c'est l'énoncé `LemmaS` (valuations $\ge\frac1{p-1}-1$, et $\ge\frac1{p-1}$ hors des bipuissances).
3. *Les deux sommes* ([Ad1], théorème 9.4). Les arguments sont les paramètres $\varpi\,\mu(\Lambda)$, où μ est l'inverse de $\lambda(T)=\varpi^{-1}\operatorname{lg}(\varpi T)$. Or $\lambda\equiv T+T^{p^2}$ modulo $p$, donc $\mu\equiv\sum_l(-1)^lT^{p^{2l}}$ : c'est de là que vient $\mathsf S_s=\sum_l(-1)^lX_{s-2l}^{\,p^{2l}}$. Avec des bases duales pour passer des formes linéaires Λ aux positions, $\sum\big(c\,\mu(\Lambda)\mu(\Lambda')^p-\sigma(c)\mu(\Lambda')\mu(\Lambda)^p\big)=h_\upsilon+pV$, avec $h_\upsilon=\sum_s\upsilon_s\sum_{a,b}\mathsf S_s^{\,p}\mathsf S_{s+1}$ et $V$ entière.
4. *La classe.* $\exp\big(-\frac{\varpi^{p+1}}p h_\upsilon\big)=\sum_i\frac{h_\upsilon^i}{p^i}\cdot\frac{(-1)^i\varpi^{(p+1)i}}{i!}$, et $\operatorname{ord}\big(\varpi^{(p+1)i}/i!\big)=\frac i{p-1}-\operatorname{ord}(i!)\ge0$.

Donc $\exp(-\sum\beta)(\varpi X)=\exp\big(-\frac{\varpi^{p+1}}p h_\upsilon\big)\cdot V$ avec $V$ entière : c'est `RestGc` mot pour mot, et (H) en résulte. J'ai vérifié les pas 2, 3, 4 et le lemme de Dwork ; j'ai lu en entier la démonstration du pas 1, sans en refaire chaque étape.

**Comparaison avec les énoncés certifiés.** Il y en a deux, et c'est le second qui sert.

*Le théorème général* (`ThmAGauss`, `Loc.ThmA`). Hypothèses : le noyau est $U(g(\text{linéaire}))\cdot\exp(\pm\sum\beta)$ avec $U$ entière, $g$ l'inverse du logarithme $\sum_el^{-e}X_{s-2e}^{\,l^{2e}}$ de hauteur 2, et β vérifiant quatre propriétés générales (`BHyp` : coefficients dans un corps non ramifié, invariance par un tore, pas de bas bidegré, intégralité de deux exponentielles de cobords). Ce sont les hypothèses de (9.5), pas (H). Conclusion, avec $A_s$ la longueur de la première ligne du diagramme (toutes les colonnes), $\mathrm{cap}(s)$ la longueur de la deuxième ligne aux sommets et de la première ailleurs, donc $\mathrm{cap}=C$ :
$$v\ \ge\ \sum_{s\in T}\Big(\mathrm{topTerm}(s)-\gamma_l\,W_c(s)\Big)+\mathrm{Fnum}(D^l)-C_d\,d\,N_0N_1(\log_la+1),$$
où $\mathrm{topTerm}(s)=\sum_{e<d_{\rm top}(s)}\big(\frac{A_s}{l^e}-\mathrm{cap}(s+e)\big)_++\sum_{e>d_{\rm top}(s)}\frac{A_s}{l^e}$ (sommes sur $e$ impair, $d_{\rm top}(s)$ la distance au premier sommet suivant), $W_c(s)=\sup\{\mathrm{cap}(s-i):i\ \text{impair},\ l^i\le\mathrm{taille}(s-i)\}$, et $D^l_s$ est le degré restant : la taille du diagramme, diminuée de $A_s$ aux sommets.

*Le terme de flot.* $\mathrm{Fnum}(D)=\gamma_l\sum_sD_s-\mathrm{maxFlow}(D)$, où $\mathrm{maxFlow}(D)$ est le maximum de $\sum_{s,i}x_{s,i}$ sur les $x_{s,i}\ge0$ ($i$ impair) avec $\sum_il^ix_{s,i}+\sum_ix_{s-i,i}\le D_s$ pour tout $s$. On reconnaît le comptage de l'étape 5, étendu aux colonnes hautes : $x_{s,i}$ est le nombre de facteurs de $h/p$ de type $(s,i)$, chacun consommant $l^i$ unités de degré en $s$ et une en $s+i$. La preuve de [Ad] renonçait au gain des colonnes hautes ($\gamma_p\sum B_s$ ne servait qu'à payer $z$) ; l'énoncé certifié le garde.

> **Lemme (dualité faible).** Si $0\le\sigma_s\le1$ et $l^i\sigma_s+\sigma_{s+i}\ge1$ pour tous $s$ et $i$ impair, alors $\mathrm{Fnum}(D)\ge\sum_sD_s(\gamma_l-\sigma_s)$. En particulier $\mathrm{Fnum}(D)\ge0$.

*Démonstration.* Pour un flot $x$ : $\sum x_{s,i}\le\sum x_{s,i}(l^i\sigma_s+\sigma_{s+i})=\sum_s\sigma_s\big(\sum_il^ix_{s,i}+\sum_ix_{s-i,i}\big)\le\sum_s\sigma_sD_s$. Le choix $\sigma\equiv\gamma_l$ est admissible puisque $l\gamma_l\ge1$. $\square$

(L'export démontre l'égalité, `strongDuality` : $\mathrm{Fnum}$ est le maximum de ces minorants. Ce programme linéaire et sa dualité faible sont déjà exposés par M. Rubinstein dans son texte sur ζ, § III.5, daté du 22 novembre 2026 ; voir `biblio-grh.md`, § 10.)

*Le corollaire utilisé* (`Loc.Cor2`). Pour les diagrammes de la chaîne, dont le degré restant vaut $D^l_s=(k-1)w_s+E_s$ hors des sommets et $(k-3)w_s+E_s$ aux sommets, avec $0\le E_s\le4w_s$ :
$$v\ \ge\ \sum_{s\in T}\ \sum_{\substack{e\ \text{impair}\\ e\ne d_{\rm top}(s)}}\Big(\frac{\alpha_s}{l^e}-\mathrm{cap}(s+e)\Big)_++\mathrm{Fnum}\big((k-1)w\big)-\frac{11}l\sum_sw_s-\gamma_l\sum_{s\in T}W_c(s)-d\,N_0N_1(\log_la+1),$$
où $\alpha_s$ est la différence des deux premières lignes : le nombre de colonnes de hauteur 1, comme chez [Ad]. (Dans l'export le terme de flot y est écrit `lpF` ; l'égalité `lpF_eq_Fnum : lpF l d D = Fnum l d D` y est démontrée.) C'est ce corollaire, avec les constantes 11 et 1, que le pont `split_bound_eleven_one` fournit, et c'est lui que consomme `sum_over_primes_service`.

**Ce que la comparaison établit.**

- *Le terme principal certifié domine $g_A$.* Même numérateur $\alpha_s$, même seuil $\mathrm{cap}=C$, et moins d'exposants exclus : Lean n'exclut que $d_{\rm top}(s)$, [Ad] exclut tout $E_s$, qui le contient. S'y ajoute le terme de flot, positif par le lemme.
- *La formule du gain de la chaîne* (`G.g0`, B.5) exclut les exposants qui mènent pour la première fois à un autre sommet : c'est l'ensemble $E_s$ de [Ad]. Elle est donc sous le terme principal certifié, ce qui est le bon sens.
- *L'énoncé certifié a deux pertes que [Ad] n'a pas* : $\frac{11}l\sum_sw_s$ et $\gamma_l\sum_{s\in T}W_c(s)$.

**L'origine des deux pertes** (lecture de `thmAGauss_of` et de ses lemmes). La preuve certifiée est organisée autrement que celle de [Ad] : au lieu de compter les facteurs de $h/p$, elle attribue à chaque variable un *rayon* $\sigma_i\ge0$, et gagne $\gamma_l-\sigma_i$ par unité de degré. C'est le programme dual.

> **Proposition (forme duale).** Soit $F=\sum_ip^{-i}h^iU_i$ avec $U_i$ entières et $h$ combinaison entière de monômes $X_i^{p^\alpha}X_j^{p^\beta}$ pris dans un ensemble $\mathfrak M$. Soit $\sigma$ une fonction positive sur les variables telle que $p^\alpha\sigma_i+p^\beta\sigma_j\ge1$ pour tout monôme de $\mathfrak M$. Alors, pour tout multi-indice κ,
> $$v\big(\kappa!\,[X^\kappa]F\big)-\frac{|\kappa|}{p^2-1}\ \ge\ \sum_i\kappa_i(\gamma_p-\sigma_i)-\sum_id_p(\kappa_i).$$

*Démonstration.* Un monôme de $h^iU_i$ qui divise $X^\kappa$ contient $i$ monômes de $\mathfrak M$, soit $m_1,\dots,m_i$ ; leur produit divise $X^\kappa$, donc $i\le\sum_t(p^{\alpha_t}\sigma_{i_t}+p^{\beta_t}\sigma_{j_t})\le\sum_i\sigma_i\kappa_i$. Ainsi $v([X^\kappa]F)\ge-\sum\sigma_i\kappa_i$. Par Legendre $v(\kappa!)\ge\frac{|\kappa|}{p-1}-\sum d_p(\kappa_i)$, et $\frac1{p-1}-\frac1{p^2-1}=\gamma_p$. $\square$

(Le terme $\frac{|\kappa|}{p^2-1}$ est l'échelle $\varpi^{|\kappa|}$ : $F=\Theta(\varpi X)$.) C'est, sous l'hypothèse (H), la conclusion du lemme central de l'export (`LemmaRA`) : $\lvert\kappa!\,[X^\kappa]\Theta\rvert\le l^{-(\sum\kappa_i(\gamma-\sigma_i)-\#\text{variables}\cdot(\log_la+1))}$ dès que $l^\alpha\sigma_i+l^\beta\sigma_j\ge1$ pour chaque monôme *dangereux*. Le comptage de l'étape 5 et cette proposition sont duaux l'un de l'autre, au sens du lemme de dualité faible.

*Ce qui remplace (H) dans l'export.* Le lemme `LemmaS` démontre, à partir des quatre propriétés de β : à l'échelle $\varpi$, tous les coefficients de β sont de valuation $\ge\frac1{l-1}-1$, et ceux qui ne sont pas des *bipuissances* $X_s^{l^\alpha}X_{s'}^{l^\beta}$, avec $s$ pair, $s'$ impair et $s+\alpha=s'+\beta$, sont de valuation $\ge\frac1{l-1}$, donc inoffensifs. Or les monômes de $h=\sum\upsilon_sS_s^pS_{s+1}$ sont exactement de cette famille : $X_{s-2l}^{p^{2l+1}}X_{s+1-2k}^{p^{2k}}$, avec $(s-2l)+(2l+1)=(s+1-2k)+2k$. `LemmaS` joue donc, pour le théorème de flot, le rôle que (H) joue pour le gain : mêmes monômes dangereux, coefficients quelconques. (Pour le gain, l'export passe bien par (H) elle-même : voir plus bas.)

*Comment les sommets et les seuils entrent.* Les variables sont les lignes $(s,k)$ des matrices. L'énoncé intermédiaire (`ThmAOp`) suppose que le cadre a été choisi pour que le coefficient de la bipuissance entre la première ligne d'un sommet $s_0$ et la ligne $k$ de la position $s_0+j$ soit nul modulo $l$, sauf pour des lignes *spécialisées*, dont le degré total est au plus $\mathrm{cap}(s_0+j)$. C'est l'alternance du déterminant de l'étape 5, vue du côté des lignes. Les rayons sont alors (`rowRad`) : $\varepsilon_s\ge l^{-d_{\rm top}(s)}$ pour la première ligne d'un sommet ; $\max(\sigma,1-l^j\varepsilon_{s_0})$ ou $\max(\sigma,l^{-|j|})$ pour une ligne spécialisée vers $s_0$ à distance $j>0$ ou $j<0$ ; et $\sigma_s$, solution duale optimale du programme de flot, pour les autres.

*Les deux pertes.*

- $\gamma_l\,W_c(s)$ **vient des lignes spécialisées en arrière d'un sommet** ($j<0$). Pour chaque impair $i$, au plus $\mathrm{cap}(s-i)\le W_c(s)$ unités de degré à la position $s-i$ voient leur rayon relevé à $l^{-i}$ ; la perte totale est au plus $W_c(s)\sum_{i\ \text{impair}}l^{-i}=\gamma_lW_c(s)$. Ce sont les bipuissances $X_{s-i}^{\,l^i}\cdot X_{s}$ où le sommet $s$ est le partenaire de degré 1. Dans la preuve de [Ad], ces termes sont dans la série $Z$ (degré $\ge p$ en $X$) : il les paie par $z\le\frac1p\sum B_s$, pris sur le gain des colonnes hautes, auquel il renonce par ailleurs.
- $\frac{11}l\sum_sw_s$ **ne vient pas du noyau**. C'est une perturbation du terme de flot (`local_bound_eleven_comparison`) : le degré restant réel $D^l_s$ diffère de $(k-1)w_s$ par un écart de valeur absolue $\le4w_s$, et remplacer l'un par l'autre dans $\mathrm{Fnum}$ coûte au plus $\frac{11}l\sum w_s$. L'argument est que la masse placée là où la variable duale est grande est petite (`IncomingBound` : $\sum_{\sigma_s\ge2/l}D_s\le\frac1l\sum D_s$).

**Conclusion sur l'écart.** Des deux lectures envisagées, c'est la première qui est la bonne, avec une nuance. Les deux preuves traitent le même phénomène avec deux comptabilités. [Ad] renonce au gain des colonnes hautes et s'en sert pour payer les facteurs de degré élevé ; il obtient $g_A$ sans autre perte. L'export garde ce gain (le terme de flot), paie séparément les facteurs qui visent un sommet ($\gamma W_c$), et arrondit le terme de flot ($\frac{11}l\sum w$). Aucune des deux bornes n'implique l'autre, mais elles ne se contredisent pas, et les pertes de l'export sont d'ordre $\frac1l\sum w$, à comparer au gain d'ordre $\frac1l\sum\alpha$ : un rapport $w/\alpha\approx1/x$.

**Le passage aux formules de la chaîne : il y a deux théorèmes, pas un.** La lecture du pont vers `G.g0` corrige ce qui précède sur un point essentiel. L'export contient **deux** bornes de jets indépendantes, qui servent à deux termes différents du bilan.

*Premier théorème : le gain, et c'est exactement celui de [Ad].* `GlobalTheory.KerGaussA.kvalGe_gainA` (229 déclarations en propre ; il n'utilise pas le théorème de flot) : pour le noyau standard, développé avec une série β standard (`BeStd`), tout coefficient de jet est de valuation au moins
$$\mathrm{gainA}=\sum_{s\in T}\ \sum_{\substack{e\ \text{impair}\\ \neg(e<d\ \text{et}\ s+e\in T)}}\Big(\frac{\alpha_s}{l^e}-\mathrm{cap}(s+e)\Big)_+-\Big(\sum_s\big(N_1d_l(\alpha_s)+N_0N_1d_l(\mathrm{taille}_s-\alpha_s)\big)+\sum_{s\in T}d_l(\alpha_s)^2\Big),$$
avec $\alpha_s$ la différence des deux premières lignes aux sommets et 0 ailleurs. C'est $g_A$ **terme pour terme** : mêmes exposants exclus (ceux de $E_s$), même seuil, et la perte de chiffres est Δ avec $r_0=N_0$, $r_1=N_1$, $B_s=\mathrm{taille}_s-\alpha_s$. Aucune autre perte. Son lemme source (`KerGaussA.kernel_bound`) a pour hypothèses une loi de groupe formel de type logarithme, une série β additive et compatible au Frobenius, et deux bases duales pour la trace : ce sont les hypothèses de [Ad], § 9.2. **Le théorème démontré en B.9 est donc certifié**, sous des hypothèses qui tiennent lieu de (H), et il est sur le chemin de `riemannHypothesis` (32 étapes).

De là à la chaîne : `orbit_bound_rec` conclut, pour chaque place inerte, chaque mot, chaque relèvement et chaque orbite $t_0$, que les jets de l'orbite sont de valuation $\ge\max(g^0_j(t_0),0)$, avec la formule `G.g0` de B.5 (`OrbitBoundWithoutOperator`). Le passage de $\mathrm{gainA}$ à $g^0$ est une monotonie, sous les hypothèses de forme (`Shape`) : $\alpha^{\rm chaîne}_s=a_s-2c_G\le\alpha_s$, $\mathrm{cap}\le\phi_j-\kappa_j+c_G$, et $\Delta\le\mathrm{dl}$ dès que les constantes de $\mathrm{dl}$ sont $\ge5$ et $\ge4$.

*Second théorème : le terme de flot, et c'est la correction $\mathcal L$ du bilan.* `Loc.Cor2` n'est pas consommé pour le gain. Il donne (`LowF.kval_orbit`) la borne suivante, énoncée pour les orbites de places de la seconde sorte (indice booléen `true`, là où les sommets sont d'indice `false` ; ce sont les orbites du second plongement, sans sommet : vérifié en version 0.44, voir B.8) : $\mathrm{FOrb}-\mathrm{errF}$, où
$$\mathrm{FOrb}_j(p,z)=\mathrm{Fnum}\big((k-1)\,w_j\ \text{le long de l'orbite de }z\big),$$
$$\mathrm{errF}=\gamma_p\,\#\mathrm{sommets}\cdot(b+\eta_{\rm sz}+1+3S_c)+\frac{c_6}p\sum_sw_j+\text{chiffres}+\mathrm{dl}.$$
Et la quantité `FInert`, que je lis comme la correction locale $F$ du bilan aux premiers inertes (le lien passe par `SizeData₂.FDef`, non déplié), est la moyenne $\frac1{n'}\sum_z\mathrm{FOrb}_j(p,z)$, qui vaut $\sum_\tau\frac{(k-1)w_j(\tau)}{p^2-1}$ quand $h_p=0$. Autrement dit : **$\mathcal L$ est le gain des colonnes hautes**, de poids $k-1$ fois les nœuds. C'est le terme que la preuve de [Ad] abandonne dans son théorème 9.1 et réintroduit comme « correction locale finie » $f(w)$.

*Où vont les deux pertes.* Dans $\mathrm{errF}$, donc dans la correction $E$ : $\gamma W_c$ y est majoré par $\gamma_p\,\#\mathrm{sommets}\cdot(b+\eta_{\rm sz}+1+3S_c)$, puisque $\mathrm{cap}\le b+\eta_{\rm sz}+1+3S_c$ (`Shape.capW`) ; $\frac{11}l\sum w$ y figure tel quel. La quantité `EatI` les réunit, et `FInert_sub_EatI` dit $\mathrm{FInert}-\mathrm{EatI}\le\sum_{t}(\mathrm{FOrb}-\mathrm{errF})$. Elles ne touchent donc pas le gain Γ ; elles entrent dans $E_u$, que la ligne A5 contrôle.

**Le théorème de flot, pour une orbite sans sommet (version 0.44).** C'est le cas dont B.8 a besoin : aux places d'indice, les orbites du second plongement n'ont pas de sommet et sont de longueur paire. On note $l=p$, $d$ la longueur de l'orbite, $\gamma=\gamma_l$. Les variables sont rangées par position $s\in\mathbb Z/d$. Pour un multi-indice κ, $D_s(\kappa)$ est le degré total de $X^\kappa$ en les variables de position $s$.

> **Proposition (flot).** On suppose :
>
> - (H) $F=\Theta(\varpi X)=\sum_ip^{-i}h^iU_i$, avec les $U_i$ entières et $h$ combinaison entière de monômes de $\mathfrak M$ ;
> - (B) $d$ est pair, et tout monôme de $\mathfrak M$ est $X^{l^\alpha}Y^{l^\beta}$ avec $X$ de position $s$, $Y$ de position $s'$, $s'-s$ impair et $\alpha-\beta\equiv s'-s\pmod d$.
>
> Alors, pour tout κ, le jet $\kappa!\,[X^\kappa]\Theta$ est de valuation $\ge\mathrm{Fnum}(D(\kappa))-\sum_id_p(\kappa_i)$. Si de plus $D_s=(k-1)w_s+E_s$ avec $0\le E_s\le4w_s$ et $k\ge2$, elle est $\ge\mathrm{Fnum}\big((k-1)w\big)-\frac4l\sum_sw_s-\sum_id_p(\kappa_i)$.

*Démonstration.* Soit σ une fonction positive sur $\mathbb Z/d$ avec $l^i\sigma_s+\sigma_{s+i}\ge1$ pour tout $s$ et tout $i$ impair $<d$. Soit un monôme de $\mathfrak M$, et $i\in[1,d)$ avec $i\equiv s'-s$ ; il est impair, et $\alpha=\beta+i+qd$. Si $q\ge0$, alors $\alpha\ge i$ et $l^\alpha\sigma_s+l^\beta\sigma_{s'}\ge l^i\sigma_s+\sigma_{s+i}\ge1$. Sinon $\beta\ge d-i$, qui est impair, et $s\equiv s'+(d-i)$ : $l^\beta\sigma_{s'}+l^\alpha\sigma_s\ge l^{d-i}\sigma_{s'}+\sigma_s\ge1$. La proposition de la forme duale s'applique, avec σ lue sur les positions : la valuation du jet est $\ge\sum_sD_s(\gamma-\sigma_s)-\sum d_p(\kappa_i)$. Le maximum sur σ du premier terme est $\gamma\sum D_s-\min_\sigma\sum D_s\sigma_s$. Or minimiser $\sum D_s\sigma_s$ sous ces contraintes est le programme dual de $\mathrm{maxFlow}(D)$ : la variable $x_{s,i}$ a le coefficient $l^i$ dans la contrainte $s$ et 1 dans la contrainte $s+i$. Par dualité des programmes linéaires, le minimum vaut $\mathrm{maxFlow}(D)$, d'où $\mathrm{Fnum}(D)$.

Pour la seconde borne, soit $D^0=(k-1)w$ et $\sigma^*$ optimale pour $D^0$. Alors
$$\mathrm{Fnum}(D)\ \ge\ \sum_sD_s(\gamma-\sigma^*_s)\ \ge\ \mathrm{Fnum}(D^0)-\sum_sE_s\sigma^*_s\ \ge\ \mathrm{Fnum}(D^0)-\frac4{k-1}\,\mathrm{maxFlow}(D^0),$$
car $E_s\le\frac4{k-1}D^0_s$ et $\sum D^0_s\sigma^*_s=\mathrm{maxFlow}(D^0)$. Enfin la contrainte $s$ donne $\sum_ix_{s,i}\le D^0_s/l$, donc $\mathrm{maxFlow}(D^0)\le\frac{k-1}l\sum_sw_s$. $\square$

*D'où viennent les hypothèses.* (H) est la relation (9.5), rédigée plus haut. (B) est la définition des bipuissances (`IsBiPower`) : $X_s^{l^\alpha}X_{s'}^{l^\beta}$ avec $s$ pair, $s'$ impair et $s+\alpha=s'+\beta$ dans $\mathbb Z/d$ ; `LemmaS`, énoncé pour $d$ pair, dit que les autres monômes de β sont sans danger. Les opérateurs de jets de l'export sont des produits de mineurs, combinaisons entières de monômes de mêmes degrés par position : la borne s'y transmet. La forme $D_s=(k-1)w_s+E_s$ est celle des diagrammes de la chaîne hors des sommets (`Loc.Cor2`).

*Comparaison.* L'export donne $\mathrm{FOrb}-\mathrm{errF}$, où l'erreur d'une orbite sans sommet est $\frac{c_6}p\sum_sw_s$ plus des chiffres : même forme, avec une constante $c_6$ au lieu de 4 (`Loc.Cor2` a 11). *(Version 0.45.)* Le pont qui applique l'énoncé local au noyau de la chaîne et les termes de chiffres sont repris ci-dessous. Deux cas ne sont pas couverts ici, et B.8 n'en a pas besoin : la longueur impaire, où l'export ajoute une perte (`EatX` : $(k-1)\sum w/p^3$) ; et les orbites à sommets, où s'ajoutent les termes de sommet et la perte $\gamma W_c$, qui servent au gain (énoncé certifié, comparé plus haut à $g_A$).

**Le pont vers le noyau de la chaîne (version 0.45).** L'énoncé que B.8 consomme est `kval_orbit` : pour $p\ge5$ inerte, $p\le X''$, $h_p$ d'ordre pair, et pour le noyau local de la chaîne écrit en coordonnées de lettres, les jets le long de l'orbite de $(\text{second plongement},t)$ sont de valuation $\ge\mathrm{FOrb}-\mathrm{errF}$. Il s'obtient en trois pas (carnet, E124).

1. *Le développement* (`exists_letterCoordinates_series_onePlace_alt`). Pour $p\ge5$ et une longueur paire, il existe une série β vérifiant les quatre propriétés `BHyp` telle que le noyau s'écrive $U'\cdot\exp(-\sum\beta)$ après la substitution $g$, avec $U'$ entière. C'est (9.5) pour le noyau de la chaîne.
2. *L'énoncé local* (`split_bound_eleven_one`). Pour toute donnée locale ainsi développée, `Cor2` vaut avec les constantes $C_6=11$ et $C_d=1$.
3. *L'arithmétique* (`orbitBound_overSecondEmbedding_anyBasePoint_alt`), que voici.

> **Lemme (pont).** Sous les hypothèses de forme (`Shape`) et de constantes (`CLarge`), la borne de `Cor2` appliquée à l'orbite de $(\text{second plongement},t)$ au niveau $i+1$ est $\ge\mathrm{FOrb}_{i+1}-\mathrm{errF}_{i+1}$.

*Démonstration.* La donnée locale de l'orbite (`orbLoc`) a $l=p$, $d=n_P$, les rangs $N_i<N_{i+1}$, les diagrammes de l'orbite, et pour sommets les positions de l'orbite qui sont des sommets : il n'y en a pas, l'orbite d'un premier inerte restant dans son plongement. On applique `Cor2` avec pour paramètre $a^2$, ce que permettent les clauses de `Shape`, $w_s$ le poids de la position et $E_s=\text{taille}_s-(k-1)w_s$. Ses hypothèses sont des clauses de `Shape` : $p\le X''\le a\le a^2$ (`xa`) ; les tailles sont $\le a^2$ (`sizeA`) ; $2\log_pa^2+2\le2\log_5a^2+2\le k-1\le N_i-1$ (`rankA`, et $N_i=k+i(t+1)$), d'où aussi $k\ge3$ ; $w_s>0$ (`wpos`) ; $0\le E_s\le4w_s$ hors des sommets (`low`). Sans sommet, la conclusion est
$$v\ \ge\ \mathrm{Fnum}\big((k-1)w\big)-\frac{11}p\sum_sw_s-d\,N_iN_{i+1}\,(2\Lambda+1),\qquad\Lambda=\log_pa\ge1.$$
Le premier terme est $\mathrm{FOrb}_{i+1}$. L'erreur d'une orbite sans sommet est $\mathrm{errF}=\frac{c_6}p\sum w+d\,N_iN_{i+1}(\log_p(4dN_ma)+1)+\mathrm{dl}_1\,d\,N_m^2\log_p2a$. Or $c_6\ge11$ et $\mathrm{dl}_1\ge2$ (`CLarge` : $3C_d\le1+\mathrm{dl}_1$), et $N_iN_{i+1}\le N_m^2$. Donc $N_iN_{i+1}(2\Lambda+1)\le N_iN_{i+1}(\Lambda+1)+N_m^2\Lambda\le N_iN_{i+1}(\log_p(4dN_ma)+1)+\mathrm{dl}_1N_m^2\log_p2a$. $\square$

*Raccord avec la proposition du flot.* Elle redonne `Cor2` sans sommet, avec 4 au lieu de 11 : son terme de chiffres $\sum_id_p(\kappa_i)$ porte sur $d\,N_iN_{i+1}$ variables d'exposant $\le a^2$, donc est $\le d\,N_iN_{i+1}(\log_pa^2+1)$, qui est le terme de `Cor2` avec $C_d=1$. La chaîne de B.8 est ainsi refaite de bout en bout, à deux énoncés près, certifiés et lus : le développement du pas 1, dont la source est (9.5), et la traduction de la borne de jets en clause de bornes basses (`local_model_bound_place_over_second_embedding`).

**Bilan de la comparaison, corrigé.**

| Terme du bilan | Borne de jets | Énoncé certifié | Chez [Ad] |
|----------------|-------------------------|--------------------------|---------------------------------|
| gain $g^0$ (dans Γ) | $g_A$, sans perte autre que les chiffres | `kvalGe_gainA`, `orbit_bound_rec` | théorème 9.1, première borne : **même énoncé** |
| correction $F$ (dans $\mathcal L$) | terme de flot sur les colonnes hautes | `ThmAGauss`, `Loc.Cor2`, `kval_orbit` | corrections locales $f(w)$, non démontrées dans [Ad] |
| pertes $\gamma W_c$, $\frac{11}l\sum w$ | — | dans `errF`, `EatI`, donc dans $E$ | — |
| gain $g^U$ | $g_B-N_J$, avec l'exposant d'arête | `RestBU`, `PointsLemma` (voir plus bas) | théorème 9.1, seconde borne, et lemme 10.2 |

L'appariement « théorème 9.1 ↔ `ThmAGauss` » du carnet (E23) était donc imprécis : le théorème 9.1 est `kvalGe_gainA`, et `ThmAGauss` est un énoncé de plus, que [Ad] n'a pas.

**La provenance de $g^U$, et le statut de (H).** En remontant $g^U$ depuis l'énoncé de composition, on trouve que tout le § 9 et le lemme 10.2 de [Ad] sont dans l'export, énoncé par énoncé, dans le système local abstrait (`FormalGroupSystem`, noté FGS).

*Les formules.* Dans `LowTermBound`, la borne $G_n$ doit être sous `FGS.Sys.gv`, qui est défini, non démontré : `gv = FGS.gB`, avec
$$\mathrm{gB}=\gamma_p\sum_{s\in T}\alpha_s-\sum_{s\in T\ \text{impair}}\ \sum_{e\ \text{impair}}\min\Big(\frac{\alpha_s}{p^e},\mathrm{cap}(s+e)\Big)-\mathrm{de},\qquad\mathrm{gA}=\sum_{s\in T}\ \sum_{e\ \text{impair},\ e\notin\mathrm{dSet}(s)}\Big(\frac{\alpha_s}{p^e}-\mathrm{cap}(s+e)\Big)_+-\mathrm{de}.$$
Ce sont $g_B$ et $g_A$ de [Ad], (9.2) et (9.1). La perte de transport est `FGS.Pr` $=\sum_{s\ \text{impair}}\big(r\,w_j(s)+\sum_{a>k+1-r}\lambda_s(a)\big)+\frac{n'rj(t+1)}2$, qui est $\delta_{vj}=n^{(j)}_r-A_v+\nu_vr(N_j-N_0)$ de B.10 terme pour terme ($n'=2\nu_v$, $N_j-N_0=j(t+1)$). Et `nc_Loc` relie les formules de la chaîne à celles-ci : `G.gU` et `G.g0` s'écrivent de la même façon avec $a_s-2c_G\le\alpha_s$ et $\phi_j-\kappa_j+c_G\ge\mathrm{cap}$.

*Les énoncés.* Les conclusions certifiées du système local (`FGS.Conclusion₂`) sont :

| Énoncé certifié | Contenu | [Ad] |
|--------------------------------|-----------------------------------------|---------------------------|
| `VolumeRatio₂` | jets sans arête $\ge\mathrm{gA}$ | théorème 9.1, première borne |
| `PlacewiseLowerBoundEvenShift` | jets sans arête $\ge\mathrm{gB}-\sum_{s\ \text{pair}}\alpha_s$ | seconde borne avec $J=\emptyset$ |
| `RestBU` | jets avec une arête de type $i$, $1\le i\le r$ : $\ge\mathrm{gB}$ | seconde borne avec $J=[i]$, et $E_v\ge N_J$ |
| `EntCondition`, `RestPlaces` | les bornes par place s'ajoutent | corollaire 9.2 |
| `FormB` | des coefficients de jets aux réseaux, à $d_j$ près | hypothèse 10.1 (`adm7`) |
| `MassRatio₂` | $K_jI_{j-1}\subseteq p^{\mathrm{gB}_v-\alpha^{\rm pair}_v+\sum_{v'\ne v}\mathrm{gA}_{v'}-d_j}I_j$ | lemme 10.2, $b_{vj}(0)$ |
| `PointsLemma` | $T_{v,i}$ préserve $I_j$, et $T_{v,i}K_jI_{j-1}\subseteq p^{\mathrm{gB}_v+\sum_{v'\ne v}\mathrm{gA}_{v'}-d_j}I_j$ | lemme 10.2, $b_{vj}(i)$ |
| `LowTermBound` | la composition | théorème 10.5 |

$g^U$ vient donc de `PointsLemma` : c'est le gain d'un relèvement suivi d'un opérateur de Hecke. C'est exactement l'hypothèse (L) de B.8, avec $V$ réduit à une orbite ; le cas général s'obtient par `EntCondition`.

*(H) est certifiée.* Les bornes de jets ci-dessus sont démontrées à partir de deux énoncés que je n'avais pas trouvés en cherchant depuis `ThmAGauss` :

- `ea_RestSU` : pour une uniformisante $\varpi$ avec $\varpi^{p^2-1}=p$, il existe des $u_s$ entiers tels que le noyau de la chaîne à l'échelle $\varpi$ soit *de classe A* relativement à $h_u=\sum_su_s\sum_{a,b}S_{s,a,b}^{\,p}S_{s+1,a,b}$. Et « de classe A » (`ea_InClassA`) signifie : il existe des séries entières $g_i$ avec $F=\sum_ip^{-i}h^ig_i$. **C'est (H), mot pour mot.**
- `RestGc` : pour $p\ge5$, $\exp(-\sum\beta)$ à l'échelle $\varpi$ est égal à $\exp\big(-\frac{\varpi^{p+1}}p\,h_u\big)\cdot V$ avec $V$ entière. C'est (9.5) de [Ad], le calcul de la série β en hauteur 2 ; démontré par `FGS.Pf.restGc` (99 975 lignes), sur le chemin de `riemannHypothesis` (27 étapes).

Et le théorème de B.9 lui-même est un lemme de l'export : `G7.kernel_a_one_generic` conclut, pour toute série de classe A relativement à $h_u$, que les coefficients du jet de cadre sont de norme $\le p^{-\mathrm{gA}}$.

**Bilan de la comparaison, définitif.**

| Chez [Ad] | Dans l'export | État |
|-----------------------|------------------------------------------------|-----------------------------|
| (9.5) : β en hauteur 2 | `RestGc`, `restGc` | certifié |
| (H) : $\Theta(\varpi X)\in\mathcal C(h_\upsilon)$ | `ea_RestSU`, `ea_InClassA`, `hhA` | certifié, même énoncé |
| théorème 9.1, première borne | `kernel_a_one_generic`, `VolumeRatio₂` ; `kvalGe_gainA` pour le noyau standard | certifié, même énoncé ; démontré en B.9 |
| théorème 9.1, seconde borne | `PlacewiseLowerBoundEvenShift`, `RestBU` | certifié ; démontré en B.9 |
| lemme 10.2 | `MassRatio₂`, `PointsLemma` | certifié |
| hypothèse 10.3, lemme 10.4 | `KernelCommutationUpToUnits`, `FGS.Pr` $=\delta_{vj}$ | certifié ; démontré en B.10 sous (M) |
| théorème 10.5 | `LowTermBound`, `UAt` | certifié ; démontré en B.8 |
| corrections locales $f(w)$ | théorème de flot : `ThmAGauss`, `Loc.Cor2`, `FOrb`, `FInert` | certifié ; absent de [Ad] ; non rédigé |

Les deux conclusions intermédiaires de cette section (« (H) n'est certifiée nulle part », « l'énoncé à admettre est `Loc.Cor2` ») étaient fausses : elles venaient de ce que j'étais parti de `ThmAGauss`, qui est le théorème de la correction $\mathcal L$, non celui du gain.

**Ce qui est démontré ici, et ce qui reste.** Démontré : $g_A$ et $g_B$ sous (H) ; la forme duale ; la dualité faible. Établi sur l'export : (H), les deux bornes, le lemme 10.2 et la composition sont certifiés sous les formes mêmes de [Ad], et donnent `G.g0` et `G.gU`. *(Version 0.42.)* (9.5) est rédigée plus haut. *(Version 0.44.)* Le théorème de flot est démontré plus haut dans le cas dont B.8 a besoin (orbite sans sommet, longueur paire). *(Version 0.45.)* Le pont entre cet énoncé local et le noyau de la chaîne est refait plus haut, constantes comprises, et le passage des jets aux réseaux est démontré aux deux parités en B.11 : ▢ 22 est comblé. Restent cités : le développement du noyau en coordonnées de lettres, dont la source est (9.5) ; le théorème de flot avec sommets ou en longueur impaire, certifié, que B.8 ne consomme pas.


## B.10 La relation de Hecke et le transport (D10)

C'est l'hypothèse (T) de B.8 : un opérateur de Hecke à la source se transporte à travers la chaîne, à un scalaire près. Elle vient d'une relation entre opérateurs de Hecke de part et d'autre d'**un** relèvement, qui est un comptage de sous-espaces sur un corps fini. On démontre ce comptage et la relation qui en sort, puis on en déduit le transport, à une estimation de coefficients près.

**Cadre local.** Soit $F$ un corps local non archimédien, π une uniformisante, de corps résiduel $\mathbb F_Q$. Soient $V$, $V'$ des $F$-espaces de dimensions $n$ et $d=n+g$, $g\ge0$, et $x:V\to V'$ linéaire. Pour un réseau $L'\subset V'$, un *sous-réseau de type $i$* est un $\Lambda'$ avec $\pi L'\subseteq\Lambda'\subseteq L'$ et $\dim_{\mathbb F_Q}L'/\Lambda'=i$. Pour un réseau $L\subset V$, un *sur-réseau de type $k$* est un Λ avec $L\subseteq\Lambda\subseteq\pi^{-1}L$ et $\dim\Lambda/L=k$. On note $\binom mi_Q$ le nombre de sous-espaces de dimension $i$ de $\mathbb F_Q^m$.

> **Lemme 1 (comptage).** Pour tous réseaux $L$, $L'$ et tout $i\ge0$ :
> $$\#\{\Lambda'\subseteq L'\ \text{de type}\ i:\ xL\subseteq\Lambda'\}=\sum_{l=0}^{\min(g,i)}Q^{(i-l)(g-l)}\binom gl_Q\ \#\{\Lambda\supseteq L\ \text{de type}\ i-l:\ x\Lambda\subseteq L'\}.$$

*Démonstration.* Si $xL\not\subseteq L'$, les deux membres sont nuls. Sinon $x$ induit $\bar x:L/\pi L\to L'/\pi L'$ ; soit $s$ son rang. *À gauche* : $\Lambda'\supseteq xL$ si et seulement si le sous-espace $\Lambda'/\pi L'$, de codimension $i$, contient l'image de $\bar x$ ; il y en a $\binom{d-s}i_Q$. *À droite* : un sur-réseau de type $k$ est $\Lambda=L+\pi^{-1}\widetilde W$ pour un sous-espace $W\subseteq L/\pi L$ de dimension $k$, et $x\Lambda\subseteq L'$ si et seulement si $x\widetilde W\subseteq\pi L'$, c'est-à-dire $W\subseteq\ker\bar x$ ; il y en a $\binom{n-s}k_Q$. Comme $d-s=g+(n-s)$, l'énoncé est l'identité de Vandermonde pour les coefficients gaussiens,
$$\binom{g+n'}i_Q=\sum_lQ^{(g-l)(i-l)}\binom gl_Q\binom{n'}{i-l}_Q,$$
qui compte les sous-espaces de dimension $i$ de $\mathbb F_Q^g\oplus\mathbb F_Q^{n'}$ selon la dimension $i-l$ de leur projection sur le second facteur. $\square$

Le rang $s$ a disparu de l'énoncé : la relation est la même pour tous les couples de réseaux et tous les $x$. C'est ce qui permet de la sommer.

**Le noyau et ses poids.** On suppose que le noyau d'un relèvement est, pour chaque $x$, de la forme
$$\kappa(L,L')=\mathbf 1_{xL\subseteq L'}\cdot\alpha^{\ell(L)}\beta^{\ell(L')}\cdot(\text{facteur indépendant de }L,L'),\tag{M}$$
où $\ell$ est la longueur relative à un réseau de base, avec la convention $\ell(\Lambda')=\ell(L')+i$ pour un sous-réseau de type $i$ et $\ell(\Lambda)=\ell(L)-k$ pour un sur-réseau de type $k$. On note $T'_i$ l'opérateur « somme sur les sous-réseaux de type $i$ du but » et $T_k$ l'opérateur « somme sur les sur-réseaux de type $k$ de la source », et l'on normalise :
$$D'(X)=\sum_iq^{-i(d-i)}T'_iX^i,\qquad D(X)=\sum_kq^{-k(n-k)}T_kX^k,\qquad Q=q^2 .$$

> **Proposition (relation de Hecke).** Sous (M), avec $\epsilon=\alpha\beta q^g$ et $\eta\epsilon=\beta q^{-n}$ :
> $$D'(X)\,\kappa=\prod_{a=0}^{g-1}\big(1+\epsilon\eta\,q^{\,g-1-2a}X\big)\cdot\kappa\,D(\epsilon X).$$

*Démonstration.* Par (M) et le lemme 1, en écrivant $k=i-l$ : $\sum_{\Lambda'}\kappa(L,\Lambda')=\beta^i\sum_lQ^{k(g-l)}\binom gl_Q\,\alpha^k\sum_\Lambda\kappa(\Lambda,L')$, puisque $\kappa(L,L')$ et $\kappa(\Lambda,L')$ ont le même indicateur dans la somme de droite et que leurs poids diffèrent de $\alpha^k$. On multiplie par $q^{-i(d-i)}$ et l'on fait apparaître la normalisation $q^{-k(n-k)}$ de la source. L'exposant de $q$ restant est
$$-i(d-i)+2k(g-l)+k(n-k)=kg-ln-l(g-l),$$
calcul direct avec $d=n+g$, $i=k+l$. Le coefficient de $X^i$ est donc $\sum_l(\alpha\beta q^g)^k(\beta q^{-n})^l\,q^{-l(g-l)}\binom gl_{q^2}$ fois le terme de degré $k$ de $\kappa D$. D'où
$$D'(X)\kappa=\Big(\sum_lq^{-l(g-l)}\binom gl_{q^2}(\beta q^{-n}X)^l\Big)\cdot\kappa\,D(\alpha\beta q^gX).$$
Par le théorème binomial de Gauss, $q^{-l(g-l)}\binom gl_{q^2}$ est le polynôme symétrique élémentaire de degré $l$ en $q^{g-1},q^{g-3},\dots,q^{1-g}$ ; la somme entre parenthèses est le produit annoncé. $\square$

Avec $g=t_r+1$, c'est la relation (10.2) de [Ad]. C'est aussi, coefficient par coefficient, la première moitié de l'énoncé certifié `KernelCommutationUpToUnits` (carnet, E25) :
$$T'_i\,K_j=u^i\cdot K_j\sum_{l\le i}e_l\big(\eta\,q^{t-2a},\ 0\le a\le t\big)\,T_{i-l},$$
avec $u=\epsilon$ une unité. **Les $t_r+1$ facteurs du produit sont les $t_r+1$ dimensions que le relèvement ajoute** : $g=N_j-N_{j-1}$.

**Du relèvement à la chaîne.** On indexe par $j$ : $D_j$ est la série normalisée au niveau $j$, de rang $N_j$, et la proposition donne, modulo $X^{r+1}$,
$$D_j(X)K_j=P_j(X)\,K_j\,D_{j-1}(\epsilon_jX),\qquad P_j(X)=\prod_{a=0}^{t_r}\big(1+\epsilon_j\eta_j\,q^{t_r-2a}X\big).$$

> **Corollaire (transport).** Soit $U_j=\prod_{l\le j}\epsilon_l$ et $R_j(X)=P_j(X)\,R_{j-1}(\epsilon_jX)$, $R_0=1$. Alors, modulo $X^{r+1}$, $D_j(X)K^j=R_j(X)\,K^j\,D_0(U_jX)$, et
> $$\Big(\sum_{i=0}^r\big([X^{r-i}]R_j^{-1}\big)\,q^{-i(N_j-i)}\,T^{(j)}_i\Big)K^j=U_j^{\,r}\,q^{-r(N_0-r)}\cdot K^j\,T^{(0)}_r .$$

*Démonstration.* La première formule par récurrence : $D_j(X)K_jK^{j-1}=P_j(X)K_j\,D_{j-1}(\epsilon_jX)K^{j-1}=P_j(X)R_{j-1}(\epsilon_jX)\,K^j\,D_0(U_{j-1}\epsilon_jX)$. Comme $R_j(0)=1$, on multiplie par la série scalaire $R_j^{-1}$ et l'on prend le coefficient de $X^r$. $\square$

L'opérateur de gauche est $Z_{vj}$ à une normalisation près, celui de droite est $y_v$ : c'est (T). Avec les normalisations $T^{(j)}_i=p^{n^{(j)}_i}T^{{\rm raw},(j)}_i$ et $y_v=p^{A_v}T^{{\rm raw},(0)}_r$ de [Ad], § 10, on obtient $Z_{vj}=\sum_ic_iT^{(j)}_i$ avec
$$c_i=\big([X^{r-i}]R_j^{-1}\big)\,p^{\,n^{(j)}_r-n^{(j)}_i}\,q^{\,r(N_j-r)-i(N_j-i)},\qquad\rho_{vj}=U_j^{\,r}\,p^{\,n^{(j)}_r-A_v}\,q^{\,r(N_j-N_0)},$$
donc $\delta_{vj}=v(\rho_{vj})=n^{(j)}_r-A_v+\nu_vr(N_j-N_0)$ puisque $U_j$ est une unité et $q=p^{\nu_v}$. C'est la perte $\mathrm{Pr}$ de la formule du gain (B.5, B.6).

**(M), à sa source (version 0.42 ; d'après [Ad1], § 11).** Dans l'export, (M) est la condition `adm5` : pour toute orbite $v$ et tout $j<m$ il existe $u,u'$ de valuation nulle tels que, pour tous uplets de réseaux $L$, $L'$,
$$\Theta_j(L,L')=u^{\ell_v(L)}\,u'^{\,\ell_v(L')}\;p^{-\frac{n'_v}2\,(N_j\ell_v(L')-N_{j+1}\ell_v(L))}\cdot\Xi_v\big(\mathbf 1_{L_v,L'_v}\big),$$
où $\Xi_v$ est linéaire en l'indicatrice et ne dépend que des composantes hors de $v$. C'est, facteur pour facteur, la proposition 11.28 de [Ad1], avec $q=p^{n'_v/2}$. Elle a trois ingrédients.

*Le caractère de pas.* Soit $E$ le corps CM et $U^1$ le groupe des idèles finis de norme 1. Un caractère de pas de niveau $j+1$ est un caractère continu $\mu_{j+1}$ de $U^1$, trivial sur les unités locales en $w$, $\bar w$, et de type à l'infini $z\mapsto\prod_{\tau\in\Phi}\tau(z)^{\varepsilon_\tau}$ sur $E^1$, avec $w_{j+1}(v,s)=\varepsilon_{\tau_{v,s}}-c_j$ : **ses exposants sont les poids du relèvement**. Le noyau est normalisé par le scalaire $p^{\sum_v\mu_v(j+1)(\ell(L'_v)-\ell(L_v))}\cdot\mu_{j+1}(d(L'))/\mu_{j+1}(d(L))$, où $d$ est l'idèle déterminant du réseau, et par des puissances du caractère χ du noyau.

> **Lemme.** Soit $\pi_v$ l'idèle valant $p$ en $w$, $p^{-1}$ en $\bar w$ et 1 ailleurs. Alors $\operatorname{ord}_p\mu_{j+1}(\pi_v)=\mu_v(j+1):=\sum_{s\ \text{pair}}w_{j+1}(v,s)-\sum_{s\ \text{impair}}w_{j+1}(v,s)$.

*Démonstration.* Soit $h$ le nombre de classes, β un générateur de $(\mathfrak P_w\mathfrak P_{\bar w}^{-1})^h$ et $z=\beta/\bar\beta\in E^1$. L'idèle $\pi_v^{2h}z^{-1}$ est une unité partout ; son image, dans un groupe fini, est une racine de l'unité. Donc $2h\operatorname{ord}_p\mu_{j+1}(\pi_v)=\sum_\tau\varepsilon_\tau\operatorname{ord}_p\tau(z)$. Or $\operatorname{ord}_p\tau(z)$ vaut $2h$ aux positions paires de $v$, $-2h$ aux positions impaires et 0 ailleurs ; les constantes $c_j$ s'en vont, car il y a autant de positions paires que d'impaires. $\square$

Changer $L_v$ en $L_{2,v}$ multiplie $d(L)$ par $\pi_v^{\ell(L_{2,v})-\ell(L_v)}$, à une unité près ([Ad1], 11.26). Le scalaire de normalisation varie donc comme $a_v^{\ell(L_v)}a_v'^{\,\ell(L'_v)}$ avec $a_v=p^{-\mu_v(j+1)}\mu_{j+1}(\pi_v)\chi(\pi_v)^{a_j}$, qui est une unité par le lemme, et de même $a'_v$ ([Ad1], 11.27). La puissance de $p$ dans la normalisation est là pour cela. C'est aussi ce qui fixe la valuation $\mu_v(l)$ des racines du polynôme $P_l$ de la relation de Hecke.

*Le volume.* Le facteur $q^{-(N_j\ell(L')-N_{j+1}\ell(L))}$ est la racine du volume du réseau $\operatorname{Hom}(L_v,L'_v)$ ([Ad1], 11.21).

*La linéarité en l'indicatrice.* Une fois ces facteurs retirés, la série ne dépend de $(L_v,L'_v)$ que par la fonction $\mathbf 1_{xL_v\subseteq L'_v}$, et toute relation $\mathbb Z$-linéaire entre ces indicatrices vaut entre les séries ([Ad1], proposition 11.20, par le modèle de Schrödinger). *(Version 0.43.)* Ce point est vérifié ci-dessous, et retrouvé dans l'export.

**La linéarité en l'indicatrice, vérifiée (version 0.43 ; d'après [Ad1], 11.19 et 11.20).** On fixe une orbite décomposée $v$, une place $w$ de $E$ au-dessus, et des paires autoduales $(N_i,N'_i)$ qui coïncident hors de $w$ et $\bar w$. On note $\Lambda_i$ le réseau de la paire $i$ dans l'espace $V$ des noyaux ; il est admissible : autodual pour la forme alternée $E_H$, avec un semi-caractère $\alpha$. Les opérateurs de Heisenberg vérifient $U_xU_y=e^{-\pi iE_H(x,y)}U_{x+y}$. On note $\Theta(\Lambda)$ l'espace des fonctions entières fixées par les $\alpha(\lambda)U_\lambda$, $\lambda\in\Lambda$ ; c'est une droite (fait classique sur les fonctions thêta, cité par [Ad1] d'après Weil et Mumford). L'entrelacement est $I_{\Lambda\to\Lambda'}=n^{-1/2}\sum_{y\in\Lambda'/(\Lambda\cap\Lambda')}\alpha(y)U_y$, et $\theta_i=I_{\mathrm{std}\to\Lambda_i}\theta_0$. Enfin $Y_i$ est la composante en $w$ de $\Lambda_i$ : c'est le réseau $\operatorname{Hom}(N_i,N'_i)$ complété en $w$.

> **Proposition.** Si $\sum_ic_i\mathbf 1_{Y_i}=0$, alors $\sum_ic_i\operatorname{vol}(Y_i)^{1/2}\,\theta_i=0$.

*Démonstration.* *1. Le modèle.* Les composantes en $w$ et en $\bar w$ sont isotropes et en dualité parfaite ; par autodualité, la composante de $\Lambda_i$ en $\bar w$ est l'annulateur $Y_i^\perp$. On choisit $k$ avec $p^kY_0\subseteq Y_i\subseteq p^{-k}Y_0$ pour tout $i$, et l'on change $\Lambda_0$ en $w,\bar w$ seulement : $\Lambda_X$ de composantes $(p^{-k}Y_0,\,p^kY_0^\perp)$, $\Lambda_Y$ de composantes $(p^kY_0,\,p^{-k}Y_0^\perp)$, et $\Lambda_-=\Lambda_X\cap\Lambda_Y$. Les deux premiers sont admissibles. Les groupes finis $X=\Lambda_X/\Lambda_-$ et $Y=\Lambda_Y/\Lambda_-$ sont duaux par $e^{2\pi iE_H}$. Chaque $\Lambda_i$ contient $\Lambda_-$, et $\Lambda_i/\Lambda_-=X_i\oplus X_i^\perp$ avec $X_i=Y_i/p^kY_0\subseteq X$ : la fonction $\mathbf 1_{X_i}$ est la réduction de $\mathbf 1_{Y_i}$. Soit $G_0$ un générateur de $\Theta(\Lambda_Y)$. Pour une fonction $f$ sur $X$, on pose
$$\mathcal S(f)=\sum_{x\in X}f(x)\,\alpha(\tilde x)\,U_{-\tilde x}\,G_0,$$
où $\tilde x\in\Lambda_X$ relève $x$ ; le terme ne dépend pas du relèvement. Les vecteurs $U_{-\tilde x}G_0$ sont propres pour les $\alpha(\lambda)U_\lambda$, $\lambda\in\Lambda_Y$, de caractères $\lambda\mapsto e^{2\pi iE_H(\lambda,\tilde x)}$ deux à deux distincts : ils sont indépendants, et $\mathcal S$ est injective. La loi du semi-caractère donne, pour $a\in X$ et $b\in Y$ :
$$\alpha(\tilde a)U_{\tilde a}\,\mathcal S(f)=\mathcal S\big(f(\cdot+a)\big),\qquad\alpha(\tilde b)U_{\tilde b}\,\mathcal S(f)=\mathcal S\big(e^{2\pi iE_H(\tilde b,\cdot)}f\big).$$

*2. Les droites.* $\mathcal S(\mathbf 1_{X_i})$ est fixé par $\Lambda_i$ : les translations par $X_i$ préservent $\mathbf 1_{X_i}$, et les caractères de $X_i^\perp$ sont triviaux sur $X_i$. Il est non nul. Donc $\theta_i=k_i\,\mathcal S(\mathbf 1_{X_i})$ avec $k_i\ne0$.

*3. Les entrelacements.* On note $X_{il}=X_i\cap X_l$. Les représentants de $\Lambda_l/(\Lambda_i\cap\Lambda_l)$ sont les $\tilde a+\tilde b$, $a\in X_l/X_{il}$, $b\in X_l^\perp/(X_i+X_l)^\perp$. Sur $X_i$, la somme sur $b$ des caractères vaut $[X_i:X_{il}]$ aux points de $X_l$ et 0 ailleurs : elle envoie $\mathbf 1_{X_i}$ sur $[X_i:X_{il}]\,\mathbf 1_{X_{il}}$. La somme sur $a$ des translatés de $\mathbf 1_{X_{il}}$ est $\mathbf 1_{X_l}$. Avec $n=[X_l:X_{il}]\,[X_i:X_{il}]$,
$$I_{\Lambda_i\to\Lambda_l}\,\mathcal S(\mathbf 1_{X_i})=\Big(\frac{|X_i|}{|X_l|}\Big)^{1/2}\mathcal S(\mathbf 1_{X_l})=\Big(\frac{\operatorname{vol}Y_i}{\operatorname{vol}Y_l}\Big)^{1/2}\mathcal S(\mathbf 1_{X_l}).$$

*4. Conclusion.* L'indépendance du chemin ([Ad1], lemme 11.19) donne $I_{\Lambda_i\to\Lambda_l}\theta_i=\theta_l$. Avec les pas 2 et 3, $k_i\operatorname{vol}(Y_i)^{1/2}=k_l\operatorname{vol}(Y_l)^{1/2}$ : c'est une constante $\kappa$, et $\operatorname{vol}(Y_i)^{1/2}\theta_i=\kappa\,\mathcal S(\mathbf 1_{X_i})$. La linéarité de $\mathcal S$ conclut. $\square$

Le même énoncé vaut pour les noyaux à donnée $\theta_i[\Xi]$, divisés par leur facteur $\chi_F$ : ils se déduisent des $\theta_i$ par un même opérateur linéaire, les représentants pouvant être pris dans $\Lambda_-$ en $w,\bar w$.

*Sur le texte de [Ad1].* Dans sa démonstration, la relation entre les constantes est écrite $k_l\operatorname{vol}(Y_l)^{-1/2}=k_i\operatorname{vol}(Y_i)^{-1/2}$ ; l'exposant est $+\frac12$. La conclusion qu'il en tire est la bonne.

*L'indépendance du chemin.* Pour trois réseaux admissibles, $I_{2\to3}I_{1\to2}=\mu\,I_{1\to3}$ avec $|\mu|=1$, et $\mu$ est un multiple positif d'une somme $\sum_Qf$ sur un groupe fini (formule du triple ; [Ad1], lemme 7.3). Cette somme se factorise selon les premiers, puis selon les places au-dessus de $p$. En chaque place, un idempotent $\epsilon$ avec $\epsilon^*=1-\epsilon$ qui préserve les trois réseaux rend $f$ triviale sur $\epsilon Q$ et sur $(1-\epsilon)Q$ ; la somme devient une somme de sommes de caractères, toutes $\ge0$ et l'une $>0$. En $w$, l'idempotent est $(1,0)$ dans $E_w\times E_{\bar w}$ ; ailleurs les réseaux prennent au plus deux valeurs, et [Ad1] construit $\epsilon$ par diviseurs élémentaires (lemmes 7.4 et 7.5). J'ai refait le point (i) de la formule du triple et le calcul en $w$ ; le reste est lu.

*Dans l'export.* Les deux énoncés y sont certifiés, sous une forme voisine. `GL3Theta.modelXi` : pour une paire admissible $(L_0,L'_0)$, un premier décomposé $P$ et $\vartheta\in\Theta(\Lambda_0)$, il existe $\Xi$ linéaire sur les fonctions avec $\Xi(\mathbf 1_{Y_P(L_0,L'_0)})=\vartheta$ et, pour toute paire admissible égale à la première hors de $P$,
$$I_{\Lambda_0\to\Lambda}\,\vartheta=\operatorname{vol}_P(Y_0,Y)^{-1/2}\cdot\Xi\big(\mathbf 1_{Y_P(L,L')}\big),\qquad\operatorname{vol}_P(Y_0,Y)=\frac{[Y:Y_0\cap Y]}{[Y_0:Y_0\cap Y]}.$$
C'est le pas 3, avec $\Xi=k_0\,\mathcal S$. `GL3Theta.movesCompose` : $I_{2\to3}I_{1\to2}=I_{1\to3}$ pour des paires admissibles qui ne diffèrent qu'aux places décomposées ; l'hypothèse est plus large que celle du lemme 11.19, qui fixe une place. Les deux sont démontrés (`model_at_split_places_holds`, `split_place_moves_compose`) et sur le chemin. `XiGen.xiEx_theta_general` en tire `XiEx`, l'existence d'applications additives $\Xi_v$ ; et `XiEx` équivaut à `adm5` (`condition_iff_additive_maps`), dont il a le second membre mot pour mot (`IsXi`).

**Le passage aux classes (`adm6`), démontré.**

> **Lemme (les deux extrémités).** Soit Γ un groupe agissant sur un ensemble $\mathcal X$ avec des stabilisateurs finis et un nombre fini d'orbites, $\mathcal E\subseteq\mathcal X\times\mathcal X$ un ensemble d'arêtes stable par Γ, où chaque sommet n'a qu'un nombre fini d'arêtes, et φ une fonction sur $\mathcal E$ invariante par Γ. Alors
> $$\sum_{[L]}\frac1{|\Gamma_L|}\sum_{L_1:\,(L,L_1)\in\mathcal E}\varphi(L,L_1)=\sum_{[L_1]}\frac1{|\Gamma_{L_1}|}\sum_{L_0:\,(L_0,L_1)\in\mathcal E}\varphi(L_0,L_1),$$
> les sommes extérieures portant sur des représentants des orbites.

*Démonstration.* Les deux membres valent $\sum_e\varphi(e)/|\Gamma_e|$, somme sur les orbites d'arêtes. En effet, à $L$ fixé, $\Gamma_L$ agit sur les arêtes issues de $L$ ; l'orbite de $e=(L,L_1)$ a $|\Gamma_L|/|\Gamma_e|$ éléments, avec $\Gamma_e=\Gamma_L\cap\Gamma_{L_1}$, donc $\frac1{|\Gamma_L|}\sum_{L_1}\varphi=\sum\varphi(e)/|\Gamma_e|$, somme sur ces orbites. Et les orbites sous Γ des arêtes dont la source est dans la classe de $L$ correspondent aux orbites sous $\Gamma_L$ des arêtes issues de $L$. On somme sur les classes ; de même par le but. $\square$

C'est `adm6` mot pour mot : les représentants (`Rep`), les poids $1/|\Gamma_L|$ (`stab`), les arêtes de type $i$ en une orbite, et φ invariante.

**L'estimation des coefficients, démontrée (d'après [Ad1], théorème 11.33).** On fixe l'orbite $v$. Aux positions $s$, le poids de départ est $\lambda_s=(\lambda_s(1)\ge\dots\ge\lambda_s(N_0))$, avec $N_0=k_1+1$, et les poids des relèvements vérifient (W2) : $w_1(s)\ge-\lambda_s(N_0)$ et $w_l(s)\le w_{l+1}(s)$. Les exposants de normalisation sont $n^{(j)}_i=\sum_{s\ \text{pair}}\sum_{a\le i}\lambda_s(a)+i\sum_{s\ \text{impair}}w_j(s)$, et $N_j=N_0+j(t+1)$.

> **Proposition.** Si $1\le r$ et $2r\le k_1+1$, alors $v(c_i)\ge0$ pour $0\le i\le r$, et $v(c_0)\ge\alpha_v:=\sum_{s\ \text{pair, sommet}}\big(\lambda_s(1)-\lambda_s(2)\big)$.

*Démonstration.* On pose $l=r-i$. Le coefficient $[X^l]R_j^{-1}$ est, au signe près, le polynôme symétrique complet de degré $l$ en les racines des $P_{l'}$, $l'\le j$. Une racine a pour valuation $\mu_v(l')+\frac{n'_v}2(t-2a)$, $0\le a\le t$. Par (W2), $\mu_v(l')\ge\sum_{\text{pair}}w_1-\sum_{\text{impair}}w_j$, donc toute racine est de valuation $\ge\mu^\flat:=\sum_{\text{pair}}w_1-\sum_{\text{impair}}w_j-\frac{n'_v}2t$. Ainsi
$$v(c_i)\ \ge\ n^{(j)}_r-n^{(j)}_{r-l}+\frac{n'_v}2\,l\,(N_j-2r+l)+l\,\mu^\flat=\sum_{s\ \text{pair}}\Big(\sum_{r-l<a\le r}\lambda_s(a)+l\,w_1(s)\Big)+\frac{n'_v}2\,l\,(N_j-2r+l-t),$$
les termes en $\sum_{\text{impair}}w_j$ se compensant. Chaque parenthèse est une somme de $l$ termes $\lambda_s(a)+w_1(s)\ge\lambda_s(N_0)+w_1(s)\ge0$. Et $N_j-2r+l-t=(k_1+1-2r)+(j-1)(t+1)+1+l\ge0$. Donc $v(c_i)\ge0$. Pour $i=0$, soit $l=r$, la parenthèse en une position paire contient le terme $a=1$, qui vaut $\lambda_s(1)+w_1(s)\ge\lambda_s(1)-\lambda_s(2)$, puisque $w_1(s)\ge-\lambda_s(N_0)\ge-\lambda_s(2)$ ; les autres termes sont positifs. $\square$

L'hypothèse $2r\le k_1+1$ sert une seule fois, pour le signe du dernier terme. La compensation des poids impairs est exacte : elle vient de ce que la normalisation $n^{(j)}_i$ des opérateurs et la valuation du caractère de pas portent le même $\sum_{\text{impair}}w_j$.

**Ce qui reste admis.**

- *L'hypothèse (M)* : c'est la condition `adm5` de l'admissibilité (E25) et les propositions 11.4 et 11.5 de [Ad]. *(Version 0.42.)* Elle est rédigée plus haut d'après [Ad1], 11.23 à 11.28 ; la linéarité du noyau en l'indicatrice ([Ad1], 11.20) est vérifiée plus haut et certifiée dans l'export (`GL3Theta.modelXi` ; version 0.43). Il n'en reste de cité que le fait classique que $\Theta(\Lambda)$ est une droite.
- *Le passage aux sommes sur les classes* (`adm6`) : *démontré plus haut (version 0.42)*, lemme des deux extrémités.
- *L'estimation des coefficients* : $v(c_i)\ge0$ et $v(c_0)\ge\alpha_v$. Elle utilise $2r\le k$, les bornes de poids, la croissance des nœuds et la valuation de $\eta_{vj}$ ; [Ad] renvoie à son manuscrit (théorème 11.33). C'est elle qui rend $Z_{vj}$ entier, donc utilisable dans (L), et qui explique le terme $\alpha_v$ du lemme 10.2. *Démontrée plus haut (version 0.42)*, sous (W2) et $2r\le k_1+1$.
- La seconde moitié de `KernelCommutationUpToUnits` est exactement le corollaire avec sa valuation (`Zop … = p^(PrZ) • chainK … (yv …)`). La perte `FGS.Pr` de l'export est $\delta_{vj}$ terme pour terme (B.9, fin).

## B.11 Des jets aux réseaux

C'est le dernier maillon de l'hypothèse (L) de B.8 : une borne sur les coefficients de jets donne une inclusion de réseaux. [Ad] en fait son hypothèse 10.1, précisée en 11.3, et signale par un contre-exemple que le passage n'est pas automatique. Dans l'export c'est la condition `adm7`, et elle est **démontrée pour toute série**, sans rien savoir du noyau : `PairingIndexBounds.Ent.pending_tuple_admissible` (653 déclarations en propre). C'est donc un énoncé d'algèbre pure, sur les représentations polynomiales de $\mathrm{GL}_n$ sur un anneau.

**L'énoncé** (`adm7`). Soit $L$ un réseau source au niveau $j$, $L'$ un réseau but au niveau $j+1$, et $L''$ obtenu à partir de $L'$ par des arêtes de Hecke de types $i_0(v)\le r$. Il existe un cadre φ tel que, pour toute série $f$ et tout réel $g$ : si tous les coefficients, en les variables de cadre, des jets $\langle P_{I,i_0},f\rangle$ sont de valuation $\ge g$, pour tous les choix de colonnes $I$, alors pour toute forme $G$ du réseau de coefficients de $L$,
$$p^{\sum_vn^{(j+1)}_{v,i_0(v)}}\cdot A_j(L'',L)(f)\,G\ \in\ p^{\,g}\cdot(\text{réseau de coefficients de }L').$$
C'est l'inclusion (10.1) de [Ad], avec ses exposants de normalisation $n^{(j)}_{v,i}$.

**Les deux réseaux.** On travaille dans l'anneau des polynômes en une matrice $X$ de taille $n\times n$, sur un anneau commutatif $R$. Pour un poids dominant ν, soit $\mathrm{hw}_\nu$ le vecteur de plus haut poids : le produit, sur les colonnes du diagramme de ν, des mineurs principaux initiaux de $X$ de la hauteur de la colonne. Pour $a\ne b$ et $k\ge0$, soit $E^{(k)}_{ab}$ l'opérateur « puissance divisée » : $E^{(k)}_{ab}F$ est le coefficient de $t^k$ dans $F\big((1+tE_{ab})X\big)$.

- Le **réseau de Weyl** $W_\nu$ est le $R$-module engendré par les $E^{(k_1)}_{a_1b_1}\cdots E^{(k_m)}_{a_mb_m}\mathrm{hw}_\nu$ (`weyl`, `applyWord`, `rowDiv`).
- Les **bidéterminants** sont les produits, sur les colonnes, de mineurs de $X$ de lignes quelconques et de colonnes initiales (`bideterminant`).

Sur un corps de caractéristique nulle ils engendrent le même espace. Sur $\mathbb Z$ ou sur un anneau de valuation, non : le réseau de Weyl est le plus petit. Pour une seule ligne de longueur $p$ et $n=2$ : $\mathrm{hw}=x_1^{\,p}$, $E^{(k)}_{12}x_1^{\,p}=\binom pkx_1^{\,p-k}x_2^{\,k}$ (la première ligne devient $x_1+tx_2$), donc $W=\langle\binom pkx_1^{\,p-k}x_2^{\,k}\rangle$, alors que les bidéterminants sont tous les monômes.

> **Proposition (cadre partagé).** Soit $Z$ une matrice $n\times n$ d'indéterminées et $H_\nu(Z,X)=\mathrm{hw}_\nu(Z^{\mathsf T}X)$. Alors $W_\nu$ est contenu dans le $R$-module $C_\nu$ engendré par les coefficients de $H_\nu$ vu comme polynôme en $Z$.

*Démonstration.* Il suffit de montrer que $C_\nu$ contient $\mathrm{hw}_\nu$ et est stable par les $E^{(k)}_{ab}$ (c'est le critère `weyl_le_of`, immédiat sur la définition de $W_\nu$).

*$C_\nu$ contient $\mathrm{hw}_\nu$.* Par Cauchy–Binet, un mineur principal initial de hauteur $h$ de $Z^{\mathsf T}X$ est $\sum_S\det(Z_{S,[h]})\det(X_{S,[h]})$, somme sur les parties $S$ à $h$ lignes. Le monôme $z_{11}\cdots z_{hh}$ n'apparaît que dans $\det(Z_{[h],[h]})$, avec le coefficient 1. Donc le coefficient, dans $H_\nu$, du monôme produit des $z_{11}\cdots z_{h_kh_k}$ sur les colonnes $k$ est $\mathrm{hw}_\nu(X)$.

*$C_\nu$ est stable.* $E^{(k)}_{ab}$ agit sur $X$ : $E^{(k)}_{ab}H_\nu(Z,X)$ est le coefficient de $t^k$ dans $H_\nu(Z,(1+tE_{ab})X)=H_\nu\big((1+tE_{ba})Z,X\big)$. Or $Z\mapsto(1+tE_{ba})Z$ est une substitution polynomiale à coefficients entiers en $Z$ et $t$ ; les coefficients en $Z$ du polynôme substitué sont des combinaisons entières des coefficients en $Z$ de $H_\nu$. $\square$

> **Corollaire.** Si tous les coefficients en $Z$ de $\langle H_\nu(Z,\partial),f\rangle$ sont de valuation $\ge g$, alors $v(\langle P,f\rangle)\ge g$ pour tout $P\in W_\nu$.

C'est l'énoncé `WeylLatticeInDetCoeffSpan` de l'export (qui inclut une puissance du déterminant, pour les poids à dernière entrée non nulle), et sa variante pour les positions impaires, où interviennent les mineurs complémentaires (`WeylComplementInDetCoeffSpan`).

**Le contre-exemple de [Ad], relu.** Il prend $f=D_{11}^{\,p-1}D_{21}$ : le jet de cadre partagé est $(z_1\partial_1+z_2\partial_2)^pf(0)=p!\,z_1^{\,p-1}z_2$, divisible par $p$, alors que $\partial_1^{\,p-1}\partial_2f(0)=(p-1)!$ ne l'est pas. C'est exactement l'exemple ci-dessus : $x_1^{\,p-1}x_2$ est un bidéterminant mais n'est pas dans $W$, qui ne contient que $p\,x_1^{\,p-1}x_2$. **Le passage du cadre partagé au réseau entier est vrai pour le réseau de Weyl, et faux pour le réseau des bidéterminants.** L'export prend le premier comme réseau source : la difficulté que [Ad] signale est levée par le choix du réseau, non par une estimation.

**Le côté but, par dualité.** Les jets de l'énoncé sont pris pour tous les choix de colonnes $I$, c'est-à-dire contre tous les bidéterminants du but. Or les deux réseaux sont en dualité pour l'accouplement $\langle P,Q\rangle=(P(\partial)Q)(0)$ : sur un anneau principal, il existe des bases $(e_i)$ de $W_\nu$ et $(e'_k)$ du réseau dual avec $\langle e_i,e'_k\rangle=\delta_{ik}\langle\mathrm{hw}_\nu,\mathrm{hw}_\nu\rangle$ (`DualBases`). Un élément dont les accouplements avec tous les bidéterminants sont de valuation $\ge g$ est donc dans $p^g$ fois le réseau de Weyl du but (`tgt_bidet`, avec la réécriture des bidéterminants d'une forme à l'autre, `Reorder`). Ainsi le réseau obtenu à la sortie d'un relèvement est de même nature que celui de l'entrée, et les relèvements se composent.

**Les autres ingrédients.** `pending_tuple_admissible_of_shape` déduit `adm7` de huit énoncés. Je les ai lus sans suivre leurs preuves :

| Ingrédient | Contenu | Chez [Ad] |
|---------------|------------------------------------------------------|-------------------------------|
| `XBrS`, `XBrT` | le réseau de coefficients d'un réseau $L$ est engendré par les produits, sur les positions, de réseaux de Weyl dans le cadre de $L$ | « the O-span of the products of minors » en chaque position, § 11.1 |
| `XSpanN` | l'image d'un générateur source est dans l'espace engendré par les produits de vecteurs du réseau dual au but | — |
| `XMid` | l'accouplement de cette image avec un bidéterminant du but est, au signe près, un jet de $f$ en cadre partagé | proposition 11.1 : transferts pair et impair, Cauchy–Binet, identité de Jacobi |
| `XEdge` | une arête de type $i$ change le cadre du but par une matrice diagonale | (11.1) : le facteur $p^{-i\beta_d-\sum\lvert S_a\cap[i]\rvert}$ |
| `XUnit` | le scalaire qui reste est une unité fois $p^{n^{(j+1)}_{v,i}}$ | « the sum of the first $i$ entries of β clears the denominator » |
| `XShape` | les formes des diagrammes au niveau $j$ et $j+1$, pair et impair | § 11.1, partitions μ et poids duaux |
| `XInj` | les variables des différentes positions sont disjointes | — |

**Le transfert, aux positions paires (version 0.44 ; d'après [Ad1], 11.34, 11.35 et 11.37).** C'est la moitié de `XMid`. En une position paire, le transfert d'une forme $G$ du modèle source est $\mathcal T(G)(D,Y)=G(DY)\cdot\det\big((DY)_{[n],[n]}\big)^k$, où $D$ est la matrice $n\times n'$ des variables du noyau et $Y$ celle du modèle but. L'accouplement $\langle P,f\rangle=(P(\partial)f)(0)$ porte sur $D$.

> **Lemme (transfert).** Pour un bidéterminant $G=\prod_c\Delta_{R_c}(X)$, on a $\langle\mathcal T(G),f\rangle=\sum_{(S_c)}\big\langle\prod_c\det D_{R_c,S_c},\,f\big\rangle\cdot\prod_c\Delta_{S_c}(Y)$, où $c$ parcourt les colonnes de ν et $k$ colonnes de hauteur $n$, et $S_c$ les parties de $\{1,\dots,n'\}$ de même cardinal que $R_c$.

*Démonstration.* $\mathcal T(G)=\prod_c\det\big((DY)_{R_c,[h_c]}\big)$, les $k$ colonnes ajoutées ayant $R_c=[n]$. Par Cauchy–Binet, $\det\big((DY)_{R,[h]}\big)=\sum_{|S|=h}\det D_{R,S}\,\det Y_{S,[h]}$. On développe le produit, et l'accouplement est linéaire. $\square$

Les coefficients sont donc des jets de $f$ contre des produits de mineurs de $D$, et les vecteurs sont des bidéterminants du but : accoupler avec le dual d'un bidéterminant isole un jet. C'est l'énoncé de `XMid` en position paire.

> **Proposition (arête).** Soit $L''$ obtenu de $L'$ par une arête de type $i_0$, et des cadres adaptés à $L$ et $L''$. Si, pour tous $(R_c,S_c)$, $v\big\langle\prod_c\det D_{R_c,S_c},f\big\rangle+\sum_c\big(\min(h_c,i_0)-|S_c\cap[i_0]|\big)\ge g$, alors $p^{\sum_{a\le i_0}\lambda(a)}\,\langle\mathcal T(G),f\rangle$ est dans $p^g$ fois le réseau de $L'$, pour tout $G$ du réseau de $L$.

*Démonstration.* Dans le cadre de $L''$, celui de $L'$ s'obtient par $d=\mathrm{diag}(p,\dots,p,1,\dots,1)$, avec $i_0$ entrées $p$. Un mineur de lignes $S$ vérifie $\Delta_S(dY)=p^{|S\cap[i_0]|}\Delta_S(Y)$ : le bidéterminant $\prod_c\Delta_{S_c}(Y)$ est dans $p^{-\sum_c|S_c\cap[i_0]|}$ fois le réseau de $L'$. D'autre part $\sum_{a\le i_0}\lambda(a)=\sum_c\min(h_c,i_0)$ : la somme des $i_0$ premières lignes d'un diagramme compte, dans chaque colonne, ses cases de rang $\le i_0$. On conclut terme à terme par le lemme. $\square$

Le changement de cadre est équivariant ([Ad1], 11.37) : $\langle\mathcal T(g\cdot G),(g,g')\cdot f\rangle(Y)=\det(g)^{-k}\langle\mathcal T(G),f\rangle(g'^{\mathsf T}Y)$, ce qui se lit sur $DY\mapsto g^{\mathsf T}DY$. Les puissances de déterminants qui en sortent compensent le facteur de longueur de (M) en B.10.

*Le réseau du but.* Dans la proposition, le réseau de $L'$ est celui des bidéterminants, comme dans [Ad1]. L'export prend le réseau de Weyl et conclut par dualité, en accouplant avec les bidéterminants du but (plus haut) ; le lemme sert aux deux lectures.

**Le transfert, aux positions impaires (version 0.45 ; d'après l'export).** [Ad1] pose ce cas en hypothèse ((N2), 11.38). L'export le démontre, et sa démonstration tient en deux calculs de déterminants (carnet, E125). On note $n=N_j$, $n'=N_{j+1}$, μ le diagramme de la position au niveau $j+1$, $c$ son nombre de colonnes, $h_1,\dots,h_c\le n$ leurs hauteurs, $|\mu|=\sum_kh_k$. Pour une matrice carrée $M$, $\mathrm{adj}(M)$ est la transposée de la comatrice : $M\,\mathrm{adj}(M)=\det(M)\,I$. Pour $h$ fixé, $[M\mid x]_h$ est la matrice carrée formée des premières colonnes de $M$, toutes sauf les $h$ dernières, suivies des $h$ colonnes de $x$ (`catM`).

*Le modèle.* En position impaire le modèle est le dual de celui de poids μ. L'export le réalise sans inverse : c'est la représentation polynomiale de poids $\mu^*=(c-\mu_n,\dots,c-\mu_1)$, dont les colonnes sont de hauteurs $n-h_k$, tordue par $\det^{-c}$ (`nuT`, `szT`).

> **Proposition (cadre partagé, positions impaires).** Soit $Z$ une matrice $n\times n$ d'indéterminées et $H^\circ(Z,X)=\prod_k\det[X\mid Z]_{h_k}$. Alors $W_{\mu^*}$ est contenu dans le module engendré par les coefficients de $H^\circ$ en $Z$.

*Démonstration.* Même critère qu'aux positions paires. Par Laplace le long des $h$ dernières colonnes, $\det[X\mid Z]_h=\sum_{|S|=h}\pm\det(Z_{S,[h]})\det(X_{S^c,[n-h]})$. Dans le monôme $\prod_k\prod_{i\le h_k}z_{n+1-i,\,i}$, la colonne $i$ de $Z$ ne figure qu'avec la ligne $n+1-i$ : cela force, dans chaque facteur, $S_k=\{n-h_k+1,\dots,n\}$ et la permutation. Son coefficient est donc $\pm\prod_k\det(X_{[n-h_k],[n-h_k]})=\pm\mathrm{hw}_{\mu^*}(X)$. Pour la stabilité : $[(1+tE_{ab})X\mid Z]_h=(1+tE_{ab})\,[X\mid(1-tE_{ab})Z]_h$ et $\det(1+tE_{ab})=1$ ; l'opérateur agit donc par une substitution entière en $Z$. $\square$

C'est `WeylComplementInDetCoeffSpan`.

*Le transfert.* Soit $J$ l'ensemble des $n$ dernières lignes de $\{1,\dots,n'\}$ et $A=\mathrm{adj}(Y)_{J,\cdot}\,D^{\mathsf T}$, matrice $n\times n$. Le transfert d'une forme $G$ du modèle source est
$$\mathcal T(G)(D,Y)=G\big(\mathrm{adj}(A)\big)\cdot\det(Y)^{\,c-|\mu|}\cdot\det(A)^{\,c-nc+|\mu|}$$
(`polDel`, `ySub`, `YtMat`, `numD`, `denD` ; un exposant négatif est une division, exacte sur les générateurs). Comme $\mathrm{adj}(A)=\det(A)A^{-1}$ et $A=\det(Y)\,(Y^{-1})_{J,\cdot}D^{\mathsf T}$, c'est $G$ évalué en l'inverse de $(Y^{-1})_{J,\cdot}D^{\mathsf T}$, à des puissances de déterminants près : le transfert contragrédient.

> **Lemme (transfert impair).** Pour $h\le n$ et $x$ une matrice $n\times h$,
> $$\det\big[\mathrm{adj}(A)\mid x\big]_h\cdot\det(Y)^{1-h}\cdot\det(A)^{\,h+1-n}\ =\ \det\big[\,Y\mid D^{\mathsf T}x\,\big]_h,$$
> le premier crochet étant de taille $n$, le second de taille $n'$.

*Démonstration.* On multiplie à gauche par $A$ : $A\,[\mathrm{adj}(A)\mid x]_h=[\det(A)I\mid Ax]_h$, matrice triangulaire par blocs, de déterminant $\det(A)^{n-h}\det\big((Ax)_{L}\big)$, où $L$ désigne les $h$ dernières lignes. Donc $\det[\mathrm{adj}(A)\mid x]_h=\det(A)^{n-h-1}\det\big((Ax)_L\big)$. Or $(Ax)_L=\mathrm{adj}(Y)_{L',\cdot}\,D^{\mathsf T}x$, où $L'$ désigne les $h$ dernières lignes de $\{1,\dots,n'\}$ : c'est pour cela que $J$ est pris en bas. De même, en multipliant $[Y\mid z]_h$ à gauche par $\mathrm{adj}(Y)$ : $\det[Y\mid z]_h=\det(Y)^{1-h}\det\big((\mathrm{adj}(Y)z)_{L'}\big)$. Avec $z=D^{\mathsf T}x$, les deux membres valent $\det(Y)^{1-h}\det\big((\mathrm{adj}(Y)D^{\mathsf T}x)_{L'}\big)$. Ce sont des identités entre polynômes, valables parce qu'elles le sont où $\det A$ et $\det Y$ sont inversibles. $\square$

C'est `odd_block`. Le produit sur les colonnes donne les exposants $\sum_k(1-h_k)=c-|\mu|$ et $\sum_k(h_k+1-n)=c-nc+|\mu|$, donc $\mathcal T\big(H^\circ(x,\cdot)\big)=\prod_k\det[Y\mid D^{\mathsf T}x]_{h_k}$ (`polDel_hv`). Par Laplace encore, $\det[Y\mid D^{\mathsf T}x]_h=\sum_{|S|=h}\pm\det\big((x^{\mathsf T}D)_{[h],S}\big)\,\Delta^c_S(Y)$, où $\Delta^c_S(Y)=\det(Y_{S^c,[n'-h]})$ est un mineur complémentaire. Donc
$$\big\langle\mathcal T(H^\circ),f\big\rangle=\sum_{(S_k)}\pm\Big\langle\prod_k\det\big((x^{\mathsf T}D)_{[h_k],S_k}\big),\,f\Big\rangle\cdot\prod_k\Delta^c_{S_k}(Y).$$
Les coefficients sont les mêmes jets qu'aux positions paires, une colonne de hauteur $h_k$ et de colonnes $S_k$ par colonne de μ (`colFac`). Seuls les vecteurs du but changent : ce sont les bidéterminants de forme $\mu^*$ au niveau $j+1$.

*L'arête.* Sous $Y\mapsto dY$, $d=\mathrm{diag}(p,\dots,p,1,\dots,1)$ avec $i_0$ entrées $p$, le vecteur $\prod_k\Delta^c_{S_k}\cdot\det^{-c}$ du modèle tordu est multiplié par $p^{\sum_k(|S_k^c\cap[i_0]|-i_0)}=p^{-\sum_k|S_k\cap[i_0]|}$. Il est donc dans $p^{+\sum_k|S_k\cap[i_0]|}$ fois le réseau de $L'$ : l'exposant de l'arête est $+|S_k\cap[i_0]|$, de signe opposé à celui des positions paires, et aucune normalisation ne s'ajoute. C'est l'exposant `colExp` de l'export et la clause (a) de (N2). Le scalaire de `XMid` y est $\det(g)^{-c}\det(g'd^{-1})^{c}$ : c'est la clause (b). Je ne l'ai lu que sur l'énoncé ; le changement de cadre aux positions impaires n'est pas redémontré ici.

**La dualité (version 0.45).** On note $W_O$ le réseau de Weyl de poids ν sur un anneau principal $O$, de corps des fractions $K$ de caractéristique nulle, et $S_O$ le module des polynômes à coefficients dans $O$, de poids ν pour les colonnes, invariants par $X\mapsto X(1+uE_{lj})$ pour $l<j$ (`dualWeyl`). Les bidéterminants sont dans $S_O$. L'accouplement est $\langle P,Q\rangle=(P(\partial)Q)(0)$ : les monômes sont orthogonaux et $\langle X^m,X^m\rangle=m!$. Soit $N=\langle\mathrm{hw},\mathrm{hw}\rangle$, entier $>0$.

> **Théorème (dualité).** Si $Q\in S_K$ vérifie $\langle P,Q\rangle\in N\cdot O$ pour tout $P\in W_O$, alors $Q\in S_O$. Par suite $W_K=S_K$, et il existe une base $(e_i)$ de $W_O$ et des $e'_i\in S_O$ avec $\langle e_i,e'_k\rangle=N\delta_{ik}$.

*Démonstration.* Elle suit celle de l'export (`dual_weyl_inclusion`, 504 déclarations en propre ; carnet, E126).

*(a) Adjonction.* $\langle E^{(k)}_{ab}F,G\rangle=\langle F,E^{(k)}_{ba}G\rangle$. En effet, pour une substitution linéaire $M$ des variables, $\langle P\circ M^{\mathsf T},Q\rangle=\langle P,Q\circ M\rangle$ par la règle de dérivation des fonctions composées ; on l'applique à $X\mapsto(1+tE_{ba})X$, dont la transposée est $X\mapsto(1+tE_{ab})X$, et l'on compare les coefficients de $t^k$.

*(b) Restriction aux matrices triangulaires.* Soit $\Lambda$ la matrice triangulaire inférieure générique et $U$ la matrice unitriangulaire supérieure générique. Pour $Q\in S_K$, $Q(\Lambda U)=Q(\Lambda)$. Or $(\Lambda U)_{ab}=\sum_{c\le\min(a,b)}\ell_{ac}u_{cb}$. Pour l'ordre lexicographique où les $\ell$ dominent les $u$ et où $\ell_{ab}>\ell_{ac}$ si $b>c$, le terme dominant de $(\Lambda U)_{ab}$ est $\ell_{ab}$ si $a\ge b$ et $\ell_{aa}u_{ab}$ si $a<b$, de coefficient 1 ; et un monôme en $X$ se retrouve à partir du produit de ces termes dominants. La substitution $P\mapsto P(\Lambda U)$ est donc triangulaire, de diagonale 1, sur les monômes. Deux conséquences : $Q$ est nul si ses coefficients triangulaires inférieurs le sont ; $Q$ est à coefficients dans $O$ si ses coefficients triangulaires inférieurs le sont (`LowerTriK`).

*(c) Accouplement avec le plus haut poids.* Pour $F\in S_K$, $\langle\mathrm{hw},F\rangle=N\cdot F(I)$. En effet seule compte la composante $F_\nu$ de $F$ de poids ν pour les lignes, qui est dans $S_K$. Un monôme triangulaire inférieur dont les sommes de lignes et de colonnes valent ν est diagonal, car $\sum_aa\,r_a\ge\sum_bb\,c_b$ avec égalité seulement s'il est diagonal. Donc $F_\nu$ et $F_\nu(I)\cdot\mathrm{hw}$ ont la même restriction à Λ, et sont égaux par (b). Enfin $F(I)=F_\nu(I)$, un monôme non nul en $I$ étant diagonal.

*(d) Les coefficients comme accouplements.* La matrice unitriangulaire inférieure générique est le produit ordonné $\prod_b\prod_{a>b}(1+t_{ab}E_{ab})$, colonnes croissantes : les produits croisés s'annulent. Le coefficient de $\prod t_{ab}^{k_{ab}}$ dans $Q(L(t)X)$ est donc $w_kQ$ pour un mot $w_k$ en les $E^{(k_{ab})}_{ab}$, $a>b$. En $X=I$, c'est le coefficient $q_k$ de $Q$ sur les matrices unitriangulaires, et ces $q_k$ sont les coefficients triangulaires inférieurs de $Q$, puisque $Q(L\Delta)=\Delta^\nu Q(L)$ pour Δ diagonale. Comme $w_kQ\in S_K$, (c) et (a) donnent $N\,q_k=\langle\mathrm{hw},w_kQ\rangle=\langle w_k^{\mathsf T}\mathrm{hw},Q\rangle$, où $w_k^{\mathsf T}\mathrm{hw}\in W_O$.

*(e) Conclusion.* Sous l'hypothèse, $N\,q_k\in N\cdot O$, donc $q_k\in O$, et $Q\in S_O$ par (b). Le même calcul avec $\langle W_K,Q\rangle=0$ donne $Q=0$ : l'application $S_K\to W_K^*$ est injective. Comme $W_K\subseteq S_K$ ($\mathrm{hw}\in S$, et $S$ est stable par les $E^{(k)}_{ab}$), les dimensions sont égales et l'accouplement est parfait. On prend pour $(e_i)$ une base de $W_O$, qui est libre de type fini, et pour $(e'_i)$ sa base duale à $N$ près ; $e'_i\in S_O$ par la première assertion. $\square$

C'est `DualBases` (`dual_bases_holds`). *L'usage* (`tgt_bidet`) : si $y$ est dans le produit des $S_K$ sur les positions et si ses accouplements avec tous les produits de bidéterminants sont dans $\prod N\cdot M$, alors $y$ est dans $M$ fois le produit des réseaux de Weyl. En effet $y=\sum y_ie_i$ avec $y_i=\langle y,e'_i\rangle/\prod N$, et chaque $e'_i$ est combinaison à coefficients dans $O$ de bidéterminants. Ce dernier point est le théorème de la base standard ($S_O$ est engendré par les bidéterminants) : je le cite sans le démontrer ; l'export le démontre (`standardMonomialSpanDomain`, 2 298 déclarations en propre).

*Le réseau du but, vérifié.* `inLatC` est le groupe engendré par les $a\cdot z$ avec $v(a)\ge g$ et $z$ dans le réseau de coefficients de $L$ (`HtupW`). Ce réseau est, à un scalaire près, engendré par les produits sur les positions des réseaux de Weyl dans le cadre de $L$ (`deltaL` ; `XBrS` pour l'inclusion, `XBrT` pour la réciproque). Le réseau du but de `adm7` est donc bien de même nature que celui de la source.

**Ce qui est démontré ici, et ce qui reste.** Démontré : la proposition du cadre partagé et son corollaire ; la relecture du contre-exemple. Lu sur l'export : l'énoncé `adm7`, le fait qu'il vaut pour toute série, la dualité, les huit ingrédients. *(Version 0.44.)* Rédigé d'après [Ad1] : le transfert aux positions paires, moitié de `XMid`. *(Version 0.45.)* Démontrés : l'autre moitié (positions impaires), d'après l'export ; la dualité `DualBases` ; `inLatC` est déplié, et le réseau du but est bien le réseau de Weyl du niveau $j+1$. Cités sans démonstration : le théorème de la base standard, certifié ; le changement de cadre aux positions impaires, lu sur le scalaire de `XMid`. Les six autres ingrédients du tableau restent lus sans que leurs preuves soient suivies.

## B.12 Le côté cible : pente de la cible et hauteurs (D20, ligne A4)

La ligne A4 dit que la pente du réseau dual de la cible, augmentée de la hauteur de l'application de périodes, ne dépasse le terme archimédien principal que d'erreurs dans le budget. Dans l'export elle est la troisième clause de `DivClausesR`, et sa démonstration finale est une inégalité entre réels (`RecNums.divIneq`) appliquée à un registre de nombres par mot (`RecNums`). On rédige ici cette comptabilité ; elle fait apparaître une quatrième compensation exacte.

**Notations.** On fixe un mot $u$. $J$ est l'ensemble des $m$ relèvements, $\mathcal P$ l'ensemble des places de Φ (au plus $f$), $T\subseteq\mathcal P$ les colonnes. Pour $j\in J$, $\rho\in\mathcal P$ : $w_{j\rho}\in[0,2b]$ est le nœud, $(\nu_{j\rho i})_i$ le poids du $j$-ième relèvement en ρ, $\log H_{j\rho}$ un terme de normalisation, $\tilde p_j$ un entier avec $|\tilde p_j-k|\le m$. On note $\varphi(y)=y\log y-y$, $c$ la moyenne des $\log\kappa_\sigma$ sur les plongements, $\mu_C=\mu(R^\vee)-c$, et $h_u$ la hauteur de $B_u$ (celle de (B), qui est $\mathrm{hu}-c$ dans l'export).

**Énoncés admis.**

*Sur les poids* (deux champs de `RecNums`) :

- (W1) $\sum_i\nu_{j\rho i}=\mathbf 1_{\rho\in T}\,a_\rho+k\,w_{j\rho}+\delta_{j\rho}$, avec $|\delta_{j\rho}|$ petit ;
- (W2) $\sum_i\varphi(\nu_{j\rho i})-\log H_{j\rho}\le\mathbf 1_{\rho\in T}\,\varphi(a_\rho)+e^E_{j\rho}$, avec $e^E_{j\rho}$ petit.

(W1) est la forme du plus haut poids : une ligne de longueur $a_\rho$ aux sommets, posée sur un rectangle de $k$ lignes de longueur $w_{j\rho}$. (W2) compare un produit de factorielles à $a_\rho!$, à une normalisation près.

*Sur les hauteurs* (`HtNums`, deuxième clause de `DivClausesR`) : la norme d'opérateur de $B_u$ en chaque place archimédienne vérifie
$$h_u+c\ \le\ h^A+\sum_{j\in J}\big(h^B_j-h^X_j\big),$$
$$h^A=-A\log T_u+\mathrm{err},\qquad h^B_j=\sum_\rho\Big(\sum_i\varphi(\nu_{j\rho i})-\Big(\sum_i\nu_{j\rho i}\Big)\log\Omega\Big)+\mathrm{err},\qquad h^X_j=\sum_\rho\log H_{j\rho}-\mathrm{err}.$$
$h^A$ est la norme de l'accouplement final, $h^B_j-h^X_j$ celle du $j$-ième relèvement : c'est $B_u=P_uK_m\cdots K_1$.

*Sur la pente de la cible* (`IndefSide.boundsMu`, champs `L3main` et `errB` de `DivInputs0R`) :

- (C1) $\mu_C\le\sum_jl_3(j)+\mathcal L+L_G+\sum_j\big(E_1(j)+E_2(j)\big)+E_3+L_{\rm pass}$, où $L_{\rm pass}\le1+C_0m\lambda_0$ est le coût du passage au réseau dual sous un petit défaut de rang ;
- (C2) $\sum_jl_3(j)\le\sum_{j,\rho}\tilde p_j\,w_{j\rho}\log\Omega+E_{l3}$ : les covolumes par module sont des périodes CM. Dans l'export c'est une égalité par définition (carnet, E94) : $l_3(j)=\tilde p_j\sum_\rho w_{j\rho}\log\Omega+C\,B_0\log\log x$ avec $\tilde p_j=k+2j-1-m$ et $B_0=f\,m\,b\,x^\varepsilon$, d'où $E_{l3}=m\,C\,B_0\log\log x$ ; l'énoncé certifié est $c(X_{W_j},M_j)/D\le l_3(j)$ (`L3`) ;
- (C3) $E_{l3}+L_G+\sum_j(E_1(j)+E_2(j))+E_3\le c_e\,m\,x^\varepsilon(B_0+N_c)$.

Dans (C1), $E_2(j)$ est la somme pondérée des indices aux places tordues, donc le terme des congruences de B.2 ; $L_G$ et $E_3$ sont les termes géométriques.

> **Proposition.** Sous (W1), (W2), les bornes de hauteur et (C1) à (C3),
> $$\mu_C+h_u-\mathcal L\ \le\ m\sum_{t\in T}\big(\varphi(a_t)-a_t\log\Omega\big)-A\log T_u+\mathrm{Err},$$
> où $\mathrm{Err}$ est la somme des erreurs ci-dessus, de $\sum_{j,\rho}(\tilde p_j-k)\,w_{j\rho}\log\Omega$ et de $-\sum_{j,\rho}\delta_{j\rho}\log\Omega$.

*Démonstration.* Par (W2) puis (W1), pour chaque $j$ :
$$h^B_j-h^X_j\le\sum_\rho\Big(\mathbf 1_{\rho\in T}\varphi(a_\rho)+e^E_{j\rho}-\big(\mathbf 1_{\rho\in T}a_\rho+k\,w_{j\rho}+\delta_{j\rho}\big)\log\Omega\Big)+\mathrm{err}.$$
On somme sur les $m$ relèvements :
$$h_u+c\ \le\ -A\log T_u+m\sum_{t\in T}\big(\varphi(a_t)-a_t\log\Omega\big)-k\sum_{j,\rho}w_{j\rho}\log\Omega+\dots$$
Par (C1) et (C2), $\mu_C-\mathcal L\le\sum_{j,\rho}\tilde p_jw_{j\rho}\log\Omega+\dots$ On additionne : **les termes $k\,w_{j\rho}\log\Omega$ se compensent**, et il reste $\sum_{j,\rho}(\tilde p_j-k)w_{j\rho}\log\Omega$, qui est une erreur. $\square$

C'est la ligne A4, avec le membre de droite $\mathrm{MAIN}$-côté archimédien $-A\log T_u$. La borne des erreurs est celle de l'export, $(50C_0+10)\,n_Ta_0L_a+60\,c_e\,m\,x^\varepsilon(B_0+N_c)$ ; elle résulte des tailles du registre ($w\le2b$, $|\log\Omega|\le L_a$, $|\tilde p_j-k|\le m$, $m\lambda_0\le b$, $kN_n\le b$, $mkb'\le a_0$, et les bornes de $\delta$ et $e^E$). Le décompte, refait (version 0.36 ; carnet, E106). Avec $U=n_Ta_0L_a$ et $V=m\,x^\varepsilon(B_0+N_c)$, on a $L_a\le3L$ et $V\ge f\,m^2b\,L^2$, et terme à terme : $\sum(\tilde p_j-k)w\log\Omega\le6V$ ; $\sum e^E\le12C_0V$ ; $\sum\lvert\delta\rvert L_a\le12C_0V+C_0U$ ; l'erreur de $h^A$ est $\le C_0U+9C_0V$ ; celles des $h^B_j$ et $h^X_j$, sommées, $\le7C_0V$ ; $E_b\le c_eV$ ; $L_{\rm pass}\le(1+C_0)V$. Au total $\mathrm{Err}\le2C_0\,U+(41C_0+c_e+7)\,V$, sous la borne de l'export puisque $1\le C_0\le c_e$. Les termes en $U$ ne viennent que des sommets.

**La quatrième compensation.** La pente de la cible contient $+\tilde p_j\,w_{j\rho}\log\Omega$ : le covolume du $j$-ième module est une puissance $\tilde p_j\approx k$ de la période CM, pondérée par le nœud (formule de Chowla–Selberg, C30). La hauteur du $j$-ième relèvement contient $-k\,w_{j\rho}\log\Omega$ : le plus haut poids a $k$ lignes de longueur $w_{j\rho}$, et chaque case coûte $\log\Omega$ dans la norme. Les deux se détruisent, et il ne reste de $\log\Omega$ que le terme $-mA\log\Omega$ porté par les colonnes, celui que D7 compense à son tour avec les sommes centrées. **Les nœuds $w_j$ n'apparaissent donc dans le bilan archimédien que par les erreurs.** C'est pourquoi on peut les choisir librement, sous la seule contrainte de la quadrature (D5).

Les quatre compensations exactes relevées dans ce document sont donc : les hauteurs $h_u$ entre A3 et A4 (D6) ; le niveau $mAg$ entre A5 et A6 (D6) ; le terme principal du seuil de Hecke contre ce que la somme de premiers laisse aux sommets pairs (B.6) ; et celle-ci.

**Ce qui est démontré ici, et ce qui reste.** Démontré : la compensation, à partir de sept énoncés admis. Lus sur l'export : `DivClausesR`, `RecNums` (dont `hA`, `hB`, `hX`, `rhs`, `errB`, `divIneq`), `HtNums`. Admis :

- (C1), la pente de la cible : `boundsMu`, démontrée en B.15 ;
- (C2), les covolumes par module : `L3`, transcrit (E94) ; sa preuve est la fabrication, non lue ;
- les bornes de hauteur : `HtNums` donne 24 inégalités de taille en trois groupes (hauteurs archimédiennes, place $T$, domination par la constante $C_h$), relevées dans le carnet (E101) mais non rattachées une à une aux termes de `divIneq` ;
- (W1), (W2) : rattachés à leur source (version 0.35 ; carnet, E103). Les poids sont $\nu_{j\rho i}=\texttt{srcPar}_i(\rho)+w_j(\rho)-\frac12(N_{j-1}+N_j-1-2i)$, $H_{j\rho}$ est le produit des équerres d'un diagramme de Young, et $\delta_{j\rho}$, $e^E_{j\rho}$ sont définis comme les différences des deux membres : (W1), (W2) sont vrais par définition, et le contenu est dans les bornes de $\lvert\delta_{j\rho}\rvert$ et de $e^E_{j\rho}$, démontrées sous `NumFacts` ;
- le rattachement des inégalités de `HtNums` aux trois erreurs de hauteur (le décompte des erreurs, lui, est refait ci-dessus).

Les lignes A5, A6, A7 et H ne sont pas reprises ici. Le carnet les a appariées à [Ad] (E27 : `Count_at` ↔ proposition 15.4, `SlopesM_at` ↔ 15.6, rapport des masses ↔ 15.3) ; elles restent à rédiger (D17, D18, D21, D23).

## B.13 Le premier auxiliaire et le réseau de base (D17, D18 ; lignes A6 et A7)

Ces deux lignes portent sur le niveau zéro de la chaîne : le premier auxiliaire $T_u$ et le réseau de base $M_u$. On suit [Ad], propositions 15.4 et 15.6, dont les énoncés coïncident avec ceux de l'export (carnet, E27), et l'on relève dans l'export les définitions qui fixent le calcul.

### La ligne A6 : la taille de $T_u$

**Pourquoi $T_u$ a cette taille.** Le groupe source d'un mot $u$ est un groupe unitaire défini de rang $k$ ; le groupe cible est de rang $r=k+m-1$. On note

- $d^*_u=\mathrm{mass}(k)\cdot I_\Pi\cdot\prod_{\rho\in\Phi}\dim(\lambda^{\rm col}_{u,\rho})$, le nombre de colonnes complètes de la source avant le niveau en $T_u$ ;
- $D^*=\mathrm{vol}(Y_0)\cdot I_\Sigma\cdot\prod_{\rho\in\Phi}d_\sigma(\rho)$, la taille de la cible : le volume $\mathrm{vol}(Y_0)$ et les degrés $d_\sigma(\rho)$ sont des données du record, que trois énoncés certifiés relient à $\mathrm{mass}(r)$ et à $\dim\lambda^{\rm row}_\rho$ (ci-dessous) ;
- $X_u=(D^*/d^*_u)^{1/(fk)}$.

Ce sont les définitions de l'export (`DstarP`, `duStarP`, `logXu`). Le niveau en $T_u$ est le stabilisateur d'un vecteur non nul modulo chacune des $f$ places au-dessus de $T_u$ ; il multiplie le nombre de colonnes par $(T_u^k-1)^f$. Donc $n_u=d^*_u(T_u^k-1)^f$, et **$T_u\approx X_u$ est la condition pour que la source ait la dimension de la cible** : $n_u\approx D^*$. C'est ce que demande le théorème S (B.3), où $\lambda=D^*/\Delta_S$ doit être petit sans que la source déborde.

> **Proposition (taille de $X_u$ ; version 0.38).** Avec $g=\log(g_0g_1)$ et $\log g_i\le C_YL$, pour $x$ assez grand :
> $$\sum_{j=1}^m\frac1f\sum_{\rho\in\Phi}\log\frac{w_j(\rho)\,v}\pi+m\,g-11L\ \le\ \log X_u\ \le\ (15+3C_Y)\,m\,L.$$
> Seule la minoration est fine. Les versions précédentes énonçaient un encadrement à $C(L+m^2L/k)$ près des deux côtés : l'export ne certifie pas la majoration fine, et le corollaire ci-dessous ne s'en sert pas.

*Démonstration.* C'est l'énoncé `Conclusion5Sharp` de l'export, avec ses constantes ; on le redémontre ici (carnet, E109). Trois énoncés certifiés servent d'entrées :

- (M) le rapport des masses (C29 ; `MassRatio₂`) ;
- (V) $\mathrm{vol}(Y_0)=\mathrm{mass}(r)$ (`BaseVolumeEqualsMass`) ;
- (S) l'encadrement du degré (`SigmaDegreeTwoSidedBoundOfGap`) : si les paramètres de signes opposés de $\lambda^{\rm row}_\rho$ sont écartés d'au moins $h(\varepsilon_0)=8192\min(p,q)(pq)^3\log r/\varepsilon_0^2$, alors
$$(1-\varepsilon_0)\,\dim\lambda^{\rm row}_\rho\ \le\ d_\sigma(\rho)\ \le\ 4\,\dim\tau_\rho\cdot\big(3pq\,\Lambda_\rho\big)^{pq}.$$

Ici la cible a la signature $(p,q)=(k-1+\frac m2,\frac m2)$, avec $m$ pair ; $\lambda^{\rm row}_\rho=(v_0,\dots,v_{k-2},-b_0,\dots,-b_{m-1})$, les $v_i$ et les $b_j$ d'indice pair portant le signe $+$ ; $\Lambda_\rho=v_0+b_{m-1}$ est son étendue ; $\dim\lambda=\prod_{a<a'}(\lambda_a-\lambda_{a'})/\prod_{M\le N}(M-1)!$ est le polynôme de Weyl en rang $N$ ; et $\dim\tau$ est la dimension du plus petit type compact, $\prod(\lambda_a-\lambda_{a'}+n_{aa'})/\big(\prod_{M\le p}(M-1)!\prod_{M\le q}(M-1)!\big)$, le produit portant sur les paires de même signe et $n_{aa'}$ comptant les indices de signe opposé entre $a$ et $a'$. Avec $\varepsilon_0=\frac13$, valeur que suggère le facteur $(\frac23)^f$ de `LogRatioLowerBound`, l'écart demandé est au plus $576\,r^7\log r$ ; l'écart des nœuds, que la grille minore par $r^{19}f^5L/C_0$, le dépasse largement. On écrit
$$\log\frac{D^*}{d^*_u}=\log\frac{\mathrm{mass}(r)}{\mathrm{mass}(k)}+\log\frac{I_\Sigma}{I_\Pi}+\sum_\rho\log\frac{d_\sigma(\rho)}{\dim\lambda^{\rm col}_{u,\rho}}.$$

*Le rapport des masses.* Par la formule certifiée (C29), pour $k<M\le r$ : $\frac{\mathrm{mass}(M)}{\mathrm{mass}(M-1)}=\frac{((M-1)!\,(v/\pi)^M)^f}{(2v)^{f/2}}L(M)$, avec $|\log L(M)|\le f\log\zeta(M)$. Donc
$$\log\frac{\mathrm{mass}(r)}{\mathrm{mass}(k)}=\sum_{M=k+1}^r\Big(f\log(M-1)!+fM\log\frac v\pi-\frac f2\log(2v)+\log L(M)\Big).$$

*Les dimensions, minoration.* Par (S), $d_\sigma(\rho)\ge\frac23\dim\lambda^{\rm row}_\rho$. Le dénominateur de $\dim\lambda$ en rang $N$ est $\prod_{M=1}^N(M-1)!$ ; le rapport des dénominateurs, du rang $r$ au rang $k$, est $\prod_{M=k+1}^r(M-1)!$, à chacune des $f$ places : **les factorielles du rapport des masses sont compensées exactement.** Il reste le rapport des produits de différences, ligne sur colonne.

> **Lemme A (ligne sur colonne, minoration ; version 0.38).** En une place, soient $v_0>\dots>v_{k-2}\ge0$ de pas $4\Delta$, $\Delta\ge1$ ; $u_0>v_0>u_1>\dots>v_{k-2}>u_{k-1}>-b_0$ ; des nœuds $b_0<w_0<b_1<\dots<b_{m-1}<w_{m-1}\le2b$ avec $b_{j+1}-b_j\ge1$ et $4k\Delta\le b_0/x$ ; et soit $u_0\le2a$ et $u_{k-1}\ge-a$, soit $u_0-v_0\le8k\Delta$ et $u_{k-1}=v_{k-2}-\frac12$. Notons $V^{\rm row}$ le produit des différences de $(v_0,\dots,v_{k-2},-b_0,\dots,-b_{m-1})$ et $V^{\rm col}=\prod_{i<i'}(u_i-u_{i'})$. Alors
> $$\log V^{\rm row}-\log V^{\rm col}\ \ge\ k\sum_{j<m}\log w_j-(k+m-1)\log(2b)-(2k-3)\log(8a).$$

*Démonstration.* (i) $V^{\rm row}=\prod_{i<i'}(v_i-v_{i'})\prod_{i,j}(v_i+b_j)\prod_{j<j'}(b_{j'}-b_j)\ge\prod_{i<i'}(v_i-v_{i'})\prod_jb_j^{\,k-1}$, puisque $v_i\ge0$ et $b_{j'}-b_j\ge1$. (ii) Dans $V^{\rm col}$, pour $1\le l<l'\le k-2$ l'entrelacement donne $0<u_l-u_{l'}<v_{l-1}-v_{l'}=4\Delta(l'-l+1)$ ; les $2k-3$ paires qui contiennent $0$ ou $k-1$ sont au plus $8a$, car $4k\Delta\le b_0/x\le2b/x$ et $b\le a$. (iii) $\prod_{i<i'}(v_i-v_{i'})=\prod_{n=1}^{k-2}(4\Delta n)^{k-1-n}$, et la borne de (ii) sur les paires intérieures vaut $\prod_{n=1}^{k-3}(4\Delta(n+1))^{k-2-n}=\prod_{n=2}^{k-2}(4\Delta n)^{k-1-n}$ : le quotient est $(4\Delta)^{k-2}\ge1$. Donc $\log V^{\rm row}-\log V^{\rm col}\ge(k-1)\sum_j\log b_j-(2k-3)\log(8a)$. (iv) Par l'entrelacement des nœuds la somme $\sum_j(\log w_j-\log b_j)$ est télescopique, au plus $\log w_{m-1}-\log b_0\le\log(2b)$ ; et $\sum_j\log w_j\le m\log(2b)$. D'où $(k-1)\sum_j\log b_j\ge k\sum_j\log w_j-(k+m-1)\log(2b)$. $\square$

Les hypothèses du lemme sont celles de l'export (`PlaceData`), et sa conclusion est un peu meilleure que l'énoncé certifié correspondant (`VandPlace`, qui perd en plus $2k(1+\log k)$). Les $k$ différences nouvelles par nœud donnent le terme $k\sum_j\log w_j$ ; tout le reste est dans l'erreur.

*Les dimensions, majoration.* Par (S), il suffit de majorer $4\dim\tau\,(3pq\Lambda)^{pq}/\dim\lambda^{\rm col}$.

> **Lemme B (majoration grossière ; version 0.38).** Sous les hypothèses du lemme A, si de plus $2\le m\le k$, $m$ pair, $u_i-u_{i'}\ge1$ pour $i<i'$ et $\log(2k)\le L$ :
> $$\log\Big(4\dim\tau\,(3pq\Lambda)^{pq}\Big)-\log\dim\lambda^{\rm col}\ \le\ k\,m\,\big(3L+3\log(2k)+5\big)\ \le\ 11\,k\,m\,L.$$

*Démonstration.* Les dénominateurs : $\prod_{M\le k}(M-1)!\le\prod_{M\le p}(M-1)!$ car $p\ge k$. Le numérateur de $\dim\tau$ a trois sortes de facteurs. Les paires $(v_i,v_{i'})$ : leur produit, divisé par celui des paires intérieures de $V^{\rm col}$, est au plus $(4k\Delta)^{2k}$, car $u_l-u_{l'}\ge\max(1,4\Delta(l'-l-1))$ ; et $\log(4k\Delta)\le\log(2b)$. Les paires $(v_i,b_j)$, $j$ pair, et les paires $(b_j,b_{j'})$ de même parité : au plus $pq$ facteurs, chacun au plus $\Lambda+k\le8bk$. Les autres paires de $V^{\rm col}$ sont au moins 1. Enfin $pq\le\frac34km$ et $3pq\Lambda\le3(2k)^2\cdot4b$. On additionne, avec $\log b=L$. $\square$

L'énoncé certifié correspondant est `UpperPlace`, avec la borne $km(\log3+5\log(2k)+5L+10)$. La condition $u_i-u_{i'}\ge1$ tient parce que les $u_i$ sont des demi-entiers distincts. La majoration est grossière par construction : le plus petit type compact ne voit que les paires de même signe, et le facteur $(3pq\Lambda)^{pq}$ majore les $pq$ autres sans les compenser.

*Les indices.* $I_\Pi$ est l'indice du groupe unitriangulaire dans $GL_k(\mathbb Z/g_i)$, à la puissance $f$, pour $i=0,1$ ; $I_\Sigma$ celui d'un sous-groupe par blocs de $GL_r$. L'export certifie (`index_product_formulas_and_ratio` ; carnet, E108)
$$\frac{I_\Sigma}{I_\Pi}=(g_0g_1)^{f\,m(2k+m-1)/2}\prod_i\prod_{j=k+1}^r\big(1-g_i^{-j}\big)^f,$$
et le produit est compris entre $\prod_i(1-2g_i^{-(k+1)})^f$ et 1, puisque $\sum_{j>k}g^{-j}\le2g^{-(k+1)}$. (Les versions précédentes écrivaient une majoration avec un facteur $2^{2f}$ et citaient la minoration.)

*On divise par $fk$, minoration.* Les masses donnent, outre les factorielles, $\sum_{M=k+1}^rM\log\frac v\pi\ge(m-1)k\log\frac v\pi$ : il manque au plus $\log\frac v\pi\le L$. Les termes $\log(2v)$ et $\log L(M)$ coûtent au plus $\frac{L+1}2$ et $\frac1k$, le facteur $\frac23$ de (S) moins de $\frac1k$. Les indices donnent $m\,g$, à $4\sum_ig_i^{-(k+1)}/k$ près, puisque $m(2k+m-1)/2\ge mk$. Le lemme A donne $\frac1f\sum_\rho\sum_j\log w_j(\rho)$, moins $(1+\frac mk)\log(2b)+2\log(8a)$. Au total l'erreur est au plus $6L+2\log x+7$, car $\log b=L$ et $\log a=\log x+L$ ; c'est moins que $11L$ dès que $2\log x+7\le5L$, donc pour $x$ assez grand. C'est la constante de l'export, dont l'énoncé est lui aussi un énoncé « pour $x\ge x_0$ » (`FamilyVandermondeCountExplicit`).

*On divise par $fk$, majoration.* Les masses donnent au plus $4mL$ : $(m-1)$ termes, chacun au plus $r\log r+rL$ par place, avec $r\le2k$ et $\log(2k)\le L$. Les indices donnent au plus $\frac32m\,g\le3C_YmL$. Le lemme B donne au plus $11mL$. Total : $(15+3C_Y)\,mL$, la constante de l'export. $\square$

Deux des trois compensations sont exactes (les factorielles) ou lisibles sur la formule (les puissances de $v/\pi$, qui viennent des facteurs Γ de l'équation fonctionnelle) ; la troisième, le rapport des produits de différences, est le lemme A. Rien n'est plus cité sans démonstration dans cette proposition, hormis les trois entrées (M), (V), (S) et la formule des indices. La variation d'un mot à l'autre est traitée ci-dessous.

**Le choix de $T_u$.** On prend pour $T_u$ un premier $\varpi\bar\varpi$, congru à 1 modulo le conducteur et les premiers de niveau, dans l'intervalle $X_u\Gamma_0^{-2/(fk)}<T_u\le(1+\frac1{fk})X_u\Gamma_0^{-2/(fk)}$, où $\log\Gamma_0\le fk$. Alors $|\log T_u-\log X_u|\le3$, et $\frac12D^*\Gamma_0^{-2}\le n_u\le3D^*\Gamma_0^{-2}$.

> **Corollaire (ligne A6).** $Q_w+m\,g-C\big(L_a+\frac{m^2L_a}k\big)\le\log T_u\le C\,m\,L$, et $|\log T_u-\log T_{u'}|\le C\log k$.

La majoration vient de $0\le\log\frac{w_j(\rho)v}\pi\le2L+1$ et $g\le18L$. La variation vient de ce que deux mots ne diffèrent que par l'entrelacement des paramètres de $\lambda^{\rm col}$, qui change $\log\prod(\text{différences})$ d'au plus $Ck\log k$ par place.

> **Lemme (variation du produit de différences ; version 0.37).** En une place, soient $u_0>v_0>u_1>\dots>v_{k-2}>u_{k-1}$ avec $v_i-v_{i+1}=4\Delta$, $\Delta\ge1$, $v_i\ge0$, $u_0-v_0\ge4k\Delta$, et $u_l=v_{l-1}-\frac12-\epsilon_l\Delta$, $\epsilon_l\in\{0,1\}$, pour $1\le l\le k-2$ ; et soit $u_{k-1}=v_{k-2}-\frac12$, soit $u_{k-1}\le-4k\Delta$. Si deux mots ne diffèrent que par les $\epsilon_l$, leurs produits $V=\prod_{i<i'}(u_i-u_{i'})$ vérifient $\lvert\log V-\log V'\rvert\le k(1+\log k)+2$.

*Démonstration.* On compare facteur par facteur. Pour $1\le l<l'\le k-2$ et $n=l'-l$ : $u_l-u_{l'}=(4n+\epsilon_{l'}-\epsilon_l)\Delta\in[(4n-1)\Delta,(4n+1)\Delta]$, donc le logarithme du rapport est au plus $\log\frac{4n+1}{4n-1}\le\frac2{3n}$ ; il y a au plus $k$ paires par valeur de $n$, d'où un total $\le\frac23k(1+\log k)$. Pour les paires $(0,l)$ : $u_0-u_l\ge4k\Delta$ et ne varie que de Δ, d'où un total $\le\frac14$. Pour les paires $(l,k-1)$ : dans le premier cas $u_l-u_{k-1}=(4n-\epsilon_l)\Delta$ avec $n=k-1-l$, total $\le\frac13(1+\log k)$ ; dans le second $u_l-u_{k-1}\ge(4k-2)\Delta$, total $\le\frac12$. La paire $(0,k-1)$ ne change pas. $\square$

Les hypothèses du lemme sont celles de l'export (`HCParam`, `DataB`, `RowsA`, et les champs de `D7` qui disent que $u_0$, $u_{k-1}$ et les $v_i$ ne dépendent pas du mot), et sa borne est celle de `VandermondeVariationExplicitBound`. Comme $d^*_u$ ne dépend du mot que par $\prod_\rho V(u,\rho)$ et que $D^*$ n'en dépend pas, $\lvert\log X_u-\log X_{u'}\rvert\le\frac1{fk}\cdot f\big(k(1+\log k)+2\big)=1+\log k+\frac2k$, borne de l'export à l'identique (carnet, E108).

**Ce qui reste admis pour A6.** La formule de masse (C29, certifiée), l'égalité (V) du volume et de la masse et l'encadrement (S) du degré de la cible, certifiés eux aussi : dans l'export, (M) vient d'un énoncé de représentation des formes hermitiennes non ramifiées (`HermRepUnram`, démontré sans hypothèse) ; (V) en vient aussi, sous deux conditions sur le record que je n'ai pas suivies ; (S) vient de la multiplicité un du plus petit type compact d'une série discrète (`LowKMultOneG`), dont je n'ai pas suivi la décharge. L'existence d'un premier dans l'intervalle court avec les congruences voulues : c'est l'énoncé (C9) du manuscrit de [Ad]. Dans l'export il est démontré sans hypothèse (version 0.37 ; carnet, E108) : `EX.LevelPrime` donne, pour $\log T^*\ge c\,m\,L$, un premier $T\in[T^*,(1+\frac1{fk})T^*]$ qui est la norme d'un entier de $\mathbb Q(\sqrt{-d})$ congru à 1 modulo $N(g_0g_1)^2$ ; il vient de `T3.ShortNorm`, un théorème des nombres premiers dans les intervalles courts pour ces normes, valable quand le logarithme du module est $\le c\sqrt{\log X}$. Ce n'est pas un énoncé de type Linnik, contrairement à ce qu'écrivaient les versions précédentes : comme $m\ge x^{1/3}$, le premier est de taille $\exp(x^{1/3+\varepsilon})$ au moins, bien au-delà de toute puissance du module. La trivialité des stabilisateurs, qui donne $n_u=d^*_u(T_u^k-1)^f$ : elle vient de $g_0\ge(kb)^8$, un élément d'ordre premier $p$ d'un stabilisateur ayant $p-1\le4nk$ et $p=g_0$. Les deux estimations citées plus haut.

*À leur source (version 0.36 ; carnet, E107).* Les deux estimations sont des énoncés démontrés de l'export, sous la grille de paramètres `DataB` : `TorusPairsWithVariant` (si $T_u$ est dans la fenêtre, alors $\lvert\log\frac{d^*_u(T_u^k-1)^f}{D^*\Gamma^{-2}}\rvert\le C$, avec les deux bornes de $\log T_u$) et `VandermondeVariationBound` (variation $\le C\,k\log k$ du produit de différences, $\le C\log k$ de $\log X_u$). Le premier n'est pas une hypothèse de la ligne : c'est une donnée du record `D7`, dont les champs `T_win` et `T_norm` donnent la fenêtre $T^*\le T_u\le(1+\frac1{fk})T^*$, $T^*=X_u\Gamma_P^{-2/(fk)}$, et $T_u=\pi\bar\pi$ avec $\pi\equiv1$ modulo $Q_S\,q\,d\,(g_0g_1)^2$. Son existence est à la charge de la construction du record : `Mem.assemble` tire ces champs du choix de niveau `Mem.LevCh`, produit par `exists_levCh_of_levelPrime` à partir de `EX.LevelPrime` (carnet, E108).

### La ligne A7 : la pente du réseau de base

**Cadre.** $M_u$ est le réseau des formes de niveau zéro du mot $u$. On admet sa description (`ColVal` dans l'export, hypothèse 15.5 de [Ad]) :

- (M1) $M_u$ est la somme orthogonale, sur les classes $c'$ de réseaux, de $\bigotimes_{\rho\in\Phi}W_{\lambda_\rho}(Q_{c',\rho})$, où $W_\lambda(Q)$ est le réseau engendré par les produits de mineurs, avec la norme de Fock normalisée au vecteur de plus haut poids ; les stabilisateurs sont triviaux ;
- (M2) chaque $Q_{c',\rho}$ est le changement de base d'un réseau hermitien $L_{c'}\subseteq L^\#_{c'}$ de rang $k$ avec $[L^\#_{c'}:L_{c'}]=T_u^{2f}$.

Dans l'export, (M2) est le champ `latT`, avec $T_u^{2f}$, et (M1) les champs `co_range` et `inf`.

> **Proposition.** Sous (M1), (M2), avec $\nu_\rho=\lambda_\rho-\lambda_{\rho,k}(1,\dots,1)$ et $\mu_{\rm std}(\nu)$ la pente du réseau de Weyl de poids ν sur le réseau standard de rang $k$ :
> $$\mu(M_u)\ \ge\ -\frac{\log T_u}k\sum_\rho|\lambda_\rho|+\sum_\rho\mu_{\rm std}(\nu_\rho).$$

*Démonstration.* *La pente de $Q$.* La dualité change le signe de la pente, et l'indice $T_u^{2f}$ contribue $\frac{2\log T_u^{2f}}{[E:\mathbb Q]\,k}=\frac{2\log T_u}k$ à la différence $\mu(L^\#)-\mu(L)$ (pentes doublées). Donc $\mu(Q_{c',\rho})=-\frac{\log T_u}k$.

*Le foncteur de Schur.* Sur les matrices scalaires on voit que $\det S_\lambda(g)=\det(g)^{|\lambda|\dim S_\lambda/k}$. En prenant les déterminants, le réseau de Weyl $V_\lambda(Q)$ a pour pente $|\lambda|\,\mu(Q)+\mu_{\rm std}(\nu)$, et les pentes s'ajoutent par produit tensoriel : $\mu\big(\bigotimes_\rho V_{\lambda_\rho}(Q_{c',\rho})\big)=-\frac{\log T_u}k\sum_\rho|\lambda_\rho|+\sum_\rho\mu_{\rm std}(\nu_\rho)$.

*Du réseau de Weyl au réseau des mineurs.* $W_\lambda(Q)\supseteq V_\lambda(Q)$, dans le même espace et pour la même métrique (B.11) ; un réseau plus grand a une pente plus grande. *La somme orthogonale.* Sa pente est une moyenne pondérée des pentes des termes. $\square$

> **Corollaire (ligne A7, minoration).** $\mu(M_u)\ge-C\,n_Ta_0L_a\big(1+\frac mk\big)$.

*Démonstration.* On utilise $\mu_{\rm std}(\nu)\ge-|\nu|\log k-\frac12k(k-1)\log(\nu_1+k)$ (déterminant de crochets et borne de Gram entière ; cité). À un sommet le poids a une première entrée $a_t$ et une dernière $-b_t$ ; toutes les autres entrées, et toutes les entrées hors des sommets, sont $O(b')$. Donc $\sum_\rho|\lambda_\rho|$ et $\sum_\rho|\nu_\rho|$ sont $O(n_Ta_0+fkb')=O(n_Ta_0)$, et $fk^2\log(a_0+k)=O(n_Ta_0L)$. Avec $\log T_u\le CmL$ (ligne A6) : $\frac{\log T_u}k\sum|\lambda_\rho|=O\big(\frac mkn_Ta_0L\big)$. $\square$

La distinction entre les deux réseaux de B.11 sert donc une seconde fois : la formule du déterminant est pour le réseau de Weyl, et si le réseau des formes est celui des mineurs, comme le pose [Ad], l'inclusion va dans le bon sens pour une minoration. Réserve : l'export définit deux réseaux de coefficients (`Htup` et `HtupW`) ; `adm7` porte sur `HtupW`, qui est le réseau de Weyl (`deltaL`), et je n'ai pas vérifié lequel des deux sert au réseau de base. Si c'est le réseau de Weyl, l'étape précédente est une égalité.

> **Proposition (majoration de la pente maximale ; version 0.39).** Sous (M1), (M2), avec $\nu_\rho=\lambda_\rho-\lambda_{\rho,k}(1,\dots,1)$ et $c_\nu$ la norme de Fock du vecteur de plus haut poids de poids ν, divisée par $\prod_l\nu_l!$ :
> $$\mu_{\max}(M_u)\ \le\ \sum_\rho\Big(|\nu_\rho|\log(4k^4v^2)+\log c_{\nu_\rho}\Big)-\sum_\rho\lambda_{\rho,k}\,\log T_u.$$

C'est l'énoncé `SlopeMaxC` de l'export, à l'identique. La démonstration suit la chaîne de l'export (carnet, E110) : un repère court du dual, puis un plongement du réseau des formes dans un réseau de monômes, dont la pente maximale se lit sur les coordonnées.

> **Lemme C (pente maximale et plongement).** Soient $N$ un réseau hermitien sur $O_K$, $K$ totalement complexe, et $\varphi$ une application $K$-linéaire, injective sur $N$, à valeurs dans $K^S$, avec $\varphi(N)\subseteq I^S$ pour un idéal fractionnaire $I$. On munit $K^S$ de la métrique diagonale $\|z\|_v^2=\sum_{m\in S}\omega_m|z_m|_v^2$, avec $\omega_m\ge c_0>0$, et l'on suppose $\|\varphi(x)\|_v^2\le B_v\|x\|_v^2$ à chaque place. Alors, pentes doublées,
> $$\mu_{\max}(N)\ \le\ -\log c_0-\frac{2\log N(I)}{[K:\mathbb Q]}+\operatorname{moy}_v\log B_v.$$

*Démonstration.* Soit $P\subseteq N$ de rang $s$. Comme $\varphi$ est injective, il existe $m_1,\dots,m_s$ tels que la projection de $\varphi(P)$ sur ces coordonnées soit encore de rang $s$. La puissance extérieure donne une application non nulle entre modules de rang 1, de $\bigwedge^sP$ vers $\bigotimes_iI\,e_{m_i}$, de norme au plus $B_v^{s/2}$ en $v$ (la projection diminue la norme diagonale ; inégalité de Hadamard). Une application non nulle entre modules hermitiens de rang 1 augmente le degré d'au plus la somme des logarithmes de ses normes : c'est la formule du produit. La pente de $I\,e_m$ est $-\frac{2\log N(I)}{[K:\mathbb Q]}-\log\omega_m\le-\frac{2\log N(I)}{[K:\mathbb Q]}-\log c_0$. On divise par $s$. $\square$

> **Lemme D (repère court du dual).** Soient $E$ un corps CM de degré $n$, de discriminant-racine $\mathrm{rd}_E$, et $L\subseteq L^\#$ un réseau hermitien défini positif de rang $k$ sur $O_E$, où $L^\#=\{y:\ h(x,y)\in O_E\ \forall x\in L\}$. Alors $L^\#$ contient $k$ vecteurs $E$-indépendants $y_a$ avec $\operatorname{Tr}_{E/\mathbb Q}h(y_a,y_a)\le n\,k^2\,\mathrm{rd}_E^2$.

*Démonstration.* On regarde $Y=L^\#$ comme réseau euclidien de rang $nk$ pour $\operatorname{Tr}h$. Son dual euclidien est $\mathfrak d_E^{-1}L$. Pour $x\ne0$ dans ce dual, $h(x,x)$ est un élément totalement positif de $(\mathfrak d_E\bar{\mathfrak d}_E)^{-1}$, puisque $h(L,L)\subseteq O_E$ ; sa norme est au moins $|\mathrm{disc}_E|^{-2}$, et l'inégalité des moyennes donne $\operatorname{Tr}h(x,x)\ge n/\mathrm{rd}_E^2$. Le théorème de transférence de Banaszczyk, $\lambda_i(Y)\,\lambda_{N+1-i}(Y^*)\le N$ en rang $N$, pris en $i=N=nk$, donne $\lambda_{nk}(Y)^2\le(nk)^2\,\mathrm{rd}_E^2/n$. Les $nk$ vecteurs indépendants sur $\mathbb Z$ ainsi obtenus engendrent l'espace ; $k$ d'entre eux sont indépendants sur $E$. $\square$

Dans l'export : `exists_short_basis_dual`, à partir de `trace_form_lower_bound_dual` et du théorème de transférence, qui y est **démontré sans hypothèse** (`transference_successive_minima`). La condition $L\subseteq L^\#$ est la première moitié de (M2). Avec $n=2f$ et $\mathrm{rd}_E\le2v$, on obtient $\frac1{2f}\operatorname{Tr}h(y_a,y_a)\le k^2(2v)^2$ : c'est `ShortAt`. Le premier $T_u$ n'y figure pas : seule l'intégralité de $L$ sert.

*Démonstration de la proposition.* On fixe une classe $c'$, son réseau $L$ et un repère $(y_a)$ du lemme D.

*(a) Coordonnées.* L'application $x\mapsto(h(x,y_a))_a$ envoie $L$ dans $O_E^k$. Donc $L\subseteq L_y:=\bigoplus_aO_E\,y_a^*$, où $(y_a^*)$ est la base duale de $(y_a)$ ; sa matrice de Gram en une place $w$ est $G_w^{-1}$, avec $G_w=(h_w(y_a,y_b))$.

*(b) Monômes.* Dans les coordonnées de $(y_a^*)$, les formes de poids $\nu_\rho$ sont des polynômes en une matrice $k\times k$ de variables $z_{as}$, homogènes de degré $\nu_{\rho,s}$ dans la colonne $s$ ; les produits de mineurs y ont des coefficients entiers. Donc $W_{\nu_\rho}(Q_\rho)\subseteq W_{\nu_\rho}(L_y\otimes O_K)$ est contenu dans le réseau $O_K^S$ des polynômes à coefficients entiers, $S$ étant l'ensemble des monômes de ces degrés (`MonI`, `MonOK`). C'est $\varphi$, avec $I=O_K$.

*(c) Poids des monômes.* La norme de Fock du monôme $z^m$ est $m!=\prod_{a,s}m_{as}!$ ; normalisée au vecteur de plus haut poids, elle vaut $\omega_m=m!/(c_\nu\prod_s\nu_s!)$. Comme $\sum_am_{as}=\nu_s$, le coefficient multinomial donne $\prod_s\nu_s!/m!\le k^{|\nu|}$, donc $\omega_m\ge c_0=(k^{|\nu|}c_\nu)^{-1}$ (`monW_ge_cNu`).

*(d) Distorsion.* La norme de Fock en degré $d$ est la forme induite sur une puissance symétrique ; passer de la base $(y_a^*)$ à une base orthonormée la multiplie au moins par $\lambda_{\min}(G_w^{-1})^d=\|G_w\|^{-d}$. Donc $B_v=\prod_\rho(\operatorname{tr}G_{v,\rho})^{|\nu_\rho|}$ convient, puisque $\|G\|\le\operatorname{tr}G=\sum_ah(y_a,y_a)$.

*(e) Moyenne.* Par concavité du logarithme, $\operatorname{moy}_w\log\operatorname{tr}G_w\le\log\big(\frac1{2f}\sum_a\operatorname{Tr}h(y_a,y_a)\big)\le\log\big(k^3(2v)^2\big)$ (`shortAt_mean_log`).

*(f) Torsion par le déterminant.* $W_{\lambda}(Q)=W_\nu(Q)\otimes(\det Q)^{\otimes\lambda_k}$, et tordre par un module de rang 1 décale toutes les pentes de son degré. Par (M2), $k\,\mu(Q)=-\log T_u$ : le décalage est $-\lambda_{\rho,k}\log T_u$. (Dans l'export, cette torsion est portée par l'idéal $I$ et un facteur $D_v$ ; `QFrameDeg` calcule le degré de $Q$ dans le repère.)

Le lemme C, appliqué au produit tensoriel sur $\rho$, donne pour le bloc de la classe $c'$ la borne $\sum_\rho\big(|\nu_\rho|\log k+\log c_{\nu_\rho}+|\nu_\rho|\log(k^3(2v)^2)\big)-\sum_\rho\lambda_{\rho,k}\log T_u$, et $k\cdot k^3(2v)^2=4k^4v^2$. Enfin $M_u$ est la somme orthogonale des blocs, et la pente maximale d'une somme orthogonale est le maximum de celles des termes. $\square$

On retrouve la borne de l'export avec ses constantes, ce qui confirme la lecture ; mais les étapes (a), (b), (d) et (f) sont démontrées ici dans le modèle (M1), (M2), et je n'ai pas lu la construction du plongement dans l'export (`classMapT_of`), seulement son énoncé (`ClassMapT`), qui a cette forme : injectivité, coefficients dans $I$, distorsion $\prod_\rho(\sum_ah(y_a,y_a))^{|\nu_\rho|}D_v$.

> **Corollaire (ligne A7, majoration).** $\mu_{\max}(M_u)\le C\,n_T\,x\,b\,\log(kv)+C\,f\,(b'+S_c)\big(k\log(kv)+\log T_u\big)+C\,f\,k^2L$.

*Démonstration.* La borne des crochets, $1\le c_\nu\le(\nu_1+k)^{k(k-1)/2}$, est démontrée dans l'export (`hookBound_holds`) ; je la cite. Comme $v\ge2$, $\log(4k^4v^2)\le4\log(kv)$. On somme sur les places avec la grille des poids (`Wts`). À un sommet : $\nu_1\le2xb+2b'$, $|\nu|\le\nu_1+k(S_c+2b')$ et $-\lambda_k<2b'$. Ailleurs les entrées sont dans $[0,C_nS_c]$ : $|\nu|\le kC_nS_c$ et $-\lambda_k\le0$. Avec $\log(\nu_1+k)\le CL$, on obtient les trois termes. $\square$

C'est `Conclusion6`, que l'export déduit de même (`slopeMaxOpen_of_hook`, `classMap_estimate_of_partial`). Je n'ai pas vérifié que le nombre de places-sommets est bien $n_T$ à une constante près : l'export compte l'ensemble `TT` de l'hôte.

**Ce qui reste admis pour A7.** (M1) et (M2) ; la borne de $\mu_{\rm std}$ ; pour la majoration, le théorème de transférence et la borne des crochets, démontrés tous deux dans l'export. Dans l'export, `slopesMF_of_count` déduit A7 de A6, de deux conclusions de famille (`ConclusionF5`, `ConclusionF6`) et de données de taille. Pour la minoration (`ConclusionF5`) je n'ai lu que l'énoncé ; la chaîne de la majoration est relevée dans le carnet (E110). Les deux énoncés sont transcrits dans le carnet (E107) : la minoration a pour terme principal $-\sum_{t}\frac{a_t}k\log T_u$, comme la proposition ci-dessus ; la majoration est $\mu_{\max}(M_u)\le C\,n_T\,x\,b\log(kv)+C\,f(b'+S_c)(k\log(kv)+\log T_u)+C\,f\,k^2L$.

## B.14 La correction finie et la variation des hauteurs (D21 ; lignes A5 et H)

La ligne A5 dit que la correction finie $E_u$ vaut $mA\log(g_0g_1)$ à une erreur $O(mB_0)$ près. Dans l'export elle est énoncée relèvement par relèvement (`adm11`) : $\lvert E_{u,j}-A\,g\rvert\le C\,B_0$, avec $E_{u,j}=2\sum_w\ell_we_w\,c_{uj}(w)$ et $g=\log(g_0g_1)$. On suit [Ad], § 16, dont la définition des exposants est celle de l'export terme pour terme.

**Les exposants.** Pour une place $w$ au-dessus d'un premier $p$, l'export pose (`Eval`), et [Ad] écrit (16.1) :

| Premier $p$ sous $w$ | $c_{uj}(w)$ | Export |
|-------------------------|----------------------------|-----------------------------------------------|
| $p=T_u$ | $\epsilon_{uT}\,\mathbf 1_{w\mid\theta_u}$ | `EatT` |
| $p=g_i$ | $v_p(D_\Gamma)-\frac12\Delta_j+\kappa_j+n_{uj}\,\mathbf 1_{w\mid\bar\pi_i}$ | `EatG` : `FTypeG` $=-\frac12$`fockDeg`, `vNN`, et $\kappa_j=c_gf(N_m^2+m^2\eta)$ |
| $p=d$ | $v_p(D_\Gamma)+\epsilon_{dj}$ | `EatD` |
| $p$ inerte ou signal, $p\le X''$ | $v_p(D_\Gamma)+\alpha_{jp}$ | `EatC` si $h_p=0$, `EatI` sinon |
| autres | $v_p(D_\Gamma)$ | — |

Ici $D_\Gamma$ est un dénominateur commun des ordres de stabilisateurs, $n_{uj}$ le *degré de ligne* du mot au relèvement $j$ (la somme des entrées du poids), $\Delta_j$ le *degré de Fock*, $\kappa_j$ une tolérance de niveau, $g_i=\pi_i\bar\pi_i$ et $T_u=\theta_u\bar\theta_u$ dans $K$. Aux premiers inertes, $\alpha_{jp}$ contient le terme de flot et les deux pertes de B.9 : c'est là qu'elles avaient été rangées.

> **Lemme (somme sur les places).** Avec $D^{(u)}_\Gamma=D_\Gamma/T_u^{v_{T_u}(D_\Gamma)}$ :
> $$E_{u,j}-A\,g=\big(n_{uj}-\Delta_j-A+2\kappa_j\big)\,g+\epsilon_{uT}\log T_u+2\log D^{(u)}_\Gamma+2\,\epsilon_{dj}\log d+2\sum_{p}\alpha_{jp}\log p .$$

*Démonstration.* Pour tout $p$, $\sum_{w\mid p}\ell_we_w=\log p$ ; au-dessus de chacun des deux premiers de $K$ sur un $p$ décomposé, la somme vaut $\frac12\log p$. Aux $g_i$ : le terme $-\frac12\Delta_j+\kappa_j$ est porté par toutes les places, d'où $2\cdot(-\frac12\Delta_j+\kappa_j)\log g_i$ ; le terme $n_{uj}$ par la moitié, d'où $2\cdot\frac12n_{uj}\log g_i$. En $T_u$ la moitié retenue donne $\epsilon_{uT}\log T_u$. Le terme de stabilisateur apparaît une fois à chaque premier autre que $T_u$. $\square$

> **Proposition (identité des degrés).** $n_{uj}-\Delta_j-A=\sum_{\rho\in\Phi}w_j(\rho)-\sum_{t\in T}b_t+R$, avec $\lvert R\rvert\le f(2k+1)S_c+f\,x^{C}$.

*Démonstration (les deux formules de degré sont citées de [Ad], (16.6) et suivantes).* Le degré de ligne en une place est $n_{uj}(\rho)=\sum_{i\le k}u_i(\rho)+k\,w_j(\rho)+P_j(\rho)$, avec $P_j(\rho)=(t+1)\sum_{i<j}(w_j-w_i)(\rho)-\frac12N_{j-1}N_j$ : un terme de rangs et les différences de nœuds, chacune $\le\eta$ (*correction de la version 0.35, calcul fait sur `nuRow` ; les versions précédentes écrivaient que $P_j$ ne dépend que des rangs*). Le degré de Fock est $\Delta_j=\sum_\rho\big((k-1)w_j(\rho)+\sum_{i\le k-1}v_i\big)+f\,Q_j$. À un sommet, $\sum_{i\le k}u_i(\rho)=a_t-b_t+{}$des termes dans $(0,S_c)$ ; ailleurs cette somme est au plus $(k+2)S_c$ en valeur absolue. En sommant sur ρ et en soustrayant, les $a_t$ donnent $A$, et $k\,w_j-(k-1)w_j=w_j$. $\square$

L'identité est certifiée sous forme de borne (`DegreeCountBound` ; carnet, E103) : $\lvert\sum_\tau n_{uj}(\tau)-\Delta_j-A\rvert\le2\sum_\tau w_j(\tau)+C\big(f(kS_c+m\,t\,\eta+k\,N_m)+\lvert T\rvert b'/x\big)$, le long de la famille pour $\varepsilon<\frac1{52}$.

La formule du degré de ligne est l'énoncé (W1) de B.12. On retrouve le même mécanisme : $k$ lignes de longueur $w_j$ dans le poids, $k-1$ dans le degré de Fock, et il ne reste qu'un $w_j$ par place.

> **Corollaire (ligne A5).** $\lvert E_{u,j}-A\,g\rvert\le C\,B_0$, avec $B_0=fmb\,x^\varepsilon$.

*Démonstration (tailles citées).* Dans le lemme :

- $\sum_\rho w_j(\rho)\le n(1+x^{-2})b+2fb'$ puisqu'il y a au plus $n$ places épaisses, et $\sum_tb_t\le2nb'$ ; donc $\lvert n_{uj}-\Delta_j-A\rvert\le fb$, et $\kappa_j\le fb$. Avec $g\le18L$ : ce terme est $O(fbL)$.
- $\epsilon_{uT}=2\sum_\rho W_u(\rho)+fN_m+n_T(t_r+1)(m+1)/4=O(fb)$, et $\log T_u\le CmL$ (ligne A6) : ce terme est $O(fb\,mL)=O(B_0)$. **C'est le seul terme qui atteint $B_0$** ; les autres sont plus petits d'un facteur $m$.
- $\log D^{(u)}_\Gamma=O(s^2\log s)$ avec $s=2fN_m$, négligeable devant $b$.
- $\lvert\epsilon_{dj}\rvert\le fb$ et $\log d\le L$.
- $2\sum_p\lvert\alpha_{jp}\rvert\log p=O(fb\,x^{\varepsilon/3})$ : le terme de flot est au plus $\gamma_p$ fois la somme des $(k-1)w_j$ le long d'une orbite, les nœuds y sont au plus $2b'$, et $\sum_{p\le Y_0}\frac{\log p}p\ll x^{\varepsilon/3}$. $\square$

**Pourquoi $A\,g$.** Les formes ont un niveau en $g_0$ et $g_1$ (le relèvement du groupe unipotent supérieur) qui sert à rendre les stabilisateurs triviaux : un élément d'ordre premier $p$ d'un stabilisateur aurait $p=g_0$ et $p-1\le4nk$, impossible si $g_0\ge(kb)^8$ (B.13). Ce niveau a un prix : la normalisation des périodes en $g_i$ fait intervenir le degré de ligne, qui contient $A$. Le même niveau entre dans le rapport des indices $I_\Sigma/I_\Pi$, donc dans $\log T_u$ avec le coefficient $m\,g$ (ligne A6). Les deux se compensent dans le bilan (D6) : c'est la deuxième des compensations exactes.

**La ligne H.** $\lvert(h_u+A\log T_u)-(h_{u'}+A\log T_{u'})\rvert\le C\,(n_Ta_0L_a+mB_0)$. Dans l'export c'est l'énoncé `Compl3`, pour la hauteur explicite `hExpl6`. D'après B.12, $h_u$ est borné par $-A\log T_u$ (la norme de l'accouplement final) plus des termes par relèvement qui ne dépendent du mot que par l'entrelacement des paramètres ; la quantité $h_u+A\log T_u$ ne varie donc que par des erreurs. [Ad] l'énonce sous la forme « $h_u+A\log T_u$ indépendant de $u$ » (théorème 15.2) ; l'export demande seulement une variation bornée. `rbCompl3` le donne le long de la famille sans hypothèse ; $h_u$ y est la somme `SZbP` $+\sum_j$`kernelPlaceMeanBound` $-\sum_j$`L6lo` $-$ moyenne de $\log\kappa$ (carnet, E103). Sa démonstration (32 000 lignes) n'est pas lue.

**Ce qui est démontré ici, et ce qui reste.** Démontré : le lemme de sommation ; l'identité des degrés à partir des deux formules de degré. Lu sur l'export : `Eval` et ses six cas, `adm11`, `Compl3`. Lus sur leurs définitions (version 0.35) : les deux degrés ; la ligne H est un théorème sans hypothèse. Citées sans être refaites : les tailles du corollaire. L'export donne aussi, dans `adm11`, une seconde borne que [Ad] n'isole pas : la somme des $\lvert c_{uj}(w)\rvert$ pondérés, hors des premiers de niveau, est $\le C\,B_0$.

## B.15 La pente de la cible

C'est l'énoncé (C1) admis en B.12. Dans l'export il vient de `Indef.IndefSide.boundsMu`, qui applique à la chaîne un théorème général sur les réseaux hermitiens, `DivisorInequality.boundsMu` (69 000 lignes), sous quatre lemmes généraux eux aussi démontrés. La lecture sépare donc deux choses : une **inégalité des diviseurs**, d'algèbre et de géométrie des nombres, de taille humaine ; et ses **entrées** pour la chaîne, dont l'une est la fabrication.

**Le cadre.** $K$ est un corps de nombres totalement complexe muni d'une conjugaison. On se donne :

- un espace $V_E$ de dimension $D$, avec une métrique hermitienne en chaque place archimédienne ; c'est l'espace de la cible ;
- pour chaque relèvement $j\in J$, un espace $W_j$ de même dimension, métrisé, et un réseau $M_j\subset W_j$ : le *module* du $j$-ième relèvement ;
- un ensemble de *types* avec un type de base $\mu_0$ (pour la chaîne : des caractères d'ordre fini de $E$, triviaux sur $F$ et modérément ramifiés, et le caractère trivial ; `DIV.Tup`, `DIV.mu0`) ; chaque place finie $y$ a un type $\mu_y$, égal à $\mu_0$ hors d'un ensemble fini $\mathrm{Tw}$ de places *tordues*, et $\mu_{\bar y}=\mu_y$ ;
- pour chaque type $t$ : un réseau $Q_t$ dans un espace métrisé, et un isomorphisme $\iota_t$ de cet espace sur $V_E$ ; pour chaque $j$, un réseau $T_{j,t}$ muni d'une forme hermitienne rationnelle $H_{j,t}$, et un isomorphisme $\theta_{j,t}$ sur $W_j$.

La cible est le réseau $R\subset V_E$ **recollé** place par place : $R_y=\iota_{\mu_y}(Q_{\mu_y})_y$ (`glueLat` ; l'existence du recollement est `lattice_gluing`).

**L'hypothèse de factorisation.** En chaque place archimédienne $v$, pour le type de base,
$$\det\nolimits_v(\iota_{\mu_0})=\kappa_v^{\,D}\prod_{j\in J}\det\nolimits_v(\theta_{j,\mu_0}),\tag{F}$$
où $\det_v(\varphi)$ est le rapport des déterminants de Gram de la métrique du but, tirée en arrière par φ, et de la métrique de la source. Pour les autres types on la demande en une place $v_0$, avec $\kappa_{v_0}\rho_t$ au lieu de $\kappa_{v_0}$, $\rho_t$ étant une unité en toute place finie.

> **Lemme (déterminant spectral ; `spectral_determinant_formula`).** Supposons $V_E=\bigoplus_pQ_p$ et $W_j=\bigoplus_pT_{j,p}$ avec $\dim Q_p=\dim T_{j,p}$ pour tous $j$, $p$, et supposons que $\iota$ multiplie la métrique par $s\prod_j\lambda_{j,p}$ sur la part $Q_p$, et $\theta_j$ par $\lambda_{j,p}$ sur la part $T_{j,p}$. Alors $\det(\iota)=s^D\prod_j\det(\theta_j)$.

*Démonstration.* Dans des bases adaptées aux décompositions, $\det(\iota)=\prod_p(s\prod_j\lambda_{j,p})^{\dim Q_p}=s^D\prod_j\prod_p\lambda_{j,p}^{\dim T_{j,p}}=s^D\prod_j\det(\theta_j)$. $\square$

Les *parts* sont les composantes propres de l'algèbre de Hecke. L'hypothèse dit que la norme d'une forme de la cible, sur une part, est le produit sur les $m$ relèvements d'un scalaire par relèvement, fois une constante $\kappa$. C'est la formule du produit scalaire d'un relèvement thêta itéré.

**L'inégalité des diviseurs** (`DivisorInequality.BoundsMu`, transcrite, puis démontrée ci-dessous). Sous (F) et les hypothèses de rationalité (la forme de $Q_{\mu_0}$ est le quotient d'une forme définie positive à coefficients dans le sous-corps réel ; les déterminants de Gram $G_t(y)$ de bases locales de $Q_t$ sont dans $K$), soit $\mathrm{Sy}\supseteq\mathrm{Tw}$ un ensemble fini de places hors duquel toutes les quantités locales ci-dessous sont nulles. Supposons :

- $v_y(G_{\mu_y}(y))\le D\,g_y$ pour $y\in\mathrm{Sy}$, et $\sum_{\mathrm{Sy}}\ell_yg_y\le L_G$ ;
- pour $y\in\mathrm{Tw}$ : $\sum_j\big(\mathrm{idx}_y+\mathrm{idx}_{\bar y}\big)(M_j,\theta_{j,\mu_y}T_{j,\mu_y})\le D\big(\sum_j(2F_{y,j}+\mathrm{err}_{y,j})+\frac2{\ell_y^2}\big)$ ;
- pour $y\in\mathrm{Tw}$ et tout $j$ : $j_y(T_{j,\mu_y};H_{j,\mu_y})\le D\,J_{y,j}+\eta_{y,j}$, où $j_y$ est le défaut d'autodualité défini plus bas (le $\operatorname{disc}_w$ de B.2) ;
- $\sum_{\mathrm{Tw}}\ell_y(\mathrm{err}_{y,j}+J_{y,j})\le E_1(j)$, $\sum_{\mathrm{Tw}}\ell_y\eta_{y,j}/D\le E_2(j)$, $\sum_{\mathrm{Sy}}\ell_y\cdot\frac2{\ell_y^2}\le E_3$.

Alors
$$\mu(R^\vee)\ \le\ \underbrace{\frac1{n_\infty}\sum_v\log\kappa_v}_{c}\ -\ \sum_{j\in J}\mu(M_j)\ +\ 2\sum_j\sum_{y\in\mathrm{Tw}}\ell_yF_{y,j}\ +\ L_G+\sum_j\big(E_1(j)+E_2(j)\big)+E_3 .$$
(L'export écrit $-\mu(M_j)$ comme un log-covolume divisé par $D$, et démontre l'égalité des deux.)

**Les définitions, lues sur l'export.** Tous les espaces ont la même dimension $D$ et sont identifiés à $K^D$ ; $\iota_t$ et $\theta_{j,t}$ sont des matrices inversibles à coefficients dans $K$. On note $\sigma_v$ le plongement en $v$, $a^*$ l'involution de $K$, $\mathrm N a=aa^*$, $\ell_y=\log\mathrm N(y)/[K:\mathbb Q]$ (`lw`) et $v_y$ la valuation en $y$ (`vw`). On a $[K:\mathbb Q]=2n_\infty$, $\ell_{\bar y}=\ell_y$ et $v_y(a^*)=v_{\bar y}(a)$.

- *Indice local* (`idx`, `lidx`). $\mathrm{idx}_y(A,B)=\mathrm{long}_y(A/A\cap B)-\mathrm{long}_y(B/A\cap B)$. Si $A$ et $B$ ont en $y$ des bases de matrices $\alpha$, $\beta$, alors $\mathrm{idx}_y(A,B)=v_y(\det\beta)-v_y(\det\alpha)$.
- *Log-covolume* (`lcv`, `HN.ht`). $c(X,L)=\frac2{[K:\mathbb Q]}\log\big(2^{n_\infty D}\lvert d_K\rvert^{-D/2}\operatorname{covol}(L)\big)$, le covolume étant pris dans $\prod_vK_v^D$ pour les métriques $X$. La seconde conclusion de l'énoncé est $\mu(L)=-c(X,L)/D$.
- *Défaut d'autodualité* (`jw`, `jIdx`). $j_y(T;H)=\mathrm{idx}_y(T,T^\#)$, où $T^\#=\{x:\ t^*Hx\in\mathcal O_K\ \text{pour tout}\ t\in T\}$ (`hdual`). C'est exactement le $\operatorname{disc}_w$ défini en B.2 ; il est positif quand $T\supseteq T^\#$, et vaut l'opposé de la valuation du déterminant de Gram d'une base locale (fait (J)).
- *Base locale* (`IsLocBasis`, `loc`). Une base de $L$ après localisation hors de $y$ **et** de $\bar y$ : elle engendre $L$ aux deux places à la fois.
- *Rationalité.* `IsRatHerm` : la métrique en chaque $v$ est $\sigma_v(H)$. `IsHermAt v0` : seulement en $v_0$. `Gm t y` est l'élément de $K$ dont l'image par $\sigma_{v_0}$ est le déterminant de Gram, pour la métrique de $Q_t$ en $v_0$, de la base locale choisie en $y$.

**Les faits de base, certifiés.** Ils sont dans l'export, espace `DivisionValues`, sous les seules hypothèses de l'énoncé ($K$ totalement complexe, involution quelconque).

- (N) *Covolume par une base* (`LcvBasis`, `covolume_via_basis`). Pour toute base $e$ de $K^D$ sur $K$,
$$c(X,L)=\frac1{n_\infty}\sum_v\log\det\mathrm{Gram}^X_v(e)\;-\;2\sum_y\ell_y\,\mathrm{idx}_y\big(L,\langle e\rangle\big).$$
- (I) *Image et indice* (`ImageLcv`, `IdxLcv`). $c(X',\varphi L)=c(X,L)+\frac1{n_\infty}\sum_v\log\det_v(\varphi)$ ; et $c(X,B)=c(X,A)+2\sum_y\ell_y\,\mathrm{idx}_y(A,B)$.
- (PF) *Formule du produit* (`ProdFormula`). Pour $a\in K^\times$, $\frac1{n_\infty}\sum_v\log\lvert\sigma_v(a)\rvert=\sum_y\ell_y\,v_y(a)$.
- (J) *Défaut d'autodualité et Gram* (`JwGramW`). Si $H$ est hermitienne pour l'involution et inversible, et si $f$ est une base locale de $T$ en $y$, alors $j_y(T;H)=-v_y\big(\det(f^*Hf)\big)$.
- (R) *Réseau à forme rationnelle* (`RatHermLcv`). Si la métrique est $\sigma_v(H)$ en tout $v$, avec $H$ à coefficients dans $K_0$, alors $c(X,T)=-\sum_y\ell_y\,j_y(T;H)$.
- (D) *Dualité* (`DualMu`). $\mu(L^\vee)=c(X,L)/D$.
- *Convention de métrique* (`majAt`, `fcoord`). Le produit en $v$ est $\langle x,y\rangle_v=\overline{(X_v^{-1}x)}\cdot(X_v^{-1}y)$, de matrice $X_v^{-*}X_v^{-1}$.

Ma version 0.26 admettait (N) et supposait que l'involution est la conjugaison dans tous les plongements. Ce n'est plus nécessaire : le seul point qui en dépendait, noté (Q) ci-dessous, est certifié sous forme d'inégalité (version 0.30).

- (Q) *Le réseau de base* (`LemmaRb`, `lemmaRb_of`). $c(X_{Q_{\mu_0}},Q_{\mu_0})\le\sum_y\ell_y\,v_y\big(G_{\mu_0}(y)\big)$. C'est une **inégalité**, avec égalité si l'involution est la conjugaison dans tous les plongements (alors c'est (R) et (J) appliqués à la forme quotient). Sous les hypothèses de l'export, l'involution n'est la conjugaison sur $K$ qu'en $v_0$, et sur le sous-corps $K_0$ en toute place ; la forme $H_m$ est à coefficients dans $K_0$, définie positive partout. L'élément $\det(PH_m^{-1}P^*)\in K$, où $P^*$ est pris pour l'involution, est alors un déterminant croisé entre une place $v$ et sa conjuguée $v^c=v\circ{*}$, et l'inégalité de Cauchy–Schwarz pour les déterminants (`DetCS`) donne $\det_v(X_Q)\det_{v^c}(X_Q)\le\lvert\sigma_v\det(PH_m^{-1}P^*)\rvert^{-2}$ (`Rb.place_ineq`). La formule du produit conclut. *(Carnet, E95.)*

> **Proposition (identité des diviseurs).** Sous les hypothèses de l'énoncé, en notant $t=\mu_y$ dans le terme d'indice $y$, on a l'inégalité $\le$ ci-dessous ; c'est une égalité si (Q) en est une.
> $$c(X_E,R)\le D\cdot\frac1{n_\infty}\sum_v\log\kappa_v+\sum_{j\in J}c(X_{W_j},M_j)+\sum_y\ell_y\,B_y(\mu_y),$$
> $$B_y(t)=v_y\big(G_t(y)\big)+\sum_{j\in J}\Big(\mathrm{idx}_y+\mathrm{idx}_{\bar y}\Big)\big(M_j,\theta_{j,t}T_{j,t}\big)+\sum_{j\in J}j_y\big(T_{j,t};H_{j,t}\big).$$

Quand (Q) est une égalité, celle-ci l'est aussi, sans perte ; en général la seule perte est celle de (Q), et le sens est celui qui sert (l'export énonce l'inégalité : `StepBRW`). Le crochet $B_y(\mu_y)$ est exactement l'expression dont l'énoncé de l'export demande la nullité hors de $\mathrm{Sy}$, puis la majoration place par place.

*Démonstration.* On note $\beta_t(y)$ la matrice de la base locale de $Q_t$ en $y$, $\alpha_{j,t}(y)$ celle d'une base locale de $T_{j,t}$, $m_j(y)$ celle d'une base de $M_j$ en $y$. Une base locale en $y$ l'est aussi en $\bar y$ ; et $\mu_{\bar y}=\mu_y$, de sorte que la réindexation $y\mapsto\bar y$ d'une somme pondérée par $\ell_y$ (`FinsumConj`) ne change pas le type.

*Pas 1 : le type de base, globalement.* Par (I) appliqué à $\iota_{\mu_0}$ et à chaque $\theta_{j,\mu_0}$, et par la factorisation (F) en toute place,
$$c\big(X_E,\iota_{\mu_0}Q_{\mu_0}\big)=c(Q_{\mu_0})+D\cdot\frac1{n_\infty}\sum_v\log\kappa_v+\sum_j\Big[c\big(X_{W_j},\theta_{j,\mu_0}T_{j,\mu_0}\big)-c\big(T_{j,\mu_0}\big)\Big].$$
On majore $c(Q_{\mu_0})$ par (Q), $-c(T_{j,\mu_0})$ par $\sum_y\ell_yj_y$ grâce à (R), et $c(X_{W_j},\theta T)$ par $c(X_{W_j},M_j)+2\sum_y\ell_y\,\mathrm{idx}_y(M_j,\theta T)$ grâce à (I). Après réindexation de la moitié de la dernière somme :
$$c\big(X_E,\iota_{\mu_0}Q_{\mu_0}\big)\le D\cdot\frac1{n_\infty}\sum_v\log\kappa_v+\sum_jc(X_{W_j},M_j)+\sum_y\ell_y\,B_y(\mu_0).\tag{1}$$

*Pas 2 : un élément de $K$ qui ne dépend pas du type.* Soit $s$ la base canonique. En $v_0$ l'involution est la conjugaison (`IsConjAt`), donc $\sigma_{v_0}(\mathrm Na)=\lvert\sigma_{v_0}a\rvert^2$. Soit $\gamma_t\in K$ tel que $G_t(y)=\gamma_t\,\mathrm N(\det\beta_t(y))$ : par définition de `Gm`, $\sigma_{v_0}(\gamma_t)$ est le déterminant de Gram de $s$ pour la métrique de $Q_t$ en $v_0$, et $\gamma_t$ ne dépend pas de $y$. De même $\sigma_{v_0}(\det H_{j,t})$ est celui de $s$ pour $T_{j,t}$ (`IsHermAt`), et $H_{j,t}$ est hermitienne. Posons
$$\Xi_t=\frac{\mathrm N(\det\iota_t)\ \prod_j\det H_{j,t}}{\gamma_t\ \rho_t^{\,D}\ \prod_j\mathrm N(\det\theta_{j,t})}\in K^\times.$$
La factorisation pour le type $t$, en $v_0$, s'écrit $\sigma_{v_0}(\Xi_t)=\kappa_{v_0}^{\,D}\prod_jW_{j,v_0}/E_{v_0}$, où $E_{v_0}$ et $W_{j,v_0}$ sont les déterminants de Gram de $s$ pour $X_E$ et $X_{W_j}$. Le second membre ne dépend pas de $t$, et $\sigma_{v_0}$ est injectif : **$\Xi_t=\Xi_{\mu_0}$ pour tout type**. C'est ici que sert le fait que la factorisation des types tordus n'est demandée qu'en une place : une place suffit à identifier un élément de $K$.

*Pas 3 : comparaison locale de deux types.* Par (J), $j_y(T_{j,t};H_{j,t})=-v_y(\det H_{j,t})-v_y(\det\alpha_{j,t}(y))-v_{\bar y}(\det\alpha_{j,t}(y))$. Par ailleurs $\mathrm{idx}_y(M_j,\theta_{j,t}T_{j,t})=v_y(\det\theta_{j,t})+v_y(\det\alpha_{j,t}(y))-v_y(\det m_j(y))$, et de même en $\bar y$. Les α s'éliminent :
$$B_y(t)=v_y(\gamma_t)+v_y\big(\mathrm N\det\beta_t(y)\big)+\sum_j\Big[v_y(\mathrm N\det\theta_{j,t})-v_y(\det H_{j,t})\Big]-\sum_j\Big[v_y(\det m_j(y))+v_{\bar y}(\det m_j(\bar y))\Big].$$
Par la définition de $\Xi_t$, les deux premiers groupes valent $-v_y(\Xi_t)-D\,v_y(\rho_t)+v_y\big(\mathrm N\det(\iota_t\beta_t(y))\big)$. Le dernier groupe ne dépend pas du type. Comme $\Xi_t=\Xi_{\mu_0}$, $\rho_{\mu_0}=1$ et $v_y(\rho_{\mu_y})=0$, on obtient pour $t=\mu_y$ :
$$B_y(\mu_y)-B_y(\mu_0)=v_y\big(\mathrm N\det(\iota_t\beta_t(y))\big)-v_y\big(\mathrm N\det(\iota_{\mu_0}\beta_{\mu_0}(y))\big)=\big(\mathrm{idx}_y+\mathrm{idx}_{\bar y}\big)\big(\iota_{\mu_0}Q_{\mu_0},\ \iota_tQ_t\big).\tag{2}$$

*Pas 4 : le recollement.* En chaque place, $R$ coïncide avec $\iota_{\mu_y}Q_{\mu_y}$. Par (I) puis réindexation,
$$c(X_E,R)-c\big(X_E,\iota_{\mu_0}Q_{\mu_0}\big)=2\sum_y\ell_y\,\mathrm{idx}_y\big(\iota_{\mu_0}Q_{\mu_0},\iota_{\mu_y}Q_{\mu_y}\big)=\sum_y\ell_y\big[B_y(\mu_y)-B_y(\mu_0)\big]$$
par (2). On ajoute (1). $\square$

*Démonstration de l'inégalité.* Par (D), $\mu(R^\vee)=c(X_E,R)/D$. On divise l'identité par $D$ et l'on majore $B_y(\mu_y)$ : il est nul hors de $\mathrm{Sy}$ ; sur $\mathrm{Sy}\smallsetminus\mathrm{Tw}$ il se réduit à $v_y(G)\le D\,g_y$ ; sur $\mathrm{Tw}$ il est au plus $D\,g_y+D\big(\sum_j(2F_{y,j}+\mathrm{err}_{y,j})+\frac2{\ell_y^2}\big)+\sum_j(D\,J_{y,j}+\eta_{y,j})$. Les quatre hypothèses de sommation donnent $L_G$, $2\sum_j\sum_{\mathrm{Tw}}\ell_yF_{y,j}$, $\sum_j(E_1(j)+E_2(j))$ et $E_3$. $\square$

**Ce que dit l'identité.** (À la perte de (Q) près.) Le log-covolume de la cible est la somme de ceux des $m$ modules, plus la constante $D\,c$, plus un terme purement local. Ce terme local a trois parts par place : la valuation du déterminant de Gram du réseau de base $Q$ ; l'écart, des deux côtés de la conjugaison, entre le module $M_j$ et l'image $\theta_j(T_j)$ ; et le défaut d'autodualité de $T_j$. Aux places non tordues, l'énoncé demande qu'il soit nul : la factorisation y est exacte. Aux places tordues, il se majore. La **suradditivité** des pentes annoncée plus haut est donc une additivité exacte, corrigée d'un diviseur à support dans $\mathrm{Sy}$ ; c'est ce qui justifie le nom de l'énoncé.

**Comparaison avec le théorème 7.14 de V. Liu.** Les ingrédients sont les siens : changement de métrique (pas 1), élément global dont on prend la valuation en chaque place à travers la torsion de cette place (pas 2 et 3), formule du produit (dans les faits (N) et (R)). La différence est que notre énoncé garde les modules $M_j$ et paie leur écart à $\theta_j(T_j)$ place par place, là où il regroupe ce coût dans la hauteur de $Z_j(1)/Z_j(\xi_\iota^j)$.

**D'où vient chaque terme de (C1).**

| Terme | Origine | Suite |
|---------------|----------------------------------|----------------------------------------------------|
| $c=$ moyenne des $\log\kappa_v$ | la constante de la formule du produit scalaire | retranchée de $h_u$ (B.12) : elle disparaît du bilan |
| $-\sum_j\mu(M_j)$ | covolumes des modules des relèvements | bornés par $l_3(j)$, puis par des périodes CM (C2 de B.12) : **c'est la fabrication** |
| $2\sum\ell_yF_{y,j}=\mathcal L$ | indice des modules aux places tordues | $F$ est la correction locale, le terme de flot de B.9 |
| $L_G$ | discriminant du réseau de base $Q$ | terme géométrique |
| $E_1$ | $\mathrm{err}$ et $J$ aux places tordues | erreur |
| $E_2$ | défaut de congruence $\eta$ | B.2 : $\mathrm{disc}=\mathrm{len}(\Pi/\Pi^\circ)+\dots$ ; puis Ш (C35, C36) |
| $E_3$, $\frac2{\ell^2}$ | terme résiduel par place | le $2/l^2$ de la borne du défaut aux premiers de niveau (E28) |

**Sur $\mathcal L$.** L'export lie les deux usages (`FTie` : le $F_0$ du côté cible est le $F$ du côté source). La même quantité sert donc deux fois, avec des signes opposés : à la source, elle agrandit $N_u$ (ligne A2, B.7) parce que les jets sur les orbites sans sommet ont cette valuation (B.9) ; à la cible, elle est l'indice que l'on tolère aux modules en ces places. Dans le bilan, A2 la porte avec le signe $+$ et A4 avec le signe $-$ : elle disparaît. C'est pourquoi le théorème de flot, qui la minore, n'a besoin d'être ni fin ni explicite : seule compte l'égalité des deux usages.

**Les entrées pour la chaîne.** `boundsMu` les prend dans une structure (`IndefSide`), dont les champs sont :

- (F) et la décomposition en parts (`RowLatticeBoundForBasis`, d'où `detId` par le lemme) ;
- les covolumes $-\mu(M_j)\le l_3(j)$ (`L3`), de valeur explicite (B.12, (C2)). La chaîne exacte (carnet, E93 et E94) : quinze énoncés publiés ⟹ `CovolumeBoundOfX` (`topCovolSlim2_use_alt_alt`) ⟹ la ligne `CovolumeBoundThirdPlaceSeries` sur les fibrés (`linked_bundles_l3_of_open_alt`) ⟹ la ligne `rRows` de `allRows_of_open0_alt` ⟹ le champ `rRows` de `HypsAlt` ;
- la borne des indices aux places tordues (`ON`). Lue sur l'export : c'est mot pour mot la deuxième hypothèse de l'inégalité, avec $F_{y,j}=e_y\,F_0(y,j)$ et $\mathrm{err}_{y,j}=e_y\,\mathrm{err}_0(y,j)$, où $e_y$ est l'indice de ramification (`ramw`), plus $\mathrm{err}_0\ge0$ et la sommation qui donne $E_1$ ;
- la nullité hors des places tordues (`Untwisted`) : $A_w(j)=0$ et $F_0(w,j)=0$ pour $w\notin\mathrm{Tw}$ ;

et, comme hypothèses de l'énoncé, les bornes sur $G$ et sur $\mathrm{disc}_y(T_j;H_j)$, fournies par le registre de division (B.12) et par `DefFam.jw_le` (B.2).

**Ce qui est démontré ici, et ce qui reste.** Démontrés : le lemme du déterminant spectral ; l'inégalité des diviseurs, à partir de huit faits de base certifiés, (Q) compris. Transcrits de l'export : son énoncé, les définitions de ses termes, les faits de base. Admis :

- la preuve des covolumes des modules (C33), qui est la fabrication ; l'énoncé est transcrit ;
- les indices aux places tordues (`ON`), dont l'énoncé est transcrit et le producteur identifié : `SurjectiveOntoX`, tiré du seul record des énoncés publiés (carnet, E99). Le dictionnaire est déplié pour les réseaux du défaut (carnet, E95) : $T_{j,t}$ est l'image, par la projection sur le sous-espace $Z$, du réseau de niveau des formes automorphes algébriques à valeurs dans le réseau `Nab` ; `cutZ` est sa trace sur $Z$ ; le défaut est la longueur locale de leur quotient. Restent $Q_t$, $M_j$ et les parts, non dépliés (▢ 27) ;
- la borne du défaut de congruence et de Ш (D23, C35, C36).

*Dictionnaire (version 0.35 ; carnet, E102).* $Q_t$ est l'image, par la projection orthogonale sur $Z$, du réseau de niveau de la partie bonne (`matLat Pq Mt`), avec la métrique quotient ; $H_{j,t}$ est la restriction à $Z$ de la forme de cette partie ; les parts sont les images réciproques dans $Z$ des sommes d'espaces propres des opérateurs du bloc ; $M_j$ est le réseau des formes $K_s$-rationnelles du $j$-ième espace, entières en tout point, de type et de niveau prescrits (`FormsL.Mcoord`).

**Pendant dans la preuve raccourcie.** L'inégalité des diviseurs a pour analogue le théorème 7.14 de V. Liu (*The Rhythm of Primes*), démontré en dix lignes par les trois mêmes pas, et la fabrication a pour analogue son théorème 36.4 (coût d'un relèvement). La mise en regard, terme par terme, est dans `correspondance-deux-preuves.md`, § 8. Elle donne un modèle pour la rédaction que la liste ci-dessus réclame ; elle ne la remplace pas, les deux énoncés n'ayant pas la même forme.

## B.16 Ce que cette partie établit à ce stade

| Ligne de (B) | Déduction lisible | À partir de |
|----------------|-----------------------------|-------------------------------------------------------|
| A1 | B.4 : partage en quatre classes, bornes triviales, sommes de pertes, perte d'indice. B.5 : inégalité par premier servi à partir de deux comparaisons par orbite | B.6 : comparaison β, par le lemme du coude, et passage à `kinkHH` sous la condition `off_top`. B.4 : décompte final refait (0.42), hypothèses de rareté établies (0.42 à 0.44). Restent admis, certifiés : la clause de moyenne du théorème I (C23) et les inégalités numériques de `NumMean` ; la borne du premier genre (`FirstKindBucket`) ; la densité des sommets et deux inégalités entre réels (`NumStar`) ; trois inégalités de taille (B.5) |
| A2, part de l'indice | B.1, complète | inclusions filtrées (I1), (I2), certifiées (`Conclusion1`, clauses 1 et 2) |
| A3 | B.3, complète, avec un reste plus fin que celui de Lean | théorème S, identité de Bessel, intégralité et hauteur de $B_u$ |
| A4, part des congruences | B.2, complète pour le mécanisme | borne du défaut (C35), borne de Ш (C36) ; objets de Lean non dépliés |
| A2, pente | B.7, complète : identité de déterminants et comptabilité | six énoncés par mot (N1) à (N6), lus à leur source (E101) |
| A4, intégralité $B_u(N_u)\subseteq C$ | B.8 : route en cinq étages lue sur l'export ; composition (D11) démontrée | un relèvement (L) et transport (T). Pour (L) : bornes sur les jets démontrées en B.9 sous (H), certifiée ; théorème de flot démontré dans le cas utilisé, et raccordé au noyau de la chaîne (B.9, 0.44 et 0.45) ; passage des jets aux réseaux démontré en B.11, à un théorème classique près (0.45). (T) est démontré en B.10 à partir d'un comptage ; la forme (M) du noyau est rédigée d'après [Ad1] (0.42). Corrections $F$ et $E$, compensation de l'accouplement final, bornes basses : B.8 (0.42, 0.44). Restent admis, certifiés : (H) ; le développement du noyau en coordonnées de lettres ; le théorème de la base standard ; le théorème de flot avec sommets ; le dictionnaire de l'étage 2 ; la comparaison du local au global (`CmpLite`) |
| A4, pente de la cible et hauteurs | B.12 : compensation des termes $k\,w_{j\rho}\log\Omega$ démontrée. B.15 : inégalité des diviseurs démontrée à partir de faits de base certifiés, sans point admis | preuve des covolumes des modules (fabrication ; énoncé transcrit) ; indices aux places tordues ; bornes de hauteur ; bornes des erreurs de poids de (W1), (W2) |
| A6 | B.13 : terme principal de $\log X_u$, choix de $T_u$ | formule de masse (certifiée) ; premier dans un intervalle court, démontré dans l'export sans hypothèse (`EX.LevelPrime`, 0.37) ; stabilisateurs triviaux ; deux estimations citées |
| A7 | B.13 : minoration de $\mu(M_u)$ démontrée ; majoration de $\mu_{\max}(M_u)$ démontrée (0.39) | description de $M_u$, (M1) et (M2) ; borne de $\mu_{\rm std}$ ; pour la majoration, théorème de transférence et borne des crochets, certifiés |
| A5 | B.14 : sommation sur les places, identité des degrés | tailles, citées de [Ad] ; les deux degrés sont lus sur l'export et leur identité est certifiée (E103) |
| H | énoncé situé (`Compl3`, `hExpl6`) | démonstration non suivie |


## 5. Trous

| N° | Trou | Nature | Pour le combler |
|------|---------------------------------------------|-----------------|--------------------------------|
| ▢ 1 | *comblé (0.32)* : dictionnaire des réseaux, niveaux et mots (§ 1, E98) | — | — |
| ▢ 2 | *comblé (0.2)* : C15 transcrit | — | — |
| ▢ 3 | *comblé (0.28)* : (F) écrit avec ses quantificateurs ; décharge de `VWin` et de `TopG` suivie jusqu'à `allChi` (A.2, E89) | — | — |
| ▢ 4 | *comblé (0.15)* : le gain est `kvalGe_gainA`, énoncé de [Ad] ; `ThmAGauss` est le théorème de flot (B.9) | — | — |
| ▢ 5 | *comblé (0.32)* : `ArchimedeanSignatureMatching` lu en entier (§ 3, E98) | — | — |
| ▢ 6 | *comblé (0.30)* : `Tl`, `cutZ`, `etaW`, `jw` dépliés ; la forme `HT` est une donnée du record (B.15, E95) | — | — |
| ▢ 7 | *comblé (0.30)* : C33 transcrit avec sa valeur explicite et son chemin jusqu'à `HypsAlt` (B.12, B.15, E94) | — | — |
| ▢ 8 | *comblé (0.3)* : D5c rédigée | — | — |
| ▢ 9 | *comblé (0.33)* : comptabilité (B.12), inégalité des diviseurs sans point admis (B.15), indices aux places tordues rattachés à `SurjectiveOntoX` (E99). La preuve des covolumes (C33) est la fabrication, hors du périmètre | — | — |
| ▢ 10 | *comblé (0.15)* : D9, D12, D15 réglés (B.1, B.3, B.9) | — | — |
| ▢ 11 | *comblé (0.35)* : les six hypothèses de `servH_row` viennent de la seule réciprocité d'Artin ; producteur de `MatReal_at` identifié ; `boundsMu` en B.15 (E102) | — | — |
| ▢ 12 | *comblé (0.40)* : le manuscrit long que [Ad] citait est public ([Ad1]) et les cinq renvois y sont lus. Lemme 16.10 (iii) : `EX.rank_basic_bounds`. Énoncé (C9) : `T3.ShortNorm`, démontré. Proposition 5.20 : `topsChoiceH` avec `EX.BadOK`. Lemmes 13.12 et 13.19 : `Lnk.ramShare_at_of`, `Lnk.matRealF_of`. Propositions 17.32 à 17.35 : par leur mécanisme (`GroupAlgebraIntegrality`) ; l'inégalité d'élagage et le lemme 17.33 ne sont pas des énoncés de l'export (E111) | — | — |
| ▢ 13 | *comblé (0.41)* : 17.2 appariée (`TP.adm3`, `GroupAlgebraIntegrality`, `GZeroLogBound` ; E111). 17.5 comparée clause par clause (E112) : huit clauses ont un correspondant (`At.G1`, `GalS.G2a`, `At.G4`, `HubX.DepthZeroG`, `ResidualCharpolyIndependent`, `N.ResidualIrreducibleRankR`, `N.IsHeckeGalois`, et `ResidualTameEigenvalueCondition` sous forme résiduelle) ; trois (inertie exceptionnelle, chaînes, pureté et places-tests) ne servent qu'à un argument de [Ad] que l'export ne suit pas, et n'y ont pas de correspondant trouvé | — | — |
| ▢ 14 | *comblé (0.32)* : `NumTie` lu ; le défaut du registre est celui des réseaux aux places tordues, et $\sum_y\ell_y\,\texttt{etaJW}\le\texttt{etaSum}$ est certifié (E98) | — | — |
| ▢ 15 | *comblé (0.3)* : D8a démontrée, constantes comprises | — | — |
| ▢ 16 | *comblé (0.3)* : $S_t$ identifiée à `ASK` terme pour terme (D5a) | — | — |
| ▢ 17 | *comblé (0.28)* : (B) conforme champ par champ après correction de A3 et A3′ ; le caractère réel distingué n'est jamais instancié (A.2, A.7, E90) | — | — |
| ▢ 18 | B.1, *comblé (0.42)* : (I1) démontrée à partir des six propriétés de `RestWalk`, par une marche sur les orbites ; (I2) immédiate (E113). *(0.43)* La démonstration de l'export est la même marche, état pour état (E118). `RestWalk` est certifié (E104) | déduction | `walk_clause`, `RestWalk`, `G0.WalkSharp` ; [Ad1], § 12 |
| ▢ 19 | B.4 à B.6, *comblé (0.44)* : décompte $3C+13$ refait, décalage identifié ($\phi_j=w_j$), perte d'indice démontrée (0.42, E114) ; existence du vecteur de poids démontrée par moyenne, à partir de la clause de moyenne du théorème I (0.43, E120) ; choix des colonnes déduit de la proposition 5.20 de [Ad1], dont la démonstration est vérifiée (0.44, E121). Admis : la clause de moyenne (C23) ; la preuve de `topsChoiceH` dans l'export n'est pas lue | déduction | `ChosenBadp`, `topsChoiceH` ; `NumMean` (conditions numériques, non refaites) |
| ▢ 20 | *comblé (0.34)* : les six hypothèses de `placesF_min'` sont lues ; valeurs explicites de B.7 confirmées (E101) | — | — |
| ▢ 21 | B.8, *comblé (0.44)* : passage de (V) à l'inclusion entière fait (0.35, E104) ; formules de $F$ et $E$, compensation de $v_{D\Gamma}$ et comparaison local-global rédigées (0.42, E115) ; l'exposant sur l'instance est la clause de bornes basses de la composition, aux seules places inertes d'ordre pair, et son arithmétique est refaite (0.44, E122). La borne de flot qu'elle consomme relève de ▢ 22 | déduction | `TupleLatticeValuation`, `GIdx` ; `sysTw_sites`, `low_term_le_second_real_place_bounds` |
| ▢ 22 | B.9 et B.11, *comblé (0.45)* : (H), $g_A$, $g_B$, lemme 10.2 certifiés sous les formes de [Ad] (0.15) ; (9.5) rédigée (0.42, E117) ; théorème de flot démontré pour une orbite sans sommet de longueur paire, transfert aux positions paires rédigé d'après [Ad1] (0.44, E123) ; pont vers le noyau de la chaîne refait, constantes comprises (0.45, E124) ; transfert aux positions impaires démontré d'après l'export (0.45, E125) ; dualité démontrée, `inLatC` déplié (0.45, E126). Cités, certifiés : le théorème de la base standard ; le développement du noyau en coordonnées de lettres ; le changement de cadre aux positions impaires ; le théorème de flot avec sommets | déduction | `kval_orbit`, `Cor2`, `Shape`, `CLarge` ; `odd_block`, `polDel_hv`, `XMid` ; `DualBases`, `dual_weyl_inclusion`, `standardMonomialSpanDomain` ; [Ad1], 11.34 à 11.40 |
| ▢ 23 | B.10, *comblé (0.42)* : (M) appariée à `adm5` et à [Ad1] 11.28, caractère de pas rédigé ; passage aux classes et estimation des coefficients démontrés (E116). *(0.43)* La linéarité du noyau en l'indicatrice ([Ad1], 11.20) est vérifiée, et certifiée dans l'export (`modelXi`, `movesCompose` ; E119) | énoncé, déduction | `FGS.adm5`, `FGS.adm6`, `KernelCommutationUpToUnits`, `GL3Theta.modelXi` ; [Ad1], 11.19 à 11.33 |
| ▢ 24 | *comblé (0.36)* : `HtNums` lu (E101), (W1), (W2) rattachés (E103), décompte des erreurs de `divIneq` refait à la main (E106). Le rattachement de `HtNums` aux trois erreurs de hauteur n'est pas fait | — | — |
| ▢ 25 | *comblé (0.39)* : premier auxiliaire produit sans hypothèse ; variation du produit de différences ; indices ; taille de $X_u$ ; majoration de $\mu_{\max}(M_u)$ par un repère court du dual et un plongement dans les monômes (E107 à E110). La construction du plongement dans l'export n'est pas lue | — | — |
| ▢ 26 | *comblé (0.35)* : les deux degrés lus sur leurs définitions, formule du degré de ligne corrigée ; identité des degrés et ligne H certifiées (`DegreeCountBound`, `rbCompl3`) (E103) | — | — |
| ▢ 27 | *comblé (0.35)* : $Q_t$, $T_{j,t}$, $H_{j,t}$, $M_j$ et les parts dépliés sur leurs définitions (E95, E102). L'instanciation du cadre `CSD` pour la chaîne n'est pas suivie | — | — |

## 6. Comparaison avec la reconstruction d'Adriazola

| | Preuve formelle (route suivie ici) | [Ad] |
|----------------|-------------------------------------|-----------------------------------------------|
| Portée | tous les caractères de Dirichlet | ζ |
| Décalages | un hôte par décalage $u_0\in H$ ; on moyenne | un seul décalage ; $T$ tiré au hasard, translatés équirépartis |
| Fenêtre | majoration en tout point | maillage de pas $x^{3/4}$, puis convexité de $G(y)+y\log y$ |
| Nœuds | entiers séparés d'au moins $(t+3)/2$ | progression arithmétique de raison $h_0$ |
| Poids | $\lvert a_t/b-x\rvert\le1$ | $\lvert a_t/b-x\rvert\le1/x$ |
| Reste de la pente moyenne | $4U\log(1+H/U)+\log\lvert\mathcal W\rvert$ | $4\min\{U,H\}$ |
| Borne d'indice | $d_M(\tau+\mathrm{io})$ | $d_u\tau+d_MJ$ |
| Ш | somme sur tous les premiers ; table par classes hors de $g_0,g_1$ | $g_0,g_1$ seulement ; reste $R_j^{\rm tw}$ admis |
| Représentations galoisiennes aux premiers $l\ne g_0,g_1$ | quatre conditions (G1 à G4), déduites de l'existence avec compatibilité local-global ; défaut borné par congruences, longueurs de Fitting et de Selmer | hypothèse 17.5 ; analyse des chaînes de caractères, pureté |
| Formule de masse | démontrée, sans condition en 2 | admise, doute sur le premier 2 |
| Condition sur le noyau, (H) | démontrée (`ea_RestSU`, `RestGc`) | déduite de son hypothèse 8.3 et d'un renvoi (9.5) |
| Gain tronqué | même énoncé ($g_A$, $g_B$), démontré | théorème 9.1, démontré sous (H) |
| Gain des colonnes hautes | théorème de flot (`ThmAGauss`, `Loc.Cor2`), qui donne $\mathcal L$ | abandonné dans 9.1 ; corrections locales $f(w)$ posées, terme d'orbite « not yet stated » |
| Des jets aux réseaux | démontré pour toute série, sur le réseau de Weyl | hypothèses 10.1 et 11.3 ; contre-exemple sur le réseau des mineurs |
| Profondeur $\tau_p$ à la source | calculée ; son terme principal est compensé (B.6) | paramètre libre |
| Corrections finies $E$ | `Eval`, six cas | (16.1), mêmes cas |

Les deux économies de [Ad] (un seul décalage, le maillage) sont des simplifications possibles de la route suivie ; elles ne sont pas certifiées. Les deux bornes plus fines qu'il énonce (pente moyenne, indice) ne sont pas certifiées sous cette forme, mais elles sont démontrées en partie B à partir d'énoncés certifiés (B.1, B.3).

À l'inverse, sur les §§ 9 à 12 et 15 à 16 de [Ad], la lecture de l'export a montré que ses énoncés sont ceux de la preuve formelle, souvent terme pour terme, et que plusieurs de ses hypothèses y sont des théorèmes : (H), le passage des jets aux réseaux, la formule de masse.

## 7. Références

*Travaux parallèles : voir `biblio-grh.md`, § 10, pour la mise en regard avec les reconstructions parues entre le 21 et le 29 novembre 2026 (Rubinstein, Pei, Jaswal, Slijepčević, B. Liu, V. Liu, Y. Li, Brox, Epstein, version condensée d'Adriazola). Plusieurs constats de ce document y figurent déjà : la chaîne nulle sur la branche des gains et le rôle de `adm2` (Pei, Jaswal), le programme de flot (Rubinstein), la lecture des covolumes comme périodes CM (Pei).*

- [A] L. Alpöge, note d'annonce, 20/11/2026.
- [Su] A. Sutherland, export de la preuve (`solution.ndjson.zst`).
- [Ad] J. Adriazola, *On Alpöge's Proof of the Riemann Hypothesis*, 27/11/2026.
- [Ad1] J. Adriazola, *The Alpöge Proof of the Riemann Hypothesis*, manuscrit long, dossier `manuscript/` du dépôt de [Ad], état du 20/12/2026. C'est le « [1] » des renvois de [Ad].
- Synthèse, version 5.26 ; article, version 1.6.2 ; carnet `raccords.md`, E1 à E33 et E89 à E126 ; `travail/fenetres/` (séances 1 à 3, `preuve-conditionnelle.md`).

## Journal

- **0.46** (22/12/2026) : remise à niveau des tableaux d'état : état général (§ 0), marques de C20, C32 et C40 et notes des trous 6 et 7 (§ 3), déductions D10, D13, D20 et note du trou 9 (§ 4), bilan de B.8, lignes A1, A4, A6 et A7 de B.16, renvois du § 7. Aucun contenu nouveau.
- **0.45** (22/12/2026) : B.9, pont vers le noyau de la chaîne (E124) ; B.11, transfert aux positions impaires (E125), dualité et réseau du but (E126) ; trou 22 comblé.
- **0.44** (22/12/2026) : B.4, choix des colonnes d'après [Ad1] 5.20, trou 19 comblé (E121) ; B.8, bornes basses aux places inertes d'ordre pair, trou 21 comblé (E122) ; B.9, théorème de flot sans sommet par dualité ; B.11, transfert aux positions paires ; trou 22 réduit (E123).
- **0.43** (22/12/2026) : B.1, comparaison avec la marche de l'export (E118) ; B.10, linéarité en l'indicatrice vérifiée et retrouvée dans l'export (E119) ; B.4, vecteur de poids par moyenne, trou 19 réduit (E120).

- **0.42** (22/12/2026) : B.1, marche sur les orbites, trou 18 comblé (E113) ; B.4 à B.6, décompte, décalage, raretés (E114) ; B.8, corrections $F$ et $E$ (E115) ; B.10, (M), classes, coefficients, trou 23 comblé (E116) ; B.9, relation (9.5) (E117).

- **0.41** (22/12/2026) : § 5, trou 13 comblé ; § 6, ligne sur les représentations galoisiennes (E112).

- **0.40** (22/12/2026) : § 5, trou 12 comblé et trou 13 réduit par la lecture du manuscrit long d'Adriazola ([Ad1]) ; référence ajoutée au § 7 (E111).

- **0.39** (22/12/2026) : B.13, majoration de $\mu_{\max}(M_u)$ rédigée (lemmes C et D, proposition, corollaire A7) ; D18 passe à ● ; trou 25 comblé (E110).

- **0.38** (22/12/2026) : B.13, proposition sur la taille de $X_u$ corrigée (minoration fine, majoration grossière) et redémontrée par deux lemmes ; $D^*$ défini par le volume et le degré de la cible, reliés à la masse et à la dimension par trois énoncés certifiés ; D17 passe à ● ; trou 25 réduit (E109).

- **0.37** (22/12/2026) : producteur du premier auxiliaire localisé (`EX.LevelPrime`, `T3.shortNorm`), correction sur « type Linnik » ; lemme de variation du produit de différences démontré ; formule certifiée des indices ; trou 25 réduit, candidat pour (C9) du trou 12 (E108).

- **0.36** (22/12/2026) : `nRest` identifié et raccordé, correction d'étiquette, `Hypotheses₂` sur le chemin (E105) ; décompte des erreurs de `divIneq` refait, trou 24 comblé (E106) ; ligne A6 et premier auxiliaire à leur source, bornes de pente de $M_u$ transcrites, trou 25 réduit (E107).

- **0.35** (22/12/2026) : dictionnaire de la pente de la cible ($Q_t$, $M_j$, parts), instances de `servH_row` et `MatReal_at`, trous 11 et 27 comblés (E102) ; (W1), (W2) vrais par définition, formule du degré de ligne corrigée, identité des degrés et ligne H certifiées, trou 26 comblé, trou 24 réduit (E103) ; chaîne de (I1) et passage de (V) à l'inclusion entière, trous 18 et 21 réduits (E104).

- **0.34** (21/12/2026) : recouvrement des cas de la borne de Ш certifié (`HV.cases`, E100) ; les six hypothèses de la pente de la source lues, trou 20 comblé ; `HtNums` lu, trou 24 réduit (E101).

- **0.33** (21/12/2026) : assemblage de `rRows` (carnet, E99) : neuf bornes par point et `DefiniteSideCondition` ; `FUN` est la majoration de $\mu_{\max}(R)$ ; `ON` transcrit et rattaché à `SurjectiveOntoX`. Trou 9 comblé.

- **0.32** (21/12/2026) : trous 1, 5 et 14 comblés (carnet, E98) : dictionnaire des réseaux, niveaux et mots ; `ArchimedeanSignatureMatching` lu en entier ; raccord `NumTie` entre le défaut du registre et celui des réseaux.

- **0.31** (21/12/2026) : `shaLen` déplié (C36) ; architecture de `VWin` (trois parts, six comptes, entrées) et contenu des douze énoncés ouverts de `OpenParameterStatements` (carnet, E96 et E97) ; A.2 complété. Aucun trou fermé.

- **0.30** (21/12/2026) : inventaire du record `HypsAlt` (carnet, E93). C33 transcrit : valeur explicite de la borne de covolume, chemin jusqu'au sommet (E94) ; (C2) de B.12 est une égalité par définition. **Correction de B.15** : le point (Q) n'est pas une égalité sous les hypothèses de l'export, c'est une inégalité certifiée (`LemmaRb`, Cauchy–Schwarz pour les déterminants) ; l'« identité des diviseurs » est donc une inégalité, dans le sens utile, et sa démonstration n'a plus de point admis (E95). Réseaux du défaut dépliés. Trous 6 et 7 comblés, 9 réduit.

- **0.29** (21/12/2026) : énoncé C2 lu en entier (carnet, E91) ; définitions autour de (F) dépliées (E92). **Correction de A.1** : les gardés ne sont pas triviaux sur $(\mathbb Z/2)^2$ quand $\chi_j$ est impair ; ils valent 1 en $(1,0,0)$, seule propriété utilisée par D5. Les parasites sont identifiés aux tordus par $\chi_{-q}$, $\chi_{-d}$, $\chi_{-q}\chi_{-d}$. A.7 : les trois réserves sont levées. Déductions inchangées.

- **0.28** (21/12/2026) : trous 3 et 17 comblés sur l'export (carnet, E89 et E90). A.2 : (F) écrit avec ses quantificateurs exacts, quatrième constante $C_L$, origine de (F) et décharge de `VWin` et de `TopG`. **Correction de (B)** : la ligne A3 n'est fournie qu'en un point $Z_0$ (champ `HH`), et l'exposant de A3′ est celui du record, $c'\le c_{HH}$ ; D6 passe par la monotonie en $Z$. $I\ge0$ retiré de (B) : absent du record, inutile à la déduction. A.7 : deux réserves levées, une réduite. Le théorème et les autres déductions sont inchangés.

- **0.27** (29/11/2026) : B.15, démonstration reprise après vérification sur l'export. Les faits de base sont certifiés (`LcvBasis`, `ImageLcv`, `IdxLcv`, `ProdFormula`, `JwGramW`, `RatHermLcv`, `DualMu`) et la convention de métrique est lue (`majAt`, `fcoord`). L'hypothèse (CM) de la version 0.26 est supprimée ; il reste un seul point admis, (Q), sur le réseau de base. Retrait d'une correction erronée de 0.26 : `jw` est bien le $\operatorname{disc}_w$ de B.2, la seule nouveauté est son lien avec le déterminant de Gram.

- **0.26** (29/11/2026) : B.15, l'inégalité des diviseurs est démontrée. Les définitions (`idx`, `lcv`, `jw`, `IsLocBasis`, `Gm`) sont lues sur l'export ; la démonstration passe par une identité exacte du log-covolume de la cible, sous l'hypothèse (CM) et la formule du covolume (N). L'esquisse du mécanisme est remplacée. Correction de vocabulaire : `jw` est le défaut d'autodualité $\mathrm{idx}_y(T,T^\#)$, opposé de la valuation du déterminant de Gram, et non un discriminant.

- **0.25** (29/11/2026) : B.15, un paragraphe de renvoi vers `correspondance-deux-preuves.md` § 8 (théorèmes 7.14 et 36.4 de V. Liu comme analogues de l'inégalité des diviseurs et de la fabrication) ; les types de l'inégalité des diviseurs identifiés sur l'export comme des caractères de torsion. Aucun énoncé modifié.

- **0.24** (29/11/2026) : B.6, `kinkHH` démontré à partir du lemme du coude et de la condition `off_top`.

- **0.23** (29/11/2026) : antériorité de Rubinstein signalée en B.5 ; note autonome `note-A1-orbites-servies.md` extraite de B.4 à B.6.

- **0.22** (29/11/2026) : renvoi aux travaux parallèles (`biblio-grh.md`, § 10) ; antériorité de Rubinstein sur le programme de flot signalée en B.9 ; réserve sur `lpF` levée (`lpF_eq_Fnum`).

- **0.21** (29/11/2026) : B.15, la pente de la cible. `IndefSide.boundsMu` applique un théorème général, l'inégalité des diviseurs (`DivisorInequality.boundsMu`), transcrite avec ses hypothèses. Lemme du déterminant spectral démontré. Origine de chaque terme de la borne ; $\mathcal L$ sert deux fois avec des signes opposés. Les covolumes des modules sont la fabrication. Trou 27 ajouté.

- **0.20** (29/11/2026) : mise à jour du plan. En-tête et § 0 (état) ; § 2 (table des lignes du bilan et de leurs sections, lieu où le gain est réalisé, cinq compensations) ; § 3 (états de C19 à C32, dix énoncés C37 à C46 relevés en partie B) ; § 4 (notes périmées retirées) ; § 5 (trous 4 et 10 comblés, 5, 9, 23 réduits) ; § 6 (six lignes de comparaison ajoutées). Aucun contenu mathématique nouveau.

- **0.19** (29/11/2026) : B.14, lignes A5 et H. Les exposants de la correction finie (`Eval`) coïncident avec (16.1) de [Ad] cas par cas. Lemme de sommation et identité des degrés démontrés ; tailles citées. Ligne H située, non suivie. Trou 26 ajouté.

- **0.18** (29/11/2026) : B.13, lignes A6 et A7. $T_u\approx X_u=(D^*/d^*_u)^{1/(fk)}$ : la source a la dimension de la cible. Terme principal de $\log X_u$ (masses, dimensions de Weyl, indices). Minoration de $\mu(M_u)$ par le déterminant du foncteur de Schur. Trou 25 ajouté.

- **0.17** (29/11/2026) : B.12, côté cible. Troisième clause de `DivClausesR` : registre `RecNums`, inégalité `divIneq`. Compensation des termes $k\,w_{j\rho}\log\Omega$ entre la pente de la cible (périodes CM) et les hauteurs des relèvements, démontrée. Trou 24 ajouté.

- **0.16** (29/11/2026) : B.11, des jets aux réseaux. `adm7` est démontré pour toute série (`pending_tuple_admissible`) : algèbre pure. Proposition du cadre partagé démontrée (le réseau de Weyl est dans le module des coefficients). Le contre-exemple de [Ad] porte sur le réseau des bidéterminants ; l'export prend le réseau de Weyl à la source et teste le but par dualité.

- **0.15** (29/11/2026) : B.9, provenance de $g^U$ et statut de (H). (H) = `ea_RestSU` (classe A, `ea_InClassA`), (9.5) = `RestGc` ; bornes de jets = `VolumeRatio₂`, `PlacewiseLowerBoundEvenShift`, `RestBU` ; lemme 10.2 = `MassRatio₂`, `PointsLemma` ; `FGS.Pr` = $\delta_{vj}$. Deux conclusions intermédiaires de 0.12 et 0.13 retirées.

- **0.14** (29/11/2026) : B.9, passage aux formules de la chaîne. Deux théorèmes de jets distincts dans l'export : `kvalGe_gainA` = théorème 9.1 de [Ad] terme pour terme, qui donne `G.g0` (`orbit_bound_rec`) ; `ThmAGauss`/`Loc.Cor2` = terme de flot, qui donne la correction $\mathcal L$ (`FOrb`, `FInert`). Les deux pertes vont dans $E$ (`errF`, `EatI`). Correction de l'appariement E23.

- **0.13** (29/11/2026) : B.9, origine des deux pertes de `Loc.Cor2` (lecture de `thmAGauss_of`, `LemmaS`, `LemmaRA`, `ThmAOp`, `rowRad`, `local_bound_eleven_comparison`). Forme duale du comptage démontrée. Conclusion : les preuves de [Ad] et de Lean sont deux comptabilités du même phénomène ; `LemmaS` est la contrepartie certifiée de (H).

- **0.12** (29/11/2026) : trou 22, en partie. B.9 : seconde borne ($g_B$) démontrée ; énoncés certifiés lus (`Loc.ThmA`, `Loc.Cor2`, flot) ; dualité faible du terme de flot ; comparaison : terme principal certifié ≥ $g_A$, mais deux pertes de plus et des hypothèses différentes. Constat : (H) n'est pas certifiée ; l'énoncé à admettre est `Loc.Cor2`.

- **0.11** (29/11/2026) : B.10, la relation de Hecke. Lemme de comptage (Vandermonde gaussien), relation pour un relèvement (binomial de Gauss), transport le long de la chaîne. Conforme à la première moitié de `KernelCommutationUpToUnits`. Trou 23 ajouté.

- **0.10** (29/11/2026) : B.9, le gain tronqué. Première borne du théorème 9.1 de [Ad] démontrée en détail sous l'hypothèse (H). Comparaison avec `ThmAGauss` : trois écarts, non résolus. Trou 22 ajouté.

- **0.9** (29/11/2026) : B.8, la clause d'intégralité remontée à sa source en cinq étages (`OneMapIntoCC` ← `val2` ← `adm2` ← `famU` ← `ServF` ← `UAt`/`LowTermBound`). Théorème de composition (D11) démontré sous forme abstraite. Définition de $N_u$ vérifiée. Trou 21 ajouté.

- **0.8** (29/11/2026) : B.7, ligne A2 (`slopesNF_of`, `UnitWeightPartition`). Proposition démontrée à partir de six énoncés par mot. Constat : le gain n'est réalisé que dans la clause d'intégralité du lien de division ; A1 et A2 n'en utilisent que la formule. Trou 20 ajouté.

- **0.7** (29/11/2026) : B.6, la comparaison β (`Pf.St.star_fam`). Réduction à (β′) ; lemme du coude démontré ; formules de $\mathrm{Pr}$, $t_v$, $D_p$ dans les deux régimes ; ce que paie chaque composante de $\mathrm{lo}_p$. Sommets de type V = sommets pairs, vérifié.

- **0.6** (29/11/2026) : B.5, l'inégalité par premier servi lue à sa source (`AuxBlock8.Conclusion1`, `Pf.stmtF`). Elle est purement numérique ; elle se réduit à une identité, un lemme de décalage et deux comparaisons par orbite, dont une (β, `StarAt`) reste admise. Composantes de $\mathrm{lo}_p$ et $\mathrm{fl}_p$ identifiées.

- **0.5** (29/11/2026) : B.4, ligne A1. Γ lu sur l'export (`SizeData₂.Ga`, `UnitRule`) ; partage des premiers en quatre classes (`DeficitSplitLemmas`) ; bornes élémentaires et sommes de pertes démontrées ; conclusion certifiée avec $e_L=0$. B.1 : statut de (I1), (I2) précisé (certifiées ; seule la preuve lisible manque). Trou 19 ajouté.

- **0.4** (29/11/2026) : début de la partie B (frontière 2). Rédigées en entier : la borne d'indice par filtration (D12), y compris la version fine pour un sous-réseau saturé ; le discriminant d'un réseau projeté et le module de congruences (D22) ; le théorème de pente moyenne par comptage des directions manquées (D15) et la compression des colonnes (D16). Trou 18 ajouté.

- **0.3** (29/11/2026) : la frontière 1 est démontrée en entier. D5c : somme sur les décalages de $A_0$ et sur les colonnes, avec le décompte des erreurs. D6 : bilan avec le lemme d'étalement et les onze lignes explicites. D8a : taille des erreurs, constantes comprises. D5a : $S_t$ identifiée à `ASK`. (E) et (B) réécrits sous la forme exacte où ils servent. Trous 8, 15, 16 comblés ; trou 17 ajouté.

- **0.2** (29/11/2026) : partie A, démonstration à partir de la frontière 1. Rédigées en entier : D1 à D4 (réduction analytique, critère en fenêtres), D5a (identité d'équilibre, pour un groupe abélien quelconque), D5b (places minces), D6 et D7 (bilan et compensation), D8b (normalisation et conclusion). Esquisses : D5c, D8a. C15 transcrit. Trous 15 et 16 ajoutés.

- **0.1** (29/11/2026) : squelette. Trente-six énoncés certifiés listés (seize à la frontière 1, vingt à la frontière 2), vingt-trois déductions, quatorze trous. Aucune déduction n'est encore rédigée dans ce document.
