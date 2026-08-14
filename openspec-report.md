# Báo cáo đánh giá: `openspec` (Fission-AI/OpenSpec) — Khả năng cài vào Reasonix

- **Repo:** https://github.com/Fission-AI/openspec (npm package: `@fission-ai/openspec`)
- **Ngày đánh giá:** 13/08/2026 · **Phiên bản kiểm tra:** v1.8.0 (release 05/08/2026)
- **Người đánh giá:** Reasonix agent (workspace: `D:\GITHUB\0. CLONE\Github_Repo`)
- **Báo cáo liên quan:** `bmad-method-report.md` (cùng phép đánh giá, để so sánh)

---

## 1. Thông tin chung

| Tiêu chí | Giá trị |
| --- | --- |
| Tên đầy đủ | OpenSpec — Spec-driven development (SDD) for AI coding assistants |
| Tác giả | OpenSpec Contributors (Fission AI) |
| Giấy phép | MIT |
| Sao / Fork | ~64.7K stars / ~4.5K forks (tại thời điểm đánh giá) |
| Mức độ hoạt động | Rất tích cực — push cuối 12/08/2026, release đều đặn (v1.8.0), 172 issues mở |
| Cài đặt | `npm install -g @fission-ai/openspec` (Node ≥ 20.19, **không cần Python/uv**) |
| Bản chất | Framework spec-driven development: CLI `openspec` + 12 skill markdown + thư mục `openspec/` trong project |

**OpenSpec là gì:** hệ thống "spec-driven development" cho AI coding assistants. Khác với phương pháp luận toàn phần (như BMad), OpenSpec tập trung vào **vòng đời artifact spec**: khám phá (explore) → đề xuất thay đổi (propose: `proposal.md` + `specs/` + `design.md` + `tasks.md`) → thực thi theo tasks (apply) → xác minh (verify) → archive (cập nhật main specs). Triết lý: fluid, iterative, dễ dùng, hợp brownfield lẫn greenfield. Có luồng mới "artifact-guided workflow" (`/opsx:propose`).

---

## 2. Cấu trúc & nội dung repo

### Kho skill — 12 skill, thuần markdown (~145 KB, 2.5K dòng)

| Skill | Vai trò |
| --- | --- |
| `openspec-onboard` | Hướng dẫn làm quen cả vòng đời |
| `openspec-explore` | "Explore mode" — thinking partner, không code |
| `openspec-propose` | Tạo change + toàn bộ artifact (proposal/specs/design/tasks) trong 1 bước |
| `openspec-new-change` / `openspec-continue-change` / `openspec-update-change` | Vòng đời artifact từng bước / tiếp tục / chỉnh sửa |
| `openspec-ff-change` | Tạo nhanh toàn bộ artifact |
| `openspec-apply-change` | Thực thi tasks (implementation) |
| `openspec-verify-change` | Kiểm tra implementation khớp artifact |
| `openspec-archive-change` / `openspec-bulk-archive-change` | Archive change, cập nhật main specs |
| `openspec-sync-specs` | Đồng bộ delta specs → main specs |

### Định dạng skill

```yaml
---
name: openspec-propose
description: Propose a new change with all artifacts generated in one step. Use when ...
allowed-tools: Bash(openspec:*)
license: MIT
compatibility: Requires openspec CLI.
metadata:
  author: openspec
  version: "1.0"
---
```

- `<name>/SKILL.md` + frontmatter `name` + `description` — **khớp chuẩn skill của Reasonix** (các field lạ như `allowed-tools`/`compatibility`/`metadata` được bỏ qua khi index, không gây lỗi).
- Body là **workflow markdown thuần** hướng agent chạy lệnh `openspec <subcommand>` qua Bash (kèm planning boundary, store selection, hướng dẫn clarify...). Không có runtime renderer, không có Python — nhẹ hơn hẳn BMad.

### CLI & cơ chế cài (`openspec init`)

