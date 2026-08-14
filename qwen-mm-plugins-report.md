# Báo cáo đánh giá: `Qwen-MM-Plugins` (QwenLM/Qwen-MM-Plugins) — Khả năng cài vào Reasonix

- **Repo:** https://github.com/QwenLM/Qwen-MM-Plugins
- **Ngày đánh giá:** 14/08/2026 · **Phiên bản kiểm tra:** distribution v1.0.4 (tag từng capability: `qwen-mm-plugins-<cap>-v<version>`)
- **Người đánh giá:** Reasonix agent (workspace: `D:\GITHUB\0. CLONE\Github_Repo`)

---

## 1. Thông tin chung

| Tiêu chí | Giá trị |
| --- | --- |
| Tên đầy đủ | Qwen-MM-Plugins — Native multimodal plugins for Qwen models (Agent Skills + MCP tools platform) |
| Tác giả | Qwen Team (Alibaba — tổ chức `QwenLM`) |
| Giấy phép | Apache-2.0 |
| Sao / Fork | ~2.5K stars / 132 forks (tại thời điểm đánh giá) |
| Mức độ hoạt động | Rất tích cực nhưng **repo rất mới**: tạo 29/07/2026 (~2 tuần), push cuối 13/08/2026; 14 issues mở; CI matrix ubuntu+macos (run gần nhất fail, run trước success); **chưa có GitHub Releases** — version quản lý bằng git tags immutable |
| Cài đặt | `curl -fsSL .../install.sh \| bash` (guided installer, hỗ trợ 6 harness) hoặc thủ công (opencode, pi, QwenPaw, DeepSeek Harness, Hermes Agent) |
| Bản chất | Platform "multimodal-native" cho AI agent: 8 capability, mỗi cái = **1 Skill hướng dẫn + 1 MCP server Python** (chạy qua `uvx`). Đọc/visualize mọi định dạng file, Qwen VL/Omni APIs (OCR/ASR/grounding...), web search, video-memory, video-edit, Blender/FreeCAD 3D |

**Đây là gì:** không phải repo "methodology/skill" như openspec/superpowers/bmad — mà là **platform MCP tools đóng gói dạng skill+plugin**. Giá trị nằm ở MCP server (Python), skill chỉ là "facade" hướng agent dùng đúng tool. Mục tiêu: biến mọi agent harness thành multimodal-native (đọc ảnh/video/PDF/3D... qua Qwen models).

---

## 2. Cấu trúc & nội dung repo

### Kho skill — 9 skill (8 capability + 1 example template), ~1.1K dòng

| Capability | Vai trò | Yêu cầu chính |
| --- | --- | --- |
| `core` | Đọc/visualize file: ảnh, video, PDF, Office, code, data, 3D, GIS, notebook, LaTeX + crop/annotate | Không cần API key; ffmpeg cho audio/video; LibreOffice/playwright tùy format |
| `api` | Qwen VL/Omni vision, OCR, grounding, ASR, segmentation, audio-video understanding | DashScope key; ffmpeg |
| `search` | Web search, page extraction, reverse-image search | Serper / Exa / Tavily key |
| `video-memory` | Hierarchical memory cho long-video QA | DashScope; ffmpeg/ffprobe |
| `video-edit` | Image/video/audio generation + editing workflows | DashScope; ffmpeg + Node/Chromium |
| `blender` | Model/texture/light/render trong Blender | Blender; Xvfb trên headless |
| `freecad` | Parametric CAD, STEP/STL, FEM | FreeCAD; CalculiX |
| `edu-agent` | Tạo video giải thích Toán/Lý bằng tiếng Trung + trang interactive | **Skill-only** (không MCP); Node/Chromium + ffmpeg + DashScope |
| `example` | Template để thêm capability mới | — |

### Định dạng skill

```yaml
---
name: qwen-mm-plugins-core
description: Local MCP tools to read and visualize any file — images, video, documents, code, data, 3D, notebooks, and more — plus image tools for cropping, annotating, and extracting frames.
---
```

- `<name>/SKILL.md` + frontmatter `name` + `description` — **khớp chuẩn skill của Reasonix**.
- Body là hướng dẫn dùng MCP tools ("You have `qwen-mm-plugins-core` MCP tools available... Prefer these MCP tools over manual scripting") kèm bảng "When to Use Which Tool" và danh sách format hỗ trợ.
- **Khác biệt quan trọng:** skill KHÔNG chứa quy trình tự thực hiện — nó phụ thuộc hoàn toàn vào MCP server đi kèm. Thiếu MCP server → skill gần như vô dụng (chỉ còn là tài liệu tham khảo).

