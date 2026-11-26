# Cách chỉnh sửa slide

1. Clone repo hoặc dùng nút chỉnh sửa file trên GitHub.
2. Sửa `index.html` cho nội dung, `styles.css` cho giao diện, `script.js` cho tương tác.
3. Mở `index.html` trong trình duyệt để kiểm tra cả luồng đầy đủ và luồng 10–12 phút.
4. Commit và push lên `main`; sau khi Pages triển khai thành công, tải lại trang để xem bản mới.

## Sửa số đếm

Sửa đồng thời `data-count-to`, `data-count-decimals`, `data-count-suffix`, nhãn `.count-final` và `.count-live`. Giữ định dạng tiếng Việt và kiểm tra bản in. Ghi lại cell nguồn tương ứng.

## Sửa lời dẫn

Ghi chú chạy trực tiếp từ JSON trong thẻ `script#notes-data` ở `index.html`. Khi đổi nội dung, cập nhật thêm bản đối chiếu `speaker-notes.json` nếu cần.

## Sửa hình

Sửa từ notebook rồi xuất lại ảnh vào `assets/charts/`; giữ trục phụ, đường tham chiếu, mũi tên, chú giải và ký hiệu. Cập nhật nguồn và thông tin hình trong manifest khi thay ảnh. GitHub Pages không tự chạy notebook hoặc tự xuất biểu đồ khi chỉ sửa file `.ipynb`.

## Kiểm tra trước khi push

Kiểm tra chữ tràn, số cuối của hiệu ứng, phóng to hình, ghi chú và bản in. Người có quyền cộng tác có thể push trực tiếp; dùng nhánh riêng khi cần tránh sửa cùng một file với người khác.
