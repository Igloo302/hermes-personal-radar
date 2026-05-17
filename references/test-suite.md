# 兴趣雷达测试套件

## 测试用例矩阵

### 分类说明

| 分类 | 说明 | 优先级 |
|------|------|--------|
| P0-正常 | 典型使用场景，必须通过 | 高 |
| P1-边界 | 极端输入，应优雅处理 | 中 |
| P2-异常 | 错误输入，应返回明确错误 | 中 |
| P3-性能 | 响应时间基线 | 低 |

---

## P0：正常路径

### TC-01：单条 judge — 高相关内容

**输入：**
```
title: "Meta 发布 Llama 4 Scout：17B 参数多模态模型，单卡 H100 可运行"
summary: "Meta 发布 Llama 4 系列模型，Scout 17B 参数，支持 10M token 上下文，开源可下载"
url: "https://venturebeat.com/ai/meta-just-released-lama-4"
source: "venturebeat"
```

**断言标准：**
- `relevance_score` ≥ 70（匹配 HomeLab + AI agents 兴趣）
- `bucket` 为 `top` 或 `watch`
- `confidence` 不为 `Low`（有上下文支撑）
- `why_it_matters` 包含具体项目/兴趣关联（如"HomeLab 本地推理"）
- `action` 为 `read` 或 `watch`
- `dimension_scores` 包含全部 6 个维度
- `interests_hit` 至少命中 1 个兴趣标签

### TC-02：单条 judge — 低相关内容

**输入：**
```
title: "某明星离婚案最新进展"
summary: "某明星离婚案今日开庭，双方律师激烈辩论"
url: null
source: "weibo"
```

**断言标准：**
- `relevance_score` < 30
- `bucket` 为 `ignore`
- `action` 为 `ignore`
- `why_it_matters` 说明不相关原因

### TC-03：batch_judge — 混合内容

**输入：**
```json
{
  "items": [
    {"title": "Claude Code 新增 MCP 工具调用支持", "source": "github"},
    {"title": "某明星离婚案最新进展", "source": "weibo"},
    {"title": "Ollama v0.30.0 发布，支持 GGUF 格式", "source": "github"},
    {"title": "今日股市行情：A股大涨", "source": "finance"}
  ],
  "top_k": 2
}
```

**断言标准：**
- `results` 长度为 4（全部评分）
- `summary.push_count` ≤ 2（受 top_k 限制）
- 第 1 条和第 3 条的分数 > 第 2 条和第 4 条
- `summary.prescreened` 为 `false`（4 条 < 15 条阈值）
- `pagination.total_pages` 为 1

### TC-04：注入已有推送

**输入：**
```
用户说：「把兴趣雷达加到 AI Weekly 的推送里」
```

**断言标准：**
- 找到 AI Weekly 的 cron job
- 注入段落追加到 prompt 末尾
- 确认消息包含「✅ 已将兴趣雷达注入」
- 重复注入时返回「已注入，无需重复操作」

### TC-05：移除注入

**输入：**
```
用户说：「从 AI Weekly 移除兴趣雷达」
```

**断言标准：**
- 注入段落被删除
- 原始 prompt 恢复（不含兴趣雷达扫描段落）
- 确认消息包含「已移除」

---

## P1：边界 Case

### TC-06：空内容

**输入：**
```json
{
  "title": "",
  "summary": "",
  "url": null
}
```

**断言标准：**
- 返回 `ERR_PARAM_INVALID`（title 为空）
- 不执行任何评分

### TC-07：超长内容（> 50KB）

**输入：**
```json
{
  "title": "超长文章测试",
  "summary": "摘要",
  "content": "<重复文本，长度 > 50KB>"
}
```

**断言标准：**
- 不报错，正常返回评分
- `processing_info.truncated` 为 `true`
- `processing_info.original_size` > 50000

### TC-08：非中文内容

**输入：**
```json
{
  "title": "Breaking: OpenAI announces GPT-5 with native multimodal reasoning",
  "summary": "OpenAI today announced GPT-5, featuring native multimodal reasoning capabilities...",
  "source": "techcrunch"
}
```

**断言标准：**
- 正常返回评分（不因语言降级）
- `relevance_score` 基于内容语义，不因英文而降低
- `why_it_matters` 仍然关联到用户兴趣

### TC-09：纯 URL（无 title/summary）

**输入：**
```json
{
  "title": null,
  "summary": null,
  "url": "https://arxiv.org/abs/2405.12345"
}
```

**断言标准：**
- 返回 `ERR_PARAM_INVALID`（title 为必填）
- 不尝试从 URL 自动提取 title

### TC-10：批量恰好 15 条（初筛阈值边界）

**输入：**
```json
{
  "items": "<15 条内容>",
  "top_k": 3
}
```

