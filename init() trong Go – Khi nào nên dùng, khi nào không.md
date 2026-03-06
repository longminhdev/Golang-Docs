# ⚙️ init() trong Go – Khi nào nên dùng, khi nào không?

![Go Init Function](https://scontent.fsgn2-4.fna.fbcdn.net/v/t39.30808-6/584814590_25275731002066358_439022141836954712_n.jpg?_nc_cat=101&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=PEKNRzLyY2oQ7kNvwGjMT6Q&_nc_oc=AdkxYr9ZN4DHoCgAX9JL1jTicwZ1QtSD0CbsK4uu3XdPFYWia2Hl9e8cgc5fFy8lzbo&_nc_zt=23&_nc_ht=scontent.fsgn2-4.fna&_nc_gid=FcdXhWk_Lev033MJGkePtQ&_nc_ss=8&oh=00_Afyxxydd9KBdmZXYu0Zyne_gssWYs12Q4X_DrWitctQRyg&oe=69B052AF "Go init()")

`init()` là một trong những thứ **rất “Go”**, ít ngôn ngữ khác có.

Nó **mạnh**, **tiện**… nhưng nếu **lạm dụng** thì code sẽ trở nên:

- khó đọc  
- khó debug  
- khó test  

Bài này giải thích rõ **khi nào nên và không nên dùng `init()`** 👇

---

# 1️⃣ init() là gì?

`init()` là **một hàm đặc biệt trong Go**:

- Không cần gọi
- Được chạy **trước hàm `main`**
- Mỗi file có thể có **nhiều `init()`**
- Chạy theo **thứ tự load package**

Nó được dùng để **khởi tạo trạng thái package** trước khi chương trình chính chạy.

---

# 2️⃣ Khi nào NÊN dùng `init()`?

Dùng trong các việc **tự động hóa và khởi tạo cấu hình package**  
(không phụ thuộc vào input runtime).

---

## ✅ 1. Đăng ký (register) driver

Ví dụ:

- `database/sql` driver
- router plugin
- logger adapter

Đây là **pattern phổ biến trong Go ecosystem**.

Vì sao hợp lý?

Driver cần **tự đăng ký vào global registry của package**.

---

## ✅ 2. Load config hoặc env ở mức tối thiểu

Ví dụ:

- Load biến môi trường cần thiết
- Kiểm tra env bắt buộc

```text
APP_ENV
SECRET_KEY
```

Nhưng **chỉ khi package không thể hoạt động nếu thiếu thông tin đó**.

---

## ✅ 3. Khởi tạo giá trị global an toàn

Ví dụ:

- Map dùng như **lookup table**
- Một số **dynamic constant**
- Setup một lần mà `main()` không cần quan tâm

---

## ✅ 4. Đăng ký middleware / metrics / tracer

Ví dụ:

- middleware
- metrics
- OpenTelemetry instrumentation

Đây là những thứ **cắm vào runtime** mà không cần logic riêng.

---

# 3️⃣ Khi nào KHÔNG NÊN dùng `init()`?

Đây là phần **quan trọng nhất** — vì đa số `init()` bị dùng sai.

---

## ❌ 1. Không dùng `init()` cho logic business

Ví dụ:

- Kết nối database
- Đọc file config phức tạp
- Khởi tạo service / repository
- Đọc file JSON lớn
- Gọi API

👉 Những việc này khiến code:

- khó test  
- khó debug  
- khó kiểm soát lifecycle  

---

## ❌ 2. Không nên dùng để xử lý error

Vì `init()` **không thể return error**.

Nếu cần kiểm tra lỗi → **làm trong `main()`**.

---

## ❌ 3. Không dùng để setup dependencies

Go có **dependency injection rất rõ ràng**.

Nhét mọi thứ vào `init()` sẽ làm mất **tính minh bạch của project structure**.

---

## ❌ 4. Không dùng cho logic có side-effect

Ví dụ:

- tăng counter
- ghi file log
- thay đổi global state

Những việc này khiến chương trình **khó đoán hành vi**.

---

# 4️⃣ Quy tắc dễ nhớ

> **init() = setup package, không phải nơi làm việc lớn**

Dùng cho:

- setup nhẹ
- đăng ký
- khởi tạo giá trị an toàn

Không dùng cho:

- logic lớn
- side-effect
- dependency setup

---

# 5️⃣ Mẹo để viết `init()` đúng chuẩn Go

## ✨ 1. Nếu có thể thay bằng `NewX()` → hãy thay

Ví dụ:

Thay vì:

```go
// init tự tạo client
```

Hãy dùng:

```go
client := NewClient()
```

Rõ ràng và dễ kiểm soát hơn.

---

## ✨ 2. Tránh dùng `init()` ở nhiều file trong cùng package

Điều này khiến:

- khó theo dõi **thứ tự chạy**
- dễ tạo **bug khó debug**

---

## ✨ 3. Code dùng `init()` phải “hiển nhiên”

Nếu người đọc tự hỏi:

> “Ủa sao package này làm luôn việc kia?”

→ `init()` đang **được dùng sai chỗ**.

---

# 🎯 Kết luận

`init()` là **tính năng mạnh của Go**, nhưng **không phải nơi để giấu logic**.

### ✔️ Nên dùng khi

- Register driver
- Setup cực nhẹ
- Khởi tạo global không lỗi
- Load env tối thiểu
- Instrumentation

### ✘ Không nên dùng khi

- Logic business
- Kết nối database
- Side-effect
- Xử lý lỗi
- Khởi tạo dependency injection

---

💡 **init() đúng là tiện — nhưng dùng đúng chỗ mới là tinh tế.**