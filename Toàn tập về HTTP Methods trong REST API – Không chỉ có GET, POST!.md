# 🎯 Toàn tập về HTTP Methods trong REST API – Không chỉ có GET, POST!

![HTTP Methods REST API](https://scontent.fsgn2-8.fna.fbcdn.net/v/t39.30808-6/514272214_24087715740867896_3674846478038014595_n.jpg?_nc_cat=102&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=tH8WKRvgMg4Q7kNvwF7OCe_&_nc_oc=Adn3WKzyT0IHXUL4Qw-t0I5l11Xo3yH7styaH9lpqKiXj38drE4ckK78lcIGs3zzI6Q&_nc_zt=23&_nc_ht=scontent.fsgn2-8.fna&_nc_gid=AZLFu8_sKs4j82UjS4ksGg&_nc_ss=8&oh=00_AfxmV2KxBWf8RLXzsLhjJPo5FCzEW2h7ifbnFYE8rcJqwA&oe=69B06BB4)

REST API là **tiêu chuẩn vàng** khi xây dựng các hệ thống backend hiện đại.  
Nếu ví API là một **ngôn ngữ giao tiếp**, thì **HTTP Methods** chính là các **"động từ"** để client và server hiểu nhau.

Bạn đã quen với **GET, POST, PUT, DELETE...** nhưng liệu bạn đã nghe qua **OPTIONS, TRACE hay CONNECT** chưa? Hãy cùng khám phá!

---

# 🔹 GET

📌 **Dùng để:** Lấy dữ liệu  

📥 **Ví dụ:**

```
GET /products
```

Truy vấn **danh sách sản phẩm**

✅ **Đặc điểm:**  
Không thay đổi dữ liệu (**idempotent**)

---

# 🔹 POST

📌 **Dùng để:** Tạo mới tài nguyên  

📤 **Ví dụ:**

```
POST /users
```

Tạo **người dùng mới**

🔁 **Đặc điểm:**  
Không **idempotent** – gọi lại nhiều lần có thể **tạo nhiều bản ghi**

---

# 🔹 PUT

📌 **Dùng để:** Ghi đè hoàn toàn một tài nguyên  

🛠️ **Ví dụ:**

```
PUT /users/123
```

Cập nhật **toàn bộ thông tin người dùng 123**

✅ **Đặc điểm:**  
**Idempotent**

---

# 🔹 PATCH

📌 **Dùng để:** Cập nhật **một phần** tài nguyên  

🩹 **Ví dụ:**

```
PATCH /users/123
```

Cập nhật một trường như **email**

📉 **Đặc điểm:**  
Nhẹ hơn **PUT**

---

# 🔹 DELETE

📌 **Dùng để:** Xoá tài nguyên  

🗑️ **Ví dụ:**

```
DELETE /users/123
```

Xoá **người dùng có ID 123**

⚠️ **Lưu ý:**  
Thường yêu cầu **xác nhận phía client**

---

# 🎯 Những method ít gặp nhưng không nên bỏ qua

---

## 🔸 OPTIONS

📌 **Dùng để:**  
Hỏi server xem **hỗ trợ method nào** trên endpoint này

🤝 **Ví dụ**

```
OPTIONS /users
```

📦 **Ứng dụng:**  
**CORS (Cross-Origin Resource Sharing)**

---

## 🔸 TRACE

📌 **Dùng để:**  
Gửi yêu cầu và **nhận lại chính xác những gì server nhận được**

🔍 **Ví dụ**

```
TRACE /test
```

⚠️ **Lưu ý:**  
Hiếm khi dùng trong **production**, có thể bị **chặn vì lý do bảo mật**

---

## 🔸 CONNECT

📌 **Dùng để:**  
Thiết lập **tunnel (đường hầm TCP)** thường dùng để hỗ trợ HTTPS

🛡️ **Ví dụ**

```
CONNECT www.example.com:443 HTTP/1.1
```

📦 **Ứng dụng**

- Proxy server  
- VPN  
- TLS

---

# 🧠 Tips cho developer mới bắt đầu REST API

✔️ Luôn **chọn đúng method cho đúng hành động**  

❌ Đừng dùng **GET cho việc xoá hay cập nhật dữ liệu**

✔️ Hạn chế dùng **TRACE và CONNECT** trừ khi bạn làm với:

- proxy
- bảo mật
- networking nâng cao

---

👉 Bạn đã từng sử dụng **TRACE** hoặc **CONNECT**  
hoặc biết tới những method mở rộng **không chuẩn REST** như:

- `MKCOL`
- `LOCK`
- `COPY`

chưa?

Hãy **comment ở dưới và chia sẻ trải nghiệm nhé!**

---

#restapi #httpmethods #backendtips #webdevelopment #Golang #APIPRO #DevTips