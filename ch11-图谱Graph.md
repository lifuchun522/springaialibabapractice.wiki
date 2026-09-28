# 第 11 掌 · 鱼跃于渊 · 图谱Graph

| 项 | 值 |
|----|----|
| 系列文章 | <https://cloud.tencent.com/developer/article/2752094> |
| 配套视频 | <https://cloud.tencent.com/developer/video/87786> |
| 分支 | `chapter/11-graph-core` |
| PR | [#38](https://github.com/lifuchun522/springaialibabapractice/pull/38) |
| 标签 | `ch11` |
| 设计文档 | [docs/ch11-图谱Graph.md](https://github.com/lifuchun522/springaialibabapractice/blob/main/docs) |
| 验收记录 | [docs/ch11-验收记录.md](https://github.com/lifuchun522/springaialibabapractice/blob/main/docs) |

## 本章交付

售后流程状态图：显式归约策略（APPEND/REPLACE）、并行汇合与条件边、interruptBefore 断点、MySQL 检查点（重启后可恢复）+ 图结构导出

## 验收记录（节选自查，完整证据见仓库文档）

```console
$ ./mvnw -B -ntp clean verify
[INFO] Tests run: 107, Failures: 0, Errors: 0, Skipped: 0 -- 主应用（含本章 9 个新用例）
[INFO] Tests run:   5, Failures: 0, Errors: 0, Skipped: 0 -- MCP Server
[INFO] BUILD SUCCESS
```

本章关键断言：

| 用例 | 对应标准 |
|------|----------|
| `graph_shouldBeExportableAsDiagramWithoutReadingCode` | #1：图能导出成 Mermaid（节点与边都在） |
| `highRisk_shouldInterruptBeforeHumanReviewInsteadOfBlocking` | #2：高风险在人工确认**前**中断，调用方不阻塞 |
| `lowRisk_shouldRunThroughInOneShot` | 低风险一次跑完，不进人工节点 |
| `resume_shouldContinueFromCheckpointWithoutRerunningEarlierNodes` | #3：恢复时只执行 `humanReview → reply` |
| `resume_shouldRejectWhenHumanSaysNo` | 人工拒绝走确定性兜底话术 |
| `checkpoints_shouldBeQueryableByThreadIdSoWeCanAnswerWhereItIsStuck` | 断点状态落了盘，能回答「卡在哪一步」 |
| `appendStrategy_shouldKeepBothParallelBranchOutputs` | 归约：APPEND 保住两个并行分支的产出 |
| `replaceStrategy_shouldSilentlyLoseOneBranchOutput` | 归约反例：REPLACE 静默丢数据 |
| `undeclaredKey_shouldFallBackToReplaceJustLikeTheArticleSays` | 归约反例：不声明＝默认覆盖，同样丢 |

---

返回 [Home](Home) ｜ 下一掌：[第 12 掌](ch12-分身多Agent)

> 本掌与文章口径的差异、以及实测中发现的坑，都写在仓库的 `docs/ch11-验收记录.md` 里，不做粉饰。
