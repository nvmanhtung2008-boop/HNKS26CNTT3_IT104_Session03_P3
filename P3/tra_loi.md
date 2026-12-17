câu 1 và 2
| Bản | Dự đoán số vùng | Vùng đo được (Vai trò ARIA Landmark trong Chrome) | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
|---|---|---|---|---|
| A | 0, vì toàn `div` |0 vùng| 0 lỗi, 0 cảnh báo| Y hệt|
| B | 5 vùng| 5 vùng:<br>- `<header>` → `banner`<br>- `<nav>` → `navigation`<br>- `<main>` → `main`<br>- `<aside>` → `complementary`<br>- `<footer>` → `contentinfo`<br>| 0 lỗi, 0 cảnh báo | Gốc để so |
| C | 3 vùng| 3 vùng:banner (<header>), navigation (<nav>), main (<main>). Cả <aside> và <footer> đều không còn là vùng. | 0 lỗi, 0 cảnh báo | Y hệt |

---
câu 3

Vì sao bản C ít vùng hơn bản B dù dùng cùng tên thẻ?
Ở bản B, các thẻ <header>, <nav>, <main>, <aside>, <footer> được đặt ngang hàng đúng chuẩn nên tạo đủ 5 vùng.
Ở bản C, tuy dùng cùng tên thẻ nhưng bị lồng sai vị trí dẫn đến chỉ còn 3 vùng (banner, navigation, main):

Vì sao trình kiểm W3C không giúp chọn được bản tốt nhất?
Trình kiểm W3C chỉ kiểm tra cú pháp HTML. Cả 3 bản đều viết đúng ngữ pháp HTML5 nên W3C đều báo hợp lệ. W3C không đánh giá trải nghiệm người dùng hay khả năng hỗ trợ người khiếm thị.


---
câu 4


Bản giữ lại: Chọn Bản B. Bản B chia cấu trúc ngữ nghĩa chuẩn xác nhất (đủ 5 vùng độc lập), giúp thành viên dùng trình đọc màn hình dễ dàng nhảy qua lại giữa các phần của trang.
