# Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống (Mức độ: Giỏi)

## Prompt dành cho Antigravity

```text
# Vai trò (Role)

Bạn là Senior System Analyst có kinh nghiệm phân tích hệ thống Java Spring Boot và xây dựng tài liệu SRS từ mã nguồn đã được index trong Antigravity.

# Mục tiêu (Objective)

Phân tích lớp CartService của module Cart trong dự án Guai-api và thực hiện đồng thời hai nhiệm vụ:

1. Phát hiện các lỗ hổng logic hoặc thiếu sót trong nghiệp vụ hiện tại.
2. Sinh ra danh sách Business Rules theo chuẩn SRS để đội phát triển sử dụng làm căn cứ sửa lỗi và cập nhật hệ thống.

# Ngữ cảnh (Context)

Hệ thống đã index toàn bộ mã nguồn dự án Guai-api.

Đoạn mã hiện tại xử lý chức năng thêm sản phẩm vào giỏ hàng bằng phương thức:

addToCart(Long userId, Long productId, int quantity)

Trong quá trình phân tích, hãy kiểm tra toàn bộ luồng xử lý liên quan giữa CartService, ProductRepository, CartRepository và các thành phần có liên quan.

Đặc biệt tập trung phát hiện các lỗi nghiệp vụ như:

- Không kiểm tra số lượng tồn kho trước khi thêm sản phẩm.
- quantity có thể bằng 0 hoặc nhỏ hơn 0.
- quantity vượt quá số lượng tồn kho.
- Tổng số lượng sản phẩm trong giỏ sau khi cộng thêm vượt quá tồn kho.
- Không kiểm tra trạng thái sản phẩm (hết hàng, ngừng kinh doanh nếu có).
- Các trường hợp có thể gây mất tính nhất quán dữ liệu khi nhiều yêu cầu thêm vào giỏ xảy ra đồng thời (Concurrent Request).

# Yêu cầu thực hiện

## Nhiệm vụ 1 - Phân tích lỗ hổng logic

Đối với từng lỗi phát hiện được, hãy trình bày theo cấu trúc:

- Tên lỗ hổng
- Vị trí trong mã nguồn
- Nguyên nhân
- Rủi ro đối với hệ thống
- Đề xuất hướng khắc phục

## Nhiệm vụ 2 - Sinh Business Rules

Viết danh sách Business Rules theo chuẩn SRS.

Mỗi Business Rule cần có:

- Rule ID
- Rule Name
- Description
- Condition
- Expected System Behavior

Ít nhất phải bao gồm các quy tắc sau:

BR-01: Sản phẩm phải tồn tại trước khi thêm vào giỏ.

BR-02: quantity phải lớn hơn 0.

BR-03: quantity không được vượt quá số lượng tồn kho.

BR-04: Tổng số lượng sản phẩm trong giỏ không được vượt quá tồn kho.

BR-05: Không cho phép thêm sản phẩm đã ngừng kinh doanh hoặc hết hàng.

BR-06: Nếu vi phạm bất kỳ quy tắc nào, hệ thống phải trả về thông báo lỗi phù hợp và không lưu dữ liệu.

BR-07: Quá trình cập nhật giỏ hàng phải đảm bảo tính nhất quán khi có nhiều yêu cầu đồng thời.

# Định dạng đầu ra

Xuất kết quả theo đúng thứ tự:

1. Tổng quan chức năng.
2. Danh sách lỗ hổng logic.
3. Phân tích chi tiết từng lỗ hổng.
4. Danh sách Business Rules theo chuẩn SRS.
5. Khuyến nghị thay đổi đối với CartService.
6. Các Edge Cases cần bổ sung vào tài liệu SRS và kế hoạch kiểm thử.
```

## Giải thích

Prompt trên yêu cầu Antigravity thực hiện đồng thời hai nhiệm vụ:

1. **Phân tích mã nguồn** để phát hiện các lỗ hổng logic như:

   * Không kiểm tra tồn kho.
   * `quantity` nhỏ hơn hoặc bằng 0.
   * `quantity` vượt quá số lượng tồn kho.
   * Tổng số lượng trong giỏ vượt quá tồn kho.
   * Thiếu kiểm tra trạng thái sản phẩm.
   * Nguy cơ mất nhất quán dữ liệu khi có nhiều yêu cầu đồng thời.

2. **Sinh tài liệu Business Rules theo chuẩn SRS**, cung cấp đầy đủ các quy tắc nghiệp vụ để đội phát triển có căn cứ triển khai bản vá và cập nhật tài liệu hệ thống.

Việc sử dụng Antigravity giúp AI khai thác toàn bộ ngữ cảnh của repository đã được index, từ đó không chỉ phát hiện lỗi trong `CartService` mà còn đối chiếu với các lớp liên quan như `ProductRepository`, `CartRepository` và các thành phần khác, giúp kết quả phân tích đầy đủ và chính xác hơn.
