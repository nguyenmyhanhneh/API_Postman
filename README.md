# 🚀 API Automation Testing - Recruitment System

Dự án thực hành kiểm thử tự động (QA Automation) cho hệ thống quản lý ứng viên, tập trung vào việc xác thực hiệu năng và logic nghiệp vụ của RESTful API.

## 🔗 Live Postman Collection
> **Lưu ý:** Bạn có thể nhập link này trực tiếp vào Postman để kiểm tra toàn bộ kịch bản và mã nguồn JavaScript.
> [👉 Truy cập Postman Collection tại đây](https://api.postman.com/collections/51379608-dd99dc48-0771-4c1b-97e3-32e2773546db?access_key=PMAT-01KMNTZDPVZ6FPKEAYYZJSNHX1)

## 🎯 Các kịch bản kiểm thử (Test Cases)
Dự án bao quát trọn vẹn chu trình dữ liệu (CRUD) với các kỹ thuật kiểm thử thực tế:

1. **GET List Users:** Kiểm tra tính sẵn sàng của hệ thống và cấu trúc danh sách ứng viên (Status 200).
2. **GET Single User:** Truy vấn chi tiết ứng viên theo ID, xác thực tính chính xác của dữ liệu trả về.
3. **POST Create:** Mô phỏng luồng đăng ký ứng viên mới với dữ liệu JSON (Status 201).
4. **Negative Testing (Bug Found):** Thử nghiệm gửi dữ liệu rỗng (Empty Body) để kiểm tra lớp xác thực (Validation). 
   - *Phát hiện:* Hệ thống hiện tại đang gặp lỗi logic khi vẫn cho phép tạo hồ sơ rỗng.
5. **DELETE Candidate:** Kiểm tra logic xóa hồ sơ và xác thực cờ hiệu `isDeleted: true`.

## 💡 Điểm nhấn kỹ thuật (Key Highlights)
* **Automation Scripts:** Sử dụng JavaScript để viết các hàm `pm.test` tự động kiểm tra Status Code, Response Time và Schema dữ liệu.
* **Negative Testing:** Không chỉ test trường hợp đúng (Positive), dự án còn tập trung tìm lỗi logic hệ thống qua các kịch bản sai.
* **CRUD Flow:** Đảm bảo một vòng đời dữ liệu hoàn chỉnh từ khi tạo mới đến khi xóa bỏ.

## 🛠️ Công nghệ sử dụng
* **Platform:** Postman v11 (Desktop Agent)
* **Scripting:** JavaScript (Postman Sandbox)
* **API Data:** DummyJSON (RESTful API Service)
