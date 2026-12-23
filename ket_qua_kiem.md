# Phiếu kết quả kiểm

Họ tên: Lâm Hữu Nghị
Lớp: HCM_CNTT1_KS26
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chromium 150.0.7871.250 trong trình duyệt tích hợp của VS Code

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py` (số mục đạt) | 95/95 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | Thẻ rộng 336 px, cao khoảng 388 px; đệm 20 px ở 4 cạnh; viền 1 px ở 4 cạnh |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | Thẻ rộng khoảng 378 px; trang cuộn ngang, `scrollWidth` khoảng 396 px so với viewport 390 px |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | Cách mép trên 12 px; cách mép phải 12 px |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Nhãn absolute chạy dựa vào khung chứa gần nhất thay cho thẻ K1, đến gần mép trên trang (tọa độ trang khoảng x = 282,5 px; y = 12 px) |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | Phần đầu trang giữ mép trên ở y = 0 px, cao khoảng 87 px; với `z-index: 10`, không có thẻ nào đè lên phần đầu |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | Nhãn trắng trên đỏ son: 6,57 : 1; giá bán đỏ son trên nền trắng: 6,57 : 1 |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Tên đèn K1: Quicksand; câu mô tả: Noto Sans |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | 390 px: không cuộn ngang; 1280 px: không cuộn ngang |
