# PRD công cụ ghi chú footage và đề xuất cảnh dựng bằng AI

**Bản 0.1 dành cho buổi chốt phạm vi MVP · 08/12/2026**

Một editor xem 5 giây cảnh rót cà phê và ghi “Lấy hình phủ lên lời kể buổi sáng, bỏ tiếng vì có người nói chen”. Sản phẩm cần giữ được ba chi tiết khi bàn giao cho người dựng hoặc AI: đúng 5 giây nào, được dùng phần hình hay tiếng, và cảnh phù hợp với ý đồ nào. Đầu ra MVP là bộ ghi chú có cấu trúc và một danh sách cảnh đề xuất theo brief, có thể mở lại từng đoạn nguồn để duyệt.

# Người dùng và mục tiêu

**Người xem footage** có thể là đạo diễn, producer hoặc editor. Họ biết take nào có giá trị, lỗi nằm ở đâu và một câu thoại có cần giữ trọn hay không. Họ cần ghi lại quyết định ngay khi xem, bằng ngôn ngữ dựng phim quen thuộc.

**Editor nhận bàn giao** cần tìm đúng đoạn nguồn, hiểu vì sao đoạn đó được chọn và thử một brief khác trên cùng bộ footage. **Đội tích hợp AI dựng** cần đọc được danh tính file, khoảng thời gian và chỉ dẫn đã duyệt bằng máy.

Giả thuyết sản phẩm là một lần đánh dấu có thể giảm thời gian tìm lại cảnh ở nhiều bản dựng. Thử nghiệm phải tính cả thời gian ghi chú ban đầu để thấy lợi ích thực tế.

# Phạm vi bản đầu

| Có trong MVP | Để sau pilot |
| --- | --- |
| Dự án nhiều clip, player, đánh dấu In/Out, ghi chú tiếng Việt bằng bàn phím | Nhập ghi chú bằng giọng nói, tự chia cảnh, nhận diện toàn bộ nội dung video |
| AI tách ý từ ghi chú, người dùng sửa và xác nhận, xuất JSON | Cộng tác đồng thời, phân quyền nhiều cấp, đồng bộ với phần mềm dựng |
| Nhập brief và thời lượng, đề xuất thứ tự cảnh, mở lại nguồn để duyệt | Render video, mix âm, thêm hiệu ứng, xuất timeline Premiere hoặc Resolve |

Giả định để ước lượng MVP là ứng dụng web desktop, mỗi dự án do một người chỉnh tại một thời điểm. Pilot dùng MP4 H.264 có tiếng AAC hoặc clip không có tiếng. Video được phát từ máy người dùng. Dịch vụ AI chỉ nhận văn bản và metadata cần thiết. Người dùng vẫn có thể bàn giao ghi chú qua JSON.

# Luồng sử dụng và yêu cầu chức năng

| Mã | Thao tác | Hành vi cần nghiệm thu |
| --- | --- | --- |
| F01 | Thêm footage | Mỗi file nhận một mã ổn định và hiển thị tên, thời lượng, trạng thái âm thanh. Hai file trùng tên vẫn phân biệt được. File không phát được có lý do và không cản trở các file khác. |
| F02 | Đánh dấu một đoạn | Tại playhead, nhấn I để đặt đầu, O để đặt cuối hoặc dùng nút tương ứng. Có thể kéo sửa hai mốc và phát thử riêng vùng chọn. Chỉ lưu khi đầu nhỏ hơn cuối và cả hai nằm trong clip. Khi đang gõ, phím I/O nhập chữ bình thường. |
| F03 | Ghi và duyệt | Lưu lời ghi nguyên văn trước khi gọi AI. Hiện bản diễn giải gồm mô tả cảnh, quyết định cho hình và tiếng, vai trò và điều kiện dùng. Người dùng có thể sửa từng trường hoặc tự điền khi AI lỗi. Chỉ áp dụng sau khi người dùng xác nhận. |
| F04 | Tìm và bảo trì ghi chú | Timeline hiển thị các vùng đã đánh dấu. Danh sách lọc theo clip, trạng thái duyệt và quyết định. Bấm ghi chú để phát đúng vùng. Sửa hoặc xóa ghi chú cập nhật phiên bản dữ liệu của dự án. |
| F05 | Xuất dữ liệu | Xuất JSON UTF-8 chứa phiên bản schema, danh mục clip, ghi chú gốc và các trường đã chuẩn hóa. Bản nháp có trạng thái riêng. File xuất mở độc lập và giữ nguyên dấu tiếng Việt. |
| F06 | Tạo danh sách cảnh | Người dùng nhập mục tiêu nội dung và thời lượng mong muốn. Mỗi mục trả về thứ tự, nguồn hình và tiếng, khoảng lấy, lý do và ghi chú căn cứ. Bấm vào từng nguồn để kiểm tra. Có thể tạo bản mới từ brief khác. |
| F07 | Mở lại dự án | Khôi phục ghi chú, brief và danh sách đã lưu. Nếu mất liên kết file, cho chọn lại nguồn và kiểm tra đúng file trước khi phát. Khi ghi chú thay đổi, đánh dấu danh sách cũ cần tạo lại. |

