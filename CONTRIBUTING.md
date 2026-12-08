# Cách làm việc cùng nhau

## Nhận việc

Chọn một issue còn mở, kiểm tra người phụ trách và tự assign hoặc bình luận nhận việc. Nếu đề xuất tính năng hoặc báo lỗi mới, dùng mẫu tương ứng trong New issue. Ghi mã yêu cầu từ PRD nếu có.

## Phát triển và review

Tạo nhánh từ main, ví dụ `feat/12-mark-in-out` hoặc `fix/15-audio-exclusion`. Giữ mỗi pull request tập trung vào một issue. Có thể mở Draft PR khi cần trao đổi sớm.

Trong PR, ghi `Closes #12` với số issue thực tế, mô tả thay đổi và cách kiểm tra. Với thay đổi giao diện, đính kèm ảnh hoặc clip dùng footage mẫu mà team được phép chia sẻ. Với thay đổi hợp đồng dữ liệu, cập nhật ví dụ và tiêu chí liên quan trong [PRD](docs/PRD.md).

Mời một thành viên khác review. Sau khi thống nhất và kiểm tra đạt, merge vào main. GitHub sẽ đóng issue được liên kết bằng Closes khi merge vào nhánh mặc định. Nếu phát hiện việc ngoài phạm vi, mở issue riêng và liên kết từ PR.
