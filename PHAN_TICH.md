# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Sau khi gọi `enqueue("TK101")`, `enqueue("TK102")`, `enqueue("TK103")` với mã nguồn hiện tại:

* **Lần 1 (`enqueue("TK101")`)**: Hàng rỗng (`tail is None`), cả `head` và `tail` đều trỏ vào nút `TK101`.
  `head, tail -> [TK101 | None]`
* **Lần 2 (`enqueue("TK102")`)**: `self.tail.next = node` gắn `TK102` vào sau `TK101`, nhưng **quên cập nhật `self.tail = node`**. Lúc này `tail` vẫn đứng yên tại `TK101`.
  `head, tail -> [TK101] -> [TK102 | None]`
* **Lần 3 (`enqueue("TK103")`)**: Vì `tail` vẫn đang trỏ ở `TK101`, lệnh `self.tail.next = node` ghi đè liên kết `next` của `TK101` sang trỏ thẳng tới `TK103`.

**Sơ đồ chuỗi nút thực tế:**
```text
head, tail
   │
   ▼
[TK101] ──────────► [TK103 | None]

[TK102 | None]   (bị cắt đứt liên kết, trôi nổi trong bộ nhớ)
```

* **`head` và `tail` trỏ tới đâu:** Cả hai con trỏ `head` và `tail` đều đang trỏ vào nút đầu tiên là `TK101`.
* **Nút `TK102` nằm ở đâu & vì sao bị mất:** `TK102` không còn nằm trong chuỗi liên kết từ `head` nữa (trở thành nút mồ côi). Nguyên nhân là do hàm `enqueue` thiếu dòng cập nhật `self.tail = node`, khiến mọi đơn hàng thêm mới sau đó đều ghi đè vào `TK101.next`, làm `TK103` đè mất tham chiếu tới `TK102`. Khi lấy hết `TK101` và `TK103`, `head` thành `None` nhưng `_size` vẫn là `1`, gây lỗi `IndexError` ở lần lấy thứ ba.

---

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

**Sửa hàm `enqueue`:**
```python
def enqueue(self, order):
    node = Node(order)
    if self.tail is None:
        self.head = node
        self.tail = node
    else:
        self.tail.next = node
        self.tail = node  # Cập nhật tail luôn trỏ tới nút mới nhất ở cuối hàng
    self._size += 1
```

**Vì sao sau khi sửa `enqueue`, hàm `peek()` lại trả sai đơn?**
* Ở mã cũ, vì `tail` bị kẹt mãi ở nút đầu tiên (`TK101`), nên `return self.tail.value` vô tình trả về đúng giá trị của `head` khi chưa có thao tác `dequeue` nào.
* Khi sửa `enqueue` đúng chuẩn, `tail` di chuyển theo nút mới nhất được thêm vào cuối hàng (`TK103`). Lúc này `peek()` trả về `self.tail.value` nên bị lộ lỗi: hiển thị đơn vừa mới vào cuối hàng thay vì đơn đứng đầu hàng chờ đóng gói (`head`).

**Sửa hàm `peek`:**
```python
def peek(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")
    return self.head.value  # Xem đơn ở đầu hàng (head), không phải cuối hàng (tail)
```

---

## 3. Hàng rỗng rồi thêm 2 đơn

Giả sử đã sửa hai lỗi trên (`enqueue` và `peek`), chạy tay kịch bản từ lúc hàng có 3 đơn `TK101 -> TK102 -> TK103`:

| Bước | `head` | `tail` | Chuỗi nút |
|---|---|---|---|
| Ban đầu (đủ 3 đơn) | `TK101` | `TK103` | `[TK101] -> [TK102] -> [TK103 | None]` |
| `dequeue()` $\rightarrow$ `"TK101"` | `TK102` | `TK103` | `[TK102] -> [TK103 | None]` |
| `dequeue()` $\rightarrow$ `"TK102"` | `TK103` | `TK103` | `[TK103 | None]` |
| `dequeue()` $\rightarrow$ `"TK103"` | `None` | `TK103` *(Dangling pointer)* | Chuỗi rỗng, nhưng `tail` vẫn trỏ vào nút cũ `TK103` |
| `enqueue("TK104")` | `None` | `TK104` | `[TK103] -> [TK104 | None]` (`head` vẫn là `None`!) |
| `enqueue("TK105")` | `None` | `TK105` | `[TK103] -> [TK104] -> [TK105 | None]` (`head` vẫn là `None`!) |

* **Sau lần `dequeue` lấy `TK103`, `head` và `tail` trỏ tới đâu?** `head` chuyển thành `None` (do `TK103.next` là `None`), nhưng `tail` vẫn giữ tham chiếu cũ trỏ tới nút `TK103`.
* **Lần `enqueue("TK104")` gắn nút vào đâu?** Vì `enqueue` kiểm tra `if self.tail is None:` (mà `tail` đang khác `None`), nó nhảy vào nhánh `else` và gắn `TK104` vào sau nút `TK103` đã bị loại bỏ. Trong khi đó `head` vẫn là `None`, khiến hàng đợi bị coi là rỗng (`IndexError`) khi gọi `dequeue()` hoặc `peek()` tiếp theo.

---

## 4. Sửa dequeue; tail is None

**Sửa hàm `dequeue`:**
```python
def dequeue(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")
    value = self.head.value
    self.head = self.head.next
    if self.head is None:  # Nếu vừa lấy nút cuối cùng khiến hàng rỗng
        self.tail = None    # Phải đưa tail về None để đồng bộ trạng thái
    self._size -= 1
    return value
```

