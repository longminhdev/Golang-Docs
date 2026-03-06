# Mini Series hướng dẫn về Package trong Go [Part 2]

![Package in Go](https://scontent.fsgn2-10.fna.fbcdn.net/v/t39.30808-6/514397570_24082782058027931_5829644440617027793_n.jpg?_nc_cat=109&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=ZfYDW35CcQcQ7kNvwEVDCUu&_nc_oc=AdlmP5s2q-7Px0-1tWWMaK5KSDm0MCH0OVueMKPzXeL8fX7WCMt4jjOQG0lHNOFIeDg&_nc_zt=23&_nc_ht=scontent.fsgn2-10.fna&_nc_gid=gG0EOjX2uGpnVwN8JCnTig&_nc_ss=8&oh=00_Afyjxw3TMEyzWKmZKxk1pKPkRFSH4ZnQFypPwJyzK8gzSA&oe=69B06A1C)

---

# Ghi chú cho package (Documenting packages)

## Quy tắc

- Mỗi **package** nên có một ghi chú mô tả cho package đó.  
- Nếu một package bao gồm nhiều file, phần ghi chú này **chỉ nên xuất hiện ở một file duy nhất**.  
- Với các package lớn, có thể sử dụng một file riêng biệt **`doc.go`** để chứa phần ghi chú này.

---

## Ví dụ ghi chú package

```go
/*
Package regexp cung cấp một thư viện đơn giản cho
các biểu thức chính quy (regular expressions).

Cú pháp của các biểu thức chính quy được hỗ trợ là:

regexp:
concatenation { '|' concatenation }
*/

package regexp
```

- Mỗi **hàm được export** nên có **một dòng mô tả hành vi của nó**.

---

# Tạo một package

Có hai loại package:

## 1️⃣ Package thực thi (Executable package)

- Là **package chính**
- Chứa **hàm `main`**
- Là **điểm bắt đầu để thực thi chương trình**

---

## 2️⃣ Package tiện ích (Utility package)

- **Không tự thực thi**
- Cung cấp:
  - hàm tiện ích
  - tài nguyên
- Dùng để **hỗ trợ package thực thi**

---

## Lưu ý

Trong Go:

- Một **biến / hàm / struct sẽ được export** nếu **tên bắt đầu bằng chữ cái viết hoa**

```go
Name
UserService
CalculateTotal
```

- Nếu **không viết hoa**, chỉ dùng **nội bộ package**

```go
name
userService
calculateTotal
```

---

# Khởi tạo package

## Phạm vi của package (Package scope)

**Scope** là vùng trong code mà một biến được định nghĩa và có thể truy cập.

### Package scope

- Là vùng mà **biến được truy cập từ tất cả các file trong cùng package**
- Đây là **khối mã cao nhất trong file**

Ví dụ:

```go
package config

var AppName = "MyApp"
```

Tất cả file trong package `config` đều có thể dùng `AppName`.

---

## Lưu ý quan trọng

Bạn **không được khai báo lại biến toàn cục cùng tên trong cùng package**

❌ Sai

```go
var Port = 8080
var Port = 9090
```

---

# Khởi tạo biến

Trong Go, biến có thể được khởi tạo:

- Trong **package scope**
- Trong **block scope** (function, if, for...)

---

# Hàm `init`

`init()` là một hàm đặc biệt trong Go.

### Đặc điểm

- Được Go **tự động gọi khi package được khởi tạo**
- **Không nhận tham số**
- **Không trả về giá trị**

```go
func init() {
    fmt.Println("Package initialized")
}
```

---

## Lưu ý

- Có thể có **nhiều hàm `init()`**
- Có thể nằm trong **nhiều file**
- Thứ tự chạy trong **một file**:

➡️ **theo thứ tự xuất hiện**

---

# Alias package

Dấu **`_`** trong Go là một ký tự đặc biệt.

Nó hoạt động như **null container**.

Ví dụ:

```go
import _ "github.com/lib/pq"
```

Ý nghĩa:

- Import package
- **Chỉ chạy init()**
- **Không sử dụng trực tiếp code**

Thường dùng cho:

- database driver
- plugin system

---

# Một package chỉ khởi tạo một lần

Một package **chỉ được khởi tạo duy nhất một lần** trong suốt vòng đời của chương trình.

Ví dụ:

```go
import (
    "fmt"
    "mypackage"
)
```

Dù import ở nhiều file, `mypackage` **chỉ init một lần**.

---

# Thứ tự thực thi chương trình

Lệnh chạy chương trình:

```bash
go run *.go
```

### Quy trình

```
go run *.go
├── Package chính (main) được thực thi
├── Tất cả các package được import được khởi tạo
│   ├── Các package phụ cũng được khởi tạo (đệ quy)
│   ├── Khởi tạo global variables
│   └── Gọi các hàm init theo thứ tự file
│
└── Package main được khởi tạo
    ├── Khởi tạo global variables trong main
    └── Gọi các hàm init theo thứ tự file
```

---

# Cài đặt package của bên thứ ba

Cài đặt package bên thứ ba thực chất là:

➡️ **sao chép mã nguồn từ remote về máy local**

```
src/<package>
```

---

## Lưu ý

Trước đây:

- Go **không hỗ trợ version package**
- Không có **package manager**

Tuy nhiên hiện nay:

- Go đã có **Go Modules**

Ví dụ:

```bash
go get github.com/gin-gonic/gin
```

Hoặc

```bash
go mod tidy
```

---

# Tổng kết

Trong Go, khi làm việc với **package**, bạn cần hiểu:

- Cách **document package**
- **Executable package vs Utility package**
- **Export / unexport**
- **Package scope**
- **Hàm init()**
- **Alias import `_`**
- **Thứ tự khởi tạo package**
- **Cài đặt package bên thứ ba**

Đây là **những kiến thức nền tảng quan trọng** khi xây dựng project Go lớn như:

- Microservices
- Backend API
- CLI tools
- Library