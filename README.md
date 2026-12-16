# Phiếu báo giá dự kiến Happy One Elite

Web tính PTG dự kiến theo file **FINAL-HPOEL_PTG.xlsx** của CĐT (phát hành 11/11/2026). Không có giỏ hàng: nhập **diện tích tim tường** và **đơn giá** → web ra giá bán (= DT tim tường × đơn giá) và phiếu theo phương thức đã chọn.

## Cách dùng
1. Chọn loại sản phẩm (diện tích tim tường tự điền: 1PN 36 m², 1PN+ 61 m², 2PN 70 m², 2PN-SV 70 m², 2PN+ / 3PN 105 m², sửa được), nhập mã căn, đơn giá (triệu/m², chưa VAT); DT thông thủy tự điền = tim tường − 4 m² (1PN, 1PN+) hoặc − 6 m² (2PN, 2PN-SV, 2PN+ / 3PN), sửa được (dùng để tính ưu đãi phí quản lý). Tiền đặt chỗ, mua sỉ, KHTT nằm trong mục thu gọn, bấm vào mới mở.
2. Chọn phương thức thanh toán (1 trong 7, hoặc "Cả 7 phương thức").
3. Chọn ưu đãi ngày mở bán (1–3% hoặc tự nhập), KSNV, khách hàng thân thiết, mua sỉ, tặng 12 tháng phí quản lý (20.000đ × DT thông thủy × 12, trừ vào giá bán – cần nhập DT thông thủy). Tiền đặt chỗ mặc định 50.000.000 đ: hiện thành dòng riêng và được trừ ở Đợt 1 ký VBTT.
4. Bấm **Lưu ảnh** hoặc **Tải Excel**.

## 7 phương thức (theo file CĐT)
| Phương thức | CK theo TĐTT |
|---|---|
| Không vay – Chuẩn | 2% |
| Không vay – Linh hoạt | 0% |
| Không vay – Nhanh 40% | 6% |
| Không vay – Nhanh 65% | 10% |
| Không vay – Nhanh 90% | 17% |
| Có vay – Đối ứng | HTLS 24 tháng |
| Có vay – Linh hoạt | HTLS 24 tháng |

Công thức: Tổng ưu đãi = Giá bán × (mở bán + KHTT + mua sỉ + CK TĐTT) + phí quản lý 12 tháng. VAT = 10% giá sau ưu đãi, KPBT = 2%. Giai đoạn VBTT tính trên giá sau ưu đãi (chưa VAT); giai đoạn HĐMB tính trên giá gồm VAT, đợt ký HĐMB thu thêm VAT của giai đoạn VBTT; KPBT thu khi bàn giao. Ưu đãi KSNV trừ thẳng vào Đợt 1 giai đoạn VBTT (không làm đổi VAT).

## Sửa chính sách
Diện tích mặc định theo loại: bảng `TYPES`. Khi CĐT ra chính sách chính thức: sửa bảng `METHODS` ở đầu phần script trong `index.html` (tỷ lệ từng đợt, CK), và `DEF_VBTT`, `DEF_HDMB`, `DEF_BG` (ngày mặc định).

Phiếu ảnh: bảng tiến độ giãn rộng cho dễ đọc, dư khoảng trắng thì cắt bớt (không cố định khổ A4); ưu đãi 0% không ghi; số quan trọng (giá sau ưu đãi, còn phải TT Đợt 1, các đợt từ 10%) tô vàng. Nút Tải PDF khi chọn cả 7 PTTT, nút Tải ảnh dưới từng ảnh. Excel vừa 1 trang A4; tông màu theo bộ nhận diện dự án (vàng ánh kim như bao thư dự án #cdb274; web kiểu GSL: thanh trên đậm #4a3b1f, nền nhạt, khung trắng).

## Cập nhật web (để điện thoại tự lấy bản mới)
Mỗi lần sửa web, đổi chuỗi `VERSION` trong `index.html` và nội dung file `version.txt` thành cùng một giá trị mới (ví dụ `20261217a`). Trang đang mở trên điện thoại sẽ tự tải lại bản mới trong vòng 30 giây hoặc khi mở lại trang.
