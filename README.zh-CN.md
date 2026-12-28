# Loop Engineering

<p align="center">
  <a href="https://cobusgreyling.github.io/loop-engineering/">
    <img src="https://img.shields.io/badge/✨_探索展示页-设计替你_prompt_的系统-0d1117?style=for-the-badge&labelColor=111a28&color=3ee8c5" alt="探索展示页" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/cobusgreyling/loop-engineering/stargazers"><img src="https://img.shields.io/github/stars/cobusgreyling/loop-engineering?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/cobusgreyling/loop-engineering/actions/workflows/audit.yml"><img src="https://img.shields.io/github/actions/workflow/status/cobusgreyling/loop-engineering/audit.yml?label=loop-audit%20dogfood" alt="loop-audit dogfood"></a>
  <a href="https://www.npmjs.com/package/@cobusgreyling/loop-audit"><img src="https://img.shields.io/npm/v/@cobusgreyling/loop-audit?label=loop-audit" alt="loop-audit npm"></a>
  <a href="https://www.npmjs.com/package/@cobusgreyling/loop-init"><img src="https://img.shields.io/npm/v/@cobusgreyling/loop-init?label=loop-init" alt="loop-init npm"></a>
  <a href="https://www.npmjs.com/package/@cobusgreyling/loop-cost"><img src="https://img.shields.io/npm/v/@cobusgreyling/loop-cost?label=loop-cost" alt="loop-cost npm"></a>
  <a href="https://github.com/cobusgreyling/loop-engineering/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT"></a>
  <a href="https://cobusgreyling.github.io/loop-engineering/"><img src="https://img.shields.io/badge/GitHub_Pages-live%20%7C%20interactive-3ee8c5" alt="Pages"></a>
</p>

<p align="center">
  <img src="assets/visuals/loop-engineering-logo.jpg" alt="Loop Engineering" width="96" />
</p>

**Loop engineering 的核心，是用你设计的系统来替代「亲自给 agent 写 prompt」这件事。**

面向使用 Grok、Claude Code、Codex、Cursor 及其他 AI 编码 agent 的开发者。

Loop 是一个递归目标：你定义目的，AI 持续迭代（通常配合 sub-agent、验证与外部状态），直到目标完成，或 loop 决定交还给你处理。

<p align="center">
  <img src="assets/visuals/loop-engineering-social-banner.jpg" alt="Loop Engineering — 设计替你 prompt agent 的系统" width="100%" />
</p>

<p align="center">
  <strong><a href="https://cobusgreyling.github.io/loop-engineering/">→ 交互式展示页 + 模式选择器</a></strong>
  <br>
  <strong><a href="https://cobusgreyling.substack.com/p/loop-engineering">→ Loop Engineering 长文（Substack）</a></strong>
  <br>
  <a href="https://addyosmani.com/blog/loop-engineering/">Addy Osmani 权威解读</a>
  <br>
  <a href="README.md">English README</a>
</p>

## 目录