# Quy tắc biên tập

**Mô tả và ý đồ là hai trường riêng.** “Cận tay rót cà phê” mô tả nội dung. “Dùng làm cảnh phủ cho lời kể buổi sáng” là điều kiện lựa chọn. Nếu ghi chú chỉ nói về âm thanh, phần hình giữ giá trị chưa chỉ định. AI chỉ điền thông tin có căn cứ trong lời ghi.

**Quyết định áp dụng riêng cho từng kênh.** `exclude` cấm dùng phần giao với vùng đã đánh dấu. `require` buộc bản đề xuất chứa trọn vùng trên kênh đó. `prefer` ưu tiên khi phù hợp brief. `unspecified` để editor quyết định sau. “Giữ nếu kể chuyện buổi sáng” là ưu tiên có điều kiện. Khi “giữ” chưa rõ là bắt buộc hay ưu tiên, giao diện yêu cầu người dùng chọn trước khi duyệt.

**Vùng chồng lấn.** Hai ghi chú có thể cùng nói về một cảnh. Bộ kiểm tra chia khoảng theo các mốc giao nhau trên từng kênh. Lệnh cấm thắng ưu tiên. Nếu bắt buộc và cấm giao nhau trên cùng kênh, trả về xung đột kèm hai ghi chú để người dùng xử lý. Lệnh giữ tiếng và bỏ hình trên cùng đoạn vẫn hợp lệ.

**Footage chưa đánh giá.** Vùng chưa có ghi chú đã duyệt có thể xuất hiện trong danh sách ứng viên cần xem thêm. MVP không tự mô tả nội dung vùng này. Editor có thể mở nguồn, bổ sung ghi chú và chạy lại. Khi thiếu cảnh, hiển thị phần thời lượng hoặc vai trò còn thiếu.

# Hợp đồng dữ liệu cho tích hợp

Mỗi lần xuất chứa một dự án. ID clip và ghi chú ổn định sau khi sửa tên hoặc nội dung. Mọi mốc đều là mili giây nguyên tính từ đầu file nguồn, bao gồm mốc đầu và loại trừ mốc cuối. Ví dụ khoảng 12400–17800 dài 5400 ms. Player dùng thời gian phát của nguồn để quy đổi, kể cả khi tốc độ khung hình thay đổi.

```json
{
  "schema_version": "1.0",
  "project_id": "coffee",
  "revision": 7,
  "assets": [
    {"id": "cam_a_42", "filename": "A042.mp4", "duration_ms": 68000, "has_audio": true}
  ],
  "annotations": [
    {
      "id": "n17",
      "asset_id": "cam_a_42",
      "in_ms": 12400,
      "out_ms": 17800,
      "status": "approved",
      "original_note": "Cận tay rót cà phê. Lấy hình phủ lời kể buổi sáng, bỏ tiếng vì có người nói chen.",
      "description": "Cận tay rót cà phê",
      "video": {"decision": "prefer", "role": "b_roll", "use_when": "Phủ lời kể buổi sáng"},
      "audio": {"decision": "exclude", "reason": "Có người nói chen"}
    }
  ]
}
```

