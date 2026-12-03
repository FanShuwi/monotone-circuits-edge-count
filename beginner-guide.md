# Fourteen vertices, nineteen edges, and a witness

## 1. Start with fourteen points

Suppose we have 14 points. Some pairs of points are connected by edges. We do not give the edges directions, and we do not connect a point to itself. This is what mathematicians call a graph.

We want to divide these points into four groups, of sizes 4, 4, 4, and 2. Inside each group, every pair of points must be connected. Edges between different groups do not matter.

How many edges do we need inside a group of four?

Each point must be connected to the other three. This gives 4 × 3 = 12 connections, but we have counted every edge twice. Dividing by two gives six edges.

The group of two needs just one edge. Altogether, we need

$$
6+6+6+1=19
$$

edges.

Of course, having any 19 edges is not enough. They must form the required groups, and every listed edge must actually be present in the graph.

Such a list of exactly the required edges is called a *minimal yes-witness*. It gives us enough information to verify that the answer is yes.

The general problem, called the *broken mosquito screen problem* (BMS), uses an integer $m$ in place of 4. We will take $m\ge 4$. There are $m^2-2$ vertices, and we want $m-1$ groups of size $m$ and one group of size $m-2$.

Writing $\binom{n}{2}=n(n-1)/2$ for the number of pairs among $n$ points, a minimal witness contains exactly

$$
W=(m-1)\binom{m}{2}+\binom{m-2}{2}
$$

edges.

## 2. How many indices does a witness need?

In Voda's preprint [arXiv:2612.04069](https://arxiv.org/abs/2612.04069), Section 3.1 gives an abstract definition of a witness enumeration system.

Section 3.8 says every such system must have at least $(3/4)1.8^{\lfloor\sqrt{m/8}\rfloor}$ different index values when $m\ge 8$. The quantity being counted is $q_{\max}+1$, the number of labels available to the system.

Consider the following simple construction.

First, number all possible edges in some fixed order. Given a particular minimal witness, arrange its edges according to that order.

For illustration, suppose our list contains four edges called $a,b,c,d$, in that order. We can return the following sets:

| Index | Set returned |
|---|---|
| 0 | $\{a\}$ |
| 1 | $\{a,b\}$ |
| 2 | $\{a,b,c\}$ |
| 3 | $\{a,b,c,d\}$ |

This is only a toy example, not an actual BMS witness.

Notice that the first set contains one edge, the last contains the entire list, and every set extends the preceding set by one edge.

The same construction works for the 19-edge witness from our fourteen-point example. It also works for every value of $m$: simply return the first edge, the first two edges, and so on, until the whole witness has been returned.

This construction satisfies the definition in Section 3.1. It uses exactly $W$ indices, numbered from 0 to $W-1$.

The formula for $W$ grows cubically in $m$. For sufficiently large $m$, the lower bound in Section 3.8 exceeds every fixed power of $m$, including $m^3$. So eventually the theorem demands more labels than this valid system uses.

Where did the list come from? Section 3.1 gives the enumeration procedure the witness itself as an argument. Finding a suitable list when all we have is the graph is a separate computational problem.

In complexity theory, an efficient algorithm normally means one whose running time is bounded by a polynomial in the input length. P consists of decision problems that can be solved this efficiently. NP consists of decision problems whose yes answers have short certificates that can be verified efficiently.

The counterexample invalidates the intermediate claim used in the preprint's argument for P ≠ NP. It does not settle whether P equals NP.

## 3. Changing the rules of computation

A Boolean circuit computes with zeros and ones. Here is how its gates work.

- An AND gate returns 1 when both inputs are 1.
- An OR gate returns 1 when at least one input is 1.
- A NOT gate changes 0 to 1 and 1 to 0.

Each possible edge of our graph has an input bit indicating whether it is present.

Ordinary circuits have no special budget on NOT gates. A separately studied model allows at most $r$ NOT gates.

The remainder model studied here uses different rules. Within each fixed branch, only AND and OR operate on the edge bits. Such a branch is *monotone*: adding edges cannot change its output from 1 to 0.

However, we also receive one piece of information for free: the complete remainder when the total number of edges is divided by a positive integer $Q$.

We may use the remainder to select a branch. For instance, one branch might handle remainder 0 and another might handle remainder 1. Inside each branch, we still have only AND and OR.

## 4. Counting the possible edges

Return to our fourteen points. The maximum possible number of edges is

$$
N=14\times13/2=91.
$$

Fewer than 19 edges cannot give a yes answer.

How many edges can a no-instance have? Start with all 91 edges and erase the ten edges between five chosen points:

$$
91-5\times4/2=81.
$$

Those five points cannot occupy four groups without two sharing a group. But no two of them are connected. Therefore, this graph gives a no answer.

In general, the maximum no-instance edge count is

$$
H=N-\binom{m+1}{2},
\qquad N=\binom{m^2-2}{2}.
$$

That every graph with more edges must give a yes answer is an extremal result, not something established by our example alone.

Pick any edge count between $W$ and $H$. Starting from a yes-instance with $W$ edges, add edges until you reach that count. Its witness survives. Starting from a no-instance with $H$ edges, delete edges until you reach the same count. Deleting edges cannot create a witness. This gives graphs with opposite answers at every count in the interval. This mixed interval contains

$$
L=H-W+1
$$

integers. Here, $L=81-19+1=63$.

With $Q=62$, both 19 and 81 leave remainder 19.

With $Q=63$, all 63 consecutive counts from 19 through 81 have distinct remainders.

## 5. What the remainder changes

The notes prove that when $Q<L$, the required circuit size is at least

$$
2^{cm/\log m}
$$

for some constant $c>0$ and sufficiently large $m$.

A collision between remainders does not by itself prove this lower bound. Our fourteen-point example merely illustrates the issue.

When $Q\ge L$, the remainder identifies the exact edge count $w$ within the mixed interval.

Suppose we want to test whether an edge $e$ is absent. Ask whether at least $w$ other edges are present. If $e$ were present, there would be only $w-1$ other edges. This gives a monotone test for absence.

Outside the mixed interval, ordinary threshold tests on the total edge count handle the answer.

Using this idea, the remainder model can simulate any given ordinary BMS circuit with polynomial overhead.

A large ordinary circuit may still give a large simulated circuit. Whether BMS has a polynomial-size ordinary circuit remains open, as does P versus NP.

The [proofs and prior-work audit (in Chinese)](bms_prior_art_audit.md) also give the corresponding result for CLIQUE, the problem of finding whether a graph contains a set of a specified size with all pairs connected.