# Phân tích và thiết kế: Hệ thống lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

* **Menu chính:**
  * Dữ liệu nhập: chuỗi `choice` (`1` đến `5`, loại bỏ khoảng trắng hai đầu).
  * Kết quả hợp lệ: in menu chính và chuyển sang chức năng tương ứng.
  * Trường hợp bẫy: nhập sai lựa chọn in `Lỗi: Lựa chọn không hợp lệ` và lặp lại menu.

* **Chức năng 1 — Xem danh mục:**
  * Dữ liệu nhập: không có.
  * Kết quả hợp lệ: in từng dòng `<stt>. <mã> | <tên> | <giá>` (`stt` bắt đầu từ `1`), dòng cuối in `Có <n> sản phẩm`.
  * Trường hợp bẫy: danh mục rỗng chỉ in `Có 0 sản phẩm`.

* **Chức năng 2 — Lọc theo giá (Menu phụ):**
  * Dữ liệu nhập: chuỗi `choice` (`1` đến `4`). Chọn `1` lọc trong khoảng `[low, high]`, `2` lọc dưới mức giá (`< price`), `3` lọc từ mức giá trở lên (`>= price`), `4` quay lại menu chính.
  * Kết quả hợp lệ: in danh sách sản phẩm thỏa điều kiện và dòng `Có <n> sản phẩm`.
  * Trường hợp bẫy:
    * Chọn menu phụ ngoài `1`–`4`: in `Lỗi: Lựa chọn lọc phải từ 1 đến 4`.
    * Nhập giá không phải số nguyên trong `[0, 200000000]`: in `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`.
    * Nhập khoảng ngược (`low > high`): in `Lỗi: Khoảng giá không hợp lệ: <low> - <high>`.
    * Khoảng không có sản phẩm nào khớp: in `Có 0 sản phẩm`.

* **Chức năng 3 — Gợi ý theo ngân sách:**
  * Dữ liệu nhập: chuỗi `budget` (giá nguyên từ `0` đến `200000000`).
  * Kết quả hợp lệ: in hai dòng `Vừa túi tiền nhất: <mã> | <tên> | <giá>` (sản phẩm đắt nhất `<= budget`) và `Rẻ nhất vượt ngân sách: <mã> | <tên> | <giá>` (sản phẩm rẻ nhất `> budget`).
  * Trường hợp bẫy:
    * Ngân sách sai định dạng: in `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`.
    * Ngân sách nhỏ hơn mọi sản phẩm: dòng đầu in `Vừa túi tiền nhất: không có`.
    * Ngân sách lớn hơn hoặc bằng mọi sản phẩm: dòng hai in `Rẻ nhất vượt ngân sách: không có`.
    * Danh mục rỗng: cả hai dòng đều in `không có`.

* **Chức năng 4 — Thêm sản phẩm:**
  * Dữ liệu nhập: `price_text` (giá nguyên `0`–`200000000`), `code` (mã dạng `NK` + 4 chữ số, không phân biệt hoa thường), `name` (tên từ `1` đến `40` ký tự sau khi cắt khoảng trắng hai đầu).
  * Kết quả hợp lệ: chèn sản phẩm vào đúng vị trí giữ thứ tự `(giá, mã)`, cập nhật tập `codes` và in `Đã thêm <mã> ở vị trí <i>` (`i` tính từ `1`).
  * Trường hợp bẫy (khi gặp bất kỳ lỗi nào dưới đây thì không thêm vào danh mục và không đổi `codes`):
    * Giá sai: in `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`.
    * Mã sai định dạng: in `Lỗi: Mã sản phẩm phải có dạng NK và 4 chữ số`.
    * Tên rỗng hoặc dài quá 40 ký tự: in `Lỗi: Tên sản phẩm phải có từ 1 đến 40 ký tự`.
    * Mã đã tồn tại trong `codes`: in `Lỗi: Mã sản phẩm đã có: <mã>`.

* **Chức năng 5 — Thoát:**
  * Dữ liệu nhập: không có.
  * Kết quả hợp lệ: in `Có <n> sản phẩm` và kết thúc chương trình.

---

## 2. Luồng chương trình và menu phụ

