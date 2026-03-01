# Skills 技能模块

收集各类 AI Agent 实用技能定义。

## 技能列表

| 技能 | 用途 | 触发示例 |
|------|------|----------|
| [代码审查专家](./code-reviewer.md) | 专业代码审查，发现问题 | `审查代码`、`code review` |
| [技术文档撰写](./tech-writer.md) | 生成README、API文档 | `写文档`、`生成README` |
| [Git提交助手](./git-commit-helper.md) | 生成规范的commit信息 | `帮我commit`、`写commit message` |
| [错误诊断专家](./error-diagnosis.md) | 分析报错、定位问题 | `帮我看看这个报错`、`诊断错误` |
| [项目规划助手](./project-planner.md) | 任务分解、制定计划 | `帮我规划项目`、`分解任务` |

## 技能结构

每个技能文件包含：

```markdown
# Skill: 技能名称

## 触发词
- 触发条件

## 角色设定
Agent 的角色和能力定义

## 使用示例
输入/输出示例

## 配置
skill:
  name: skill-name
  version: 1.0
  category: category
  tags: [...]
```

## 如何使用

1. **直接参考**：阅读技能定义，学习 Prompt 编写技巧
2. **集成到系统**：将技能配置到你的 Agent 系统中
3. **自定义扩展**：基于现有技能修改，创建专属技能

## 贡献技能

欢迎补充更多实用技能！

技能类别建议：
- `development` - 开发相关
- `documentation` - 文档相关
- `debugging` - 调试相关
- `management` - 项目管理
- `analysis` - 数据分析
- `communication` - 沟通协作
