# Báo cáo đánh giá: `superpowers` (obra/superpowers) — Khả năng cài vào Reasonix

- **Repo:** https://github.com/obra/superpowers
- **Ngày đánh giá:** 13/08/2026 · **Phiên bản kiểm tra:** v6.3.0 (release 12/08/2026)
- **Người đánh giá:** Reasonix agent (workspace: `D:\GITHUB\0. CLONE\Github_Repo`)
- **Báo cáo liên quan:** `bmad-method-report.md`, `openspec-report.md` (cùng phép đánh giá)

---

## 1. Thông tin chung

| Tiêu chí | Giá trị |
| --- | --- |
| Tên đầy đủ | Superpowers — agentic skills framework & software development methodology |
| Tác giả | Jesse Vincent (obra) |
| Giấy phép | MIT |
| Sao / Fork | **~271.3K stars / ~24.2K forks** — repo skill phổ biến nhất trong nhóm đã đánh giá |
| Mức độ hoạt động | Rất tích cực — push cuối 13/08/2026 (hôm qua), v6.3.0 ra 12/08/2026, 319 issues mở |
| Cài đặt | Theo harness: Claude Code (plugin marketplace chính thức), Codex, Cursor, Gemini CLI, OpenCode, Pi, Hermes, Kimi... |
| Bản chất | Phương pháp luận phát triển phần mềm cho coding agents, xây trên 14 skill markdown thuần + cơ chế tự kích hoạt |

**Superpowers là gì:** một "phương pháp luận hoàn chỉnh" — ngay khi agent thấy bạn đang xây dựng gì đó, nó dừng lại, hỏi rõ ý định, ép ra spec, rồi lập kế hoạch, rồi chạy **subagent-driven development** (các subagent làm từng task, tự review) theo TDD thật sự. Khác bmad-method (runtime Python) và openspec (CLI): **Superpowers là skill markdown thuần**, hoạt động bằng "instructions + kỷ luật" chứ không bằng công cụ.

---

## 2. Cấu trúc & nội dung repo

### Kho skill — 14 skill, markdown thuần (~504 KB, 3.4K dòng)

| Skill | Vai trò |
| --- | --- |
| `using-superpowers` | Skill "gác cổng" — bắt buộc gọi skill khác trước mọi phản hồi |
| `brainstorming` | Ép spec/design ra khỏi hội thoại trước khi code (có visual companion server tùy chọn) |
| `writing-plans` | Viết implementation plan chi tiết từ spec |
| `executing-plans` | Thực thi plan ở session riêng với review checkpoints |
| `subagent-driven-development` | Chạy các task độc lập qua subagents + tự review |
| `dispatching-parallel-agents` | Chia task song song khi không có phụ thuộc |
| `test-driven-development` | Red/green TDD nghiêm ngặt trước khi viết code |
| `systematic-debugging` | Quy trình debug có hệ thống trước khi đề xuất fix |
| `requesting-code-review` / `receiving-code-review` | Review trước khi merge / xử lý feedback với rigor |
| `using-git-worktrees` | Cô lập workspace (worktree/native) trước feature work |
| `verification-before-completion` | Bằng chứng trước khẳng định — chạy verify trước khi nói "xong" |
| `finishing-a-development-branch` | Quyết định tích hợp khi hoàn tất |
| `writing-skills` | Tạo/sửa/kiểm thử skill mới |

### Định dạng skill

```yaml
---
name: test-driven-development
description: Use when implementing any feature or bugfix, before writing implementation code
---
```

- `<name>/SKILL.md` + frontmatter tối giản (`name` + `description`) — **khớp chuẩn Reasonix**, không field lạ.
- Body là hướng dẫn kỷ luật (không phải lệnh gọi runtime): "Nếu skill áp dụng, bạn BẮT BUỘC phải dùng" — hoạt động qua hành vi của agent.
- **Không có runtime bắt buộc**: không cần CLI, không Python/uv, không script renderer. Một số script chỉ là tùy chọn (brainstorming visual companion `server.cjs`, `render-graphs.js`).

### Cơ chế phân phối — nhiều manifest plugin

