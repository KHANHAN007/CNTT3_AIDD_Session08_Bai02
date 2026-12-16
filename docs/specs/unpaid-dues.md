# Danh sách thành viên chưa nộp đủ quỹ tháng

## User story

Là người giữ quỹ nhóm, mình muốn xem trên màn hình danh sách thành viên chưa nộp đủ quỹ tháng và số tiền từng người còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận

Chạy từ `group-fund` với `data/ledger.json` và `data/members.json` hiện có. Mỗi cụm kết quả là một dòng theo thứ tự. Lệnh unpaid in kết quả ra stdout khi thành công và chỉ in lỗi ra stderr khi thất bại. Các tiêu chí 1–3 dùng chung tháng để đối chiếu từng quy tắc.

1. Lệnh riêng in tên theo thứ tự thành viên và số thiếu so với MONTHLY_DUES (100.000 đ), kể cả Hà đã nộp một phần — `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Dùng samePerson để ghép “bình ” với “Bình” và cộng hai khoản 50.000 đ, bỏ qua khoản chi 120.000 đ của Linh — `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
3. Chỉ xét active: true tại lúc chạy, loại An dù tháng này An không nộp — `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
4. Mọi người đã nộp đủ — `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
5. Chưa có khoản nộp dương, chỉ in thông báo — `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
6. Thiếu tháng — `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
7. Sai định dạng — `node src/app.js unpaid 11/2026` → `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
8. Tháng ngoài khoảng 01–12 — `node src/app.js unpaid 2026-13` → `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
9. Sau khi chạy các lệnh trên, dữ liệu không đổi — `git status --porcelain -- data/` → không in dòng nào → mã thoát 0.
10. Giữ nguyên báo cáo và các test cũ — `node src/app.js total 2026-11` → `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0. `npm test` → cả 6 test cũ và mọi test bổ sung đều qua, 0 lỗi, 0 bỏ qua → mã thoát 0.

## Ngoài phạm vi

- Tự gửi tin nhắn nhắc nộp quỹ.
- Ghi hoặc sửa sổ quỹ hay bất kỳ tệp nào trong `data/`.
- Chuyển tiền nộp dư sang tháng sau.
- Tính nghĩa vụ theo ngày vào hoặc rời nhóm.
- Làm giao diện web.
