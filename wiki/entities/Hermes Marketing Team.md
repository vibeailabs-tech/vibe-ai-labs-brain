---
type: entity
title: "Hermes Marketing Team"
created: 2026-12-18
updated: 2026-12-18
tags:
  - entity
  - product
status: developing
entity_type: product
role: "Phòng marketing AI và trợ lí trên Hermes Agent"
related:
  - "[[wiki/systems/Sản xuất|Sản xuất]]"
  - "[[wiki/concepts/Human in the loop|Human in the loop]]"
sources:
  - "[[wiki/sources/Kiến trúc Hermes|Kiến trúc Hermes]]"
---

# Hermes Marketing Team

Sản phẩm của [[wiki/entities/Vibe AI Labs|Vibe AI Labs]]. Mệnh đề duyệt: [[wiki/claims/Sổ mệnh đề#C10|C10]].

Khách nhắn Telegram cho `tro-ly`. `tro-ly` giao `mkt-lead`. `mkt-lead` chia Kanban và không tự viết nội dung. `mkt-brand` là profile duy nhất được ghi `brand.md`.

| Profile | Việc nguồn gán |
|---|---|
| tro-ly | Cổng việc |
| mkt-lead | Định tuyến |
| mkt-brand | Brand, một người ghi brand.md |
| mkt-research | Thị trường, đối thủ, từ khoá |
| mkt-strategy | 90 ngày, brief, lịch, offer, CRO |
| mkt-content | Blog, web, case study, SEO |
| mkt-social | Social, community, PR |
| mkt-creative | Video, brief, deck |
| mkt-ads | Meta, Google, TikTok |
| mkt-growth | Email, outreach, sales |
| mkt-analyst | Báo cáo, ROI |

Dữ liệu khách không nằm trong repo. Workspace mặc định nguồn ghi là `~/marketing-workspace`.

Bản `general-service` từng nằm trong cây Hermes để đối chiếu Claude Code. Đã gỡ vì trùng `06_AI-Tools/01_AI-Agents/general-service/`.
