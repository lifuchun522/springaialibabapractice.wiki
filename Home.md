# 降·Spring AI 阿里 18 掌｜Spring AI 2.0 GA 之后，Java 团队的 Agent 框架该怎么"降"

> 一句话导读：这是一套以**数字人项目**为唯一线索的 Spring AI Alibaba（锁定 v1.1.2.2 生产基线）实战系列——**18 篇文章 + 18 集视频**，全部已发布在腾讯云开发者社区，从选型、环境、底座一路打到 K8s 上线，每一掌都给出可验证的完成标准。本文是**入口导读**，负责告诉你：从哪一掌开始读、为什么这样排序、以及每一掌配套的文章与视频在哪。
>
> 配套练习仓库：<https://github.com/lifuchun522/springaialibabapractice>（按分支逐掌迭代）

| 这份文档的三个落点 | 你能在这里拿到什么 |
| --- | --- |
| **Wiki 首页**（本页） | 18 掌的阅读路线、决策判断与章节索引 |
| **仓库入口 README** | [README.md](https://github.com/lifuchun522/springaialibabapractice#readme)：同一份导读 ＋ 本仓库实测出来的偏差与证据 |
| **Wiki 章节页 / `docs/chNN-*.md`** | 每掌的设计文档与验收记录（含原始输出与踩坑） |

---

## 一、先说时机：2026 年这波 Java Agent 浪潮，热的不是模型，是框架

今年这一年，Java 生态里的 AI 框架发生了三件绕不开的事：

| 时间/事件 | 对我们的实际影响 |
| --- | --- |
| **Spring AI 2.0.0 GA 发布**（[官方公告](https://spring.io/blog/2026/06/12/spring-ai-2-0-0-GA-available-now)） | 基础抽象层进入正式版，Advisor、Tool Calling、MCP、RAG、Observability 全线稳定，Java 团队"接入 AI"的门槛基本消失 |
| **Spring AI Alibaba 1.0 GA + Agent Framework / Graph Runtime**（[官方博客](https://java2ai.com/blog/spring-ai-alibaba-1.0-ga-release/)、[GitHub](https://github.com/alibaba/spring-ai-alibaba)、[文档站](https://java2ai.com)） | Agent 层与图运行时补齐，"Java 只能写 CRUD 调模型"的刻板印象被打破 |
| **开源争鸣：AgentScope Java 2.0、各家 ADK 陆续入场** | 选型从"有没有得选"变成"选错了怎么返工"——**框架选型第一次成为架构决策，而不是依赖坐标** |

结论很直接：**这半年真正卡住 Java 团队的，不是"怎么把模型调通"，而是"调通之后怎么长出 Agent，并且不返工"。**

而网上的内容，绝大多数停在第一站。所以这套系列从**第一站之后的第二站**开始讲。

---

## 二、为什么大多数人卡在同一处：Demo 通，架构不通

如果你现在的代码长这样，这篇就是写给你的：

- System Prompt 拼在 Controller 的字符串里，运营改一句话要发一次版；
- 会话状态躺在一个 `ConcurrentHashMap`，两个浏览器页签同时打开就串线；
- 想加"查订单"就加一段 `if-else`，加完 RAG 再加一段，加完多 Agent 再 `role` 字段；
- 模型换供应商，改的是 `import` 语句，不是配置；
- 出问题只能看到最终那段文本，看不到走了哪个工具、检索到什么、哪一步走的哪条分支。

第 1 掌给这种现象起了一个名字，并且说明了它为什么会必然发生：**旧方案在"单轮问答"场景下是正确的，一旦需求跨过"有状态 / 多步 / 可中断 / 可观测"这条线，它失效的不是某一段代码，而是整条结构。**

同一个判断换个说法就是这篇系列的取舍原则：

> 选型即边界，边界即成本，成本即架构，架构即取舍。

---

## 三、"降"是什么意思：不是降级，是把框架压到可控

这个系列叫「降 Spring AI 阿里」，借的是**降龙十八掌**的骨架——18 掌，一掌一个动作，掌掌有内功、有外功、有可验证的完成标准。

"降"取的是**降服、收住**的意思，不是降级。整套内容反复在做一件事：**把手里的新技术压到工程可控的范围内**。

体现在三个具体动作上：

1. **锁版本，不追最新。** 生产基线钉在 **v1.1.2.2**，`v2.0.0-M1.1` 只作为观察线。理由在第 1 掌说得很直白：很多 `NoSuchMethodError` 不是 bug，是选型决策的迟到账单；把 pre-release 用在生产，等于把版本风险转嫁给业务方。
2. **先画边界，再比功能。** 把 Spring AI、Spring AI Alibaba Extensions、Agent Framework、Graph Runtime、Admin/Studio 五层摆正位置，先回答"我这个需求该落在哪一层"，再讨论用哪个模块。
3. **能不加就不加。** 第 1 掌专门留了一节讲"什么时候不加框架"：只需要文本补全，Spring AI 基础抽象就够；连多轮对话都不需要，普通 Java 服务加一次 HTTP 调用就是最优解。**框架的价值只在需求跨过阈值时兑现，跨不过去时它就是纯负担。**

---

## 四、这套系列怎么读：三条路线，别按顺序硬啃

18 掌是**一条依赖链**，不是 18 篇并列的文章。跳着读会踩两个坑：掌 N 用到的契约是掌 N−1 冻住的；掌 N 的"排查"章节复现的是掌 N−1 留下的故障。

### 路线 A｜正在选型、还没动手（架构师 / 技术负责人）

```
第1掌 识势选型 → 第9掌 ReactAgent → 第10掌 百阵流程 → 第13掌 跨域A2A → 第15掌 试炼评测
```

读这一条，你拿到的是**决策依据**：Agent 该不该上、上到什么程度、Flow Agent 写死编排和自主推理怎么取舍、MCP 与 A2A 的边界到底画在哪、评测体系怎么建。

### 路线 B｜手上已经在做 AI 应用（后端 / 全栈）

```
第1掌 → 第2掌 筑基环境 → 第3掌 数字人底座 → 第4掌 御模对话 → 第5掌 藏忆流式
→ 第6掌 御器工具 → 第7掌 通玄MCP → 第8掌 入藏RAG
```

读这一条，你拿到的是**可直接复用的底座契约**：以 `projectId` 为公共锚点、管理链路与实时链路分离、理解推理只长在一处。第 3 掌有一句值得抄在工位上的话：*底座做得越薄，后面加得越快。*

### 路线 C｜准备上线、要做交付（SRE / 平台 / 测试）

```
第14掌 溯源源码（行为对齐） → 第15掌 试炼评测 → 第16掌 立派服务
→ 第17掌 观星治理 → 第18掌 登云K8s
```

读这一条，你拿到的是**可交付的证据链**：从"这个行为到底由哪一行代码决定"，到"六类回归集怎么建"，到"一条失败请求怎么在一条 traceId 上定位到模型 / Tool / RAG / Graph 节点 / 远程 Agent"，最后到"发版不掉线、Pod 挂了能自愈、发错了能回滚"。

---

## 五、18 掌目录（文章 + 视频，配套索引）

> 每掌都是同一套结构：**故事 → 问题 → 原理 → 架构 → 实战一次 → 排查 → 优化 → 洞见 → 系统落地**。文章负责可复现的细节，视频负责把这一掌的推演过程讲清楚。
>
> 文章与视频**均已发布在腾讯云开发者社区**，点击即可打开；视频为竖屏成片，单集 3～5 分钟。

| 掌 | 主题 | 这一掌交付什么 | 读文章 | 看视频 |
| --- | --- | --- | --- | --- |
| 1 | 亢龙有悔 · 识势选型 | 五层架构与选型判据 + 以 ChatClient 为唯一出口的最小骨架（DeepSeek 单通道） | [第1掌 · Wiki](ch01-识势选型) ｜ [原文](https://cloud.tencent.com/developer/article/2752108) | [视频](https://cloud.tencent.com/developer/video/87798) |
| 2 | 飞龙在天 · 筑基环境 | Maven Wrapper + enforcer 基线门禁（JDK/Maven/依赖收敛）+ 新机器环境自检脚本 | [第2掌 · Wiki](ch02-筑基环境) ｜ [原文](https://cloud.tencent.com/developer/article/2752106) | [视频](https://cloud.tencent.com/developer/video/87796) |
| 3 | 见龙在田 · 数字人底座 | 三张最小表 + 注册登录 + 项目 CRUD + 运行页 + 文本问答与 Bridge 契约端点 | [第3掌 · Wiki](ch03-数字人底座) ｜ [原文](https://cloud.tencent.com/developer/article/2752105) | [视频](https://cloud.tencent.com/developer/video/87794) |
| 4 | 鸿渐于陆 · 御模对话 | provider 进数据 + 模型目录 + ChatOptionsFactory 收口 + 五类模型错误确定响应 | [第4掌 · Wiki](ch04-御模对话) ｜ [原文](https://cloud.tencent.com/developer/article/2752104) | [视频](https://cloud.tencent.com/developer/video/87793) |
| 5 | 潜龙勿用 · 藏忆流式 | 会话记忆（conversationId 三层键）+ SSE 流式 + 消息账本四态（完成/取消/失败） | [第5掌 · Wiki](ch05-藏忆流式) ｜ [原文](https://cloud.tencent.com/developer/article/2752103) | [视频](https://cloud.tencent.com/developer/video/87792) |
| 6 | 利涉大川 · 御器工具 | 只读/写工具分流 + enum 白名单 Schema + 人类确认门禁 + 工具审计与超时边界 | [第6掌 · Wiki](ch06-御器工具) ｜ [原文](https://cloud.tencent.com/developer/article/2752102) | [视频](https://cloud.tencent.com/developer/video/87791) |
| 7 | 突如其来 · 通玄 MCP | 展厅预约拆成独立 MCP Server + MCP Client 远程发现与调用 + 错误分层 | [第7掌 · Wiki](ch07-通玄-MCP) ｜ [原文](https://cloud.tencent.com/developer/article/2752101) | [视频](https://cloud.tencent.com/developer/video/87790) |
| 8 | 震惊百里 · 入藏 RAG | 项目级知识库：元数据契约（projectId/docName/chunkIndex）+ 过滤检索 + 系统渲染出处 + 无依据拒答（不调模型） | [第8掌 · Wiki](ch08-入藏-RAG) ｜ [原文](https://cloud.tencent.com/developer/article/2752097) | [视频](https://cloud.tencent.com/developer/video/87789) |
| 9 | 或跃在渊 · ReactAgent | ReactAgent 主脑 + 节点事件流 + 模型调用硬上界（显式结束）+ 工具边界有限重试 + 账本随主脑一起落 | [第9掌 · Wiki](ch09-ReactAgent) ｜ [原文](https://cloud.tencent.com/developer/article/2752096) | [视频](https://cloud.tencent.com/developer/video/87788) |
| 10 | 双龙取水 · 百阵流程 | 四类 Flow Agent 编排层：顺序（理解→检索→回答）、并行（知识库∥业务系统 + 显式归并）、路由（售前/售后/兜底，单次分类）、循环（追问有界）+ 节点级埋点 | [第10掌 · Wiki](ch10-百阵流程) ｜ [原文](https://cloud.tencent.com/developer/article/2752095) | [视频](https://cloud.tencent.com/developer/video/87787) |
| 11 | 鱼跃于渊 · 图谱Graph | 售后流程状态图：显式归约策略（APPEND/REPLACE）、并行汇合与条件边、interruptBefore 断点、MySQL 检查点（重启后可恢复）+ 图结构导出 | [第11掌 · Wiki](ch11-图谱Graph) ｜ [原文](https://cloud.tencent.com/developer/article/2752094) | [视频](https://cloud.tencent.com/developer/video/87786) |
| 12 | 时乘六龙 · 分身多Agent | 多 Agent 协作：接待/知识/业务三角色各带自己的提示词、工具与记忆；Router 定首跳、角色自主 handoff、max-hops 收敛 | [第12掌 · Wiki](ch12-分身多Agent) ｜ [原文](https://cloud.tencent.com/developer/article/2752093) | [视频](https://cloud.tencent.com/developer/video/87785) |
| 13 | 密云不雨 · 跨域A2A | 跨服务 A2A：知识 Agent 独立进程（独立库、独立 jar）；能力声明 + 任务生命周期 + 流式 + 版本协商；发现层可换（Nacos / 静态表），贯穿 traceId 可对账 | [第13掌 · Wiki](ch13-跨域A2A) ｜ [原文](https://cloud.tencent.com/developer/article/2752092) | [视频](https://cloud.tencent.com/developer/video/87784) |
| 14 | 损则有孚 · 溯源源码 | 源码定位与协作：把「工具失败重试」的行为钉到 1.1.2.2 的模块→类→方法→调用者→行号，附最小复现与符合上游模板的 Issue 草稿；tag 与 main 的差异一并记录 | [第14掌 · Wiki](ch14-溯源源码) ｜ [原文](https://cloud.tencent.com/developer/article/2752091) | [视频](https://cloud.tencent.com/developer/video/87783) |
| 15 | 龙战于野 · 试炼评测 | 五层测试与六类回归集：L2 把 mock 边界从 ChatModel 撤到 HTTP 层（断言我们发出去的请求）；L3 Testcontainers 起真实 MySQL；L4 真实输出快照重放；L5 真实模型在线评测并落可追溯记录（数据集版本/模型/时间/明细）+ Judge 校准 6/6 | [第15掌 · Wiki](ch15-试炼评测) ｜ [原文](https://cloud.tencent.com/developer/article/2752089) | [视频](https://cloud.tencent.com/developer/video/87782) |
| 16 | 履霜冰至 · 立派服务 | 把「跑得通」收成「能交付」：依赖方向门禁（ArchUnit 6 条，第一次跑就抓到 ToolController 直连 repository）+ 启动期部署契约（缺密钥即启动失败并点名环境变量）+ 健康分组 liveness/readiness + SSE 心跳与有界异步执行器 + 生产边界（/internal/llm/v1 在 prod 下 404） | [第16掌 · Wiki](ch16-立派服务) ｜ [原文](https://cloud.tencent.com/developer/article/2752087) | [视频](https://cloud.tencent.com/developer/video/87781) |
| 17 | 羝羊触藩 · 观星治理 | 一条失败请求能定位到模型/工具/RAG/图/远程 Agent 的某一层：身份四元组贯穿全链路（traceId/projectId/sessionId/threadId）+ 跨线程池与跨进程传播 + http/model/tool/rag 四层调用树（带耗时与失败分类）+ 九类失败分类与 Prometheus 聚合 + 诊断接口 | [第17掌 · Wiki](ch17-观星治理) ｜ [原文](https://cloud.tencent.com/developer/article/2752086) | [视频](https://cloud.tencent.com/developer/video/87797) |
| 18 | 神龙摆尾 · 登云K8s | 发版不掉线、Pod 挂了能自愈、发错了能回滚：非 root 镜像（uid 10001 + 容器感知堆）+ 三类探针语义分层（liveness 只含 ping）+ 状态外置（Memory 读 chat_message 账本，多副本不失忆）+ maxUnavailable:0 与优雅退出（SIGTERM 下在途流式完整答完）+ Deployment/Service/Ingress/HPA/PDB 清单与结构校验 | [第18掌 · Wiki](ch18-登云K8s) ｜ [原文](https://cloud.tencent.com/developer/article/2752084) | [视频](https://cloud.tencent.com/developer/video/87795) |

---

## 六、几处最值得单独拎出来的判断

如果时间只够看五段，看这五处。每一处都是"反直觉 + 有证据"的写法。

**1）第 1 掌｜功能列表越长，选型越难做对。**
功能是可以后加的，边界一旦画错，后面每加一个功能都在加固错误的结构。判断阈值只需问三个问题：需不需要状态、需不需要工具、需不需要多步可控。三个都是"不需要"，就别上 Agent 那几层。

**2）第 3 掌｜实时链路里，"少一跳"常常是负优化。**
把 LLM 放在实时进程里直连模型，看起来延迟更短、代码更少，但 Tool 注册、RAG 检索、Agent、Graph 全都长在 Spring Boot 侧。实时进程一旦自己直连模型，就会长出第二套上下文和第二套工具注册表——**后面每一掌都要改两遍。**

**3）第 6 掌｜模型从来不执行代码，它只写参数。**
所以**提示词不是安全边界**。在 System Prompt 里写"请不要随意修改数据"，只是一条概率约束：它降低出事的概率，但不改变出事的能力。能力面的收窄必须靠结构，不能靠语气。

**4）第 13 掌｜MCP 管能力，A2A 管主体。**
边界不是"新协议和老协议"，也不是"对内和对外"，而是**能力归属**：MCP 的被调用方是没有目标的工具；A2A 的被调用方是有自主性的主体，它可能自己再调工具、再拆任务、多轮追问，返回的是一个有生命周期的任务。

**5）第 15 掌｜测试的边界就是 mock 的边界。**
把 `ChatModel` 整个 mock 掉，等于在测试里写死一个假设："模型永远会返回我们期望的那段文本"。而在真实世界里，这个假设恰恰是最不成立的——**模型的输出本来就是要被验证的对象，不是背景条件。**

---

## 七、视频怎么看

18 集视频与 18 篇文章一一对应，**都在腾讯云开发者社区**，主题相同、侧重不同：

- **文章**：完整可复现——环境与版本、依赖与配置、排查过程、可验证的完成标准；
- **视频**：竖屏成片，单集 3～5 分钟，用"13 人圆桌"推演的方式把这一掌的**决策过程**讲一遍——为什么这么定、否掉了哪些方案、红线画在哪里。适合通勤时看，看完再回文章里抠细节。

建议的搭配节奏：**先看视频拿到这一掌的取舍，再读文章落代码**。反过来先读文章，容易在细节里迷路而错过决策本身。

视频与文章在社区里互为配套：打开任意一集视频，都能顺着同一掌的文章找到这一掌的完整工程细节；反过来从文章进来，也能直接跳到对应那一集视频。

> 两种翻法都行：**按掌看**——上面的目录表里每掌一行，左列读文章、右列看视频；**按序看**——从第 1 掌开始，先看视频拿到这一掌的取舍，再读文章落代码。也可以直接在腾讯云开发者社区搜「降SpringAI阿里」看全部 18 集。

---

## 八、适合谁读，不适合谁读

**适合你，如果：**

- 你在做 AI 应用或者 Agent 应用，技术栈是 Java / Spring Boot；
- 你已经在选型 Spring AI、Spring AI Alibaba、AgentScope、LangChain4j，需要一份带证据的对比口径；
- 你的项目已经"能跑"，但一加需求就要动结构，团队不敢往上叠；
- 你要交付、要上线、要被评测，而不仅仅是做个演示。

**不适合你，如果：**

- 你只想找一份"10 分钟写出第一个 ChatBot"的快速入门——官方文档和 examples 更快；
- 你用的是 Python 技术栈——这套内容里除了第 7、13 掌的协议部分，其余都是 Spring 侧的工程决策；
- 你在找一键可跑的完整仓库——这套内容给的是**契约与判断**，不是成品框架。

---

## 九、更新与互动

- **系列锚点**：全程围绕同一个数字人项目推进，`projectId` 是唯一公共锚点；每一掌的"系统落地"章节都会明确交代：原来有什么、本篇新增什么、现在能做什么、还缺什么、下一步如何演进。
- **练习仓库**：<https://github.com/lifuchun522/springaialibabapractice>，按分支逐掌迭代，可对照文章与视频看结构怎么长出来。
- **版本基线**：生产用 **v1.1.2.2**，`v2.0.0-M1.1` 只观察。若你在更新的版本上跑，建议先看第 14 掌的源码定位方法，再决定要不要升级。
- **一句话提问法**：在腾讯云开发者社区的文章或视频下留言时，带上你的**版本号 + 报错现象 + 已排除项**，定位效率会比"跑不起来"高出很多。
- **想要哪一掌的延伸**：第 9 掌的循环上界、第 11 掌的中断恢复、第 13 掌的失败语义、第 18 掌的探针分层，都是可以单独再展开的深水区，欢迎点名。

---

**现在开始：** 如果你只想点一下就走，先看 [第 1 掌·识势选型](https://cloud.tencent.com/developer/article/2752108) 或者它的 [配套视频](https://cloud.tencent.com/developer/video/87798)——它决定后面 17 掌你能不能少返工。看完觉得边界画对了，再按你的角色挑路线 A / B / C 往下走。

> 有底才加层，有层才谈多，有轨才可视，可视才敢上。

<!-- 链接规律：视频 `cloud.tencent.com/developer/video/{vlogId}`；文章 `cloud.tencent.com/developer/article/{articleId}`，均为腾讯云开发者社区公开页面，无需登录即可访问。 -->

---

## 附录：这个仓库里能核验到什么

导读给判断，仓库给证据。上面每一掌在仓库里都对应一条分支、一个 PR、一个 tag，
外加一份贴着**原始输出**（真实模型返回、数据库查询、日志行）的验收记录。

### 技术基线（不是抄文档，是门禁）

| 项 | 取值 | 怎么钉住的 |
|----|------|-----------|
| JDK | 21 LTS | enforcer `requireJavaVersion [21,22)` |
| Maven | 3.9.11 | 仓库自带 `./mvnw`，enforcer `requireMavenVersion [3.9,)` |
| Spring Boot | 3.5.10 | 与 SAA 1.1.2.2 的 POM 对齐 |
| Spring AI | 1.1.2 | `spring-ai-bom` 统一管理 |
| Spring AI Alibaba | 1.1.2.2 | `spring-ai-alibaba-bom` + `extensions-bom`（`v2.0.0-M1.1` 只观察） |
| 模型通道 | DeepSeek（OpenAI 兼容） | 只留一条**可验证**的通道 |
| 依赖一致性 | enforcer `dependencyConvergence` | 已三次拦住真实版本分叉 |

### 怎么跑起来（一条命令）

**不需要装 JDK / Maven，也不用先建库**：镜像从源码自己编译，MySQL 一起起，Flyway 迁移在容器里跑完。

```bash
git clone https://github.com/lifuchun522/springaialibabapractice.git
cd springaialibabapractice/deploy

export DEEPSEEK_API_KEY=sk-xxxx
docker compose -f docker-compose.quickstart.yml up -d --build
```

然后用**浏览器**打开 <http://localhost:8080/run/1>——这一屏上的标题、开场白、模型名全都来自数据库：

![数字人运行页](https://github.com/lifuchun522/springaialibabapractice/raw/main/docs/images/quickstart-run-page.png)

只想跑测试（离线，不需要密钥与数据库）：`./mvnw -B -ntp test`。

### 仓库结构

```text
pom.xml                 父 POM：BOM 统一版本 + enforcer 基线门禁
mvnw / mvnw.cmd         Maven Wrapper：把 Maven 版本钉在仓库里
digital-human/          数字人应用（ChatClient 出口、工具、记忆、RAG、Agent、MCP Client）
digital-human-mcp/      展厅预约 MCP Server：独立进程、独立库
deploy/                 Docker Compose、远程部署脚本、钉钉通知
scripts/                环境自检、Wiki 生成、Projects 同步
docs/                   系列导读 + 每掌的设计文档与验收记录
```

### 实测与文章的偏差（写在验收记录里，不做粉饰）

| 掌 | 文章里的写法 | 仓库实测到的 | 处置 |
|----|--------------|--------------|------|
| 7 | MCP Client 连不上时「工具静默为空」 | 实测直接 `McpTransportException`（404 on `/sse`） | 「清单为空」改成启动期 fail-fast |
| 8 | `similarityThreshold` 控制检索 | 阈值 0 会让「无依据拒答」永不触发 | 向量库宽口径取候选，业务侧另设相关度下限 |
| 9 | 挂框架的工具重试拦截器 | 工具失败已在工具边界转成可读结果，外层拦截器**永不触发** | 失败策略收归工具边界 |
| 9 | SAA 与 Spring AI 是一套版本 | `graph-core` 依赖 MCP SDK 0.14.0，Spring AI 1.1.2 用 0.17.0，enforcer 拦下 | 统一到 0.17.0，并用真实远程工具调用证明没拆坏 |
| 10 | 路由命中率 = 模型准不准 | 同口径连跑三轮：17 / 16 / 16，三条 MISS 其实是**标注错** | 口径写进配置，路由固定 `temperature: 0` |
| 11 | 归约策略只是「配一下」 | 并行两分支写同一 key，`REPLACE` **静默丢数据** | 每个 key 显式声明策略，并做成对照测试 |
| 12 | 拆多 Agent 是为了「能力更强」 | 三角色共用工具与记忆时，上下文预算每轮都要付 | 工具归属「任意两角色不共享」可断言；判据是人格装不下 |

### 同一份内容，三个落点

| 落点 | 读者 | 内容 |
|------|------|------|
| [`docs/chNN-*.md`](https://github.com/lifuchun522/springaialibabapractice/tree/main/docs) | 跟着做的人 | 完整设计文档 + 验收记录（含原始输出与踩坑） |
| Wiki（本页 + 每章一页） | 只想看结论的人 | 系列导读 + 每章交付、发现与遗留问题 |
| [Projects](https://github.com/users/lifuchun522/projects/1) | 关心进度的人 | 每章一个条目，状态 Done / In progress / Backlog |

Wiki 与 Projects 都由脚本生成，**不要手改**（下次生成会覆盖）：
`python scripts/build-wiki.py`、`python scripts/sync-github-project.py`。

---

仓库地址：<https://github.com/lifuchun522/springaialibabapractice> ｜ Wiki：<https://github.com/lifuchun522/springaialibabapractice/wiki> ｜ 每掌的完整证据在 `docs/chNN-验收记录.md`
