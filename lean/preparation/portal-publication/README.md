# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s asymptotic forcing threshold for generalized four-cycles

## Original statement

    For every fixed integer $t\ge 3$, is the least number of edges forcing a generalized four-cycle asymptotic to $\binom{n}{t-1}$ as the number of vertices tends to infinity? Equivalently, does
    $$\lim_{n\to\infty}\frac{F_t(n)}{\binom{n}{t-1}}=1$$
    hold for each such $t$?

## Source or original work

    Erdős Problems, no. 643, final question in the main statement. Paul Erdős, Problems and results in combinatorial analysis (1977), Section II, item 6, gives the earlier extremal formulation.

## Definitions and assumptions

    Let $n$ and $t$ be positive integers and let the edges of a simple $t$-uniform hypergraph be distinct $t$-element subsets of an $n$-element vertex set. A generalized four-cycle consists of four pairwise distinct edges $A,B,C,D$ with
    $$A\cap B=C\cap D=\varnothing,\qquad A\cup B=C\cup D.$$
    Write $M_t(n)$ for the maximum number of edges in a hypergraph avoiding this configuration.
    
    Write $F_t(n)=M_t(n)+1$ for the least integer such that every such hypergraph with at least $F_t(n)$ edges contains a generalized four-cycle. In the limit the ratio is taken for $n\ge t-1$, when its denominator is positive.
