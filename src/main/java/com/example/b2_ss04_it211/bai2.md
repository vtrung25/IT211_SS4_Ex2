| Tiêu chí      | POST                         | PUT                                               |
| ------------- | ---------------------------- | ------------------------------------------------- |
| Mục đích      | Tạo mới tài nguyên           | Tạo mới hoặc cập nhật tài nguyên tại URI xác định |
| URI           | Server quyết định ID         | Client thường biết trước ID                       |
| Idempotent    | Không                        | Có                                                |
| Gọi nhiều lần | Có thể tạo nhiều dữ liệu mới | Kết quả vẫn như nhau                              |
| Khi nào dùng  | Tạo mới dữ liệu              | Update hoặc replace dữ liệu                       |

## Idempotent nghĩa là: 
Gửi cùng một request nhiều lần thì kết quả trên server vẫn giống nhau.
Nếu gửi 5 lần:
## Post:
Server có thể tạo 5 đơn hàng khác nhau.
Mỗi lần sẽ sinh orderId mới.

=> POST không idempotent.
## Đồng nghiệp B đúng.

Vì nghiệp vụ đang là:

Client gửi thông tin để tạo mới đơn hàng
Server tự sinh orderId
Client không biết trước ID