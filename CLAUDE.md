# Startup Idea Hunter - 创业想法搜索项目

## 项目说明

这是一个自动化创业想法搜索工作流。通过 AI Agent 团队并行搜索全球互联网信息源，发现零成本可启动的创业机会，并生成详细可落地的 Markdown 报告。

## 触发方式

当用户说出以下任何指令时，启动工作流：
- "开始搜索创业 idea" / "开始创业搜索" / "启动搜索" / "跑一下工作流"
- 或者用户明确要求执行 `startup_workflow.md` 中定义的工作流

## 工作流定义

详见 `startup_workflow.md`，包含：
- 团队结构（5 个角色）
- 每个 Agent 的完整 prompt
- 任务依赖关系
- 执行步骤
- 输出格式

## 执行流程概要

1. **创建团队** `startup-idea-hunter`
2. **并行启动 3 个研究员**（海外/国内/技术）搜索信息源
3. **等 3 个研究员完成后**，启动分析师汇总筛选 Top 10 Idea
4. **分析师完成后**，由 team-lead 整合输出最终 Markdown 报告到 `startup_ideas_report.md`

## 核心约束

- 零成本启动（靠个人时间+技能）
- 不限领域
- 一个人可做
- 1-4 周内可出 MVP

## 输出

- 报告路径：`/home/adam_chen/starup_agent/startup_ideas_report.md`
