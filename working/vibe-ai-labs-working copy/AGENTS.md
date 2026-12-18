# Vibe AI Labs — workspace skill

Chuỗi nội dung: `fb-writing` (bài Facebook) → `poster-layout` (bố cục poster) → `design-brief` (brief thiết kế). Skill `post-to-brief` chạy cả chuỗi, có bước duyệt sau bài viết và sau bố cục.

## Vị trí file

- `.devin/skills/fb-writing`, `poster-layout`, `design-brief` là **symlink** tới bản gốc:
  - `1. fb-writing/`
  - `2. poster-layout/.devin/skills/poster-layout/`
  - `3. brief-design/skill/`
- `.devin/skills/post-to-brief/` là thư mục thật.
- `1. fb-writing/` là symlink tới `working/fb-writing/` (một bản duy nhất).
- `3. brief-design/brandkit/` là symlink tới `02_Brandkit/02_Designer-Kit/`. `brandkit` ở gốc vẫn trỏ tới `3. brief-design/brandkit/`.
- Sửa bài Facebook tại `working/fb-writing/`. Sửa brandkit tại `02_Brandkit/02_Designer-Kit/`. Đọc qua `brandkit/` vẫn đủ file.
- Kết quả mỗi lần chạy chuỗi nằm trong `outputs/<ngày>-<tên-ngắn>/`.

## Quy tắc chung

- Giới hạn chữ trên poster lấy theo `brandkit/07_Copy_Library/poster-copy-library.md` (tiêu đề ≤ 8 từ, tổng ≤ 30 từ, ≤ 40 từ với danh sách/sự kiện). `poster-layout` phải theo đúng các mức này.
- Bản skill trước khi sửa ngày 2026-11-11 được lưu ở `2. poster-layout/poster-layout-workspace/skill-snapshot/` và `3. brief-design/design-brief-workspace/skill-snapshot/`.

## Lệnh kiểm tra

- Liệt kê skill Devin nhận được: `devin skills list`
- Rà bài Facebook: `python3 ".devin/skills/fb-writing/scripts/check_post.py" <file> --type content|service`
- Đọc PDF trong brandkit khi không có `pdftotext`: `swift ".devin/skills/design-brief/scripts/pdf_text.swift" <file.pdf>`
