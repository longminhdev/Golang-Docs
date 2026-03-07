# Con trỏ (Pointer)

![Pointer in Go](https://scontent.fsgn2-3.fna.fbcdn.net/v/t39.30808-6/515400034_24082673261372144_2018544461795545514_n.jpg?_nc_cat=107&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=jqQgLBllt8wQ7kNvwG5lEZK&_nc_oc=AdnseRp9sKfONKmei_N_Hsmt5X4J4wGPj_gbnF3Wkl_xSNmBEiT9za3HBy2wUJa5qqA&_nc_zt=23&_nc_ht=scontent.fsgn2-3.fna&_nc_gid=DpJVAiluCvuR6yXZ8z3qmw&_nc_ss=8&oh=00_AfwFxBcMHG6yaRzgVMnZimI-AEOsMWirCyLVUWjvfAqwiw&oe=69B08B93)

---

Go hỗ trợ **con trỏ (pointer)** nhưng **không có phép toán trên con trỏ (pointer arithmetic)**. Vì vậy chúng hoạt động **giống như thamzeroptr chiếu (reference)** hơn là con trỏ trong ngôn ngữ **C**.

---

# Con Trỏ (Pointer) Là Gì?

Con trỏ là **một biến lưu trữ địa chỉ của một biến khác**.

Con trỏ về cơ bản là **vị trí nơi một giá trị được lưu trữ**.

- Không phải mọi **giá trị** đều có địa chỉ  
- Nhưng **mọi biến** thì đều có địa chỉ

---

# Tham Chiếu (Reference) Là Gì?

Tham chiếu là **một biến dùng để tham chiếu đến một giá trị khác**.

Trong **Go**, không có phép toán trên con trỏ, vì vậy bạn **không thể thay đổi địa chỉ mà con trỏ trỏ tới bằng phép toán** (trừ khi gán một địa chỉ mới).

Ví dụ đoạn mã **không hợp lệ trong Go**:

```go
var p *int
p++ // Không được phép trong Go
```

---

# Tại Sao Con Trỏ Lại Hữu Ích?

Con trỏ rất hữu ích, đặc biệt khi **gọi một hàm trong Go**.

Các biến trong Go được truyền theo **giá trị (pass-by-value)**, nghĩa là:

- Một **bản sao của biến** sẽ được truyền vào hàm.

Để:

- **tăng hiệu quả**
- **sửa đổi giá trị gốc trong hàm**

bạn có thể **sử dụng con trỏ**.

Điều này giúp hàm **làm việc trực tiếp với địa chỉ của biến**, thay vì bản sao của nó.

---

# Kiểu Con Trỏ (Type) Và Toán Tử Lấy Địa Chỉ (&)

### Toán tử `&`

Nếu một biến được khai báo như sau:

```go
var x int
```

Biểu thức:

```go
&x
```

sẽ trả về **địa chỉ của biến `x`**, có kiểu:

```
*int
```

---

### Toán tử `*` (Dereference)

Toán tử `*` dùng để **giải tham chiếu (dereference)** một con trỏ.

Nếu `p` là con trỏ trỏ đến `x`, thì:

```go
*p
```

sẽ trả về **giá trị của biến mà `p` trỏ đến**.

---

# Ví Dụ Minh Họa

```go
x := 1
p := &x // p có kiểu *int, trỏ đến x

fmt.Println(*p) // In ra giá trị của x: "1"

*p = 2 // Gán giá trị 2 cho x thông qua con trỏ p

fmt.Println(x) // In ra giá trị mới của x: "2"
```

---

# Con Trỏ Và Giá Trị Mặc Định (Zero Value)

Tất cả các biến mới khai báo trong Go đều được gán **giá trị mặc định (zero value)**.

Con trỏ cũng **không ngoại lệ**.

Một con trỏ mới khai báo **hoặc chưa trỏ đến đâu** sẽ có giá trị:

```
nil
```

---

## Ví dụ

```go
var p *int // Khai báo một con trỏ

fmt.Printf("%v\n", p)
// In ra: <nil>, vì chưa trỏ đến đâu

var i int
p = &i // Gán p trỏ đến biến i

fmt.Printf("%v\n", p)
// In ra địa chỉ của i (ví dụ: 0x7ff96b81c000a)
```

---

# Tóm Tắt

- Con trỏ **lưu trữ địa chỉ của một biến**
- Toán tử `&` dùng để **lấy địa chỉ của một biến**
- Toán tử `*` dùng để **truy cập hoặc cập nhật giá trị của biến mà con trỏ trỏ đến**
- **Không có pointer arithmetic** trong Go
- Giá trị mặc định của con trỏ là **nil**

---

Sử dụng **con trỏ đúng cách trong Go** giúp bạn:

- tối ưu hóa **hiệu suất**
- tiết kiệm **tài nguyên**
- giúp chương trình **dễ quản lý hơn**