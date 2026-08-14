# Báo cáo đánh giá: `planning-with-files` (OthmanAdi/planning-with-files) — Khả năng cài vào Reasonix

- **Repo:** https://github.com/OthmanAdi/planning-with-files
- **Ngày đánh giá:** 14/08/2026 · **Phiên bản kiểm tra:** v3.10.0 (release 09/08/2026)
- **Người đánh giá:** Reasonix agent (workspace: `D:\GITHUB\0. CLONE\Github_Repo`)
- **Nguồn:** sàng lọc GitHub đợt 2 (tìm "agent skills" / "claude skills") — xem [`repo-evaluations-summary.md`](./repo-evaluations-summary.md)

---

## 1. Thông tin chung

| Tiêu chí | Giá trị |
| --- | --- |
| Tên đầy đủ | Planning with Files — persistent file-based planning cho AI coding agents |
| Tác giả | Othman Adi |
| Giấy phép | MIT |
| Sao / Fork | ~26.2K stars / ~2.2K forks (14/08/2026) |
| Mức độ hoạt động | Rất tích cực — release đều đặn (v3.10.0), push cuối 09/08/2026, 8 issues mở |
| Cài đặt | Copy thư mục skill / `npx skills add` — cài được trên 60+ agents theo chuẩn Agent Skills |
| Bản chất | 1 skill planning duy nhất (kèm 5 bản dịch): giữ `task_plan.md`, `findings.md`, `progress.md` trên đĩa để kế hoạch sống sót qua context loss, `/clear`, crash; có hooks auto-inject + completion gate |

---

## 2. Cấu trúc & nội dung repo

- **18 file SKILL.md** = 1 skill EN + 5 bản dịch (ar/de/es/zh/zht) + **12 bản copy sẵn theo từng harness**: `.agents/skills/`, `.codebuddy/`, `.codex/`, `.continue/`, `.cursor/`, `.factory/`, `.gemini/`, `.hermes/`, `.kiro/`, `.mastracode/`, `.opencode/`, `.pi/` — mỗi nơi 1 bản đầy đủ.
- **Định dạng skill** — frontmatter chuẩn + field mở rộng:
  ```yaml
  ---
  name: planning-with-files
  description: "Manus-style persistent file-based planning ... Use when asked to plan out, break down, or organize a multi-step project ..."
  user-invocable: true
  allowed-tools: "Read Write Edit Bash Glob Grep"
  hooks:
    UserPromptSubmit: ...
  ---
  ```
  `user-invocable`/`allowed-tools`/`hooks` là field lạ — Reasonix bỏ qua khi index, không gây lỗi. Hooks (inject-plan.sh) chỉ có tác dụng với harness hỗ trợ hooks; **không hooks thì skill vẫn dùng được thủ công** (có hướng dẫn recovery).
- **Runtime:** script shell `inject-plan.sh` tự chứa trong skill — không cần cài gì thêm (không Python, không CLI riêng).
- **Chất lượng:** benchmark công bố 96.7% pass (29/30), blind A/B 3/3 wins; docs installation + evals đầy đủ.

---

## 3. Đối chiếu với Reasonix

| Khía cạnh | Kết quả | Chi tiết |
| --- | --- | --- |
| Định dạng skill | ✅ Khớp | `<name>/SKILL.md` + frontmatter `name`+`description` đúng chuẩn |
| Thư mục discovery | ✅ **Có sẵn `.agents/skills/`** | Repo ship sẵn bản `.agents/skills/planning-with-files/` — copy nguyên thư mục là Reasonix quét được (đã xác nhận `.agents/skills` trong skills roots) |
| Hỗ trợ chính thức | ⚠️ Không mention "reasonix" | Nhưng thiết kế vendor-neutral theo Agent Skills standard — `.agents` nằm trong danh sách harness được ship sẵn |
| Runtime phụ thuộc | ✅ Nhẹ | Shell script tự chứa; không cần cài thêm |
| Xung đột tên skill | ✅ Không | `planning-with-files` (và `planning-with-files-{ar,de,es,zh,zht}`) — không trùng skill hiện có |
| Trùng lặp chức năng | 🟡 Trùng một phần | Chồng lấn với `planning-and-task-breakdown` của agent-skills; nhưng bổ trợ: kỷ luật file-based persistent (sống qua /clear) khác hẳn planning thuần trong session |
| Môi trường máy này | ✅ Đủ | Chỉ cần shell; mọi máy đều có |

### Luồng hoạt động sau khi cài

1. Copy `.agents/skills/planning-with-files/` vào `<workspace>/.agents/skills/`.
2. Khởi động lại session → Reasonix index được skill (project scope).
3. User nhờ lập kế hoạch việc nhiều bước → agent đọc SKILL.md → tạo `task_plan.md`/`findings.md`/`progress.md` → cập nhật mỗi turn → kế hoạch sống sót khi mất context.
4. (Tùy chọn) hooks auto-inject không hoạt động trên Reasonix — dùng cơ chế recovery thủ công trong skill.

---

## 4. Đánh giá tổng hợp

### Điểm mạnh
- **Đường cài cho Reasonix tốt nhất trong đợt này**: ship sẵn `.agents/skills/` — copy là chạy, không cần installer.
- Nhẹ (markdown + 1 shell script), MIT, không API key, không runtime nặng.
- Giải quyết vấn đề thực tế lớn: context window chết nhưng kế hoạch không chết — bổ trợ tốt cho planning hiện có.
- Maintained tích cực: release v3.10.0, benchmark công bố.

### Điểm yếu / rủi ro
1. **Hooks không chạy trên Reasonix** — mất auto-inject mỗi turn; phải dựa vào cơ chế thủ công của skill (giảm một phần giá trị).
2. Chỉ 1 skill workflow duy nhất — phạm vi hẹp (không phải bộ skill đa năng).
3. Không hỗ trợ reasonix chính thức (phải copy tay).

---

## 5. Kết luận

**✅ ĐÁNG CÀI — khuyến nghị cao. Nhẹ nhất, tương thích nhất với Reasonix trong đợt sàng lọc này (copy `.agents/skills/` là xong), bổ trợ trực tiếp kỷ luật planning file-based.**

### Hướng dẫn cài đặt

```bash
# 1. Copy skill vào project (Reasonix quét .agents/skills):
mkdir -p .agents/skills
cp -r <checkout>/.agents/skills/planning-with-files .agents/skills/

# 2. Kiểm tra + restart session:
reasonix doctor capabilities --json   # → skills có planning-with-files
```

### Phụ lục — kiểm tra đã chạy

- `git clone --depth 1` → đọc `.agents/skills/planning-with-files/SKILL.md`, README, docs/installation.md
- GitHub API: stars/forks/license MIT/activity; releases/latest = v3.10.0
- `reasonix doctor capabilities --json` — xác nhận roots `.agents/skills` + danh sách 34 skill hiện có (không trùng tên)
- grep reasonix toàn repo — 0 kết quả
