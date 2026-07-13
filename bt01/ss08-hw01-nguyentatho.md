# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON (100 điểm)

'''  
Hãy đóng vai một Senior Java Developer phát triển hệ thống ngân hàng.
Nhiệm vụ của bạn chính xác là thiết kế một lớp TransactionParser để phân tích và chuẩn hóa dữ liệu này cho các giao dịch ngân hàng.

[Bối cảnh]
- lỗi do sai định dạng dữ liệu
- có thể dữ liệu giao dịch bị âm, hoặc có ký tự đặc biệt
- id giao dịch bị trống
- status không đúng định dạng enum

[input đầu vào]
- một chuổi định dạng JSON đại diện cho danh sách giao dịch {data: [{}]}

[Đầu ra (Output)]

- Trả về đối tượng List<TransactionDTO>.
- Định nghĩa TransactionDTO là một Java record gồm các trường: String id, double amount, String status, localDateTime timeline.
[Ràng buộc]
- Sử dụng thư viện Jackson ObjectMapper của Spring Boot để parse JSON.
- Phải kiểm duyệt dữ liệu biên: số tiền amount phải > 0, status chỉ nhận "SUCCESS" hoặc "FAILED", nếu không hợp lệ phải bỏ qua dòng đó, ghi log lỗi mà không làm sập toàn bộ tiến trình đọc

[Logic xữ lý]
1. Thực hiện phân tích nguyên nhân xãy ra khi dữ liệu gửi lên không đúng định dạng khiến cho dữ liệu đầu ra trở nên bị sai lệch, các giá trị null, hay số tiền giao dịch bị âm
2. Đưa ra các giả pháp khắc phục tình trạng này, viết code có phần comment giải thích rõ ràng (viết tạo hàm mới và không sửa lỗi trong code củ)
3. Thực hiện ghi log những khi gặp bất kỳ một ngoại lệ, lỗi nào xẫy ra, ghi rõ lỗi ở dòng nào, lỗi đó là gì, ...a
4. Yêu cầu thực hiện tạo ra các unit test để test các trường hợp có thể xãy ra, yêu cầu ràng buộc các input, output, thực hiện xữ lý lỗi, test các trường hợp có thể xãy ra


'''