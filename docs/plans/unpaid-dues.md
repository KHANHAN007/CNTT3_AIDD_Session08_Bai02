# Kế hoạch thêm lệnh unpaid

**Spec:** `docs/specs/unpaid-dues.md` tại commit `e24bd6c`.

Chạy từ `group-fund` trên Node 22. Dùng CommonJS (`require`, `module.exports`), không cài thêm gói npm. Chỉ đọc `data/`, không sửa kể cả khi thử. Giữ nguyên lệnh `total`.

Cuối mỗi task, đối chiếu từng dòng và mã thoát, chạy hết test rồi dừng để Nam đọc diff, xem cả tệp mới và commit. Agent không tự commit. Chỉ sang task sau khi Nam đã duyệt và commit task trước.

### Task 1: Tính số tiền còn thiếu của từng thành viên

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `entriesOfMonth`, `MONTHLY_DUES` từ `src/ledger.js`, `samePerson` từ `src/people.js`.
- Produces: `duesOfMonth(entries, members, month) -> { hasPayments, owing }`, với owing là danh sách các đối tượng `{ name, missing }`.

- [ ] Lọc theo tháng rồi giữ khoản dương. Nếu không có, trả hasPayments bằng false và danh sách rỗng. Nếu có, đặt hasPayments bằng true, duyệt thành viên active theo thứ tự gốc. Cộng các khoản khớp tên bằng samePerson. Chỉ giữ người có MONTHLY_DUES trừ tổng nộp lớn hơn 0, dùng tên từ danh sách thành viên.
- [ ] Dùng node:test và node:assert/strict với loadEntries, loadMembers và parseMonth. Kiểm tháng 11/2026 có khoản nộp và chỉ còn Nam 100000 rồi Hà 50000. Kiểm tháng 10 và 12 cùng năm đều có danh sách rỗng nhưng chỉ tháng 10 có khoản nộp.

Run: `npm test`
Expected (mã thoát 0): cả 6 test cũ và mọi test bổ sung đều qua, 0 lỗi, 0 bỏ qua.

### Task 2: Tạo các dòng báo cáo cho tháng hợp lệ

**Files:**
- Modify: `src/dues.js`
- Modify: `test/dues.test.js`

**Interfaces:**
- Consumes: `duesOfMonth` từ Task 1, `monthLabel` từ `src/month.js`, `vnd` từ `src/format.js` và `MONTHLY_DUES` từ `src/ledger.js`.
- Produces: `unpaidLines(entries, members, month) -> string[]` xuất từ `src/dues.js`.

- [ ] Kiểm tra hasPayments trước khi xét danh sách rỗng. Trả đúng một dòng cho từng trường hợp ở tiêu chí 5 và 4. Khi có người thiếu, trả dòng tổng số người và mức quỹ rồi một dòng mỗi người theo tiêu chí 1. Dùng monthLabel cho tháng và vnd cho mọi số tiền.
- [ ] So sánh chính xác từng mảng chuỗi cho tháng 11, 10 và 12 năm 2026 với tiêu chí 1, 4 và 5, kể cả dấu câu và thứ tự.

Run: `npm test`
Expected (mã thoát 0): cả 6 test cũ và mọi test bổ sung đều qua, 0 lỗi, 0 bỏ qua.

### Task 3: Nối lệnh unpaid cho tháng hợp lệ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` từ `src/month.js`, `loadEntries` và `loadMembers` từ `src/ledger.js`, `unpaidLines` từ Task 2.
- Produces: `node src/app.js unpaid <YYYY-MM>` in ra stdout và trả 0 với tháng hợp lệ.

- [ ] Trong main, nhận lệnh unpaid và đọc tháng bằng parseMonth. Khi tháng hợp lệ, gọi unpaidLines(loadEntries(), loadMembers(), month), in từng dòng bằng console.log rồi trả 0. Không tính toán trong app.js.
- [ ] Đối chiếu cùng một lần chạy tháng 11 với tiêu chí 1–3, rồi kiểm hai thông báo ở tiêu chí 4–5.

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ`

Run: `node src/app.js unpaid 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: mọi người đã nộp đủ.`

Run: `node src/app.js unpaid 2026-12`
Expected (mã thoát 0): `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

Run: `npm test`
Expected (mã thoát 0): cả 6 test cũ và mọi test bổ sung đều qua, 0 lỗi, 0 bỏ qua.

### Task 4: Báo lỗi đối số và kiểm tra hồi quy

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: đối số monthText và kết quả `parseMonth` trong nhánh unpaid của Task 3.
- Produces: một dòng stderr và mã thoát 1 khi thiếu hoặc sai tháng.

- [ ] Trước khi đọc dữ liệu, kiểm tra monthText là undefined để báo cách dùng. Nếu có đối số nhưng parseMonth trả null, báo tháng không hợp lệ kèm nguyên văn đối số. Dùng console.error và trả 1 cho cả hai nhánh để process.exitCode nhận mã lỗi.
- [ ] Kiểm stderr và xác nhận stdout trống khi lỗi. Chạy lại tháng hợp lệ và kiểm tra báo cáo cũ, test và dữ liệu.

Run: `node src/app.js unpaid`
Expected (mã thoát 1): `Cách dùng: node src/app.js unpaid <YYYY-MM>`

Run: `node src/app.js unpaid 11/2026`
Expected (mã thoát 1): `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)`

Run: `node src/app.js unpaid 2026-13`
Expected (mã thoát 1): `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ`

Run: `node src/app.js total 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`

Run: `npm test`
Expected (mã thoát 0): cả 6 test cũ và mọi test bổ sung đều qua, 0 lỗi, 0 bỏ qua.

Run: `git status --porcelain -- data/`
Expected (mã thoát 0): không in dòng nào.
