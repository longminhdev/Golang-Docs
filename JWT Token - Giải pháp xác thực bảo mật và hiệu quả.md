# 🔐 JWT Token - Giải pháp xác thực bảo mật và hiệu quả 🔐

![JWT Token Authentication](https://scontent.fsgn2-11.fna.fbcdn.net/v/t39.30808-6/514960711_24084183727887764_6969435678629830537_n.jpg?_nc_cat=105&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=Gjbc97pHNQkQ7kNvwHTg4fq&_nc_oc=Adn-Ph34AjeKCT7ili_V9E0Ky8-kLF9PYkJuAozKBc1OCSp81cK5MUH3xvkf9F29wq8&_nc_zt=23&_nc_ht=scontent.fsgn2-11.fna&_nc_gid=EJmpmQ4ZmSm5m6vH7jl8_A&_nc_ss=8&oh=00_Afx6YHsgKWmDeqVnDHpUu0PlBmmjNZC5NL6Bn1nowX7_QQ&oe=69B07B40)

Trong thế giới phát triển web hiện đại, **JWT (JSON Web Token)** là một trong những phương pháp phổ biến nhất để **xác thực (authentication)** và **ủy quyền (authorization)** người dùng.  

Vậy **JWT là gì, hoạt động ra sao, và tại sao bạn nên sử dụng nó?**  
Hãy cùng tìm hiểu!

---

# ✅ JWT là gì?

JWT là một **chuỗi mã hóa gọn nhẹ** giúp truyền thông tin giữa các bên một cách an toàn.

Một JWT gồm **3 phần chính**:

### 1️⃣ Header
Chứa thông tin về:

- Loại token
- Thuật toán mã hóa

Ví dụ:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

---

### 2️⃣ Payload

Chứa dữ liệu (**claims**) như:

- ID người dùng
- Vai trò (role)
- Thời gian hết hạn

Ví dụ:

```json
{
  "user_id": 123,
  "role": "admin"
}
```

---

### 3️⃣ Signature

Chữ ký số dùng để:

- Xác minh **tính toàn vẹn**
- Đảm bảo token **không bị chỉnh sửa**

---

### Ví dụ một JWT hoàn chỉnh

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.
eyJ1c2VyX2lkIjoxMjMsInJvbGUiOiJhZG1pbiJ9
.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

---

# 🔄 Cách JWT hoạt động

Quy trình hoạt động của JWT thường như sau:

### 1️⃣ Người dùng đăng nhập

Người dùng gửi:

```
username + password
```

---

### 2️⃣ Server xác thực

Máy chủ:

- Kiểm tra thông tin đăng nhập
- Tạo **JWT chứa dữ liệu người dùng**

---

### 3️⃣ Client lưu token

Client nhận JWT và gửi trong header:

```
Authorization: Bearer <JWT_TOKEN>
```

---

### 4️⃣ Server xác minh token

Server kiểm tra:

- chữ ký token
- thời gian hết hạn

👉 **Không cần truy vấn database**

---

# 🔥 Tại sao nên dùng JWT?

### ✅ Bảo mật

JWT có thể được ký bằng:

- **HMAC**
- **RSA**

để đảm bảo **tính toàn vẹn dữ liệu**

---

### ✅ Hiệu suất cao

Server có thể xác thực JWT **mà không cần truy vấn database**

→ phù hợp với hệ thống **microservices**

---

### ✅ Dễ dàng tích hợp

JWT có thể dùng trong:

- REST API
- Microservices
- Mobile App
- Single Sign-On (SSO)

---

# ⚠️ Lưu ý khi sử dụng JWT

### 🔸 Không lưu JWT trong localStorage

Thay vào đó nên dùng:

```
HttpOnly Cookie
```

để tránh **XSS attack**

---

### 🔸 Hạn chế thời gian sống của token

Luôn đặt:

```
exp (expiration time)
```

và sử dụng **Refresh Token**

---

### 🔸 Bảo mật secret key

Secret key phải:

- được lưu an toàn
- không commit vào source code

---

# 🎯 Kết luận

JWT là một giải pháp xác thực:

- **nhẹ**
- **nhanh**
- **phù hợp cho hệ thống phân tán**

Nhưng nếu dùng **không đúng cách** vẫn có thể gây ra **lỗ hổng bảo mật**.

---

💬 **Bạn đã sử dụng JWT trong dự án của mình chưa?**  
Hãy chia sẻ kinh nghiệm của bạn dưới phần bình luận!

---

#jwt #auth #authorization #websec #Golang #backend