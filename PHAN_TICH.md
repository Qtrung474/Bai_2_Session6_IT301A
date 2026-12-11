# Phân tích lỗi: lịch trực tài xế

## 1. Sơ đồ tham chiếu của make_board(3) (mã hiện tại)

Lệnh `[[]] * 3` tạo 1 list ngoài gồm 3 ô (chỉ số 0, 1, 2), nhưng cả 3 ô đều trỏ tới cùng 1 list con rỗng duy nhất:

```text
board -> [ ô 0 | ô 1 | ô 2 ]
            \     |     /
             v    v    v
                 []
```

Kiểm chứng bằng `board[0] is board[1]` cho kết quả `True`. Vì dùng chung một list con nên khi thêm tài xế vào ngày 0 thì cả ngày 1 và ngày 2 đều bị thay đổi theo.

## 2. make_board sau khi sửa; kiểm chứng bằng is

Viết lại hàm tạo một list rỗng mới cho từng ngày:

```python
def make_board(days):
    board = []
    for _ in range(days):
        board.append([])
    return board
```

Kiểm chứng: với `board = make_board(3)`, biểu thức `board[0] is board[1]` trả về `False` (và `board[0] is not board[1]` là `True`), tức mỗi ngày là một list riêng.

## 3. Chạy tay remove_absent

Chạy tay `remove_absent(["An", "Bình", "Chi", "Dũng", "Em"], ["Bình", "Chi"])` trên mã hiện tại:

| Lượt | Chỉ số đang xét | Tên đang xét | List sau lượt |
|---|---|---|---|
| 1 | 0 | An | ["An", "Bình", "Chi", "Dũng", "Em"] |
| 2 | 1 | Bình | ["An", "Chi", "Dũng", "Em"] |
| 3 | 2 | Dũng | ["An", "Chi", "Dũng", "Em"] |
| 4 | 3 | Em | ["An", "Chi", "Dũng", "Em"] |

Vì sao Chi bị bỏ qua: ở lượt 2, khi xóa "Bình" ở chỉ số 1, các phần tử đứng sau bị dồn sang trái 1 ô nên "Chi" tụt từ chỉ số 2 xuống chỉ số 1. Sang lượt 3, vòng lặp vẫn tăng chỉ số lên 2 nên nhảy thẳng qua "Dũng" và bỏ sót "Chi" ở chỉ số 1.

## 4. Danh sách có tên trùng

Với `drivers = ["An", "An", "Bình", "An"]` và `absent = ["An"]`, mã hiện tại cho kết quả là `["Bình", "An"]` (vẫn sót một người tên An).

Cụ thể: lượt 1 (chỉ số 0) xóa "An" đầu tiên -> còn `["An", "Bình", "An"]`; lượt 2 (chỉ số 1) bỏ qua "An" thứ hai ở chỉ số 0, xét "Bình"; lượt 3 (chỉ số 2) gặp "An" cuối và gọi `remove("An")` xóa "An" đầu tiên -> còn `["Bình", "An"]`, sau đó vòng lặp kết thúc vì chỉ số 3 đã vượt độ dài mới là 2.

## 5. remove_absent sau khi sửa; kiểm chứng sửa tại chỗ; Big-O

Viết lại hàm lọc ra danh sách người còn trực rồi gán đè nội dung vào chính list ban đầu bằng `drivers[:] = kept`:

```python
def remove_absent(drivers, absent):
    absent_set = set(absent)
    kept = []
    for name in drivers:
        if name not in absent_set:
            kept.append(name)
    drivers[:] = kept
```

Kiểm chứng sửa tại chỗ: lưu `same = drivers` trước khi gọi `remove_absent(drivers, ["Bình", "Chi"])`, sau khi gọi kiểm tra `same is drivers` vẫn trả về `True` (vẫn là cùng một list trong bộ nhớ, chỉ cập nhật lại phần tử bên trong).

Big-O: gọi n là số phần tử của `drivers` và m là số phần tử của `absent`. Chuyển `absent` thành set tốn O(m), duyệt `drivers` để lọc tốn O(n) (kiểm tra `in` trên set tốn O(1) trung bình), gán `drivers[:] = kept` tốn O(n). Tổng thời gian là O(n + m), tránh được O(n^2) do gọi `remove()` trong vòng lặp.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| drivers = ["An", "Bình", "Chi", "Dũng", "Em"], absent = ["Bình", "Chi"] (2 người liền nhau) | ["An", "Dũng", "Em"] | ["An", "Dũng", "Em"] |
| drivers = ["An", "An", "Bình", "An"], absent = ["An"] (tên trùng nhiều lần) | ["Bình"] | ["Bình"] |
| drivers = ["An", "Bình"], absent = [] (không ai vắng) | ["An", "Bình"] | ["An", "Bình"] |
| drivers = ["An", "Bình", "Chi"], absent = ["An", "Bình", "Chi"] (cả danh sách vắng) | [] | [] |
