# Phân tích và thiết kế: hàng chờ ưu tiên khách TikiNOW

## 1. Input / Output

| Hàm / phương thức | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add` |mã khách hàng , is_vip |trả về true nếu thêm thành công | trả flase nếu mã khách hàng đã tồn tại  |
| `serve` | |trả về mã khách dc phục vụ |trả về none |
| `waiting` | | trả về số khách vip số khách thường| hàng não rỗng số lượng tương ứng là 0 |
| `serve_all` | |trả về list mã khách hàng thoe thứ tự |nếu k có kahcs trảz [] |

## 2. Thông tin lưu thêm; bảng điều kiện chọn hàng

| VIP đang chờ | Thường đang chờ | Số VIP liên tiếp | Phục vụ |
|---|---|---|---|
|có | có| <3| | vip|
| có| có | >=3| thường|
| có| không| bất kì| vip |
| không| có| bất kì| thường| 
| không| không| bất kì| k phục vụ|

## 3. Chạy tay ví dụ và bẫy 3

| Lượt | Hàng VIP | Hàng thường | Số VIP liên tiếp | Phục vụ |
|---|---|---|---|---|
|ban đầu |V1, V2, V3, V4| rỗng| 0 |- |
|1 |V234 |rỗng |1 |v1 |
|2 |v34 |rỗng |2 |v2 |
|3 | v4|rỗng |3 |v3 |
|thêm t1 | v4| t1|3 |- |
|4 |v4  |rỗng |0  |t1 |
|5 |rỗng  |rỗng |  0 | v4|

## 4. Vì sao dùng deque
Sử dụng collections.deque thay vì list Python vì hàng đợi cần thực hiện hai thao tác chính:
append(code): thêm khách vào cuối hàng.
popleft(): lấy khách ở đầu hàng ra phục vụ.
Nếu dùng list.pop(0), sau mỗi lần lấy khách đầu hàng, các phần tử phía sau phải dịch chuyển vị trí.
Với deque.popleft(), việc lấy khách đầu hàng có độ phức tạp O(1), không cần dịch chuyển các phần tử còn lại.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| VIP: V1, V2, V3, V4, V5; thường: T1, T2| ['V1', 'V2', 'V3', 'T1', 'V4', 'V5', 'T2']| |
| Chỉ có VIP: V0, V1, V2, V3, V4| 

['V0', 'V1', 'V2', 'V3', 'V4']| |
| Chỉ có thường: T1, T2, T3| 

['T1', 'T2', 'T3']| |
|VIP: V1, V2, V3, V4; ban đầu thường rỗng; sau 3 lượt thêm T1 |

['V1', 'V2', 'V3', 'T1', 'V4'] | |
|Thêm V1 vào VIP, sau đó thêm lại V1 vào hàng thường | Lần đầu True, lần sau False; hai hàng không thay đổi ngoài lần thêm đầu| |

## 6. Độ phức tạp
add() độ phúc tạp O(n)
serve() O(1)
waiting() O(1)
serve_all() O(n)
