# Nhật ký thay đổi

## 1.1.1

- Gập màn hình vẫn chạy: gập nắp thì helper tự tắt màn hình (trước đó macOS để màn hình sáng khi có khóa không ngủ). Mở nắp là màn hình sáng lại như thường.

## 1.1.0

- Tab Hẹn giờ: công tắc "Gập màn hình vẫn chạy". Gập nắp thì màn hình tắt, máy vẫn chạy tiếp, cắm sạc hay dùng pin đều được; tắt công tắc là gập nắp máy ngủ như thường. Cần helper bản mới (bấm Cập nhật ngay trong thẻ). Thoát MacPulse hoặc app treo quá 20 giây thì máy tự trở lại bình thường.

## 1.0.2

- Tab Tác vụ: khi có phiên Claude mở mà chưa phiên nào đang làm, dòng trên cùng ghi số phiên đang mở thay cho "Không có tác vụ nào đang chạy".
- Phiên vừa xong lượt dưới 10 phút nằm ở mục "Vừa chạy"; quá 10 phút mới xuống "Đang chờ bạn".
- Thanh menu hiện thêm số phiên Claude đang mở (ví dụ ✳3). Tắt được ở bánh răng, mục "Hiện số phiên Claude trên thanh menu". Bật mục này thì app quét nền 15 giây một lần.

## 1.0.1

- Sửa thanh tab bị kéo dãn rồi thu lại khi chuyển tab: thay thanh chọn của macOS bằng thanh tự vẽ, không hiệu ứng trượt.
- Khóa kích thước bảng ở 420 × 660, nội dung dài không làm bảng giãn ra.
- Phiên Claude mở bởi hai tiến trình không còn hiện hai thẻ.

## 1.0.0

Bản phát hành đầu tiên.

- Thanh menu hiện nhiệt độ CPU, hoặc % CPU, hoặc chỉ biểu tượng.
- Tổng quan: % CPU từng nhân, GPU, RAM, nhiệt độ CPU/GPU/SSD/pin, công suất, tốc độ quạt, thẻ mức nhiệt khuyến nghị.
- Tiến trình: xếp theo CPU hoặc RAM, gộp theo ứng dụng, thoát hoặc buộc thoát, ghim sang tab Tác vụ.
- Tác vụ: phiên Claude Code đang làm gì (model, việc đang chạy), việc dựng video kèm % và giờ xong dự kiến.
- Quạt: Tự động, Thông minh (tăng quạt khi chip vượt ngưỡng, ba mức Êm/Cân bằng/Mát), Thủ công.
- Hẹn giờ: giữ máy thức, ngủ hoặc tắt máy theo giờ hẹn hoặc khi xong việc, có bảng đếm ngược 60 giây.
- Tự kiểm tra và cài bản cập nhật có chữ ký từ GitHub.
