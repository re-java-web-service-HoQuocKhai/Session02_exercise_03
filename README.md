Dưới đây là phần phân tích và giải quyết cho **Phần 1 - Phân tích logic** dựa trên yêu cầu của bài tập [Vận dụng chuyên sâu - Tối ưu và Kiểm soát API Quản lý Kho hàng](https://portal.rikkei.edu.vn/learn/194/homework/8798):

### 1. Vai trò của HTTP Status Codes trong việc xây dựng API vững chắc (Robust API)

HTTP Status Codes (Mã trạng thái HTTP) đóng vai trò như một "ngôn ngữ giao tiếp tiêu chuẩn" giữa Client (ứng dụng gọi API) và Server (nơi cung cấp API). Vai trò cụ thể bao gồm:

* **Tính minh bạch và dễ dự đoán:** Các mã trạng thái được phân loại theo từng nhóm (2xx: Thành công, 4xx: Lỗi từ phía client, 5xx: Lỗi từ phía server). Client chỉ cần đọc mã này là biết ngay kết quả của request mà chưa cần quan tâm đến nội dung (body) trả về.
* **Tối ưu hóa xử lý lỗi:** Giúp các frontend developer, mobile developer dễ dàng viết logic rẽ nhánh (`if-else` hoặc `try-catch`) để xử lý từng kịch bản cụ thể (ví dụ: 401 thì đẩy về trang đăng nhập, 403 thì báo không có quyền, 400 thì hiển thị lỗi validation).
* **Chuẩn hóa API:** Giúp hệ thống tuân thủ kiến trúc RESTful, thân thiện với các công cụ giám sát (monitoring tools) và dễ dàng bảo trì.

### 2. Tác hại của việc trả về `null` thay vì `ResponseEntity` kèm `HttpStatus.NOT_FOUND`

Khi server tìm kiếm một mặt hàng (Item) theo ID nhưng không thấy và quyết định trả về `null` thay vì báo lỗi 404, điều này sẽ gây ra những hậu quả nghiêm trọng cho Client:

* **Gây nhầm lẫn trạng thái (False Positive):** Dù trả về `null`, Spring Boot mặc định vẫn có thể gắn mã trạng thái là **`200 OK`** cho request đó. Client nhận được mã 200 sẽ lầm tưởng rằng request đã thành công trót lọt.
* **Gây sập ứng dụng Client (Crash):** Vì client đinh ninh là request thành công (mã 200), nó sẽ tiến hành truy xuất dữ liệu (ví dụ: `item.name`, `item.price`). Do dữ liệu thực tế là `null` hoặc chuỗi rỗng `{}`, quá trình này sẽ lập tức quăng lỗi `Null Reference` hoặc `Undefined`, làm sập ứng dụng hoặc trắng màn hình.
* **Khó debug:** Việc không có mã 404 khiến việc theo dõi và tìm ra nguyên nhân (là do ID sai hay do lỗi server) tốn rất nhiều thời gian. Việc dùng `ResponseEntity` để chủ động trả về `HttpStatus.NOT_FOUND` (404) sẽ giúp client dừng ngay tiến trình xử lý dữ liệu và hiện thông báo thân thiện (ví dụ: "Sản phẩm không tồn tại").

### 3. Tại sao `Jackson Dataformat XML` là cần thiết cho Content Negotiation với XML?

**Content Negotiation** (Đàm phán nội dung) là cơ chế cho phép Client yêu cầu định dạng dữ liệu mình muốn (JSON, XML, v.v.) thông qua header `Accept` trong HTTP Request.

* **Lý do cần Jackson Dataformat XML:** Mặc định, Spring Boot (thông qua `@RestController`) đã tích hợp sẵn bộ chuyển đổi `Jackson` nhưng chỉ dành riêng cho **JSON**. Nó không tự động hiểu và chuyển đổi các đối tượng Java sang XML được.
* **Giải pháp:** Khi bạn thêm thư viện `jackson-dataformat-xml` vào file `pom.xml` (hoặc `build.gradle`), bạn đang cung cấp cho Spring Boot một "bộ dịch thuật" (HttpMessageConverter) chuyên biệt cho XML. Từ đó, nếu Client gửi request với header `Accept: application/xml`, hệ thống mới có khả năng tự động serialize (biến đổi) đối tượng `Item` thành cấu trúc XML và trả về một cách chính xác.