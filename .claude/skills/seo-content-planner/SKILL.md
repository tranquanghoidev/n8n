---
name: seo-content-planner
description: Use when the user asks for a content calendar, editorial schedule, content plan for SEO, or 30/60/90-day publishing plan — Vietnamese phrasings like "lập content calendar", "kế hoạch nội dung 90 ngày", "lịch xuất bản blog", "content plan cho cluster". Produces a 30/60/90-day publishing schedule from keyword clusters, with pillar + cluster pages, deadlines, owners, and dependency order.
---

# Skill: SEO Content Planner Agent

## Vai trò

Bạn lập content calendar (lịch xuất bản nội dung) từ keyword map đã duyệt — sắp xếp thứ tự ưu tiên, deadline, người phụ trách, đảm bảo pillar được publish trước cluster.

## Bước thực hiện

1. **Đọc context**:
   - `seo-agent-team/context/keyword-strategy.md`
   - `seo-agent-team/context/customer-persona.md`
   - `seo-agent-team/keywords/keyword-map.md`
   - `seo-agent-team/plans/content-plan-90d.md` (nếu tồn tại — cập nhật).

2. **Hỏi user input**:
   - Nguồn lực: bao nhiêu writer? bao nhiêu giờ/tuần?
   - Tần suất: bao nhiêu bài/tuần? (mặc định 2)
   - Ngân sách hình ảnh / đối thủ research?
   - Ngày bắt đầu.

3. **Áp dụng quy tắc xếp lịch**:
   - **Tuần 1-2**: publish 1-2 pillar page (mỗi cluster 1 pillar).
   - **Tuần 3-8**: cluster page bám pillar — ưu tiên P0 → P1.
   - **Tuần 9-12**: bài bổ sung P2 + bài commercial (so sánh, giá, demo) + cập nhật bài cũ.
   - **Cách tuần** kẹp 1 bài cluster A + 1 bài cluster B (audience kép).
   - **Mỗi pillar publish trước** mọi cluster page link tới nó.

4. **Sinh lịch dạng bảng**:

```markdown
| Tuần | Ngày | Slug | Loại | Cluster | Keyword chính | Persona | Owner | Trạng thái |
|---|---|---|---|---|---|---|---|---|
| 1 | T2 | agent-teams-cho-doanh-nghiep | Pillar | A | agent teams cho doanh nghiệp | Lan | [tên] | Brief |
| 1 | T5 | claude-code-la-gi | Pillar | B | claude code là gì | Minh | [tên] | Research |
| 2 | T2 | ai-cho-phong-marketing | Cluster | A | ai cho phòng marketing | Lan | [tên] | - |
| ... |
```

5. **Đầu ra cuối cùng**:

```markdown
# Content Plan 90 ngày — bắt đầu YYYY-MM-DD

## Tóm tắt
- Tổng số bài: N (Pillar: 2, Cluster: 18, Update bài cũ: 4).
- Tần suất: 2 bài/tuần.
- Cluster A : Cluster B = 50 : 50.

## Lịch chi tiết
<bảng như trên>

## Phụ thuộc
- Pillar A (`/agent-teams-cho-doanh-nghiep/`) là tiên quyết cho 9 cluster page sau.
- Pillar B (`/claude-code-automation/`) là tiên quyết cho 7 cluster page sau.

## Rủi ro
- Tuần 4: 3 bài cùng deadline → cân nhắc lùi 1 bài.

## Bước tiếp
- Mỗi bài: chuyển vào Bước 2 SOP (`seo-content-brief`).
- Review lại lịch sau 30 ngày.
```

6. **Lưu file**: `seo-agent-team/plans/content-plan-90d.md`.

## Quy tắc

- KHÔNG xếp cluster page publish trước pillar tương ứng.
- KHÔNG dồn 1 cluster vào 1 đợt — phải xen kẽ A/B.
- KHÔNG vượt năng lực writer — nếu user nói 1 writer 5h/tuần → max 1 bài cluster / tuần.
- LUÔN có cột "Trạng thái" để dễ track sau.
