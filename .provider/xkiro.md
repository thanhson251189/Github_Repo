# Báo cáo chi tiết nhà cung cấp: xKiro (xkiro.com)

- **Ngày tạo báo cáo:** 13/08/2026
- **Trạng thái:** Active — cấu hình đầy đủ trong reasonix `config.toml` (provider `xkiro`)
- **Tài khoản đăng nhập:** Sơn Vũ — danhba251189@gmail.com (gói $4.99)

---

## 1. Tổng quan nhà cung cấp

| Tiêu chí | Giá trị |
| --- | --- |
| Tên | xKiro |
| Website | https://xkiro.com |
| API base | https://api.xkiro.com/v1 |
| Dashboard | https://xkiro.com/dashboard |
| Loại dịch vụ | AI model gateway/aggregator (77 models, 11 providers, 37 free) |
| Mô hình giá | $4.99/tháng + trả theo usage; model cao cấp cần "paid account" (403 nếu chưa nạp tiền) |
| Giao thức | OpenAI-compatible (chat/completions) |
| Trạng thái trong reasonix | Provider `xkiro` — kind=openai, 77 models, default `qwen/qwen3.8-max` |

**Danh sách 11 providers (brand) trong catalog:** OpenAI, Anthropic, Google, xAI (Grok), Moonshot AI (Kimi), Mistral AI, Z.ai (GLM), MiniMax, DeepSeek, Qwen, NVIDIA.

---

## 2. Cách lấy thông tin từ trang web (quy trình đã xác minh)

### 2.1. Công cụ cần thiết

- **Chrome DevTools MCP** (reasonix MCP server `chrome-devtools-mcp`) — điều khiển trình duyệt
- **Tài khoản xkiro đã đăng nhập** (dashboard yêu cầu login)

### 2.2. Các bước chi tiết

#### Bước 1 — Mở dashboard (yêu cầu đăng nhập)

```text
URL: https://xkiro.com/dashboard/models
```

- Không có session → redirect về `https://xkiro.com/login?next=%2Fdashboard%2Fmodels...`
- **User phải tự đăng nhập** trong cửa sổ trình duyệt Chrome DevTools (agent không có credentials)
- Sau khi đăng nhập: trang `Models | Dashboard | xKiro` hiển thị 77 models

#### Bước 2 — Tìm API mà dashboard dùng

Dùng `list_network_requests` trong Chrome DevTools MCP để xem các request:

```text
GET https://xkiro.com/api/v1/catalog        → [200]  ← ĐÂY LÀ NGUỒN CHÍNH
GET https://xkiro.com/api/v1/wallet         → [200]  (số dư)
GET https://xkiro.com/api/v1/me/subscription → [200] (gói đang dùng)
GET https://xkiro.com/api/v1/notifications/unread-count
```

#### Bước 3 — Lấy toàn bộ catalog (77 models)

Vì session là httpOnly cookie (không đọc được qua `document.cookie`), phải fetch **trong trang** (cùng origin → cookie tự gửi):

```javascript
// evaluate_script trong Chrome DevTools MCP
async () => {
  const r = await fetch('/api/v1/catalog');
  const d = await r.json();
  return JSON.stringify(d);   // toàn bộ 77 models
}
```

Response format (mỗi model):

```json
{
  "id": "openai/gpt-5.6-sol",
  "name": "GPT-5.6 Sol",
  "brand": "openai",
  "contextLength": 1000000,
  "maxOutputTokens": 65536,
  "pricing": { "input": 5, "output": 30, "cacheRead": 0.5, "cacheWrite": null, "currency": "USD", "unit": "per_1m_tokens", "discountPercent": null, "originalInput": null },
  "isFree": false,
  "requiresPaidAccount": false,
  "capabilities": { "vision": true, "tools": true, "functionCalling": true, "reasoning": true },
  "reasoningControl": { "levels": ["low","medium","high","xhigh","max"], "default": "medium" },
  "modalities": { "input": ["text","image"], "output": ["text"] },
  "supportedParameters": ["max_tokens","temperature","top_p","stop","frequency_penalty","presence_penalty","seed","stream","tools","tool_choice","response_format","structured_outputs","reasoning","include_reasoning"]
}
```

> **Mẹo:** để gọn, map về các field cần thiết trước khi trả về (như đã làm: `{id, ctx, maxOut, in, out, cR, cW, disc, free, paid, vis, reas, rl, modIn}`).

#### Bước 4 — (Tùy chọn) Xem chi tiết từng model trên dashboard

```text
https://xkiro.com/dashboard/models?model=<url-encoded-id>
```

