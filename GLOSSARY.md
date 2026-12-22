# qlct

Quản lý chi tiêu cá nhân: so sánh chi tiêu giữa các tháng và đưa ra nhận định để người dùng bám sát mục tiêu tiết kiệm.

## Language

**Khoản chi**:
Một lần tiền rời khỏi người dùng. Chuyển tiền giữa các tài khoản của chính người dùng không phải là khoản chi.
_Avoid_: Giao dịch

**Khoản thu**:
Một lần người dùng nhận tiền từ bên ngoài. Chuyển tiền giữa các tài khoản của chính người dùng không phải là khoản thu.
_Avoid_: Giao dịch, nạp tiền

**Tháng**:
Tháng dương lịch, từ mùng 1 đến ngày cuối tháng, không phụ thuộc ngày nhận lương.
_Avoid_: Kỳ, chu kỳ lương

**Hoàn tiền**:
Tiền của một khoản chi quay về với người dùng, gồm cả phần tiền trả hộ được trả lại. Làm giảm chính khoản chi gốc, không phải là khoản thu; chỉ khi khoản chi gốc chưa từng được ghi thì mới là khoản thu.
_Avoid_: Khoản chi âm

**Nhóm chi tiêu**:
Loại mục đích mà người dùng xếp khoản chi vào, ví dụ Ăn uống hay Đi lại. Mỗi khoản chi thuộc đúng một nhóm; các nhóm ngang hàng, không có nhóm con. Khoản thu không có nhóm.
_Avoid_: Danh mục, hạng mục, thẻ

**Ngừng dùng**:
Trạng thái của nhóm chi tiêu không còn nhận khoản chi mới nhưng vẫn giữ các khoản chi cũ và vẫn được so sánh. Có thể dùng lại.
_Avoid_: Xóa, lưu trữ, ẩn

**Gộp nhóm**:
Chuyển vĩnh viễn mọi khoản chi của một nhóm chi tiêu, kể cả ở các tháng cũ, sang một nhóm khác; nhóm nguồn không còn tồn tại.
_Avoid_: Nhập nhóm

**Tiết kiệm thực tế**:
Tổng khoản thu trừ tổng khoản chi trong một tháng, gồm cả khoản thu bất thường như thưởng hay quà.
_Avoid_: Số dư

**Mục tiêu tiết kiệm**:
Số tiền người dùng đặt ra để dành được trong mỗi tháng, giữ nguyên qua các tháng cho đến khi được đổi. Tháng đã qua giữ mục tiêu của chính nó.
_Avoid_: Ngân sách, hạn mức, quỹ

**Hạn mức chi**:
Số tiền tối đa định chi cho một nhóm chi tiêu trong một tháng. Khác với mục tiêu tiết kiệm, vốn tính trên cả tháng.
_Avoid_: Ngân sách, mục tiêu

**Nhận định**:
Kết luận về một tháng: đang lệch mục tiêu tiết kiệm bao nhiêu và chủ yếu do đâu. Không bao gồm lời khuyên phải làm gì.
_Avoid_: Đánh giá, báo cáo, lời khuyên