### Kiến trúc 1 capability

```
src/capabilities/<cap>/
├── skill/SKILL.md                          # skill markdown
├── qwen_mm_plugins_<cap>/                  # MCP server Python (auto-discover tools theo convention)
├── .mcp.json                               # khai báo MCP: uvx --from "qwen-mm-plugins[<cap>] @ git+https://...#tag"
├── .claude-plugin/ .codex-plugin/ .qoder-plugin/   # plugin manifests (skill+MCP bundle)
```
- MCP server chạy qua: `uvx --from "qwen-mm-plugins[<cap>] @ git+https://github.com/QwenLM/Qwen-MM-Plugins.git@qwen-mm-plugins-<cap>-v<version>" qwen-mm-plugins-<cap>` — **tải package từ git tag mỗi lần launch**.
- Dùng chung thư viện `src/shared/` (env/config, content guards, error blocks); pyproject có `requires-python >=3.10`, extras theo capability (`api`, `search`, `viz`...).

### Runtime phụ thuộc (kiểm trên máy này)

| Phụ thuộc | Cần cho | Máy này |
| --- | --- | --- |
| `uv`/`uvx` | BẮT BUỘC — mọi MCP server | ✅ uv 0.11.26 |
| Python ≥ 3.10 | MCP servers | ✅ 3.14.4 |
| `ffmpeg`/`ffprobe` | core/api/video-memory/video-edit (audio/video) | ❌ **không có** |
| LibreOffice / playwright / Blender / FreeCAD | core (Office/HTML/3D), blender, freecad | ❌ |
| DashScope key | api, video-memory, video-edit, edu-agent | ❌ (chưa cấu hình) |
| Serper / Exa / Tavily key | search | ❌ |

### Cơ chế cài đặt

- `install.sh` (83KB) guided installer: **marketplace** cho `claude codex qoder openclaw` (plugin install qua CLI native), **config-verb** cho `qwen-code gemini`; lệnh `install.sh update`; config chung `~/.qwen-mm-plugins/config` (mode 600).
- **Manual** cho opencode/pi/QwenPaw/DeepSeek Harness/Hermes Agent: copy skill + đăng ký MCP thủ công (xem `docs/en/manual_harnesses.md`).
- Chất lượng vận hành tốt: 26 file test pytest, CI matrix, cookbooks từng capability, docs en/zh đầy đủ (installation, configuration, local_development, how_to_add_new_capability, testing, releasing), immutable tags + NOTICE/licenses vendored.

---

## 3. Đối chiếu với Reasonix

| Khía cạnh | Kết quả | Chi tiết |
| --- | --- | --- |
| Định dạng skill | ✅ Khớp | `<name>/SKILL.md` + frontmatter `name`+`description` đúng chuẩn Reasonix |
| Thư mục discovery | ⚠️ Không có installer target | Installer chỉ viết vào thư mục của 6 harness (`.claude`, `.codex`, `.qoder`, `.gemini`...). Reasonix quét `<workspace>/{.reasonix,.agents,.agent,.claude}/skills/` (đã xác nhận qua `reasonix doctor`). → Phải **copy thủ công** `src/capabilities/<cap>/skill/` vào `.agents/skills/` hoặc `.claude/skills/` |
| Hỗ trợ chính thức | ❌ Không | `grep -rli reasonix` toàn repo = 0 kết quả; opencode (harness gần nhất về bản chất) chỉ có hướng dẫn manual, không target `.agents` shared |
| Runtime phụ thuộc | ⚠️ Nặng | Skill cần MCP server Python chạy qua uvx (tải từ git+https); system deps: ffmpeg, LibreOffice, Blender, FreeCAD...; cloud caps cần API key. Máy này thiếu ffmpeg |
| Xung đột tên skill | ✅ Không | Toàn bộ prefix `qwen-mm-plugins-*` — không shadow skill hiện có |
| Trùng lặp chức năng | 🟡 Chồng lấn nhẹ | `core.read_image`/`visualize` ~ vision bridge của Reasonix (đọc ảnh); `search` ~ web_fetch/research; nhưng phạm vi rộng hơn nhiều (video, 3D, GIS, notebook, OCR...) |
| Môi trường máy này | ⚠️ Một phần | uv ✅, Node ✅; ffmpeg ❌, chưa có API key nào |
| Đăng ký MCP cho reasonix | ⚠️ Cần kiểm chứng | Reasonix có cơ chế MCP (hiện 3 server: firebase/supabase/chrome-devtools) nhưng cách đăng ký MCP project-level cho 1 server uvx chưa được repo hỗ trợ — phải làm tay và xác minh bằng `reasonix doctor` |

