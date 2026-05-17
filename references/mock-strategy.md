# Mock 策略 — 隔离外部依赖

## 需要隔离的外部依赖

| 依赖 | 隔离方式 | 目的 |
|------|---------|------|
| 文件系统（快照读写） | 内存文件系统 / 临时文件 | 测试不污染真实快照 |
| 记忆系统（hindsight/neuDrive） | 固定返回预设上下文 | 测试不依赖真实记忆 |
| 网络请求（URL 内容获取） | 预设 HTML 响应 | 测试不依赖真实网络 |
| Cron job 操作 | 模拟 cronjob 工具 | 测试不修改真实 cron |

---

## Mock 方案

### 1. 文件系统隔离

**方法：** 使用临时目录 + 测试后清理

```bash
# 创建临时快照目录
TEST_SNAPSHOT_DIR=$(mktemp -d)
export SNAPSHOT_PATH="$TEST_SNAPSHOT_DIR/interest-snapshot.json"

# 写入预设快照（模拟已有上下文）
cat > "$SNAPSHOT_PATH" << 'EOF'
{
  "schema_version": "v1",
  "interests": [
    {"label": "AI agents", "keywords": ["Claude Code", "MCP"], "source": "seed", "confidence": "Low"}
  ],
  "active_projects": [],
  "keywords": [{"word": "MCP", "weight": 3}],
  "dismissed_topics": [],
  "feedback": [],
  "updated_at": 1715760000,
  "source": "seed"
}
EOF

# 测试执行后清理
rm -rf "$TEST_SNAPSHOT_DIR"
```

**预设快照场景：**

| 场景 | 快照内容 | 用途 |
|------|---------|------|
| 空快照 | 只有 schema_version + seed 兴趣 | 测试首次使用 |
| 完整快照 | 包含 interests/keywords/feedback | 测试正常流程 |
| 过期快照 | updated_at 超过 TTL | 测试实时召回降级 |
| 版本不匹配 | schema_version = "v0" | 测试版本迁移 |

### 2. 记忆系统隔离

**方法：** 子 agent 测试时，在 prompt 中注入预设上下文

```
## 测试上下文（模拟记忆系统返回）

用户的兴趣：
- AI agents（关键词：Claude Code, MCP, Codex）
- HomeLab（关键词：Ollama, llama.cpp, Docker）

用户的项目：
- 兴趣雷达（active）
- html-anything（active）

用户的反馈历史：
- dismiss: "奶茶AI" 相关（count=2）
```

**预设记忆场景：**

| 场景 | 注入内容 | 用途 |
|------|---------|------|
| 完整记忆 | 完整兴趣 + 项目 + 反馈 | 测试正常评分 |
| 部分记忆 | 只有兴趣，无项目 | 测试项目影响维度 |
| 无记忆 | 空 | 测试种子兴趣回退 |
| 冲突记忆 | 兴趣与反馈矛盾 | 测试反馈优先级 |

### 3. 网络请求隔离

**方法：** 使用本地 HTTP 服务返回预设内容

```bash
# 启动简易 HTTP 服务返回预设 HTML
python3 -c "
from http.server import HTTPServer, BaseHTTPRequestHandler
class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header('Content-Type', 'text/html')
        self.end_headers()
        self.wfile.write(b'<html><body><h1>Test Article</h1><p>Meta released Llama 4 Scout with 17B parameters.</p></body></html>')
HTTPServer(('localhost', 9999), Handler).serve_forever()
" &
TEST_HTTP_PID=$!

# 使用 http://localhost:9999 作为测试 URL
# 测试结束后 kill $TEST_HTTP_PID
```

**预设 URL 场景：**

| 场景 | URL | 返回内容 | 用途 |
|------|-----|---------|------|
| 正常文章 | http://localhost:9999/article | 完整 HTML | 测试正常获取 |
| 超时 URL | http://localhost:9999/timeout | 无响应（超时） | 测试超时处理 |
| 404 URL | http://localhost:9999/404 | 404 状态码 | 测试错误处理 |
| 大内容 URL | http://localhost:9999/large | > 50KB HTML | 测试截断 |

### 4. Cron job 操作隔离

**方法：** 在测试 prompt 中声明「模拟模式」

```
## 测试模式声明

当前为测试模式，所有 cron job 操作只输出计划，不实际执行。
- cronjob(action='list') → 返回预设 job 列表
- cronjob(action='update') → 输出「[TEST] 将更新 job: <id>」
```

**预设 Cron job 场景：**

| 场景 | 预设 jobs | 用途 |
|------|----------|------|
| 目标存在 | AI Weekly (id: abc123) | 测试正常注入 |
| 目标不存在 | 空列表 | 测试找不到 job |
| 已注入 | AI Weekly 含兴趣雷达段落 | 测试重复注入检测 |
| 多个匹配 | AI Weekly + AI News Weekly | 测试名称匹配精度 |

---

## 测试执行流程

### 子 agent 测试模板

```
## 测试任务

你是兴趣雷达的测试 Agent。执行以下测试用例并输出结果。

### 测试上下文
- 快照路径：/tmp/test-snapshot.json（预设内容见下）
- 记忆系统：[已注入预设上下文]
- 网络：[已启动本地 HTTP 服务]
- Cron job：模拟模式

### 预设快照内容
{schema_version: "v1", interests: [...], ...}

### 测试用例
TC-01: 单条 judge — 高相关内容
输入: {title: "...", summary: "..."}

### 输出格式
{
  "case_id": "TC-01",
  "passed": true/false,
  "actual": {...},
  "expected": {...},
  "duration_ms": 1234,
  "notes": ""
}
```

### 回归测试执行顺序

1. 准备环境（临时目录 + 预设快照 + 本地 HTTP 服务）
2. 按 P0 → P1 → P2 → P3 顺序执行
3. 收集结果到 test-results.json
4. 清理环境（删除临时文件 + 停止 HTTP 服务）
5. 输出测试报告