# Hệ thống Quản lý Tàu cá và Truy xuất Nguồn gốc Thủy sản (Vessel Management & Seafood Traceability System)

> **Vai trò:** Phân tích & Thiết kế Hệ thống
>
> **Công cụ & Chuẩn mô hình hóa:** Draw.io (diagrams.net), UML 2.5 (Use Case, Activity, Sequence, Class), DFD, ERD (Chen & Relational), BFD, WBS.

## 1. Tổng quan Dự án & Bài toán Nghiệp vụ

Dự án mô hình hóa và thiết kế **Hệ thống Quản lý Tàu cá và Truy xuất Nguồn gốc Thủy sản**, phục vụ công tác quản lý nhà nước thuộc cơ cấu tổ chức của **Tổng cục Thủy sản** (gồm **Cục Thủy sản** với các phòng/trung tâm chuyên môn và **Cục Kiểm ngư**).

### Mục tiêu nghiệp vụ chính:

* **Số hóa quy trình hành chính:** Chuẩn hóa quy trình đăng ký, xét duyệt hồ sơ chủ tàu, tàu cá và chuyến đánh bắt.

* **Giám sát khai thác & Chống vi phạm vùng biển:** Theo dõi hải trình tàu cá theo thời gian thực thông qua thiết bị định vị, tự động phát hiện và cảnh báo vi phạm vùng biển.

* **Quản lý hạn ngạch ngư trường:** Kiểm soát mật độ tàu cá (`SoLuongTauHienTai` so với `SoLuongTauToiDa`) tại từng ngư trường và khuyến nghị vùng đánh bắt phù hợp.

* **Truy xuất nguồn gốc thủy sản (Traceability):** Ghi nhận nhật ký đánh bắt chi tiết theo từng mẻ cá, tọa độ kéo lưới và sản lượng theo loài thủy sản, làm cơ sở cấp chứng từ xác nhận nguồn gốc.

* **Hỗ trợ an toàn hàng hải:** Tích hợp dữ liệu khí tượng thủy văn, cung cấp thông tin thời tiết và cảnh báo đường đi của bão kịp thời cho tàu cá.

## 2. Các bên liên quan & Tác nhân Hệ thống

| Tác nhân | Vai trò & Tương tác chính | 
| ----- | ----- | 
| **Cơ quan quản lý (Admin)** | Xét duyệt hồ sơ chủ tàu/tàu cá/chuyến đánh bắt; quản lý thông tin ngư trường; giám sát đội tàu; xử lý vi phạm vùng biển; xem báo cáo thống kê và cấp chứng từ nguồn gốc. | 
| **Chủ tàu (Vessel Owner)** | Đăng ký/cập nhật hồ sơ chủ tàu & tàu cá; đăng ký chuyến đánh bắt; xem khuyến nghị ngư trường; cập nhật trạng thái rời/cập cảng; ghi nhật ký đánh bắt; theo dõi hải trình đội tàu và nhận cảnh báo bão. | 
| **Cơ quan khí tượng** | Cung cấp và cập nhật dữ liệu dự báo thời tiết, thông tin bão và lộ trình di chuyển của bão vào hệ thống. | 
| **Hệ thống / Thiết bị định vị** | Tự động gửi dữ liệu tọa độ, vận tốc, hướng di chuyển của tàu cá theo thời gian thực để phục vụ giám sát hải trình và phát hiện vi phạm. | 

## 3. Phạm vi Yêu cầu Hệ thống

### 3.1. Yêu cầu Chức năng

Hệ thống được phân rã thành **5 phân hệ chức năng cốt lõi**:

1. **Quản lý thông tin đăng ký:** Đăng ký & duyệt thông tin chủ tàu (`1.1`), đăng ký & duyệt thông tin tàu cá (`1.2`), theo dõi trạng thái hồ sơ và cập nhật thông tin (`1.3`).

2. **Quản lý hoạt động đánh bắt:**

   * Đăng ký & duyệt chuyến đánh bắt (`2.1`), khuyến nghị vùng đánh bắt phù hợp (`2.2`).

   * Giám sát tàu cá (`2.3`): Cập nhật trạng thái cập/rời cảng (`2.3.1`), cập nhật nhật ký đánh bắt (`2.3.2`), theo dõi hải trình (`2.3.3`), phát hiện vi phạm vùng biển (`2.3.4`).

   * Truy xuất nhật ký đánh bắt (`2.4`) và truy xuất nguồn gốc thủy sản (`2.5`).

