# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lộ trình | Không có (chọn 1 ở menu) | 1. A -> 2. B -> ... (hoặc Lộ trình rỗng. nếu không có điểm) | Lộ trình rỗng: in Lộ trình rỗng. (không lỗi dừng chương trình) |
| 2. Chèn điểm dừng | pos (int, 1..n+1), name (str, 1–40 ký tự sau .strip()) | Đã chèn vào vị trí <i> (dịch <k> điểm). | pos không phải số nguyên: Lỗi: Vị trí phải là số nguyên pos ngoài 1..n+1: Lỗi: Vị trí phải từ 1 đến <n+1> name rỗng hoặc dài > 40 ký tự: Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự |
| 3. Xóa điểm dừng | pos (int, 1..n) | Đã xóa <tên> (dịch <k> điểm). | Lộ trình rỗng hoặc pos ngoài 1..n: Lỗi: Vị trí phải từ 1 đến <n> pos không phải số nguyên: Lỗi: Vị trí phải là số nguyên |
| 4. Sắp lại lộ trình (menu phụ) | Chọn 1 (đảo ngược) hoặc 2 + k (int, 1..n) | In kết quả và số lần đổi chỗ (vd: Đã đảo ngược lộ trình (2 lần đổi chỗ). hoặc Đã xoay từ vị trí <k> (4 lần đổi chỗ).) | Menu phụ sai: Lỗi: Lựa chọn không hợp lệ k không phải số nguyên: Lỗi: Vị trí phải là số nguyên k ngoài 1..n (hoặc lộ trình rỗng): Lỗi: Vị trí phải từ 1 đến <n> |
| 5. Thoát | Chọn 5 ở menu chính | Kết thúc vòng lặp và thoát chương trình | Menu chính sai (không phải 1..5): Lỗi: Lựa chọn không hợp lệ |

## 2. Luồng chương trình
- vào vòng lặp hiện menu
- chọn chức năng mong muốn
    + 1: chạy read_pos
    + 2: chạy  insert_stop
    + 3: chạy remove_stop
    + 4: chạy reverse_route và rotate_route
    + 5: thoát khỏi vòng lặp
    + trường hợp khác: in lỗi, hiện lựa chọn nhập lại
## 3. Số điểm phải dịch

| Thao tác | Vị trí 1 | Giữa | Cuối | Big-O |
|---|---|---|---|---|
| Chèn | n | n - pos + 1 (khoảng n / 2) | 0 | O(n) (cuối: O(1)) |
| Xóa | n - 1 | n - pos (khoảng n / 2) | 0 | O(n) (cuối: O(1)) |

## 4. Xoay bằng ba lần đảo

| Bước | Lộ trình sau bước |    
|---|---|
| Đảo đoạn đầu (0..1) | ["Chợ Bến Thành", "Kho Quận 1", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"] |
| Đảo đoạn sau (2..4) | ["Chợ Bến Thành", "Kho Quận 1", "Thảo Điền", "Landmark 81", "Nhà thờ Đức Bà"] |
| Đảo cả list (0..4) | ["Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền", "Kho Quận 1", "Chợ Bến Thành"] |

Số lần đổi chỗ, bộ nhớ phụ:
- Mỗi lần đảo đoạn có độ dài m thực hiện m // 2 lần đổi chỗ. Với n = 5 và k = 3: đoạn đầu dài 2 (2 // 2 = 1 lần), đoạn sau dài 3 (3 // 2 = 1 lần), cả list dài 5 (5 // 2 = 2 lần) -> tổng cộng 4 lần đổi chỗ. Với lộ trình n điểm và vị trí bắt đầu k (từ 1 đến n), tổng số lần đổi chỗ là (k - 1) // 2 + (n - k + 1) // 2 + n // 2, thuộc O(n).
- Bộ nhớ phụ: O(1) (chỉ dùng vài biến chỉ số và biến tạm temp), đổi chỗ trực tiếp trên list hiện có, không cắt lát và không tạo list mới. Với n = 200.000 phần tử, tổng số lần đổi chỗ tối đa chỉ khoảng 200.000 lần, chạy xong nhanh chóng trong dưới 2 giây. Ngược lại, cách cắt lát (route[k-1:] + route[:k-1]) tạo list mới nên tốn O(n) bộ nhớ phụ.