# 🧱 Kiểu dữ liệu cơ bản trong Go – Nền tảng phải nắm thật chắc

Khi bắt đầu học **Go (Golang)**, một trong những thứ đầu tiên bạn cần hiểu là **các kiểu dữ liệu cơ bản**.

Go là ngôn ngữ **strongly typed (kiểu dữ liệu chặt chẽ)**, nên việc hiểu rõ mỗi kiểu dùng để làm gì sẽ giúp bạn:

- ✨ Viết code **rõ ràng hơn**
- 🐞 Tránh **bug ngớ ngẩn**
- 📖 Đọc code **người khác dễ hơn**
- ⚡ Tối ưu **bộ nhớ & hiệu năng**

---

# 1️⃣ Nhóm số nguyên (Integer)

Go có khá nhiều kiểu **số nguyên**, tuỳ vào:

- độ lớn của số
- có dấu / không dấu

## Có dấu (signed)

```
int8, int16, int32, int64
int
```

## Không dấu (unsigned – luôn là số dương)

```
uint8, uint16, uint32, uint64
uint
```

### Ví dụ

```go
var a int = 10
var b int64 = 1000000000
var c uint8 = 255
```

📌 **Lưu ý**

- `int` và `uint` phụ thuộc **kiến trúc máy (32-bit hoặc 64-bit)**
- Thường dùng **int** cho:
  - index
  - loop
  - count
- Dùng **int64** khi làm việc với:
  - ID
  - timestamp
  - dữ liệu lớn

---

# 2️⃣ Số thực (Floating-point)

```
float32
float64
```

### Ví dụ

```go
var pi float64 = 3.14159
var x float32 = 1.5
```

📌 **Lưu ý**

- `float64` được dùng **nhiều hơn** vì **chính xác hơn**
- Dùng cho:
  - tính toán
  - tiền tệ *(cẩn thận sai số)*
  - đồ thị
  - khoa học

---

# 3️⃣ Số phức (Complex) – ít dùng nhưng có

```
complex64
complex128
```

### Ví dụ

```go
c := complex(1, 2) // 1 + 2i
```

👉 Thường dùng trong:

- toán học
- xử lý tín hiệu
- khoa học dữ liệu

---

# 4️⃣ Kiểu Boolean

```
bool
```

Chỉ có **2 giá trị**

```
true
false
```

### Ví dụ

```go
var ok bool = true
var isValid = false
```

Dùng trong:

- `if / else`
- điều kiện kiểm tra
- flag trạng thái

---

# 5️⃣ Kiểu String

```
string
```

### Ví dụ

```go
var name string = "Golang"
msg := "Hello, world"
```

📌 **Lưu ý quan trọng**

- `string` trong Go là **immutable** *(không thay đổi được)*
- Thực chất là **một slice của byte (read-only)**
- Muốn xử lý **Unicode đúng** → nên dùng **rune**

---

# 6️⃣ Byte và Rune – rất “Go”

```
byte = uint8
rune = int32
```

### Ví dụ

```go
var b byte = 'A'
var r rune = '你'
```

👉 Ý nghĩa

| Kiểu | Ý nghĩa |
|-----|------|
| `byte` | đại diện cho **1 byte** (ASCII, dữ liệu nhị phân) |
| `rune` | đại diện cho **1 ký tự Unicode** |

### Ví dụ

```go
s := "Xin chào"

fmt.Println(len(s))         // số byte
fmt.Println(len([]rune(s))) // số ký tự
```

---

# 7️⃣ Kiểu Zero-value trong Go

Một điểm **rất hay của Go**:

> Mọi biến đều có **giá trị mặc định (zero-value)**

| Kiểu | Zero Value |
|-----|-------------|
| int, float | `0` |
| bool | `false` |
| string | `""` |
| pointer | `nil` |
| map | `nil` |
| slice | `nil` |
| interface | `nil` |

👉 Nhờ cơ chế này:

- code **đơn giản hơn**
- giảm nhiều lỗi do **biến chưa khởi tạo**

### Ví dụ

```go
var x int
var s string
var ok bool

fmt.Println(x) // 0
fmt.Println(s) // ""
fmt.Println(ok) // false
```

👉 Đây là lý do **Go không cần constructor** cho các struct đơn giản.

---

# 8️⃣ Tổng kết nhanh

📌 **Các kiểu dữ liệu cơ bản trong Go**

- Số nguyên: `int`, `int64`, `uint`, ...
- Số thực: `float32`, `float64`
- Boolean: `bool`
- Chuỗi: `string`
- Ký tự / byte: `byte`, `rune`
- Số phức: `complex64`, `complex128`

---

# 🎯 Triết lý Go

Go được thiết kế với triết lý:

- **Rõ ràng**
- **Đơn giản**
- **Ít nhưng đủ dùng**
- Tránh **“ảo thuật” như nhiều ngôn ngữ khác**

> **Hiểu rõ kiểu dữ liệu là bước đầu để viết Go code sạch và hiệu quả.**