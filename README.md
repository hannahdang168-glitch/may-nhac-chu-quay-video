# HannahEdit — Máy Nhắc Chữ Quay Video

> Quay dễ – Edit đẹp – Sáng tạo mỗi ngày

Web app nhắc chữ (teleprompter) kiêm chỉnh sửa video nhẹ, chạy ngay trên trình duyệt điện thoại và máy tính — không cần cài đặt, không cần tài khoản.

## Tính năng chính

- **Máy nhắc chữ khi quay:** dán kịch bản vào, chữ tự chạy lên trên màn hình theo tốc độ và cỡ chữ tuỳ chỉnh. Chữ nhắc chỉ hiển thị cho người quay nhìn, **không dính vào video** đã quay.
- **Quay video ngay trong app:** dùng camera trước/sau, có tuỳ chọn mở camera trước chưa cần micro, và hướng dẫn cấp quyền camera/micro bằng tiếng Việt khi trình duyệt chặn.
- **Tải video về máy:** quay xong xem lại và tải file video về điện thoại/máy tính, không bắt buộc phải chỉnh sửa.
- **Chỉnh sửa nhẹ (tuỳ chọn, bật/tắt từng phần):** mỗi tính năng có công tắc riêng — Cắt video (mặc định tắt), Phụ đề, Mẫu màu, Zoom, Làm đẹp. Tắt phần nào thì khi xuất video bỏ qua đúng phần đó.
- **Bộ lọc làm đẹp nhẹ:** 3 kiểu có sẵn — Tự nhiên, Mịn da nhẹ, Trang điểm nhẹ kiểu Hàn — với thanh chỉnh mức độ. Đây là lọc sáng/mịn/màu nhẹ trên trình duyệt, không phải AI thay đổi khuôn mặt.
- **Trang Hướng dẫn riêng:** trang chính chỉ để làm việc cho gọn; hướng dẫn sử dụng nằm ở trang/tab riêng, chữ to, dễ đọc cho người mới.

## Cách dùng nhanh

1. Mở trang web trên trình duyệt (nên dùng Chrome).
2. Dán kịch bản vào ô kịch bản.
3. Bấm mở camera và cho phép quyền Camera/Micro khi trình duyệt hỏi.
4. Chỉnh tốc độ chạy chữ và cỡ chữ cho vừa mắt, chọn bộ lọc làm đẹp nếu muốn.
5. Bấm Quay, đọc theo chữ chạy. Bấm Dừng khi xong.
6. Xem lại video: tải về ngay, hoặc bật các phần chỉnh sửa muốn dùng rồi xuất bản đã chỉnh sửa.

## Ghi chú kỹ thuật

- App là một file HTML tĩnh duy nhất (`index.html`), chạy hoàn toàn phía trình duyệt: video được quay và xử lý ngay trên thiết bị, không tải lên máy chủ.
- Cần mở qua HTTPS để trình duyệt cho phép dùng camera/micro.
- Cập nhật app: sửa code → đẩy lên nhánh `main` của repo này → Vercel tự deploy lại đúng địa chỉ cũ.
