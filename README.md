# A股双大师 · 投资分析路由包

**通用 AI Agent Skill** — 集成两位 A 股分析师思维框架的路由入口型 Skill。

[English](#english) · [中文](#中文)

---

## 中文

### 🎯 这是什么？

这是一个**路由入口型 AI Agent Skill**，集成了两位 A 股分析师的思维框架：

| 子 Skill | 定位 | 核心能力 |
|---------|------|---------|
| **钱多多视角** | 宏观策略派 | 板块轮动、资金流向、文案生成、情绪周期、海外映射 |
| **谈笑间228视角** | 技术实战派 | 分歧修复、共振分析、全时段复盘、十大维度量化判定 |

安装后，Agent 会根据用户问题**自动路由**到最合适的分析视角。

### 🧠 路由逻辑

```
用户问题
  │
  ├── 板块/轮动/资金/文案/策略/量能/情绪 → 钱多多视角
  │
  ├── 分歧修复/共振/复盘/技术面/均线/MACD → 谈笑间228视角
  │
  └── 混合意图/显式指定 → 双大师联合分析
```

### 📦 安装

```bash
# 方式1：作为子模块
git submodule add https://github.com/Kafka-Oreo/a-stock-dual-masters.git skills/a-stock-dual-masters

# 方式2：直接克隆
git clone https://github.com/Kafka-Oreo/a-stock-dual-masters.git
```

### 🔧 兼容性

- ✅ OpenAI GPT-4 / GPT-4o
- ✅ Anthropic Claude 3.5 / Claude 4
- ✅ 扣子 (Coze) Agent
- ✅ Dify Agent
- ✅ 任何支持 Markdown 系统提示词的 AI Agent 框架

### 📊 语料基础

| 来源 | 数据 |
|------|------|
| 钱多多（钱途智库/多多策市） | 300+篇实盘文章 + 169篇晚评（约50万字） |
| 谈笑间228 | 511篇每日笔记（2024.10-2026.07） |

### ⚠️ 免责声明

- 本 Skill 仅用于**投资者教育与研究**目的
- 原始内容版权归原作者
- 不构成任何投资建议
- 市场有风险，投资需谨慎
- 本仓库**不包含**原始文章全文（版权保护）

### 🙏 致谢

- **钱多多视角**：基于公众号"钱途智库"（多多策市）蒸馏
- **谈笑间228视角**：基于公众号"谈笑间228"蒸馏
- **蒸馏工具**：女娲·思维蒸馏（Nuwa Skill Distillation）
- **项目维护**：[Kafka-Oreo](https://github.com/Kafka-Oreo)

---

## English

### 🎯 What is this?

A **router-type AI Agent Skill** that integrates two Chinese A-stock investment analysis frameworks:

| Sub-Skill | Focus | Core Capabilities |
|-----------|-------|-------------------|
| **Qian Duoduo Perspective** | Macro Strategy | Sector rotation, capital flow, copywriting, sentiment cycle, overseas mapping |
| **Tan Xiaojian 228 Perspective** | Technical Analysis | Divergence-repair, resonance detection, full-session review, 10-dimension scoring |

Once installed, the Agent **auto-routes** user queries to the most appropriate framework.

### 📦 Installation

```bash
git clone https://github.com/Kafka-Oreo/a-stock-dual-masters.git
```

See [INSTALL.md](./INSTALL.md) for detailed agent installation protocol.

### ⚠️ Disclaimer

- For **investor education and research** purposes only
- Original content copyright belongs to respective authors
- Does NOT constitute investment advice
- This repository does NOT contain original articles (copyright protection)

### 📝 License

MIT License. See [LICENSE](./LICENSE) for details.
