# 📖 README — Quy trình đánh giá repo trước khi cài vào Reasonix

> Playbook chuẩn để đánh giá một repo (bộ skill / framework cho AI coding agents) xem có phù hợp cài vào Reasonix không.
> Khi có repo mới cần đánh giá: **làm theo đúng các bước dưới đây**, sau đó tạo báo cáo theo template và cập nhật bảng tổng hợp.

---

## 1. Mục đích

Mỗi lần có repo mới (ví dụ: `github.com/<org>/<repo>`), trả lời 3 câu hỏi:

1. **Repo này là gì?** — bản chất, phạm vi, mức độ trưởng thành.
2. **Reasonix có dùng được không?** — định dạng skill, thư mục discovery, runtime phụ thuộc, xung đột tên.
3. **Có đáng cài không?** — kết luận + cách cài + rủi ro.

---

## 2. Quy trình 4 bước

### Bước 1 — Clone về thư mục tạm

```bash
TMP="$(mktemp -d)"
git clone --depth 1 https://github.com/<org>/<repo> "$TMP/<repo>"
cygpath -w "$TMP/<repo>"   # lấy Windows path để đọc bằng read_file
```

> **Lưu ý:** clone vào `mktemp -d` (ngoài workspace). Chỉ file báo cáo cuối cùng mới ghi vào workspace (sandbox giới hạn ghi trong workspace — không commit, là tài liệu nội bộ).

### Bước 2 — Phân tích cấu trúc & nội dung

- [ ] `README.md` — repo là gì, cách cài, prerequisites
- [ ] `package.json` / `pyproject.toml` — tên package, version, bin, engines, scripts/test
- [ ] Tìm thư mục skill: `skills/`, `src/*-skills/`, `.claude/skills/`, `*.plugin`...
- [ ] Đếm số `SKILL.md` và đọc 2–3 file mẫu (frontmatter + body)
- [ ] Cơ chế cài đặt: installer CLI? `init` command? copy thủ công?
- [ ] Runtime phụ thuộc: skill có gọi CLI/lệnh bên ngoài không (uv, python, node, binary riêng)?
- [ ] Repo có tự dogfooding không (dùng skill của chính nó)?

**Kiểm tra hoạt động của repo (GitHub API):**

```bash
curl -s https://api.github.com/repos/<org>/<repo> | grep -E '"(stargazers_count|forks_count|pushed_at|license|archived)"'
curl -s https://api.github.com/repos/<org>/<repo>/releases/latest | grep -E '"tag_name"|"published_at"'
```

### Bước 3 — Đối chiếu với chuẩn Reasonix

Checklist bắt buộc:

| # | Kiểm tra | Đạt khi | Cách kiểm |
| --- | --- | --- | --- |
| 1 | Định dạng skill | `<name>/SKILL.md` + YAML frontmatter có `name` + `description` | Đọc file mẫu |
| 2 | Thư mục discovery | Skill nằm (hoặc installer ghi vào) 1 trong: `<workspace>/{.reasonix,.agents,.agent,.claude}/skills/` | Đọc installer; xác nhận bằng `reasonix doctor capabilities --json` (mục skills.roots) |
| 3 | Hỗ trợ reasonix chính thức | Có mention "reasonix" trong installer/docs | `grep -rli reasonix .` (0 kết quả = cài gián tiếp, ghi chú rủi ro) |
| 4 | Runtime phụ thuộc | Chỉ cần công cụ máy đang có (node/python/uv...) | `node --version`, `python --version`, `uv --version` so với yêu cầu repo |
| 5 | Xung đột tên skill | Không trùng tên skill reasonix hiện có (prefix riêng) | So với `reasonix doctor capabilities --json` → skills |
| 6 | Trùng lặp chức năng | Ghi chú vùng chồng lấn với skill hiện có (planning, review...) | So sánh mô tả skill |
| 7 | Cài được theo project hay global | Ghi rõ (vd: bmad cài per-project, openspec cài per-project + CLI global) | Đọc docs cài đặt |

