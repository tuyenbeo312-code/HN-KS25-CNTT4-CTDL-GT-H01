# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:Nguyễn Đức Tuyên**
- **Lớp: CNTT4**
- **Link repository:https://github.com/tuyenbeo312-code/HN-KS25-CNTT4-CTDL-GT-H01.git**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini): Claude**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:https://claude.ai/share/ac2017be-5d52-445b-ab6b-82d1d3dbfa95**

## 4.6. Khách tiêm rời hàng chờ

> Chấm trực tiếp trên file vaxpoint/hang_doi.py (phương thức roi_hang).

- [X]  roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file vaxpoint/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
D:\starter-kit\vaxpoint>python -m pytest -q test_roi_hang.py
..                                                                                                                                                      [100%]
2 passed in 0.04s

```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
D:\starter-kit\vaxpoint> py kiem_chung.py
TH1. Hàng rỗng, gọi roi_hang("VX-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có VX-111, khách tiêm đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng VX-111, VX-222, VX-333; khách tiêm cuối rời hàng, sau đó thêm VX-444
   roi_hang trả True; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm VX-444: to_list() = ['VX-111', 'VX-222', 'VX-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng VX-111, VX-222; gọi roi_hang("VX-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False

```


| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng | Không có |
| TH2. Hàng chỉ có 1 khách tiêm, khách tiêm đó rời hàng | Đúng | Không có |
| TH3. Khách tiêm cuối rời hàng, sau đó thêm 1 khách tiêm mới | Đúng | Không có |
| TH4. Mã tiêm chủng không có trong hàng | Đúng | Không có |

### b) Độ phức tạp của roi_hang


| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n) | Khi value nằm ở cuối hoặc không có trong hàng, phải duyệt qua cả n node. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1) | Chỉ cần cập nhật một số cố định tham chiếu và biến _size, không phụ thuộc n. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không, cả roi_hang vẫn là O(n) vì vẫn phải duyệt tuần tự để tìm node theo value. Liên kết đôi chỉ giúp biết ngay node đứng trước, không giúp tìm node nhanh hơn.