Ví dụ: `https://xkiro.com/dashboard/models?model=openai%2Fgpt-5.6-sol`

Trang chi tiết hiển thị: mô tả, CONTEXT WINDOW, MAX OUTPUT, INPUT (text/image), PRICING (input/output/cache read/write, discount), CAPABILITIES (Vision, Video, Function calling, JSON mode, Streaming, Long context, Code, Reasoning), SUPPORTED PARAMETERS, code mẫu (TypeScript/Python/cURL). **Cách này chậm (77 lần navigate) — ưu tiên API catalog.**

#### Bước 5 — API công khai không cần dashboard

| Endpoint | Kết quả |
| --- | --- |
| `GET /v1/models` (Bearer key) | Danh sách model **metadata cơ bản** (id, display_name, owned_by) — 9.7KB, không có pricing/context |
| `GET /v1/models/{id}` | ❌ 404 — không tồn tại |
| `GET /api/models` | ❌ 404 |
| `GET /api/v1/models` (không auth) | ❌ 401 "You are not signed in" |

→ **Nguồn dữ liệu đầy đủ DUY NHẤT là `/api/v1/catalog` (cần session đăng nhập).**

### 2.3. Kiểm tra model hoạt động (probe)

```bash
# Lấy key từ reasonix .env (KHÔNG in ra)
KEY=$(grep '^XKIRO_API_KEY=' "$APPDATA/reasonix/.env" | head -1 | cut -d= -f2- | tr -d '"' | tr -d "'" | tr -d '\r')

curl -s --max-time 60 "https://api.xkiro.com/v1/chat/completions" \
  -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"model":"<model-id>","messages":[{"role":"user","content":"Reply with exactly: OK"}],"max_tokens":20}'
```

- **HTTP 200** → model hoạt động
- **HTTP 403** `"This model requires a paid account. Top up your wallet or subscribe to a plan to unlock it."` → cần nạp tiền/upgrade

---

## 3. Cấu hình reasonix hiện tại (config.toml)

File: `C:\Users\DELL\AppData\Roaming\reasonix\config.toml` · Backup: `config.toml.bak-full-20260813`

```toml
[[providers]]
name        = "xkiro"
kind        = "openai"
base_url    = "https://api.xkiro.com/v1"
chat_url    = "https://api.xkiro.com/v1/chat/completions"   # legacy OpenAI chat endpoint override
request_url = "https://api.xkiro.com/v1/chat/completions"   # exact provider request URL
models      = [ ...77 models... ]
default     = "qwen/qwen3.8-max"   # verified working (200)
api_key_env = "XKIRO_API_KEY"
thinking    = "enabled"
supported_efforts = ["disabled", "low", "medium", "high", "max"]
default_effort    = "high"
vision_models = [ ...49 vision models... ]   # từ catalog 13/08/2026
model_overrides = { ...77 models chi tiết... }   # context_window, max_output_tokens, price
```

### Các field đã cấu hình cho từng model (model_overrides)

| Field | Giá trị |
| --- | --- |
| `context_window` | Theo catalog: 128K → 1M (khác nhau từng model) |
| `max_output_tokens` | Theo catalog: 8K (ministral-3b/8b/14b) → 16K (grok-build, codestral, mistral-large) → 65K (đa số) |
| `price` | Chỉ model trả phí (40 models): `{cache_hit, input, output, currency="$"}`; free models (37) không có price |
| `vision_models` | 49 models có `capabilities.vision = true` |

---

## 4. Danh sách 77 models (catalog 13/08/2026)

Giá: USD / 1M tokens. `disc` = discountPercent hiện tại. Free = isFree (giá 0).

### OpenAI (6)

| Model | Context | Max out | Input | Output | CacheR | Disc | Vision | Reasoning |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| openai/gpt-5.6-sol | 1M | 65K | $5 | $30 | $0.5 | – | ✅ | low→max |
| openai/gpt-5.6-terra | 1M | 65K | $1 | $6 | $0.125 | 50% | ✅ | low→max |
| openai/gpt-5.6-luna | 1M | 65K | $0.1 | $0.6 | $0.05 | 50% | ✅ | low→max |
| openai/gpt-5.5 | 1M | 65K | $5 | $30 | $0.5 | – | ✅ | low→xhigh |
| openai/gpt-5.4 | 1M | 65K | $2.5 | $15 | $0.25 | – | ✅ | low→xhigh |
| openai/gpt-5.4-mini | 400K | 65K | $0.75 | $4.5 | $0.075 | – | ✅ | low→xhigh |

### Anthropic (8)

