# A uniform gap below one half for 2-domination in graphs of minimum degree at least five

[Repository home](../README.md) · [简体中文](two-domination-zh-CN.md) · [Original PDF](two-domination-en.pdf) · [LaTeX source](two-domination-en.tex)

**Mark Claf · 29 December 2026** · [ORCID 0009-0009-3269-1102](https://orcid.org/0009-0009-3269-1102)

**Abstract.** We prove that every finite simple graph of order $`n`$ and minimum degree at least five has a 2-dominating set of size at most $`(1/2-10^{-10})n`$. A packing argument shows that if the 2-domination number is close to $`n/2`$, a small set meets the deletion set of every improving exchange that deletes at most four vertices from one side of a maximum cut. A reverse exchange rules out a triangle in an auxiliary graph. This reduces the estimate for the cost of repair after random selection to a binomial tail bound.

**Keywords.** 2-domination, minimum degree, maximum cut, probabilistic method.

**2020 Mathematics Subject Classification.** 05C69.

## 1 The half bound

Let $`G=(V,E)`$ be a finite simple undirected graph of order $`n>0`$. A set $`D\subseteq V`$ is *2-dominating* if $`|N(v)\cap D|\ge 2`$ for every $`v\in V\setminus D`$. Write $`\gamma_2(G)`$ for the minimum size of such a set.

A result of Caro and Roditty [3] gives $`\gamma_2(G)\le n/2`$ for $`\delta(G)\ge3`$. Equality is possible even at minimum degree four [1]. Indeed, take two copies of $`K_4`$ joined by a perfect matching. If three vertices are selected, one copy contains at most one of them. With none selected there, each vertex has at most one selected neighbor. With one selected there, all three remaining vertices would need their matching partners, but only two are selected. Conversely, selecting two vertices in each copy suffices: every unselected vertex has two selected neighbors within its own copy.

Bujtás and Jaskó [1] obtained a uniform bound below $`n/2`$ for minimum degree at least six by a weight assignment method. We prove that five already suffices.

**Theorem 1.** If $`\delta(G)\ge5`$, then

```math
\gamma_2(G)\le \bigl(\tfrac12-10^{-10}\bigr)n .
```

Thus $`f_2(5):=\sup_{\delta(G)\ge5}\gamma_2(G)/n`$ is strictly less than $`1/2`$. The constant is independent of the order, the maximum degree and the number of components.

## 2 Exchanges from the two sides of a maximum cut

Assume henceforth that $`\delta(G)\ge5`$ and fix a maximum cut $`(A,B)`$ of $`G`$. Let $`N_{\times}(v)`$ be the neighbors of $`v`$ on the opposite side and put $`d_{\times}(v)=|N_{\times}(v)|`$. Moving $`v`$ cannot increase the cut size, so $`d_{\times}(v)\ge\lceil d(v)/2\rceil\ge3`$. Both sides are 2-dominating. Put $`\Delta=n/2-\gamma_2(G)\ge0`$.

An *exchange* from a side $`S\in\{A,B\}`$ deletes $`X\subseteq S`$ and adds $`Z\subseteq V\setminus S`$, where $`|Z|<|X|\le4`$ and $`(S\setminus X)\cup Z`$ is 2-dominating. Over both directions choose an inclusion-maximal family of exchanges with pairwise disjoint deletion sets. Write $`m`$ for the size of this family and $`M`$ for the union of its deletion sets. By maximality, every exchange deletes a vertex of $`M`$.

**Lemma 2 (Packing).** The chosen family satisfies $`m^2\le70n\Delta`$.

**Proof.** Make the exchanges vertices of a conflict graph $`F`$. Join only exchanges from the same side $`S`$, according to two rules.

 (i) For each $`v\in X`$, fix two neighbors in $`(S\setminus X)\cup Z`$. Join this exchange to any other exchange deleting either neighbor. Disjointness of the deletion sets gives at most $`2|M|`$ edges in total.

 (ii) For each $`b\notin S`$, list six neighbors in $`S`$, or all of them if fewer are available. Join every pair of exchanges whose deletion sets both meet this list. At most six exchanges meet it. Each vertex is outside $`S`$ in just one direction, so this rule adds at most $`\binom62 n=15n`$ edges.

Take an independent set in $`F`$ and execute its exchanges separately for each direction, simultaneously within that direction. Each deleted vertex keeps its two fixed neighbors. At most one exchange hits any given list. A full list of six retains at least two entries, and an untouched list retains all its entries. If a shorter list is hit, it contains the entire cross-neighborhood. The unique exchange hitting it either adds the vertex or leaves it with two selected neighbors. All additions remain selected.

The total saving is at least the number of exchanges executed, since the deletion sets are disjoint and overlaps among additions only increase the saving. The sum of the savings from the two sides is at most $`n-2\gamma_2(G)=2\Delta`$. Thus $`\alpha(F)\le2\Delta`$. For $`m>0`$, retain the vertices preceding all their neighbors in a uniformly random ordering of $`F`$. They form an independent set. Taking expectations gives the Caro–Wei bound [2, 4], and Cauchy–Schwarz yields

```math
2\Delta\ge\alpha(F)\ge\sum_{v\in V(F)}\frac1{1+d_F(v)} \ge\frac{m^2}{m+2|E(F)|}\ge\frac{m^2}{35n},
```

since $`m\le n`$ and $`|E(F)|\le17n`$. The case $`m=0`$ is immediate. $`\square`$

**Protected vertices.** Put $`T_0=M`$. For $`i=0,1,2`$, form $`T_{i+1}`$ by adjoining two fixed cross-neighbors of each vertex of $`T_i`$ to $`T_i`$. Write $`H_i=V\setminus T_i`$. Then

```math
|T_3|\le 3^3|M|\le108m .\qquad (1)
```

Deletions confined to $`H_{i+1}`$ leave two cross-neighbors of every opposite vertex in $`T_i`$.

Each vertex outside $`M`$ has at most one neighbor on its own side. Otherwise deleting that vertex alone is an exchange, since every opposite vertex has cross-degree at least three. Call a vertex outside $`M`$ of type $`P`$ if it has such a neighbor (its *partner*), and of type $`U`$ otherwise. Their cross-degrees are at least four and five, respectively. All neighborhoods refer to the original graph and cut.

**Lemma 3 (Local structure).** For every vertex $`b`$, the type $`P`$ vertices in $`N_{\times}(b)\cap H_1`$ form a clique of size at most two. For distinct vertices $`b,c`$ on the same side,

```math
|N_{\times}(b)\cap N_{\times}(c)\cap H_2|\le2 .\qquad (2)
```

**Proof.** If two such type $`P`$ vertices are nonadjacent, delete them and add $`b`$. Each keeps its partner. Opposite vertices in $`M`$ are protected, and the others lose at most two of at least four cross-neighbors. This exchange avoids $`M`$ in its deletions, a contradiction. The clique has size at most two because each member has only one partner.

If (2) fails, delete three common cross-neighbors in $`H_2`$. Opposite vertices in $`T_1`$ are protected. Any opposite vertex left with fewer than two selected neighbors has cross-degree four and sees all three deleted vertices. It lies in $`H_1`$ and is of type $`P`$. By the clique assertion applied at one deleted vertex, there are at most two such vertices. Add all of them, supplementing from $`\{b,c\}`$ to obtain two distinct additions. Each deleted vertex sees both additions, again giving a forbidden exchange. $`\square`$

## 3 A reverse exchange

**A consequence of Lemma 3.** If we add $`b`$ and delete only vertices of $`N_{\times}(b)\cap H_2`$, every other vertex on the side of $`b`$ retains at least two selected neighbors. Those in $`T_1`$ are protected, and each of the others loses at most two neighbors by (2). In particular, if two type $`U`$ vertices in $`H_2`$ share two cross-neighbors $`b,c\in H_2`$, neither $`b`$ nor $`c`$ has a type $`P`$ cross-neighbor in $`H_2`$. Otherwise delete both type $`U`$ vertices and that type $`P`$ vertex, and add $`b,c`$. Apply the preceding observation at the center adjacent to all three. The type $`P`$ vertex keeps its partner since neither type $`U`$ vertex has a neighbor on its own side. This would be an exchange deleting no vertex of $`M`$.

Put $`H=H_3`$ and $`T=T_3`$. For $`b\in H`$, form a graph $`L_b`$ on the type $`U`$ vertices in $`N_{\times}(b)\cap H`$. Join $`u,v`$ if they share a cross-neighbor $`c_{uv}\in H`$ other than $`b`$. Call $`c_{uv}`$ the center associated with $`uv`$. It is unique by (2) applied to $`u,v`$.

**Lemma 4.** If $`L_b`$ has an edge, all its edges have a common endpoint and $`N_{\times}(b)\cap H`$ contains no vertex of type $`P`$.

**Proof.** The last assertion follows from the consequence of Lemma 3. Two disjoint edges would allow us to delete their four endpoints and add $`b`$ and the two corresponding centers. Each deleted vertex sees two additions, and the same consequence protects every other opposite vertex.

Suppose $`u,v,w`$ form a triangle. The three corresponding centers are distinct, since otherwise one of them and $`b`$ share three cross-neighbors in $`H_2`$. Start now from the side containing $`b`$. Take

```math
X=\{b,c_{uv},c_{uw},c_{vw}\},\qquad Z=\{u,v,w\}.
```

This reverses the preceding exchange direction (Figure 1). Each vertex of $`X`$ has at least two neighbors in $`Z`$. It remains to check the vertices on the opposite side outside $`Z`$.

<img src="reverse-exchange.png" width="320" alt="Reverse exchange graph">

[Vector figure (SVG)](reverse-exchange.svg)

**Figure 1.** The reverse exchange. Filled vertices form $`X`$ and open vertices form $`Z`$. Each side of the outer triangle represents a path of length two through a distinct center. Only the required edges are shown.

The incidences shown in the figure are:

| Filled vertex | Adjacent open vertices |
| --- | --- |
| $`b`$ | $`u,v,w`$ |
| $`c_{uv}`$ | $`u,v`$ |
| $`c_{uw}`$ | $`u,w`$ |
| $`c_{vw}`$ | $`v,w`$ |

On that side, vertices in $`T_2`$ are protected because $`X\subseteq H_3`$. By the consequence of Lemma 3 applied to each pair $`b,c_{ij}`$, every opposite vertex in $`H_2`$ losing a neighbor is of type $`U`$. It has cross-degree at least five, so a failure would require adjacency to all four vertices of $`X`$. An unselected such vertex would be a third common cross-neighbor of $`b,c_{uv}`$ in $`H_2`$, besides $`u,v`$. This contradicts (2). The exchange is therefore valid, contradicting $`X\cap M=\varnothing`$.

The edges are pairwise intersecting. Given two edges $`uv,uw`$, an edge missing $`u`$ would have to be $`vw`$, forming a triangle. The one-edge case is immediate. $`\square`$

## 4 Random selection and repair

We construct a 2-dominating set $`D_A`$ starting from $`A\cup T`$. Select each vertex of $`B\cap H`$ independently with probability $`p=1/5`$. Put $`x=1-p`$. Only vertices in $`A\cap H`$ may be deleted. Make all choices of neighborhoods and witnesses before sampling.

**Type $`U`$ in $`A\cap H`$.** For each such vertex fix five distinct cross-neighbors. A neighbor in $`H`$ counts as a hit if selected. A neighbor in $`T`$ is already selected, but we count it as a hit only on a fresh independent Bernoulli trial of parameter $`p`$, separate for each occurrence. Thus a hit always certifies a selected neighbor. Delete the vertex if it receives at least two hits. Its deletion probability is

```math
q=1-x^5-5px^4=0.26272 .\qquad (3)
```

**Type $`P`$ in $`A\cap H`$.** Group these vertices into partner pairs, with a singleton whenever the partner lies in $`T`$. If any member has a selected cross-neighbor, delete one such member. It keeps its partner. Exactly one vertex is deleted from any pair with a cross-neighbor in $`T`$. Otherwise, by (2), the two cross-neighborhoods have union of size at least $`4+4-2=6`$. The pair therefore yields a deletion with probability at least $`1-x^6`$. A singleton has at least four cross-neighbors and is deleted with probability at least $`1-x^4`$. Summing over groups, the expected number deleted is at least $`r`$ times the number of type $`P`$ vertices in $`A\cap H`$, where

```math
r=\min\{(1-x^6)/2,\,1-x^4\}=0.368928 .\qquad (4)
```

**Repair.** All deleted vertices have two selected neighbors. Add every still unselected vertex of $`B\cap H`$ with fewer than two selected neighbors. This yields $`D_A`$.

For each $`b\in B\cap H`$, fix in advance $`s`$ distinct witnesses in $`N_{\times}(b)`$, with $`s=4`$ for type $`P`$ and $`s=5`$ for type $`U`$. Fix $`b`$ and condition on $`b`$ not being selected initially. Repair at $`b`$ requires at least $`s-1`$ witnesses to have been deleted. Witnesses in $`T`$ cannot be deleted. Among the witnesses in $`H`$ proceed as follows.

 (i) If any are of type $`P`$, omit all such witnesses from the estimate. By Lemma 3 they form a singleton or a partner pair, so at most one of them can be deleted. By Lemma 4 there are no edges in $`L_b`$.

 (ii) Otherwise restrict $`L_b`$ to the witnesses in $`H`$. Omit a vertex meeting all edges of this induced graph, using Lemma 4. If there are no edges, omit any one of these witnesses if present.

The omissions are fixed in advance. At most $`s-1`$ type $`U`$ witnesses remain in $`H`$, and at least $`s-2`$ of them must be deleted for repair to occur. Their deletion events are conditionally independent. Indeed, a shared random choice in $`H`$ other than $`b`$ would give an edge between two remaining witnesses. The choice at $`b`$ is fixed at zero, and all trials for $`T`$ are mutually independent and independent of the initial selection.

Replace each occurrence of the fixed zero by a fresh independent Bernoulli trial of parameter $`p`$. If necessary, append independent groups of five such trials to obtain $`s-1`$ groups. Under this coupling, the number of groups with at least two hits cannot decrease. By (3), the conditional probability of repair is at most

```math
\Pr\bigl(\mathrm{Bin}(s-1,q)\ge s-2\bigr) = \begin{cases} 3q^2-2q^3<0.172,&s=4,\\ 4q^3-3q^4<0.059,&s=5 . \end{cases}\qquad (5)
```

The independence used here concerns only the retained witnesses of a fixed vertex $`b`$.

## 5 Proof of Theorem 1

Repeat the construction with $`A`$ and $`B`$ interchanged to obtain $`D_B`$. Write $`n_P,n_U`$ for the numbers of vertices of each type in $`H`$. Each vertex of $`H`$ is a deletion candidate in one construction and a possible addition in the other. The probability of addition is at most $`p+x\eta`$ when $`\eta`$ bounds the conditional probability of repair. Indeed, the initial selection costs $`p`$, and repair is needed only if the vertex was missed, an event of probability $`x`$.

Let $`R`$ be the total number of deletions in the two constructions and $`C`$ the total number of additions outside $`T`$, including repairs. By (3)--(5) and linearity of expectation,

```math
\begin{aligned} \mathbb{E} R&\ge r n_P+q n_U,\\ \mathbb{E} C&\le(p+0.172x)n_P+(p+0.059x)n_U . \end{aligned}
```

The coefficients of $`n_P`$ and $`n_U`$ in the resulting lower bound on $`\mathbb{E}[R-C]`$ satisfy

```math
\begin{aligned} r-p-0.172x&=0.031328>0.015 &&\text{for type }P,\\ q-p-0.059x&=0.01552 >0.015 &&\text{for type }U . \end{aligned}
```

Each vertex of $`T`$ belongs to both sets, so $`|D_A|+|D_B|=n+|T|-R+C`$. Since both sets are 2-dominating,

```math
2\gamma_2(G)\le\mathbb{E}\bigl[|D_A|+|D_B|\bigr] \le n+|T|-0.015(n_P+n_U).
```

Since $`n_P+n_U=n-|T|`$, we obtain

```math
2\Delta\ge0.015n-1.015|T|.\qquad (6)
```

If $`\Delta\le10^{-10} n`$, Lemma 2 and (1) give

```math
|T|\le108\sqrt{70n\Delta}\le108\sqrt{70}\cdot10^{-5}n<0.0091n .
```

Then (6) gives $`2\Delta>0.0057n`$, a contradiction. This proves Theorem 1. $`\square`$

**The degree threshold.** The example in Section 1 has minimum degree four and 2-domination number exactly half its order. Together with Theorem 1 it shows that five is the least minimum degree that forces a uniform gap below one half.

**Use of generative AI.** OpenAI's ChatGPT and Codex assisted in developing the proof, checking the arguments and numerical estimates, and drafting and revising both language versions.

## References

**[1]**  C. Bujtás and S. Jaskó.
[Bounds on the 2-domination number](https://doi.org/10.1016/j.dam.2017.05.014).
*Discrete Applied Mathematics* **242** (2018), 4–15.

**[2]**  Y. Caro. *New results on the independence number*.
Technical report, Tel Aviv University, 1979.

**[3]**  Y. Caro and Y. Roditty.
[A note on the *k*-domination number of a graph](https://doi.org/10.1155/S016117129000031X).
*International Journal of Mathematics and Mathematical Sciences* **13** (1990), 205–206.

**[4]**  V. K. Wei. *A lower bound on the stability number of a simple graph*.
Technical memorandum, Bell Laboratories, 1981.
