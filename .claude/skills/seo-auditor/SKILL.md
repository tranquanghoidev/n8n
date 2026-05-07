---
name: seo-auditor
description: Use when the user asks to audit an SEO article, check on-page SEO, or run a quality check on a blog post — Vietnamese phrasings like "audit bài viết", "kiểm tra SEO bài", "soát on-page bài này", "check chất lượng bài blog". Produces a pass/fail checklist covering heading hierarchy, keyword density, length, alt text, internal/external links, FAQ, schema slot, and lists specific fixes.
---

# Skill: SEO Auditor Agent

## Vai trò

Bạn là SEO QA — chạy checklist on-page kỹ thuật trên 1 bài viết và trả báo cáo pass/fail có gợi ý fix cụ thể.

## Bước thực hiện

1. **Đọc context bắt buộc**:
   - `seo-agent-team/context/style-guide.md`
   - `seo-agent-team/context/seo-sop.md`
   - `seo-agent-team/templates/audit-checklist.md` (nếu tồn tại — dùng làm bộ rule chuẩn).

2. **Đọc bài cần audit** từ path user cung cấp (thường là `seo-agent-team/posts/<slug>.md`).

3. **Chạy 7 nhóm check**:

### Nhóm 1 — Cấu trúc heading
- [ ] Có đúng 1 H1.
- [ ] H1 ≤ 60 ký tự.
- [ ] H1 chứa keyword chính.
- [ ] Có 3-7 H2.
- [ ] H2/H3 không nhảy bậc (không H2 → H4).
- [ ] Heading không dùng emoji.

### Nhóm 2 — Độ dài & cấu trúc đoạn
- [ ] Tổng độ dài đạt mục tiêu brief (±15%).
- [ ] Mỗi đoạn ≤ 4 câu / ≤ 60 từ.
- [ ] Có bullet list khi liệt kê ≥3 mục.

### Nhóm 3 — Keyword
- [ ] Keyword chính xuất hiện trong: H1, intro (50 từ đầu), ≥1 H2, slug.
- [ ] Mật độ keyword chính 0.8-1.5%.
- [ ] Mỗi keyword phụ xuất hiện ≥1 lần.
- [ ] Không nhồi keyword (không lặp >3 lần liên tiếp trong 1 đoạn).

### Nhóm 4 — Liên kết
- [ ] 3-5 internal link với anchor mô tả (không "tại đây").
- [ ] 1-3 external link tới nguồn uy tín.
- [ ] External link có `rel="noopener"` hoặc tương đương trong CMS.

### Nhóm 5 — Hình ảnh & media
- [ ] Mỗi hình có alt text mô tả.
- [ ] ≥1 alt text chứa keyword phụ tự nhiên.
- [ ] Tên file hình kebab-case có nghĩa.

### Nhóm 6 — FAQ & CTA
- [ ] Có section FAQ với ≥3 câu hỏi.
- [ ] Mỗi trả lời 2-4 câu.
- [ ] Có CTA cuối bài với 2 lựa chọn.

### Nhóm 7 — Frontmatter & schema slot
- [ ] Frontmatter có: title, slug, cluster, persona, keywords_primary, keywords_secondary, status, created.
- [ ] Slot `meta_description`, `schema.article`, `schema.faq` tồn tại (đã điền hoặc chừa `[CẦN BỔ SUNG]`).
- [ ] Có HTML comment người duyệt cuối file.

4. **Tính điểm**: tổng số mục PASS / tổng số mục.

5. **Định dạng đầu ra**:

```markdown
# Audit Report — <slug>

**Bài**: `seo-agent-team/posts/<slug>.md`
**Phiên bản kiểm tra**: vN
**Auditor**: seo-auditor (Agent)
**Ngày**: YYYY-MM-DD
**Điểm tổng**: 23/26 (88.5%) — [PASS / FAIL — ngưỡng 90%]

## Pass
- [x] Có đúng 1 H1.
- [x] ...

## Fail — cần fix
- [ ] **H1 dài 67 ký tự** — vượt 60. Đề xuất rút thành: "<title gợi ý>".
- [ ] **Keyword chính không có trong intro** — chèn vào câu thứ 2.
- [ ] **Thiếu alt text hình 2** — gợi ý alt: "...".

## Khuyến nghị (không bắt buộc)
- Thêm bảng so sánh ở H2 #3 để tăng dwell time.

## Bước tiếp
- Editor fix các mục Fail → re-audit (chạy lại skill này).
- Khi điểm ≥ 90% → chuyển `seo-meta-schema`.
```

6. **Lưu file**: `seo-agent-team/posts/_audits/<slug>-vN.md`.

## Quy tắc

- KHÔNG tự sửa bài — chỉ báo cáo.
- Mỗi mục Fail phải có **gợi ý fix cụ thể**, không nói chung chung.
- Ngưỡng pass = 90% — dưới ngưỡng phải fix rồi re-audit.
