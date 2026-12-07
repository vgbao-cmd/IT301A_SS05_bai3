# Phân tích lỗi hàng chờ đặt xe

## 1. Chạy tay mã cũ

| Thao tác | Nội dung hàng đợi (đầu → cuối) |
|---|---|
| Ban đầu | `[]` |
| `join("YC01")` | `[YC01]` |
| `join("YC02")` | `[YC01, YC02]` |
| `join("YC03")` | `[YC01, YC02, YC03]` |
| `join("YC04")` | `[YC01, YC02, YC03, YC04]` |
| `serve()` dùng `pop()` | Trả `YC04`; còn `[YC01, YC02, YC03]` |
| `serve()` dùng `pop()` | Trả `YC03`; còn `[YC01, YC02]` |
| `position("YC04")` | Gây `ValueError`: `YC04` đã bị phục vụ và không còn trong hàng |

Thao tác `pop()` làm sai thứ tự phục vụ: nó lấy phần tử cuối nên người đến sau được phục vụ trước. `position` cũng có lỗi độc lập: `list.index` đếm từ 0, trong khi vị trí cần hiển thị đếm từ 1.

## 2. Sửa `serve` và độ phức tạp

Với list, dùng `pop(0)` để lấy yêu cầu ở đầu hàng. Nếu hàng rỗng thì trả `None` trước khi gọi `pop(0)`. `pop(0)` là **O(n)** vì phải dịch các phần tử còn lại sang trái.

Với 300 người, một lần phục vụ có thể dịch tối đa 299 tham chiếu; chi phí thường vẫn nhỏ. Với 200.000 người, một lần có thể dịch 199.999 tham chiếu, nên phục vụ lặp lại sẽ tốn kém đáng kể. Nếu hàng cần quy mô lớn và phục vụ thường xuyên, `collections.deque` với `popleft()` phù hợp hơn vì lấy đầu hàng O(1). Bài này giữ list theo cấu trúc đã cho.

## 3. Vị trí và hủy yêu cầu

`list.index(code)` trả chỉ số bắt đầu từ 0, nên kết quả nhỏ hơn số thứ tự cho khách đúng một đơn vị. Khi mã không có trong list, `index` ném `ValueError`. Bản sửa cộng 1 khi tìm thấy mã và bắt `ValueError` để trả `None` khi không tìm thấy.

`list.remove(code)` ném `ValueError` nếu mã không có trong hàng, chẳng hạn mã đã được phục vụ hoặc chưa từng được thêm. Bản sửa bắt lỗi đó và trả `False`; nếu xóa thành công thì trả `True`.

Trong trường hợp xấu nhất, `position` phải xét n phần tử để tìm mã ở cuối hàng hoặc kết luận mã không có: O(n). `cancel` phải tìm mã qua tối đa n phần tử; khi xóa, list còn phải dịch tối đa n−1 phần tử. Vì vậy `cancel` cũng là O(n).

## 4. Bốn bộ dữ liệu kiểm tra

| Trường hợp | Dữ liệu / thao tác | Kết quả mong đợi |
|---|---|---|
| Hàng rỗng | `serve()`, `position("YC01")`, `cancel("YC01")`, `size()` | `None`, `None`, `False`, `0` |
| Hủy mã không có | Hàng `[YC01, YC02]`; `cancel("YC09")` | `False`; hàng vẫn `[YC01, YC02]`, kích thước `2` |
| Mã đứng đầu | Hàng `[YC01, YC02, YC03]`; `position("YC01")` | `1` |
| Mã đứng cuối | Hàng `[YC01, YC02, YC03]`; `position("YC03")` | `3` |
