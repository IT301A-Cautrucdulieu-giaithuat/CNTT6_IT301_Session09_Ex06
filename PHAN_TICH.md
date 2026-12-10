# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

* **Diễn biến qua từng lệnh:**
  1. `enqueue("TK101")`: `tail` đang là `None`, nên `head` và `tail` cùng trỏ tới nút `TK101`.
  2. `enqueue("TK102")`: `tail` khác `None` (đang ở `TK101`), nhánh `else` nối `self.tail.next = node` (`TK101.next = TK102`) nhưng **quên cập nhật `self.tail = node`**, khiến `tail` vẫn kẹt tại `TK101`.
  3. `enqueue("TK103")`: `tail` vẫn đang ở `TK101`, nên `self.tail.next = node` **ghi đè `TK101.next` trỏ thẳng sang `TK103`**.

* **Sơ đồ chuỗi nút sau ba lần `enqueue`:**
  ```text
  head, tail
      ▼
   [TK101] ---------> [TK103] -> None    (_size = 3)

   [TK102] -> None    (bị tách rời khỏi chuỗi, không có tham chiếu tới)
  ```
  - `head` và `tail` cùng trỏ tới nút `TK101`.
  - Nút `TK102` bị cô lập hoàn toàn bên ngoài chuỗi nút.

* **Vì sao `TK102` bị mất:** Vì `tail` không được dời sang `TK102` sau lần `enqueue` thứ hai, nên lần `enqueue("TK103")` thứ ba đã ghi đè con trỏ `TK101.next` từ `TK102` thành `TK103`. Nút `TK102` mất liên kết khỏi danh sách và bị bộ thu gom rác của Python thu hồi, trong khi `_size` vẫn tăng lên `3` (dẫn đến lần `dequeue()` thứ ba gặp `head is None` và báo `IndexError: hàng đợi rỗng`).

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

* **Sửa `enqueue`:** Thêm dòng `self.tail = node` ở cuối nhánh `else` để `tail` luôn cập nhật trỏ tới nút cuối cùng mới thêm vào:
  ```python
  def enqueue(self, order):
      node = Node(order)
      if self.tail is None:
          self.head = node
          self.tail = node
      else:
          self.tail.next = node
          self.tail = node
      self._size += 1
  ```

* **Vì sao sau khi sửa `enqueue`, `peek()` lại trả sai đơn:**
  - Ở mã gốc, do `enqueue` quên dời `tail`, `tail` luôn đứng im ở phần tử đầu tiên (`TK101`), nên lỗi `return self.tail.value` trong `peek()` vô tình trùng với đơn đầu hàng và bị che khuất.
  - Khi `enqueue` được sửa đúng, `tail` được cập nhật sang nút mới nhất ở cuối hàng (`TK103`). Lúc này `peek()` trả về `self.tail.value` sẽ hiển thị nhầm **đơn vừa vào ở cuối hàng** thay vì **đơn đứng đầu hàng** sắp được đóng gói.

* **Sửa `peek`:** Thay `return self.tail.value` bằng `return self.head.value`.

## 3. Hàng rỗng rồi thêm 2 đơn

Giả sử đã sửa `enqueue` và `peek`, nhưng chưa sửa `dequeue`:

| Bước | `head` | `tail` | Chuỗi nút |
|---|---|---|---|
| Sau `enqueue` `TK101`, `TK102`, `TK103` | `TK101` | `TK103` | `TK101 -> TK102 -> TK103 -> None` (`_size = 3`) |
| Sau `dequeue()` lần 1 (lấy `TK101`) | `TK102` | `TK103` | `TK102 -> TK103 -> None` (`_size = 2`) |
| Sau `dequeue()` lần 2 (lấy `TK102`) | `TK103` | `TK103` | `TK103 -> None` (`_size = 1`) |
| Sau `dequeue()` lần 3 (lấy `TK103`) | `None` | `TK103` *(lỗi)* | Từ `head`: `None` (`_size = 0`; `tail` vẫn dính nút `TK103` cũ) |
| Sau `enqueue("TK104")` | `None` | `TK104` | Từ `head`: `None` (còn `TK103` cũ nối `TK103 -> TK104 -> None`, `_size = 1`) |
| Sau `enqueue("TK105")` | `None` | `TK105` | Từ `head`: `None` (còn `TK103` cũ nối `TK103 -> TK104 -> TK105 -> None`, `_size = 2`) |

* **Sau lần `dequeue()` lấy `TK103`, `head` và `tail` trỏ tới đâu:** `head` trỏ tới `None`, còn `tail` **vẫn trỏ tới nút `TK103` cũ** vừa bị lấy ra khỏi hàng.
* **Lần `enqueue("TK104")` gắn nút vào đâu:** Vì `self.tail` khác `None`, `enqueue` chạy vào nhánh `else` và **gắn nút `TK104` vào sau nút `TK103` cũ** (`TK103.next = TK104`), trong khi `head` vẫn là `None`. Do đó các đơn mới bị nối vào nút rác đã xóa nên `dequeue()` kế tiếp vẫn báo `IndexError: hàng đợi rỗng`.

