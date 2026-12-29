# vn-defense-atlas

[English](README.md) | Tiếng Việt

Mô hình 3D các sản phẩm công nghiệp quốc phòng Việt Nam, dùng cho in 3D và kỹ xảo hình ảnh.

## Mô hình

| Sản phẩm | Mô tả |
|---|---|
| [HVSN](HVSN/) | Tàu hộ vệ săn ngầm đa năng |
| [VSSL-01](VSSL-01/) | Xe phóng tên lửa Cổ Loa, ở trạng thái triển khai và thu gọn |
| [VSS-01](VSS-01/) | Tên lửa Tia Chớp, do VSSL-01 mang phóng |
| [XTC-02](XTC-02/) | Xe thiết giáp chở quân bánh lốp 4x4 bơi được |
| [XTC-03](XTC-03/) | Xe thiết giáp chở quân bánh lốp 8x8 bơi được |

## Sử dụng mô hình

Mỗi thư mục sản phẩm có ảnh `preview.png` và hai bộ tệp:

| Thư mục | Định dạng | Kích thước | Dùng cho |
|---|---|---|---|
| `print/` | STL, 3MF | Đã thu nhỏ, đơn vị milimét | In 3D |
| `vfx/` | GLB, USDZ | Tỷ lệ thật, đơn vị mét, có vật liệu | Dựng hình, trò chơi, AR |

`HVSN` có tỷ lệ in 1:350. `VSSL-01`, `VSS-01`, `XTC-02` và `XTC-03` có tỷ lệ in 1:35 nên có thể trưng bày cùng nhau.

**Các tệp in chưa sẵn sàng để in ngay.** Chúng có những mảnh rời và chi tiết quá mỏng ở tỷ lệ in.
Hãy đọc mục "Print notes" trong `SPEC.md` của sản phẩm trước khi cắt lớp.

## Độ chính xác

Các mô hình chỉ thể hiện hình dáng bên ngoài. Đây là mô hình gần đúng, dựng từ nguồn công khai, không phải
dữ liệu kỹ thuật. Mỗi tệp `SPEC.md` (tiếng Anh) ghi rõ giá trị nào đã được công bố, đo từ ảnh hay ước lượng,
kèm theo nguồn và các điểm mâu thuẫn giữa các nguồn.

## Đóng góp

Chúng tôi hoan nghênh các chỉnh sửa và sản phẩm quốc phòng Việt Nam mới.

### Quy tắc

- Chỉ dùng nguồn công khai và liệt kê nguồn trong `SPEC.md`.
- Không commit ảnh của bên thứ ba hoặc ảnh chồng lớp tạo từ chúng.
- Chỉ sửa mô hình `.sculta`, không sửa các tệp được tạo tự động.

### Cấu trúc thư mục

Mỗi sản phẩm có một thư mục ở cấp cao nhất, đặt tên theo ký hiệu của sản phẩm.

```
<KÝ HIỆU>/
  <model>.sculta   mã nguồn mô hình, đơn vị mét; một hoặc nhiều tệp
  SPEC.md          viết tay: giá trị công bố / đo / ước lượng, kèm nguồn
  export.conf      tùy chọn, viết tay: thiết lập xuất tệp
  preview.png      tạo tự động: ảnh 4 góc nhìn của mô hình chính
  print/           tạo tự động: STL + 3MF cho mỗi mô hình
  vfx/             tạo tự động: GLB + USDZ cho mỗi mô hình
```

`export.conf` gồm các dòng `KEY=VALUE`:

| Khóa | Ý nghĩa | Mặc định |
|---|---|---|
| `SCALE` | Tỷ lệ in, ví dụ `35` nghĩa là 1:35 | `350` |
| `PRIMARY` | Mô hình hiển thị trong `preview.png`, không kèm `.sculta` | Mô hình duy nhất; bắt buộc nếu có nhiều mô hình |

### Các bước

1. Tạo nhánh mới hoặc fork repo.
2. Thêm hoặc sửa mô hình `.sculta` và tệp `SPEC.md` tương ứng.
3. Tạo lại các tệp đầu ra. Bước này cần `bash`, `python3` và công cụ dòng lệnh `sculta` (0.5.1):

   ```sh
   scripts/export.sh HVSN
   ```

4. Nếu là sản phẩm mới, thêm một dòng vào bảng Mô hình trong `README.md` và `README.vi.md`.
5. Commit mã nguồn cùng các tệp đầu ra, theo chuẩn [conventional commits](https://www.conventionalcommits.org/),
   ví dụ `feat(hvsn): add HVSN frigate asset`.
6. Mở pull request.

Khi đóng góp, bạn đồng ý cấp phép cho phần đóng góp của mình theo các điều khoản dưới đây.

## Giấy phép

- **Mô hình, hình ảnh và tài liệu:** [CC BY 4.0](LICENSE). Bạn được sử dụng, chỉnh sửa và bán, với điều kiện
  ghi công `dzungtr`, dẫn liên kết đến repo này và giấy phép, đồng thời nêu rõ có thay đổi hay không.
- **Mã nguồn trong `scripts/`:** [MIT](scripts/LICENSE).