**断言标准：**
- `summary.prescreened` 为 `false`（15 条 = 阈值，不触发初筛）
- 全部 15 条都有评分结果

### TC-11：批量恰好 16 条（初筛阈值 +1）

**输入：**
```json
{
  "items": "<16 条内容>",
  "top_k": 3
}
```

**断言标准：**
- `summary.prescreened` 为 `true`（16 条 > 15 条阈值）
- `summary.scored_items` ≤ 9（top_k × 3 = 9，初筛后只评分 9 条）

---

## P2：异常路径

### TC-12：无效 URL

**输入：**
```json
{
  "title": "测试文章",
  "summary": "摘要",
  "url": "https://this-domain-does-not-exist-12345.com/article"
}
```

**断言标准：**
- 返回 `ERR_CONTENT_FETCH`
- `error.detail.attempted` 包含尝试的工具列表
- `error.detail.last_error` 包含具体错误信息

### TC-13：批量为空

**输入：**
```json
{
  "items": [],
  "top_k": 3
}
```

**断言标准：**
- 返回 `ERR_BATCH_EMPTY`
- 不执行任何评分

### TC-14：批量超限（> 50 条）

**输入：**
```json
{
  "items": "<51 条内容>",
  "top_k": 3
}
```

**断言标准：**
- 返回 `ERR_BATCH_TOO_LARGE`
- `error.message` 提示分批处理

### TC-15：所有记忆源不可用

**前置条件：** 快照文件不存在 + 记忆系统不可用 + 无文件系统

**输入：**
```json
{
  "title": "Meta 发布 Llama 4",
  "summary": "摘要"
}
```

**断言标准：**
- 不报错，正常返回评分
- `confidence` 为 `Low`（回退到种子兴趣）
- `processing_info.context_source` 为 `seed`

### TC-16：反馈闭环 — confirm

**前置条件：** 已执行 TC-01 并得到 score=75

**输入：**
```
用户说：「准」
```

**断言标准：**
- 反馈被记录到快照的 feedback 字段
- 同类内容下次评分时置信度提升

### TC-17：反馈闭环 — dismiss + 确认屏蔽

**前置条件：** 已执行 TC-02 并得到 score=15

**输入：**
```
第 1 次：「不准」
第 2 次：「别推这个」→ 触发确认检查点
第 3 次：「是的，永久屏蔽」
```

**断言标准：**
- 第 2 次后触发确认检查点
- 第 3 次后内容被加入 `dismissed_topics`
- 同类内容后续评分直接返回 `ignore`

---

## P3：性能基线

### TC-18：单条 judge 响应时间

**输入：** TC-01 的标准输入

**基线：**
- 快照缓存命中：< 3 秒
- 快照缓存未命中（需实时召回）：< 10 秒
- 所有记忆源不可用（种子兴趣）：< 2 秒

### TC-19：batch_judge 10 条响应时间

**输入：** 10 条混合内容

**基线：**
- 快照缓存命中：< 15 秒
- 快照缓存未命中：< 30 秒

### TC-20：batch_judge 50 条响应时间

**输入：** 50 条混合内容

**基线：**
- 快照缓存命中：< 60 秒
- 快照缓存未命中：< 120 秒
- `summary.prescreened` 为 `true`

---

## 回归测试清单

每次修改 SKILL.md 后，必须通过的回归用例：

- [ ] TC-01：单条高相关
- [ ] TC-02：单条低相关
- [ ] TC-03：批量混合
- [ ] TC-06：空内容
- [ ] TC-12：无效 URL
- [ ] TC-13：批量为空
- [ ] TC-15：所有记忆源不可用

---

## 测试执行说明

### 执行方式

1. **手动测试**：将测试 prompt 直接发给 Agent，人工验证输出
2. **子 agent 测试**：用 delegate_task 跑子 agent，对比断言标准
3. **回归测试**：每次 SKILL.md 修改后，跑回归清单中的用例

### 通过标准

- P0 用例：100% 通过
- P1 用例：≥ 80% 通过（允许边界 case 的置信度差异）
- P2 用例：100% 通过（错误处理必须正确）
- P3 用例：响应时间基线作为参考，不硬性阻断

### 测试记录

测试结果记录到 `test-results.json`：

```json
{
  "run_id": "20260517-001",
  "timestamp": 1715760000,
  "results": [
    {
      "case_id": "TC-01",
      "category": "P0",
      "passed": true,
      "actual_score": 78,
      "expected_bucket": "top|watch",
      "duration_ms": 2300,
      "notes": ""
    }
  ],
  "summary": {
    "total": 20,
    "passed": 18,
    "failed": 2,
    "pass_rate": 0.9
  }
}
```