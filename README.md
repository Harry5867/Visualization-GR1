# Visualization GR1

Slide nhóm về trực quan hóa dữ liệu giao vận thương mại điện tử năm 2026 — Dataset 1.

## Xem slide

**[Mở slide trực tuyến](https://harry5867.github.io/Visualization-GR1/)**

- Bản đầy đủ: 35 slide, toàn bộ nền sáng.
- Luồng 10–12 phút: 21 slide, chọn trong mục lục bằng phím **O**.
- Bấm biểu đồ để phóng to hình gốc; có chế độ 1:1.
- Mở `index.html` để xem offline; thư mục `assets` phải nằm cạnh file.

## Điều khiển

Mũi tên/Space: từng bước. **A**: hiện đủ. **R**: phát lại. **O**: mục lục và chọn luồng. **N**: ghi chú/nguồn/giới hạn. **F**: toàn màn hình. Home/End: đầu/cuối luồng hiện tại.

## Chỉnh sửa cùng nhóm

Các cộng tác viên có quyền Write có thể sửa và push lên `main`; GitHub Pages sẽ triển khai lại website. Có thể tạo nhánh và pull request khi muốn cả nhóm xem trước thay đổi.

| File/thư mục | Nội dung |
|---|---|
| `index.html` | Nội dung, số liệu, thứ tự và ghi chú slide |
| `styles.css` | Màu, font, bố cục, hiệu ứng |
| `script.js` | Điều hướng, luồng trình bày, đếm số và phóng to |
| `assets/charts/` | 30 hình gốc từ đầu ra notebook |
| `data.json` | Số liệu đối chiếu; không tự ghi đè nội dung HTML |
| `speaker-notes.json` | Bản ghi chú để đối chiếu; ghi chú trình chiếu nằm trong `notes-data` của HTML |

| `manifest.json` | Phạm vi nội dung và nguồn từng hình |

Xem [hướng dẫn đóng góp](CONTRIBUTING.md) trước khi sửa số liệu hoặc biểu đồ.

## Nguồn và phạm vi

Dữ liệu tổng hợp; số liệu lấy từ kết quả notebook đã lưu, chưa tái chạy CSV trong phiên thiết kế. 23 hình gốc được trình bày nguyên vẹn. Bản đồ cell123 lỗi ghép màu quốc gia được thay bằng bảng số liệu/CI từ cell122. Các kịch bản giải pháp là mô phỏng theo giả định; chưa phải hiệu quả thực tế. Font trích từ mẫu do nhóm cung cấp; thông tin ảnh minh họa nằm trong `motion-assets.json` và `problem-visual.json`.

