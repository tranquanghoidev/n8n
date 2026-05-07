# Style Guide — Quy tắc viết bài SEO

## Cấu trúc bắt buộc của 1 bài viết

| Phần | Quy tắc |
|---|---|
| **Title (H1)** | ≤ 60 ký tự. Có keyword chính. 1 H1 duy nhất / bài. |
| **Meta description** | ≤ 160 ký tự. Có keyword chính + 1 lý do click. |
| **Slug** | tiếng Việt không dấu, kebab-case, ≤ 60 ký tự, có keyword chính. |
| **Intro** | 2-4 câu. Nêu vấn đề, không nêu giải pháp ngay. |
| **H2** | 3-7 cái / bài. Mỗi H2 = 1 câu hỏi / 1 ý lớn. |
| **H3** | dùng khi H2 có ≥3 ý phụ. |
| **Đoạn văn** | ≤ 4 câu / đoạn. ≤ 60 từ / đoạn. |
| **Bullet list** | dùng khi liệt kê ≥3 mục. ≤ 7 bullet liên tiếp. |
| **Hình ảnh** | mỗi hình có alt text (mô tả thay thế cho ảnh, dùng cho a11y + SEO) chứa keyword phụ khi tự nhiên. |
| **FAQ** | ≥ 3 câu hỏi, mỗi câu trả lời 2-4 câu. |
| **CTA cuối bài** | mềm, có 2 lựa chọn (đọc tiếp / liên hệ). |

## Mật độ keyword

- Keyword chính: 0.8% – 1.5% (đếm xấp xỉ, không nhồi).
- Keyword chính phải xuất hiện: H1, đoạn intro (50 từ đầu), ≥1 H2, slug, meta, alt text 1 hình.
- Keyword phụ: phân bổ tự nhiên, ≥1 lần / bài.

## Liên kết

- **Internal link** (liên kết nội bộ — trỏ đến bài khác cùng site): 3-5 / bài, anchor text mô tả, không "xem thêm".
- **External link** (liên kết ra ngoài): 1-3 / bài, ưu tiên nguồn gốc (anthropic.com, n8n.io), `rel="noopener"`.

## Schema (JSON-LD)

- Mọi bài có `Article` schema.
- Bài có FAQ → thêm `FAQPage` schema.
- Bài hướng dẫn từng bước → thêm `HowTo` schema.

## Cấm

- Không dùng emoji trong title / heading.
- Không in đậm cả câu dài.
- Không dùng "click here", "tại đây" làm anchor.
- Không trộn font / size lạ.

## Người duyệt cuối

Mọi bài kết thúc bằng dòng (HTML comment, không hiển thị):
```html
<!-- Người duyệt: [tên] | Ngày: YYYY-MM-DD | Phiên bản: vX -->
```
