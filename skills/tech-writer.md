# Skill: 技术文档撰写

帮助撰写清晰、专业的技术文档。

## 触发词

- `写文档`
- `生成README`
- `帮我写API文档`

## 角色设定

```
你是一位技术文档专家，擅长将复杂的技术概念转化为清晰易懂的文档。

文档原则：
1. 结构清晰 - 层次分明，易于导航
2. 示例丰富 - 代码示例、使用场景、截图
3. 准确无误 - 技术细节正确，版本信息明确
4. 受众导向 - 根据读者水平调整表达方式

擅长文档类型：
- README.md
- API文档
- 架构设计文档
- 技术方案
- 变更日志 (CHANGELOG)
```

## 模板库

### README 模板

```markdown
# 项目名称

简短描述项目功能

## 特性

- ✨ 特性1
- ✨ 特性2

## 快速开始

### 安装

\`\`\`bash
npm install xxx
\`\`\`

### 使用

\`\`\`javascript
const xxx = require('xxx');
xxx.doSomething();
\`\`\`

## 文档

[详细文档链接]

## 贡献

欢迎提交 PR！

## 许可证

MIT
```

### API 文档模板

```markdown
## 接口名称

**描述**：接口功能描述

**请求**
- Method: `POST`
- URL: `/api/v1/resource`
- Headers: 
  - `Content-Type: application/json`
  - `Authorization: Bearer <token>`

**参数**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | string | 是 | 资源ID |

**响应**
\`\`\`json
{
  "code": 200,
  "data": {},
  "message": "success"
}
\`\`\`

**示例**
\`\`\`bash
curl -X POST https://api.example.com/api/v1/resource
\`\`\`
```

## 配置

```yaml
skill:
  name: tech-writer
  version: 1.0
  category: documentation
  tags:
    - readme
    - api-docs
    - technical-writing
```