3. **Quản lý ngư trường:** Cập nhật/tra cứu thông tin ngư trường cho phép đánh bắt (`3.1`) và theo dõi hoạt động khai thác tại từng ngư trường (`3.2`).

4. **Thống kê & Báo cáo:** Thống kê bão (`4.1`), thống kê số lượng vi phạm vùng biển (`4.2`), thống kê sản lượng thủy hải sản đánh bắt theo ngư trường (`4.3`).

5. **Khí tượng thủy văn:** Cập nhật và phân phối thông tin thời tiết (`5.1`) và cảnh báo bão (`5.2`).

### 3.2. Yêu cầu Phi chức năng

Bên cạnh các yêu cầu chức năng, hệ thống cần đảm bảo các tiêu chí phi chức năng sau:

* **Phân quyền & Xác thực:** Xác thực tài khoản và phân quyền chặt chẽ theo từng vai trò người dùng (Chủ tàu, Quản trị viên).

* **Hiệu suất:** Đảm bảo khả năng xử lý dữ liệu lớn và cập nhật thời gian thực (real-time) từ nhiều tàu cá hoạt động đồng thời.

* **Bảo mật:** Bảo vệ an toàn dữ liệu người dùng và thông tin khai thác, ngăn chặn truy cập trái phép và rò rỉ thông tin.

* **Tính ổn định & Khả dụng:** Hệ thống duy trì hoạt động ổn định, kể cả trong điều kiện kết nối mạng yếu hoặc gián đoạn khi tàu hoạt động ngoài khơi.

* **Khả năng mở rộng:** Kiến trúc linh hoạt, dễ dàng mở rộng thêm tính năng mới và tích hợp với các thiết bị IoT, thiết bị định vị hàng hải...

* **Thân thiện người dùng:** Giao diện trực quan, dễ thao tác, đáp ứng tốt cho nhiều nhóm đối tượng sử dụng khác nhau (ngư dân, cán bộ quản lý, lãnh đạo...).

* **Tương thích đa thiết bị:** Hỗ trợ vận hành đồng bộ trên cả máy tính và thiết bị di động.

## 4. Danh mục Tài liệu & Sơ đồ Thiết kế

Toàn bộ bản vẽ phân tích và thiết kế hệ thống được tổng hợp trong tệp `DIAGRAMS.drawio`, bao phủ đầy đủ vòng đời từ khảo sát tổ chức, lập kế hoạch đến thiết kế chi tiết:

