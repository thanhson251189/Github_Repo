# Báo cáo đánh giá: `OpenAgentsControl` (darrenhinde/OpenAgentsControl) — Khả năng cài vào Reasonix

- **Repo:** https://github.com/darrenhinde/OpenAgentsControl (npm package: `@nextsystems/oac`)
- **Ngày đánh giá:** 13/08/2026 · **Phiên bản kiểm tra:** v0.7.1 (release 30/01/2026)
- **Người đánh giá:** Reasonix agent (workspace: `D:\GITHUB\0. CLONE\Github_Repo`)
- **Báo cáo liên quan:** `bmad-method-report.md`, `openspec-report.md`, `superpowers-report.md`, `ecc-report.md`

---

## 1. Thông tin chung

| Tiêu chí | Giá trị |
| --- | --- |
| Tên đầy đủ | OpenAgents Control (OAC) — "Control your AI patterns. Get repeatable results." |
| Tác giả | Darren Hinde (@DarrenBuildsAI) |
| Giấy phép | MIT |
| Sao / Fork | **~4.7K stars / ~382 forks** |
| Mức độ hoạt động | Active — push 11/08/2026, tạo 14/08/2025, 59 issues mở |
| Cài đặt | `install.sh` (interactive, target `.opencode/`) hoặc Claude Code plugin marketplace |
| Bản chất | Framework "plan-first development" xây trên OpenCode — pattern control + approval gates + multi-agent orchestration |
| Prerequisites | Node ≥18, OpenCode (opencode.ai) |
| Phiên bản | v0.7.1 — **pre-1.0, chưa ổn định** |

---

## 2. Cấu trúc repo

```
.opencode/              → Hệ sinh thái OpenCode chính
  agent/               → 34 agent definitions (openagent, opencoder, subagents...)
  command/             → Slash commands
  context/             → 296 context files (patterns, standards, rules)
  skills/              → 5 skills (context-manager, context7, smart-router, task-management, project-orchestration)
  plugin/              → OpenCode plugins
  profiles/            → Agent profiles
  scripts/             → Helper scripts
plugins/
  claude-code/         → Claude Code port (12 skills + agents + commands + hooks + scripts)
packages/
  cli/                 → OAC CLI
  compatibility-layer/ → Cross-platform compat
  plugin-abilities/    → Plugin capabilities
evals/                 → Eval framework
registry.json          → 112KB component registry
install.sh             → 54KB interactive installer
```

### Skills (17 tổng)

**Trong `.opencode/skills/` (5):**
- context-manager, context7, smart-router-skill, task-management, project-orchestration

**Trong `plugins/claude-code/skills/` (12):**
- code-execution, code-review, context-discovery, context-setup, debugger, external-research, oac-approach, parallel-execution, task-breakdown, test-generation, using-oac, verification-before-completion

### Điểm đặc biệt

- **Approval Gates**: Agents luôn propose → approve → execute (không tự chạy)
- **Pattern Control**: Context files chứa coding patterns riêng của team
- **MVI (Minimal Viable Information)**: Context <200 lines, lazy loading
- **OpenCode-native**: Agents, context system, registry, approval gates đều gắn chặt OpenCode runtime

---

## 3. Đối chiếu với chuẩn Reasonix

### 3.1. Định dạng skill

| Yêu cầu Reasonix | OAC | Kết quả |
| --- | --- | --- |
| `<name>/SKILL.md` | ✅ 17/17 đúng cấu trúc | ✅ |
| Frontmatter `name` | ✅ 17/17 có | ✅ |
| Frontmatter `description` | ✅ 17/17 có | ✅ |
| Field lạ | `context: fork`, `agent: xxx`, `version`, `author` | ⚠️ OpenCode-specific, reasonix bỏ qua |

### 3.2. Discovery / cài đặt

| Đường cài | Khả thi? | Ghi chú |
| --- | --- | --- |
| Plugin package (.claude-plugin) | ⚠️ Chỉ plugins/claude-code có manifest | Không phải root repo |
| Copy `.agents/skills/` | ❌ KHÔNG TỒN TẠI | Không có convention dir reasonix quét |
| Copy `.opencode/skills/` | ⚠️ Được nhưng phụ thuộc OpenCode runtime | Mất agents, context, approval gates |
| Copy `plugins/claude-code/skills/` | ⚠️ Được nhưng mất phần lớn giá trị | Không có agents, context, hooks |
| install.sh | ❌ Interactive, target .opencode/ | Không dùng được cho reasonix |

### 3.3. Xung đột tên

| Skill OAC | Trùng với Reasonix? | Xử lý |
| --- | --- | --- |
| Tất cả 17 skill | ✅ KHÔNG TRÙNG | — |