| Model | Context | Max out | Input | Output | CacheR | CacheW | Vision | Reasoning |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| anthropic/claude-fable-5 | 1M | 65K | $10 | $50 | $1 | $20 | ✅ | low→max |
| anthropic/claude-opus-5 | 1M | 65K | $5 | $25 | $0.5 | $10 | ✅ | low→max |
| anthropic/claude-opus-4.8 | 1M | 65K | $5 | $25 | $0.5 | $10 | ✅ | low→max |
| anthropic/claude-opus-4.7 | 1M | 65K | $5 | $25 | $0.5 | $10 | ✅ | low→max |
| anthropic/claude-opus-4.6 | 1M | 65K | $5 | $25 | $0.5 | $10 | ✅ | low→max |
| anthropic/claude-sonnet-5 | 1M | 65K | $2 | $10 | $0.2 | $4 | ✅ | low→max |
| anthropic/claude-sonnet-4.6 | 1M | 65K | $3 | $15 | $0.3 | $6 | ✅ | low→max |
| anthropic/claude-haiku-4.5 | 200K | 65K | $1 | $5 | $0.1 | $2 | ✅ | low→high |

> ⚠️ Claude models tối ưu với Claude Code clients; tool khác tự động serve model tương đương cùng giá.

### Google (6)

| Model | Context | Max out | Input | Output | CacheR | CacheW | Vision | Reasoning |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| google/gemini-3.6-flash | 1M | 65K | $1.5 | $7.5 | $0.15 | $0.083 | ✅ | minimal→high |
| google/gemini-3.5-flash | 1M | 65K | $1.5 | $9 | $0.15 | $0.083 | ✅ | – |
| google/gemini-3.1-pro | 1M | 65K | $2 | $12 | $0.2 | – | ✅ | – |
| google/gemini-3-flash | 1M | 65K | $0.5 | $3 | $0.05 | – | ✅ | – |
| google/gemini-2.5-flash | 1M | 65K | $0.3 | $2.5 | $0.03 | $0.083 | ✅ | – |
| google/gemini-2.5-pro | 1M | 65K | $1.25 | $10 | $0.125 | $0.375 | ✅ | – |

### xAI / Grok (2)

| Model | Context | Max out | Input | Output | CacheR | Disc | Vision | Reasoning |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| x-ai/grok-4.5 | 500K | 65K | $0.4 | $1.2 | $0.06 | 80% | ✅ | low→high |
| x-ai/grok-build-0.1 | 256K | 16K | $1 | $2 | $0.2 | – | ✅ | ❌ |

### Moonshot AI / Kimi (4)

| Model | Context | Max out | Input | Output | CacheR | Disc | Vision | Reasoning |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| moonshotai/kimi-k3 | 1M | 65K | $3 | $15 | $0.3 | – | ✅ | low/max |
| moonshotai/kimi-k2.7-code | 256K | 65K | $0.7 | $3.5 | $0.15 | – | ✅ | – |
| moonshotai/kimi-k2.6 | 256K | 65K | $0.19 | $0.8 | $0.032 | 80% | ✅ | – |
| moonshotai/kimi-k2.5 | 256K | 65K | $0.114 | $0.57 | $0.019 | 80% | ✅ | – |

### Mistral AI (8) — đều FREE

| Model | Context | Max out | Vision | Reasoning |
| --- | --- | --- | --- | --- |
| mistralai/mistral-large-2512 | 256K | 16K | ✅ | ❌ |
| mistralai/mistral-medium-3.5 | 256K | 65K | ✅ | none/high |
| mistralai/mistral-small-2603 | 256K | 65K | ✅ | none/high |
| mistralai/codestral-2508 | 256K | 16K | ❌ | ❌ |
| mistralai/devstral-medium | 256K | 16K | ❌ | ❌ |
| mistralai/ministral-14b | 256K | 8K | ✅ | ❌ |
| mistralai/ministral-8b | 256K | 8K | ✅ | ❌ |
| mistralai/ministral-3b | 128K | 8K | ✅ | ❌ |

### Z.ai / GLM (8)

