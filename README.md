# AI Agent Toolkit

AI Agent 工具集合，用于保存和整理各类 AI Agent 相关的工具、脚本和资源。

## 目录结构

```
ai-agent-toolkit/
├── prompts/          # 提示词模板
│   ├── basic-role.md       # 角色设定模板
│   ├── task-execution.md   # 任务执行模板
│   ├── coding-assistant.md # 代码助手模板
│   ├── documentation.md    # 文档生成模板
│   └── data-analysis.md    # 数据分析模板
├── workflows/        # 工作流配置
│   ├── conversation-workflow.md  # 对话式工作流
│   ├── task-orchestration.md     # 任务编排工作流
│   ├── tool-calling.md           # 工具调用工作流
│   └── multi-agent.md            # 多Agent协作
├── scripts/          # 实用脚本
├── skills/           # Agent 技能模块
└── docs/             # 文档和笔记
```

## 内容概览

### 📝 Prompt 模板

| 模板 | 用途 |
|------|------|
| [基础角色设定](./prompts/basic-role.md) | 定义 Agent 的角色和能力 |
| [任务执行](./prompts/task-execution.md) | 任务分解、问题解决、决策辅助 |
| [代码助手](./prompts/coding-assistant.md) | 代码生成、审查、调试 |
| [文档生成](./prompts/documentation.md) | API文档、README、技术方案 |
| [数据分析](./prompts/data-analysis.md) | 数据探索、报告生成、SQL查询 |

### 🔄 工作流配置

| 工作流 | 用途 |
|--------|------|
| [对话式工作流](./workflows/conversation-workflow.md) | 多轮对话、上下文管理、状态机 |
| [任务编排](./workflows/task-orchestration.md) | 任务分解、并行执行、错误恢复 |
| [工具调用](./workflows/tool-calling.md) | 工具选择、执行、缓存 |
| [多Agent协作](./workflows/multi-agent.md) | 专家会诊、层级管理、竞争选择 |

## 使用说明

1. **Prompt 模板**：复制需要的模板，根据实际场景调整参数
2. **工作流配置**：作为 Agent 系统的设计参考，可根据平台适配实现

## 贡献指南

欢迎补充更多实用的模板和配置！

---

创建时间：2026-03-02
维护者：@xuebuhuia