## 4. Sửa dequeue; tail is None

* **Sửa `dequeue`:** Sau khi dời `self.head = self.head.next`, kiểm tra nếu `self.head is None` (vừa lấy nút cuối cùng làm hàng đợi rỗng) thì đặt lại `self.tail = None`:
  ```python
  def dequeue(self):
      if self.head is None:
          raise IndexError("hàng đợi rỗng")
      value = self.head.value
      self.head = self.head.next
      if self.head is None:
          self.tail = None
      self._size -= 1
      return value
  ```

* **Vì sao `enqueue` dựa vào `tail is None` để nhận biết hàng rỗng:**
  - Khi lớp `PackingQueue` duy trì đúng bất biến cấu trúc (hàng rỗng $\iff$ `head is None` và `tail is None`; hàng có phần tử $\iff$ cả `head` và `tail` đều khác `None`), kiểm tra `self.tail is None` tương đương với kiểm tra hàng rỗng.
  - Ngoài ra, kiểm tra trực tiếp `self.tail is None` bảo vệ trực tiếp phép truy cập `self.tail.next` ở nhánh `else`: nếu `tail` đang `None` thì không được phép truy cập `.next` (tránh `AttributeError`) mà phải gán đồng thời cả `head` và `tail` tới nút mới.

## 5. Big-O; nếu không có tail

* **Độ phức tạp thời gian của bốn thao tác:**
  - `enqueue(order)`: **$O(1)$** (truy cập thẳng `self.tail`, nối nút mới và cập nhật `tail`).
  - `dequeue()`: **$O(1)$** (đọc `self.head.value` và dời `self.head` sang nút kế).
  - `peek()`: **$O(1)$** (truy cập trực tiếp `self.head.value`).
  - `size()`: **$O(1)$** (trả về thuộc tính `self._size`).

* **Nếu không có `tail`, `enqueue` tốn bao nhiêu:** Nếu chỉ lưu con trỏ `head` mà không có `tail`, mỗi lần thêm đơn mới ở cuối hàng đều phải duyệt tuần tự từ `head` qua toàn bộ $n$ nút hiện có để tìm nút cuối cùng (`current.next is None`), khiến độ phức tạp của `enqueue` tăng từ **$O(1)$** lên **$O(n)$**.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| **1. Hàng 1 đơn:** `enqueue("TK101")`, gọi `peek()`, `dequeue()`, kiểm tra `size()` và `tail is None` | `peek()` trả về `"TK101"`; `dequeue()` trả về `"TK101"`; `size() == 0`; `tail is None` | Đạt — `peek() == "TK101"`, `dequeue() == "TK101"`, `head` và `tail` đều về `None`, `size() == 0` |
| **2. Lấy hết rồi thêm lại:** `enqueue("TK101")`, `dequeue()`, sau đó `enqueue("TK102")`, `enqueue("TK103")`, `dequeue()` 2 lần | Lần đầu trả về `"TK101"`; sau khi thêm lại, hai lần `dequeue()` trả về `"TK102"`, `"TK103"` | Đạt — hàng rỗng đặt lại `tail = None`, các đơn mới nối đúng từ `head` và ra đúng thứ tự FIFO |
| **3. `peek` khi rỗng:** Khởi tạo `PackingQueue()` rỗng (hoặc sau khi lấy hết đơn) rồi gọi `peek()` | Báo ngoại lệ `IndexError("hàng đợi rỗng")` | Đạt — ném đúng `IndexError("hàng đợi rỗng")` |
| **4. Thêm xen kẽ lấy:** `enqueue("TK101")`, `enqueue("TK102")`, `dequeue()`, `enqueue("TK103")`, `peek()`, `dequeue()` 2 lần | `dequeue()` đầu ra `"TK101"`; `peek()` ra `"TK102"`; hai lần `dequeue()` sau ra `"TK102"`, `"TK103"` | Đạt — các con trỏ `head`, `tail` và `_size` luôn đồng bộ sau từng bước xen kẽ |

## 7. Vì sao test kiểm tra q.tail is None ngay sau khi lấy hết

* Việc quên đặt lại `tail = None` khi lấy phần tử cuối cùng là một **lỗi ngầm** không làm sai kết quả của chính lệnh `dequeue()` đó (vì `dequeue()` vẫn trả về đúng giá trị nút cuối, `head` vẫn về `None` và `_size` vẫn về `0`).
* Nếu bộ kiểm thử chỉ kiểm tra giá trị trả về của `dequeue()` mà dừng lại ngay sau khi lấy hết đơn, lỗi con trỏ treo (`tail` vẫn trỏ vào nút đã xóa) sẽ không bị phát hiện và chỉ bộc lộ ở một thời điểm khác khi có đơn mới được `enqueue` vào. Khẳng định `assert q.tail is None` ngay sau khi hàng rỗng giúp phát hiện trực tiếp sự sai lệch trạng thái bên trong cấu trúc dữ liệu trước khi nó làm hỏng các thao tác về sau.