# 🧠 Context trong Go – Hủy request và timeout “chuẩn chỉnh” như dân backend pro

![Go Context](https://scontent.fsgn2-4.fna.fbcdn.net/v/t39.30808-6/557928528_24870821239224005_5616837746476240178_n.jpg?_nc_cat=101&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=9wGxA7aSME8Q7kNvwGSCUD4&_nc_oc=Admb6N4uxO70Y_S7Sg5258Q-JBEf1B1PGvvqmDA5q1kjqkbDHxQO9mPNdk4OKN8NGW0&_nc_zt=23&_nc_ht=scontent.fsgn2-4.fna&_nc_gid=bxHomMzdQZo07B_uyR41LA&_nc_ss=8&oh=00_AfylwZTo059yixwsxDKC1izh7JYsy24RGAnMd5O60Clixw&oe=69B03188 "Go Context")

Khi làm backend với Go, bạn sẽ thấy **hầu hết các hàm từ framework đến SDK** đều có tham số đầu tiên là `context.Context`.

Vậy nó dùng để làm gì và **tại sao lại quan trọng đến vậy?**

---

# ⚙️ Context là gì?

`context.Context` là một **cơ chế quản lý vòng đời của request trong Go**.

Nó giúp:

- Truyền **dữ liệu**
- Truyền **deadline**
- Thiết lập **timeout**
- Gửi **tín hiệu hủy (cancel)**

Ngoài ra nó còn giúp:

- **Dừng các goroutine liên quan khi request không còn hợp lệ**  
  (ví dụ: client ngắt kết nối)

Hiểu đơn giản:

> **Context là “tín hiệu điều phối” để cả hệ thống biết khi nào nên dừng.**

---

# ⏱️ Timeout – Giới hạn thời gian xử lý

Giả sử bạn gọi tới **một API bên ngoài**, nhưng nó **chậm bất thường**.

Bạn không thể để server **chờ mãi**, đúng không?

Lúc này bạn có thể dùng **context có timeout**.

Ví dụ:

```go
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
defer cancel()
```

Ý nghĩa:

```
context.WithTimeout(ctx, 2*time.Second)
```

➡ Nếu tác vụ chạy **quá 2 giây → tự động hủy**

Cơ chế này cực kỳ hữu ích trong:

- HTTP request tới service khác
- Database query
- Long-running jobs

Giúp hệ thống của bạn:

- ổn định hơn
- tránh **treo request**

---

# 🛑 Cancel – Hủy request thủ công

Bạn cũng có thể **hủy request hoặc goroutine theo ý mình**.

Ví dụ khi:

- người dùng **đóng trình duyệt**
- request **bị cắt giữa chừng**

`context` sẽ gửi **tín hiệu cancel** để các hàm con **dừng lại**.

Điều này giúp:

- Giải phóng tài nguyên sớm
- Không chạy những việc **vô ích** sau khi request đã không còn hợp lệ

Ví dụ:

```go
ctx, cancel := context.WithCancel(context.Background())

go func() {
    time.Sleep(2 * time.Second)
    cancel()
}()
```

---

# 🧩 Chuỗi Context – truyền xuống toàn bộ flow

Một điểm rất hay của `context` là:

👉 Nó được **truyền xuyên suốt toàn bộ stack**

```
Controller
   ↓
Service
   ↓
Repository
   ↓
External API
```

Bạn chỉ cần **truyền `ctx` đi cùng**.

Nếu request:

- **timeout**
- **cancel**

ở bất kỳ đâu trong chuỗi → **toàn bộ flow dừng lại**.

---

# ✅ Best Practices

✔ **Luôn truyền `ctx` vào mọi hàm có thể bị hủy**

```go
func GetUser(ctx context.Context, id int) (*User, error)
```

✔ **Không lưu context vào global variable**

✔ **Sử dụng context gốc**

```go
context.Background()
context.TODO()
```

✔ **Đặt timeout hợp lý**

- Không quá ngắn
- Không quá dài

---

# 🚀 Kết luận

`context.Context` không chỉ là một phần **“syntax bắt buộc”**.

Nó chính là **trái tim của việc quản lý vòng đời request trong Go**.

Nó giúp bạn:

- ⛔ Dừng đúng lúc  
- ♻️ Giải phóng tài nguyên kịp thời  
- ⚡ Giữ cho hệ thống backend luôn **ổn định và khỏe mạnh**

💪 Một khi đã quen với `context`, bạn sẽ thấy **Go backend cực kỳ “clean” và kiểm soát tốt concurrency**.# 🧠 Context trong Go – Hủy request và timeout “chuẩn chỉnh” như dân backend pro

![Go Context](https://scontent.fsgn2-4.fna.fbcdn.net/v/t39.30808-6/557928528_24870821239224005_5616837746476240178_n.jpg "Go Context")

Khi làm backend với Go, bạn sẽ thấy **hầu hết các hàm từ framework đến SDK** đều có tham số đầu tiên là `context.Context`.

Vậy nó dùng để làm gì và **tại sao lại quan trọng đến vậy?**

---

# ⚙️ Context là gì?

`context.Context` là một **cơ chế quản lý vòng đời của request trong Go**.

Nó giúp:

- Truyền **dữ liệu**
- Truyền **deadline**
- Thiết lập **timeout**
- Gửi **tín hiệu hủy (cancel)**

Ngoài ra nó còn giúp:

- **Dừng các goroutine liên quan khi request không còn hợp lệ**  
  (ví dụ: client ngắt kết nối)

Hiểu đơn giản:

> **Context là “tín hiệu điều phối” để cả hệ thống biết khi nào nên dừng.**

---

# ⏱️ Timeout – Giới hạn thời gian xử lý

Giả sử bạn gọi tới **một API bên ngoài**, nhưng nó **chậm bất thường**.

Bạn không thể để server **chờ mãi**, đúng không?

Lúc này bạn có thể dùng **context có timeout**.

Ví dụ:

```go
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
defer cancel()
```

Ý nghĩa:

```
context.WithTimeout(ctx, 2*time.Second)
```

➡ Nếu tác vụ chạy **quá 2 giây → tự động hủy**

Cơ chế này cực kỳ hữu ích trong:

- HTTP request tới service khác
- Database query
- Long-running jobs

Giúp hệ thống của bạn:

- ổn định hơn
- tránh **treo request**

---

# 🛑 Cancel – Hủy request thủ công

Bạn cũng có thể **hủy request hoặc goroutine theo ý mình**.

Ví dụ khi:

- người dùng **đóng trình duyệt**
- request **bị cắt giữa chừng**

`context` sẽ gửi **tín hiệu cancel** để các hàm con **dừng lại**.

Điều này giúp:

- Giải phóng tài nguyên sớm
- Không chạy những việc **vô ích** sau khi request đã không còn hợp lệ

Ví dụ:

```go
ctx, cancel := context.WithCancel(context.Background())

go func() {
    time.Sleep(2 * time.Second)
    cancel()
}()
```

---

# 🧩 Chuỗi Context – truyền xuống toàn bộ flow

Một điểm rất hay của `context` là:

👉 Nó được **truyền xuyên suốt toàn bộ stack**

```
Controller
   ↓
Service
   ↓
Repository
   ↓
External API
```

Bạn chỉ cần **truyền `ctx` đi cùng**.

Nếu request:

- **timeout**
- **cancel**

ở bất kỳ đâu trong chuỗi → **toàn bộ flow dừng lại**.

---

# ✅ Best Practices

✔ **Luôn truyền `ctx` vào mọi hàm có thể bị hủy**

```go
func GetUser(ctx context.Context, id int) (*User, error)
```

✔ **Không lưu context vào global variable**

✔ **Sử dụng context gốc**

```go
context.Background()
context.TODO()
```

✔ **Đặt timeout hợp lý**

- Không quá ngắn
- Không quá dài

---

# 🚀 Kết luận

`context.Context` không chỉ là một phần **“syntax bắt buộc”**.

Nó chính là **trái tim của việc quản lý vòng đời request trong Go**.

Nó giúp bạn:

- ⛔ Dừng đúng lúc  
- ♻️ Giải phóng tài nguyên kịp thời  
- ⚡ Giữ cho hệ thống backend luôn **ổn định và khỏe mạnh**

💪 Một khi đã quen với `context`, bạn sẽ thấy **Go backend cực kỳ “clean” và kiểm soát tốt concurrency**.Context trong Go – Hủy request và timeout “chuẩn chỉnh” như dân backend pro

![Go Context](https://scontent.fsgn2-4.fna.fbcdn.net/v/t39.30808-6/557928528_24870821239224005_5616837746476240178_n.jpg "Go Context")

Khi làm backend với Go, bạn sẽ thấy **hầu hết các hàm từ framework đến SDK** đều có tham số đầu tiên là `context.Context`.

Vậy nó dùng để làm gì và **tại sao lại quan trọng đến vậy?**

---

# ⚙️ Context là gì?

`context.Context` là một **cơ chế quản lý vòng đời của request trong Go**.

Nó giúp:

- Truyền **dữ liệu**
- Truyền **deadline**
- Thiết lập **timeout**
- Gửi **tín hiệu hủy (cancel)**

Ngoài ra nó còn giúp:

- **Dừng các goroutine liên quan khi request không còn hợp lệ**  
  (ví dụ: client ngắt kết nối)

Hiểu đơn giản:

> **Context là “tín hiệu điều phối” để cả hệ thống biết khi nào nên dừng.**

---

# ⏱️ Timeout – Giới hạn thời gian xử lý

Giả sử bạn gọi tới **một API bên ngoài**, nhưng nó **chậm bất thường**.

Bạn không thể để server **chờ mãi**, đúng không?

Lúc này bạn có thể dùng **context có timeout**.

Ví dụ:

```go
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
defer cancel()
```

Ý nghĩa:

```
context.WithTimeout(ctx, 2*time.Second)
```

➡ Nếu tác vụ chạy **quá 2 giây → tự động hủy**

Cơ chế này cực kỳ hữu ích trong:

- HTTP request tới service khác
- Database query
- Long-running jobs

Giúp hệ thống của bạn:

- ổn định hơn
- tránh **treo request**

---

# 🛑 Cancel – Hủy request thủ công

Bạn cũng có thể **hủy request hoặc goroutine theo ý mình**.

Ví dụ khi:

- người dùng **đóng trình duyệt**
- request **bị cắt giữa chừng**

`context` sẽ gửi **tín hiệu cancel** để các hàm con **dừng lại**.

Điều này giúp:

- Giải phóng tài nguyên sớm
- Không chạy những việc **vô ích** sau khi request đã không còn hợp lệ

Ví dụ:

```go
ctx, cancel := context.WithCancel(context.Background())

go func() {
    time.Sleep(2 * time.Second)
    cancel()
}()
```

---

# 🧩 Chuỗi Context – truyền xuống toàn bộ flow

Một điểm rất hay của `context` là:

👉 Nó được **truyền xuyên suốt toàn bộ stack**

```
Controller
   ↓
Service
   ↓
Repository
   ↓
External API
```

Bạn chỉ cần **truyền `ctx` đi cùng**.

Nếu request:

- **timeout**
- **cancel**

ở bất kỳ đâu trong chuỗi → **toàn bộ flow dừng lại**.

---

# ✅ Best Practices

✔ **Luôn truyền `ctx` vào mọi hàm có thể bị hủy**

```go
func GetUser(ctx context.Context, id int) (*User, error)
```

✔ **Không lưu context vào global variable**

✔ **Sử dụng context gốc**

```go
context.Background()
context.TODO()
```

✔ **Đặt timeout hợp lý**

- Không quá ngắn
- Không quá dài

---

# 🚀 Kết luận

`context.Context` không chỉ là một phần **“syntax bắt buộc”**.

Nó chính là **trái tim của việc quản lý vòng đời request trong Go**.

Nó giúp bạn:

- ⛔ Dừng đúng lúc  
- ♻️ Giải phóng tài nguyên kịp thời  
- ⚡ Giữ cho hệ thống backend luôn **ổn định và khỏe mạnh**

💪 Một khi đã quen với `context`, bạn sẽ thấy **Go backend cực kỳ “clean” và kiểm soát tốt concurrency**.