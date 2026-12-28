# Loc_Payment_Review – Postman collection (Lộc)

Phạm vi API: **Payment, Review, Admin Review** (repo `graperu/bookstore-project`, backend `http://localhost:8081`).

## Chạy
1. Chạy backend + frontend theo README của repo (DB trong `application.properties` đang là SQL Server `localhost:1433`).
2. Postman: Import `Bookstore_Local.postman_environment.json` và `Loc_Payment_Review.postman_collection.json`, chọn environment `Bookstore - Local`.
3. Collection Runner, chạy theo thứ tự folder:
   `00 Setup` → `01 Prepare data` → `02 Payment` → `03 Review` → `04 Admin Review` → `05 Cleanup` → `06 Security checks`.
4. CLI: `newman run Loc_Payment_Review.postman_collection.json -e Bookstore_Local.postman_environment.json`

## Nội dung
- 63 request; mỗi endpoint có ≥ 1 case thành công; case lỗi: thiếu tham số, sai quyền, không token, không tồn tại, chữ ký giả.
- Payment: VNPAY/MoMo/ZaloPay `create-url`, các endpoint return/IPN (chữ ký sai), `mock-return` (thành công/thất bại).
- Review: tạo (rating 0/6, chưa mua hàng, vượt số lần mua), like, comment, report, eligibility, my-reviews.
- Admin Review: list, sửa, bỏ báo cáo, xoá; sai quyền.

## Lưu ý
- Chưa có kết quả chạy thật: sau lần chạy đầu hãy ghi lại mã trạng thái thực tế và sửa assertion lệch.
- MoMo/ZaloPay `create-url` gọi sandbox bên ngoài (cần Internet): chấp nhận 200 hoặc 400.
- Folder `06 Security checks` mô tả hành vi đúng mong muốn; FAIL = lỗi thật của hệ thống
  (ví dụ `/api/payment/mock-return` gọi ẩn danh vẫn đổi được trạng thái đơn hàng).
