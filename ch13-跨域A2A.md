# 第 13 掌 · 密云不雨 · 跨域A2A

| 项 | 值 |
|----|----|
| 系列文章 | <https://cloud.tencent.com/developer/article/2752092> |
| 配套视频 | <https://cloud.tencent.com/developer/video/87784> |
| 分支 | `chapter/13-a2a-nacos` |
| PR | [#44](https://github.com/lifuchun522/springaialibabapractice/pull/44) |
| 标签 | `ch13` |
| 设计文档 | [docs/ch13-跨域A2A.md](https://github.com/lifuchun522/springaialibabapractice/blob/main/docs) |
| 验收记录 | [docs/ch13-验收记录.md](https://github.com/lifuchun522/springaialibabapractice/blob/main/docs) |

## 本章交付

跨服务 A2A：知识 Agent 独立进程（独立库、独立 jar）；能力声明 + 任务生命周期 + 流式 + 版本协商；发现层可换（Nacos / 静态表），贯穿 traceId 可对账

## 验收记录（节选自查，完整证据见仓库文档）

```console
$ ./mvnw -B -ntp clean verify
[INFO] Tests run: 115, Failures: 0, Errors: 0, Skipped: 0 -- digital-human（含本章 3 个用例）
[INFO] Tests run:   5, Failures: 0, Errors: 0, Skipped: 0 -- digital-human-mcp
[INFO] Tests run:   4, Failures: 0, Errors: 0, Skipped: 0 -- knowledge-agent（A2A 协议契约）
[INFO] BUILD SUCCESS
```

| 用例 | 对应标准 |
|------|----------|
| `card_shouldDeclareCapabilitiesSoCallersNeedNoCode` | #1：能力声明里能看出「你是谁、你会什么、怎么访问」 |
| `create_shouldRejectMissingOrMismatchedVersionExplicitly` | #4：缺版本头 400、版本不兼容 409 且消息含两个版本号 |
| `task_shouldHaveLifecycleAndStreamPartialResults` | 任务状态机 SUBMITTED → WORKING → COMPLETED |
| `cancel_shouldBeDefinedSoNoTaskIsLeftHanging` | 「谁有权取消」在协议里定义 |
| `next_shouldRoundRobinAcrossInstancesSoTrafficIsObservable` | #2：轮询，可观察 |
| `next_shouldFailExplicitlyWhenNoInstanceIsAvailable` | 无实例时明确失败，不给兜底答案 |
| `protocolVersion_shouldMatchBetweenClientAndServerCopies` | 两端协议常量不漂移 |

---

返回 [Home](Home) ｜ 下一掌：第 14 掌（代码待落地，[文章](https://cloud.tencent.com/developer/article/2752091)与视频已发布）

> 本掌与文章口径的差异、以及实测中发现的坑，都写在仓库的 `docs/ch13-验收记录.md` 里，不做粉饰。
