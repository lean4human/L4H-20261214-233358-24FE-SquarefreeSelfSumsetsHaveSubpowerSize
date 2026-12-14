# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős–Sárközy subpower upper bound conjecture for sets with squarefree sums (Erdős Problem 1109)

## Original statement

    Consider the bound
    
    $$f(N)<N^{\varepsilon}.$$
    
    For every real $\varepsilon>0$, is there an integer threshold $N_0\ge2$ such that this bound holds for all integers $N\ge N_0$?

## Source or original work

    Paul Erdős and András Sárközy, Acta Mathematica Hungarica 50 (1987). Printed p. 117, section 1, first proposed replacement for the upper bound in equation (2), for every positive exponent.

## Definitions and assumptions

    For each positive integer $N$, take subsets $A\subseteq[1,N]\cap\mathbb{N}$ such that every element of $A+A=\{a+a'\mid a,a'\in A\}$ is squarefree. The condition includes the sums $2a$ for $a\in A$. Define $f(N)$ as the supremum of the possible cardinalities $|A|$. The empty set is admissible, and all admissible sets lie in a finite interval, so some admissible set has size $f(N)$.
