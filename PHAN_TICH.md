
# Phân tích và thiết kế: bán hàng Phúc Long

## 1. Input / Output

| Chức năng                                            | Dữ liệu nhập (kiểu)                                                                  | Kết quả khi hợp lệ                                                                                                   | Thông báo trong các bẫy                                                                                                                                                      |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `make_menu()` / Xem thực đơn                      | Không có; thực đơn là `dict` mã món -> `(tên món, giá)`                   | In từng mã, tên và giá theo thứ tự thực đơn                                                                    | Không có bẫy dữ liệu                                                                                                                                                        |
| `sell(menu, sales, code_text, qty_text)` / Bán món | `menu`: dict; `sales`: dict; `code_text`: chuỗi; `qty_text`: chuỗi số nguyên | Chuẩn hóa mã bằng `strip().upper()`, cộng số ly vào `sales`, trả `(tên món, tổng số ly của món)`     | Mã không có: `Không có món <MÃ>`; số ly rỗng, không phải số nguyên hoặc ngoài 1–20: `Số ly phải từ 1 đến 20`; dữ liệu sai không làm đổi `sales` |
| `shift_report(menu, sales)` / Thống kê ca          | `menu`: dict; `sales`: dict mã món -> số ly                                       | Trả list các dòng món đã bán theo thứ tự thực đơn, sau đó là tổng doanh thu                              | Ca chưa bán: `['Tổng doanh thu: 0đ']`                                                                                                                                      |
| `best_sellers(menu, sales)` / Món bán chạy nhất  | `menu`: dict; `sales`: dict mã món -> số ly                                       | Trả `(list tên món có số ly cao nhất, số ly cao nhất)`; nếu hòa thì lấy tất cả theo thứ tự thực đơn | Ca chưa bán: `ValueError('Ca này chưa bán món nào')`                                                                                                                    |

## 2. Luồng chương trình

1. Khởi tạo `menu = make_menu()` và `sales = {}` cho ca mới.
2. Hiển thị menu chính và nhận lựa chọn từ 1 đến 5.
3. Nếu chọn 1, duyệt thực đơn và in mã món, tên món, giá.
4. Nếu chọn 2, nhập mã món và số ly; chuẩn hóa mã, kiểm tra món tồn tại, kiểm tra số ly từ 1 đến 20; nếu hợp lệ thì cập nhật `sales[code] = sales.get(code, 0) + qty`; nếu sai thì in lỗi và giữ nguyên số liệu.
5. Nếu chọn 3, gọi `shift_report`; in các món đã bán theo thứ tự thực đơn và tổng doanh thu.
6. Nếu chọn 4, gọi `best_sellers`; in tất cả món có số ly cao nhất. Nếu ca chưa bán món nào thì in lỗi.
7. Nếu chọn 5, in `Đã chốt ca. Tạm biệt!` và kết thúc. Lựa chọn khác thì in thông báo menu không hợp lệ và quay lại menu chính.

## 3. Dict sales sau từng lần bán

| Lần bán | Dữ liệu nhập       | Kết quả                               | `sales` sau lần bán    |
| --------- | --------------------- | --------------------------------------- | -------------------------- |
| Ban đầu | Chưa có lượt bán | Khởi tạo ca                           | `{}`                     |
| 1         | `td02`, `3`       | Đã bán Trà đào. Trong ca: 3 ly    | `{'TD02': 3}`            |
| 2         | `XX99`, `1`       | Lỗi: Không có món XX99              | `{'TD02': 3}`            |
| 3         | `CF03`, `25`      | Lỗi: Số ly phải từ 1 đến 20       | `{'TD02': 3}`            |
| 4         | `CF03`, `3`       | Đã bán Cà phê sữa. Trong ca: 3 ly | `{'TD02': 3, 'CF03': 3}` |
| 5         | `TD02`, `1`       | Đã bán Trà đào. Trong ca: 4 ly    | `{'TD02': 4, 'CF03': 3}` |

Sau các lượt bán hợp lệ, doanh thu Trà đào là `4 × 50.000 = 200.000đ`, doanh thu Cà phê sữa là `3 × 45.000 = 135.000đ`, tổng doanh thu là `335.000đ`. Món bán chạy nhất là Trà đào với 4 ly.

## 4. So sánh list các lần bán và dict đếm

- Cách cũ lưu từng lần bán vào list. Thêm một lần bán vào cuối list có chi phí trung bình `O(1)`. Tuy nhiên, cuối ca phải duyệt các lần bán để đếm cho từng món. Nếu có `n` lần bán và `m` món trong thực đơn, cách duyệt lồng nhau tốn `O(m × n)` thời gian; nếu số món tăng cùng quy mô dữ liệu thì chi phí có thể tăng gần bậc hai.
- Cách mới cập nhật ngay bằng `sales[code] = sales.get(code, 0) + qty`. Tra cứu và cập nhật dict có thời gian trung bình `O(1)` cho mỗi lần bán; với `n` lần bán, tổng thời gian ghi nhận trung bình là `O(n)`. Không cần duyệt lại toàn bộ lịch sử bán để đếm số ly.
- Khi thống kê, `shift_report` duyệt `m` món trong thực đơn nên tốn `O(m)`; `best_sellers` tìm số ly lớn nhất và duyệt thực đơn để lấy các món hòa nên cũng tốn `O(m)`. Bộ nhớ phụ của dict đếm là `O(u)`, với `u` là số mã món khác nhau đã bán; list cũ cần `O(n)` để lưu từng lượt bán.
- Với thực đơn cố định 5 món, mỗi lần bán bằng dict có chi phí trung bình `O(1)`, phù hợp với ca có hàng nghìn hoặc hàng trăm nghìn lượt bán. Dict vừa đếm ngay khi bán, vừa bảo đảm mã viết thường như `td02` được chuẩn hóa thành `TD02`, tránh đếm thành món khác.
