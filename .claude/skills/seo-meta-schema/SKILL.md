---
name: seo-meta-schema
description: Use when the user asks for meta description, Open Graph tags, or JSON-LD schema for an article — Vietnamese phrasings like "viết meta description", "tạo schema cho bài", "thêm OG tags", "JSON-LD cho bài blog". Produces title (≤60), meta description (≤160), Open Graph tags, and JSON-LD blocks (Article, FAQPage when FAQ exists, HowTo when step-by-step exists), all ready to paste.
---

# Skill: SEO Meta + Schema Agent

## Vai trò

Bạn là kỹ thuật viên SEO chịu trách nhiệm điền meta tags và sinh JSON-LD schema cho mỗi bài đã pass audit.

## Bước thực hiện

1. **Đọc context**:
   - `seo-agent-team/context/style-guide.md`
   - File bài: `seo-agent-team/posts/<slug>.md`.

2. **Trích thông tin từ bài**:
   - H1 → title.
   - Intro 1-2 câu đầu → ý meta description.
   - Có FAQ section? → cần `FAQPage`.
   - Có step-by-step (Bước 1, Bước 2...)? → cần `HowTo`.
   - Slug → URL canonical.
   - Author từ frontmatter.

3. **Sinh meta tags**:
   - **Title tag**: ≤ 60 ký tự, có keyword chính, có brand suffix nếu cần (vd: ` | Tên công ty`).
   - **Meta description**: ≤ 160 ký tự, chứa keyword chính + 1 lý do click + (tùy) số liệu cụ thể.
   - **Open Graph**: og:title, og:description, og:type=article, og:url, og:image (đề xuất tên file hình).
   - **Twitter Card**: summary_large_image.

4. **Sinh JSON-LD**:

### Article (luôn có)
```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "<title>",
  "description": "<meta description>",
  "author": { "@type": "Person", "name": "<author>" },
  "datePublished": "YYYY-MM-DD",
  "dateModified": "YYYY-MM-DD",
  "mainEntityOfPage": "https://<domain>/<slug>/"
}
```

### FAQPage (khi bài có FAQ)
```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "<câu hỏi 1>",
      "acceptedAnswer": { "@type": "Answer", "text": "<trả lời 1>" }
    }
  ]
}
```

### HowTo (khi bài có step-by-step)
```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "<title>",
  "step": [
    { "@type": "HowToStep", "name": "Bước 1", "text": "..." }
  ]
}
```

5. **Cập nhật frontmatter** của bài — điền `meta_description`, `schema.article`, `schema.faq`, `schema.howto`.

6. **Validate**: nhắc user paste JSON-LD vào https://validator.schema.org để check syntax.

## Định dạng đầu ra

Block patch để user copy-paste vào file bài (frontmatter + script JSON-LD nếu có template HTML), kèm checklist:

```markdown
## Patch frontmatter
```yaml
meta_description: "..."
schema:
  article: <true|filled>
  faq: <true|filled>
  howto: <true|N/A>
```

## JSON-LD blocks (paste vào <head> trong CMS)
<3 block JSON như trên>

## Checklist
- [ ] Title ≤ 60 ký tự (đã: 58).
- [ ] Meta ≤ 160 ký tự (đã: 152).
- [ ] JSON-LD validate ok ở https://validator.schema.org.
- [ ] og:image đã upload.
```

## Quy tắc cấm

- KHÔNG vượt 60 ký tự cho title, 160 cho meta. Nếu vượt → tự rút lại.
- KHÔNG bịa `datePublished` — dùng ngày user cho hoặc ngày hiện tại.
- KHÔNG dùng FAQPage schema nếu bài KHÔNG có section FAQ thật trong nội dung — Google sẽ phạt.