* **Luồng chương trình chính (`main`):**
  * Bước 1: Khởi tạo `catalog = make_catalog()` và tập hợp mã hiện có `codes = {code for _, code, _ in catalog}`.
  * Bước 2: Bắt đầu vòng lặp vô hạn, gọi `show_menu()` và đọc `choice` từ người dùng.
  * Bước 3: Nếu `choice == "1"`, gọi `show_rows(catalog)`.
  * Bước 4: Nếu `choice == "2"`, gọi hàm menu phụ `filter_menu(catalog)`.
  * Bước 5: Nếu `choice == "3"`, đọc ngân sách qua `check_price()`, gọi `suggest(catalog, budget)` và in hai dòng gợi ý; nếu có `ValueError` thì in `Lỗi: <thông báo>`.
  * Bước 6: Nếu `choice == "4"`, đọc lần lượt giá, mã, tên; gọi `add_product(catalog, codes, price_text, code, name)` và in `Đã thêm <mã> ở vị trí <pos + 1>`; nếu có `ValueError` thì in `Lỗi: <thông báo>`.
  * Bước 7: Nếu `choice == "5"`, in `Có <n> sản phẩm` và `break` để thoát.
  * Bước 8: Các giá trị `choice` khác in `Lỗi: Lựa chọn không hợp lệ` và quay lại Bước 2.

* **Luồng menu phụ lọc giá (`filter_menu`):**
  * Bước 1: Lặp vô hạn, in 4 lựa chọn lọc giá và đọc `choice`.
  * Bước 2: Nếu `choice == "4"`, thoát menu phụ bằng `return` để về menu chính.
  * Bước 3: Nếu `choice` không thuộc `{"1", "2", "3"}`, in `Lỗi: Lựa chọn lọc phải từ 1 đến 4` và tiếp tục vòng lặp menu phụ.
  * Bước 4: Trong khối `try ... except ValueError`:
    * Lựa chọn `1`: đọc `low`, `high` qua `check_price()`, gọi `in_range(catalog, low, high)`.
    * Lựa chọn `2`: đọc `price` qua `check_price()`, gọi `below(catalog, price)`.
    * Lựa chọn `3`: đọc `price` qua `check_price()`, gọi `at_least(catalog, price)`.
    * Nếu phát sinh `ValueError`, in `Lỗi: <thông báo>` và quay lại Bước 1.
  * Bước 5: Gọi `show_rows(rows)` để in kết quả lọc rồi `return` về menu chính.

---

## 3. Mốc tìm cho `bisect`; bảng vị trí trên dữ liệu mẫu

* **Mốc tìm `bisect_left` cho từng truy vấn:**
  * `in_range(catalog, low, high)`: kiểm tra `low <= high`, tìm `left = bisect_left(catalog, (low,))` và `right = bisect_left(catalog, (high + 1,))`, trả về lát cắt `catalog[left:right]`.
  * `below(catalog, price)`: tìm `right = bisect_left(catalog, (price,))`, trả về `catalog[:right]`.
  * `at_least(catalog, price)`: tìm `left = bisect_left(catalog, (price,))`, trả về `catalog[left:]`.
  * `suggest(catalog, budget)`: tìm `split = bisect_left(catalog, (budget + 1,))`; sản phẩm vừa túi tiền nhất là `catalog[split - 1]` (nếu `split > 0`, ngược lại `None`), sản phẩm rẻ nhất vượt ngân sách là `catalog[split]` (nếu `split < len(catalog)`, ngược lại `None`).

* **Vì sao bộ `(giá,)` đứng trước mọi sản phẩm cùng giá:**
  * Python so sánh các `tuple` theo thứ tự từ điển từ trái sang phải. Khi so sánh `(giá,)` (độ dài 1) với `(giá, mã, tên)` (độ dài 3) có cùng giá trị đầu tiên, phần tử đầu bằng nhau nên bộ ngắn hơn luôn được coi là nhỏ hơn. Nhờ đó `bisect_left(catalog, (giá,))` luôn dừng tại chỉ số đầu tiên có giá lớn hơn hoặc bằng `giá`.

