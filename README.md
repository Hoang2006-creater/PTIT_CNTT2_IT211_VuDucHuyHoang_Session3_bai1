1. Khái niệm Web Service 📡
   Web Service là một hệ thống phần mềm cho phép các ứng dụng khác nhau (có thể viết bằng ngôn ngữ lập trình khác nhau, chạy trên nền tảng khác nhau) giao tiếp và trao đổi dữ liệu qua mạng Internet. Nó hoạt động dựa trên các chuẩn mở như HTTP, XML, JSON.

Ví dụ thực tế:

Dịch vụ thanh toán trực tuyến (PayPal API, Momo API) cho phép website thương mại điện tử tích hợp chức năng thanh toán.

Google Maps API cho phép ứng dụng hiển thị bản đồ, tìm đường.

2. Bảng so sánh SOAP và REST 
   Tiêu chí	SOAP	REST
   Giao thức truyền tải	Chủ yếu dùng HTTP, nhưng cũng hỗ trợ SMTP, TCP…	Chủ yếu dùng HTTP (GET, POST, PUT, DELETE)
   Định dạng dữ liệu chính	XML (bắt buộc, theo chuẩn SOAP)	JSON, XML, hoặc bất kỳ định dạng nào (phổ biến nhất là JSON)
   Trạng thái	Có thể stateful hoặc stateless	Thường stateless (mỗi request độc lập)
   Tính dễ dàng triển khai	Phức tạp hơn, cần nhiều cấu hình, chuẩn nghiêm ngặt	Đơn giản, dễ triển khai, dễ tích hợp với web hiện đại


3. Chuyển đổi JSON sang XML 
   JSON mẫu (giả sử):

xml
<student>
<id>SV001</id>
<name>Nguyen Van A</name>
<age>20</age>
<subjects>
<subject>Math</subject>
<subject>Physics</subject>
<subject>English</subject>
</subjects>
</student>
4. Ưu điểm của JSON so với XML 
   Nhẹ hơn, ít ký tự hơn: JSON bỏ qua các thẻ đóng/mở dài dòng như XML, giúp giảm dung lượng truyền tải.

Dễ đọc và dễ parse: JSON có cấu trúc gần với đối tượng trong lập trình, dễ dàng ánh xạ sang các ngôn ngữ như JavaScript, Python.

Hiệu năng cao hơn: Do đơn giản và gọn nhẹ, JSON thường được xử lý nhanh hơn XML.