- CLI TypeScript (`bin/openspec.js`, commander), test vitest đầy đủ; package ship sẵn `dist/`.
- `openspec init [--tools <ids>]` — tự dò tool có trong project, **generate 12 skill vào `skillsDir` của từng tool** (~40 tool trong `AI_TOOLS`: claude→`.claude`, codex→`.agents`, cursor→`.cursor`, gemini→`.gemini`, opencode→`.opencode`, antigravity→`.agent`...).
- **Target đặc biệt "Shared .agents skills"** (`--tools agents`) — vendor-neutral, ghi vào `.agents/skills` với ownership marker `.openspec-target`; có cơ chế reconcile khi nhiều tool dùng chung thư mục.
- Delivery modes: `skills`, `commands`, hoặc `both`; còn generate slash commands `/opsx:*` cho claude/cursor/devin (`.claude/commands/opsx/*.md`...).
- Repo tự dogfooding: `openspec/changes/` chứa change thật của chính dự án + `.agents/skills/release-openspec`.
- Docs rất đầy đủ (installation, getting-started, supported-tools, workflows, multi-language, stores-beta...).

---

## 3. Đối chiếu với Reasonix

| Khía cạnh | Kết quả | Chi tiết |
| --- | --- | --- |
| Định dạng skill | ✅ Khớp | `<name>/SKILL.md` + frontmatter `name`+`description` đúng chuẩn Reasonix |
| Thư mục discovery | ✅ Khớp (có target vendor-neutral) | Reasonix quét `<workspace>/{.reasonix,.agents,.agent,.claude}/skills/`. `openspec init --tools agents` → ghi vào `.agents/skills` → **Reasonix nhận đủ 12 skill**. (Target `claude` → `.claude/skills` cũng được) |
| Hỗ trợ chính thức | ⚠️ Không mention "reasonix" | Grep toàn repo = 0 kết quả. Tuy nhiên target "Shared .agents skills" là thiết kế **vendor-neutral có chủ đích** — reasonix nằm đúng nhóm tool dùng `.agents` nên gần như "chính thức" trên thực tế |
| Runtime phụ thuộc | ✅ Nhẹ | Skill chỉ cần CLI `openspec` (npm global). Không cần Python/uv, không tạo runtime trong project — chỉ tạo thư mục `openspec/` (specs, changes, archive) |
| Xung đột tên skill | ✅ Không | Toàn bộ prefix `openspec-*` — không shadow skill hiện có |
| Trùng lặp chức năng | ⚠️ Trùng một phần | Chồng lấn với planning-and-task-breakdown / spec-driven-development của agent-skills (workspace này); nhưng OpenSpec có hệ artifact + CLI validate/archive riêng nên bổ trợ tốt hơn là trùng |
| Yêu cầu môi trường máy này | ✅ Đủ | Node v24.16.0 (cần ≥20.19); npm có sẵn; không cần Python/uv |
| Lưu ý target không hợp | ⚠️ | Reasonix **không** quét `.cursor/`, `.opencode/`, `.gemini/`, `.devin/`... → tránh chọn các target này khi `openspec init` |
| Bonus: slash commands | 🟡 Có thể | `/opsx:*` generate vào `.claude/commands/opsx/` — reasonix quét commands theo convention dir `.claude`; cần kiểm chứng sau khi cài (`reasonix doctor capabilities` → Commands) |

### Luồng hoạt động sau khi cài

1. `npm install -g @fission-ai/openspec` (một lần) + `openspec init --tools agents` trong project.
2. Installer ghi 12 skill vào `<project>/.agents/skills/openspec-*/` + tạo `<project>/openspec/` (specs, changes, archive).
3. Reasonix khởi động lại session → index được 12 skill mới (project scope).
4. User gõ "dùng openspec-propose để lên kế hoạch cho X" → agent đọc SKILL.md → chạy `openspec new change ...` → tạo artifact → apply/verify/archive theo vòng đời.

---

## 4. Đánh giá tổng hợp

### Điểm mạnh
- **Repo cực kỳ được ưa chuộng và active**: 64.7K stars (cao hơn cả bmad-method), release thường xuyên, CI + test vitest nghiêm ngặt.
- **Nhẹ và sạch**: skill markdown thuần + CLI node duy nhất — không runtime Python, không cấu trúc nặng trong project.
- **Tương thích reasonix gần như "out of the box"** nhờ target vendor-neutral `.agents` — đây là điểm vượt trội so với BMad (phải mượn IDE id khác).
- **Có ích thực tế ngay**: vòng đời propose→apply→verify→archive giúp kiểm soát spec, hạn chế agent "code bừa"; phù hợp cả dự án mới lẫn brownfield.
- MIT, không paywall; docs đầy đủ; có hỗ trợ tiếng Việt ở mức docs cộng đồng.

