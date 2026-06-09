# Tiến Lên Pro (Đa Người Chơi)

Web ghi điểm “Tiến Lên” cho nhiều người chơi — có thể thêm người khi đang chơi, quản lý nhiều ván, đánh dấu vắng mặt theo từng ván và tổng kết xếp hạng tự động.

> Project dạng **web tĩnh 1 file**: toàn bộ code nằm trong `index.html` (CSS/JS tải từ CDN).

---

## Demo nhanh / Cách chạy
1. Mở file `index.html` trong trình duyệt (Chrome/Edge/Firefox).
2. Bắt đầu nhập tên người chơi và tiến hành ghi điểm.

Không cần cài đặt npm / build.

---

## Hướng dẫn sử dụng
### Bước 1 — Setup người chơi
- Nhập tên người chơi vào danh sách.
- Có thể **Thêm Người Chơi Mới** / **Xóa người chơi** (yêu cầu tối thiểu 2 người).
- Tùy chọn **Luật chơi Tổng Bằng Không (Hòa Cả Làng)**:
  - Khi bật: tổng điểm của một ván “gần nhất” được kiểm tra phải **bằng 0** trước khi thêm ván mới.

Nhấn **Bắt đầu Trận Đấu** để chuyển sang màn ghi điểm.

### Bước 2 — Ghi điểm & quản lý ván
- Bảng sẽ hiển thị danh sách ván theo thứ tự, mỗi ván gồm cột điểm cho từng người.
- Với mỗi ô điểm:
  - Nhập số điểm thắng/thua (hệ thống dùng dấu **+/-** theo giá trị bạn nhập).
- **Báo vắng mặt**:
  - Bấm nút 👤🚫 trên từng ván cho một người sẽ đánh dấu vắng mặt ở ván đó.
  - Khi vắng: điểm ván sẽ được gán về **0** và ô nhập bị disable.
- **Thao tác ván**:
  - **Thêm Ván Mới**: tạo một ván mới cho tất cả người chơi hiện có.
  - **Xóa ván**: xóa ván tương ứng (có xác nhận).
- **Thêm người chơi giữa trận**:
  - Nút **Thêm Người Chơi Giữa Trận** mở hộp thoại nhập tên.
  - Người mới sẽ được thêm vào bảng và được mặc định **vắng mặt (0 điểm)** cho các ván đã diễn ra trước đó.
- **Tính Nhanh Ván Cuối**:
  - Tự động bù điểm để đảm bảo điều kiện “tổng bằng 0” khi còn đúng **1 người trống điểm** (trong những người đang không vắng).

Khi xong, nhấn **CHƠI XONG & KẾT THÚC** để xem tổng kết.

### Bước 3 — Tổng kết
- Hiển thị:
  - **Podium**: Nhà vô địch (top 1) và Kỷ lục bốt điểm (bottom 1).
  - **Bảng xếp hạng chi tiết**: sắp xếp theo tổng điểm (cao → thấp).
  - **Biểu đồ trực quan**: thanh tỷ lệ so với giá trị tuyệt đối lớn nhất.
- Có nút:
  - **Quay lại sửa ván bài**
  - **Bắt đầu Trận mới**

---

## Luật “Tổng bằng không” (Zero-sum)
- Khi bật luật này:
  - Trước khi thêm ván mới, hệ thống sẽ kiểm tra **tổng điểm của ván trước đó**.
  - Khi kết thúc trận, hệ thống sẽ cảnh báo nếu phát hiện ván có tổng khác 0.

---

## Ghi chú kỹ thuật
- Công nghệ: **HTML + Tailwind CSS (CDN) + FontAwesome (CDN) + JavaScript (nằm trong `index.html`)**.
- State hiện tại chỉ lưu trong RAM (không có lưu localStorage/server).
  - Dùng nút **Làm mới trận** sẽ xóa toàn bộ dữ liệu đang có.

---

## File trong repo
- `index.html`: Giao diện + toàn bộ logic JS.
- `README.md`: Tài liệu hướng dẫn (file này).

