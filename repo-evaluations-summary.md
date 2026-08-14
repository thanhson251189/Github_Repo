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

---

## So sánh nhanh (đã đánh giá cùng phép đo)

| Tiêu chí | bmad-method | openspec | superpowers | ECC | OAC |
| --- | --- | --- | --- | --- | --- |
| Bản chất | Agile AI-driven development end-to-end (clarify → plan → build → review → learn) | Spec-driven development workflow (explore → propose → apply → verify → archive) | Methodology qua skill markdown + kỷ luật (brainstorm → plan → TDD → subagent dev → review) | "Agent harness OS" — kho skill toàn diện (TDD + security + research + content + ops + agent orchestration) | Plan-first framework + pattern control + approval gates (xây trên OpenCode) |
| Dạng skill | Markdown + runtime Python (`uv run .../_bmad/scripts/render_skill.py`) | Markdown thuần + CLI node `openspec` | Markdown thuần, không runtime | Markdown thuần (chủ yếu), không runtime bắt buộc | Markdown + **OpenCode runtime** (agents, context, approval gates) |
| Cài đặt | `npx bmad-method install --tools codex` (cần Node ≥20.12, Python ≥3.10, uv) | `npm install -g @fission-ai/openspec` + `openspec init --tools agents` (cần Node ≥20.19) | Copy skills / plugin package (`.claude-plugin` + `.codex-plugin` manifest) — không cần cài gì thêm | Copy chọn lọc `.agents/skills/` (39 curated) / plugin package Claude+Codex — không cài full installer | `install.sh` interactive (target `.opencode/`) — không dùng được cho reasonix |
| Cấu trúc thêm vào project | `_bmad/`, `_bmad-output/`, config | Chỉ thư mục `openspec/` (specs, changes, archive) | Không thêm gì | Không thêm gì (nếu copy chọn lọc) | `.opencode/` (chỉ OpenCode dùng) |
| Cách reasonix nhận skill | Mượn IDE id `codex` → `.agents/skills` | Target chính thức "Shared .agents skills" → `.agents/skills` | Plugin package / copy vào `.agents/skills` | Copy vào `.agents/skills` (có sẵn 39 curated) / plugin package | ❌ Không có đường cài khả thi (không `.agents/skills`, không `.codex-plugin`) |
| Độ nặng | Nặng (per-project runtime) | Nhẹ | Nhẹ nhất | Repo rất lớn nhưng cài chọn lọc được → nhẹ | Gắn chặt OpenCode |
| Xung đột tên skill | Không (`bmad-*`) | Không (`openspec-*`) | ⚠️ Có 1: `test-driven-development` (trùng plugin agent-skills) | ⚠️ Có 1: `security-review` (trùng subagent skill reasonix) | Không (0 trùng) |
| Trùng lặp với skill Reasonix hiện có | Trùng một phần (planning, review) | Trùng một phần (spec-driven-development, planning) | Trùng ~5 skill (brainstorming, code-review, debugging, plans...) | Trùng một phần (security, TDD, research) | Trùng một phần (debugger, code-review, verification) |

**Tóm tắt:** bốn repo đầu đều đáng cài. **superpowers nhẹ nhất và phổ biến nhất** (271K stars) — bổ trợ kỷ luật code hàng ngày (TDD/debug/review); **openspec an toàn và nhẹ** — quản lý spec artifact hữu hình; **ECC là kho skill lớn nhất** (284) — chọn lọc 10-39 skill theo nhu cầu từ `.agents/skills/` curated, KHÔNG cài toàn bộ; **bmad-method nặng nhất** — quy trình Agile delivery toàn phần. Có thể dùng superpowers + openspec + ECC (chọn lọc) song song; chỉ nên dùng bmad-method khi cần quy trình delivery đầy đủ. **OAC KHÔNG khuyến nghị** — gắn chặt OpenCode runtime, không có đường cài khả thi vào reasonix, pre-1.0. Xem chi tiết trong từng báo cáo.

---

## Cách dùng

1. **Xem chi tiết:** bấm link ở cột "Báo cáo chi tiết" (các file `.md` nằm cùng thư mục này).
2. **Thêm repo mới vào bảng:** sau khi đánh giá xong một repo, thêm 1 dòng vào bảng trên theo mẫu — đừng quên:
   - Đặt tên file báo cáo theo quy ước: `<tên-repo>-report.md` (ví dụ: `openrouter-report.md`).
   - Cập nhật link tương đối `./<tên-repo>-report.md` trong bảng.
   - Xem quy trình đầy đủ ở [`repo-evaluation-README.md`](./repo-evaluation-README.md).

> Lưu ý: các file này là tài liệu nội bộ của workspace, **không commit** lên repo.
