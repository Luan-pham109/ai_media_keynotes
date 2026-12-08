# ADR-0001 · Electron và FFmpeg/ffprobe cho ứng dụng xem footage

**Trạng thái: Đề xuất · 08/12/2026.** Quyết định còn mở cho đến khi có kết quả [thử nghiệm playback 4K](https://github.com/Luan-pham109/ai_media_keynotes/issues/9) và team review bằng PR.

## Bối cảnh

Biên tập xem footage trực tiếp từ ổ quay, đánh dấu In/Out khi phát và bàn giao keynotes. Editor có thể mở file đó trên máy khác rồi nhảy đến cùng đoạn. Hai rủi ro quyết định trải nghiệm là khả năng giải mã footage của camera và độ trễ, độ chính xác khi tua tới một mốc nằm giữa hai keyframe. Các yêu cầu sản phẩm nằm trong [PRD](../PRD.md).

## Phương án đem thử

| Thành phần | Trách nhiệm |
| --- | --- |
| Electron | Ứng dụng desktop mở thư mục nguồn trên máy. Tiến trình chính quản lý quyền đọc file và gọi công cụ media. Giao diện gửi yêu cầu theo ID nguồn qua các thao tác giới hạn như mở clip, đọc metadata và lưu keynotes. |
| Player tích hợp | Phát trực tiếp clip bằng phần tử video, điều khiển playhead, phát lại vùng chọn và đo thời điểm khung hình thực sự hiển thị sau thao tác tua. Khả năng phát từng codec được xác nhận trên bản build và máy pilot. |
| ffprobe | Đọc container, stream, codec, thời lượng và thông tin thời gian khi cần. Lưu kết quả theo nguồn. Việc ffprobe nhận diện được clip chỉ xác nhận bước đọc metadata. |
| ffmpeg | Công cụ xử lý media cục bộ. Nếu phát trực tiếp không đạt, thử tạo proxy cho clip gặp vấn đề và đối chiếu các mốc với nguồn. Xuất các đoạn giữ là một quyết định sản phẩm riêng. |
| Keynotes JSON | Lưu ID nguồn, timecode theo mili giây, quyết định cho hình/tiếng và nội dung do biên tập ghi. Thao tác lưu note chỉ ghi metadata. Khi phát proxy, các mốc bàn giao vẫn quy chiếu về nguồn gốc. |

Cách phân vai này cho phép thử luồng thường gặp trước: mở clip, xem, đánh dấu và tua lại mà không phải chờ chuyển mã cả buổi quay. LosslessCut là dự án tham khảo cho cách kết hợp ứng dụng desktop với FFmpeg. Kết quả thử trên footage của team sẽ quyết định đường phát phù hợp. [LosslessCut](https://github.com/mifi/lossless-cut) · [Tài liệu ffprobe](https://ffmpeg.org/ffprobe.html) · [Tài liệu FFmpeg](https://ffmpeg.org/ffmpeg.html)

## Đánh đổi và phương án thay thế

- **Electron với player tích hợp** giúp làm prototype giao diện và timeline nhanh. Team phải đóng gói ứng dụng cùng các binary theo hệ điều hành và kiểm tra các codec thực tế trên từng máy mục tiêu.
- **Electron với bộ phát native như mpv** là phương án tiếp theo nếu codec chủ lực phát lỗi hoặc tua không đạt. Cần thử chi phí tích hợp bề mặt video, đồng bộ playhead và đóng gói.
- **Proxy cho clip khó phát** có thể giúp editor tiếp tục làm việc trên máy yếu. Chi phí gồm thời gian chờ, dung lượng phụ và kiểm tra đồng bộ timestamp. Kết quả benchmark phải ghi riêng cho nguồn gốc và proxy.

## Điều kiện chốt

Editor pilot và kỹ sư phụ trách playback thống nhất bộ clip, cấu hình máy và ngưỡng đạt trước khi đo. Issue thử nghiệm lưu thời gian đến khung hình đầu, p95 khi tua, độ giật và sai số In/Out đối chiếu với hình nguồn. Ghi cả các clip không mở được.

Kỹ sư đưa kết quả cùng phạm vi codec và máy đã thử vào PR cập nhật ADR. Nếu các cấu hình bắt buộc đạt và editor xác nhận thao tác xem/dò cảnh phù hợp, team có thể chuyển trạng thái sang **Chấp nhận**. Nếu còn cấu hình bắt buộc thất bại, giữ **Đề xuất**, ghi nguyên nhân và chọn thử proxy hoặc player native trên chính clip đó.
