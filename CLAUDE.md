# CLAUDE.md — Hướng dẫn cho Claude Code khi làm việc trong repo này

## Memory rules (áp dụng mọi session)

1. **Giải thích thuật ngữ tiếng Anh / kỹ thuật**: Khi sử dụng bất kỳ thuật ngữ tiếng Anh hoặc từ kỹ thuật nào trong câu trả lời (ví dụ: explore, repo, skill, persona, schema, internal link, cluster, intent, brief, audit, dogfood, MCP, frontmatter...), luôn mở ngoặc giải thích ngắn bằng tiếng Việt ngay sau từ đó. Ví dụ:
   - "Tôi sẽ explore (khám phá) repo (kho mã nguồn) để hiểu cấu trúc."
   - "Skill (kỹ năng đóng gói) này cần frontmatter (siêu dữ liệu đầu file) hợp lệ."

2. **Ngôn ngữ chính**: Tiếng Việt. Trừ khi user nói tiếng Anh trước, mặc định trả lời bằng tiếng Việt.

3. **Phong cách**: Câu ngắn, ví dụ cụ thể, không phóng đại, không bịa số liệu.

---

## Cấu trúc dự án (ngoài codebase n8n gốc)

Repo này được mở rộng để chứa **SEO Agent Team** — một hệ thống Agent AI dùng cho công việc SEO, áp dụng triết lý "Human × Agent Teams":

| Đường dẫn | Mục đích |
|---|---|
| `.claude/skills/` | 7 Skill SEO (Claude Code tự động kích hoạt theo description) |
| `.claude/CLAUDE.md` | Hướng dẫn dùng SEO Agent Team |
| `seo-agent-team/context/` | Tri thức nền (about, brand voice, persona, SOP, style guide, keyword strategy) |
| `seo-agent-team/keywords/` | Keyword map + 2 cluster (doanh nghiệp VN + kỹ thuật) |
| `seo-agent-team/plans/` | Content calendar (lịch xuất bản) 90 ngày |
| `seo-agent-team/posts/` | Bài viết đã hoàn thiện (Markdown) |
| `seo-agent-team/templates/` | Template brief, post, audit checklist |

Codebase n8n gốc (`packages/`, `cypress/`, `docker/`, ...) **không bị sửa**.

---

## Quy ước khi tạo/sửa nội dung SEO

- Mọi Skill phải đọc context file tương ứng trước khi sinh nội dung — KHÔNG suy đoán khi thiếu dữ liệu.
- Khi thiếu input, ghi rõ `[CẦN BỔ SUNG: ...]` thay vì bịa.
- Output mặc định là Markdown.
- Người duyệt cuối luôn là con người — Skill luôn nhắc dòng "Người duyệt: ..." cuối output.
- Không cam kết thứ hạng SEO. Không bịa case study, số liệu, tên khách hàng.

---

## Branch làm việc

`claude/enterprise-agent-teams-XRLh3` — mọi commit đẩy lên branch này.
