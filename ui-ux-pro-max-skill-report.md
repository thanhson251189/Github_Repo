# Báo cáo đánh giá: `ui-ux-pro-max-skill` (nextlevelbuilder/ui-ux-pro-max-skill) — Khả năng cài vào Reasonix

- **Repo:** https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- **Ngày đánh giá:** 14/08/2026 · **Phiên bản kiểm tra:** skill.json v2.13.0
- **Người đánh giá:** Reasonix agent (workspace: `D:\GITHUB\0. CLONE\Github_Repo`)
- **Nguồn:** sàng lọc GitHub đợt 2 — xem [`repo-evaluations-summary.md`](./repo-evaluations-summary.md)

---

## 1. Thông tin chung

| Tiêu chí | Giá trị |
| --- | --- |
| Tên đầy đủ | UI/UX Pro Max — AI-powered design intelligence (84 UI styles, 192 color palettes, 74 font pairings, 98 UX guidelines, 25 chart types, 22 tech stacks) |
| Tác giả | NextLevelBuilder |
| Giấy phép | MIT |
| Sao / Fork | ~116.5K stars / ~12.5K forks (14/08/2026) |
| Mức độ hoạt động | Rất tích cực — push cuối 13/08/2026, 80 issues, skill.json version tăng đều (v2.13.0) |
| Cài đặt | CLI chính thức: `npm install -g ui-ux-pro-max-cli` + `uipro init --ai <type>` — **hỗ trợ 21 loại agent, trong đó `codex`/`universal` → `.agents/skills/`** |
| Bản chất | "Design intelligence" dưới dạng skill + data cục bộ: agent tự tra cứu style/palette/typography/UX guidelines khi thiết kế UI |

---

## 2. Cấu trúc & nội dung repo

- **7 skill unique** (13 file SKILL.md — có bản trong `.claude/skills/` và `cli/assets/skills/`): `ui-ux-pro-max` (chính), `design`, `design-system`, `brand`, `banner-design`, `slides`, `ui-styling`.
- **Định dạng skill** — frontmatter chuẩn:
  ```yaml
  ---
  name: ui-ux-pro-max
  description: "UI/UX design intelligence for web, mobile, and desktop ... Searchable local data: 79 searchable styles (50 active), 192 product palettes ..., 22 stacks."
  ---
  ```
- **Nội dung:** skill trỏ agent vào dữ liệu local (styles, palettes, font pairings, UX guidelines, GSAP presets, chart types) + hướng dẫn áp dụng theo stack cụ thể.
- **Runtime:** markdown thuần + dữ liệu local; **không cần API key**; không phụ thuộc image generation.
- **Cài đặt:** CLI `uipro init --ai <type>`; mapping đã xác minh trong `cli/src/utils/detect.ts`:
  - `--ai codex` → **`.agents/skills/`** ✅
  - `--ai antigravity` → `.agents/skills/` ✅
  - `--ai universal` → **`.agents/skills/`** ✅
  - còn lại: claude → `.claude`, cursor → `.cursor`, gemini → `.gemini`, opencode → `.opencode`...

---

## 3. Đối chiếu với Reasonix

| Khía cạnh | Kết quả | Chi tiết |
| --- | --- | --- |
| Định dạng skill | ✅ Khớp | `<name>/SKILL.md` + frontmatter `name`+`description` đúng chuẩn |
| Thư mục discovery | ✅ **CLI có target `.agents/skills/` chính thức** | `uipro init --ai codex` hoặc `--ai universal` ghi skill vào `.agents/skills/` — Reasonix quét được ngay (đây là repo duy nhất trong đợt này có installer hỗ trợ .agents) |
| Hỗ trợ chính thức | ⚠️ Không mention "reasonix" | Nhưng target `.agents/skills/` vendor-neutral là thiết kế có chủ đích |
| Runtime phụ thuộc | ✅ Nhẹ | Markdown + data local; CLI chỉ dùng lúc cài, không cần giữ |
| Xung đột tên skill | ✅ Không | ui-ux-pro-max, design, brand, design-system, slides... không trùng skill hiện có |
| Trùng lặp chức năng | 🟡 Trùng một phần | Chồng lấn design-taste-frontend / frontend-ui-engineering — nhưng bổ trợ: kho data design khổng lồ tra cứu được |
| Môi trường máy này | ✅ Đủ | Node sẵn có (npm i -g ui-ux-pro-max-cli) |

### Luồng hoạt động sau khi cài

1. `npm install -g ui-ux-pro-max-cli` + `uipro init --ai universal` (hoặc `--ai codex`) trong project.
2. CLI ghi 7 skill vào `<project>/.agents/skills/`.
3. Restart session → Reasonix index được (project scope).
4. User nhờ thiết kế/đánh giá UI → agent đọc skill → tra cứu style/palette/typography trong data local → áp dụng đúng chuẩn.

---

## 4. Đánh giá tổng hợp

### Điểm mạnh
- **Có installer chính thức target `.agents/skills/`** — repo duy nhất đợt này cài được "gần như out of the box" cho Reasonix.
- Kho design intelligence đồ sộ (data local tra cứu được, không cần API/mạng) — bổ trợ trực tiếp chất lượng UI cho agent.
- MIT, active, skill.json version hóa rõ ràng, 116K⭐.
- Không xung đột tên, không runtime nặng.

### Điểm yếu / rủi ro
1. Cần cài CLI global (npm) — nhẹ hơn openspec nhưng vẫn là bước cài thêm.
2. Trùng lặp chức năng một phần với design-taste-frontend — nên dùng bổ trợ (data + quy trình).
3. Chất lượng dữ liệu phụ thuộc maintainer cập nhật; skill `design`/`design-system` phạm vi rộng — cần đọc trước khi dùng.

---

## 5. Kết luận

**✅ ĐÁNG CÀI — khuyến nghị cao cho workspace làm frontend/UI. Cài bằng CLI chính thức (`uipro init --ai universal` → `.agents/skills/`), không xung đột tên, bổ trợ trực tiếp chất lượng thiết kế. Kết hợp tốt với planning-with-files + mattpocock (chọn lọc).**

### Hướng dẫn cài đặt

```bash
# 1. Cài CLI + init vào project (target .agents/skills — Reasonix quét được):
npm install -g ui-ux-pro-max-cli
cd <project> && uipro init --ai universal    # hoặc: uipro init --ai codex

# 2. Kiểm tra + restart session:
reasonix doctor capabilities --json   # → skills có ui-ux-pro-max, design, brand...
# KHÔNG dùng --ai claude/cursor/gemini/opencode (Reasonix không quét các thư mục đó)
```

### Phụ lục — kiểm tra đã chạy

- `git clone --depth 1` → đọc `.claude/skills/ui-ux-pro-max/SKILL.md`, `skill.json`, `cli/src/utils/detect.ts` (mapping AI types → thư mục), README install
- GitHub API: stars/forks/MIT/activity
- `reasonix doctor capabilities --json` — không trùng tên; roots `.agents/skills` hợp lệ
- grep reasonix toàn repo — 0 kết quả
