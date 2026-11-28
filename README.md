A2 English Passport

Trang web tự luyện 4 kỹ năng tiếng Anh trình độ A2 (Nghe, Đọc, Viết, Nói). Chỉ gồm một file index.html, không cần cài đặt hay build.

Đưa lên GitHub Pages
Vào https://github.com/new, tạo repository mới (ví dụ a2-english-passport), chọn Public.
Bấm uploading an existing file, kéo thả index.html và README.md, rồi Commit changes.
Vào Settings → Pages. Ở mục Build and deployment, chọn Source là Deploy from a branch, Branch là main, thư mục / (root), rồi Save.
Chờ 1–2 phút. Trang sẽ có địa chỉ https://<tên-github>.github.io/a2-english-passport/.
Chỉnh nội dung bài tập

Mở index.html, tìm khối const DATA = {...} ở đầu phần script. Sửa bài nghe, bài đọc, đề viết và câu hỏi nói tại đó. Mỗi câu trắc nghiệm có dạng:

js
{q:"Câu hỏi?", o:["A","B","C"], a:1, why:"Giải thích"}

a là vị trí đáp án đúng (0 = A, 1 = B, 2 = C).

Lưu ý
Bài nghe mặc định dùng giọng đọc của trình duyệt. Muốn dùng file thật, đặt file mp3 vào thư mục audio/ và điền audio:"audio/lesson1.mp3" trong DATA.listening.
Câu hỏi tự luận ngắn viết dạng {q:"...", t:["đáp án 1","đáp án 2"], why:"..."}; thêm ev:"đoạn dẫn chứng" để tô vàng trong transcript bài nghe.
Kỹ năng Nói cần Chrome hoặc Edge và quyền dùng micro (trang trên GitHub Pages dùng HTTPS nên hoạt động bình thường).
Phần chấm Viết và Nói là kiểm tra theo quy tắc, không phải chấm AI thật.
Tiến độ (dấu hoàn thành) lưu bằng localStorage trên trình duyệt của người học.