Các khóa cấp dự án và các trường trong ví dụ đến hết `original_note` là bắt buộc. Ghi chú đã duyệt có đủ hai đối tượng `video` và `audio`, mỗi đối tượng có `decision`. Với bản nháp (`draft`), trường chưa nhập có thể vắng mặt. `description`, `role`, `reason` và `use_when` là tùy chọn. Vai trò hình ban đầu gồm `a_roll` (hình chính) và `b_roll` (hình phủ). Bên đọc bỏ qua trường tùy chọn mới và báo lỗi rõ ràng nếu gặp phiên bản chính chưa hỗ trợ.

# Hợp đồng đầu ra của AI dựng

Một danh sách gắn với brief và phiên bản ghi chú đã dùng. Mỗi mục là một khoảng liên tục trên timeline đề xuất. Hình và tiếng có thể lấy từ hai clip khác nhau. Giá trị null biểu thị kênh trống. Trong MVP, nguồn được phát ở tốc độ gốc và mỗi nguồn có độ dài bằng mục trên timeline. Ví dụ dưới đây dùng toàn bộ hình đã chọn, tắt tiếng gốc và để khoảng trống cho lời kể.

```json
{
  "brief": "Mở đầu bằng cảnh rót cà phê trong câu chuyện buổi sáng",
  "project_id": "coffee",
  "input_revision": 7,
  "target_ms": 5400,
  "status": "ready",
  "items": [{
    "order": 1,
    "duration_ms": 5400,
    "video": {"asset_id": "cam_a_42", "in_ms": 12400, "out_ms": 17800},
    "audio": null,
    "annotation_ids": ["n17"],
    "reason": "Dùng hình rót cà phê làm cảnh phủ mở đầu theo ghi chú của editor."
  }]
}
```

Trước khi hiển thị kết quả, bộ kiểm tra độc lập với mô hình xác minh ID, mốc thời gian, thời lượng và mọi lệnh bắt buộc hoặc cấm. Danh sách đủ điều kiện nhận `ready`. Danh sách hợp lệ nhưng thiếu tư liệu nhận `partial` kèm phần còn thiếu. Ràng buộc mâu thuẫn hoặc tổng thời lượng bắt buộc vượt mục tiêu nhận `blocked` kèm lý do. Khi AI trả sai ID hoặc JSON lỗi, giữ nguyên bản đã lưu và cho phép thử lại.

# Dữ liệu và khả năng phục hồi

Giao diện hiển thị trạng thái đang lưu, đã lưu hoặc lỗi lưu. Tải lại trang sau khi báo đã lưu phải khôi phục đúng mốc và nội dung. Khi mất mạng, người dùng tiếp tục đánh dấu, ghi tay và xuất JSON từ dữ liệu cục bộ. Khi mạng trở lại, chỉ xử lý bản ghi hiện hành để kết quả AI đến muộn không ghi đè chỉnh sửa mới hơn.

Trong pilot, người dùng thấy rõ nội dung văn bản nào được gửi trước lần dùng AI đầu tiên. Log vận hành chỉ cần mã sự kiện, độ trễ và loại lỗi. Cần thống nhất nơi lưu và thời hạn giữ văn bản với nhà cung cấp AI trước khi dùng footage của khách hàng.

# Kiểm thử nghiệm thu

