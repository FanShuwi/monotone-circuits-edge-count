# How much can the total edge count help circuits for the full BMS decision problem?

Research note, December 3, 2026. The three results below are derived in this note. The last section also gives an algorithm for ordinary inputs and a reduction that fixes the degree of each labeled vertex. Previously established theorems are cited where they are used. The derivations have not been peer-reviewed or formally verified.

Let $v=m^2-2$ and $N=\binom v2$. We have $\mathrm{BMS}_m(G)=1$ if and only if the vertices can be partitioned into $m-1$ cliques of size $m$ and one clique of size $m-2$. All logarithms are to base 2. A circuit can read every edge bit and, for free, any chosen $t$-bit encoding $a(|E(G)|)$ of the edge count. The entire map $a$ may vary arbitrarily with $m$, with no restriction on the complexity of computing it. The circuit uses fan-in-two AND and OR gates and at most $r$ NOT gates, with unrestricted fan-out. The lower bounds also hold if arbitrary functions of $a$ are supplied on additional wires, as long as the wires together take at most $2^t$ distinct states. [Voda, §2.2](https://arxiv.org/html/2612.04069v1#S2.SS2)

## 1. Three results

1. For every fixed $D>0$ and all sufficiently large $m$, every correct circuit of size at most $N^D$ satisfies

   $$
   r+t\ge \log N-2\log\log N-2\log\log\log N-O_D(1).
   $$

2. For every fixed $K>0$ and all sufficiently large $m$, every circuit that correctly computes $\mathrm{BMS}_m$ and has depth at most $K\log N$ satisfies the stronger necessary condition

   $$
   r+t\ge \log N-\log\log N-O_K(1).
   $$

3. Let $r=0$, $W=(m-1)\binom m2+\binom{m-2}2$, and $H=N-\binom{m+1}2$. If the circuit receives the full residue of the edge count modulo $Q$ for free, with arbitrary decoding, then its size is at least $2^{\Omega(N^{1/8})}$ for every $1\le Q\le H-W$. Starting at the next integer, $Q=H-W+1$, the model can simulate any given general Boolean circuit for BMS with polynomial overhead.

The first two bounds allow ordinary NOT gates and an arbitrary encoding of the edge count simultaneously. In the third result the circuit is monotone in the edge bits once the advice is fixed, and the boundary in the modulus is exact. Whether BMS has polynomial-size general Boolean circuits remains open.

## 2. A projection with an adjustable edge count

Let $h$ be a nonconstant monotone function of $q$ bits with an NP verifier of size $\mathrm{poly}(q)$. Put $T_0=h$ and, on disjoint inputs, define

$$
T_{j+1}(X,Y,Z)=T_j(Y)\lor(T_j(X)\land h(Z)).
$$

Each internal node and each leaf carries a copy of $h$. An accepting certificate selects a path described by $j$ bits. It requires acceptance by $h$ at each node where the path turns left and at the leaf. Kardeş's argument for eliminating the first NOT gives $L_{\le j}(T_j)\ge L_{\le0}(h)$. The same induction preserves the depth bound. Let $g$ be the input to the first NOT gate and set $X=\mathbf1,Y=\mathbf0$ in $g$. If the available size or depth for the monotone computation is below the corresponding bound for $h$, then $g(\mathbf1,\mathbf0,z)$ and $h(z)$ must differ for some $z$. If their values are 1 and 0, respectively, fixing $X=\mathbf1,Z=z$ makes $g$ identically 1 and leaves $T_j(Y)$. If their values are 0 and 1, fixing $Y=\mathbf0,Z=z$ makes $g$ identically 0 and leaves $T_j(X)$. Neither restriction increases size or depth. [Kardeş, Lemma 2.1 and Remark 2.2](https://arxiv.org/html/2612.00464v1#S2)

We split the address separately at each level to control both the number of vertices and **the number of occurrences of variable edges**. At level $\ell=0,\ldots,j$, the construction needs an address of length $d=\min(\ell+1,j)$. Make one group with $2^b$ choices of prefix. For each coordinate $i\in[q]$, make a group whose options specify a suffix of length $d-b$ and one bit $z_i$. Round $(d+\log q)/2$ to the nearest integer and clip the result to $[0,d]$ to obtain $b$. Options from different groups must agree at every address position they both specify. The groups at the last level jointly determine the full address.

The prefix group and suffix group $i$ at the same level specify disjoint address positions. If the chosen path calls for a check at that level and $z_i=1$, the edge between the two options is the source input bit at coordinate $i$ at the addressed node. In every other case it is the constant 1. Add fixed local constraints at each level to verify $h(z)=1$. Encode the verifier and its certificate in 3-CNF and choose one true literal per clause. Pairwise compatibility constraints forbid opposite literals and enforce agreement with the chosen $z_i$. At a level requiring no check, take $z=\mathbf1$. At a level requiring a check, use $h(x)=1\iff\exists z\le x,\ h(z)=1$.

Write $D_0$ for the number of groups, $p$ for the number of options, and $M$ for the number of variable edges. Several edges may carry the same source bit. At a level with address length $d$ there are at most $q2^d$ variable edges, and the address groups have $O(q+\sqrt{q2^d})$ options in total. Summing over levels gives

$$
D_0=(j+1)\mathrm{poly}(q),\qquad p=O(\sqrt{q2^j}+(j+1)\mathrm{poly}(q)),\qquad M=O(q2^j).
$$

Embed this problem of choosing one option per group into BMS. An isolated $K_{m-2}$ fixes the short block. Among the remaining vertices, place $m-1$ pairwise nonadjacent anchors so that each full block contains exactly one. Reserve $D_0$ slots in the main row. For group $i$, with $p_i$ candidates, give it private rows with a total of $p_i-1$ reserved slots. The only anchors adjacent to a candidate are those of the main row and its group's private rows. Join every pair of options in the same group. Join options in different groups according to the required constraints. Fill every unreserved slot with a dedicated filler vertex. A filler can join only its own anchor and is adjacent to all the vertices it needs in that row. At least one candidate from each group must enter the main row, and the number of slots forces exactly one. The main row thus checks all the constraints. The remaining candidates in each group can fill its private rows. At most $D_0+p/(m-1)$ private rows are needed. By the block capacities, the total number of vertices is exactly $m^2-2$.

For $q=\mathrm{polylog} N$ and $j=O(\log N)$, choose a sufficiently small absolute constant $c$. When $q2^j\le cN$, we can leave a fixed positive fraction of the full rows with only an anchor and $m-1$ dedicated fillers apiece. Between any two such rows, the edges joining their fillers can be switched on and off independently. Each filler remains locked to its own anchor. This gives $P=\Theta(N)$ edges that can be changed independently without affecting the answer. Set them initially to zero. Let $A$ be the number of other edges fixed to 1, and let $s(x)\in[0,M]$ be the number of variable edges present on source input $x$. Here $s(x)$ counts occurrences as actual edges.

## 3. Fixing an arbitrary encoding of the edge count to a single state

If $P+1>2^t M$, we can choose

$$
w_0<w_1<\cdots<w_M
$$

among $A,A+1,\ldots,A+P$ such that all $a(w_i)$ are equal. First turn on $w_0-A$ free edges. For each $i\ge1$, set another $w_i-w_{i-1}-1$ free edges equal to the threshold $[s(x)\ge i]$. This requires only monotone gates. In total we use $w_M-A-M\le P$ free edges. When $s(x)=k$, the final edge count is exactly

$$
A+k+(w_0-A)+\sum_{i=1}^k(w_i-w_{i-1}-1)=w_k.
$$

The encoding is therefore constant across all inputs, and the BMS answer remains $T_j(x)$. Sorting the list of $M$ variable edge bits, including repeated source bits, produces all the thresholds in parallel. A Boolean comparator uses AND and OR. The AKS sorting network has size $O(M\log M)$ and depth $O(\log M)$. The construction need only specify which threshold output feeds each edge, since fan-out is free. [Ajtai–Komlós–Szemerédi](https://doi.org/10.1145/800061.808726)

Take $j=r$. If $2^{r+t}q\le c' N$, this construction turns a candidate BMS circuit into a circuit for $T_r$ with at most $r$ NOT gates, adding only $N^{O(1)}$ to the size and $O(\log N)$ to the depth. The Harnik–Raz seed has monotone circuit size at least $2^{\Omega(\sqrt q/\log q)}$. Choose a suitable prime $q\asymp_D(\log N)^2(\log\log N)^2$ with a sufficiently large constant factor. The lower bound then exceeds the size available to the composed circuit, giving result 1. [Cavalar–Kumar–Rossman, Theorem 2.19](https://eccc.weizmann.ac.il/report/2020/181/revision/2/download/#page=12)

For result 2, take the explicit monotone NP seed of Pitassi and Robere, whose monotone formula size on $q$ inputs is $2^{\Omega(q)}$. Unfolding a fan-in-two circuit of depth $d$ gives a formula with at most $2^{d+1}$ nodes, so the seed has monotone circuit depth $\Omega(q)$. Theorem 4 of their paper holds for all sufficiently large input lengths. Choosing $q\asymp_K\log N$ with a sufficiently large constant factor makes the lower bound exceed the depth available after composition. [Pitassi–Robere, STOC 2017](https://www.cs.toronto.edu/~toni/Papers/rp-stoc17.pdf#page=5)

## 4. The exact boundary when the full residue is known

Write

$$
W=(m-1)\binom m2+\binom{m-2}2,\qquad H=N-\binom{m+1}{2},\qquad L=H-W+1.
$$

The circuit uses only fan-in-two AND and OR gates and may read any decoding of $|E(G)|\bmod Q$ for free, even a separate indicator for each residue. For all sufficiently large $m$ we obtain the following adjacent bounds.

* If $1\le Q<L$, every correct circuit requires $2^{\Omega(N^{1/8})}$ gates.
* If $Q\ge L$, any general Boolean circuit for BMS of size $s$ can be converted to a circuit in this model of size $O(s)+\mathrm{poly}(N)$.

The boundary marks where the exponential lower bound gives way to a simulation of general circuits. Whether the second statement gives polynomial-size BMS circuits depends on whether such general circuits exist.

### The sparsest positive and densest negative instances

The minimum number of edges in a positive instance is $W$. A complement containing $K_{m+1}$ needs at least $m+1$ colors. Deleting all the edges of such a clique from the complete graph therefore gives a negative instance with $H$ edges. We show that $H$ is the maximum edge count of a negative instance.

First consider equal block capacities. If $1\le r\le m$ and a graph on $rm$ vertices has fewer than $\binom{r+1}2$ edges, it can be partitioned into $r$ independent sets of size $m$. We induct on $r$. If the maximum degree is at most $r-1$, this follows from the Hajnal–Szemerédi equitable coloring theorem. Otherwise, take a vertex of degree at least $r$ and extend it to an independent set of size $m$. Indeed, any prescribed independent set is contained in an independent set of size at least $rm-e$, where $e$ counts edges. Pick from each edge an endpoint outside the prescribed set. These endpoints form a vertex cover, and its complement gives the desired independent set. Here $rm-e\ge m$. Deleting the group removes at least $r$ edges, so the remaining graph satisfies the induction hypothesis. At $r=1$, the graph has no edges. [Hajnal–Szemerédi theorem and a short proof](https://doi.org/10.1017/S0963548307008619)

Now consider the complement of the BMS input, with $v=m^2-2$ vertices and $e<\binom{m+1}2$ edges. Since $v-e\ge m-2$, the one or two prescribed vertices used below, which form an independent set, can be extended to a short group of size exactly $m-2$. If the maximum degree is at most $m-2$, first choose any independent short group and use equitable coloring to partition the rest into $m-1$ full groups. If the maximum degree is at least $m$, include a vertex of maximum degree in the short group. Fewer than $\binom m2$ edges remain, so the equal-capacity result applies. This leaves maximum degree exactly $m-1$. If $e\le\binom{m+1}2-2$, deleting a short group containing a vertex of maximum degree again suffices. The only remaining edge count is $e=\binom{m+1}2-1$. The closed neighborhood of a vertex of maximum degree has only $m$ vertices and cannot contain all the edges. Some vertex outside it has positive degree. Put these two nonadjacent vertices in the short group, removing at least $m$ edges. All four cases give the required partition.

Thus **the edge counts admitting both positive and negative instances are exactly the integers in $[W,H]$**. Adding edges to a sparsest positive instance gives a positive instance at every such weight, and removing edges from a densest negative instance gives a negative one at every such weight.

### Embedding perfect matching between the two extremal weights

Take $k=m-1$. The input is a $k\times k$ bipartite adjacency matrix $x$. Use $m$ anchors, of which $k$ are labeled $a_i$. Denote the set of remaining anchors by $U$. There are also $k$ vertices $b_j$. Assign each anchor a row of fixed filler vertices. The row of an active anchor $a_i$ has $m-2$ fixed fillers and one slot for some $b_j$. The inactive rows account for the remaining capacity, with exactly one short row. The total number of vertices is $m^2-2$.

Construct two graph-valued functions that are monotone in $x$.

* **Low-edge-count graph.** Each row's anchor and fixed fillers form a clique. If $x_{ij}=1$, join $b_j$ to $a_i$ and to every filler in its row. All other edges are absent. On an edge-minimal positive instance of perfect matching, the input is a permutation matrix. The low-edge-count graph is then exactly a minimal BMS witness, with $W$ edges.
* **High-edge-count graph.** Let $R_i$ indicate that row $i$ consists entirely of ones, and let $C_j$ indicate the same for column $j$. Include every edge incident to a filler and no edges within $U$. For $u\in U$, the edges from $u$ to $a_i$ and $b_j$ carry $R_i$ and $C_j$, respectively. Edge $a_i a_{i'}$ carries $R_i\lor R_{i'}$, and edge $b_j b_{j'}$ carries $C_j\lor C_{j'}$. Edge $a_i b_j$ carries $x_{ij}$.

By Hall's theorem, each edge-maximal negative instance of perfect matching is $K_{k,k}$ with a rectangle $S\times T$ deleted, where $|S|+|T|=k+1$. To see this, choose a set $S$ violating Hall's condition. In an edge-maximal negative instance, every edge that could be added while preserving this violation is already present, and the neighborhood of $S$ has exactly $|S|-1$ columns. Conversely, restoring any one edge of the rectangle permits a perfect matching. On such an input, precisely the rows in $S$ and the columns in $T$ fail to be full. The missing edges of the high-edge-count graph form exactly the complete graph on $U\cup\lbrace a_i:i\in S\rbrace\cup\lbrace b_j:j\in T\rbrace$. This set has size $m+1$, so the graph is a negative BMS instance of weight $H$.

Use the threshold $J=[|x|\ge k+1]$ to combine the two graphs. Each output edge is the low-edge-count graph's edge bit OR the conjunction of $J$ with the high-edge-count graph's edge bit. The low-edge-count graph is always a subgraph of the high-edge-count graph. For $k\ge3$, an edge-minimal positive instance has only $k$ edges, while an edge-maximal negative instance has at least $k^2-\lfloor(k+1)^2/4\rfloor>k$ edges. The former therefore maps to weight $W$ and the latter to weight $H$. The entire graph-valued map uses polynomially many monotone gates.

If $Q\mid H-W$, the images of both families of extremal inputs already have the same residue. For a general $1\le Q\le H-W$, write $e=(H-W)\bmod Q$. We always have $e\le(H-W)/2$. For $Q\le(H-W)/2$ this follows from the bound on the remainder, and otherwise the quotient is 1. Choose $e$ edges joining fillers from different rows and force them to zero in both graphs. These edges all carry zero in the low-edge-count graph and one in the high-edge-count graph. There are $(1-o(1))N>(H-W)/2$ available. The edge-minimal positive instances are unaffected. The images of the edge-maximal negative instances only lose edges, so they remain negative and now have weight $H-e$. Both families therefore have residue $W\bmod Q$.

Finally, fix all residue information in the candidate BMS circuit to this state and feed it the output of the monotone map. The resulting circuit is monotone in $x$, accepts every edge-minimal positive instance, and rejects every edge-maximal negative instance. It must therefore compute perfect matching on the entire Boolean cube. Only the two extremal families need to have the residue that was fixed in the circuit. Rao's monotone lower bound is $2^{\Omega(\sqrt k)}$. Subtracting the polynomial overhead of the projection still gives $2^{\Omega(N^{1/8})}$. [Rao, fifth version](https://eccc.weizmann.ac.il/report/2026/129/)

The same proof shows that any encoding assigning the same value to edge counts $W$ and $H$ forces the same exponential size bound on the monotone part of the circuit, even if it distinguishes every other edge count exactly. Simply take $e=0$ in the proof.

### The reverse simulation and the endpoints

If $Q\ge L$, distinct weights in $[W,H]$ have distinct residues. Throughout this interval, monotone gates and the residue decoding can produce each negated input variable by the formula

$$
b_i=\bigvee_{w=W}^{H}\big([|E|\bmod Q=w\bmod Q]\land[|x_{-i}|\ge w]\big)=\neg x_i.
$$

Use a dual-rail transformation on any general circuit to move negations to the inputs, then substitute $b_i$ for each negated variable. Take the AND of the result with $[|x|\ge W]$ and then its OR with $[|x|>H]$. This handles all inputs outside the interval correctly, with polynomial overhead. It gives the simulation at $Q=L$, immediately adjacent to the exponential lower bound at $Q=L-1$.

## 5. An obstacle to identifying branch variables alone

Using at most $r$ NOT gates, one can partition the $N+1$ possible input weights into $\min(2^r,N+1)$ nonempty intervals whose widths differ by at most one weight layer. If $2^r>N+1$, each interval contains a single weight. The states of the gates distinguish the interval indices. For example, first compute the thresholds at the interval boundaries with monotone gates and then use Fischer's multi-output inverter to obtain all the negated thresholds simultaneously with at most $r$ NOT gates. If a positive-literal projection or coordinate restriction fixes the outputs of all the NOT gates used, every negated threshold must be monotone on the remaining inputs. The weights at the all-zero and all-one points of the projection cannot straddle a boundary, since a negated threshold would then decrease. Thus at most $\lceil(N+1)/2^r\rceil-1$ distinct independent coordinates can remain. This is a real constraint on any argument that must eliminate these gates under arbitrary wiring and still leave a sufficiently hard seed. It leaves room for exploiting the structure of a particular candidate circuit, discarding unused computations, or using a different proof method. [Fischer's inverter and its applications](https://arxiv.org/html/2612.00464v1#S5)

## 6. An independent result on how close hard instances can be to the minimum positive weight

Let $W=(m-1)\binom m2+\binom{m-2}2$ and $k=|E(G)|-W$. Reject immediately if $k<0$. On general inputs, BMS can be decided exactly in time $2^{O(k/m)}\mathrm{poly}(N)$. In particular, the running time is polynomial when $k=O(m\log m)$.

Let $\tau=\lfloor(m-3)/2\rfloor$ and put into $X$ the vertices of degree greater than $m-3+\tau$. If a witness exists, exactly $k$ edges run between blocks. Each vertex in $X$ is incident to at least $\tau-1$ such edges, so reject if $|X|>2k/(\tau-1)$, treating the finitely many small values of $m$ separately. Each remaining vertex is incident to at most $\tau$ cross-block edges. For two such vertices, compare their closed neighborhoods in the **original graph**. If they belong to the same block, the intersection has size at least $m-2$. If they belong to different blocks, the intersection lies in the union of their cross-block neighbors, of size at most $2\tau<m-2$. On a YES input this test recovers exactly the nonempty intersections of the blocks with $V\setminus X$. Reject if the relation is not transitive or if there are more than $m$ classes. Otherwise, add empty classes until there are $m$. Choose which class represents the short block. For each subset $S\subseteq X$, test whether it completes the designated class to a clique of the required size. A subset dynamic program processing the classes in sequence takes $3^{|X|}\mathrm{poly}(N)$ time, giving the claimed bound. Inclusion–exclusion reduces this to $2^{|X|}\mathrm{poly}(N)$. Let $A_i(Y)$ count the subsets of $Y\subseteq X$ that can complete class $i$, and obtain these counts together by the subset zeta transform. Then $\sum_{Y\subseteq X}(-1)^{|X|-|Y|}\prod_i A_i(Y)$ counts the choices that cover $X$. The total number of vertices required to complete the classes is exactly $|X|$, so any such cover is disjoint. On a NO input, acceptance would require an actual partition.

Conversely, for every fixed $\delta>0$, 3-COLORING can be encoded on a single explicit edge-count layer at distance at most $O(m^{1+\delta})$ above $W$. Even the degree of each labeled vertex can be fixed. Given a graph $H$ on $n$ vertices, take $m=\max(2n+6,\lceil n^{\lceil1/\delta\rceil}\rceil)$. Create a $K_{m-2}$, $m-4$ copies of $K_m$, and a core on $3m$ vertices. Inside the core, make three groups of $m-n$ vertices each. Each group is a clique, and there are no edges between distinct groups. Join all three groups to all $3n$ free vertices. To form the graph induced by the free vertices, first adjoin $2n$ isolated vertices to $H$, then take the complement. Each of the three full blocks in the core must contain one whole group and $n$ free vertices. Thus the core can be filled exactly when $H$ is 3-colorable. The $2n$ free filler vertices can balance any proper 3-coloring. The core always contains a $K_{m+n}$, so every NO instance lies outside the original Haken–Cook promise.

To preserve degrees, assign a distinct fixed copy $D_i$ of $K_m$ to each $i\in V(H)$. In $D_i$, reserve a vertex $d_{ij}$ for every $j\ne i$. For each pair $i,j$, if $ij\notin E(H)$, include the core edge $ij$ and the extra edge $d_{ij}d_{ji}$. Otherwise replace those two edges with $i d_{ji}$ and $j d_{ij}$. The two settings contribute equally to the degree of each of the four endpoints. The endpoints of any edge from the core to the outside have no common neighbor. Its outside endpoint is adjacent to only one core vertex, and that core vertex has no other neighbor in the same outside clique. An outside endpoint joined to the core has no paired edge to another outside clique. No triangle can therefore meet both the core and the outside. All target blocks have size at least three, so the original equivalence still holds. The total number of edges is always

$$
W+6mn-3n^2+\binom n2.
$$

This explains how NP-hard instances can persist at a fixed edge count and even with a fixed degree vector. All inputs of the same weight form an antichain, and on the layer of weight exactly $w$ one has $\neg x_i=[|x_{-i}|\ge w]$. A superpolynomial lower bound for monotone Boolean circuits on this single-layer family would therefore already yield a lower bound for general Boolean circuits. Valiant gave a quantitative slice simulation. Rosenbloom proved that monotone real circuits of linear size compute every slice function. The original counting argument, which covers arbitrary binary monotone real gates, cannot be applied directly here. [Valiant](https://doi.org/10.1137/0215037) · [Rosenbloom](https://web.vu.lt/mif/s.jukna/boolean/Rosenbloom.pdf)

## Finite checks

For the edge-count padding construction, we used $m=10$, giving 98 vertices. The active part encoded $2\times2$ perfect matching. There were 1,215 free edges. We tested all 512 binary encodings on nine consecutive edge counts and, for each encoding, all 16 matching inputs. All 8,192 cases gave the designated common encoding state. We decided BMS by checking the assignments to main and auxiliary rows actually permitted by the anchors. Every answer agreed with the matching truth value.

For the exact residue boundary we took $m=4,k=3$, giving 14 vertices, 91 possible edge bits, and $W=19,H=81$. We checked every upward single-bit transition among all 512 source matrices. The graph-valued map was monotone on every transition. The six edge-minimal positive instances and fifteen edge-maximal negative instances mapped to the required weights. For each of the 62 moduli on the lower-bound side, we enumerated cliques from the actual adjacency relation and checked exact cover. All 1,302 cases gave the common residue and the expected positive or negative answer. To accommodate every modulus at this small size, the construction used both pairs of fillers from different rows and edges from an anchor to a filler in another row that could always be deleted.

For the fixed-degree reduction we tested all 64 labeled graphs on $n=4$ vertices and all 1,024 on $n=5$. At each size, the output degree vectors agreed coordinate by coordinate and no triangle crossed between the core and the outside. A search for a 3-coloring of the actual core complement with equal-sized color classes gave 63 and 958 YES instances, respectively. Both results agreed on every graph with direct exhaustive 3-coloring of the original input. These finite checks test the constructions. The asymptotic conclusions rely on the proofs above.