- [快速链接](#快速链接)
- [为什么重要](#为什么重要)
- [五大构建块 + Memory](#五大构建块--memory)
- [模式](#模式)
- [快速上手（5 分钟）](#快速上手5-分钟)
- [按工具查看示例](#按工具查看示例)
- [运营与安全](#运营与安全)
- [注意事项](#注意事项)
- [贡献](#贡献)
- [参考来源](#参考来源)
- [许可证](#许可证)

## 快速链接

| 从这里开始 | 说明 |
|------------|------|
| [Loop Engineering 长文](https://cobusgreyling.substack.com/p/loop-engineering) | 概念、原语与 Grok 映射 — **建议先读** |
| [模式选择器](docs/pattern-picker.md) | 不确定先跑哪个 loop？**从这里选** |
| [原语对照矩阵](docs/primitives-matrix.md) | Grok vs Claude Code vs Codex — 建议收藏 |
| [Loop 设计清单](docs/loop-design-checklist.md) | 上线就绪度评分表 |
| [模式库](patterns/README.md) | 7 个生产级模式 + [交互式选择器](https://cobusgreyling.github.io/loop-engineering/#interactive) |
| [Starters](starters/) | 克隆即用的套件（Grok、Claude Code、Codex） |
| [loop-audit](tools/loop-audit/) | Loop 就绪度评分 CLI（v1.4 + 活动检测）— `npx @cobusgreyling/loop-audit . --suggest` |
| [loop-init](tools/loop-init/) | 脚手架 + budget/run-log（v1.2）— `npx @cobusgreyling/loop-init . --pattern daily-triage --tool grok` |
| [loop-cost](tools/loop-cost/) | Token 开销估算 — `npx @cobusgreyling/loop-cost` |
| [Stories](stories/) | 真实成功案例与坦诚失败复盘 |

## 为什么重要

Peter Steinberger：
> “你不应该再亲自给 coding agent 写 prompt 了。你应该设计 loop，让 loop 去 prompt 你的 agent。”

Boris Cherny（Anthropic Claude Code 负责人）：
> “我不再直接 prompt Claude。我运行着若干 loop，由它们来决定如何 prompt Claude、该做什么。我的工作，是写 loop。”

杠杆点已经从「打磨单次 prompt」，转向「设计长期编排 agent 的控制系统」。

## 五大构建块 + Memory

| 原语 | 在 Loop 中的职责 |
|------|------------------|
| **Automations / Scheduling** | 按节奏做发现与 triage |
| **Worktrees** | 安全并行执行 |
| **Skills** | 持久化的项目知识 |
| **Plugins & Connectors** | 接入真实工具（MCP） |
| **Sub-agents** | Maker / checker 分工 |
| **+ Memory / State** | 会话之外的持久化骨架 |

完整说明：[docs/primitives.md](docs/primitives.md) · 跨工具对照：[docs/primitives-matrix.md](docs/primitives-matrix.md)

### 可视化总览

<p align="center">
  <img src="assets/visuals/primitives-infographic.jpg" alt="五大构建块 + Memory — Loop Engineering" width="100%" />
</p>

### Loop 解剖图（Mermaid）

```mermaid
flowchart LR
    A[调度 / Automation] --> B[Triage Skill]
    B --> C[读写 STATE / Memory]
    C --> D[隔离 Worktree]
    D --> E[Implementer Sub-agent]
    E --> F[Verifier Sub-agent<br/>测试 + 门禁]
    F --> G[MCP / Git / Tickets]
    G --> H{人工门禁?}
    H -->|安全 / 白名单| I[Commit / PR / Action]
    H -->|高风险 / 模糊| J[升级给人工<br/>附完整上下文]
    I --> A
    J --> A
```

**本参考仓库已在每次 push/PR 上运行 `validate-patterns` + `audit` 工作流**（见 `.github/workflows/`）。我们还添加了 `LOOP.md`，描述将维护本仓库的 loop。

## 模式

| 模式 | 调度频率 | Starter | 首周 | Token 成本 |
|------|----------|---------|------|------------|
| [Daily Triage](patterns/daily-triage.md) | 1d–2h | [minimal-loop](starters/minimal-loop/) | **L1** 仅报告 | 低 |
| [PR Babysitter](patterns/pr-babysitter.md) | 5–15m | [pr-babysitter](starters/pr-babysitter/) | L1 监控 | 高 |
| [CI Sweeper](patterns/ci-sweeper.md) | 5–15m | [ci-sweeper](starters/ci-sweeper/) | L2 谨慎 | 很高 |
| [Dependency Sweeper](patterns/dependency-sweeper.md) | 6h–1d | [dependency-sweeper](starters/dependency-sweeper/) | L2 仅 patch | 中 |
| [Changelog Drafter](patterns/changelog-drafter.md) | 1d 或 tag | [changelog-drafter](starters/changelog-drafter/) | **L1** 草稿 | 低 |
| [Post-Merge Cleanup](patterns/post-merge-cleanup.md) | 1d–6h | [post-merge-cleanup](starters/post-merge-cleanup/) | **L1** 低峰期 | 低 |
| [Issue Triage](patterns/issue-triage.md) | 2h–1d | [issue-triage](starters/issue-triage/) | **L1** 仅提议 | 低 |

不确定选哪个？试试 [交互式选择器](https://cobusgreyling.github.io/loop-engineering/#interactive) 或 [pattern-picker](docs/pattern-picker.md)。

机器可读索引：[patterns/registry.yaml](patterns/registry.yaml)（7 个模式）

## 快速上手（5 分钟）

```bash
# 1. 脚手架初始化 starter（也可手动复制 — 见 starters/）
npx @cobusgreyling/loop-init . --pattern daily-triage --tool grok

# 2. 按你的调度频率估算 token 开销
npx @cobusgreyling/loop-cost --pattern daily-triage --level L1

# 3. 审计就绪度（budget + run-log 现已纳入评分）
npx @cobusgreyling/loop-audit . --suggest

# 4. 看分数如何攀升：空目录 → L1 → L2
bash scripts/before-after-demo.sh

# 5. 以仅报告模式启动（Grok 示例）
/loop 1d Run loop-triage. Update STATE.md. No auto-fix in week one.
```

三个 CLI 均通过 tag 发布到 npm — 见 [docs/RELEASE.md](docs/RELEASE.md)。无需 clone 本仓库。

**从源码开发**（monorepo 贡献者）：

```bash
cd tools/loop-init && npm ci && npm test && node dist/cli.js /path/to/project --pattern daily-triage --tool grok
cd tools/loop-audit && npm ci && npm test && node dist/cli.js /path/to/project --suggest
cd tools/loop-cost && npm ci && npm test && node dist/cli.js --pattern ci-sweeper --cadence 15m
```

分阶段上线：**L1 仅报告 → L2 辅助修复 → L3 无人值守** — 见 [loop-design-checklist](docs/loop-design-checklist.md)。

## 按工具查看示例

- [Grok](examples/grok/daily-triage.md)
- [Claude Code](examples/claude-code/)
- [Codex](examples/codex/)
- [GitHub Actions](examples/github-actions/)

## 运营与安全

- [故障模式](docs/failure-modes.md) — 事故式目录
- [反模式](docs/anti-patterns.md) — 上线前的设计误区
- [多 Loop 协调](docs/multi-loop.md) — loop 冲突时怎么办
- [Loop 运营](docs/operating-loops.md) — 成本、日志、何时关停
- [安全](docs/safety.md) — 黑名单、自动合并、MCP 权限范围
- [Security](SECURITY.md) — 漏洞报告与无人值守自动化风险
- [概念](docs/concepts.md) — 意图债、理解债、harness vs loop
- [MCP 手册](examples/mcp/) — 按模式分类的连接器示例

## 注意事项

Loop engineering 会放大判断力——无论好坏。

- **Token 成本** 可能因 sub-agent 与长时运行 loop 而急剧上升。
- **验证仍在你手上。** 无人值守的 loop 会无人值守地犯错。
- **理解债（comprehension debt）** 增长更快，除非你持续阅读 loop 产出的内容。
- 两个人跑同一个 loop，结果可能截然相反。Loop 不知道，你知道。

Addy Osmani：
> “去构建 loop。但要像打算继续做工程师的人那样构建——而不只是那个按启动键的人。”

## 贡献

欢迎分享生产级模式、工具映射与失败故事。见 [CONTRIBUTING.md](CONTRIBUTING.md)、[adopters](docs/adopters.md) 与 [GitHub Discussions](https://github.com/cobusgreyling/loop-engineering/discussions)。

## 参考来源

- [Cobus Greyling – Loop Engineering（Substack）](https://cobusgreyling.substack.com/p/loop-engineering)
- [Addy Osmani – Loop Engineering](https://addyosmani.com/blog/loop-engineering/)
- [署名与延伸阅读](resources/sources.md)

## 许可证

MIT

---

*实用、工具感知的 loop engineering 参考 — 可克隆的模式、可对照上线的清单，以及包含失败经验的真实故事。*

<p align="center">
  <a href="https://cobusgreyling.substack.com/p/loop-engineering">长文</a>
  ·
  <a href="https://cobusgreyling.github.io/loop-engineering/">展示页</a>
  ·
  <a href="https://github.com/cobusgreyling">Cobus Greyling</a>
</p>
