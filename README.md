# Scanpy 原生 batch-balanced kNN 图

本仓库把锁定版 BBKNN 的按批次配额近邻图能力迁移进锁定版 Scanpy，形成一个
Harbor single-step 算法迁移题。Agent 修改 `/testbed` 中的 Scanpy；独立 verifier
在没有候选可访问 BBKNN 的条件下，对比“原 Scanpy + 原 BBKNN”和“修改后的
Scanpy”。

## 当前状态

状态：`source_materialized`。

- Scanpy 与 BBKNN 的源码 commit 已锁定并物化；
- 数值范围与公共 API 已校准；
- Harbor runner、fixtures、grader、Oracle 和验收证据正在实现；
- 当前 README 不宣称题目已经通过验收。

## 受限算法范围

- 给定 `adata.obsm[use_rep]` 中已计算好的 PCA/embedding，不把 PCA 本身纳入迁移；
- 每个 query cell 从每个 batch 恰好选择 `neighbors_within_batch` 个邻居；
- 支持精确 Euclidean 和 cosine 距离，不允许近似索引；
- batch label 必须是非空字符串；每个 batch 至少有 `neighbors_within_batch` 个 cell；
- cosine 输入中的每一行必须具有非零范数；
- 距离相同则按字符串 cell ID 的字典序打破平局，与输入行顺序无关；
- 自身属于自身 batch 的候选池，因此可占该 batch 的一个零距离名额，与 BBKNN
  的配额语义一致。

宿主 API 为 `scanpy.pp.batch_balanced_neighbors`。它写入 CSR distance/
connectivity 矩阵，并在 `adata.uns[key_added]` 保存按 canonical batch 顺序排列的
三维邻居索引和距离。

## 隔离模型

Agent 环境包含原始 Scanpy `/testbed`、只读 BBKNN 源码与公开样例，供阅读和实现。
Harbor 收集修改后的 `/testbed` 后停止 Agent 环境，再启动独立 verifier。Verifier
先在私有 reference 区运行锁定 BBKNN，随后删除 reference/donor，并以非 root UID
运行候选 Scanpy。候选阶段不能联网、不能 import BBKNN、不能读取 `/tests`，也不能
修改 `/testbed`。

最终验收将在本页记录 Oracle、NOP、near-miss、回归测试和隔离门的实际结果。
