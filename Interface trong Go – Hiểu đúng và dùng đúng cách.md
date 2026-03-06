# 🔑 Interface trong Go – Hiểu đúng và dùng đúng cách

![ Interface trong Go ](https://scontent.fsgn2-11.fna.fbcdn.net/v/t39.30808-6/556754997_24801012786204851_8118410099666589256_n.jpg?_nc_cat=105&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=r6_WWrLaJIgQ7kNvwGJ5M4o&_nc_oc=AdkrYV7QUnV08XEOBUGQ9Vok7iqhV70FE1cyfecI9x65THzg-C9JBDxFmUeioi90-sQ&_nc_zt=23&_nc_ht=scontent.fsgn2-11.fna&_nc_gid=eYXEjYYlKYuZukDyE6g1JQ&_nc_ss=8&oh=00_AfxmNY1Hn8XyF9HynysOovkl7dXT21veKeYPNXb2xHRuwA&oe=69B04CEE)

Nhiều bạn mới học Go thường nghe: **"Go không có class, nhưng có interface".** Nhưng thực tế, interface trong Go rất khác với OOP truyền thống. Nếu hiểu sai, bạn sẽ dễ viết code cồng kềnh hoặc lạm dụng.

---

## 🔹 Interface trong Go là gì?

Interface chỉ định nghĩa **hành vi (method)**, **không chứa logic**.

Một struct **tự động implement interface** nếu nó có đầy đủ method được yêu cầu.  
Không cần từ khóa `implements` như ở **Java/C#**.

**Ví dụ:**

```go
type Reader interface {
    Read() string
}

type FileReader struct{}

func (f FileReader) Read() string {
    return "Read from file"
}
```

👉 `FileReader` đã implement `Reader` mà **không cần khai báo gì thêm**.

---

## 🔹 Khi nào dùng interface?

### 1️⃣ Trừu tượng hóa hành vi
Code **không phụ thuộc implementation cụ thể**.

Ví dụ: `UserService` chỉ biết `UserRepository`,  
không cần biết DB là **MySQL hay Postgres**.

### 2️⃣ Viết test dễ hơn
Có thể **mock interface** để test logic.

### 3️⃣ Giữ code linh hoạt
Dễ **thay đổi hoặc mở rộng**.

---

## 🔹 Những sai lầm thường gặp

### ❌ Khai báo interface quá sớm

Nhiều bạn viết interface cho **mọi struct ngay từ đầu**.  
Kết quả là có **hàng đống interface không bao giờ được dùng**.

### ❌ Interface quá to

Một interface có **quá nhiều method** khiến cho implement bị ép làm cả những việc **không cần thiết**.

---

## 🔹 Best practices với interface trong Go

### ✅ Đặt interface ở phía consumer

Không phải ở package implement.

Ví dụ:

- `service` định nghĩa `UserRepository interface`
- `repository` package cung cấp `MySQLRepo implement`

---

### ✅ Giữ interface nhỏ gọn

Chỉ **1–2 method nếu có thể**.

Go standard library có ví dụ rất hay:

- `io.Reader`
- `io.Writer`

---

### ✅ Dùng struct trực tiếp nếu chỉ có một implement

Interface **chỉ cần khi thật sự có nhiều implement hoặc cần test/mock**.

---

## ✅ Tóm lại

- **Interface trong Go = mô tả hành vi, implement tự động**
- Dùng interface để **giảm phụ thuộc**
- Tăng **linh hoạt**
- Dễ **test**

⚠️ **Đừng lạm dụng interface → chỉ khai báo khi thực sự cần**

---

👉 Hiểu đúng interface sẽ giúp bạn viết code Go **clear, maintainable, testable**.