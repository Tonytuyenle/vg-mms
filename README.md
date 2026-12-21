# VG-MMS · Hệ thống quản trị Marketing

Phần mềm giao việc, báo cáo ngày, KPI và thưởng cho phòng Marketing Công ty TNHH Hợp tác Vũ Gia (thương hiệu Lock&King và Takin), theo đề án VG-MMS/DA-01.

## Chạy thử

Mở `index.html` trực tiếp trên trình duyệt: ứng dụng chạy ở chế độ ngoại tuyến, dữ liệu lưu trong trình duyệt (localStorage) và có ô "Xem thử với tư cách" để xem từng vai trò.

Bản dùng chung cho cả phòng chạy trên nền Claude (artifact), đăng nhập bằng tài khoản Claude của từng người, dữ liệu lưu trong kho `mm_*`.

## Phân hệ

- Phòng Marketing 3D: sa bàn văn phòng 3D (three.js) chạy theo quy trình 7 bước, dùng tên nhân sự, bảng việc, sản lượng tháng và báo cáo ngày thật từ phần mềm.
- Tổng quan: thẻ chỉ số, điểm KPI theo nhân sự, sản lượng theo thương hiệu, cảnh báo hạn.
- Theo dõi nhân sự: lịch tháng, báo cáo và công việc theo từng ngày, toàn bộ việc trong tháng, KPI tháng của từng người.
- Công việc: việc theo KPI và việc ngoài KPI theo hạng mục (CEO giao thêm hoặc nhân viên tự đề xuất, vẫn qua nghiệm thu); mã việc LK/TK-DES/MED/SOC-xxxx, giao → thực hiện → nộp minh chứng → nghiệm thu (≥ 80/100).
- Báo cáo ngày (hạn 17:30), KPI (80% cá nhân + 20% phòng, trần 120%), Thưởng và khóa kỳ (thưởng doanh số 0,03%).
- Nhân sự và phân quyền, ảnh đại diện tải lên trong phần mềm (lưu trong kho dữ liệu, không lưu trong repo) (CEO, TC/KSNB, nhân viên, chỉ xem), Nhật ký thay đổi.

## Lộ trình

Bản chính thức dự kiến: Python + PostgreSQL, tên miền marketing.locknking.com.
