# Phân tích và thiết kế: đặt cọc CellphoneS

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem toàn bộ | Chọn cách xem `1` | Chuỗi `to_text()` và `Tổng: <n> khách` | Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 1. Xem trang | Chọn cách xem `2`, vị trí bắt đầu | Tối đa 3 dòng `<vị trí>. <mã khách>` | Start không nguyên: `Lỗi: Vị trí phải là số nguyên`; ngoài phạm vi: `Lỗi: Vị trí phải từ 1 đến <n>` |
| 2. Đặt cọc | Mã khách | `Đã nhận cọc của <mã>, vị trí <n>.` | Sai mã; mã trùng |
| 3. Chèn ưu tiên | Mã khách, vị trí 1..n+1 | `Đã chèn <mã> vào vị trí <k>.` | Kiểm tra mã trước vị trí; sai mã; trùng mã; vị trí sai |
| 4. Hủy suất | Vị trí 1..n | `Đã hủy suất của <mã> (vị trí <k>).` | Rỗng; vị trí không nguyên; ngoài phạm vi |
| 5. Thoát | Không nhập dữ liệu | `Đã lưu danh sách đặt cọc. Tạm biệt!` | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

Mã khách bỏ khoảng trắng hai đầu, đổi hoa và bắt buộc có dạng `KH` cộng 3 chữ số.

## 2. Luồng chương trình

1. Tạo danh sách mẫu KH101 đến KH105.
2. Vòng lặp in menu chính, đọc lựa chọn.
3. Chọn 1: in menu phụ. Chọn 1 in toàn bộ; chọn 2 đọc start và in tối đa 3 khách.
4. Chọn 2: đọc mã, gọi `deposit()`, bắt `ValueError` để in `Lỗi: <thông báo>`.
5. Chọn 3: đọc mã rồi vị trí; gọi `prioritize()` để kiểm tra mã trước vị trí.
6. Chọn 4: đọc vị trí; gọi `cancel_at()`; danh sách rỗng được kiểm tra trước parse vị trí.
7. Chọn 5: in thông báo lưu danh sách và thoát.
8. Phím khác: in thông báo menu hoặc menu phụ sai rồi quay lại vòng lặp.

## 3. Sơ đồ con trỏ khi chèn, hủy

Chèn vào danh sách rỗng:

```text
head -> [B] <- tail
[B].next = None
```

Chèn vị trí 1:

```text
trước: head -> [B] -> [C] -> None
sau:   head -> [A] -> [B] -> [C] -> None
[A].next = [B]; tail không đổi
```

Chèn giữa tại vị trí k:

```text
trước: [P] -> [C] -> [D]
sau:   [P] -> [X] -> [C] -> [D]
[P].next = [X]; [X].next = [C]
```

Chèn cuối n + 1:

```text
trước: ... -> [D] <- tail
sau:   ... -> [D] -> [E] <- tail
[D].next = [E]; tail = [E]; [E].next = None
```

Hủy tail vị trí n:

```text
trước: ... -> [C] -> [D] <- tail
sau:   ... -> [C] <- tail
[C].next = None
```

Hủy head hoặc danh sách một node:

```text
head = head.next
tail = None nếu head trở thành None
```

## 4. Số node đi qua và Big-O

| Phương thức | Số node đi qua (vị trí k) | Big-O |
|---|---|---|
| `count()` | n node | O(n) |
| `get(index k)` | k lần di chuyển, thêm 1 node kiểm tra | O(k), O(n) tối đa |
| `insert_at(k-1)` | k-1 node để tới node trước vị trí | O(k), O(n) tối đa |
| `remove_at(k-1)` | k-1 node tới node trước vị trí | O(k), O(n) tối đa |
| `page(start)` | tối đa 3 lần `get()`; mỗi get bắt đầu từ head | O(n) nếu start/đuôi xa |
| `deposit()` | Kiểm tra trùng n node + add cuối | O(n) |
| `prioritize()` | Kiểm tra trùng n node + tìm k node + chèn | O(n) |
| `cancel_at()` | Đếm n + tìm k node | O(n) |

## 5. So với list Python

- Trong danh sách liên kết, chèn ở vị trí 1 chỉ đổi `head` và con trỏ `next` của node mới: O(1).
- Với `list.insert(0, x)` của Python, mọi phần tử phải dời sang chỉ số kế tiếp: O(n).
- Hủy ở vị trí 1 tương tự: linked list đổi `head` O(1); `del list[0]` dời n-1 phần tử còn lại O(n).
- Hủy/chèn cuối linked list là O(1) nhờ `tail`, còn lấy phần tử theo index vẫn cần duyệt O(n).
