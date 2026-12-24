# Linear-Sized Containers, Partition Universality, and Size-Ramsey Numbers of Bounded-Degree Uniform Hypergraphs

- **Author:** Linh V. H. Le (`Unaffiliated, USA`, ORCID `0009-0009-4743-5806`)
- **Repository:** <https://github.com/linh-math-proofs/hypergraph-k-density-partition-universality-and-size-ramsey>
- **Source problem:** arXiv:2612.15401
- **Zenodo DOI:** <https://doi.org/10.5281/zenodo.25516210>
- **Canonical files:** [`RESEARCH_NOTE.pdf`](RESEARCH_NOTE.pdf) · [`RESEARCH_NOTE.tex`](RESEARCH_NOTE.tex) · [`CITATION.cff`](CITATION.cff)

---
## Abstract

Campos, Dahia, Marciano, and Mota recently used containers for linear-sized graphs to prove sharp partition universality in $G(N,p)$ and new size-Ramsey bounds for bounded-degree graphs. We prove the $k$-uniform analogue for every $k \ge 3$. For every $k$-graph $H$ on at most $n$ vertices with maximum degree $\Delta$ and $k$-density at most $\theta \ge 1/(k-1)$, we construct containers for $H$-free $k$-graphs on $N \ge Cn$ vertices with fingerprints of size $O(N^{k-1/\theta}(\log N)^2)$. Consequently, if $p \ge C N^{-1/\theta}(\log N)^2$, then with high probability every $t$-colouring of $G^{(k)}(N,p)$ has a colour class containing all such $H$; for a positive-density set of degrees $\Delta$ the logarithm disappears at the top threshold. We compute the extremal $k$-density of bounded-degree $k$-graphs exactly, and we show that, for fixed $k \ge 3$, $\Delta \ge 2$, and $t \ge 2$, every $n$-vertex $k$-graph $H$ with $\Delta(H) \le \Delta$ has size-Ramsey number at most $n^{k-k/\Delta+o(1)}$, which matches the standard counting lower bound for universality in the exponent. The mechanism is a lift of $H$ to a sparse higher-uniformity hypergraph inside random cliques.

## Introduction

A $k$-graph $G$ is *$(n,\Delta)$-universal* if it contains a copy of every $k$-graph $H$ with $v(H) \le n$ and $\Delta(H) \le \Delta$. It is *$(n,\Delta,t)$-partition universal* if, for every $t$-colouring of $E(G)$, some colour class is $(n,\Delta)$-universal. Partition universal graphs on $O(n)$ vertices with few edges give upper bounds on the size-Ramsey number $\hat r_t(H)$, the minimum number of edges in a graph whose every $t$-colouring has a monochromatic copy of $H$. For graphs, Kohayakawa, R\"odl, Schacht, and Szemer\'edi~\cite{KRSS2011} showed that $G(N,p)$ is partition universal at $p = N^{-1/\Delta+o(1)}$, which gives $\hat r_t(H) \le n^{2-1/\Delta+o(1)}$.

Campos, Dahia, Marciano, and Mota~\cite{CDMM2026} replaced sparse regularity by a container theorem for linear-sized graphs~\cite[Theorem~1.4]{CDMM2026}, built on the container lemma of Campos and Cheng~\cite{CamposCheng2026}; the container method itself goes back to Balogh, Morris, and Samotij~\cite{BMS2015} and Saxton and Thomason~\cite{ST2015}. With it they proved that $G(N,p)$ is $(n,\Delta,t)$-partition universal whenever $p \ge CN^{-2/(\Delta+2)}$~\cite[Theorem~1.2]{CDMM2026}. They also proved an $m_2$-density version of the R\"odl--Ruci\'nski random Ramsey theorem~\cite{RR1995} for graphs on linearly many vertices \cite[Theorem~1.3]{CDMM2026}, and the bound $\hat r_t(H) \le Cn^{2-2(\Delta-1)/(\Delta^2+\Delta-4)}(\log n)^3$ \cite[Theorem~1.1]{CDMM2026}. The question we address is whether their theory extends to $k$-uniform hypergraphs, with the graph $2$-density $m_2$ replaced by the $k$-density $\mk$ of~(eq:kdensity).

For every fixed $k$-graph $H$, the $1$-statement at $p = CN^{-1/\mk(H)}$ is due to Friedgut, R\"odl, and Schacht~\cite{FRS2010} and Conlon and Gowers~\cite{ConlonGowers2016}; matching $0$-statements are known for cliques and certain further classes~\cite{NPSS2017,GNPSST2017}. For linear-sized targets, the best previous result is due to Allen, B\"ottcher, and Mergoni Cecchelli~\cite{ABM2023}. They proved partition universality of $G^{(k)}(N,p)$ for $D$-degenerate $k$-graphs at $p = N^{-1/D+\mu}$, which gives $N^{-1/\Delta+\mu}$ for $\Delta$-bounded $k$-graphs. Taking $N = O(n)$, this yields $\hat r_t^{(k)}(H) \le n^{k-1/\Delta+o(1)}$ for every $n$-vertex $k$-graph $H$ with $\Delta(H) \le \Delta$, which was the best size-Ramsey bound in this generality. The study of hypergraph size-Ramsey numbers was initiated by Dudek, La Fleur, Mubayi, and R\"odl~\cite{DLMR2017}. Without colours, the exponent $k-k/\Delta$ was already reached: Nenadov~\cite{Nenadov2024} constructs $(n,\Delta)$-universal $k$-graphs with $O(n^{k-k/\Delta}(\log n)^{k/\Delta})$ edges.

We prove the $k$-uniform analogue of all four results of~\cite{CDMM2026} for every $k \ge 3$. Our threshold for bounded-degree $k$-graphs is $N^{-1/\tmax(k,\Delta)}$ with $\tmax(k,\Delta) \sim \Delta/k$, which improves the exponent saving $1/\Delta$ by a factor of $k - o_\Delta(1)$. We also prove a size-Ramsey bound with the counting-optimal exponent $k - k/\Delta$. What is new there is partition universality, and hence a size-Ramsey bound, at this exponent.

For a concrete case, take $(k,\Delta) = (3,6)$, the vertex degree of $K_5^{(3)}$. Here $\tmax(3,6) = 9/2$, attained by $K_5^{(3)}$, so Theorem~(thm:logfree) gives the threshold $N^{-2/9}$, which is tight by~\cite{NPSS2017}, against $N^{-1/6+\mu}$ from~\cite{ABM2023}. The binomial host $\Gk(N,p)$ then yields $\hat r_t^{(3)}(H) = O(n^{25/9})$, while the random-clique host of Theorem~(thm:sizeramsey) gives $n^{5/2+o(1)}$, matching the counting lower bound $\Omega(n^{5/2})$. So for small $\Delta$ the $\Gk(N,p)$ gain over~\cite{ABM2023} is a modest factor, here $4/3$ in the exponent saving, and it approaches $k$ only as $\Delta$ grows; the random-clique host already attains the full factor $k$ in the size-Ramsey exponent.

### Notation

A *$k$-graph* $H$ is a simple $k$-uniform hypergraph. We write $v(H)$, $e(H)$, $e_+(H) := \max(1,e(H))$, $\deg_H(u)$, and $\Delta(H)$ for its order, size, positive size, vertex degrees, and maximum degree. A $k$-graph is *$\Delta$-regular* if it is nonempty and every vertex has degree $\Delta$. The *$2$-section* $2(H)$ is the graph on $V(H)$ joining two vertices that lie in a common edge, so $\Delta(2(H)) \le (k-1)\Delta(H)$; components of $H$ are those of $2(H)$. The *$k$-density* is
\begin{equation}
  \mk(H) := \max\Bigl\{\tfrac{e(J)-1}{v(J)-k} : J \subseteq H,\ e(J) \ge 2\Bigr\},
\end{equation}
with $\max\emptyset := 0$. Two edges span at most $2k$ vertices, so every $k$-graph with at least two edges has $\mk(H) \ge \frac1k$. For integers $N \ge 2$ and $n \ge 1$ we use the multipliers
\begin{equation}
  L(N,H) := \min\bigl(e_+(H),\, (\ln N)\ln(e\,e_+(H))\bigr), \qquad L(N,n) := \min\bigl(n,\,(\ln N)\ln(en)\bigr).
\end{equation}

For a $k$-graph $F$, the blow-up $F[n]$ replaces each vertex by $n$ copies and each edge by all $n^k$ transversal edges. Thus $H \subseteq F[n]$ means that there is a homomorphism $\psi\colon V(H) \to V(F)$ that maps each edge bijectively onto an edge and has fibres of size at most $n$. An $N$-vertex $k$-graph $X$ is *$m$-close to $F$-free* if deleting at most $m$ edges makes it $F$-free. We write $\Gk(N,p)$ for the binomial random $k$-graph, $R_t^{(k)}(r)$ for the $t$-colour Ramsey number of $K_r^{(k)}$, and $\hat r_t^{(k)}(H)$ for the $t$-colour $k$-uniform size-Ramsey number.

For $N \ge q \ge k$ and $\tilde p \in [0,1]$, the *random $q$-clique $k$-graph* $G^{(k)}_{\mathrm{clique}}(N,q,\tilde p)$ is the union of the $k$-cliques $\binom{Q}{k}$ over a random family $\cA \subseteq \binom{[N]}{q}$ that contains each $q$-set independently with probability $\tilde p$. In $\Gk(N,p)$, the edge density must be pushed up to $N^{-1/\tmax(k,\Delta)}$ to accommodate the densest bounded subgraphs of $H$, leaving a gap above the average density $\Delta/k$ (and hence the counting lower bound $n^{k-k/\Delta}$). Placing whole $q$-cliques at once hides every dense piece inside a single clique (where each $t$-colouring produces a monochromatic $r_0$-clique), dropping the required edge density to $N^{-1/\theta_2 + o(1)}$ for any $\theta_2 > \Delta/k$ (see Section~(sec:extremal)). Percolating cliques instead of edges to beat the binomial random-graph barrier for size-Ramsey numbers is due to Dragani\'c and Petrova~\cite[Definition~5.2]{DP2025}, and Campos, Dahia, Marciano, and Mota use it for~\cite[Theorem~1.1]{CDMM2026}. Our model takes all $q$-sets independently rather than the cliques of a Wilson decomposition.

For $k,\Delta \ge 2$, define the extremal $k$-densities
\begin{align*}
  \tmax(k,\Delta) &:= \max\{\mk(H) : \Delta(H) \le \Delta\}, \\
  \tnr(k,\Delta) &:= \max\Bigl\{\tfrac{e(J)-1}{v(J)-k} : J \text{ not $\Delta$-regular},\ \Delta(J) \le \Delta,\ e(J) \ge 2\Bigr\},
\end{align*}
and the *regular-extremizer locus* $\Rreg := \{(k,\Delta) : \tnr(k,\Delta) < \tmax(k,\Delta)\}$. On $\Rreg$, every $k$-graph $J$ with $\Delta(J)\le\Delta$ and $\frac{e(J)-1}{v(J)-k} = \tmax(k,\Delta)$ is $\Delta$-regular.

### Main results

Our first result is a container theorem for $H$-free $k$-graphs when $H$ may have linearly many vertices.

**Theorem (Containers).** 
Fix integers $k \ge 3$ and $\Delta \ge 2$, a $k$-graph $F$, and $\alpha \in (0,1)$. There is $C = C(k,\Delta,\alpha,F) \ge 8$ such that the following holds for every real $\theta \ge \frac{1}{k-1}$, all integers $n \ge 1$ and $N \ge Cn$, and every $k$-graph $H \subseteq F[n]$ with $v(H) \le n$, $\Delta(H) \le \Delta$, and $\mk(H) \le \theta$. There are a family $\cS$ of subsets of $E(K_N^{(k)})$ and $k$-graphs $X_S$ on $[N]$ ($S \in \cS$) such that:

  
- every $S \in \cS$ has $|S| \le CN^{k-1/\theta}L(N,H) \le CN^{k-1/\theta}(\ln N)^2$, and
  \[
    |\cS| \le \exp\bigl(CN^{k-1/\theta}L(N,H)\ln N\bigr);
  \]
  
- for every $H$-free $k$-graph $G$ on $[N]$ there is $S \in \cS$ with $S \subseteq E(G) \subseteq E(X_S)$;
  
- every $X_S$ is $\alpha\binom{N}{k}$-close to $F$-free.

The fingerprints are free of logarithms when $e(H) = O(1)$. Proposition~(prop:sharpness) shows that both the floor $\theta \ge \frac{1}{k-1}$ and the exponent $k - 1/\mk(H)$ are best possible.

**Theorem (Partition universality at the $k$-density threshold).** 
Fix integers $k \ge 3$, $\Delta \ge 2$, and $t \ge 2$. There are $C, c_0 > 0$ such that for every real $\theta \ge \frac{1}{k-1}$, all integers $n \ge 1$ and $N \ge Cn$, and every
\begin{equation}
  p \ge \min\bigl(1,\ CN^{-1/\theta}L(N,n)\bigr),
\end{equation}
with probability at least $1 - \exp(-c_0N^kp)$, every $t$-colouring of $E(\Gk(N,p))$ has a colour class containing a copy of every $k$-graph $H$ with $v(H) \le n$, $\Delta(H) \le \Delta$, and $\mk(H) \le \theta$.

