# Witnesses and edge counts in the broken mosquito screen problem

Take a graph on 14 vertices containing three disjoint 4-cliques and one additional edge, together covering all the vertices. These four groups certify a yes-instance of the broken mosquito screen problem (BMS). Each 4-clique contributes six edges, so the certificate requires exactly $3\times6+1=19$ edges. Any additional edges between the groups are immaterial.

In general, BMS asks whether the $v=m^2-2$ vertices of a graph can be partitioned into $m-1$ groups of size $m$ and one group of size $m-2$, each inducing a clique. A minimal witness therefore consists of exactly

$$
W=(m-1)\binom{m}{2}+\binom{m-2}{2}
$$

edges.

## Enumerating a given witness

The definition of a witness enumeration system in §3.1 of [Voda's preprint](https://arxiv.org/html/2612.04069v1) takes as arguments a specific minimal witness $\delta$ and an index $i$. Once we have $\delta$, there is a particularly simple way to construct such a system.

Fix an order on all pairs of vertices. At index $i$, return the first $i+1$ edges belonging to $\delta$ in this ordering, for $i=0,\ldots,W-1$. The enumeration starts at a singleton, ends at $\delta$, and each step adds exactly one edge. It satisfies §3.1, with the same index range for every witness at a given $m$.

Theorem 3.8 says that **every** system satisfying §3.1 has at least $(3/4)1.8^{\lfloor\sqrt{m/8}\rfloor}$ indices for $m\ge 8$. The system we just built uses nineteen indices in the example. Its general count is

$$
q_{\max}+1=W=\Theta(m^3)
$$

indices. For sufficiently large $m$, the claimed lower bound exceeds $W$. That disproves Theorem 3.8 as stated, and the paper uses it in its final argument. The enumeration can be short because §3.1 hands us $\delta$. An algorithm for BMS receives only the graph and still has to decide whether any such witness exists.

## How much information does the edge count provide?

Now put the witness away and keep the graph. If we count only eighteen edges, we can already answer no. Could knowing something about the count help a circuit decide the harder cases?

Suppose we supply the complete remainder of the input's edge count modulo a positive integer $Q$ for free. The circuit may decode this remainder arbitrarily to select a branch, but each fixed branch is a monotone AND/OR circuit on the original adjacency bits. Once a branch is fixed, adding edges can only keep its output the same or turn a no into a yes.

Write

$$
N=\binom{v}{2},\qquad
H=N-\binom{m+1}{2}.
$$

Here $W$ is the minimum edge count of a yes-instance, while $H$ is the maximum edge count of a no-instance.

For our fourteen-vertex example, start with all $N=91$ possible edges and delete the ten edges among five chosen vertices. These five vertices are now independent. Any partition into four groups must place two of them together, so no valid witness exists. This gives a no-instance with 81 edges. The converse, that every graph on these vertices with at least 82 edges has the required partition, takes a separate argument. The extremal lemma in the [full proof](bms_prior_art_audit.md) gives the formula for $H$ above.

By adding edges to a sparsest yes-instance, or deleting edges from a densest no-instance, we see that every weight in $[W,H]$ admits both answers. The number of integers in this mixed interval is

$$
L=H-W+1.
$$

For $m=4$, the interval runs from 19 to 81, giving $L=63$. Modulo 62, its two endpoints both report remainder 19. Modulo 63, all 63 weights in the interval have distinct remainders.

When $Q\ge L$, the remainder identifies the exact weight $w$ of any input within the mixed interval. Suppose the circuit needs to test whether edge $a$ is missing. It can count the other edges. If $a$ is missing they total $w$, and if $a$ is present they total $w-1$. The test “at least $w$ other edges are present” uses only monotone gates.

An ordinary circuit can be written using AND and OR with negations pushed to its inputs, keeping both a gate and its complement at constant cost per gate. We can now supply the missing negated inputs on each relevant layer. Below $W$ we force the answer to no, and above $H$ we force it to yes, using monotone thresholds on the total count. This simulates any given ordinary BMS circuit with polynomial overhead.

## What survives when two counts coincide

The lower bound for $Q<L$ requires more than the observation that two weights collide. Put

$$
e=(H-W)\bmod Q.
$$

The weights $W$ and $H-e$ have the same remainder. So the same branch has to accept every $W$-edge witness graph and reject every no-instance with $H-e$ edges. Deleting edges from a densest no-instance gives examples of the second kind.

Freeze this branch. By monotonicity, it must also accept every supergraph of those prescribed positive instances and reject every subgraph of those prescribed negative instances. This even pins down what that branch outputs on some graphs whose true remainder would select a different branch.

To see what this buys us, consider the problem of distinguishing a graph containing a $k$-clique from one colourable with $c<k$ colours. In the complement graph the two cases become a set of $k$ independent vertices and a partition into $c$ cliques. The padding construction extends the clique partition into a BMS witness. In the independent-set case it extends that set to $m+1$ independent vertices, just as five independent vertices ruled out four groups in our example. The construction leaves enough unused pairs to place this second graph inside a no-instance of exactly $H-e$ edges.

These are precisely the two situations on which the fixed branch already has to give opposite answers. A small branch would therefore give a small monotone circuit for clique versus colouring (exchange AND and OR when passing back from complements). The lower bound of [de Rezende and Vinyals](https://doi.org/10.4230/LIPIcs.CCC.2025.36) rules that out for the parameters used here. The [full proof (in Chinese)](bms_prior_art_audit.md) gives the construction.

For every $1\le Q<L$, the resulting circuit size lower bound is

$$
2^{\Omega(m/\log m)}.
$$

The conclusions on the two sides of $L$ say different things. Below $L$ we have an absolute size lower bound for circuits with this form of advice. From $L$ on we can match the size of an ordinary circuit up to polynomial overhead. How small an ordinary BMS circuit can be remains open.