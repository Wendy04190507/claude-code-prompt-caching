# Maximizing Cache Hit Rate — Claude Code Skill

[English](#english) | [中文](#中文)

---

## 中文

### 这是什么？

一个 Claude Code 技能，教你如何正确构建 Anthropic API 的 prompt，**最大化 prompt caching 命中率**，将重复调用的输入 token 成本降低高达 **90%**。

### 它解决什么问题？

Anthropic 的 prompt caching 功能可以将重复内容的成本降到 1/10，但前提是 **缓存断点（cache_control）必须放在正确的位置**。大多数开发者会犯这些错误：

- ❌ 把 `cache_control` 放在每次变化的用户输入上 → 缓存**永远不命中**
- ❌ 以为每个 `cache_control` 创建独立缓存 → 实际上缓存是**从 byte 0 开始的连续前缀**
- ❌ 缓存内容不到 1024 tokens → API **静默忽略**，不报错、不缓存
- ❌ 忘了 5 分钟 TTL → 缓存过期了都不知道

这个技能会教你正确的做法。

### 核心概念：瀑布布局

```
Byte 0                                              对话末尾
├────────── 缓存前缀（10% 价格） ──────────┤── 不缓存（全价）──┤
│ system prompt │ tool 定义 │ 固定文档     │ 用户消息 │ 问题   │
│               │           │ cache_ctrl   │                    │
```

**静态在前，动态在后，缓存断点只放在静态内容之后。**

### 安装方式

#### 方式一：通过 Marketplace 安装（推荐）

在 Claude Code 中运行：
```
/plugin install marketplace github:Wendy04190507/claude-code-prompt-caching
```

然后将插件中的技能安装到本地：
```
/plugin install maximizing-cache-hit-rate@claude-code-prompt-caching
```

#### 方式二：手动安装

```bash
# 克隆仓库
git clone https://github.com/Wendy04190507/claude-code-prompt-caching.git

# 复制技能到 Claude Code 自动发现目录
mkdir -p ~/.claude/skills/maximizing-cache-hit-rate
cp claude-code-prompt-caching/skills/maximizing-cache-hit-rate/SKILL.md \
   ~/.claude/skills/maximizing-cache-hit-rate/SKILL.md

# 重启 Claude Code，技能自动生效
```

### 预估节省

基于 Anthropic 缓存定价模型（缓存读取 = 10% 原价）的理论估算：

| 场景 | 调用次数 | 无缓存消耗 | 正确缓存后消耗 | 节省 |
|------|---------|-----------|--------------|------|
| 多轮客服聊天 | 50 轮 | ~160,000 tokens | ~18,880 tokens | **~88%** |
| RAG 文档问答 | 100 次 | ~350,000 tokens | ~216,350 tokens | **~38%** |
| 多租户 SaaS | 1,000 次 | ~4,500,000 tokens | ~1,353,150 tokens | **~70%** |

*注：上述为基于缓存定价公式的理论估算。实际节省取决于静态内容占比、调用频率和缓存 TTL 窗口。*

### 技能内容

- ✅ 缓存机制原理（前缀模型）
- ✅ 4 种核心缓存模式（系统提示词+工具、RAG、少样本、多轮对话）
- ✅ 关键约束（1024 token 最低门槛、5 分钟 TTL、最多 4 个断点）
- ✅ 命中率测量方法
- ✅ 8 个常见错误 + 修复方案
- ✅ 8 条自我合理化陷阱（"我以为..." → "实际上是..."）
- ✅ 故障排查决策树
- ✅ 缓存预热策略

### 许可证

MIT — 随意使用、修改、分发。

---

## English

### What is this?

A Claude Code skill that teaches you how to structure Anthropic API prompts to **maximize prompt cache hit rate**, reducing repeated input token costs by up to **90%**.

### What problem does it solve?

Anthropic's prompt caching can cut costs to 1/10 for repeated content — but only if **cache_control breakpoints are placed correctly**. Most developers make these mistakes:

- ❌ Placing `cache_control` on user input that changes every call → cache **NEVER hits**
- ❌ Thinking each `cache_control` creates an independent cache → cache is actually a **contiguous prefix from byte 0**
- ❌ Cached content under 1,024 tokens → API **silently ignores** the marker
- ❌ Forgetting the 5-minute TTL → cache expires without warning

This skill teaches the correct approach.

### Core Concept: The Waterfall Layout

```
Byte 0                                              End of prompt
├────────── CACHED PREFIX (10% cost) ───────┤── NOT CACHED (full) ──┤
│ system prompt │ tool defs │ static docs    │ user msgs │ query    │
│               │           │ cache_ctrl     │                      │
```

**Static first, dynamic last. Cache breakpoints go AFTER static content ONLY.**

### Installation

#### Option 1: Via Marketplace (Recommended)

In Claude Code:
```
/plugin install marketplace github:Wendy04190507/claude-code-prompt-caching
```

Then install the skill from the plugin:
```
/plugin install maximizing-cache-hit-rate@claude-code-prompt-caching
```

#### Option 2: Manual Install

```bash
git clone https://github.com/Wendy04190507/claude-code-prompt-caching.git
mkdir -p ~/.claude/skills/maximizing-cache-hit-rate
cp claude-code-prompt-caching/skills/maximizing-cache-hit-rate/SKILL.md \
   ~/.claude/skills/maximizing-cache-hit-rate/SKILL.md
# Restart Claude Code — the skill auto-loads from ~/.claude/skills/
```

### Estimated Savings

Based on Anthropic's cache pricing model (cache reads = 10% of base price):

| Scenario | Calls | No Cache | With Correct Cache | Savings |
|----------|-------|----------|-------------------|---------|
| Multi-turn chatbot | 50 turns | ~160,000 tokens | ~18,880 tokens | **~88%** |
| RAG Q&A | 100 queries | ~350,000 tokens | ~216,350 tokens | **~38%** |
| Multi-tenant SaaS | 1,000 requests | ~4,500,000 tokens | ~1,353,150 tokens | **~70%** |

*Note: These are theoretical estimates based on cache pricing formulas. Actual savings depend on static content ratio, call frequency, and cache TTL windows.*

### Skill Contents

- ✅ Cache mechanism (prefix model)
- ✅ 4 core caching patterns
- ✅ Critical constraints (1,024-token min, 5-min TTL, 4-breakpoint limit)
- ✅ Hit rate measurement
- ✅ 8 common mistakes + fixes
- ✅ 8 rationalization traps
- ✅ Troubleshooting flowchart
- ✅ Cache warming strategy

### License

MIT — free to use, modify, and distribute.

---

🤖 Built with [Claude Code](https://claude.com/claude-code) using TDD methodology.
