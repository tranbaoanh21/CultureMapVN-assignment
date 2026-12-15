# CultureMap VN — Đặc tả sản phẩm

CultureMap VN giúp người dùng khám phá văn hóa và bản sắc địa phương Việt Nam
qua bản đồ, tìm kiếm và các bài viết có nguồn tham khảo. Nhóm chuẩn bị dữ liệu
cho khoảng 3–5 tỉnh/thành đại diện ba miền Bắc, Trung và Nam.

| Vai trò | Chức năng |
|---|---|
| Khách vãng lai | Chọn hoặc tìm địa phương theo tên, duyệt theo danh mục, đọc bài và mở nguồn tham khảo. |
| Thành viên | Khám phá nội dung, đề xuất bài mới, báo cáo sai lệch kèm minh chứng và theo dõi kết quả xử lý. |
| Quản trị viên | Biên soạn nội dung, kiểm chứng nguồn, xử lý đóng góp và báo cáo, công bố bài, quản lý lịch sử phiên bản và trạng thái tài khoản thành viên. |

## Phạm vi use case

Chương 3 đặc tả 15 use case. Đăng ký, đăng nhập và đăng xuất thuộc yêu cầu dùng chung FR-10.

| Mã | Nhóm chức năng |
|---|---|
| UC-01–02 | Tìm địa phương, duyệt danh mục, xem chi tiết tri thức và nguồn. |
| UC-03–06 | Gửi đóng góp, báo cáo sai lệch và kiểm chứng từng loại yêu cầu. |
| UC-07–12 | Tạo, chỉnh sửa, lưu trữ tri thức, biên soạn và công bố phiên bản, cập nhật tư liệu. |
| UC-13–15 | Theo dõi yêu cầu đã gửi, quản lý trạng thái tài khoản và quản lý tri thức đã lưu. |

## Khám phá và kiểm chứng nội dung

Các tỉnh/thành có dữ liệu được bật tương tác trên bản đồ. Người dùng chọn địa
  phương và danh mục để duyệt các bài công khai. Mỗi bài hiển thị nguồn tham
khảo và thông tin phù hợp với loại nội dung.

Thành viên có thể gửi bài mới hoặc báo cáo thông tin sai hay đã lỗi thời.
Quản trị viên đối chiếu tư liệu trước khi quyết định. Khi chỉnh sửa một bài
đã công bố, hệ thống tạo phiên bản mới và giữ nội dung cùng nguồn của các bản
đã xuất bản.

## Lưu tri thức

UC-15 đặc tả phần mở rộng cho thành viên lưu hoặc bỏ lưu bài và xem danh
sách cá nhân. Khi mở lại bài,
hệ thống hiển thị phiên bản công khai hiện hành hoặc thông báo bài không còn
khả dụng. Xem UC-15, FR-35–FR-37 và BR-24–BR-27 trong báo cáo.

## Thiết kế hệ thống

Kiến trúc dự kiến gồm React/TypeScript ở trình duyệt, REST API NestJS theo
mô hình modular monolith và PostgreSQL qua Prisma. EERD v2 mô tả dữ liệu
ở mức khái niệm. Ánh xạ quan hệ, chuẩn hóa và ràng buộc ở mức bảng thuộc
bước thiết kế CSDL tiếp theo. Xem [Chương 4](report/sections/04-system-design.tex).

## Phạm vi AI

RAG dự kiến hỗ trợ hỏi đáp trên trang bài đọc bằng tư liệu đã kiểm chứng
của phiên bản công khai. Câu trả lời đi kèm căn cứ hoặc thông báo khi tư liệu
chưa đủ. Nhóm cũng dự kiến thử nghiệm fine-tuning quy mô nhỏ trên một nhiệm
vụ liên quan đến sản phẩm. Phạm vi AI được trình bày ở Chương 5.

Xem yêu cầu chức năng, quy tắc nghiệp vụ và sơ đồ tại Chương 3 của
[báo cáo](report/culturemap-vn-report-outline.pdf).