### 3.4. Runtime / phụ thuộc

- **GẮN CHẶT OpenCode** — agents, context system, approval gates, registry.json đều cần OpenCode runtime
- **install.sh** là interactive bash script (54KB) — không phù hợp tự động hóa
- **Không có Python/uv** — nhưng cần OpenCode
- **Hooks**: SessionStart hook trong plugins/claude-code → Claude-specific
- **296 context files** — phần lớn giá trị OAC nằm ở context system, không phải skills

### 3.5. Mention Reasonix

- `grep -rli "reasonix"` toàn repo = **0 kết quả** → không hỗ trợ chính thức

---

## 4. So sánh với các repo đã đánh giá

| Tiêu chí | bmad-method | openspec | superpowers | ECC | **OAC** |
| --- | --- | --- | --- | --- | --- |
| Stars | ~51.8K | ~64.7K | ~271.3K | ~239.8K | **~4.7K** |
| Số skill | 49 | 12 | 14 | 284 | **17** |
| Dạng skill | MD + runtime Python | MD + CLI node | MD thuần | MD thuần | **MD + OpenCode runtime** |
| Runtime bắt buộc | uv + Python | Node CLI | Không | Không | **OpenCode** |
| .agents/skills sẵn | Không | Có | Không | Có (39) | **❌ Không** |
| Plugin manifest | Không | Không | Có (Claude+Codex) | Có (Claude+Codex) | **Chỉ Claude (subfolder)** |
| Xung đột tên | 0 | 0 | 1 | 1 | **0** |
| Mention reasonix | ❌ | ❌ | ❌ | ❌ | **❌** |
| Độ nặng | Nặng | Nhẹ | Nhẹ nhất | Chọn lọc được | **Gắn chặt OpenCode** |
| Phạm vi | Agile delivery E2E | Spec lifecycle | Kỷ luật code | Toàn diện | **Plan-first + pattern control** |
| Pre-1.0? | Không | Không | Không | Không | **⚠️ v0.7.1** |

---

## 5. Kết luận

### ❌ KHÔNG KHUYẾN NGHỊ cài vào Reasonix

**Lý do chính:**
1. **Gắn chặt OpenCode** — phần lớn giá trị (agents, context system, approval gates, registry) không hoạt động ngoài OpenCode
2. **Không có `.agents/skills/`** — không có convention dir reasonix quét
3. **Không có `.codex-plugin`** — chỉ có Claude manifest trong subfolder
4. **install.sh interactive** — không tự động hóa được
5. **Pre-1.0 (v0.7.1)** — chưa ổn định, API có thể thay đổi
6. **Community nhỏ** (4.7K stars) — ít hỗ trợ, ít battle-tested
7. **Skills phụ thuộc runtime** — copy skill ra mất phần lớn giá trị (không có agents, context, approval gates)

**Nếu vẫn muốn dùng một phần:**
- Chỉ copy 12 skill từ `plugins/claude-code/skills/` vào `.agents/skills/`
- Nhưng mất: agents, context system, approval gates, parallel execution, task management
- Giá trị còn lại rất thấp so với superpowers/ECC (cùng phạm vi nhưng hoạt động độc lập)

**Khi nào nên xem lại:**
- OAC ra v1.0+ ổn định
- Thêm `.agents/skills/` hoặc `.codex-plugin` ở root
- Tách skills khỏi OpenCode runtime (standalone mode)
- Community lớn hơn đáng kể

---

## 6. Ghi chú thêm

- OAC là **framework hoàn chỉnh** (không phải skill collection) — giống bmad-method hơn superpowers/ECC
- Ý tưởng "pattern control" + "approval gates" rất hay nhưng cần OpenCode để hoạt động
- `registry.json` (112KB) là component registry cho installer — không dùng được ngoài OAC
- `evals/` có test framework riêng — không tương thích reasonix
- COMPATIBILITY.md xác nhận hỗ trợ Windows Git Bash — nhưng chỉ cho installer OpenCode

---

## Bằng chứng đánh giá

- Clone shallow main → đọc README, package.json, SKILL.md mẫu, .opencode/, plugins/claude-code/, COMPATIBILITY.md, install.sh
- `node --check bin/oac.js` — SYNTAX_OK_OAC
- `grep -rli reasonix` toàn repo — 0 kết quả
- GitHub API — 4.7K stars, push 11/08/2026, MIT, release v0.7.1 (30/01/2026)
- Đối chiếu 38 skill reasonix hiện có với 17 skill OAC → 0 trùng
- Kiểm tra .agents/skills, .codex-plugin → không tồn tại

</content>