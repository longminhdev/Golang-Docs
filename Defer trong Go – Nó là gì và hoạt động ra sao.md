# 📄 `defer` trong Go – Nó là gì và hoạt động ra sao?
![`defer` trong Go – Nó là gì và hoạt động ra sao?](https://scontent.fsgn2-6.fna.fbcdn.net/v/t39.30808-6/583317458_25302880182684773_2829686237063313509_n.jpg?_nc_cat=111&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=i99B29_ipVoQ7kNvwFIRlKx&_nc_oc=AdnP5RzNfu6hZSaiEuXUPSf8eTX1Hrl667w8ApRQ-a2-gwDuAd3BfEO88vB_31wRQ7A&_nc_zt=23&_nc_ht=scontent.fsgn2-6.fna&_nc_gid=Ajpv98lyycbcJrjeEq-36Q&_nc_ss=8&oh=00_AfzLZiMIDd0RCVrmn9yk8UHk96AQjeK374okbIz2AYBFkQ&oe=69B05674)
---

`defer` là một trong những **“vũ khí bí mật”** giúp code Go **gọn gàng và sạch hơn**.

Nó cực kỳ quan trọng trong **backend**, đặc biệt khi làm việc với các **resource** như:

- File
- Database connection
- Transaction
- Lock
- Network connection

Cùng xem `defer` thực chất là gì và **cách nó hoạt động** 👇

---

# 1️⃣ `defer` là gì?

`defer` là một **keyword trong Go** cho phép **trì hoãn việc thực thi một function** cho đến khi **function bên ngoài kết thúc**.

Hiểu đơn giản:

> **“Chạy cái này cuối cùng trước khi rời khỏi hàm.”**

Giống như bạn tự nhắc mình:

> *“Xong việc nhớ khóa cửa!”*

---

# 2️⃣ Ví dụ điển hình trong backend

### Đóng file

```go
file := open(...)
defer file.Close()
```

### Giải phóng lock

```go
mutex.Lock()
defer mutex.Unlock()
```

### Rollback hoặc commit transaction

```go
tx := db.Begin()
defer tx.Rollback()
```

### Điểm mạnh của `defer`

Ngay cả khi:

- `return` sớm
- xảy ra `error`
- code dừng giữa chừng

👉 **cleanup vẫn luôn được thực thi**

---

# 3️⃣ `defer` chạy theo LIFO – Last In First Out

Nếu có **nhiều `defer` trong cùng một hàm**:

- `defer` được **push vào stack**
- Khi hàm kết thúc → chúng chạy **ngược thứ tự**

Ví dụ:

```go
defer A()
defer B()
defer C()
```

Thứ tự chạy:

```
C
B
A
```

Giống như:

> 📦 Đồ được **xếp chồng lên nhau** → nhấc ra từ **trên xuống**

---

# 4️⃣ Tham số trong `defer` được **evaluate ngay lập tức**

Một điểm **nhiều người mới hay nhầm**:

- `defer` chỉ **thực thi muộn**
- nhưng **tham số của hàm trong defer được tính ngay lúc gọi**

Ví dụ:

```go
x := 10
defer fmt.Println(x)

x = 20
```

Output:

```
10
```

Lý do:

👉 Giá trị `x` đã được **evaluate ngay lúc `defer` được gọi**

---

# 5️⃣ `defer` và Performance

`defer` rất tiện nhưng **không hoàn toàn miễn phí**.

Chi phí:

- Mỗi `defer` → **push một record vào stack**

Nếu dùng trong loop lớn → có thể **ảnh hưởng performance**.

Ví dụ:

```go
for i := 0; i < 1000000; i++ {
    defer something()
}
```

Trong thực tế:

- Với **hầu hết backend app** → chi phí **không đáng kể**

Từ **Go 1.14+**:

- `defer` đã **nhanh hơn ~30%**

Nhưng:

> Nó **vẫn không phải free cost**

---

# 6️⃣ Khi nào **NÊN dùng `defer`?**

### ✔️ Cleanup tài nguyên

- Đóng file
- Đóng network connection
- Trả lock
- End transaction
- Close HTTP response body

Ví dụ:

```go
resp, err := http.Get(url)
if err != nil {
    return err
}

defer resp.Body.Close()
```

---

### ✔️ Tránh quên cleanup khi có nhiều return

Ví dụ:

```go
if err1 != nil {
    return err1
}

if err2 != nil {
    return err2
}
```

Nếu cleanup đặt ở **cuối hàm** → dễ bị quên.

Nếu đặt **`defer` ở đầu hàm**:

👉 Cleanup **luôn luôn chạy**

---

# 7️⃣ Khi nào **KHÔNG nên dùng `defer`?**

### ❌ 1. Trong vòng lặp lớn

Ví dụ:

```go
for ... {
    defer conn.Close()
}
```

Nếu loop **1 triệu lần**:

- sẽ tạo **1 triệu defer**
- làm chương trình **chậm**

Cách tốt hơn:

```go
for ... {
    conn.Close()
}
```

---

### ❌ 2. Code cực kỳ nhạy về performance

Ví dụ:

- xử lý **real-time packet**
- **hot-path routing**
- **socket-level logic**

Những chỗ này nên **tránh overhead của defer**

---

# 8️⃣ `defer` + `panic` + `recover`

`defer` **vẫn chạy** ngay cả khi:

- hàm bị `panic`
- chưa `return`

Điều này rất hữu ích để:

- Log lỗi
- Cleanup resource
- Recover chương trình

Ví dụ:

```go
defer func() {
    if r := recover(); r != nil {
        fmt.Println("Recovered:", r)
    }
}()
```

---

# 🎯 Kết luận

`defer` là một trong những **tính năng nhỏ nhưng cực kỳ giá trị của Go**:

- Giúp code **gọn hơn**
- Tăng **tính an toàn**
- Tránh **quên cleanup**
- Thực thi theo **LIFO**
- Tham số được **evaluate ngay lúc gọi defer**

Nếu bạn viết **backend Go** mà **chưa dùng `defer`** thì…

> 👉 Bạn đang **tự làm khổ chính mình** 😆