| Model | Context | Max out | Input | Output | CacheR | Vision | Reasoning |
| --- | --- | --- | --- | --- | --- | --- | --- |
| z-ai/glm-5.2 | 1M | 65K | $1.4 | $4.4 | $0.26 | ❌ | none→max |
| z-ai/glm-5.1 | 200K | 65K | $1.4 | $4.4 | $0.26 | ❌ | off/on |
| z-ai/glm-5-turbo | 200K | 65K | $1.2 | $4 | $0.24 | ❌ | off/on |
| z-ai/glm-5 | 200K | 65K | $1 | $3.2 | $0.2 | ❌ | off/on |
| z-ai/glm-4.7 | 200K | 65K | $0.6 | $2.2 | $0.11 | ❌ | off/on |
| z-ai/glm-4.6 | 200K | 65K | $0.6 | $2.2 | $0.11 | ❌ | off/on |
| z-ai/glm-4.5 | 128K | 65K | $0.6 | $2.2 | $0.11 | ❌ | off/on |
| z-ai/glm-4.5-air | 128K | 65K | $0.2 | $1.1 | $0.03 | ❌ | off/on |

### MiniMax (8)

| Model | Context | Max out | Giá | Vision | Reasoning |
| --- | --- | --- | --- | --- | --- |
| minimax/minimax-m3 | 1M | 65K | $0.3/$1.2/$0.06 | ✅ (+video) | adaptive/disabled |
| minimax/minimax-m2.7 | 200K | 65K | Free | ❌ | – |
| minimax/minimax-m2.7-highspeed | 200K | 65K | Free | ❌ | – |
| minimax/minimax-m2.5 | 200K | 65K | Free | ❌ | – |
| minimax/minimax-m2.5-highspeed | 200K | 65K | Free | ❌ | – |
| minimax/minimax-m2.1 | 200K | 65K | Free | ❌ | – |
| minimax/minimax-m2.1-highspeed | 200K | 65K | Free | ❌ | – |
| minimax/minimax-m2 | 200K | 65K | Free | ❌ | – |

### DeepSeek (5) — đều FREE

| Model | Context | Max out | Vision | Ghi chú |
| --- | --- | --- | --- | --- |
| deepseek/deepseek-v4-flash-0731 | 1M | 65K | ❌ | requiresPaidAccount=true |
| deepseek/deepseek-v4-pro | 1M | 65K | ❌ | |
| deepseek/deepseek-v4-flash | 1M | 65K | ❌ | |
| deepseek/deepseek-v3.2 | 128K | 65K | ❌ | |
| deepseek/deepseek-chat-v3.1 | 160K | 65K | ❌ | |

### Qwen (17) — đều FREE

| Model | Context | Max out | Vision | Ghi chú |
| --- | --- | --- | --- | --- |
| qwen/qwen3.8-max | 1M | 65K | ✅ (+video) | **default hiện tại** |
| qwen/qwen3.7-max | 1M | 65K | ❌ | |
| qwen/qwen3.7-plus | 1M | 65K | ✅ (+video) | |
| qwen/qwen3.6-max-preview | 256K | 65K | ❌ | |
| qwen/qwen3.6-plus | 1M | 65K | ✅ (+video) | |
| qwen/qwen3.6-27b | 256K | 65K | ✅ (+video) | |
| qwen/qwen3.6-35b-a3b | 256K | 65K | ✅ (+video) | |
| qwen/qwen3.5-plus | 1M | 65K | ✅ (+video) | |
| qwen/qwen3.5-397b-a17b | 256K | 65K | ✅ (+video) | |
| qwen/qwen3.5-omni-plus | 256K | 65K | ✅ (+video) | |
| qwen/qwen3.5-flash | 1M | 65K | ✅ (+video) | |
| qwen/qwen3.5-omni-flash | 256K | 65K | ✅ (+video) | |
| qwen/qwen3-coder-plus | 1M | 65K | ✅ (+video) | |
| qwen/qwen3-max | 256K | 65K | ✅ (+video) | |
| qwen/qwen3-vl-plus | 256K | 65K | ✅ (+video) | |
| qwen/qwen3-omni-flash | 256K | 65K | ✅ (+video) | |
| qwen/qwen-plus-2025-07-28 | 128K | 65K | ✅ (+video) | |

### NVIDIA (5)

| Model | Context | Max out | Input | Output | CacheR | Vision | Reasoning |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nvidia/nemotron-3-ultra | 1M | 65K | $0.5 | $2.2 | $0.165 | ❌ | off/on |
| nvidia/nemotron-3-super | 1M | 65K | $0.08 | $0.45 | $0.0264 | ❌ | off/on |
| nvidia/nemotron-3-nano | 1M | 65K | $0.05 | $0.2 | $0.0165 | ❌ | off/on |
| nvidia/nemotron-3-nano-omni | 256K | 65K | $0.05 | $0.2 | $0.03 | ✅ (+video) | off/on |
| nvidia/llama-3.3-nemotron-super-49b | 128K | 65K | $0.1 | $0.32 | – | ❌ | off/on |

---

## 5. Cài đặt trên máy mới (copy-paste)

