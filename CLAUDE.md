# CLAUDE.md

Tệp này hướng dẫn Claude Code (claude.ai/code) khi làm việc với nội dung trong kho lưu trữ này.

## Tổng quan về kho lưu trữ

Đây là **Cẩm nang kiếm tiền với AI** bản tiếng Việt, dịch từ nguyên bản tiếng Trung. Khi cập nhật, giữ nguyên bối cảnh thị trường, số liệu và đơn vị tiền tệ của bản gốc.

### Cấu trúc nội dung

Kho lưu trữ có hai thư mục nội dung chính:

1. **Cẩm nang kiếm tiền từ nghề tay trái cho lập trình viên** (`cam-nang-kiem-tien-nghe-phu/`)
   - Hướng dẫn thực tế giúp lập trình viên kiếm tiền từ kỹ năng chuyên môn
   - Tập trung vào các chiến lược kinh doanh có thể áp dụng, cách tính toán tài chính và những đặc thù của thị trường Trung Quốc

2. **Tâm sự khởi nghiệp giai đoạn đầu** (`tam-su-khoi-nghiep/`)
   - Các chủ đề gồm: PMF, các vòng gọi vốn, cổ phần, tuân thủ và các chỉ số (MAU, ARR, LTV/CAC)
   - Trình bày theo dạng hỏi đáp, gồm câu hỏi của người dùng và câu trả lời chi tiết

## Triết lý viết nội dung

### Cấu hình tác nhân (thư mục .prompt/)

Kho lưu trữ sử dụng một bộ khung chuyên biệt để tạo nội dung, được định nghĩa trong:

- **.prompt/agent.md** - Xác định vai trò “Kiến trúc sư nghề tay trái”
  - Vai trò: Nhà khởi nghiệp có nền tảng kỹ thuật và 10 năm kinh nghiệm
  - Sứ mệnh: Chuyển “tư duy kỹ thuật” thành “tư duy kinh doanh”
  - Giọng văn: Thẳng thắn, dựa trên số liệu, có cấu trúc (không viết lan man hay dùng lời lẽ cổ vũ)

- **.prompt/skill.md** - Năm kỹ năng tạo nội dung:
  1. `generate_business_ledger` - Tính toán tài chính (chi phí khởi sự, CAC, biên lợi nhuận, ROI)
  2. `define_mvp_strategy` - Hướng dẫn xây dựng sản phẩm khả dụng tối thiểu
  3. `china_local_traffic_hacking` - Tiếp thị trên các nền tảng Trung Quốc (WeChat, Douyin, Xiaohongshu, Xianyu)
  4. `risk_assessment` - Đánh giá rủi ro về pháp lý, nền tảng và khâu cung cấp sản phẩm, dịch vụ
  5. `case_study_simulation` - Mô phỏng các câu chuyện thành công sát thực tế của lập trình viên

### Yêu cầu về nội dung

Khi viết mới hoặc cập nhật các chương trong `cam-nang-kiem-tien-nghe-phu/`:

1. **Số liệu tài chính cụ thể**
   - Đưa ra số liệu cụ thể: giá bán (¥), chi phí, biên lợi nhuận và thời gian hoàn vốn
   - Tính CAC (chi phí thu hút khách hàng), LTV (giá trị vòng đời khách hàng) và ROI (tỷ suất hoàn vốn đầu tư)
   - Ước tính doanh thu hằng tháng cho cả trường hợp làm một mình và làm theo nhóm

2. **Tập trung vào thị trường Trung Quốc**
   - Đề cập đến các nền tảng: WeChat, Douyin, Kuaishou, Xiaohongshu, Xianyu, Taobao, 1688, Zhishi Xingqiu
   - Tránh đưa ra lời khuyên chung chung cho thị trường quốc tế
   - Xem xét các quy định và yêu cầu tuân thủ tại Trung Quốc

3. **Trình bày theo quy trình thao tác chuẩn (SOP) có thể áp dụng**
   - Hướng dẫn từng bước (như tài liệu hướng dẫn mã nguồn)
   - Tránh những lời khuyên mơ hồ như “hoàn thiện bản thân” hay “mở rộng tầm nhìn”
   - Tập trung vào: tiền, lưu lượng truy cập, chuyển đổi và khâu cung cấp sản phẩm, dịch vụ

4. **Chỉ số kinh doanh**
   - Nêu rõ: định giá, chi phí đầu tư và thời gian hoàn vốn
   - Tỷ suất lợi nhuận, biên lợi nhuận gộp
   - Chỉ số Sao Bắc Đẩu, KPI, OKR khi phù hợp

5. **Tuân thủ**
   - Chỉ đề cập đến các công việc làm thêm hợp pháp
   - Cảnh báo về các hoạt động nằm trong vùng xám (thu thập dữ liệu cá nhân từ web, gian lận trong trò chơi)
   - Nêu rõ những giới hạn không được vượt qua theo quy định

## Tự động hóa

### GitHub Actions

- **Quy trình tự động**: `.github/workflows/task.yml`
  - Chạy hằng ngày lúc 23:30 UTC (cron: "30 23 * * *")
  - Cập nhật `DATA_UPDATE.md` bằng dấu thời gian hiện tại
  - Tự động tạo commit và đẩy lên nhánh chính

## Quy trình làm việc với Git

- **Nhánh chính**: `main`
- **Cách viết thông điệp commit**: Mô tả rõ thay đổi bằng tiếng Trung hoặc tiếng Anh

## Quy ước đặt tên tệp

- Giữ nguyên mã chương và tên tệp từ bản gốc: `ch####.md`, kể cả các tệp có hậu tố `-f` và các khoảng trống trong dãy số.

## Quy trình cập nhật nội dung

Khi cập nhật các chương (như đã nêu trong mm-README.md):

1. Đọc `.prompt/agent.md` và `.prompt/skill.md` để nắm vai trò và các kỹ năng
2. Các chương cần cập nhật: từ ch0374.md trở đi
3. Bổ sung:
   - Thêm chi tiết về cách triển khai
   - Bối cảnh thị trường Trung Quốc
   - Chỉ số cụ thể (giá bán, chi phí, chu kỳ, biên lợi nhuận, KPI)
   - Nội dung sát thực tế, không phóng đại
4. Áp dụng cả năm kỹ năng trong skill.md cho từng chương

## Mục đích của kho lưu trữ

Đây là một **nền tảng đóng góp nội dung**, nơi người dùng có thể:
- Gửi các nghiên cứu tình huống về kiếm tiền với AI qua mục Issues trên GitHub
- Chia sẻ bài viết, trang web, blog và tweet về cách kiếm tiền với AI
- Truy cập các tài nguyên chọn lọc dành cho những người tự xây dựng sản phẩm và các nhà phát triển

Các tài nguyên liên quan được dẫn liên kết trong README:
- Bộ công nghệ phục vụ việc mở rộng ra thị trường nước ngoài
- Cẩm nang nguyên tắc kiếm tiền với AI
- Tự xây dựng X của bạn
- 1000 dự án của các nhà phát triển độc lập Trung Quốc
