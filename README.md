# Monotone circuits with modular edge-count information

Research notes on the broken mosquito screen problem (BMS), monotone Boolean circuits, and the information carried by the number of edges in a graph. These notes were developed and checked with substantial AI assistance. They are preliminary and have not been peer-reviewed.

[Witnesses and edge counts in the broken mosquito screen problem](guide.md) walks through the counterexample, then uses the same 14-vertex graph problem to explain why knowing the edge count modulo $Q$ can change what a monotone circuit can compute efficiently.

## A counterexample to Theorem 3.8 of arXiv:2612.04069v1

In §3.1, the enumeration is allowed to depend on the particular witness. Fix any order on all possible edges. For a minimal BMS witness $\delta$ with ordered edges $e_1,\ldots,e_W$, take its $q$-th partial witness to be $\lbrace e_1,\ldots,e_{q+1}\rbrace$ for $0\le q<W$. The first set has one edge, each step adds exactly one, and their union is $\delta$. This meets the stated definition with $q_{\max}+1=W$. Since $W=(m-1)\binom m2+\binom{m-2}2=\Theta(m^3)$, for sufficiently large $m$ it contradicts the lower bound $(3/4)1.8^{\lfloor\sqrt{m/8}\rfloor}$ in Theorem 3.8. The final argument of the preprint uses that theorem. [Voda, §§3.1 and 3.8](https://arxiv.org/html/2612.04069v1#S3.SS1)

## Research notes

| Note | English | 中文 |
| --- | --- | --- |
| Proofs and prior work, including the stronger lower bound and the extension to CLIQUE | [Read in English](bms_prior_art_audit.en.md) | [中文原文](bms_prior_art_audit.md) |
| Edge-count advice, the original matching construction, and an algorithm near the sparsest witnesses | [Read in English](bms_weight_advice.en.md) | [中文原文](bms_weight_advice.md) |
| A bounded-negation lower bound for BMS | [Read in English](bms_negation_bound.en.md) | [中文原文](bms_negation_bound.md) |

The independent circuit results concern a restricted model. If $W$ is the smallest edge count of a yes-instance and $H$ the largest edge count of a no-instance, the notes give an exponential size lower bound when $Q<H-W+1$ and a polynomial-overhead simulation of general circuits when $Q\ge H-W+1$, assuming the full residue of the edge count modulo $Q$ is available for free. This leaves the unrestricted circuit complexity open.
