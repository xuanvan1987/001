# Study League - tạo APK trên GitHub

## Cách làm (không cần máy tính cài Android Studio)

1. Tạo một repository mới trên GitHub (ví dụ `study-league`).
2. Tải toàn bộ nội dung thư mục này lên repository (giữ nguyên cấu trúc, gồm cả thư mục `.github`).
3. Vào tab **Actions** của repository, chọn **Build Android APK** rồi bấm **Run workflow**.
   (Mỗi lần bạn đẩy code lên nhánh `main` cũng tự chạy.)
4. Khi chạy xong (khoảng 5–10 phút), mở phần **Artifacts** ở cuối trang kết quả và tải về
   `StudyLeague-debug-apk`. Trong đó có file `app-debug.apk`.
5. Chép file APK vào điện thoại Android và cài đặt
   (cần bật "Cho phép cài ứng dụng từ nguồn không xác định").

## Cập nhật nội dung app

Sửa file `www/index.html` rồi đẩy lên GitHub. Workflow sẽ tự build APK mới.

## Ghi chú

- Đây là bản **debug**, dùng để thử và cài trực tiếp. Muốn phát hành lên Google Play cần
  tạo bản ký (release) với keystore riêng.
- Thư mục `android/` được tạo tự động trong lần build đầu tiên. Nếu muốn chỉnh sửa sâu
  (icon, tên, quyền truy cập), chạy `npx cap add android` trên máy rồi commit thư mục đó.
- Cấu hình ứng dụng nằm trong `capacitor.config.json` (tên app, appId).
