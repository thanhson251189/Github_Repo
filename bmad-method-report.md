# Báo cáo đánh giá: `bmad-method` (BMad Method) — Khả năng cài vào Reasonix

- **Repo:** https://github.com/bmad-code-org/bmad-method (npm package: `bmad-method`)
- **Ngày đánh giá:** 13/08/2026 · **Phiên bản kiểm tra:** v6.11.0 (release 10/08/2026)
- **Người đánh giá:** Reasonix agent (workspace: `D:\GITHUB\0. CLONE\Github_Repo`)

---

## 1. Thông tin chung

| Tiêu chí | Giá trị |
| --- | --- |
| Tên đầy đủ | BMad Method — Breakthrough Method of Agile AI-driven Development |
| Tác giả | Brian (BMad) Madison (BMad Code, LLC) |
| Giấy phép | MIT (có thêm TRADEMARK.md cho nhãn hiệu "BMad") |
| Sao / Fork | ~51.8K stars / ~5.9K forks (tại thời điểm đánh giá) |
| Mức độ hoạt động | Rất tích cực — push cuối 13/08/2026, release đều đặn, 132 issues mở |
| Cài đặt | `npx bmad-method install` (Node ≥ 20.12, Python ≥ 3.10, `uv`) |
| Bản chất | Bộ phương pháp + 49 skill + runtime Python cho AI coding agents |

**BMad Method là gì:** một phương pháp luận "Agile AI-driven Development" hoàn chỉnh — biến ý tưởng/yêu cầu thay đổi thành phần mềm chạy được thông qua các skill có cấu trúc (Clarify → Plan → Build → Review → Learn). Không chỉ là code: bao gồm PRD, spec, architecture, sprint planning, retrospective, v.v. Có hệ sinh thái module mở rộng riêng (builder, test architect, game dev studio, creative suite, loop...).

---

## 2. Cấu trúc & nội dung repo

### Kho skill (49 SKILL.md)

| Nhóm | Số skill | Vai trò |
| --- | --- | --- |
| `bmm-skills/agents` | 5 | Persona agents: analyst, architect (Winston), dev, PM, UX designer |
| `bmm-skills/plan` | 10 | PRD, spec, product brief, project context, UX, architecture, epic/story, sprint planning, PRFAQ |
| `bmm-skills/ship` | 7 | `bmad-build` (skill chính), build-auto, code-review, QA e2e, retrospective, checkpoint |
| `bmm-skills/v6-shims` | 13 | Alias tương thích ngược với tên skill v5 (bmad-create-prd, bmad-dev-story...) |
| `core-skills` | 8+ | bmad-help, bmad-review, bmad-customize, bmad-deep-recon, brainstorming, elicitation... |
| **Tổng** | **49** | ~1.4 MB nội dung skill, 31 script Python kèm test |

### Định dạng skill — khớp chuẩn chung của ngành

```yaml
---
name: bmad-build
description: 'Turns a work item — feature, story, bug fix — into working code, reviewed and verified. Use when ...'
---
```

Đúng định dạng `<name>/SKILL.md` + YAML frontmatter `name` + `description` — **giống hệt chuẩn skill của Reasonix** (và Claude Code / agent-skills).

### Điểm khác biệt quan trọng: skill KHÔNG phải markdown thuần

Body của skill chính (`bmad-build`) không phải hướng dẫn tĩnh mà là **một lệnh gọi runtime**:

```bash
uv run --no-cache "{project-root}/_bmad/scripts/render_skill.py" \
  --project-root "{project-root}" --skill "{skill-root}"
```

→ Skill BMad = "mỏ neo" dẫn agent vào một **runtime Python được cài vào project** (`_bmad/`): renderer `render_skill.py` đọc `workflow.md` + `customize.toml` + config, rồi in ra quy trình thực thi tuyệt đối cho từng dự án. Đây là thiết kế có chủ đích (right-sized process, customization theo project).

### Installer (`tools/installer/`)

