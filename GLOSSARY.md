# qlct

Quản lý chi tiêu cá nhân: so sánh chi tiêu giữa các tháng và đưa ra nhận định để người dùng bám sát mục tiêu tiết kiệm.

## Language

**Khoản chi**:
Một lần tiền rời khỏi người dùng. Chuyển tiền giữa các tài khoản của chính người dùng không phải là khoản chi.
_Avoid_: Giao dịch

**Khoản thu**:
Một lần người dùng nhận tiền từ bên ngoài. Chuyển tiền giữa các tài khoản của chính người dùng không phải là khoản thu.
_Avoid_: Giao dịch, nạp tiền

**Chờ gửi**:
Trạng thái của khoản chi hoặc khoản thu đã được ghi trên một thiết bị nhưng chưa có mặt trên các thiết bị khác, nên chưa được tính vào so sánh và nhận định.
_Avoid_: Nháp, chưa lưu, chưa đồng bộ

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

**Mức thường**:
Mức thu, hoặc mức chi của một nhóm chi tiêu, trong một tháng bình thường của người dùng, suy ra từ các tháng gần trước đó.
_Avoid_: Trung bình, tháng trước, định mức

**Dự kiến**:
Con số cuối tháng ước tính cho tháng đang diễn ra, từ số đã ghi đến nay và mức thường. Tháng đã kết thúc không có dự kiến.
_Avoid_: Dự báo, kế hoạch

**Nhận định**:
Kết luận về một tháng: đang lệch mục tiêu tiết kiệm bao nhiêu và chủ yếu do đâu so với mức thường. Tháng đang diễn ra được nhận định theo dự kiến. Không bao gồm lời khuyên phải làm gì.
_Avoid_: Đánh giá, báo cáo, lời khuyên
