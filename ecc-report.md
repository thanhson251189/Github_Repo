# Báo cáo đánh giá: `ecc` (affaan-m/ECC) — Khả năng cài vào Reasonix

- **Repo:** https://github.com/affaan-m/ecc (npm package: `ecc-universal`)
- **Ngày đánh giá:** 13/08/2026 · **Phiên bản kiểm tra:** v2.2.0 (VERSION file; npm release v2.1.0, 27/07/2026)
- **Người đánh giá:** Reasonix agent (workspace: `D:\GITHUB\0. CLONE\Github_Repo`)
- **Báo cáo liên quan:** `bmad-method-report.md`, `openspec-report.md`, `superpowers-report.md`

---

## 1. Thông tin chung

| Tiêu chí | Giá trị |
| --- | --- |
| Tên đầy đủ | ECC — Everything Claude Code / "The agent harness performance optimization system" |
| Tác giả | Affaan Mustafa |
| Giấy phép | MIT |
| Sao / Fork | **~239.8K stars / ~36.4K forks** |
| Mức độ hoạt động | Rất tích cực — push 12/08/2026, tạo 18/01/2026, 117 issues mở, release ~hàng tuần |
| Cài đặt | Plugin: `/plugin install ecc@ecc` (Claude Code) · npm: `ecc-universal` · `install.sh`/`.ps1` |
| Bản chất | "Agent harness operating system" — bộ skill/agent/command/hooks/rules/workflow đầy đủ cho nhiều harness |
| Prerequisites | Node.js (installer chạy JS), không cần Python/uv |
| Mô hình kinh doanh | OSS MIT + ECC Pro (GitHub App cho private repos, $19/seat/mo) — Pro KHÔNG bắt buộc |
| Docs | 12 ngôn ngữ (có Tiếng Việt: `docs/vi-VN/`) |

---

## 2. Cấu trúc repo

```
skills/              → 284 SKILL.md (tất cả có frontmatter name+description)
agents/              → 68 agent personas (*.md)
commands/            → ~94 legacy command shims
hooks/               → hooks.json (Claude), codex-hooks.json (Codex), memory-persistence
rules/               → coding rules theo ngôn ngữ (angular, cpp, csharp, dart...)
contexts/            → dev.md, research.md, review.md
workflows/           → orchestr-review.workflow.js
.mcp.json            → chrome-devtools MCP server
mcp-configs/         → mcp-servers.json
scripts/             → installer (install-apply.js, ecc.js, hooks/, dashboard...)
src/                 → (rỗng hoặc minimal)
legacy-command-shims/→ 2 mục
docker/              → Dockerfile
examples/            → ví dụ
integrations/        → tích hợp bên ngoài
scaffolds/           → template project
schemas/             → JSON schemas
tests/               → test suite
research/            → research notes
ecc2/                → v2 preview?
config/              → cấu hình
plugins/             → plugin internals
manifests/           → manifest files
```

**Tổng:** ~3466 file, repo clone ~982KB (shallow).

### Skills nổi bật (trong 284)

| Nhóm | Ví dụ |
| --- | --- |
| Core workflow | tdd-workflow, verification-loop, deep-research, mle-workflow |
| Security | security-review, agentshield |
| Frontend | frontend-patterns, frontend-slides, nextjs-turbopack |
| Backend | backend-patterns, api-design, mcp-server-patterns |
| Agent meta | agent-sort, agent-introspection-debugging, agent-eval, agentic-engineering |
| Memory | unified-memory, strategic-compact, ck (per-project memory) |
| Research/Content | market-research, competitive-platform-analysis, article-writing |
| Language-specific | laravel-security, kotlin-testing, python-testing, cisco-ios-patterns |
| Creative | video-editing, fal-ai-media, blender-motion-state-inspection |
| Ops | benchmark, benchmark-optimization-loop, canary-watch |

### .agents/skills/ (39 skill curated — vendor-neutral)

Đây là tập con "chọn lọc" sẵn sàng cho convention dir `.agents/skills/`:
agent-introspection-debugging, agent-sort, api-design, article-writing, backend-patterns, benchmark-methodology, brand-discovery, brand-voice, bun-runtime, coding-standards, competitive-platform-analysis, competitive-report-structure, content-engine, crosspost, deep-research, dmux-workflows, documentation-lookup, e2e-testing, eval-harness, everything-claude-code, exa-search, fal-ai-media, frontend-patterns, frontend-slides, investor-materials, investor-outreach, market-research, mcp-server-patterns, mle-workflow, nextjs-turbopack, plan-canvas, product-capability, security-review, strategic-compact, tdd-workflow, unified-memory, verification-loop, video-editing, x-api

