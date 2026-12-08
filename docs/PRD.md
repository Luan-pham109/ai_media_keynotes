# PRD xem và ghi chú footage 4K sau buổi quay

**Bản 0.2 · Phạm vi MVP đề xuất để team review**

Sau buổi quay, một file 4K dài có thể chứa vài giây chỉnh máy, một take hỏng và một câu trả lời đáng giữ. Hiện tại biên tập xem trong player rồi chuyển sang Excel để ghi timecode. Khi dựng, editor đọc bảng, mở lại clip và dò hai điểm cắt. Sản phẩm gom phần xem và ghi vào một màn hình. Sản phẩm bàn giao là **một file keynotes cho cả buổi quay**, dùng được với editor và công cụ dựng bằng AI.

## Luồng sử dụng chính

1. Biên tập mở thư mục footage trên ổ đĩa, chọn clip và xem lần lượt. Danh sách clip cho biết nguồn nào còn khoảng chưa đánh giá.
2. Ngay lúc xem, biên tập đánh dấu In/Out, chọn **Lấy** hoặc **Bỏ**, rồi ghi một câu như “Nhân vật giải thích vì sao đổi địa điểm” hoặc “Đang chỉnh nét”. Có thể giữ hình và bỏ riêng tiếng.
3. Cuối buổi rà, biên tập kiểm tra các khoảng còn trống và xuất file keynotes. Có thể bàn giao dở dang, với các khoảng chưa đánh giá được nhận diện rõ.
4. Editor mở keynotes, liên kết kho nguồn, tìm “đổi địa điểm” và bấm phát đúng đoạn. Một hệ thống AI nhận cùng file JSON có thể lập danh sách các đoạn dùng được và đọc nội dung của chúng trước khi cần truy cập video để dựng.

## Phạm vi và dung lượng

MVP gồm player trên desktop, danh mục nguồn, đánh dấu theo thời gian, tìm kiếm và nhập/xuất keynotes. Việc nhận diện nội dung do người xem thực hiện. AI diễn giải ghi chú, chọn cảnh theo brief (F06), tạo proxy tự động và xuất timeline cho phần mềm dựng là các hướng mở rộng.

Keynotes chỉ lưu tham chiếu và quyết định dựng. Đánh dấu Bỏ giảm số phút phải xem lại và cho phép công cụ sau bỏ qua vùng rác khi xử lý. **Dung lượng file 4K gốc vẫn giữ nguyên.** Nếu pilot cho thấy cần thu gọn kho, đánh giá tính năng xuất một bộ clip chỉ gồm các đoạn giữ, kèm ánh xạ về nguồn và báo cáo dung lượng. Phạm vi MVP không có thao tác xóa hoặc cắt đè file gốc.

## Yêu cầu chức năng

| Mã | Công việc | Hành vi nghiệm thu |
| --- | --- | --- |
| F01 | Mở kho footage 4K | Chọn thư mục nguồn trên ổ đĩa, liệt kê clip theo đường dẫn tương đối và phát clip đang chọn. Hai file cùng tên ở hai thẻ nhớ vẫn phân biệt được. Clip lỗi hoặc codec chưa hỗ trợ có trạng thái riêng. Chỉ đọc dữ liệu cần cho việc phát, không yêu cầu upload hay sao chép cả kho. |
| F02 | Đánh dấu ngay lúc xem | Nhấn I/O hoặc dùng nút để đặt và chỉnh hai mốc. Phát thử từ đầu đến cuối vùng. Từ chối khoảng rỗng hoặc vượt thời lượng. Khi gõ ghi chú, phím I/O nhập chữ bình thường. |
| F03 | Ghi nội dung và chọn lấy hoặc bỏ | Biên tập chọn Lấy/Bỏ và gõ mô tả ngay cạnh player. Cho chọn riêng hình và tiếng khi cần, ví dụ lấy hình nhưng bỏ tiếng chen. Ghi lý do bỏ như chỉnh máy hoặc take lỗi. Thao tác lưu cục bộ hoạt động cả khi offline. |
| F04 | Tìm và phát đúng đoạn | Editor tìm theo chữ trong mô tả, lọc theo nguồn và quyết định. Một lần bấm mở đúng file ở mốc đầu và phát tới mốc cuối. Hiện cả các khoảng chưa đánh giá để biên tập tiếp tục rà. |
| F05 | Bàn giao một file keynotes JSON | Xuất toàn bộ danh mục nguồn và ghi chú đã lưu thành một file UTF-8. Consumer chỉ đọc JSON phải liệt kê đúng nguồn, In/Out, nội dung và quyết định cho hình/tiếng, kể cả phần chưa đánh giá. |
| F06 | Đề xuất cảnh theo brief | Sau MVP. AI có thể xếp các đoạn đã ghi chú theo brief và giải thích lựa chọn dựa trên keynotes. Mọi đề xuất phải tuân thủ các quyết định bỏ trên từng kênh. |
| F07 | Mở lại dự án từ keynotes | Nhập file JSON trên máy khác, chọn lại thư mục footage và phát đúng vùng. Nếu nguồn thiếu hoặc thông tin không khớp, hiển thị lỗi để liên kết lại. Ghi chú vẫn tra cứu được khi ổ footage đang ngắt kết nối. |

