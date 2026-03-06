# 💡 Pointer trong Go – Nhỏ nhưng “có võ”

Nếu bạn mới học **Go**, pointer là một trong những khái niệm dễ gây **“khó hiểu nhẹ”** 😅  

Nhưng khi làm **backend**, hiểu pointer là bắt buộc để:

- tối ưu **memory**
- tránh **bug logic khó chịu**
- làm việc đúng với **struct, slice, method**

---

# 🧠 Pointer là gì?

**Pointer** là biến lưu **địa chỉ của một biến khác**.

```go
var x int = 10
var p *int = &x
```

👉 `&x` lấy **địa chỉ của x**  
👉 `p` giữ **địa chỉ đó**

---

# 🔎 Dereference là gì?

Để lấy **giá trị từ pointer**, dùng `*`

```go
fmt.Println(*p) // 10
```

👉 `*p` nghĩa là:  
**“lấy giá trị tại địa chỉ mà p đang trỏ tới”**

---

# ⚙️ Thay đổi giá trị qua pointer

```go
x := 1
p := &x // p có kiểu *int, trỏ đến x

fmt.Println(*p) // In ra giá trị của x: "1"

*p = 2 // Gán giá trị 2 cho x thông qua con trỏ p

fmt.Println(x) // In ra giá trị mới của x: "2"
```

👉 **Thay đổi qua pointer → thay đổi luôn biến gốc**

---

# ✅ Con trỏ và giá trị mặc định (zero value)

Tất cả các biến mới khai báo trong Go đều được gán **giá trị mặc định (zero value)**.

Con trỏ cũng không ngoại lệ.

Một con trỏ mới khai báo, hoặc con trỏ **không trỏ đến đâu**, sẽ có giá trị là **`nil`**.

### Ví dụ

```go
var p *int // Khai báo một con trỏ

fmt.Printf("%v\n", p) // In ra: <nil>, vì chưa trỏ đến đâu

var i int
p = &i // Gán p trỏ đến biến i

fmt.Printf("%v\n", p) // In ra địa chỉ của i (ví dụ: 0x7ff96b81c000a)
```

---

# ❗ Pass by value vs Pass by pointer

## ❌ Pass by value (mặc định của Go)

```go
func update(x int) {
    x = 100
}

x := 10
update(x)

fmt.Println(x) // vẫn là 10
```

👉 Go **copy giá trị** khi truyền vào function

---

## ✅ Pass by pointer

```go
func update(x *int) {
    *x = 100
}

x := 10
update(&x)

fmt.Println(x) // 100
```

👉 **Truyền địa chỉ → sửa trực tiếp biến gốc**

---

# 📦 Pointer với struct (rất quan trọng trong backend)

```go
type User struct {
    Name string
}

func update(u *User) {
    u.Name = "Go Dev"
}

user := User{Name: "John"}
update(&user)

fmt.Println(user.Name) // Go Dev
```

👉 Nếu **không dùng pointer** → struct sẽ bị **copy**  
➡ tốn memory + **không update được**

---

# 🚀 Khi nào nên dùng pointer?

## 1️⃣ Khi cần modify dữ liệu

👉 Update **struct, slice, object**

---

## 2️⃣ Khi struct lớn

```go
type Big struct {
    Data [1000]int
}
```

👉 Truyền **value** = copy toàn bộ  
👉 Truyền **pointer** = chỉ truyền địa chỉ (**nhanh hơn**)

---

## 3️⃣ Tránh copy không cần thiết

👉 Trong **high-performance code**

---

## 4️⃣ Làm việc với method

```go
func (u *User) SetName(name string) {
    u.Name = name
}
```

👉 **Pointer receiver** giúp **modify struct**

---

# ⚠️ Những lỗi beginner hay gặp

## 1️⃣ Nil pointer panic

```go
var p *int
*p = 10 // panic
```

👉 Pointer **chưa trỏ tới đâu**

---

## 2️⃣ Quên dùng pointer khi cần update

```go
func update(u User) {
    u.Name = "Go"
}
```

👉 **Không có tác dụng** 😅

---

## 3️⃣ Lạm dụng pointer

❌ Cái gì cũng dùng pointer  

👉 Code **khó đọc hơn** mà **không lợi gì**

---

# 🤯 Một hiểu lầm phổ biến

👉 **“Go có pass by reference”**

❌ **Sai**

👉 Go **luôn pass by value**

✔️ Nhưng **value có thể là pointer**

---

# 🔥 Bonus: `new` vs `&`

```go
p := new(int)
*p = 10
```

vs

```go
x := 10
p := &x
```

👉 Cả 2 **đều tạo pointer**

- `new` → tạo **biến mới**
- `&` → lấy **địa chỉ biến có sẵn**

---

# 🧠 Tóm lại

- **Con trỏ lưu trữ địa chỉ của một biến**
- Toán tử **`&`** → lấy địa chỉ của một biến
- Toán tử **`*`** → truy cập hoặc cập nhật giá trị tại địa chỉ pointer trỏ tới
- **Không có phép toán trên con trỏ**  
  👉 Không thể `++` hoặc `--` pointer như C/C++
- **Giá trị mặc định của con trỏ là `nil`**

Sử dụng pointer đúng cách trong Go giúp bạn:

- tối ưu **hiệu suất**
- tiết kiệm **tài nguyên**
- quản lý **memory tốt hơn**

---

> **“Hiểu pointer là bước đầu để viết Go code đúng và tối ưu.”**