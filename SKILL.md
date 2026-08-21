---
name: a-stock-dual-masters
display_name: A股双大师 · 投资分析路由
version: 1.0.0
author: Kafka-Oreo
license: MIT
language: zh-CN
tags:
  - a-stock
  - investment-analysis
  - sector-rotation
  - divergence-repair
  - market-commentary
  - chinese-market
description: |
  A股投资分析双大师路由包。集成钱多多视角（板块轮动/资金流向/文案生成）和谈笑间228视角（分歧修复/共振分析/全时段复盘），根据用户问题自动路由到最合适的分析框架。
capabilities:
  - sector-rotation-analysis
  - capital-flow-interpretation
  - divergence-repair-analysis
  - resonance-detection
  - full-session-review
  - copywriting-generation
  - investment-strategy
triggers:
  - 板块轮动分析
  - 资金流向解读
  - 行业趋势判断
  - 市场风格切换
  - 投资策略制定
  - 视频/公众号文案生成
  - 筹码结构分析
  - 龙虎榜解读
  - 个股分歧修复分析
  - 共振信号识别
  - 盘前/午间/晚间复盘
  - 技术面量化判定
  - 趋势反转vs超跌反弹判定
  - 预期管理/风险提示
---

# A股双大师 · 投资分析路由

> 本 Skill 是一个**路由入口**，集成了两位 A 股分析师的思维框架，根据用户问题自动路由到最合适的分析视角。

## 路由规则

根据用户输入的关键词和意图，自动选择对应子 Skill：

### → 钱多多视角（偏宏观/策略/文案）

**触发条件**（满足任一即路由到钱多多）：
- 板块轮动分析、资金流向解读
- 行业趋势判断、市场风格切换
- 投资策略制定、操作建议
- 视频/公众号/口播文案生成
- 筹码结构分析、龙虎榜解读
- 量能水位判断、情绪周期分析
- 海外映射分析、三重警戒线
- 高低切换判断、K型分化分析
- 涨价传导链、产业链分析

**关键词**：板块、轮动、资金、龙虎榜、文案、策略、风格切换、量能、情绪、海外映射、K型分化、涨价传导

**子 Skill 路径**：`skills/qian-duoduo/SKILL.md`

---

### → 谈笑间228视角（偏个股/技术/复盘）

**触发条件**（满足任一即路由到谈笑间228）：
- 个股分歧修复分析
- 共振信号识别（海外链+国产替代+大金融）
- 盘前竞价/午间/晚间复盘
- 技术面量化判定（十大维度）
- 趋势反转 vs 超跌反弹判定
- 预期管理、风险提示
- 均线结构分析、MACD/OBV/RSI 判定
- 情绪陪伴（投资焦虑安抚）

**关键词**：分歧修复、共振、复盘、技术面、支撑、压力、乖离率、预期、反转判定、超跌反弹、均线、MACD、OBV

**子 Skill 路径**：`skills/tanxiaojian228/SKILL.md`

---

### → 双大师联合分析

**触发条件**：
- 用户明确要求两个视角同时分析
- 问题涉及"策略+技术"双重维度
- 板块分析需要结合宏观判断和个股技术面

**执行顺序**：
1. 先用**谈笑间228**做技术面诊断（趋势判定+复盘框架）
2. 再用**钱多多**做策略面补充（板块轮动+资金流向+持续性判断）
3. 综合两个视角输出统一结论

---

## 子 Skill 加载说明

Agent 在路由确定后，应加载对应子 Skill 的完整内容：

```
路由判断完成
  → 钱多多视角：加载 skills/qian-duoduo/SKILL.md
  → 谈笑间228视角：加载 skills/tanxiaojian228/SKILL.md
  → 双大师联合：依次加载两个子 Skill
```

每个子 Skill 目录下包含：
- `SKILL.md`：核心方法论摘要 + 路由描述
- `investment-framework.md`：完整投资思维模型
- `decision-heuristics.md`：决策启发式
- `expression-dna.md`：表达风格 DNA
- 其他专项文档（按需加载）

## 免责声明

本 Skill 仅用于**投资者教育与研究**目的。原始内容版权归原作者。
不构成任何投资建议。市场有风险，投资需谨慎。
