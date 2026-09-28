# 第 9 掌 · 或跃在渊 · ReactAgent

| 项 | 值 |
|----|----|
| 系列文章 | <https://cloud.tencent.com/developer/article/2752096> |
| 配套视频 | <https://cloud.tencent.com/developer/video/87788> |
| 分支 | `chapter/09-react-agent` |
| PR | [#26](https://github.com/lifuchun522/springaialibabapractice/pull/26) |
| 标签 | `ch09` |
| 设计文档 | [docs/ch09-ReactAgent.md](https://github.com/lifuchun522/springaialibabapractice/blob/main/docs) |
| 验收记录 | [docs/ch09-验收记录.md](https://github.com/lifuchun522/springaialibabapractice/blob/main/docs) |

## 本章交付

ReactAgent 主脑 + 节点事件流 + 模型调用硬上界（显式结束）+ 工具边界有限重试 + 账本随主脑一起落

## 验收记录（节选自查，完整证据见仓库文档）

```console
$ ./mvnw -B -ntp clean test
[INFO] Tests run: 91, Failures: 0, Errors: 0, Skipped: 0 -- 主应用（含本章 9 个新用例）
[INFO] Tests run:  5, Failures: 0, Errors: 0, Skipped: 0 -- MCP Server
[INFO] BUILD SUCCESS
```

本章关键断言：

| 用例 | 对应标准 |
|------|----------|
| `agent_shouldExposeFullNodeEventSequence` | #1 事件序列完整可看 |
| `agent_shouldStopAtModelCallLimitInsteadOfLoopingForever` | #2 模型调用硬上界 + 显式结束 |
| `agent_shouldRetryFailingToolAndStillAnswerUser` | #3 工具失败重试后仍能回答 |
| `agent_shouldReturnStringEvenWhenModelProducesNothing` | #4 空内容也变成一个字符串 |
| `agent_shouldRejectBlankQuestion` | 入口校验：空问题 400 |
| `call_shouldRetryUntilSuccessAndAuditOnlyTheSuccessfulAttempt` | 工具边界：重试到成功，审计逐次留痕 |
| `call_shouldGiveUpAfterMaxRetriesAndReturnReadableMessage` | 重试耗尽后仍是「一句话」 |
| `call_shouldNotRetryTimeoutBecauseWaitingLongerHelpsNobody` | 超时不重试 |
| `call_shouldShowRootCauseWhenWrapperExceptionHasNoMessage` | 无 message 的包装异常要能报出根因 |

### 上界测试为什么不能数 `getInvocations().size()`

第一版断言写成「模型被调用的次数 ≤ 9」，用 `mockingDetails(chatModel).getInvocations().size()`
去数，实测拿到 **18**，看起来像「上界没生效」。把调用按方法名分组之后真相很清楚：

```console
DIAG histogram={getDefaultOptions=10, call=8} callCount=8 modelCalls=8
```

`getDefaultOptions` 是框架构建/调用期的**非推理**调用（10 次），把它算进来就会得出
「模型被调了 18 次」的假结论。改成只数 `call(Prompt)` 之后，断言反而更强：

```java
long providerCalls = mockingDetails(chatModel).getInvocations().stream()
        .filter(invocation -> "call".equals(invocation.getMethod().getName()))
        .count();
assertThat(providerCalls).isEqualTo(LIMIT);   // 8
```

**上界不只在「我们自己的计数器」里成立，模型这一侧也真的只被调了 8 次。**

---

返回 [Home](Home) ｜ 下一掌：[第 10 掌](ch10-百阵流程)

> 本掌与文章口径的差异、以及实测中发现的坑，都写在仓库的 `docs/ch09-验收记录.md` 里，不做粉饰。
