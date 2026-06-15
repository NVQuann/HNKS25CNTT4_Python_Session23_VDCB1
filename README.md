### 1. Tại sao việc lạm dụng from math import \* lại được coi là một "Anti-pattern" (thực hành xấu) trong Python? Hãy đề xuất cách import an toàn và tường minh hơn.

- **Nguyên nhân:** Việc lạm dụng cú pháp from module import \* gây ra hiện tượng **"Ô nhiễm không gian tên" (Namespace Pollution)**. Tất cả các hàm, lớp, biến từ thư mục đó sẽ được nạp trực tiếp vào không gian tên hiện hành. Điều này làm tăng nguy cơ **xung đột tên (Name collision)** khi có các hàm trùng tên với hàm built-in hoặc hàm do bạn tự định nghĩa, dẫn tới các lỗi khó phát hiện do hàm sau đè lên hàm trước. Ngoài ra, nó làm giảm tính dễ đọc của mã nguồn vì người đọc không biết một hàm cụ thể được import từ đâu
- **Đề xuất cách import an toàn và tường minh hơn:**
  - Có thể sử dụng import math và sau đó gọi các hàm thông qua module (ví dụ: math.sqrt()). Cách này rõ ràng nhất
  - Nếu chỉ cần một vài hàm, dùng phương pháp import đích danh (explicit import): from math import sqrt, sin, cos. Điều này giúp quản lý dễ dàng nhưng không làm xáo trộn không gian tên nhiều

### 2. Để biến một thư mục thông thường thành một Package trong Python, chúng ta cần tệp cấu hình đặc biệt nào? Vai trò của tệp đó là gì?

- **Tệp cấu hình đặc biệt:** Cần phải có tệp **init**.py nằm trực tiếp trong thư mục đó.
- **Vai trò của tệp **init**.py:**
  - Đánh dấu cho trình biên dịch của Python biết rằng thư mục chứa tệp này được coi là một bộ Package Python chuẩn thay vì chỉ là một thư mục bình thường trên máy tính
  - Cho phép quản lý việc import các module bên trong package (có thể định nghĩa **all** để giới hạn các thành phần có thể được import), và có cơ hội thực thi các mã khởi tạo khi module/package được nạp vào bộ nhớ

### 3. Sơ đồ cấu trúc cây thư mục (Folder Tree) dự án sau khi tối ưu

```
├── README.md
├── core/
│   ├── __init__.py
│   ├── geo_calculator.py
│   └── time_estimator.py
├── utils/
│   ├── __init__.py
│   └── file_helper.py
└── main.py
```
