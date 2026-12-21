THƯ MỤC NHẠC CHO VIDEO LITE TIKTOK/REEL

1. Upload file nhạc (mp3, m4a, ogg hoặc wav) vào thư mục music/ này.
   - Trên GitHub Pages: app tự dò file trong music/ qua GitHub API,
     upload xong tải lại app là thấy, không cần sửa music.json.
   - Trên cPanel/hosting thường: khai báo thêm tên file trong
     music.json, ví dụ:
     {
       "tracks": [
         "nhac tinh tam 1.mp3",
         "trang cu.mp3"
       ]
     }
     Chỉ ghi tên file, không ghi đường dẫn. Tên file có khoảng trắng
     vẫn dùng được, app tự mã hoá khi tải.
2. Tải lại app, vào tab Lite, chọn nhạc trong ô "Nhạc video",
   nghe thử rồi xuất video.

Lưu ý: chỉ dùng nhạc bạn có quyền sử dụng/đăng tải. Nếu chưa có nhạc
trong music/, bạn vẫn chọn được file nhạc trực tiếp từ máy trong tab Lite.