> Mục này dành cho máy khác: chỉ cần 2 thao tác — dán block config + tạo API key.

### 5.1. Bước 1 — Dán block config vào config.toml

Mở `%APPDATA%\reasonix\config.toml` (Windows) hoặc `~/.config/reasonix/config.toml` (Linux/macOS), **backup trước** (copy file → `config.toml.bak`), rồi dán nguyên block sau vào cuối file (trước mục `[tools]` nếu có):

```toml
[[providers]]
name        = "xkiro"
kind        = "openai"
base_url    = "https://api.xkiro.com/v1"
chat_url    = "https://api.xkiro.com/v1/chat/completions"   # legacy OpenAI chat endpoint override
request_url = "https://api.xkiro.com/v1/chat/completions"   # exact provider request URL; no path completion
models      = ["anthropic/claude-fable-5", "anthropic/claude-haiku-4.5", "anthropic/claude-opus-4.6", "anthropic/claude-opus-4.7", "anthropic/claude-opus-4.8", "anthropic/claude-opus-5", "anthropic/claude-sonnet-4.6", "anthropic/claude-sonnet-5", "deepseek/deepseek-chat-v3.1", "deepseek/deepseek-v3.2", "deepseek/deepseek-v4-flash", "deepseek/deepseek-v4-flash-0731", "deepseek/deepseek-v4-pro", "google/gemini-2.5-flash", "google/gemini-2.5-pro", "google/gemini-3-flash", "google/gemini-3.1-pro", "google/gemini-3.5-flash", "google/gemini-3.6-flash", "minimax/minimax-m2", "minimax/minimax-m2.1", "minimax/minimax-m2.1-highspeed", "minimax/minimax-m2.5", "minimax/minimax-m2.5-highspeed", "minimax/minimax-m2.7", "minimax/minimax-m2.7-highspeed", "minimax/minimax-m3", "mistralai/codestral-2508", "mistralai/devstral-medium", "mistralai/ministral-14b", "mistralai/ministral-3b", "mistralai/ministral-8b", "mistralai/mistral-large-2512", "mistralai/mistral-medium-3.5", "mistralai/mistral-small-2603", "moonshotai/kimi-k2.5", "moonshotai/kimi-k2.6", "moonshotai/kimi-k2.7-code", "moonshotai/kimi-k3", "nvidia/llama-3.3-nemotron-super-49b", "nvidia/nemotron-3-nano", "nvidia/nemotron-3-nano-omni", "nvidia/nemotron-3-super", "nvidia/nemotron-3-ultra", "openai/gpt-5.4", "openai/gpt-5.4-mini", "openai/gpt-5.5", "openai/gpt-5.6-luna", "openai/gpt-5.6-sol", "openai/gpt-5.6-terra", "qwen/qwen-plus-2025-07-28", "qwen/qwen3-coder-plus", "qwen/qwen3-max", "qwen/qwen3-omni-flash", "qwen/qwen3-vl-plus", "qwen/qwen3.5-397b-a17b", "qwen/qwen3.5-flash", "qwen/qwen3.5-omni-flash", "qwen/qwen3.5-omni-plus", "qwen/qwen3.5-plus", "qwen/qwen3.6-27b", "qwen/qwen3.6-35b-a3b", "qwen/qwen3.6-max-preview", "qwen/qwen3.6-plus", "qwen/qwen3.7-max", "qwen/qwen3.7-plus", "qwen/qwen3.8-max", "x-ai/grok-4.5", "x-ai/grok-build-0.1", "z-ai/glm-4.5", "z-ai/glm-4.5-air", "z-ai/glm-4.6", "z-ai/glm-4.7", "z-ai/glm-5", "z-ai/glm-5-turbo", "z-ai/glm-5.1", "z-ai/glm-5.2"]
default     = "qwen/qwen3.8-max"   # verified working (200); trước đây claude-fable-5 bị 403 (cần tài khoản trả phí)
api_key_env = "XKIRO_API_KEY"
# max_output_tokens = 0       # recommended: automatic (DeepSeek default high → ~64K; not unlimited)
# max_output_tokens = 32768   # ordinary coding / cost control
# max_output_tokens = 65536   # heavy reasoning / long tool loops
# max_output_tokens = 131072  # only after repeated finish_reason=length
thinking    = "enabled"
supported_efforts = ["disabled", "low", "medium", "high", "max"]   # verified: API xkiro chấp nhận low/medium/high/max (probe 200)
default_effort    = "high"   # mức suy luận mặc định khi /effort auto hoặc unset
vision_models = ["openai/gpt-5.6-sol", "openai/gpt-5.6-terra", "openai/gpt-5.6-luna", "openai/gpt-5.5", "openai/gpt-5.4", "openai/gpt-5.4-mini", "anthropic/claude-fable-5", "anthropic/claude-opus-5", "anthropic/claude-opus-4.8", "anthropic/claude-opus-4.7", "anthropic/claude-opus-4.6", "anthropic/claude-sonnet-5", "anthropic/claude-sonnet-4.6", "anthropic/claude-haiku-4.5", "google/gemini-3.6-flash", "google/gemini-3.5-flash", "google/gemini-3.1-pro", "google/gemini-3-flash", "google/gemini-2.5-flash", "google/gemini-2.5-pro", "x-ai/grok-4.5", "x-ai/grok-build-0.1", "moonshotai/kimi-k3", "moonshotai/kimi-k2.7-code", "moonshotai/kimi-k2.6", "moonshotai/kimi-k2.5", "mistralai/mistral-large-2512", "mistralai/mistral-medium-3.5", "mistralai/mistral-small-2603", "mistralai/ministral-14b", "mistralai/ministral-8b", "mistralai/ministral-3b", "minimax/minimax-m3", "qwen/qwen3.8-max", "qwen/qwen3.7-plus", "qwen/qwen3.6-plus", "qwen/qwen3.6-27b", "qwen/qwen3.6-35b-a3b", "qwen/qwen3.5-plus", "qwen/qwen3.5-397b-a17b", "qwen/qwen3.5-omni-plus", "qwen/qwen3.5-flash", "qwen/qwen3.5-omni-flash", "qwen/qwen3-coder-plus", "qwen/qwen3-max", "qwen/qwen3-vl-plus", "qwen/qwen3-omni-flash", "qwen/qwen-plus-2025-07-28", "nvidia/nemotron-3-nano-omni"]   # 49 vision models theo catalog xkiro (13/08/2026)
# Thông tin chi tiết từ dashboard xkiro (13/08/2026) — toàn bộ 77 models từ /api/v1/catalog
# ⚠️ Probe 13/08/2026: một số model trả 403 "requires a paid account" — cần nạp tiền/subscribe mới dùng được
model_overrides = {
    "openai/gpt-5.6-sol" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.5, input = 5, output = 30, currency = "$" } },
    "openai/gpt-5.6-terra" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.125, input = 1, output = 6, currency = "$" } },
    "openai/gpt-5.6-luna" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.05, input = 0.1, output = 0.6, currency = "$" } },
    "openai/gpt-5.5" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.5, input = 5, output = 30, currency = "$" } },
    "openai/gpt-5.4" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.25, input = 2.5, output = 15, currency = "$" } },
    "openai/gpt-5.4-mini" = { context_window = 400000, max_output_tokens = 65536, price = { cache_hit = 0.075, input = 0.75, output = 4.5, currency = "$" } },
    "anthropic/claude-fable-5" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 1, input = 10, output = 50, currency = "$" } },
    "anthropic/claude-opus-5" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.5, input = 5, output = 25, currency = "$" } },
    "anthropic/claude-opus-4.8" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.5, input = 5, output = 25, currency = "$" } },
    "anthropic/claude-opus-4.7" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.5, input = 5, output = 25, currency = "$" } },
    "anthropic/claude-opus-4.6" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.5, input = 5, output = 25, currency = "$" } },
    "anthropic/claude-sonnet-5" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.2, input = 2, output = 10, currency = "$" } },
    "anthropic/claude-sonnet-4.6" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.3, input = 3, output = 15, currency = "$" } },
    "anthropic/claude-haiku-4.5" = { context_window = 200000, max_output_tokens = 65536, price = { cache_hit = 0.1, input = 1, output = 5, currency = "$" } },
    "google/gemini-3.6-flash" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.15, input = 1.5, output = 7.5, currency = "$" } },
    "google/gemini-3.5-flash" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.15, input = 1.5, output = 9, currency = "$" } },
    "google/gemini-3.1-pro" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.2, input = 2, output = 12, currency = "$" } },
    "google/gemini-3-flash" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.05, input = 0.5, output = 3, currency = "$" } },
    "google/gemini-2.5-flash" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.03, input = 0.3, output = 2.5, currency = "$" } },
    "google/gemini-2.5-pro" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.125, input = 1.25, output = 10, currency = "$" } },
    "x-ai/grok-4.5" = { context_window = 500000, max_output_tokens = 65536, price = { cache_hit = 0.06, input = 0.4, output = 1.2, currency = "$" } },
    "x-ai/grok-build-0.1" = { context_window = 256000, max_output_tokens = 16384, price = { cache_hit = 0.2, input = 1, output = 2, currency = "$" } },
    "moonshotai/kimi-k3" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.3, input = 3, output = 15, currency = "$" } },
    "moonshotai/kimi-k2.7-code" = { context_window = 262144, max_output_tokens = 65536, price = { cache_hit = 0.15, input = 0.7, output = 3.5, currency = "$" } },
    "moonshotai/kimi-k2.6" = { context_window = 262144, max_output_tokens = 65536, price = { cache_hit = 0.032, input = 0.19, output = 0.8, currency = "$" } },
    "moonshotai/kimi-k2.5" = { context_window = 262144, max_output_tokens = 65536, price = { cache_hit = 0.019, input = 0.114, output = 0.57, currency = "$" } },
    "mistralai/mistral-large-2512" = { context_window = 256000, max_output_tokens = 16384 },
    "mistralai/mistral-medium-3.5" = { context_window = 256000, max_output_tokens = 65536 },
    "mistralai/mistral-small-2603" = { context_window = 256000, max_output_tokens = 65536 },
    "mistralai/codestral-2508" = { context_window = 256000, max_output_tokens = 16384 },
    "mistralai/devstral-medium" = { context_window = 256000, max_output_tokens = 16384 },
    "mistralai/ministral-14b" = { context_window = 256000, max_output_tokens = 8192 },
    "mistralai/ministral-8b" = { context_window = 256000, max_output_tokens = 8192 },
    "mistralai/ministral-3b" = { context_window = 128000, max_output_tokens = 8192 },
    "z-ai/glm-5.2" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.26, input = 1.4, output = 4.4, currency = "$" } },
    "z-ai/glm-5.1" = { context_window = 200000, max_output_tokens = 65536, price = { cache_hit = 0.26, input = 1.4, output = 4.4, currency = "$" } },
    "z-ai/glm-5-turbo" = { context_window = 200000, max_output_tokens = 65536, price = { cache_hit = 0.24, input = 1.2, output = 4, currency = "$" } },
    "z-ai/glm-5" = { context_window = 200000, max_output_tokens = 65536, price = { cache_hit = 0.2, input = 1, output = 3.2, currency = "$" } },
    "z-ai/glm-4.7" = { context_window = 200000, max_output_tokens = 65536, price = { cache_hit = 0.11, input = 0.6, output = 2.2, currency = "$" } },
    "z-ai/glm-4.6" = { context_window = 200000, max_output_tokens = 65536, price = { cache_hit = 0.11, input = 0.6, output = 2.2, currency = "$" } },
    "z-ai/glm-4.5" = { context_window = 131072, max_output_tokens = 65536, price = { cache_hit = 0.11, input = 0.6, output = 2.2, currency = "$" } },
    "z-ai/glm-4.5-air" = { context_window = 131072, max_output_tokens = 65536, price = { cache_hit = 0.03, input = 0.2, output = 1.1, currency = "$" } },
    "minimax/minimax-m3" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.06, input = 0.3, output = 1.2, currency = "$" } },
    "minimax/minimax-m2.7" = { context_window = 204800, max_output_tokens = 65536 },
    "minimax/minimax-m2.7-highspeed" = { context_window = 204800, max_output_tokens = 65536 },
    "minimax/minimax-m2.5" = { context_window = 204800, max_output_tokens = 65536 },
    "minimax/minimax-m2.5-highspeed" = { context_window = 204800, max_output_tokens = 65536 },
    "minimax/minimax-m2.1" = { context_window = 204800, max_output_tokens = 65536 },
    "minimax/minimax-m2.1-highspeed" = { context_window = 204800, max_output_tokens = 65536 },
    "minimax/minimax-m2" = { context_window = 204800, max_output_tokens = 65536 },
    "deepseek/deepseek-v4-flash-0731" = { context_window = 1048576, max_output_tokens = 65536 },
    "deepseek/deepseek-v4-pro" = { context_window = 1048576, max_output_tokens = 65536 },
    "deepseek/deepseek-v4-flash" = { context_window = 1048576, max_output_tokens = 65536 },
    "deepseek/deepseek-v3.2" = { context_window = 131072, max_output_tokens = 65536 },
    "deepseek/deepseek-chat-v3.1" = { context_window = 163840, max_output_tokens = 65536 },
    "qwen/qwen3.8-max" = { context_window = 1000000, max_output_tokens = 65536 },
    "qwen/qwen3.7-max" = { context_window = 1000000, max_output_tokens = 65536 },
    "qwen/qwen3.7-plus" = { context_window = 1000000, max_output_tokens = 65536 },
    "qwen/qwen3.6-max-preview" = { context_window = 262144, max_output_tokens = 65536 },
    "qwen/qwen3.6-plus" = { context_window = 1000000, max_output_tokens = 65536 },
    "qwen/qwen3.6-27b" = { context_window = 262144, max_output_tokens = 65536 },
    "qwen/qwen3.6-35b-a3b" = { context_window = 262144, max_output_tokens = 65536 },
    "qwen/qwen3.5-plus" = { context_window = 1000000, max_output_tokens = 65536 },
    "qwen/qwen3.5-397b-a17b" = { context_window = 262144, max_output_tokens = 65536 },
    "qwen/qwen3.5-omni-plus" = { context_window = 262144, max_output_tokens = 65536 },
    "qwen/qwen3.5-flash" = { context_window = 1000000, max_output_tokens = 65536 },
    "qwen/qwen3.5-omni-flash" = { context_window = 262144, max_output_tokens = 65536 },
    "qwen/qwen3-coder-plus" = { context_window = 1048576, max_output_tokens = 65536 },
    "qwen/qwen3-max" = { context_window = 262144, max_output_tokens = 65536 },
    "qwen/qwen3-vl-plus" = { context_window = 262144, max_output_tokens = 65536 },
    "qwen/qwen3-omni-flash" = { context_window = 262144, max_output_tokens = 65536 },
    "qwen/qwen-plus-2025-07-28" = { context_window = 131072, max_output_tokens = 65536 },
    "nvidia/nemotron-3-ultra" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.165, input = 0.5, output = 2.2, currency = "$" } },
    "nvidia/nemotron-3-super" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.0264, input = 0.08, output = 0.45, currency = "$" } },
    "nvidia/nemotron-3-nano" = { context_window = 1000000, max_output_tokens = 65536, price = { cache_hit = 0.0165, input = 0.05, output = 0.2, currency = "$" } },
    "nvidia/nemotron-3-nano-omni" = { context_window = 256000, max_output_tokens = 65536, price = { cache_hit = 0.03, input = 0.05, output = 0.2, currency = "$" } },
    "nvidia/llama-3.3-nemotron-super-49b" = { context_window = 131072, max_output_tokens = 65536, price = { cache_hit = 0, input = 0.1, output = 0.32, currency = "$" } }
}   # per-model context/output/pricing overrides từ catalog xkiro
```