**Vì sao `enqueue` dựa vào `tail is None` để nhận biết hàng rỗng?**
* Trong cấu trúc hàng đợi cài bằng danh sách liên kết đơn, đầu vào nằm ở `tail` và đầu ra nằm ở `head`. Khi hàng đợi thực sự rỗng (chưa có phần tử hoặc đã lấy hết phần tử cuối cùng), cả `head` và `tail` đều phải mang giá trị `None` (bất biến cấu trúc dữ liệu: `head is None` $\Leftrightarrow$ `tail is None`).
* `enqueue` thao tác trực tiếp tại phía cuối hàng (`tail`). Việc kiểm tra `if self.tail is None:` giúp xác định ngay tại chỗ xem nút cuối cùng có đang tồn tại để móc nối `self.tail.next = node` hay không; nếu chưa có (`tail is None`), nó khởi tạo cả hai đầu `head = tail = node` mà không gây lỗi `AttributeError: 'NoneType' object has no attribute 'next'`.

---

## 5. Big-O; nếu không có tail

Gọi $n$ là số đơn hàng hiện có trong hàng chờ (`self._size`):

* **`enqueue(order)`**: **$O(1)$**. Nhờ có con trỏ `tail` trỏ trực tiếp tới nút cuối cùng, ta chỉ mất thời gian hằng số để gắn nút mới và cập nhật `tail`.
* **`dequeue()`**: **$O(1)$**. Lấy giá trị và dịch chuyển con trỏ `head = head.next` tại đầu danh sách chỉ tốn thời gian hằng số.
* **`peek()`**: **$O(1)$**. Truy xuất trực tiếp `self.head.value` mất thời gian hằng số.
* **`size()`**: **$O(1)$**. Trả về biến đếm `self._size` được duy trì sẵn mà không cần duyệt qua các nút.

**Nếu không có con trỏ `tail`, `enqueue` tốn bao nhiêu?**
* Nếu không lưu `tail`, mỗi lần thêm đơn mới vào cuối hàng, `enqueue` bắt buộc phải xuất phát từ `head` và duyệt tuần tự qua từng liên kết `.next` cho đến khi tìm thấy nút cuối cùng (`curr.next is None`). Khi đó độ phức tạp của `enqueue` sẽ suy biến từ **$O(1)$** thành **$O(n)$**.

---

## 6. Bộ dữ liệu thử

| Kịch bản | Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|
| **Hàng 1 đơn** | `enqueue("A")` $\rightarrow$ `peek()` $\rightarrow$ `size()` $\rightarrow$ `dequeue()` $\rightarrow$ `size()` | `peek()` = `"A"`, `size()` = `1`, `dequeue()` = `"A"`, `size()` = `0` | Khớp hoàn toàn (Đạt) |
| **Lấy hết rồi thêm lại** | `enqueue("A")` $\rightarrow$ `dequeue()` $\rightarrow$ `enqueue("B")` $\rightarrow$ `enqueue("C")` $\rightarrow$ `peek()` $\rightarrow$ `dequeue()` $\times 2$ | `peek()` = `"B"`, `dequeue()` lần lượt ra `"B"`, `"C"`, `size()` = `0` | Khớp hoàn toàn (Đạt) |
| **Peek khi rỗng** | Khởi tạo `q` $\rightarrow$ `peek()` (và thử `enqueue("A")` $\rightarrow$ `dequeue()` $\rightarrow$ `peek()`) | Đều ném ngoại lệ `IndexError("hàng đợi rỗng")` | Khớp hoàn toàn (Đạt) |
| **Thêm xen kẽ lấy** | `enqueue("A")` $\rightarrow$ `enqueue("B")` $\rightarrow$ `dequeue()` $\rightarrow$ `enqueue("C")` $\rightarrow$ `peek()` $\rightarrow$ `dequeue()` $\times 2$ | `dequeue()` đầu ra `"A"`, `peek()` = `"B"`, hai lần `dequeue()` sau ra `"B"`, `"C"` | Khớp hoàn toàn (Đạt) |

---

## 7. Vì sao test kiểm tra `q.tail is None` ngay sau khi lấy hết?

Trong bài kiểm thử `test_rong_roi_them_lai()`, ngay sau khi gọi `q.dequeue()` để lấy phần tử duy nhất `"A"`, lệnh `assert q.tail is None` được đặt trước khi thêm phần tử mới vì hai lý do kỹ thuật quan trọng:

1. **Bắt lỗi trạng thái nội bộ ngay tại thời điểm phát sinh (Fail-Fast):** Tại thời điểm vừa lấy hết đơn, kết quả trả về của `dequeue()` vẫn đúng (`"A"`), nên lỗi quên đặt `tail = None` bị che giấu hoàn toàn nếu chỉ nhìn từ bên ngoài. Việc kiểm tra trực tiếp `q.tail is None` giúp phát hiện ngay sự vi phạm tính toàn vẹn dữ liệu (trạng thái `head` là `None` nhưng `tail` vẫn trỏ vào nút cũ) thay vì phải chờ đến thao tác `enqueue` tiếp theo mới phát hiện hệ quả.
2. **Ngăn chặn rò rỉ bộ nhớ (Memory Leak):** Nếu `q.tail` vẫn giữ tham chiếu tới nút `"A"` sau khi hàng đợi đã rỗng và kho tạm ngưng nhận đơn trong thời gian dài, bộ thu gom rác (Garbage Collector) của Python sẽ không thể giải phóng vùng nhớ của nút `"A"` (cùng toàn bộ chuỗi nút phía sau nó nếu có). Đưa `tail` về `None` đảm bảo giải phóng triệt để tài nguyên bộ nhớ khi hàng chờ rỗng.