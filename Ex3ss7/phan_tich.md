### Input

Các phương thức giao dịch nhận OTP từ người dùng:


withdraw(double amount, String otp)
transfer(String toUser, double amount, String otp)

OTP được truyền vào dưới dạng String.

### Output
Nếu OTP hợp lệ:
giao dịch thành công
Nếu OTP sai, null hoặc rỗng:
chặn giao dịch
ném exception hoặc trả lỗi

Tại sao dùng Custom Annotation tối ưu hơn Pointcut theo tên hàm?
Cách cũ: quét theo tên hàm

Ví dụ:

execution(* *withdraw*(..))
execution(* *transfer*(..))

Nhược điểm:

Phụ thuộc vào tên method
Đổi tên method sẽ làm security bị lỗi
Không linh hoạt
Khó mở rộng
Dễ quét nhầm method

Ưu điểm của Custom Annotation
Rõ ràng
Dễ đọc
Không phụ thuộc tên method
Dễ mở rộng
Dev chỉ cần thêm annotation là có bảo mật
Giảm nguy cơ quên kiểm tra OTP