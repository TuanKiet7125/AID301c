# AID301c Quiz Review — GitHub Pages

Thư mục này là một website tĩnh độc lập, không phụ thuộc vào `sample_code`, ảnh OCR hay `source.pdf`. Chỉ cần đưa **nội dung của thư mục này** vào repository GitHub để deploy.

## Deploy nhanh bằng GitHub Pages

1. Tạo một repository GitHub mới, ví dụ `aid301c-quiz`.
2. Upload toàn bộ file trong thư mục này vào thư mục gốc của repository (nơi có `index.html`).
3. Trên GitHub, mở **Settings → Pages**.
4. Chọn **Deploy from a branch** → branch `main` → `/(root)` → **Save**.
5. Chờ GitHub hiển thị URL công khai của trang.

Không cần Node.js, framework hay bước build trên GitHub.

## Nội dung

- `index.html`, `styles.css`, `app.js`: giao diện và luồng làm bài.
- `aid301c.js`: 175 câu hỏi đã lọc trùng, kèm đáp án.
- `aid301c.json`: bản dữ liệu JSON để tiện kiểm tra hoặc chỉnh sửa.
- `sources.js`: khai báo nguồn câu hỏi cho giao diện.
- `quiz-*.js`: logic chấm điểm và lưu tiến độ trên trình duyệt.
