# Thông số Figma · Sign Up

Nguồn `HTML/CSS UI Kit 2 → Group-4 → Project 09`. Các giá trị bên dưới tính bằng CSS px, trừ độ đậm chữ.

| Thông số | [Mobile](https://www.figma.com/design/SaNZJvyd5HTXtu4MjTiNyh/HTML-CSS-UI-Kit-2?node-id=922-54936) | [Laptop](https://www.figma.com/design/SaNZJvyd5HTXtu4MjTiNyh/HTML-CSS-UI-Kit-2?node-id=922-53074) | [Desktop, layer card](https://www.figma.com/design/SaNZJvyd5HTXtu4MjTiNyh/HTML-CSS-UI-Kit-2?node-id=922-51390) |
|---|---:|---:|---:|
| Chiều rộng frame | 390 | 1440 | 1920 |
| Chiều rộng khung nội dung | 357 | 1279 | 1589 |
| Bố cục | Sign Up trên, Testimonials dưới | Testimonials trái, Sign Up phải | Testimonials trái, Sign Up phải |
| Khoảng cách giữa hai khối | 50 | 80 | 100 |
| Chiều rộng card | 357 | 540 | 660 |
| Padding card | 30 | 40 | 50 |
| Khoảng cách giữa cụm tiêu đề và form | 30 | 40 | 50 |
| Bo góc card | 10 | 10 | 12 |
| Tiêu đề, cỡ chữ / dòng | 28 / 35 | 38 / 48 | 48 / 61 |
| Mô tả, cỡ chữ / dòng | 14 / 18 | 16 / 20 | 18 / 23 |
| Khoảng cách giữa tiêu đề và mô tả | 8 | 8 | 12 |
| Label Full Name, cỡ chữ / dòng | 14 / 21 | 16 / 24 | 18 / 27 |
| Khoảng cách giữa label và input | 10 | 10 | 14 |
| Chiều cao input | 61 | 64 | 75 |
| Khoảng cách từ mép ngoài input đến chữ | 20 | 20 | 24 |
| Bo góc input | 8 | 8 | 10 |

- Nền trang `#F7F7F8`, nền card `#FFFFFF`, nền input `#FCFCFD`, viền input `1px` màu `#F1F1F3`.
- Font Be Vietnam Pro. Tiêu đề `600` và label `500` dùng `#262626`. Mô tả `400` dùng `#4C4C4D`. Placeholder `Enter your Name` dùng `#656567`.
- Chiều cao dòng của tiêu đề và mô tả trong HTML dựa trên chiều cao hộp chữ đo được. Mô tả Mobile có hai dòng trong hộp `36px`.

## Quyết định triển khai

- Dùng bố cục một cột dưới `1024px`, hai cột từ `1024px` và bộ kích thước Desktop từ `1700px`. Đây là breakpoint triển khai dựa trên các frame tham chiếu.
- Khung nội dung căn giữa và co theo viewport. Tại `1280px` áp dụng thông số Laptop cho card và dùng phần chiều rộng còn lại cho Testimonials.
- Dùng `19px` hoặc `23px` padding ngang cho input CSS. Cộng với viền `1px`, chữ cách mép ngoài lần lượt `20px` hoặc `24px`.
- Khoảng đệm dọc ngoài khung nội dung là giá trị tạm trong lúc dựng header và footer.