### Điểm yếu / rủi ro
1. **Không có reasonix trong danh sách tool chính thức** — nên mở issue/PR đề nghị thêm entry reasonix (skillsDir `.reasonix` hoặc alias vào target `agents`).
2. **Cần CLI toàn cầu + cài theo project**: mỗi project dùng OpenSpec phải chạy `openspec init` (skill chỉ được copy vào project; không có chế độ global cho reasonix).
3. **12 skill đều yêu cầu CLI `openspec` trên PATH** — nếu không có, skill "chết" theo thiết kế (compatibility: Requires openspec CLI).
4. **Trùng lặp một phần** với skill spec/planning hiện có của Reasonix (spec-driven-development, planning-and-task-breakdown) — cần chọn quy trình dùng cho từng loại việc.
5. Luồng artifact có thể nặng thủ tục với thay đổi cực nhỏ (dù đã có ff-change / right-sizing).

### So sánh nhanh với bmad-method (báo cáo trước)

| | openspec | bmad-method |
| --- | --- | --- |
| Sao | ~64.7K | ~51.8K |
| Phạm vi | Spec-driven workflow (explore→propose→apply→verify→archive) | Agile delivery end-to-end (clarify→plan→build→review→learn) |
| Dạng skill | Markdown thuần + CLI node | Markdown + runtime Python (`uv`) |
| Cài đặt | 1 lệnh CLI global + `openspec init` | `npx bmad-method install` (cần uv, Node, Python) |
| Cấu trúc project | Chỉ thêm thư mục `openspec/` (specs/changes) | Thêm `_bmad/`, `_bmad-output/`, config... |
| Target cho reasonix | Có target vendor-neutral `.agents` | Không (phải mượn `--tools codex`) |
| Độ nặng | Nhẹ | Nặng |

→ **OpenSpec nhẹ hơn, tương thích reasonix tốt hơn, và bổ trợ tốt cho agent-skills hiện có** (artifact spec hữu hình, có CLI validate). BMad bao phủ quy trình rộng hơn nhưng nặng hơn nhiều.

---

## 5. Kết luận

**✅ ĐÁNG CÀI — mức khuyến nghị CAO hơn bmad-method. Phù hợp cho hầu hết dự án muốn kiểm soát quá trình AI code bằng spec (đặc biệt: dự án đang lớn dần, brownfield, hoặc làm việc nhóm với AI).**

- Cài nhanh, nhẹ, không đụng Python/uv; skill xuất hiện trong Reasonix qua `.agents/skills` (target `agents`).
- Không xung đột tên, không phá vỡ cấu trúc project.
- Có thể dùng song song với bmad-method (OpenSpec cho spec artifact, BMad cho quy trình delivery) — nhưng nếu chỉ chọn một, OpenSpec là lựa chọn an toàn hơn.

### Hướng dẫn cài đặt (khi quyết định dùng)

```bash
# 1. Cài CLI toàn cầu (một lần):
npm install -g @fission-ai/openspec

# 2. Trong project muốn áp dụng:
openspec init --tools agents
# (target 'agents' = Shared .agents skills → ghi vào .agents/skills — Reasonix quét được)
# KHÔNG dùng --tools cursor / opencode / gemini (reasonix không quét các thư mục đó)

# 3. Kiểm tra Reasonix nhận skill:
reasonix doctor capabilities --json   # → Skills có openspec-*, Commands có opsx:* (nếu có)
# Khởi động lại session Reasonix để index skill mới.
```

### Phụ lục — kiểm tra đã chạy

- `git clone --depth 1` repo → phân tích trực tiếp source v1.8.0
- `node --check` bin/openspec.js, scripts/postinstall.js, generate-skillssh.mjs — syntax hợp lệ
- Đọc `src/core/config.ts` (AI_TOOLS ~40 tool + target 'agents'), `src/core/init.ts` (generate skills/commands), `src/core/shared-skill-target.ts` (marker `.openspec-target`)
- `grep -rli reasonix` toàn repo — 0 kết quả (không hỗ trợ chính thức)
- `reasonix doctor capabilities --json` (turn trước) — xác nhận discovery roots `.agents/skills` project scope
- GitHub API — stars/forks/release/license/activity
- `node --version` — thỏa yêu cầu ≥20.19
