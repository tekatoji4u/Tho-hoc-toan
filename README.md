# Đảo Toán của Thỏ

Game học Toán lớp 1 cho iPad, bám theo sách **Toán 1 – Kết nối tri thức với cuộc sống**.
Mỗi chủ đề là một hòn đảo, mỗi bài là một màn chơi ngắn 3–5 phút.

- Chơi được: Chủ đề 1 (Bài 1–6), Chủ đề 2 (Bài 7–9), Chủ đề 3 (Bài 10–11).
- Web app (PWA): mở bằng Safari, chọn Chia sẻ › Thêm vào MH chính, sau đó chơi được khi không có mạng.
- Tiến độ lưu trong trình duyệt của máy (localStorage). Góc Phụ huynh xem sao, tỉ lệ đúng, thời gian học.

Toàn bộ là một file `index.html`, không cần build. `sw.js` lưu bộ nhớ đệm để chạy offline.
Khi sửa game, tăng tên cache trong `sw.js` (ví dụ `dao-toan-v2`) để iPad nhận bản mới.

## Đồng bộ Supabase và trang phụ huynh

- Mỗi lần bé chơi xong một bài, game ghi một dòng vào bảng `toan1_play_sessions` (dự án Supabase `khao-sat-hai-dang`).
  Khi chưa đăng nhập hoặc mất mạng, lượt chơi được giữ trên máy và tự gửi lên khi có mạng và đã đăng nhập.
- Góc Phụ huynh yêu cầu đăng nhập bằng email + mật khẩu (Supabase Auth). Mỗi tài khoản chỉ đọc được dữ liệu của mình (RLS).
- Trang phụ huynh có: tổng quan, biểu đồ số phút học 14 ngày, tiến bộ từng bài (lần đầu → gần nhất), lịch sử chơi gần đây.
- Đăng xuất xoá dữ liệu trên máy; dữ liệu trên máy chủ vẫn còn và tải lại khi đăng nhập.
