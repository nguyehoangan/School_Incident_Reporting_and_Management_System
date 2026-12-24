# Hệ thống báo hỏng & sửa chữa trang thiết bị – Trường Đại học Y Hà Nội

Bài tập lớn ET3260 – Nhóm 4. Web cho 3 vai trò theo Quy trình sửa chữa, bảo trì trang thiết bị QT.06.QT&VT của Trường Đại học Y Hà Nội: **Đơn vị sử dụng** (cán bộ khoa, bộ môn, phòng ban) lập phiếu báo hỏng, **Quản lý** (cán bộ chuyên trách Phòng Quản trị và Vật tư - Trang thiết bị) tiếp nhận / phân công / nghiệm thu, **Kỹ thuật viên** (cán bộ kỹ thuật của phòng) kiểm tra và sửa. Luồng xử lý: khắc phục tại chỗ thì nghiệm thu, không khắc phục tại chỗ thì lập biên bản kiểm tra kỹ thuật (M.04) và chuyển phương án. Đặc tả đầy đủ trong [`SPEC.md`](SPEC.md).

Công nghệ: Node.js + Express, SQLite (`better-sqlite3`), giao diện EJS + CSS thuần, `express-session`, `bcrypt`, `multer` (ảnh lưu ở `uploads/yeu-cau/`). Không dùng thư viện xuất Excel / PDF: Excel là tệp `.csv` UTF-8 có BOM, PDF in bằng trình duyệt.

## Cài đặt và chạy

Cần Node.js ≥ 18.

```bash
npm install
npm run seed     # xóa và tạo lại CSDL data/csvc.db + dữ liệu mẫu
npm start        # http://localhost:3000 (đổi cổng: PORT=3100 npm start)
```

Chạy lại `npm run seed` bất cứ lúc nào để đưa dữ liệu về ban đầu (ngày giờ mẫu tính theo thời điểm chạy seed).

## Tài khoản mẫu

Mật khẩu chung cho mọi tài khoản: **`123456`**

| Vai trò | Email | Họ tên | Trang đầu sau đăng nhập |
|---|---|---|---|
| Quản lý | `quanly@hmu.edu.vn` | Nguyễn Thị Lan (P. QT&VT) | Danh sách yêu cầu |
| Kỹ thuật viên | `ktv.binh@hmu.edu.vn` | Trần Văn Bình (phụ trách A1, A2) | Việc được giao |
| Kỹ thuật viên | `ktv.hoa@hmu.edu.vn` | Lê Thị Hoa (phụ trách A6, A7) | Việc được giao |
| Kỹ thuật viên | `ktv.duc@hmu.edu.vn` | Phạm Minh Đức (phụ trách A3, A2) | Việc được giao |
| Đơn vị sử dụng | `dothutrang@hmu.edu.vn` | Đỗ Thu Trang (CB0215 · Bộ môn Vi sinh) | Yêu cầu của tôi |
| Đơn vị sử dụng | `vuquanghuy@hmu.edu.vn` | Vũ Quang Huy (CB0342 · Bộ môn Giải phẫu) | Yêu cầu của tôi |
| Đơn vị sử dụng | `hoangmaiphuong@hmu.edu.vn` | Hoàng Mai Phương (CB0478 · Phòng Quản lý Đào tạo Đại học) | Yêu cầu của tôi |

Tên người là tên giả. Chỉ email đuôi `@hmu.edu.vn` đăng nhập được.

Dữ liệu mẫu còn có 5 nhà trong khuôn viên số 1 Tôn Thất Tùng (A1 Nhà Điều hành, A2 Nhà Tiền lâm sàng, A3 Nhà làm việc, A6 Thư viện, A7), 21 phòng (giảng đường, phòng thực hành, phòng thí nghiệm, phòng làm việc, hội trường, phòng đọc), 88 thiết bị, 10 loại thiết bị theo phạm vi QT.06 (máy tính, máy in – photocopy, máy chiếu, điều hòa, thiết bị y tế, thiết bị thí nghiệm, mô hình giảng dạy, thiết bị điện tử, thiết bị áp lực, khác) và 26 yêu cầu ở đủ 8 trạng thái. Thiết bị dùng cho kịch bản demo SPEC 13.5 (`MC-A2301-01` máy chiếu A2-301, `DH-A1112-01` điều hòa A1-112) để ở trạng thái Hoạt động, chưa có yêu cầu nào.

