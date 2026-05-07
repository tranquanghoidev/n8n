# SEO Agent Team — Hướng dẫn dùng

> Đây là hệ thống Agent SEO chạy trên Claude Code. 7 Skill + 6 context file + bộ template + content plan, áp dụng triết lý "Human × Agent Teams" cho công việc SEO. Audience kép: doanh nghiệp Việt (Cluster A) + người dùng kỹ thuật (Cluster B).

## Cấu trúc

```
.claude/skills/
├── seo-keyword-research/SKILL.md     # B1 — nghiên cứu keyword
├── seo-content-brief/SKILL.md        # B2 — tạo brief
├── seo-content-writer/SKILL.md       # B3 — viết bài
├── seo-auditor/SKILL.md              # B4 — audit on-page
├── seo-meta-schema/SKILL.md          # B5 — meta + JSON-LD
├── seo-internal-linking/SKILL.md     # B6 — gợi ý internal link
└── seo-content-planner/SKILL.md      # Lập calendar (không nằm trong luồng tuyến tính)

seo-agent-team/
├── context/         # 6 file ngữ cảnh (mọi Skill đọc)
├── keywords/        # keyword map + 2 cluster
├── plans/           # content calendar 90 ngày + log
├── posts/           # bài đã viết
└── templates/       # brief, post, audit checklist
```

## Luồng SOP đầy đủ

```
keyword research → brief → write → audit → meta+schema → internal link → publish → đo
```

Đọc chi tiết: `seo-agent-team/context/seo-sop.md`.

## Cách kích hoạt từng Skill

Skill sẽ tự kích hoạt khi user gõ câu chứa từ khoá tương ứng. Ví dụ:

| Câu lệnh user | Skill kích hoạt |
|---|---|
| "Nghiên cứu keyword cho topic AI agent cho marketing" | `seo-keyword-research` |
| "Tạo brief cho bài về MCP server" | `seo-content-brief` |
| "Viết bài blog từ brief này: ..." | `seo-content-writer` |
| "Audit bài `posts/agent-teams-cho-doanh-nghiep.md`" | `seo-auditor` |
| "Tạo meta description + schema cho bài X" | `seo-meta-schema` |
| "Gợi ý internal link cho bài Y" | `seo-internal-linking` |
| "Lập content calendar 90 ngày" | `seo-content-planner` |

## Quy tắc bất di bất dịch (mọi Skill kế thừa)

1. KHÔNG bịa số liệu — thiếu data thì ghi `[CẦN BỔ SUNG: ...]`.
2. KHÔNG cam kết thứ hạng SEO.
3. KHÔNG dùng câu cấm trong `brand-voice.md` ("cách mạng", "đột phá", "AI thay thế con người"...).
4. KHÔNG viết hoặc audit bỏ bước SOP.
5. LUÔN ghi người duyệt cuối ở mỗi output.

## Bước đầu tiên cho user mới

1. Đọc `seo-agent-team/context/about-company.md` + `customer-persona.md` để hiểu định vị.
2. Mở `seo-agent-team/posts/agent-teams-cho-doanh-nghiep.md` xem bài mẫu (dogfood — đã chạy qua toàn bộ pipeline).
3. Mở `seo-agent-team/plans/content-plan-90d.md` xem lịch.
4. Bắt đầu bằng cách gõ: *"Tạo brief cho bài đầu tiên trong content plan"* — Skill `seo-content-brief` sẽ tự kích hoạt.

## Khi cần điều chỉnh hệ thống

- Thay đổi tone/voice → sửa `seo-agent-team/context/brand-voice.md`.
- Thêm persona → `customer-persona.md`.
- Đổi quy tắc on-page → `style-guide.md` + `templates/audit-checklist.md`.
- Thêm pillar/cluster mới → `keyword-strategy.md` + `keywords/keyword-map.md`.
- Đổi luồng SOP → `seo-sop.md`.

Skill **KHÔNG cần sửa** khi context thay đổi — vì Skill chỉ đọc context tại runtime.