---

## 3. Đối chiếu với chuẩn Reasonix

### 3.1. Định dạng skill

| Yêu cầu Reasonix | ECC | Kết quả |
| --- | --- | --- |
| `<name>/SKILL.md` | ✅ 284/284 đúng cấu trúc | ✅ |
| Frontmatter `name` | ✅ 284/284 có | ✅ |
| Frontmatter `description` | ✅ 284/284 có | ✅ |
| Field lạ (metadata.origin) | Có — reasonix bỏ qua | ✅ Không ảnh hưởng |

### 3.2. Discovery / cài đặt

| Đường cài | Khả thi? | Ghi chú |
| --- | --- | --- |
| Plugin package (.claude-plugin/plugin.json) | ✅ | Reasonix hỗ trợ Claude manifest |
| Plugin package (.codex-plugin/plugin.json) | ✅ | Reasonix hỗ trợ Codex manifest; có `skills: "./skills/"` |
| Copy chọn lọc vào `.agents/skills/` | ✅ | `.agents/skills/` có sẵn 39 skill curated |
| Copy toàn bộ `skills/` | ⚠️ Được nhưng KHÔNG nên | 284 skill → quá nhiễu index |
| Marketplace (.agents/plugins/marketplace.json) | ✅ | Có sẵn |

### 3.3. Xung đột tên

| Skill ECC | Trùng với Reasonix? | Xử lý |
| --- | --- | --- |
| `security-review` | ⚠️ TRÙNG — Reasonix có subagent skill `security-review` | Đổi tên hoặc disable 1 bên |
| 283 skill còn lại | ✅ Không trùng | — |

### 3.4. Runtime / phụ thuộc

- **Không cần Python/uv** — skills là markdown thuần
- **49 file scripts** trong skills (chỉ ~3 skill gắn JS scripts riêng: council-multi-model, ito-baskets, terminal-opener) — không bắt buộc
- **Installer** (`install.sh` → `scripts/install-apply.js`) cần `npm install` dependencies — chỉ khi cài full
- **Không telemetry** trong skill files (chỉ có badge URLs trong README gọi api.ecc.tools)
- **Hooks**: định dạng Claude/Codex → reasonix KHÔNG tự nhận (dùng `.reasonix/settings.json` riêng) → mất auto-trigger

### 3.5. Mention Reasonix

- `grep -rli "reasonix"` toàn repo = **0 kết quả** → không hỗ trợ chính thức

---

## 4. So sánh với các repo đã đánh giá

| Tiêu chí | bmad-method | openspec | superpowers | **ECC** |
| --- | --- | --- | --- | --- |
| Stars | ~51.8K | ~64.7K | ~271.3K | **~239.8K** |
| Số skill | 49 | 12 | 14 | **284** |
| Dạng skill | MD + runtime Python | MD + CLI node | MD thuần | **MD thuần (chủ yếu)** |
| Runtime bắt buộc | uv + Python | Node CLI | Không | **Không** |
| Plugin manifest | Không (installer riêng) | Không | Có (Claude+Codex) | **Có (Claude+Codex)** |
| .agents/skills sẵn | Không (cần --tools) | Có (--tools agents) | Không | **Có (39 curated)** |
| Xung đột tên | 0 | 0 | 1 | **1** (security-review) |
| Hooks tương thích | ❌ | ❌ | ❌ | **❌** |
| Mention reasonix | ❌ | ❌ | ❌ | **❌** |
| Độ nặng | Nặng | Nhẹ | Nhẹ nhất | **Rất lớn (repo) nhưng cài chọn lọc được** |
| Phạm vi | Agile delivery E2E | Spec lifecycle | Kỷ luật code | **Toàn diện nhất: TDD+security+research+content+ops+agents** |

---

## 5. Kết luận

### ✅ ĐÁNG CÀI — có điều kiện (chọn lọc, KHÔNG cài toàn bộ)

