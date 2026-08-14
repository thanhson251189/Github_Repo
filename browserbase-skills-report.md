# Báo cáo đánh giá: `browserbase/skills` — Khả năng cài vào Reasonix

- **Repo:** https://github.com/browserbase/skills
- **Ngày đánh giá:** 14/08/2026 · **Phiên bản kiểm tra:** main (skill metadata v1.4.0, push 10/08/2026)
- **Người đánh giá:** Reasonix agent (workspace: `D:\GITHUB\0. CLONE\Github_Repo`)
- **Nguồn:** sàng lọc GitHub đợt 2 — xem [`repo-evaluations-summary.md`](./repo-evaluations-summary.md)

---

## 1. Thông tin chung

| Tiêu chí | Giá trị |
| --- | --- |
| Tên đầy đủ | Browserbase Skills — bộ skill truy cập web/browser chính thức của Browserbase |
| Tác giả | Browserbase (công ty) |
| Giấy phép | ⚠️ **KHÔNG có LICENSE file** (GitHub API: NONE; frontmatter skill ghi "license: MIT" nhưng repo không ship file license) |
| Sao / Fork | ~3.7K stars / 236 forks (14/08/2026) |
| Mức độ hoạt động | Tích cực — push 10/08/2026, 53 issues mở |
| Cài đặt | `npx skills add browserbase/skills` hoặc Claude Code marketplace (`/plugin install browse@browserbase`) |
| Bản chất | 16 skill dùng Browserbase CLI (browse) + Stagehand: browser automation, autobrowse, ui-test, webmcp-gen, fetch, search, cookie-sync, company-research, competitor-analysis, event-prospecting, agent-experience... |

---

## 2. Cấu trúc & nội dung repo

- **16 skill** trong `skills/<name>/SKILL.md` (agent-experience, autobrowse, browser, browser-to-api, browser-trace, browser-use-to-stagehand, company-research, competitor-analysis, cookie-sync, event-prospecting, fetch, functions, safe-browser, search, ui-test, webmcp-gen; kèm 1 file template `<task-name>`).
- **Định dạng skill** — frontmatter chuẩn + `compatibility`:
  ```yaml
  ---
  name: browser
  description: Automate web browser interactions using natural language via CLI commands ...
  compatibility: "Requires the browse CLI (`npm install -g browse`). Remote Browserbase sessions need `BROWSERBASE_API_KEY`. Local mode uses Chrome/Chromium on your machine."
  license: MIT
  allowed-tools: Bash
  ---
  ```
- **Runtime: BẮT BUỘC cài CLI `browse` (npm global) + cần `BROWSERBASE_API_KEY` (dịch vụ trả phí) cho remote mode** — hoặc Chrome local (giảm chức năng: mất CAPTCHA solving, proxies, geo).
- Có `.claude-plugin` marketplace.

---

## 3. Đối chiếu với Reasonix

| Khía cạnh | Kết quả | Chi tiết |
| --- | --- | --- |
| Định dạng skill | ✅ Khớp | `<name>/SKILL.md` + frontmatter `name`+`description` đúng chuẩn |
| Thư mục discovery | ⚠️ Cài gián tiếp | `npx skills add` hoặc copy `skills/<name>/` → `.agents/skills/` |
| Hỗ trợ chính thức | ❌ Không mention "reasonix" | — |
| Runtime phụ thuộc | ⚠️ Nặng | Bắt buộc CLI `browse` + (tùy chọn) API key dịch vụ trả phí Browserbase; local Chrome mode giảm nhiều chức năng |
| Xung đột tên skill | ✅ Không | browser, fetch, search... không trùng skill Reasonix (lưu ý: `search` trùng tên skill search của các repo khác — cài nhiều repo sẽ đụng nhau) |
| Trùng lặp chức năng | 🟡 Trùng một phần | fetch/search ~ web_fetch tool; browser automation ~ browser-testing-with-devtools / chrome-devtools MCP của Reasonix |
| Môi trường máy này | ⚠️ Chưa đủ | Cần cài browse CLI + quyết định API key |

---

## 4. Đánh giá tổng hợp

### Điểm mạnh
- Skill browser automation chất lượng (Stagehand-based, adversarial UI testing, webmcp-gen).
- Có target chuẩn Agent Skills; `.claude-plugin` marketplace.

### Điểm yếu / rủi ro
1. ⚠️ **Không có LICENSE file** — rủi ro pháp lý khi cài/dùng (giống anthropics/skills, vercel-labs/agent-skills).
2. **Gắn dịch vụ trả phí Browserbase** — remote mode cần API key (CAPTCHA solving, proxies, geo chỉ có ở remote); local mode yếu hơn nhiều.
3. Trùng lặp chức năng với chrome-devtools MCP + browser-testing-with-devtools mà Reasonix đã có.
4. Cần cài CLI bổ sung (browse).

---

## 5. Kết luận

**❌ KHÔNG KHUYẾN NGHỊ — vì 3 lý do cộng dồn: không có LICENSE file (rủi ro pháp lý), runtime gắn dịch vụ trả phí Browserbase, và trùng lặp chức năng với chrome-devtools MCP/browser-testing-with-devtools sẵn có của Reasonix. Nếu sau này cần browser automation nâng cao, xem xét lại khi repo bổ sung license.**

### (Không có hướng dẫn cài — không khuyến nghị)

### Phụ lục — kiểm tra đã chạy

- `git clone --depth 1` → đọc `skills/browser/SKILL.md` (compatibility), README (install), `ls` xác nhận KHÔNG có LICENSE
- GitHub API: stars/forks/license=NONE/activity
- `reasonix doctor capabilities --json` — không trùng tên skill (nhưng trùng chức năng chrome-devtools MCP)
- grep reasonix toàn repo — 0 kết quả