| Thành phần | Nội dung |
| --- | --- |
| `.claude-plugin/plugin.json` | Plugin Claude Code (marketplace chính thức của Anthropic + marketplace riêng) |
| `.codex-plugin/plugin.json` | Plugin Codex — `skills: "./skills/"` |
| `.cursor-plugin` / `.devin-plugin` / `.hermes-plugin` / `.kimi-plugin` | Plugin cho từng harness |
| `.pi` | Pi package (extensions + skills) |
| `.opencode/plugins/superpowers.js` | Plugin OpenCode |
| `.agents/plugins/marketplace.json` | Marketplace định dạng chuẩn "shared .agents" |
| `hooks/hooks.json` | SessionStart hook (chạy `run-hook.cmd session-start`) — dùng để auto-trigger skill `using-superpowers` |
| `CLAUDE.md` (8.8 KB) | Hướng dẫn contributor cho chính repo (chống "slop PR" — 94% PR bị từ chối) |

**Không có mention "reasonix"** trong toàn repo (grep = 0).

---

## 3. Đối chiếu với Reasonix

| Khía cạnh | Kết quả | Chi tiết |
| --- | --- | --- |
| Định dạng skill | ✅ Khớp | `<name>/SKILL.md` + frontmatter `name`+`description` đúng chuẩn |
| Thư mục discovery | ✅ Khớp | Skill markdown thuần → copy vào `.agents/skills`, `.reasonix/skills` (project) hoặc `~/.config/reasonix/skills` (global) là reasonix index được |
| Plugin package | ✅ **Mạnh nhất trong 3 repo** | Reasonix hỗ trợ plugin manifests **Claude (`.claude-plugin/plugin.json`) và Codex (`.codex-plugin/plugin.json`)** — superpowers ship sẵn cả hai → cài như plugin package (`install-capability` / `reasonix plugin doctor`) |
| Hỗ trợ chính thức | ⚠️ Không mention reasonix | Nhưng 14 harness được hỗ trợ, và OpenCode được hỗ trợ chính thức (`.opencode/plugins/superpowers.js`) — reasonix gốc opencode nên gần với hệ sinh thái |
| Runtime phụ thuộc | ✅ Rất nhẹ | Không bắt buộc gì; chỉ cần agent có Bash (reasonix có) |
| **Xung đột tên skill** | ⚠️ **CÓ 1 xung đột** | `test-driven-development` — reasonix hiện có skill cùng tên (scope **custom**, từ plugin `agent-skills` cài toàn cục). Cài superpowers ở project scope sẽ **shadow** bản hiện có; cài global sẽ **bị shadow ngược** (custom > global) |
| Trùng lặp chức năng | ⚠️ Trùng ~5 chỗ | brainstorming ↔ idea-refine/interview-me; requesting/receiving-code-review ↔ code-review-and-quality/review; writing-plans ↔ planning-and-task-breakdown; systematic-debugging ↔ debugging-and-error-recovery; subagent-driven-development ↔ explore/review (subagent) |
| Cơ chế auto-trigger | ⚠️ Không qua được | `hooks/hooks.json` là định dạng hook Claude — reasonix dùng hooks riêng (`.reasonix/settings.json`). Mất tính "tự kích hoạt đầu phiên" trừ khi tự cấu hình reasonix hook tương đương |
| Yêu cầu môi trường máy này | ✅ Không yêu cầu gì thêm | Node 24/Python 3.14/uv đều có, nhưng skill không cần |

### Luồng hoạt động sau khi cài

1. Cài skill (3 đường: plugin package / copy `skills/` → thư mục convention / marketplace `.agents`).
2. Restart session reasonix → 14 skill mới xuất hiện.
3. User yêu cầu làm tính năng → agent đọc `brainstorming` → ép spec → `writing-plans` → `subagent-driven-development` thực thi TDD → `verification-before-completion` trước khi báo xong.
4. Lưu ý: trong reasonix, việc kích hoạt skill theo **yêu cầu/lời nhắc của user** (run_skill, `/tên-skill`) — không tự động đầu phiên như Claude Code (trừ khi cấu hình hook SessionStart cho reasonix).

---

## 4. Đánh giá tổng hợp

### Điểm mạnh
- **Phổ biến bậc nhất**: 271K stars / 24.2K forks — cộng đồng khổng lồ, release hàng tuần (v6.3.0 ra hôm trước ngày đánh giá), chất lượng được kiểm soát gắt (chống slop PR).
- **Nhẹ tuyệt đối**: skill markdown thuần, không runtime, không CLI, không cấu trúc nặng trong project — dễ cài, dễ gỡ, dễ kiểm chứng.
- **Cài được qua plugin package** (Claude/Codex manifest) — đường cài "chính chủ" nhất trong 3 repo đã đánh giá.
- **Phương pháp luận có kỷ luật cao**: TDD thật, spec trước, bằng chứng trước khẳng định — bổ trợ mạnh cho agent-skills hiện có.
- Không đổi cấu trúc project (khác bmad-method), không cần CLI toàn cầu (khác openspec).

