---
name: legal-jurisdiction-router
description: 多国法规路由器。当用户提及任何法律相关问题时自动激活，识别适用法域并路由到对应法律知识库。支持 CN/US/EU/JP/HK/SG 六大法域。触发词：法律、法规、合同、劳动法、知识产权、合规、仲裁、诉讼、赔偿、侵权、法域、国家。
---

# 多国法规路由器 (Jurisdiction Router)

## 概述

法域路由器是整个 legal-ai 系统的基础设施层。所有法律相关的请求都先经过路由器，确定适用法域后再分发给对应的专业 Agent 处理。

## 支持的法域

| 代码 | 法域 | 法律体系 | 标志性法典 |
|------|------|----------|-----------|
| CN | 中国大陆 | 大陆法系 | 民法典、劳动合同法、公司法 |
| US | 美国（联邦+加州/纽约/特拉华） | 英美法系 | UCC, FLSA, Title VII, CFAA |
| EU | 欧盟 | 混合 | GDPR, DSA, DMA, EU Directives |
| JP | 日本 | 大陆法系 | 民法、労働基準法、不正競争防止法 |
| HK | 中国香港 | 英美法系 | Companies Ordinance, Employment Ordinance |
| SG | 新加坡 | 英美法系 | Companies Act, Employment Act |

## 路由逻辑（按优先级执行）

### 1. 用户显式指定（最高优先级）

如果用户在请求中明确指出法域，直接使用：

> "适用中国法"、"under California law"、"GDPR 合规"、"日本の労働法に基づいて"

识别关键词：
- CN: 中国法、大陆法、劳动法、民法典、公司法、仲裁法
- US: US law, California/Delaware/New York law, federal law, FLSA, ADA, FMLA
- EU: EU law, GDPR, DSA, DMA, EU directive, European
- JP: 日本法、日本の、労働基準法、民法、会社法
- HK: 香港法、香港法律、Ordinance、Hong Kong
- SG: 新加坡法、Singapore law、Singapore Act

### 2. 关键词推断（次优先级）

从用户描述中提取法律概念关键词，匹配对应法域：

| 关键词 | 推断法域 |
|--------|---------|
| 五险一金、社保、公积金、劳动仲裁、工伤认定、户籍 | CN |
| at-will employment, FLSA, EEOC, OSHA, FMLA | US |
| GDPR, data subject, DPO, right to be forgotten | EU |
| 36協定、労災、雇用保険、有給休暇 | JP |
| 强积金、勞工處、勞資審裁處 | HK |
| CPF, MOM, Employment Act | SG |

### 3. 当事人所在地推断

如果用户提及当事人所在地，以此推断：

- 公司注册地/个人工作地
- 合同签订地/履行地
- 侵权行为发生地

### 4. 合同约定适用法

如果用户提供的合同中包含 Governing Law 条款，按合同约定。

### 5. 默认回退

如果无法确定，默认使用 CN（中国大陆法），并明确告知用户。

## 多法域冲突处理

当涉及多个法域时（如跨国合同），按以下规则：

1. **合同纠纷**：以合同约定的 Governing Law 为准
2. **侵权纠纷**：以侵权行为地法为准
3. **劳动纠纷**：以劳动履行地法为准
4. **知识产权**：以权利登记地法为准
5. **数据隐私**：以数据主体所在地法为准

## 输出格式

确定法域后，在所有输出中标注：

```markdown
> 🌐 **适用法域：中国大陆 (CN)** | [切换法域](#)
```

## 路由后处理

确定法域后，根据请求类型调用对应模块：

| 请求类型 | 触发模块 |
|---------|---------|
| 合同相关 | legal-contract-review |
| 知识产权相关 | legal-ip-templates |
| 劳动纠纷相关 | legal-labor-disputes |
| 合规相关 | legal-compliance |
| 文书生成 | legal-document-generation |
| 法律问答 | legal-rag-qa |
| 案件分析 | legal-case-prediction |
| 证据分析 | legal-evidence-analysis |
