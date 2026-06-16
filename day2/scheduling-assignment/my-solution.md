- vì tránh xung đột lịch nên tôi nghĩ vẫn cần phải có 1 database master để lưu thông tin
- có lưu lại lịch sử thay đổi để nắm rõ biết được ai đã thao tác thế nào
- có quản lý của từng địa điểm cũng như quản lý tổng, quản lý địa điểm nếu cần thêm nhân sự sẽ yêu cầu nhanh cấp trên để cấp trên vào phê duyệt (tự đề xuất ra các nhân viên đang trống ở vị trí đó, thậm chí có thể là nhân viên trống như đã quá giới hạn số giờ làm việc thì cảnh báo nhưng vẫn đề xuất)
- vì cần liên quan đến ca làm và nhân viên, và kỹ năng, nên sẽ là mối quan hệ nhiều-nhiều
- vì 1 ngày luôn cố định những ca làm nhất định, nên sẽ chỉ điền thêm mới tự động ca làm được sắp xếp sẵn từ đầu tuần (đăng ký ca làm, ca nghỉ từ đầu tuần)
- đương nhiên có hỗ trợ cho đổi ca cho nhau khi có vấn đề phát sinh hoặc cho phép báo nghỉ trong 1 thời gian đã quy ước
- giới hạn giờ làm sẽ thống kê theo từng nhân viên trong 1 tuần dựa theo bảng ca làm
- mỗi nhân viên sẽ mối quan hệ nhiều-nhiều với các kỹ năng để quản lý có thể điều chỉnh linh hoạt phù hợp khi sắp xếp ca
- phải hỏi lại xem có thể điều phối nhân viên cơ sở này sang cơ sở khác hỗ trợ linh hoạt được không (ví dụ chỉ qua 1 vài ngày)
- thậm chí có thể lưu lại địa chỉ của nhân viên, địa chỉ của cơ sở để điều phối tiện hơn cũng được
- hiển thị dạng lịch theo tuần, theo tháng để tiện theo dõi, kiểm soát, và với nhân viên thì cũng sẽ cần rõ ràng để tiện chỉnh sửa
- dùng cơ chế round robin để kiểm soát giờ làm từng người, xoay vòng tránh quá tải. nếu mà ai cũng bị quá giờ thì đến lúc đề xuất tuyển thêm nhân viên

## Chấm Và Chữa - 2026-06-16 22:05

### Điểm Tổng Quan

**4/10**

Bài làm nắm được vài ý quan trọng: cần database trung tâm, lưu lịch sử thay đổi, quản lý nhiều cấp, kỹ năng nhân viên, ngày nghỉ, đổi ca và kiểm soát giờ làm. Nhưng câu trả lời vẫn còn rời rạc, thiên về liệt kê tính năng hơn là thiết kế hệ thống đảm bảo lịch luôn đúng.

### Nhận Xét Nhanh

Bạn đang hiểu đúng rằng bài này không chỉ là hiển thị lịch. Trọng tâm là làm sao hệ thống phân công người vào ca mà không bị trùng lịch, thiếu kỹ năng, vượt giờ hoặc bị nhiều quản lý ghi đè lẫn nhau.

Phần còn thiếu lớn nhất là cơ chế đảm bảo tính đúng: rule nào bắt buộc, rule nào chỉ cảnh báo, dữ liệu nào là nguồn sự thật, khi nhiều người cùng sửa thì hệ thống xử lý ra sao.

### Điểm Đúng

- Biết cần database trung tâm để lưu lịch và tránh mỗi nơi một phiên bản.
- Có lưu lịch sử thay đổi để biết ai thao tác gì.
- Có phân quyền giữa quản lý địa điểm và quản lý tổng.
- Nhận ra quan hệ nhiều-nhiều giữa nhân viên và kỹ năng.
- Có xét ngày nghỉ, đổi ca, đăng ký ca, giới hạn giờ làm theo tuần.
- Có ý tưởng gợi ý nhân viên còn trống và cảnh báo nếu vượt giờ.
- Có nghĩ tới fairness bằng xoay vòng để tránh một người bị quá tải.

### Điểm Thiếu Hoặc Sai

- Chưa nói rõ nguồn dữ liệu chuẩn của lịch là gì: lịch nháp, lịch đã duyệt, lịch đã công bố có khác nhau không.
- Chưa phân loại ràng buộc cứng và ràng buộc mềm. Ví dụ trùng ca nên bị chặn, còn vượt giờ có thể cảnh báo hoặc cần phê duyệt.
- Chưa xử lý rõ trường hợp hai quản lý cùng sửa một lịch tại cùng thời điểm.
- "Database master" chưa đủ để chống xung đột nếu không có cơ chế khóa, version hoặc giao dịch nhất quán.
- Round robin chỉ giúp chia đều tương đối, không đảm bảo lịch hợp lệ nếu nhân viên thiếu kỹ năng hoặc đã xin nghỉ.
- Chưa nói rõ cách hệ thống phát hiện thiếu người ở một ca và leo thang cho quản lý tổng.
- Chưa có cách xử lý khi nhân viên đổi ca, hủy ca, báo nghỉ sát giờ hoặc lịch đã công bố phải sửa lại.

### Trọng Tâm Cần Bổ Sung

- **Correctness:** hệ thống phải ưu tiên không tạo lịch sai hơn là tạo lịch nhanh.
- **Conflict detection:** phải kiểm tra trùng ca, thiếu kỹ năng, ngày nghỉ, vượt giờ, thiếu người.
- **Concurrency control:** khi nhiều quản lý cùng sửa, cần tránh người sau ghi đè người trước mà không biết.
- **Audit log:** mọi thay đổi quan trọng cần ghi lại ai sửa, sửa gì, lúc nào, lý do gì.
- **Approval workflow:** các trường hợp vượt giờ, điều phối khác địa điểm hoặc thiếu người nên có trạng thái chờ phê duyệt.
- **Schedule lifecycle:** nên phân biệt lịch nháp, lịch đã duyệt và lịch đã công bố cho nhân viên.

### Bài Học Rút Ra

Bài này nên trả lời theo hướng database và hệ thống kiểm soát tính đúng của lịch. UI lịch tuần/tháng là hữu ích, nhưng không phải trọng tâm. Trọng tâm là hệ thống lưu lịch thế nào, kiểm tra xung đột ra sao, xử lý nhiều người cùng sửa thế nào, và đảm bảo mọi thay đổi đều có lịch sử rõ ràng.

### Chú Thích Thuật Ngữ

- `database master`: cơ sở dữ liệu chính giữ bản ghi chuẩn.
- `conflict detection`: phát hiện xung đột.
- `hard constraint`: ràng buộc bắt buộc, không được vi phạm.
- `soft constraint`: ràng buộc có thể cảnh báo hoặc cần phê duyệt.
- `round robin`: xoay vòng phân bổ lần lượt để chia đều tải.
- `audit log`: nhật ký thay đổi để truy vết.
- `approval workflow`: luồng phê duyệt.
- `concurrency control`: kiểm soát chỉnh sửa đồng thời.
- `schedule lifecycle`: vòng đời của lịch.
