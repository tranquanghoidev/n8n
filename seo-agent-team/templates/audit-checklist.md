# Audit Checklist — bộ rule chuẩn cho seo-auditor

> Bộ này là nguồn duy nhất cho `seo-auditor` Skill. Mọi mục có cờ **MUST** là điều kiện cần để bài chuyển sang Bước 5 (Meta + Schema). Mục **SHOULD** là khuyến nghị.

## Nhóm 1 — Cấu trúc heading
- [MUST] Có đúng 1 thẻ H1.
- [MUST] H1 ≤ 60 ký tự.
- [MUST] H1 chứa keyword chính.
- [MUST] Có 3-7 thẻ H2.
- [MUST] H2/H3 không nhảy bậc.
- [SHOULD] Heading không dùng emoji.
- [SHOULD] H2 đầu tiên trong 30% đầu bài chứa keyword phụ.

## Nhóm 2 — Độ dài & cấu trúc đoạn
- [MUST] Tổng độ dài ±15% so với mục tiêu brief.
- [MUST] Mỗi đoạn ≤ 4 câu.
- [SHOULD] Mỗi đoạn ≤ 60 từ.
- [SHOULD] Có ≥2 bullet list trong bài.

## Nhóm 3 — Keyword
- [MUST] Keyword chính trong H1.
- [MUST] Keyword chính trong intro 50 từ đầu.
- [MUST] Keyword chính trong ≥1 H2.
- [MUST] Keyword chính trong slug.
- [MUST] Mật độ keyword chính ∈ [0.8%, 1.5%].
- [MUST] Mỗi keyword phụ xuất hiện ≥1 lần.
- [MUST] Không lặp keyword chính >3 lần liên tiếp trong 1 đoạn.

## Nhóm 4 — Liên kết
- [MUST] 3-5 internal link (cluster) hoặc 5-10 (pillar).
- [MUST] Anchor text mô tả, KHÔNG "tại đây" / "click here" / "xem thêm".
- [MUST] 1-3 external link.
- [SHOULD] External link tới nguồn uy tín (gov, edu, hoặc trang gốc của sản phẩm).

## Nhóm 5 — Hình ảnh & media
- [MUST] Mỗi hình có alt text mô tả ≥5 từ.
- [SHOULD] ≥1 alt text chứa keyword phụ tự nhiên.
- [SHOULD] Tên file hình kebab-case có nghĩa.
- [SHOULD] Hình hero ở vị trí đầu bài.

## Nhóm 6 — FAQ & CTA
- [MUST] Section FAQ với ≥3 câu hỏi.
- [MUST] Mỗi trả lời 2-4 câu.
- [MUST] CTA cuối bài có ≥2 lựa chọn (đọc tiếp + liên hệ).
- [SHOULD] CTA mềm, không dạng "MUA NGAY".

## Nhóm 7 — Frontmatter & schema slot
- [MUST] Frontmatter có: `title`, `slug`, `cluster`, `persona`, `keywords_primary`, `keywords_secondary`, `status`, `created`.
- [MUST] Có slot `meta_description` (đã điền hoặc `[CẦN BỔ SUNG]`).
- [MUST] Có slot `schema.article`, `schema.faq` (đã điền hoặc `[CẦN BỔ SUNG]`).
- [MUST] HTML comment người duyệt cuối file.

## Nhóm 8 — Nội dung & brand voice
- [MUST] Không xuất hiện câu cấm trong `brand-voice.md` ("cách mạng", "đột phá", "đảm bảo top Google", "AI thay thế con người"...).
- [MUST] Không bịa case study / số liệu / tên khách hàng.
- [SHOULD] Mỗi H2 có ≥1 ví dụ cụ thể.
- [SHOULD] Câu chốt mở đầu mỗi H2 là khẳng định ngắn.

## Tính điểm

- Tổng số mục **MUST**: 25 (đếm lại sau khi cập nhật).
- Tổng số mục **SHOULD**: 11.
- **Ngưỡng pass = 100% MUST + ≥60% SHOULD**.
- Bất kỳ MUST nào fail → bài KHÔNG được chuyển bước.

## Định dạng báo cáo

`seo-auditor` xuất ra báo cáo theo định dạng đã chốt trong SKILL.md, lưu vào `seo-agent-team/posts/_audits/<slug>-vN.md`.
