# 第 8 掌 · 震惊百里 · 入藏 RAG

| 项 | 值 |
|----|----|
| 系列文章 | <https://cloud.tencent.com/developer/article/2752097> |
| 配套视频 | <https://cloud.tencent.com/developer/video/87789> |
| 分支 | `chapter/08-rag` |
| PR | [#19](https://github.com/lifuchun522/springaialibabapractice/pull/19) |
| 标签 | `ch08` |
| 设计文档 | [docs/ch08-入藏 RAG.md](https://github.com/lifuchun522/springaialibabapractice/blob/main/docs) |
| 验收记录 | [docs/ch08-验收记录.md](https://github.com/lifuchun522/springaialibabapractice/blob/main/docs) |

## 本章交付

项目级知识库：元数据契约（projectId/docName/chunkIndex）+ 过滤检索 + 系统渲染出处 + 无依据拒答（不调模型）

## 验收记录（节选自查，完整证据见仓库文档）

```console
$ ./mvnw -B -ntp clean test
[INFO] Tests run: 82, Failures: 0, Errors: 0 -- 主应用（含本章 10 个新用例）
[INFO] Tests run:  5, Failures: 0, Errors: 0 -- MCP Server
[INFO] BUILD SUCCESS
```

本章关键断言：

| 用例 | 对应标准 |
|------|----------|
| `ingest_shouldAttachRequiredMetadataToEveryChunk` | #1：写完后每个 chunk 都能查到 projectId/docName/chunkIndex |
| `ingest_shouldRejectChunkMissingMetadata` | 契约：缺字段直接拒绝，不静默入库 |
| `retrieve_shouldNeverReturnAnotherProjectsChunks` | #2：用 B 项目的问题问 A 的库，命中里不能出现 B 的内容（七折/热线） |
| `retrieve_shouldRejectForeignHitsAsDefenseInDepth` | 命中复核：过滤条件写错时必须喊出来 |
| `ask_shouldReturnAnswerWithSystemRenderedSources` | #3：答案带 `[1]`，`sources[0].docName` 映射到入库文档 |
| `ask_shouldRefuseWithoutCallingModelWhenKnowledgeHasNoBasis` | #4：拒答 + `verify(chatModel, never())` ——没有依据就不调模型 |
| `delete_shouldRemoveDocumentFromVectorStoreAndSource` | 删除同时清索引与真源 |
| `reloader_shouldRebuildVectorIndexFromSourceOfTruth` | 索引可从真源重建（内存向量库重启即空的处置） |
| `embed_shouldGiveNearZeroSimilarityForNoOverlapAtAll` | 无字面重叠时相似度 < 0.01（拒答判据的基础） |
| `embed_shouldRankLexicalOverlapHigherThanUnrelatedText` | 词法相近者得分更高（并明确它不理解同义） |

---

返回 [Home](Home) ｜ 下一掌：[第 9 掌](ch09-ReactAgent)

> 本掌与文章口径的差异、以及实测中发现的坑，都写在仓库的 `docs/ch08-验收记录.md` 里，不做粉饰。
