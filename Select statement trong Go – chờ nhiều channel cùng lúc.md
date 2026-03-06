# 🔀 Select statement trong Go – chờ nhiều channel cùng lúc

![Select statement Go](https://scontent.fsgn2-7.fna.fbcdn.net/v/t39.30808-6/588454231_25399692929670164_4068596749419105388_n.jpg?_nc_cat=100&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=-kq0wIKk0S4Q7kNvwF947im&_nc_oc=AdkmHESf3w87c6QTe7tyLCRvATT-0KxiY13Uzo-mf00fzQqI80ZOqaR-cGEQKDJA3OQ&_nc_zt=23&_nc_ht=scontent.fsgn2-7.fna&_nc_gid=qiGSwmbhenBdsGd6Nx805Q&_nc_ss=8&oh=00_Afzxw0GvV6pa2SzK1MGsYUVn7cjzTxeyo4qdzIp3VLcb6w&oe=69B04C2A)

Khi bạn bắt đầu làm việc với **goroutine** và **channel**, sẽ có lúc bạn cần:

> “Chờ nhiều channel cùng lúc và xử lý cái nào có dữ liệu trước.”

Go giải quyết chuyện này cực kỳ gọn với **`select` statement**.

Đây là một trong những **“vũ khí bí mật”** giúp viết **concurrent code sạch và tối ưu**.

---

# 1️⃣ Select trong Go là gì?

`select` hoạt động **gần giống `switch`**, nhưng dành cho **channel operations**.

Nó cho Go biết:

✔ Đợi **nhiều channel**  
✔ Channel nào **gửi dữ liệu trước** thì xử lý channel đó  
✔ Không block toàn bộ hệ thống  
✔ Tự động chọn **case sẵn sàng nhất**

Nhờ đó bạn không cần:

- chờ từng channel một  
- tạo goroutine dư thừa  
- viết code phức tạp  

---

# 2️⃣ Ví dụ đơn giản

```go
select {
case msg := <-ch1:
	fmt.Println("Nhận từ ch1:", msg)

case msg := <-ch2:
	fmt.Println("Nhận từ ch2:", msg)
}
```

Channel nào có dữ liệu trước thì **case đó chạy trước**.

Nếu **cả hai cùng sẵn sàng**, Go sẽ **chọn ngẫu nhiên** để tránh **starvation**.

---

# 3️⃣ Dùng select với timeout

Cực kỳ hữu ích khi:

- call API
- đọc dữ liệu từ worker
- xử lý task lâu

```go
select {
case msg := <-ch:
	fmt.Println("Kết quả:", msg)

case <-time.After(2 * time.Second):
	fmt.Println("Timeout!")
}
```

Ưu điểm:

- Không cần goroutine phụ
- Code cực gọn
- Tránh request treo vô hạn

---

# 4️⃣ Dùng select để hủy goroutine với context

`context.Context` kết hợp với `select` là **pattern rất phổ biến trong Go backend**.

```go
select {
case data := <-resultChan:
	return data

case <-ctx.Done():
	return nil
}
```

Khi request bị **cancel** hoặc **timeout**:

➡ `ctx.Done()` sẽ trigger  
➡ goroutine **thoát ngay lập tức**

Điều này giúp tránh:

- goroutine leak
- waste tài nguyên

---

# 5️⃣ Dùng select để làm “default non-blocking”

`default` chạy khi **không có channel nào sẵn sàng**.

```go
select {
case msg := <-ch:
	fmt.Println("Có dữ liệu:", msg)

default:
	fmt.Println("Không có gì, tiếp tục...")
}
```

Ứng dụng:

- polling
- monitoring
- worker check queue

---

# 6️⃣ Dùng select trong worker pool & fan-in

Một pattern concurrency phổ biến:

- Nhiều **worker** gửi dữ liệu về
- Một goroutine **gom kết quả**
- Dùng `select` để đọc **channel nào có dữ liệu trước**

Ví dụ:

```go
for {
	select {
	case r := <-worker1:
		fmt.Println("worker1:", r)

	case r := <-worker2:
		fmt.Println("worker2:", r)
	}
}
```

Cách này giúp:

- hệ thống **không block**
- throughput **cao hơn**

---

# 7️⃣ Các lỗi thường gặp khi dùng select

❌ **Quên đóng channel** → deadlock  

❌ **Dùng default quá nhiều** → CPU 100%  

❌ **Buffer channel sai** → nghẽn  

❌ **Không dùng context** → goroutine leak

---

# 8️⃣ Tóm tắt dễ nhớ

- `select` = **chờ nhiều channel cùng lúc**
- Channel nào **sẵn sàng → chạy ngay**
- Hỗ trợ **timeout**
- Hỗ trợ **cancel**
- Hỗ trợ **non-blocking**

👉 `select` là **nền tảng của concurrency pattern trong Go**.

Khi kết hợp với:

- **goroutine**
- **channel**
- **context**

Bạn có thể xây dựng **backend concurrent cực mạnh mà code vẫn rất đơn giản**.