**Quy tắc thư mục (đã xác minh với reasonix):**
- Reasonix quét project skills từ: `.reasonix`, `.agents`, `.agent`, `.claude` (mỗi cái + `/skills/`)
- Reasonix **KHÔNG** quét: `.cursor`, `.opencode`, `.gemini`, `.devin`, `.codex` (chỉ qua `.agents` khi tool đó target `.agents`)
- Nếu installer có target "shared .agents skills" → ưu tiên dùng (vendor-neutral)

### Bước 4 — Tạo báo cáo

- Tên file: **`<tên-repo>-report.md`** (ví dụ: `openspec-report.md`) — đặt tại workspace root.
- Dùng template ở mục 4 dưới đây.
- Cập nhật bảng tổng hợp: **`repo-evaluations-summary.md`** (thêm 1 dòng + link tương đối `./<tên-repo>-report.md`).

---

## 3. Kiểm tra cuối (trước khi bàn giao)

- [ ] File báo cáo tồn tại, đúng tên, đúng vị trí
- [ ] Có đủ các mục trong template
- [ ] Link trong bảng tổng hợp trỏ đúng file
- [ ] Kết luận rõ ràng: ✅ đáng cài / ⚠️ đáng cài có điều kiện / ❌ không nên
- [ ] Có hướng dẫn cài đặt cụ thể (lệnh chạy được)
- [ ] Bản clone tạm không nằm trong workspace (đã dọn hoặc nằm ngoài)
- [ ] Không commit các file báo cáo (tài liệu nội bộ)

---

## 4. Template báo cáo

```markdown
# Báo cáo đánh giá: `<repo>` — Khả năng cài vào Reasonix

- **Repo:** https://github.com/<org>/<repo>
- **Ngày đánh giá:** DD/MM/YYYY · **Phiên bản kiểm tra:** <version>
- **Người đánh giá:** Reasonix agent (workspace: `D:\GITHUB\0. CLONE\Github_Repo`)

## 1. Thông tin chung
| Tiêu chí | Giá trị |
| --- | --- |
| Tên đầy đủ | ... |
| Giấy phép | ... |
| Sao / Fork | ... |
| Mức độ hoạt động | ... |
| Cài đặt | ... |
| Bản chất | 1-2 câu |

## 2. Cấu trúc & nội dung repo
- Kho skill: số lượng, nhóm, vai trò (bảng)
- Định dạng skill (trích frontmatter mẫu)
- Runtime phụ thuộc (skill có gọi lệnh ngoài không?)
- Cơ chế cài đặt

## 3. Đối chiếu với Reasonix
Bảng: định dạng / discovery / hỗ trợ chính thức / runtime / xung đột tên / trùng lặp / môi trường máy này
+ Luồng hoạt động sau khi cài (3-5 bước)

## 4. Đánh giá tổng hợp
- Điểm mạnh
- Điểm yếu / rủi ro
- (nếu có) So sánh nhanh với repo đã đánh giá trước

## 5. Kết luận
**✅/⚠️/❌ <KẾT LUẬN>** + lý do ngắn
### Hướng dẫn cài đặt (code block)
### Phụ lục — kiểm tra đã chạy (liệt kê lệnh thật)
```

---

## 5. Tham khảo nhanh

- Bảng tổng hợp repo đã đánh giá: [`repo-evaluations-summary.md`](./repo-evaluations-summary.md)
- Ví dụ báo cáo hoàn chỉnh: [`openspec-report.md`](./openspec-report.md), [`bmad-method-report.md`](./bmad-method-report.md)
- Xác minh discovery dirs của reasonix: `reasonix doctor capabilities --json`
- Chuẩn skill reasonix (thư mục, frontmatter, ưu tiên): skill builtin `reasonix-guide`
