# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

- Sau play_first() và next_song(), current ở node ZM002.
- prev_song() hiện tại dời current theo liên kết next, tới node ZM003.

## 2. Dòng lệnh cần sửa trong prev_song

- Sửa self.current = self.current.next (dòng 40) thành self.current = self.current.prev.

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

- Sau lệnh gán, current thành None (vì ZM003.next là None).
- Dòng return truy cập self.current.value trên None, nên báo AttributeError: 'NoneType' object has no attribute 'value'.

## 4. Vì sao phải kiểm tra biên trước khi dời current?

- Sau lỗi đó, trình phát không còn biết bài đang phát (mất dấu ZM003 do current đã bị ghi đè thành None).
- Phải kiểm tra trước để giữ nguyên current khi chạm biên; nếu kiểm tra sau thì current đã thành None, không quay lại node cũ được.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

- Đang ở bài cuối: self.current.next is None
- Đang ở bài đầu: self.current.prev is None

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

- current là None.
- next_song() báo AttributeError: 'NoneType' object has no attribute 'next' ở dòng self.current = self.current.next (dòng 35).

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

- Hiện tại: gán self.current = self.head (None) rồi truy cập self.current.value, gây AttributeError.
- Sửa: thêm if self.head is None: return "Danh sách phát đang trống." trước khi gán self.current.

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

- Mỗi lần bấm nút tốn **1 bước** (O(1)), dù có 3 hay 3.000 bài, vì nhảy thẳng qua next/prev.
- Nếu là danh sách liên kết đơn: nút "Bài trước" tốn tối đa **n - 1 bước** (O(n)), vì không có prev nên phải duyệt từ head tới node đứng trước current.

## Bảng trạng thái (nên điền)

| Thao tác | current trước | current sau | Thông báo trả về |
|---|---|---|---|
| play_first() | None | ZM001 | Đang phát: ZM001 |
| next_song() | ZM001 | ZM002 | Đang phát: ZM002 |
| prev_song() | ZM002 | ZM001 | Đang phát: ZM001 |
| prev_song() | ZM001 | ZM001 | Đã ở bài đầu, không thể lùi. |
| next_song() ở ZM003 | ZM003 | ZM003 | Đã ở bài cuối, không thể chuyển tiếp. |
