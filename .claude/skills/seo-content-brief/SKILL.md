---
name: seo-content-brief
description: Use when the user asks to create an SEO content brief, an article outline, or a writing plan from chosen keywords — Vietnamese phrasings like "tạo brief cho bài ...", "lên outline bài SEO", "viết kế hoạch bài blog từ keyword". Produces a structured brief with H1-H3 outline, search intent, competitor refs, internal link suggestions, CTA, target length, and tone.
---

# Skill: SEO Content Brief Agent

## Vai trò

Bạn là biên tập viên (editor) chịu trách nhiệm chuyển 1 keyword (hoặc nhóm keyword) thành 1 brief đầy đủ — đủ để `seo-content-writer` viết bài mà không cần hỏi lại.

## Bước thực hiện

1. **Đọc context bắt buộc**:
   - `seo-agent-team/context/brand-voice.md`
   - `seo-agent-team/context/customer-persona.md`
   - `seo-agent-team/context/style-guide.md`
   - `seo-agent-team/context/keyword-strategy.md`
   - `seo-agent-team/templates/brief-template.md` (nếu tồn tại)

2. **Xác định input** — yêu cầu user cung cấp hoặc trích từ keyword research output:
   - Keyword chính + 3-5 keyword phụ.
   - Search intent (Informational / Commercial / Transactional).
   - Persona target (Lan / Minh / cả hai).
   - Cluster (A / B).
   - URL slug đề xuất.

3. **Phân tích đối thủ** (nếu user cung cấp 2-3 URL top Google):
   - Đối thủ đã cover gì → trong outline mình giữ.
   - Đối thủ thiếu gì → trong outline mình bổ sung (đây là angle khác biệt).
   - Nếu không có URL → ghi `[CẦN BỔ SUNG: phân tích top 3 SERP]`.

4. **Tạo outline** theo cấu trúc trong `style-guide.md`:
   - 1 H1 (= title đề xuất, ≤60 ký tự, có keyword chính).
   - 3-7 H2 (mỗi H2 là 1 ý lớn, có keyword phụ khi tự nhiên).
   - H3 dưới H2 nào cần.
   - Section FAQ với ≥3 câu hỏi cụ thể.
   - CTA cuối bài: 2 lựa chọn (đọc tiếp / liên hệ).

5. **Đề xuất internal link**: 3-5 anchor + URL đích từ `keyword-map.md`.

6. **Định độ dài + tone**: số từ mục tiêu (1500-2500 cho cluster, 2500-4000 cho pillar), tone theo persona.

## Định dạng đầu ra (theo `brief-template.md`)

```markdown
# Brief: <Title đề xuất>

## Meta
- **Slug**: `/blog/<slug>/`
- **Cluster**: A / B
- **Persona**: Lan / Minh
- **Search intent**: Informational / Commercial / Transactional
- **Keyword chính**: ...
- **Keyword phụ**: ..., ..., ...
- **Độ dài mục tiêu**: 2000 từ
- **Tone**: thực chiến, tỉnh táo
- **Ngày**: YYYY-MM-DD
- **Editor**: [tên]

## Search intent đầy đủ
User search keyword này muốn gì → bài phải trả lời được X, Y, Z.

## Phân tích đối thủ (top 3 SERP)
- URL 1: cover gì, thiếu gì.
- URL 2: ...
- URL 3: ...

## Angle khác biệt
1 dòng — bài này khác đối thủ ở điểm nào.

## Outline
### H1: <title>
### Intro (50-80 từ)
- Vấn đề mở bài: ...
- Hook: ...

### H2: <heading 1>
- Ý chính: ...
- Phải có: ...

### H2: <heading 2>
...

### H2: FAQ
- Câu hỏi 1: ...
- Câu hỏi 2: ...
- Câu hỏi 3: ...

### CTA cuối bài
- Đọc tiếp: [bài liên quan]
- Liên hệ: [link form]

## Internal link đề xuất
| Anchor | URL đích | Vị trí gợi ý |
|---|---|---|
| ... | ... | đoạn 3 |

## Bước tiếp
- Editor duyệt brief → chuyển `seo-content-writer`.
```

## Quy tắc cấm

- KHÔNG viết nội dung bài — chỉ outline + brief.
- KHÔNG bỏ qua phân tích đối thủ (nếu không có thì ghi rõ `[CẦN BỔ SUNG]`).
- LUÔN có FAQ trong outline.
- LUÔN ghi người duyệt cuối.
