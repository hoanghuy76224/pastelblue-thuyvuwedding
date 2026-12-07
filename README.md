# Thu Thuỷ & Thanh Vũ · Pastel Blue

Thiệp xanh pastel dựng từ mẫu tham chiếu https://storymemories.io.vn/xem-mau/pastel-blue-wedding-stationery-moodboard

Ảnh, nhạc và thông tin lấy từ `hoanghuy76224/thuthuythanhvuwedding` tại commit `1739e0187d3b53970878725422f9b51f3498168c`. Repo nguồn không bị thay đổi.

## Chạy và triển khai

Trang tĩnh, không cần build. Chạy `python -m http.server 8080` rồi mở http://localhost:8080. Khi đưa lên hosting, chọn thư mục gốc và không đặt build command.

Link cá nhân: `?to=Tên%20khách`. Quản trị: `#admin`. Mật khẩu giao diện: `pastelblue2026` (không phải quyền truy cập Firebase).

## Dữ liệu riêng

Firebase sử dụng collection riêng `rsvp_thuyvu_pastelblue`, `giftbook_thuyvu_pastelblue`, `giftbook_thuyvu_pastelblue_meta`, `checklist_thuyvu_pastelblue`. Không đọc/ghi dữ liệu thiệp cũ.

Chưa xuất bản hosting hoặc thay đổi Firestore Rules. Trước khi nhận RSVP thật, cần cấp quyền cho collection mới trong dự án `vo-iu-dino-848d2`. Nếu rules chưa cho phép, trang hiển thị lỗi gửi rõ ràng và giữ nguyên nội dung để gửi lại, không thông báo thành công giả. Admin từ bản gốc được giữ lại và tách namespace. Cần thiết lập xác thực quản trị trước khi cho phép đọc/sửa/xoá dữ liệu thật; mật khẩu trong JS không thay thế Firestore Rules.

Không thêm QR tiền mừng vì bản nguồn không có thông tin ngân hàng. Nội dung câu chuyện dùng lời mời đã có trong bản nguồn, không tự tạo sự kiện tình yêu.

Ảnh xem trước `og.jpg` dùng đường dẫn tương đối để hoạt động trên hosting mới. Khi chốt domain, có thể đổi `og:image` thành URL tuyệt đối để tối ưu trình chia sẻ.