Giao diện theo trang hmu.edu.vn: đầu trang trắng có logo Trường (`public/img/logo-hmu.png`), thanh menu đỏ đậm `#890C25`, nút `#B71A34`, chân trang nền `#181818`, phông Roboto. Logo tải từ hmu.edu.vn, chỉ dùng cho bài tập.

## Danh sách màn hình

Mã màn hình theo SPEC mục 8; ảnh mẫu ở `design/mockups/<mã>-*.png` (chỉ dùng để tham khảo bố cục, màu sắc đã đổi theo HMU).

| Mã | Màn hình | Vai trò | Đường dẫn |
|---|---|---|---|
| M01 | Đăng nhập | Tất cả | `/dang-nhap` |
| S01 | Yêu cầu của tôi | ĐVSD | `/don-vi/yeu-cau` |
| S02 | Gửi yêu cầu mới (ảnh, cảnh báo trùng) | ĐVSD | `/don-vi/gui-yeu-cau` |
| S03 | Chi tiết yêu cầu, Hủy, **In M.01** | ĐVSD | `/don-vi/yeu-cau/:id` |
| Q01 | Danh sách yêu cầu (ô số liệu, theo nhà, lọc, sắp xếp) | QL | `/quan-ly/yeu-cau` |
| Q02 | Chi tiết & xử lý: phân công, từ chối, đổi KTV, nghiệm thu, làm lại, duyệt biên bản & chuyển phương án, đóng; **In M.01 / M.04** | QL | `/quan-ly/yeu-cau/:id` |
| Q03 | Bảng phân công (khu vực phụ trách, công việc đã giao) | QL | `/quan-ly/phan-cong` |
| Q04 | Danh mục trang thiết bị (nhà, phòng, loại, thiết bị), Hồ sơ thiết bị, **In M.03** | QL | `/quan-ly/co-so-vat-chat` |
| Q05 | Quản lý KTV | QL | `/quan-ly/ky-thuat-vien` |
| Q06 | Sổ tiếp nhận thông báo sự cố (M.02): lọc khoảng ngày + nhà, **In sổ**, **Xuất Excel** | QL | `/quan-ly/so-tiep-nhan` |
| K01 | Việc được giao (nhóm theo nhà, 3 tab) | KTV | `/ky-thuat-vien/viec` |
| K02 | Chi tiết công việc: bắt đầu kiểm tra, báo kết quả *Đã khắc phục tại chỗ* (phần II M.01) hoặc *Không khắc phục tại chỗ* (biên bản M.04); **In M.01 / M.04** | KTV | `/ky-thuat-vien/viec/:id` |

### Trang in biểu mẫu (SPEC mục 9)

Khổ A4, bố cục theo mẫu giấy trong `docs/QT06-quy-trinh-sua-chua.pdf`: dòng đầu "Quy trình sửa chữa, bảo trì trang thiết bị · QT.06.QT&VT", ký hiệu mẫu ở góc phải. M.01 có "TRƯỜNG ĐẠI HỌC Y HÀ NỘI / ĐƠN VỊ: …" + quốc hiệu; M.02 không có đầu trang trường; M.03 có "TRƯỜNG ĐẠI HỌC Y HÀ NỘI / PHÒNG QUẢN TRỊ VÀ VẬT TƯ - TRANG THIẾT BỊ", không quốc hiệu; M.04 có "BỘ Y TẾ / TRƯỜNG ĐẠI HỌC Y HÀ NỘI" + quốc hiệu. Nút **In / Lưu PDF** mở hộp thoại in của trình duyệt (chọn *Lưu dưới dạng PDF* để ra tệp). Quyền kiểm tra ở server như trang chi tiết tương ứng.

| Mẫu | Đường dẫn | Ai in được | Nội dung |
|---|---|---|---|
| M.01 Phiếu yêu cầu sửa chữa | `/in/m01/:id` | ĐVSD (yêu cầu của mình), QL, KTV (việc đang được giao) | Phần I do đơn vị sử dụng lập (đơn vị, người lập phiếu); phần II các dòng KTV nhập (để trống nếu chưa có) |
| M.02 Sổ tiếp nhận thông báo sự cố | `/in/m02?tu=&den=&nha=` | QL | Theo bộ lọc của Q06, khổ ngang |
| M.03 Sổ theo dõi thiết bị (cột 1–8) | `/in/m03/:thietBiId` | QL | Một thiết bị, kèm số lần và nội dung sửa chữa, khổ ngang |
| M.04 Biên bản kiểm tra kỹ thuật | `/in/m04/:id` | QL, KTV (việc đang được giao) | Từ biên bản đang hiệu lực |

