# 降 SpringAI 阿里 十八掌 · 实践仓库文档

本 Wiki 记录这个实践仓库的**背景**与**每一掌的交付与验收**，正文设计文档与验收记录在仓库的 `docs/` 下。

## 一、这个仓库在做什么

它跟着腾讯云开发者社区的系列文章《降 SpringAI 阿里》十八掌，把一套能进企业系统的 Java AI 应用**从最小骨架逐掌长成数字人 Agent 平台**。

系列文章：<https://cloud.tencent.com/developer/article/2752108>

每一掌都按同一套节奏推进，不留「应该能通」：

```text
Issue（本章要落的能力与验收标准）
   └─ 分支 chapter/NN-主题   ← 只做这一章
        └─ PR（关联 Issue，贴真实验证证据）
             └─ 合并进 main ＋ 打 tag（chNN）
```

## 二、技术基线（可核验，不是抄文档）

| 项 | 取值 | 怎么钉住的 |
|----|------|-----------|
| JDK | 21 LTS | enforcer `requireJavaVersion [21,22)` |
| Maven | 3.9.11 | 仓库自带 `./mvnw`，enforcer `requireMavenVersion [3.9,)` |
| Spring Boot | 3.5.10 | 与 SAA 1.1.2.2 的 POM 对齐 |
| Spring AI | 1.1.2 | `spring-ai-bom` 统一管理 |
| Spring AI Alibaba | 1.1.2.2 | `spring-ai-alibaba-bom` + `extensions-bom` |
| 模型通道 | DeepSeek（OpenAI 兼容） | 只留一条**可验证**的通道 |
| 依赖一致性 | enforcer `dependencyConvergence` | 已三次拦住真实版本分叉 |

## 三、仓库结构

```text
pom.xml                 父 POM：BOM 统一版本 + enforcer 基线门禁
mvnw / mvnw.cmd         Maven Wrapper：把 Maven 版本钉在仓库里
digital-human/          数字人应用（ChatClient 出口、工具、记忆、MCP Client）
digital-human-mcp/      展厅预约 MCP Server：独立进程、独立库
scripts/env-check.ps1   新机器环境自检
docs/                   每掌的设计文档与验收记录
```

## 四、怎么跑起来

```bash
# 测试（离线，内存库，不需要外部依赖）
./mvnw -B -ntp clean test

# 运行（需要一个 MySQL 8；第 7 掌起还要起 MCP Server）
docker run -d --name dh-mysql -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=digital_human -p 3306:3306 mysql:8
export DEEPSEEK_API_KEY=sk-xxxx
./mvnw -pl digital-human spring-boot:run
```

## 五、章节进度

| 掌 | 卦象 · 主题 | 分支 | 标签 | 本章交付 |
|----|-------------|------|------|----------|
| 1 | [亢龙有悔 · 识势选型](ch01-识势选型) | `chapter/01-value-selection` | `ch01` | 五层架构与选型判据 + 以 ChatClient 为唯一出口的最小骨架（DeepSeek 单通道） |
| 2 | [飞龙在天 · 筑基环境](ch02-筑基环境) | `chapter/02-baseline-env` | `ch02` | Maven Wrapper + enforcer 基线门禁（JDK/Maven/依赖收敛）+ 新机器环境自检脚本 |
| 3 | [见龙在田 · 数字人底座](ch03-数字人底座) | `chapter/03-digital-human-demo` | `ch03` | 三张最小表 + 注册登录 + 项目 CRUD + 运行页 + 文本问答与 Bridge 契约端点 |
| 4 | [鸿渐于陆 · 御模对话](ch04-御模对话) | `chapter/04-chat-model` | `ch04` | provider 进数据 + 模型目录 + ChatOptionsFactory 收口 + 五类模型错误确定响应 |
| 5 | [潜龙勿用 · 藏忆流式](ch05-藏忆流式) | `chapter/05-memory-streaming` | `ch05` | 会话记忆（conversationId 三层键）+ SSE 流式 + 消息账本四态（完成/取消/失败） |
| 6 | [利涉大川 · 御器工具](ch06-御器工具) | `chapter/06-tools` | `ch06` | 只读/写工具分流 + enum 白名单 Schema + 人类确认门禁 + 工具审计与超时边界 |
| 7 | [突如其来 · 通玄 MCP](ch07-通玄-MCP) | `chapter/07-mcp` | `ch07` | 展厅预约拆成独立 MCP Server + MCP Client 远程发现与调用 + 错误分层 |
| 8 | [震惊百里 · 入藏 RAG](ch08-入藏-RAG) | `chapter/08-rag` | `ch08` | 项目级知识库：元数据契约（projectId/docName/chunkIndex）+ 过滤检索 + 系统渲染出处 + 无依据拒答（不调模型） |
| 9 | [或跃在渊 · ReactAgent](ch09-ReactAgent) | `chapter/09-react-agent` | `ch09` | ReactAgent 主脑 + 节点事件流 + 模型调用硬上界（显式结束）+ 工具边界有限重试 + 账本随主脑一起落 |
| 10 | [双龙取水 · 百阵流程](ch10-百阵流程) | `chapter/10-workflow-agents` | `ch10` | 四类 Flow Agent 编排层：顺序（理解→检索→回答）、并行（知识库∥业务系统 + 显式归并）、路由（售前/售后/兜底，单次分类）、循环（追问有界）+ 节点级埋点 |
| 11 | [鱼跃于渊 · 图谱Graph](ch11-图谱Graph) | `chapter/11-graph-core` | `ch11` | 售后流程状态图：显式归约策略（APPEND/REPLACE）、并行汇合与条件边、interruptBefore 断点、MySQL 检查点（重启后可恢复）+ 图结构导出 |
| 12 | [时乘六龙 · 分身多Agent](ch12-分身多Agent) | `chapter/12-multi-agent` | `ch12` | 多 Agent 协作：接待/知识/业务三角色各带自己的提示词、工具与记忆；Router 定首跳、角色自主 handoff、max-hops 收敛 |
| 10～18 | 待做 |  |  |  |

## 六、写在最前面的三条判断

1. **模型只写参数，代码才动数据**（第 6 掌）：所有安全边界只能画在自己的代码里。
2. **一个能力该不该拆成服务，看调用方有几个**（第 7 掌）：只有一个调用方时，拆是纯成本。
3. **失败要显式**：200 但内容为空、工具静默为空、取消没有留痕——这三类「看起来没事」的失败，都比报错更难查，所以每一掌都把它们变成确定的行为。

---

仓库地址：<https://github.com/lifuchun522/springaialibabapractice> ｜ 每掌的完整证据在 `docs/chNN-验收记录.md`
