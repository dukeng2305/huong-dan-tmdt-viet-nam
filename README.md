# Soạn hồ sơ thương mại điện tử Việt Nam

Công cụ AI cho người chuẩn bị thông báo hoặc đăng ký website/app thương mại điện tử. Nhập tên website/app và mô tả chức năng. Công cụ trả về hướng thủ tục, từng chính sách, nội dung điền hồ sơ và danh sách dữ kiện cần xác nhận. Mỗi mục có nút sao chép.

## Chạy thử

Cần Node.js 22 trở lên và một khóa OpenAI API. Tạo file `.env` tại thư mục dự án với nội dung sau, rồi thay giá trị mẫu bằng khóa của bạn:

```dotenv
OPENAI_API_KEY=your_api_key
```

```bash
node --env-file=.env server.mjs
```

Mở [http://localhost:3000](http://localhost:3000). Có thể đặt `OPENAI_MODEL` để chọn model hỗ trợ Structured Outputs.

**Ví dụ nhập**

- Tên: Cửa hàng vòng tay ABC
- Chức năng: Khách chọn đá, tự thiết kế vòng, đặt đơn trên web và nhận hàng thu COD.

## Rà soát trước khi nộp

- Điền các giá trị được đánh dấu `[Cần xác nhận]` và đối chiếu chính sách với hoạt động thực tế. Tránh nhập CCCD, khóa API hoặc dữ liệu khách hàng vào biểu mẫu. Tên và mô tả nhập vào được gửi tới API để tạo nội dung.
- Khi biểu mẫu có cả ô chữ và chỗ tải PDF, kiểm tra cả hai. Hồ sơ được người dùng rà soát và tự nộp trên cổng.
- Để cung cấp bản dùng trực tuyến, chạy trên máy chủ Node qua HTTPS, đặt khóa API ở máy chủ và cấu hình giới hạn sử dụng API.

## Nguồn đối chiếu

- [Nghị định 248/2026/NĐ-CP và phụ lục](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/7/248-ndcp.signed.pdf)
- [Cổng Dịch vụ công quốc gia](https://dichvucong.gov.vn/)
- [Hướng dẫn trên Online.gov.vn](https://online.gov.vn/tin-tuc?danhMuc=H%C6%B0%E1%BB%9Bng+d%E1%BA%ABn)