## Chạy test

```bash
npm test         # node --test test/*.test.js – mỗi tệp tự tạo CSDL tạm, không đụng data/csvc.db
```

| Tệp | Kiểm tra |
|---|---|
| `test/yeuCau.test.js` | Mọi dòng bảng chuyển trạng thái 5.1, chuyển trạng thái sai bị từ chối, BR-04/05/06/07/14, cập nhật thiết bị theo 6.3 |
| `test/kyThuatVien.test.js` | K01, K02 qua HTTP: BR-04, bắt đầu kiểm tra, báo kết quả tại chỗ; **biên bản M.04 thiếu trường / thiếu biện pháp bị từ chối**, lưu đúng biện pháp được đánh dấu |
| `test/soTiepNhanVaIn.test.js` | **Q06 chỉ lấy yêu cầu đã tiếp nhận** (bỏ Đã gửi, Từ chối, Đã hủy), lọc ngày / nhà, cột Ghi chú, CSV có BOM; quyền và nội dung các trang in M.01–M.04 |
| `test/danhMuc.test.js`, `test/nhanSu.test.js`, `test/quanLyCsvc.test.js` | Danh mục trang thiết bị (trùng mã, BR-10), tài khoản KTV và khu vực phụ trách, route Q03–Q05 |

## Cấu trúc

```
app.js                 máy chủ Express
db/schema.sql          12 bảng theo SPEC mục 10
services/yeuCau.js     logic nghiệp vụ: gửi yêu cầu và TOÀN BỘ chuyển trạng thái theo bảng 5.1 (BANG_CHUYEN)
services/truyVanQL.js, truyVanKtv.js, truyVanDanhMuc.js, truyVanPhanCong.js   truy vấn chỉ đọc cho từng màn hình
services/soTiepNhan.js sổ M.02 truy vấn trực tiếp từ yeu_cau (BR-15) + xuất CSV
services/truyVanIn.js  dữ liệu và quyền xem cho trang in M.01, M.04
services/danhMuc.js, nhanSu.js   ghi danh mục CSVC và tài khoản / khu vực KTV
routes/                đăng nhập, trang ĐVSD (donVi.js) / QL / KTV, inBieuMau.js (trang in /in/...)
views/                 giao diện EJS; views/in/ là trang in A4
public/css/style.css   giao diện chung (có phần cho điện thoại ≤ 640px); public/css/in.css cho trang in
lib/                   hằng số, giờ Việt Nam, menu theo vai trò
middleware/auth.js     phiên đăng nhập, chặn truy cập theo vai trò (ở server)
scripts/seed.js        tạo dữ liệu mẫu
test/                  test tự động (node --test)
```

Giao diện dùng được trên điện thoại: ở bề rộng ≤ 640px các bảng chuyển thành thẻ, menu xuống dòng, nút / ô chọn cao tối thiểu 40px; trang in co theo màn hình, bảng nhiều cột cuộn ngang trong khung.

## Tiến độ

- [x] Đợt 1: CSDL, dữ liệu mẫu, khung giao diện, đăng nhập và chuyển trang theo vai trò
- [x] Đợt 2: màn hình người báo hỏng (S01, S02, S03)
- [x] Đợt 3: Quản lý – Q01 Danh sách yêu cầu, Q02 Chi tiết & xử lý
- [x] Đợt 4: Kỹ thuật viên – K01 Việc được giao, K02 Chi tiết (bắt đầu kiểm tra, báo kết quả tại chỗ)
- [x] Đợt 5: Q03 Bảng phân công, Q04 Danh mục CSVC (Hồ sơ thiết bị), Q05 Quản lý KTV
- [x] Đợt 6: K02 nhánh *Không khắc phục tại chỗ* (biên bản M.04), Q06 Sổ tiếp nhận M.02 (in, xuất Excel), trang in M.01–M.04, rà giao diện điện thoại
- [x] Nhánh `hmu-qt06`: chuyển sang Trường Đại học Y Hà Nội. Người báo hỏng là đơn vị sử dụng (không còn sinh viên), email `@hmu.edu.vn`, giao diện theo hmu.edu.vn, nhà A1–A7, loại thiết bị theo phạm vi QT.06, mẫu in M.01–M.04 theo bản giấy của Trường

Thư mục `frontend/`, `backend/` và `index.html` ở gốc là bản thử giao diện tĩnh cũ (chạy trên GitHub Pages), không dùng cho ứng dụng này.
