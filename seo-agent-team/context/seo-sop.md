# SOP — Standard Operating Procedure cho SEO Agent Team

SOP (quy trình thao tác chuẩn) end-to-end từ ý tưởng → bài viết được publish → đo hiệu quả. Mỗi bước ghi rõ Agent phụ trách và đầu ra mong đợi.

## Bước 1 — Keyword Research

- **Agent**: `seo-keyword-research`
- **Input**: topic seed, ngôn ngữ, persona target, cluster (A/B).
- **Output**: bảng keyword (chính + phụ + LSI), volume ước lượng, intent, độ khó (1-5), đề xuất cluster.
- **File lưu**: `seo-agent-team/keywords/<cluster>-<topic>.md`.
- **Người duyệt**: Marketing Lead.

## Bước 2 — Content Brief

- **Agent**: `seo-content-brief`
- **Input**: keyword chính + phụ, persona, mục tiêu (informational/commercial/transactional).
- **Output**: brief gồm outline H1-H3, search intent, đối thủ tham khảo, CTA, internal link gợi ý, độ dài mục tiêu, tone.
- **File lưu**: dùng `seo-agent-team/templates/brief-template.md`, lưu vào `seo-agent-team/posts/_briefs/<slug>.md`.
- **Người duyệt**: Editor.

## Bước 3 — Viết bài

- **Agent**: `seo-content-writer`
- **Input**: brief đã duyệt + context files (brand voice, persona, style guide).
- **Output**: bản nháp Markdown đầy đủ — H1, intro, H2/H3, FAQ, CTA. Slot cho meta + schema chừa rỗng.
- **File lưu**: `seo-agent-team/posts/<slug>.md` (status frontmatter: `draft`).
- **Người duyệt**: Editor + Brand Lead.

## Bước 4 — Audit on-page

- **Agent**: `seo-auditor`
- **Input**: bản nháp + style-guide.md + audit-checklist.md.
- **Output**: checklist pass/fail (heading hierarchy, mật độ keyword, độ dài, alt text, link nội/ngoại, FAQ, schema slot), gợi ý fix.
- **File lưu**: comment block ở cuối bài hoặc file riêng `seo-agent-team/posts/_audits/<slug>-vN.md`.
- **Người duyệt**: SEO Lead. Bài chỉ chuyển bước 5 khi đạt ≥90% checklist.

## Bước 5 — Meta + Schema

- **Agent**: `seo-meta-schema`
- **Input**: bài đã pass audit.
- **Output**: title (≤60), meta description (≤160), Open Graph tags, JSON-LD `Article` (+ `FAQPage` nếu có FAQ, + `HowTo` nếu có quy trình từng bước).
- **File lưu**: chèn vào frontmatter của file `<slug>.md`.

## Bước 6 — Internal Linking

- **Agent**: `seo-internal-linking`
- **Input**: bài hiện tại + keyword-map.md + danh sách bài đã publish.
- **Output**: bảng đề xuất 3-5 internal link (anchor + URL đích + lý do). User chọn áp dụng.
- **File lưu**: cập nhật trực tiếp vào bài + ghi log vào `seo-agent-team/plans/internal-link-log.md`.

## Bước 7 — Publish + Đo

- **Manual** (con người): publish lên CMS, submit URL vào Google Search Console.
- **Đo** sau 7/30/90 ngày: impression, click, position, CTR, time on page, conversion (nếu có).
- **File lưu**: `seo-agent-team/plans/performance-log.md` — bảng theo dõi mọi bài.
- **Trigger**: nếu bài không có click sau 30 ngày → quay lại bước 2 (refresh brief), bước 3 (viết lại).

---

## Quy tắc xuyên suốt

1. **Không nhảy bước**. Một bài không thể từ Brief → Publish bỏ qua Audit.
2. **Mỗi bước có người duyệt**. Agent không tự chuyển trạng thái sang bước sau.
3. **Mọi output có timestamp + version**.
4. **Không bịa số liệu**. Volume keyword, độ khó nếu chưa có nguồn thật → ghi `[CẦN BỔ SUNG: số liệu Ahrefs/SEMrush]`.
