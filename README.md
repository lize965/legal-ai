# Legal AI — 多法域法律AI助手

基于 Claude Code 构建的法律AI Skill 和 Agent 集合，覆盖智能合同审查、知识产权模版、劳动纠纷、合规审查、法律文书生成等 8 大模块，支持多国法规适用。

## 模块总览

| 模块 | Skill 文件 | Agent 文件 | 说明 |
|------|-----------|------------|------|
| 🌐 法域路由器 | `skills/legal-jurisdiction-router.md` | — | 基础设施，识别/分发法域 |
| 📋 智能合同审查 | `skills/legal-contract-review.md` | `agents/contract-review-agent.md` | 条款风险识别、合同对比 |
| 🎨 知识产权模版 | `skills/legal-ip-templates.md` | `agents/ip-agent.md` | 专利/商标/著作权/商业秘密 |
| 👷 劳动纠纷 | `skills/legal-labor-disputes.md` | `agents/labor-agent.md` | 员工端+企业端，赔偿计算 |
| ✅ 合规审查 | `skills/legal-compliance.md` | `agents/compliance-agent.md` | 广告法/数据隐私/劳动合规 |
| 📄 法律文书生成 | `skills/legal-document-generation.md` | — | 诉讼/非诉文书 |
| 🔍 法律知识库问答 | `skills/legal-rag-qa.md` | — | RAG 法规案例问答 |
| 📊 案件预判 | `skills/legal-case-prediction.md` | — | 胜诉率/赔偿额预测 |
| 🔬 多模态证据分析 | `skills/legal-evidence-analysis.md` | — | OCR/截图/证据链分析 |

## 支持法域

| 代码 | 法域 | 法律体系 | 覆盖模块 |
|------|------|----------|---------|
| CN | 中国大陆 | 大陆法系 | 全部 |
| US | 美国（联邦+CA/NY/DE） | 英美法系 | 合同、IP、劳动 |
| EU | 欧盟 | 混合 | 数据隐私(GDPR)、IP |
| JP | 日本 | 大陆法系 | 合同、劳动 |
| HK | 中国香港 | 英美法系 | 合同、公司 |
| SG | 新加坡 | 英美法系 | 合同、公司 |

## 快速开始

### 1. 安装到 Claude Code

将此仓库克隆到项目目录的 `.claude/skills/` 下：

```bash
git clone https://github.com/YOUR_USERNAME/legal-ai.git .claude/skills/legal-ai
```

或将 `skills/` 目录下的文件复制到你项目中的 `.claude/skills/` 目录。

### 2. 使用技能

在 Claude Code 中直接提及法律相关任务，技能会自动激活：

```
帮我审查这份合同中的违约责任条款（适用中国法）

我需要一份竞业限制协议模版，适用加州法律

我被公司无故辞退了，帮我算一下能拿多少赔偿

这份广告文案有没有违反广告法的违禁词？
```

### 3. 手动触发

使用 `/legal-<module-name>` 格式手动触发特定技能：

```
/legal-contract-review
/legal-ip-templates
/legal-labor-disputes
/legal-compliance
```

## 项目结构

```
legal-ai/
├── README.md
├── .claude/
│   └── settings.json              # Claude Code 配置
├── skills/                         # 技能定义文件
│   ├── legal-jurisdiction-router.md
│   ├── legal-contract-review.md
│   ├── legal-ip-templates.md
│   ├── legal-labor-disputes.md
│   ├── legal-compliance.md
│   ├── legal-document-generation.md
│   ├── legal-rag-qa.md
│   ├── legal-case-prediction.md
│   └── legal-evidence-analysis.md
├── agents/                         # Agent 配置
│   ├── contract-review-agent.md
│   ├── ip-agent.md
│   ├── labor-agent.md
│   └── compliance-agent.md
├── knowledge/                      # 知识库
│   ├── cn-labor-law-reference.md
│   ├── ip-law-reference.md
│   └── jurisdiction-mapping.md
├── templates/                      # 文书模版
│   ├── ip/
│   └── labor/
└── calculator/                     # 计算引擎
    └── compensation-calculator.md
```

## 架构设计

```
用户请求
    │
    ▼
┌──────────────────────────┐
│   法域路由器              │
│   识别/确认适用法域        │
│   - 用户显式选择           │
│   - 关键词推断             │
│   - 上下文判断             │
└──────────┬───────────────┘
           │
    ┌──────┼──────┬──────┐
    ▼      ▼      ▼      ▼
┌──────┐┌──────┐┌──────┐┌──────┐
│ CN   ││ US   ││ EU   ││ …    │
└──┬───┘└──┬───┘└──┬───┘└──┬───┘
   │       │       │       │
   └───────┴───────┴───────┘
           │
           ▼
    ┌──────────────┐
    │ 统一输出格式  │
    │ (含法域标注)  │
    └──────────────┘
```

## MVP 路线图

- [x] 项目结构与架构设计
- [ ] 法域路由器 Skill
- [ ] 合同审查 Skill + Agent（CN/US）
- [ ] 劳动纠纷 Skill + Agent（CN）
- [ ] 知识产权模版 Skill + Agent（CN/US/EU）
- [ ] 合规审查 Skill（广告法/数据隐私）
- [ ] 法律文书生成 Skill
- [ ] 法律知识库 RAG Skill
- [ ] 赔偿计算器引擎
- [ ] 文书模版库

## 许可证

MIT License

## 免责声明

本项目仅供技术参考和学习使用，不构成法律建议。使用本工具生成的任何法律文书或分析结果，请务必由专业律师审查确认。
