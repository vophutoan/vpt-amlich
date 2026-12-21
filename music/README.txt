THƯ MỤC NHẠC CHO VIDEO LITE TIKTOK/REEL

1. Upload file nhạc (mp3, m4a, ogg hoặc wav) vào thư mục music/ này.
2. Mở music.json, thêm tên file vào danh sách "tracks", ví dụ:
   {
     "tracks": [
       { "file": "nhac-nen-1.mp3", "title": "Nhạc nền 1" },
       { "file": "nhac-nen-2.m4a", "title": "Nhạc nền 2" }
     ]
   }
   Chỉ ghi tên file, không ghi đường dẫn. Tên file nên không dấu, không khoảng trắng.
3. Tải lại app, vào tab Lite, chọn nhạc trong ô "Nhạc video", nghe thử rồi xuất video.

Lưu ý: chỉ dùng nhạc bạn có quyền sử dụng/đăng tải. App không tự liệt kê được
thư mục trên mọi hosting nên bắt buộc khai báo trong music.json. Nếu chưa khai
báo, bạn vẫn chọn được file nhạc trực tiếp từ máy trong tab Lite.
