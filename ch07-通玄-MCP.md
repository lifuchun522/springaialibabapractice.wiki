# 第 7 掌 · 突如其来 · 通玄 MCP

| 项 | 值 |
|----|----|
| 系列文章 | <https://cloud.tencent.com/developer/article/2752101> |
| 配套视频 | <https://cloud.tencent.com/developer/video/87790> |
| 分支 | `chapter/07-mcp` |
| PR | [#16](https://github.com/lifuchun522/springaialibabapractice/pull/16) |
| 标签 | `ch07` |
| 设计文档 | [docs/ch07-通玄 MCP.md](https://github.com/lifuchun522/springaialibabapractice/blob/main/docs) |
| 验收记录 | [docs/ch07-验收记录.md](https://github.com/lifuchun522/springaialibabapractice/blob/main/docs) |

## 本章交付

展厅预约拆成独立 MCP Server + MCP Client 远程发现与调用 + 错误分层

## 验收记录（节选自查，完整证据见仓库文档）

```console
$ ./mvnw -B -ntp clean test
[INFO] Tests run: 69, Failures: 0, Errors: 0 -- 主应用（digital-human）
[INFO] Tests run:  5, Failures: 0, Errors: 0 -- MCP Server（digital-human-mcp）
[INFO] BUILD SUCCESS
```

本章关键断言：

| 用例 | 钉住什么 |
|------|----------|
| `queryAvailability_shouldReturnBusinessErrorCodeInsteadOfThrowing` | 业务错误用 `{status:ERROR, error.code}` 返回，不抛异常 |
| `queryAvailability_shouldRejectMalformedDateAsInvalidArgument` | 参数错误 = `INVALID_ARGUMENT`，与业务错误分开 |
| `remote_shouldExposeDiscoveredRemoteToolsAndAuditThem` | 远程工具同样被审计包装（远程调用更要留痕） |
| `remote_shouldBeEmptyWhenMcpClientIsNotConfigured` | MCP 客户端未启用时远程集为空，不影响本地工具 |
| `discoveryCheck_shouldFailFastWhenRemoteToolListIsEmpty` | 清单为空 → 启动失败，消息里点明常见原因 |
| `discoveryCheck_shouldPassWhenRemoteToolsExist` | 有工具时正常通过 |
| `call_shouldFallBackToExceptionTypeWhenMessageIsNull` | 异常无 message 时审计留异常类型，不写「null」 |

---

返回 [Home](Home) ｜ 下一掌：[第 8 掌](ch08-入藏-RAG)

> 本掌与文章口径的差异、以及实测中发现的坑，都写在仓库的 `docs/ch07-验收记录.md` 里，不做粉饰。
