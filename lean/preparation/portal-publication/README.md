# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Infinitely many equal consecutive four-cycle versus star Ramsey numbers

## Original statement

    Are there infinitely many positive integers $n$ such that $f(n+1)=f(n)$?

## Source or original work

    S. Burr, P. Erdős, R. J. Faudree, C. C. Rousseau and R. H. Schelp, Some Complete Bipartite Graph–Tree Ramsey Numbers, Annals of Discrete Mathematics 41 (1989), pp. 79–89. Section 4, p. 89, the question whether consecutive values agree infinitely often.

## Definitions and assumptions

    Let $C_4$ be the cycle on four vertices and let $S_n=K_{1,n}$ be the star with $n$ leaves and $n+1$ vertices. Write $f(n)=R(C_4,S_n)$ for the least $N$ such that every red–blue edge coloring of the complete graph $K_N$ contains a red copy of $C_4$ or a blue copy of $S_n$. Copies are ordinary subgraphs, so a red four-cycle may have red chords.

## Source attribution

Authors: S. A. Burr, Paul Erdős, R. J. Faudree, C. C. Rousseau, R. H. Schelp

Location: Section 4, p. 89, the question whether consecutive values agree infinitely often.
第 4 节第 89 页，询问相邻值是否无穷多次相等。

The five authors pose the question and list equal values at the first two positive indices. Boza’s 2026 revision records exact small values and discusses the range in which strict increase is known.

五位作者提出此问，并在小值表中列出头两个正整数下标的取值相等。Boza 的 2026 年修订稿给出若干精确小值，并讨论已知严格递增的范围。

Previous manuscript commit: `18af3db2afc7ff7769850e350ae0a8c1d357e6b3`

## 中文题名

四圈对星图的相邻 Ramsey 数是否无穷多次相等

## 中文题面

是否存在无穷多个正整数 $n$，使得 $f(n+1)=f(n)$？

## 中文假设

设 $C_4$ 为四个顶点组成的圈，$S_n=K_{1,n}$ 为有 $n$ 个叶子、共 $n+1$ 个顶点的星图。记 $f(n)=R(C_4,S_n)$ 为满足以下条件的最小整数 $N$。完全图 $K_N$ 的任意红蓝边染色都含有红色的 $C_4$ 或蓝色的 $S_n$。这里的副本是普通子图，红色四圈可以有红色的弦。

## 中文来源说明

Burr、Erdős、Faudree、Rousseau、Schelp，《若干完全二部图对树的 Ramsey 数》，《离散数学年刊》第 41 卷，1989 年，第 79–89 页。第 4 节第 89 页，询问相邻值是否无穷多次相等。

## Mathematical value

The target asks whether adding a leaf leaves the Ramsey threshold unchanged at infinitely many sizes. Its negation says that equality ceases beyond some index.

## 中文价值说明

该目标询问增加一个叶子是否会在无穷多种星图大小上保持 Ramsey 阈值相等。否定命题表示相邻相等只出现有限次。
