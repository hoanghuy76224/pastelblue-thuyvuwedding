# Thu Thuỷ & Thanh Vũ · Pastel Blue

Thiệp xanh pastel dựng từ mẫu tham chiếu https://storymemories.io.vn/xem-mau/pastel-blue-wedding-stationery-moodboard

Ảnh, nhạc và thông tin lấy từ `hoanghuy76224/thuthuythanhvuwedding` tại commit `1739e0187d3b53970878725422f9b51f3498168c`. Repo nguồn không bị thay đổi.

## Chạy và triển khai

Trang tĩnh, không cần build. Chạy `python -m http.server 8080` rồi mở http://localhost:8080. Khi đưa lên hosting, chọn thư mục gốc và không đặt build command.

Link cá nhân: `?to=Tên%20khách`. Quản trị: `#admin`. Mật khẩu giao diện: `pastelblue2026` (không phải quyền truy cập Firebase).

## Dữ liệu riêng

Firebase sử dụng collection riêng `rsvp_thuyvu_pastelblue`, `giftbook_thuyvu_pastelblue`, `giftbook_thuyvu_pastelblue_meta`, `checklist_thuyvu_pastelblue`. Không đọc/ghi dữ liệu thiệp cũ.

Đã triển khai Cloudflare Pages tại https://pastelblue-thuyvuwedding.pages.dev và gắn domain https://pastelblue-thuyvuwedding.khunglongcon.com. Project đã được thêm vào cảnh báo Deploy thiep - tat ca project.

Đã publish Firestore Rules cho các collection mới trong dự án `vo-iu-dino-848d2`. Khách được tạo phản hồi hợp lệ. Đọc/sửa/xoá RSVP, sổ tiền mừng và checklist chỉ dành cho tài khoản Google đã xác thực `ntd031096@gmail.com`. Vào `#admin`, nhập mật khẩu giao diện rồi chọn Đăng nhập Google. Hai domain đã được thêm vào Firebase Authorized domains. Các rules và dữ liệu thiệp cũ được giữ nguyên.

Khôi phục video mở phong bì, bố cục tên xếp tầng, phông chữ, các lớp trang trí, hiệu ứng chữ và album vuốt ngang theo mẫu gốc. Nội dung Love Story dùng đoạn văn mẫu của thiết kế gốc, chưa phải câu chuyện riêng do cặp đôi cung cấp. Không thêm QR tiền mừng vì bản nguồn không có thông tin ngân hàng.

Ảnh xem trước `og.jpg` dùng URL tuyệt đối trên domain riêng.
