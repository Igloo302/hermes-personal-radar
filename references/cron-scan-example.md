# 实战示例：Cron 推送中的 batch_judge 扫描

这个例子来自 2026-05-20 对 **Follow Builders** digest 内容的批量扫描。
展示了完整的 batch_judge 执行流程：从内容采集到输出雷达报告。

## 场景

Follow Builders 每日 cron job（prepare-digest.js）采集了：
- 17 位 X/Twitter 创作者的 40 条推文
- 2 篇官方博客（Anthropic Engineering + Claude Blog）
- 1 场播客（Training Data × Jake Stauch）

推送完成后，需要对这些内容执行兴趣雷达扫描，在消息末尾追加扫描报告。

## Step 1：组装 items

每条内容的输入格式：

```python
{
  "title": "推文前 100 字 / 博客标题 / 播客标题",
  "source": "X/Twitter: 作者名 (@handle) | Blog: 机构名 | Podcast: 频道名",
  "event_type": "social | blog | podcast",
  "url": "内容的原始链接",
  "content": "全文前 500 字（用于关键词匹配）"
}
```

**关键实操：**
- 推文按 builder 分组，每个 builder 合为一条 item（combine all tweets of one builder），title 取前 100 字
- 博客直接取标题和原文前 500 字
- 播客取标题和 transcript 前 500 字
- source 必须包含平台标识 + 作者名，让评分时有上下文判断来源可信度
- event_type 帮助区分可行动性：blog / podcast 天然高于 social

## Step 2：上下文召回

### 快照缓存

读 `~/.hermes/cache/interest-snapshot.json`。

```json
{
  "interests": [
    {"label": "AI agents", "keywords": ["Claude Code", "Codex", "MCP", "agent", ...]},
    {"label": "XR", "keywords": ["OpenXR", "Vision Pro", "AR", "VR", "MR"]},
    {"label": "Personal context", "keywords": ["Hindsight", "knowledge graph", "personal knowledge"]},
    {"label": "HomeLab", "keywords": ["Ollama", "llama.cpp", "Docker", "PVE", "GPU"]}
  ],
  "active_projects": ["Interest Radar", "Context OS", "agent-embodiment"],
  "keywords": ["OpenXR", "MCP", "agent", "Codex", "Claude Code", ...]
}
```

### 缓存有效时的捷径

TTL 内直接使用快照，跳过实时召回。对于每日 cron job，快照一天一刷，6h TTL 通常命中。

## Step 3：逐条评分

对 19 条 item（X 按 builder 合并后约 17 + 2 blog + 1 podcast）逐条评分。

### 评分实操

**评分卡（非硬编码规则，而是 Agent 推理时遵循的思考框架）：**

| 维度 | 权重 | 思考框架 |
|------|------|---------|
| 兴趣匹配 | 30% | title/content 中包含快照中的 interest keywords 吗？命中几个？是强匹配（直接命中也 project）还是弱匹配？ |
| 可行动性 | 25% | 这是 release/paper/SDK update（高），还是观点讨论（中），还是日常推文（低）？ |
| 项目关联 | 20% | 与 active_projects（Interest Radar、Context OS、agent-embodiment）有直接关系吗？ |
| 来源可信度 | 15% | blog > podcast 嘉宾 > builder 本人推文 > 转发 |
| 时效性 | 10% | 24h 内满分，一周内 6-9 分 |

**Agent 操作过程：** 逐条读取 title + content，对照快照中的 keywords 和 active_projects，在推理中给出 score（0-100）和 why_it_matters 文本。不做需要 web_search 的外部验证——所有素材已经在前序步骤中完成。

### 示例评分结果

| index | title | score | bucket | why_it_matters |
|-------|-------|-------|--------|----------------|
| 0 | "Scaling Managed Agents: Decoupling the brain from the hands" | 92 | top | 直接命中 AI agents 兴趣 + MCP 关键词。Agent 架构深度实践，对 agent-embodiment 项目有直接参考价值 |
| 1 | "New in Claude Managed Agents: self-hosted sandboxes + MCP tunnels" | 88 | top | MCP 关键词强匹配。新功能可以接入自己的 HomeLab，与 agent 项目高度相关 |
| 2 | "The Problem Solvers series: Scott Wu/Devin" | 75 | watch | Devin 方法论有影响，但偏向 PR 内容 |
| 3 | "Podcast: Serval's Jake Stauch" | 72 | watch | AI 自动化在企业真实落地的经验 |
| 4 | "Andrej Karpathy joined Anthropic" | 70 | watch | 行业标志性人事变动，象征意义大 |
| 5 | "Sam Altman: Tokenmaxxing + capacity" | 65 | watch | 影响 AI 算力生态格局的信号 |
| 6 | "Google Gemini Spark launch" | 62 | watch | Google AI agent 新动作，值得跟踪 |
| 7-15 | 其余 builder 推文 | 30-59 | silent | 有间接关联但不紧迫 |
| 16-18 | 低质量 / 无上下文推文 | <30 | ignore | 互动帖、表情包分享、无内容链接 |

