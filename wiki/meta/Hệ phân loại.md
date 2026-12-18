---
type: meta
title: "Hệ phân loại"
created: 2026-12-18
updated: 2026-12-18
tags:
  - meta
  - ontology
status: mature
related:
  - "[[wiki/claims/Sổ mệnh đề|Sổ mệnh đề]]"
  - "[[wiki/overview|Tổng quan]]"
---

# Hệ phân loại

Mỗi sự kiện có một trang chủ. Trang khác chỉ được trỏ tới trang đó.

## Tầng

Đọc từ trên xuống. Tầng dưới không được viết lại câu của tầng trên.

| Tầng | Thư mục | Một trang là |
|---|---|---|
| Bằng chứng | `wiki/sources/` | Một tài liệu đã đọc, và việc tài liệu đó được phép quyết |
| Mệnh đề | `wiki/claims/` | Một câu kiểm được, có mã, phạm vi, độ chắc, nguồn |
| Thuật ngữ | `wiki/concepts/` | Một định nghĩa. Không kể chuyện |
| Thực thể | `wiki/entities/` | Một tên riêng: tổ chức, người, sản phẩm |
| Hệ | `wiki/systems/` | Bản đồ bộ phận. Chỉ link |
| Phương pháp | `wiki/methods/` | Các bước có thứ tự |
| Quyết định | `wiki/decisions/` | Luật xử lý khi hai nguồn lệch |
| Hiện vật | `wiki/deliverables/` | File đang có trong kho |

Bốn hệ, không giao nhau:

| Hệ | Được chứa | Không chứa |
|---|---|---|
| [[wiki/systems/Định danh\|Định danh]] | Tên, câu chữ, tính cách, giá trị | Giá, gói, công cụ |
| [[wiki/systems/Năng lực\|Năng lực]] | Trụ, nhóm dịch vụ, gói, cách chọn công nghệ | Luật viết, luật poster |
| [[wiki/systems/Sản xuất\|Sản xuất]] | Giọng kênh, poster, agent, điểm duyệt | Định nghĩa tên thương hiệu |
| [[wiki/systems/Phân phối\|Phân phối]] | Website, ấn phẩm đã xuất, cộng đồng | Luật của ba hệ kia |

## Hai loại câu

- **Quan sát:** nguồn viết câu đó. Ghi trong sổ với mã `C`.
- **Suy ra:** wiki ghép từ nhiều nguồn. Nguồn không viết sẵn câu này. Mã `I`. Không dùng câu `I` như luật đã chốt.

Độ chắc: `high` khi câu nằm nguyên trong nguồn đang được phép quyết việc đó. `medium` khi là suy ra hoặc nguồn chưa được đọc hết (PDF dài). `low` khi chỉ thấy dấu hiệu.

## Quyền của nguồn

Khi hai tài liệu lệch nhau, không lấy bản nào cũng được. Thứ tự này lấy từ chính hồ sơ thương hiệu, không phải từ wiki:

1. Hồ sơ thương hiệu (docx, rồi messaging trong Brand Kit) quyết **chữ**.
2. Brand Kit đầy đủ quyết **hình**.
3. Designer Kit quyết **cách làm poster**, trong phạm vi nó nói mình rút từ Brand Kit v2.0.
4. README quyết **bản đồ thư mục** và bảng tóm hai gói. Phạm vi gói đầy đủ nằm ở hồ sơ năng lực.
5. Voice card quyết **mô tả giọng Facebook tại ngày ghi trên card**. Không quyết tên và tagline.
6. README và `AGENTS.md` của Hermes quyết **luật đội agent**.

Chi tiết chỗ lệch đã gặp: [[wiki/decisions/Nguồn chuẩn thương hiệu|Nguồn chuẩn thương hiệu]].
