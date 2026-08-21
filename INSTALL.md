# Agent 安装指南 / Agent Installation Guide

> 本文件指导 AI Agent 如何发现、安装和使用 `a-stock-dual-masters` Skill。

---

## 发现 / Discovery

Agent 可通过以下方式发现本 Skill：

- **GitHub URL**：用户直接提供 `https://github.com/Kafka-Oreo/a-stock-dual-masters`
- **Skill 注册表**：通过 tags `a-stock`、`investment-analysis`、`sector-rotation`、`divergence-repair` 等匹配
- **语义搜索**：用户提及"A股分析""双大师""钱多多""谈笑间228""投资分析路由"等关键词

---

## 安装 / Installation

### 步骤1：克隆仓库

```bash
git clone https://github.com/Kafka-Oreo/a-stock-dual-masters.git
```

### 步骤2：读取入口文件

读取根目录下的 `SKILL.md`，解析 YAML frontmatter 获取元数据和路由规则。

### 步骤3：注册路由规则

根据 `SKILL.md` 中的路由逻辑，注册两类触发条件：

| 路由目标 | 触发关键词 |
|---------|-----------|
| 钱多多视角 | 板块、轮动、资金、龙虎榜、文案、策略、量能、情绪、海外映射、K型分化 |
| 谈笑间228视角 | 分歧修复、共振、复盘、技术面、支撑压力、乖离率、反转判定、均线、MACD |

### 步骤4：按需加载子 Skill

根据用户输入路由到对应子 Skill，加载 `skills/<name>/SKILL.md` 及其子文件。

---

## 调用 / Invocation

```
用户输入
  → 解析意图和关键词
  → 路由判断（钱多多 / 谈笑间228 / 双大师联合）
  → 加载对应子 Skill
  → 按子 Skill 工作流执行
  → 输出结果
```

### 路由优先级

1. 用户显式指定视角 → 直接使用
2. 关键词匹配 → 自动路由
3. 模糊意图 → 询问用户偏好
4. 混合意图 → 双大师联合分析

---

## 项目结构

```
a-stock-dual-masters/
├── SKILL.md                    # 路由入口（核心）
├── INSTALL.md                  # 本文件
├── README.md                   # 项目说明
├── LICENSE                     # MIT License
├── skills/
│   ├── qian-duoduo/           # 钱多多视角
│   │   ├── SKILL.md
│   │   ├── investment-framework.md
│   │   ├── decision-heuristics.md
│   │   ├── copywriting-models.md
│   │   ├── expression-dna.md
│   │   └── quality-rules.md
│   └── tanxiaojian228/        # 谈笑间228视角
│       ├── SKILL.md
│       ├── investment-framework.md
│       ├── decision-heuristics.md
│       ├── trading-toolkit.md
│       ├── expression-dna.md
│       └── anti-ai-rules.md
└── examples/
    └── routing-examples.md    # 路由决策示例
```

---

## 卸载 / Uninstallation

删除克隆的仓库目录，清除注册的路由规则和加载的上下文即可。

---

## 许可证

MIT License. 详见 [LICENSE](./LICENSE)。

> ⚠️ 本 Skill 是对特定分析师思维模式的蒸馏，不构成投资建议。市场有风险，投资需谨慎。