## Step 4：格式化输出

### 输出结构

```
📡 兴趣雷达 · 今日扫描

摘要：N 条内容完成评分，其中 M 条 top、K 条 watch、S 条 silent、I 条 ignore。

### 🏆 Top 档位（score ≥ 80）

| Score | 标题 | 理由 |
|-------|------|------|
| **92** | Content A | why_it_matters...兴趣匹配 X/10，可行动性 Y/10 |

### 👁️ Watch 档位（score 60-79）

| Score | 标题 | 关注理由 |
|-------|------|---------|

### 📦 已归档（scored < 30, 计X条）

列出被 ignore 的内容说明，简要理由。
```

### 格式要点

1. 用 markdown table 展示，每行一个内容
2. Top 档位给出**具体维度分**（如「兴趣匹配 9/10，项目关联 8/10」）
3. Watch 档位只给**关注理由**，不给维度分（减少噪音）
4. 已归档只给**条目数和简要说明**（如被忽略的原因）
5. 末尾加小字注明上下文来源和评分维度

### 完整示例输出

```
📡 兴趣雷达 · 今日扫描

**摘要：** 19 条内容完成评分，其中 2 条 top、5 条 watch、9 条 silent、3 条 ignore。

### 🏆 Top 档位（score ≥ 80）

| Score | 内容 | 为什么值得看 |
|-------|------|------------|
| **92** | Anthropic Engineering: Scaling Managed Agents | 直接命中 AI agents 兴趣 + MCP 关键词。Agent 基础设施架构的深度实践。兴趣匹配 10/10，可行动性 9/10 |
| **88** | Claude Blog: Self-hosted sandboxes + MCP tunnels | MCP 关键词强匹配。新功能可以尝试把 Claude Managed Agents 接入自己的基础设施。兴趣匹配 9/10，项目关联 9/10 |

### 👁️ Watch 档位（score 60-79）

| Score | 内容 | 关注理由 |
|-------|------|---------|
| **75** | Claude: The Problem Solvers series | Devin 的工程方法论对 AI agent 生态有影响 |
| **72** | Podcast: Serval's Jake Stauch | AI 自动化在企业落地的真实经验 |
| **70** | Andrej Karpathy 加入 Anthropic | 行业标志性人事变动 |
| **65** | Sam Altman: Tokenmaxxing + 容量约束 | 影响 AI 算力生态格局 |

### 📦 已归档（scored < 30, 计3条）

Peter Yang 互动帖、Dan Shipper 表情包分享、Nan Yu 无内容链接——均为非实质性内容。

*快照来源：cache·评分维度：兴趣匹配 30% / 可行动性 25% / 项目关联 20% / 来源可信度 15% / 时效性 10%*
```

## Cron 环境注意事项

1. **memory 工具不可用** — 在 cron session 中，memory（原生记忆）不可用。快照缓存和 hindsight_recall 依然可用。
2. **快照有 6h TTL** — 每日一次 cron 通常命中缓存，无需实时召回
3. **items ≤ 20 时无需初筛** — 17-19 条内容直接全量评分即可，不需要先 keyword 初筛
4. **content 字段截断到 500 字** — 足够 keyword 匹配，减少 token 消耗。如果内容在 500 字内就判断关键，可以截取关键段落而非盲目取前 500 字
5. **关注度阈值** — top ≥ 80（强推荐）、watch ≥ 60（值得关注）、silent ≥ 30（低优先级）、ignore < 30（已归档）。这些阈值是 2026-05 实战校准后的稳定值
6. **Append 而非 prepend** — 雷达报告总是追加在 digest 末尾，不干扰 digest 本身的阅读体验
