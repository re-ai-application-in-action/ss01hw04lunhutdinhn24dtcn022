# BÀI 4: Phân tích & Lựa chọn (Tối ưu hóa hiệu năng) (100 điểm)

### 1. Đáp án lựa chọn

**Prompt 2**

### 2. Lý do lựa chọn dựa trên tiêu chuẩn thiết kế prompt

- **Tính cụ thể và Ràng buộc (Constraints):** Prompt 2 cung cấp ngữ cảnh công nghệ rõ ràng bằng cách chỉ định cụ thể giải pháp cần sử dụng (**Java Stream API**) và đặt ra mục tiêu đầu ra rõ ràng (**ngắn gọn và dễ bảo trì**). Việc định hướng chi tiết này giúp AI nắm bắt chính xác yêu cầu nghiệp vụ, đi thẳng vào bản chất vấn đề để trả về kết quả tối ưu ngay từ lần đầu tiên, từ đó tiết kiệm tối đa lượng token tiêu thụ và thời gian xử lý.
- **Hạn chế của Prompt 1:** Prompt 1 đưa ra một yêu cầu quá mơ hồ và chung chung (_"chạy nhanh hơn"_). Đối với một vòng lặp cơ bản trên tập dữ liệu nhỏ, mục tiêu này thiếu bối cảnh thực tế, dễ dẫn đến việc AI phản hồi lan man hoặc "ảo tưởng" ra những giải pháp phức tạp hóa mã nguồn một cách không cần thiết (Premature Optimization), gây lãng phí tài nguyên và tốn thời gian hiệu chỉnh lại.