- CLI Node.js (`bmad` / `bmad-method`) với `install`, `uninstall`, `update`, `--tools`, `--yes`, `--modules`, `--set`...
- **Hỗ trợ 40+ nền tảng IDE** qua `platform-codes.yaml`; 4 nền tảng "preferred": `claude-code`, `codex`, `cursor`, `github-copilot`.
- Cài skill **tự chứa** vào thư mục IDE của project (`.claude/skills`, `.agents/skills`...), `_bmad/` chỉ giữ scripts/config/memory.
- Có test tự động đầy đủ (`npm test`: installer, skills validation, renderer, URLs, retrospective, sprint-planning...) — repo chất lượng sản xuất cao.
- 7 module mở rộng tùy chọn trong `bmad-modules.yaml` (cài riêng khi cần).
- Docs đầy đủ, có bản tiếng Việt (`docs/vi-vn/`).

---

## 3. Đối chiếu với Reasonix

| Khía cạnh | Kết quả | Chi tiết |
| --- | --- | --- |
| Định dạng skill | ✅ Khớp | `<name>/SKILL.md` + frontmatter `name`+`description` đúng chuẩn Reasonix |
| Thư mục discovery | ✅ Khớp (gián tiếp) | Reasonix quét project skill từ `<workspace>/{.reasonix,.agents,.agent,.claude}/skills/` (xác nhận bằng `reasonix doctor capabilities`). BMad cài với `--tools codex` → ghi vào `.agents/skills` → **Reasonix nhận được toàn bộ skill** |
| Hỗ trợ chính thức | ⚠️ Không có | Grep toàn bộ installer: **0 mention "reasonix"**. Reasonix không có IDE id riêng trong `platform-codes.yaml` → phải cài "mượn" id của IDE khác (codex/claude-code) |
| Runtime phụ thuộc | ⚠️ Nặng | Skill gọi `uv run .../_bmad/scripts/render_skill.py` → bắt buộc: (1) installer đã chạy trong project (tạo `_bmad/`), (2) có `uv` + Python. Copy thủ công skill vào `.reasonix/skills` **sẽ không chạy được** |
| Xung đột tên skill | ✅ Không | Toàn bộ skill BMad có prefix `bmad-*` — không shadow skill builtin/user hiện có |
| Trùng lặp chức năng | ⚠️ Trùng một phần | Reasonix đã có planning-and-task-breakdown, interview-me, code-review, git-workflow... — BMad bao phủ rộng hơn (PRD/spec/architecture/sprint) nhưng có vùng chồng lấn với skill hiện có |
| Yêu cầu môi trường máy này | ✅ Đủ | Node v24.16.0 (cần ≥20.12), Python 3.14.4 (cần ≥3.10), `uv` 0.11.26 — tất cả đã có |
| Hỗ trợ tiếng Việt | ✅ | Docs tiếng Việt chính thức; installer có `--communication-language` |

### Cách hoạt động sau khi cài (luồng thực tế)

1. Chạy `npx bmad-method install --tools codex` trong project (interactive hoặc `-y`).
2. Installer ghi skill vào `<project>/.agents/skills/bmad-*/` + runtime `<project>/_bmad/`.
3. Reasonix khởi động lại session → index được 49 skill mới (project scope).
4. User gõ "dùng bmad-build để làm X" → agent đọc SKILL.md → chạy `uv run .../render_skill.py` → runtime in ra workflow tuyệt đối → agent thực thi theo.

---

## 4. Đánh giá tổng hợp

### Điểm mạnh
- **Repo chất lượng cao, cực kỳ active**: 51.8K stars, release thường xuyên, test nghiêm ngặt (validate skill, lint, renderer tests), docs đa ngôn ngữ.
- **Phương pháp luận trưởng thành**: phủ cả vòng đời (clarify → plan → build → review → learn), có "right-sized process" (việc nhỏ đi thẳng vào build).
- **Chuẩn skill tương thích sẵn**: frontmatter + thư mục chuẩn công nghiệp, Reasonix đọc được ngay qua `.agents/skills`.
- **MIT, miễn phí**, không paywall.
- **Không xung đột tên** với skill hiện có của Reasonix.

