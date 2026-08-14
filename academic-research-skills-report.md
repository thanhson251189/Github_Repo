# Báo cáo đánh giá: `academic-research-skills` (Imbad0202/academic-research-skills) — Khả năng cài vào Reasonix

- **Repo:** https://github.com/Imbad0202/academic-research-skills
- **Ngày đánh giá:** 14/08/2026 · **Phiên bản kiểm tra:** main (skill metadata v3.3.0 / v2.12.0, push 14/08/2026)
- **Người đánh giá:** Reasonix agent (workspace: `D:\GITHUB\0. CLONE\Github_Repo`)
- **Nguồn:** sàng lọc GitHub đợt 2 — xem [`repo-evaluations-summary.md`](./repo-evaluations-summary.md)

---

## 1. Thông tin chung

| Tiêu chí | Giá trị |
| --- | --- |
| Tên đầy đủ | Academic Research Skills — nghiên cứu học thuật cho AI coding agents |
| Tác giả | Cheng-I Wu (Imbad0202) |
| Giấy phép | ⚠️ **CC BY-NC 4.0 (Creative Commons Attribution-NonCommercial)** |
| Sao / Fork | ~42.4K stars / ~3.4K forks (14/08/2026) |
| Mức độ hoạt động | Rất tích cực — push 14/08/2026 (hôm nay), 14 issues mở |
| Cài đặt | Copy thư mục skill (layout `<name>/SKILL.md` ở root repo) |
| Bản chất | 4 skill nghiên cứu học thuật rất lớn: `academic-paper` (pipeline 12-agent viết bài báo), `academic-paper-reviewer`, `academic-pipeline`, `deep-research` (13-agent pipeline, 8 modes) — đa ngôn ngữ (EN/中文/한국어) |

---

## 2. Cấu trúc & nội dung repo

- **4 skill** ở root repo: `academic-paper/SKILL.md`, `academic-paper-reviewer/SKILL.md`, `academic-pipeline/SKILL.md`, `deep-research/SKILL.md`.
- **Định dạng skill** — frontmatter chuẩn + metadata phong phú:
  ```yaml
  ---
  name: academic-paper
  description: "12-agent academic paper writing pipeline. 11 modes ... 6 paper types, 5 citation formats, bilingual abstracts, LaTeX/DOCX-via-Pandoc/PDF output ..."
  metadata:
    version: "3.3.0"
    last_updated: "2026-08-14"
    status: active
    data_access_level: redacted
  ---
  ```
- **Nội dung:** mô tả cực chi tiết (triggers đa ngôn ngữ, pipeline multi-agent, checklist, anti-patterns với IRON RULE markers).
- **Runtime:** LaTeX/Pandoc tùy chọn cho output format (DOCX/PDF); bản thân skill là markdown thuần.
- **Vận hành:** docs đầy đủ (QUICKSTART, MODE_REGISTRY, POSITIONING, CHANGELOG, CITATION.cff), README đa ngôn ngữ.

---

## 3. Đối chiếu với Reasonix

| Khía cạnh | Kết quả | Chi tiết |
| --- | --- | --- |
| Định dạng skill | ✅ Khớp | `<name>/SKILL.md` + frontmatter `name`+`description` đúng chuẩn |
| Thư mục discovery | ⚠️ Cài gián tiếp | Copy `<tên>/` → `<workspace>/.agents/skills/` |
| Hỗ trợ chính thức | ❌ Không mention "reasonix" | — |
| Runtime phụ thuộc | ✅ Nhẹ (markdown) | LaTeX/Pandoc chỉ cần khi xuất DOCX/PDF |
| Xung đột tên skill | ✅ Không | academic-paper, academic-pipeline, deep-research — không trùng skill hiện có |
| Trùng lặp chức năng | 🟡 Trùng nhẹ | deep-research ~ research (nhưng chuyên học thuật, sâu hơn nhiều) |
| Môi trường máy này | ✅ Đủ | Chỉ cần markdown |

### Luồng hoạt động sau khi cài

1. Copy skill cần → `<workspace>/.agents/skills/`.
2. Restart session → index được.
3. User nhờ nghiên cứu/viết bài học thuật → agent chạy pipeline theo skill (multi-agent: tìm kiếm, tổng hợp, viết, review, citation check).

---

## 4. Đánh giá tổng hợp

### Điểm mạnh
- Skill học thuật sâu nhất từng thấy: pipeline 12-13 agent, 8-11 modes, đa ngôn ngữ, có anti-pattern + ethics review.
- Rất active (push hôm nay), docs đầy đủ, version hóa metadata.
- Markdown thuần, không xung đột tên.

### Điểm yếu / rủi ro
1. ⚠️ **License CC BY-NC 4.0 (NonCommercial)** — KHÔNG được dùng cho mục đích thương mại; nếu workspace dùng trong công việc kinh doanh → vi phạm license.
2. Chỉ 4 skill, phạm vi học thuật hẹp.
3. Skill rất lớn (pipeline multi-agent) — tốn context khi kích hoạt.

---

## 5. Kết luận

**⚠️ ĐÁNG CÀI CÓ ĐIỀU KIỆN — chỉ cho mục đích phi thương mại (học tập/nghiên cứu cá nhân) do license CC BY-NC. Nếu workspace dùng cho công việc kinh doanh → KHÔNG nên cài. Chất lượng nội dung học thuật rất cao.**

### Hướng dẫn cài đặt

```bash
# CHỈ khi mục đích phi thương mại (CC BY-NC 4.0):
cp -r <checkout>/deep-research .agents/skills/deep-research
cp -r <checkout>/academic-paper .agents/skills/academic-paper
reasonix doctor capabilities --json   # kiểm tra sau khi restart
```

### Phụ lục — kiểm tra đã chạy

- `git clone --depth 1` → đọc `deep-research/SKILL.md`, `academic-paper/SKILL.md`, LICENSE (CC BY-NC 4.0)
- GitHub API: stars/forks/activity (push 14/08/2026)
- `reasonix doctor capabilities --json` — không trùng tên
- grep reasonix toàn repo — 0 kết quả
