# Hướng dẫn dùng và thêm lễ

## 1. Vai trò của từng tệp

| Tệp | Vai trò |
|---|---|
| `danh_muc_bai_hat_phung_vu.html` (và bản sao `index.html`) | **Chỉ là giao diện xử lý hiển thị.** Không chứa dữ liệu bài hát. Khi mở, trang gọi `fetch()` để đọc tệp JSON cạnh nó rồi dựng bộ lọc, thẻ lễ, thống kê. |
| `danh_muc_bai_hat_phung_vu.json` | **Nguồn dữ liệu duy nhất.** Sửa/thêm lễ tại đây. |
| `danh_muc_bai_hat_phung_vu.schema.json` | JSON Schema Draft 2020-12 mô tả định dạng chuẩn `2.0.0`; dùng để kiểm tra dữ liệu trước khi phát hành. |

Không cần sửa HTML, CSS hay JavaScript khi thêm một lễ đúng định dạng. Số liệu ở hero, bộ lọc, số bài hát, số lần cử hành, thứ tự trong mùa/nhóm đều được tính lại từ JSON mỗi lần tải.

## 2. Mở trang để tự động đọc JSON

Trình duyệt không cho trang `file://` tự đọc tệp JSON bên cạnh vì lý do bảo mật. Có hai cách:

1. **Cách khuyên dùng — máy chủ cục bộ:** tại thư mục này chạy

   ```powershell
   python -m http.server 8000
   ```

   rồi mở `http://localhost:8000/danh_muc_bai_hat_phung_vu.html`. Sau khi sửa JSON, chỉ cần nhấn **F5**. Trang dùng `cache: "no-store"` và thêm tham số chống cache nên sẽ đọc bản JSON mới.

2. **Mở trực tiếp bằng nhấp đôi:** trang hiện hướng dẫn và nút **Chọn tệp JSON…**. Chọn tệp JSON cần xem; chính bộ xử lý của HTML sẽ kiểm tra, dựng lại toàn bộ giao diện. Cách này phải chọn tệp lại mỗi lần mở trang.

Có thể đổi tên tệp dữ liệu bằng thuộc tính trên `<html>`:

```html
<html lang="vi" data-json-source="duong_dan/tep_du_lieu.json">
```

## 3. Cấu trúc JSON chuẩn 2.0.0

```text
{
  "$schema": "danh_muc_bai_hat_phung_vu.schema.json",
  "phien_ban_dinh_dang": "2.0.0",
  "thong_tin": { ... mô tả, quy ước ... },
  "cau_hinh_hien_thi": {
    "nam_phung_vu": { "A": {...}, "B": {...}, "C": {...} },
    "mua": { "MV": {...}, "GS": {...}, "MC": {...}, "PS": {...}, "TN": {...} },
    "nhom_ngoai_thuong": { "<mã nhóm>": { "ma_hien_thi", "mo_ta", "mau" } },
    "phan": { "<khóa phần>": { "ten", "viet_tat", "la_phan_chuan" } }
  },
  "nam_phung_vu": {
    "A": { "MV": { "ten_mua", "ma_mua", "cac_le": [ ... ] }, ... },
    "B": { ... }, "C": { ... }
  },
  "le_ngoai_thuong": {
    "<mã nhóm>": { "ten_nhom": "...", "cac_le": [ ... ] }
  },
  "muc_luc_tep": { ... chỉ mục truy vết nguồn, không dùng để hiển thị ... }
}
```

- Trong mỗi `cac_le`, **vị trí phần tử trong mảng là thứ tự hiển thị**. HTML tự đánh số `01, 02, …`; JSON chuẩn 2.0.0 **không có trường `thu_tu`**.
- Thứ tự năm mùa hiển thị theo thứ tự khóa của `cau_hinh_hien_thi.mua` (MV, GS, MC, PS, TN). Thứ tự nhóm ngoại thường theo thứ tự khóa của `le_ngoai_thuong`; cấu hình màu/mô tả của từng nhóm khai báo trong `cau_hinh_hien_thi.nhom_ngoai_thuong` với cùng mã nhóm.
- Màu, tên, mô tả mùa/nhóm, nhãn và chữ viết tắt phần lễ đều lấy từ `cau_hinh_hien_thi`; HTML không giữ bản sao dữ liệu này.

## 4. Thêm một lễ trong Năm phụng vụ

Thêm một phần tử vào cuối (hoặc đúng vị trí mong muốn trong) mảng `cac_le` của đúng năm và mùa, ví dụ `nam_phung_vu.A.MV.cac_le`:

```json
{
  "ma_le": "MV-THEM",
  "ten_le": "Lễ Thử Nghiệm Thêm Động",
  "so_thu_tu": 5,
  "loai_le": "Chúa nhật Mùa Vọng",
  "cac_lan": [
    {
      "id": "A.MV.MV-THEM.2026-12-06.01",
      "ngay": "2026-12-06",
      "loai_nguon": "file_le_rieng",
      "nguon": "tep_them_moi.xlsx",
      "vi_tri_nguon": "Sheet1!A1:H20",
      "ten_le_nguon": "LỄ THỬ NGHIỆM THÊM ĐỘNG",
      "cac_phan": {
        "nhap_le": ["BÀI HÁT THÊM ĐỘNG MỚI"],
        "dap_ca": ["ĐÁP CA THÊM ĐỘNG"],
        "dang_le": ["DÂNG LỄ THÊM ĐỘNG"],
        "hiep_le": ["HIỆP LỄ THÊM ĐỘNG"],
        "ket_le": ["KẾT LỄ THÊM ĐỘNG"]
      },
      "ghi_chu": ["Ghi chú tùy chọn cho lần cử hành này."]
    }
  ]
}
```