Here $L(N,n)$ is the multiplier of~(eq:L). For bounded $n$, the threshold~(eq:pthreshold) is $O(N^{-1/\theta})$, the $1$-statement threshold of~\cite{FRS2010,ConlonGowers2016}. For $n$ linear in $N$, it is $CN^{-1/\theta}(\ln N)^2$. At the top density $\theta = \tmax(k,\Delta)$, the logarithm can be removed whenever only regular $k$-graphs are extremal.

**Theorem (Log-free top threshold).** 
Fix integers $k \ge 3$, $t \ge 2$, and $\Delta \ge 2$ with $(k,\Delta) \in \Rreg$. There are $C,c_0 > 0$ such that for all $n \ge 1$, $N \ge Cn$, and $p \ge \min(1, CN^{-1/\tmax(k,\Delta)})$, the random $k$-graph $\Gk(N,p)$ is $(n,\Delta,t)$-partition universal with probability at least $1 - \exp(-c_0N^kp)$.

At clique degrees $\Delta = \binom{m-1}{k-1}$ with $m \ge k+1$, we have $(k,\Delta) \in \Rreg$. In that case, the $0$-statement of Nenadov, Person, \v{S}kori\'c, and Steger~\cite{NPSS2017} for $K_m^{(k)}$ shows that, for $n \ge m$, Theorem~(thm:logfree) is tight up to the constant $C$.

Theorem~(thm:extremal) gives $\tmax$ and $\tnr$ exactly.

**Theorem (Extremal $k$-densities).** 
Let $k,\Delta \ge 2$. Put
\begin{align*}
  e_{\max}(v) &:= \min\Bigl(\binom{v}{k},\ \Bigl\lfloor\frac{\Delta v}{k}\Bigr\rfloor\Bigr), \\
  e_{\mathrm{nr}}(v) &:= \min\Bigl(\binom{v}{k},\ \Bigl\lfloor\frac{\Delta v-1}{k}\Bigr\rfloor\Bigr),
\end{align*}
and set $\frac{e-1}{v-k} := 0$ when $e \le 1$. Let $v_0 \ge k$ be maximal with $\binom{v_0-1}{k-1} \le \Delta$, and put $v_1 := k\lceil (v_0+1)/k\rceil$. For $\Delta \ge 3$, put $g := \gcd(k,\Delta)$ and let $v_{\mathrm{nr}}$ be the unique integer in $[v_0+1, v_0+k/g]$ with $\Delta v_{\mathrm{nr}} \equiv g \pmod k$.

  
- We have
  \begin{align*}
    \tmax(k,\Delta) &= \max_{\max(v_0,k+1) \le v \le v_1} \frac{e_{\max}(v)-1}{v-k}, \\
    \tnr(k,\Delta) &= \max_{\max(v_0,k+1) \le v \le v_{\mathrm{nr}}} \frac{e_{\mathrm{nr}}(v)-1}{v-k} \qquad (\Delta \ge 3),
  \end{align*}
  and $\tnr(k,2) = 1$. Both maxima are attained by explicit $k$-graphs. For $k = 2$ and $\Delta \ge 3$ this gives $\tnr(2,\Delta) = \frac{\Delta^2+\Delta-4}{2(\Delta-1)}$. For $k \ge 3$,
  \[
    \max\bigl(1,\tfrac{\Delta}{k}\bigr) \le \tnr(k,\Delta) < \Delta, \qquad \tnr(k,\Delta) \le \tmax(k,\Delta) \le \Delta,
  \]
  with $\tmax(k,\Delta) = \Delta$ if and only if $\Delta = k$.
  
- For fixed $k$, as $\Delta \to \infty$,
  \begin{equation}
    \tnr(k,\Delta),\ \tmax(k,\Delta) = \frac{\Delta}{k} + \bigl((k-1)!\bigr)^{-\frac{1}{k-1}}\Delta^{\frac{k-2}{k-1}} + O_k\bigl(\Delta^{\frac{k-3}{k-1}}\bigr).
  \end{equation}
  
- $(k,\Delta) \in \Rreg$ if and only if every maximizer $v^*$ of $\frac{e_{\max}(v)-1}{v-k}$ satisfies $k \mid \Delta v^*$ and $\Delta v^*/k \le \binom{v^*}{k}$. In particular, $(k,\binom{m-1}{k-1}) \in \Rreg$ for all $m \ge k+1$, and $(3,\Delta) \in \Rreg$ whenever $3 \mid \Delta$. For each $k \ge 4$, infinitely many multiples of $k$ lie outside $\Rreg$, starting with $(4,12)$. For fixed $k \ge 3$,
  \[
    \frac{|\{\Delta \in [2,M] : (k,\Delta)\in\Rreg\}|}{M} = \delta(k) + O_k\bigl(M^{-\frac{1}{k-1}}\bigr), \qquad \delta(k) := \frac{1}{k^2}\sum_{a=0}^{k-1}\gcd(k,a) > \frac{1}{k}.
  \]

At $k = 2$, the value $1/\tnr(2,\Delta)$ is exactly the exponent saving $\frac{2(\Delta-1)}{\Delta^2+\Delta-4}$ of \cite[Theorem~1.1]{CDMM2026}; Remark~(rem:graphs) compares this with the lift behind Theorem~(thm:sizeramsey). By~(eq:asymp), $\Delta/\tmax(k,\Delta) = k - O_k(\Delta^{-1/(k-1)})$, which is the factor by which Theorems~(thm:universality) and~(thm:logfree) improve the exponent saving $1/\Delta$ of~\cite{ABM2023}.

