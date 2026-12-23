# TEST REPORT – Backend & Logic tính toán

## 1. Phạm vi kiểm thử

Kiểm thử module Backend tính toán của hệ thống Vườn Toán, bao gồm:

- Module `server/math-logic.js`: tính toán và chấm điểm.
- Bộ sinh bài toán ngẫu nhiên sử dụng dữ liệu trong `server/fixtures/estimate-fixtures.json`.
- Kiểm tra 12 câu hỏi mẫu từ EST-01 đến EST-12.
- API `GET /api/math/generate`.
- API `POST /api/math/score`.
- API `GET /api/math/history`.
- Kiểm tra lưu và truy xuất lịch sử làm bài bằng SQLite.

## 2. Quy tắc nghiệp vụ

- Hỗ trợ các phép tính cộng, trừ, nhân và chia.
- Các toán hạng là số nguyên dương.
- Phép trừ không tạo kết quả âm hoặc bằng 0.
- Phép chia phải chia hết, không có số dư.
- Ước lượng được làm tròn đến hàng chục gần nhất.
- Chấp nhận ước lượng có sai lệch tối đa 5 đơn vị.
- Sai lệch từ 6 đơn vị trở lên được đánh giá không đạt.
- Kết quả tính toán phải trùng khớp hoàn toàn với đáp án do Server xác định.
- Mỗi tiêu chí đạt được 1 điểm, tổng điểm tối đa 2.
- API Generate không được gửi đáp án đúng xuống Frontend.
- Kết quả chấm được lưu vào SQLite.
- API History chỉ trả về lịch sử của người dùng đang đăng nhập.

## 3. Danh sách test case

| ID | Nội dung kiểm thử | Kết quả mong đợi |
|---|---|---|
| UT-01 | Kiểm tra phép cộng, trừ, nhân, chia | Trả kết quả chính xác |
| UT-02 | Chia cho 0 | Từ chối dữ liệu |
| UT-03 | Phép trừ có kết quả không dương | Từ chối dữ liệu |
| UT-04 | Phép chia có dư | Từ chối dữ liệu |
| UT-05 | Sinh 1.000 bài toán | Dữ liệu hợp lệ |
| UT-06 | Ước lượng đúng và tính đúng | Đạt 2 điểm |
| UT-07 | Ước lượng sai và tính sai | Đạt 0 điểm |
| UT-08 | Đầu vào âm, thập phân hoặc thiếu | Từ chối dữ liệu |
| UT-09 | Kiểm tra đủ 12 câu fixture | Đủ 12 câu hợp lệ |
| UT-10 | Kiểm tra đáp án mẫu trong fixture | Kết quả chấm khớp dữ liệu mẫu |
| UT-11 | Sai lệch ước lượng đúng 5 | Đạt tiêu chí ước lượng |
| UT-12 | Sai lệch ước lượng đúng 6 | Không đạt tiêu chí ước lượng |
| API-01 | GET Generate | Trả câu hỏi, không lộ đáp án |
| API-02 | POST Score | Chấm điểm chính xác |
| API-03 | POST Score lưu SQLite | Lưu được kết quả |
| API-04 | GET History | Đọc lại lịch sử đã lưu |
| API-05 | History khi chưa đăng nhập | Trả HTTP 401 |

## 4. Cách chạy kiểm thử

Yêu cầu Node.js 18 trở lên.

Chạy toàn bộ test:

```bash
npm test
```

Chạy riêng kiểm thử logic:

```bash
node --test tests/math-logic.test.js
```

Chạy riêng kiểm thử Backend:

```bash
node --test tests/estimation.test.js
```

## 5. Kết quả kiểm thử

Môi trường chạy: Ubuntu 24.04, Node.js 22.23.5, npm 10.9.9, clone mới từ repository, `npm ci` rồi `npm test`. CI chạy trên GitHub Actions với Node.js 20.

| Lần chạy | Commit | Kết quả | Ghi chú |
|---|---|---|---|
| Bản nộp (17/11/2026) | `9016c8b` | 12/13 đạt, 1 lỗi | Test `POST /api/math/score ... GET /api/math/history` lỗi: API lịch sử trả tên cột của CSDL (`question_id`, `estimate_correct`) trong khi test và giao diện dùng tên trường của API chấm điểm (`questionId`, `uoc_luong_dung`) |
| Sau khi sửa (23/12/2026) | nhánh `cai-thien-sau-demo` | 13/13 đạt | Sửa `GET /api/math/history` trả đúng tên trường; không đổi test |

Ánh xạ test tự động với bảng mục 3:

| Test trong `npm test` | Mã ở mục 3 |
|---|---|
| calculate hỗ trợ cộng, trừ, nhân và chia chính xác | UT-01 |
| calculate từ chối chia cho 0 / kết quả âm hoặc bằng 0 / phép chia có dư | UT-02, UT-03, UT-04 |
| generator sinh 1.000 bài toán hợp lệ | UT-05 |
| scoring công nhận ... / scoring phân biệt đúng/sai ... | UT-06, UT-07 |
| scoring từ chối dữ liệu đầu vào âm, thập phân hoặc thiếu | UT-08 |
| Fixture có đúng 12 câu ... | UT-09, UT-10 |
| Boundary: sai lệch đúng 5 được chấp nhận, sai lệch 6 bị từ chối | UT-11, UT-12 |
| GET /api/math/generate không trả đáp án đúng xuống client | API-01 |
| POST /api/math/score chấm bài và GET /api/math/history đọc lại được | API-02, API-03, API-04 |
| History API yêu cầu đăng nhập | API-05 |

Kiểm thử giao diện (thủ công, trình duyệt Chrome): đăng nhập `hocsinh01`, làm 2 câu chỉ bằng bàn phím (gõ số, Enter để chốt ước lượng, Enter để kiểm tra), tải lại trang: mục "Các câu em đã làm gần đây" vẫn hiện đủ 2 câu với kết quả do server chấm.

## 6. Giới hạn

- Chưa có test tự động cho giao diện (chỉ kiểm thử thủ công theo `docs/MANUAL_TEST_CHECKLIST.md`).
- Câu hỏi đang làm dở giữ trong bộ nhớ server (TTL 30 phút); khởi động lại server thì câu đang làm dở mất, nhưng các câu đã chấm vẫn còn trong SQLite.
- Chưa kiểm thử với trình đọc màn hình.
