# ⚡ Goroutines – Đơn giản mà mạnh mẽ hơn Thread

![Goroutines Go](https://scontent.fsgn2-10.fna.fbcdn.net/v/t39.30808-6/574253903_25146718801634246_6982478988642052911_n.jpg?_nc_cat=109&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=uD9uLCq9zocQ7kNvwHbexEJ&_nc_oc=AdmY22upI3zworyzhHnoCIFPqflG0OQ3zyGF59NhF2i6MUPS-N0KOaoXxWAanIihYog&_nc_zt=23&_nc_ht=scontent.fsgn2-10.fna&_nc_gid=XIg3FUQKdCKNu0mqFpz1JA&_nc_ss=8&oh=00_Afwez1c4HMp3KZF_6Iswl14w6v0ZaThWRA2GlzyLAyKjvA&oe=69B0335E)

Nếu bạn từng viết đa luồng (multi-threading) trong **Java, C++ hay Python**, chắc bạn từng “toát mồ hôi” với việc:

- Tạo thread  
- Quản lý thread pool  
- Đồng bộ dữ liệu giữa các thread 😵‍💫  

Còn trong **Go?**

Chỉ cần thêm **một từ khóa: `go`**

Là bạn đã có **concurrency thực thụ**.

---

# 🌀 1️⃣ Goroutine là gì?

**Goroutine** là **đơn vị thực thi nhẹ (lightweight thread)** trong Go.

Mỗi goroutine là một **hàm chạy song song với các hàm khác**, được **Go runtime quản lý**.

Ví dụ:

```go
go doSomething()
```

Chỉ cần thêm `go` trước lời gọi hàm → Go sẽ chạy nó **song song**, không block chương trình chính.

Bạn **không cần**:

- thread pool  
- OS thread management  
- khởi tạo phức tạp  

---

# ⚙️ 2️⃣ Tại sao gọi là “lightweight”?

Khác với **OS thread** (thường tốn vài **MB stack**),

mỗi **goroutine** chỉ cần **vài KB bộ nhớ ban đầu**.

Stack của nó sẽ **tự động mở rộng khi cần**.

💡 Điều này cho phép:

- **hàng trăm nghìn goroutine** trong một chương trình

Trong khi:

- Java / C++ chỉ cần **vài nghìn thread** là đã có thể **hết memory** 😅

---

# 🧩 3️⃣ Scheduler thông minh của Go runtime

Go có **scheduler riêng** hoạt động như một **thread manager mini**.

Nó sẽ:

- Chia sẻ goroutines giữa các **CPU core**
- **Tự động phân phối workload**
- Không cần dev quản lý

Điều này có nghĩa:

👉 Bạn **chỉ tập trung vào logic concurrency**

Go runtime sẽ lo:

- goroutine nào chạy
- goroutine nào chờ
- goroutine nào sleep

---

# 🔄 4️⃣ Giao tiếp giữa các goroutine

Go cung cấp **channel** để truyền dữ liệu giữa các goroutines một cách an toàn.

```go
ch := make(chan string)

go func() {
	ch <- "Hello from goroutine"
}()

msg := <-ch
fmt.Println(msg)
```

Kết quả:

```
Hello from goroutine
```

Ưu điểm:

- Không cần lock
- Không cần mutex
- Tránh race condition nếu dùng đúng cách

Triết lý nổi tiếng của Go:

> **“Don’t communicate by sharing memory;  
> share memory by communicating.”**

---

# 💬 5️⃣ Khi nào nên dùng goroutine?

Bạn nên dùng goroutine khi:

✅ Có **nhiều tác vụ độc lập**

✅ Xử lý **I/O hoặc network song song**

✅ Muốn tận dụng **đa lõi CPU**

Ví dụ gọi **3 API cùng lúc**:

```go
go fetchUser()
go fetchPosts()
go fetchComments()
```

---

# 🧠 6️⃣ Nhưng nhớ nhé

Goroutine **không phải phép màu**.

Nếu bạn:

- Không wait cho chúng hoàn thành
- Dùng channel sai cách
- Không kiểm soát tài nguyên

👉 Bạn vẫn có thể gặp:

- memory leak
- deadlock

Best practice:

- `sync.WaitGroup`
- `context.Context`

để quản lý vòng đời goroutine.

---

# 🧩 Kết luận

**Goroutine** là “thread thế hệ mới”:

- Nhẹ hơn
- Dễ dùng hơn
- An toàn hơn

Ưu điểm:

- Dễ tạo → chỉ cần `go`
- Runtime tự quản lý scheduler
- Giao tiếp an toàn bằng `channel`

👉 Vì vậy goroutine cực kỳ phù hợp cho:

- backend
- microservices
- distributed systems