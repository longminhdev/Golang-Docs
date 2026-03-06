# 🧩 Struct & Embedding trong Go – Không có kế thừa, nhưng có “Composition” cực kỳ mạnh 💪

![ Struct & Embedding trong Go ](https://scontent.fsgn2-10.fna.fbcdn.net/v/t39.30808-6/558769394_24900784379561024_5437548685096636879_n.jpg?_nc_cat=109&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=XI6SRZvWF1kQ7kNvwHzimEd&_nc_oc=AdlRYZPnCVDSvNT4QIeA425wFtkdPvPVTiTYH9FC2APOx5DQHt0JvJ0AKVdxPNmRKM0&_nc_zt=23&_nc_ht=scontent.fsgn2-10.fna&_nc_gid=-BgHiWXlXw53KQ-vraC5uQ&_nc_ss=8&oh=00_AfxvPggDBtTdX6VBhw7F5u03ZohRruzdOHe9V--FEa0iKw&oe=69B04B7E)

Nếu bạn đến với Go từ Java, C#, hay Python, có thể bạn từng hỏi:

> “Ủa sao Go không có inheritance (kế thừa) vậy? Làm sao để tái sử dụng code đây?”

Câu trả lời là: **Go không cần kế thừa**, vì nó có **struct embedding** – một cách làm **gọn gàng, rõ ràng và ít rối hơn rất nhiều!**

---

# 🧱 1️⃣ Struct – nền tảng cơ bản của Go

Go không có **class**, thay vào đó là **struct** – kiểu dữ liệu gom nhóm các field lại với nhau.

Ví dụ:

```go
type User struct {
    Name  string
    Email string
}
```

Struct chỉ **lưu dữ liệu**, còn **hành vi (behavior)** được định nghĩa qua **method**.

---

# 🔗 2️⃣ Embedding – “ghép” struct thay vì kế thừa

Thay vì viết:

```
User extends Base
```

Go cho phép bạn **embed một struct khác trực tiếp bên trong**.

Ví dụ:

```go
type Base struct {
    ID string
}

type User struct {
    Base
    Name string
}
```

Lúc này **User tự động có field `ID`** và có thể truy cập trực tiếp:

```go
u.ID = "123"
```

không cần:

```go
u.Base.ID
```

---

# ⚙️ 3️⃣ Embedding cũng áp dụng cho method

Nếu `Base` có method, `User` cũng **“thừa hưởng” luôn**:

```go
func (b Base) PrintID() {
    fmt.Println(b.ID)
}
```

Khi đó:

```go
u.PrintID()
```

vẫn hoạt động bình thường – giống như **inheritance**, nhưng thực chất là:

```
composition + promotion
```

---

# 🧩 4️⃣ Composition – tư duy Go về tái sử dụng code

Go **tránh kế thừa nhiều tầng**, vì nó dễ gây:

- phụ thuộc chéo
- code khó maintain

Thay vào đó, Go chọn cách **“ghép” các phần nhỏ lại với nhau**.

Ví dụ:

```go
type Logger struct {}
type Metrics struct {}

type Server struct {
    Logger
    Metrics
}
```

`Server` có thể dùng cả **Logger** và **Metrics** mà **không cần extends gì cả**.

Nếu muốn thay đổi logic **log/metrics**, bạn chỉ cần thay thế từng struct → **linh hoạt hơn inheritance rất nhiều**.

---

# 🚫 5️⃣ Không có “super” – và bạn không cần nó

Embedding **không tạo quan hệ cha – con**, nên bạn **không cần gọi**:

```
super.method()
```

Mọi thứ được gọi **rõ ràng và tường minh**, đúng triết lý của Go:

> **“Explicit is better than implicit.”**

---

# ✅ Kết luận

Go **không có kế thừa**, nhưng vẫn có khả năng **tái sử dụng code cực tốt** nhờ:

- **composition**
- **struct embedding**

Lợi ích:

- Giảm phụ thuộc  
- Code **dễ test hơn**  
- **Dễ thay đổi và mở rộng**

💡 Bạn **không cần OOP đa tầng** để có code sạch – chỉ cần **Go-style composition**, đơn giản mà cực kỳ hiệu quả!