# [Beginner] ⚠️ Những Error Message Go Thường Gặp Nhất & Cách Xử Lý

![Những Error Message Go Thường Gặp Nhất & Cách Xử Lý](https://scontent.fsgn2-9.fna.fbcdn.net/v/t39.30808-6/546103461_24651612611144870_6202991111497865416_n.jpg?_nc_cat=103&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=fGEzSaroiAAQ7kNvwHGuwFJ&_nc_oc=AdkSLcJreoAnm9QUo78kBEnTCADvdC-3HK3hfh5IdzcHF_FB75zm5fHt-BQFDClVPFI&_nc_zt=23&_nc_ht=scontent.fsgn2-9.fna&_nc_gid=ychJvtMOtVp_RAqNtXh8zA&_nc_ss=8&oh=00_AfxqmwCu0HZe4KC5SX6BE4H0eeWxfKTxqf0KROVAkZu3iw&oe=69B020C8)


---

Khi viết **Go backend**, bạn chắc chắn sẽ gặp những **error message "huyền thoại"** dưới đây.  

Hiểu chúng sẽ giúp bạn **debug nhanh hơn** và tránh mất thời gian *“ngồi đoán lỗi”*.

---

## 1️⃣ `cannot use x (type A) as type B`

> 👉 **Nguyên nhân:**  
Go là ngôn ngữ **strict type**. Bạn đang gán một biến **sai kiểu dữ liệu**  
(ví dụ: `int` vào `string`).

✅ **Cách xử lý**

- Chuyển đổi kiểu đúng:
  
```go
strconv.Itoa(i)
int64(x)
```

- Hoặc sửa lại **định nghĩa hàm / struct** để đúng kiểu.

---

## 2️⃣ `undefined: something`

> 👉 **Nguyên nhân:**  
Bạn gọi một **biến / hàm** nhưng Go **không tìm thấy**.

Có thể do:
- Chưa khai báo
- Chưa import package

✅ **Cách xử lý**

- Kiểm tra lại **tên biến / hàm**  
- Go **phân biệt chữ hoa – chữ thường**
- Đảm bảo package đã được **import**
- Nếu dùng từ package khác → phải **export (viết hoa)**

---

## 3️⃣ `package xyz is not in GOROOT`

> 👉 **Nguyên nhân:**  
Go **không tìm thấy module hoặc package** bạn muốn dùng.

✅ **Cách xử lý**

```bash
go mod tidy
```

- Tải dependency còn thiếu
- Đảm bảo project **có file `go.mod`**
- Đảm bảo bạn đang **ở đúng thư mục project**

---

## 4️⃣ `panic: runtime error: index out of range`

> 👉 **Nguyên nhân:**  
Bạn đang truy cập vào **index không tồn tại** trong `slice` hoặc `array`.

Ví dụ:

```go
arr := []int{1,2,3}
fmt.Println(arr[5]) // panic
```

✅ **Cách xử lý**

- Kiểm tra độ dài:

```go
len(slice)
```

- Hoặc dùng vòng lặp an toàn:

```go
for _, v := range slice {
    fmt.Println(v)
}
```

---

## 5️⃣ `assignment mismatch: X variables but Y values`

> 👉 **Nguyên nhân:**  
Số **biến nhận giá trị** không khớp với **số giá trị hàm trả về**.

Ví dụ:

```go
a := someFunc() // nhưng someFunc trả 2 giá trị
```

✅ **Cách xử lý**

- Kiểm tra hàm trả về **bao nhiêu giá trị**

```go
a, err := someFunc()
```

- Nếu không cần một giá trị:

```go
_, err := someFunc()
```

---

## 6️⃣ `too many open files`

> 👉 **Nguyên nhân:**  
Bạn mở **file / socket / connection** nhưng **không đóng lại**, gây **resource leak**.

✅ **Cách xử lý**

Luôn đóng resource:

```go
f, err := os.Open("file.txt")
if err != nil {
    return err
}
defer f.Close()
```

Ngoài ra:

- Dùng **connection pool** cho database

---

## 7️⃣ `context deadline exceeded`

> 👉 **Nguyên nhân:**  
Request hoặc tác vụ chạy **quá lâu**, vượt quá thời gian quy định trong `context`.

Ví dụ:

```go
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
defer cancel()
```

✅ **Cách xử lý**

- **Tăng timeout** nếu cần
- Hoặc **tối ưu code / query** để chạy nhanh hơn

---

## 8️⃣ `nil pointer dereference`

> 👉 **Nguyên nhân:**  
Bạn đang gọi **method / field trên con trỏ `nil`**

Ví dụ:

```go
var user *User
fmt.Println(user.Name) // panic
```

✅ **Cách xử lý**

Kiểm tra `nil` trước:

```go
if user != nil {
    fmt.Println(user.Name)
}
```

Với `sql.NullXxx`:

```go
if value.Valid {
    fmt.Println(value.String)
}
```

---

# 🧠 Kết Luận

Error message trong **Go** có thể hơi **“khó chịu” lúc đầu**, nhưng nếu bạn hiểu ý nghĩa:

- **70% lỗi** → do **type và package**
- **20% lỗi** → do **logic** (`index`, `nil`, `timeout`)
- **10% lỗi** → do **hạ tầng** (`file`, `connection`, `config`)

👉 Khi **biết cách đọc và xử lý**, bạn sẽ:

- Debug **nhanh hơn rất nhiều**
- Viết code Go **tự tin hơn**
- Và Go sẽ trở nên **“dễ thương” hơn hẳn** 😄