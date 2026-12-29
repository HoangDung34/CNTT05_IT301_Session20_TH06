# Phân tích và thiết kế: tra bưu gửi VNPost

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem kho | Chọn `1` (`str`) | `<vị trí>. <số hiệu>` từ 0 | - |
| 2. Nhận bưu gửi | Số hiệu (`str`) | `Đã nhận <số hiệu> ở vị trí <i>` | Sai định dạng: `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`<br>Trùng: `Lỗi: Số hiệu đã có: <số hiệu>` |
| 3. Phát xong | Số hiệu (`str`) | `Đã phát <số hiệu>` | Sai định dạng: `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`<br>Không có: `Lỗi: Không có số hiệu: <số hiệu>` |
| 4. Kiểm tra hàng loạt | Chuỗi nhiều số hiệu (`str`) | `Có <k>/<n> số hiệu trong kho`<br>(nếu thiếu: `Không có: <các số hiệu>`) | Rỗng/chỉ dấu phẩy: `Lỗi: Chưa nhập số hiệu nào`<br>1 mã sai: `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN` |
| 5. Đo so sánh | Chọn `5` (`str`) | Bảng `n \| list nhị phân (ms) \| set (ms) \| list (KB) \| set (KB)` | - |
| 6. Thoát | Chọn `6` (`str`) | `Kho còn <n> bưu gửi. Tạm biệt!` | Nhập khác 1–6: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo `tracker = Tracker(make_codes())`.
2. Lặp vô hạn: in menu, đọc `choice`.
3. Rẽ nhánh theo `choice`:
   - `1`: duyệt `enumerate(tracker.codes)` và in.
   - `2`/`3`/`4`: gọi `add` / `deliver` / `batch` trong `try...except ValueError` để in kết quả hoặc `Lỗi: <thông báo>`.
   - `5`: gọi `benchmark()` và in bảng.
   - `6`: in số bưu gửi còn lại rồi `break`.
   - Khác: in thông báo lựa chọn không hợp lệ.

## 3. has_list và deliver: giải thuật, chạy tay

- `has_list(code)`:
  1. `idx = bisect_left(self.codes, code)`
  2. Trả về `idx < len(self.codes) and self.codes[idx] == code`.
- `deliver(text)`:
  1. Chuẩn hóa & kiểm tra bằng `code = check_code(text)`.
  2. `idx = bisect_left(self.codes, code)`.
  3. Nếu `idx >= len(self.codes)` hoặc `self.codes[idx] != code` → báo `ValueError(f"Không có số hiệu: {code}")`.
  4. Xóa cả 2 nơi: `self.codes.pop(idx)` và `self.code_set.remove(code)`, trả về `code`.

Chạy tay (với kho mẫu `len = 8`, từ `EE100200301VN` đến `EE100200520VN`):
- Số hiệu có (`EE100200315VN`): `idx = 1`.
  - `has_list`: `1 < 8` và `codes[1] == "EE100200315VN"` => `True`.
  - `deliver`: xóa `codes[1]` và xóa khỏi `code_set`, trả về `"EE100200315VN"`.
- Số hiệu lớn hơn mọi số hiệu (`EE999999999VN`): `idx = 8`.
  - `has_list`: `8 < 8` là `False` => trả về `False` (không lỗi chỉ số).
  - `deliver`: `8 >= 8` là `True` => ném `ValueError("Không có số hiệu: EE999999999VN")`, 2 cấu trúc giữ nguyên.

## 4. Số đo và Big-O

Phiên bản Python, máy đo: 3.14, window 11

| n | list nhị phân (ms) | set (ms) | list (KB) | set (KB) |
|---:|---:|---:|---:|---:|
| 100000 | 13.3 | 3.3 | 782 | 4096 |
| 200000 | 18.8 | 3.9 | 1585 | 8192 |
| 400000 | 28.8 | 5.5 | 3215 | 16384 |

Độ phức tạp Big-O:
- Tra cứu: list nhị phân O(log n) | set O(1) trung bình.
- Nhận (`add`): list xếp sẵn O(n) (do `insert` dịch phần tử) | set O(1) trung bình.
- Phát xong (`deliver`): list xếp sẵn O(n) (do `pop` dịch phần tử) | set O(1) trung bình.

## 5. Chọn list hay set

- Chọn list xếp sẵn khi: cần tiết kiệm bộ nhớ (tốn ít hơn `set` khoảng 5 lần), thường xuyên in danh sách theo thứ tự tăng dần, hoặc cần tìm số hiệu kế tiếp / theo khoảng (`bisect`).
- Đề xuất cho bưu cục: ưu tiên dùng `set` cho thao tác quét nhận/phát/tra cứu nhanh ở kho lớn vì tốc độ O(1). Nếu bưu cục cần in báo cáo theo thứ tự hoặc máy trạm rất hạn chế RAM thì mới dùng `list` xếp sẵn.
