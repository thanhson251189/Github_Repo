# Báo cáo đánh giá: `marketingskills` (coreyhaines31/marketingskills) — Khả năng cài vào Reasonix

- **Repo:** https://github.com/coreyhaines31/marketingskills
- **Ngày đánh giá:** 14/08/2026 · **Phiên bản kiểm tra:** main (có VERSIONS.md)
- **Người đánh giá:** Reasonix agent (workspace: `D:\GITHUB\0. CLONE\Github_Repo`)
- **Nguồn:** sàng lọc GitHub đợt 2 — xem [`repo-evaluations-summary.md`](./repo-evaluations-summary.md)

---

## 1. Thông tin chung

| Tiêu chí | Giá trị |
| --- | --- |
| Tên đầy đủ | Marketing Skills — 49 skill marketing cho AI coding agents |
| Tác giả | Corey Haines (Swipe Files) |
| Giấy phép | MIT |
| Sao / Fork | ~44.2K stars / ~6.9K forks (14/08/2026) |
| Mức độ hoạt động | Tích cực — push cuối 29/07/2026, 93 issues mở |
| Cài đặt | Copy thư mục `skills/` (chuẩn Agent Skills) — works với Claude Code, Codex, Cursor, Windsurf... |
| Bản chất | Bộ skill marketing toàn diện: CRO, copywriting, SEO, ads, analytics, cold-email, launch, pricing, churn-prevention... chia 8 nhóm (Content, Copy, Measurement, Retention, GTM, Growth...) |

---

## 2. Cấu trúc & nội dung repo

- **49 skill** trong `skills/<name>/SKILL.md` (ab-testing, ad-creative, ads, ai-seo, analytics, aso, attribution, churn-prevention, co-marketing, cold-email, community-marketing, competitor-profiling, competitors, content-strategy, copy-editing, copywriting, cro, customer-research, directory-submissions, emails, free-tools, image, influencer-marketing, launch, lead-magnets, marketing-council, marketing-ideas, marketing-loops, marketing-plan, marketing-psychology, offers, onboarding...).
- **Định dạng skill** — frontmatter chuẩn + `metadata.version`:
  ```yaml
  ---
  name: cro
  description: "When the user wants to optimize, improve, or increase conversions on any marketing page or form ... Use even if the user just shares a URL and asks for feedback ..."
  metadata:
    version: 2.0.0
  ---
  ```
- Mỗi skill có mục "Related Skills" — dependency map giữa các skill.
- **Runtime:** markdown thuần; thư mục `tools/` (clis, composio, integrations) là tùy chọn cho tích hợp nâng cao; có `validate-skills.sh` tự kiểm tra format.
- **Cài đặt:** theo README — "Works with Claude Code, OpenAI Codex, Cursor, Windsurf, and any agent that supports the Agent Skills spec"; copy `skills/` là dùng được.

---

## 3. Đối chiếu với Reasonix

| Khía cạnh | Kết quả | Chi tiết |
| --- | --- | --- |
| Định dạng skill | ✅ Khớp | `<name>/SKILL.md` + frontmatter `name`+`description` đúng chuẩn |
| Thư mục discovery | ⚠️ Cài gián tiếp | Copy `skills/<name>/` → `<workspace>/.agents/skills/` |
| Hỗ trợ chính thức | ❌ Không mention "reasonix" | Nhưng công khai theo Agent Skills spec |
| Runtime phụ thuộc | ✅ Nhẹ | Markdown thuần; tools/ tùy chọn |
| Xung đột tên skill | ✅ Không | cro, copywriting, seo... không trùng skill hiện có của Reasonix |
| Trùng lặp chức năng | ✅ Không đáng kể | Reasonix không có skill marketing — bổ sung vùng trống hoàn toàn mới |
| Môi trường máy này | ✅ Đủ | Chỉ cần markdown |

### Luồng hoạt động sau khi cài

1. Chọn skill theo nhu cầu (vd: `cro`, `copywriting`, `launch`, `pricing`).
2. Copy `skills/<tên>/` → `<workspace>/.agents/skills/`.
3. Restart session → index được.
4. User nhờ tối ưu landing page/viết copy/lên kế hoạch launch → agent làm theo quy trình skill.

---

## 4. Đánh giá tổng hợp

### Điểm mạnh
- **49 skill marketing chuyên sâu, có dependency map** — vùng chức năng hoàn toàn mới so với Reasonix hiện tại.
- Markdown thuần, MIT, không runtime, không API key, có script tự validate.
- Tác giả có uy tín (Swipe Files, 44K⭐).

### Điểm yếu / rủi ro
1. Chỉ hữu ích khi workspace làm marketing/growth — không phải nhu cầu chung.
2. 49 skill — cài toàn bộ phình index; nên chọn 5-10 skill theo nhu cầu.
3. Một số skill gắn công cụ bên ngoài (composio, integrations) — cần đọc trước khi dùng.
4. Không có installer cho reasonix (copy tay).

---

## 5. Kết luận

**⚠️ ĐÁNG CÀI CÓ ĐIỀU KIỆN — chỉ khi workspace có nhu cầu marketing/growth: cài CHỌN LỌC 5-10 skill (cro, copywriting, launch, pricing, cold-email, ai-seo...). Sạch, nhẹ, MIT, không xung đột — nhưng phạm vi hẹp.**

### Hướng dẫn cài đặt

```bash
# Chọn skill theo nhu cầu marketing:
for s in cro copywriting launch pricing cold-email ai-seo analytics; do
  cp -r <checkout>/skills/$s .agents/skills/mkt-$s
done
reasonix doctor capabilities --json   # kiểm tra sau khi restart
```

### Phụ lục — kiểm tra đã chạy

- `git clone --depth 1` → đọc `skills/cro/SKILL.md`, README (8 nhóm, Related Skills, validate scripts)
- GitHub API: stars/forks/MIT/activity
- `reasonix doctor capabilities --json` — không trùng tên
- grep reasonix toàn repo — 0 kết quả
