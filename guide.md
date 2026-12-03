# Witnesses and edge counts in the broken mosquito screen problem

Take a graph on 14 vertices consisting of three disjoint 4-cliques and an edge joining the remaining two vertices. These four groups certify a yes-instance of the broken mosquito screen problem (BMS). Each 4-clique contributes six edges, so the witness contains exactly $3\times6+1=19$ edges. Adding edges between the groups does not affect the validity of the witness.

In general, BMS asks whether the $v=m^2-2$ vertices of a graph can be partitioned into $m-1$ groups of size $m$ and one group of size $m-2$, each inducing a clique. A minimal witness therefore consists of exactly

$$
W=(m-1)\binom{m}{2}+\binom{m-2}{2}
$$

edges.

## Enumerating a given witness

A small detail in §3.1 of [Voda’s preprint](https://arxiv.org/html/2612.04069v1#S3.SS1) determines what an enumeration can do. Its inputs are an index $i$ and a particular minimal witness $\delta$. So before we choose what to return at index $i$, we already have every edge of $\delta$.

Fix an ordering of all pairs of vertices. At index $i$, return the first $i+1$ edges of $\delta$ in this ordering, for $i=0,\ldots,W-1$. The enumeration starts at a singleton, ends at $\delta$, and adds exactly one edge at each step. It satisfies §3.1, with the same index range for every witness at a given $m$.

Theorem 3.8 asserts that **every** system satisfying §3.1 has at least $(3/4)1.8^{\lfloor\sqrt{m/8}\rfloor}$ indices for $m\ge 8$. Our system uses nineteen indices in the fourteen-vertex example and, in general,

$$
q_{\max}+1=W=\Theta(m^3).
$$

For sufficiently large $m$, the claimed lower bound exceeds $W$. This disproves Theorem 3.8 as stated and invalidates a step in the preprint’s final argument. The short enumeration uses a witness supplied by definition. Given just a graph, an algorithm would still have to decide whether such a witness exists.

## How much information does the edge count provide?

Put the witness away and look again at the graph. Even without knowing a partition, we could reject a fourteen-vertex graph with only eighteen edges. How much more could a circuit do if we gave it the edge count modulo $Q$?

In this model the circuit sees every adjacency bit and may freely decode the remainder to select a branch. Each branch uses AND and OR on the adjacency bits. Once the branch is fixed, adding edges can only preserve its answer or change a no to a yes.

Write

$$
N=\binom{v}{2},\qquad
H=N-\binom{m+1}{2}.
$$

Here $N$ is the total number of possible edges, $W$ is the minimum edge count of a yes-instance, and $H$ is the maximum edge count of a no-instance.

For our fourteen-vertex example, start with all $N=91$ possible edges and delete the ten edges among five chosen vertices. These five vertices are now independent. Any partition into four groups must place at least two of them together, so no valid witness exists. We have constructed a no-instance with 81 edges. Showing that every graph on fourteen vertices with at least 82 edges admits the required partition takes a separate argument. The [proof of the extremal bound](bms_prior_art_audit.en.md#extremal-weights) establishes the general formula for $H$.

By adding edges to a sparsest yes-instance or deleting edges from a densest no-instance, we obtain both kinds of instances at every weight in $[W,H]$. This mixed interval contains

$$
L=H-W+1
$$

distinct edge counts.

For $m=4$, there are 63 counts from 19 through 81. Take $Q=62$. The 19-edge graph we started with has a witness. The 81-edge graph with five independent vertices has none. Both report remainder 19. Increase $Q$ by just one, to 63, and every count in that interval has its own remainder.

When $Q\ge L$, the remainder identifies the exact weight $w$ of any input within the mixed interval. Suppose the circuit needs to test whether an edge $a$ is absent. If $a$ is absent, the other edges total $w$; if it is present, they total $w-1$. Thus, on this layer, the negative literal for $a$ is equivalent to the monotone predicate “at least $w$ other edges are present.”

Now take any ordinary BMS circuit and compute each gate alongside its complement. De Morgan’s laws let us use AND and OR throughout, provided we can supply the negated input bits. On a layer of known weight $w$, the test above supplies exactly those bits. At weights below $W$ or above $H$, thresholds on the total edge count force the answer to no or yes, respectively. The resulting simulation has polynomial overhead.

## What survives when two counts coincide

At $Q=62$ the two example graphs choose the same branch, but the branch can still inspect every edge. To force a size lower bound we have to ask what that branch must do on *all* witnesses and on *all* no-instances of a suitable weight.

For $Q<L$, put

$$
e=(H-W)\bmod Q.
$$

The weights $W$ and $H-e$ have the same remainder. The corresponding branch must therefore accept every minimal witness graph, which has exactly $W$ edges, and reject every no-instance with exactly $H-e$ edges. Deleting $e$ edges from a densest no-instance provides examples of the latter.

Now keep that branch fixed. In the fourteen-vertex example, adding one edge to our 19-edge witness changes the remainder to 20. The overall circuit would select another branch, yet we know what the old branch would return on the new graph: it accepted the witness, so by monotonicity it still returns yes. In general the fixed branch accepts every supergraph of a $W$-edge witness and rejects every subgraph of an $(H-e)$-edge no-instance. This is what lets us use it on graphs of other weights.

To see how these constraints lead to a lower bound, consider the promise problem of distinguishing a graph containing a $k$-clique from one admitting a colouring with $c<k$ colours. Passing to the complement turns the clique into a set of $k$ independent vertices and the colouring into a partition into $c$ cliques.

The padding construction extends the clique partition into a BMS witness. In the independent-set case, it extends the independent set to $m+1$ vertices, ruling out a BMS partition for exactly the same reason that five independent vertices ruled out four groups in our fourteen-vertex example. The construction also leaves enough unused pairs to embed this padded graph in a no-instance with exactly $H-e$ edges.

The fixed branch must therefore distinguish the two padded families. Taking its dual after the padding (exchanging AND and OR and swapping constants) gives a monotone circuit for the original clique-versus-colouring problem. For the [parameters used in the reduction](bms_prior_art_audit.en.md#modular-lower-bound), the monotone lower bound of [de Rezende and Vinyals](https://doi.org/10.4230/LIPIcs.CCC.2025.36) rules out a small circuit for that problem.

For every $1\le Q<L$, the resulting circuit size lower bound is

$$
2^{\Omega(m/\log m)}.
$$

Below $L$ this is an absolute size lower bound. At and above $L$ the guarantee is relative to the size of an ordinary circuit for BMS. Whether such an ordinary circuit can have polynomial size remains open.
