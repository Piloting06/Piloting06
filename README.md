### 系统与产品独立开发者 · Systems & Product Engineer

专注本地优先的 AI 工程基础设施、多模型评测与安全基准，以及重质感的独立软件产品。  
<sub>Designing local-first AI infrastructure, deterministic evaluation harnesses, and craft-driven consumer software.</sub>

`Python` · `TypeScript` · `Go` · `Dart / Flutter` · `Next.js` · `SQLite` · `PostgreSQL`

[个人院落 · mine.hyfnoir.click](https://mine.hyfnoir.click) · [星谕塔罗 · stella.hyfnoir.click](https://stella.hyfnoir.click) · [hi@hyfnoir.click](mailto:hi@hyfnoir.click)

---

## 核心架构 · Featured Architecture

### [Sovereign AI Kernel](https://github.com/Piloting06/sovereign-ai-kernel) &nbsp; `Python stdlib` `IR Compiler` `ADR` `Stdio MCP`

一套零第三方依赖的个人主权 AI 控制面，将规范规则、记忆路由、分层技能与不可变 ADR 从单个 AI 客户端中彻底解耦。单一 Git 真源自动编译适配 Antigravity、Claude Code、Codex、Cursor、ZCode 及网页便携包，内建三区只读写隔离、`O(1)` 确定性上下文装配与 90 天冷墓园垃圾回收。

<sub>A zero-dependency personal AI control plane decoupling canonical rules, memory routing, tiered skills, and frozen ADRs from individual AI clients—compiling one Git source into multi-client adapters with three-zone read-only write isolation, O(1) context assembly, and Mark-Quarantine-Sweep GC.</sub>

<a href="https://github.com/Piloting06/sovereign-ai-kernel">
  <img src="https://raw.githubusercontent.com/Piloting06/sovereign-ai-kernel/main/assets/architecture.svg?v=2" width="100%" alt="Sovereign AI Kernel 五层正交架构 / Five-Layer Architecture" />
</a>

---

## 精选项目 · Selected Work

### AI 基础设施与智能体系统 · AI Systems & Agent Infrastructure

| 项目 / Project | 技术栈 | 核心机制与架构保障 / Architecture & Guarantees |
| --- | --- | --- |
| **[Sovereign AI Kernel](https://github.com/Piloting06/sovereign-ai-kernel)** | `Python` `MCP` | 单源多端编译内核、7 项零 Token 硬门禁、冻结 ADR 校验、90 天冷墓园 GC 与可选 stdio MCP。<br><sub>Single-source multi-client compiler, 7-rule zero-token gatekeeper, frozen ADR verification, and deterministic GC.</sub> |
| **[Firefox Style Governance](https://github.com/Piloting06/firefox-style-governance)** | `Node.js` `Skill` | Firefox 式「结构优于提示词」治理工具链与 Agent Skill：脚手架、按 diff 选上下文、冻结 ADR 与六层交付事实校验。<br><sub>Zero-dependency structure-over-prompts governance toolkit & Agent Skill with diff-scoped context, frozen ADRs, and delivery-fact auditing.</sub> |
| **[Agent Hub](https://github.com/Piloting06/agent-hub)** | `Python` `SQLite` | 零依赖事件驱动个人 Agent 自动化中台：纯出站长轮询、工具白名单、ZCode→Claude 回退链与人工拍板闭环。<br><sub>Zero-dependency event-driven personal agent control plane with outbound-only runners, tool allowlists, and human-in-the-loop approvals.</sub> |
| **[Agent Orchestrator](https://github.com/Piloting06/agent-orchestrator)** | `Python` | 面向 Codex 的零依赖多 Agent 编排工作流，支持角色边界、可审计交接与完成门禁。<br><sub>Stdlib-only multi-agent delegation workflow with bounded roles, auditable handoffs, and completion gates.</sub> |
| **[Codex × Claude Review](https://github.com/Piloting06/codex-claude-review)** | `Python` | 双模型对抗代码审查：Codex 主驾执行，Claude Code 只读挑刺，文件范围与预算硬隔离。<br><sub>Adversarial dual-model code review pairing Codex execution with read-only, scope-bounded Claude auditing.</sub> |
| **[Digital Human Video Coach](https://github.com/Piloting06/digital-human-video-coach)** | `Python` | 环境自检、可断点续跑的数字人视频生产工作流 Skill，每阶段留存可验证交付证据。<br><sub>Environment-aware, resumable workflow skill for automated digital-human video pipelines with step-level verification.</sub> |

### 评测、红队安全与本地引擎 · Evaluation, Security & Local Engines

| 项目 / Project | 技术栈 | 核心机制与架构保障 / Architecture & Guarantees |
| --- | --- | --- |
| **[YuHeng Eval · 语衡评测](https://github.com/Piloting06/yuheng-eval)** | `TypeScript` `React` `SQLite` | 本地多模型评测工作台：提示词静态诊断、版本 Diff、配对 t 检验、Bootstrap LMSYS Elo、裁判一致性与红队压测。<br><sub>Local-first LLM evaluation workbench with prompt diagnostics, paired t-tests, Bootstrap Elo, judge agreement, and red-team suites.</sub> |
| **[LLM RedTeam Bench](https://github.com/Piloting06/llm-redteam-bench)** | `Python` | 对标 OWASP LLM Top 10 的零依赖离线红队基准：24 种独立对抗向量、信息熵、Elo 置信半宽与三维帕累托前沿。<br><sub>Zero-dependency OWASP LLM Top 10 offline adversarial benchmark across 24 attack vectors and 3D quality-safety-latency Pareto frontiers.</sub> |
| **[ChatViz](https://github.com/Piloting06/chatviz)** | `Python` `HTML` | 零联网本地聊天纪念日可视化引擎：AST 静态单测守死全包无网络调用，支持编辑部配色与单文件离线交互 HTML。<br><sub>Air-gapped conversation analytics engine with AST-enforced zero-network guarantees, editorial themes, and offline HTML output.</sub> |
| **[Paper Manim Studio](https://github.com/Piloting06/paper-manim-studio)** | `Python` `Manim` | 纸面讲义风 Manim 视频渲染引擎：手绘混搭组件、零版权程序化 BGM/铅笔音效合成、自动排版防遮挡体检与 180° 运动模糊成片管线。<br><sub>Editorial paper-handout Manim toolkit with royalty-free procedural BGM/foley synth, automated layout QA, and motion-blurred assembly.</sub> |

### 独立产品与适配器 · Consumer Products & Adapters

| 项目 / Project | 技术栈 | 核心机制与架构保障 / Architecture & Guarantees |
| --- | --- | --- |
| **[拾晴日记 · ShiQing](https://github.com/Piloting06/shi_qing_ri_ji)** | `Flutter` `Node.js` `SQLite` | 本地优先的「天气 × 心情」手账 App：自绘宣纸与 24 节气水墨天色着色器，心情自动绑定实时天况（[产品详情](https://mine.hyfnoir.click/zh/works/shiqing)）。<br><sub>Local-first weather & mood journal in Flutter with custom ink-wash shaders, 24 solar-term palettes, and Node.js/SQLite sync.</sub> |
| **[大肥鱼 · Dafeiyu QQ](https://github.com/Piloting06/dafeiyu-qq)** | `TypeScript` `Node.js` | 严格 TypeScript QQ 官方群机器人适配器：有界队列、静默时段，以及聊天层与特权业务动作的硬隔离。<br><sub>Strict TypeScript QQ Bot adapter with bounded queues, quiet-hour scheduling, and hard isolation between chat and privileged actions.</sub> |
| **[教师 AI 工作站 · Teacher Agent](https://github.com/Piloting06/teacher-agent)** | `React 19` `Python` `Worker` | 面向一线教师的 120 项教学工作流原型：零依赖自然语言意图路由（72 例评测 Top-3 100%）、本地文档解析与可编辑 DOCX 成果导出。<br><sub>Educator AI workstation spanning 120 teaching workflows with a zero-dependency intent search router, local document ingestion, and editable DOCX export.</sub> |
| **[个人院落 · mine.hyfnoir.click](https://github.com/Piloting06/mine-hyfnoir)** | `Next.js 16` `TypeScript` | 个人站源码：中英双语编辑部索引风、59 项 Node 原生安全/SEO 回归测试与 SHA-256 Canary 原子发布管线（[在线访问](https://mine.hyfnoir.click)）。<br><sub>Bilingual editorial personal site built with Next.js 16, backed by 59 native Node.js regression tests and atomic canary release scripts.</sub> |

<br/>

<a href="https://github.com/Piloting06/shi_qing_ri_ji">
  <img src="assets/cards-strip.jpg" width="100%" alt="拾晴日记 · 水墨天气心情卡片 / ShiQing Cards" />
</a>
<p align="right"><sub>拾晴日记 · ShiQing — 自绘水墨天色与心情卡片 / Custom Ink-Wash Weather & Mood Cards</sub></p>