### Điểm yếu / rủi ro
1. **Xung đột tên `test-driven-development`** với plugin agent-skills (custom scope) — cần xử lý: cài project scope (shadow bản cũ) hoặc đổi tên/disable một bên (`[skills].disabled_skills`).
2. **Mất auto-trigger SessionStart** — cơ chế "skill tự kích hoạt" của superpowers dựa vào hook Claude; trong reasonix phải gọi chủ động hoặc tự viết hook tương đương.
3. **Không hỗ trợ reasonix chính thức** — cài qua đường plugin/manual; nên mở issue/PR đề nghị thêm reasonix vào danh sách harness.
4. **Trùng chức năng ~5 skill** với bộ hiện có — cần thống nhất quy trình (dùng superpowers làm "hệ điều hành" hay chỉ dùng vài skill).
5. Mô hình "kỷ luật mềm" (dựa vào agent tuân thủ) — hiệu quả phụ thuộc model; không có CLI validate cứng như openspec.

### So sánh nhanh với 2 repo đã đánh giá

| | superpowers | openspec | bmad-method |
| --- | --- | --- | --- |
| Sao | ~271K | ~64.7K | ~51.8K |
| Bản chất | Methodology qua skill markdown + kỷ luật | Spec-driven workflow qua CLI | Agile delivery qua runtime Python |
| Cài đặt | Copy skill / plugin package | CLI global + `openspec init` | `npx bmad-method install` (Node+Python+uv) |
| Runtime | Không có | CLI node | Python/uv |
| Cấu trúc project | Không thêm gì | Thư mục `openspec/` | `_bmad/`, `_bmad-output/` |
| Xung đột tên | **1 (test-driven-development)** | Không | Không |
| Độ nặng | Nhẹ nhất | Nhẹ | Nặng |

→ Superpowers bổ trợ tốt nhất cho quy trình code hàng ngày (TDD/debug/review kỷ luật), openspec tốt cho quản lý spec artifact, bmad-method bao phủ delivery toàn phần. **Có thể dùng superpowers + openspec song song** (kỷ luật code + spec hữu hình).

---

## 5. Kết luận

**✅ ĐÁNG CÀI — mức khuyến nghị CAO (ngang openspec, cao hơn bmad-method). Phù hợp với hầu hết dự án muốn agent code có kỷ luật (TDD, spec-first, review, debug hệ thống).**

- Cài nhẹ nhất trong 3 repo, không đụng runtime hay cấu trúc project.
- Lưu ý 2 điểm khi cài: **xung đột tên `test-driven-development`** (cần quyết định shadow/rename/disable) và **mất auto-trigger** (gọi skill chủ động).

### Hướng dẫn cài đặt (khi quyết định dùng)

```bash
# Đường 1 — plugin package (khuyến nghị): dùng install-capability của reasonix
#   với nguồn GitHub/folder chứa .claude-plugin/plugin.json hoặc .codex-plugin/plugin.json
#   (superpowers ship sẵn cả hai manifest)

# Đường 2 — copy thủ công vào project (markdown thuần, không cần gì thêm):
git clone --depth 1 https://github.com/obra/superpowers
cp -r superpowers/skills/* <project>/.agents/skills/
# (bỏ qua hoặc đổi tên skills/test-driven-development nếu không muốn shadow bản agent-skills)

# Đường 3 — global:
cp -r superpowers/skills/* ~/.config/reasonix/skills/
# ⚠️ global bị custom (plugin agent-skills) shadow nếu trùng tên → nên đổi tên skill xung đột

# Kiểm tra:
reasonix doctor capabilities --json   # → Skills có 14 skill superpowers
# Restart session để index.
```

### Phụ lục — kiểm tra đã chạy

- `git clone --depth 1` repo → phân tích trực tiếp source v6.3.0
- Đọc README, package.json, 14 SKILL.md (frontmatter), plugin manifests (.claude-plugin, .codex-plugin, .agents/plugins/marketplace.json), hooks/hooks.json, CLAUDE.md
- `grep -rli reasonix` toàn repo — 0 kết quả (không hỗ trợ chính thức)
- `reasonix doctor capabilities --json` — xác nhận skill `test-driven-development` đang tồn tại (scope custom, từ `<reasonix-home>/plugins/agent-skills`) → **xung đột tên thật, đã xác minh**
- GitHub API — 271.3K stars / 24.2K forks, push 13/08/2026, MIT, release v6.3.0 (12/08/2026)
