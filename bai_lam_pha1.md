# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên: Nguyễn Đức Tuyên**
- **Lớp: CNTT4**
- **Link repository: https://github.com/tuyenbeo312-code/HN-KS25-CNTT4-CTDL-GT-H01.git**
- **Hệ điều hành (Windows/macOS):Window**
- **Phiên bản Python (gõ `python --version`):3.14.5**

## 4.1. Phân tích độ phức tạp


| Hàm           | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                                                                                       |
| -------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| tim_khach_tiem | O(n)                                    | Dùng vong lặp`for` để duyệt qua danh sách, mã tiêm không có trong danh sách hoặc ở cuối danh sách       |
| loc_trung      | O(n)                                    | Dùng vòng lặp để kiểm tra mã trùng, không có mã bị trùng hoặc mã bị trùng nằm ở cuối danh sách      |
| goi_het        | O(n)                                    | Duyệt từ đầu đến n bệnh nhân để gọi ra từng bệnh nhân cho đến khi hết bệnh nhân trong danh sách chờ |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X]  enqueue
- [X]  dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X]  size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [X]  huy_tiem
- [X]  hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [X]  hoan_tac đẩy thao tác vào _lam_lai
- [X]  lam_lai
- [X]  dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
la_doi_xung("level")

```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range

```

### b) Nguyên nhân

Vì trong hàm la_doi_xung chỉ kiểm tra if len(ma) == 1, nếu người dùng nhập chuỗi < 1 thì sẽ gây lỗi.
