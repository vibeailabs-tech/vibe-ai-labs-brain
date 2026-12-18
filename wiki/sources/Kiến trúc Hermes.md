---
type: source
title: "Kiến trúc Hermes"
created: 2026-12-18
updated: 2026-12-18
tags:
  - source
  - hermes
status: developing
source_type: article
author: "Vibe AI Labs"
date_published: ""
url: ""
confidence: high
key_claims:
  - "Trợ lí nhận việc, trưởng phòng chia Kanban, người duyệt trước khi gửi khách."
  - "Bản Hermes được map từ general-service của Claude Code, không chạy song song như một bản copy."
related:
  - "[[wiki/entities/Hermes Marketing Team|Hermes Marketing Team]]"
  - "[[wiki/domains/Đội agent|Đội agent]]"
sources:
  - "[[06_AI-Tools/hermes-marketing-team/docs/architecture|Kiến trúc]]"
  - "[[06_AI-Tools/hermes-marketing-team/README|README Hermes]]"
---

# Kiến trúc Hermes

Được phép quyết: luồng Trợ lí, trưởng phòng, Kanban, và việc người duyệt trước khi gửi khách. `AGENTS.md` quyết luật viết skill. Không quyết giọng thương hiệu.

- [[06_AI-Tools/hermes-marketing-team/docs/architecture|docs/architecture]]
- [[06_AI-Tools/hermes-marketing-team/README|README]]
- [[06_AI-Tools/hermes-marketing-team/AGENTS|AGENTS.md]]
- [[06_AI-Tools/hermes-marketing-team/docs/authoring|Cách viết skill]]

`AGENTS.md` là luật khi sửa skill: frontmatter, thứ tự mục, không ghi secret, không ghi đường dẫn máy cá nhân. Đọc file đó trước khi thêm skill mới. Đừng tóm luật đó sang wiki trừ khi luật đổi.