| Tình huống | Kết quả đạt |
| --- | --- |
| Cảnh rót cà phê có tiếng chen trong 12,4–17,8 giây | Brief buổi sáng có thể lấy đúng phần hình. Không mục nào lấy tiếng nguồn trong khoảng cấm, kể cả khi đề xuất một đoạn dài hơn bao quanh nó. |
| Một câu thoại bắt buộc giữ trọn, hình rung | Tiếng có đủ từ đầu đến cuối câu. Có thể phủ hình từ clip khác mà vẫn truy được cả hai nguồn. |
| Hai brief trên cùng một bộ footage | Chuẩn bị clip về không khí quán và clip thao tác kỹ thuật. Editor đối chiếu các cảnh được chọn với từng brief. Cả hai bản tuân thủ cùng bộ lệnh cứng. |
| Chỉ có footage chưa xem, hoặc yêu cầu 30 giây nhưng chỉ còn 12 giây phù hợp | Báo thiếu dữ liệu hoặc thời lượng, cho mở ứng viên để duyệt. Mọi đoạn đã đề xuất đều truy về nguồn hợp lệ. |
| AI diễn giải sai, mất mạng hoặc trả kết quả sau khi người dùng sửa | Giữ nguyên lời gốc và chỉnh sửa mới nhất. Người dùng vẫn duyệt thủ công và xuất được JSON. |
| File trùng tên, mốc cuối bằng thời lượng clip, hai vùng chỉ chạm biên | Chọn đúng asset, chấp nhận mốc cuối hợp lệ và không báo xung đột giữa hai khoảng liền kề. |
| Ghi chú được đổi từ ưu tiên sang cấm sau khi tạo danh sách | Bản cũ hiện cảnh báo cần cập nhật. Khi tạo lại, đoạn bị cấm biến mất trên đúng kênh. |

# Pilot và thước đo quyết định

Đề xuất thử với 5 editor, mỗi người làm hai brief trên cùng bộ footage. So sánh quy trình hiện tại với MVP trên hai bộ footage tương đương, đảo thứ tự giữa người thử. Đo từ lúc mở clip đầu tiên đến lúc editor duyệt xong danh sách cảnh cho cả hai brief. Ghi riêng thời gian đánh dấu để biết chi phí ban đầu được bù ở bước nào.

| Chỉ số | Cách đo | Ngưỡng đề xuất |
| --- | --- | --- |
| Tuân thủ quyết định cứng | Đếm đoạn vi phạm theo từng kênh trên bộ nghiệm thu | 0 vi phạm |
| Truy đúng nguồn | Tỷ lệ mục mở đúng clip và đúng vùng đã xuất | 100% trong bộ nghiệm thu |
| Giá trị cho editor | Trung vị mức giảm tổng thời gian cho hai brief so với cách hiện tại | Ít nhất 20% |
| Độ phù hợp của đề xuất | Số mục editor chấp nhận đúng vai trò và khoảng nguồn chia cho số mục được đề xuất | Ít nhất 70% |

Hai ngưỡng cuối là giả thuyết để quyết định vòng phát triển tiếp theo. Khi không đạt, phỏng vấn theo các mục bị sửa để phân biệt lỗi ghi chú, diễn giải sai và chọn cảnh sai brief.

# Trình tự triển khai và quyết định cần chốt

1. **Product, design và editor** chốt từ vựng giữ/bỏ, dựng bộ clip mẫu cùng hai brief và đáp án cho những vùng bắt buộc hoặc cấm. Đầu ra là prototype cho luồng I/O → ghi chú → duyệt.

2. **Engineering** triển khai player, lưu cục bộ và xuất JSON. QA dùng một trình đọc độc lập để mở clip theo ID và phát lại đúng vùng ghi trong file xuất.

3. **Engineering và nhóm AI** thêm diễn giải ghi chú, tạo danh sách theo brief và bộ kiểm tra ràng buộc. QA chạy các tình huống nghiệm thu, gồm cả xung đột và mất kết nối.

4. **Product và QA** chạy pilot, tổng hợp thời gian, lỗi và quyết định phát triển tiếp dựa trên số liệu cùng phản hồi editor.

**Cần chốt ở kickoff:** Product xác nhận nhóm editor và loại dự án pilot. Engineering xác nhận định dạng footage thực tế, cách nhận diện lại file và giới hạn dung lượng dự án. Product cùng đội tích hợp xác nhận công cụ AI dựng đầu tiên sẽ đọc JSON. Ba quyết định này ảnh hưởng trực tiếp đến bộ clip nghiệm thu, cách bàn giao và ước lượng triển khai.
