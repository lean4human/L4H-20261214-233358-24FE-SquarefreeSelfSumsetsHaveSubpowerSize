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

## Source attribution

Authors: Paul Erdős, András Sárközy

Location: Printed p. 117, section 1, first proposed replacement for the upper bound in equation (2), for every positive exponent.

Erdős and Sárközy proved a logarithmic lower bound and an upper bound of three quarters power times a logarithm in their 1987 paper. Sergei V. Konyagin improved both bounds in 2004, in Theorem 1 and Theorem 3. Skyler Niedzielski formalized the two 1987 bounds in Palomar entry 000059, version 1. The cited bounds leave the conjectured growth condition unresolved.

Previous manuscript commit: `1463a23c191a86cef9d0ae15fdde94ebd09cf343`

## 中文题名

厄尔德什与萨尔科齐关于无平方因子和集的任意正幂上界猜想（厄尔德什第 1109 题）

## 中文题面

考虑上界

$$f(N)<N^{\varepsilon}.$$

对每个实数 $\varepsilon>0$，是否都存在整数阈值 $N_0\ge2$，使该上界对所有整数 $N\ge N_0$ 成立？

## 中文假设

对每个正整数 $N$，考虑满足 $A\subseteq[1,N]\cap\mathbb{N}$ 且 $A+A=\{a+a'\mid a,a'\in A\}$ 中每个元素都无平方因子的集合。条件包括每个 $a\in A$ 的自和 $2a$。令 $f(N)$ 为所有这类 $|A|$ 的上确界。空集满足条件，且所有可行集都位于有限区间内，因此有可行集的大小恰为 $f(N)$。

## 中文来源说明

Paul Erdős 与 András Sárközy，Acta Mathematica Hungarica 50（1987）。印刷第 117 页第 1 节，式（2）后提出的第一项上界，指数为任意正数。

## Mathematical value

The extremal size controls how many integers in an interval can have all their pairwise sums squarefree. This conjecture asks whether the upper bound can have arbitrarily small positive exponent.

## 中文价值说明

该极值衡量有限区间内能同时满足所有两两和均无平方因子的整数数目。猜想要求把上界的正指数降到任意小。
