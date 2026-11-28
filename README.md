# A2 English Passport

Trang web tự luyện 4 kỹ năng tiếng Anh trình độ A2 (Nghe, Đọc, Viết, Nói). Chỉ gồm một file `index.html`, không cần cài đặt hay build.

## Đưa lên GitHub Pages

1. Vào https://github.com/new, tạo repository mới (ví dụ `a2-english-passport`), chọn **Public**.
2. Bấm **uploading an existing file**, kéo thả `index.html` và `README.md`, rồi **Commit changes**.
3. Vào **Settings → Pages**. Ở mục **Build and deployment**, chọn Source là **Deploy from a branch**, Branch là **main**, thư mục **/ (root)**, rồi **Save**.
4. Chờ 1–2 phút. Trang sẽ có địa chỉ `https://<tên-github>.github.io/a2-english-passport/`.

## Chỉnh nội dung bài tập

Mở `index.html`, tìm khối `const DATA = {...}` ở đầu phần script. Sửa bài nghe, bài đọc, đề viết và câu hỏi nói tại đó. Mỗi câu trắc nghiệm có dạng:

```js
{q:"Câu hỏi?", o:["A","B","C"], a:1, why:"Giải thích"}
```

`a` là vị trí đáp án đúng (0 = A, 1 = B, 2 = C).

## Lưu ý

- Bài nghe dùng giọng đọc của trình duyệt (Web Speech API), nên không cần file mp3. Muốn dùng file thật, thêm thẻ `<audio>` thay cho nút nghe.
- Kỹ năng Nói cần Chrome hoặc Edge và quyền dùng micro (trang trên GitHub Pages dùng HTTPS nên hoạt động bình thường).
- Phần chấm Viết và Nói là kiểm tra theo quy tắc, không phải chấm AI thật.
- Tiến độ (dấu hoàn thành) lưu bằng `localStorage` trên trình duyệt của người học.
