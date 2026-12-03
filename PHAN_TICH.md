# Phân tích và thiết kế: tra cứu giao dịch theo mã

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `find_transaction(codes, target, index=0)` | `codes`: list[str], `target`: str, `index`: int | Vị trí đầu tiên của mã giao dịch, bắt đầu từ 0 | Danh sách rỗng hoặc không tìm thấy: `-1`; mã thường hoặc thừa khoảng trắng vẫn tìm được sau chuẩn hóa; mã trùng trả về vị trí đầu tiên |
| `count_matches(codes, target, index=0)` | `codes`: list[str], `target`: str, `index`: int | Số lần mã xuất hiện từ vị trí index trở đi | Danh sách rỗng hoặc không có mã phù hợp: `0`; mã trùng được đếm đầy đủ |
| `search_message(codes, target)` | `codes`: list[str], `target`: str | Chuỗi thông báo tìm thấy mã và dòng tương ứng | Không tìm thấy: thông báo không tìm thấy; mã trống: yêu cầu nhập lại; mã trùng: thông báo số lần xuất hiện và yêu cầu kiểm tra |

Chuẩn hóa mã bằng hàm `normalize(code)`:
- Bỏ khoảng trắng ở hai đầu bằng `strip()`.
- Chuyển toàn bộ ký tự thành chữ in hoa bằng `upper()`.

## 2. Ba câu hỏi kiểm tra

| Câu hỏi | find_transaction | count_matches |
|---|---|---|
| Cơ sở | `index >= len(codes)` thì trả về `-1` vì đã duyệt hết danh sách mà không tìm thấy | `index >= len(codes)` thì trả về `0` vì không còn phần tử nào để đếm |
| Phần ghép | Nếu mã hiện tại trùng thì trả về index; nếu không thì gọi lại hàm tại `index + 1` | Cộng 1 nếu mã hiện tại trùng, cộng 0 nếu không trùng, sau đó cộng kết quả của lời gọi tiếp theo |
| Tiến về cơ sở | Mỗi lần gọi tăng index thêm 1 nên index tiến đến độ dài danh sách | Mỗi lần gọi tăng index thêm 1 nên index tiến đến độ dài danh sách |

Hai hàm đều xử lý trường hợp danh sách rỗng nhờ điều kiện cơ sở.

## 3. Cắt list và truyền vị trí

| Cách | Số phần tử bị sao chép với n giao dịch |
|---|---:|
| `codes[1:]` | `(n-1) + (n-2) + ... + 1 = n(n-1)/2`, tức O(n²) |
| `index` | 0 phần tử, không tạo list mới |

Giải thích:

- Cách cắt list tạo ra một list mới ở mỗi lần gọi đệ quy.
- Khi danh sách có n phần tử, tổng số phần tử bị sao chép là n(n-1)/2.
- Cách truyền index giữ nguyên list ban đầu và chỉ thay đổi vị trí đang xét.
- Vì vậy, truyền index tiết kiệm bộ nhớ và tránh sao chép dữ liệu không cần thiết.

Chọn phương pháp truyền index.

## 4. Chạy tay find_transaction(["A", "B", "C"], "C")

Ban đầu gọi `find_transaction(["A", "B", "C"], "C", 0)`.

| Lời gọi | index | Mã đang xét | Kết quả |
|---|---:|---|---|
| Lần 1 | 0 | A | Không trùng, gọi tiếp |
| Lần 2 | 1 | B | Không trùng, gọi tiếp |
| Lần 3 | 2 | C | Trùng, trả về 2 |

Khi quay lên:
- Lời gọi tại index = 2 trả về 2.
- Lời gọi tại index = 1 nhận kết quả 2 và trả về 2.
- Lời gọi tại index = 0 nhận kết quả 2 và trả về 2.

Kết quả cuối cùng: `2`.

## 5. Call stack khi tìm ở dòng 600; trường hợp 5.000 giao dịch

Khi tìm mã ở dòng 600, vị trí trong list là index = 599.