Quy tắc:

| Trường | Bắt buộc | Ý nghĩa |
|---|---|---|
| `ma_le` | Có | Mã không trùng trong cùng mùa/nhóm; chữ in hoa, số, `_`, `-`. |
| `ten_le` | Có | Tên hiển thị trên thẻ. |
| `so_thu_tu` | Có với lễ trong Năm | Số Chúa Nhật gốc, hoặc `null` nếu không mang số. |
| `loai_le` | Có với lễ trong Năm | Loại lễ, dùng cho tìm kiếm/phân loại. |
| `cac_lan` | Có | Mảng ít nhất một lần cử hành. |
| `id` | Có | Mã duy nhất **toàn danh mục** cho từng lần cử hành. |
| `ngay` | Có | `YYYY-MM-DD`, hoặc `null` với bản mẫu chưa ghi ngày. |
| `loai_nguon` | Có | `file_le_rieng` hoặc `lich_tong_hop`. |
| `nguon`, `vi_tri_nguon`, `ten_le_nguon` | Có | Tên tệp/ô nguồn và tiêu đề gốc. |
| `cac_phan` | Có | Đối tượng `khóa_phần: [danh sách bài hát]`; ít nhất một khóa. Mảng rỗng `[]` nghĩa là bản nguồn để trống phần đó. |
| `ghi_chu_phan` | Không | `{ "khoa_phan": ["ký hiệu", "ghi chú"] }`. |
| `ghi_chu` | Không | Mảng ghi chú chung của lần cử hành. |
| `canh_bao_nguon` | Không | Mảng cảnh báo nguồn, hiển thị trong khung màu vàng. |

Các khóa phần chuẩn thường dùng: `nhap_le`, `dap_ca`, `alleluia`, `cau_xuong`, `dang_le`, `hiep_le`, `ket_le`. Có thể dùng khóa bổ sung tùy ý (chữ thường, số, `_`) như `nghi_thuc_tien_biet`; nếu chưa khai báo trong `cau_hinh_hien_thi.phan`, HTML vẫn hiển thị với nhãn là chính khóa đó. Muốn có tên tiếng Việt, thêm vào `cau_hinh_hien_thi.phan`, ví dụ:

```json
"nghi_thuc_moi": { "ten": "Nghi thức mới", "viet_tat": "NM", "la_phan_chuan": false }
```

## 5. Thêm một lễ ngoại thường

Thêm phần tử vào `cac_le` của nhóm phù hợp, ví dụ `le_ngoai_thuong.hon_phoi.cac_le`. Mục ngoại thường không bắt buộc `so_thu_tu`/`loai_le`:

```json
{
  "ma_le": "HON_PHOI-THEM",
  "ten_le": "Lễ Cưới – Bản Thêm Mới",
  "cac_lan": [
    {
      "id": "NGOAI.HON_PHOI.HON_PHOI-THEM.2026-12-12.01",
      "ngay": "2026-12-12",
      "loai_nguon": "file_le_rieng",
      "nguon": "tep_cuoi_them_moi.xlsx",
      "vi_tri_nguon": "Sheet1!A1:H20",
      "ten_le_nguon": "LỄ CƯỚI THÊM MỚI",
      "cac_phan": {
        "nhap_le": ["NHẠC ĐÓN DÂU THÊM MỚI"],
        "hiep_le": ["HIỆP LỄ HÔN PHỐI THÊM MỚI", "* CẦU CHO CHA MẸ - TCCĐ/ 166"]
      }
    }
  ]
}
```

### Thêm nhóm ngoại thường hoàn toàn mới

Cần làm hai việc:

1. Thêm khóa nhóm vào `le_ngoai_thuong`, dạng `{ "ten_nhom": "Tên nhóm", "cac_le": [ ... ] }`.
2. Thêm cấu hình cùng khóa vào `cau_hinh_hien_thi.nhom_ngoai_thuong`:

```json
"nhom_moi": {
  "ma_hien_thi": "NM",
  "mo_ta": "Mô tả ngắn cho nhóm lễ mới.",
  "mau": { "chinh": "#4b8063", "dam": "#2e5e44", "nhat": "#e9f2eb", "vien": "#c0d9c9" }
}
```

HTML sẽ tự thêm nhóm vào bộ lọc nhỏ của **Lễ ngoại thường** và dùng đúng màu trong JSON.

## 6. Kiểm tra trước khi dùng

- Định dạng đầy đủ: [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12) trong `danh_muc_bai_hat_phung_vu.schema.json`.
- Nếu dùng Python: `pip install jsonschema`, sau đó kiểm tra `Draft202012Validator(schema).validate(data)`.
- Khi JSON sai cấu trúc, trang không hiện danh mục rỗng im lặng mà hiển thị màn hình **“JSON chưa đúng định dạng chuẩn”** kèm các lỗi cụ thể (thiếu trường, ID trùng, màu sai dạng…).
- `muc_luc_tep` chỉ để truy vết tệp nguồn; không bắt buộc cập nhật để một lễ mới hiện lên. Các số liệu thống kê không lưu sẵn trong JSON nên không thể bị lỗi thời.
