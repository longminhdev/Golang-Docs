# 🐛 5 lỗi phổ biến người mới viết Go backend hay mắc phải

![5 lỗi phổ biến Go backend](https://scontent.fsgn2-6.fna.fbcdn.net/v/t39.30808-6/527959634_24332857929687008_2861406218630246728_n.jpg?_nc_cat=110&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=2T3QCxH2kL0Q7kNvwE6Hot0&_nc_oc=AdmoxHxWXeSGRWtMKW4SLxeOKlnJYh4YqHgyYqHTN1teglusBPrf2Bel_TIFomGRsyQ&_nc_zt=23&_nc_ht=scontent.fsgn2-6.fna&_nc_gid=1VXtHM8oAmKI4LFonGaWCQ&_nc_ss=8&oh=00_AfydSbenSYWIyzTHB01ns8h9VfdTRfYILQ3cPNVTv7F-KQ&oe=69B045E0)

Go là một ngôn ngữ đơn giản nhưng cực kỳ “nghiêm túc”.  
Nó không cho bạn lười, cũng không “vỗ về” như mấy ngôn ngữ khác 😅  

Và khi mới bắt đầu làm backend với Go, nhiều bạn (trong đó có mình ngày xưa) rất dễ mắc **5 lỗi dưới đây**:

---

# 1️⃣ Không đóng `resp.Body` sau khi gọi HTTP

```go
resp, err := http.Get("https://api.example.com")
// ... đọc dữ liệu xong mà quên
```

➡️ **Sai lầm:** không `defer resp.Body.Close()` sẽ gây **rò rỉ tài nguyên**, connection không được giải phóng.

✅ **Cách đúng:**

```go
resp, err := http.Get("https://api.example.com")
if err != nil {
    // handle error
}
defer resp.Body.Close()
```

---

# 2️⃣ Không xử lý lỗi (error) đầy đủ

Go **không có `try/catch`**, nên lỗi cần được kiểm tra thủ công.

Rất nhiều bạn mới bỏ qua lỗi kiểu:

```go
data, _ := ioutil.ReadFile("config.json") // nguy hiểm!
```

➡️ Lỗi ở đây có thể khiến chương trình **crash mà bạn không biết** vì không log, không fallback.

✅ **Cách viết an toàn:**

```go
data, err := ioutil.ReadFile("config.json")
if err != nil {
    log.Fatalf("failed to read config: %v", err)
}
```

---

# 3️⃣ Quản lý Goroutine không cẩn thận

Go hỗ trợ **Goroutine cực dễ**:

```go
go someFunction()
```

❗ Nhưng bạn quên rằng: **không có gì kiểm soát nó cả** nếu không dùng:

- `sync.WaitGroup`
- `context.Context`
- hoặc `channel`

➡️ **Kết quả:** Goroutine chạy mãi không dừng, tốn RAM, khó debug 😭

---

# 4️⃣ Viết API handler quá "phình to"

Rất nhiều bạn viết **toàn bộ xử lý logic trong một handler**:

```go
func CreateUserHandler(w http.ResponseWriter, r *http.Request) {
    // parse body
    // validate
    // connect DB
    // insert
    // return response
}
```

➡️ Gây **rối code**, khó test, khó maintain.

✅ **Nên tách nhỏ:**

- Handler chỉ lo nhận request
- Gọi `usecase/service` để xử lý logic
- Gọi `repository` để thao tác DB

---

# 5️⃣ Thiếu cấu trúc dự án rõ ràng

Viết vài file `.go` đầu tiên thì còn ổn, nhưng sau vài tuần:

```
/main.go
/db.go
/api.go
/util.go
/auth.go
/user.go
```

➡️ Gây **hỗn loạn**, khó test, khó scale.

✅ **Gợi ý:** tổ chức theo **Clean Architecture** hoặc tách theo tầng:

```
/handler
/service
/repository
/model
```

---

# ✅ Kết luận

Go dễ bắt đầu, nhưng để viết **“chuẩn backend”** thì cũng cần có mindset rõ ràng về:

- Xử lý lỗi  
- Quản lý resource  
- Tổ chức code  
- Tách logic, testability  

💬 **Còn bạn thì sao?**

Bạn đã từng vướng lỗi nào trong số này chưa?  
Có lỗi nào khác bạn thấy hay gặp mà chưa thấy liệt kê?

👉 **Comment chia sẻ để mọi người cùng tránh nhé! ✨**