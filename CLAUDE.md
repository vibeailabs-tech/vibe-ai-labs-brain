# Vibe AI Labs: Bộ não

Mode: C (business) + wiki chuẩn (domains, entities, concepts, sources)
Purpose: Bộ não vận hành của Vibe AI Labs — thương hiệu, dịch vụ, nội dung, agent và website — trên chính thư mục kho tài sản này.
Owner: Vibe
Created: 2026-12-18

## Structure

```
./                          vault Obsidian (cả repo)
├── 01_ … 07_ , working/    nguồn đã có — không chuyển chỗ, không viết đè
├── .raw/                   nguồn MỚI thả vào sau này — không sửa
├── wiki/                   kiến thức đã đọc, tóm và nối
│   ├── overview.md         mở đầu
│   ├── index.md            mục lục
│   ├── hot.md              cache ~500 từ của phiên gần nhất
│   ├── log.md              nhật ký, thêm ở TRÊN
│   ├── domains/ entities/ concepts/ sources/
│   ├── comparisons/ decisions/ deliverables/ questions/
│   ├── inbox/              ghi chú mới
│   └── meta/               cách dùng + Bases
└── _templates/             mẫu ghi chú
```

## Conventions

- Mọi trang wiki có YAML phẳng: `type`, `title`, `created`, `updated`, `tags`, `status`. Thêm `related` và `sources` khi có.
- `status`: seed, developing, mature, evergreen.
- Wikilink nội bộ wiki dùng đường dẫn khi tên file có thể trùng (`README`, `SKILL`, `overview`): `[[wiki/domains/Thương hiệu|Thương hiệu]]`.
- Không sửa file trong `.raw/`.
- Không di chuyển và không viết đè `01_`–`07_` hay `working/` chỉ để “cho gọn vault”. Những thư mục đó là nguồn.
- `wiki/index.md` là mục lục: cập nhật khi thêm trang.
- `wiki/log.md` chỉ thêm entry mới ở đầu file.
- Chữ của thương hiệu lấy từ hồ sơ thương hiệu. Hình lấy từ Brand Kit. Xem [[wiki/decisions/Nguồn chuẩn thương hiệu|Nguồn chuẩn thương hiệu]].
- Câu kiểm được ghi vào [[wiki/claims/Sổ mệnh đề|Sổ mệnh đề]]. Mã `C` là nguồn viết. Mã `I` là suy ra. Không biến `I` thành luật.
- Bốn hệ không chia chung một sự kiện: Định danh, Năng lực, Sản xuất, Phân phối. Xem [[wiki/meta/Hệ phân loại|Hệ phân loại]].

## Operations

- Đọc: `wiki/hot.md`, rồi `wiki/index.md`, rồi đúng một trang mảng.
- Ingest: thả file vào `.raw/`, nói "ingest [tên file]". Viết trang trong `wiki/sources/`, nối sang concept và domain, cập nhật index, log, hot.
- Query: trả lời từ wiki trước, chỉ mở nguồn khi trang wiki chưa đủ.
- Lint: nói "lint the wiki" khi cần soát link chết, trang mồ côi, chỗ còn trống.
- Ghi chú nhanh: tạo file trong `wiki/inbox/`. Nhật ký ngày nằm ở `wiki/journal/`.

## Không dùng wiki cho

- Câu hỏi cú pháp hoặc sửa code thuần trong `07_Website/`.
- Việc đã có đủ ngữ cảnh trong cuộc hội thoại.