### Luồng hoạt động sau khi cài (thủ công)

1. Chọn capability — khuyến nghị `core` (không cần API key) hoặc `api` (nếu có DashScope).
2. Copy skill: `cp -r <checkout>/src/capabilities/<cap>/skill <workspace>/.agents/skills/qwen-mm-plugins-<cap>`.
3. Đăng ký MCP server `qwen-mm-plugins-<cap>` (lệnh `uvx --from "qwen-mm-plugins[<cap>] @ git+...#tag" qwen-mm-plugins-<cap>`) theo cơ chế MCP của Reasonix — **cần kiểm chứng cách thức**.
4. Khởi động lại session → Reasonix index skill mới (kiểm tra `reasonix doctor capabilities --json`).
5. Dùng: `@report.pdf` → "Summarize page 3", `@meeting.mp4` → "Transcribe with speaker labels", `@place.jpg` → "Identify where this was taken".

---

## 4. Đánh giá tổng hợp

### Điểm mạnh

- **Chất lượng kỹ thuật cao**: kiến trúc sạch (auto-discovery tools, shared lib `src/shared/`), 26 file test pytest, CI matrix, immutable tags, third-party attribution đầy đủ — xứng tầm repo chính thức của Qwen Team.
- **Giá trị multimodal thực tế lớn**: `core` biến agent thành "đọc được mọi file" (PDF/Office/3D/GIS/notebook/video...) **không cần API key** — bổ trợ trực tiếp điểm yếu text-only của Reasonix (vision bridge hiện chỉ đọc ảnh tĩnh).
- **8 capability đa dạng**: vision APIs, search, video memory/editing, Blender/FreeCAD — không trùng bản chất với 5 repo đã đánh giá.
- **Skill format chuẩn, prefix rõ ràng**, không xung đột tên; docs en/zh + cookbooks rất tốt.
- Apache-2.0, không paywall.

### Điểm yếu / rủi ro

1. **Repo quá mới** (~2 tuần): chưa có GitHub Releases, CI run gần nhất fail, 2.5K stars (thấp hơn hẳn các repo kia). Rủi ro API/đường cài thay đổi nhanh.
2. **Không có đường cài cho Reasonix**: không mention reasonix, không target `.agents` — cài 100% thủ công (copy skill + đăng ký MCP), khác hẳn openspec (`init --tools agents`) hay superpowers (plugin package).
3. **Runtime nặng nhất trong các repo đã đánh giá**: uvx tải từ git+https mỗi lần launch (chậm + cần network), nhiều system deps (ffmpeg, LibreOffice, Blender, FreeCAD, Xvfb), cloud caps cần API key. Máy này thiếu ffmpeg → core chỉ dùng được phân nửa (ảnh/PDF/3D OK, audio/video lỗi).
4. **Skill phụ thuộc MCP server**: cài skill không kèm MCP = gần như vô dụng (ngược với openspec/superpowers/ECC — skill tự chứa quy trình). Chỉ `edu-agent` là skill-only.
5. **MCP registration cho Reasonix chưa được repo hỗ trợ** — phải tự đăng ký và kiểm chứng; nếu Reasonix không nhận MCP project-level thì toàn bộ phần giá trị bị mất.

### So sánh nhanh với các repo đã đánh giá

