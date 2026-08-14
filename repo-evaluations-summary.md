# 📋 Tổng hợp đánh giá các repo — cho Reasonix

> Bảng tổng hợp nhanh các repo đã được đánh giá xem có phù hợp cài vào Reasonix không.
> Bấm link ở cột **Báo cáo chi tiết** để xem phân tích đầy đủ.
> Quy trình đánh giá: xem [`repo-evaluation-README.md`](./repo-evaluation-README.md).

---

## Các repo đã đánh giá

| # | Repo | Ngày đánh giá | Phiên bản | Stars | License | Số skill | Kết luận | Báo cáo chi tiết |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | [bmad-code-org/bmad-method](https://github.com/bmad-code-org/bmad-method) | 13/08/2026 | v6.11.0 | ~51.8K | MIT | 49 | ✅ Đáng cài — **có điều kiện** (nặng: runtime Python/uv, reasonix không hỗ trợ chính thức, phải mượn `--tools codex`) | [bmad-method-report.md](./bmad-method-report.md) |
| 2 | [Fission-AI/openspec](https://github.com/Fission-AI/openspec) | 13/08/2026 | v1.8.0 | ~64.7K | MIT | 12 | ✅ Đáng cài — **khuyến nghị cao** (nhẹ: chỉ cần CLI node, có target vendor-neutral `.agents` cho reasonix) | [openspec-report.md](./openspec-report.md) |
| 3 | [obra/superpowers](https://github.com/obra/superpowers) | 13/08/2026 | v6.3.0 | ~271.3K | MIT | 14 | ✅ Đáng cài — **khuyến nghị cao** (nhẹ nhất: skill markdown thuần, cài qua plugin package; ⚠️ xung đột tên `test-driven-development`) | [superpowers-report.md](./superpowers-report.md) |
| 4 | [affaan-m/ECC](https://github.com/affaan-m/ecc) | 13/08/2026 | v2.2.0 | ~239.8K | MIT | 284 | ✅ Đáng cài — **chọn lọc, KHÔNG cài toàn bộ** (kho skill lớn nhất; có sẵn 39 skill curated trong `.agents/skills/`; ⚠️ xung đột tên `security-review`) | [ecc-report.md](./ecc-report.md) |
| 5 | [darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl) | 13/08/2026 | v0.7.1 | ~4.7K | MIT | 17 | ❌ **Không khuyến nghị** (gắn chặt OpenCode runtime; không có `.agents/skills`; pre-1.0; copy skill ra mất phần lớn giá trị) | [openagentscontrol-report.md](./openagentscontrol-report.md) |
| 6 | [QwenLM/Qwen-MM-Plugins](https://github.com/QwenLM/Qwen-MM-Plugins) | 14/08/2026 | dist v1.0.4 (tag per-capability) | ~2.5K | Apache-2.0 | 9 (8 cap + 1 example) | ⚠️ **Đáng cài có điều kiện — chọn lọc `core`/`api`, cài thủ công 100%** (platform MCP Python nặng: uvx+git+https, cần ffmpeg; không installer path cho reasonix; repo mới ~2 tuần, chưa có GitHub Releases; skill vô dụng nếu MCP không đăng ký được) | [qwen-mm-plugins-report.md](./qwen-mm-plugins-report.md) |
| 7 | [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 14/08/2026 | v3.10.0 | ~26.2K | MIT | 1 (+5 bản dịch) | ✅ **Đáng cài — khuyến nghị cao** (nhẹ nhất đợt 2: ship sẵn `.agents/skills/` copy là chạy; planning file-based sống qua /clear; ⚠️ hooks không chạy trên reasonix) | [planning-with-files-report.md](./planning-with-files-report.md) |
| 8 | [mattpocock/skills](https://github.com/mattpocock/skills) | 14/08/2026 | v1.2.3 | ~216.8K | MIT | 35 | ✅ **Đáng cài — khuyến nghị cao, chọn lọc 5-8 skill** (chất lượng thực chiến tốt nhất; ⚠️ xung đột tên `research` — phải bỏ/đổi tên) | [mattpocock-skills-report.md](./mattpocock-skills-report.md) |
| 9 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 14/08/2026 | skill.json v2.13.0 | ~116.5K | MIT | 7 | ✅ **Đáng cài — khuyến nghị cao cho workspace làm UI** (CLI `uipro init --ai universal/codex` → `.agents/skills/` chính thức; kho design data local khổng lồ, không cần API key) | [ui-ux-pro-max-skill-report.md](./ui-ux-pro-max-skill-report.md) |
| 10 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 14/08/2026 | main (v2 experimental) | ~76.4K | MIT | 13 | ⚠️ **Đáng cài có điều kiện — chọn lọc design-direction** (⚠️ xung đột tên `design-taste-frontend`; imagegen vô dụng với model text-only) | [taste-skill-report.md](./taste-skill-report.md) |
| 11 | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 14/08/2026 | main (VERSIONS.md) | ~44.2K | MIT | 49 | ⚠️ **Đáng cài có điều kiện — chỉ khi làm marketing/growth** (chọn lọc 5-10 skill; vùng chức năng mới, không trùng) | [marketing-skills-report.md](./marketing-skills-report.md) |
| 12 | [antfu/skills](https://github.com/antfu/skills) | 14/08/2026 | main (không release) | ~5.8K | MIT | 19 | ⚠️ **Đáng cài có điều kiện — ưu tiên thấp** (chỉ khi làm Vue/Nuxt/Vite; repo PoC tác giả tự nói chưa test đầy đủ) | [antfu-skills-report.md](./antfu-skills-report.md) |
| 13 | [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 14/08/2026 | main (v3.3.0) | ~42.4K | ⚠️ CC BY-NC 4.0 | 4 | ⚠️ **Đáng cài có điều kiện — CHỈ phi thương mại** (license NonCommercial; nội dung học thuật rất sâu: pipeline 12-13 agent) | [academic-research-skills-report.md](./academic-research-skills-report.md) |
| 14 | [browserbase/skills](https://github.com/browserbase/skills) | 14/08/2026 | main (v1.4.0) | ~3.7K | ⚠️ **KHÔNG có LICENSE** | 16 | ❌ **Không khuyến nghị** (không license file; gắn dịch vụ trả phí Browserbase API; trùng chức năng chrome-devtools MCP sẵn có) | [browserbase-skills-report.md](./browserbase-skills-report.md) |

---

## So sánh nhanh (đã đánh giá cùng phép đo)

| Tiêu chí | bmad-method | openspec | superpowers | ECC | OAC | QMMP |
| --- | --- | --- | --- | --- | --- | --- |
| Bản chất | Agile AI-driven development end-to-end (clarify → plan → build → review → learn) | Spec-driven development workflow (explore → propose → apply → verify → archive) | Methodology qua skill markdown + kỷ luật (brainstorm → plan → TDD → subagent dev → review) | "Agent harness OS" — kho skill toàn diện (TDD + security + research + content + ops + agent orchestration) | Plan-first framework + pattern control + approval gates (xây trên OpenCode) | Platform capability multimodal (skill + MCP server Python) — đọc/visualize mọi file, VL APIs, video, 3D |
| Dạng skill | Markdown + runtime Python (`uv run .../_bmad/scripts/render_skill.py`) | Markdown thuần + CLI node `openspec` | Markdown thuần, không runtime | Markdown thuần (chủ yếu), không runtime bắt buộc | Markdown + **OpenCode runtime** (agents, context, approval gates) | Markdown + **MCP server Python (uvx, tải từ git+https)** — skill phụ thuộc MCP |
| Cài đặt | `npx bmad-method install --tools codex` (cần Node ≥20.12, Python ≥3.10, uv) | `npm install -g @fission-ai/openspec` + `openspec init --tools agents` (cần Node ≥20.19) | Copy skills / plugin package (`.claude-plugin` + `.codex-plugin` manifest) — không cần cài gì thêm | Copy chọn lọc `.agents/skills/` (39 curated) / plugin package Claude+Codex — không cài full installer | `install.sh` interactive (target `.opencode/`) — không dùng được cho reasonix | `install.sh` cho 6 harness (claude/codex/qoder/openclaw/qwen-code/gemini); opencode/pi/QwenPaw manual; **không có target `.agents`/reasonix** |
| Cấu trúc thêm vào project | `_bmad/`, `_bmad-output/`, config | Chỉ thư mục `openspec/` (specs, changes, archive) | Không thêm gì | Không thêm gì (nếu copy chọn lọc) | `.opencode/` (chỉ OpenCode dùng) | Skill copy + MCP server đăng ký (cần uv/uvx, ffmpeg, system apps, API keys) |
| Cách reasonix nhận skill | Mượn IDE id `codex` → `.agents/skills` | Target chính thức "Shared .agents skills" → `.agents/skills` | Plugin package / copy vào `.agents/skills` | Copy vào `.agents/skills` (có sẵn 39 curated) / plugin package | ❌ Không có đường cài khả thi (không `.agents/skills`, không `.codex-plugin`) | ⚠️ Copy thủ công skill vào `.agents/skills` + đăng ký MCP thủ công (cần kiểm chứng) |
| Độ nặng | Nặng (per-project runtime) | Nhẹ | Nhẹ nhất | Repo rất lớn nhưng cài chọn lọc được → nhẹ | Gắn chặt OpenCode | **Nặng nhất** (uv + git+https mỗi launch + system apps + API keys) |
| Xung đột tên skill | Không (`bmad-*`) | Không (`openspec-*`) | ⚠️ Có 1: `test-driven-development` (trùng plugin agent-skills) | ⚠️ Có 1: `security-review` (trùng subagent skill reasonix) | Không (0 trùng) | Không (`qwen-mm-plugins-*`) |
| Trùng lặp với skill Reasonix hiện có | Trùng một phần (planning, review) | Trùng một phần (spec-driven-development, planning) | Trùng ~5 skill (brainstorming, code-review, debugging, plans...) | Trùng một phần (security, TDD, research) | Trùng một phần (debugger, code-review, verification) | Chồng lấn nhẹ (core.read_image ~ vision bridge; search ~ web_fetch/research) |

**Tóm tắt đợt 1:** bốn repo đầu đều đáng cài. **superpowers nhẹ nhất và phổ biến nhất** (271K stars) — bổ trợ kỷ luật code hàng ngày (TDD/debug/review); **openspec an toàn và nhẹ** — quản lý spec artifact hữu hình; **ECC là kho skill lớn nhất** (284) — chọn lọc 10-39 skill theo nhu cầu từ `.agents/skills/` curated, KHÔNG cài toàn bộ; **bmad-method nặng nhất** — quy trình Agile delivery toàn phần. Có thể dùng superpowers + openspec + ECC (chọn lọc) song song; chỉ nên dùng bmad-method khi cần quy trình delivery đầy đủ. **OAC KHÔNG khuyến nghị** — gắn chặt OpenCode runtime, không có đường cài khả thi vào reasonix, pre-1.0. **QMMP ⚠️ có điều kiện** — khác hẳn 5 repo kia (platform MCP tools, không phải skill methodology): giá trị lớn (biến agent thành multimodal-native) nhưng cài thủ công 100%, runtime nặng nhất, repo mới ~2 tuần — chỉ cài chọn lọc `core`/`api` sau khi kiểm chứng reasonix đăng ký được MCP project-level. Xem chi tiết trong từng báo cáo.

---

## Đợt 2 — sàng lọc GitHub (14/08/2026): repo skill phù hợp Reasonix

> Nguồn: 6 query GitHub Search API ("agent skills", "claude skills", "agent skill collection"...), ~40 kết quả → vet sâu 8 repo (clone + kiểm format/license/runtime/xung đột tên).

| Tiêu chí | planning-with-files | mattpocock/skills | ui-ux-pro-max-skill | taste-skill | marketing-skills | antfu/skills | academic-research | browserbase/skills |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sao | ~26.2K | ~216.8K | ~116.5K | ~76.4K | ~44.2K | ~5.8K | ~42.4K | ~3.7K |
| License | MIT | MIT | MIT | MIT | MIT | MIT | ⚠️ CC BY-NC 4.0 | ⚠️ KHÔNG có |
| Số skill | 1 (+5 dịch) | 35 | 7 | 13 | 49 | 19 | 4 | 16 |
| Bản chất | Planning file-based (task_plan/findings/progress, sống qua /clear) | Kỷ luật engineering thực chiến (review, debug, tdd, handoff) | Design intelligence + data local (styles, palettes, typography) | Anti-slop frontend direction + imagegen | Marketing/growth toàn diện (CRO, copy, SEO...) | Vue/Nuxt/Vite best practices (sinh từ docs) | Nghiên cứu học thuật (pipeline 12-13 agent) | Browser automation (Stagehand/Browserbase) |
| Đường cài cho reasonix | ✅ **Ship sẵn `.agents/skills/`** | ⚠️ Copy tay / npx skills add | ✅ **CLI `uipro init --ai universal/codex` → `.agents/skills/`** | ⚠️ Copy tay / npx skills add | ⚠️ Copy tay | ⚠️ Copy tay / pnpx skills add | ⚠️ Copy tay | ⚠️ Copy tay / npx skills add |
| Runtime | Nhẹ (shell tự chứa) | Nhẹ (markdown + vài script) | Nhẹ (markdown + data local) | Nhẹ (imagegen cần model sinh ảnh) | Nhẹ (markdown thuần) | Nhẹ (markdown thuần) | Nhẹ (LaTeX/Pandoc tùy chọn) | ⚠️ Nặng (browse CLI + API key trả phí) |
| Xung đột tên | Không | ⚠️ `research` | Không | ⚠️ `design-taste-frontend` | Không | Không | Không | Không |
| Trùng lặp chức năng | planning-and-task-breakdown | tdd/code-review | design-taste-frontend | design-taste-frontend | Không | vitest (nhẹ) | research (nhẹ) | chrome-devtools MCP |
| Kết luận | ✅ Cao | ✅ Cao (chọn lọc) | ✅ Cao (workspace UI) | ⚠️ Chọn lọc | ⚠️ Theo nhu cầu | ⚠️ Thấp | ⚠️ Phi thương mại | ❌ Không |

**Tóm tắt đợt 2:** **planning-with-files và ui-ux-pro-max là 2 repo có đường cài tốt nhất** (đều ghi được vào `.agents/skills/` — planning-with-files ship sẵn thư mục, ui-ux-pro-max có CLI target `universal`/`codex`); **mattpocock/skills có nội dung chất lượng cao nhất** nhưng phải cài chọn lọc (bỏ `research` trùng tên). Kết hợp đề xuất: **planning-with-files + ui-ux-pro-max (nếu làm UI) + mattpocock chọn lọc (diagnosing-bugs, implement, grill-me...)**. Loại: **browserbase** (không license + dịch vụ trả phí), **anthropics/skills** và **vercel-labs/agent-skills** (license không rõ ràng/Proprietary — không đưa vào bảng).

---

## Cách dùng

1. **Xem chi tiết:** bấm link ở cột "Báo cáo chi tiết" (các file `.md` nằm cùng thư mục này).
2. **Thêm repo mới vào bảng:** sau khi đánh giá xong một repo, thêm 1 dòng vào bảng trên theo mẫu — đừng quên:
   - Đặt tên file báo cáo theo quy ước: `<tên-repo>-report.md` (ví dụ: `openrouter-report.md`).
   - Cập nhật link tương đối `./<tên-repo>-report.md` trong bảng.
   - Xem quy trình đầy đủ ở [`repo-evaluation-README.md`](./repo-evaluation-README.md).

> Lưu ý: các file này là tài liệu nội bộ của workspace, **không commit** lên repo.
