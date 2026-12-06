# Phân tích lỗi: bộ đệm điểm GPS

## 1. `_size` và `_capacity` sau 6 lần append (mã hiện tại)

Mã cũ bắt đầu với `_size = 0`, `_capacity = 1`. Khi đầy, nó mở rộng thêm 2 ô.

| Lần append | `_size` sau append | `_capacity` sau append | Số tham chiếu chép ở lần append |
|---:|---:|---:|---:|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 3 | 1 |
| 3 | 3 | 3 | 0 |
| 4 | 4 | 5 | 3 |
| 5 | 5 | 5 | 0 |
| 6 | 6 | 7 | 5 |

**Vì sao `len` ra 7:** `__len__` trả về `_capacity`, tức số ô đã cấp phát, thay vì `_size`, tức số điểm GPS thực tế. Sau 6 lần append, dung lượng là 7 nhưng chỉ có 6 điểm.

## 2. Chỉ số `_normalize_index` cho qua; chỉ số trỏ vào ô dự phòng

Với 6 điểm: `_size = 6`, `_capacity = 7`.

Mã cũ kiểm tra `0 <= index < _capacity`, vì vậy các chỉ số nguyên từ **0 đến 6** được chấp nhận. Chỉ số **6** trỏ vào ô dự phòng `_data[6]`, hiện chứa `None`, chứ không phải một điểm GPS.

Với chỉ số âm, mã cộng `_size` trước khi kiểm tra:
- `-1` đến `-6` được chuẩn hóa thành `5` đến `0`, đều là phần tử thật.
- `-7` được chuẩn hóa thành `-1` và bị từ chối.

## 3. Tổng số lần chép khi mở rộng thêm 2 ô; Big-O

Dung lượng lần lượt là `1, 3, 5, 7, ...`. Khi mở rộng, số tham chiếu phải chép chính là dung lượng cũ.

Với `n` lần append, số lần chép là tổng các số lẻ dương nhỏ hơn `n`:

\[
C(n)=1+3+5+\cdots +(n-1)=\left(rac{n}{2}ight)^2
\]

Công thức trên áp dụng khi `n` chẵn; với 10.000:

\[
C(10000)=1+3+\cdots+9999=5000^2=25.000.000
\]

Tổng quát số lần chép tăng theo bậc **O(n²)**. Vì vậy chi phí append trung bình/khấu hao là **O(n)**; một lần append có thể phải chép nhiều phần tử khi mở rộng.

## 4. Các lần mở rộng khi gấp đôi; vì sao 16.383

Sau khi sửa, dung lượng được nhân đôi. Khi ghi 10 điểm, các lần mở rộng là:

| Lần mở rộng | Dung lượng cũ | Dung lượng mới | Số tham chiếu chép |
|---:|---:|---:|---:|
| 1 | 1 | 2 | 1 |
| 2 | 2 | 4 | 2 |
| 3 | 4 | 8 | 4 |
| 4 | 8 | 16 | 8 |
| **Tổng** | | | **15** |

Với 10.000 điểm, dung lượng tăng theo lũy thừa của 2: `1, 2, 4, 8, ..., 16384`. Các lần mở rộng chép lần lượt `1, 2, 4, ..., 8192` tham chiếu:

\[
C=1+2+4+\cdots+8192=2^{14}-1=16.383
\]

Do tổng số tham chiếu được chép nhỏ hơn `2n`, tổng chi phí của n lần append là O(n), nên append có chi phí **O(1) khấu hao**.

## 5. Bộ nhớ dự phòng lớn nhất; đánh đổi

Ngay sau một lần mở rộng, dung lượng mới gấp đôi dung lượng cũ. Khi vừa thêm phần tử làm đầy vùng cũ, số phần tử là `m + 1`, còn dung lượng mới là `2m`; số ô dự phòng là `m - 1`.

Do đó số ô dự phòng luôn nhỏ hơn số phần tử sau khi append; dung lượng nhỏ hơn khoảng 2 lần số phần tử. Tỷ lệ ô dự phòng có thể tiến gần 100% so với số phần tử ngay sau khi mở rộng.

**Đánh đổi:** cách gấp đôi có thể giữ lại gần một lượng bộ nhớ trống bằng lượng phần tử đang lưu, nhưng đổi lại giảm số lần cấp phát và sao chép, giúp `append` đạt O(1) khấu hao.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi |
|---|---|
| Mảng rỗng: `a = DynamicArray()` | `len(a) == 0`; đọc `a[0]` báo `IndexError("Chỉ số ngoài phạm vi phần tử")` |
| Đọc chỉ số `size`: thêm 3 phần tử rồi đọc `a[3]` | Báo `IndexError("Chỉ số ngoài phạm vi phần tử")` |
| Đọc chỉ số `-size`: thêm 3 phần tử rồi đọc `a[-3]` | Trả về phần tử đầu tiên |
| 8 lần append (đúng lúc đầy): thêm 8 phần tử | `len(a) == 8`, `_capacity == 8`, `copies == 7`; chưa cần mở rộng thêm lần nữa |
