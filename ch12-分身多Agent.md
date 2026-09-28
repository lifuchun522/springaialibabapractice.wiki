# 第 12 掌 · 时乘六龙 · 分身多Agent

| 项 | 值 |
|----|----|
| 系列文章 | <https://cloud.tencent.com/developer/article/2752093> |
| 配套视频 | <https://cloud.tencent.com/developer/video/87785> |
| 分支 | `chapter/12-multi-agent` |
| PR | [#40](https://github.com/lifuchun522/springaialibabapractice/pull/40) |
| 标签 | `ch12` |
| 设计文档 | [docs/ch12-分身多Agent.md](https://github.com/lifuchun522/springaialibabapractice/blob/main/docs) |
| 验收记录 | [docs/ch12-验收记录.md](https://github.com/lifuchun522/springaialibabapractice/blob/main/docs) |

## 本章交付

多 Agent 协作：接待/知识/业务三角色各带自己的提示词、工具与记忆；Router 定首跳、角色自主 handoff、max-hops 收敛

## 验收记录（节选自查，完整证据见仓库文档）

```console
$ ./mvnw -B -ntp clean verify
[INFO] Tests run: 112, Failures: 0, Errors: 0, Skipped: 0 -- 主应用（含本章 5 个新用例）
[INFO] Tests run:   5, Failures: 0, Errors: 0, Skipped: 0 -- MCP Server
[INFO] BUILD SUCCESS
```

| 用例 | 对应标准 |
|------|----------|
| `roles_shouldNotShareAnyTool` | #2 工具边界：任何两个角色不共享工具（硬约束，代码里可断言） |
| `ask_shouldRouteThenHandoffAcrossRoles` | #1 流转：`hops = reception → knowledge`，且 `handoff` 标记不泄漏给用户 |
| `memory_shouldBeIsolatedPerRole` | #2 记忆边界：只有被调用的角色记忆增长，其它角色为 0 |
| `maxHops_shouldBoundTheHandoffChain` | 上界：一路交接也不会超过 `max-hops`，且不重复跳同一角色 |
| `response_shouldExposeEachRolesToolsSoTheBoundaryIsCheckable` | #2：工具归属对外可核对，不是「文档里说拆开了」 |

---

返回 [Home](Home) ｜ 下一掌：第 13 掌（代码待落地，[文章](https://cloud.tencent.com/developer/article/2752092)与视频已发布）

> 本掌与文章口径的差异、以及实测中发现的坑，都写在仓库的 `docs/ch12-验收记录.md` 里，不做粉饰。
