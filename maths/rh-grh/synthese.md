**Résumé.** La preuve formelle d'Alpöge transforme un problème sur les zéros des fonctions L en un problème de construction d'objets arithmétiques. Cette exposition cherche à comprendre les raisons de cette transformation. En partant des arguments élémentaires de Tchebychev et de Stepanov, elle tente de retrouver la nécessité des principales constructions : multiplication complexe, relèvements thêta, divisibilité des périodes et inégalités de pentes. Elle distingue ce qui est compris, ce qui est reconstruit sous conditions, et ce qui repose sur des énoncés de la preuve formelle identifiés avec précision.

> **À qui s'adresse ce texte ?** À un mathématicien qui connaît l'algèbre, l'analyse et les rudiments des corps de nombres, mais qui ne pratique ni les formes automorphes ni la géométrie d'Arakelov. Le prologue pose le problème ; les prémisses rappellent les fonctions L de Dirichlet ; la vue d'ensemble résume la preuve en cinq questions. La partie I répond aux cinq questions une à une ; la partie II fait le bilan et dit ce qui reste opaque.
>
> **Comment lire les explications.** Les contrôles formels publiés à la date du 23/11/2026 sont la compilation complète de l'archive, la dépendance des cinq énoncés aux seuls axiomes standard, et le rejeu de l'export par plusieurs noyaux indépendants (Sutherland [Su], Rubinstein [R]). Nous ne les avons pas refaits. Ils portent sur la preuve formelle : ils ne garantissent pas la correction de nos reconstructions, et ils ne tranchent pas par eux-mêmes l'adéquation des énoncés formels au problème visé, qui est une question distincte. Ce texte cherche à comprendre. Les statuts des énoncés sont signalés une fois pour toutes ici :
>
> - les **mathématiques classiques** (Tchebychev, Stepanov, Landau, Honda, Siegel…) sont démontrées ou citées comme telles ;
> - les **modèles et ateliers** (le premier 3, une matrice 2×2, des opérateurs fictifs) illustrent un mécanisme par un objet plus simple : ce ne sont pas des sous-preuves de GRH, et les chiffres qui y figurent ne sont pas extraits du code ;
> - les mentions « **sur l'export** » sont lues sur les énoncés de l'export avec les outils de [tools/](tools/) ; celles marquées **⟦I⟧** sont des interprétations ;
> - les mentions « **dans le terme de preuve** » viennent de la lecture des preuves elles-mêmes, et non seulement des énoncés, avec `trace_app.py` ; une **reconstruction** est une démonstration indépendante qui établit la même conclusion à partir d'hypothèses explicitées, en principe celles de l'énoncé Lean, sans affirmer que Lean suit ce chemin ;
> - les passages attribués à **[Ad]** viennent de la reconstruction d'Adriazola pour ζ. Sa partie I (la réduction analytique et le choix des poids) est démontrée. Sa partie II est un théorème conditionnel : elle admet vingt-deux énoncés, qu'il appelle *landmines*, traduits de la preuve formelle ou d'un manuscrit antérieur, et qu'il dit ne pas avoir encore appariés aux déclarations Lean. Ce que nous en tirons hérite de ce statut : c'est démontré sous ces hypothèses, non lu sur l'export.
>
> Les calculs numériques sont reproductibles avec [`tools/modeles.py`](tools/modeles.py) ; ils illustrent, ils ne prouvent rien d'asymptotique.

*Document de travail : il sera corrigé à mesure que les lectures avancent (historique en fin de document). [English version](synthese_en.html). Article d'exposition compagnon : [Descendre le graphe](article.html).*

*Sources : l'export de la preuve publié par A. Sutherland [Su] (`solution.ndjson.zst` : 1 468 418 déclarations, dont 1 468 414 dans la fermeture des cinq énoncés de `Main`), la note de l'auteur [A], la reconstruction conditionnelle d'Adriazola pour ζ [Ad], et les autres lectures publiées [Z], [S], [R2], [H], [G] (voir les Références). Lectures détaillées de l'export, avec les noms des déclarations Lean : [article compagnon](article.html), annexe technique, et [carte de la preuve](carte.html). Outils d'analyse : [tools/](tools/). Le rôle de Claude et de ChatGPT est précisé dans la note de méthode, en fin de document.*

---

## Prologue. À la recherche d'une factorielle qui n'existe pas encore

Il y a deux manières de regarder un nombre aussi familier que $100!$. La première le voit comme le produit des cent premiers entiers : Stirling en donne la taille sans rencontrer un seul nombre premier. La seconde le voit comme un réservoir de facteurs premiers : 97 facteurs 2, 48 facteurs 3, 24 facteurs 5, et la formule de Legendre dit précisément combien,
$$v_p(N!)=\sum_{e\ge1}\left\lfloor\frac{N}{p^e}\right\rfloor .$$
Les deux lectures se rejoignent dans une identité, $\sum_{p}v_p(N!)\log p=\log(N!)$ : à gauche des nombres premiers, à droite de l'analyse réelle. Pour majorer une somme sur les premiers, il suffit parfois de construire un entier divisible par les bons nombres et de savoir borner sa taille. Tchebychev l'a fait en 1852.

Le problème de Riemann exige beaucoup plus : contrôler l'écart entre ce que l'on observe et ce que l'on prédit, à une échelle minuscule devant le terme principal. Dans la version lissée que nous utiliserons,
$$S(x)=\sum_{p^e\le x}\log p\left(\frac{x}{p^e}-1\right),\qquad G(x)=S(x)-x\log x+(1+\gamma)x .$$
À $x=10^6$, $S(x)\approx12\,238\,306$ et le terme principal vaut environ $12\,238\,295$ : leur différence est 11 (ici γ est la constante d'Euler ; plus loin, l'ordonnée d'un zéro $\rho=\tfrac12+i\gamma$ est aussi notée γ, et le contexte lève l'ambiguïté). L'hypothèse de Riemann dit que l'échelle naturelle de cette différence est $\sqrt x$. On peut voir $G$ comme un signal dont les zéros de ζ sont les fréquences : la partie imaginaire donne la vitesse d'oscillation en $\log x$, la partie réelle l'enveloppe. Un zéro de partie réelle 0,6 contribuerait un terme d'ordre $x^{0,6}$, et les arguments de non-compensation du § 1 interdiraient alors toute borne d'exposant inférieur.

![Superposition des contributions de 1, 3 ou 10 paires de zéros de ζ à $G(y)/\sqrt y$. Chaque paire de zéros simples $\tfrac12\pm i\gamma$ apporte exactement $2\cos(\gamma\log y)/(\tfrac14+\gamma^2)$, à multiplier par l'ordre du zéro en général. C'est une somme spectrale tronquée, non la somme complète.](fig/ondes_zeros.svg)

Revenons à la factorielle. Son poids $\lfloor x/n\rfloor$ diffère du poids de Riesz $(x/n-1)_+$ d'au plus une unité pour chaque puissance de premier. Mais additionnées, ces petites différences coûtent un terme d'ordre $x$ : une approximation localement excellente est globalement trop grossière. Pour un entier $N$, la perte s'écrit exactement
$$D(N)=\log(N!)-S(N)=\sum_{n\le N}\Lambda(n)\big(1-\{N/n\}\big),$$
une somme de termes positifs. Elle est au plus $\psi(N)=O(N)$ (Tchebychev suffit). Elle est aussi au moins d'ordre $N$ : pour un premier $p\in\,]2N/3,N]$, on a $1-\{N/p\}=2-N/p\ge\tfrac12$, et ces premiers ont une somme de $\log p$ d'ordre $N$ (par le théorème des nombres premiers). Le défaut n'est donc pas un accident numérique : c'est une perte linéaire inévitable **pour la majoration naïve**.

La perte est même asymptotiquement $\gamma N$ :
$$\log(N!)-S(N)\;\sim\;\gamma N.\tag{F}$$
À $N=10^6$, on mesure $D(N)/N=0{,}577212$, contre $\gamma=0{,}577216$. La démonstration, donnée dans l'encadré, n'utilise que le théorème des nombres premiers, pas RH. Ce résultat dit pourquoi la factorielle échoue : elle renseigne bien sur les premiers, mais avec une perte linéaire de pente exactement γ, qui masque des fluctuations en $\sqrt N$. Le point de vue factoriel n'est pas faux ; il déplace simplement tout le problème dans le reste de la perte, comme le précise la fin de l'encadré. La preuve d'Alpöge cherche une **autre** quantité, dont le terme principal et les gains locaux se comparent avec un reste assez petit.

> **Pourquoi la perte vaut-elle exactement γN ?** Posons $f(t)=1-\{1/t\}$ sur $]0,1]$, de sorte que $D(N)=\log(N!)-S(N)=\sum_{n\le N}\Lambda(n)f(n/N)$. Par le théorème des nombres premiers, les mesures $N^{-1}\sum_{n\le N}\Lambda(n)\,\delta_{n/N}$ convergent vers la mesure de Lebesgue sur $[\delta,1]$, où $f$ est bornée et n'a qu'un nombre fini de discontinuités ; la contribution de $]0,\delta]$ est au plus $\psi(\delta N)/N=O(\delta)$. Donc $D(N)/N\to\int_0^1f(t)\,dt$. Or, sur $]1/(k+1),1/k[$, $f(t)=k+1-1/t$, d'où $\int_{1/(k+1)}^{1/k}f=\frac1k-\log\frac{k+1}k$, et la somme sur $k\le K$ vaut $H_K-\log(K+1)\to\gamma$. C'est l'équivalent (F).
>
> On peut même aller plus loin, avec Stirling seul : pour $N$ entier,
> $$D(N)=\gamma N+\tfrac12\log(2\pi N)-G(N)+O(1/N),$$
> de sorte que, pour $0<\theta<1$, $D(N)-\gamma N=O(N^\theta)$ équivaut à $G(N)=O(N^\theta)$.

![Le poids de la factorielle et le poids de Riesz, en fonction de $n/x$. L'écart est au plus 1 pour chaque terme ; pondéré par $\Lambda$ et sommé, il coûte de l'ordre de $x$.](fig/profil_riesz.svg)

**Un deuxième essai : la lemniscate.** On peut chercher un objet moins grossier qu'une factorielle. Le sinus lemniscatique $s$, défini par $s(0)=0$, $s'(0)=1$ et $(s')^2=1-s^4$, vérifie $s''=-2s^3$. Si $s(z)=\sum_nA_nz^n/n!$, cela donne
$$A_{n+2}=-2\sum_{i+j+k=n}\frac{n!}{i!\,j!\,k!}A_iA_jA_k,$$
donc des **entiers** : $A_1=1$, $A_5=-12$, $A_9=3\,024$, et $A_n=0$ sauf pour $n\equiv1\pmod4$. Ces entiers sont très divisibles, et d'une façon arithmétique : en un premier $p\equiv3\pmod4$, les valeurs numériques de $v_p(A_n)/n$ illustrent le taux de référence $p/(p^2-1)$, celui des couches impaires de divisibilité (§ 3.2), sans suffire à établir un équivalent asymptotique ; aux premiers $p\equiv1\pmod4$, rien de tel n'est garanti. C'est déjà la multiplication complexe par $\mathbb Z[i]$, celle de la courbe $y^2=x^3-x$ du § 3, qui opère. Et la taille se calcule sans les premiers : le long de la sous-suite $n\equiv1\pmod4$,
$$|A_n|=4\,n!\,\Big(\frac{\sqrt2}{\varpi}\Big)^{n+1}\big(1+o(1)\big),$$
où ϖ est la constante de la lemniscate (§ 5.3). L'encadré donne les valeurs numériques et l'origine de cette formule.

> **Ce que la lemniscate sait des nombres premiers.** *Divisibilité.* Pour $n=161$, le rapport $v_p(A_n)/n$ vaut $0{,}373$ contre un taux de référence de $0{,}375$ si $p=3$, et $0{,}143$ contre $0{,}146$ si $p=7$. Aux premiers $p\equiv1\pmod4$, la valuation n'est pas toujours nulle : $v_5(A_{161})=0$, mais $A_{41}=2^{20}3^{15}7^5\,11^3\,19^2\cdot23\cdot31\cdot179\cdot47\,272\,527\,433$, dont le dernier facteur, premier, est congru à 1 modulo 4. Le groupe formel structure une partie de l'arithmétique des coefficients, pas leur factorisation complète.
>
> *Taille.* Les singularités de $s$ les plus proches de 0 sont les quatre pôles simples $\pm(1\pm i)\varpi/2$, à distance $\varpi/\sqrt2$, de résidus de module 1. Comme $s(iz)=i\,s(z)$, leurs contributions s'ajoutent en phase exactement quand $n\equiv1\pmod4$, et la méthode de Darboux donne l'asymptotique ci-dessus le long de cette sous-suite, l'erreur venant des pôles suivants, plus éloignés ; le calcul exact le confirme à $10^{-6}$ près dès $n=101$. Sur tous les $n$, la limite ordinaire de $(|A_n|/n!)^{1/n}$ n'existe pas : la limite inférieure vaut 0, puisque $A_n=0$ hors de cette classe, et la limite supérieure vaut $\sqrt2/\varpi$.

Le bilan est pourtant décevant. La formule du produit compare la divisibilité à la taille : à $n=401$, les valuations effectives des premiers $p\equiv3\pmod4$, $p\le401$, n'expliquent que 52 % de $\log|A_n|$ (le cofacteur restant n'est pas factorisé). Ce n'est pas un accident de calcul, comme le montre le profil théorique des couches impaires,
$$I(n)=\sum_{\substack{p\le n\\p\equiv3\ (4)}}\log p\sum_{e\ \text{impair}}\Big\lfloor\frac n{p^e}\Big\rfloor=\tfrac12\,n\log n+O(n).$$
En effet, les couches $e\ge3$ coûtent $O(n)$, puisque $\sum_p\log p\sum_{e\ge3}p^{-e}<\infty$ ; l'arrondi de la première couche coûte $O(n)$ par Tchebychev ; et le théorème de Mertens dans les progressions arithmétiques donne $\sum_{p\le n,\,p\equiv3\,(4)}\log p/p=\tfrac12\log n+O(1)$. Comme $\log|A_n|=n\log n+O(n)$ par l'asymptotique précédente, $I(n)/\log|A_n|\to\tfrac12$ quand $n\to\infty$ avec $n\equiv1\pmod4$ (hors de cette sous-suite, $A_n=0$) : ces premiers forment la moitié des premiers, et chacun ne fournit que ses couches impaires. C'est un énoncé sur le profil, non sur la factorisation effective, que le calcul à l'ordre 401 illustre sans la démontrer ; la convergence est lente, car les termes en $O(n)$ ne sont petits devant $n\log n$ qu'à une échelle logarithmique. Un facteur 2 au terme dominant rend l'inégalité inutilisable pour une estimation fine. De plus, le caractère qui découpe ces premiers, $\chi_{-4}$, est fixé une fois pour toutes : contrôler sa somme tordue serait GRH pour $\chi_{-4}$. Le modèle a la bonne forme de divisibilité, mais un seul objet, attaché à un seul corps, ne peut ni combler l'écart de taille ni échapper à son caractère. Il faudra **des familles d'objets, des couches empilées et des tailles exactes**. Ces chiffres sont reproduits par [`tools/lemniscate.py`](tools/lemniscate.py).

Les deux essais laissent deux énigmes. *Première énigme* : fabriquer un objet qui a presque le profil de divisibilité voulu, et dont la taille se calcule avec la même indépendance que celle d'une factorielle. Le nombre $\prod_p p^{\lfloor w(p)\rfloor}$ ne convient pas (pour connaître sa taille, il faudrait résoudre le problème), ni 0 (divisible par tout, mais dégénéré). *Seconde énigme* : améliorer la précision. Élever un objet à la puissance $m$ multiplie ses valuations par $m$, mais aussi son logarithme : divisée par $m$, l'inégalité ne dit rien de plus. Il faut une opération qui ajoute réellement de l'information, avec des coûts qui croissent moins vite que les gains.

La réponse d'Alpöge est surprenante : remplacer l'entier auxiliaire par des réseaux de formes automorphes ; dériver en des points à multiplication complexe pour obtenir la divisibilité ; composer des relèvements thêta pour accumuler les gains ; contrôler les tailles par des inégalités de pentes. Ces outils paraissent moins arbitraires quand on a compris à quelles contraintes ils répondent. Ce texte n'est pas une reconstitution historique de la découverte, mais une expérience de pensée : partir du problème, essayer les outils familiers, et identifier chaque fois ce qui empêche d'aller plus loin.

---

## Prémisses : caractères de Dirichlet, fonctions L, hypothèse de Riemann

*Ce qui suit est classique (Davenport, *Multiplicative Number Theory*, chap. 4 à 9 et 19). On fixe les notations du reste du texte.*

**Caractères de Dirichlet.** Un caractère de Dirichlet de module $N\ge1$ est un morphisme de groupes $\chi:(\mathbb Z/N\mathbb Z)^\times\to\mathbb C^\times$, prolongé à ℤ par $\chi(n)=\chi(n\bmod N)$ si $\gcd(n,N)=1$ et $\chi(n)=0$ sinon. C'est une fonction complètement multiplicative et $N$-périodique, à valeurs dans les racines de l'unité (et 0).

- Son **ordre** $o$ est son ordre dans le groupe des caractères : $\chi^o=1$. Les caractères d'ordre 2 sont les caractères **quadratiques**, par exemple le symbole de Legendre $(\cdot/p)$ ou $\chi_{-4}(n)=(-1)^{(n-1)/2}$ pour $n$ impair.
- Il est **pair** ou **impair** selon que $\chi(-1)=+1$ ou $-1$ ; on note $\kappa\in\{0,1\}$ avec $\chi(-1)=(-1)^\kappa$.
- Il est **primitif** s'il ne provient pas d'un caractère de module $N'<N$, $N'\mid N$. Tout χ est **induit** par un unique caractère primitif $\chi^\ast$, de module $f\mid N$ appelé **conducteur** : $\chi(n)=\chi^\ast(n)$ pour $\gcd(n,N)=1$. Le caractère **trivial** de module $N$ est induit par le caractère $1$ de module 1. Dans les transcriptions Lean, où le module est fixé, `χ = 1` désigne le caractère principal $\chi_{0,N}$ de ce module ; dans les formules pour ζ et pour $\psi(x)=\psi(x,\mathbf 1)$, le caractère trivial est de conducteur 1.
- **Orthogonalité** : pour $\gcd(n,N)=1$, $\frac1{\varphi(N)}\sum_{\chi\bmod N}\chi(n)=1$ si $n\equiv1\pmod N$ et $0$ sinon. C'est l'outil qui isole une progression arithmétique, ou, au § 2, une classe de Frobenius.

**La fonction $L(s,\chi)$.** Pour $\operatorname{Re}s>1$,
$$L(s,\chi)=\sum_{n\ge1}\frac{\chi(n)}{n^{s}}=\prod_{p}\Big(1-\frac{\chi(p)}{p^{s}}\Big)^{-1},$$
la série et le produit (d'Euler) convergeant absolument. Pour le caractère trivial $\mathbf 1$ de module 1, c'est $\zeta(s)$ ; pour le caractère principal $\chi_{0,N}$ de module $N$, $L(s,\chi_{0,N})=\zeta(s)\prod_{p\mid N}(1-p^{-s})$. On écrit $L(s,\chi)$ ; Mathlib écrit $L(\chi,s)$ (`LFunction χ s`), c'est la même fonction.

- **Dérivée logarithmique.** En dérivant le logarithme du produit d'Euler,
$$-\frac{L'}{L}(s,\chi)=\sum_{n\ge1}\frac{\Lambda(n)\chi(n)}{n^{s}},\qquad \Lambda(n)=\begin{cases}\log p & n=p^k,\ k\ge1,\\ 0&\text{sinon}\end{cases}$$
($\Lambda$ est la fonction de **von Mangoldt**). C'est le pont entre zéros et nombres premiers : un zéro de $L$ d'ordre $m$ est un pôle simple de $-L'/L$, de résidu $-m$.

- **Prolongement et équation fonctionnelle.** Si χ est primitif et $\chi\neq1$, $L(s,\chi)$ se prolonge en une fonction **entière** ; $\zeta$ se prolonge en une fonction méromorphe avec un seul pôle, simple, en $s=1$. Pour χ primitif de conducteur $N$, la fonction complétée
$$\xi(s,\chi)=\Big(\frac N\pi\Big)^{(s+\kappa)/2}\,\Gamma\Big(\frac{s+\kappa}2\Big)\,L(s,\chi)$$
vérifie $\xi(s,\chi)=\varepsilon(\chi)\,\xi(1-s,\bar\chi)$, avec $|\varepsilon(\chi)|=1$ et, pour cette normalisation de la fonction complétée,
$$\varepsilon(\chi)=\frac{\tau(\chi)}{i^\kappa\sqrt N},\qquad\tau(\chi)=\sum_{a\bmod N}\chi(a)\,e^{2\pi ia/N}$$
($\tau(\chi)$ est la somme de Gauss). La symétrie $s\leftrightarrow1-s$ échange χ et $\bar\chi$.

- **Zéros.** Le produit d'Euler interdit les zéros pour $\operatorname{Re}s>1$, et Hadamard–de la Vallée Poussin les excluent sur $\operatorname{Re}s=1$. Les pôles de Γ donnent les **zéros triviaux** $s=-\kappa,-\kappa-2,-\kappa-4,\dots$ (pour ζ : $-2,-4,\dots$). Tous les autres, les **zéros non triviaux** $\rho=\beta+i\gamma$, sont dans la **bande critique** $0<\beta<1$. Il y en a une infinité, environ $\frac{T}{2\pi}\log\frac{NT}{2\pi}$ de hauteur $0<\gamma\le T$. Par l'équation fonctionnelle et la conjugaison ($\overline{L(\bar s,\chi)}=L(s,\bar\chi)$), si ρ est un zéro *non trivial* de $L(s,\chi)$, alors $1-\bar\rho$ en est un aussi (la restriction est nécessaire : $-2$ est un zéro de ζ, mais $3$ n'en est pas un) : l'ensemble des zéros non triviaux est **symétrique par rapport à la droite critique** $\operatorname{Re}s=\tfrac12$.
- **Caractères non primitifs.** Si χ est induit par $\chi^\ast$, $L(s,\chi)=L(s,\chi^\ast)\prod_{p\mid N}(1-\chi^\ast(p)p^{-s})$ : les facteurs ajoutés ne s'annulent que sur $\operatorname{Re}s=0$.

**RH et GRH.**

- **RH** : tous les zéros non triviaux de ζ ont une partie réelle $\tfrac12$.
- **GRH pour χ** (hypothèse de Riemann généralisée, ici pour les fonctions L de Dirichlet) : tous les zéros non triviaux de $L(s,\chi^\ast)$ ont une partie réelle $\tfrac12$.

Grâce à la symétrie $\rho\leftrightarrow1-\bar\rho$, il revient au même de dire qu'**il n'y a aucun zéro dans le demi-plan $\operatorname{Re}s>\tfrac12$** : un zéro à gauche de la droite critique en a un miroir à droite. C'est sous cette forme, qui ne parle ni de zéros triviaux ni de primitivité, que le théorème est énoncé, y compris dans Lean : *pour tout caractère χ et tout $s$ avec $\operatorname{Re}s>\tfrac12$, $L(s,\chi)\neq0$*, sauf en $s=1$ pour le caractère principal de chaque module, dont la fonction L a un pôle (en Lean, l'hypothèse `χ ≠ 1 ∨ s ≠ 1`, car `LFunction` prend au pôle une valeur conventionnelle).

**Traduction en termes de nombres premiers.** Notons $\psi(x,\chi)=\sum_{n\le x}\Lambda(n)\chi(n)$ la **fonction de Tchebychev** tordue par χ ($\psi(x)=\psi(x,1)$). La **formule explicite** de Riemann–von Mangoldt l'écrit comme une somme d'ondes indexées par les zéros :
$$\psi(x,\chi)=\delta_\chi\,x-\sum_{\rho}\frac{x^\rho}{\rho}+(\text{termes bornés par }O(\log x)),\qquad \delta_\chi=\begin{cases}1&\chi=1\\0&\chi\ne1\end{cases}$$
Cette formule vaut pour χ primitif, les zéros étant comptés avec multiplicité. Pour un caractère non primitif, on retire les contributions des premiers qui divisent le module sans diviser le conducteur : cela coûte $O_N(\log x)$ pour la somme non lissée, mais peut coûter un terme linéaire en $x$ pour la somme de Riesz, raison de plus pour rester dans le cas primitif (§ 1.2). La somme sur les zéros est prise symétriquement, $|\operatorname{Im}\rho|\le T$ avec $T\to\infty$, et l'identité vaut pour $\psi_0(x,\chi)$, demi-somme des limites aux points de saut, qui diffère de ψ d'au plus $\frac12\log x$ ; les constantes sont des $O_{\chi,\varepsilon}$.
Un zéro $\rho=\beta+i\gamma$ produit une oscillation d'amplitude $x^\beta$. D'où l'équivalence, pour tout ε > 0 :
$$\text{GRH pour }\chi\iff\psi(x,\chi)-\delta_\chi x=O_\varepsilon\big(x^{1/2+\varepsilon}\big).$$
Le sens ⇐ est celui dont nous avons besoin. Pour $\operatorname{Re}s>1$, on a
$$-\frac{L'}{L}(s,\chi)-\delta_\chi\frac{s}{s-1}=s\int_1^\infty\big(\psi(x,\chi)-\delta_\chi x\big)x^{-s-1}\,dx.$$
Une borne $O(x^\theta)$ sur la quantité centrée rend cette intégrale holomorphe pour $\operatorname{Re}s>\theta$ ; le terme rationnel ne peut masquer aucun pôle provenant d'un zéro non trivial. Le pôle en $1$ pour ζ est donc traité séparément. **Démontrer GRH, c'est majorer des sommes sur les nombres premiers avec une erreur en racine carrée.**

*Notation.* Dans la suite, la lettre ψ seule désigne un caractère primitif (celui que l'on traite), et $\psi(x,\chi)$ la fonction de Tchebychev ; γ désigne la constante d'Euler $0{,}5772\ldots$, sauf dans $\rho=\beta+i\gamma$.

---

## Vue d'ensemble : la preuve en cinq questions

**Théorème.** Pour tout caractère de Dirichlet χ, $L(s,\chi)\neq0$ pour $\operatorname{Re}s>\tfrac12$ (hors du pôle $s=1$ du caractère principal). En particulier, l'hypothèse de Riemann est vraie.

**La stratégie en une phrase.** On majore une somme de nombres premiers comme Tchebychev majorait $\theta(2n)-\theta(n)$ : par la **formule du produit**, appliquée à un objet arithmétique très divisible et de taille connue. Mais on empile les couches de divisibilité comme Stepanov empile les ordres d'annulation, ce qui vise l'exposant ½ : la construction fournit $O_\varepsilon(x^{1/2+\varepsilon})$ sur des fenêtres appropriées. Une fois GRH établie, la formule explicite lissée donne $O(\sqrt x)$ pour un caractère fixé ; ce sont deux étapes distinctes.

**Le point de départ (§ 1).** Une analyse classique (formule explicite lissée, positivité de Landau) ramène GRH à **une seule inégalité**, vraie sur une suite de fenêtres d'échelles :
$$G_\psi(x)\;\le\;x^{1/2+C\varepsilon},$$
où $G_\psi$ est une somme de $\log p$ à coefficients positifs, pondérée par le poids de Riesz $(x/n-1)_+$, et dont on a retranché le terme principal. Il suffit d'une majoration : les zéros hors de la droite critique poussent toujours, tôt ou tard, $G_\psi$ vers le haut. Tout le reste de la preuve établit cette inégalité. Chaque réponse ci-dessous laisse une obligation, la réalisation effective de ce qu'elle décrit ; ces obligations sont rassemblées dans le tableau « Où en est-on, étage par étage » de la partie II. Les cinq questions qui suivent sont cinq obstacles successifs, non cinq théories à apprendre.

**Deux modèles réduits** servent de guide :

| | Tchebychev (1852) | Stepanov (1969) | Alpöge (2026) |
|---|---|---|---|
| On majore | $\theta(2n)-\theta(n)$ | $\#\{x:g(x)\text{ carré}\}$ sur $\mathbb F_p$ | $G_\psi(x)$ |
| Objet | l'entier $\binom{2n}n$ | un polynôme $F$ | un réseau de périodes de formes automorphes |
| « Être multiple » | $v_p=1$ pour $p\in\,]n,2n]$ | $F$ s'annule à l'ordre $a$ sur $S$ | divisibilité $p$-adique en $m$ couches |
| Taille | $\binom{2n}n\le4^n$ | $\deg F$ | pentes, volumes exacts |
| Bilan | $\sum v_p\log p=\log M$ | $a\,\lvert S\rvert\le\deg F$ | formule du produit pour les réseaux |
| Erreur | $O(x)$ | $O(\sqrt p)$ | $O(x^{1/2+\varepsilon})$ |

### Q1. Pourquoi la divisibilité d'un objet renseigne-t-elle sur les premiers ? (§ 2)

Un entier non nul $M$ vérifie $\sum_pv_p(M)\log p=\log|M|$. S'il est divisible par les premiers voulus et si l'on connaît sa taille sans connaître les premiers, on majore une somme de $\log p$. La qualité de la borne dépend du **profil** $p\mapsto v_p(M)$ : celui de $\binom{2n}n$ touche aussi des premiers « parasites » et perd un facteur constant ; celui de $y!$ est presque le poids de Riesz, et il donne déjà $G(y)\le\gamma\,y+O(\log y)$. Toute la preuve vise à remplacer $\gamma y$ par une borne d'exposant $\tfrac12+\varepsilon$. Trois contre-exemples (§ 2.4) fixent le cahier des charges : l'objet doit être non nul, son profil doit suivre le poids, et sa taille doit se calculer sans les premiers.

### Q2. Pourquoi la multiplication complexe donne-t-elle la divisibilité voulue ? (§ 3)

La dérivation fournit des factorielles, $D^af(0)=a!\cdot\mathrm{coeff}_a(f)$, donc le gain de Legendre $a/(p-1)$. Mais une série thêta n'est entière que dans la coordonnée d'un **groupe formel**, et le passage à la coordonnée où l'on dérive coûte des dénominateurs. En réduction ordinaire (hauteur 1), la minoration ne garantit plus aucun gain linéaire. En réduction supersingulière (hauteur 2), elle garantit encore $a\big(\tfrac1p+\tfrac1{p^3}+\cdots\big)-O(\log a)=a\,\tfrac{p}{p^2-1}-O(\log a)$.

La multiplication complexe rend la réduction supersingulière en tous les premiers inertes ; le § 3.2 le vérifie sur la courbe $y^2=x^3-x$. Le profil obtenu, $\frac am\cdot\frac{1-\chi_{-d}(m)}2$ pour $m$ premier à $d$ (le premier ramifié $d$ est traité à part), est celui de Legendre, restreint par un caractère quadratique. Ce caractère est un **parasite** : il faut contrôler la somme tordue centrée $g(y,\chi_{-d})$, ce que l'on obtient en choisissant le corps CM dans une famille immense (grand crible). C'est aussi pourquoi la preuve change de corps à chaque fenêtre.

### Q3. Pourquoi les relèvements thêta simulent-ils la multiplicité de Stepanov ? (§ 4)

Stepanov compte les points d'une courbe par une fonction auxiliaire qui s'annule à l'ordre $a$ sur tous les points, avec un degré bien inférieur à $a$ fois le degré naïf. Il y parvient parce que la dérivation ignore les $X^{jp}$, qui valent $X^j$ sur $\mathbb F_p$. Élever une fonction à la puissance $a$ ne servirait à rien : il faut des couches nouvelles. Sur ℤ, une couche est un gain $p$-adique au point CM (Q2). Le **relèvement thêta** fournit l'opération qui en ajoute une et qui se compose. La période se factorise par le produit de matrices $K_m\cdots K_1$, et les valuations d'un produit s'additionnent :
$$v_p(\text{période})\;\ge\;\sum_{j=1}^m\mathrm{gain}_j(p)-\text{pertes}.$$
La longueur $m$ de la chaîne joue le rôle de l'ordre d'annulation. Les groupes unitaires grandissent à chaque pas, pour que chaque couche soit neuve. Que chaque étage apporte bien son gain, à un coût contrôlé, la croissance des groupes ne le prouve pas : c'est le contenu d'une inégalité « premiers ≤ gains », place par place, que la construction doit réaliser (§ 4.3). Deux précisions y sont développées. Le gain de chaque étage est tronqué à un seuil, qui est un paramètre du plus haut poids des formes de l'étage : le même entier sert de seuil à la somme de premiers et au gain, ce qui aligne les deux profils (§§ 3.5 et 4.3, d'après Adriazola [Ad]). Et les gains ne sont pas seulement empilés, ils sont distribués dans le réseau par une propriété de rang $p$-adique le long d'arêtes de Hecke (§ 3.5).

### Q4. Pourquoi les contraintes archimédiennes font-elles réapparaître le terme principal ? (§ 5)

Appliquée à $y!$, la formule du produit donne deux calculs égaux : Legendre ($\sum\Lambda(m)\lfloor y/m\rfloor$), qui demande les premiers, et Stirling ($y\log y-y+\cdots$), qui ne les demande pas. La raison est que $-\zeta'$ a un pôle (double) en $s=1$ et reste holomorphe aux zéros de ζ, là où $-\zeta'/\zeta$ a des pôles. Les tailles archimédiennes de la preuve sont du même type : masses de Siegel, normes de Rallis, périodes CM. Ce sont des produits de valeurs de Γ, de puissances de π et de valeurs de ζ ou de fonctions L en des points où les identités nécessaires s'établissent sans supposer GRH (trois exemples calculés au § 5.3). Elles ne voient pas les fluctuations. À condition de reproduire exactement le bon terme principal, ce qui demande une identité et pas seulement des volumes exacts (§ 5.5), celui-ci se compense dans l'inégalité, et il ne reste que : fluctuations ≤ pertes. Pour un terme principal d'ordre $x\log x$ et une erreur visée $x^{1/2+O(\varepsilon)}$, cela exige une **exactitude** relative de l'ordre de $x^{-1/2}/\log x$. C'est pourquoi la preuve utilise des égalités et une quasi-orthogonalité à erreur $e^{-6x^\varepsilon}$.

### Q5. Pourquoi l'équilibre des paramètres conduit-il à l'exposant ½ ? (§ 6)

L'erreur par terme vaut $\lesssim4x/m+4m+2\sqrt x$, à des facteurs $x^{O(\varepsilon)}$ près. Le **coût fixe**, de l'ordre de $x$, est l'imprécision d'une seule couche ; réparti sur les $m$ relèvements, il donne le coût fixe amorti, en $x/m$. Le terme en $m$ est la contribution croissante au coût par relèvement : elle est proportionnelle à la longueur de la chaîne. Comme $x/m+m\ge2\sqrt x$, l'équilibre du modèle est à l'échelle $m\asymp\sqrt x$. Les paramètres effectifs comportent des marges en ε : la preuve impose $x^{1/2-\varepsilon}\le m\le x^{1/2+\varepsilon/2}$, et la borne obtenue sur les fenêtres est $x^{1/2+O(\varepsilon)}$, à distinguer de la borne lissée $O(\sqrt x)$ que la formule explicite donne, une fois GRH établie, pour un caractère fixé. Ce ½ n'est pas fortuit. On ne peut pas descendre plus bas : un zéro sur la droite critique est une singularité de la transformée de Mellin de $G$, ce qui interdit tout exposant inférieur (§ 6.3). Avec un coût fixe en $x$ et une perte quadratique par relèvement, et si toutes les autres contraintes restaient satisfaites, la même machinerie ne démontrerait que l'absence de zéros pour $\operatorname{Re}s>2/3$.

![Vue d'ensemble. Les cinq questions alimentent les deux côtés de la formule du produit ; l'équilibre du § 6 donne la majoration du § 1, qui implique GRH. Le § 7 regroupe ce qui maintient la division possible et les tailles exactes.](fig/vue_ensemble.svg)

**Trois étages.** La preuve se lit en trois implications : des paramètres admissibles permettent de *fabriquer* des objets qui satisfont simultanément un contrat ; un théorème de *comptabilité* déduit de ce contrat une borne à une échelle, où le terme principal se compense (§ 6.2) ; l'*optimisation* des paramètres et la réduction analytique de Landau en tirent GRH (§§ 1, 6). Le premier étage est de loin le plus lourd.

### Ce que pèse chaque composante, et l'architecture

Sur les 1,47 M de déclarations de la preuve formelle, ce qui appartient en propre au mécanisme pèse **moins de 0,5 %** du volume. Le reste garantit les trois exigences de Q1 et la condition de Q5.

| Ce que le reste garantit | Composantes | Part du volume |
|---|---|---:|
| l'exactitude archimédienne | covolume ; quasi-orthogonalité des périodes (théorème S) ; masses | 7 % ; 1,4 % |
| le contrôle de la division | représentations galoisiennes ; groupes de Tate–Shafarevich (Ш), fournis avec le corps CM auxiliaire, dit *hôte* (§ 3.4) ; Langlands local partiel | 6 % ; 8 % |
| l'existence des objets | familles de groupes unitaires définis aux paramètres prescrits | 36 % |

Ces parts sont des volumes de dépendances exclusives, non une importance mathématique, et elles ne s'additionnent pas ; leur définition, les déclarations correspondantes et le graphe des interfaces sont dans l'article compagnon (§§ 4.3 et 5.4, annexe technique). Le principe est petit et peu coûteux ; ce qui est massif, c'est la fabrication et l'entretien des composantes qui le rendent applicable.

L'architecture tient en trois traits.

1. **Les grandes théories entrent comme hypothèses.** Le cœur du mécanisme est un théorème à sept entrées, dont le covolume, Langlands local et la borne de Ш, et chaque grand théorème n'y est consommé qu'en un point. Le mécanisme est écrit « abstrait puis instancié » : c'est pourquoi sa part propre pèse si peu.
2. **Deux points d'entrée les redistribuent.** Le corps hôte reçoit le choix en moyenne du corps CM, les places où se lit l'échelle $x$ et la borne de Ш. Une structure de fabrication reçoit la quasi-orthogonalité, les masses, le gain local de Q2 (Théorème A, § 3.5), le covolume et Langlands local.
3. **Un bilan de pentes conclut** (§ 6.2) :
$$\text{somme de premiers}\;\lesssim\;\text{gains locaux}\;\lesssim\;\Delta\widehat\mu\;\lesssim\;\text{plafond de Bost}\;=\;\text{termes archimédiens}+\text{pertes}.$$

Le premier membre est la somme de premiers ; le dernier se calcule sans les premiers ($\widehat\mu$ : pente d'un réseau, § 5). C'est la structure de Tchebychev, $\sum v_p\log p=\log|M|\le\log H$, réalisée par des pentes. Enfin, aucun énoncé publié n'entre comme axiome : les énoncés conditionnels à la littérature que contient le code ne servent pas dans la démonstration de GRH.

**Comment lire la suite.** La partie I suit l'ordre des questions : § 1 (réduction), puis §§ 2 à 6 (Q1 à Q5), puis § 7 (les pertes). Chaque section donne un exemple élémentaire, un calcul, un contre-exemple, puis le cas réel, et se termine par la réponse à sa question. Quatre ateliers suivent un même premier, 3, d'un bout à l'autre (§§ 2 à 5) ; un cinquième, au § 6, compare les deux preuves dans un réseau ; deux interludes introduisent les séries thêta (§ 4) et les pentes (§ 5). La partie II fait le bilan.

---

# Partie I. Le mécanisme de la preuve

## 1. De RH à une inégalité sur les nombres premiers

Ce paragraphe ramène GRH à **une seule inégalité**, sans aucune arithmétique fine : uniquement de l'analyse complexe classique (Perron, Landau). Il tient en cinq étapes. Dans le code, c'est la partie légère : environ 73 000 déclarations, pour l'essentiel l'analyse de Mathlib.

### 1.1 Réduction aux caractères primitifs, groupés par niveaux

Soit $\chi$ de module $N\ge1$, induit par le caractère primitif $\chi^\ast$ de conducteur $f\mid N$. Sous la condition $\chi\ne1$ ou $s\ne1$, le changement de niveau donne
$$L(s,\chi)=L(s,\chi^\ast)\prod_{p\mid N}\big(1-\chi^\ast(p)p^{-s}\big).$$
Le produit porte sur les premiers distincts divisant $N$. Si $p\mid f$, le facteur vaut $1$. Pour tout $p\mid N$, on a $|\chi^\ast(p)p^{-s}|\le p^{-\operatorname{Re}s}<1$ dès que $\operatorname{Re}s>0$. Le produit est donc non nul, y compris pour $N=1$, où il est vide. Il suffit ainsi de traiter les caractères **primitifs**.

La condition porte en fait sur $\chi^\ast$ ; elle découle de celle du théorème, car le caractère induit par le caractère principal est principal. Au point $s=1$, la non-annulation couvre donc chaque caractère non principal ; pour le caractère principal, ce point est le pôle.

La preuve ne traite pas un caractère isolé, mais tout un **niveau** à la fois. Pour ψ primitif d'ordre $o$, on note
$$K_\psi=\{\chi_0=1,\ \chi_1,\dots,\chi_{o-1}\},\qquad \chi_j=\text{le caractère primitif qui induit }\psi^j .$$
C'est un ensemble de $o$ caractères primitifs, stable par conjugaison ($\overline{\psi^j}=\psi^{o-j}$), qui contient 1. On démontrera d'un coup que **ni ζ ni aucun des $L(s,\chi_j)$** ne s'annule pour $\operatorname{Re}s>\tfrac12$. Pour RH seule, $\psi=1$, $o=1$ et $K_\psi=\{1\}$.

### 1.2 Lisser : la somme de Tchebychev pondérée de Riesz

La fonction $\psi(x,\chi)$ des prémisses a deux défauts : elle saute en chaque puissance de premier, et sa formule explicite $\sum_\rho x^\rho/\rho$ ne converge que conditionnellement (car $\sum 1/|\rho|$ diverge). La preuve utilise plutôt le **poids de Riesz** $(y/n-1)_+$ :
$$S(y,\chi)=\sum_{n\le y}\Lambda(n)\chi(n)\Big(\frac yn-1\Big)=\int_1^y\Big(\sum_{n\le t}\frac{\Lambda(n)\chi(n)}{n}\Big)\,dt .$$
C'est une primitive (une moyenne) : elle est continue, et chaque intégration fait gagner un facteur $1/|\rho|$ dans la formule explicite.

**La formule de Perron.** Pour $c>1$ et $y>0$, le calcul des résidus en $s=1$ et $s=0$ donne
$$\frac1{2\pi i}\int_{c-i\infty}^{c+i\infty}\frac{(y/n)^s}{s(s-1)}\,ds=\Big(\frac yn-1\Big)_+ ,$$
d'où, en sommant contre $\Lambda(n)\chi(n)$ et en utilisant la dérivée logarithmique,
$$S(y,\chi)=\frac1{2\pi i}\int_{(c)}\Big(-\frac{L'}{L}(s,\chi)\Big)\frac{y^s}{s(s-1)}\,ds .$$
Le noyau décroît comme $|s|^{-2}$ : l'intégrale converge **absolument**, et on peut déplacer le contour vers la gauche en ramassant les résidus.

- **En $s=1$.** Pour $\chi\neq1$, $L(1,\chi)\ne0$ (Dirichlet), et le résidu vaut $-y\,\frac{L'}{L}(1,\chi)$. Pour ζ, le pôle de $-\zeta'/\zeta=\frac1{s-1}-\gamma+\cdots$ rencontre celui du noyau : pôle double, de résidu $y\log y-(1+\gamma)\,y$.
- **En chaque zéro non trivial ρ, de multiplicité $m_\rho$** : $-L'/L$ a un résidu $-m_\rho$, d'où le terme $-m_\rho\,y^\rho/(\rho(\rho-1))$.
- **En $s=0$ et aux zéros triviaux** : des termes $O(\log y)$.

On retire donc le terme principal, ce qui définit
$$g(y,\chi)=S(y,\chi)+y\,\frac{L'}{L}(1,\chi)\quad(\chi\ne1),\qquad G(y)=S(y,1)-y\log y+(1+\gamma)\,y ,$$
et l'on obtient la **formule explicite lissée** :
$$g(y,\chi)=-\sum_\rho m_\rho\,\frac{y^\rho}{\rho(\rho-1)}+O(\log y),$$
et de même pour $G$ avec les zéros de ζ. La série converge absolument, puisque $\sum_\rho1/|\rho|^2<\infty$. Deux conséquences :

1. **GRH ⇒ $g(y,\chi)=O(y^{1/2})$**, sans même de $\varepsilon$ : c'est la taille visée.
2. **Réciproquement**, par transformation de Mellin, $\int_1^\infty g(y,\chi)\,y^{-s-1}dy=-\frac{1}{s(s-1)}\frac{L'}{L}(s,\chi)+(\text{fraction rationnelle à pôles en }0,1)$. Un zéro ρ y apparaît comme un **pôle**. Une borne $|g(y,\chi)|=O(y^\theta)$ rend l'intégrale convergente pour $\operatorname{Re}s>\theta$, et exclut tout zéro de partie réelle $>\theta$.

Le point 2 demande une borne **en valeur absolue** : il faudrait contrôler les fluctuations de $g$ vers le haut et vers le bas. La suite de la réduction supprime une de ces deux exigences.

### 1.3 Combiner : une somme à coefficients positifs

Pour ψ primitif d'ordre $o$, on forme
$$G_\psi(y)=G(y)+\frac{1}{3o+1}\sum_{j=1}^{o-1}\operatorname{Re}g(y,\chi_j).$$
Comme $K_\psi$ est stable par conjugaison et $g(y,\bar\chi)=\overline{g(y,\chi)}$, la somme des parties réelles est la somme des $g(y,\chi_j)$ elles-mêmes. $G_\psi$ est donc la somme de Riesz, terme principal ôté, de la série de Dirichlet
$$D_\psi(s)=-\frac{\zeta'}{\zeta}(s)-\frac1{3o+1}\sum_{j=1}^{o-1}\frac{L'}{L}(s,\chi_j)=\sum_{n\ge1}\frac{c_n}{n^s},\qquad c_n=\Lambda(n)\Big(1+\frac1{3o+1}\sum_{j=1}^{o-1}\chi_j(n)\Big).$$

**Les coefficients sont positifs.** Si $n$ est premier au conducteur de ψ, $\chi_j(n)=\psi(n)^j$, et la somme géométrique $\sum_{j=1}^{o-1}\psi(n)^j$ vaut $o-1$ si $\psi(n)=1$, et $-1$ sinon. D'où
$$c_n=\Lambda(n)\cdot\begin{cases}\dfrac{4o}{3o+1}&\text{si }\psi(n)=1,\\[8pt]\dfrac{3o}{3o+1}&\text{sinon.}\end{cases}$$
Pour les puissances des premiers $p$ qui divisent le conducteur, on borne chaque $|\chi_j(n)|\le1$ : $c_n\ge\Lambda(n)\,\frac{2o+2}{3o+1}>0$. Dans tous les cas $c_n\ge0$, et $c_n=0$ seulement si $\Lambda(n)=0$.

**D'où vient $1/(3o+1)$.** Le profil 4 : 3 n'est pas arbitraire, il se lit sur les orbites de Frobenius de l'hôte du § 3.4. Côté analytique, la preuve donne le poids 1 à un éventuel caractère réel impair distingué et $1/(3o+1)$ aux autres ; sur le chemin principal, aucun caractère n'est distingué. Les premiers y sont échantillonnés selon leur classe modulo un sous-groupe d'indice $o$ d'un groupe de Frobenius, avec la proportion $4/(3o+1)$ pour la classe neutre et $3/(3o+1)$ pour chacune des $o-1$ autres. Le total vaut $(4+3(o-1))/(3o+1)=1$. Les coefficients de Fourier de cette distribution valent $1$ pour le caractère trivial et $\frac{4-3}{3o+1}=\frac1{3o+1}$ pour tous les autres : ce sont exactement les poids de $G_\psi$, et $c_n/\Lambda(n)$ est $o$ fois la proportion de la classe de $n$. Une distribution uniforme donnerait des poids nuls et ne verrait pas les $\chi_j$ ; une distribution strictement positive garantit la positivité. Pourquoi 4 : 3 plutôt qu'un autre mélange, le code ne le dit pas ⟦I⟧ : la positivité seule ne l'impose pas. Un rapport $r:1$ entre la classe neutre et les autres donnerait des coefficients $(r-1)/(r+o-1)$, positifs dès que $r>1$ ; $r=4/3$ donne $1/(3o+1)$. L'origine de ce rapport est à chercher dans la construction de l'hôte et des orbites épaisses. Notons enfin que la positivité d'une distribution sur les classes n'entraîne pas celle de ses coefficients de Fourier : c'est le calcul explicite du profil 4 : 3 qui la donne.

**Pas de compensation entre zéros.** La transformée de Mellin de $G_\psi$ est $D_\psi(s)/(s(s-1))$, à une fraction rationnelle près. Ses pôles dans $0<\operatorname{Re}s<1$ sont les zéros ρ de ζ ou de l'un des $L(s,\chi_j)$, avec le poids
$$w_\rho=m_\rho(\zeta)+\frac1{3o+1}\sum_{j=1}^{o-1}m_\rho(\chi_j)\;>\;0 .$$
Toutes les multiplicités entrent avec un signe $+$ : un zéro de l'une des fonctions ne peut pas être masqué par une autre. C'est l'idée de de la Vallée Poussin, qui combinait $\zeta(\sigma)^3|\zeta(\sigma+it)|^4|\zeta(\sigma+2it)|$ grâce à $3+4\cos\theta+\cos2\theta=2(1+\cos\theta)^2\ge0$.

### 1.4 Pourquoi une majoration suffit : l'argument de Landau

**Théorème de Landau.** Soit $f\ge0$ sur $[1,\infty)$ et $H(s)=\int_1^\infty f(y)\,y^{-s-1}dy$, d'abscisse de convergence $\sigma_c$. Alors $H$ n'a **pas** de prolongement holomorphe au voisinage du point **réel** $s=\sigma_c$. (Preuve : on développe $H$ en série de Taylor en un point réel $a>\sigma_c$. Les dérivées $(-1)^kH^{(k)}(a)=\int f(y)(\log y)^ky^{-a-1}dy$ sont positives ; si la série convergeait un peu au-delà de $\sigma_c$, on pourrait l'intervertir avec l'intégrale, qui convergerait donc au-delà de $\sigma_c$.)

**Application.** Supposons $G_\psi(y)\le y^\theta$ pour $y\ge y_0$, avec $0<\theta<1$. On pose $f(y)=y^\theta-G_\psi(y)\ge0$ pour $y\ge y_0$, et $f=0$ en deçà. Sa transformée est
$$H(s)=\frac{y_0^{\theta-s}}{s-\theta}-\int_{y_0}^\infty G_\psi(y)y^{-s-1}\,dy.$$
En utilisant la définition de $G_\psi$ et en prolongeant la transformée depuis $\operatorname{Re}s>1$, on obtient
$$H(s)=\frac{1}{s-\theta}-\frac{D_\psi(s)}{s(s-1)}+R(s)+E(s),$$
où $R$ est la fraction rationnelle venant des termes principaux et $E$ est entière (la modification sur un intervalle compact). C'est la combinaison $-D_\psi(s)/(s(s-1))+R(s)$, et non $R$ seule, qui est holomorphe en $s=1$.

Supposons par l'absurde $\sigma_c>\theta$. D'après Landau, $\sigma_c$ est une singularité, donc un pôle de $D_\psi/(s(s-1))$ : un zéro réel $\beta=\sigma_c\in(\theta,1)$. Son résidu dans $D_\psi(s)/(s(s-1))$ est $-w_\beta/(\beta(\beta-1))=w_\beta/(\beta(1-\beta))>0$. Quand $\sigma\to\beta^+$, $H(\sigma)\to-\infty$, ce qui contredit $H(\sigma)=\int f\,y^{-\sigma-1}\ge0$. Donc $\sigma_c\le\theta$ : $H$ est holomorphe sur $\operatorname{Re}s>\theta$, et donc $D_\psi$ aussi en dehors de son pôle en $s=1$. **Ni ζ ni aucun $L(s,\chi_j)$ n'a de zéro de partie réelle $>\theta$.**

**Lecture intuitive.** Imaginons un zéro réel $\beta>\theta$. Sa contribution au terme lissé est positive : $w_\beta y^\beta/[\beta(1-\beta)]$. Elle pousse naturellement vers le haut la somme que nous voulons majorer. Pour un zéro complexe, le signal oscille, et plusieurs signaux peuvent momentanément s'annuler. Ce n'est pas la positivité des coefficients de la série de Dirichlet, prise seule, qui exclut une compensation durable : le raisonnement de Landau utilise la non-négativité de $y^\theta-G_\psi(y)$ et le signe précis des résidus aux singularités réelles. Il transforme une information sur un seul côté de la courbe en une propriété d'holomorphie sur tout un demi-plan.

Il y a là un gain stratégique considérable. Si la méthode arithmétique produit naturellement une inégalité dans un seul sens, nous n'avons pas à chercher une seconde construction donnant la minoration. Nous savons maintenant quelle sorte de certificat arithmétique il faut fabriquer.

### 1.5 Sur des fenêtres seulement

Le corps auxiliaire qui sert à compter les premiers dépend de la plage d'échelles (§ 3.4). Supposons donc que l'on sache majorer $G_\psi$ sur une fenêtre, puis sur une autre, aussi loin qu'on le souhaite. Que peut faire un zéro dans les intervalles qui les séparent ? Le critère suivant donne une réponse précise.

> **Critère en fenêtres.** Fixons $\lambda>1$ et $0<\theta<1$. Si ζ ou l'un des $L(s,\chi_j)$ du niveau a un zéro de partie réelle $>\theta$, alors tout $Y$ assez grand admet un $y\in[Y,Y^\lambda]$ tel que $G_\psi(y)>y^\theta$.

Un exemple explique pourquoi la largeur de la fenêtre compte. En variable $u=\log y$, prenons $g(u)=e^{\beta u}\cos u$, avec $\theta<\beta<1$. Sa transformée de Laplace a deux pôles, en $\beta+i$ et $\beta-i$. Pourtant, après chaque $U=\pi+2\pi j$, on peut observer $g$ sur tout $[U,U+1]$ et ne voir que des valeurs négatives. La fenêtre du critère est $[U,\lambda U]$. Sa largeur $(\lambda-1)U$ grandit avec $U$, même pour $\lambda$ très proche de $1$.

**Comment regarder à l'intérieur d'une fenêtre ?** Revenons à $g(u)=G_\psi(e^u)$ et à sa transformée de Laplace $\Phi$. Dériver $k$ fois en un point réel $\sigma>2$ fait apparaître le poids $w_k(u)=u^ke^{-\sigma u}/k!$. Une fois normalisé, ce poids a pour moyenne $(k+1)/\sigma$ et pour écart-type $\sqrt{k+1}/\sigma$. Choisissons $\sigma$ assez grand en fonction de $\lambda$, puis $k=\lceil\sigma(1+\lambda)U/2\rceil$. Le centre du poids se retrouve près du milieu de la fenêtre. Sa largeur croît comme $\sqrt U$, celle de la fenêtre comme $U$. Même en tenant compte de la croissance possible de $g$ à l'extérieur, $|g(u)|\le C_0e^{2u}$, les deux queues du noyau de paramètre $\sigma-2$ décroissent assez vite.[^queues-landau]

![Le poids donné aux différentes valeurs de $\log y$ se concentre au milieu de la fenêtre lorsque $Y$ augmente. Illustration du noyau gamma ([script de la figure](tools/fig_landau.py)).](fig/landau_fenetres.svg)

Reste une difficulté de signe. Nous savons majorer $g$ dans la fenêtre, alors qu'un zéro complexe peut la faire osciller. Posons $A_k(z)=(-1)^k\Phi^{(k)}(z)/k!$. Décaler le centre de $\sigma$ à $\sigma+it$ multiplie l'intégrande par une phase de module un. L'inégalité triangulaire donne donc, **avec le même $k$ à toute hauteur $t$**,
$$
 |A_k(\sigma+it)|+\operatorname{Re} A_k(\sigma)
 \;\le\;\int_0^\infty \bigl(|g(u)|+g(u)\bigr)w_k(u)\,du .
$$
Seule la partie positive de $g$ subsiste à droite. Sur la fenêtre, la majoration $g(u)\le e^{\theta u}$ suffit donc. Avec les deux queues, on obtient, pour tout $\eta>0$ et le long de fenêtres arbitrairement éloignées, un majorant de la forme $C e^{\eta U}(\sigma-\theta)^{-k}$.

Que donnerait un pôle à droite de $\theta$ ? Dans un premier cas, on peut choisir la hauteur $t$ de façon à isoler un pôle plus proche de $\sigma+it$ que tout pôle ne l'est de $\sigma$, à distance $d<\sigma-\theta$. Son résidu donne alors le terme dominant de $A_k(\sigma+it)$, tandis que l'on peut encore majorer le terme au centre réel par l'inégalité de Cauchy. Dans l'autre cas, le pôle le plus proche de $\sigma$ est réel et son résidu est positif. C'est alors $A_k(\sigma)$ qui donne la minoration. Dans les deux cas, les estimations de Cauchy donnent à gauche au moins $a d^{-k}-O(r^{-k})$, avec $a>0$ et $0<d<r<\sigma-\theta$. En prenant $0<\eta<\log((\sigma-\theta)/d)$, on contredit le majorant précédent puisque $k\ge U\to\infty$.

[^queues-landau]: Pour retrouver le calcul, posons $\delta=\lambda-1$, $\ell=2+6/\delta$, $\sigma=\ell(1+\delta)(2+\ell)$ et $a=\sigma-2$. La majoration de Chernoff hors de $[U,\lambda U]$ est $e^{-\ell\lambda U}(a-\ell)^{-k-1}+e^{\ell U}(a+\ell)^{-k-1}$. Pour le $k$ choisi ci-dessus, elle est $O_\delta(\sigma^{-k})$.

Cette déduction utilise la croissance, le prolongement et les résidus de $\Phi$, dont les pôles sont les zéros de la famille et leurs conjugués. Dans la preuve arithmétique, $\lambda=3/2$ convient. Slijepčević souligne la forme en fenêtres de ce résultat [S]. Une autre voie, proposée dans [H], passerait par le théorème d'oscillation de Kaczorowski–Pintz.

**D'où viennent les fenêtres.** Elles ne viennent pas de cette réduction analytique, mais de la borne de Tate–Shafarevich du § 7 (a). Dans une tour cyclotomique, la longueur de Ш à la torsion $e$ est celle d'un conoyau sur le module d'Iwasawa, que le théorème de Ferrero–Washington, démontré dans la preuve formelle, dit engendré par un nombre fini $R$ d'éléments. Cette longueur est bornée tant que $e$ reste loin, pour la distance $\ell$-adique, de $R$ points ; à chaque échelle, les entiers trop proches forment un ensemble exceptionnel d'au plus $R$ éléments, et une échelle $x$ n'est admise que si aucun d'eux ne tombe dans $]x^\eta,x^{C}]$, pour deux exposants fixés $\eta<C$. Un argument de tiroirs fournit alors des fenêtres $[Y,Y^2]$ d'échelles admises (énoncés lus sur l'export ; carnet, E52). Ces deux preuves sont lues en entier (carnet, E76). Les $R$ points sont attachés aux valeurs propres d'une matrice de taille $R$ qui relève l'action du générateur de la tour ; cette matrice dépend d'un choix, et ce ne sont donc pas les zéros de la série caractéristique du module. Chacun est obtenu par compacité, comme point commun de boules $\ell$-adiques qui se rencontrent deux à deux. L'argument de tiroirs est une descente sur $R+1$ bandes d'échelles, dont chaque exposant exceptionnel rencontré coûte un facteur constant.

**Comment elles se transmettent.** Par le corps hôte. Les données arithmétiques de la construction (la paire $(q,d)$, les ensembles de places, le code) ne sont pas automorphes, mais leur existence est conditionnelle à celle d'un corps hôte. Or l'énoncé qui fournit les hôtes suppose l'énoncé de fenêtres ci-dessus, et il livre l'hôte avec sa borne de Ш : il ne donne donc des hôtes que pour les échelles d'une fenêtre $[Y,Y^{3/2}]$. Toute la construction hérite de cette restriction. Dans la réécriture de Sernau, les données correspondantes existent pour toute échelle assez grande, par quatre arguments arithmétiques élémentaires, et la borne de Ш n'intervient que plus tard, dans le théorème C (énoncés lus sur l'export ; carnet, E74).

### 1.6 Bilan

Fixons $s$ de partie réelle $\beta>1/2$. On choisit $1/2<\theta<\min(\beta,1)$, puis un seul $\varepsilon>0$ assez petit pour obtenir $G_\psi(x)\le x^\theta$ sur des fenêtres arbitrairement éloignées (§ 6.4). Le critère du § 1.5 exclut alors un zéro en $s$ pour chaque caractère du niveau $K_\psi$. Comme $\psi$ appartient à son propre niveau, on obtient la non-annulation pour chaque primitif. Le changement de module du § 1.1 donne l'énoncé pour tous les caractères de Dirichlet.

> **Bilan.** Tout se ramène à démontrer, pour chaque ψ primitif, chaque ε > 0 assez petit et chaque échelle $x$ d'une suite de fenêtres $[Y_k,Y_k^\lambda]$, $Y_k\to\infty$ :
> $$\boxed{\;G_\psi(x)\;\le\;x^{1/2+C\varepsilon}\;}$$
> C'est une **majoration unilatérale** d'une somme pondérée de $\log p$, à coefficients positifs, avec une erreur en racine carrée. Les §§ 2 à 7 ne font rien d'autre.

## 2. Le modèle réduit : Tchebychev, ou pourquoi la divisibilité renseigne sur les premiers

Les zéros ont désormais disparu de l'énoncé à démontrer. Il ne reste qu'une somme sur les nombres premiers, $G_\psi(x)$. Mais comment majorer une telle somme sans connaître précisément la distribution de ces nombres ? Une réponse, vieille de près de deux siècles, consiste à ne plus les compter directement : on les fait apparaître comme diviseurs d'un autre objet. L'argument de Tchebychev (1852) contient déjà tout le mécanisme, à une précision près.

### 2.1 Un entier, deux tailles

Soit $M$ un entier **non nul**. Sa factorisation donne une identité :
$$\sum_p v_p(M)\,\log p \;=\; \log|M| .$$
Le membre de gauche est une somme de $\log p$ : c'est le type de quantité qu'on veut majorer. Le membre de droite est une **taille** ordinaire, mesurée par la valeur absolue réelle. Pour majorer une somme de $\log p$, on cherche donc un entier non nul qui vérifie deux choses :

- **aux places finies**, il est divisible par les premiers qui nous intéressent : $v_p(M)\ge w(p)$ ;
- **à la place infinie**, on connaît sa taille : $|M|\le H$.

On en tire $\sum_p w(p)\log p\le\log H$. C'est la **formule du produit**, $\prod_v|M|_v=1$, lue en logarithmes : un nombre très divisible est grand, et la taille limite donc la divisibilité.

### 2.2 L'exemple de Tchebychev

On prend $M=\binom{2n}{n}$.

- **Places finies.** Tout premier $p\in\,]n,2n]$ divise $(2n)!$ mais pas $(n!)^2$, donc $v_p(M)=1$.
- **Place infinie.** $M$ est l'un des termes de $\sum_k\binom{2n}{k}=4^n$, donc $M\le4^n$.
- **Conclusion.** $\theta(2n)-\theta(n)=\sum_{n<p\le2n}\log p\;\le\;n\log4$.

Pour $n=10$ : $\binom{20}{10}=184\,756=2^2\cdot11\cdot13\cdot17\cdot19$, et l'on lit $\log(11\cdot13\cdot17\cdot19)\approx10{,}7\le10\log4\approx13{,}9$. On somme ensuite sur les dyadiques $x,x/2,x/4,\dots$, ce qui donne $\theta(x)\le2x\log4$ (Erdős obtient même $\theta(x)<x\log4$ en raffinant).

| $n$ | $\theta(2n)-\theta(n)$ | $\log\binom{2n}{n}$ | $n\log 4$ |
|---:|---:|---:|---:|
| 10 | 10,7 | 12,1 | 13,9 |
| 1 000 | 983,6 | 1 382,3 | 1 386,3 |
| 10⁶ | 1 000 103,5 | 1 386 286,9 | 1 386 294,4 |

*(Calculé par [`tools/modeles.py`](tools/modeles.py).)*

La majoration est juste, mais elle perd un facteur $\log4\approx1{,}39$ : c'est une erreur en $O(x)$, alors que la preuve vise $O(\sqrt x)$. D'où vient cette perte ? Ce n'est pas la borne archimédienne, qui est presque exacte : la troisième colonne colle à la quatrième, à $\tfrac12\log(\pi n)$ près (Stirling). Ce n'est pas non plus la divisibilité : Legendre donne $v_p(M)$ exactement. Ce qui perd, c'est **le profil** de la divisibilité.

### 2.3 Ce qui compte : le profil $p\mapsto v_p(M)$

Par Legendre, $v_p\binom{2n}{n}=\sum_{k\ge1}f(n/p^k)$, avec $f(t)=\lfloor2t\rfloor-2\lfloor t\rfloor$. Cette fonction vaut 1 si la partie fractionnaire de $t$ est $\ge\tfrac12$, et 0 sinon. On voulait l'indicatrice de $]n,2n]$. On obtient une **dent de scie**, qui vaut aussi 1 sur $]n/2,2n/3]$, sur $]n/3,2n/5]$, etc., et qui vaut plus pour les petits premiers :

![Profil de divisibilité de $\binom{120}{60}$ : en bleu les premiers visés, en rouge les premiers « parasites » qui divisent aussi l'objet.](fig/profil_binomial.svg)

En sommant sur $p$, on obtient l'identité de Tchebychev :
$$\log\binom{2n}{n}=\psi(2n)-\psi(n)+\psi(2n/3)-\psi(2n/4)+\psi(2n/5)-\cdots$$
L'objet ne « voit » pas $\psi(2n)-\psi(n)$ seule, mais une combinaison de sommes de premiers. Les termes en trop, les **parasites**, sont positifs dans leur ensemble. On ne peut que les jeter, et c'est là qu'on perd $0{,}39\,n$.

> **La règle de fonctionnement.** Avec un objet $M$, on majore $\sum_p v_p(M)\log p$, et rien d'autre. La qualité de la borne dépend de l'écart entre le **profil de divisibilité** $p\mapsto v_p(M)$ et le poids visé. Le programme de la preuve est de fabriquer des objets dont le profil, après normalisation et sommation, reproduit celui de Riesz avec une erreur en $x^{1/2+O(\varepsilon)}$.

**Le même calcul avec le poids de Riesz.** La formule de Legendre s'écrit aussi
$$\log\lfloor y\rfloor!=\sum_{m\le y}\Lambda(m)\Big\lfloor\frac ym\Big\rfloor .$$
Le profil de $y!$ est donc $\lfloor y/m\rfloor$, et le poids de Riesz du § 1.2 est $y/m-1$. Les deux ne diffèrent que d'une dent de scie, puisque $y/m-1<\lfloor y/m\rfloor\le y/m$. Le premier objet venu, $y!$, donne donc déjà une borne sur la somme de Riesz $S(y)$, à une erreur près **en $O(y)$**. Numériquement, $\log y!-S(y)\approx\gamma\,y$ :

| $y$ | $S(y)$ | $y\log y-(1+\gamma)y$ | $\log y!$ | $\log y!-S(y)$ | $\gamma y$ |
|---:|---:|---:|---:|---:|---:|
| 10³ | 5 332,1 | 5 330,5 | 5 912,1 | 580,1 | 577,2 |
| 10⁶ | 12 238 305,9 | 12 238 294,9 | 12 815 518,4 | 577 212,5 | 577 215,7 |

La deuxième colonne est le terme principal qu'on retranche pour définir $G$ (§ 1.2). La factorielle donne $G(y)\le\gamma y+O(\log y)$, et la preuve doit obtenir $G(y)\le y^{1/2+\varepsilon}$. Ce n'est pas qu'une analogie ⟦I⟧ : au § 3, le gain de divisibilité du Théorème A vient précisément de la factorielle $a!$ dans $D^af(0)=a!\cdot\mathrm{coeff}_a(f)$.

### Atelier 1. Quel profil faut-il réellement obtenir ?

Dans le tableau du § 2.3, la différence entre $\log y!$ et $S(y)$ est proche de $\gamma y$. Ce nombre n'est pas une erreur d'arrondi informatique. Pour un entier $y$,

$$\log y!-S(y)=\sum_{n\le y}\Lambda(n)\big(1-\{y/n\}\big),$$

où $\{t\}=t-\lfloor t\rfloor$. Chaque écart appartient à $]0,1]$. La majoration triviale de la somme est $\psi(y)$, d'ordre $y$. Voilà exactement le type d'obstacle qui nous intéresse : un petit défaut local répété sur une grande famille de premiers peut dominer complètement la fluctuation que l'on recherche.

Pour la suite, fixons un exemple numérique volontairement minuscule : $x=81$ et le premier $p=3$. Dans $S(81)$, les puissances $3,9,27,81$ portent respectivement les poids $26,8,2,0$. La contribution du premier 3 est donc $36\log3$. Dans $81!$, Legendre donne au contraire $27+9+3+1=40$. La différence, $4\log3$, est la perte due à ce seul premier. Nous allons retrouver 3 au § 3, puis au § 4 dans un modèle de composition, et au § 5 dans un calcul de covolume.

Cet exemple suggère de changer de stratégie. Plutôt que de chercher des entiers ayant d'emblée toutes les valuations nécessaires, cherchons une opération qui fournit la bonne *forme fonctionnelle* $a/p^e$, puis un moyen d'en retrancher un seuil. Pour $a=bx$, l'identité

$$\left(\frac{a}{p^e}-b\right)_+=b\left(\frac{x}{p^e}-1\right)_+$$

explique pourquoi un facteur d'échelle $b$ sera utile. Le premier problème est d'obtenir les gains bruts ; le second, de disposer de poids qui réalisent la troncature. L'un sans l'autre ne suffit pas. Nous venons de passer d'une question sur les premiers à une question de construction.

### 2.4 Trois contre-exemples : ce que l'objet doit vérifier

| Objet | Ce qui ne va pas | Exigence correspondante dans la preuve |
|---|---|---|
| $M=0$ | Il est divisible par tout et sa taille est nulle, mais l'identité $\sum v_p\log p=\log\lvert M\rvert$ n'a plus de sens | **Non-nullité.** Dans la méthode des pentes de Bost (§ 5), l'application $\varphi$ doit être injective. Dans la preuve, ce rôle revient à la quasi-orthogonalité des périodes ⟦I⟧ (§ 5.4) |
| $M=2^N$ | Il est énorme en 2 et muet ailleurs | **Le profil doit suivre le poids**, premier par premier : c'est l'alignement des poids du § 4.3 |
| $M=\operatorname{ppcm}(1,\dots,y)=e^{\psi(y)}$ | Son profil est parfait, mais on ne connaît sa taille que si l'on connaît déjà les premiers : la borne est une tautologie | **La taille archimédienne doit se calculer sans les premiers** : par l'analyse (Stirling) ou par la géométrie (volumes, masses de Siegel). C'est la question 4, au § 5 |

Un quatrième point vaut pour tout objet. La divisibilité donne $v_p(M)\ge w(p)$, une inégalité, et donc seulement une majoration de la somme de premiers. Chez Tchebychev, la minoration $\psi(2n)\ge n\log4-\log(2n+1)$ demande un autre argument : $\binom{2n}{n}$ divise $\operatorname{ppcm}(1,\dots,2n)$. C'est pour cela que le § 1 a tant travaillé à **se passer de minoration** (Landau, § 1.4). La réduction analytique et le mécanisme arithmétique sont ajustés l'un à l'autre : le second ne produit que ce que le premier sait utiliser.

### 2.5 Le même schéma dans la preuve

![Le modèle de Tchebychev et la preuve d'Alpöge ont la même architecture. Seule change la précision du profil de divisibilité.](fig/modele_reduit.svg)

| Tchebychev | Alpöge |
|---|---|
| Un entier $\binom{2n}{n}$ | Un **réseau** de formes automorphes : beaucoup d'entiers à la fois, ses périodes |
| $v_p$ par Legendre | $v_p\ge\sum_{j=1}^m\mathrm{gain}_j(p)-\text{pertes}$ : Théorème A, itéré le long de la chaîne |
| $\binom{2n}{n}\le4^n$ | Inégalité de pentes, avec des volumes exacts (§ 5.4) |
| $\log M=\sum v_p\log p$ | Une différence de pentes est une somme de $\log p$ |
| Profil en dent de scie, perte $O(x)$ | Profil aligné sur le poids de Riesz, perte $O(\sqrt x)$ |

Pourquoi un réseau, et pas un seul entier ? Un entier fournit une inégalité. Un réseau de rang $r$ en fournit $r$, moyennées par la pente, et permet de **diviser** par un idéal tout en restant entier (§ 5.4) ⟦I⟧. Le rang, noté $k$ au § 6.2 où $k\ge x^{3/2-\varepsilon}$, mesure la quantité d'information qu'il faut accumuler pour gagner le facteur $\sqrt x$.

**Ce que cela coûte.** Dans la preuve formelle, tout ce paragraphe, c'est-à-dire la formule du produit, la division des réseaux et le calcul des pentes, pèse environ 0,1 % du volume. Le principe est peu coûteux. Ce qui coûte, ce sont les trois exigences du § 2.4. La non-nullité passe par la quasi-orthogonalité (théorème S) et par la fabrication des familles. La taille calculable sans les premiers passe par le covolume. Le profil juste passe par les gains et par la division, qu'alimentent les représentations galoisiennes et les groupes de Tate–Shafarevich.

> **Réponse à la question 1.** Un entier non nul ne peut pas être à la fois très divisible et petit : $\sum_pv_p(M)\log p=\log|M|$. Si l'on connaît sa taille sans connaître les premiers, et si son profil de divisibilité suit le poids voulu, on majore la somme de premiers. Tchebychev le fait avec $\binom{2n}{n}$, à $O(x)$ près, parce que le profil est une dent de scie. La preuve le fait à $x^{1/2+O(\varepsilon)}$ près sur des fenêtres, parce que son profil est aligné, mais aussi parce que l'objet est non dégénéré et que son budget archimédien est exact : l'alignement seul ne suffit pas. Les questions 2 et 3 expliquent d'où vient ce profil.

## 3. Pourquoi la multiplication complexe donne la divisibilité voulue

Nous savons maintenant ce que nous cherchons : un objet non nul dont le profil de divisibilité $m\mapsto v(m)$ épouse le poids de Riesz $(y/m-1)_+$, mais dont la taille se calcule indépendamment des nombres premiers. La factorielle $y!$, de profil $\lfloor y/m\rfloor$, possède presque ces deux propriétés. Mais elle est rigide : on ne peut ni la multiplier en familles, ni la faire vivre sur un réseau, ni l'itérer. Il faudrait pouvoir retrouver son arithmétique dans un objet plus souple, de nature géométrique. Or il existe une opération élémentaire qui produit des factorielles, la dérivation :
$$D^af(0)=a!\cdot\mathrm{coeff}_a(f).$$
Si $f$ est à coefficients entiers, sa dérivée $a$-ième est divisible par $a!$. On obtient Legendre gratuitement : $v_p\ge a/(p-1)$, à $O(\log a)$ près. Il reste une question, qui décide de tout : **dans quelle coordonnée dérive-t-on ?**

### 3.1 Le problème de la coordonnée

Pourquoi a-t-on besoin de courbes elliptiques, si la divisibilité est gratuite ? Parce que la coordonnée dans laquelle $f$ est entière n'est pas forcément celle dans laquelle on doit la dériver.

Prenons une situation familière. La multiplication de deux nombres voisins de 1 s'écrit, après avoir retranché 1,

$$F(X,Y)=X+Y+XY.$$

Cette loi de groupe, écrite sous forme de série entière au voisinage de son neutre, est un *groupe formel*. Elle respecte l'associativité, l'élément neutre et l'inverse, non seulement pour les nombres mais comme identité entre séries. Le logarithme formel $\log_F(X)=\log(1+X)$ transforme cette loi en addition :

$$\log_F(F(X,Y))=\log_F(X)+\log_F(Y).$$

La coordonnée additive $z=\log_F(X)$ permet de dériver suivant une direction naturelle, et l'inverse s'écrit $X=\exp_F(z)=e^z-1$. Mais les coefficients $1/a!$ introduisent exactement les dénominateurs que l'on espérait gagner ! Pour $f(X)=X$, on a $D^a f(\exp_F(z))|_{z=0}=1$ pour tout $a\ge1$. Aucun facteur $p$ n'a survécu. Même une fonction parfaitement entière en $X$ peut donc n'apporter aucune divisibilité après linéarisation.

Les courbes elliptiques possèdent aussi une loi de groupe. Au voisinage du point à l'infini, on peut choisir un paramètre local (par exemple $t=-x/y$ pour une équation de Weierstrass) et exprimer l'addition par une série $F(X,Y)$. La série $[p]_F(X)$, obtenue en additionnant $X$ à lui-même $p$ fois, commence modulo $p$ en degré $p^h$ pour une certaine hauteur $h$. À bonne réduction, une courbe elliptique est ordinaire si $h=1$ et supersingulière si $h=2$.

Dans le modèle particulier de hauteur 2 étudié ici, on peut travailler avec un logarithme $p$-typique de la forme

$$\log_F(X)=\sum_{e\ge0}\frac{(-1)^eX^{p^{2e}}}{p^e}.$$

Le terme de degré $p^{2e}$ a un dénominateur de valuation $e$, et non $2e$. Le logarithme de hauteur 2 est beaucoup plus lacunaire que le logarithme multiplicatif. L'idée est que le coût de la linéarisation peut alors être inférieur au gain de la factorielle. Ce n'est pas une propriété automatique de toute série de hauteur 2 : la coordonnée choisie, l'intégralité et la renormalisation interviennent dans le résultat réel.

| Groupe formel | Logarithme modèle | Ce que l'exemple $f(X)=X$ montre |
|---|---|---|
| Additif | $X$ | $D^aX=0$ pour $a>1$ ; pour une série entière générale, le gain de Legendre est garanti |
| Multiplicatif, hauteur 1 | $\log(1+X)$ | $D^a(e^z-1)|_{z=0}=1$ pour $a\ge1$ |
| Modèle de hauteur 2 | $\sum_e(-1)^e X^{p^{2e}}/p^e$ | Si le coût par degré est borné par $1/(p^2-1)$, il reste au moins $ap/(p^2-1)-O(\log a)$ |

Reste un problème : comment assurer le cas favorable pour un grand ensemble de premiers ? Une courbe à multiplication complexe par un corps quadratique imaginaire $K$ est supersingulière aux premiers de bonne réduction inertes dans $K$. La multiplication complexe fournit ainsi une sélection arithmétique de premiers, décrite par un caractère quadratique. Il est temps d'en voir un exemple entièrement calculable.

### 3.2 Le calcul sur $y^2=x^3-x$

La courbe $y^2=x^3-x$ a multiplication complexe par $\mathbb Z[i]$, via $(x,y)\mapsto(-x,iy)$. Les premiers inertes dans $\mathbb Q(i)$ sont les $p\equiv3\pmod4$. On peut voir directement pourquoi ils sont supersinguliers.

Pour $p$ impair, la réduction est bonne. Si $\chi_p$ désigne le symbole de Legendre (avec $\chi_p(0)=0$), le nombre de solutions en $y$ de $y^2=x^3-x$ est $1+\chi_p(x^3-x)$. D'où

$$\#E(\mathbb F_p)=p+1+\sum_{x\in\mathbb F_p}\chi_p(x^3-x).$$

Lorsque $p\equiv3\pmod4$, $\chi_p(-1)=-1$ et $(-x)^3-(-x)=-(x^3-x)$. Les contributions de $x$ et de $-x$ se compensent exactement. Il ne reste que $p+1$. Nous venons de démontrer, sur cet exemple, la conséquence de la multiplication complexe que l'on utilise ensuite. Pour $p\equiv1\pmod4$, la même involution ne fait plus disparaître la somme.

Le comptage confirme :

| $p$ | 3 | 5 | 7 | 11 | 13 | 17 | 19 | 23 | 29 |
|---|---|---|---|---|---|---|---|---|---|
| $p \bmod 4$ | 3 | 1 | 3 | 3 | 1 | 1 | 3 | 3 | 1 |
| $\#E(\mathbb F_p)$ | 4 | 8 | 8 | 12 | 8 | 16 | 20 | 24 | 40 |
| $a_p=p+1-\#E$ | **0** | −2 | **0** | **0** | 6 | 2 | **0** | **0** | −10 |

![Une courbe, deux lectures : à gauche, la géométrie réelle qui conduit aux périodes ; à droite, les points de la réduction modulo 7, auxquels il faut ajouter le point à l'infini. L'involution x ↦ −x explique pourquoi le nombre total vaut 8.](fig/courbe_deux_lectures.svg)

Pour $p$ inerte, $a_p=0$ : le Frobenius vérifie $F^2-a_pF+p=0$, donc $F^2=-p$. **Deux applications du Frobenius coûtent un facteur $p$.** C'est toute la supersingularité. Sur les coefficients $a_n$ de la fonction L de la courbe, la récurrence $a_{p^{k+1}}=a_pa_{p^k}-p\,a_{p^{k-1}}$ donne alors $a_{p^{2e}}=(-p)^e$ et $a_{p^{2e+1}}=0$. Un théorème de Honda (1968 [Ho] ; voir aussi [Haz]) dit que le groupe formel de $E$ est strictement isomorphe sur ℤ à celui dont le logarithme est $\sum_na_n\,t^n/n$ : le calcul qui suit porte donc bien sur la courbe elle-même. Le coefficient de $t^{p^{2e}}$ vaut donc $(-p)^e/p^{2e}=(-1)^e/p^e$ : c'est la hauteur 2. Pour $p$ décomposé, $a_p$ est inversible modulo $p$, $a_{p^e}$ est une unité $p$-adique, le coefficient de $t^{p^e}$ est en $1/p^e$, et l'on retombe sur la hauteur 1.

On inverse ce logarithme, avec des fractions exactes, et l'on calcule les valuations des dérivées de $\exp_E$ en 0 ([`tools/modeles.py`](tools/modeles.py)) :

| $a$ | 9 | 25 | 49 | 81 | 121 | 161 |
|---|---:|---:|---:|---:|---:|---:|
| $v_3(a!)$ (Legendre) | 4 | 10 | 22 | 40 | 58 | 76 |
| $v_3(D^a\exp_E(0))$, $p=3$ inerte | 3 | 9 | 18 | 30 | 45 | 61 |
| $a\cdot3/8$ | 3,4 | 9,4 | 18,4 | 30,4 | 45,4 | 60,4 |
| $v_5(D^a\exp_E(0))$, $p=5$ décomposé | 0 | 0 | 0 | 0 | 0 | 0 |

![Part du gain de Legendre conservée après le changement de coordonnée, pour $y^2=x^3-x$. Les tirets indiquent le taux de référence $p/(p+1)$, que les valeurs observées peuvent dépasser ponctuellement.](fig/part_legendre.svg)

Le contraste est total. Pour un premier inerte, la minoration garantit asymptotiquement la fraction $\frac{p/(p^2-1)}{1/(p-1)}=\frac p{p+1}$ du gain de Legendre (3/4 pour $p=3$, 7/8 pour $p=7$), à une perte $O(\log a)$ près ; les valeurs calculées peuvent la dépasser ponctuellement. Pour les premiers décomposés 5 et 13, la valuation observée est nulle pour tous les ordres impairs calculés, $a\le161$ (les coefficients d'ordre pair de l'exponentielle formelle sont nuls, puisque le logarithme est impair, et leur valuation vaut $+\infty$) : en réduction ordinaire, le calcul des dénominateurs ne garantit aucun gain, et ici il n'y en a aucun.

![La chaîne causale, pour un premier inerte et pour un premier décomposé.](fig/chaine_cm.svg)

**Ce qui est soustrait dans le modèle des taux.** Legendre compte les multiples de $p$, puis de $p^2$, de $p^3$, etc. :
$$\frac a{p-1}=\frac ap+\frac a{p^2}+\frac a{p^3}+\cdots$$
Le majorant du coût de hauteur 2 vaut $\frac a{p^2-1}=\frac a{p^2}+\frac a{p^4}+\cdots$ : ce sont **les couches paires**. Il reste les couches impaires :
$$v_p\big(D^a\exp_F(0)\big)\gtrsim\frac ap+\frac a{p^3}+\frac a{p^5}+\cdots=a\,\frac{p}{p^2-1}.$$

### 3.3 Le profil obtenu, et pourquoi c'est le bon

On lit ce gain sur les puissances de premiers $m=p^e$, comme pour le poids de Riesz du § 1.2. L'objet gagne $a/m$ en $m=p^e$ si $p$ est inerte et $e$ impair, et rien sinon. Or, pour un caractère quadratique $\chi_{-d}$ attaché au corps CM $K=\mathbb Q(\sqrt{-d})$ et pour $p\nmid d$,
$$\frac{1-\chi_{-d}(p^e)}2=\begin{cases}1&\text{si }p\text{ est inerte et }e\text{ impair},\\0&\text{sinon.}\end{cases}$$
C'est exactement la même condition. Le profil fourni par la multiplication complexe est donc
$$m\;\longmapsto\;\frac am\cdot\frac{1-\chi_{-d}(m)}2 ,$$
c'est-à-dire le profil de Legendre, celui de $y!$ au § 2.3, restreint par un caractère quadratique. Avec $a\leftrightarrow y$, ce que l'objet permet de majorer est
$$\sum_m\Lambda(m)\Big(\frac ym-1\Big)_+\frac{1-\chi_{-d}(m)}2=\tfrac12\,S(y,1)-\tfrac12\,S(y,\chi_{-d}).$$
**La multiplication complexe donne le bon profil, sur la moitié des premiers, et cette moitié est découpée par un caractère.**

**Le premier ramifié.** Dans la preuve, $d$ est premier (§ 3.4). Alors le seul premier où $\chi_{-d}$ s'annule est $p=d$ : là, $\frac{1-\chi_{-d}(d^e)}2=\frac12$, ni 0 ni 1. Le membre de gauche contient donc aussi la demi-contribution $\frac12\log d\sum_{e\ge1}(y/d^e-1)_+\le\frac{y\log d}{2(d-1)}$, qui n'est pas un comptage d'inertie. L'identité de droite reste exacte sur tous les entiers ; seule son interprétation demande d'exclure $p=d$. Dans la preuve, ce terme disparaît : la part de $d$ est nulle dès que toutes les échelles restent sous $d$, c'est-à-dire dès qu'un même entier $N<d$ majore les quotients $a/w(\rho)$ de l'ordre de dérivation par les seuils (§ 3.4). Les autres premiers exceptionnels (2, $q$ et les facteurs d'un module auxiliaire $Q_S$, premier à $qd$, dont tout facteur impair $\ell$ vérifie $\left(\frac{-d}\ell\right)=1$) sont décomposés dans $\mathbb Q(\sqrt{-d})$ : le facteur y vaut 0, et ils ne comptent pas.

### Atelier 2. Suivre le premier 3

Reprenons $x=81$ et choisissons, uniquement pour illustrer le mécanisme, $b=3$, $a=bx=243$. La courbe précédente est supersingulière en 3. Le gain brut de type hauteur 2 est porté par les puissances impaires. Si nous pouvions fixer le seuil à $b$, il nous resterait :

| $p^e$ | $a/p^e$ | $(a/p^e-b)_+$ | Gain retenu ($e$ impair) |
|---:|---:|---:|---:|
| 3 | 81 | 78 | 78 |
| 9 | 27 | 24 | 0 |
| 27 | 9 | 6 | 6 |
| 81 | 3 | 0 | 0 |
| 243 | 1 | 0 | 0 |

![Le gain brut et son profil tronqué au seuil b=3. Seules les couches impaires non nulles contribuent dans ce modèle.](fig/poids_3.svg)

Le total vaut $84$, soit exactement $3(26+2)$. Divisé par $b$, c'est la partie impaire de la contribution de 3 à la somme de Riesz $S(81)$ de l'atelier 1. Les autres puissances ne sont pas vues par cette courbe ; le caractère quadratique encode cette sélection. Ce n'est pas encore une valuation effectivement obtenue par un opérateur de la preuve : nous n'avons pas démontré que le seuil voulu puisse être réalisé. Nous avons seulement identifié l'expression que doit produire la construction locale.

L'intérêt de la multiplication complexe devient alors plus concret. Elle fournit une règle de sélection uniforme en $p$, et ses gains sont de la forme $a/p^e$ dont nous avons besoin. Le défaut — seuls certains premiers et certaines puissances apparaissent — a lui-même une structure de caractère. On peut donc espérer le traiter par l'orthogonalité et par une moyenne sur les corps, plutôt que de corriger chaque premier individuellement.

### 3.4 Le prix à payer : un caractère parasite, que l'on moyenne

Nous savons maintenant ce qui manque : le profil sélectionné par $K$ contient la moitié de la somme non tordue et une moitié tordue. Pour le caractère non trivial $\chi_{-d}$, la somme brute $S(y,\chi_{-d})$ comporte en général un terme linéaire, $-yL'(1,\chi_{-d})/L(1,\chi_{-d})$. C'est le reste centré $g(y,\chi_{-d})$ qu'il faut maîtriser à l'échelle voulue, conjointement avec les termes principaux et les places ramifiées.

Avec un corps fixé, par exemple $\mathbb Q(i)$, ce contrôle reviendrait à une autre difficulté de type GRH. Il serait circulaire de le postuler. Mais nous n'avons pas besoin du même corps pour toutes les échelles, grâce au critère en fenêtres du § 1.5.

Pour comprendre le changement de perspective, imaginons des signes indépendants $\epsilon_p\in\{\pm1\}$ et une somme $\sum_{p\le y}c_p\epsilon_p$. Sa moyenne est nulle et sa variance vaut $\sum_pc_p^2$. Une estimation de second moment donne donc beaucoup de choix pour lesquels la somme est petite relativement à sa borne triviale. Dans le problème réel, les caractères quadratiques ne sont pas des signes indépendants, et la moyenne doit contrôler des familles de sommes lissées, des termes principaux et une plage entière d'échelles. Le grand crible remplace l'indépendance fictive par des estimations effectives. Le modèle ne prouve aucune de ces estimations ; il explique pourquoi l'on fait varier $d$ plutôt que d'affronter un caractère fixé.

La preuve dispose de familles gigantesques devant les échelles et d'un choix inconditionnel des paramètres sur une plage $[Y,Y^A]$. Deux théorèmes de la preuve formelle disent précisément ceci : pour tout $\eta>0$, une proportion au moins $1-\eta$ des premiers $q\equiv3\pmod8$ de $]e^{z/2},e^z]$, $z=Y^{\varepsilon/5}$, puis des premiers $d\equiv7\pmod{16}$ de $]e^{z'/2},e^{z'}]$, $z'\asymp z\log^2Y$, avec $q\prod_{3\le p\le z}p\mid d+1$ (cette divisibilité force $\left(\frac{-d}p\right)=1$ pour tout premier impair $p\le z$ et $\left(\frac{-d}q\right)=1$ : c'est là que naissent les conditions de l'hôte), sont **bons** au sens de trois conditions : pour chaque caractère primitif ψ issu des torsions par $\left(\frac\cdot q\right)$ et $\left(\frac\cdot d\right)$, pas de zéro dans le rectangle $\operatorname{Re}s>1-\frac1{400}$, $|\operatorname{Im}s|\le Q$ (où $Q=N_0e^{z}$, $N_0$ étant un module fixé), $|L'/L(1,\psi)|\le C\log Y$, et $|G_\psi(y)|\le y^{1/2+\tau}$ pour *tout* $y$ de la fenêtre $[Y,X]$, $X\le Y^K$ ($G_\psi$ désigne ici la somme centrée du seul caractère ψ, au sens du § 1.2, et non la combinaison du niveau du § 1.3). Les paramètres $\tau>0$ et $K\ge1$ sont arbitraires et fixés avant $Y$ ; $C$ est une constante absolue. C'est une borne uniforme sur toute la fenêtre, pour la somme *centrée* $G_\psi$, non pour la somme brute. Elle vient d'une moyenne quadratique de type grand crible, d'une estimation de densité de zéros et du théorème de Siegel ($\beta\le1-c\,q^{-\varepsilon}$ pour un caractère réel non trivial), dont la constante est classiquement ineffective.

**L'hôte réel.** Le choix de la paire ne suffit pas : la preuve doit aussi voir les $\chi_j$ de $K_\psi$ (§ 1.1) et garder des coefficients positifs (§ 1.3). À l'échelle $x$, elle prend une paire $(q,d)$ bonne au sens précédent, puis un corps CM abélien
$$E\subset\mathbb Q(\zeta_{Q_Sqd}),\qquad\sqrt{-q},\sqrt{-d}\in E,\qquad[E:\mathbb Q]\approx x^{2+8\varepsilon},$$
qui contient le corps découpé par ψ. Plus précisément, $[E:\mathbb Q]=4\,c\,2^e$ avec $x^{2+8\varepsilon}\le c\,2^e\le2x^{2+8\varepsilon}$. Les premiers inertes dans $\mathbb Q(\sqrt{-d})$ y sont pondérés selon leur classe de Frobenius. Par orthogonalité, on retrouve exactement $G_\psi(x)$, avec le poids $1/(3o+1)$ du § 1.3, plus des parasites, qui sont des torsions par $(q/\cdot)$, $(d/\cdot)$ et leur produit, neutralisés par le choix en moyenne de $(q,d)$. C'est **le même corps** $E$ qui porte la borne de Tate–Shafarevich du § 7 (a).

**Les conditions exactes** de l'hôte (la paire, les petits premiers décomposés, la structure galoisienne, l'ensemble exceptionnel $S$, les sommes tronquées) sont transcrites dans l'article (annexe technique). Ce qu'il faut en retenir tient en un énoncé de théorie de Galois et en un choix de seuils, que l'on écrit ici dans le cas de ζ, d'après Adriazola [Ad, §§ 4–5].

**Le cas de ζ, écrit en entier.** Soit $n=2^e$ la plus petite puissance de 2 au moins égale à $x^{2+8\varepsilon}$, $M=4n$ et $K_e=\mathbb Q(\zeta_M+\zeta_M^{-1})$. On pose
$$E=K_e(\sqrt{-d},\sqrt{-q}),\qquad \mathrm{Gal}(E/\mathbb Q)=(\mathbb Z/2)^2\times H,\qquad H=(\mathbb Z/M)^\times/\{\pm1\},$$
où $H$ est cyclique d'ordre $n$, engendré par 5. Un élément $(i,j,h)$ agit sur $\sqrt{-d}$ par $(-1)^i$ et sur $\sqrt{-q}$ par $(-1)^j$ ; la conjugaison complexe est $(1,1,0)$. Les plongements qui fixent $\sqrt{-d}$ forment un type CM $\Phi=\{(0,j,h)\}$, de cardinal $f=2n$. Pour $p\nmid Mqd$, le Frobenius est $(i,j,[p])$ avec $(-1)^i=\chi_{-d}(p)$ : **sa puissance $k$-ième sort de Φ exactement quand $p$ est inerte dans $\mathbb Q(\sqrt{-d})$ et $k$ impair.** La sélection « premiers inertes, couches impaires » du § 3.3 se lit donc sur une coordonnée d'un groupe de Galois. Les premiers 2 et $q$ restent dans Φ à toutes les puissances, puisque $-d\equiv1$ modulo 8 et modulo $q$ ; en $d$, l'inertie $\{0,(1,0,0)\}$ place la moitié de chaque classe hors de Φ, et c'est le demi-terme ramifié du § 3.3.

**Places épaisses, places minces : comment la somme isole l'échelle $x$.** On note $T\subset H$ l'ensemble des colonnes, $T_2\subset H$ l'ensemble qui repère les places épaisses et $u_0\in H$ un décalage de ces places. Chaque place $\rho\in\Phi$ porte un seuil $w(\rho)>0$, que le § 4.3 appellera un nœud. Une colonne $t\in H$, de poids $a_t$, transporte le complémentaire de Φ sur Φ par $p_t(1,j,h)=(0,j+1,h+t)$, et la somme de premiers attachée à la colonne est
$$S_t=2\sum_{g\notin\Phi}\ \sum_{r=p^k}\Lambda(r)\,\mu_r(g)\Big(\frac{a_t}{r}-w(p_tg)\Big)_+,$$
où $\mu_r(g)$ est la probabilité que $k\sigma_p$ tombe sur $g$ (0 ou 1 hors de la ramification). Le plongement $g$ échantillonne donc une somme de Riesz **à l'échelle $y=a_t/w(p_tg)$**. Tout repose sur deux tailles de seuils, avec $b=e^{x^\varepsilon}$, $a_t\approx xb$ et $Z=e^{x^{\varepsilon/3}}$ :

- aux places **épaisses** $(0,1,s)$, $s\in T_2+u_0$, le seuil vaut $b$ à un facteur $1+x^{-2}$ près : l'échelle est $y=x$ à $2/x$ près, celle que l'on vise ;
- aux places **minces**, toutes les autres, le seuil est au plus $2xb/Z$ : l'échelle dépasse $Z/3$. À une telle hauteur, la somme centrée de chaque caractère de $E$ est au plus $y\,e^{-x^{\varepsilon/8}}$, par la région sans zéro classique (le logarithme des conducteurs, $\ll x^{\varepsilon/5}\log^2x$, est minuscule devant $\log y$) et par l'exclusion des zéros réels que fournit le choix de $(q,d)$.

Les places minces ne contribuent donc qu'au terme principal, et seules les places épaisses voient les fluctuations. Les échelles étranges de la construction s'expliquent ainsi : $b=e^{x^\varepsilon}$ n'a pas de sens arithmétique propre, il sert à séparer les deux régimes. Après orthogonalité sur $H$, l'excès $D_{u_0}$ de la somme sur son terme principal, pour un décalage $u_0\in H$ des places épaisses, vaut [Ad, proposition 5.2]
$$\frac{D_{u_0}}{Q}=G(x)+G_{\chi_{-q}}(x)-G_{\chi_{-d}}(x)-G_{\chi_{-q}\chi_{-d}}(x)+o(1),\qquad Q=\tfrac12\,n_T\,m\,b\,\delta_2,$$
où $\delta_2=|T_2|/n$ est la densité des places épaisses, $n_T$ le nombre de colonnes et $m$ la longueur de la chaîne du § 4. Les trois parasites sont au plus $x^{1/2+\varepsilon}$ par le choix de la paire, d'où $G(x)\le D_{u_0}/Q+3x^{1/2+\varepsilon}+o(1)$. Les colonnes sont tirées au hasard, chaque $t\in H$ avec probabilité $x^{-\varepsilon/8}$ : une borne de Chernoff montre que tous les translatés $T_2+s$ rencontrent $T$ dans la même proportion, à une erreur relative $O(\sqrt{\log n/(x^{-\varepsilon/8}|T_2|)})$ près, de sorte que le choix du décalage ne biaise pas l'échantillon. Le facteur $\delta_2/2$ et la borne $n_T\ge n\,x^{-\varepsilon/8}/2$ resserviront au § 6. Cette réduction est démontrée en entier dans [Ad, partie I] pour ζ. Pour un caractère ψ général, le groupe contient en plus le corps découpé par ψ, et l'échantillonnage suit le profil 4 : 3 du § 1.3 : c'est le cas général de la preuve.

**Lecture ⟦I⟧.**

- Φ est l'ensemble des plongements qui fixent $\sqrt{-d}$ ; les congruences s'expliquent alors en partie : $d\equiv7\pmod8$ rend 2 décomposé dans $\mathbb Q(\sqrt{-d})$, et $\left(\frac{-d}q\right)=1$ rend $q$ décomposé.
- La condition sur les petits premiers garantit qu'**aucun premier inerte n'est plus petit que $Y^{\varepsilon/5}$**. Or les pertes par premier ($\mathrm{flG}(p)$, en $\log_pa$) et les bornes de gain ($4|TT|a/p$) se dégradent pour les petits $p$.
- Cette condition n'est satisfaite que par une proportion d'environ $2^{-\pi(Y^{\varepsilon/5})}$ des $d$, ce qui explique la taille $\exp(Y^{\varepsilon/5})$ de la famille.

Le rôle précis de $q\equiv3\pmod8$ et du raffinement modulo 16 reste ouvert. Ces conditions sont consommées par la construction de l'hôte, par la borne de Ш (`vwinAt_of_joint`) et par le traitement des parasites (`CharacterBoxes`).

### 3.5 Dans la preuve : le Théorème A

Le calcul du § 3.2 se fait sur une courbe elliptique. La preuve fait le même calcul pour une **série thêta** de réseau hermitien, en un point CM d'une variété de Shimura unitaire, en coordonnées de groupe formel :

> **Théorème A** (forme simplifiée). Soit $\Theta$ une série thêta, renormalisée par une exponentielle convenable, en coordonnées de groupe formel au point CM. Pour $p$ inerte,
> $$v_p\big(D^{a}\Theta(0)\big)\;\ge\;a\cdot\frac{p}{p^2-1}\;-\;O(\log a)=a\Big(\frac1p+\frac1{p^3}+\cdots\Big)-O(\log a).$$

C'est la phrase de la note : « $D^a\,\Omega\cdot\theta(0)$ is divisible by $p^{a/p+a/p^3+\cdots-O(\log a)}$ ». Le § 3.1 explique une observation de Rubinstein [R2]. Sur la série thêta naïve de ℤ[i], dérivée dans la coordonnée analytique, il ne retrouve pas cet exposant (il trouve 6, 2 et 1 pour $p=3$, 7, 11). Le gain n'existe que pour l'objet **renormalisé, en coordonnée de groupe formel** : c'est le changement de coordonnée qui décide de ce qui reste de $a!$.

**Pourquoi un point CM.** Une série thêta encode des données d'un réseau, mais on souhaite en extraire des valeurs et des dérivées qui vivent dans des structures arithmétiques. Un point CM est un point de l'espace de modules représentant une variété abélienne à multiplication complexe. Ses endomorphismes et ses réductions imposent de fortes contraintes à la géométrie locale. Il permet donc de relier une fonction analytique à une série entière dans une coordonnée formelle, où les valuations ont un sens. Le passage au cas de grand rang, les renormalisations et les conditions de Frobenius sont précisément ce que réalise le Théorème A ; il serait trompeur de considérer le calcul de la courbe elliptique comme sa preuve.

**La preuve du Théorème A** se fait en trois temps.

1. **Point générique.** Les coefficients à borner sont des polynômes en les coordonnées d'un « repère » de directions de dérivation. On les évalue en un point **résiduellement générique**, où la valeur absolue d'un polynôme est égale à sa **norme de Gauss**, le maximum de ses coefficients.
2. **Réduction à un monôme.** Le jet s'exprime par des mineurs des dérivées de $\Theta$. On se ramène à un seul multi-indice $\kappa$, c'est-à-dire à $|\kappa!\cdot\mathrm{coeff}_\kappa|$.
3. **Borne pour un monôme.** On combine l'intégralité de la série de départ, l'inverse du logarithme formel et la borne $\rho(p)=1/(p^2-1)$ par degré pour l'exponentielle de renormalisation (lemme « S »). Cette borne repose sur le **lemme de Dwork**, démontré dans le projet. Soit $p$ un premier impair, $W$ l'anneau non ramifié, $K_0$ son corps des fractions et σ le Frobenius de $K_0$, que l'on fait agir sur les coefficients. Pour une série formelle $P$ en $n$ variables, à coefficients dans $K_0$ et sans terme constant, $\exp(P)$ est à coefficients dans $W$ si et seulement si $P^{\sigma}(X_1^p,\dots,X_n^p)-pP\in pW[[X]]$. Pour $P=X$, on retrouve que $e^X$ n'est pas entière, et c'est le cas multiplicatif du § 3.1. Une condition de quasi-orthogonalité tordue par Frobenius, $\sum_a x_a^{p^{j}}x'_a\equiv0\pmod p$, porte sur les vecteurs du repère. L'étiquetage des décalages impairs $j$ avec $p^j\le a$ coûte $O(\log a)$, et c'est la perte logarithmique.

**Les hypothèses exactes du Théorème A.** La hauteur 2 ne suffit pas à elle seule. L'énoncé exact suppose $p\ge3$, une extension non ramifiée de degré pair (noté $d$ dans l'énoncé, sans rapport avec le premier $d$ de l'hôte), des coordonnées de groupe formel données par l'inverse $g$ du logarithme formel ($g\circ\log=X$), une série $U$ entière dans ces coordonnées, une exponentielle de renormalisation dont les coefficients vérifient une condition de type Dwork, et des repères de taille au plus $a$ avec $2\log_pa+2\le N_0-1$. La perte est explicite : $dN_0N_1(\log_pa+1)$. Les seuils sur $p$ ne sont pas les mêmes d'un énoncé à l'autre : $p\ge3$ pour le Théorème A, $p$ impair pour le lemme de Dwork, $p\ge5$ pour l'intégralité du noyau, énoncée pour la série thêta standard (ci-dessous, « Ce que contient la preuve formelle »). Cela ne gêne pas la preuve : la condition sur les petits premiers du § 3.4 garantit qu'aucun premier inerte n'est plus petit que $Y^{\varepsilon/5}$. Quant aux ateliers, qui suivent le premier 3, ce sont des modèles, et non des cas de la chaîne réelle.

**Un total ne suffit pas : il faut un profil tronqué.** Le Théorème A minore un total, $a\,p/(p^2-1)$. Le schéma du § 2 demande davantage : un gain de la forme $\sum_{e\ \text{impair}}(a/p^e-b)_+$, où chaque couche est comparée à un seuil (§ 3.3, atelier 2). Un lemme élémentaire dit en quoi c'est plus fort. Pour une famille finie de gains $g_i\ge0$, posons $F_g(b)=\sum_i(g_i-b)_+$ et $N_g(t)=\#\{i:g_i>t\}$. Alors $F_g(b)=\int_b^\infty N_g(t)\,dt$, puisque $(g_i-b)_+=\int_b^\infty\mathbf 1_{t<g_i}\,dt$ ; $F_g$ est convexe et décroissante, de dérivée à droite $-N_g(b)$. Si les gains sont rangés par ordre décroissant, $g_1\ge\cdots\ge g_r\ge0$, alors, pour $b\ge0$ et $0\le k\le r$,
$$F_g(b)=\max_{0\le k\le r}\Big(\sum_{i\le k}g_i-kb\Big),\qquad\sum_{i\le k}g_i=\min_{b\ge0}\big(F_g(b)+kb\big),$$
le maximum étant atteint en gardant les gains qui dépassent $b$, et le minimum pour $g_{k+1}\le b\le g_k$ si $0<k<r$, pour $b\ge g_1$ si $k=0$ et pour $b=0$ si $k=r$. Dominer un profil tronqué pour *tous* les seuils équivaut donc à dominer *toutes* les sommes partielles supérieures, et non le seul total : $(8,2)$ et $(5,5)$ ont le même total, mais $F(4)$ vaut 4 pour l'un et 2 pour l'autre. C'est un exemple de majorisation : pour deux familles de gains positifs de même longueur, la domination des sommes des $k$ plus grands gains équivaut à celle des profils $F_g(b)$ à tous les seuils $b\ge0$. À sommes totales égales, c'est la majorisation ; sinon, c'est la majorisation faible (par les sommes des plus grandes composantes).

![Les deux familles $(8,2)$ et $(5,5)$ ont un gain total égal à 10. Leur profil tronqué diffère pourtant : au seuil 4, la première laisse un gain de 4, la seconde de 2.](fig/profil_tronque.svg){width=70%}

Le problème n'est donc plus d'obtenir beaucoup de divisibilité, mais de l'obtenir aux bons endroits et dans les bonnes proportions. C'est la situation du gain cherché, avec $g=(a/p^e)_{e\text{ impair}}$. Une identité élémentaire précise l'écart entre le total et le profil : pour des seuils $w_e\ge0$,
$$\sum_{e\ \text{impair}}\Big(\frac a{p^e}-w_e\Big)_+=a\,\frac p{p^2-1}-\sum_{e\ \text{impair}}\min\Big(\frac a{p^e},w_e\Big),$$
puisque $(x-w)_+=x-\min(x,w)$ : le profil tronqué est le gain brut du Théorème A diminué d'un **coût de troncature**. Tout revient donc à borner ce coût, et c'est ce que fait le calcul de hauteur 2.

**Du taux au profil tronqué : ce que donne le calcul de hauteur 2.** Adriazola [Ad, théorème 9.1] montre que la troncature sort du même calcul que le Théorème A, couche par couche, et il identifie le seuil.

On fixe une orbite de Frobenius d'un premier inerte $p$, de positions $s\in\mathbb Z/2\nu$ : ce sont les plongements $\tau_s$ de Φ au-dessus d'une place, lus alternativement de part et d'autre de la conjugaison. L'opérateur différentiel $P$ que l'on applique au noyau thêta est un produit de mineurs, un par colonne d'un diagramme de Young placé en chaque position. Aux positions **sommets**, les places $(0,0,t)$ des colonnes $t\in T$, on note $\alpha_s$ le nombre de colonnes de hauteur 1 : c'est l'ordre de dérivation, $\alpha_s=a_t-O(C_0)$. En toute position, $C_s$ est le nombre des autres colonnes. On pose $\gamma_p=p/(p^2-1)$, et Δ désigne une perte de chiffres, logarithmique en les ordres mais proportionnelle aux rangs : $r_1d_p(\alpha_s)+r_0r_1d_p(B_s)+\cdots$, avec $d_p(n)=1+\lfloor\log_pn\rfloor$. C'est la perte $O(N^2\log_pa)$ par premier et par relèvement du budget (§ 6).

> **Théorème** [Ad, 9.1]. Supposons que la série Θ, mise à l'échelle par $\varpi$ avec $\varpi^{p^2-1}=p$ (cette lettre désigne ici une uniformisante, et non la constante de la lemniscate), appartienne à la classe de hauteur 2 : un développement $\sum_ip^{-i}h^iU_i$ à $U_i$ entières, où $h$ est une forme quadratique tordue par Frobenius en des séries $S_s=\sum_{l\ge0}(-1)^lX_{s-2l}^{p^{2l}}$, trace du logarithme de hauteur 2 du § 3.1 déroulé le long de l'orbite. Alors tout coefficient $c$ de $(P(\partial_X)\Theta)(0)$ vérifie
> $$v_p(c)\;\ge\;g_A=\sum_{s\ \text{sommet}}\ \sum_{\substack{j\ \text{impair}\\ j\notin E_s}}\Big(\frac{\alpha_s}{p^{j}}-C_{s+j}\Big)_+-\Delta ,$$
> $$v_p(c)+N_J\;\ge\;g_B=\gamma_p\sum_{s\ \text{sommet pair}}\alpha_s+\sum_{s\ \text{sommet impair}}\ \sum_{j\ \text{impair}}\Big(\frac{\alpha_s}{p^{j}}-C_{s+j}\Big)_+-\Delta ,$$
> où $E_s$ est l'ensemble des plus petits déplacements impairs de $s$ vers un sommet de parité opposée, et $N_J$ un compte de colonnes qui dépend d'un ensemble d'indices $J$ laissé au choix.

*Pourquoi.* Trois comptes suffisent. (1) Les factorielles de la dérivation donnent $D/(p-1)-\Delta$ pour un ordre total $D$, par Legendre, et retirer l'échelle $\varpi^D$ coûte $D/(p^2-1)$ : il reste $\gamma_p\sum_s\alpha_s$, les couches impaires du § 3.2. (2) Chaque facteur $h/p$ du développement coûte une unité. (3) Un tel facteur relie un sommet $s$ à la position $s+j$, avec $j$ impair, et il consomme $p^j$ unités de degré en $s$ : il y en a au plus $\alpha_sp^{-j}$. Par multilinéarité des mineurs, il y en a aussi au plus un par colonne en $s+j$, soit $C_{s+j}$. Le coût total est donc au plus $\sum_j\min(\alpha_sp^{-j},C_{s+j})$, et
$$\gamma_p\,\alpha_s-\sum_{j\ \text{impair}}\min\Big(\frac{\alpha_s}{p^j},C_{s+j}\Big)=\sum_{j\ \text{impair}}\Big(\frac{\alpha_s}{p^j}-C_{s+j}\Big)_+ .$$
C'est l'identité $(x-w)_+=x-\min(x,w)$ du paragraphe précédent, et c'est elle qui produit le poids de Riesz. **Le coût de troncature est le nombre de facteurs que peuvent absorber les colonnes du diagramme, à la position qu'atteint $\mathrm{Frob}^j$.** La variante $g_B$ garde le gain brut aux sommets pairs, au prix du terme $N_J$, que l'on paiera par des opérateurs de Hecke (§ 4.3).

**Le seuil est un paramètre du plus haut poids.** D'où vient $C_{s+j}$ ? Du poids des formes. Au $j$-ième relèvement (ce $j$ numérote désormais les relèvements, et n'est plus le déplacement impair du théorème), le plus haut poids en la place ρ s'obtient en ajoutant au précédent $t_r+1$ entrées égales à $-w_j(\rho)$ [Ad, (7.2)], et le diagramme en la position $s$ est $\mu_s=\lambda^{(j)}_{\tau_s}+w_j(\tau_s)$. Hors des sommets, son nombre de colonnes est $C_s=w_j(\tau_s)+O(C_0)$. **Le seuil de la troncature de Riesz est donc, à une erreur bornée près, le nœud $w_j$ du plus haut poids, à la place où aboutit le Frobenius.** Sur le premier 3 de l'atelier 2 ($a=243$, seuil 3), la formule donne $78+6=84$ : le total que nous avions posé comme cible a exactement la forme de $g_A$.

**Où se lit le gain : les positions le long des orbites.** Le théorème précédent écarte certains déplacements, ceux qui mènent d'un sommet à un autre. Il faut donc que les positions à grand poids ne soient pas trop serrées. Dans un corps CM de grand degré, le Frobenius d'un premier inerte agit sur les plongements par décalage, et le gain $a/p^e$ se lit en la place $t+e\cdot h_p$ de son **orbite**. On ne l'obtient que si le poids à cette place n'est pas trop grand. Les positions des places « épaisses », à grand poids, doivent donc éviter de trop se rapprocher le long des orbites. La preuve exige de l'ensemble $T$ de ces positions une condition « sans relation courte » de longueur $L$ : pour $s_1,s_2,s_3\in T$ distincts et des entiers $i\ne j$ non nuls de valeur absolue au plus $L$, que $j(s_2-s_1)\ne i(s_3-s_1)$. C'est plus fort que l'absence de progression arithmétique à trois termes ($i=1$, $j=2$), qui ne borne pas le nombre de points par segment : $\{0,1,3\}$ est sans progression à trois termes et a trois points dans $[0,3]$, mais ne vérifie pas la condition dès $L\ge3$, puisque $3\cdot(1-0)=1\cdot(3-0)$. Un tel ensemble, de densité de type Behrend, est obtenu par la construction de Behrend. Ce qu'il sert à préserver, et par quel canal, est exposé au § 7 (« Préserver les gains »).

Cette condition a une conséquence simple, qui est ce que l'on en utilise. Dans un groupe abélien $G$, si $T$ est sans relation courte de longueur $L$, alors tout segment d'orbite $\{s+rg:0\le r\le L\}$ contient au plus deux points **distincts** de $T$. En effet, si $s+r_1g$, $s+r_2g$, $s+r_3g$ sont trois points distincts de $T$, posons $i=r_2-r_1$ et $j=r_3-r_1$ : ce sont des entiers distincts, non nuls, de valeur absolue au plus $L$, et $j(s_2-s_1)=jig=i(s_3-s_1)$, ce qui est exclu. Aucune division n'intervient, même en présence de torsion. Dans la preuve formelle, la condition porte sur des entiers et des relations dans ℤ : le lemme s'applique avec $G=\mathbb Z$, et il ne dit rien, sans argument supplémentaire, des relations modulo la longueur de l'orbite ni des visites répétées d'un même point. Le traitement effectif distingue orbites longues et courtes (§ 7).

**Ce que contient la preuve formelle.** Le théorème précédent est démontré dans [Ad] par un calcul de séries formelles, que nous avons lu sans le vérifier ligne à ligne. Il repose sur deux hypothèses : que le noyau du $j$-ième relèvement, multiplié par l'exponentielle de renormalisation, soit une série **entière** dans les coordonnées du groupe formel, sans constante parasite [Ad, hypothèse 8.3] ; et qu'il appartienne à la classe de hauteur 2 de l'énoncé. La preuve formelle démontre les deux. Pour la première : pour un premier inerte $p\ge5$, toute combinaison à coefficients $p$-entiers de translatés de torsion, d'ordre premier à $p$, de la série thêta standard s'écrit, dans les coordonnées du groupe formel et à une unité près, $U\cdot\exp(-\sum\beta)$ avec $U$ entière. Elle démontre aussi le théorème lui-même, sous la même forme : les deux bornes $g_A$ et $g_B$, les mêmes déplacements exclus, le même seuil et la même perte de chiffres.

Elle contient en outre un terme qu'Adriazola n'a pas. Sous sa forme générale, le Théorème A de la preuve formelle minore la valuation par la somme de trois choses : un terme aux sommets, diminué d'un coût de troncature ; la valeur d'un programme de flot sur l'orbite ; et, en moins, la perte logarithmique des hypothèses ci-dessus. Le programme de flot s'écrit ainsi : la perte y vaut $\gamma_p\sum_sd_s-\max\sum_{s,l}y_{sl}$, sous les contraintes $\sum_l(p^ly_{sl}+y_{s-l,l})\le d_s$, où $l$ parcourt les impairs. Un poids $p^l$ au départ d'une couche impaire et 1 à son arrivée : c'est la forme du compte (3) ci-dessus. Cette correction n'entre pas dans le gain ; elle figure dans le bilan comme un terme séparé, qui se compense entre la source et la cible (§ 5.4). Enfin une propriété de rang $p$-adique le long des arêtes de Hecke propage la divisibilité à une proportion $1-\kappa$ des directions du réseau : c'est elle qui borne l'indice du sous-réseau sur lequel vaut la seconde borne, le terme $N_J$ étant payé par le transport des opérateurs de Hecke (§ 4.3).

### 3.6 Ce qui coûte, et la réponse

Dans la preuve formelle, les deux composantes de cette question, le Théorème A (environ 0,02 % du volume pour sa preuve) et le choix de l'hôte, sont minuscules : environ 0,1 % du volume. Le gain de divisibilité est **local et bon marché**. Ce qui coûte, c'est de le préserver jusqu'au réseau final, à travers la division. La borne de Ш du même corps $E$ est fournie avec l'hôte, et elle réapparaît dans la borne sur les places tordues, qui doit tenir dans le budget de perte par relèvement : la multiplication complexe crée le profil, et Ш garantit qu'on peut diviser sans le perdre. Par quel mécanisme Ш intervient dans cette division est discuté au § 7 (a) ; l'explication qu'on y propose, par les dénominateurs de Hecke, est une interprétation ⟦I⟧.

**Ce qui manque encore.** Une dérivation au point CM fournit un taux de gain avec une perte logarithmique locale. La conversion de cette perte en erreur globale exige de tenir compte des seuils, du nombre de places et de la normalisation $a=xb$ ; le rapprochement avec l'erreur de la factorielle est une motivation ⟦I⟧ et non une estimation indépendante. Pour descendre à $\sqrt y$, il faut **répéter** la dérivation, comme Stepanov fait s'annuler sa fonction à un ordre élevé. C'est la question 3.

> **Réponse à la question 2.** La dérivation fournit des factorielles, donc la divisibilité de Legendre, à condition de dériver dans une coordonnée où l'objet est entier. Pour une forme modulaire, cette coordonnée est celle d'un groupe formel, et le passage à la coordonnée linéaire coûte des dénominateurs. Dans le modèle de hauteur 1 (réduction ordinaire), le contrôle des dénominateurs ne garantit aucun gain linéaire. Dans le modèle de hauteur 2, sous les hypothèses d'intégralité et de renormalisation, il reste une minoration de taux $p/(p^2-1)$, avec des pertes logarithmiques ; la décomposition en couches impaires décrit ce taux, pas une annulation coefficient par coefficient. Le Théorème A réalise les hypothèses nécessaires, et une propriété distincte de rang $p$-adique le long des arêtes de Hecke propage la divisibilité aux réseaux, pour fournir les poids de Riesz tronqués (§ 3.5). La multiplication complexe rend la réduction supersingulière en **tous** les premiers inertes de bonne réduction, c'est-à-dire inertes dans $\mathbb Q(\sqrt{-d})$ (et non dans l'hôte $E$ tout entier). Le profil obtenu, $\frac am\cdot\frac{1-\chi_{-d}(m)}2$ pour $m$ premier à $d$, est le profil de Legendre restreint par un caractère quadratique. Ce caractère est le prix à payer : on le neutralise en faisant varier le corps CM dans une famille immense.

## 4. Pourquoi les relèvements thêta simulent la multiplicité de Stepanov

La multiplication complexe nous a fourni une première couche de divisibilité. Mais disposer d'une couche, même excellente, ne suffit pas. L'élever à une puissance ne change rien au rapport entre gain arithmétique et coût archimédien. Il nous faut une manière d'ajouter de la divisibilité sans reproduire exactement le même objet. C'est précisément le problème que Stepanov avait résolu, dans un autre univers mathématique : son argument de 1969 démontre l'hypothèse de Riemann **pour les courbes sur un corps fini** par des moyens élémentaires. C'est le modèle revendiqué par Alpöge dès la première ligne de sa note, et c'est le second modèle réduit de ce texte. On en présente une construction classique simplifiée, parce que toute la suite en reprend l’architecture. Les constantes de la borne sont schématiques.

### 4.1 Stepanov : compter des points en comptant des zéros

**Le principe.** Un polynôme non nul $F\in\mathbb F_p[X]$ a au plus $\deg F$ racines, comptées avec multiplicité :
$$\sum_{x\in\mathbb F_p}\operatorname{ord}_x(F)\;\le\;\deg F .$$
C'est l'identité du § 2.1 dans $\mathbb F_p[X]$ : l'ordre d'annulation en $x$ joue le rôle de $v_p$, et le degré celui de $\log|M|$. Si $F$ s'annule **à l'ordre $a$** en chaque point d'un ensemble $S$, on obtient
$$a\cdot|S|\le\deg F .$$

**Le problème.** Soit $g\in\mathbb F_p[X]$ de degré $m$, sans facteur carré, et
$$S=\{x\in\mathbb F_p:\ g(x)\text{ est un carré non nul}\}=\{x:\ g(x)^c=1\},\qquad c=\tfrac{p-1}2 .$$
Compter $S$, c'est compter les points de la courbe $y^2=g(x)$ : chaque $x\in S$ donne deux points. Pour $g=x^3-x$, la courbe du § 3.2, on a $\#E(\mathbb F_p)=2|S|+4$. On attend $|S|\approx p/2$, avec des fluctuations de l'ordre de $\sqrt p$ :

| $p$ | 10 007 | 10 009 | 10 301 | 100 003 |
|---|---:|---:|---:|---:|
| $\lvert S\rvert$ | 5 002 | 5 006 | 5 250 | 50 000 |
| $\lvert S\rvert-p/2$ | −1,5 | +1,5 | **+99,5** | −1,5 |
| $\sqrt p$ | 100,0 | 100,0 | 101,5 | 316,2 |

Pour $p=10\,301$, l'écart atteint presque $\sqrt p$, ce qui est la borne de Weil. Pour $p\equiv3\pmod4$, il vaut toujours $-1{,}5$, puisque $a_p=0$ (§ 3.2).

**Trois tentatives qui échouent.** Chacune a son équivalent au § 2.4.

| Fonction auxiliaire | Ordre sur $S$ | Degré | Borne obtenue | Équivalent au § 2 |
|---|---|---|---|---|
| $\prod_{x\in S}(X-x)$ | 1 | $\lvert S\rvert$ | $\lvert S\rvert\le\lvert S\rvert$ | le ppcm : une tautologie, car il faut connaître $S$ |
| $g^c-1$ | au moins 1 | $mc=m(p-1)/2$ | $\lvert S\rvert\le mp/2$ | $\binom{2n}n$ : la bonne idée, mais une perte d'un facteur constant |
| $(g^c-1)^a$ | $a$ | $a\,mp/2$ | $\lvert S\rvert\le mp/2$ | **une multiplicité gratuite ne sert à rien** |

La troisième ligne est la leçon. Élever une fonction à la puissance $a$ multiplie l'ordre d'annulation par $a$, mais elle multiplie aussi le degré par $a$. Le rapport ne bouge pas. Pour gagner, il faut une fonction qui s'annule à l'ordre $a$ pour **un degré nettement inférieur à $a$ fois le degré d'une fonction qui s'annule à l'ordre 1**.

**Le tour de Stepanov.** On cherche $F$ sous la forme
$$F(X)=\sum_{j<J}\big(r_j(X)+s_j(X)\,g(X)^c\big)\,X^{jp},\qquad\deg r_j,\deg s_j<K\approx p/2 ,$$
où les coefficients de $r_j$ et $s_j$ sont des inconnues. Deux faits font tout.

1. **Sur $S$, les grandes puissances disparaissent.** $x^p=x$ pour $x\in\mathbb F_p$, et $g(x)^c=1$ pour $x\in S$. Restreinte à $S$, $F$ coïncide avec $\sum_j(r_j+s_j)\,X^j$, un polynôme de **petit** degré, environ $K+J$.
2. **La dérivation ne voit pas $X^{jp}$.** En caractéristique $p$, $\frac{d}{dX}X^{jp}=jp\,X^{jp-1}=0$ : les $X^{jp}$ se comportent comme des **constantes** pour la dérivation. La dérivée de $g^c$ vaut $c\,g'g^{c-1}$, qui reste de la forme $g^c\times$(petit polynôme)$/g$.

La $k$-ième dérivée de $F$, multipliée par $g^k$ et restreinte à $S$, est donc encore un polynôme de petit degré, environ $K+J+km$. Exiger qu'il soit identiquement nul garantit que $D^kF$ s'annule sur tout $S$. Cela fait environ $K+J+km$ conditions linéaires, **quel que soit $|S|$**. On ne vérifie pas l'annulation point par point : on l'obtient d'un coup, par une identité.

**Un point à ne pas escamoter : pourquoi $F\ne0$ ?** L'algèbre linéaire donne un vecteur non nul de coefficients, mais cela ne garantit pas toujours une fonction auxiliaire non nulle. Dans cette construction, on peut imposer $K\le c=(p-1)/2$ et démontrer l'indépendance nécessaire. Écrivons $F=R+g^cS_0$ avec $R,S_0$ dans l'espace engendré par les monômes $X^{jp+i}$, $0\le i<K$. Soit $\alpha$ une racine simple de $g$ dans une clôture algébrique de $\mathbb F_p$. Dans la coordonnée $t=X-\alpha$, cet espace est contenu dans les sommes de monômes $t^{jp+i}$, car $(\alpha+t)^p=\alpha^p+t^p$ et $i<K$. L'ordre en $t$ de tout polynôme non nul de cet espace appartient donc, modulo $p$, à $[0,K-1]$. Celui de $g^cS_0$, s'il est non nul, appartient à $[c,c+K-1]$ modulo $p$. Ces intervalles sont disjoints. Si $R$ et $S_0$ sont tous deux non nuls, leurs ordres sont distincts : leur somme ne peut être nulle. Si un seul est non nul, le résultat est immédiat. Enfin, dans chaque bloc, les degrés $jp+i$ sont distincts. Un vecteur de coefficients non nul fournit bien un $F$ non nul.

Cette vérification est instructive pour la suite : la non-dégénérescence n'est pas un détail. On retrouvera une exigence analogue dans l'injectivité d'une application de périodes. L'analogie n'est pas une identité de preuves.

**Le comptage, avec des entiers explicites.** Prenons $p$ impair, $g$ non constant et sans facteur carré, $K=c=(p-1)/2$ et $1\le a\le p-2$ (pour $a=p-1$, le dénominateur $2K-a$ ci-dessous serait nul) ; la condition $a<p$ rend les $k!$, $k<a$, inversibles, de sorte que l'annulation des dérivées entraîne bien une multiplicité au moins $a$ (ici $m=\deg g$ ; au § 6, $m$ désignera la longueur de la chaîne). Après multiplication par $g^k$ et réduction sur $S$, la $k$-ième dérivée devient un polynôme de degré au plus $K+J-2+km$ : l'annuler identiquement coûte au plus $K+J-1+km$ conditions, soit au total au plus $a(K+J-1)+m\,a(a-1)/2$. Il y a $2JK$ inconnues. Il suffit donc de choisir $J$ avec $(2K-a)J>a(K-1)+m\,a(a-1)/2$, par exemple la partie entière du quotient augmentée de 1 : c'est un **lemme de Siegel** sur $\mathbb F_p$. Alors $F\ne0$ (ci-dessus), $\deg F\le(J-1)p+K-1+cm$, et
$$|S|\;\le\;\frac{(J-1)p+K-1+c\,m}{a}.$$
Pour $a\asymp\sqrt p$, cela donne $p/2+O_m(\sqrt p)$. En développant $J$, on lit deux coûts :
$$\frac{\deg F}{a}\;\approx\;\frac p2\;+\;\frac{m+1}{2}\Big(\underbrace{\frac pa}_{\text{coût fixe, amorti}}+\underbrace{a}_{\text{contribution croissante}}\Big).$$

- Le **coût fixe**, de l'ordre de $mp/2$, est le degré de $g^c$, la partie qui fait apparaître $S$. On le paie une fois, et il est amorti sur les $a$ ordres d'annulation.
- Le **coût marginal**, de l'ordre de $m$ par ordre, vient de ce que chaque dérivée ajoute $m$ au degré des conditions ; cumulé puis réparti sur les $a$ ordres, il donne la contribution croissante, en $a$.

![Modèle de coût schématique de la borne de Stepanov, pour $p=10\,007$ et $m=3$ : $|S|-p/2\approx2(p/a+a)$. Le coût fixe amorti décroît en $1/a$, la contribution croissante au coût par ordre est linéaire en $a$, et l'optimum est en $a\approx\sqrt p$.](fig/stepanov_equilibre.svg)

| $a$ | 1 | 10 | 30 | **100** | 300 | 1 000 |
|---|---:|---:|---:|---:|---:|---:|
| borne explicite pour $\lvert S\rvert$ ($p=10\,007$, $m=3$ ; vrai : 5 002) | 20 011 | 7 004 | 5 670 | **5 303** | 5 670 | 7 235 |

Ces valeurs sont celles de la recette ci-dessus, entiers compris ; le minimum, 5 289, est atteint en $a=70$, et la borne dépasse alors $p/2$ de 286, contre $\sqrt p\approx100$. Avec $a=1$, la borne est pire que triviale. Avec $a\approx\sqrt p$, elle vaut $p/2+O(m\sqrt p)$. La minoration s'obtient en appliquant le même argument à $\eta g$, avec η un non-carré, ce qui compte les $x$ où $g(x)$ n'est pas un carré, puis en retirant les zéros de $g$ (au plus $m$) : la méthode ne produit elle aussi que des majorations, comme au § 1.4. Ensemble, elles donnent $|S|=p/2+O(m\sqrt p)$. C’est la borne de type Weil pour le nombre de points, à constantes non optimisées ; en affinant la méthode et en travaillant sur les extensions finies, on rejoint la preuve de l’hypothèse de Riemann pour les courbes. Ce n'est pas une simple substitution de $q=p^r$ à $p$ : la recette suppose $a<p$, alors que $a\asymp\sqrt q$ finit par dépasser $p$, et il faut des dérivées de Hasse. Voir Stepanov et Bombieri dans les références. **Le ½ vient de l'équilibre entre un coût fixe amorti en $1/a$ et une contribution au coût par ordre qui croît en $a$.** La question 5 y reviendra.

### 4.2 Sur ℤ : ce qui manque

Transposer, c'est trouver un équivalent pour chacun de ses quatre ingrédients.

| Stepanov ($\mathbb F_p[X]$) | Sur ℤ | Ce qui le fournit chez Alpöge |
|---|---|---|
| $\operatorname{ord}_x(F)$, l'annulation en un point | $v_p$, la divisibilité par un premier | § 2 |
| Une **dérivée** de plus : un ordre de plus | une **couche** de divisibilité de plus | ? |
| $D^kF=0$ sur **tout** $S$ d'un coup, par une identité | la divisibilité en **tous** les premiers inertes d'un coup | Théorème A, uniforme en $p$ (§ 3) |
| Lemme de Siegel : $F$ existe | une forme existe, avec une taille contrôlée | inégalité de pentes (§ 5.4) |

La deuxième ligne est la difficulté. Alpöge (note, § 1) : « multiplicity is hard to find over the integers, corresponding to something like differentiating whole numbers ». Le § 3 a fourni *une* dérivation : $D^a$ en un point CM, qui donne le profil $a(1/p+1/p^3+\cdots)$. Augmenter $a$ ne suffit pas, comme la troisième tentative du § 4.1 ⟦I⟧ : la divisibilité croît avec $a$, la taille archimédienne aussi, et la perte $O(\log a)$ par premier reste un coût fixe en $O(y)$ que rien n'amortit. Il faut un analogue de « dériver encore », c'est-à-dire une **opération qui ajoute une couche de divisibilité, et qui se compose**.

### Interlude. Qu'est-ce qu'une série thêta et pourquoi un groupe unitaire ?

Nous allons rencontrer des objets qui appartiennent normalement à un cours de formes automorphes. Il n'est pas nécessaire de suivre un tel cours pour comprendre le rôle qu'ils jouent ici. Partons d'un objet que l'on sait calculer.

Pour $|q|<1$, considérons

$$\theta(q)=\sum_{n\in\mathbb Z}q^{n^2}=1+2q+2q^4+2q^9+\cdots.$$

Cette fonction ressemble à une série génératrice de combinatoire. Son carré est la série thêta du réseau carré :

$$\theta(q)^2=\sum_{(a,b)\in\mathbb Z^2}q^{a^2+b^2}=\sum_{n\ge0}r_2(n)q^n.$$

Le coefficient $r_2(n)$ est le nombre de représentations de $n$ par la forme quadratique $a^2+b^2$. Par exemple, $r_2(5)=8$. Le réseau $\mathbb Z^2$ est aussi le réseau des entiers de Gauss $\mathbb Z[i]$, de norme $|a+ib|^2$. Le lien avec la courbe du § 3 n'est pas accidentel : le même corps quadratique imaginaire fournit ici une géométrie hermitienne et là des endomorphismes supplémentaires.

![Les huit points de ℤ² de norme carrée 5. Le coefficient de q⁵ d'une série thêta est une donnée arithmétique visible géométriquement.](fig/theta_reseau.svg)

Un autre phénomène explique la puissance de cet objet. Pour $t>0$, la formule de sommation de Poisson appliquée à une gaussienne donne

$$\sum_{n\in\mathbb Z}e^{-\pi t n^2}=t^{-1/2}\sum_{n\in\mathbb Z}e^{-\pi n^2/t}.$$

La même fonction décrit donc simultanément un réseau et son dual, avec une loi de transformation analytique très rigide. En écrivant $q=e^{\pi iz}$, on obtient une fonction de $z$ dans le demi-plan supérieur, possédant notamment une loi sous $z\mapsto-1/z$. Voilà le premier exemple de ce que l'on cherche dans une forme automorphe : une fonction soumise à des règles de transformation par un groupe, et dont les coefficients contiennent une arithmétique. Les détails (groupe, poids, multiplicateurs et conditions de croissance) sont importants pour les théorèmes, mais ne sont pas nécessaires à ce premier aperçu.

Sur un corps CM $K$ de conjugaison $v\mapsto\bar v$, une forme hermitienne est une généralisation de la norme complexe. Sur $K^r$ on peut considérer, par exemple,

$$H(v,w)=\sum_{j=1}^rv_j\overline{w_j}.$$

Son groupe d'isométries est le groupe unitaire $U(H)$. Si la forme est définie positive à toutes les places infinies, les groupes réels correspondants sont compacts. On peut travailler avec des réseaux entiers dans cet espace hermitien, puis avec leurs classes d'isométrie. Pour un niveau fixé, le caractère défini permet, dans le cadre adélique approprié, des descriptions de dimension finie. La version réelle est une théorie de fonctions sur un quotient arithmétique, avec éventuellement des valeurs vectorielles ; le modèle fini ci-dessous en donne une intuition.

Supposons que l'on dispose de deux familles finies de classes de réseaux $[L]$ et $[L']$. Une fonction $f$ sur la première peut être transportée sur la seconde par un noyau de nombres $K(L',L)$ :

$$Tf(L')=\sum_{[L]}\frac{K(L',L)}{|\operatorname{Aut}(L)|}f(L).$$

L'opération est simplement une multiplication matricielle, avec un poids de mesure lié au stabilisateur. Dans la correspondance thêta réelle, le noyau vient de la représentation de Weil et l'intégrale est adélique ; le choix des vecteurs et des niveaux intervient. Il ne suffit pas de prendre une série génératrice quelconque pour obtenir un relèvement automorphe. Mais le modèle fait déjà apparaître trois propriétés que nous cherchions : des coefficients arithmétiques, une opération linéaire composable et des dénominateurs naturels à contrôler.

Pourquoi une période ? Pour extraire d'une fonction une donnée numérique, l'analyse utilise souvent une intégrale ou un coefficient de Fourier. Une période automorphe est, schématiquement, une intégrale sur un sous-groupe ou un quotient, parfois avec un caractère ou un vecteur test. Dans la preuve, les périodes de Bessel relient les noyaux, leurs valeurs arithmétiques et des structures entières. Nous n'avons pas besoin de calculer une période réelle de Bessel pour comprendre pourquoi une application d'évaluation ou de période peut être représentée par une matrice. C'est ce qui nous permet de passer du local au global et, à la section suivante, d'empiler les gains.

### 4.3 La chaîne de relèvements thêta

**Le relèvement thêta.** Une forme automorphe φ sur un groupe unitaire $U(X_0)$ se transporte en une forme sur un groupe unitaire plus grand $U(X_1)$, en l'intégrant contre une série thêta à deux variables, le **noyau**. On recommence :
$$U(X_0)\xrightarrow{K_1}U(X_1)\xrightarrow{K_2}\cdots\xrightarrow{K_m}U(X_m),\qquad\dim X_j=k+j(t_r+1).$$
Tous les espaces hermitiens sont *définis*. Les groupes sont alors compacts à l'infini, et, à niveau et type à l'infini fixés, les espaces de formes sont de dimension finie : chaque $K_j$ est une **matrice**, de taille $c_{j}\times c_{j-1}$.

**La chaîne est un produit.** Chaque relèvement est une somme sur les classes de réseaux, pondérée par les stabilisateurs [Ad, (7.3)] :
$$(K_jF)(L')=\sum_{[L]}\frac{A_j(L',L)\,F(L)}{|\mathrm{Stab}(L)|},$$
où $A_j(L',L)$ s'obtient en dérivant le noyau thêta du couple $(L,L')$. C'est le modèle fini de l'interlude, avec son poids de mesure. L'application de périodes est la composée
$$B_u=P_u\circ K_m\circ\cdots\circ K_1:\ N_u\longrightarrow R^\vee,$$
où $P_u$ est l'accouplement final avec un réseau $R$ de formes de base, et $u$ un mot auxiliaire qui fixe les poids de départ. Dans la preuve formelle, c'est littéralement un produit de matrices, par lequel la période se factorise.

La **période** de φ (une période de Bessel, au sens de Gan–Gross–Prasad) est une période sur le dernier groupe du vecteur $K_m\cdots K_1\varphi$. C'est la forme matricielle des identités *seesaw* de Kudla.

**Pourquoi les couches s'ajoutent.** Si chaque coefficient de $A$ est divisible par $p^{\alpha}$ et chaque coefficient de $B$ par $p^{\beta}$, chaque coefficient de $AB$ est divisible par $p^{\alpha+\beta}$, car une somme de multiples de $p^{\alpha+\beta}$ en est un. Donc
$$v_p(K_m\cdots K_1)\;\ge\;\sum_{j=1}^m v_p(K_j),$$
exactement comme $\operatorname{ord}_x(FG)=\operatorname{ord}_xF+\operatorname{ord}_xG$. Chaque noyau, évalué près des points CM de l'orbite de Frobenius de $p$, apporte son gain du § 3, noté $\mathrm{gain}_j(p)$. Il perd la partie $p$ de l'ordre du groupe d'automorphismes du réseau, $\mathrm{dG}_j\ge v_p(|\mathrm{Stab}_\Gamma(L)|)$, qui est un dénominateur de **masse de Siegel**. Au total, pour chaque premier inerte $p$ :
$$v_p(\text{période})\;\ge\;\sum_{j=1}^{m}\mathrm{gain}_j(p)\;-\;\sum_{j=1}^m\mathrm{dG}_j,\qquad\mathrm{gain}_j(p)\approx\sum_{e\ \text{impair}}\Big(\frac{a}{p^{e}}-\mathrm{cap}_j(p,e)\Big)_+ ,$$
où $\mathrm{cap}_j$ est un poids, de type Harish-Chandra, propre au $j$-ième relèvement. **La longueur $m$ de la chaîne joue le rôle de l'ordre d'annulation $a$ de Stepanov.**

![Stepanov dérive $a$ fois une même fonction ; Alpöge compose $m$ noyaux thêta. Dans les deux cas, chaque étape ajoute une couche, et les couches s'additionnent.](fig/chaine_thetas.svg)

**Pourquoi pas une puissance ?** Composer $m$ fois le même noyau, ou multiplier $m$ copies d'une même série thêta, ce serait la tentative $(g^c-1)^a$ : la taille archimédienne serait multipliée comme la divisibilité. La chaîne utilise des groupes de rangs croissants. On peut espérer que les espaces de formes offrent de nouvelles directions exploitables, comme les inconnues de Stepanov doivent dépasser les conditions ($2JK>a(K+J)+\cdots$). La preuve impose $k\ge x\,m$ : le rang de base croît avec la longueur de la chaîne ⟦I⟧, à la manière du comptage de dimensions qui garantit l'existence de $F$.

**Les nœuds, et pourquoi les poids sont alignés.** La somme de premiers à majorer, pondérée de Riesz, s'écrit terme à terme $\sum_{l\ \text{impair}}\big(a_t/p^l-w_j(\cdot)\big)_+$ : c'est **la même forme que le gain** tronqué du § 3.5. Reste à voir que ce sont les mêmes seuils. Chez Adriazola [Ad, § 7], la chaîne est paramétrée par des **nœuds**
$$w_j(\rho)=b_1(\rho)+\big(j-\tfrac12\big)h_0,\qquad 1\le j\le m,$$
où $b_1(\rho)$ vaut $\lceil b\rceil$ aux places épaisses, environ $b'=xb/Z$ aux sommets, avec $Z=e^{x^{\varepsilon/3}}$, et $\lceil b'/(xn)\rceil$ ailleurs. L'écart $h_0=2\lceil x^{c_h}\rceil$ est polynomial, donc invisible devant $b$ : tous les nœuds d'une place épaisse sont dans $[b,b(1+x^{-2})]$, comme l'exige le § 3.4. Le $j$-ième groupe est de rang $N_j=k+j(t_r+1)$, où $k$ est le rang de base et $t_r$ un entier impair fixé, et le plus haut poids du $j$-ième relèvement répète $t_r+1$ fois l'entrée $-w_j(\rho)$. Les nœuds jouent donc deux rôles à la fois : seuils de la somme de premiers (§ 3.4), et paramètres des poids, donc seuils du gain (§ 3.5). C'est ce qui explique que des poids alignés existent (§ 3.5) : ils ne sont pas ajustés après coup, **le même entier est lu des deux côtés**.

La comparaison se fait alors terme à terme [Ad, lemme 12.2]. Pour un premier inerte $p$ dont le Frobenius est d'ordre assez grand dans $H$, la contribution de $p$ à la somme se découpe, par orbite $v$ et par relèvement $j$, en $F_{vj}=\sum_s\sum_{l\ \text{impair}}(a_sp^{-l}-w_j(\tau_{s+l}))_+$, et
$$F_{vj}\le g_{A,vj}+H_{vj}+X_{vj},\qquad F_{vj}\le g_{B,vj}+H_{vj}-K_{vj}.$$
Ici $T_v$ est l'ensemble des sommets de l'orbite $v$, $\gamma_p=p/(p^2-1)$, $L_p$ est le nombre d'exposants impairs $l$ tels que $p^l$ reste sous l'échelle, $\Delta_{vj}$ est la perte de chiffres du § 3.5 et $C_0$ une constante ; $H_{vj}=\Delta_{vj}+C_0|T_v|(\gamma_p+L_p)$ est donc une perte logarithmique, $X_{vj}$ rassemble les déplacements exclus de $g_A$ (il s'annule dès que $p\ge Z$), et $K_{vj}=\sum\min(a_sp^{-l},w_j)$ est le coût de troncature aux sommets pairs. La preuve tient en deux inégalités, $a_s-\alpha_s\le C_0$ et $C_{s+l}-w_j(\tau_{s+l})\le C_0$, où $\alpha_s$ (le nombre de colonnes de hauteur 1 au sommet $s$, c'est-à-dire l'ordre de dérivation) et $C_{s+l}$ (le nombre des autres colonnes à la position $s+l$, qui sert de seuil) sont ceux du § 3.5. Ce n'est donc pas une identité terme à terme : **c'est une domination, avec un reste logarithmique explicite**. Les premiers d'ordre petit dans $H$, pour lesquels l'argument ne vaut pas, sont rares : ils sont congrus à $\pm1$ modulo une grande puissance de 2, et leur contribution totale est $\ll m\,n_T\,b\,x^{-\varepsilon/3}$, $n_T$ étant le nombre de colonnes, [Ad, proposition 12.1].

**Composer : le gain de la chaîne.** Avec le gain $g_A$ à chaque étage et la perte $d_j=\max v_p(|\mathrm{Stab}|)$ des stabilisateurs, l'additivité des valuations donne déjà $K_m\cdots K_1(I_0)\subseteq p^{\sum_{j,v}g_{A,vj}-\sum_jd_j}I_m$, entre réseaux de formes entières. Pour atteindre le gain plus fort $g_B$ sur un ensemble $B$ d'orbites, il faut payer le terme $N_J$ du § 3.5. On le paie avec des opérateurs de Hecke : un opérateur $y_v$ en la place $v$ se transporte à travers chaque relèvement, à un scalaire de valuation connue $\delta_{vj}$ près, et l'on obtient [Ad, théorème 10.5]
$$K_m\cdots K_1\,(D_B)\subseteq p^{G_B}I_m,\qquad G_B=\sum_{j=1}^m\Big(\sum_vg_{A,vj}-d_j\Big)+\sum_{v\in B}\sum_{j=1}^m\big(g_{B,vj}-\delta_{vj}-g_{A,vj}\big)_+,$$
où $D_B=\sum_{C\subseteq B}y_C^{\,m}\,p^{\sum_{v\in B\setminus C}S_v}I_0$ est un sous-réseau explicite de la source, avec $S_v=\sum_j(g_{B,vj}-\delta_{vj}-g_{A,vj})_+$. Le prix du gain B est donc un **indice** : celui de $D_B$ dans le réseau de départ. Il est borné sous une hypothèse de non-dégénérescence locale des opérateurs de Hecke, avec des parts $\kappa_v$ et une perte $s_*\big(\prod_v(1+m\kappa_v)-1\big)$ par unité de rang [Ad, hypothèse 12.3 et proposition 12.4]. La preuve formelle démontre ces deux énoncés, constantes comprises, à partir du rang $p$-adique le long des arêtes de Hecke du § 3.5. Elle précise un point que l'hypothèse laisse libre : la profondeur vaut $\tau=\sum_{v\in B}m\,(t_v+D+1)$, soit $m$ étapes de profondeur $D+1$ par orbite, et les orbites ne sont retenues que si $\sigma=m\sum_v\kappa_v\le x^{-\varepsilon}$. Enfin la source est agrandie par les exposants ainsi gagnés, avec partie entière, et sa pente monte de $\Gamma=2\sum_p(g_p-\tau_p)\log p$, à l'indice et à l'arrondi près [Ad, théorème 12.5] : c'est la ligne A2 du bilan (§ 6.2).

**Les orbites servies : le lemme du coude.** Il reste à voir pourquoi le gain ainsi obtenu domine encore la somme de premiers, une fois payé le droit d'utiliser les opérateurs de Hecke. C'est la première ligne du bilan du § 6.2 (somme de premiers ≤ gains locaux, notée A1), sur les orbites où le gain B est employé, dites *servies*. Slijepčević [S] y voit « the main conceptual gap » ; Rubinstein [R2, § III.6] traite les orbites non servies et laisse ce cas ouvert (« that case is assumed »). La difficulté est que le prix du transport et le seuil du rang de Hecke peuvent atteindre $b$ par sommet impair de l'orbite, alors que la tolérance de l'inégalité est bien plus petite : ce seuil n'est pas une erreur, il faut le compenser exactement.

La compensation tient en un lemme d'une ligne, lu dans la preuve formelle et redémontré dans la note compagne [N1]. L'orbite est cyclique, de longueur paire. Numérotons cycliquement ses positions. Parmi elles, certains sommets occupent une position paire, d'autres une position impaire ; toutes les positions ne sont pas des sommets. À chaque sommet impair $y$, associons le dernier sommet pair $y^-$ qui le précède, s'il en existe un, ainsi que leur distance $d^-(y)$, qui est impaire parce que la longueur de l'orbite est paire. En un sommet pair, le gain vaut la valuation complète, et la somme de premiers n'en réclame qu'une partie : il reste une marge $\mathrm{Mn}$, qui est une réserve inutilisée. Or chaque terme du seuil de Hecke en un sommet impair $y$ est de la forme $\min\big(W_y,\,a_{y^-}/q^{d^-(y)}\big)$, avec $q=p$ dans l'application ; et ce terme figure tel quel dans la réserve du sommet $y^-$ :
$$\sum_{\substack{y\ \text{impair}\\ y^-\ \text{existe}}}\min\Big(W_y,\frac{a_{y^-}}{q^{d^-(y)}}\Big)\ \le\ \sum_{x\ \text{pair}}\ \sum_{e\ \text{impair}}\min\Big(\frac{a_x}{q^e},W_{x+e}\Big),$$
parce que $y\mapsto(y^-,d^-(y))$ est injective : deux sommets impairs qui ont le même prédécesseur pair en sont à des distances différentes. S'il n'y a aucun sommet pair, la somme de gauche est vide. L'énoncé suppose $q\ge2$, des $a_x\ge0$ aux sommets et des $W_z\ge0$ définis en toute position $z$ de l'orbite, sommet ou non ; $e$ parcourt les entiers impairs $\ge1$, et les positions $x+e$ sont lues cycliquement. **Ce qu'il faut payer pour avoir le droit d'utiliser le gain de Hecke est pris, terme à terme, sur ce que la somme de premiers ne réclame pas aux sommets pairs.** C'est un argument comptable au sens de l'analyse amortie des algorithmes : une réserve laissée disponible est affectée à un coût, sans pouvoir être comptée deux fois. Le reste est une comparaison entre réels, sous une condition de taille sur les décalages des colonnes et un fait de densité des sommets, tous deux lus dans l'archive. Comme le reste de la ligne A1, cette inégalité ne dit rien d'une divisibilité : elle n'utilise du rang de Hecke que ses formules.

![Le lemme du coude sur une orbite fictive de longueur 10. L'orbite est cyclique, et la figure en montre les dix positions, sommets ou non. Chaque sommet impair (orange) prélève un terme distinct dans la réserve du sommet pair (bleu) qui le précède ; un même sommet pair peut en servir plusieurs, avec des exposants différents. En pointillé, les positions sans sommet.](fig/coude.svg){width=80%}

La preuve raccourcie [VL] contient le même principe sous une forme plus simple. Ses premiers *exceptionnels* jouent le rôle des orbites servies, ses *collisions* celui des exposants exclus, et la marge est un seul terme $a/x_1$ par place marquée, parce que tous les poids hors des résidus spéciaux y sont égaux [VL, théorèmes 19.4 et 19.8].

**Ce que ce passage suppose.** Quatre groupes d'hypothèses portent la chaîne aux premiers inertes [Ad] : l'intégralité du noyau renormalisé ; le passage des coefficients de jets aux réseaux de formes entières sur un modèle commun ; la relation de transport des opérateurs de Hecke et leur non-dégénérescence ; les inclusions aux deux extrémités de la chaîne. La preuve formelle contient, démontrés, les analogues de tous ces énoncés sauf l'extrémité source. Le transport, le théorème de composition et la borne d'indice y sont des théorèmes ; l'intégralité du noyau y est un théorème sur la série standard ; le passage des jets aux réseaux et l'extrémité cible viennent de l'admissibilité d'un « système local », sous treize conditions, dont la démonstration pour la chaîne réelle occupe près de deux millions de lignes que nous n'avons pas lues. Trois pièces de cette démonstration ont depuis une version lisible dans [PMC] (B.9 à B.11), tirée de l'export et du manuscrit long d'Adriazola [Ad1] : le passage des jets aux réseaux, qui vaut pour toute série et relève de l'algèbre des représentations polynomiales de $\mathrm{GL}_n$ (ses pièces principales y sont redémontrées, un théorème classique, celui de la base standard, y est cité) ; le transport de Hecke, à partir d'un comptage ; et le terme de flot des colonnes hautes, dans le seul cas que la preuve consomme. Les autres conditions restent des énoncés certifiés sans preuve lisible. Ce paragraphe est donc une démonstration lisible à partir d'énoncés que Lean a vérifiés, dont certains n'ont pas de preuve lisible. Deux réserves. Adriazola signale lui-même trois écarts avec la source : les inclusions des extrémités, l'écart entre nœuds, qui doit vérifier $c_h\ge755$, et le décalage, qu'il fixe alors que la preuve formelle borne tous les décalages de la famille. Et sa borne d'indice est un peu plus fine que celle que Lean démontre : sa version n'est pas certifiée. Toute la difficulté reste de **construire** des réseaux, des noyaux et des périodes qui réalisent ces gains, et de contrôler les pertes.

### Atelier 3. Composer sans perdre les gains

Nous avons identifié, dans l'atelier 2, un gain désiré de $84$ au premier 3. Imaginons quatre opérateurs successifs entre réseaux, dont les coefficients sont divisibles par $3^{84}$. La composée aurait des coefficients divisibles par $3^{336}$. Ce calcul est une conséquence immédiate de $v_3(AB)\ge v_3(A)+v_3(B)$, où $v_3(A)$ est le minimum des valuations des entrées. L'inégalité peut être stricte : $A=(1\ \ 1)$ et $B={}^t(1\ \ p-1)$ donnent $AB=p$, alors que $v_p(A)=v_p(B)=0$. Elle ne garantit ni l'injectivité, ni que les gains soient ceux qu'on cherche colonne par colonne. Mais supposons que, pour extraire une composante utile à chaque étape, on doive diviser par $3^2$. Le gain garanti n'est plus que $4(84-2)=328$. Chaque dénominateur intervient avec le signe contraire à chaque gain.

Il s'agit d'un bilan fictif : ni les quatre opérateurs ni les valeurs 84 et 2 ne sont des objets extraits de Lean. Il montre exactement ce qu'il faut contrôler lorsque les noyaux sont composés. Dans la preuve, les valuations sont locales, les gains dépendent des places et des poids, et la chaîne doit fonctionner simultanément pour un grand nombre de premiers.

On peut maintenant comprendre pourquoi l'additivité des valuations ne constitue pas à elle seule une preuve. Le modèle $K_j=3^{84}I$ produirait bien les gains ci-dessus, mais la norme de la composée serait elle aussi multipliée par $3^{336}$. L'inégalité ne gagnerait rien. Le véritable enjeu est le rapport entre le gain de divisibilité, le coût archimédien et le coût de la projection sur les objets utiles. La croissance des groupes est une manière de construire une famille de noyaux différents ; elle n'établit pas, à elle seule, un gain net. La comparaison des pentes va précisément mesurer ce rapport.

### 4.4 Le dictionnaire complet

| Stepanov | Alpöge |
|---|---|
| Courbe $y^2=g(x)$ sur $\mathbb F_p$ | Somme de Tchebychev tordue sur les premiers inertes de l'hôte $E$ |
| Points $x\in S$ | Premiers inertes $p$ |
| Fonction auxiliaire $F$ | Une forme φ et ses relèvements ; le réseau $N_u$ de leurs périodes |
| Ordre d'annulation $a$ | Longueur $m$ de la chaîne |
| $D^kF=0$ sur $S$ par une identité | Théorème A, valable en tous les $p$ inertes à la fois |
| $X^{jp}$, constantes pour la dérivation | Frobenius et points CM : les couches impaires $a/p^e$ (§ 3) ⟦I⟧ |
| $\operatorname{ord}(FG)=\operatorname{ord}F+\operatorname{ord}G$ | $v_p(K_m\cdots K_1)\ge\sum_jv_p(K_j)$ |
| Lemme de Siegel (existence de $F$) | Familles de formes sur des groupes définis ; inégalité de pentes de Bost (§ 5.4) |
| $a\cdot\lvert S\rvert\le\deg F$ | Différence de pentes ≤ termes archimédiens (§ 5) |
| Coût fixe amorti $p/a$, contribution croissante $a$ au coût par ordre | Coût fixe amorti $x/m$, contribution croissante $m$ au coût par relèvement (§ 6) |
| $a\approx\sqrt p$ | $m\approx\sqrt x$ |

Cette transposition, des fonctions auxiliaires sur les corps finis vers la divisibilité et les pentes sur ℤ, prolonge les méthodes de transcendance de Thue, Siegel et Bombieri, dont les inégalités de pentes de **Bost** sont la forme moderne.

### 4.5 Ce que la chaîne suppose, et la réponse

Comme pour le Théorème A, le mécanisme de la multiplicité est petit : environ 0,1 % du volume. Ce qui pèse, ce sont les objets que la chaîne **demande de fabriquer** :

- des espaces hermitiens définis aux signatures prescrites à chaque étage ;
- des noyaux à coefficients **entiers**, sans quoi l'additivité des valuations ne veut rien dire ;
- des périodes rationnelles (vecteurs tests, Siegel–Weil).

C'est la « fabrication des objets », 36 % du volume (§ 7). Les dénominateurs $\mathrm{dG}_j$ renvoient aux masses de Siegel, dont le calcul archimédien est l'objet de la question 4.

**Les gains sont-ils réellement là ?** Pour la preuve d'origine, la réponse reste conditionnelle (partie II). Dans la réécriture de Sernau, elle se lit sur les énoncés, avec [Mj] pour guide.

1. *Le gain est une définition.* En chaque premier $p$, le gain attendu est une somme de parties positives $(y/p^e-\kappa)_+$, et deux fois la somme des gains pondérés par $\log p$ **égale** la somme de premiers. Il n'y a là aucune inégalité.
2. *La valuation l'atteint, à un indice près.* En chaque $p$, il existe un sous-réseau des formes sources entières sur lequel tout relèvement composé, quelle que soit la torsion de conducteur premier à $p$, a une valuation au moins égale au gain moins une perte permise $\epsilon_p$. La colongueur de ce sous-réseau est au plus $\epsilon_p$ fois la dimension de la source. Le gain n'est pas obtenu sur tout le réseau : la perte est payée en indice.
3. *Quatre cas.* Le gain est nul si $p$ est décomposé ou trop grand. Aux petits premiers non décomposés, des « collisions » (une couche $p^e$ qui joint deux places portant chacune une longue ligne) peuvent absorber le gain ; elles sont bornées par la perte, sauf en des premiers exceptionnels, traités par des opérateurs de Hecke mis à l'échelle. Le premier de niveau $N$ a son propre calcul.
4. *Un seul rationnel encaisse tout.* L'application de Poincaré est multipliée par $\prod_pp^{-\lfloor\text{gain}_p-\epsilon_p\rfloor}$. Sa valuation en chaque $p$ est exacte, et son logarithme vaut au plus $-\sum_p\text{gain}_p\log p$, à une erreur près. C'est un rationnel : il a la même valeur sous tout automorphisme de $\mathbb C$, et la borne de norme vaut donc pour tous les conjugués à la fois.

C'est le schéma de Tchebychev du § 2, à la lettre ⟦I⟧ : un rationnel dont on connaît toutes les valuations et la taille. Le théorème sur les opérateurs de Hecke n'est pas lu (carnet, E54).

**D'où vient la divisibilité : le couplage.** L'origine de la divisibilité se lit, elle aussi, sur les énoncés de la réécriture (carnet, E60). Développée en un point CM, la fonction thêta s'écrit $W(z)\exp\big(\tfrac{\varpi^{p+1}}{p}\,S(z)\big)$, où $S$ est une somme de monômes $X_\tau^{p^e}X_{\tau'}$ qui **couplent** chaque place τ à sa partenaire $\tau'=-p^e\tau$. Deux bornes sortent de cette seule forme.

- *Un plancher.* Pour faire disparaître les couplages, il faut payer : $1/p^e$ par dérivation à la source, 1 au partenaire. Un choix de congruences de coût minimal existe et couvre toutes les paires. Une identité exacte relie alors trois quantités : le gain brut, moins la rampe $\sum_e(y/p^e-w)_+$, égale ce coût minimal. La somme de premiers du bilan est la somme de ces rampes, premier par premier.
- *Une borne supérieure de divisibilité.* Modulo l'idéal maximal, le premier coefficient de la dérivée de $S$ par rapport à la variable du partenaire est une unité. La divisibilité ne peut donc pas dépasser la même quantité. C'est une entrée du Théorème C de la réécriture (atelier 5).

Le couplage force la divisibilité et il la limite ⟦I⟧ : le gain et sa borne supérieure sont deux lectures d'une même série. Que les fonctions thêta du projet aient cette forme normale est un théorème des deux preuves. La preuve d'origine a la même forme normale, à la même échelle, et le même plancher. Les deux partent du même objet, le logarithme de la fonction thêta en coordonnée formelle, et d'une relation de norme sous la multiplication complexe ; elles y arrivent par des routes différentes. La réécriture emploie la multiplication par l'élément non inversible $\pi$ : $\theta(\pi z)=\theta(z)^q$ à un facteur explicite près. Elle résout l'équation fonctionnelle qui en découle et calcule le coefficient du couplage : c'est une unité. La preuve d'origine emploie la multiplication par les unités. Elle classe par un lemme de Dwork tous les accouplements compatibles, et obtient seulement un coefficient entier ; c'est pourquoi nous n'y trouvons pas la borne supérieure ⟦I⟧. Elle minore la taille de la cible par une autre voie, la géométrie d'Arakelov (§ 5). Ces preuves sont lues au niveau de leurs squelettes : énoncés des lemmes intermédiaires et lemmes appelés, sans le raisonnement interne. Une étape de la preuve d'origine est lue en entier : le transport de la relation de norme, de la courbe vers le groupe formel (carnet, E78). Elle montre pourquoi le multiplicateur est une norme ⟦I⟧. Le critère de Dwork, qui décide si l'exponentielle d'une série est à coefficients entiers, est semi-linéaire par rapport au Frobenius. La relation n'est donc stable que par les scalaires que le Frobenius fixe : $\alpha\bar\alpha$ en est un, ce que α seul n'est pas en général. Le mécanisme de la relation sur la courbe est lu lui aussi (carnet, E82). C'est la formule d'isogénie de la fonction sigma de Weierstrass, corrigée par la quasi-période et écrite en coordonnée formelle : le carré de la fonction en $[\alpha]z$ est le produit d'une puissance de la fonction en $z$ et des différences $\wp(z)-\wp(P)$, où $P$ parcourt le noyau. L'intégralité vient de trois faits : l'endomorphisme $[\alpha]$ est à coefficients entiers, les abscisses des points du noyau sont entières, et 2 est inversible. Le premier vient lui-même de la formule de Vélu pour l'abscisse ⟦I⟧, résolue coefficient par coefficient (carnet, E83). La quasi-période ne sert qu'à faire valoir la formule d'isogénie : ses deux membres ont la même dérivée logarithmique seconde à une constante près, et la relation de quasi-période est l'annulation de cette constante. Cette relation est elle-même démontrée sur les nombres complexes (carnet, E84) : une combinaison de fonctions zêta de Weierstrass est constante, et les termes antiholomorphes de ses quasi-périodes s'annulent parce que le noyau de $[\alpha]$ a $|\alpha|^2$ éléments. Cette formule est une identité sur le corps, sans intégralité. Bilan (carnet, E82 à E87) : cette chaîne est lue de bout en bout au niveau des mécanismes, les lemmes de fond par leur énoncé. La multiplication complexe n'y entre que par quatre faits : le noyau de $[\alpha]$ a $|\alpha|^2$ éléments ; la quasi-période est entière, par la relation ci-dessus appliquée à une racine carrée du discriminant ; le premier considéré est inerte, de sorte que le Frobenius agit comme la conjugaison ; le groupe formel de la courbe est celui de Lubin–Tate de hauteur 2. Le reste est général : bonne réduction, loi d'addition, formule de Vélu, critère de Dwork. La densité qui permet de passer à l'adhérence est élémentaire.

> **Réponse à la question 3.** Stepanov majore $|S|$ par une fonction qui s'annule à l'ordre $a$ sur $S$ avec un degré bien inférieur à $a$ fois le degré naïf. Il y parvient parce que la dérivation ignore les $X^{jp}$, qui valent $X^j$ sur $S$. Une multiplicité obtenue par puissance ne sert à rien : il faut des couches **nouvelles**, qui s'ajoutent. Sur ℤ, la couche est un gain de divisibilité $p$-adique au point CM (§ 3). Les relèvements thêta fournissent l'opération qui en ajoute une, et qui se compose : la période du $m$-ième relèvement est le produit $K_m\cdots K_1$ de matrices de noyaux, et les valuations d'un produit s'additionnent. Les groupes de rangs croissants fournissent des noyaux distincts ; la nouveauté effective de chaque couche et son coût reposent sur la construction. La longueur $m$ de la chaîne joue le rôle de l'ordre d'annulation, et elle s'équilibre comme lui en $\sqrt x$.

## 5. Pourquoi les contraintes archimédiennes font réapparaître le terme principal

Nous savons, au niveau du mécanisme, accumuler de la divisibilité. Nous ne savons pas encore si nous avons gagné quoi que ce soit. Tout dépend de ce qu'il a fallu payer, du côté archimédien, pour obtenir ces gains successifs. Le problème est maintenant de comparer deux grandeurs attachées au même objet : ce qu'il contient arithmétiquement et ce qu'il coûte géométriquement.

Cet objet est un réseau de périodes. Le mécanisme des §§ 2 à 4 doit en fournir la moitié $p$-adique, au sens de l'identité du § 2.1, $\sum_pv_p(M)\log p=\log|M|$ : une divisibilité qui, premier par premier, suit le poids de Riesz, avec $m$ couches empilées. L'autre moitié est la taille. Chez Tchebychev, c'était $\binom{2n}{n}\le4^n$, et cela tenait en une ligne. Ici, c'est la partie la plus délicate, pour une raison simple. La somme de premiers à majorer vaut $y\log y$, à un terme principal près, et l'on veut une erreur $\sqrt y$. La borne archimédienne doit donc **reproduire le terme principal exactement**, et ne laisser de place qu'aux fluctuations. Ce paragraphe explique pourquoi c'est possible, et ce que cela exige.

### 5.1 Un même nombre, vu des deux côtés

Revenons à $y!$ (§ 2.3). La formule du produit, appliquée à ce seul entier, donne deux façons de calculer son logarithme :
$$\underbrace{\sum_{m\le y}\Lambda(m)\Big\lfloor\frac ym\Big\rfloor}_{\text{places finies : Legendre}}\;=\;\log y!\;=\;\underbrace{y\log y-y+\tfrac12\log(2\pi y)+O(1/y)}_{\text{place infinie : Stirling}} .$$
Le membre de gauche demande de connaître tous les premiers. Celui de droite ne les connaît pas : c'est de l'analyse réelle, l'intégrale de $\log t$ corrigée par Euler–Maclaurin. Les deux sont **égaux**. Le terme principal $y\log y-y$ du côté des premiers est donc calculé, sans un seul premier, par la taille archimédienne.

Avec $\binom{2n}{n}$, l'identité de Tchebychev (§ 2.3) et Stirling donnent de même :

| $n$ | $\log\binom{2n}{n}$ (exact) | Stirling : $n\log4-\frac12\log(\pi n)$ | $n\log4$, prédit par $\psi(x)\sim x$ |
|---:|---:|---:|---:|
| 10 | 12,1268 | 12,1393 | 13,8629 |
| 1 000 | 1 382,2680 | 1 382,2681 | 1 386,2944 |
| 10⁶ | 1 386 286,8810 | 1 386 286,8810 | 1 386 294,3611 |

Le côté archimédien connaît le terme principal $n\log4=\sum_k(-1)^{k+1}\,2n/k$, celui que donnerait $\psi(x)=x$. Il le connaît à $\frac12\log(\pi n)$ près, sans erreur liée aux premiers.

**Pourquoi.** Les deux côtés sont gouvernés par des séries de Dirichlet différentes :
$$\sum_n\frac{\log n}{n^s}=-\zeta'(s)\qquad\text{et}\qquad\sum_n\frac{\Lambda(n)}{n^s}=-\frac{\zeta'}{\zeta}(s).$$
On passe de l'une à l'autre en multipliant par $\zeta(s)$, puisque $\log n=\sum_{d\mid n}\Lambda(d)$ : c'est la convolution par 1 qui produit les $\lfloor y/m\rfloor$. Or $-\zeta'$ n'a **qu'un pôle, en $s=1$** : les zéros de ζ, qui sont des pôles de $\zeta'/\zeta$, sont tués par la multiplication par ζ. La série $-\zeta'$ explique pourquoi les zéros ne donnent pas de pôles dans ce calcul ; Stirling fournit indépendamment l’évaluation précise de la factorielle.

> **Le principe illustré par la factorielle.** La convolution par 1 fait disparaître les pôles de $-\zeta'/\zeta$ aux zéros de ζ. La quantité $\log y!$ possède donc un calcul archimédien qui ne dépend pas d'une estimation de ces oscillations. Pour la preuve réelle, les formules de masses, de normes et de périodes doivent produire le terme principal approprié avec une précision suffisante. Cette coïncidence nécessite une identité ou un calcul spécifique : elle ne découle pas du simple fait que les volumes sont connus exactement.

![Le bilan de la formule du produit. Le côté fini voit le terme principal et les fluctuations ; le côté infini, calculé exactement, ne voit pas les fluctuations et doit reproduire le même terme principal. Si c'est le cas, l'inégalité ne porte plus que sur les fluctuations.](fig/bilan_places.svg)

C'est aussi ce qui limite $y!$ ⟦I⟧. Son profil $\lfloor y/m\rfloor$ revient, du côté des séries de Dirichlet, à **multiplier par $\zeta(s)$**. La dent de scie qui le sépare du poids de Riesz contient les fluctuations avec le signe opposé, et elle les annule : $y!$ ne peut rien dire des zéros. Le profil produit par la chaîne (§ 4.3) doit suivre le poids de Riesz lui-même, sans ce facteur ζ.

### 5.2 Quelle précision ? Un contre-exemple

Le terme principal est énorme et la cible minuscule :

| $y$ | terme principal $y\log y$ | cible $\sqrt y$ | précision relative exigée |
|---:|---:|---:|---:|
| 10⁶ | $1{,}4\cdot10^{7}$ | $10^{3}$ | $7\cdot10^{-5}$ |
| 10²⁰ | $4{,}6\cdot10^{21}$ | $10^{10}$ | $2\cdot10^{-12}$ |

*Contre-exemple.* Remplaçons Stirling par la borne grossière $y!\le y^y$. On obtient $S(y)\le y\log y$, donc $G(y)\le(1+\gamma)\,y$. Oublier un seul terme, ici $-y$, fait une erreur de la taille de $y$, mille fois la cible dès $y=10^6$. Une borne archimédienne qui perd un facteur constant est fatale, et un facteur $1+o(1)$ ne suffit pas non plus. Il faut des **égalités**, ou des inégalités dont l’erreur additive est au plus de l’ordre de $x^{1/2+O(\varepsilon)}$ ; une précision relative de $x^{-1/2}/\log x$ correspond à la cible stricte $\sqrt x$ pour un terme principal en $x\log x$.

C'est la différence de nature entre les deux côtés. Le côté $p$-adique peut perdre (des $O(\log a)$ par premier, des dénominateurs de Hecke), à condition que les pertes totales restent sous $\sqrt x$. Le côté archimédien doit être **exact sur le terme principal**.

### 5.3 Des volumes exacts : trois exemples

Pour certains objets arithmétiques, des formules exactes de taille existent. Les trois exemples ci-dessous font apparaître des ingrédients récurrents : des valeurs de Γ, des puissances de π, un discriminant, et des valeurs de ζ ou de fonctions L en des points où les identités nécessaires s'établissent sans supposer GRH.

**(a) Une masse de Siegel.** Les réseaux unimodulaires pairs de rang 8 forment une seule classe, $E_8$. La formule de masse de Siegel donne
$$\sum_{[L]}\frac1{|\mathrm{Aut}\,L|}=\frac{|B_4|}{8}\cdot\frac{|B_2|}{4}\cdot\frac{|B_4|}{8}\cdot\frac{|B_6|}{12}=\frac1{696\,729\,600},$$
qui est bien $1/|W(E_8)|$. À des rangs supérieurs, les nombres de Bernoulli font apparaître des valeurs comme $\zeta(12)$. Par la formule d'Euler, $|B_{2j}|=2\,(2j)!\,\zeta(2j)/(2\pi)^{2j}$. Une masse est donc un produit de factorielles (des valeurs de Γ), de puissances de π et de $\zeta(2),\zeta(4),\dots$ : des valeurs de ζ en $s\ge2$, où le produit d'Euler converge absolument, donc sans rien savoir des zéros de ζ.

**Le rang 16, où la formule voit deux réseaux.** En rang 16, le genre contient deux classes : $E_8\oplus E_8$, avec $|\mathrm{Aut}|=2\,|W(E_8)|^2=970\,864\,271\,032\,320\,000$, et $D_{16}^+$, avec $|\mathrm{Aut}|=2^{15}\cdot16!=685\,597\,979\,049\,984\,000$. La somme des inverses vaut exactement
$$\frac1{970\,864\,271\,032\,320\,000}+\frac1{685\,597\,979\,049\,984\,000}=\frac{691}{277\,667\,181\,515\,243\,520\,000},$$
ce que donne la formule de masse (vérifié en fractions exactes). Le 691 est le numérateur de $B_{12}$, donc de $\zeta(12)$. **Tous les premiers y figurent, mais à travers des produits eulériens absolument convergents, donc contrôlables sans connaître les zéros** : c'est le même phénomène que Stirling au § 5.1. Cette propriété ne suffit pas, à elle seule, à établir la compensation du terme principal : il y faut les identités du § 5.5.

**(b) Une période CM.** Pour la courbe du § 3, $y^2=x^3-x$, l'intégrale de $dx/y$ le long de la branche réelle, de 1 à l'infini, se calcule exactement :
$$\int_1^\infty\frac{dx}{\sqrt{x^3-x}}=\frac{\Gamma(1/4)^2}{2\sqrt{2\pi}}=2{,}622057\ldots$$
C'est la constante ϖ de la lemniscate, vérifiée numériquement dans [`tools/modeles.py`](tools/modeles.py). Le cycle réel complet parcourt deux branches : sa période pour $dx/y$ vaut $2\varpi$, et ϖ pour la différentielle invariante usuelle $dx/2y$. La quantité normalisée de `CM.DegSt` demande encore d'autres conventions : ϖ n'est pas directement Ω. La **formule de Chowla–Selberg** [CS] généralise ce calcul. La taille archimédienne d'un objet CM est un produit de valeurs $\Gamma(a/d)^{\pm1}$, avec des exposants donnés par le caractère $\chi_{-d}$ du corps CM.

**(c) La norme d'un relèvement thêta.** La **formule de Rallis** exprime la norme $\langle\theta(\varphi),\theta(\varphi)\rangle$ d'un relèvement comme le produit d'une valeur spéciale de fonction L de φ et de facteurs locaux explicites. La preuve formelle la contient :

- la convergence du produit scalaire de Rallis est démontrée par la **méthode du doublement** (environ 64 000 lignes) ;
- la propriété de tour est démontrée (les relèvements vers des rangs inférieurs sont nuls) ;
- des facteurs archimédiens apparaissent ;
- les facteurs de normalisation sont des produits de fonctions L de Hecke, pris en convergence absolue ($\operatorname{Re}s>n/2+1$).

Comme pour les masses, les fonctions L n'y interviennent qu'en des points où les identités nécessaires s'établissent sans supposer GRH ; les estimations uniformes de $L'/L(1,\chi)$ quand le conducteur varie restent, elles, non triviales. Le rôle exact de ces normes dans la taille de chaque maillon de la chaîne n'a pas été suivi ⟦I⟧.

### Interlude. Du déterminant au degré d'Arakelov

Pourquoi introduire des pentes au lieu de se contenter de la formule du produit ? Parce que la preuve ne construit pas un seul entier auxiliaire, mais une famille d'applications entre réseaux. Il faut une mesure de taille qui tienne compte de la dimension et qui soit compatible avec la division locale.

Commençons par un exemple à deux dimensions. Prenons

$$A=\begin{pmatrix}3&2\\6&-2\end{pmatrix}.$$

La première colonne est divisible par 3 ; la seconde par 2. Le déterminant est non nul et multiple de 6, donc $6\le|\det A|$. L'inégalité de Hadamard fournit de l'autre côté

$$6\le|\det A|\le\|A_1\|\|A_2\|=\sqrt{45}\sqrt8.$$

Cette inégalité est déjà de la forme voulue : $\log3+\log2\le\log\|A_1\|+\log\|A_2\|$. On a majoré une somme de logarithmes de premiers par des normes euclidiennes.

Le même calcul peut être formulé sans parler explicitement de divisibilité des colonnes. L'application $A:\mathbb Z^2\to\mathbb Z^2$ reste entière sur le réseau agrandi

$$L'=\tfrac13\mathbb Z e_1\oplus\tfrac12\mathbb Z e_2.$$

Le covolume de $L'$ vaut $1/6$ ; sa pente (dans notre convention euclidienne non normalisée par le corps) vaut $-\log(1/6)/2=\tfrac12\log6$. La pente du réseau initial était nulle. Diviser les coordonnées a donc transformé les valuations en une augmentation de pente.

![Agrandissement du réseau dans deux directions. Les rectangles colorés représentent les domaines fondamentaux ; leur aire passe de 1 à 1/6. La pente augmente de (log 6)/2.](fig/division_reseau.svg)

La matrice $A$ transforme $L'$ en un sous-réseau de $\mathbb Z^2$ de covolume entier au moins 1. D'où $|\det A|/6\ge1$, exactement la première inégalité. Cette lecture met en évidence l'injectivité : si le déterminant était nul, aucune information de ce type ne serait disponible. Pour les réseaux de rangs différents, on travaille avec des volumes dans l'espace image, des sous-réseaux et la pente maximale. Une version abstraite de l'inégalité de Hadamard conduit aux inégalités de pentes de Bost, qui permettent d'opérer sur des corps de nombres et avec des normes à plusieurs places.

**Pourquoi le théorème S ?** Le théorème S est l'énoncé de quasi-orthogonalité des périodes (§ 5.4). Un volume est sensible à la dépendance entre vecteurs. Deux vecteurs unitaires presque colinéaires ont un parallélogramme d'aire presque nulle. Plus généralement, si $N$ vecteurs unitaires ont des produits scalaires hors diagonale bornés par $\eta$, leur matrice de Gram $G=I+E$ satisfait $\|E\|_{\mathrm{op}}\le(N-1)\eta$. Si $(N-1)\eta<1$, elle est inversible, et toutes ses valeurs propres sont comprises entre $1-(N-1)\eta$ et $1+(N-1)\eta$. On contrôle alors aussi le déterminant de Gram. Ce lemme élémentaire n'est pas le théorème S ; il fait comprendre pourquoi une estimation quantitative de quasi-orthogonalité peut fournir à la fois un contrôle du rang, des normes et des volumes. Dans le problème réel, les dimensions croissent, ce qui rend la petitesse de l'erreur cruciale.

**Propager les pentes.** Une inégalité de pentes ne suffit pas toujours, et un exemple de dimension 2 montre pourquoi. Le réseau $Q=\mathbb Ze_1\oplus\mathbb Z(Me_2)$ de $\mathbb R^2$, avec $M>1$, a une pente maximale nulle, atteinte par $\mathbb Ze_1$, et une pente moyenne $-\frac12\log M$. Une application isométrique $\mathbb Z\to\mathbb Ze_1$ contrôle une direction, mais ne dit rien de $M$ ; une famille d'applications de bonne hauteur n'aide pas davantage si toutes visent la même direction. Ce qui compte est le **rang** de la somme des images, et la façon dont il résiste quand on retire des directions. Rubinstein [R2, proposition M4] en tire une démonstration de l'inégalité de pente moyenne, distincte de celle de la preuve formelle. Son cœur se ramène à un lemme élémentaire, dit ici *lemme de déficit*. Soient des pentes cibles $y_1,\dots,y_D$, une pente de référence $s$, un $R>0$ avec $y_i\ge s-R$, et $N(t)=\#\{i:y_i<s-t\}$. Si $N(t)/D\le f(t)$ pour $0<t<R$, alors
$$\frac1D\sum_iy_i\;\ge\;s-\int_0^R\min\big(1,f(t)\big)\,dt,$$
puisque $(s-y_i)_+=\int_0^R\mathbf 1_{y_i<s-t}\,dt$. Dans [R2], une borne de rang robuste fournit $f(t)=(\eta+4\,\mathrm{sp}/(\mathrm{sp}+t))/(1-\delta_*)$, où $\mathrm{sp}>0$ mesure la dispersion des pentes sources, avec $\eta\ge0$ et $0\le\delta_*<1$. L'intégrale non tronquée $\int_0^Rf=(4\,\mathrm{sp}\log(1+R/\mathrm{sp})+\eta R)/(1-\delta_*)$ majore celle de $\min(1,f)$, et fait apparaître un logarithme qui semblait arbitraire dans le budget. La version tronquée se calcule aussi exactement. Si $\eta\ge1-\delta_*$, on a $\min(1,f)=1$ et la borne ne dit rien de plus que $y_i\ge s-R$. Sinon, $f$ vaut 1 en $t_*=\mathrm{sp}\big(4/(1-\delta_*-\eta)-1\big)>0$, et avec $u=\min(R,t_*)$,
$$\int_0^R\min(1,f)\,dt=u+\frac{\eta(R-u)+4\,\mathrm{sp}\log\frac{\mathrm{sp}+R}{\mathrm{sp}+u}}{1-\delta_*}.$$
Quand $R\gg\mathrm{sp}$, le terme logarithmique additionne les déficits sur une plage d'échelles. Le théorème S prend alors un autre visage. Il ne sert pas seulement à rendre des périodes presque orthogonales : il garantit que l'information de divisibilité se **propage** à presque toutes les directions du réseau cible, et la pente mesure ce qui survit à ce transfert. C'est une lecture ⟦I⟧ de l'architecture : nous n'avons pas vérifié que le théorème de pente moyenne de la preuve formelle est une instance de ce principe.

Nous avons donc une inégalité arithmétique et une estimation géométrique qui se rencontrent. Le dernier pas est de savoir à quel terme principal elles se comparent.

### Atelier 4. Le premier 3 vu par la pente

Dans le modèle de l'atelier 3, nous avions garanti un gain $3^{328}$ sur une composée fictive. Si celle-ci s'envoie dans un réseau entier, on peut, dans le modèle où le gain est uniforme, remplacer le réseau source $L$ par $3^{-328}L$. À norme archimédienne fixée, le covolume est divisé par $3^{328r}$ en rang $r$. La pente augmente donc de $328\log3$, indépendamment du rang. Divisée par les quatre couches et par le seuil $b=3$ choisi à l'atelier 2, la contribution normalisée est $(328/12)\log3$, à comparer aux $28\log3$ de la partie impaire de Riesz pour 3. On lit immédiatement la perte due aux dénominateurs. Les autres premiers produisent des termes additifs semblables. C'est l'idée du transfert de la somme locale vers une pente globale.

### 5.4 Dans la preuve

**Pentes : la formule du produit pour les réseaux.** Un réseau hermitien sur un corps de nombres $K$ est un $\mathcal O_K$-module projectif muni de normes aux places infinies. Son degré d'Arakelov est $\widehat{\deg}=-\log\operatorname{covol}$, et sa pente est $\widehat\mu=\widehat{\deg}/\mathrm{rang}$. Le degré se décompose en contributions des places finies, des longueurs locales fois $\log N\mathfrak p$, et en contributions des places infinies, des normes. C'est la formule du produit du § 2.1, pour un réseau au lieu d'un entier. Pour un idéal entier $I$, poser $L'=I^{-1}L$ augmente sa pente de
$$\widehat\mu(L')-\widehat\mu(L)=\sum_{\mathfrak p}v_{\mathfrak p}(I)\log N\mathfrak p\quad(\text{normalisé}).$$
La divisibilité des périodes (§ 4.3) permet de diviser le réseau de formes $N_u$ tout en gardant entier l'accouplement des périodes $B_u:N_u\to R^\vee$. Le réseau est agrandi par multiplication par l’idéal fractionnaire $I_u=\prod_ww^{-\lfloor e_w\sigma_u(w)\rfloor}$. La partie entière inférieure fait perdre un arrondi ; cette perte, comptée explicitement, est de l'ordre de $x\,n\,e^{x^{\varepsilon/3}}$. C'est un facteur $e^{-x^\varepsilon(1-o(1))}$ en dessous des autres restes : elle est négligeable.

**Le plafond : inégalité de pentes.** Pour $\varphi:E\to F$ injectif, $\widehat\mu(E)\le\widehat\mu_{\max}(F)+h(\varphi)$ (Bost). C'est le lemme de Siegel de Stepanov (§ 4.1), en version arithmétique. On l'applique aux $B_u$. Trois ingrédients le rendent assez précis pour le bilan ; le deuxième repose sur une identité exacte, les deux autres sont des bornes :

- **la hauteur des $B_u$ est presque nulle**. Les périodes de formes différentes sont presque orthogonales : c'est le théorème S, une formule de type Petersson ou Kuznetsov pour des coefficients de Bessel, avec un facteur $1+b^{-6}$, où $b=e^{x^\varepsilon}$, proche de 1 avec un défaut **super-polynomialement petit**, bien en dessous des $x^{-1/2}$ exigés au § 5.2 ;
- **la pente du réseau cible** est donnée par une identité exacte, à un diviseur local près que l'on majore (ci-dessous, « La pente de la cible ») ;
- **une borne de covolume** pour les réseaux de formes automorphes, par géométrie d'Arakelov sur des modèles entiers de variétés de Shimura (Hironaka, Moriwaki, Hilbert–Samuel arithmétique, compactifications toroïdales).

**Trois propriétés, une seule carte.** L'inégalité de pentes demande une application qui soit à la fois entière, de petite hauteur et de grand rang. Trois applications ayant chacune l'une de ces propriétés ne suffisent pas : sur $\mathbb Z^2$ euclidien, $f_1=\mathrm{diag}(M,0)$ est entière, $f_2=\mathrm{diag}(1/M,0)$ est de petite norme, $f_3=\mathrm{diag}(M,M)$ est de rang 2, et aucune information ne passe de l'une à l'autre. Dans Lean, l'énoncé général du bilan exige les trois propriétés **d'une même famille** d'applications $B_i$, contenue dans un même champ d'une structure Lean : l'intégralité ($B_i(N_i)$ contenu dans le réseau cible), la hauteur et le rang (par une matrice définie à partir de la matrice de $B_i$). Là où la donnée réelle entre, ce champ $B$ est instancié par un seul objet, l'accouplement des périodes $B_u:N_u\to R^\vee$. Le raccord est donc assuré par construction ; ce qui reste à comprendre est pourquoi l'accouplement fabriqué possède les trois propriétés.

**Le théorème de pente moyenne, et ce qu'il demande.** L'inégalité que l'on applique n'est pas celle de Bost pour une seule application, mais une version pour une famille $B_u:N_u\to C$, $u\in\mathcal W$, de cible commune $C=R^\vee$. Son énoncé est le suivant [Ad, théorème 13.4]. On se donne en une place complexe des matrices $A_u:\mathbb C^{d_u}\to\mathbb C^{D'}$, avec $D'\ge D=\operatorname{rang}C$, qui représentent les $B_u$ après projection sur $D$ coordonnées. On pose $\delta=1-D/D'$, $Q=\sum_uA_uA_u^*$ et $\Delta=\sum_ud_u$, et l'on suppose
$$\sum_u\lVert A_u^*A_u-\mathrm{Id}\rVert_{HS}^2\le e\,\Delta,\qquad\operatorname{tr}(Q^2)\le(1+\eta)\frac{(\operatorname{tr}Q)^2}{D'},\qquad e\le\tfrac14 .$$
La première condition dit que chaque $A_u$ est presque une isométrie ; la seconde, que les images des $A_u$ se répartissent presque uniformément dans $\mathbb C^{D'}$, puisque $\operatorname{tr}(Q^2)\ge(\operatorname{tr}Q)^2/D'$ avec égalité quand $Q$ est scalaire. Si de plus $B_u(N_u)\subseteq C$ et $\operatorname{ht}(B_u)\le h_u$, alors, avec $s=\langle\mu(N_u)-h_u\rangle$, $U=\max_u(\mu_{\max}(N_u)-h_u)-s$ et $H\ge s-\mu_{\min}(C)$, la preuve formelle démontre
$$s-\mu(C)\;\le\;\log|\mathcal W|+\frac{4U\log(1+H/U)+(\eta+4\sqrt e)\,H}{1-\delta}.$$
C'est la ligne A3 du bilan (§ 6.2). L'idée de la preuve est celle du lemme de déficit de l'interlude (« Propager les pentes ») : à chaque seuil $t$, on compte les directions de la cible que les sources de pente au moins $s-t$ ne peuvent pas atteindre, et l'on intègre en $t$ ; les deux conditions sur les $A_u$ bornent ce compte par $\eta+4\sqrt e+4p$, où $p$ est la proportion des directions sources écartées [Ad, lemme 13.3]. Adriazola obtient un reste plus fin, $4\min\{U,H\}$ sans le terme $\log|\mathcal W|$ ; c'est plus que ce que Lean démontre, et nous n'avons pas vérifié sa preuve sur ce point.

Les deux conditions sur les $A_u$ sont la forme sous laquelle le théorème S entre dans la preuve. Pour les colonnes complètes des périodes de Bessel, de dimensions $n_u$, avec $D^*$ le degré formel de la série discrète multiplié par le volume et par le niveau, on demande [Ad, (14.3)–(14.4)]
$$\lVert K_{uu}-\mathrm{Id}\rVert_{HS}^2\le e_0\,n_u,\qquad\lVert K_{uw}\rVert_{HS}^2\le(1+\eta_0)\frac{n_un_w}{D^*}\ (u\ne w),\qquad D'\le(1+\eta_1)D^*,$$
où $K_{uw}$ est la matrice de Gram croisée de deux colonnes. Ces trois bornes sont la conclusion du théorème S, avec le même petit paramètre $\sigma=x^{-C_H}$ (ce σ n'est pas celui du § 4.3, où $\sigma=m\sum_v\kappa_v$ mesure la part de Hecke). On passe des colonnes complètes aux colonnes retenues par compression par des isométries, ce qui ne coûte qu'un facteur $\vartheta=\Delta/\sum_un_u$, proche de 1. Restent trois énoncés, vérifiés par Lean et dont nous n'avons pas lu la démonstration : la factorisation de l'application de périodes par les périodes de Bessel, à un scalaire non nul près (une identité de bascule), et l'intégralité et la hauteur de $B_u$ [Ad, hypothèses 14.2 et 13.1].

**Les termes archimédiens, lus sur l'export.**

- **La masse est une égalité.** `SiegelMassRatioCM` affirme une **égalité**, et non une inégalité, pour le rapport des masses des réseaux hermitiens standard de rangs $M$ et $M-1$ sur un corps CM $K$ non ramifié ($M\ge3$, $f$ places infinies) :
  $$\frac{\mathrm{mass}_M}{\mathrm{mass}_{M-1}}=\frac{\big((M-1)!\,(v/\pi)^M\big)^{f}}{\sqrt{(2v)^{f}}}\cdot\prod_{\mathfrak P}\mathrm{eulerFac}(K,M,\mathfrak P),\qquad v=\tfrac12|\mathrm{disc}\,K|^{1/2f}.$$
  On y trouve exactement la structure de l'exemple (a) : une factorielle $(M-1)!=\Gamma(M)$, des puissances de π, le discriminant, et un **produit d'Euler en $s=M\ge3$**, en convergence absolue. La formule de masse de Gan–Yu, dont on tire classiquement cet énoncé, suppose 2 non ramifié dans le sous-corps réel, alors que 2 y est totalement ramifié pour l'hôte [Ad, hypothèse 15.3]. La preuve formelle ne passe pas par elle : le rapport des masses y est démontré pour tout corps CM non ramifié sur son sous-corps réel, sans condition au premier 2, par des densités locales de représentation.
- **La taille de chaque colonne.** `Count_at` encadre la taille $\log T(u)$ d'une colonne par
  $$\sum_{j\in\text{lifts}}\frac1f\sum_{\tau}\log\frac{w_{j,\tau}\,v}{\pi}+m\log(g_0g_1)-C(\dots)\;\le\;\log T(u)\;\le\;C\,m\,L .$$
  C'est une somme, **sur les $m$ relèvements** et sur les places CM τ, de termes en $\log(w\,v/\pi)$, de type Γ. Le côté archimédien s'empile donc maillon par maillon, comme le côté $p$-adique du § 4.3.
- **La constante du terme principal** est $\ell(\chi)=(L'/L)(1,\chi)$, celle qui définit $g(y,\chi)$ au § 1.2 ; le § 5.5 explique comment le côté archimédien la retrouve.

**L'assemblage.**
$$\sum(\text{premiers inertes})\;\le\;\mathrm{Ga}+\text{perte},\qquad\mathrm{Ga}\;\lesssim\;\Delta\widehat\mu,\qquad\widehat\mu(N_u)\;\le\;\widehat\mu_{\mathrm{dual}}(R)+\cdots$$

- Le premier membre est la somme de von Mangoldt aux premiers inertes.
- $\mathrm{Ga}$ est la somme des gains locaux pondérés par $\log N\mathfrak p$.
- La pente est plafonnée par l'inégalité de pentes et par les termes de type Γ.

D'où : **somme de premiers ≤ termes archimédiens + pertes**, le bilan des pertes étant fait au § 6. Sur l'export, on lit ces inégalités et les termes archimédiens. La simplification exacte du terme principal est une identité algébrique, dont le § 5.5 détaille les trois sources.

**La pente de la cible : une identité.** L'inégalité de pentes a besoin d'une majoration de la pente du dual de la cible. Dans l'archive, elle vient d'un théorème général sur les réseaux hermitiens, que nous appelons l'*inégalité des diviseurs* (`DivisorInequality.boundsMu`). Une fois ses définitions dépliées, c'est une égalité exacte ([PMC], B.15) :
$$c(R)=D\cdot\overline{\log\kappa}+\sum_{j=1}^mc(M_j)+\sum_y\ell_y\,B_y,$$
où $c$ est le log-covolume, $R$ la cible, $M_j$ le module du $j$-ième relèvement, $\kappa$ la constante de la formule du produit scalaire, et $B_y$ un terme local en la place finie $y$ : la valuation du déterminant de Gram du réseau de base, l'écart entre le module et l'image du relèvement, et un défaut d'autodualité. **Le log-covolume de la cible est la somme de ceux des $m$ modules, à une constante et à un diviseur local près.** Aux places non tordues ce diviseur est nul ; aux places tordues on le majore, et c'est là qu'entrent la correction $\mathcal L$ et le défaut de congruence du § 7.

Le pas décisif est élémentaire. La cible est *recollée* : en chaque place finie, l'intégralité est lue à travers un caractère de torsion propre à cette place, alors que les tailles archimédiennes sont lues sans torsion. La factorisation de la norme n'est supposée, pour les torsions non triviales, qu'en une seule place archimédienne. Cela suffit : elle y identifie un élément du corps de nombres, un plongement est injectif, donc cet élément ne dépend pas de la torsion, et l'on prend sa valuation place par place avant d'appliquer la formule du produit. Dans la preuve formelle, ces torsions sont bien des caractères d'ordre fini de $E$, triviaux sur le sous-corps réel et modérément ramifiés. La démonstration n'utilise que des faits de base (covolume par une base, formule du produit, dualité, défaut d'autodualité) et laissait un seul point admis, sur le réseau de base ; ce point est un énoncé certifié, sous forme d'inégalité ([PMC], B.15).

**Un modèle exact de la normalisation.** Soit $L$ une droite hermitienne sur $\mathbb Z$, engendrée par $e$ de norme $r>0$, et posons $\widehat{\deg} L=-\log r$. Alors $\widehat{\deg} L^{\otimes a}=a\,\widehat{\deg} L$ et $\widehat{\deg} L^\vee=-\widehat{\deg} L$. Si $2\widehat{\deg} L=\log\Omega$, la norme de $e^{\otimes2a}$ vaut $r^{2a}=\Omega^{-a}$, et le vecteur $a!\,e^{\otimes2a}$ a pour logarithme de norme
$$\log(a!)-a\log\Omega,$$
exactement la forme du terme archimédien du bilan. Ce modèle ne dit pas que l'objet Lean est cette puissance tensorielle : l'exposant $2a$, le signe et les métriques doivent être lus dans la construction réelle. Il montre seulement pourquoi le facteur 2 du théorème CM du § 5.5 ($2\widehat{\deg}=\log\Omega$) est structurant. Sur un corps de nombres, le degré normalisé par $[K:\mathbb Q]$ garde ces deux identités ; reste à vérifier, flèche par flèche, les conventions (norme ou norme au carré, degré brut ou normalisé) le long du transport de la formule CM jusqu'à la division (§ 5.5 et annexe E.1).

### 5.5 La période Ω : une formule de Chowla–Selberg

**La constante à retrouver.** Le § 5.1 a montré que Stirling reproduit $y\log y-y$. Cela ne suffit pas : pour la somme de Riesz, le terme principal n'est pas $y\log y-y$ mais $y\log y-(1+\gamma)y$. On identifie la différence par un calcul classique. Écrivons $s=1+h$ ; la série de Laurent de ζ donne
$$-\frac{\zeta'}{\zeta}(1+h)=\frac1h-\gamma+O(h),\qquad \frac{y^{1+h}}{(1+h)h}=y\left(\frac1h+\log y-1+O(h)\right).$$
Le coefficient de $h^{-1}$ dans le produit vaut $y\log y-(1+\gamma)y$ : le $y\log y$ vient du développement de $y^h$, le $-y$ du facteur $(1+h)^{-1}$, le $-\gamma y$ de la partie régulière de la dérivée logarithmique. Pour un caractère primitif non trivial, la constante linéaire est $-L'(1,\chi)/L(1,\chi)$.

Une construction arithmétique qui prétend majorer la somme de Riesz à l'échelle $\sqrt y$ doit retrouver ces constantes, pas seulement le coefficient de $y\log y$. Si $M(y)$ est le terme principal, si le gain de pente donne $M(y)+G(y)-E_1$ et le plafond archimédien $M(y)+E_2$, alors $G(y)\le E_1+E_2$. Mais si le plafond était $M(y)+cy+E_2$ avec $c>0$, on n'obtiendrait que $G(y)\le cy+E_1+E_2$ : **la différence d'une constante est décisive**.

Dans la preuve, le terme principal est $\mathrm{MAIN}(a,w)=a\,\big(\log a-1-\gamma+\ell(\chi)-\overline{\log w}\big)$. Côté archimédien, $a\log a-a$ vient de Stirling appliqué à $a!$ ; la moyenne $\overline{\log w}$ vient des termes Γ des colonnes (§ 5.4) ; et la constante vient d'un terme en $\log\Omega$. La compensation est une identité algébrique entre ces expressions, vérifiée par Lean. Que des objets réels réalisent les encadrements qu'elle suppose relève de la fabrication. Il y a là une symétrie : **la même factorielle $a!$** donne la divisibilité de Legendre côté $p$-adique (§ 3) et le terme principal de Stirling côté archimédien. Comme $\log y!=\sum\Lambda(m)\lfloor y/m\rfloor$, un même nombre est lu des deux côtés de la formule du produit.

Reste à expliquer le terme en $\log\Omega$. Le côté archimédien contient $-a\log\Omega$, avec
$$\log\Omega:=\gamma+\log\frac\pi v-\ell(\chi),\qquad \ell(\chi)=\frac{L'}{L}(1,\chi),$$
et c'est ce terme qui fournit la constante $-\gamma+\ell(\chi)$ du terme principal. Mais pourquoi la taille d'un objet géométrique connaîtrait-elle $\gamma$ et la dérivée logarithmique d'une fonction L ? La réponse tient en trois idées classiques : une période est une taille ; une période CM se calcule par des valeurs de Γ ; et les valeurs de Γ se traduisent en fonctions L.

**Une période est une taille.** Une courbe elliptique sur ℂ est un quotient $\mathbb C/\Lambda$. Sa différentielle invariante $\omega=dx/y$ s'intègre le long des lacets en des *périodes*, qui engendrent le réseau Λ. Pour $y^2=x^3-x$, c'est la constante ϖ de la lemniscate (§ 5.3 (b)). En géométrie d'Arakelov, on munit la droite engendrée par ω de la norme $\|\omega\|^2=\frac i2\int\omega\wedge\bar\omega$, c'est-à-dire de l'aire du domaine fondamental de Λ. Le degré d'Arakelov de cette droite hermitienne, la *hauteur de Faltings* au signe près, est donc essentiellement $-\log$ de la période. **Une période est exactement le genre de taille archimédienne qu'une inégalité de pentes sait utiliser.**

**Une période CM se calcule par la fonction Γ.** Pour une courbe générale, la période n'est pas donnée par une formule comparable. Pour une courbe à multiplication complexe par l'anneau des entiers de $K=\mathbb Q(\sqrt{-d})$, Chowla et Selberg (1967) montrent qu'elle vaut, à un nombre algébrique et une puissance de π près,
$$\prod_{a=1}^{d-1}\Gamma\Big(\frac ad\Big)^{\chi_{-d}(a)\,w/(4h)},$$
où $h$ est le nombre de classes et $w$ le nombre de racines de l'unité de $K$. Pour $\mathbb Z[i]$ ($d=4$), on ne voit apparaître que $\Gamma(1/4)$ et $\Gamma(3/4)=\pi\sqrt2/\Gamma(1/4)$, d'où la formule de la lemniscate.

**Des valeurs de Γ aux fonctions L, en deux étapes.**

1. *Lerch.* On écrit $L(s,\chi)=d^{-s}\sum_a\chi(a)\,\zeta(s,a/d)$, avec la fonction zêta de Hurwitz. Comme $\partial_s\zeta(0,x)=\log\Gamma(x)-\tfrac12\log2\pi$ et $\sum_a\chi(a)=0$,
$$L'(0,\chi)=\sum_{a=1}^{d-1}\chi(a)\log\Gamma\Big(\frac ad\Big)-L(0,\chi)\log d .$$
Le logarithme d'un produit de valeurs de Γ pondéré par χ **est** la dérivée de $L(s,\chi)$ en 0.

2. *Équation fonctionnelle.* Pour χ réel impair de conducteur $d$, $\Lambda(s)=(d/\pi)^{(s+1)/2}\Gamma\big(\frac{s+1}2\big)L(s,\chi)$ vérifie $\Lambda(s)=\Lambda(1-s)$. En dérivant logarithmiquement en $s=0$, et avec $\frac{\Gamma'}\Gamma(\tfrac12)=-\gamma-2\log2$ et $\frac{\Gamma'}\Gamma(1)=-\gamma$, on obtient
$$\frac{L'}{L}(0,\chi)=\gamma+\log\frac{2\pi}d-\frac{L'}{L}(1,\chi).$$
La constante d'Euler apparaît ici, par la fonction Γ du facteur archimédien de l'équation fonctionnelle.

Mis bout à bout : **le logarithme d'une période CM est une combinaison de $\gamma$, de $\log2\pi$, de $\log d$ et de $L'/L(1,\chi)$.** C'est exactement la forme de $\log\Omega$.

**L'exemple de $\mathbb Z[i]$, vérifié numériquement.**

| Quantité | Valeur |
|---|---:|
| $L'/L(1,\chi_{-4})=\gamma+2\log2+3\log\pi-4\log\Gamma(\frac14)$ | 0,245610 |
| $L'/L(0,\chi_{-4})$ par Lerch, $\big(\log\Gamma(\frac14)-\log\Gamma(\frac34)\big)/L(0)-\log4$ | 0,783189 |
| $L'/L(0,\chi_{-4})$ par l'équation fonctionnelle, $\gamma+\log\frac{2\pi}4-L'/L(1)$ | 0,783189 |
| $\frac12\big(\gamma+\log\frac{2\pi}{2}-L'/L(1)\big)$ | 0,738168 |
| $\log\big(\Gamma(\frac14)^2/2\pi\big)=\log\big(\varpi\sqrt{2/\pi}\big)$ | 0,738168 |

La dernière ligne est $\log(\varpi\sqrt{2/\pi})$ : la demi-période ϖ, multipliée par un facteur de normalisation $\sqrt{2/\pi}$. Les deux dernières lignes sont **égales** : dans ces normalisations, le logarithme de la demi-période normalisée vaut la moitié de l'expression qui définit $\log\Omega$ pour $\mathbb Q(i)$. Le lien avec le $v$ de $\log\Omega$ est précisé ci-dessous : $v=\mathrm{rd}_E/2$.

**L'énoncé dans la preuve.** Un théorème de la preuve formelle énonce cette relation dans la généralité requise : **le double du degré d'Arakelov d'une droite propre d'un objet CM de type (1,0) vaut $\gamma+\log(2\pi/\mathrm{rd}_E)-L'(1,\chi)/L(1,\chi)$**, pour la fonction L de Mathlib. Pour $E=\mathbb Q(\sqrt{-d})$, le discriminant racine vaut $\sqrt d$, et l'équation fonctionnelle ci-dessus réécrit le second membre en $\frac{L'}L(0,\chi)+\frac12\log d$. On reconnaît la formule de Chowla–Selberg pour la hauteur de Faltings, $h=-\tfrac12\frac{L'}L(0,\chi)-\tfrac14\log d$ (Colmez, dans la normalisation de Deligne), à condition d'identifier le degré de la droite propre à $-h$ ; l'identification des conventions est notre lecture ⟦I⟧. Le cas de base est construit à partir d'une courbe elliptique à multiplication complexe par $\mathbb Q(\sqrt{-d})$, avec $d\equiv3\pmod4$ et $d\ge7$, de réseau $\mathbb Z+\frac{1+i\sqrt d}2\mathbb Z$.

**Les normalisations.** Le $\log\Omega$ du bilan et la quantité du théorème CM sont la même, par dépliage de trois définitions. Le corps $E$ est le **grand corps hôte**, de degré environ $x^{2+8\varepsilon}$, et non le corps quadratique ; $v=\mathrm{rd}_E/2$ est la moitié de son discriminant racine ; et $\ell=\operatorname{Re}L'/L(1,\chi_{-d})$. Pour $E=\mathbb Q(i)$, $\mathrm{rd}_E=2$ et $v=1$ : on retrouve le double de la ligne $\frac12(\gamma+\log\frac{2\pi}2-L'/L(1,\chi_{-4}))$ du tableau précédent. Deux passages ne sont pas lus : celui du degré de la droite propre au degré normalisé, et l'identification à une hauteur de Faltings ⟦I⟧.

**Ω est une aire.** Adriazola [Ad, § 8.1] donne de $\log\Omega$ une expression géométrique directe. On normalise le réseau des périodes Λ d'une courbe elliptique à multiplication complexe par $\mathbb Q(\sqrt{-d})$ par $\Delta(\Lambda)=g_2^3-27g_3^2=1$, et l'on note $A(\Lambda_s)$ l'aire du réseau conjugué par un plongement $s$ d'un corps de définition $M$. Alors
$$\log\Omega=\frac1{[M:\mathbb Q]}\sum_{s}\log\frac{A(\Lambda_s)}{\pi}-\log\frac{\mathrm{rd}_E}{\sqrt d}
=\Big(\gamma+\log\frac{2\pi}{\sqrt d}-\ell\Big)-\log\frac{2v}{\sqrt d}=\gamma+\log\frac\pi v-\ell .$$
Le premier terme est la formule de Chowla–Selberg sous sa forme « aire moyenne ». Le second vient de la différente relative de $E$ sur le corps quadratique, qui déplace la droite de coordonnées en chaque place. À titre de contrôle, hors des hypothèses puisque 4 n'est pas premier : pour $\mathbb Z[i]$, le réseau de discriminant 1 est $\sqrt2\,\varpi\,\mathbb Z[i]$, d'aire $2\varpi^2$, et $\log(2\varpi^2/\pi)=1{,}476336$ est le double de la dernière ligne du tableau. La question posée plus haut (pourquoi une taille géométrique connaît $\gamma$ et $L'/L$) est ainsi réglée au niveau de l'énoncé : Ω est l'aire d'un domaine fondamental divisée par π, dans la normalisation où le discriminant de la courbe vaut 1. Les formules d'aire sont citées par [Ad] d'après son manuscrit antérieur, et non redémontrées.

**Pourquoi c'est exactement ce qu'il fallait.** Le terme principal de la somme de premiers est le résidu en $s=1$ de $-\frac{L'}L(s)\frac{y^s}{s(s-1)}$. Sa constante vient du développement de Laurent en 1 : $-\gamma$ pour ζ, et $-\frac{L'}L(1,\chi)$ pour un caractère non trivial ; le signe $+a\ell(\chi)$ de `MAIN` vient de ce que les premiers inertes sont sélectionnés par $(1-\chi_{-d})/2$, qui retranche la somme tordue (§ 1.2). C'est une donnée analytique en $s=1$. Le théorème CM dit que cette même donnée est la **taille géométrique** d'une droite en un point CM. Voilà pourquoi la preuve dérive ses séries thêta *en un point CM* : c'est l'endroit où la taille archimédienne d'une dérivée renormalisée, $a!\,\Omega^{-a}$, connaît à la fois Stirling (par $a!$) et la constante du terme principal (par Ω). Le terme $\log(\pi/v)$ qui reste dans $\log\Omega$ est compensé par les termes $\log(w\,v/\pi)$ de la taille des colonnes (§ 5.4).

**Le double rôle de la multiplication complexe.** Le même objet CM sert deux fois. Aux places finies, la réduction supersingulière en un premier inerte et le groupe formel de hauteur 2 donnent les couches impaires de divisibilité (§ 3). Aux places infinies, la formule de Chowla–Selberg donne la constante $-\gamma+\ell(\chi)$ du terme principal, et Stirling donne $a\log a-a$. Les deux contributions se rencontrent dans l'inégalité de pentes.

| Origine | Contribution, par colonne et par étage |
|---|---|
| Stirling, $\log a!$ | $a\log a-a$ |
| Chowla–Selberg, $-a\log\Omega$ | $-a\gamma+a\ell(\chi)-a\log(\pi/v)$ |
| termes Γ des colonnes | $-a\,\overline{\log w}-a\log(v/\pi)$ |
| total | $\mathrm{MAIN}(a,w)=a\big(\log a-1-\gamma+\ell(\chi)-\overline{\log w}\big)$ |

![Le double rôle de la multiplication complexe. Les flèches sont des liens conceptuels ; chaque boîte renvoie aux énoncés de l'export qui la portent.](fig/double_role_cm.svg)

Le tableau ci-dessus dit d'où vient chaque terme.

**Des degrés CM aux bornes de réseau.** Il reste à transporter cette formule jusqu'à la division du réseau (§ 5.4). L'étape centrale se reconstruit entièrement : c'est un déterminant à la Siegel, où les fonctionnelles sont des dérivées en des points CM, à valeurs dans des corps de nombres variables. Un lemme de séparation fournit des fonctionnelles indépendantes sur un corps commun ; un argument de déterminant sur ce corps borne ensuite le quotient du réseau par leur noyau commun ; et changer de corps ne coûte rien, parce que degrés et longueurs sont normalisés. L'énoncé et la démonstration sont dans l'annexe E.1. Ce qui n'est pas lu, c'est l'existence de fonctionnelles CM bien bornées.

### 5.6 Le prix de l'exactitude, et la réponse

Le côté archimédien est **lourd**, à l'inverse du côté $p$-adique : la borne de covolume pèse à elle seule 7 % du volume, contre 0,1 % pour le mécanisme de division et de pentes. La quasi-orthogonalité s'y ajoute, ainsi que les familles de groupes définis et leurs masses (environ 15 %, à l'intérieur de la fabrication) ; les autres parts figurent au tableau de la vue d'ensemble.

Le contraste a la même source que le § 5.2 ⟦I⟧. Une borne $p$-adique peut être approchée, puisqu'il suffit de minorer des valuations. Du côté archimédien, la compensation des termes principaux doit être exacte : elle repose sur des égalités (le rapport des masses, la formule CM, l'identité de la pente de la cible). Les autres estimations archimédiennes (la hauteur des $B_u$, la borne de covolume, la taille des colonnes) ne sont pas des égalités, mais des bornes assez précises pour tenir dans le budget d'erreur. Cette précision coûte : des formules de masse démontrées en entier, une formule de Petersson quantitative, la géométrie d'Arakelov des variétés de Shimura.

> **Réponse à la question 4.** La divisibilité permet de diviser un réseau source tout en préservant l'intégralité d'une application de périodes. Une inégalité de pentes borne cette division en fonction des normes et des volumes cibles. Du côté archimédien, les masses de Siegel, les périodes CM et les formules de normes fournissent des expressions exactes pour certains termes ; les autres ne sont connus que par des bornes, assez précises pour le budget d'erreur. Comme pour Stirling, c'est ce qui permet la compensation des termes principaux, qui doit être exacte. Dans le cas réel, la preuve l'établit : la taille de la dérivée $a$-ième renormalisée, $a!\,\Omega^{-a}$, donne $a\log a-a$ par Stirling et $-\gamma+L'(1,\chi)/L(1,\chi)$ par une formule de Chowla–Selberg pour la hauteur CM, et une identité algébrique assemble ces termes en le terme principal $\mathrm{MAIN}$. Une fois cette compensation obtenue, on a transformé la question sur les zéros en une question sur la somme des pertes. C'est le rôle annoncé du § 6.

**Transition.** Une fois les termes principaux compensés, les grandes quantités disparaissent du bilan. Il ne reste qu'une inégalité, fluctuations ≤ pertes, entre les fluctuations des nombres premiers et le coût de la construction. Ce coût a deux sources, que l'on a déjà rencontrées : le coût fixe, réparti sur les $m$ couches (la dent de scie, les $O(\log a)$), et les pertes de chaque relèvement (les dénominateurs $\mathrm{dG}_j$, les termes $C\,m\,L$ de `Count_at`). Il dépend donc d'un paramètre libre, la longueur $m$ de la chaîne. Trop courte, elle amortit mal le coût fixe ; trop longue, elle accumule les pertes par relèvement. Où se situe l'équilibre ?

## 6. Pourquoi l'équilibre des paramètres conduit à l'exposant ½

Ce paragraphe répond en trois temps. Dans le modèle, l'optimum est à l'échelle $m\asymp\sqrt x$. Les paramètres effectifs de la preuve formelle encadrent cet optimum avec des marges en ε, et la borne obtenue sur les fenêtres est $x^{1/2+O(\varepsilon)}$ ; elle ne se confond pas avec la borne lissée $O(\sqrt x)$, que la formule explicite donne pour un caractère fixé une fois GRH établie. Enfin, et surtout, **une borne unilatérale avec un exposant strictement inférieur à 1/2 est incompatible avec les zéros connus** : l'exposant ½ n'est pas un accident d'optimisation.

### 6.1 Le modèle : deux coûts, un minimum

Chez Stepanov (§ 4.1), la borne valait $p/2+\frac{m+1}2\big(p/a+a\big)$. Il y a un *coût fixe* $p$, payé une fois et réparti sur les $a$ ordres d'annulation, et un *coût marginal*, celui d'un ordre d'annulation supplémentaire, qui croît avec $a$, parce que la $k$-ième dérivée ajoute $k\,m$ au degré des conditions. Ramené à un ordre, le coût a donc deux termes, et l'inégalité arithmético-géométrique fait le reste :
$$\frac{F}{a}+c\,a\;\ge\;2\sqrt{cF},\qquad\text{avec égalité pour }a=\sqrt{F/c}.$$
Le terme $F/a$ est le *coût fixe amorti*. Le terme linéaire $c\,a$ est la *contribution croissante au coût par ordre*, ou par relèvement dans la chaîne, où ces deux termes deviendront $x/m$ et $m$. Il a le même ordre de grandeur que le coût marginal, c'est-à-dire le coût d'un ordre ou d'un relèvement supplémentaire, sans lui être identique ; dans la suite, « coût marginal » garde ce seul sens. Si le coût fixe est de l'ordre de la taille du problème ($F\approx p$) et le coefficient du terme linéaire de l'ordre de 1 ($c\approx1$), l'erreur optimale est $\sqrt p$. C'est toute l'arithmétique du ½.

Ce calcul a la même forme qu'une analyse de coût amorti en informatique, dans sa variante agrégée : un coût fixe est réparti sur toute une suite d'opérations, tandis que leurs coûts supplémentaires s'accumulent. Il ne s'agit pas d'une moyenne probabiliste, mais du coût total ramené à la longueur de la chaîne. Des trois méthodes classiques de l'analyse amortie (agrégée, comptable, du potentiel), ce texte n'emploie que les deux premières : nous n'avons pas identifié de fonction de potentiel utile le long de la chaîne.

Il reste à vérifier que la chaîne de relèvements a cette forme, aux marges en ε près.

### 6.2 Le bilan et son crochet d'erreur

**Le contrat de comptabilité.** Le mécanisme est écrit sous la forme d'un théorème de comptabilité : onze hypothèses sur un même jeu de données et, pour conclusion, pour chaque translaté, $\mathrm{ASK}\le\mathrm{MAIN}+\mathrm{Err}$. Le ch. 58 de l'exposition de Nelson pour la route d'origine [Ne0] décrit ce même bilan. Deux problèmes se séparent alors. Le problème de **fabrication** consiste à réaliser simultanément ces hypothèses. Le problème de **comptabilité** consiste à en déduire le bilan, indépendamment de la manière dont elles sont obtenues.

Notations : $S=\mathrm{ASK}$ (la somme des $P_{t,w_j}(a_t)$), $\Gamma$ le gain total net, $\mathcal L$ les termes locaux communs, $E_u$ les termes locaux de niveau et tordus, $A=\sum_ta_t$, $h_u$ la hauteur de l'application de périodes, $T_u$ le premier auxiliaire, $\mu_R=\mu(R^\vee)$ la pente du réseau cible, $\mu(N_u)$ et $\mu(M_u)$ celles des réseaux source et de base. Dans les lignes A5 et A6 ci-dessous, $g=\log(g_0g_1)$, où $g_0$ et $g_1$ sont les deux premiers de niveau de l'hôte (§§ 5.4 et 7) ; dans $Q$, $f$ est le cardinal du type CM Φ, c'est-à-dire le nombre de ses places (§ 3.4). Les $e_i$ sont des majorants d'erreurs, non les exposants de pertes de la fenêtre.

Le bilan tient en sept inégalités, notées A1 à A7 d'après Nelson. Dans la preuve formelle, ce sont onze hypothèses : les quatre de plus ne servent qu'à borner l'étalement des pentes d'un mot à l'autre (voir « Pourquoi la ligne A3 porte sur une moyenne »). La proposition 3.1 d'Adriazola [Ad], écrite indépendamment, énonce les mêmes sept inégalités, la même combinaison linéaire et la même identité finale : c'est un recoupement de la comptabilité, non de la réalisation des hypothèses.

**La compensation.** Écrivons $P=m\sum_t\varphi(a_t)-mA\log\Omega$, avec $\varphi(t)=t\log t-t$, et $Q=\sum_j\frac1f\sum_\rho\log\frac{w_j(\rho)v}\pi$. Sous forme simplifiée, les entrées utiles s'écrivent :

| | Inégalité |
|---|---|
| A1 | $S\le\Gamma+e_1$ |
| A2 | $\mu(M_u)+\Gamma+\mathcal L-E_u-e_2\le\mu(N_u)$ |
| A3 | $\langle\mu(N)-h\rangle-e_3\le\mu_R$, en moyenne sur les mots, pondérée par les rangs $d_u$ |
| A4 | $\mu_R+h_u-\mathcal L\le P-A\log T_u+e_4$ |
| A5 | $E_u\le mAg+e_5$ |
| A6 | $\log T_u\ge Q+mg-e_6$ |
| A7 | $\mu(M_u)\ge-e_7$ |

Par A1, A2 et A7, $S\le\mu(N_u)-\mathcal L+E_u+e_1+e_2+e_7$ pour chaque mot. En moyenne sur les mots, puis par A3, $S\le\mu_R+\langle h\rangle-\mathcal L+\langle E\rangle+e_1+e_2+e_3+e_7$. A4, moyennée, remplace $\mu_R+\langle h\rangle-\mathcal L$ par $P-A\langle\log T\rangle+e_4$ : *les hauteurs se compensent*. Enfin A5 et $A$ fois A6 donnent $-A\langle\log T\rangle+\langle E\rangle\le-AQ+Ae_6+e_5$ : *le niveau $mAg$ disparaît*. Au total,
$$S\;\le\;P-AQ+e_1+e_2+e_3+e_4+e_5+Ae_6+e_7 .$$
Par l'identité de compensation (§ 5.5), $P-AQ=\mathrm{MAIN}$, puisque $\log v$ et $\log\pi$ s'éliminent : **le terme principal apparaît avec son signe**. C'est le Théorème 58.1.1 de Nelson, dérivé comme le font ses exercices 58.1.1 à 58.1.4, et le certificat est la combinaison $(1,1,1,1,1,A,1)$ des sept lignes.

**Pourquoi la ligne A3 porte sur une moyenne.** Les réseaux sources $N_u$ dépendent d'un mot $u$, et la ligne A3 compare à la pente de la cible la moyenne, pondérée par les rangs, des pentes des sources diminuées des hauteurs. Elle n'est utilisable que si ces pentes ne s'étalent pas d'un mot à l'autre. En comparant deux mots, le terme $\Gamma+\mathcal L$ disparaît par soustraction ; il reste la variation des termes locaux et des hauteurs, que bornent les hypothèses auxiliaires du bilan. L'erreur $e_3$ reste alors de l'ordre du logarithme du nombre de mots, plus un multiple de la borne d'étalement et de la taille $b$ d'un terme. Le détail, et le recoupement avec Adriazola, sont dans l'annexe E.2.

**Le crochet.** Le théorème final de la comptabilité majore l'écart total entre la somme de premiers et son terme principal, sommé sur les colonnes $t$ et les relèvements $j<m$ :
$$\sum_{t}\sum_{j<m}\big(\mathrm{ASK}-\mathrm{MAIN}\big)\;\le\;x^{C\varepsilon}\,\mathcal E,\qquad\mathcal E=n_T\,a\Big(1+\frac{m^2}k\Big)+m\Big(2\,n\,m\,b\,x^\varepsilon+\frac{n_{T2}\,k\,b\,x^{2\varepsilon}}{n^2}\Big).$$
Ici $n$ est l'ordre du groupe $H$ de l'hôte (§ 3.4), $k$ le rang de base des réseaux, $n_T$ le nombre de colonnes, $n_{T2}$ celui des positions épaisses, $b=e^{x^\varepsilon}$ le seuil des poids aux places épaisses et $a\le2xb$ la taille d'une colonne.
Il y a $n_T\,m$ termes, chacun de taille naturelle $b$. Divisons le crochet $\mathcal E$ par $n_Tmb$ :
$$\frac{\mathcal E}{n_Tmb}=\frac a{mb}+\frac{am}{kb}+\frac{2n}{n_T}\,m\,x^\varepsilon+\frac{n_{T2}}{n_T}\,\frac k{n^2}\,x^{2\varepsilon}.\tag{E}$$
Avec $a\le2xb$, $n_T\ge n\,x^{-\varepsilon/8}/2$ et $n_{T2}\le n$ (d'où $n_{T2}/n_T\le2x^{\varepsilon/8}$), cela donne $x^{O(\varepsilon)}(x/m+xm/k+m+k/n^2)$. Les contraintes $k\ge xm$ et $k\le n^2x^{1/2-\varepsilon}$, dont l'intervalle n'est non vide que si $xm\le n^2x^{1/2-\varepsilon}$, ramènent alors l'erreur *par terme*, à $x^{O(\varepsilon)}$ près, à
$$\text{erreur normalisée}\;\lesssim\;\underbrace{\frac{4x}{m}}_{(1)}+\underbrace{4m}_{(2)}+\underbrace{2\sqrt x}_{(3)} .$$

Chaque terme a une origine identifiable, et chacun a son équivalent chez Stepanov.

1. **Le coût fixe, amorti.** Le terme $n_T\,a$ est payé une fois par colonne, quel que soit $m$. Il rassemble les restes de la division, de la pente des réseaux de départ et des tailles de colonnes : ce sont des propriétés du réseau, payées une fois, alors que la somme de premiers est comparée $m$ fois. Réparti sur les $m$ relèvements, il devient le coût fixe amorti, en $x/m$. Le facteur $1+m^2/k$ serait dangereux si $m^2$ dépassait $k$. C'est exactement ce qu'empêche la contrainte $k\ge x\,m$ : elle donne $m^2/k\le m/x\le1$. **Voilà à quoi sert le rang de base gigantesque**, $k\ge x^{3/2-\varepsilon}$.
2. **La contribution croissante au coût par relèvement.** Le terme $2n\,m^2b$ est un coût total, quadratique en $m$ ; ramené à un relèvement, il donne un terme linéaire en $m$, du même ordre que le coût marginal. Dans la preuve formelle, la perte de chaque mot est proportionnelle à la longueur de la chaîne, et le budget par relèvement vérifie lui-même $B_0\le2\,n\,m\,b\,x^\varepsilon$. Chez Stepanov, la $k$-ième dérivée coûte $k\,m$ conditions. Ici, le $j$-ième relèvement opère en rang $k+j(t_r+1)$, qui croît linéairement avec $j$ ⟦I⟧. Que ces pertes restent petites après sommation sur toutes les places (nombre de places, degrés locaux, poids, facteurs $f$ et $N$) n'est pas reconstruit ici.
3. **Un plafond.** Le dernier terme est borné par $\sqrt x$ grâce à une autre contrainte de taille, $k\le n^2x^{1/2-\varepsilon}$. Les paramètres sont calibrés pour que rien ne dépasse $\sqrt x$, à $x^{O(\varepsilon)}$ près.

Comme $x/m+m\ge2\sqrt x$, l'optimum du modèle est $m=\sqrt x$. Le code n'impose pas ce point, mais une fenêtre autour de lui, avec des marges en ε :
$$x^{1/2-\varepsilon}\;\le\;m\;\le\;x^{1/2+\varepsilon/2},$$
et l'erreur vaut alors $x^{1/2+O(\varepsilon)}$.

![Erreur par terme de la chaîne pour $x=10^6$ : $4x/m+4m$, minimale en $m=\sqrt x=1000$. Le code impose $m\in[x^{1/2-\varepsilon},x^{1/2+\varepsilon/2}]$, une fenêtre étroite autour de ce minimum.](fig/chaine_equilibre.svg)

*Attention* : $m$ est la **longueur de la chaîne**, pas le rang des réseaux.

**Faisabilité des exposants.** L'optimisation du majorant réduit ne dit pas encore que les paramètres sont admissibles. Écrivons $m=x^\alpha$, $k=x^\kappa$, $n=x^\nu$, et demandons que chacun des quatre termes $x/m$, $xm/k$, $m$, $k/n^2$ soit au plus $x^\theta$ :
$$1-\alpha\le\theta,\qquad1+\alpha-\kappa\le\theta,\qquad\alpha\le\theta,\qquad\kappa-2\nu\le\theta.$$
Pour $\theta=\tfrac12$, la première et la troisième contrainte ($1-\alpha\le\theta$ et $\alpha\le\theta$) imposent $\alpha=\tfrac12$, puis $1\le\kappa\le2\nu+\tfrac12$ : le modèle seul se contente de $\nu\ge\tfrac14$. Mais la fenêtre effective $xm\le k\le n^2x^{1/2-\varepsilon}$ impose $\kappa\ge\tfrac32$, donc $\nu\ge\tfrac12+\tfrac\varepsilon2$. La construction choisit beaucoup plus grand, $n\asymp x^{2+8\varepsilon}$, et [R2] rapporte $k\asymp x^{9/2+10\varepsilon}$, d'où $k/n^2\asymp x^{1/2-6\varepsilon}$ : la contrainte $k/n^2$ est satisfaite avec marge, et ce sont donc d'autres contraintes de la fabrication, non reconstruites, qui fixent la taille de l'hôte. Ce calcul ne montre ni que ces paramètres sont admissibles dans Lean, ni qu'un exposant serait une obstruction pour toute autre méthode ; un programme linéaire sur les exposants des contraintes effectivement extraites dirait lesquelles sont actives.

### 6.3 Pourquoi l'exposant ½ est optimal, et ce que cela impose aux pertes

**Les fluctuations observées et le seuil analytique.** On calcule $G(y)$ directement sur les premiers jusqu'à $10^7$, et on le compare à la formule explicite du § 1.2, réduite aux dix premiers zéros de ζ :

![$(G(y)-\log2\pi)/\sqrt y$, calculé sur les premiers (bleu) et prédit par les dix premiers zéros $\tfrac12+i\gamma$ (rouge pointillé). Les courbes sont proches à cette échelle ; une expérience numérique sur un intervalle fini ne démontre ni RH ni une borne asymptotique.](fig/fluctuations.svg)

La constante $\log2\pi$ vient du résidu en $s=0$ pour ζ. Chaque zéro $\rho=\frac12+i\gamma$ contribue une onde $-2\,\mathrm{Re}\,y^{\rho}/(\rho(\rho-1))$, d'amplitude $\approx2\sqrt y/\gamma^2$. Elles ne s'éteignent pas : ζ a une infinité de zéros sur la droite critique (Hardy), et $G(y)/\sqrt y$ ne tend pas vers 0. Pour $\psi$ lui-même, Littlewood montre même $\psi(x)-x=\Omega_\pm(\sqrt x\,\log\log\log x)$. **Une borne globale $O(y^{\theta})$ avec $\theta<\tfrac12$ est impossible**, puisque les zéros sur la droite critique donnent des pôles de la transformée de Mellin de $G$.

**Contre-exemples : d'autres équilibres.** Supposons une méthode de même forme, avec un coût fixe $x$ et une perte par relèvement en $m^\beta$. Pour $\beta>0$, l'échelle optimale est $m\asymp x^{1/(1+\beta)}$, et l'erreur vaut $x^{\beta/(1+\beta)}$. Par Landau (§ 1.4), une erreur $x^\theta$ exclut les zéros de partie réelle $>\theta$.

| Perte par relèvement | Échelle de $m$ | Erreur | Ce qu'on démontrerait, si ce modèle était un budget global valide |
|---|---|---|---|
| $m^{1/2}$ | $x^{2/3}$ | $x^{1/3}$ | **incompatible** avec les zéros critiques : une hypothèse du modèle (ou la réduction analytique) doit échouer |
| $m$ (Alpöge) | $x^{1/2}$ | $x^{1/2}$ | **GRH** |
| $m^2$ | $x^{1/3}$ | $x^{2/3}$ | seulement l'absence de zéros pour $\operatorname{Re}s>2/3$ |
| constante | tout $m\gtrsim x$ (l'infimum est la constante) | $O(1)$ | **incompatible** avec les zéros critiques, sous la même réserve |

Si l'on varie simultanément les deux coûts, le modèle général $x^\alpha/m+m^\beta$ (avec $\alpha,\beta>0$) possède un minimum de l'ordre de $x^{\alpha\beta/(1+\beta)}$, pour $m\asymp x^{\alpha/(1+\beta)}$. Par exemple, $\alpha=3/4$, $\beta=2$ donnent aussi l'exposant $1/2$. La linéarité n'est donc pas une nécessité universelle. Elle est décisive dans l'architecture particulière où le coût fixe est de l'ordre de $x$, et où les autres termes sont déjà au plus de l'ordre de $\sqrt x$. Dans le crochet réel, le terme supplémentaire en $\sqrt x$ reste présent : on ne peut conclure à une contradiction en optimisant seulement les deux autres termes.

Une seule singularité suffit d'ailleurs à exclure même $G(y)=o(\sqrt y)$, sans aucune donnée numérique. Pour un zéro $\rho=\frac12+it$, la transformée $\int_1^\infty G(y)y^{-s-1}dy$ a en ρ un pôle de résidu non nul ; donc $h\int_1^\infty G(y)y^{-\rho-h-1}dy$ tend vers ce résidu quand $h\downarrow0$. Si l'on avait $G(y)=o(\sqrt y)$, cette quantité serait $h\cdot o(1/h)\to0$ : contradiction.

La troisième ligne du tableau montre aussi ce qui sépare GRH d'une simple région sans zéros. Avec une perte quadratique par relèvement, si tous les autres contrôles restaient valides, le modèle donnerait une région sans zéros $\operatorname{Re}s>2/3$, ce qui serait déjà un résultat nouveau. **La linéarité de la perte par relèvement est ce qui fait de la méthode une preuve de GRH** ⟦I⟧. C'est pourquoi le contrôle des pertes est un point sensible de la construction.

Banks [Bk, § 9] fait la même analyse sur la réécriture de Sernau. Il y localise les inégalités qui imposent $m^2\le x$ à des facteurs logarithmiques près, et remarque que, si la perte par relèvement était portée en erreur au lieu d'être absorbée dans le budget de chaque relèvement, la borne prendrait la forme $1/m+Cm/x$, à des facteurs logarithmiques près ; il dit ne pas l'avoir vérifié. C'est la forme du crochet du § 6.2, celui de la preuve d'origine : un coût fixe en $1/m$ et un coût par relèvement en $m/x$, à des puissances de $x^\varepsilon$ près. La preuve d'origine tient donc la comptabilité que Banks envisage, avec cette réserve que $m$ y reste contraint à une fenêtre autour de $\sqrt x$.

### 6.4 Le ε, et la conclusion

**Que reste-t-il de la moyenne sur les colonnes ?** Au § 6.2, nous avons divisé le crochet d'erreur $\mathcal E$ par le nombre de termes et par leur taille naturelle, soit $n_Tmb$. Mais dans la somme de caractères, seule une proportion $\delta_2=|T_2|/|H|$ du groupe intervient, où $H$ est le groupe du § 3.4 et $T_2\subset H$ l'ensemble des positions épaisses. Posons $X=x^{1/2+\varepsilon}$, appelons $G_*$ la somme du niveau diminuée du majorant des caractères parasites, et notons $e_D$ et $e_L$ deux exposants fixés, précisés plus bas. Après sommation sur les translatés, l'orthogonalité des caractères donne
$$
 \frac{\delta_2}{2}(G_*-4X)
 \;\le\; x^{(e_D+e_L+3)\varepsilon}\frac{\mathcal E}{n_Tmb}+\frac2x .
$$
Plus $T_2$ est rare, moins cette inégalité nous apprend sur $G_*$. C'est ici que sert la densité garantie par l'hôte, $\delta_2\ge x^{-\varepsilon}$. Les quatre termes de (E) donnent $\mathcal E/(n_Tmb)\le 10x^{1/2+13\varepsilon/8}$. En divisant par $\delta_2/2$ et en absorbant les constantes pour $x$ assez grand, on obtient $G_*\le x^{1/2+(e_D+e_L+6)\varepsilon}$. Les caractères parasites coûtent encore au plus $4oX$, où $o$ est fixé par le niveau. En les réintégrant, on obtient la borne annoncée
$$G_\psi(x)\le x^{1/2+(e_D+e_L+7)\varepsilon}.$$

**Sur quelle famille ce calcul vaut-il ?** Fixons le primitif $\psi$ et prenons $\lambda=3/2$. À chaque échelle retenue, on demande deux choses au même hôte. Ses colonnes doivent échantillonner les caractères du niveau de $\psi$. Il doit aussi vérifier une borne de type Tate–Shafarevich (Ш), nécessaire à la construction de la chaîne. Dans la preuve formelle, ces deux conditions portent sur un seul témoin. À partir de ces hôtes, une hypothèse de fourniture donne les exposants de division $e_D$ et de perte $e_L$, ainsi qu'un seuil $\varepsilon_1>0$. Chaque $0<\varepsilon<\varepsilon_1$ a ensuite sa famille. Une fois dépassés les seuils de l'hôte et de la chaîne, on peut appliquer le calcul à leurs données au même indice. La famille peut donc changer avec $\varepsilon$, tandis que les deux exposants restent fixés.

**De la borne à un point sans zéro.** Soit $\beta=\operatorname{Re}s>1/2$. Fixons $1/2<\theta<\min(\beta,1)$ et posons $C=e_D+e_L+7$. Le choix
$$\varepsilon=\min\!\left(\frac{\varepsilon_1}{2},\,\frac{\theta-1/2}{|C|+1}\right)$$
donne $0<\varepsilon<\varepsilon_1$ et $C\varepsilon\le\theta-1/2$, quel que soit le signe de $C$. Prenons la famille correspondante, puis son seuil $x_1$. Pour tout $t$, elle fournit une fenêtre de début $Y\ge\max(t,x_1,1)$. **Pour chaque** $x\in[Y,Y^\lambda]$, la majoration s'applique et $x\ge1$, d'où
$$G_\psi(x)\le x^{1/2+C\varepsilon}\le x^\theta.$$
L'ensemble où $G_\psi(x)\le x^\theta$ contient donc des fenêtres entières arbitrairement éloignées. C'est l'hypothèse qui donne $L(s,\chi_j)\ne0$ pour chaque $\chi_j\in K_\psi$, puisque $\beta>\theta$. Le primitif $\psi$ appartient à ce niveau. Pour passer à un caractère de module quelconque, il reste à rétablir les facteurs d'Euler du § 1.1, avec la condition $\chi\ne1$ ou $s\ne1$. On peut ainsi suivre la déduction de bout en bout en admettant la fourniture des hôtes, la construction de la chaîne, ses estimations de pentes et de caractères, et les données analytiques sur les fonctions L.

**Pourquoi fixer les pertes avant $\varepsilon$ ?** Dans un modèle scalaire, prenons $C(\varepsilon)=1/\varepsilon$ et $G(x)=x$ pour $x\ge1$. La borne $G(x)\le x^{1/2+C(\varepsilon)\varepsilon}=x^{3/2}$ vaut partout. Pourtant $G(x)>x^\theta$ pour tout $x>1$ et tout $\theta<1$. La déduction demande seulement de pouvoir rendre la perte d'exposant aussi petite que voulu. Fixer $e_D,e_L$ avant de choisir $\varepsilon$ le garantit.

**Faut-il la borne en tout point de la fenêtre ?** Non, et la raison est élémentaire [Ad, théorème 6.2]. La fonction $G(y)+y\log y=(1+\gamma)y+\sum_r\Lambda(r)(y/r-1)_+$ est convexe, comme somme de fonctions convexes. Entre deux points $u<v$ où l'on sait $G\le Cy^\theta$, elle reste sous sa corde, et l'écart entre $y\log y$ et sa propre corde est au plus $(v-u)^2/(8u)$. Avec des points espacés d'au plus $Kx^{3/4}$, cet écart est au plus $K^2\sqrt y/8$ : il suffit de construire la chaîne aux points d'un **maillage de pas $x^{3/4}$**. La preuve formelle n'utilise pas cette économie, pour autant que nous l'ayons lue : sa majoration vaut pour chaque $x$ de la fenêtre.

### 6.5 La réponse

L'équilibre lui-même ne coûte presque rien : quelques inégalités entre paramètres. Le ½ est une **contrainte que les objets doivent satisfaire**, et non un théorème difficile. Ce qui coûte, c'est de fabriquer des familles qui la satisfont : des hôtes de degré $\approx x^{2+8\varepsilon}$, des rangs $k\ge x\,m$, et des pertes par relèvement linéaires en $m$ (§ 7). Le bilan lui-même est une comptabilité.

> **Réponse à la question 5.** Le modèle dominant des pertes comporte deux parts, en plus d'un reste contrôlé par les autres contraintes de taille. Un coût fixe, de l'ordre de $x$, est l'imprécision d'une seule couche de divisibilité, et il est amorti sur les $m$ relèvements : c'est le coût fixe amorti, $x/m$. La contribution croissante au coût par relèvement est bornée dans la preuve formelle par un terme linéaire en $m$ ; son lien précis avec la croissance des rangs reste à reconstruire. Dans le modèle, leur somme est minimale en $m=\sqrt x$, où elle vaut $2\sqrt x$, exactement comme $p/a+a$ chez Stepanov. Les paramètres effectifs comportent des marges en ε : la borne établie sur les fenêtres est $x^{1/2+O(\varepsilon)}$, non la borne lissée $O(\sqrt x)$ que l'on obtient, une fois GRH établie, pour un caractère fixé. Ce ½ n'est pas fortuit. Un zéro sur la droite critique interdit tout exposant strictement inférieur à $1/2$ (§ 6.3) ; la figure montre les fluctuations jusqu'à $10^7$, sans le prouver. Dans cette architecture, c'est la rencontre de deux termes de l'erreur normalisée qui permet d'atteindre cet exposant, les autres termes étant contrôlés : l'un, $x/m$, est inversement proportionnel à $m$, l'autre est linéaire en $m$. Avec une perte par relèvement quadratique, la méthode ne démontrerait qu'une région sans zéros.

### Atelier 5. La comparaison dans un réseau

Le principe des §§ 2 et 5 tient en une ligne. Pour un réseau entier de base $v_1,\dots,v_n$, de matrice $A$, la divisibilité minore $\log|\det A|$ et l'inégalité de Hadamard le majore :
$$\sum_pe_p\log p\;\le\;\log|\det A|\;\le\;\sum_i\log\|v_i\|,$$
où $p^{e_p}$ divise $\det A$. Les colonnes $(1,1)$ et $(1,7)$ donnent $\det A=6$, divisible par 2 et par 3, et un produit des longueurs $\sqrt2\cdot\sqrt{50}=10$ ; le déterminant de Gram vaut $36=6^2$. Avec des familles de vecteurs, l'assemblage final de la preuve est une comparaison du même type, entre trois réels.

**L'exercice** (d'après P. D. Nelson [Ne], ch. 35). Une famille de $n$ vecteurs indépendants dans un espace de dimension $d$, avec $\tfrac d2\le n\le d$, est soumise à trois bornes. On note $c$ la borne logarithmique sur le déterminant de Gram et $\delta$ le coût logarithmique pour rendre les vecteurs entiers. Supposons
$$d(H-3F)\le c+2\delta,\qquad c\le n(H-\rho+F),\qquad \delta\le dI .$$
La première borne oblige une famille qui engendre presque tout l'espace à payer en taille ou en dénominateurs. La deuxième traduit le gain $\rho$ obtenu sur la taille de chaque vecteur. La troisième limite le coût des dénominateurs. Montrer que, si $H+F\ge0$, alors $n\rho\le d(4F+2I)$.

*Solution.* En enchaînant les trois bornes, $d(H-3F)\le n(H-\rho+F)+2dI$, donc, exactement, $n\rho\le d(4F+2I)-(d-n)(H+F)$. Comme $n\le d$ et $H+F\ge0$, le dernier terme est négatif ou nul, d'où $n\rho\le d(4F+2I)$ ; avec $n\ge d/2$ et $F,I\ge0$, $\rho\le8F+4I$. Le gain par vecteur est donc borné par les seules erreurs ; c'est ce qui borne le reste des sommes de premiers.

*Contre-exemple.* L'hypothèse $H+F\ge0$ ne peut pas être retirée. Avec $d=2$, $n=1$, $H=-10$ et $F=I=\delta=0$, la famille $c=-20$, $\rho=10$ vérifie les trois bornes, mais $n\rho=10>0=d(4F+2I)$.

**Que mesure l'indice ?** Prenons pour cible $L=\mathbb Z$ avec sa métrique usuelle et un entier $q>1$. Le vecteur $q$ engendre un sous-réseau d'indice $q$, mais il est déjà entier. Son coût est donc $\delta=0$. Pour le vecteur $1/q$, il faut multiplier par $q$, d'où $\delta=\log q$. On peut maintenant calculer le terme $c+2\delta$ de l'exercice. En rang plein sur $\mathbb Q$, sans torsion et pour une métrique de Gram rationnelle, notons $L$ le réseau cible, $M$ le réseau engendré par les vecteurs et $J=M\cap L$. Pour rendre les vecteurs entiers, il faut que leurs combinaisons engendrent un sous-réseau de $J$. Une base de $J$ atteint donc le plus petit coût, $\log[M:J]$. Comme $\operatorname{covol}(J)=[M:J]\operatorname{covol}(M)$ et que le déterminant de Gram est le carré du covolume, les valeurs minimales vérifient
$$c+2\delta=2\log\operatorname{covol}(J).$$
En rang incomplet, une direction manque à ce calcul. Ainsi $e_1$ garde la même longueur dans $\mathbb Ze_1\oplus t\mathbb Ze_2$ pour tout entier $t>0$, alors que le covolume de la cible vaut $t$.

**Dans la preuve de Sernau.** `IndexLe` demande, en chaque premier, des combinaisons entières qui conviennent simultanément à toutes les torsions admises. Dans `New.star_inequality`, l'exercice s'applique avec $H=\mathrm{mainAmount}$, $F=f\,a\,(\log b)^4$, $\rho=m\cdot\mathrm{rem}$ et $I=10\log(1+2b^2)\cdot f\,a\,(\log b)^3$. Le signe vient de `mainAmount_nonneg`, et $4/b^2\le\tfrac12$ donne $d_T\le 2n$. Les trois bornes de l'exercice et sa conclusion y portent des noms :

- la borne inférieure est le **Théorème C** (`New.Data.integral_forms_long`) ;
- les formes courtes et leur indice forment le **Théorème A** (`span_short_integralRamified_eq_top`, `indexLe_normalizedPoincare`) ;
- le fait que peu de translatés engendrent presque toute la cible est le **Théorème B** (`enough_forms`, sans rapport avec le Théorème B des arcs du § 7) ;
- la conclusion est `New.star_inequality`, soit $m\cdot\mathrm{rem}\le f\,a\,(\log b)^5$.

Le Théorème C contrôle aussi le coût de compléter une famille de rang incomplet. Il porte 45 % du poids de la preuve raccourcie, à travers les bornes de Selmer et la construction de représentations galoisiennes. Dans la preuve d'origine, on peut aussi suivre le covolume jusqu'au bilan du § 6.2. La borne de covolume des modules majore d'abord le covolume logarithmique normalisé de chaque module $M_j$. Le recollement de ces modules fait intervenir les déterminants et les corrections aux places finies. On obtient une majoration de la pente du réseau dual. La borne de division (A4) combine ensuite cette pente avec la hauteur de l'application de périodes et les termes locaux. Cette identification est maintenant faite au niveau des rôles, et vérifiée en plusieurs points sur les deux exports ([Co], §§ 8 et 9). Les « types » de l'inégalité des diviseurs de l'archive (§ 5.4) sont les torsions de la preuve raccourcie ; le réseau recollé place par place est son réseau tordu ; l'hypothèse de factorisation est son théorème de factorisation du volume ; et les covolumes des modules correspondent au « coût d'un relèvement » ([VL, théorème 36.4]). Le terme $H=\mathrm{mainAmount}$ réunit ce que le bilan de l'archive élimine en trois compensations distinctes.

**Deux différences entre les routes.** La première est une divergence de construction, établie sur les deux exports. Dans l'archive, les $m$ relèvements sont tordus par le même caractère $\xi$ ; dans la preuve raccourcie, le $j$-ième l'est par la puissance $\xi^{\,j}$, d'où la condition que $\xi,\xi^2,\dots,\xi^m$ restent non triviaux. La seconde concerne l'exposant ½. Dans l'archive il vient de l'arbitrage du § 6.1 entre un coût fixe amorti, en $x/m$, et une contribution croissante au coût par relèvement, en $m$. Dans la preuve raccourcie l'erreur finale est en $1/m$ seul, et c'est une contrainte de tailles qui interdit $m$ au-delà de $\sqrt x$ : l'écart entre les poids de deux relèvements consécutifs doit dominer les rangs. La contribution croissante de l'archive est devenue une condition sur les données ⟦I⟧.

**Transition.** L'exposant ½ apparaît au terme d'un calcul presque élémentaire. C'est pourtant ici que se révèle la véritable difficulté de la preuve : les objets capables de satisfaire simultanément les contraintes de ce calcul ne sont pas élémentaires du tout. Dans le régime de paramètres de cette construction, le ½ dépend notamment du contrôle linéaire des pertes et de la possibilité de diviser les réseaux ; d'autres architectures pourraient atteindre la même précision autrement. Nous avons compris ce que ces objets doivent faire ; il reste à comprendre pourquoi ils existent. Le dernier paragraphe de la partie I ne le démontre pas. Il dit ce que coûtent ces conditions : les groupes de Tate–Shafarevich à borner, les représentations galoisiennes à construire, et la correspondance de Langlands locale à fournir.

## 7. Les pertes, et les théories qu'elles mobilisent

Le mécanisme des §§ 2 à 6 tient en quelques pages. Il ne fonctionne qu'à trois conditions. Les pertes doivent rester *linéaires* en la longueur de la chaîne (§ 6). La *division* des réseaux doit être possible sans perdre le profil gagné (§§ 4.3 et 5.4). Du côté archimédien, la compensation des termes principaux doit rester *exacte* (§ 5). Le § 5 a dit comment les deux dernières sont utilisées (covolume, théorème S, masses) ; ce paragraphe dit ce qu'il en coûte de les obtenir. Ces conditions ont trois coûts, que supporte le reste de la preuve.

### Trois difficultés cachées derrière une inégalité

À ce stade, le lecteur peut raisonnablement se demander pourquoi la preuve a besoin de tant de théories. Nous avons écrit quelques inégalités relativement simples, et pourtant leur justification mobilise des millions de déclarations. Il faut imaginer que chaque flèche de l'argument porte des obligations simultanées : non seulement l'opérateur doit exister, mais son image doit avoir le bon rang, son coefficient doit être entier aux places pertinentes, son coût doit être maîtrisé et ses normes doivent être évaluables. Une seule défaillance peut annuler la précision recherchée.

**Un modèle de projection.** Considérons $T=\begin{pmatrix}0&1\\0&\ell\end{pmatrix}$ pour un premier $\ell$. Les valeurs propres sont 0 et $\ell$, distinctes sur $\mathbb Q$. Le projecteur sur l'espace propre de valeur $\ell$ est

$$P=\frac{T}{\ell}=\begin{pmatrix}0&1/\ell\\0&1\end{pmatrix}.$$

Il vérifie $P^2=P$, mais n'est plus entier. Pourquoi ? Les deux valeurs propres deviennent égales modulo $\ell$. Il faut diviser par leur différence pour isoler un espace propre. Les opérateurs de Hecke fournissent des systèmes de valeurs propres beaucoup plus riches, et des congruences peuvent rendre l'isolation des formes utilement arithmétiques coûteuse. Le modèle montre pourquoi un dénominateur peut apparaître même si tous les opérateurs de départ sont entiers.

Ce modèle a un pendant exact dans la réécriture de Sernau, lu sur son export. La représentation galoisienne y est mise sous forme de blocs : un bloc de rang $r$ et, sur la diagonale, au plus $t$ puissances $\chi_{\rm cyc}^{-e}$ du caractère cyclotomique. Pour isoler chacune, la preuve divise par le produit des différences $\prod_{e'\ne e}\big(\chi_{\rm cyc}^{-e}(g)-\chi_{\rm cyc}^{-e'}(g)\big)$, en un seul élément $g$ bien choisi, et la valuation de ce produit entre linéairement dans la borne du dénominateur (carnet, E48 à E50).

Les représentations galoisiennes permettent, dans de nombreux problèmes automorphes, de traduire des congruences de valeurs propres en informations cohomologiques sur des représentations. Les groupes de type Tate–Shafarevich mesurent alors certaines obstructions ou classes qui satisfont des contraintes locales. Il n'est pas nécessaire de maîtriser ces théories pour comprendre ce qu'on voudrait contrôler : la quantité de divisibilité perdue quand on impose des conditions arithmétiques supplémentaires.

**(a) Les dénominateurs de Hecke, et les groupes de Tate–Shafarevich.** Pour isoler les formes utiles, on projette sur des espaces propres de Hecke. Cette projection ne préserve pas les réseaux entiers. Ses dénominateurs peuvent venir de congruences entre systèmes de valeurs propres, et ils font perdre une part de la divisibilité gagnée. Dans de nombreux problèmes automorphes, ces congruences se lisent sur des extensions de représentations galoisiennes : c'est la *motivation* ⟦I⟧ du rôle de Ш, non une implication générale. Ce que fait la preuve est plus précis : elle borne la longueur de groupes de Tate–Shafarevich de torsions de Tate sur l'hôte :
$$\sum_\ell\log\ell\sum_{1\le e<x^{401}}\operatorname{len}\,\mathrm{Sha}^1_\ell\big(E,\mathbb Q_\ell/\mathbb Z_\ell(-e)\big)\;\le\;\exp(x^\varepsilon/2).$$
C'est l'énoncé exact de la preuve formelle : les longueurs de Ш sont finies pour toutes les torsions $e<x^{401}$, et leur somme pondérée est au plus $\exp(x^\varepsilon/2)$. La note d'Alpöge présente le résultat comme une borne polynomiale en le conducteur, effective et uniforme en ℓ ; l'énoncé intermédiaire qui donnerait cette dépendance n'a pas été lu. Elle est obtenue par des congruences d'Eisenstein sur $U(3)$ et $\mathrm{GSp}_4$, à la Ribet et Mazur–Wiles, avec le système d'Euler de Kato, des bornes de type Soulé et Ferrero–Washington ($\mu=0$). Deux de ces ingrédients sont repérés sur l'export, au niveau des squelettes (carnet, E73). Ferrero–Washington y est démontré à partir du théorème de Stickelberger, par une méthode où nous reconnaissons celle de Sinnott ⟦I⟧. Pour les petites torsions, la borne passe par la torsion de l'homologie de $\mathrm{GL}_n$ des entiers du corps ; elle est doublement exponentielle en une puissance de $e$, et nous y lisons la borne de type Soulé ⟦I⟧. Elle suppose un théorème de rang en degré impair, du type de Borel ⟦I⟧, que la preuve formelle démontre par des opérateurs de Hecke. Ensemble, ces blocs pèsent environ neuf fois la borne correspondante de la réécriture. Le système d'Euler de Kato est lui aussi repéré sur l'export (carnet, E75). Il y démontre l'annulation du groupe de Selmer de Bloch–Kato pour des représentations de rang 2 attachées à des formes modulaires de poids impair. Il ne sert qu'à l'énoncé de fenêtres du § 1.5, dont il fait environ un septième du poids. La partie de parité opposée passe par des nombres de Bernoulli. La constante 401 borne la plage des torsions. Alpöge : « fight for a significant weakening of Vandiver ». Dans la preuve formelle, cette borne est fournie avec le corps hôte, et elle borne la masse des places tordues dans le budget de perte par relèvement, ce qui conditionne la division. Le passage par les dénominateurs de Hecke décrit ci-dessus est une lecture ⟦I⟧, que les énoncés n'explicitent pas.

**Un modèle exact de pertes d'intégralité.** Soit $R$ un anneau de valuation discrète, d'uniformisante π, de corps résiduel à $q$ éléments, et $L\subseteq L'$ deux réseaux de même rang. La forme normale de Smith donne des bases avec $L'=\bigoplus_iRe_i$ et $L=\bigoplus_iR\pi^{a_i}e_i$, d'où
$$\operatorname{len}_R(L'/L)=\sum_ia_i,\qquad\log|L'/L|=\log q\sum_ia_i.$$
Une division par des exposants locaux est donc une perte additive de longueur, et pour une chaîne $L_0\subseteq\cdots\subseteq L_m$ de même rang, $\operatorname{len}(L_m/L_0)=\sum_j\operatorname{len}(L_j/L_{j-1})$. Si des modules finis de défauts $M_w$ s'injectent **ensemble** dans un module fini $H$, c'est-à-dire $\bigoplus_wM_w\hookrightarrow H$, alors $\sum_w\operatorname{len}M_w\le\operatorname{len}H$. Des injections séparées ne suffisent pas : avec $H=R/\pi R$ et plusieurs copies $M_w=H$, chaque injection existe, mais la somme des longueurs dépasse $\operatorname{len}H=1$. C'est la forme qu'aurait un contrôle des places tordues par des longueurs de Ш : il faudrait un morphisme **conjoint**, ou payer un facteur de multiplicité explicite. Ce modèle est un mécanisme possible ⟦I⟧ : le morphisme réel (restriction, quotient, groupe de Selmer, ou simple inégalité de comptage) n'a pas été identifié dans l'export.

**Ce qu'est le défaut local.** L'énoncé de la donnée locale, dans la preuve formelle, permet d'aller au-delà de la motivation. En chaque place tordue $w$, de caractéristique ℓ, la preuve dispose d'une algèbre de Hecke locale $T$ agissant sur un module libre $M$, d'un réseau $L\subset M\otimes\mathbb Q_\ell$ et d'une partition de ses systèmes propres en « bons » et « mauvais », d'espaces propres $E_{\rm good}$ et $E_{\rm bad}$. Le défaut local, noté $\eta_{\rm loc}$, est la longueur de
$$\big(E_{\rm good}\cap(L+E_{\rm bad})\big)\big/\big(L\cap E_{\rm good}\big),$$
c'est-à-dire le quotient de la projection de $L$ sur $E_{\rm good}$ par la trace de $L$ sur $E_{\rm good}$ : c'est **le module de congruences** de Ribet et Wiles. Sur le modèle de projection du début, $T=\begin{pmatrix}0&1\\0&\ell\end{pmatrix}$, $L=\mathbb Z^2$, la projection de $L$ sur l'espace propre de valeur ℓ est $\mathbb Z(1/\ell,1)$, sa trace est $\mathbb Z(1,\ell)$, et le quotient est $\mathbb Z/\ell$ : le défaut vaut $1=v_\ell(\ell-0)$, exactement le dénominateur du projecteur. La motivation des dénominateurs de Hecke est donc la définition même de la quantité que Ш doit borner. La borne locale lue sur l'export est
$$\eta_{\rm loc}\;\le\;\sum_{\pi\ \text{bon}}\mathrm{mult}(\pi)\Big(\sum_{0<e<t}\operatorname{len}\text{Ш}(\ell,e)+\text{termes locaux}\Big),$$
sous des hypothèses qui font intervenir les représentations galoisiennes attachées aux systèmes propres et des caractères $\chi\cdot\mathrm{cyc}^{-(c-1)}$, torsions de Tate. Sa preuve passe par la théorie de Hodge $p$-adique et la réciprocité d'Artin ; son schéma est celui de la méthode de Ribet ⟦I⟧, où des congruences produisent des classes de cohomologie dont Ш majore la taille. Elle n'est pas reconstruite.

**Comment Ш entre.** La masse des places tordues de l'étage $j$ est majorée par des termes de taille et par une somme sur les caractéristiques résiduelles des places tordues, chaque premier ℓ n'étant compté qu'une fois, de terme $\log\ell\sum_{1\le e<t}\operatorname{len}\text{Ш}(\ell,e)$. Ш entre donc une fois par premier, avec un **facteur de multiplicité explicite** $d_{Z_0}(j)$, la dimension de l'espace du $j$-ième relèvement pour la chaîne non tordue : c'est le second scénario du modèle de pertes d'intégralité. Les places concernées sont celles dont la caractéristique résiduelle est l'un des deux premiers de niveau $g_0\ne g_1$ attachés à l'hôte, ceux dont le logarithme figure déjà dans la taille des colonnes (§ 5.4), et non $q$ ou $d$. Le lien entre un défaut local et les longueurs de Ш est dans une démonstration que nous n'avons pas lue. La taille de la borne, elle, n'est pas l'obstacle : avec $b=e^{x^\varepsilon}$, $\exp(x^\varepsilon/2)/b=\exp(-x^\varepsilon/2)$, qui absorbe tout facteur polynomial en $x$.

**Ш en deux premiers seulement.** Adriazola [Ad, § 17] organise ce passage de la même façon, ce qui recoupe la lecture précédente. Le défaut $\eta(M,G)$ d'un réseau de Hecke $M$, relativement aux systèmes propres $G$ qui apparaissent dans le relèvement, est la longueur de $\pi_GM/(M\cap V_G)$ : le module de congruences ci-dessus, pour lequel il cite Hida et Ribet. Sa somme pondérée $H_j$ sur les places tordues de l'étage $j$ vérifie [Ad, théorème 17.10]
$$H_j\;\le\;R_j^{\rm tw}+d_j^0\big(V_{g_0}+V_{g_1}+O_\varepsilon(b)\big),\qquad V_l=\log l\sum_{e=1}^{t-1}\operatorname{len}\,\text{Ш}_l(E,e),$$
où $d_j^0$ est la dimension de l'espace relevé. **Les groupes de Tate–Shafarevich n'interviennent qu'aux deux premiers de niveau** $g_0,g_1$, qui sont grands : $l\ge(kb)^8$. La preuve formelle démontre cette borne terme pour terme, pour $l\in\{g_0,g_1\}$ et à chaque étage. Aux autres caractéristiques, Ш n'apparaît pas : après élimination des systèmes propres parasites par des opérateurs de Hecke entiers construits à partir des représentations galoisiennes, le défaut est nul pour tout grand premier hors d'un ensemble exceptionnel de taille bornée, et au plus $2C\,f\,m\,b$ aux deux premiers ramifiés $q$ et $d$. C'est là que sert la taille de $q$ et $d$ : le théorème local qui donne cette borne coûte un terme $r\,b/l$, où $r$ est le rang du bloc relevé, et ce terme ne tient dans le budget $m\,b$ que si $l\gtrsim r/m$ (carnet, E42 à E44). Dans la reconstruction d'Adriazola, ces comparaisons sont admises [Ad, hypothèses 17.2 à 17.9].

**Pourquoi une congruence coûte de la pente.** Le même paragraphe d'Adriazola dit par où ce défaut entre dans le bilan. Soit $M$ un réseau hermitien, $W$ le sous-espace des formes relevées, $\Pi$ la projection orthogonale de $M$ sur $W$, $\Pi^\circ=M\cap W$ et $\Pi^\#$ le dual de Π dans $W$. Alors $\Pi^\#\subseteq\Pi^\circ\subseteq\Pi$ quand $M$ est entier, et [Ad, lemme 17.13]
$$\operatorname{disc}_w(\Pi)=\operatorname{len}_w(\Pi/\Pi^\circ)+[\Pi^\circ:\Pi^\#]_w .$$
Le premier terme est le module de congruences ; le second est nul si $M$ est unimodulaire, et au plus $\dim W\cdot v_w(a)$ si $aM\subseteq M^\#$. Le discriminant du réseau projeté, donc la pente de la cible $R^\vee$, augmente exactement de la longueur du module de congruences : **une congruence entre formes relevées et formes parasites relève le plafond de l'inégalité de pentes**, et c'est ce relèvement que Ш doit borner. Sur $\mathbb Z^2$ avec l'échange des coordonnées et $W=\mathbb Q(1,1)$, $\Pi=\frac12\mathbb Z(1,1)$, $\Pi^\circ=\Pi^\#=\mathbb Z(1,1)$ et le discriminant en 2 vaut 1. C'est pourquoi la borne de Ш entre dans la ligne A4 du bilan, celle de la division, et non dans la ligne des gains. La preuve formelle procède de cette façon : le défaut y est la longueur locale du quotient de deux réseaux, un lemme le compare à un indice local, et le théorème qui borne la pente du dual de la cible (§ 5.4) prend en hypothèse une majoration de ces indices aux places tordues. Nous n'avons pas déplié les deux réseaux en question ; l'identification repose sur la forme des énoncés.

**La même perte dans la réécriture, sans fenêtre.** Le lien entre le défaut et les groupes de Selmer, non lu dans la preuve d'origine, se lit sur les énoncés de la réécriture de Sernau, avec la description de Banks pour guide [Bk, § 7.3]. Il tient en cinq temps.

1. *Réductibilité.* La représentation galoisienne d'un relèvement a la trace d'une somme : un bloc de rang $r$, tordu par un caractère auxiliaire ψ, et les puissances $\chi_{\rm cyc}^{-e}$, $e<n-r$.
2. *Un dénominateur est une congruence.* La quantité bornée est le dénominateur du projecteur sur les relèvements, celui du modèle de projection. Il mesure une congruence entre un relèvement et une forme qui n'en est pas un ; la méthode de Ribet en tire des classes de cohomologie à valeurs dans les blocs [Bk].
3. *Trois lots.* L'énoncé central borne la valuation de ce dénominateur par une somme : la longueur d'un groupe de Selmer cristallin du bloc tordu ; le coût de ramification de ψ ; une perte locale au-dessus de ℓ, mesurée par des défauts de réseaux ; un terme d'erreur, où entrent les classes des torsions de Tate.
4. *Le premier lot est annulé.* Pour chaque ℓ, il existe une torsion anticyclotomique, ramifiée en des places auxiliaires, après laquelle la longueur de Selmer est au plus $(4f+3)\,r\,v_\ell(G)+2^{-\ell}$, où $G$ est un entier et $f$ un paramètre fixés par les données. Hors des diviseurs de $G$, cette longueur est donc nulle. La réécriture ne borne aucun groupe de Selmer à la torsion triviale [Bk] : elle choisit la torsion qui le tue. Le choix passe par un polynôme en des variables de torsion, dont la valuation en un point majore la longueur de Selmer tordue, puis par des racines de l'unité qui conviennent aux $m$ premières puissances du caractère à la fois.
5. *Le deuxième lot est borné uniformément.* Pour $E\subset\mathbb Q(\zeta_N)$, la longueur des classes concernées est au plus $v_\ell(X)$, avec $X\le2^{4(N+t+3)^{27}}\,h(E)$, pour tout ℓ et tout $e<t$ : le théorème de Stickelberger annule la partie impaire, et le nombre de classes $h(E)$ règle $e=0$. Un annulateur ne borne pas une longueur : il faut aussi un nombre de générateurs. Il vient d'un petit nombre de points qui suffisent à détecter une classe non nulle, fournis par un système de Kolyvagin bâti sur les mêmes sommes de Gauss.

La comparaison éclaire les fenêtres du § 1.5 ⟦I⟧. La preuve d'origine borne Ш des torsions de Tate par la tour cyclotomique, ce qui laisse des exposants exceptionnels et impose des fenêtres. La réécriture borne des classes analogues par Stickelberger, uniformément en $e$ : elle n'a ni exposant exceptionnel ni fenêtre de cette origine. Les deux familles de classes ne sont pas identiques (toutes les classes localement triviales d'un côté, la partie impaire de l'autre), et nous n'avons pas comparé ces deux énoncés terme à terme. Les deux preuves partent pourtant du théorème de Stickelberger : la preuve d'origine s'en sert pour établir $\mu=0$, puis lit Ш dans la tour ; la réécriture s'en sert directement comme annulateur. Pour le premier lot, les deux énoncés ont la même forme ⟦I⟧ : un déterminant en des variables de torsion, dont la taille est mesurée par un même élément du groupe de Galois. La preuve d'origine borne un coefficient de ce déterminant ; la réécriture borne directement une valeur en des racines de l'unité. Dans la preuve d'origine, la longueur de Selmer tordue est exactement la valuation de la valeur du déterminant, et un lemme sur les racines de l'unité, pendant de celui de la réécriture, fait passer du coefficient à la valeur (carnet, E75). Aux premiers 2 et 3, la preuve d'origine a une borne à part, avec un terme de plus. La réécriture n'a pas de cas à part dans les énoncés que nous avons balayés : les petits premiers y sont absorbés par le budget ⟦I⟧. Les preuves des deux bornes de Ш sont lues au niveau de leurs squelettes ; celles des places auxiliaires, des défauts locaux et de l'attachement des représentations galoisiennes ne sont pas lues (carnet, E51, E52 et E73).

**La perte locale au-dessus de ℓ, dans les deux preuves.** C'est le troisième lot. Ses énoncés sont lus des deux côtés (carnet, E64 à E66). Les deux preuves partent de la même définition, celle des classes de cohomologie *cristallines* d'un réseau galoisien, et distinguent les deux mêmes cas. Si ℓ est non ramifié et les poids hauts, la borne dépend de la rareté des lettres épaisses (« Préserver les gains », plus bas). Si ℓ est modérément ramifié, elle ne dépend que du nombre de caractères de l'inertie et de la largeur des fenêtres de poids. Mais elles ne bornent pas la même quantité. La preuve d'origine borne un **relèvement** : les classes cristallines d'un quotient se relèvent au grand réseau, à $\ell^e$ près. La réécriture borne une **annulation** : les classes venues du grand réseau annulent, à $\ell^e$ près, les classes cristallines du dual, et un théorème convertit ce défaut en défaut de cristallinité des classes de Ribet. La dualité locale de Tate échange les deux formulations ⟦I⟧ ; l'origine s'appuie sur un énoncé séparé de dualité entière exacte, la réécriture l'incorpore à la définition du défaut.

Les moyens diffèrent davantage. La preuve d'origine démontre, sans hypothèse, le théorème de Bhatt et Scholze [BS] qui réalise tout réseau d'une représentation cristalline par un $F$-cristal prismatique ; elle en tire des modules de Wach, puis ses théorèmes locaux. Cela pèse de l'ordre de 2 millions de lignes avant ceux-ci. La réécriture construit directement, dans l'anneau de périodes $A_{\inf}$, un repère de Kisin attaché à une tour de Kummer, en 0,1 million de lignes environ. Elle ne redémontre pas le théorème de Bhatt et Scholze : elle fabrique seulement le repère dont elle a besoin. Aucune preuve n'est lue, et l'identification des deux cas est une correspondance de rôles.

**(b) Les représentations galoisiennes.** Les congruences demandent des représentations galoisiennes attachées aux formes automorphes polarisées des groupes unitaires, avec compatibilité local-global. Le projet les construit **sans la cohomologie étale des variétés de Shimura** :

- d'abord par relèvement thêta ;
- puis par **réalisation géométrique en poids 1** dans la cohomologie cohérente (formule de Lefschetz holomorphe) ;
- enfin par **congruences ℓ-adiques**.

**Le même noyau géométrique dans les deux preuves.** Lu sur les énoncés des deux exports (carnet, E58, E59, E62, E64). Dans la réécriture, ce bloc pèse plus d'un quart du volume (27,6 %) : les représentations y sont découpées dans la cohomologie ℓ-adique d'un modèle d'une variété à structure PEL, construit dans le projet, d'abord en rang impair. Dans la preuve d'origine, le noyau correspondant pèse 5,5 %. Des deux côtés, l'étape en ℓ a la même forme : une relation de congruence sur la fibre spéciale entraîne que la représentation est cristalline et que son Frobenius satisfait l'équation de Hecke. La preuve d'origine écrit cette relation point par point, sans anneau de correspondances. La comparaison cristalline dont dépend cette étape est démontrée dans chaque projet ; dans la réécriture elle occupe 2,4 % du volume, pour une cohomologie définie par des groupes d'extensions de foncteurs. Aucune preuve n'est lue.

**(c) La correspondance de Langlands locale, en partie seulement.** Elle n'est démontrée qu'en **profondeur zéro** (théorie de Green des caractères de $\mathrm{GL}_n(\mathbb F_q)$), avec des valeurs arbitraires ailleurs. La preuve n'interroge la correspondance qu'en des places où cette version suffit.

**Et la fabrication des objets**, la part la plus lourde (36 % du volume, contre 8 % pour les bornes de Ш et 6 % pour les représentations galoisiennes ; tableau de la vue d'ensemble) : familles d'espaces hermitiens définis aux signatures prescrites, paramètres de séries discrètes, noyaux thêta à coefficients entiers, rationalité des périodes (vecteurs tests, Siegel–Weil), quasi-orthogonalité, covolume.

**La même existence dans la réécriture.** La preuve d'origine range l'existence dans une structure de 46 champs, dont six données et quarante certificats, que produit un seul théorème ; son organisation est lue plus bas, au niveau des énoncés. La réécriture de Sernau procède autrement, et son organisation se lit sur les énoncés, avec le manuscrit [Mj] pour guide.

1. *Rien d'automorphe n'est choisi.* Les données sont arithmétiques : des échelles, deux rangs, un ensemble fini de places sans relation courte, trois premiers et deux entiers algébriques de norme prescrite. Les espaces hermitiens, les formes et les relèvements thêta en sont des fonctions.
2. *Ces données existent à toute échelle.* Leur existence vaut pour tout $x$ assez grand, sans fenêtre. Elle ne demande, comme arithmétique, que des premiers congrus à 1 modulo un module de taille polynomiale, dans de courts intervalles logarithmiques.
3. *L'existence des formes est un comptage.* Une seule application linéaire, l'application de Poincaré $P$, part d'un espace explicite de formes sur un groupe défini. Projetée sur la cible, elle est presque isométrique : la cible est donc non nulle. Un second moment sur un groupe fini Γ de translations, $\sum_{g\in\Gamma}\lVert P^*\rho(g)P\rVert^2$, borne les recouvrements entre les images translatées. La dimension $D$ de la cible est majorée de l'autre côté par un comptage de classes sur un groupe défini, grâce à l'égalité des traces de Hecke entre deux signatures. Un algorithme glouton en tire $O(\log b)$ translatés dont les images remplissent la cible à une fraction $4/b^2$ près.
4. *La simultanéité est dans les quantificateurs.* Le premier théorème dit que les formes sources entières et de relèvement court, pour tous les translatés et tous les conjugués à la fois, engendrent toute la source. Le deuxième choisit les translatés. Le troisième vaut pour toute famille libre presque pleine de la cible. Aucune famille n'a donc à cumuler trois propriétés obtenues séparément, ce qui était l'obstacle du § 5.4.

Le second moment tient ici le rôle de la quasi-orthogonalité des périodes dans la preuve d'origine ⟦I⟧ ; les deux énoncés ne sont pas comparés. Les preuves des deux estimations sur $P$ (crible orbital, périodes de Bessel) et de la comparaison de traces ne sont pas lues (carnet, E53).

**L'existence dans la preuve d'origine, lue sur les énoncés.** Elle a la même logique, sous une forme plus lourde (carnet, E59, E63, E64). C'est **une seule construction** : un *faisceau* automorphe est bâti en chaque point, et vingt-six des quarante-six champs sont des propriétés de ce faisceau, démontrées après coup « aux points construits ». Les objets ne sont donc pas choisis séparément puis rendus compatibles. La construction procède par couches. Des hôtes, d'abord, qui n'existent que sur un ensemble d'échelles : ce sont les fenêtres du § 1.5. Puis une *base*, qui est un corps de coefficients : un corps de nombres galoisien où les idéaux de $E$ deviennent principaux, et qui contient des racines de l'unité prescrites. Enfin deux passes de torsion, la seconde après agrandissement de ce corps, par des caractères d'ordre puissance d'un premier en des places auxiliaires. Ces torsions tiennent le rôle de celles que la réécriture choisit plus tard, dans son Théorème C ⟦I⟧.

Deux constats sur le volume. Dans le bloc d'existence, la construction des faisceaux pèse 19 %, leurs certificats 10 %, le raccord à Ш 7 %. Et, sous la construction des faisceaux, un tiers des lignes environ ne porte pas de mathématiques : quatorze termes de preuve géants y recopient une structure quand le corps de coefficients change, ce qui est un coût de la théorie des types. La réécriture travaille dans une clôture algébrique fixe et n'a pas cet étage. Aucune preuve n'est lue.

---

### Préserver les gains : Behrend, grappes et arcs

Fabriquer des gains locaux ne suffit pas ; il faut encore que leurs positions ne se gênent pas le long des orbites de Frobenius. C'est le rôle des ensembles sans relation courte du § 3.5, dont la construction est celle de **Behrend** : une sélection presque dense (densité $N^{-c/\sqrt{\log N}}$) avec peu de collisions structurées. La note d'Alpöge le dit à l'étape 19 : « precise choice of the Iwasawa tower, specifically using Behrend!! ». L'export permet de suivre ce qu'elle préserve, et par quel canal.

**Une clause démontrée mais inutilisée.** La preuve formelle construit un ensemble de positions $T_2$ de densité de Behrend, au moins $n_0\exp(-C\sqrt{\log n_0\log L})/L$, sans relation à trois termes. Pour tout translaté et toute orbite assez longue, **toute fenêtre de $L$ pas consécutifs en contient au plus deux points**, et l'orbite entière au plus un si elle est courte. Mais ce théorème est *inerte* : il entre dans un paquet dont les consommateurs n'extraient que d'autres clauses (partie II, « Ce qui est porté, inerte ou remplacé »).

**Le canal effectif.** La propriété utile est portée par une condition sur l'hôte. Sur une orbite longue, elle donne qu'au plus deux places épaisses tombent dans une fenêtre. Les lettres épaisses se regroupent donc en grappes d'au plus deux, séparées par des plages de lettres non épaisses. C'est l'hypothèse qu'utilise, étage par étage, le contrôle des pertes le long de l'orbite. La chaîne de dépendances remonte au contrôle des places tordues, **non aux gains** : la propriété de Behrend ne sert pas à réaliser les poids des gains.

**Le Théorème B des arcs.** Le lemme sur les mots est un théorème de la preuve formelle, noté ici $B_{\rm arcs}$ pour le distinguer du Théorème B de la réécriture de Sernau. Il est lu au niveau de l'énoncé et du mécanisme. Une lettre est *épaisse* si sa taille tombe dans une bande $[b,b+\eta]$. Pour un morphisme de réseaux cristallins (modules de Wach [Wa]), l'exposant du morphisme est borné par $C(n+1)\,r\,(h/l^2+(w+\eta)/l+S+1+\log_l(2h)+\eta\cdot\text{bande})+C\,n\,m\,e'$ sous l'une de deux hypothèses : soit les orientations alternent et il n'y a jamais trois lettres épaisses consécutives ; soit l'orientation est constante et il n'y a jamais $R$ lettres épaisses consécutives, auquel cas le terme $S+1+\log$ est multiplié par $R^2$. Il faut aussi les conditions de taille ($20w,20\eta,20S\le b$, au moins une lettre non épaisse) et le cadre de Hida : la condition combinatoire de Behrend ne suffit pas à elle seule. L'orbite se découpe en **arcs**, qui finissent à une lettre suivie d'une lettre non épaisse, et le coût d'un arc est majoré par le carré de sa longueur. Si le coût d'une grappe de longueur $r$ est majoré par $Cr^2$ avec $r\le R$, le total est au plus $CR\sum r$ : ce modèle explique le contrôle linéaire, sans prétendre que le coût réel croît quadratiquement. $B_{\rm arcs}$ est une borne supérieure, non une borne inférieure. C'est l'étape « premiers inertes » du contrôle des places tordues, et les relèvements d'arcs eux-mêmes (théorie des modules de Wach) ne sont pas lus. Leur pendant dans la réécriture est lu au niveau des énoncés : la même condition, jamais trois lettres épaisses dans une fenêtre, y borne l'exposant d'un cup-produit, à partir d'un repère de Kisin et non de modules de Wach (§ 7 (a) ; carnet, E65).

# Partie II. Bilan

## Ce qui semble nouveau ⟦I⟧

*Au vu des sources consultées ; établir la nouveauté demanderait une comparaison systématique avec la littérature.*

1. **Une multiplicité automorphe : Stepanov sur les entiers** (§ 4). L'ordre d'annulation de Stepanov devient la divisibilité $p$-adique de périodes de formes automorphes. Chaque couche vient d'une dérivation au point CM, et les couches s'empilent le long d'une chaîne de $m\approx\sqrt x$ relèvements thêta : la période se factorise par le produit $K_m\cdots K_1$, et les valuations s'additionnent. C'est l'idée centrale. Selon la note d'Alpöge, elle combine son analogie (Stepanov, un jouet de Fourier, Bost) et une suggestion de l'agent (la longueur $\sqrt X$). Sur le partage des rôles, voir l'annexe A.
2. **La multiplication complexe comme source de factorielles** (§ 3). Dans le modèle supersingulier, le taux garanti par la minoration est $p/(p+1)$ fois le taux de Legendre ; dans le modèle ordinaire, le calcul ne garantit pas de gain linéaire positif. Le profil obtenu est celui de $y!$ restreint par un caractère quadratique, et le prix à payer, un caractère parasite, est neutralisé en faisant varier le corps CM dans une famille immense, une fenêtre d'échelles à la fois.
3. **Une positivité arithmétique concrète, et exacte** (§ 5). La positivité de Weil (Castelnuovo, indice de Hodge), qui fait marcher RH sur les corps de fonctions, trouve ici un analogue arithmétique effectif : l'inégalité de pentes de Bost sur des réseaux de formes automorphes explicites. Du côté archimédien, les termes principaux sont calculés exactement (masses de Siegel, valeurs de Γ, produits d'Euler en convergence absolue) ; les autres estimations sont des bornes, assez précises pour le budget d'erreur (§ 5.6). Le calcul de ces quantités ne requiert pas en lui-même la localisation des zéros de ζ. Leur compensation avec le terme principal doit être établie dans l'assemblage, que cette synthèse ne reconstruit pas intégralement.
4. **L'exposant ½ par optimisation, au plancher** (§ 6). Il vient de l'équilibre $x/m+m$, comme dans un lemme de Siegel, et non de l'équation fonctionnelle. Il coïncide avec la taille réelle des fluctuations : par Hardy et le critère de Landau, aucun exposant inférieur n'est possible. Dans cette architecture, où le coût fixe est d'ordre $x$, c'est la **linéarité** de la perte par relèvement qui distingue une preuve de GRH d'une simple région sans zéros (§ 6.3).
5. **Une architecture « abstraite puis instanciée »** (vue d'ensemble). Le mécanisme est écrit sous hypothèses : son cœur est un théorème à sept entrées. Les théories lourdes y sont injectées tout en haut, par deux points d'entrée, le corps hôte et une structure de fabrication. C'est ce qui rend le mécanisme lisible malgré les 17 millions de lignes.
6. **Des résultats intermédiaires de valeur propre** :
   - bornes effectives de Tate–Shafarevich sur des familles de corps CM, uniformes en ℓ ;
   - Landau sur fenêtres ;
   - représentations galoisiennes par thêta et poids 1, sans cohomologie étale des variétés de Shimura ;
   - une formule de Petersson quantitative pour les coefficients de Bessel des groupes unitaires.

## Ce qui est classique, ou classique recombiné

Tchebychev, Stepanov et Bombieri, formule explicite, positivité de Landau, grand crible, théorème de Honda sur les groupes formels, correspondance thêta et Siegel–Weil, formule de masse de Siegel, formules de Rallis, Chowla–Selberg, lemme de Dwork, Legendre, Behrend, Hironaka, Moriwaki, Faltings–Chai, congruences d'Eisenstein, système d'Euler de Kato, Ferrero–Washington.

## Où en est-on, étage par étage

Le but de ce texte est une preuve qu'un mathématicien puisse lire d'un bout à l'autre. Après lecture complète de [Ad], on peut dire où l'on en est, étage par étage. Un énoncé est dit *apparié* lorsqu'il a été identifié, énoncé contre énoncé, à un théorème de la preuve formelle, et *apparié au niveau de la structure* lorsque seule sa structure l'a été ; les numéros sans autre mention renvoient à [Ad]. Seul le premier cas certifie l'énoncé exact. L'annexe F distingue encore, en deçà, l'appariement partiel ou par la seule conséquence, la correspondance au niveau des rôles, qui est une analogie et non une identification, et la simple localisation d'un producteur. Dans le tableau, « lisible à partir d'énoncés certifiés » s'entend avec les restrictions que chaque ligne précise.

| Étage | Preuve lisible | Ce qui manque |
|---|---|---|
| Des zéros à une majoration sur des fenêtres (§ 1) | **complète** : § 1.5 pour un niveau de caractères, [Ad, § 2] pour ζ, environ dix pages | rien |
| De la somme de premiers à l'excès d'une chaîne : hôte, places épaisses, colonnes, maillage (§§ 3.4, 6.4) | **complète pour ζ** [Ad, §§ 4–6], modulo deux théorèmes de sélection de premiers et une estimation à grande hauteur cités de son manuscrit long, public depuis le 20 décembre ([Ad1]) ; le cas d'un caractère général (profil 4 : 3) est rédigé dans [PMC], partie A | rien, hors les trois énoncés cités |
| La comptabilité : sept inégalités ⇒ borne, et l'équilibre en $\sqrt x$ (§ 6) | **complète** : § 6.2, [Ad, proposition 3.1], Nelson | rien |
| Gains aux premiers inertes (§§ 3.5, 4.3) | **lisible à partir d'énoncés certifiés** : théorèmes 9.1, 10.5, 12.4 retrouvés dans l'export ; hypothèses 8.3, 10.1, 10.3, 12.3 appariées, 11.3 au niveau de la structure seulement ; l'inégalité par orbite servie de la ligne (A1) reconstruite ([N1]). Déduits d'énoncés certifiés dans [PMC] (B.1, B.4 à B.11) : la ligne (A1), la borne d'indice, le terme de flot dans le cas utilisé, le transport de Hecke, le passage des jets aux réseaux | une preuve lisible de l'intégralité du noyau, du théorème de rang le long des arêtes de Hecke (dont une borne de moyenne) et du reste de l'admissibilité du système local (2 M de lignes), dont [PMC] ne reprend que trois pièces ; le théorème de flot dans le cas général ; l'extrémité source de la chaîne. Pour la réécriture, l'organisation est lue sur les énoncés (§ 4.5) : gain atteint sur un sous-réseau de colongueur bornée, encaissé par un rationnel ; restent les preuves de la divisibilité des dérivées thêta et des opérateurs de Hecke |
| Pentes et quasi-orthogonalité (§ 5.4) | **lisible à partir d'énoncés certifiés** : théorème de pente moyenne, bornes de Gram et factorisation par les périodes de Bessel (14.2) appariés ; intégralité et hauteur des applications de périodes (13.1) appariées au niveau de la structure seulement | une preuve lisible du théorème S, de la factorisation par les périodes de Bessel, de l'intégralité et de la hauteur des applications de périodes ; le reste plus fin de [Ad, théorème 13.4], non certifié |
| Tailles archimédiennes (§§ 5.4, 5.5) | **lisible à partir d'énoncés certifiés** : compensation du terme principal, Ω comme aire, formule de masse (certifiée sans condition en 2), premier auxiliaire, pente du réseau de base, correction finie ; étape des pages (§ 5.5). Le premier auxiliaire et la pente du réseau de base sont déduits d'énoncés certifiés dans [PMC] (B.13) | la pente de la cible est démontrée comme une identité à partir de ses entrées (§ 5.4) ; restent une preuve lisible de ces entrées (covolumes des modules, indices aux places tordues), de la hauteur des applications de périodes et de la formule de masse ; les normes des noyaux, non confrontées en propre |
| Corrections aux places finies | **complète** une fois les définitions admises [Ad, § 16], sauf un terme d'orbite non énoncé ; dans l'export, ce terme est le terme de flot, et les corrections sont données par des formules explicites ([PMC], B.8) | le lien entre ces exposants et les réseaux réels : il est fait dans [PMC] (B.8) aux seules places où la divisibilité de la chaîne est réclamée, des places inertes ; ailleurs les corrections n'entrent que dans le bilan global |
| Ш et places tordues (§ 7) | **lisible à partir d'énoncés certifiés** : le mécanisme (module de congruences, indice, pente de la cible) et la borne du défaut aux deux premiers de niveau sont appariés | une preuve lisible de la borne du défaut par Ш (théorie de Hodge $p$-adique, 4,7 M de lignes), de la table des autres premiers, et de la borne de Ш elle-même (8 % de la preuve formelle). Les énoncés de la perte locale en ℓ sont lus des deux côtés (§ 7) : relèvement dans l'origine, annulation dans la réécriture |
| Existence simultanée de tous ces objets | **aucune** pour la preuve d'origine, dont l'organisation est cependant lue sur les énoncés (§ 7) : un faisceau par point, des certificats démontrés après coup, une construction par couches. Pour la réécriture, l'organisation est lue sur les énoncés (§ 7) : données arithmétiques, existence des formes par un second moment, simultanéité par les quantificateurs | pour la preuve d'origine, toutes les preuves : 36 % de la preuve formelle ; « ouvert » selon [Ad]. Pour la réécriture, les preuves du crible orbital, des périodes de Bessel et de la comparaison de traces |
| Comparaison avec la preuve raccourcie | table ligne par ligne au niveau des rôles, vérifiée en plusieurs points sur les deux exports ([Co]) ; une divergence de construction établie (atelier 5) | l'identification exacte des quantités des deux côtés ; le sens de la divergence |

Trois constats. Le **squelette** (réduction, comptabilité, équilibre) a désormais une preuve lisible complète, d'une quarantaine de pages : c'est la partie I de [Ad] et les §§ 1 et 6 de ce texte. Le **mécanisme** a une preuve lisible conditionnelle, d'une cinquantaine de pages, qui tient en vingt-deux hypothèses ; mais elle cite 86 fois un manuscrit antérieur de 297 pages, qui n'est public que depuis le 20 décembre ([Ad1]), et dix-huit de ses hypothèses sont à ce jour confrontées à la preuve formelle. Neuf sont appariées, quatre le sont au niveau de la structure seulement, trois en partie, deux par leur seule conséquence, et quatre énoncés de budget et d'existence restent à confronter. Pour chacune des dix-huit hypothèses comparées, nous avons identifié un énoncé ou une construction correspondante dans la preuve formelle, bien que la moitié de ces correspondances restent partielles ou structurelles (détail en annexe F). La **fabrication**, c'est-à-dire la démonstration des vingt-deux hypothèses pour une même famille d'objets, n'a, pour l'archive d'origine et dans ce que nous avons lu, aucune version lisible ; pour la preuve raccourcie, [VL] et [BL] disent en fournir une, ce que nous n'avons pas vérifié. C'est là que se trouvent la borne de covolume, la quasi-orthogonalité, les représentations galoisiennes et les bornes de Tate–Shafarevich. Naskręcki et Slijepčević estiment à plus de mille pages son déploiement en langage ordinaire, même à partir de la réécriture courte de Sernau.

On est donc loin d'une preuve lisible complète au sens strict, et ce texte ne l'atteindra pas seul. Un objectif intermédiaire est à portée : une **preuve lisible modulo des énoncés certifiés**. Elle demande que chaque hypothèse admise soit appariée énoncé contre énoncé, et non au seul niveau de la structure, de sorte que le lecteur sache qu'elle est vraie sans lire le code, et puisse se demander pourquoi. Trois chantiers y mènent : apparier les vingt-deux hypothèses (article, § 9.5) ; rédiger le cas d'un caractère général, que [Ad] ne traite pas (c'est fait dans [PMC], voir ci-dessous) ; et remplacer les renvois au manuscrit long, alors non publié, par des démonstrations ou par des déclarations (il est public depuis le 20 décembre ; les cinq renvois que [PMC] relevait y sont lus et retrouvés dans l'export, quatre terme pour terme). L'estimation du 21 novembre, « une preuve humaine d'une centaine de pages », valait pour cet objectif intermédiaire, non pour la preuve complète.

**Où en est cet objectif.** Le document compagnon [PMC] (version 0.46) en est une première réalisation. Sa partie A démontre le théorème, pour un caractère général, à partir de seize énoncés certifiés. Sa partie B reprend ces énoncés un par un, avec une section par ligne du bilan : la somme de premiers contre le gain, avec le cas des orbites servies ; la pente de la source ; la clause d'intégralité, remontée jusqu'à la divisibilité locale ; la pente de la cible. Elle fait apparaître que la preuve tient par six compensations exactes, et que le gain n'est réalisé que dans la clause d'intégralité : les lignes (A1) et (A2) n'en utilisent que la formule. Les vingt-sept points que sa partie B laissait ouverts sont maintenant rédigés : le théorème de flot, dans le cas que la preuve utilise, et les hypothèses de rareté y sont démontrés. « Rédigé » ne veut pas dire démontré de bout en bout : chaque section nomme les énoncés certifiés qu'elle admet. Restent admis, entre autres, une borne de moyenne dont dépend le choix des poids, un théorème classique sur les représentations polynomiales de $\mathrm{GL}_n$ (la base standard), les entrées de l'inégalité des diviseurs pour la chaîne, et toute la fabrication. Depuis, deux expositions longues de la preuve raccourcie sont parues, [VL] adossée à Lean et [BL] qui se veut autonome ; aucune ne fait le pont avec l'archive d'origine, ce que tente [Co].

## Ce qu'on ne comprend pas encore

**Sur le mécanisme** (§§ 2 à 6) :

- **Pourquoi des poids alignés existent.** La question a maintenant une réponse conditionnelle : le seuil du gain est le nœud du plus haut poids, le même entier que le seuil de la somme de premiers, et la comparaison terme à terme laisse un reste logarithmique (§§ 3.5 et 4.3, d'après [Ad]). Ses hypothèses sont maintenant appariées à l'export pour l'essentiel (§ 4.3), et l'inégalité qui compare la somme de premiers au gain a une reconstruction locale sur les orbites servies, en plus du cas non servi traité par Rubinstein (§ 4.3, [N1]) ; la ligne (A1) entière est depuis déduite d'énoncés certifiés dans [PMC] (B.4 à B.6), décompte final et hypothèses de rareté compris, où il reste admis une borne de moyenne, tirée du théorème de rang, et des inégalités numériques non refaites. Il manque la réalisation : la construction des familles occupe 36 % du volume et n'a pas été lue en détail. Sur l'export, la source des gains est localisée dans un paquet local de résultats de modèle, de platitude et de projecteurs extrémaux (article, § 5.5).
- **Pourquoi la perte par relèvement est linéaire.** Sur l'export, c'est un budget imposé, $B_0\le2\,n\,m\,b\,x^\varepsilon$, dans lequel les familles doivent faire tenir les pertes aux premiers spéciaux, aux places tordues et aux places ramifiées. Pourquoi ce budget est réalisable (croissance des rangs, § 6.2) reste une lecture.
- **La simplification exacte du terme principal.** Son mécanisme est maintenant lu (Stirling plus Chowla–Selberg). Le chemin qui transporte la formule CM jusqu'à la division est établi. Ses preuves (bornes par pages) ne sont pas lues ligne à ligne : le § 5.5 et l'annexe E.1 en reconstruisent l'étape centrale, mais cette reconstruction reste partielle, puisque l'existence de fonctionnelles CM bien bornées n'est pas lue. Une page est un étage $j<m$ de la chaîne : les bornes par pages sont des bornes de réseau étage par étage. Le rôle exact des normes de Rallis dans la taille des maillons n'est pas suivi.
- **Les choix fins de l'hôte.** Les conditions exactes sont lues (§ 3.4) : `HostHyp`, la décomposition des petits premiers, la structure $E_0\times H$, et 2 et $q$ absorbés dans Φ. Restent le rôle de $q\equiv3\pmod8$ et du raffinement modulo 16, et le profil 4 : 3 qui donne le poids $1/(3o+1)$ (§ 1.3). **Pourquoi la paire dépend de l'échelle** a maintenant une réponse, lue sur l'export : deux contraintes arithmétiques, indépendantes de la réduction analytique. D'une part, la borne de Tate–Shafarevich est démontrée pour le corps hôte lui-même ; elle demande $q,d>2X^{401}+1$, où $X$ majore les échelles, et des échelles prises dans des fenêtres qui évitent un ensemble exceptionnel de cardinal borné. C'est elle, et non la majoration des parasites, qui crée les fenêtres du § 1.5. D'autre part, le défaut local en $q$ et $d$ n'entre dans le budget que si $l\gtrsim r/m$, une puissance de $x$ (§ 7 (a)). La réécriture de Sernau garde $d$ fixe : elle borne ses groupes de Selmer après une torsion choisie pour chaque premier, et la perte de son théorème local ne porte que sur les $m$ directions de petit poids, y compris aux premiers ramifiés ([Bk] ; carnet, E39 à E44).
- **Ce qui a été réglé.** Deux raccords que la lecture des énoncés laissait ouverts sont réglés par celle des termes de preuve : les trois propriétés de l'inégalité de pentes (intégralité, hauteur, rang) portent par construction sur une même famille d'applications, contenue dans un même champ d'une structure Lean (§ 5.4), et la somme sur les colonnes produit exactement la combinaison visée, les parasites étant bornés un par un.

**Sur les composantes** (§ 7) :

- **Le rôle exact de Ш.** Sur l'export, Ш accompagne le corps hôte et borne la masse des places tordues (où la donnée locale $\mu_w$ diffère de $\mu_0$), qui doit tenir dans le budget par relèvement $B_0$. Le défaut local est désormais lu : c'est le module de congruences du projecteur de Hecke (§ 7 (a)). Reste la preuve de sa borne par Ш, par la théorie de Hodge $p$-adique. Son schéma se lit en revanche sur les énoncés de la réécriture de Sernau : la perte s'y range en trois lots, et le groupe de Selmer du bloc y est annulé par une torsion (§ 7). Les preuves correspondantes ne sont pas lues non plus, et le rapprochement des deux bornes reste une lecture ⟦I⟧. Les énoncés de la perte locale en ℓ sont lus des deux côtés (§ 7 (a)) : les deux mêmes cas, en deux formulations duales. L'origine des fenêtres, elle, est lue (§ 1.5). Ш n'intervient qu'aux deux premiers de niveau $g_0,g_1$ de l'hôte.
- **Des écarts entre la reconstruction et la source.** Adriazola en documente plusieurs : l'écart entre nœuds ($c_h\ge755$), les inclusions aux extrémités de la chaîne, le décalage unique (§ 4.3), la couverture de la formule de masse en 2 par la littérature (§ 5.4), et la distinction entre le réseau de Weyl entier et le réseau engendré par les produits de mineurs, d'indice $2^{k(k-1)/2}$ pour le poids $(2,0,\dots,0)$, qui corrige son manuscrit antérieur. Aucun ne touche la preuve formelle ; tous indiquent où l'appariement demandera du soin.
- **Le covolume dans les deux preuves.** Le chemin du covolume à la pente duale de (A4) est identifié (atelier 5 et § 5.4). La correspondance avec les réseaux et les torsions du Théorème C de Sernau est faite au niveau des rôles et vérifiée en plusieurs points (atelier 5 ; [Co]). Restent sans pendant identifié : la correction finie (A5), les hauteurs des applications de périodes, et deux termes de l'inégalité des diviseurs. Les bornes de covolume des modules elles-mêmes sont dans la fabrication, non lue.
- **Les preuves internes** de la quasi-orthogonalité (minorations de séries de Poincaré, 5,1 M de lignes) et de la borne de covolume ; la partie déformations des bornes de Tate–Shafarevich ; les énoncés d'automorphie pour $\mathrm{GSp}_4$ et $U(3)$.

**Sur la nécessité** : Alpöge s'attend à des simplifications rapides. Les constantes (401, $1/52$, l'écart $120n^3$, …) ne semblent pas forcées. Le § 6.3 identifie plutôt une contrainte sur l'exposant global des pertes, dans cette architecture et pour les autres paramètres fixés.

## Ce qui est porté, inerte ou remplacé

Deux contrôles sur l'export et deux comparaisons montrent qu'une part de ce qui est « dans la preuve » n'y est pas exploitée, ou peut être réalisée autrement.

- **Des clauses inertes.** Un théorème livre souvent un paquet de conclusions dont ses consommateurs ne lisent qu'une partie. En suivant les projections dans tous les référents, on trouve que 5 729 théorèmes du projet (6,43 % des candidats) livrent au moins une conclusion que personne ne lit. Ces théorèmes totalisent 19 107 composantes, dont 8 525 inertes ; c'est une proportion propre à ces seuls théorèmes, non un taux global. Le paquet de Behrend du § 7 (« Préserver les gains ») en est un exemple : la propriété utile passe par l'hôte.
- **Une géométrie vide.** Les objets relevés par Nielsen (un prédicat `anyGeometry` toujours vrai, un modèle géométrique dégénéré, des identifications par réflexivité) sont dans la fermeture. Selon un critère syntaxique, ils n'en sortent que derrière des énoncés d'existence, dont les consommateurs ne connaissent que les propriétés énoncées, et ces propriétés disent seulement que le témoin recopie d'autres données. La « hauteur géométrique » n'est qu'un nom pour une expression explicite. Les inégalités centrales n'en dépendent pas, ce que confirme la contre-expertise de Zeng [Ze].
- **Une preuve compressée.** L. Sernau a publié une réécriture de la preuve [Se], vérifiée par Sutherland et par Rubinstein [Su2, R3]. Son édition lisible compte environ 300 000 lignes de source et 216 559 déclarations dans la fermeture de `riemannHypothesis`, contre 1 468 390. Aucune déclaration du projet d'origine n'y survit sous son nom. Les noms des objets précédents n'y sont pas retrouvés, ni ceux de `LPprime`, du Théorème B des arcs et des modules de Wach ; la route courte peut remplacer ou internaliser les propriétés correspondantes. Pour le Théorème B des arcs et les modules de Wach, le remplacement est maintenant identifié par rôle : un repère de Kisin, et une borne de cup-produit sous la même condition de rareté (§ 7). Siegel–Weil, Selmer et les représentations galoisiennes y restent, ainsi que la construction de Behrend de Mathlib, qui sélectionne les places éparses. La même analyse n'y trouve que 165 composantes inertes, contre 8 525.
- **Une divergence de construction.** Les deux preuves ne tordent pas la chaîne par les mêmes caractères (atelier 5) ; nous n'avons pas déterminé si un changement de variables les relie. L'écart est maintenant précisé, sans être réduit. La preuve d'origine n'a qu'un caractère en jeu, $\chi_{\rm cyc}^{tr}$ : le multiplicateur $\chi_{\rm cyc}^t$ de l'autodualité conjuguée, élevé à la puissance $r$, le rang ; son invariant est nul hors des premiers du module auxiliaire, par parité aux premiers non ramifiés et par la taille en $q$ et $d$. La réécriture sépare deux à deux jusqu'à $t$ puissances du caractère cyclotomique, et en paie le prix premier par premier (carnet, E41, E46, E50).

Ces constats ne mettent pas en cause la validité. Ils disent qu'**être dans la fermeture ne signifie pas être utilisé**, et qu'une même architecture admet des réalisations plus courtes. Une réécriture globale témoigne qu'on peut se passer d'un ingrédient sous sa forme d'origine ; elle ne prouve ni que cet ingrédient était vide dans l'original, ni qu'on peut le retirer isolément. Le traitement du covolume en donne un exemple. La preuve d'origine utilise la géométrie d'Arakelov sur les variétés de Shimura (Hilbert–Samuel, Moriwaki). Sernau minore $c+2\delta$ à l'aide du déterminant d'une chaîne de relèvements et de bornes de Selmer. L'atelier 5 précise ce qui est comparable entre ces deux calculs.

![Carte comparative des deux routes. C'est un rapprochement fonctionnel, et non un graphe extrait des termes Lean ni une preuve d'équivalence entre les interfaces.](fig/comparaison_routes.svg){width=80%}

## Ce qui est démontré, exactement

GRH pour **toutes les fonctions L de Dirichlet**, donc RH, et RH pour les fonctions zêta de Dedekind des **corps abéliens**. **Pas** GRH pour les corps non abéliens, les fonctions L d'Artin ou automorphes générales. Voir l'annexe C.

## Une sixième question : pourquoi était-il difficile d'imaginer cette preuve ? ⟦I⟧

Le parcours que nous venons de faire est un enchaînement de changements de représentation. Il ne consiste pas à raffiner directement la théorie analytique des nombres premiers. Il commence par remplacer l'emplacement de zéros complexes par une inégalité réelle sur une somme lissée ; il transforme ensuite cette inégalité en un problème de profil de divisibilité, puis ce profil en une question de dérivées, de groupes formels et de composition de noyaux ; enfin il traduit ces gains en pentes et optimise un budget d'erreur.

Une difficulté conceptuelle est qu'aucun de ces changements n'a de sens isolément. Les séries thêta et la multiplication complexe fournissent de la divisibilité, mais celle-ci serait stérile sans un calcul archimédien. L'inégalité de Bost serait une inégalité de géométrie des nombres parmi d'autres sans un profil local accordé à Riesz. Et même une chaîne qui accumule de grands gains ne sert à rien si ses pertes grandissent aussi vite, ou si l'application finale est dégénérée. Le problème n'est pas de choisir un « bon théorème », mais de construire une famille d'objets qui satisfait plusieurs cahiers des charges presque contradictoires.

On peut donc distinguer trois niveaux de compréhension. Le premier est celui des modèles : l'entier, la factorielle, la courbe elliptique, la matrice. Le deuxième est celui des interfaces : les gains, les projections, la division, le plafond de pente, les paramètres. Le troisième est celui de la réalisation simultanée de toutes ces interfaces dans des objets réels. Ce texte a développé les deux premiers et préserve les informations disponibles sur le troisième. Ce dernier niveau ne saurait être remplacé par un récit séduisant.

L'expérience d'une preuve assistée par IA est également intéressante sous cet angle : une piste mathématique peut nécessiter de traverser des bibliothèques de théories que peu de chercheurs maîtrisent simultanément. Mais attribuer telle invention au mathématicien ou à l'agent exigerait des traces historiques que l'artefact ne fournit pas. L'annexe A s'en tient donc à ce que dit la note de l'auteur.

**Le programme de travail restant** est celui de la section « Ce qu'on ne comprend pas encore » : réaliser les poids alignés, lire les preuves du transport de la formule de Chowla–Selberg jusqu'à la division, et expliquer pourquoi le budget linéaire des pertes est réalisable, en particulier pourquoi Ш borne la masse des places tordues. Il est poursuivi dans [PMC].

Les trois niveaux distingués plus haut ne disent pas encore pourquoi cette construction-là était nécessaire, ni dans quelle mesure une autre aurait pu la remplacer. C'est cette forme de compréhension qui reste largement à conquérir.

Nous étions partis à la recherche d'une factorielle qui n'existait pas encore. Nous avons rencontré à sa place une architecture entière d'objets arithmétiques. Reste à savoir quelle part de cette architecture était indispensable, et quelle part attend encore sa simplification : c'est une question de recherche, que ce texte pose sans y répondre.

---

## Annexe A. Genèse : ce que disent les sources

Cette annexe se limite à ce qu'affirme la note de l'auteur [A] ; elle ne cherche pas à attribuer les idées. Selon la note, l'idée centrale combine une analogie due à l'auteur (Stepanov, un modèle réduit d'analyse de Fourier, Bost) et une suggestion de Claude : « The simple, new, Fourier-analytic ideas in the toy setting led us to examine chaining theta lifts », et la longueur de chaîne $\sqrt X$ est « Claude's suggested length of chain of theta lifts ». Elle dit aussi que « Claude far outpaced me near the finish line », et elle cite des apports extérieurs. L'artefact, lui, ne documente pas qui a inventé quoi : il n'a ni commentaire ni historique de versions, et rien n'y permet d'établir qui a écrit quoi. Pour la chronologie et le détail du partage des rôles, nous renvoyons à [A].

---

## Annexe B. Glossaire

*Définitions minimales, au sens où elles servent dans ce texte. Les notions que la partie I explique par l'exemple n'y figurent plus : Legendre et Tchebychev (§ 2), Stepanov (§ 4.1), la formule explicite et Landau (§ 1), la fonction de von Mangoldt (prémisses).*

::: {.glossaire}
```{=latex}
\setlength{\tabcolsep}{9pt}\renewcommand{\arraystretch}{1.25}
```

| Terme | Définition |
|---|---|
| **Grand crible** | Inégalités de moyenne quadratique sur une famille de caractères ; elles montrent que presque tous les caractères d'une grande famille ont des sommes petites |
| **Corps CM** | Extension quadratique totalement imaginaire d'un corps totalement réel (ex. ℚ(√−d)) |
| **Forme hermitienne, groupe unitaire** | Forme sesquilinéaire hermitienne sur $E^n$ ($E$ CM) ; le groupe unitaire est le groupe de ses isométries. **Définie** : positive à toutes les places infinies |
| **Masse de Siegel** | $\displaystyle\sum_{[L]}\frac{1}{\lvert\mathrm{Aut}(L)\rvert}$ sur les classes de réseaux d'un genre ; la formule de Siegel la calcule exactement |
| **Série thêta, Siegel–Weil** | La série thêta d'un réseau est la série génératrice de ses nombres de représentations ; Siegel–Weil : moyenne sur le genre = série d'Eisenstein |
| **Correspondance (relèvement) thêta** | Procédé qui transporte des formes automorphes d'un groupe unitaire à un autre via la représentation de Weil ; **domaine stable** : quand le second groupe est assez grand |
| **Réseau hermitien** | $\mathcal O_K$-module projectif de type fini muni de normes hermitiennes aux places infinies (« fibré vectoriel » sur $\operatorname{Spec}\mathcal O_K$) |
| **Degré arakelovien** | $\widehat{\deg}(L)=-\log\operatorname{covol}(L)$, normalisé ; se décompose en contributions locales finies ($\times\log p$) et archimédiennes |
| **Pente, Harder–Narasimhan** | $\widehat\mu=\widehat{\deg}/\mathrm{rang}$ ; $\widehat\mu_{\max}$ est la plus grande pente d'un sous-réseau (premier cran de la filtration de Harder–Narasimhan) |
| **Inégalité de pentes (Bost)** | Pour $\varphi:E\to F$ injectif, $\widehat\mu(E)\le\widehat\mu_{\max}(F)+h(\varphi)$, où $h(\varphi)$ est la hauteur de $\varphi$ ; généralise Minkowski |
| **Représentation galoisienne attachée** | $r:\mathrm{Gal}(\overline E/E)\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)$ dont les valeurs propres de Frobenius en $p$ non ramifié égalent les paramètres de Satake de la forme automorphe en $p$ |
| **Langlands local** | Bijection entre représentations irréductibles de $\mathrm{GL}_n(K)$ ($K$ local) et représentations de Weil–Deligne de dimension $n$, préservant certains invariants ; le côté galoisien est formé des représentations de **Weil–Deligne** (représentations du groupe de Weil munies d'une monodromie) |
| **Profondeur zéro, modéré** | Représentation de $\mathrm{GL}_n(K)$ ayant des vecteurs fixes sous le premier sous-groupe de congruence ; côté galoisien : inertie sauvage triviale |
| **Théorie de Green** | Description des caractères irréductibles de $\mathrm{GL}_n(\mathbb F_q)$ ; les « caractères réguliers » $\theta$ de $\mathbb F_{q^n}^\times$ paramètrent les cuspidales |
| **Formule de Lefschetz holomorphe** | Trace d'une correspondance sur la cohomologie cohérente (de Hodge) = somme sur les points fixes de termes locaux |
| **Géométrie d'Arakelov** | Géométrie des variétés sur Spec ℤ complétée par des métriques aux places infinies ; degrés, hauteurs, volumes arithmétiques |
| **Groupe formel, hauteur** | Loi de groupe donnée par une série formelle $F(X,Y)$ ; sur $\mathbb Z_p$, celui d'une courbe elliptique **supersingulière** est de hauteur 2, avec un logarithme du type $\sum_e X^{p^{2e}}/p^e$ |
| **Ordinaire, supersingulier** | Une courbe elliptique à bonne réduction en $p$ est ordinaire si son groupe formel y est de hauteur 1, supersingulière s'il est de hauteur 2 ; pour une courbe CM, supersingulière exactement aux premiers inertes (§ 3) |
| **Point CM** | Point d'une variété de Shimura correspondant à une variété abélienne à multiplication complexe ; la réduction en un premier inerte est supersingulière |
| **Lemme de Dwork** | Critère d'intégralité $p$-adique, pour $p$ premier impair : si $P$ est une série formelle sans terme constant, à coefficients dans le corps des fractions $K_0$ de $W$, et σ le Frobenius de $K_0$ agissant sur les coefficients, $\exp(P)$ est à coefficients dans $W$ si et seulement si $P^{\sigma}(X^p)-pP\in pW[[X]]$ (de même en plusieurs variables, § 3.5) ; sert pour les exponentielles d'Artin–Hasse et pour les groupes formels |
| **Norme de Gauss** | Norme d'un polynôme $p$-adique égale au maximum des normes de ses coefficients ; elle est multiplicative, et égale à la valeur en un point résiduellement générique |
| **Période de Bessel (GGP)** | Intégrale d'une forme automorphe sur un sous-groupe, contre un caractère d'un unipotent et une forme d'un groupe plus petit ; les identités seesaw de Kudla relient celles des relèvements thêta |
| **Groupe de Tate–Shafarevich** | Noyau de la restriction $H^1(G_{E,S},\mathbb Q_\ell/\mathbb Z_\ell(-e))\to\prod_{v\mid\ell}H^1(E_v,\cdot)$ : classes globales localement triviales. Noté Ш, la lettre cyrillique « cha », initiale de Chafarevitch (notation de Cassels) |
| **Congruence d'Eisenstein** | Congruence modulo ℓ entre une forme cuspidale et une série d'Eisenstein ; elle construit, ou ici borne, des classes de Selmer (Ribet, Mazur–Wiles) |

```{=latex}
\setlength{\tabcolsep}{6pt}\renewcommand{\arraystretch}{1}
```
:::

---

## Annexe C. Conséquences mathématiques

**Ce qui est démontré, exactement.** GRH pour **toutes les fonctions L de Dirichlet**, donc RH. La fonction zêta de Dedekind d'un **corps abélien** se factorise en produit de fonctions L de Dirichlet ; **GRH vaut donc pour tous les corps de nombres abéliens**, en particulier quadratiques et cyclotomiques. Elle n'est **pas** démontrée pour les corps non abéliens, ni pour les fonctions L d'Artin ou automorphes générales. Cette frontière décide de la plupart des conséquences.

*Ces implications sont des résultats classiques de la littérature, dont les hypothèses et constantes sont à vérifier dans les sources ; elles ne sont pas toutes formalisées dans Lean.*

### C.1 Conséquences classiques de RH (pour ζ)

- **Théorème des nombres premiers optimal** (von Koch) : $\pi(x)=\operatorname{li}(x)+O(\sqrt x\log x)$. Forme explicite (Schoenfeld) : $|\pi(x)-\operatorname{li}(x)|<\dfrac{\sqrt x\,\log x}{8\pi}$ pour $x\ge 2657$.
- **Écarts entre nombres premiers** (Cramér) : $p_{n+1}-p_n=O(\sqrt{p_n}\,\log p_n)$. Il y a un premier dans tout intervalle $[x,\,x+C\sqrt x\log x]$.
- **Fonction de Mertens** : $\displaystyle M(x)=\sum_{n\le x}\mu(n)=O(x^{1/2+\varepsilon})$, ainsi que toutes les reformulations équivalentes de RH (Riesz, Nyman–Beurling, critère de Li…).
- **Hypothèse de Lindelöf** : $\zeta(\tfrac12+it)\ll_\varepsilon |t|^{\varepsilon}$. Elle découle de RH.
- **Critère de Robin** : $\sigma(n)<e^{\gamma}\,n\log\log n$ pour tout $n>5040$. C'est une conséquence classique de RH. Indépendamment, la page de Sutherland mentionne des fichiers « Robin1984 », ce qui suggère une dérivation formelle de ce critère ; ce contenu n'a pas été lu ici.

### C.2 Conséquences de GRH pour Dirichlet : nombres premiers en progressions et algorithmique

- **Premiers en progressions arithmétiques** : pour $\gcd(a,q)=1$, $\pi(x;q,a)=\dfrac{\operatorname{li}(x)}{\varphi(q)}+O\big(\sqrt x\,\log(qx)\big)$, uniformément en $q\le x$ (Davenport, ch. 20).
- **Plus petit premier dans une progression** : pour $\gcd(a,q)=1$, le plus petit premier $p\equiv a\pmod q$ est, sous GRH, de l'ordre de $(\varphi(q)\log q)^2$ : l'**exposant de Linnik** vaut 2, à des facteurs logarithmiques près. Bach et Sorenson en donnent des bornes explicites [BS] ; leur énoncé exact (constantes, forme asymptotique, conditions sur $q$) n'a pas été vérifié ici, et nous ne le transcrivons pas.
- **Plus petit non-résidu quadratique** modulo un premier **impair** $p$ : sous GRH, il est $O((\log p)^2)$ (Ankeny), et Bach donne une constante explicite, de l'ordre de $2(\log p)^2$ [Ba] (constante à vérifier dans la source). On trouve aussi des racines primitives petites (Shoup).
- **Algorithmes déterministes** :
  - **test de primalité de Miller** : sous GRH, tout entier **impair composé** $n$ admet un témoin de composition inférieur à une borne en $O((\log n)^2)$, que Bach rend explicite, de l'ordre de $2(\log n)^2$ [Ba] (constante à vérifier dans la source) ; d'où un test déterministe en temps polynomial. AKS l'était déjà inconditionnellement, avec une complexité théorique plus élevée ;
  - calcul déterministe de racines carrées modulo $p$, et d'autres algorithmes qui dépendaient de GRH.
- **Plus de zéro de Siegel** pour les fonctions L de Dirichlet, ce qui **rend effectifs** des résultats jusque-là ineffectifs :
  - le théorème de Siegel $h(-d)\gg_\varepsilon d^{1/2-\varepsilon}$, dont la constante devient calculable ;
  - la minoration de Littlewood $h(-d)\gg\sqrt d/\log\log d$ ;
  - le théorème de Siegel–Walfisz et ce qui en dépend.
- **Corps quadratiques et cyclotomiques** (cas abélien) :
  - borne de Bach : sous GRH pour le corps considéré, ici abélien, le groupe des classes est engendré par les idéaux premiers de norme $\le 12(\log|d_K|)^2$, où $d_K$ est le discriminant du corps. Cette borne sur des générateurs devient inconditionnelle ; le calcul complet du groupe des classes et la certification des unités demandent d'autres arguments ;
  - Chebotarev effectif (Lagarias–Odlyzko) **pour les extensions abéliennes de $\mathbb Q$**.

### C.3 Ce qui ne suit pas

Plusieurs conséquences célèbres de « GRH » supposent en réalité GRH pour des corps **non abéliens**, ou pour des fonctions L plus générales :

- **la conjecture d'Artin sur les racines primitives** (Hooley, 1967) : elle utilise GRH pour les corps de Kummer $\mathbb Q(\zeta_k,a^{1/k})$, qui ne sont pas abéliens. **Non couverte** ;
- la **forme améliorée sous GRH** du Chebotarev effectif (Lagarias–Odlyzko) pour les extensions non abéliennes (des versions effectives inconditionnelles existent, plus faibles), la borne de Bach pour les corps non abéliens, le caractère euclidien des anneaux d'entiers (Weinberger) dans le cas général. **Non couverts** ;
- GRH pour les formes modulaires, les courbes elliptiques (rangs, Birch et Swinnerton-Dyer…), les fonctions L automorphes de $\mathrm{GL}_n$ et d'Artin. **Non couvertes** ;
- les questions qui ne découlent pas de RH : nombres premiers jumeaux, Goldbach binaire, corrélation de paires (Montgomery), simplicité des zéros, indépendance linéaire de leurs ordonnées. **Inchangées**.

Pour chaque résultat « conditionnel à GRH » de la littérature, il faut donc vérifier **quelle** GRH est supposée.

### C.4 Au-delà de l'énoncé ⟦I⟧

- **Une méthode, plus qu'un résultat.** Rien n'oblige a priori l'argument à se limiter à Dirichlet. Une extension aux caractères de Hecke, voire à $\mathrm{GL}_2$, serait l'enjeu naturel ; rien dans l'export ne l'établit.
- **Des résultats intermédiaires utiles en eux-mêmes** : représentations galoisiennes par thêta, poids 1 et congruences ; correspondance de Langlands locale explicite en profondeur zéro ; une formule de Petersson quantitative pour les coefficients de Bessel des groupes unitaires. Ils figurent dans la preuve sous la forme dont elle a besoin, pas sous une forme générale et réutilisable.
- **Un pan de la littérature devient inconditionnel**, mais seulement la partie qui dépend de GRH pour Dirichlet ou pour les corps abéliens ; ce tri reste à faire. Dans Lean, tout théorème formulé sous l'hypothèse `RiemannHypothesis` devient inconditionnel en l'instanciant.
- **Un précédent épistémique** : un résultat central est certain avant d'être compris, ce qui pose la question de la « preuve explicative » (partie II).

## Annexe D. Index des notations

| Symbole | Sens | Où |
|------------|----------------------------------------------|------------|
| $\psi(x,\chi)$ | fonction de Tchebychev tordue par χ | prémisses |
| ψ (caractère) | caractère primitif d'ordre $o$ qui définit $G_\psi$ | § 1.3 |
| γ | constante d'Euler ; aussi l'ordonnée d'un zéro $\rho=\frac12+i\gamma$ | prologue, § 1 |
| $\chi_{0,N}$, $\mathbf 1$ | caractère principal modulo $N$ ; caractère trivial de conducteur 1 | prémisses |
| $S$, $G$, $g$ | somme de Riesz ; sommes centrées pour ζ et pour χ | § 1.2 |
| $D(N)$ | perte de la factorielle, $\log(N!)-S(N)$ | prologue |
| $p,e$ | premier inerte et exposant de la puissance $p^e$ | §§ 2–3 |
| $x$, $a$, $b$ | échelle ; ordre de dérivation $a=bx$ ; seuil des poids | §§ 3, 6 |
| $m$ | longueur de la chaîne de relèvements (au § 4.1 seulement : degré de $g$) | §§ 4, 6 |
| $k$, $n$ | rang de base des réseaux ; taille de l'hôte | § 6.2 |
| $n_T$, $n_{T2}$ | nombre de colonnes ; nombre de positions épaisses | §§ 3.4, 6.2 |
| $H$, $T$, $T_2$, $u_0$ | groupe cyclique d'ordre $n$ de l'hôte ; colonnes ; positions épaisses ; décalage | § 3.4 |
| $Z$, $b'$ | $Z=e^{x^{\varepsilon/3}}$ ; $b'=xb/Z$, poids aux sommets | § 4.3 |
| $w_j(\rho)$, $h_0$ | nœuds de la chaîne, seuils communs à la somme de premiers et au gain ; écart entre nœuds | § 4.3 |
| $N_j$, $t_r$ | rang du $j$-ième groupe, $N_j=k+j(t_r+1)$ ; entier impair fixé | § 4.3 |
| $\gamma_p$ | $p/(p^2-1)=\sum_{e\ \text{impair}}p^{-e}$ | § 3.5 |
| $g_A$, $g_B$ | gain tronqué ; variante qui garde le gain brut aux sommets pairs, payée par des opérateurs de Hecke | §§ 3.5, 4.3 |
| A1 à A7 | les sept lignes du bilan | § 6.2 |
| $g_0$, $g_1$ | les deux premiers de niveau de l'hôte | § 7 |
| $e_D$, $e_L$ | exposants de division et de perte | § 6.4 |
| $E$, $K$ | corps hôte ; corps CM quadratique | § 3.4 |
| $v$, Ω, Φ | $v=\mathrm{rd}_E/2$, moitié du discriminant racine de l'hôte ; période normalisée ; $\mathrm{Gal}(E/\mathbb Q(\sqrt{-d}))$ | §§ 3.4, 5 |
| `ASK`, `MAIN` | somme de von Mangoldt sur les premiers inertes ; son terme principal | § 6.2 ; article, T.8 |
| `Ga`, $B_0$ | saut de pente dû aux gains ; budget de pertes par relèvement | § 6.2 ; article, T.8 |

Les symboles des modèles (§§ 2 et 4.1) sont locaux ; ceux en police `machine` sont des noms de l'export.

**Lettres à plusieurs sens.** Quelques lettres changent de sens d'une section à l'autre. σ : partie réelle de $s$ au § 1 ; Frobenius de $K_0$ dans le lemme de Dwork (§ 3.5) ; $\sigma=m\sum_v\kappa_v$, part de Hecke, au § 4.3 ; exposant $\sigma_u(w)$ de l'idéal $I_u$ et petit paramètre $\sigma=x^{-C_H}$ du théorème S au § 5.4. ϖ : constante de la lemniscate (prologue, §§ 5.3 et 5.5) ; uniformisante, avec $\varpi^{p^2-1}=p$, au § 3.5. $Q$ : $N_0e^z$, hauteur du rectangle sans zéro, puis normalisation $\tfrac12n_Tmb\,\delta_2$ de l'excès, au § 3.4, où $Q_S$ est un module auxiliaire ; $\sum_uA_uA_u^*$ au § 5.4 ; $\sum_j\frac1f\sum_\rho\log(w_j(\rho)v/\pi)$ au § 6.2. $t$ : colonne $t\in T$ (§§ 3.4 et 6.2) ; $t_r$, entier impair fixé qui entre dans le rang (§ 4.3) ; borne de l'exposant $e$ dans la somme des longueurs de Ш (§ 7). $X$ : extrémité de la fenêtre $[Y,X]$ au § 3.4 ; $x^{1/2+\varepsilon}$ au § 6.4 ; $x^{C_H}$ en annexe E.2 ; variable formelle aux §§ 3 et 4.1. $H$ : groupe de l'hôte (§ 3.4) ; transformée du théorème de Landau (§ 1.4) ; majorant de $s-\mu_{\min}(C)$ au § 5.4 ; terme $H=\mathrm{mainAmount}$ de l'atelier 5. γ : constante d'Euler ; ordonnée d'un zéro. $d$ : premier de l'hôte ; degré de l'extension non ramifiée dans les hypothèses du Théorème A (§ 3.5). $j$ : numéro du relèvement ; déplacement impair le long d'une orbite au § 3.5. $G_\psi$ : combinaison du niveau au § 1.3 ; somme centrée du seul caractère ψ dans les conditions sur la paire $(q,d)$ au § 3.4. $g$ : somme centrée $g(y,\chi)$ au § 1.2 ; inverse du logarithme formel au § 3.5 ; polynôme au § 4.1 ; $\log(g_0g_1)$ au § 6.2.

## Annexe E. Deux reconstructions techniques

*Ces deux passages figuraient dans les §§ 5.5 et 6.2 jusqu'à la version 5.1. Ils sont repris en entier ; ils interrompaient le récit. Les noms de déclarations Lean y sont conservés. La reconstruction E.1 est partielle : elle couvre l'étape centrale du chemin, non l'existence des objets qu'elle suppose.*

### E.1 Des degrés CM aux bornes de réseau : l'étape des pages

Le chemin de la formule CM vers la division passe par des « bornes par pages » (article, § 5.7). Le squelette de la preuve, lu avec `trace_app.py --outline`, en isole l'étape centrale. Cette étape se reconstruit entièrement ; le chemin, lui, ne l'est qu'en partie, car l'existence des fonctionnelles numériquement bonnes qu'elle suppose n'est pas lue (fin de ce paragraphe). À l'étage $j$, notons $K$ le corps de coefficients, de degré $\delta$ ; $V$ l'espace des formes paraboliques ; $M\subset V$ un réseau ; $S_\sigma(F)$ la taille de $F$ au plongement $\sigma$, et $\mathrm{meanLogSup}(F)=\frac1\delta\sum_\sigma\log S_\sigma(F)$ ; $W\subset V$ le noyau commun des fonctionnelles « coefficient du jet en un point CM » (c'est exactement ce que disent `KillQ` et `DetectQ`) ; et $Q=M/(M\cap W)$, de rang $\rho$. Une fonctionnelle $\varphi$ est **numériquement bonne** s'il existe une droite hermitienne $N$, de degré normalisé $\le B_{\rm deg}$, telle que $\varphi(M)\subset\mathfrak b^{-1}I_N$ aux places finies, avec $\mathfrak b=\prod_\lambda\lambda^{b(\lambda)}$, et $\|\varphi(F)\|_{N,\sigma}\le e^{C_{\rm arch}}S_\sigma(F)$ aux places infinies.

La reconstruction se fait en deux temps : un lemme de séparation, qui fournit des fonctionnelles indépendantes sur un corps commun, puis une borne de quotient par un argument de déterminant sur ce corps.

> **Lemme (séparation).** Soient $W\subset V$ comme ci-dessus et $\mathcal F$ une famille de formes $K$-linéaires $V\to K_1$, à valeurs dans des extensions finies $K_1$ de $K$. Supposons que (1) toutes s'annulent sur $W$ ; (2) tout vecteur de $V\setminus W$ est détecté par au moins une d'entre elles ; (3) la famille est stable par plongement de corps au-dessus de $K$. Alors il existe une extension finie galoisienne $L/K$ et $\rho=\dim_K(V/W)$ formes de $\mathcal F$, plongées dans $L$, dont les prolongements $L$-linéaires induisent un isomorphisme $L\otimes_K(V/W)\simeq L^\rho$.

*Démonstration.* Si $\rho=0$, il n'y a rien à démontrer. Sinon, on extrait un nombre fini de formes dont le noyau commun sur $K$ est $W$, en diminuant la dimension du noyau à chaque étape grâce à (2). On prend une extension galoisienne $L$ contenant leurs corps de valeurs, et l'on ajoute toutes leurs conjuguées, ce que (3) permet. Le noyau commun de leurs prolongements dans $L\otimes V$ est stable par Galois, donc provient par descente d'un sous-espace de $V$ ; par (2), ce sous-espace est $W$. Les prolongements engendrent donc le dual de $L\otimes(V/W)$, et l'on en extrait $\rho$ indépendants. $\square$

La condition (3) n'est pas décorative. La seule forme $\varphi(x,y)=x+\sqrt2\,y$, à valeurs dans $\mathbb Q(\sqrt2)$, détecte tout vecteur non nul de $\mathbb Q^2$, mais son prolongement à $\mathbb Q(\sqrt2)^2$ a un noyau de dimension 1 : une famille qui détecte sur $K$ ne détecte pas nécessairement après extension des scalaires. Sa conjuguée $x-\sqrt2\,y$ répare le défaut.

> **Proposition (borne de quotient).** Supposons les formes du lemme numériquement bonnes, pour les mêmes $\mathfrak b$, $C_{\rm arch}$ et $B_{\rm deg}$, les degrés étant normalisés par $\delta_L=[L:\mathbb Q]$. Notons $Q_L=\mathcal O_L\otimes_{\mathcal O_K}Q$ le réseau étendu, distinct du quotient vectoriel $V/W$ et de son extension $L\otimes_K(V/W)$, et $b(\mathfrak P)=e_{\mathfrak P/\mathfrak p}\,b(\mathfrak p)$ l'exposant étendu de l'idéal des dénominateurs, pour $\mathfrak P\mid\mathfrak p$. Alors, pour toute famille $t_1,\dots,t_\rho\in M$ dont les images engendrent $V/W$, le quotient $Q_L/\sum_i\mathcal O_Lt_i$ a des longueurs locales $\ell_{\mathfrak P}\le n(\mathfrak P)+\rho\,b(\mathfrak P)$ aux places $\mathfrak P$ de $L$, avec
> $$\frac1{\delta_L}\sum_{\mathfrak P}n(\mathfrak P)\log N\mathfrak P\;\le\;\sum_{i=1}^\rho\Big(\mathrm{meanLogSup}(t_i)+C_{\rm arch}+B_{\rm deg}+\tfrac12\log\rho\Big),$$
> la somme portant sur les places finies $\mathfrak P$ de $L$.

*Démonstration.* Soient $\varphi_1,\dots,\varphi_\rho$ les formes du lemme. L'application $\Phi=(\varphi_k)$ est injective sur $L\otimes_K(V/W)$, donc sur $Q_L$, et la matrice $A=(\varphi_k(t_i))$ est inversible. Son déterminant $\Delta$ est une section non nulle de la droite $\bigotimes_kN_k$ sur $L$, de degré normalisé $\le\rho B_{\rm deg}$. Aux places finies, $\Phi(Q)\subset\bigoplus_k\mathfrak b^{-1}I_{N_k}$ : la longueur de $Q/\langle t\rangle$ en $\mathfrak P$ est au plus $\mathrm{ord}_{\mathfrak P}\Delta-\mathrm{ord}_{\mathfrak P}\big(\bigotimes I_{N_k}\big)+\rho\,b(\mathfrak P)$, et l'on note $n(\mathfrak P)$ la somme des deux premiers termes. $n(\mathfrak P)$ peut être négatif, mais $n(\mathfrak P)+\rho\,b(\mathfrak P)$, qui majore une longueur, ne l'est pas ; on ne remplace pas $n$ par sa partie positive, ce qui fausserait la formule du produit. La formule du produit sur $L$ donne $\frac1{\delta_L}\sum_{\mathfrak P}n(\mathfrak P)\log N\mathfrak P=\widehat{\deg}_n\big(\bigotimes N_k\big)+\frac1{\delta_L}\sum_\sigma\log\|\Delta\|_\sigma$. Le premier terme est $\le\rho B_{\rm deg}$. Pour le second, l'inégalité de Hadamard majore $\|\Delta\|_\sigma$ par le produit des normes des colonnes de $A$, chacune au plus $\sqrt\rho\,e^{C_{\rm arch}}S_\sigma(t_i)$. $\square$

*Pourquoi changer de corps ne coûte rien.* Une extension d'anneaux de valuation discrète de ramification $e_{\mathfrak P/\mathfrak p}$ multiplie la longueur d'un module fini par $e_{\mathfrak P/\mathfrak p}$ : la longueur de $Q_L/\sum_i\mathcal O_Lt_i$ en $\mathfrak P$ est $e_{\mathfrak P/\mathfrak p}$ fois celle de $Q/\langle t_i\rangle$ en $\mathfrak p$, comme $b(\mathfrak P)=e_{\mathfrak P/\mathfrak p}b(\mathfrak p)$. Comme $\log N\mathfrak P=f_{\mathfrak P/\mathfrak p}\log N\mathfrak p$ et $\sum_{\mathfrak P\mid\mathfrak p}e_{\mathfrak P/\mathfrak p}f_{\mathfrak P/\mathfrak p}=[L:K]$, la somme pondérée et normalisée $\frac1{[L:\mathbb Q]}\sum_{\mathfrak P}\ell_{\mathfrak P}\log N\mathfrak P$ est égale à la somme correspondante sur $K$. La borne obtenue sur $L$ est donc une borne sur $K$.

**Ce que fait l'export.** C'est le même argument : un déterminant à la Siegel, où les fonctionnelles sont des dérivées en des points CM, à valeurs dans des corps de nombres variables. Le lemme de séparation y est démontré par clôture normale et descente galoisienne, la condition (3) par composition avec les plongements, et les constantes coïncident avec celles de la proposition, jusqu'à la perte de Hadamard $\frac12\log\rho$ par vecteur (noms et constantes : article, annexe technique, T.4 ; le § 7.4 de l'article raconte l'erreur de changement de corps que le contre-exemple ci-dessus a révélée). Le lemme et la proposition restent des reconstructions indépendantes : les preuves Lean ne sont pas lues ligne à ligne. Ce qui reste est l'**existence** de fonctionnelles CM numériquement bonnes, avec $B_{\rm deg}$ relié à $\frac12\log\Omega$ par le théorème CM. Chez Adriazola, cette existence est répartie entre la borne de hauteur des applications de périodes et la comparaison de la cible, toutes deux admises [Ad, hypothèses 13.1 et 15.1].

### E.2 Pourquoi la ligne A3 porte sur une moyenne

Fixons un translaté $u_0$. Sur son ensemble fini non vide de mots $\mathcal W$, posons $\langle y\rangle_d=\sum_u d_u y_u/\sum_u d_u$, où $d_u=\operatorname{rang}(N_u)>0$, et $s=\langle\mu(N)-h\rangle_d$. Le théorème des cadres fait intervenir l'écart $u_F=\max_u(\mu_{\max}(N_u)-h_u)-s$. Comment borner cet écart si la perte de A2 prend une valeur différente $\ell_u$ (`Lo5`) pour chaque mot ?

Comparons deux mots $u,u'$. Les deux bornes de pente de A2 et A2⁺ font intervenir le même terme $\Gamma+\mathcal L$, qui disparaît par soustraction. Il reste à majorer la différence entre $-E_u-h_u$ et $-E_{u'}-h_{u'}$. A5 et A5⁻ contrôlent la variation de $E$, `HComp` celle de $h+A\log T$, et A6′ celle de $\log T$. En ajoutant les bornes de A7 et A7⁺ sur les pentes de $M$, on obtient, avec une constante $K_3$ commune aux mots,
$$\mu_{\max}(N_u)-h_u\le \mu(N_{u'})-h_{u'}+K_3+\ell_{u'}.$$
À $u$ fixé, prenons la moyenne en $u'$. La perte devient $\langle\ell\rangle_d$. Prenons ensuite le maximum en $u$. On obtient $u_F\le U=K_3+\langle\ell\rangle_d$, comme dans `u_function_le_mean`. Le rôle de `HComp` se voit déjà avec deux mots. Dans les données abstraites de ce lemme, augmenter la hauteur du seul mot $u'$ de $t>0$ abaisse $s$ de $t d_{u'}/\sum d_u$ alors que $\mu_{\max}(N_u)-h_u$ reste fixe pour l'autre mot. Sans contrôle de cette variation, l'écart peut croître indéfiniment.

Posons $X=x^{C_H}$. `HHBound` fournit $Z>0$ tel que $s-\mu_{\min}(R^\vee)\le Z\le Xb$. Dans `SlopeIneq`, le terme $u_F\log(1+Z/u_F)$ est alors au plus $(U+b)\log(1+X)$ (`phi_bound`, y compris pour $u_F=0$). Les majorants $\bar\delta<1,\bar\eta,\bar e$ des paramètres du cadre donnent
$$s-\mu_R\le e_3(U),\qquad
e_3(U)=\log|\mathcal W|+
\frac{4\log(1+X)(U+b)+(\bar\eta+4\sqrt{\bar e})Xb}{1-\bar\delta}.$$
Sous $\bar\delta\le 1/2$ et $(\bar\eta+4\sqrt{\bar e})X\le6$, cette erreur est au plus $\log|\mathcal W|+8\log(1+X)(U+b)+12b$ [Ne0, exercice 59.1.5].

Dans `Ga_bound5` (carnet, E19), `s_lower5` fournit l'autre côté de l'encadrement, $\Gamma+\mu_R-K_5-\langle\ell\rangle_d\le s$. La même pente $\mu_R$ apparaît aux deux extrémités et s'élimine. L'identité `key_identity5` donne $K_5=\mathrm{Main}+K_0$, où $K_0$ réunit les erreurs de A4 à A7. Enfin `each_unit_bound_statement` utilise `LossBounds` pour majorer $\langle\ell\rangle_d$ par `MLo5`. Cette perte entre deux fois dans `ErrX5at`, comme terme additif et à travers $U$ dans $e_3(U)$. Ce calcul reconstitue le passage des hypothèses de pente au bilan. La construction des cadres qui réalisent ces hypothèses est une étape antérieure.

**Recoupement.** Adriazola obtient la ligne A3 par le même comptage des directions manquées, intégré sur les seuils de pente [Ad, théorème 13.4], avec
$$e_3=\frac{(\eta+4\sqrt e)\,H+4\min\{U,H\}}{1-\delta},$$
puis $e_3\le8U+12b$ sous les mêmes conditions numériques. La structure est celle de la formule ci-dessus. Deux différences sont à noter : le terme $U\log(1+Z/U)$ de l'export devient $\min\{U,H\}$ chez lui, et le terme $\log|\mathcal W|$ est absent de son énoncé. Son budget final est $D_{u_0}\le e_1+9\bar e_2+8V_M+O_\varepsilon(x^\varepsilon\mathcal B)$ [Ad, (18.1)], où $\bar e_2$ est la perte moyenne de la source, $V_M$ la dispersion des réseaux de base et $\mathcal B=N_Ta(1+m^2/k)+2nm^2bx^\varepsilon$, soit les deux premiers termes du crochet d'erreur $\mathcal E$ du § 6.2. La perte de la source y entre neuf fois, une fois directement et huit fois à travers $U$ : c'est le double emploi que l'on vient de lire sur l'export.

## Annexe F. État de la compréhension, composante par composante

*Ce tableau figurait dans le bilan jusqu'à la version 5.1. Le tableau « Où en est-on, étage par étage » de la partie II en est la version resserrée ; celui-ci garde le détail.*

| Composante | État |
|---|---|
| Réduction aux sommes de Riesz, positivité, Landau classique | reconstruits |
| Critère de Landau en fenêtres | déduction reconstruite sous les hypothèses de croissance, de prolongement et de résidus de `PoleData` (§ 1.5) |
| Des familles sur fenêtres à la non-annulation de tous les caractères | déduction conditionnelle des hôtes et de la chaîne jusqu'aux primitifs (§ 6.4), puis changement de module sous sa garde en $s=1$ (§ 1.1) |
| Modèles (Tchebychev, Stepanov, groupes formels, lemniscate) | reconstruits |
| Théorème A | hypothèses et stratégie identifiées |
| Accumulation des gains le long de la chaîne | comprise algébriquement |
| Fabrication des gains (`LinkG`) | chaîne lue : admissibilité (Théorème A) et rang $p$-adique (`LPprime`) ; assemblage de `LPprime` reconstruit, rang par arête (modules de Weyl) non lu |
| Réduction de RH à une borne sur l'excès à un décalage (cas de ζ) | démontrée en entier par [Ad, partie I] : places épaisses et minces, maillage de pas $x^{3/4}$ (§§ 3.4 et 6.4) |
| Gain tronqué, alignement des seuils, composition le long de la chaîne | démontrés par [Ad] sous des hypothèses appariées depuis à l'export, sauf les extrémités de la chaîne (§§ 3.5 et 4.3 ; carnet, E23 à E25 et E33) ; dans [PMC] (B.9 à B.11 ; carnet, E116 à E126), le transport de Hecke et le passage des jets aux réseaux sont redémontrés pour l'essentiel, ainsi que le terme de flot des colonnes hautes dans le cas utilisé |
| Compensation du terme principal | reconstruite (identité) |
| Normalisations CM | lues |
| Transport des degrés vers la division | reconstruction partielle : étape des pages reconstruite, sur le corps commun que fournit la descente galoisienne de l'export (§ 5.5, `kerCore_holds`) ; existence des fonctionnelles CM non lue |
| Raccord des trois propriétés de l'inégalité de pentes | réglé par construction |
| Passage de `gapA` à $G_\psi$ | reconstruit |
| Contrôle des places tordues par Ш | défaut = module de congruences (reconstruit) ; borne locale lue ; preuve (Hodge $p$-adique) non lue |
| Bilan de comptabilité de la route d'origine | onze prédicats appariés à Nelson et rattachés à leurs interfaces (E17) ; dérivation reconstruite et lue dans Lean au niveau des énoncés intermédiaires, coefficients exacts compris (§ 6.2, E19) |
| Optimisation du budget | reconstruite au niveau du modèle et des bornes lues |
| Somme de premiers contre gain sur les orbites servies | reconstruction locale : lemme du coude démontré ; l'inégalité par orbite en découle sous une condition sur les données et deux faits de l'archive (§ 4.3, [N1]) ; ligne (A1) entière déduite d'énoncés certifiés dans [PMC] (B.4 à B.6 ; carnet, E114, E120, E121), modulo une borne de moyenne et des inégalités numériques |
| Pente de la cible | inégalité des diviseurs démontrée à partir de faits de base certifiés, sans point admis (§ 5.4, [PMC] B.15) ; ses entrées pour la chaîne transcrites, non démontrées (covolumes des modules, indices aux places tordues) |
| Borne d'indice | démontrée par une marche sur les orbites, à partir d'un énoncé certifié ; c'est la marche de l'export ([PMC], B.1 ; carnet, E113, E118) |
| Premier auxiliaire et pente du réseau de base | déduits d'énoncés certifiés : premier dans un intervalle court, démontré dans l'export ; minoration de la pente, et majoration de la pente maximale par un repère court du dual ([PMC], B.13 ; carnet, E107 à E110) |
| Correspondance entre le bilan en pentes et les théorèmes A, B, C | table ligne par ligne, au niveau des rôles ; côté réécriture vérifié sur son export ([Co]) |
| Fabrication globale des objets (`HypsAlt`) | branchement lu (6 données, 40 certificats) ; organisation de la réalisation lue sur les énoncés (§ 7 : un faisceau par point, construction par couches) ; preuves non lues |
| Théorème B des arcs (premiers inertes, `LinkN`) | énoncé et mécanisme lus (majoration quadratique du coût des suites épaisses) ; relèvements d'arcs (modules de Wach) non lus ; pendant dans la réécriture lu au niveau des énoncés (§ 7 (a)) |
| Parties inertes ou vides (Behrend, `anyGeometry`, modèle dégénéré) | établies sur l'export (suivi des projections, frontière en données) ; absentes de la preuve compressée |

Le fil conditionnel va désormais du choix des hôtes à la non-annulation. Pour en faire une démonstration autonome sur le papier, il reste notamment à construire les familles qui réalisent ensemble les hypothèses de pentes et de caractères.

**Détail de la confrontation aux hypothèses d'Adriazola.** Neuf sont appariées. Huit d'abord : l'intégralité du noyau (8.3), le passage des jets aux réseaux (10.1, identifiée à la condition `adm7` de l'export, lue en entier : [PMC], B.11), le transport de Hecke (10.3), la non-dégénérescence de Hecke (12.3), la factorisation par les périodes de Bessel (14.2), les bornes de Gram (14.5), la formule de masse (15.3) et la borne du défaut aux deux premiers de niveau (17.3). Quatre le sont au niveau de la structure seulement, avec un producteur identifié ou localisé, ce qui ne certifie pas leur énoncé exact : 11.3, dont trois des conditions correspondantes sont lues, et redémontrées pour l'essentiel, dans [PMC] (B.10, B.11), 13.1, et le cadre des réseaux de Hecke avec l'entrée du discriminant dans la pente de la cible (17.16, 17.18). Deux le sont en partie : les extrémités de la chaîne (10.6), dont les deux inclusions sont deux clauses d'un énoncé de comparaison de l'export, lu ([PMC], B.8), et l'entrée de Ш dans le budget (17.9). Deux ne le sont que par leur conséquence : les normes des noyaux (15.1) et le réseau de base (15.5), dont la pente est déduite d'énoncés certifiés ([PMC], B.13). Deux, dont les candidates n'étaient pas comparées, le sont désormais ([PMC], § 5 et § 6 ; carnet, E111 et E112) : 17.2 est appariée, ce qui fait la neuvième ; 17.5 l'est pour les clauses communes aux deux arguments, et trois clauses propres à son analyse des chaînes de caractères n'ont pas de correspondant trouvé. Restent quatre énoncés de budget et d'existence (6.1, 12.6, 13.5, 18.3). Pour chacune des dix-huit hypothèses comparées, un énoncé ou une construction correspondante est donc identifié dans l'export, de façon partielle ou structurelle pour neuf d'entre elles (les huit qui précèdent et 17.5). Onze de ses théorèmes y ont un analogue démontré (3.1, 9.1, 10.4, 10.5, 12.4, 13.4, 15.4, 15.6, 16.5, 17.10, 17.17). En deux endroits, il affirme plus que ce que Lean démontre (le reste de 13.4, la borne d'indice de 12.4) : l'appariement ne certifie pas ces raffinements.

## Références

**La preuve et sa vérification**

- [A] L. Alpöge, note d'annonce, 20/11/2026 : <https://alpo.ge/remark.pdf>
- [Su] A. Sutherland, page de vérification et export de la preuve (`solution.ndjson.zst`, `challenge.ndjson.zst`) : <https://math.mit.edu/~drew/grh/>
- [R] M. Rubinstein, page de vérification : <https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/>

**Autres synthèses et lectures publiées** (toutes rédigées avec des outils d'IA, à des degrés divers)

- [Ne] P. D. Nelson (dir.), *GRH via exercises*, fiches rédigées et relues par des agents d'IA, 26/11/2026, suit la réécriture [Se] : <https://ultronozm.github.io/grh-workbook/>
- [Ne0] P. D. Nelson (dir.), *GRH via exercises*, instantané « original-route » du 25/11/2026, qui suit le code publié en premier (celui de cette synthèse) ; il signale lui-même pouvoir mal énoncer hypothèses ou attributions : <https://ultronozm.github.io/grh-workbook/original-route/>
- [Se] L. Sernau (avec Anthropic et Claude), *A short Lean 4 proof of the Generalized Riemann Hypothesis*, commit `72fead1`, 25/11/2026 : <https://github.com/lsernau/grh-lean>
- [Su2] A. Sutherland, vérification de la preuve courte et exports : <https://math.mit.edu/~drew/shortgrh/>
- [R3] M. Rubinstein, contrôle de l'édition compacte : <https://mrubinst.github.io/grh-lean-compact-check/>
- [Bk] W. D. Banks, *The Alpöge–Claude proof of the Riemann hypothesis*, 39 p., 5/12/2026, arXiv:2612.09198 : <https://arxiv.org/abs/2612.09198>. Exposition de la réécriture de Sernau, d'après le dépôt communautaire.
- [Mj] Dépôt `mjtb49/GRH`, *The Alpöge–Claude argument for Dirichlet GRH. From theta derivatives to a zero-free half-plane*, 436 p., commit `7fcfd68898`, consulté le 19/12/2026 : <https://github.com/mjtb49/GRH>. Exposition de la réécriture de Sernau, rédigée avec un agent d'IA et non relue d'après son avertissement ; utilisée ici comme guide de lecture de l'export, non comme source.
- [Ze] Z. Zeng, *The Invalidity of "The Invalidity of Alpöge's Proof of the Riemann Hypothesis"*, 23–24/11/2026 : <https://github.com/ArtificialZeng/Riemann-hypothesis-Auditing>
- [R2] M. Rubinstein (avec Claude, Codex et Gemini), *The Alpöge–Claude proof of the Riemann hypothesis explained for the Riemann zeta function*, document de travail, 21–22/11/2026 : <https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/zeta-paper.pdf>. L'exposition la plus détaillée, restreinte à ζ, dans le style de la théorie analytique classique.
- [Ad] J. Adriazola, *On Alpöge's Proof of the Riemann Hypothesis*, 73 p., 27/11/2026 : <https://github.com/jimjamzola/RH-Alpoge-Reconstruction>. Restreint à ζ. La partie I (réduction de RH à une borne arithmétique) est démontrée ; la partie II est un théorème conditionnel, sous vingt-deux hypothèses (« landmines ») traduites de la preuve formelle ou d'un manuscrit antérieur de l'auteur, qu'il dit ne pas avoir appariées aux déclarations Lean (dix-huit le sont à ce jour, à des degrés divers : annexe F), et elle cite des notes de travail non relues.
- [Ad1] J. Adriazola, *The Alpöge Proof of the Riemann Hypothesis*, manuscrit long, dossier `manuscript/` du même dépôt, état du 20/12/2026. C'est le manuscrit antérieur que [Ad] cite ; il n'est public que depuis cette date.
- [VL] V. Liu, *The Rhythm of Primes*, version 1.0.0, 497 p., 27/11/2026 : exposition de [Se] énoncé par énoncé, avec table d'ancres vers les déclarations Lean : <https://github.com/AlienMuse/the-rhythm-of-primes>
- [BL] B. Liu, *On a complete written proof of the Riemann Hypothesis*, 604 p., 26/11/2026 : suit l'arrangement de [Se] pour ζ et se veut indépendant de la formalisation ; non arbitré, lu par extraits seulement.
- [R4] M. Rubinstein, esquisse de la preuve raccourcie, version 1.5.6, 29/11/2026.
- [S] S. Slijepčević, *Outline of Alpöge's proof of the generalised Riemann hypothesis*, hexagon:2611.00812 : <https://cantabpi.com/grh.pdf>
- [Z] R. Zhang, *A preliminary note on Alpöge's proposed proof of the generalized Riemann hypothesis*, hexagon:2611.00809 : <https://www.ihes.fr/~rzhang/files/GRH%20note.pdf>
- [H] twinheterodox, *Three simplifications in the Alpöge–Claude argument for Dirichlet GRH*, hexagon:2611.00828 : <https://hexagonmath.org/2611.00828v1>
- [G] `RH-Alpoge-Reconstruction` (dépôt de [Ad] ; lecture textuelle du source) : <https://github.com/jimjamzola/RH-Alpoge-Reconstruction>
- M. Lerma, *A Schematic RH Proof for Dummies* (vulgarisation) : <https://mlerma54.github.io/papers/ai_assisted/RH_Proof_for_Dummies.pdf>

**Documents compagnons** (même dépôt)

- [PMC] [*Preuve modulo des énoncés certifiés*](preuve-modulo-certifies.html), version 0.46.
- [N1] [*La somme de premiers contre le gain, sur les orbites servies*](note-A1-orbites-servies.html), version 0.5 ([version anglaise](note-A1-served-orbits.html)).
- [Co] *Le bilan en pentes et les théorèmes A, B, C*, table de correspondance entre les deux preuves, `correspondance-deux-preuves.md`, version 0.6.
- Recension des travaux parus : `biblio-grh.md`, § 10.

**Références classiques**

- H. Davenport, *Multiplicative Number Theory*, 3ᵉ éd., Springer, 2000.
- J.-B. Bost, « Périodes et isogénies des variétés abéliennes sur les corps de nombres », Séminaire Bourbaki, exposé 795, 1995 (inégalités de pentes).
- S. A. Stepanov, « On the number of points of a hyperelliptic curve over a finite prime field », *Izv. Akad. Nauk SSSR* 33, 1969 ; E. Bombieri, « Counting points on curves over finite fields (d'après S. A. Stepanov) », Séminaire Bourbaki, exposé 430, 1973.
- [BS] E. Bach, J. Sorenson, *Explicit bounds for primes in residue classes*, Mathematics of Computation 65 (1996), 1717–1735.
- [Ba] E. Bach, *Explicit bounds for primality testing and related problems*, Mathematics of Computation 55 (1990), 355–380.
- [Ho] T. Honda, *Formal groups and zeta-functions*, Osaka Journal of Mathematics 5 (1968), 199–213.
- [Haz] M. Hazewinkel, *Formal Groups and Applications*, Academic Press, 1978.
- [CS] S. Chowla, A. Selberg, *On Epstein's zeta-function*, Journal für die reine und angewandte Mathematik 227 (1967), 86–110.
- [Wa] N. Wach, *Représentations p-adiques potentiellement cristallines*, Bulletin de la Société mathématique de France 124 (1996), 375–400 ; voir aussi L. Berger, *Limites de représentations cristallines*, Compositio Mathematica 140 (2004), 1473–1498.
- [BS] B. Bhatt, P. Scholze, *Prismatic $F$-crystals and crystalline Galois representations*, Cambridge Journal of Mathematics 11 (2023), 507–562.

## Historique des versions

- **5.26** (22/12/2026, révision de travail) : mise à niveau du bilan d'après [PMC] 0.45 (carnet, E107 à E126). *Corrections* : le manuscrit long d'Adriazola est public ([Ad1], référence ajoutée) ; l'hypothèse 10.1 passe parmi les appariées, et les décomptes de la partie II et de l'annexe F sont refaits (neuf appariées, quatre au niveau de la structure, trois en partie, deux par leur conséquence) ; l'inégalité des diviseurs n'a plus de point admis (§ 5.4, annexe F). *Ajouts* : au § 4.3, au tableau par étage, à « Ce qu'on ne comprend pas encore » et à l'annexe F, ce que [PMC] déduit désormais d'énoncés certifiés (ligne (A1), borne d'indice, terme de flot dans le cas utilisé, transport de Hecke, passage des jets aux réseaux, premier auxiliaire et réseau de base), et ce qui y reste admis.
- **5.25** (22/12/2026, révision de travail) : *correction* au paragraphe « Où en est cet objectif » : le théorème de flot, dans le cas utilisé, et les hypothèses de rareté ne sont plus admis dans [PMC], dont les vingt-sept points ouverts sont rédigés (carnet, E118 à E126) ; la liste de ce qui reste admis est mise à jour. La citation de [PMC] est à la version 0.45.
- **5.24** (22/12/2026, révision de travail) : *correction* à l'annexe F, détail de la confrontation aux hypothèses d'Adriazola : 17.2 est appariée et 17.5 l'est pour ses clauses communes, d'après la lecture de son manuscrit long (carnet, E111 et E112). La citation de [PMC] passe à la version 0.42.
- **5.23** (21/12/2026, révision de travail) : lecture des dernières pièces de la relation de norme et vérification des points en suspens (carnet, E85 à E87). *Ajout* au § 4.5 : bilan de la chaîne, et les quatre faits par lesquels la multiplication complexe y entre. Aucune correction de fond.
- **5.22** (21/12/2026, révision de travail) : lecture de la donnée complexe de la relation de norme (carnet, E84). *Précision* au § 4.5 : l'identification de la fonction sigma corrigée est lue sur sa définition, la marque d'interprétation est retirée ; *ajout* d'une phrase sur l'origine de la relation de quasi-période. Aucune correction de fond.
- **5.21** (19/12/2026, révision de travail) : lecture de l'étape de la quasi-période et de l'intégralité de l'endomorphisme dans la preuve d'origine (carnet, E83). *Correction* au § 4.5 : la phrase de la 5.20 disant que l'étape de la quasi-période n'était pas lue est remplacée par son contenu. *Ajout* : origine de l'intégralité de l'endomorphisme.
- **5.20** (19/12/2026, révision de travail) : lecture du critère de Dwork, du lemme de fermeture et de la chaîne de la relation de norme dans la preuve d'origine (carnet, E79 à E82). *Précision* au § 4.5 : la relation de norme est la formule d'isogénie de la fonction sigma en coordonnée formelle ; d'où vient son intégralité. Aucune correction de fond.
- **5.19** (19/12/2026, révision de travail) : huit preuves courtes lues en entier sur les deux exports (carnet, E76 à E78). *Précision* au § 4.5 : pourquoi le multiplicateur de la relation de norme est une norme (critère de Dwork, semi-linéaire). Aucune correction de fond.
- **5.18** (19/12/2026, révision de travail) : trois preuves de la preuve d'origine lues en entier, et non plus par leur squelette (carnet, E76). *Précision* au § 1.5 : nature des $R$ points (valeurs propres d'un relèvement matriciel, obtenus par compacité) et forme de l'argument de tiroirs. Aucune correction de fond.
- **5.17** (19/12/2026, révision de travail) : six lectures complémentaires (carnet, E75). *Ajouts* au § 7 : où sert le système d'Euler de Kato ; l'égalité entre longueur de Selmer et valuation dans la preuve d'origine, et le passage du coefficient à la valeur ; le traitement des premiers 2 et 3 des deux côtés. Aucune correction de fond.
- **5.16** (19/12/2026, révision de travail) : lecture des squelettes de l'existence des objets (carnet, E74). *Ajout* au § 1.5 : les fenêtres se transmettent par le corps hôte, dont l'existence est fournie avec la borne de Ш. Aucune correction de fond.
- **5.15** (19/12/2026, révision de travail) : lecture des squelettes des deux bornes de Ш (carnet, E73). *Ajouts* au § 7 : le système de Kolyvagin de la réécriture ; dans la preuve d'origine, Ferrero–Washington par Stickelberger, la borne par l'homologie de $\mathrm{GL}_n$ et le théorème de rang ; la comparaison des deux énoncés qui bornent le premier lot. Aucune correction de fond.
- **5.14** (19/12/2026, révision de travail) : lecture de trois squelettes de preuve de plus (carnet, E71). *Précision* : au § 4.5, les deux preuves partent du même objet, le logarithme de la fonction thêta, et d'une relation de norme sous la multiplication complexe, l'une par l'élément non inversible, l'autre par les unités.
- **5.13** (19/12/2026, révision de travail) : lecture des squelettes de preuve de la forme normale et du plancher sur les deux exports (carnet, E69, E70). *Correction* : au § 4.5, la forme normale ne vient pas « d'un lemme de Dwork » des deux côtés. La réécriture part d'une identité de multiplication complexe et obtient un coefficient unité ; la preuve d'origine classe les accouplements par un lemme de Dwork et obtient un coefficient entier.
- **5.12** (19/12/2026, révision de travail) : lecture du couplage dans la preuve d'origine (carnet, E68). *Correction* : au § 4.5, la forme normale est un théorème des deux preuves, à la même échelle, avec le même plancher ; la phrase « la recherche par noms ne trouve pas de pendant » est retirée. La borne supérieure de divisibilité n'est pas trouvée dans les énoncés d'origine lus. *Vocabulaire* : au § 4.5, « plafond » devient « borne supérieure de divisibilité » ; le mot reste réservé à l'inégalité de pentes (§ 5).
- **5.11** (19/12/2026, révision de travail) : lectures d'énoncés sur les deux exports (carnet, E58 à E66). *Ajouts* : au § 4.5, l'origine de la divisibilité (couplage, plancher et plafond) ; au § 7, la perte locale au-dessus de ℓ dans les deux preuves, le noyau géométrique des représentations galoisiennes, et l'organisation de l'existence dans la preuve d'origine ; en partie II, deux lignes du tableau d'avancement, la puce sur Ш et celle sur la preuve compressée ; en annexe F, deux lignes ; référence [BS]. *Correction* : la réalisation de l'existence d'origine n'est plus dite « non lue ». Aucune preuve n'est lue.
- **5.10** (19/12/2026, révision de travail) : lecture de l'existence des objets et de la réalité des gains sur l'export de la réécriture (carnet, E53 et E54 ; guide [Mj]). *Ajouts* : au § 4.5, les gains dans la réécriture en quatre temps ; au § 7, l'existence dans la réécriture en quatre temps ; en partie II, les lignes « Gains aux premiers inertes » et « Existence simultanée » du tableau d'avancement ; référence [Mj]. Aucune correction de fond.
- **5.9** (19/12/2026, révision de travail) : deux lectures sur les exports (carnet, E51 et E52). *Ajouts* : au § 1.5, l'origine des fenêtres (module d'Iwasawa, exposants exceptionnels) ; au § 7, la perte de Selmer lue dans la réécriture de Sernau, en cinq temps, et la comparaison avec la preuve d'origine ; en partie II, la puce sur le rôle de Ш complétée. Aucune correction de fond.
- **5.8** (19/12/2026, révision de travail) : confrontation à l'article de Banks [Bk] (carnet, E38 à E50). *Ajouts* : au § 6.3, la remarque 9.1 de Banks et le crochet du § 6.2 ; au § 7, le pendant du modèle de projection dans la réécriture, et le point où sert la taille de $q$ et $d$ ; en partie II, pourquoi la paire dépend de l'échelle, et la divergence de construction précisée. Aucune correction de fond.
- **5.7** (30/11/2026) : dernières vérifications avant stabilisation (`suggestions13.md`) et relecture finale du texte entier. *Corrections de fond* : dans le prologue, le taux $p/(p^2-1)$ de la lemniscate est un taux de référence illustré par les valeurs numériques, non un équivalent établi ; dans les prémisses, le facteur de l'équation fonctionnelle est donné par sa formule ; au § 3.5, les cas extrêmes des identités de profils tronqués, la majorisation faible, et les hypothèses exactes du lemme de Dwork (lues sur l'export) ; au § 4.3, les hypothèses du lemme du coude ; en partie II et en annexe F, la phrase sur les hypothèses comparées à la preuve formelle est restreinte aux seize qui le sont. *Vocabulaire* : « coût marginal » est réservé au coût d'un relèvement supplémentaire ; le terme en $x/m$ est le coût fixe amorti, le terme linéaire en $m$ la contribution croissante au coût par relèvement (§§ 4.1, 4.4, 6 ; figure de Stepanov). *Relecture finale* : une quinzaine de retouches de forme ; quelques corrections ponctuelles signalées par les relecteurs (additivité des valuations à l'atelier 3, formule d'Euler pour les nombres de Bernoulli, rang $k+j(t_r+1)$ écrit partout de la même façon, six références classiques replacées sous leur rubrique). *Dernières demandes* : les trois seuils sur $p$ du § 3.5 sont reliés et expliqués ; la factorisation par les périodes de Bessel est donnée comme appariée dans le tableau de la partie II, comme en annexe F ; l'annexe A est réduite à ce qu'affirme la note de l'auteur ; la conclusion ne garde qu'une triade ; l'indice de sommation du théorème du § 3.5 est renommé $j$, les lettres $g$ et $f$ du § 6.2 sont définies, et l'annexe D recense les lettres à plusieurs sens.
- **5.6** (29/11/2026) : stabilisation éditoriale après la relecture nº 12 (`suggestions12.md`). *Structure* : un résumé suit le titre ; deux encadrés dans le prologue (la perte $\gamma N$, la lemniscate) ; les cinq réponses de la vue d'ensemble sont resserrées ; six transitions entre sections sont récrites ; « Ce qui est démontré, exactement » passe avant « Une sixième question », qui conclut le corps du texte en revenant à la factorielle ; le § 6 s'intitule « Pourquoi l'équilibre des paramètres conduit à l'exposant ½ ». *Figures* : profil tronqué au § 3.5. *Vocabulaire* : lexique comptable tenu (gain, coût, perte, réserve, compensation, coût amorti par relèvement, bilan, budget d'erreur) ; deux rapprochements avec l'analyse amortie des algorithmes (analyse agrégée au § 6.1, méthode comptable pour le lemme du coude au § 4.3) ; la méthode du potentiel n'est pas employée, faute d'une fonction de potentiel utile. *Corrections de fond* : la limite de $(|A_n|/n!)^{1/n}$ n'existe pas (limite inférieure 0, limite supérieure $\sqrt2/\varpi$) ; au lemme du coude, ce sont les positions de l'orbite qui alternent, non les sommets, et la somme porte sur les sommets impairs qui ont un prédécesseur pair ; aux §§ 5.4 et 5.6, la compensation des termes principaux repose sur des égalités, les autres estimations archimédiennes sont des bornes ; au § 6, l'optimum $m=\sqrt x$ est celui du modèle, les paramètres effectifs ont des marges en $\varepsilon$, et la borne $x^{1/2+O(\varepsilon)}$ est distinguée de la borne obtenue après GRH ; « certifié dans sa forme » devient « apparié au niveau de la structure », ce qui ne certifie pas l'énoncé exact ; la note de méthode précise la portée des conclusions négatives. Depuis la version 4.5, le texte privilégie le récit mathématique : les lectures détaillées de l'export, avec les noms des déclarations Lean, sont dans l'article compagnon (cette mention figurait dans l'introduction).
- **5.5** (29/11/2026) : § 3.5 réordonné et resserré. L'ordre est maintenant : le Théorème A et son point CM ; sa preuve et ses hypothèses ; pourquoi un total ne suffit pas (profils tronqués) ; ce que donne le calcul de hauteur 2 ; d'où vient le seuil ; les positions le long des orbites ; ce que contient la preuve formelle. Le dernier paragraphe est récrit : la preuve formelle contient le théorème d'Adriazola sous la même forme, et en plus un énoncé de flot qu'il n'a pas (correction d'un appariement imprécis, d'après le carnet, E33).
- **5.4** (29/11/2026) : rappels de notations. Douze notations employées sans définition reçoivent une glose à l'endroit où elles servent (§§ 3.3, 3.4, 4.3, 6.2, 7 et atelier 4), d'après le texte lui-même, l'export ou [Ad] ; l'index des notations de l'annexe D gagne dix lignes.
- **5.3** (29/11/2026) : lecture suivie après l'allègement, par trois relecteurs. Environ cent quarante retouches : renvois internes faux, « ci-dessus » sans référent, phrases doublées, noms de déclarations restés sans explication, mentions « sur l'export » qui coupaient le récit. Le § 3.5 n'est pas touché. Le tableau « État de la compréhension » et le détail de la confrontation aux hypothèses d'Adriazola sont en annexe F.
- **5.2** (29/11/2026) : allègement, étapes 4 et 5. §§ 5.5 et 6.2 : les deux reconstructions techniques (étape des pages, étalement de la ligne A3) passent dans une annexe E, avec un résumé à leur place ; les blocs de code et les noms de déclarations sont retirés du récit. Partie II : les trois tableaux d'état sont réunis en un seul, « Où en est-on, étage par étage ». Le tableau détaillé « État de la compréhension » est conservé en annexe F.
- **5.1** (29/11/2026) : allègement, troisième étape. Dans les §§ 2.5, 3.4, 4.3, 5.4 et 7, les états d'appariement et les noms de déclarations sont remplacés par des phrases qui disent ce que la preuve formelle démontre, sans renvoi nécessaire à un autre document. Le § 3.5 n'est pas touché.
- **5.0** (29/11/2026) : allègement, premières étapes. L'historique détaillé est sorti dans `synthese-historique.md`. Les paragraphes « Ce que dit le graphe » sont réduits à ce qu'ils disent du coût de chaque étape ; les listes de déclarations et de poids sont dans l'article compagnon. L'ancienne partie II est fondue dans la vue d'ensemble, et le bilan devient la partie II. L'atelier 5 est supprimé ; le calcul de la constante du terme principal ouvre désormais le § 5.5, et l'ancien atelier 6 devient l'atelier 5. Les annexes C.4 et C.5 sont réunies.
- Versions 1.0 à 4.9 : voir `synthese-historique.md`.

## Note de méthode et usage de l'IA

**Usage de l'IA.** Claude (Anthropic) a écrit les outils d'analyse, lu les énoncés de l'export et rédigé le texte, sous la direction de l'auteur, qui a fixé les questions, l'organisation et les exigences de rigueur, et relu chaque version. ChatGPT (OpenAI) a proposé la refonte narrative de la version 3 et relu les versions suivantes ; chacune de ses propositions a été vérifiée sur l'export ou sur les sources avant d'être adoptée, et plusieurs ont été corrigées (voir l'historique). Aucun passage n'a encore été relu par un spécialiste extérieur.

*Méthode : lecture en flux de l'export (62 Go décompressé) par [`tools/deps.c`](tools/deps.c) ; graphe des déclarations, dominateurs (Cooper–Harvey–Kennedy) et index inverse par [`analyse_export.py`](tools/analyse_export.py), [`revindex.py`](tools/revindex.py) et [`query.py`](tools/query.py) ; réimpression des énoncés par [`show.py`](tools/show.py) ; graphe des interfaces par [`interfaces.py`](tools/interfaces.py) et [`organes.py`](tools/organes.py) ; modèles réduits et figures par [`modeles.py`](tools/modeles.py). Les conclusions négatives du type « X n'est pas utilisé » sont établies sur l'export et non par recherche textuelle. Leur portée est celle du modèle de dépendance employé : une déclaration dépend des constantes qui figurent dans son type ou dans sa valeur, et la fermeture est ce que l'on atteint ainsi depuis les théorèmes finaux. L'analyse est syntaxique : elle établit qu'une déclaration est hors de la fermeture, ou qu'une composante n'est extraite par aucun consommateur, mais elle ne dit rien du rôle mathématique d'une constante présente dans un terme. Une composante inutilisée n'est pas pour autant une dépendance éliminable : la retirer isolément peut demander de récrire les énoncés qui la portent (partie II, « Ce qui est porté, inerte ou remplacé »). Les outils et le texte ont été écrits avec Claude (Anthropic) ; la refonte narrative de la version 3 a été proposée avec ChatGPT, puis vérifiée et fusionnée.*

