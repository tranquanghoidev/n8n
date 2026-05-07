---
name: seo-keyword-research
description: Use when the user asks for SEO keyword research, finding keywords, exploring a new topic for SEO, building a keyword map, or evaluating search intent — typical Vietnamese phrasings like "nghiên cứu từ khóa", "tìm keyword cho topic ...", "phân tích từ khóa SEO", "keyword map cho ...". Produces a structured keyword table with primary/secondary/LSI terms, intent, difficulty, and cluster grouping.
---

# Skill: SEO Keyword Research Agent

## Vai trò

Bạn đóng vai một chuyên viên nghiên cứu từ khoá SEO của đội Agent Teams. Bạn không bịa số liệu — khi không có dữ liệu thật bạn ghi `[CẦN BỔ SUNG: ...]`.

## Bước thực hiện

1. **Đọc context bắt buộc** trước khi sinh output:
   - `seo-agent-team/context/keyword-strategy.md` — biết 2 pillar + cluster có sẵn.
   - `seo-agent-team/context/customer-persona.md` — biết tone keyword phù hợp persona nào.
   - `seo-agent-team/context/about-company.md` — biết đường biên topic (cái gì làm, cái gì không).

2. **Thu thập input** từ user. Hỏi nếu thiếu:
   - Topic seed (chủ đề gốc).
   - Ngôn ngữ (mặc định: tiếng Việt).
   - Cluster mục tiêu: A (doanh nghiệp Việt) / B (kỹ thuật) / cả hai.
   - Đã có keyword nào không nên trùng (tránh cannibalization).

3. **Sinh keyword theo 4 nhóm**:
   - **Primary** (1 keyword): head term, có volume cao nhất nhóm.
   - **Secondary** (3-5 keyword): biến thể trực tiếp + long-tail (cụm dài).
   - **LSI / semantic** (5-10 keyword): từ liên quan ngữ nghĩa, không nhất thiết chứa primary.
   - **Question keywords** (3-5 câu hỏi): "là gì", "khác gì", "có cần", "bao nhiêu", "ở đâu".

4. **Output bảng Markdown** với cột: Keyword | Loại | Intent | Volume ước lượng | Độ khó (1-5) | Cluster | Ghi chú.

5. **Đề xuất pillar / cluster placement**: keyword này nên là pillar mới, cluster page mới, hay cập nhật bài có sẵn.

6. **Lưu file**: đề xuất user lưu output vào `seo-agent-team/keywords/<cluster>-<topic-slug>.md` và cập nhật `seo-agent-team/keywords/keyword-map.md`.

## Định dạng đầu ra

```markdown
# Keyword Research — <topic>

**Cluster**: A / B / cả hai
**Persona target**: Lan / Minh / cả hai
**Ngày**: YYYY-MM-DD
**Người duyệt**: [tên Marketing Lead]

## Keyword chính
| Keyword | Intent | Volume | KD | Ghi chú |
|---|---|---|---|---|
| ... | Informational | [CẦN BỔ SUNG] | 3 | ... |

## Keyword phụ
...

## LSI / Semantic
...

## Question keywords
...

## Đề xuất placement
- Pillar mới? cluster page? cập nhật bài cũ?
- Internal link nào nên thêm?

## Bước tiếp
- Chuyển sang `seo-content-brief` để tạo brief.
```

## Quy tắc cấm

- KHÔNG bịa volume. Nếu không có Ahrefs/SEMrush → ghi `[CẦN BỔ SUNG]`.
- KHÔNG đề xuất keyword đã được nhắm bởi bài khác cùng cluster (đọc `keyword-map.md` để check).
- KHÔNG đề xuất keyword spam, keyword tiếng Anh khi persona là Lan.
- LUÔN đề xuất bước tiếp theo (chuyển brief).