**Theorem (Size-Ramsey numbers).** 
Fix integers $k \ge 3$, $\Delta \ge 2$, and $t \ge 2$.

  
- For every real $\theta_2 > \Delta/k$, put
  \[
    s := \max\Bigl(k+1,\ \Bigl\lceil k + \frac{\Delta-1}{\theta_2-\Delta/k}\Bigr\rceil - 1\Bigr), \qquad r_0 := (s-1)\Delta+1, \qquad q := R_t^{(k)}(r_0).
  \]
  There are $C_0,C' \ge 8$ such that for all $n \ge 1$, $N \ge C_0n$, and
  \begin{equation}
    \tilde p \ge \min\Bigl(1,\ \frac{C'N^{k-1/\theta_2}L(N,n)}{\binom{N}{q}}\Bigr),
  \end{equation}
  with probability at least $1 - 2\exp(-2N\ln N)$, the $k$-graph $G^{(k)}_{\mathrm{clique}}(N,q,\tilde p)$ has at most $2\binom{q}{k}\binom{N}{q}\tilde p$ edges and is $(n,\Delta,t)$-partition universal.
  
- There is $C_* = C_*(k,\Delta,t) > 0$ such that for every $n \ge 1$ there is an $(n,\Delta,t)$-partition universal $k$-graph on $O(n)$ vertices with at most $C_*n^{k-1/\tmax(k,\Delta)}(\ln(en))^2$ edges, and with at most $C_*n^{k-1/\tmax(k,\Delta)}$ edges if $(k,\Delta)\in\Rreg$. For every $\varepsilon > 0$ there is also one with $O_\varepsilon(n)$ vertices and $O_\varepsilon(n^{k-k/\Delta+\varepsilon})$ edges. In particular, every $n$-vertex $k$-graph $H$ with $\Delta(H) \le \Delta$ satisfies
  \begin{equation}
    \hat r^{(k)}_t(H) \le n^{k - \frac{k}{\Delta} + o(1)}.
  \end{equation}

Since $\Delta/k < \tmax(k,\Delta)$, the exponent in~(eq:sizeramsey) is strictly smaller than the exponent $k - 1/\tmax(k,\Delta)$ obtained from $\Gk(N,p)$. Proposition~(prop:lowerbound), the standard counting argument (see~\cite{Nenadov2024}), shows that every $(n,\Delta)$-universal $k$-graph has $\Omega(n^{k-k/\Delta})$ edges, so the exponent $k - k/\Delta$ cannot be improved by any partition universality argument.

**Remark (The graph case).** 
Theorem~(thm:sizeramsey)(a) and Lemma~(lem:lift) are stated for $k \ge 3$, but we have not found a step of their proofs that fails at $k = 2$. Theorem~(thm:containers) is applied only at uniformity $r_0 \ge 5$, where its floor reads $1/\theta_2 \le k-1$; at $k = 2$ this holds because $\theta_2 > \Delta/2 \ge 1$. The bound $\mu > 8N\ln N$ in the proof of part~(a) needs only $k-1/\theta_2 > 1$ and $N \ge C_0$ with $C_0$ large, which also holds at $k = 2$. Formally, the same argument therefore gives $\hat r_t(H) \le n^{2-2/\Delta+o(1)}$ for every $n$-vertex graph $H$ with $\Delta(H) \le \Delta$ and $\Delta \ge 3$. This would strictly improve the exponent $2-1/\tnr(2,\Delta)$ of~\cite[Theorem~1.1]{CDMM2026} and match the universality exponent $2-2/\Delta$. Since this goes well beyond~\cite{CDMM2026}, we do not claim it here; the $k = 2$ graph case is carried out separately in the companion note~\cite{Le2026Optimal} (see also the companion-papers paragraph at the end of this section).

### Proof architecture

All container-based results rest on one supersaturation statement, Theorem~(thm:supersat), strong enough to feed the Campos--Cheng container lemma~\cite{CamposCheng2026}. Applied to the hypergraph of copies of $H$, this lemma returns containers $X$, each with a family $\cY$ of partial copies of $H$ that covers every copy of $H$ in $X$ and has small weight. We need such an $X$ to be close to $F$-free. Equivalently, if $X$ is far from $F$-free, some copy of $H$ in $X$ must avoid every member of $\cY$.

For graphs, Campos, Dahia, Marciano, and Mota~\cite[Lemma~1.6]{CDMM2026} prove this with Szemer\'edi's graph regularity lemma and a one-step induction over neighbourhoods. For $k \ge 3$ this does not carry over, because hypergraph regularity is a hierarchy of levels with densities of very different sizes. We instead work inside a regular complex given by the R\"odl--Schacht regularity lemma~\cite{RodlSchacht2007} and the counting and extension lemmas of Cooley, Fountoulakis, K\"uhn, and Osthus (CFKO)~\cite{CFKO2009}, and embed $H$ one vertex at a time, discarding at each step only the extensions that complete a member of $\cY$.

A short weight computation (Lemma~(lem:weight)) shows that, for every $\theta \ge \frac1{k-1}$, the covers produced by the container lemma satisfy the count hypothesis of Theorem~(thm:supersat); this gives Theorem~(thm:containers). Containers for the $H$-free colour classes, which are close to $K_{r_*}^{(k)}$-free, together with a Ramsey--Tur\'an count (Lemma~(lem:ramseyturan)), then give Theorems~(thm:universality) and~(thm:logfree). Theorem~(thm:extremal), proved by a degree-variance swap (Lemma~(lem:swap)), evaluates $\tmax$ and characterizes $\Rreg$; this is what lets Lemma~(lem:peeling) split off the extremal pieces as bounded components. Proposition~(prop:lowerbound) is an independent counting bound.

For Theorem~(thm:sizeramsey) the host is a union of random $q$-cliques, as in~\cite{DP2025,CDMM2026}. Each $q$-clique carries a monochromatic $r_0$-clique, and these monochromatic $r_0$-sets form an auxiliary $r_0$-graph for each colour. We lift the target $H$ to a sparse $r_0$-partite $r_0$-graph $H^{(r_0)}$ whose edges are padded dense blocks of $H$, and we embed $H^{(r_0)}$ into the auxiliary $r_0$-graph. At uniformity $r_0$, the containers only need to be close to edgeless.

**Companion papers and shared material..** 
This note shares core proof machinery with our companion note~\cite{Le2026Optimal}, which carries out the optimal-exponent partition universality and size-Ramsey argument including the graph case $k = 2$ (yielding $n^{4/3+o(1)}$ for cubic graphs). Specifically, the following components are shared between the two notes: the dense-block lift (Lemma~(lem:lift)), the CFKO three-shell avoiding embedding and supersaturation argument (Proposition~(prop:embedding) and Theorem~(thm:supersat)), the Campos--Cheng weight-to-count container lemma and resulting container theorem (Lemma~(lem:weight) and Theorem~(thm:containers)), the random $q$-clique percolation proof (Theorem~(thm:sizeramsey)), and the counting lower bound (Proposition~(prop:lowerbound)). For complementary spanning $1$-density universality results using a $\delta$-free cover-probability inequality rather than $\mk$-density containers for linear-sized targets, see~\cite{Le2026OneDensity} for graphs and~\cite{Le2026Spanning} for $k$-uniform hypergraphs.

## Avoiding embeddings in dense \texorpdfstring{$k$
{k}-graphs}

### Complexes

We follow~\cite{CFKO2009}. A *$k$-complex* $\cJ$ is a downward-closed family of subsets of $V(\cJ)$ with sizes in $\{2,\dots,k\}$. We write $E_i(\cJ)$ for its $i$-sets, $e_i(\cJ) := |E_i(\cJ)|$, and $|\cJ| := |V(\cJ)|$. Distances and components in $\cJ$ are those of its $2$-level. For a $k$-graph $H$, the complex $\partial H$ consists of all sets of size $2,\dots,k$ contained in an edge. Every vertex lies in at most $\Delta(H)2^{k-1}$ sets of $\partial H$.

For $U \subseteq V(H)$, the complex $(\partial H)[U]$ is the *induced* subcomplex, consisting of the sets of $\partial H$ contained in $U$. It keeps lower faces of edges that leave $U$, but its top level is exactly $E(H[U])$, and $((\partial H)[U])[W] = (\partial H)[W]$ for $W \subseteq U$. We track $(\partial H)[U]$ rather than $\partial(H[U])$ for two reasons. When a new vertex $h$ completes an edge $e$, all lower faces of $e\setminus\{h\}$ are then already embedded in $\cG$, which is what the extension lemmas require. And the identity above makes restriction to subsets well defined, which gives~(eq:hereditary) below.

A $(k,\ell)$-complex $\cG$ on disjoint classes $W_1,\dots,W_\ell$ of size $s'$ is *$(\mathbf d,\delta_k,\delta,r)$-regular*, with $\mathbf d = (d_k,\dots,d_2)$, if its $2$-level is $(d_2,\delta)$-regular, its $i$-level is $(d_i,\delta,1)$-regular with respect to its $(i-1)$-level for $3 \le i \le k-1$, and its $k$-level is $(d_k,\delta_k,r)$-regular with respect to its $(k-1)$-level. These conditions are imposed on every $i$-tuple of classes carrying positive density, as in~\cite{CFKO2009}. If $\psi\colon V(H) \to [\ell]$ and $\cG$ has an $i$-set across $W_{\psi(S)}$ whenever $S \in E_i(\partial H)$, we say that $\cG$ *respects* $\partial H$. For a complex $\cJ$ respecting the partition, $|\cJ|_\cG$ denotes the number of partition-respecting copies of $\cJ$ in $\cG$.

For a family $\cY$ of nonempty sets of $k$-sets and $Y \in \cY$, let $G_Y$ be the $k$-graph with edge set $Y$ and no isolated vertices. Let $\cY_{y,\kappa}$ consist of those $Y$ for which $G_Y$ has $y$ vertices and $2(G_Y)$ has $\kappa$ components; this is empty unless $y \ge k\kappa$. An embedding $\phi$ of $H$ is *$\cY$-avoiding* if no $Y \in \cY$ satisfies $Y \subseteq \phi(E(H))$. For $U \subseteq V(H)$, let $\Phi_\cY(U)$ be the set of injective, partition-respecting complex embeddings $\varphi\colon (\partial H)[U] \to \cG$ with $Y \not\subseteq \varphi(E(H[U]))$ for all $Y \in \cY$, and put $\sigma(U) := |\Phi_\cY(U)|$ with $\sigma(\emptyset) = 1$. Since $\varphi|_W(E(H[W])) \subseteq \varphi(E(H[U]))$, we have the *hereditary restriction* property
\begin{equation}
  \varphi \in \Phi_\cY(U),\ W \subseteq U \implies \varphi|_W \in \Phi_\cY(W).
\end{equation}

The count $\sigma$ has to be controlled vertex by vertex. One cannot count all embeddings by the CFKO counting lemma and subtract the copies containing a member of $\cY$ at the end. Already for $y = k$ and $\kappa = 1$, the hypothesis allows $|\cY_{k,1}|$ of order $(s')^k$, and a global union bound over the $\Theta(s')$ edges of $H$ loses a factor $\Theta(s')$. If we add one vertex $h$ at a time, then every newly completed $Y$ has a vertex pinned at $\varphi(h)$, and this cancels exactly one factor of $s'$ (see~(eq:badsum)).

### The avoiding embedding proposition

**Proposition.** 
Let $k \ge 3$, $\Delta \ge 2$, $\ell \ge k$, put $\Dcx := \Delta 2^k$, and let $d_k \in (0,1]$ and $\alpha' \in (0, \frac{1}{4\Dcx^5}]$ with $1/d_k \in \mathbb{N}$. Suppose that $1/d_i \in \mathbb{N}$ for $2 \le i \le k-1$, and that
\[
  1/s_0 \ll 1/r,\ \delta \ll \min\{\delta_k, d_2,\dots,d_{k-1}\} \le \delta_k \ll \alpha' \ll d_k,\ 1/\Dcx,\ 1/\ell,\ 1/k.
\]
Put $\bmin := (1-\alpha')d_k^\Delta\prod_{i=2}^{k-1}d_i^{\Delta\binom{k-1}{i-1}}$, and suppose that
\[
  c \le \frac{\alpha'}{8}\bmin, \qquad \varepsilon_* \le \min\Bigl(\frac{\alpha'}{6},\ \Bigl(\frac{\bmin}{2(k-1)\Delta}\Bigr)^{k/(k-1)}\Bigr), \qquad s_0 \ge \frac{1}{\bmin}.
\]
Let $s' \ge s_0$, let $\cG$ be a $(\mathbf d,\delta_k,\delta,r)$-regular $(k,\ell)$-complex on classes of size $s'$, and let $H$ be a $k$-graph with $v(H) \le cs'$ and $\Delta(H) \le \Delta$ such that $\cG$ respects $\partial H$ via some $\psi$. Let $\cY$ satisfy
\begin{equation}
  |\cY_{y,\kappa}| \le (\varepsilon_*s')^{y-\kappa+1} \qquad \text{for all } y,\kappa \ge 1.
\end{equation}
Then for every $U \subseteq V(H)$ and $h \in U$,
\begin{equation}
  \sigma(U) \ge (1-\alpha')\,s'\Bigl(\prod_{i=2}^k d_i^{\,e_i((\partial H)[U]) - e_i((\partial H)[U\setminus\{h\}])}\Bigr)\,\sigma(U\setminus\{h\}).
\end{equation}
In particular, $\sigma(V(H)) \ge (\bmin s')^{v(H)} \ge 1$, so $H$ has a $\cY$-avoiding embedding into the top level of $\cG$.

**Proof.** 
We may discard every $Y$ that is not contained in $E_k(\cG)$. This only decreases $|\cY_{y,\kappa}|$ and does not change any $\Phi_\cY(U)$. Put $\beta := \alpha'/16$, write $P := \prod_{i=2}^k d_i$, and set
\[
  \varepsilon_k := \min\Bigl(\Bigl(\frac{\alpha'}{12}\Bigr)^2,\ \frac{d_k^{2\Dcx^3}}{100}\Bigr), \qquad
  \varepsilon_{k-1} := \min\Bigl(\varepsilon_k^{5/2},\ \frac{d_k^{4\Dcx^4}}{4},\ \frac{P^{4(2\Dcx^4+\Dcx^2)}}{256},\ \frac{P^{20\Dcx^2}}{2^{20}}\Bigr).
\]

The hierarchy allows us to apply the CFKO counting, extension, dense counting, and dense extension lemmas~\cite{CFKO2009} to induced subcomplexes on at most $\Dcx^5$ vertices with error parameters $\beta,\varepsilon_k,\varepsilon_{k-1},\alpha'$. Adding a vertex $w$ to a set $S$ creates at most $\Delta\binom{k-1}{i-1}$ new $i$-sets for $i < k$ and at most $\Delta$ new $k$-sets, so
\begin{equation}
  (1-\alpha')\prod_{i=2}^k d_i^{\,e_i((\partial H)[S\cup\{w\}]) - e_i((\partial H)[S])} \ge \bmin.
\end{equation}

We prove~(eq:step) by strong induction on $|U|$. Fix $U$ and $h \in U$, put $U' := U \setminus\{h\}$, $J := (\partial H)[U]$, and $J_h := (\partial H)[U'] = J - h$. For induced subcomplexes $J_1 \subseteq J_2$ of $J$ and a copy $H_1$ of $J_1$ in $\cG$, let $|H_1 \to J_2|$ be the number of copies of $J_2$ extending $H_1$, and let $|H_1 \to_\cY J_2|$ be the number of extensions lying in $\Phi_\cY(V(J_2))$. The expected count is
\begin{equation}
  \overline{|J_1\to J_2|} := (s')^{|J_2|-|J_1|}\prod_{i=2}^k d_i^{\,e_i(J_2)-e_i(J_1)}.
\end{equation}

Let $\cE_{\mathrm{all}}(U)$ be the set of embeddings $\varphi$ of $J$ with $\varphi|_{U'} \in \Phi_\cY(U')$, and let $\cE_{\mathrm{bad}}(U) := \cE_{\mathrm{all}}(U) \setminus \Phi_\cY(U)$. Injectivity excludes at most $v(H) \le cs' \le \frac{\alpha'}{8}\bmin s'$ images for $h$. Let $\cC$ be the component of $J$ containing $h$, put $\cC_h := \cC - h$, and let $\cD := J - \cC$.

*Case $|\cC| = 1$.* Then $h$ is isolated in $J$, no new face is created, $\cE_{\mathrm{bad}}(U) = \emptyset$, and~(eq:step) follows from excluding at most $cs'$ vertices.

*Case $2 \le |\cC| < \Dcx^5$.* Let $\Atyp(\cC_h)$ be the set of copies $C_h$ of $\cC_h$ with $|C_h \to \cC| \ne (1\pm\beta)\overline{|\cC_h\to\cC|}$, in the notation of~(eq:expected). By the counting and extension lemmas, $|\Atyp(\cC_h)| \le \beta|\cC_h|_\cG$ and $|\cC_h|_\cG \le (1+\beta)(s')^{|\cC_h|}\prod_i d_i^{e_i(\cC_h)}$. By~(eq:hereditary), restricting to $(V(\cC_h), V(\cD))$ injects the set of $\varphi' \in \Phi_\cY(U')$ with $\varphi'|_{V(\cC_h)} \in \Atyp(\cC_h)$ into $\Atyp(\cC_h)\times\Phi_\cY(V(\cD))$.

Applying~(eq:step) a total of $|\cC_h|$ times from $V(\cD)$ up to $U'$ shows that at most $3\beta\sigma(U')$ such $\varphi'$ exist. Every other $\varphi'$ has at least $(1-\beta)\overline{|\cC_h\to\cC|} - cs'$ extensions, and $cs' \le \frac{\alpha'}{8}\overline{|\cC_h\to\cC|}$. Hence
\begin{equation}
  |\cE_{\mathrm{all}}(U)| \ge \Bigl(1-\frac{3\alpha'}{8}\Bigr)s'\Bigl(\prod_{i=2}^kd_i^{e_i(J)-e_i(J_h)}\Bigr)\sigma(U').
\end{equation}

This one-way injection is all we use: $\sigma$ does not factor over components, since a copy of $\cC$ on an edge $e_1$ and a disjoint copy of $\cD$ on an edge $e_2$ each avoid $Y = \{e_1,e_2\}$, but their union does not.

*Case $|\cC| \ge \Dcx^5$.* Now $\cC$ is too large for the counting lemmas, and we localize to the first three shells around $h$.

The extensions of $h$ depend only on its neighbourhood (distance $1$). To compare the number of avoiding extensions of a copy of the neighbourhood with the total count $\sigma(U')$, we must decouple it from the rest of $J_h$.

The vertices at distance $2$ act as a buffer: the neighbourhood and the shell at distance $3$ are vertex-disjoint and share no faces, so the rest of the embedding interacts with the neighbourhood only through the shell at distance $3$. We measure this interaction only on the lower levels $2,\dots,k-1$ of the shells. There the dense extension lemma applies with error $\varepsilon_{k-1} \ll \varepsilon_k, d_k$, which avoids the top-level hierarchy at the cost of a bounded factor $d_k^{-\Dcx^3}$ absorbed by $\varepsilon_k$.

Since the $2$-level has maximum degree below $\Dcx$, the component $\cC$ has vertices at every distance $1,2,3,4$ from $h$. Let $\cN_h$ and $\cN_h^*$ be the subcomplexes of $J$ induced by the vertices at distance $1$ and $3$, respectively, from $h$. Let $\cB := J[\{h\}\cup V(\cN_h)]$, let $\cF$ be induced by distances $1,2,3$, and put
\[
  J_h^- := J_h - \cN_h, \qquad J_h^* := J_h - (\cF - \cN_h^*), \qquad J_h' := J_h^* - \cN_h^*.
\]
Figure~(fig:shells) shows these subcomplexes by distance from $h$.

\begin{figure}[tbp]
\centering
\begin{tikzpicture}[x=2.2cm, y=1cm, cell/.style={draw=blue!45!black, rounded corners, minimum width=2.0cm, minimum height=0.8cm, align=center, font=\footnotesize}, br/.style={decorate, decoration={brace, amplitude=4pt}, thick, blue!45!black}, lab/.style={font=\footnotesize}]
  \node[cell] (c0) at (0,0) {$h$};
  \node[cell] (c1) at (1,0) {distance $1$\\$\cN_h$};
  \node[cell] (c2) at (2,0) {distance $2$};
  \node[cell] (c3) at (3,0) {distance $3$\\$\cN_h^*$};
  \node[cell] (c4) at (4,0) {distance $\ge4$};
  \draw[br] (1.55,0.5) -- (4.45,0.5) node[lab, midway, above=4pt] {$J_h^-$};
  \draw[br] (2.55,1.15) -- (4.45,1.15) node[lab, midway, above=4pt] {$J_h^*$};
  \draw[br] (3.55,1.8) -- (4.45,1.8) node[lab, midway, above=4pt] {$J_h'$};
  \draw[br] (1.45,-0.5) -- (-0.45,-0.5) node[lab, midway, below=4pt] {$\cB$};
  \draw[br] (3.45,-1.15) -- (0.55,-1.15) node[lab, midway, below=4pt] {$\cF$};
\end{tikzpicture}
\caption{The subcomplexes of $J$ used when $|\cC|\ge\Dcx^5$, grouped by $2$-level distance from $h$. Each is induced on the vertices under its brace, and $J_h = J - h$ consists of all cells except $h$.}
\end{figure}

No face of $J$ joins vertices whose distances from $h$ differ by at least $2$. Hence $e_i(J)-e_i(J_h) = e_i(\cB)-e_i(\cN_h)$ and $e_i(J_h) = e_i(J_h^*)+e_i(\cF)-e_i(\cN_h^*)$, and $J_h^*$ and $J_h'$ differ from $J_h^-$ by at most $\Dcx^2$ and $2\Dcx^3$ vertices.

Let $\cT$ be the set of copies $N_h$ of $\cN_h$ with $|N_h\to\cB| = (1\pm\varepsilon_k)\overline{|\cN_h\to\cB|}$. All but $\varepsilon_k|\cN_h|_\cG$ copies lie in $\cT$. Call a pair $(N_h,N_h^*)$ *useful* if the two copies are disjoint and the number of extensions of $N_h \cup N_h^*$ to the lower levels of $\cF$ is within a factor $1\pm\varepsilon_{k-1}$ of its expectation. By the dense counting and extension lemmas, at most $2\sqrt{\varepsilon_{k-1}}|\cN_h|_\cG|\cN_h^*|_\cG$ pairs are not useful.

By Markov's inequality, the set $\cU$ of copies $N_h$ with at most $2\varepsilon_{k-1}^{1/4}|\cN_h^*|_\cG$ non-useful partners contains all but $\varepsilon_{k-1}^{1/4}|\cN_h|_\cG$ copies. For $N_h \in \cU$, we use~(eq:hereditary) on $V(J_h^*)$ and $V(J_h')$, ignoring $\cY$ inside $\cF$. Splitting the sum over $N_h^*$ into useful and non-useful partners gives
\[
  |N_h\to_\cY J_h| \le \sum_{N_h^*}|N_h\cup N_h^*\to\cF|\,|N_h^*\to_\cY J_h^*|.
\]
For useful partners, $|N_h\cup N_h^*\to\cF| \le 2d_k^{-\Dcx^3}\overline{|\cN_h\cup\cN_h^*\to\cF|}$. For the others we use the trivial bounds $(s')^{|\cF|-|\cN_h|-|\cN_h^*|}$ and $\sigma(V(J_h'))$. Telescoping~(eq:step) from $V(J_h^*)$ and $V(J_h')$ up to $U'$ gives the first bound in~(eq:Nhbounds) below.

For $N_h \notin \cU$, we use~(eq:hereditary) only once: an extension of $N_h$ to $J_h$ restricts to an element of $\Phi_\cY(V(J_h^-))$, so $|N_h\to_\cY J_h| \le \sigma(V(J_h^-))$. The complex $\cN_h$ has at most $\Dcx$ vertices, each lying in at most $\Dcx$ faces per level. Telescoping~(eq:step) over these vertices from $V(J_h^-)$ up to $U'$, and comparing with $|\cN_h|_\cG \le (1+\beta)(s')^{|\cN_h|}\prod_i d_i^{e_i(\cN_h)}$, gives the second bound in
\begin{equation}
  |N_h\to_\cY J_h| \le
  \begin{cases}
    \dfrac{10\,\sigma(U')}{d_k^{\Dcx^3}\,|\cN_h|_\cG} & \text{if } N_h \in \cU,\\[3.5ex]
    \dfrac{2\,\sigma(U')}{(\prod_i d_i)^{\Dcx^2}\,|\cN_h|_\cG} & \text{if } N_h \notin \cU.
  \end{cases}
\end{equation}
By the choice of $\varepsilon_k$ and $\varepsilon_{k-1}$, it follows that $\sum_{N_h\notin\cT}|N_h\to_\cY J_h| \le 2\sqrt{\varepsilon_k}\,\sigma(U')$. Each remaining $\varphi'$ has at least $(1-\varepsilon_k)\overline{|\cN_h\to\cB|}-cs'$ extensions, so~(eq:allbound) holds in this case too.

*Bad extensions.* In the last two cases, each $\varphi \in \cE_{\mathrm{bad}}(U)$ completes some $Y \in \cY_{y,\kappa}$ with $\varphi(h) \in V(G_Y)$. Put $W := \varphi^{-1}(V(G_Y))\setminus\{h\}$, so $|W| = y-1$. We specify $\varphi$ on $W \cup\{h\}$ as follows: choose the vertex $\varphi(h)$ of $G_Y$ (at most $y$ ways), choose preimages of one root in each of the other $\kappa-1$ components of $2(G_Y)$ (at most $(s')^{\kappa-1}$ ways), and fix the remaining $y-\kappa$ preimages by breadth-first search in $2(H)$ (at most $((k-1)\Delta)^{y-\kappa}$ ways).

By~(eq:hereditary) and $y-1$ applications of~(eq:step) and~(eq:betamin), each such choice has at most $\sigma(U'\setminus W) \le (\bmin s')^{1-y}\sigma(U')$ extensions. By~(eq:Ycount), the powers of $s'$ combine to $(s')^{(y-\kappa+1)+(\kappa-1)+(1-y)} = s'$. Using $y-\kappa \ge \frac{k-1}{k}y$, $\varepsilon_*^{(k-1)/k}(k-1)\Delta/\bmin \le \frac12$, and $\sum_{y\ge3}y^22^{-y} = \frac92$, we obtain
\begin{equation}
\begin{split}
  |\cE_{\mathrm{bad}}(U)| &\le s'\sigma(U')\sum_{y\ge k}\sum_{\kappa=1}^{\lfloor y/k\rfloor} y\,\varepsilon_*^{y-\kappa+1}\bigl((k-1)\Delta\bigr)^{y-\kappa}\bmin^{1-y} \\
  &\le \frac{3\varepsilon_*}{2}\bmin s'\sigma(U') \le \frac{\alpha'}{4}\,s'\Bigl(\prod_{i}d_i^{e_i(J)-e_i(J_h)}\Bigr)\sigma(U').
\end{split}
\end{equation}
Subtracting~(eq:badsum) from~(eq:allbound) and using $1-\frac{3\alpha'}{8}-\frac{\alpha'}{4} > 1-\alpha'$ proves~(eq:step).

### Supersaturation for avoiding embeddings

**Theorem.** 
For all integers $k \ge 3$ and $\Delta \ge 2$, every $\alpha \in (0,1)$, and every $k$-graph $F$, there is $C_1 = C_1(k,\Delta,\alpha,F) \ge 2$ such that the following holds for all $n \ge 0$ and $N \ge C_1n$. Let $X$ be an $N$-vertex $k$-graph that is $\alpha\binom{N}{k}$-far from $F$-free, let $H \subseteq F[n]$ satisfy $v(H) \le n$ and $\Delta(H) \le \Delta$, and let $\cY$ be a family of sets of edges of $X$ with $|\cY_{y,\kappa}| \le n^{y-\kappa+1}$ for all $y,\kappa\ge1$. Then there is a $\cY$-avoiding embedding $H \to X$.

For graphs, one finds a copy of $F$ in the reduced graph of a regular partition and embeds $H$ into the corresponding dense regular pairs. For $k \ge 3$, choosing clusters is not enough: each pair of clusters splits into $1/d_2$ cells at level $2$, and the dense part of $X$ may live on a structured selection of cells.

For example, colour $\binom{[N]}{2}$ randomly with $t_2$ colours, fix a random set $S \subseteq \mathbb{Z}/t_2\mathbb{Z}$ with $|S| = \alpha t_2$, and put $\{u,v,w\}$ in a $3$-graph $X_{\mathrm{mod}}$ when the colours of its three pairs sum into $S$. Then $X_{\mathrm{mod}}$ is $\Omega(\alpha)$-far from $K_4^{(3)}$-free. A triad of cells has density $1$ in $X_{\mathrm{mod}}$ if its three colours sum into $S$ and $0$ otherwise, so selecting cells blindly misses the dense triads. Since $t_2$ can be taken arbitrarily large, independently of $\alpha$ and of the top-level regularity parameter, the cell density $d_2 = O(1/t_2)$ can lie far below that parameter.

We therefore start from an actual copy $\varphi_0$ of $F$ in the cleaned $k$-graph and build the complex around it. A second problem arises when two vertices of $F$ fall into the same cluster and have a common neighbour: their images can lie in different cells of the same pair of clusters. Splitting every cluster into $f = v(F)$ sub-clusters, one for each vertex of $F$, removes this collision.

**Proof (Proof of Theorem~(thm:supersat)).** 
The cases $n = 0$ and $e(F) = 0$ are trivial, so let $e(F) \ge 1$, label $V(F) = [f]$ with $f := v(F) \ge k$, and put $d_{k,0} := \alpha/4$ and $d_k := 1/\lceil 8/\alpha\rceil$. Choose $\alpha'$ and $\delta_k^{\mathrm{emb}}$ as required by Proposition~(prop:embedding) with $\ell = f$, and put
\[
  \delta_k^{\mathrm{reg}} := \min\Bigl(\frac{\delta_k^{\mathrm{emb}}}{4(2f)^k},\ \frac{\alpha}{16k!}\Bigr), \qquad \tilde\delta_k := 2(2f)^k\delta_k^{\mathrm{reg}} \le \tfrac12\delta_k^{\mathrm{emb}}.
\]

For each density vector $\mathbf a = (a_1,\dots,a_{k-1})$ with $d_i = 1/a_i$, choose $r(\mathbf a)$ and $\delta^{\mathrm{emb}}(\mathbf a)$ valid for Proposition~(prop:embedding) and for the dense counting lemma with error $\frac13$, and put
\[
  \delta^{\mathrm{reg}}(\mathbf a) := \frac{\delta^{\mathrm{emb}}(\mathbf a)}{2(2f)^k}.
\]
Let $(T_0,m_0)$ be given by the R\"odl--Schacht regularity lemma~\cite{RodlSchacht2007} for these functions. With all densities at least $1/T_0$, define $\bmin^*$, $c$, and $\varepsilon_*$ as in Proposition~(prop:embedding). Choose $s_0^*$ valid for Proposition~(prop:embedding) for every $\mathbf a \in [T_0]^{k-1}$ and so large that
\begin{equation}
  s_0^* \ge 2f \qquad\text{and}\qquad s_0^* \ge \frac{r(\mathbf a)\,k}{\tilde\delta_k^3\prod_{i=2}^{k-1}a_i^{-\binom ki}} \quad\text{for all } \mathbf a \in [T_0]^{k-1},
\end{equation}
and set
\[
  C_1 := \max\Bigl(2,\ \tfrac{8kT_0!}{\alpha},\ m_0+T_0!,\ 2k^2,\ 4fT_0s_0^*,\ \tfrac{4fT_0}{\min(c,\varepsilon_*)}\Bigr).
\]

*Cleaning.* Delete fewer than $T_0!$ vertices so that the remaining order is divisible by $T_0!$, and apply the regularity lemma to obtain a vector $\mathbf a$ and an equitable partition with clusters of size $s \ge N/(2T_0)$ with respect to which $X$ is regular. Write $\delta := \delta^{\mathrm{reg}}(\mathbf a)$, $r := r(\mathbf a)$, and $d_i := 1/a_i$. Delete the edges meeting the removed vertices, the non-transversal edges, the edges in irregular polyads, and the edges in polyads of relative density below $d_{k,0}$. This removes fewer than $\frac{5\alpha}{8}\binom{N}{k}$ edges. Since $X$ is $\alpha\binom{N}{k}$-far from $F$-free, the resulting $X'$ contains a copy $\varphi_0\colon[f]\to V(X')$ of $F$ whose edges are transversal.

*Sub-cluster extraction.* Put $s' := \lfloor s/f\rfloor \ge N/(4fT_0) \ge s_0^*$, so that $n \le \min(c,\varepsilon_*)s'$. Split each cluster into $f$ parts of size $s'$ separating the vertices of $\varphi_0([f])$ in it, and let $W_u$ be the part containing $\varphi_0(u)$. On $W_1,\dots,W_f$, take the polyads of $\varphi_0(S)$ for $S \in E_j(\partial F)$ with $j < k$. For $e \in E(F)$, take the edges of $X'$ in the top-level cliques over $W_e$, and let $d_e^{\mathrm{orig}} \ge d_{k,0} = \alpha/4$ be the relative density of $X'$ on the polyad of $\varphi_0(e)$.

Restricting to sub-clusters of relative size $1/f$ multiplies each regularity parameter by at most $2(2f)^k$. Indeed, by dense counting with error $\frac13$, the sub-cluster cliques form at least a $(2(2f)^k)^{-1}$ fraction of the original ones. The factor does not compound across levels. So with $\tilde\delta := 2(2f)^k\delta$ we get $(d_j,\tilde\delta,1)$-regularity for $2 \le j<k$, and $(d_e^{\mathrm{orig}}, \tilde\delta_k, r)$-regularity on the top level.

*Slicing.* Proposition~(prop:embedding) needs a regular complex with one common top-level density $d_k$, where $1/d_k\in\mathbb N$, on every edge of $F$. The cleaned polyads have different densities $d_e^{\mathrm{orig}}\ge\alpha/4$, so we thin each one independently down to $d_k$. Keep each top-level edge over $e \in E(F)$ independently with probability $d_k/d_e^{\mathrm{orig}} \le \frac12$. Fix $e$ and an $r$-tuple $\mathbf Q$ of $(k-1)$-graphs whose $K := |\cK_k(\mathbf Q)|$ cliques form at least a $\delta_k^{\mathrm{emb}}$ fraction of the cliques over $W_e$. The number of edges of $X'$ on these cliques is $(d_e^{\mathrm{orig}}\pm\tilde\delta_k)K$, so the expected number of retained edges is $(d_k \pm \frac12\tilde\delta_k)K$. By dense counting,
\[
  K \ge 2\tilde\delta_k\cdot\tfrac23(s')^k\prod_{i=2}^{k-1}d_i^{\binom ki}.
\]
The two-sided Hoeffding inequality therefore bounds the deviation of the retained count from its mean by $\tilde\delta_kK$, except with probability at most
\[
  2\exp\Bigl(-\tfrac83\,\tilde\delta_k^3(s')^k\prod_{i=2}^{k-1}d_i^{\binom ki}\Bigr).
\]
Outside this event the retained relative density is $d_k \pm \frac32\tilde\delta_k$, and $\frac32\tilde\delta_k < \delta_k^{\mathrm{emb}}$.

There are at most $2^{rk(s')^{k-1}}$ tuples $\mathbf Q$ and $e(F) < 2^f$ edges $e$. By~(eq:s0star), the exponent above is at least $\frac83rk(s')^{k-1}$, so, using $s' \ge 2f \ge 6$, a union bound gives failure probability at most
\[
  4\cdot2^f\exp\Bigl(\bigl(\ln2-\tfrac83\bigr)rk(s')^{k-1}\Bigr) < 1.
\] Fix an outcome $\cG$ outside all failure events. It is a $(\mathbf d,\delta_k^{\mathrm{emb}},\tilde\delta,r)$-regular $(k,f)$-complex with $E_k(\cG) \subseteq E(X)$. It respects $\partial H$ via the homomorphism $H \to F$, and~(eq:Ycount) holds because $n \le \varepsilon_*s'$. Proposition~(prop:embedding) gives the required embedding.

## Containers for linear-sized \texorpdfstring{$k$
{k}-graphs}

For a family $\cY$ of nonempty sets and $q_0 > 0$, let $w_{q_0}(\cY) := \sum_{Y\in\cY}q_0^{|Y|}$. A family $\cY$ *covers all copies of $H$ in $X$* if no embedding $H\to X$ is $\cY$-avoiding. The Campos--Cheng lemma produces covers of small weight, and Lemma~(lem:weight) converts small weight into the count hypothesis of Theorem~(thm:supersat).

Two scaling issues govern the conversion. First, the weight bound $\delta q_0N^k$ controls $|\cY_{y,\kappa}|$ only at the host scale $(N/C_1)^{y-\kappa+1}$, not at the scale $n^{y-\kappa+1}$ of the target. This matters when $n \ll N$, as in the proof of Theorem~(thm:logfree), where $n = O(1)$. We therefore pad $H$ with isolated vertices to exactly $n' := \lfloor N/C_1\rfloor$ vertices, raising the target to the host scale. Second, a member $Y$ whose $2$-section has $\kappa$ components costs an extra factor $q_0^{\kappa-1}$. With $q_0 \approx N^{-1/\theta}$, this factor stays at least $(n')^{-(k-1)(\kappa-1)}$, the slack from the $\kappa-1$ extra components (each contributing $k$ base vertices minus one free root), exactly when $1/\theta \le k-1$.

**Lemma.** 
Fix $k \ge 3$, $\Delta \ge 2$, a $k$-graph $F$, and $\alpha\in(0,1)$. Let $C_1$ be as in Theorem~(thm:supersat), and put $\delta := (2C_1)^{-k}$ and $C_{\mathrm{wt}} := (2C_1)^{k-1}$. Let $\theta \ge \frac{1}{k-1}$, $n \ge 1$, $N \ge C_1n$, and let $H \subseteq F[n]$ satisfy $v(H)\le n$, $\Delta(H)\le\Delta$, and $\mk(H)\le\theta$. Let $q_0 \ge C_{\mathrm{wt}}N^{-1/\theta}$, let $X$ be an $N$-vertex $k$-graph, and let $\cY$ cover all copies of $H$ in $X$. If $w_{q_0}(\cY) \le \delta q_0N^k$, then $X$ is $\alpha\binom Nk$-close to $F$-free.

**Proof.** 
If $e(H) = 0$, the hypothesis is vacuous. Otherwise put $n' := \lfloor N/C_1\rfloor$, so that $C_1n' \le N < 2C_1n'$, and add $n'-v(H)$ isolated vertices to $H$. This does not change $\Delta$, $\mk$, or $\cY$-coverage, and it keeps $H \subseteq F[n']$. We may discard every $Y$ that is not contained in the edge image of some copy of $H$. Then each $G_Y$ is isomorphic to a subgraph of $H$, and $w_{q_0}(\cY) < q_0(n')^k$.

Fix $y,\kappa$ with $\cY_{y,\kappa} \ne \emptyset$, so that $y-\kappa+1 \ge k$. If $q_0 \ge 1$, then $|\cY_{y,\kappa}| < (n')^k \le (n')^{y-\kappa+1}$. Suppose $q_0 < 1$, and let $G_Y$ have components with $y_i$ vertices and $m_i$ edges. Breadth-first search gives $y_i - k \le (k-1)(m_i-1)$. Since $\mk(H)\le\theta$, we also have $m_i-1 \le \theta(y_i-k)$. Each edge of a component beyond the first adds at most $k-1$ new vertices, and each new vertex costs a factor $N/n' < 2C_1$, so $C_{\mathrm{wt}}^{m_i-1} = (2C_1)^{(k-1)(m_i-1)} \ge (N/n')^{y_i-k}$. Multiplying over the components and using the floor $\theta\ge\frac1{k-1}$, we get
\[
  q_0^{|Y|-\kappa} \ge \prod_i C_{\mathrm{wt}}^{m_i-1}N^{-(y_i-k)} \ge (n')^{-(y-k\kappa)}, \qquad q_0 > (n')^{-(k-1)},
\]
and therefore $q_0^{|Y|-1} \ge (n')^{-(y-\kappa-k+1)}$.
Comparing with $w_{q_0}(\cY_{y,\kappa}) < q_0(n')^k$ gives $|\cY_{y,\kappa}| < (n')^{y-\kappa+1}$.

If $X$ were $\alpha\binom Nk$-far from $F$-free, Theorem~(thm:supersat) (with $n'$ in place of $n$) would give a $\cY$-avoiding copy of the padded $H$, which is impossible.

**Proof (Proof of Theorem~(thm:containers)).** 
Let $C_1,\delta,C_{\mathrm{wt}}$ be as in Lemma~(lem:weight). Put $A_1 := 1024kC_{\mathrm{wt}}/(\delta k!)$ and $C := \lceil(1+\ln\Delta)\max(C_1,8,kA_1,e\Delta)\rceil$. If $e(H) = 0$, take $\cS = \emptyset$. If $e(H) = 1$, the only $H$-free $k$-graph is empty, so take $\cS = \{\emptyset\}$. Suppose $\rho := e(H) \ge 2$. Let $\cH_H$ be the $\rho$-uniform hypergraph on $E(K_N^{(k)})$ whose edges are the edge sets of copies of $H$, and put $M := \binom Nk$ and $q_0 := C_{\mathrm{wt}}N^{-1/\theta}$.

If $q_0 \ge \delta$, take $\cS$ to be all independent sets of $\cH_H$ and $X_S := ([N],S)$. Property~(c) then follows from Theorem~(thm:supersat) with $\cY = \emptyset$, and $|S| \le M < A_1N^{k-1/\theta}L(N,H)$.

If $q_0 < \delta$, apply the Campos--Cheng container lemma~\cite{CamposCheng2026} to $\cH_H$ at $(q_0,\delta)$. We use \cite[Theorem~A.1]{CamposCheng2026} when $\rho \le (\ln N)\ln(e\rho)$ and \cite[Theorem~1.1]{CamposCheng2026} otherwise. The lemma gives fingerprints $S \subseteq I \subseteq g(S)$ for every independent set $I$. For each container $K = g(S)$ it also gives a cover $\cY$ of $\cH_H[K]$ with $w_{q_0}(\cY) \le \delta q_0|K| < \delta q_0N^k$. The fingerprints satisfy
\[
  |S| \le \min\bigl(8\rho,\ 2^8(\log_2M)(\log_2\rho)\bigr)\frac{q_0M}{\delta} \le A_1N^{k-1/\theta}L(N,H).
\]
Lemma~(lem:weight) shows that $X_S := ([N],g(S))$ is $\alpha\binom Nk$-close to $F$-free. In both branches,
\[
  |\cS| \le (M+1)^{A_1N^{k-1/\theta}L(N,H)} \le \exp\bigl(kA_1N^{k-1/\theta}L(N,H)\ln N\bigr).
\]
Finally, $e\,e_+(H) \le e\Delta n \le Cn \le N$ gives $\ln(e\,e_+(H)) \le \ln N$, and hence $L(N,H) \le (\ln N)^2$.

**Proposition (Sharpness).** 
\leavevmode

  
- Let $k\ge3$, $C_0\ge1$, $\gamma\in(0,1)$, $n \ge 2k$, $N = C_0n$, and $H := \lfloor n/k\rfloor K_k^{(k)}$, so that $\mk(H) = \frac1k$. Every container family for $H$-free $k$-graphs on $[N]$ whose containers have at most $(1-\gamma)\binom Nk$ edges has at least $(1-\gamma)^{-(\lfloor n/k\rfloor-1)} = \exp(\Omega(N))$ members. So Theorem~(thm:containers) fails for every $\theta \in [\frac1k,\frac{1}{k-1})$. For $\theta < \frac1k$ it holds trivially, since then every $H$ with $\mk(H)\le\theta$ has at most one edge.
  
- For every $k$-graph $J$ with $e(J)\ge2$ and $\mk(J) > \frac1k$, and every $\gamma\in(0,1)$, there is $c = c(k,J,\gamma) > 0$ such that for every $N \ge v(J)$, any family covering the $J$-free $k$-graphs on $[N]$ by containers with at most $(1-\gamma)\binom Nk$ edges has at least $\exp(c\,N^{k-1/\mk(J)})$ members.

**Proof.** 
(a) Every $k$-graph on $[N]$ with $\lfloor n/k\rfloor-1$ edges is $H$-free, and each container holds at most a $(1-\gamma)^{\lfloor n/k\rfloor-1}$ fraction of them.

(b) Every $k$-graph with one edge is $J$-free, so the family has at least $(1-\gamma)^{-1} > 1$ members. Let $J_0 \subseteq J$ attain $\theta := \mk(J)$, so that $v(J_0)-e(J_0)/\theta = k-1/\theta$. Put $c_2 := \min\bigl(1,(\gamma/(8k^k))^{1/(e(J_0)-1)}\bigr)$, and let $G \sim \Gk(N,p)$ with $p := c_2N^{-1/\theta}$. The expected number of copies of $J_0$ in $G$ is at most $N^{v(J_0)}p^{e(J_0)} \le \frac\gamma8\binom Nkp$.

By Markov's inequality, with probability at least $\frac12$ we can delete at most $\frac\gamma4\binom Nkp$ edges to make $G$ free of $J$. The result lies in some container $X$, so $G$ has at most $\frac\gamma4\binom Nkp$ edges outside $X$. For a fixed $X$, the number of edges of $G$ outside $X$ is binomial with mean $\mu \ge \gamma\binom Nkp$, and the Chernoff bound gives $\Pr(\mathrm{Bin} \le \frac14\mu) \le \exp(-\frac{9}{32}\mu)$. A union bound over $X$ gives $\frac12 \le |\cX|\exp(-c_1N^{k-1/\theta})$ with $c_1 := \frac{9}{32}\gamma c_2k^{-k}$. So $|\cX| \ge \max\bigl((1-\gamma)^{-1}, \frac12\exp(c_1N^{k-1/\theta})\bigr)$, which is at least $\exp(cN^{k-1/\theta})$ for $c := c_1\ln(1/(1-\gamma))/\ln(2/(1-\gamma))$.

## Partition universality

Every $k$-graph $H$ with $\Delta(H) \le \Delta$ has $\Delta(2(H)) \le (k-1)\Delta$. Hence $H$ has a proper colouring with $r_* := (k-1)\Delta+1$ colours in which every edge is rainbow, so $H \subseteq K_{r_*}^{(k)}[v(H)]$. We apply Theorem~(thm:containers) with $F = K_{r_*}^{(k)}$. The colour classes are then covered by containers that are close to $K_{r_*}^{(k)}$-free, and Lemma~(lem:ramseyturan), the $k$-uniform form of~\cite[Lemma~2.1]{CDMM2026}, shows that such containers must miss a positive fraction of $K_N^{(k)}$.

**Lemma (Ramsey--Tur\'an count).** 
Let $k\ge3$, $t\ge2$, $r\ge k$, $R := R_t^{(k)}(r)$, $\alpha > 0$, and $N \ge R$. If $G \subseteq \bigcup_{i=1}^tG_i$ on $[N]$ and each $G_i$ is $\alpha\binom Nk$-close to $K_r^{(k)}$-free, then $e(G) \le (1-\binom Rk^{-1}+\alpha t)\binom Nk$.

**Proof.** 
Delete at most $\alpha\binom Nk$ edges from each $G_i$ to make it $K_r^{(k)}$-free. The union $G'$ of the resulting $k$-graphs has a $t$-colouring without a monochromatic $K_r^{(k)}$, so it is $K_R^{(k)}$-free. Every $R$-set therefore misses an edge of $G'$, and double counting gives $\binom NR \le (\binom Nk-e(G'))\binom{N-k}{R-k}$, that is, $e(G') \le (1-\binom Rk^{-1})\binom Nk$.

Throughout this section and the next we use the following binomial estimate. For $M\ge1$, $p>0$, $a\ge2$, $\beta\in(0,1)$, and $m = \lfloor\beta Mp\rfloor$, monotonicity of $x\mapsto(eaMp/x)^x$ on $(0,\beta Mp]$ gives
\begin{equation}
  \sum_{s=0}^m\binom Ms(ap)^s \le \exp\bigl(\beta\ln(e^2a/\beta)\,Mp\bigr).
\end{equation}

**Proof (Proof of Theorem~(thm:universality)).** 
Let $R := R_t^{(k)}(r_*)$, $c := (2\binom Rk)^{-1}$, $\alpha := c/t$, and $c_0 := c/(2k^k)$. Let $C_{\mathrm{cont}}$ be given by Theorem~(thm:containers) for $F = K_{r_*}^{(k)}$, and put $C_2 := (1+\Delta)C_{\mathrm{cont}}$. Choose $\beta\in(0,1)$ with $\beta\ln(e^22^t/\beta) \le c/4$, and set $C := \max(C_{\mathrm{cont}},R,8,tC_2k^k/\beta,2t\Delta k^k/c)$.

We may assume $n\ge k$. By padding, it suffices to embed the family $\cF$ of $k$-graphs $H$ on $[n]$ with $1\le e(H)$, $\Delta(H)\le\Delta$, and $\mk(H)\le\theta$. Each such $H$ has at most $\Delta n/k$ edges among fewer than $n^k$ possible ones, so there are at most $(\binom nk+1)^{\Delta n/k} \le n^{\Delta n}$ choices for $H \in \cF$. Each $H \in \cF$ has $L(N,H) \le (1+\Delta)L(N,n)$, so Theorem~(thm:containers) gives fingerprints of size at most $C_2N^{k-1/\theta}L(N,n)$.

Suppose a $t$-colouring $G = G_1\cup\dots\cup G_t$ is bad, so that each $G_i$ avoids some $H_i\in\cF$. Write $X_{H,S}$ for the container of Theorem~(thm:containers) for $H$ and $S$. By Theorem~(thm:containers)(b) applied to $H_i$, there is a fingerprint $S_i$ with $S_i \subseteq E(G_i) \subseteq E(X_{H_i,S_i})$. Put $S := \bigcup_iS_i$, so that $|S| \le m := \lfloor tC_2N^{k-1/\theta}L(N,n)\rfloor$, and $X := \bigcup_iX_{H_i,S_i}$. By Lemma~(lem:ramseyturan), $e(X) \le (1-c)M$ with $M := \binom Nk$, which already rules out $p = 1$. For $p < 1$ we have $m \le \beta Mp$, and
\[
  \Pr\bigl(S\subseteq E(G)\subseteq E(X)\bigr) \le p^{|S|}e^{-cMp}.
\]

We take a union bound over $(H_1,\dots,H_t)$ (at most $e^{t\Delta n\ln n}$ choices), over $S$, and over $(S_1,\dots,S_t) \in (2^S)^t$. By~(eq:binomtail), the sum over $S$ and the $S_i$ is at most $e^{cMp/4}$. Moreover, $t\Delta n\ln n \le \frac{t\Delta}{2}NL(N,n) \le \frac c4Mp$ because $k - 1/\theta \ge 1$. Hence the probability that a bad colouring exists is at most $\exp(-\frac c2Mp) \le \exp(-c_0N^kp)$.

### The log-free top threshold

Theorem~(thm:universality) at $\theta = \tmax$ loses $(\ln N)^2$ because the fingerprints of linear-sized $H$ carry logarithms. On $\Rreg$ every extremal $J$ is $\Delta$-regular (Section~(sec:notation)), and a $\Delta$-regular connected subgraph of a $k$-graph with maximum degree $\Delta$ is a whole component. So the extremal pieces of any $H$ are components that can be embedded separately, and each of them has bounded size, so its fingerprints are log-free. The remainder $H'$ has $k$-density at most some $\theta' < \tmax$, so its fingerprints, of size $O(N^{k-1/\theta'}(\ln N)^2)$, are $o(N^{k-1/\tmax})$ and are absorbed; this is the balance behind~(eq:logfreeC).

**Lemma (Component peeling).** 
Let $(k,\Delta)\in\Rreg$ with $k\ge3$.

  
- There is a unique $v^* \ge k+1$ attaining $\tmax(k,\Delta)$. It satisfies $k\mid\Delta v^*$ and $e^* := \Delta v^*/k \le \binom{v^*}k$. The set $\cK_{k,\Delta}$ of $\Delta$-regular $k$-graphs on $v^*$ vertices is nonempty, and each $J\in\cK_{k,\Delta}$ is connected with $\mk(J) = \tmax(k,\Delta)$.
  
- Let $\theta' := \max\bigl(\tnr(k,\Delta),\max_{v\ne v^*}\frac{e_{\max}(v)-1}{v-k}\bigr)$, so that $\theta' < \tmax(k,\Delta)$. If an $N$-vertex $k$-graph $G_0$ is not $(n,\Delta)$-universal, then either $G_0$ avoids some $H'$ with $v(H')\le n$, $\Delta(H')\le\Delta$, and $\mk(H')\le\theta'$, or there are $U\subseteq[N]$ with $|U|\ge N-n$ and $J\in\cK_{k,\Delta}$ such that $G_0[U]$ is $J$-free.

**Proof.** 
(a) By Theorem~(thm:extremal)(a),(c), the value $\tmax$ is attained and every maximizer $v^*$ satisfies $k\mid\Delta v^*$ and $\Delta v^*/k\le\binom{v^*}k$. At such $v^*$ we have $\frac{e_{\max}(v^*)-1}{v^*-k} = \frac\Delta k+\frac{\Delta-1}{v^*-k}$, which is strictly decreasing in $v^*$, so $v^*$ is unique. Lemma~(lem:swap) constructs a member of $\cK_{k,\Delta}$, and uniqueness of $v^*$ makes every member connected and strictly balanced.

(b) Every $H'$ with $\Delta(H')\le\Delta$ that contains no member of $\cK_{k,\Delta}$ has $\mk(H')\le\theta'$. Let $H$ be a $k$-graph with $v(H)\le n$ and $\Delta(H)\le\Delta$ that does not embed in $G_0$. Every copy of some $J\in\cK_{k,\Delta}$ in $H$ is $\Delta$-regular and connected, hence a component of $H$. Write $H = H'\sqcup J_1\sqcup\dots\sqcup J_s$, where $H'$ contains no member of $\cK_{k,\Delta}$. Either $H'\not\subseteq G_0$, or we embed $H'$ together with a maximal set of the $J_a$, and some unembedded $J_b$ is absent from the unused vertex set $U$.

Outside $\Rreg$ the peeling fails. At $(k,\Delta) = (3,4)$, the extremal $3$-graph is $K_4^{(3)}$, which has degree $3 < 4$. The spare degree lets one wire copies of $K_4^{(3)}$ through connector vertices into a single connected $4$-regular $3$-graph on linearly many vertices with $k$-density $\tmax(3,4)$. It cannot be split into bounded components, so Lemma~(lem:peeling) gives nothing for it, and the only fingerprints we have are those of Theorem~(thm:containers), which carry the $(\ln N)^2$ factor.

**Proof (Proof of Theorem~(thm:logfree)).** 
Let $r_1 := \max(r_*,v^*)$, $R_1 := R_t^{(k)}(r_1)$, $c := (4\binom{R_1}k)^{-1}$, $\alpha := c/t$, and $c_0 := c/(2k^k)$. Let $C_{\mathrm{cont}}$ be given by Theorem~(thm:containers) for $F = K_{r_1}^{(k)}$, and fix $\beta$ with $\beta\ln(e^22^t/\beta)\le c$. Choose
\[
  C \ge \max\Bigl(C_{\mathrm{cont}}v^*,\ R_1,\ 8,\ \frac{kt}{c},\ \frac{tC_{\mathrm{cont}}e^*k^k}{\beta}\Bigr)
\]
so large that, in addition, for all $N\ge C$,
\begin{equation}
  t(C_{\mathrm{cont}}+\Delta)N^{k-1/\theta'}(\ln N)^3+N\ln2+t\ln(2|\cK_{k,\Delta}|) \le \frac c2k^{-k}CN^{k-1/\tmax}.
\end{equation}
This is possible because $\theta' < \tmax$. Fix $n$, $N \ge Cn$, and $p$ as in the theorem, and put $M := \binom Nk$.

Let $\cX$ be the union of the container families of Theorem~(thm:containers) over all $H'$ with $v(H') \le n$, $\Delta(H')\le\Delta$, and $\mk(H')\le\theta'$; their fingerprints have size at most $C_{\mathrm{cont}}N^{k-1/\theta'}(\ln N)^2$. Apply Theorem~(thm:containers) also to each $J\in\cK_{k,\Delta}$, with $n_J = v^*$; this is allowed since $N \ge C_{\mathrm{cont}}v^*$. Since $L(N,J)\le e^*$, this gives containers $Y_{J,S}$ with log-free fingerprints $|S|\le C_{\mathrm{cont}}e^*N^{k-1/\tmax}$.

Suppose a $t$-colouring $G = G_1\cup\dots\cup G_t$ of $\Gk(N,p)$ is bad. Lemma~(lem:peeling) gives $I\subseteq[t]$ together with $(U_i,J_i)$ for $i\in I$, and containers $X_i\in\cX$ with $G_i\subseteq X_i$ for $i\notin I$. On $U := \bigcap_{i\in I}U_i$, which has $|U| \ge N-tn$, the $k$-graph $G_i[U]$ is $J_i$-free for $i\in I$ and so lies in some $Y_{J_i,S_i}$. Let $X$ be the union of all these containers. By Lemma~(lem:ramseyturan) and $\binom Nk-\binom{|U|}k\le\frac{kt}{C}M\le cM$, at least $2cM$ edges of $K_N^{(k)}[U]$ lie outside $X$, which rules out $p = 1$.

For $p<1$, the fingerprints $S_i$ with $i \in I$ have total size at most $tC_{\mathrm{cont}}e^*N^{k-1/\tmax}\le\beta Mp$. A union bound over $U$, $I$, $(J_i)$, $(X_i)$, and $(S_i)$, using~(eq:binomtail) and~(eq:logfreeC), bounds the failure probability by $\exp(-\frac c2Mp)\le\exp(-c_0N^kp)$.

## Extremal \texorpdfstring{$k$
{k}-densities and size-Ramsey numbers}

### The degree-variance swap

To compute $\tmax$ and $\tnr$ we need, for given $v$ and $e$, a simple $k$-graph on $v$ vertices with $e$ edges whose degrees are as equal as possible. The following swap provides one directly, without Baranyai's theorem.

**Lemma.** 
Let $k\ge2$, $\Delta\ge1$, $v\ge k$, and $0\le e^*\le\min(\binom vk,\lfloor\Delta v/k\rfloor)$. If $J$ is a $k$-graph on $[v]$ with $e^*$ edges minimizing $\sum_u\deg_J(u)^2$, then all degrees of $J$ differ by at most $1$. In particular, $\Delta(J) = \lceil ke^*/v\rceil\le\Delta$, and $J$ is $\Delta$-regular if and only if $ke^* = \Delta v$.

**Proof.** 
Suppose $\deg_J(x)\ge\deg_J(y)+2$. Ignoring edges that contain both $x$ and $y$, there are at least two more edges containing $x$ but not $y$ than edges containing $y$ but not $x$. So there is a $(k-1)$-set $S$ avoiding $x,y$ with $S\cup\{x\}\in E(J)$ and $S\cup\{y\}\notin E(J)$. Replacing $S\cup\{x\}$ by $S\cup\{y\}$ changes $\sum_u\deg_J(u)^2$ by $2(\deg_J(y)-\deg_J(x)+1)\le-2$, which contradicts minimality.

**Proof (Proof of Theorem~(thm:extremal)).** 
Write $g_{\max}(v) := \frac{e_{\max}(v)-1}{v-k}$ and $g_{\mathrm{nr}}(v) := \frac{e_{\mathrm{nr}}(v)-1}{v-k}$. By handshaking ($ke(J)\le\Delta v$, or $ke(J)\le\Delta v-1$ if $J$ is not $\Delta$-regular) and Lemma~(lem:swap), $\tmax = \sup_{v\ge k+1}g_{\max}(v)$ and $\tnr = \sup_{v\ge k+1}g_{\mathrm{nr}}(v)$, and the suprema are attained by explicit $k$-graphs.

(a) On $k+1\le v\le v_0$ we have $e_{\max}(v) = \binom vk$, and $\binom vk-1 = \sum_{j=k}^{v-1}\binom j{k-1}$ shows that $g_{\max}$ is increasing there. The same holds for $g_{\mathrm{nr}}$ on $[k+1,v_0-1]$, and a direct comparison gives $g_{\mathrm{nr}}(v_0-1)\le g_{\mathrm{nr}}(v_0)$ when $v_0\ge k+2$. For $v\ge v_0+1$ we have $e_{\max}(v) = \lfloor\Delta v/k\rfloor$ and $e_{\mathrm{nr}}(v) = \lfloor(\Delta v-1)/k\rfloor$. Since $k\mid v_1$, we have $g_{\max}(v)<g_{\max}(v_1)$ for $v>v_1$.

For $\Delta\ge3$, write $\rho(v) := (\Delta v-1)\bmod k \in [g-1,k-1]$. Then
\[
  g_{\mathrm{nr}}(v) = \frac\Delta k+\frac{(\Delta-1)k-1-\rho(v)}{k(v-k)},
\]
and $\rho(v_{\mathrm{nr}}) = g-1$ is the smallest possible residue, so $g_{\mathrm{nr}}(v)<g_{\mathrm{nr}}(v_{\mathrm{nr}})$ for $v>v_{\mathrm{nr}}$. At $\Delta = 2$, the maximum is $g_{\mathrm{nr}}(k+1) = 1$. At $k=2$ we have $v_0 = \Delta+1$ and $v_{\mathrm{nr}} = \Delta+2$, which gives $\tnr(2,\Delta) = g_{\mathrm{nr}}(\Delta+1) = \frac{\Delta^2+\Delta-4}{2(\Delta-1)}$.

Now let $k\ge3$. Two edges sharing $k-1$ vertices give $\tnr\ge1$, and $v_{\mathrm{nr}}$ gives $\tnr>\Delta/k$ for $\Delta\ge3$. For $v\ge k+2$ we have $g_{\max}(v)\le\frac\Delta k+\frac{\Delta-1}2<\Delta$. At $v = k+1$ we have $g_{\mathrm{nr}}(k+1) = \min(k,\Delta-1)<\Delta$. On the other hand, $g_{\max}(k+1)$ equals $\Delta-1$ if $\Delta<k$ and equals $k$ if $\Delta\ge k$. It equals $\Delta$ exactly when $\Delta = k$, attained only by $K_{k+1}^{(k)}$. This proves~(a).

(b) For $\Delta\ge\max(k,3)$,
\[
  \frac\Delta k+\frac{\Delta-2}{v_0} \le g_{\mathrm{nr}}(v_{\mathrm{nr}}) \le \tnr \le \tmax \le \frac\Delta k+\frac{\Delta-1}{v_0-k},
\]
and $v_0 = ((k-1)!\,\Delta)^{1/(k-1)}+O_k(1)$, which gives~(eq:asymp).

(c) Since $e_{\mathrm{nr}}(v)<e_{\max}(v)$ holds exactly when $k\mid\Delta v$ and $\Delta v/k\le\binom vk$, and $g_{\mathrm{nr}}\le g_{\max}$ pointwise, we have $\tnr<\tmax$ if and only if every maximizer of $g_{\max}$ satisfies both conditions.

*Clique degrees.* Let $\Delta = \binom{m-1}{k-1}$ with $m\ge k+1$, so that $v_0 = m$ and $\Delta m/k = \binom mk$. The function $g_{\max}$ is strictly increasing on $[k+1,m]$. For $v>m$, the bound $e_{\max}(v)\le\Delta v/k$ gives
\[
  g_{\max}(v) \le \frac\Delta k+\frac{\Delta-1}{v-k} < \frac\Delta k+\frac{\Delta-1}{m-k} = g_{\max}(m).
\]
So $v^* = m$ is the unique maximizer, and it satisfies both conditions. Hence $(k,\Delta)\in\Rreg$.

*Collapse of the maximizers.* Let $k\ge3$ and $\tau := v_0-k\ge2$. Then $\Delta\ge\binom{k+\tau-1}{k-1}\ge\binom{\tau+2}{2}\ge\tau+3$, so $k(\Delta-1) > (k-1)(\tau+2)$. Since $\binom{v_0}{k-1} > \Delta$, we have $e_{\max}(v_0+1) = \lfloor\Delta(v_0+1)/k\rfloor$, and for all $v\ge v_0+2$,
\[
  g_{\max}(v_0+1) \ge \frac\Delta k+\frac{k(\Delta-1)-(k-1)}{k(\tau+1)} > \frac\Delta k+\frac{\Delta-1}{\tau+2} \ge g_{\max}(v).
\]
So every maximizer of $g_{\max}$ lies in $\{v_0,v_0+1\}$. Write $b := \binom{v_0-1}{k-1}$, $\Delta = b+d$ with $0\le d<\binom{v_0}{k-1}-b$, and $r := \Delta(v_0+1)\bmod k$. A direct computation gives
\begin{equation}
  (v_0+1-k)(v_0-k)\bigl(g_{\max}(v_0+1)-g_{\max}(v_0)\bigr) = -b+\frac{d(v_0+1)(v_0-k)}{k}+1-\frac{r(v_0-k)}{k}.
\end{equation}

*The case $k=3$.* Let $3\mid\Delta$. If $d = 0$, then $\Delta$ is a clique degree and $(3,\Delta)\in\Rreg$ by the clique-degree case. If $d>0$, then $\Delta\ge9$, so $v_0\ge5$ and $\tau\ge2$. Triangular numbers are $0$ or $1$ modulo $3$, so $b\in\{0,1\}\pmod3$, and $d \equiv -b$ forces $d\ge2$. With $r = 0$, the identity $2(v_0+1)(v_0-3)-3(b-1) = \frac12(v_0+4)(v_0-3) > 0$ makes the right side of~(eq:compare) positive. So $v^* = v_0+1$ is the unique maximizer. It satisfies $3\mid\Delta v^*$ and $\Delta v^*/3 < \binom{v_0}{2}(v_0+1)/3 = \binom{v^*}3$, so $(3,\Delta)\in\Rreg$.

*Multiples of $k$ outside $\Rreg$ for $k\ge4$.* If $1\le d<k(b-1)/((v_0+1)(v_0-k))$, the right side of~(eq:compare) is negative, so the unique maximizer is $v_0$, where $\Delta v_0/k>\binom{v_0}k$. This interval of $d$ has length of order $v_0^{k-3}\to\infty$, so it contains multiples of $k$ outside $\Rreg$; the first is $(4,12)$.

*Density.* On each interval of degrees with a fixed $v_0$, all but $O_k(v_0^{k-3})$ values have unique maximizer $v_0+1$. For those values, $(k,\Delta)\in\Rreg$ if and only if $\Delta$ is divisible by $k/\gcd(k,v_0+1)$. Averaging this condition over the residues of $v_0+1$ modulo $k$ gives the density $\delta(k)$. Summing the exceptions up to $v_0 = \Theta(M^{1/(k-1)})$ gives the error $O_k(M^{-1/(k-1)})$. The term $a = 0$ contributes $k$ and each of the other $k-1$ terms contributes at least $1$, so $\delta(k)\ge(2k-1)/k^2>1/k$.

### Lifting to random cliques

The binomial random $k$-graph cannot reach the exponent $k-k/\Delta$ through containers. For every $(k,\Delta)$, Proposition~(prop:sharpness)(b), applied to a $k$-graph $J$ attaining $\tmax$, shows that any container family for $J$-free $k$-graphs on $[N]$ has at least $\exp(cN^{k-1/\tmax})$ members. So, up to a logarithmic factor, fingerprints must have size at least $N^{k-1/\tmax}$. The random clique model of Theorem~(thm:sizeramsey)(a) avoids this obstruction.

\begin{figure}[tbp]
\centering
\begin{tikzpicture}[node distance=5mm and 17mm, box/.style={draw=blue!45!black, rounded corners, inner sep=3pt, align=center, font=\footnotesize}, >=Stealth]
  \node[box] (H) {$H$: $k$-graph\\$\Delta(H)\le\Delta$};
  \node[box, right=of H] (B) {dense blocks\\$|V_j|\le s$};
  \node[box, right=of B] (L) {$H^{(r_0)}$: $r_0$-graph\\$m_{(r_0)}\le\theta^{(r_0)}$\\(Lemma~\ref*{lem:lift})};
  \node[box, right=of L] (C) {containers\\with few edges};
  \draw[->] (H) -- node[above, font=\scriptsize]{merge} (B);
  \draw[->] (B) -- node[above, font=\scriptsize]{pad} (L);
  \draw[->] (L) -- node[above, font=\scriptsize]{Thm~\ref*{thm:containers}} (C);
\end{tikzpicture}
\caption{The dense-block lift behind Theorem~(thm:sizeramsey)(a). Edges of $H$ are merged into blocks of at most $s$ vertices, and each block is padded with new vertices to an edge of size $r_0$.}
\end{figure}

Merging is what makes the lift pay off. Write $m_{(r_0)}$ for the $r_0$-density, that is,~(eq:kdensity) with $k$ replaced by $r_0$. If every edge of $H$ were padded on its own, the computation in the proof of Lemma~(lem:lift), with all blocks of size $k$, would give $r_0-1/m_{(r_0)} = k-1/\mk(H)$, which equals $k-1/\tmax$ when $H$ contains an extremal subgraph, so there would be no gain over $\Gk(N,p)$. Merging every sub-configuration denser than $\theta_2$ into one block means that each dense piece is realized inside a single random $q$-clique. Only the sparse structure between blocks, of density at most $\theta_2$, has to be paid for.

Two balances keep the lift cheap. Each merged block is denser than $\theta_2 > \Delta/k$, while handshaking pushes the density of a large block of maximum degree $\Delta$ down towards $\Delta/k$, so blocks stay of bounded size $s$, and as $\theta_2 \downarrow \Delta/k$ the exponent $k-1/\theta_2$ approaches $k-k/\Delta$. Padding to $r_0 = (s-1)\Delta+1$ rather than to $s$ makes every block rainbow under a proper colouring, so $F = K_{r_0}^{(r_0)}$ is a single edge and the containers only need to have few edges. Figure~(fig:lift) summarizes the construction.

**Lemma (Dense-block lift).** 
Let $k\ge3$, $\Delta\ge2$, $\theta_2>\Delta/k$, and let $s$ and $r_0$ be as in Theorem~(thm:sizeramsey). Put $\theta^{(r_0)} := ((r_0-k)+1/\theta_2)^{-1}$. For every $k$-graph $H$ on $[n]$ with $e(H)\ge1$ and $\Delta(H)\le\Delta$ there is an $r_0$-partite $r_0$-graph $H^{(r_0)}$ on a superset of $[n]$ such that:

  
- $1\le e(H^{(r_0)})\le e(H)$, $\Delta(H^{(r_0)})\le\Delta$, and $H^{(r_0)}\subseteq K_{r_0}^{(r_0)}[n_{r_0}]$ with $n_{r_0} := \lceil(1+(r_0-k)\Delta/k)n\rceil$;
  
- $m_{(r_0)}(H^{(r_0)})\le\theta^{(r_0)}$, and $r_0-1/\theta^{(r_0)} = k-1/\theta_2$;
  
- if $\phi$ embeds $H^{(r_0)}$ into an $r_0$-graph $\cM$, then $\phi|_{[n]}$ embeds $H$ into the $k$-shadow $\partial_k\cM := \bigcup_{W\in E(\cM)}\binom Wk$.

**Proof.** 
Start with one block $(V_j,E_j) = (e,\{e\})$ for each edge $e$ of $H$. For a set $I$ of blocks write $U_I := \bigcup_{j\in I}V_j$ and $E_I := \bigcup_{j\in I}E_j$. Throughout we maintain that the $E_j$ partition $E(H)$, that $V_j = \bigcup E_j$, that $|E_j|-1\ge\theta_2(|V_j|-k)$, and that $|V_j|\le s$. While some set $I$ of at least two blocks satisfies
\begin{equation}
  |I|-1 > \theta_2\Bigl(|U_I|-k-\sum_{j\in I}(|V_j|-k)\Bigr),
\end{equation}
we merge the lexicographically first such $I$ into the single block $(U_I,E_I)$.

Adding~(eq:merge) to the invariant for the blocks in $I$ gives the invariant for $(U_I,E_I)$. Handshaking, $k|E_I|\le\Delta|U_I|$, then gives $|U_I|<k+\frac{\Delta-1}{\theta_2-\Delta/k}$, so $|U_I|\le s$. The number of blocks decreases at every step, so the process stops at blocks for which~(eq:merge) fails for every $I$. Taking $|I| = 2$ shows that distinct blocks share at most $k-1$ vertices.

Each vertex lies in at most $\Delta$ blocks of size at most $s$. So the graph joining two vertices of a common block has maximum degree at most $(s-1)\Delta = r_0-1$, and it has a proper colouring $\chi_0$ with $r_0$ colours, injective on every block. Add to each block $V_j$ a set $D_j$ of $r_0-|V_j|$ new vertices, coloured with the missing colours, and let $f_j := V_j\sqcup D_j$ be the edges of $H^{(r_0)}$.

Property~(a) holds because distinct blocks are distinct, because the $f_j$ are rainbow under $\chi_0$, and because the number of new vertices is at most $(r_0-k)\Delta n/k$. For~(b), let $J\subseteq H^{(r_0)}$ have edge set $\{f_j:j\in I\}$ with $|I|\ge2$. Since~(eq:merge) fails for $I$,
\[
  v(J)-r_0 \ge (|I|-1)(r_0-k)+\Bigl(|U_I|-k-\sum_{j\in I}(|V_j|-k)\Bigr) \ge (|I|-1)\Bigl(r_0-k+\frac1{\theta_2}\Bigr) = \frac{e(J)-1}{\theta^{(r_0)}}.
\]
Property~(c) holds because each $e\in E(H)$ lies in some $V_j\subseteq f_j$.

**Proof (Proof of Theorem~(thm:sizeramsey)).** 
(a) Put $Q_{r_0} := \binom q{r_0}$, $Q_k := \binom qk$, $\alpha := (4tQ_{r_0})^{-1}$, and $\Lambda := \lceil2+(r_0-k)\Delta/k\rceil$. Let $C_{\mathrm{cont}}$ be given by Theorem~(thm:containers) at uniformity $r_0$ with $F = K_{r_0}^{(r_0)}$, and put $C_2 := (1+\Delta)C_{\mathrm{cont}}$. Choose $\beta$ with $\beta\ln(e^22^tQ_{r_0}/\beta)\le\frac14$, and set $C_0 := \max(C_{\mathrm{cont}}\Lambda,q,8,2t\Delta)$ and $C' := \max(tC_2/\beta,8)$. Let $\mu := \binom Nq\tilde p$.

For each $H$ on $[n]$ with $1\le e(H)$ and $\Delta(H)\le\Delta$, Lemma~(lem:lift) gives $H^{(r_0)}$, and Theorem~(thm:containers) gives fingerprints $S_0$ of size at most $C_{\mathrm{cont}}N^{r_0-1/\theta^{(r_0)}}L(N,H^{(r_0)})\le C_2N^{k-1/\theta_2}L(N,n)$. The corresponding containers satisfy $e(X)\le\alpha\binom N{r_0}$, because the only $K_{r_0}^{(r_0)}$-free $r_0$-graph is empty.

Let $G := G^{(k)}_{\mathrm{clique}}(N,q,\tilde p)$, and suppose a $t$-colouring $G = G_1\cup\dots\cup G_t$ is bad, with colour class $G_c$ avoiding $H_c$. By the choice of $q$, every activated $q$-set $Q\in\cA$ contains a monochromatic $r_0$-set $M(Q)$ of some colour $c(Q)$. Let $\cM_c$ be the $r_0$-graph of the sets $M(Q)$ with $c(Q) = c$. Then $\partial_k\cM_c\subseteq G_c$, so by Lemma~(lem:lift)(c) the $r_0$-graph $\cM_c$ is $H_c^{(r_0)}$-free. Thus $\cM_c$ has a fingerprint $S_c$ and a container $X_c$ with $e(X_c)\le\alpha\binom N{r_0}$. Let $\cQ_{\mathrm{bad}}$ be the set of $q$-sets containing an edge of some $X_c$. Then
\[
  |\cQ_{\mathrm{bad}}| \le t\alpha\binom N{r_0}\binom{N-r_0}{q-r_0} = \tfrac14\binom Nq,
\]
and every $Q\in\cA$ lies in $\cQ_{\mathrm{bad}}$ because $M(Q)\in E(X_{c(Q)})$.

If $\tilde p = 1$, then $\cA = \binom{[N]}q$ has more than $|\cQ_{\mathrm{bad}}|$ members, so no bad colouring exists, and $e(G)\le Q_k\mu$ deterministically. Let $\tilde p<1$. Then $\mu\ge C'N^{k-1/\theta_2}L(N,n)$, and since $k-1/\theta_2 > k-k/\Delta \ge \frac32$, we have $\mu > 8N\ln N$. For $\tilde p\ge\frac12$ we have $e(G)\le Q_k\binom Nq\le2Q_k\mu$, and otherwise Chernoff's bound gives $|\cA|\le2\mu$, and hence $e(G)\le2Q_k\mu$, with probability at least $1-e^{-\mu/4}$.

Choosing one $Q(W)\in\cA$ with $M(Q(W)) = W$ for each $W\in S := \bigcup_cS_c$ gives a subfamily $\cA_0\subseteq\cA$ in bijection with $S$, of size at most $\beta\mu$. Given $\cA_0$, the fingerprints are determined up to $(2^tQ_{r_0})^{|\cA_0|}$ choices. By independence, $\Pr(\cA_0\subseteq\cA\subseteq\cQ_{\mathrm{bad}})\le\tilde p^{|\cA_0|}e^{-3\mu/4}$. Summing over the $H_c$ (at most $e^{t\Delta n\ln n}$ choices, with $t\Delta n\ln n<\mu/4$), over $\cA_0$, and over the fingerprints, using~(eq:binomtail), bounds the failure probability by $e^{-\mu/4}<e^{-2N\ln N}$.

(b) For the first bound, apply Theorem~(thm:universality) with $\theta = \tmax$ (or Theorem~(thm:logfree) on $\Rreg$) at $N := \lceil2Cn\rceil$ and the threshold value of $p$. With positive probability, $\Gk(N,p)$ is partition universal and has at most $2\binom Nkp \le C_*n^{k-1/\tmax}(\ln(en))^2$ edges (without the logarithm on $\Rreg$).

For the second bound, fix $\varepsilon>0$ and define $\theta_2 > \Delta/k$ by $1/\theta_2 := \max(k/\Delta-\varepsilon/2,\ k/(2\Delta))$. Let $C_{0,\varepsilon}$ and $C'_\varepsilon$ be the constants $C_0$ and $C'$ of part~(a) for this $\theta_2$, and apply~(a) at the threshold value~(eq:ptilde) of $\tilde p$ with $N = \lceil C_{0,\varepsilon}n\rceil$. Some outcome has at most $2Q_kC'_\varepsilon N^{k-1/\theta_2}(\ln N)^2 \le C_\varepsilon n^{k-k/\Delta+\varepsilon}$ edges, for a suitable constant $C_\varepsilon$.

Finally, choose $\varepsilon = 1/m(n)$ with $m(n)\to\infty$ so slowly that $\max(2C_{0,1/m},C_{1/m})\le n^{1/m}$. This gives a single sequence of $(n,\Delta,t)$-partition universal $k$-graphs with $n^{1+o(1)}$ vertices and $n^{k-k/\Delta+o(1)}$ edges. Every $t$-colouring of such a $k$-graph has a monochromatic copy of every $H$ with $v(H)\le n$ and $\Delta(H)\le\Delta$, which gives~(eq:sizeramsey).

**Proposition (Counting lower bound).** 
For all $k\ge3$ and $\Delta\ge2$ there is $c_{k,\Delta}>0$ such that every $(n,\Delta)$-universal $k$-graph $G$ with $n\ge k$ has $e(G)\ge c_{k,\Delta}n^{k-k/\Delta}$.

**Proof.** 
For bounded $n$ a single edge suffices, so let $n$ be large, $m := \lfloor n/k\rfloor$, $n' := km$, and $D := \Delta m$. Unions of $\Delta$ perfect matchings on $[n']$ are $k$-graphs with maximum degree at most $\Delta$, no isolated vertices, and at most $D$ edges. Each such $k$-graph arises from at most $2^{\Delta D}$ tuples of matchings, and there are $\frac{(n')!}{(k!)^mm!}$ perfect matchings. Dividing by $(n')!$ for relabelling, we obtain at least
\[
  \frac{((n')!)^{\Delta-1}}{2^{\Delta D}(k!)^D(m!)^\Delta} \ge \Bigl(\frac{k}{2^\Delta k!e^k}(n')^{k-1-k/\Delta}\Bigr)^D
\]
pairwise non-isomorphic such $k$-graphs. Since none of them has isolated vertices, each is determined up to isomorphism by its edge image in $G$, which is a set of at most $D$ edges. Therefore $(e(e(G)+D)/D)^D$ is at least this number. Taking $D$-th roots gives $e(G)+\Delta n'/k \ge \frac{\Delta}{2^\Delta k!e^{k+1}}(n')^{k-k/\Delta}$, and the claim follows for large $n$.

## Verification and Acknowledgments

The language models Gemini 4 Carbon, Gemini 4 Neon, and Claude Opus 5.5 did the heavy lifting on both the proof and the prose; the author claims no mastery of the subject.

## References

- **[ABM2023]** P.~Allen, J.~B\"ottcher, and D.~Mergoni Cecchelli,
*Partition universality for hypergraphs of bounded degeneracy and degree*,
Proceedings of the 12th European Conference on Combinatorics, Graph Theory and Applications (EUROCOMB'23), 2023, 12--18, [doi:10.5817/CZ.MUNI.EUROCOMB23-002](https://doi.org/10.5817/CZ.MUNI.EUROCOMB23-002).

- **[BMS2015]** J.~Balogh, R.~Morris, and W.~Samotij,
*Independent sets in hypergraphs*,
J.\ Amer.\ Math.\ Soc.\ **28** (2015), no.~3, 669--709.

- **[CamposCheng2026]** M.~Campos and X.~Cheng,
*Containers meets Park--Pham*,
preprint, [arXiv:2612.07914](https://arxiv.org/abs/2612.07914), 2026.

- **[CDMM2026]** M.~Campos, G.~Dahia, J.~P.~Marciano, and G.~O.~Mota,
*Size-Ramsey for bounded-degree graphs via containers*,
preprint, [arXiv:2612.15401](https://arxiv.org/abs/2612.15401), 2026.

- **[ConlonGowers2016]** D.~Conlon and W.~T.~Gowers,
*Combinatorial theorems in sparse random sets*,
Ann.\ of Math.\ (2) **184** (2016), no.~2, 367--454.

- **[CFKO2009]** O.~Cooley, N.~Fountoulakis, D.~K\"uhn, and D.~Osthus,
*Embeddings and Ramsey numbers of sparse $k$-uniform hypergraphs*,
Combinatorica **29** (2009), no.~3, 263--297.

- **[DP2025]** N.~Dragani\'c and K.~Petrova,
*Size-Ramsey numbers of graphs with maximum degree three*,
J.\ Lond.\ Math.\ Soc.\ (2) **111** (2025), [arXiv:2207.05048](https://arxiv.org/abs/2207.05048).

- **[DLMR2017]** A.~Dudek, S.~La Fleur, D.~Mubayi, and V.~R\"odl,
*On the size-Ramsey number of hypergraphs*,
J.\ Graph Theory **86** (2017), no.~1, 104--121.

- **[FRS2010]** E.~Friedgut, V.~R\"odl, and M.~Schacht,
*Ramsey properties of random discrete structures*,
Random Structures Algorithms **37** (2010), no.~4, 407--436.

- **[GNPSST2017]** L.~Gugelmann, R.~Nenadov, Y.~Person, N.~\v{S}kori\'c, A.~Steger, and H.~Thomas,
*Symmetric and asymmetric Ramsey properties in random hypergraphs*,
Forum Math.\ Sigma **5** (2017), e28.

- **[KRSS2011]** Y.~Kohayakawa, V.~R\"odl, M.~Schacht, and E.~Szemer\'edi,
*Sparse partition universal graphs for graphs of bounded degree*,
Adv.\ Math.\ **226** (2011), no.~6, 5041--5065.

- **[Le2026OneDensity]** L.~V.~H.~Le,
*A $\delta$-free cover-probability inequality and spanning $1$-density universality in random graphs*,
preprint, Hexagon~2612.04122, [doi:10.5281/zenodo.25362255](https://doi.org/10.5281/zenodo.25362255), 2026.

- **[Le2026Optimal]** L.~V.~H.~Le,
*Partition universality at the optimal exponent $k-k/\Delta$ and size-Ramsey numbers of cubic graphs below $n^{3/2*$},
preprint, Hexagon~2612.06258, [doi:10.5281/zenodo.25538898](https://doi.org/10.5281/zenodo.25538898), 2026.

- **[Le2026Spanning]** L.~V.~H.~Le,
*Simultaneous rainbow and uncoloured spanning $1$-density universality in random $k$-uniform hypergraphs*,
preprint, Hexagon~2612.04123, [doi:10.5281/zenodo.25365181](https://doi.org/10.5281/zenodo.25365181), 2026.

- **[Nenadov2024]** R.~Nenadov,
*Hypergraph universality via branching random walks*,
Israel J.\ Math., to appear, [arXiv:2411.19432](https://arxiv.org/abs/2411.19432), 2024.

- **[NPSS2017]** R.~Nenadov, Y.~Person, N.~\v{S}kori\'c, and A.~Steger,
*An algorithmic framework for obtaining lower bounds for random Ramsey problems*,
J.\ Combin.\ Theory Ser.\ B **124** (2017), 1--38.

- **[RR1995]** V.~R\"odl and A.~Ruci\'nski,
*Threshold functions for Ramsey properties*,
J.\ Amer.\ Math.\ Soc.\ **8** (1995), no.~4, 917--942.

- **[RodlSchacht2007]** V.~R\"odl and M.~Schacht,
*Regular partitions of hypergraphs: regularity lemmas*,
Combin.\ Probab.\ Comput.\ **16** (2007), no.~6, 833--885.

- **[ST2015]** D.~Saxton and A.~Thomason,
*Hypergraph containers*,
Invent.\ Math.\ **201** (2015), no.~3, 925--992.
