# A lower bound for negation-limited circuits computing the full BMS decision problem

Proof note · December 3, 2026

**Proposition.** Let $N=\binom{m^2-2}{2}$ be the number of input bits of Voda's $\mathrm{BMS}_m$. For every fixed $D>0$ and all sufficiently large $m$, every circuit of size at most $N^D$ that computes $\mathrm{BMS}_m$ uses at least

$$
\log N-2\log\log N-2\log\log\log N-O_D(1)
$$

NOT gates. All logarithms are base two. Circuits have unrestricted depth and fan-out, AND and OR gates have fan-in two, and complemented input variables are not available for free. The proposition gives a lower bound for a restricted class of nonmonotone circuits. The counterexample to Theorem 3.8 of the original preprint still applies, and the claimed lower bound for unrestricted circuits remains unproved.

The proof transfers a first-NOT-gate elimination lemma and a monotone circuit lower bound to BMS by an explicit monotone projection. We give the projection below, identify the results it uses, and report finite checks of the construction. This note does not give a comprehensive priority search or a formal verification. See [Voda's definition of the decision problem](https://arxiv.org/html/2612.04069v1#S2.SS2) and the [companion prior-work audit](bms_prior_art_audit.en.md).

## 1. Turning the negation lower bound into a path problem

Let $h:\lbrace 0,1\rbrace^q\to\lbrace 0,1\rbrace$ be a nonconstant monotone function. On pairwise disjoint input blocks, define

$$
T_0=h,\qquad T_{d+1}(X,Y,Z)=T_d(Y)\ \lor\ \bigl(T_d(X)\land h(Z)\bigr).
$$

Write $L_{\le d}(f)$ for the minimum size of a circuit for $f$ that uses at most $d$ NOT gates. Kardeş's Lemma 2.1 and Remark 2.2 give $L_{\le d}(T_d)\ge L_{\le0}(h)$. The remark explicitly lists the asymmetric three-input function used here. [Kardeş, §2](https://arxiv.org/html/2612.00464v1#S2)

The proof is by induction. Suppose a circuit of size less than $L_{\le0}(h)$ computes $T_{d+1}$ with at most $d+1$ NOT gates. If it has no NOT gate, setting $X=\mathbf1,Y=\mathbf0$ gives a monotone circuit for $h$ smaller than $L_{\le0}(h)$. Otherwise, let $g$ be the input to the first NOT gate in topological order. Its monotone subcircuit is too small to compute $h$ under that restriction, so there is a $z$ for which $g(\mathbf1,\mathbf0,z)\ne h(z)$. If the two values are 1 and 0, respectively, set $X=\mathbf1,Z=z$. By monotonicity, $g$ is then identically 1, and $T_{d+1}$ reduces to $T_d(Y)$. If the values are 0 and 1, set $Y=\mathbf0,Z=z$. Now $g$ is identically 0, and $T_{d+1}$ reduces to $T_d(X)$. Either restriction eliminates a NOT gate, and the induction hypothesis gives the contradiction.

View the recursion of depth $j$ as a binary tree. Each internal node and each leaf carries an independent input to $h$, for a total of $2^{j+1}-1$ copies. Then $T_j=1$ exactly when some root-to-leaf path satisfies two conditions: $h=1$ at every node where the path turns left, and $h=1$ at its leaf. A right turn requires no test at that node. Thus an accepting certificate consists of a $j$-bit path address and at most $j+1$ seed certificates.

## 2. Reading an addressed input bit from a pair of vertices

Suppose $h$ has an NP verifier of size $\mathrm{poly}(q)$. We first construct a graph whose vertices are arranged in groups. The goal is to select one vertex from each group so that every two selected vertices are compatible. The edge between a pair of candidates is labelled by a constant 0 or 1, or by a single source input bit. Split the path address into a global prefix $B$ of $b$ bits and a suffix $A$ of $a=j-b$ bits.

**Choosing the address.** One global group offers all $2^b$ choices of $B$. Number the levels $\ell=0,\ldots,j$, with the root at 0 and the leaf at $j$. For each level and each coordinate $u\in[q]$, create a group with options $(A',z_u)$, where $z_u\in\lbrace 0,1\rbrace$ and $A'$ is a possible prefix of $A$ of length

$$
d_\ell=\max\lbrace 0,\min(\ell+1,j)-b\rbrace.
$$

Options from two such groups are compatible only if one address label is a prefix of the other. Labels of equal length must agree. The labels at the leaf level have length $a$, so a compatible choice determines a unique $A$.

**Reading the input.** The global option $B$ and the option $(A',z_u)$ in group $(\ell,u)$ together specify all the address bits needed to identify the current tree node and the turn at that level. If this is the leaf or the path turns left here, and $z_u=1$, label the edge between the two options by $x_{\mathrm{node},u}$, the source input bit at coordinate $u$ of the corresponding node. In all other cases, label the edge by 1. At each level that requires a test, the selected vector therefore satisfies $z^\ell\le x_{\mathrm{node}}$. The endpoints themselves specify the column, level and address. Assigning the edge label requires neither a computation gate nor a complemented input variable.

**Verifying the seed.** At each level, add a fixed 3-CNF encoding of the verifier for $h(z^\ell)=1$, with variables for the NP certificate and the gate values. Give each clause a small group of its own whose options are the literals that could make the clause true. Choices from different clauses are incompatible if they are complementary literals. A chosen literal involving $z_u$ must also agree with the selected bit in group $(\ell,u)$. A consistent choice exists exactly when there is an accepting certificate at that level. The standard gate-by-gate truth-table encoding of a circuit as a 3-CNF has size $\mathrm{poly}(q)$ here. None of the options in the verifier groups needs to store a tree address. At a level where no test is required, choose $z^\ell=\mathbf1$, which has a certificate because $h$ is monotone and nonconstant. At a level where a test is required, use

$$
h(x)=1\quad\Longleftrightarrow\quad \exists z\le x\ \ h(z)=1.
$$

It follows that a clique meeting every group in one vertex exists exactly when $T_j=1$.

**Size.** Let $D_0$ be the number of groups and $p$ the total number of candidate vertices. Since $\sum_{\ell=0}^j2^{d_\ell}=O(j+1+2^a)$, we have

$$
D_0=O((j+1)\mathrm{poly}(q)),\qquad
p=O\bigl(2^b+q2^a+(j+1)\mathrm{poly}(q)\bigr).
$$

When $j\ge\log q$, take $a$ to be an integer nearest to $(j-\log q)/2$. Then

$$
p=O\bigl(\sqrt{q2^j}+(j+1)\mathrm{poly}(q)\bigr).
$$

The square root in the candidate count comes from two choices: we store the global prefix only once, and the early levels store only the suffix bits they have already used.

## 3. Realizing the transversal clique as a full-sized BMS block

Suppose group $s$ has $p_s\ge1$ options. The construction below works when $m\ge C(D_0+\sqrt p+1)$ for a sufficiently large absolute constant $C$. A BMS partition has $m-1$ full blocks of size $m$ and one short block of size $m-2$.

1. Introduce an isolated $K_{m-2}$. It must occupy the unique short block. In the rest of the graph, place $m-1$ pairwise nonadjacent anchors, so that each full block contains exactly one anchor. Think of the block at each anchor as a row. Designate one row as the main row and reserve $D_0$ places in it for options.
2. Give group $s$ its own reserve rows, leaving exactly $p_s-1$ places for options across those rows. Each row can provide up to $m-1$ places, so the number of reserve rows needed is at most $D_0+p/(m-1)$. The rows of the remaining anchors have no places reserved for options. Complete the unreserved part of each row with private filler vertices. Each filler is adjacent to only its own anchor among all anchors, so it is forced into that row.
3. Among the anchors, each option vertex is adjacent only to the main anchor and the reserve anchors for its group. Join all pairs of options from the same group. For pairs from different groups, use the compatibility graph of §2. Join every filler to all options and to all other fillers. The main and reserve rows have $D_0+\sum_s(p_s-1)=p$ option places altogether. Including the short block, the graph has exactly $m^2-2$ vertices.

The reserve places for group $s$ can accommodate only $p_s-1$ of its options, so at least one option from each group must enter the main row. That row has exactly $D_0$ places, hence it receives precisely one from every group. Requiring the main row to form a clique enforces exactly the compatibility conditions of §2. Conversely, given a clique meeting all groups, put its vertices in the main row and distribute the remaining options arbitrarily among their own group's reserve places.

With enough slack in $C$, we can leave two full rows without any options. Their $2(m-1)$ fillers are pairwise adjacent, so every graph produced by the projection contains $K_{m+1}$. In the original BMS promise problem every negative instance must admit a partition into $m$ independent sets. All negative instances produced here lie outside that promise. This is consistent with the polynomial-time separator for the original promise problem. [Pudlák, *On reducibility and symmetry of disjoint NP-pairs*](https://eccc.weizmann.ac.il/report/2001/044/)

## 4. Choosing the parameters

An explicit monotone function of Harnik and Raz in NP, on $q$ input bits with $q$ prime, satisfies

$$
L_{\le0}(h_q)\ge 2^{\Omega(\sqrt q/\log q)}.
$$

A certificate is a polynomial over a finite field. The number of distinct values required by the definition and the corresponding input bits can be checked in $\mathrm{poly}(q)$ time. The monotone lower bound above is due to Cavalar, Kumar and Rossman. For each fixed $D$, take $q$ to be a prime near a constant multiple of $(\log N)^2(\log\log N)^2$. By choosing the constant as a function of $D$, we can make the lower bound exceed $N^D$. [Cavalar, Kumar and Rossman, Theorem 2.19](https://eccc.weizmann.ac.il/report/2020/181/revision/2/download/#page=12) · [Kardeş, parameters in §3](https://arxiv.org/html/2612.00464v1#S3)

Choose the largest $j$ for which $q2^j\le c N$, where $c>0$ is a sufficiently small absolute constant. Then $(j+1)\mathrm{poly}(q)=\mathrm{polylog}(N)=o(m)$ and $\sqrt{q2^j}\le \sqrt{cN}=O(\sqrt{c}\cdot m^2)$. All capacity conditions in §3 hold. Since we have a monotone projection, substituting constants and source input bits into a BMS circuit gives a circuit for $T_j$ without increasing its size or its number of NOT gates. The lower bound in §1 therefore rules out circuits of size at most $N^D$ using at most $j$ NOT gates. Finally,

$$
j=\log N-\log q-O(1)
  =\log N-2\log\log N-2\log\log\log N-O_D(1).
$$

For a seed computable in P, use bipartite perfect matching. A $k\times k$ matching instance has $q=k^2$ input bits. Rao gives a monotone lower bound of $2^{\Omega(\sqrt k)}$. Taking $k\asymp_D(\log N)^2$, the same projection already shows that $\log N-4\log\log N-O_D(1)$ NOT gates are necessary. Thus even a source function evaluable in polynomial time can force a negation budget close to $\log N$. [Rao, ECCC TR26-129, revision 5](https://eccc.weizmann.ac.il/report/2026/129/)

## 5. The gap to unrestricted circuits

Fischer's theorem converts any polynomial-size Boolean circuit on $N$ input bits, with polynomial overhead, into one with at most $\lceil\log(N+1)\rceil$ NOT gates. For monotone functions in $\mathrm{P/poly}$, Kardeş can save any fixed constant from this upper bound. Ruling out polynomial-size BMS circuits at a budget only a fixed constant below Fischer's bound would therefore reach the original unrestricted lower-bound question. The gap in the present result still grows with $N$. [Fischer, Theorem 4.3](https://engineering.yale.edu/application/files/8117/3688/9867/tr1104.pdf#page=20) · [Kardeş, §5](https://arxiv.org/html/2612.00464v1#S5)

For this asymmetric recursion, using disjoint copies imposes a provable limit. Count only the seed's essential input variables, and let their number be $q'$. Every essential variable of every seed remains essential to $T_j$: fixing the other branches to constants can restrict the output to any designated copy. A monotone projection therefore requires $(2^{j+1}-1)q'\le N$. On the other hand, any monotone function on $q'$ variables has a monotone DNF of size $O(q'2^{q'})$. To rule out size $N^D$ solely through the seed's monotone lower bound, we must have $q'=\Omega_D(\log N)$. Combining these inequalities, even an ideal seed can take this disjoint-copy projection method only as far as $j\le \log N-\log\log N+O_D(1)$. This limitation leaves open recursions that share inputs and other approaches to unrestricted circuit lower bounds.

## 6. Small-instance checks and attribution

The finite checks used a version of the path encoding specialized to $2\times2$ perfect matching. In place of the general verifier of §2, each row at each level chooses its matching column directly, and columns selected at the same level must be distinct. For $j=1$, both address splits were tested on all 4096 inputs and agreed with the asymmetric recursion on every input. There were 2233 accepting inputs and 6 minimal positive inputs. For $j=2$, the checks covered all 128 combinations of Boolean outputs of the seven seeds and another 5000 inputs of 28 bits each, again with full agreement. A separate small instance embedded the transversal-clique encoding for $j=1,k=2$ into $\mathrm{BMS}_8$ on 62 vertices. Enumerating admissible cliques and checking exact cover again gave 6 minimal positive inputs. These tests check the matching-seed encoding on finite instances. The asymptotic claim rests on the proof above.

Kardeş gives the choice of asymmetric gate and the first-NOT elimination argument. The seed lower bounds are due to Cavalar, Kumar and Rossman, and to Rao, respectively. This note separately derives the path-address compatibility graph, its projection to the full BMS decision problem, and the parameter choices. In a contemporaneous preprint on HALF-CLIQUE, Andrades also reports an improvement approaching the logarithm of the number of input bits. That preprint leaves the proof of its strongest version for a subsequent exposition. We make no priority claim on this basis. Transferring the known lower bounds for other functions to BMS requires the projection proved here. [Andrades, AI declaration](https://arxiv.org/html/2611.41792v1)
