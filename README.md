# Đảo Toán Rùa Bi

Game học Toán lớp 1 cho iPad, bám theo sách **Toán 1 – Kết nối tri thức với cuộc sống**.
Mỗi chủ đề là một hòn đảo, mỗi bài là một màn chơi ngắn 3–5 phút.

- Chơi được: Chủ đề 1 (Bài 1–6), Chủ đề 2 (Bài 7–9), Chủ đề 3 (Bài 10–11).
- Web app (PWA): mở bằng Safari, chọn Chia sẻ › Thêm vào MH chính, sau đó chơi được khi không có mạng.
- Tiến độ lưu trong trình duyệt của máy (localStorage). Góc Phụ huynh xem sao, tỉ lệ đúng, thời gian học.

Toàn bộ là một file `index.html`, không cần build. `sw.js` lưu bộ nhớ đệm để chạy offline.
Khi sửa game, tăng tên cache trong `sw.js` (ví dụ `dao-toan-v2`) để iPad nhận bản mới.