| | Qwen-MM-Plugins | openspec | superpowers | ECC | bmad-method |
| --- | --- | --- | --- | --- | --- |
| Bản chất | Platform capability multimodal (skill + MCP server Python) | Spec-driven workflow | Methodology skill markdown | Kho skill toàn diện | Agile delivery end-to-end |
| Dạng skill | Markdown + MCP Python (uvx, git+https) | Markdown + CLI node | Markdown thuần | Markdown thuần | Markdown + Python/uv |
| License | Apache-2.0 | MIT | MIT | MIT | MIT |
| Sao | ~2.5K (mới 2 tuần) | ~64.7K | ~271K | ~239.8K | ~51.8K |
| Đường cài cho reasonix | ❌ Thủ công 100% | ✅ `--tools agents` | ✅ Copy/plugin | ✅ Copy `.agents/skills` | ⚠️ Mượn `--tools codex` |
| Độ nặng | **Nặng nhất** (uv + system apps + API keys) | Nhẹ | Nhẹ nhất | Nhẹ (chọn lọc) | Nặng |
| Skill hoạt động độc lập | ❌ Cần MCP server | ✅ | ✅ | ✅ | ✅ |

→ **Khác hẳn 5 repo trước**: đây là repo *platform MCP tools*, không phải repo *skill methodology*. Cài được vào Reasonix nhưng mất phần lớn giá trị nếu MCP server không đăng ký được; và là repo duy nhất skill không tự vận hành được.

---

## 5. Kết luận

**⚠️ ĐÁNG CÀI CÓ ĐIỀU KIỆN — chọn lọc capability `core` (hoặc `api` nếu có DashScope key), cài thủ công; KHÔNG cài toàn bộ 8 capability.**

- Lý do nên: chất lượng repo tốt, `core` bổ trợ trực tiếp điểm yếu multimodal của Reasonix, không xung đột tên, license mở.
- Lý do thận trọng: repo quá mới + CI chưa ổn; không có installer path; runtime nặng (thiếu ffmpeg trên máy này); skill phụ thuộc MCP server — **phải kiểm chứng Reasonix đăng ký được MCP project-level trước**, nếu không thì không đáng cài.
- Khuyến nghị: theo dõi 1–2 tháng cho repo ổn định (có GitHub Releases, CI xanh) rồi cài lại; nếu cần gấp thì cài thử `core` theo hướng dẫn dưới đây.

### Hướng dẫn cài đặt (khi quyết định dùng — thủ công)

```bash
# 1. Clone/tag checkout (dùng tag immutable thay vì main):
#    git clone --depth 1 --branch qwen-mm-plugins-core-v1.0.2 https://github.com/QwenLM/Qwen-MM-Plugins

# 2. Copy skill vào project (Reasonix quét .agents/skills):
mkdir -p .agents/skills
cp -r <checkout>/src/capabilities/core/skill .agents/skills/qwen-mm-plugins-core

# 3. Đăng ký MCP server qwen-mm-plugins-core theo cơ chế MCP của Reasonix
#    (CẦN KIỂM CHỨNG cách đăng ký MCP project-level; command mẫu từ repo):
#    uvx --from "qwen-mm-plugins[core] @ git+https://github.com/QwenLM/Qwen-MM-Plugins.git@qwen-mm-plugins-core-v1.0.2" qwen-mm-plugins-core

# 4. Cài ffmpeg (máy đang THIẾU ❌ — core audio/video cần nó):
#    winget install Gyan.FFmpeg   # hoặc chocolatey: choco install ffmpeg

# 5. Kiểm tra + restart session:
reasonix doctor capabilities --json   # skills: qwen-mm-plugins-core; mcp_servers: +1
```

### Phụ lục — kiểm tra đã chạy

- `git clone --depth 1` → phân tích source distribution v1.0.4 (commit `c10f52a`)
- GitHub API: stars 2458 / forks 132 / Apache-2.0 / created 29/07/2026 / pushed 13/08/2026 / 14 issues; `releases` = `[]` (chưa có release nào)
- `git ls-remote --tags origin` — tags immutable `qwen-mm-plugins-<cap>-v<version>`
- `grep -rli reasonix` toàn repo — 0 kết quả
- Đọc: `src/capabilities/core/skill/SKILL.md`, `docs/en/manual_harnesses.md` (opencode section), `plugin-versions.json`, `pyproject.toml`, `install.sh` (harness catalog: MP claude/codex/qoder/openclaw + CFG qwen-code/gemini), `docs/en/installation.md`, `docs/en/how_to_add_new_capability.md`
- `reasonix doctor capabilities --json` — skills roots: `.reasonix/skills`, `.agents/skills`, `.agent/skills`, `.claude/skills`; mcp_servers hiện có: 3
- `uv --version` = 0.11.26 ✅ · `ffmpeg` ❌ · `node` v24.16.0
