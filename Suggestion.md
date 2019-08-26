_experimental feature_

## Cài đặt

1. Chuột phải vào biểu tượng **chrome-unikey** trên trình duyệt `Chrome`, chọn `Options`
2. Chuyển qua Tab `Suggestion` -> `Enable suggestion`
3. Stick thêm các option thấy phù hợp với nhu cầu sử dụng cá nhân
4. Copy/paste hoặc gõ các từ muốn gợi ý vào
5. Click `Save`

## Sử dụng

- Cần gõ tối thiểu 2 ký tự để gợi ý bắt đầu kích hoạt
- Việc tìm từ phù hợp sẽ theo thứ tự sau:
   1. Ký tự đầu của mỗi từ

      Ex: `Công Nghệ Thông Tin` => `cntt`, `cnt`, `cn`
   2. Chuỗi từ bắt đầu bằng (đã loại bỏ ký tự đặt biệt)

      Ex: `Công Nghệ Thông Tin`, loại bỏ ký tự đặt biệt `congnghethongtin` => `cong`, `congnghe`, ...
   3. Chuỗi từ có chứa từ

      Ex: `Công Nghệ Thông Tin`, loại bỏ ký tự đặt biệt `congnghethongtin` => `nghe`, `thongtin`, ...
   4. Nếu keyword chỉ chứa ký tự hoa, thì kết quả mặc định sẽ in hoa

      Ex: `Công Nghệ Thông Tin` => `CN` => `CÔNG NGHỆ THÔNG TIN`
- Sau khi match được từ muốn sử dụng
   - Dùng **Ctrl+`** hoặc **Ctrl+~** để điều chỉnh suggestion cho phù hợp (hoa/thường/xóa dấu)
   - Dùng **Ctrl+&lt;NUM&gt;** hoặc **Up/Down/Ctrl+Enter** để chọn từ cần sử dụng

## TODO

- Cho phép thay đổi phím tắt
- Đồng bộ trên cloud với [chrome.storage](https://developer.chrome.com/apps/storage) (dung lượng khá hạn chế)
- Import file/http/...
- Chuyển đổi nhiều bộ gợi ý khác nhau
- Custom matching keyword