## Hợp đồng keynotes

Mỗi dự án có một danh mục `assets` và một danh sách `annotations`. Mỗi ghi chú tham chiếu một ID nguồn ổn định. Đường dẫn dùng dấu / và tính từ thư mục nguồn người dùng chọn, để team có thể chuyển ổ hoặc máy. Khi liên kết lại, đối chiếu đường dẫn tương đối, dung lượng byte và thời lượng. Nếu còn nhiều ứng viên, editor xác nhận file.

Mốc là mili giây nguyên từ đầu nguồn. Khoảng bao gồm mốc đầu, loại trừ mốc cuối. Mỗi kênh có quyết định `keep`, `exclude` hoặc `unreviewed`. Khoảng nguồn ngoài các ghi chú mặc định là `unreviewed`. MVP cho phép hai khoảng chạm biên. Khi các khoảng chồng lấn, giao diện yêu cầu sửa biên hoặc tách vùng trước khi lưu để cả editor và AI nhận một quyết định duy nhất tại mỗi thời điểm. Bản 0.2 của PRD đề xuất schema 2.0 vì các giá trị quyết định khác với bản thiết kế cũ. Trình nhập báo rõ phiên bản chính chưa hỗ trợ.

```json
{
  "schema_version": "2.0",
  "project_id": "shoot-01",
  "assets": [
    {"id": "a1", "relative_path": "CamA/Card01/C001.mp4", "duration_ms": 45000, "size_bytes": 420000000}
  ],
  "annotations": [
    {"asset_id": "a1", "in_ms": 0, "out_ms": 8000, "video": "exclude", "audio": "exclude", "note": "Chỉnh nét và thử mic."},
    {"asset_id": "a1", "in_ms": 8000, "out_ms": 31000, "video": "keep", "audio": "keep", "note": "Nhân vật giải thích vì sao đổi địa điểm."},
    {"asset_id": "a1", "in_ms": 31000, "out_ms": 36000, "video": "keep", "audio": "exclude", "note": "Cận tay mở cửa. Có tiếng người nhắc bài."}
  ]
}
```

Với file mẫu, AI đọc được 23 giây phỏng vấn có cả hình và tiếng, thêm 5 giây hình có thể dùng để phủ. Chín giây cuối chưa được đánh giá. AI chỉ có căn cứ mô tả những gì biên tập đã ghi. Công cụ dựng có thể mở đúng phần nguồn khi cần preview hoặc render.

## Nghiệm thu và pilot

- **Biên tập.** Trên bộ clip 4K đại diện cho một buổi quay, người dùng mở kho, phát, đánh dấu một take lỗi và một take tốt, nhập mô tả rồi chuyển clip trong cùng cửa sổ. Lưu và mở lại vẫn giữ đủ ghi chú tiếng Việt.
- **Editor.** Bàn giao JSON cùng cây thư mục nguồn cho người thứ hai. Người này tìm bằng một cụm từ và mở đúng đoạn trên máy khác, kể cả khi có hai clip trùng tên. Ngắt ổ rồi mở lại để kiểm tra trường hợp thiếu nguồn.
- **AI.** Chỉ cung cấp JSON mẫu cho trình đọc độc lập. Kết quả phải khớp chính xác ID, hai mốc, mô tả và kênh được dùng. Kiểm tra riêng khoảng chưa đánh giá, đoạn bỏ và mốc cuối clip.
- **Footage nặng.** Chọn bộ test theo camera, codec, bitrate, ổ lưu và máy dựng thật của team. Ghi thời gian đến khung hình đầu, độ trễ khi nhảy đến ghi chú và hiện tượng giật khi phát. Chốt cấu hình hỗ trợ và ngưỡng đạt sau khi có số đo. Xác minh byte nguồn nguyên vẹn sau vòng xem, đánh dấu và xuất.
- **Hiệu quả công việc.** So sánh với player + Excel trên hai kho footage tương đương, đảo thứ tự giữa người thử. Đo riêng thời gian biên tập ghi chú, thời gian editor tìm đúng năm cảnh được yêu cầu và số lần mở nhầm clip/timecode. Đếm cả công sức chuẩn bị proxy nếu có.

## Thứ tự triển khai

Phương án desktop và cách kiểm chứng khả năng phát, tua footage được ghi trong [ADR-0001](adr/0001-desktop-playback.md). Team chốt stack sau khi thử trên footage 4K thật.

Làm F01–F03 để kiểm chứng trải nghiệm xem và ghi ngay trên footage thật. Tiếp theo làm F04, F05 và F07 để kiểm chứng bàn giao trọn vòng trên máy thứ hai. Chạy pilot với biên tập và editor trước khi quyết định đầu tư vào đề xuất theo brief, proxy hoặc xuất clip giữ.
