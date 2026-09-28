# 第 18 掌 · 神龙摆尾 · 登云K8s

| 项 | 值 |
|----|----|
| 系列文章 | <https://cloud.tencent.com/developer/article/2752084> |
| 配套视频 | <https://cloud.tencent.com/developer/video/87795> |
| 分支 | `chapter/18-k8s-production` |
| PR | [#0](https://github.com/lifuchun522/springaialibabapractice/pull/0) |
| 标签 | `ch18` |
| 设计文档 | [docs/ch18-登云K8s.md](https://github.com/lifuchun522/springaialibabapractice/blob/main/docs) |
| 验收记录 | [docs/ch18-验收记录.md](https://github.com/lifuchun522/springaialibabapractice/blob/main/docs) |

## 本章交付

登云 K8s：非 root 镜像（uid 10001、容器感知堆）+ 三类探针语义分层（liveness 只含 ping）+ 状态外置（Memory 读 chat_message 账本，多副本共享）+ maxUnavailable:0 与优雅退出（SIGTERM 下在途流式完整答完）+ Deployment/Service/Ingress(SSE 关缓冲)/HPA/PDB 清单 + 结构校验脚本

## 验收记录（节选自查，完整证据见仓库文档）

| 项 | 值 |
| --- | --- |
| JDK / Maven | JDK 21.0.8、Maven Wrapper 3.9.11 |
| 容器 | Docker 29.6.2（Desktop 引擎），镜像 `saa-agent:ch18`（`eclipse-temurin:21-jre-alpine`） |
| kubectl | 客户端 v1.36.1；**没有 context / 没有集群**（`kubectl config get-contexts` 为空） |
| 应用 | 本掌镜像跑在 `--read-only --user 10001:10001 --memory=1g` 下 |

---

返回 [Home](Home) ｜ 下一掌：第 19 掌（待做）

> 本掌与文章口径的差异、以及实测中发现的坑，都写在仓库的 `docs/ch18-验收记录.md` 里，不做粉饰。
