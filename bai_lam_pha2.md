# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:**Đỗ Thành Chung
- **Lớp:**CNTT03
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [ Lỗi] Ảnh co giãn
- [Lỗi] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [Lỗi] Header xếp dọc dưới 768px, một hàng từ 768px
https://share.gemini.google/wFZ9EzXO1ltM

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

Dưới đây là bảng phân tích 3 lỗi trong file `ai_goi_y.css` cùng hậu quả và cách khắc phục tương ứng:

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` (thiếu `object-fit`) | Ở **mọi bề rộng màn hình** (đặc biệt khi khung chứa hẹp hoặc rộng khác tỉ lệ gốc của ảnh), hình ảnh bị **méo, kéo giãn hoặc bóp nghẹt** do chiều rộng thay đổi theo `100%` nhưng chiều cao bị cố định cứng `300px`. | Thêm `object-fit: cover;` để ảnh lấp đầy khung mà không bị méo (hoặc dùng `height: auto;` để giữ nguyên tỉ lệ gốc của ảnh). |
| 2 | `@media (min-width: 768)` (thiếu đơn vị `px`) | Trình duyệt bỏ qua toàn bộ khối media query này vì sai cú pháp CSS. Do đó, ở **bề rộng từ `768px` trở lên**, thanh `.header-inner` vẫn xếp **dọc** (`column`) thay vì ngang (`row`), và thẻ `.card` không chuyển sang bố cục 2 cột (`48%`). | Thêm đơn vị `px` vào điều kiện media query: `@media (min-width: 768px)`. |
| 3 | Thứ tự đặt `@media (min-width: 1024px)` **trước** `@media (min-width: 768px)` | Do quy tắc ghi đè (cascade) trong CSS, ở **bề rộng từ `1024px` trở lên** (khi đã sửa lỗi thiếu `px`), cả hai media query đều khớp điều kiện nhưng quy tắc phía dưới (`min-width: 768px`) sẽ ghi đè quy tắc phía trên. Kết quả là `.card` luôn giữ độ rộng **`48%` (2 cột)** thay vì chuyển thành **`31%` (3 cột)**. | Đảo ngược thứ tự: đặt `@media (min-width: 768px)` lên **trước** rồi mới đến `@media (min-width: 1024px)` ở **sau** (theo nguyên tắc Mobile-First). |
https://share.gemini.google/B4zWqvs2WR98

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | |  |
| 768px | 2 | | Không |
| 1280px | 3 | | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Ở 768px và 1280px bố cục và ảnh chưa đạt yêu cầu Mục 4.7 vì file ai_goi_y.css mắc 3 lỗi: đặt cứng height: 300px làm méo ảnh, thiếu đơn vị px ở @media (min-width: 768) khiến toàn bộ quy tắc 768px bị trình duyệt bỏ qua, và đặt @media (min-width: 1024px) trước 768px làm quy tắc 2 cột (48%) ghi đè quy tắc 3 cột (31%) khi đã sửa đơn vị.
