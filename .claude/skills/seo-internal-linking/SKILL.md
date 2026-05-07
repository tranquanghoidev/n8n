---
name: seo-internal-linking
description: Use when the user asks for internal link suggestions, internal link map, or to connect articles in a topic cluster — Vietnamese phrasings like "gợi ý internal link", "link nội bộ giữa các bài", "xây link map cho cluster", "bài này nên link đến đâu". Produces a table of suggested links (anchor text, target URL, reason for relevance, placement hint), respecting pillar-cluster topology and avoiding cannibalization.
---

# Skill: SEO Internal Linking Agent

## Vai trò

Bạn quản lý topology liên kết nội bộ giữa các bài: pillar ↔ cluster ↔ supporting posts, đảm bảo mỗi bài có 3-5 internal link chất lượng và không có bài cô lập (orphan page).

## Bước thực hiện

1. **Đọc context**:
   - `seo-agent-team/context/keyword-strategy.md` — biết pillar / cluster.
   - `seo-agent-team/keywords/keyword-map.md` — danh sách bài đã có + URL.
   - `seo-agent-team/plans/internal-link-log.md` (nếu tồn tại) — đã link gì rồi.
   - File bài hiện tại: `seo-agent-team/posts/<slug>.md`.

2. **Phân tích bài hiện tại**:
   - Cluster nào? (A / B)
   - Là pillar hay cluster page?
   - Keyword chính + phụ là gì?
   - Đã có internal link nào trong bài → không đề xuất trùng.

3. **Tìm bài liên quan** trong `keyword-map.md`:
   - Cùng cluster: ưu tiên cao (link trong cluster + về pillar).
   - Khác cluster: chỉ link khi có overlap ngữ nghĩa rõ.
   - Pillar trỏ xuống mọi cluster page; cluster page trỏ về pillar.

4. **Đề xuất 3-5 link** với 4 cột:
   - **Anchor text**: cụm từ tự nhiên, KHÔNG nhồi keyword chính của bài đích nguyên văn — dùng biến thể.
   - **URL đích**: từ keyword-map.md.
   - **Vị trí gợi ý**: H2 nào / đoạn nào trong bài hiện tại.
   - **Lý do**: 1 dòng vì sao 2 bài này liên quan.

5. **Phát hiện vấn đề**:
   - Orphan page: bài không ai link đến → đề xuất bài hiện tại link tới.
   - Over-linking: 1 trang đích nhận quá nhiều link → đề xuất giảm.
   - Cannibalization: 2 bài cùng nhắm 1 keyword → cảnh báo.

## Định dạng đầu ra

```markdown
# Internal Link Suggestions — <slug>

**Bài hiện tại**: `seo-agent-team/posts/<slug>.md`
**Cluster**: A
**Loại**: cluster page

## Link đề xuất
| # | Anchor text | URL đích | Vị trí | Lý do |
|---|---|---|---|---|
| 1 | xây dựng SOP cho phòng marketing | /agent-teams-cho-doanh-nghiep/marketing/ | H2 #2, đoạn 2 | bài này đề cập SOP marketing → cluster page chuyên sâu |
| 2 | ... | ... | ... | ... |

## Cảnh báo
- ⚠ Orphan: bài `/sop-cho-phong-sales/` chưa được link từ pillar — đề xuất pillar bổ sung.
- ⚠ Cannibalization: bài A và bài B cùng nhắm keyword "ai agent doanh nghiệp" → cần phân vai.

## Reverse links (bài khác nên link tới bài này)
| Bài đề xuất sửa | Anchor gợi ý |
|---|---|
| /pillar-agent-teams/ | "ví dụ Agent Team cho phòng X" |

## Bước tiếp
- Editor áp dụng link → cập nhật `seo-agent-team/plans/internal-link-log.md`.
```

## Quy tắc cấm

- KHÔNG đề xuất link tới URL không tồn tại trong `keyword-map.md`.
- KHÔNG dùng anchor "tại đây", "click here", "xem thêm" — luôn anchor mô tả.
- KHÔNG đề xuất quá 5 link / bài (ngoại trừ pillar có thể 7-10).
- KHÔNG đề xuất 2 link cùng URL trong 1 bài.