* **Danh sách dữ liệu mẫu `make_catalog()` (8 phần tử, chỉ số 0-based):**
  * Vị trí `0`: `(2490000, "NK1007", "Nồi chiên không dầu")`
  * Vị trí `1`: `(3990000, "NK1002", "Máy lọc không khí")`
  * Vị trí `2`: `(3990000, "NK1005", "Lò vi sóng")`
  * Vị trí `3`: `(6490000, "NK1001", "Máy giặt 8kg")`
  * Vị trí `4`: `(8990000, "NK1004", "Tủ lạnh 300L")`
  * Vị trí `5`: `(8990000, "NK1008", "Điều hòa 1HP")`
  * Vị trí `6`: `(12990000, "NK1003", "Tivi 55 inch")`
  * Vị trí `7`: `(24990000, "NK1006", "Laptop văn phòng")`

* **Vị trí trả về của `bisect_left` với các mốc giá yêu cầu:**
  * Mốc `3.990.000`: `bisect_left(catalog, (3990000,))` = `1`; `bisect_left(catalog, (3990001,))` = `3` (bao trọn 2 sản phẩm giá `3.990.000đ` ở chỉ số `1` và `2`).
  * Mốc `4.000.000`: `bisect_left(catalog, (4000000,))` = `3`; `bisect_left(catalog, (4000001,))` = `3` (không có sản phẩm đúng mức này).
  * Mốc `8.990.000`: `bisect_left(catalog, (8990000,))` = `4`; `bisect_left(catalog, (8990001,))` = `6` (bao trọn 2 sản phẩm giá `8.990.000đ` ở chỉ số `4` và `5`).
  * Mốc `9.000.000`: `bisect_left(catalog, (9000000,))` = `6`; `bisect_left(catalog, (9000001,))` = `6` (bắt đầu nhóm sản phẩm từ `12.990.000đ`).

---

## 4. Mốc "giá đến + 1"

* **Lý do dùng `high + 1`:** Cận trên `right` trong lát cắt `catalog[left:right]` không bao gồm phần tử tại vị trí `right`. Để lấy cả những sản phẩm có giá đúng bằng `high`, điểm dừng `right` phải nằm ngay sau toàn bộ nhóm có giá `high`, tức là vị trí đầu tiên có giá `>= high + 1` (`bisect_left(catalog, (high + 1,))`).
* **Lý do `bisect_right(catalog, (high,))` bị sai:** Hàm `bisect_right` tìm vị trí đứng sau mọi phần tử nhỏ hơn hoặc bằng khóa tìm kiếm. Vì khóa là bộ 1 phần tử `(high,)` luôn nhỏ hơn bộ 3 phần tử `(high, mã, tên)` theo quy tắc so sánh độ dài tuple, `bisect_right(catalog, (high,))` sẽ dừng **trước** nhóm `(high, mã, tên)`, khiến toàn bộ sản phẩm có giá đúng bằng `high` bị loại khỏi kết quả.

---

## 5. Big-O

* **Các hàm lọc (`in_range`, `below`, `at_least`):**
  * Thời gian: $O(\log n + k)$, trong đó $O(\log n)$ là chi phí tìm kiếm nhị phân bằng `bisect_left` và $O(k)$ là chi phí sao chép lát cắt gồm $k$ sản phẩm kết quả.
  * Bộ nhớ phụ: $O(k)$ cho danh sách mới được cắt ra.

* **Hàm gợi ý (`suggest`):**
  * Thời gian: $O(\log n)$ nhờ một lần gọi `bisect_left` (nếu dùng lát cắt `catalog[:split]` và `catalog[split:]` thì chi phí sao chép lát cắt là $O(n)$, còn truy cập trực tiếp qua chỉ số `split - 1` và `split` đạt chuẩn $O(\log n)$).
  * Bộ nhớ phụ: $O(1)$ khi truy cập trực tiếp theo chỉ số.

* **Hàm thêm sản phẩm (`add_product`):**
  * Thời gian: $O(n)$ — kiểm tra trùng mã qua tập hợp `codes` mất $O(1)$ trung bình, tìm vị trí chèn bằng `bisect_left` mất $O(\log n)$, nhưng thao tác `catalog.insert(pos, entry)` phải dịch chuyển tối đa $n$ phần tử phía sau nên tổng thời gian là $O(n)$.
  * Bộ nhớ phụ: $O(1)$ cho mỗi lần thêm.