### Điểm yếu / rủi ro
1. **Không hỗ trợ Reasonix chính thức** — cài qua "mượn" IDE id khác; có thể vỡ nếu BMad đổi cấu trúc thư mục. Cần theo dõi (open issue/PR lên BMad để thêm reasonix vào `platform-codes.yaml`).
2. **Phụ thuộc runtime nặng** — mỗi lần gọi skill chạy `uv` + Python; không phải skill markdown nhẹ. Lỗi môi trường (thiếu `_bmad/`, lỗi uv) làm skill HALT theo thiết kế.
3. **Cài theo project, không global** — runtime `_bmad/` + config là per-project; mỗi project muốn dùng phải chạy installer lại.
4. **13/49 skill là v6-shims** (alias deprecated) — gây nhiễu index skill.
5. **Cân nhắc trùng lặp** — Reasonix đã có skill lập kế hoạch/review riêng; cài BMad là chọn "hệ điều hành quy trình" thứ hai song song, cần thống nhất quy trình dùng (ví dụ: dùng BMad cho dự án lớn, skill reasonix hiện có cho việc thường).
6. **Quyền thương hiệu**: tên "BMad"/"BMAD-METHOD" là trademark — chỉ liên quan nếu đóng gói lại, không ảnh hưởng dùng cá nhân.

### So sánh nhanh với agent-skills (workspace hiện tại)

| | agent-skills (đang có) | bmad-method |
| --- | --- | --- |
| Phạm vi | Skill kỹ thuật rời rạc (test, review, git, security...) | Quy trình phát triển end-to-end (PRD → build → retro) |
| Dạng skill | Markdown thuần, tự chứa | Markdown + runtime Python (`uv`) |
| Cách dùng | Bổ trợ từng bước | "Hệ điều hành" bao phủ cả dự án |
| Mức độ can thiệp | Nhẹ, không đổi cấu trúc project | Nặng: tạo `_bmad/`, `_bmad-output/`, config, AGENTS bổ sung |

→ **Hai bộ bổ trợ chứ không loại trừ**, nhưng nên giới hạn phạm vi BMad vào dự án cần quy trình đầy đủ.

---

## 5. Kết luận

**✅ ĐÁNG CÀI — có điều kiện. Phù hợp cho dự án cần quy trình phát triển AI-driven đầy đủ (PRD, spec, architecture, sprint), đặc biệt khi làm việc theo phương pháp Agile/ADD.**

- **Cài được ngay** trên máy này (đủ Node/Python/uv; skill sẽ xuất hiện trong Reasonix qua `.agents/skills`).
- **Nên cài theo project** (không global) vì runtime `_bmad/` là per-project.
- **Khuyến nghị bổ sung**: mở issue/PR lên `bmad-code-org/bmad-method` đề nghị thêm `reasonix` vào `platform-codes.yaml` (target `.agents/skills`, global `~/.config/reasonix/skills`) để có hỗ trợ chính thức.
- **Không khuyến nghị** nếu chỉ cần skill nhẹ, rời rạc — lúc đó dùng skill markdown hiện có của Reasonix là đủ.

### Hướng dẫn cài đặt (khi quyết định dùng)

```bash
# Trong project muốn áp dụng:
npx bmad-method install --tools codex --yes
# (codex → cài vào .agents/skills — thư mục Reasonix quét được)
# Tùy chọn: --modules bmb (builder), --communication-language vi

# Kiểm tra Reasonix nhận skill:
reasonix doctor capabilities --json   # → Skills có bmad-*
# Khởi động lại session Reasonix để index skill mới.
```

### Phụ lục — kiểm tra đã chạy

- `git clone --depth 1` repo → phân tích trực tiếp source v6.11.0
- `node --check` các module installer (bmad-cli.js, installer.js, platform-codes.js, manager.js, prompts.js) — syntax hợp lệ
- `reasonix doctor capabilities --json` — xác nhận discovery roots `.agents/skills` (project scope)
- `grep -rni reasonix tools/installer/` — 0 kết quả (không hỗ trợ chính thức)
- GitHub API — stars/forks/release/license/activity
- `uv --version`, `node --version`, `python --version` — đủ prerequisites