**Lý do nên cài:**
- Kho skill lớn nhất từng đánh giá (284), chất lượng đồng đều, frontmatter chuẩn
- Có sẵn `.agents/skills/` 39 skill curated → copy vào là reasonix nhận ngay
- Không runtime bắt buộc — nhẹ hơn bmad-method
- Plugin manifests (Claude+Codex) → cài qua plugin package được
- Phạm vi rộng nhất: từ TDD, security, debugging đến research, content, benchmark, agent orchestration
- Rất active, community lớn, có docs tiếng Việt

**Lý do cần thận trọng:**
- 284 skill là QUÁ NHIỀU cho index reasonix → phải chọn lọc (10-40 skill)
- Repo rất lớn (3466 file) — clone full tốn thời gian
- SOUL.md ghi "135 skills" nhưng thực tế 284 → documentation drift
- Hooks không tương thích reasonix (mất auto-trigger)
- 1 xung đột tên (`security-review`)
- Không mention reasonix chính thức
- ECC Pro (GitHub App) là paid add-on — không bắt buộc nhưng tạo lock-in nhẹ

---

## 6. Hướng dẫn cài đặt (nếu quyết định cài)

### Cách 1 — Copy chọn lọc (khuyến nghị nhất)

```bash
# Clone repo
git clone --depth 1 https://github.com/affaan-m/ecc /tmp/ecc

# Tạo thư mục skills trong project (hoặc global ~/.config/reasonix/skills/)
mkdir -p .agents/skills

# Copy chỉ những skill cần (ví dụ: 10-20 skill phù hợp)
cp -r /tmp/ecc/.agents/skills/tdd-workflow .agents/skills/
cp -r /tmp/ecc/.agents/skills/verification-loop .agents/skills/
cp -r /tmp/ecc/.agents/skills/deep-research .agents/skills/
cp -r /tmp/ecc/.agents/skills/security-review .agents/skills/  # ⚠️ đổi tên nếu muốn giữ bản gốc
cp -r /tmp/ecc/.agents/skills/frontend-patterns .agents/skills/
cp -r /tmp/ecc/.agents/skills/backend-patterns .agents/skills/
cp -r /tmp/ecc/.agents/skills/api-design .agents/skills/
cp -r /tmp/ecc/.agents/skills/coding-standards .agents/skills/
cp -r /tmp/ecc/.agents/skills/mle-workflow .agents/skills/
cp -r /tmp/ecc/.agents/skills/strategic-compact .agents/skills/
# ... thêm/bớt theo nhu cầu

# Restart session reasonix
```

### Cách 2 — Copy toàn bộ .agents/skills/ (39 skill curated)

```bash
cp -r /tmp/ecc/.agents/skills/* .agents/skills/
# Xử lý xung đột: đổi tên security-review → ecc-security-review
mv .agents/skills/security-review .agents/skills/ecc-security-review
# Sửa frontmatter name trong SKILL.md tương ứng
```

### Cách 3 — Plugin package (nếu muốn quản lý tập trung)

```bash
# Reasonix hỗ trợ .claude-plugin/plugin.json
# Cài repo về <reasonix-home>/plugins/ecc/ rồi enable
```

### Sau khi cài

- Restart session reasonix
- Kiểm tra: `reasonix doctor capabilities --json` → xác nhận skill xuất hiện
- Xử lý xung đột `security-review` nếu cần

---

## 7. Ghi chú thêm

- **Không nên** chạy `install.sh` full trong workspace reasonix — nó cài hooks/commands Claude-specific không dùng được
- **ECC Pro** ($19/seat/mo) là GitHub App cho private repos — hoàn toàn optional
- Repo có `docker/` nhưng không cần Docker để dùng skills
- `ecc2/` có vẻ là preview của version tiếp theo — chưa ổn định
- `skills/ck/` là skill memory đặc biệt (per-project persistent memory) — thú vị nhưng gắn kèm commands+hooks riêng → chưa dùng được ngay

---

## Bằng chứng đánh giá

- Clone shallow main (3466 file) → đọc README, package.json, SKILL.md mẫu, .agents/skills/, hooks/, agents/, commands/, SOUL.md
- `node --check scripts/install-apply.js && node --check scripts/ecc.js` — SYNTAX_OK_ECC
- `grep -rli reasonix` toàn repo — 0 kết quả
- `reasonix doctor capabilities --json` — xác nhận discovery roots + kiểm tra trùng tên
- GitHub API — 239.8K stars, push 12/08/2026, MIT, release v2.1.0 (27/07/2026)
- Đối chiếu 38 skill reasonix hiện có với 284 skill ECC → chỉ 1 trùng (security-review)

</content>