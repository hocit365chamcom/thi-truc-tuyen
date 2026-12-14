# Hướng dẫn triển khai – Công an phường Đông Hoà

1. Tạo Firebase project thuộc tài khoản được đơn vị phê duyệt. Bật Firestore, Authentication (Anonymous và Email/Password). Tạo tài khoản quản trị bằng Firebase Console. Cloud Functions yêu cầu gói Blaze; đặt cảnh báo ngân sách (không phải giới hạn chi phí).
2. Cài Node.js 22, Firebase CLI (`npm install -g firebase-tools`), Google Cloud CLI. Chạy `firebase login`, `firebase use --add` tại thư mục này và chọn project. Chạy `cd functions && npm install && cd ..`, sau đó `firebase deploy --only functions,firestore:rules`. Không triển khai rules này vào project đang dùng chung với ứng dụng khác.
3. Cấp quyền admin: chạy `gcloud auth application-default login` bằng tài khoản có quyền quản lý Firebase Auth; đặt biến môi trường GOOGLE_CLOUD_PROJECT bằng ID project. Chạy `cd functions && node set-admin.js EMAIL_QUAN_TRI`. Không đưa thông tin xác thực lên GitHub.
4. Đăng ký Web App trong Firebase Console; sao chép firebaseConfig vào config.js. Thêm congandonghoa.github.io (hoặc tên miền thực tế) vào Authentication > Authorized domains.
5. Tạo repo thi-truc-tuyen trên GitHub. Chỉ tải index.html, admin.html, app.js, config.js lên repo công khai; không tải functions hoặc ngân hàng đáp án. Settings > Pages > Deploy from a branch > main / root. Địa chỉ dự kiến https://congandonghoa.github.io/thi-truc-tuyen/ nếu tên tài khoản khả dụng.
6. Kiểm thử trên điện thoại và máy tính: đăng ký, làm bài, tải lại trang rồi nhập lại thông tin để tiếp tục, hết giờ, nộp hai lần, xem kết quả quản trị, xuất CSV, kiểm tra người không có quyền bị từ chối. Kiểm thử đồng thời trước khi mở thi.

## Giới hạn và quyết định
- 100 là số dự kiến, không phải giới hạn cứng. Một lượt cho mỗi tài khoản ẩn danh/trình duyệt; xóa dữ liệu hoặc đổi thiết bị có thể thi lại. Nếu cần chống thi lại theo người, bổ sung mã dự thi riêng hoặc xác thực danh sách.
- Máy chủ giữ đáp án, chấm điểm và kiểm tra hạn; có 5 giây dung sai mạng. Bài nộp muộn hơn được ghi 0 điểm. Nếu mất mạng khi hết giờ, người dùng cần kết nối lại và nộp; không có tự nộp phía máy chủ khi đóng trang. Đồng hồ hiển thị dựa trên giờ thiết bị, máy chủ quyết định hạn thực tế.
- Bảng xếp hạng chỉ quản trị viên xem, không công khai thông tin cá nhân. Chưa có giao diện chỉnh ngân hàng: sửa functions/questions.js và triển khai lại trước khi mở thi. Không sửa trong thời gian thi.
- 20 câu hỏi là dự thảo biên soạn theo Nghị quyết 57-NQ/TW ngày 22/12/2024 và tình huống vận dụng; cần đối chiếu văn bản chính thức và duyệt trước khi sử dụng. Không dùng dữ liệu nghiệp vụ, bí mật nhà nước. Đơn vị cần phê duyệt nền tảng lưu dữ liệu, thông báo mục đích, thời hạn lưu, quyền truy cập và quy trình xóa dữ liệu trước khi mở thi.
- Chưa triển khai cloud, chưa kiểm thử tích hợp hoặc tải đồng thời. Cần cấu hình project, tài khoản và kiểm thử thực tế. Không có Công an hiệu chính thức trong bản này.