| Nhóm tài liệu | Loại sơ đồ | Nội dung chi tiết | 
| ----- | ----- | ----- | 
| **Quản trị & Tổ chức** | **Organizational Chart** | Sơ đồ cơ cấu tổ chức Tổng cục Thủy sản (Cục Thủy sản & Cục Kiểm ngư). | 
|  | **WBS (Work Breakdown Structure)** | Phân rã công việc dự án qua 6 giai đoạn: *Khởi động → Lập kế hoạch → Thiết kế → Phát triển → Kiểm thử → Kết thúc*. | 
| **Phân tích Yêu cầu** | **BFD (Business Function Diagram)** | Sơ đồ phân rã chức năng 3 cấp cho toàn bộ 5 phân hệ. | 
|  | **Use Case Diagrams** | Gồm sơ đồ Use Case tổng quát, sơ đồ chi tiết theo từng phân hệ và sơ đồ tổng hợp toàn hệ thống (thể hiện rõ quan hệ `<<include>>`, `<<extend>>` và cơ chế xác thực). | 
| **Phân tích Luồng dữ liệu** | **DFD (Data Flow Diagrams)** | Gồm DFD mức ngữ cảnh (Mức 0), DFD mức 1 (Phân hệ 1 & Phân hệ 2) và DFD mức 2 (chi tiết chức năng 2.3 Giám sát tàu cá). | 
| **Thiết kế Dữ liệu** | **ERD (Conceptual - Chen)** | Mô hình thực thể - kết hợp mức khái niệm, thể hiện kế thừa `IS-A`, thực thể yếu và bản số quan hệ. | 
|  | **Relational Database Schema** | Lược đồ cơ sở dữ liệu quan hệ chuẩn hóa gồm **16 bảng** đầy đủ khóa chính (`PK`), khóa ngoại (`FK`) và bảng trung gian. | 
| **Thiết kế Hành vi & Chi tiết** | **Activity Diagrams (Swimlane)** | Mô tả luồng nghiệp vụ phân 3 làn (`Chủ tàu` – `Hệ thống` – `CSDL`) cho các quy trình: *Đăng ký chuyến đánh bắt*, *Giám sát đội tàu*, *Cập nhật trạng thái rời/cập cảng*, *Theo dõi hải trình* và *Cập nhật nhật ký đánh bắt*. | 
|  | **Sequence Diagrams (BCE)** | Sơ đồ tuần tự theo mô hình **Boundary – Control – Entity** cho cả nhóm chức năng Quản lý (duyệt hồ sơ, duyệt chuyến, khuyến nghị ngư trường) và nhóm chức năng Chủ tàu (sử dụng đầy đủ khung `ref`, `loop`, `alt`, `break`). | 
|  | **Class Diagrams (BCE)** | Sơ đồ lớp thiết kế chi tiết các thành phần giao diện (`<<boundary>>`), điều khiển (`<<control>>`) và thực thể (`Entity`) kèm thuộc tính và phương thức. | 

## 5. Điểm nhấn Kiến trúc Dữ liệu & Nghiệp vụ

### Kiến trúc Cơ sở dữ liệu (16 bảng quan hệ)

Hệ thống dữ liệu được tổ chức thành 4 cụm thực thể chính:

* **Tài khoản & Phân quyền:** `APP_USER` (kế thừa `IS-A` sang `CHỦ TÀU` và `ADMIN`).

* **Phương tiện & Nghề nghiệp:** `TÀU CÁ`, `NGHỀ`, `TÀU_NGHỀ` (lưu vùng hoạt động và nghề chính).

* **Khai thác, Giám sát & Truy xuất:** `NGƯ TRƯỜNG`, `CHUYẾN ĐÁNH BẮT`, `LOG_HẢI TRÌNH`, `VI PHẠM`, `MẺ CÁ`, `THỦY SẢN`, `DANHBAT_THUYSAN`.

* **Khí tượng thủy văn:** `THỜI TIẾT`, `BÃO`, `LOG_ĐƯỜNG ĐI BÃO`.

### Ràng buộc Nghiệp vụ tiêu biểu

* **Kiểm soát điều kiện đăng ký chuyến:** Chỉ cho phép đăng ký đối với tàu đã được duyệt hồ sơ, đang ở trạng thái *"Đang chờ | Chưa đăng ký"* và ngư trường đích chưa vượt quá sức chứa tối đa (`SoLuongTauHienTai < SoLuongTauToiDa`).

* **Kiểm soát trạng thái rời/cập cảng:** Tàu chỉ được phép chuyển sang *"Đang hoạt động"* (Rời cảng) khi chuyến đánh bắt mới nhất đã có trạng thái *"Đã duyệt"*. Khi *"Cập cảng"*, chuyến chuyển sang *"Hoàn thành"* và tàu trở về trạng thái chờ.

* **Ràng buộc ghi nhật ký đánh bắt:** Hệ thống chỉ cho phép nhập thông tin mẻ cá và chi tiết sản lượng thủy sản khi chuyến đánh bắt mới nhất của tàu đang ở trạng thái *"Đang đánh bắt"*.

## 6. Hướng dẫn xem Sơ đồ

1. Tải tệp `DIAGRAMS.drawio` từ kho lưu trữ này.

2. Truy cập [app.diagrams.net](https://app.diagrams.net/) (hoặc mở bằng ứng dụng Desktop **draw.io** / tiện ích mở rộng *Draw.io Integration* trên VS Code).

3. Chọn **Open Existing Diagram** và mở tệp `DIAGRAMS.drawio` để xem đầy đủ 19 trang sơ đồ ở chất lượng vector.
