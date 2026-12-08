# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập thêm | Danh sách các đầu sách đánh số thứ tự (`1. <mã> \| <tên> \| tồn <sl> \| <giá>`) và dòng `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>` | Kho rỗng: `Kho sách đang trống.` |
| 2 | Mã sách (`str`); nếu đã có: số lượng nhập thêm (`str` → `int`); nếu mới: tên sách (`str`), giá bán (`str` → `int`), số lượng (`str` → `int`) | Mã đã có: `Mã đã có: <tên> (tồn <sl>).` rồi `Đã cộng thêm sách. Tồn mới: <mới>.`. Mã mới: `Đã thêm sách mới <MÃ>. Kho có <n> đầu sách.` | Bẫy 1 & 3: `Lỗi: Mã sách không được để trống`, `Lỗi: Mã sách <MÃ> đã có trong kho`, `Lỗi: Tên sách không được để trống`, `Lỗi: Giá bán phải là số nguyên dương`, `Lỗi: Số lượng phải là số nguyên dương` (kho giữ nguyên) |
| 3 | Mã sách (`str`), số lượng bán (`str` → `int`) | `Đã bán. <tên> còn <sl> cuốn.` (bán hết thì còn `0` cuốn) | Bẫy 1 & 2: `Lỗi: Mã sách <MÃ> không có trong kho`, `Lỗi: Số lượng phải là số nguyên dương`, `Lỗi: Không đủ sách: còn <n> cuốn` (tồn giữ nguyên) |
| 4 | Không cần nhập thêm | `Top 3 sách tồn nhiều nhất:` kèm tối đa 3 dòng đánh số thứ tự (nhiều trước, bằng nhau giữ thứ tự trong kho; kho không đổi thứ tự) | Kho rỗng: `Kho sách đang trống.` (kho ít hơn 3 đầu sách thì in đúng số đầu sách hiện có) |
| Menu | Lựa chọn chức năng (`str`, từ `"1"` đến `"5"`) | Gọi chức năng 1–4 tương ứng; chọn `"5"` in `Đã đóng sổ kho. Hẹn gặp lại!` và kết thúc | Bẫy 4: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

```text
1. Khởi tạo kho sách: books ← make_books()
2. Lặp vô hạn:
   a. Gọi show_menu() để in menu 5 chức năng.
   b. Đọc lựa chọn choice ← input("Chọn chức năng (1-5): ").strip()
   c. Nếu choice == "1": gọi show_books(books)
   d. Ngược lại nếu choice == "2": gọi receive_menu(books)
      - Đọc mã sách, tìm trong kho bằng find_book().
      - Nếu đã có: in tên & tồn hiện tại, hỏi số lượng nhập thêm, gọi add_stock() trong try/except ValueError.
      - Nếu chưa có: hỏi tên, giá bán, số lượng, gọi add_book() trong try/except ValueError.
   e. Ngược lại nếu choice == "3": gọi sell_menu(books)
      - Đọc mã sách và số lượng bán, gọi sell_book() trong try/except ValueError.
   f. Ngược lại nếu choice == "4": gọi top_menu(books)
      - Nếu kho rỗng in "Kho sách đang trống.", ngược lại lấy top_stock(books, 3) và in từng dòng có số thứ tự.
   g. Ngược lại nếu choice == "5": in "Đã đóng sổ kho. Hẹn gặp lại!" và thoát vòng lặp.
   h. Ngược lại: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

- **Vì sao không được sắp xếp thẳng trên danh sách kho (`books.sort()`):**
  - Danh sách `books` lưu thứ tự nhập/hiển thị chuẩn của kho sách (chức năng 1 dựa vào thứ tự này). Nếu dùng `books.sort()` tại chỗ sẽ làm đảo lộn thứ tự kho gốc sau khi xem Top 3, vi phạm yêu cầu nghiệp vụ.
- **Cách xử lý và bộ nhớ phụ:**
  - Dùng `sorted(books, key=lambda book: -book[2])[:k]` để tạo một danh sách mới đã sắp xếp giảm dần theo số tồn mà giữ nguyên `books`. Do Timsort trong Python là thuật toán sắp xếp **ổn định (stable)**, các đầu sách có cùng số tồn (như `FB002` và `FB004` cùng tồn `25`) vẫn giữ nguyên thứ tự xuất hiện trong kho.
  - **Bộ nhớ phụ**: `O(n)` theo số đầu sách `n` (vì `sorted()` tạo một list mới chứa `n` tham chiếu đến các đầu sách, và bước cắt lát `[:k]` tốn thêm tối đa `O(k)`).

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho sách | `O(n)` | Duyệt qua toàn bộ `n` đầu sách để in từng dòng và tính tổng (`stock_summary`). |
| 2. Nhập sách | `O(n)` | Cần gọi `find_book` tìm kiếm tuyến tính qua tối đa `n` đầu sách để kiểm tra mã đã tồn tại hay chưa; bước cộng tồn hoặc `append` cuối list tốn `O(1)`. |
| 3. Bán sách | `O(n)` | Cần gọi `find_book` duyệt tối đa `n` đầu sách để tìm sách theo mã; bước kiểm tra và trừ tồn tốn `O(1)`. |
| 4. Top 3 sách tồn nhiều nhất | `O(n log n)` | Hàm `top_stock` gọi `sorted()` sắp xếp bản sao của `n` đầu sách tốn `O(n log n)`, sau đó lấy `k = 3` phần tử đầu tốn `O(1)`. |