### 5.2. Bước 2 — Tạo API key

1. Vào https://xkiro.com → đăng nhập (đăng ký nếu chưa có, gói $4.99/tháng).
2. Vào trang **API Keys**: https://xkiro.com/dashboard/api/keys
3. Bấm tạo key mới → copy key (dạng `xkiro_...`).
4. Mở file `%APPDATA%\reasonix\.env` (Windows) hoặc `~/.config/reasonix/.env` (Linux/macOS), thêm dòng:

```env
XKIRO_API_KEY=xkiro_...
```

5. Khởi động lại reasonix → gõ `/model` → chọn `xkiro/<model>` để dùng.

> ⚠️ Lưu ý: một số model (gpt-5.6-sol, claude-fable-5, gemini-3.6-flash...) yêu cầu tài khoản trả phí cao hơn — nếu gọi trả 403 "requires a paid account", cần nạp tiền/upgrade trong dashboard.

### 5.3. Xác minh cài đặt

```bash
reasonix doctor capabilities --json    # errors: 0 là OK
```

---

## 6. Ghi chú vận hành

1. **403 "requires a paid account"**: gpt-5.6-sol/terra, claude-fable-5, gemini-3.6-flash hiện trả 403 với tài khoản $4.99 — cần nạp tiền/upgrade. Config đã sẵn sàng, chỉ cần nạp tiền là dùng được.
2. **nemotron-3-nano-omni** từng bị loại khỏi vision_models vì gateway trả 400 DEGRADED (bản catalog mới có vis=true — đã thêm lại).
3. **Discount**: terra/luna (-50%), grok-4.5, kimi-k2.6/k2.5 (-80%) là khuyến mãi có hạn; config ghi giá hiện tại (đã chiết khấu).
4. **Backup**: trước mọi thay đổi config, copy `config.toml` → `config.toml.bak-<date>`.
5. **Cập nhật định kỳ**: chạy lại quy trình mục 2 (fetch `/api/v1/catalog`) khi dashboard báo model mới; so sánh 77 models với `models` list trong config, thêm model mới vào cả `models`, `model_overrides`, `vision_models` (nếu vis=true).
