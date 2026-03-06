# 📦 Package và cách Go quản lý module – Tư duy “đơn giản nhưng hiệu quả” của Go

![Package và module trong Go](https://scontent.fsgn2-6.fna.fbcdn.net/v/t39.30808-6/597734067_25507959138843542_4449437900039248068_n.jpg?_nc_cat=110&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=pD3Uq9hwSHYQ7kNvwH6C19L&_nc_oc=AdkKxfhTAtVJug-k0S9zaukP1xDB_5KvDHT-4FNbeZtt_B9cn7cWWblKYIxjtApUwgM&_nc_zt=23&_nc_ht=scontent.fsgn2-6.fna&_nc_gid=WxR-0hybepZzH8z_KLKydQ&_nc_ss=8&oh=00_AfzLlNmmVUpBp4ZbQ-hJNU_-VXeD6qYAT4lyRmfTmIGhkA&oe=69B079ED)

Khi mới học Go, rất nhiều bạn thắc mắc:

- Package khác gì module?  
- Vì sao Go không cần cấu trúc phức tạp như Maven hay npm?  
- Vì sao import trong Go nhìn “lạ” nhưng lại rất tiện?

Câu trả lời nằm ở **triết lý thiết kế tối giản của Go.**

---

# 1️⃣ Package là gì trong Go?

**Package** là đơn vị tổ chức code **nhỏ nhất trong Go.**

Một package:

- là một **thư mục**
- chứa nhiều file `.go`
- tất cả file dùng chung **package name**
- compile **cùng nhau**

Ví dụ:

```
math/
  add.go
  sub.go
```

Tất cả đều khai báo:

```go
package math
```

Go **không quan tâm file nằm trong package nào** — chỉ quan tâm **package name**.

---

# 2️⃣ Quy tắc export: đơn giản nhưng mạnh

Go **không có**:

- `public`
- `private`
- `protected`

Thay vào đó:

- **Tên viết hoa → export**
- **Tên viết thường → private trong package**

Ví dụ:

```go
Add() // public
sum() // private
```

Không cần keyword rườm rà → **đọc code là hiểu ngay.**

---

# 3️⃣ Module là gì?

**Module = một tập hợp nhiều package**, được **version hóa và quản lý dependency**.

Module được định nghĩa bằng file:

```
go.mod
```

Ví dụ:

```
module github.com/yourname/project
```

Module thường tương ứng với:

- một **repo Git**
- một **project hoàn chỉnh**

---

# 4️⃣ Package path hoạt động như thế nào?

Khi bạn import:

```go
import "github.com/gin-gonic/gin"
```

Go hiểu:

- `github.com/gin-gonic/gin` là **module path**
- `gin` là **package bên trong module đó**

Go sẽ:

- tải đúng **version từ go.mod**
- cache vào `$GOPATH/pkg/mod`
- đảm bảo **build tái lập (reproducible)**

---

# 5️⃣ go.mod & go.sum – trái tim của module system

### 🔹 go.mod

- Khai báo **module name**
- Liệt kê **dependency**
- Chỉ định **Go version**

### 🔹 go.sum

- Lưu **checksum**
- Đảm bảo dependency **không bị thay đổi**
- Tăng độ **an toàn khi build**

Không cần lock file phức tạp — Go xử lý **gần như tự động.**

---

# 6️⃣ Vì sao Go module “dễ chịu” hơn nhiều hệ khác?

So sánh nhanh:

- Không cần cài **tool ngoài**
- Không cần **central registry phức tạp**
- Không cần **vendor mặc định**
- Không **dependency hell**
- Không **“works on my machine”**

Go module ưu tiên:

👉 **Build giống nhau ở mọi nơi**

---

# 7️⃣ Tổ chức package như thế nào cho backend?

Nguyên tắc vàng trong Go:

> **Group theo domain, không group theo kỹ thuật.**

Nên:

- `user`
- `order`
- `auth`
- `payment`

Mỗi **domain là một package**

Không nên:

- `controllers`
- `services`
- `utils` *(rất dễ thành “bãi rác”)*

Package trong Go nên:

- nhỏ
- rõ trách nhiệm
- hạn chế export không cần thiết

---

# 8️⃣ Những lỗi thường gặp của người mới

❌ Package quá to, export quá nhiều  
❌ Import vòng *(circular dependency)*  
❌ Dùng `utils` cho mọi thứ  
❌ Lạm dụng `global variable`  
❌ Đặt package name **không có nghĩa**

---

# 🎯 Kết luận

Go không cố gắng **“linh hoạt vô hạn”**.

Go chọn **đơn giản, rõ ràng và dễ maintain.**

- **Package** = cách tổ chức code  
- **Module** = cách quản lý dependency  
- **go.mod** = hợp đồng build  

Hiểu đúng **package & module** → bạn đã nắm được **nền tảng rất quan trọng để viết Go backend “chuẩn chỉnh”.**