Call stack phát triển như sau:

```text
find_transaction(codes, target, 0)
    find_transaction(codes, target, 1)
        find_transaction(codes, target, 2)
            ...
                find_transaction(codes, target, 597)
                    find_transaction(codes, target, 598)
                        find_transaction(codes, target, 599)
                            Trả về 599
```

- Có 600 lời gọi khi tìm thấy mã ở dòng cuối.
- Mỗi lời gọi giữ lại một khung trên call stack cho đến khi kết quả được trả về.
- Độ sâu tối đa của lời gọi tìm kiếm là 600, chưa tính các hàm bên ngoài.

Nếu danh sách có 5.000 giao dịch, chương trình có thể gặp `RecursionError` vì độ sâu đệ quy vượt giới hạn mặc định của Python.

Cách xử lý:
- Với yêu cầu bài tập, giữ phương pháp đệ quy theo index để thống nhất với kiến thức đang học.
- Trong hệ thống thực tế, nên chuyển sang vòng lặp để duyệt danh sách, tránh phụ thuộc vào giới hạn đệ quy.
- Không nên tùy tiện tăng giới hạn đệ quy vì có thể gây tràn ngăn xếp.

## 6. Độ phức tạp

Gọi n là số giao dịch trong danh sách.

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `find_transaction` | O(n) | O(n) do call stack |
| `count_matches` | O(n) | O(n) do call stack |
| `search_message` | O(n) | O(n) do call stack |

Giải thích:

- `find_transaction` trong trường hợp xấu nhất phải duyệt toàn bộ danh sách.
- `count_matches` luôn duyệt toàn bộ phần danh sách từ index đến cuối.
- `search_message` gọi `find_transaction` và `count_matches` khi tìm thấy mã. Hai lần duyệt diễn ra tuần tự nên độ phức tạp thời gian vẫn là O(n), bộ nhớ phụ tối đa là O(n), không phải O(2n).

### Tổng số lời gọi đệ quy trong search_message

Giả sử mã cần tìm xuất hiện lần đầu ở vị trí k:

- `find_transaction` có k + 1 lời gọi.
- `count_matches` có n + 1 lời gọi, bao gồm lời gọi ở trường hợp cơ sở.

Tổng cộng:

`(k + 1) + (n + 1) = n + k + 2` lời gọi.

Nếu mã xuất hiện ở dòng cuối, k = n - 1, tổng số lời gọi là `2n + 1`.

Nếu không tìm thấy mã, `search_message` chỉ cần gọi `find_transaction`, tổng cộng n + 1 lời gọi.

## 7. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `find_transaction(CODES, "MM2403")` | `2` | `2` |
| `find_transaction(CODES, "mm2405 ")` | `4` | `4` |
| `find_transaction(CODES, "MM2402")` | `1` | `1` |
| `count_matches(CODES, "MM2402")` | `2` | `2` |
| `find_transaction([], "MM2401")` | `-1` | `-1` |
| `count_matches([], "MM2401")` | `0` | `0` |
| `search_message(CODES, "MM9999")` | `Không tìm thấy giao dịch MM9999.` | `Không tìm thấy giao dịch MM9999.` |
| `search_message(CODES, "  ")` | `Mã giao dịch trống, vui lòng nhập lại.` | `Mã giao dịch trống, vui lòng nhập lại.` |
| Tìm `MM00599` trong danh sách 600 giao dịch | `599` | `599` |

Các bộ dữ liệu trên kiểm tra:
- Mã viết thường và thừa khoảng trắng.
- Mã xuất hiện nhiều lần.
- Mã không tồn tại.
- Danh sách rỗng.
- Mã tìm kiếm trống.
- Danh sách dài 600 giao dịch.

Kết luận: Giải pháp sử dụng đệ quy theo vị trí index, không sửa list ban đầu, không cắt list và không tạo list mới trong quá trình tìm kiếm. Hai hàm đệ quy đáp ứng yêu cầu nghiệp vụ và xử lý được danh sách 600 giao dịch.
