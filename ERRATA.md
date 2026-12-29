# Erratum / 勘误

**29 December 2026 · v1.0.1**

## English

Section 1 (p. 1) of v1.0.0 incorrectly states that selecting one whole copy of K₄ in the graph formed by joining two disjoint copies of K₄ by a perfect matching yields a 2-dominating set. Each vertex in the other copy then has only one selected neighbor.

The correct construction selects two vertices in each copy. Every unselected vertex has two selected neighbors within its own copy. Together with the original lower-bound argument, this proves that the graph has 2-domination number 4.

This correction does not change Theorem 1 or its proof.

## 简体中文

v1.0.0 第一节（第 1 页）中，由两个互不相交的完全图 K₄ 经完美匹配连接而成的示例，误称选取一侧全部四个顶点即可得到二控制集。实际上，另一侧每个顶点仅有一个入选邻点。

正确构造是两侧各选两个顶点。每个未入选顶点在其所在的完全图内均有两个入选邻点。结合原有的下界论证，仍可得该图的二控制数为 4。

本次勘误不改变定理 1 及其证明。
