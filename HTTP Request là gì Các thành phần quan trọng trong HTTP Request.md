# 🔍 HTTP Request là gì? Các thành phần quan trọng trong HTTP Request

![HTTP Request](https://scontent.fsgn2-3.fna.fbcdn.net/v/t39.30808-6/515230377_24084160771223393_5831614837718379429_n.jpg?_nc_cat=107&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=AYqY3olgnvsQ7kNvwF2vaVY&_nc_oc=Adkomm1z2Bn8kbq81oPUO_Ecct6QbTJuLFfImAoTR9g0zskPWcBbs32Z2DfYsqFpIkg&_nc_zt=23&_nc_ht=scontent.fsgn2-3.fna&_nc_gid=Ng7j4Dk-6YspoHHJtezr9g&_nc_ss=8&oh=00_Afw9PqUZZSYWbOMTjSIvj0CJDRrnHy4RV89fFs6rjmCpFg&oe=69B0990E)

Khi làm việc với **lập trình web** hoặc **API**, bạn chắc chắn sẽ gặp **HTTP Request**. Đây là cách trình duyệt hoặc ứng dụng giao tiếp với máy chủ để lấy dữ liệu hoặc thực hiện thao tác nào đó.

Vậy **HTTP Request có những thành phần nào?**

---

# 1️⃣ HTTP Request là gì?

**HTTP Request** là một yêu cầu được gửi từ **client** (trình duyệt, ứng dụng, API client) đến **server** thông qua giao thức **HTTP**.

Máy chủ sẽ:

1. Nhận request  
2. Xử lý yêu cầu  
3. Trả về **HTTP Response**

---

# 2️⃣ Các thành phần chính của một HTTP Request

## 💡 1. Request Line

Request Line gồm **3 thành phần**:

- **Method** (Phương thức HTTP)
- **URL** (Tài nguyên cần truy cập)
- **HTTP Version**

Ví dụ:

```
GET /users HTTP/1.1
```

Ở đây:

- `GET` là **phương thức HTTP**
- `/users` là **đường dẫn API**
- `HTTP/1.1` là **phiên bản giao thức HTTP**

---

## 💡 2. Headers

**Headers** chứa thông tin bổ sung về request.

Ví dụ:

- `Content-Type` → Kiểu dữ liệu gửi đi (JSON, XML, Form...)
- `Authorization` → Token xác thực
- `User-Agent` → Thông tin trình duyệt hoặc client
- `Accept` → Kiểu dữ liệu client muốn nhận

Ví dụ header:

```
Content-Type: application/json
Authorization: Bearer abcdef123456
```

---

## 💡 3. Body (Dữ liệu gửi đi)

**Body** dùng để gửi dữ liệu từ client đến server.

Thường xuất hiện trong các request như:

- `POST`
- `PUT`
- `PATCH`

Ví dụ gửi **JSON request**:

```json
{
  "username": "john_doe",
  "email": "john@example.com"
}
```

---

## 💡 4. Query Parameters (Tham số trên URL)

**Query parameters** được sử dụng trong **GET request** để truyền dữ liệu thông qua URL.

Ví dụ:

```
GET /search?q=golang&page=1
```

Giải thích:

- `q=golang` → tìm kiếm từ khóa **golang**
- `page=1` → lấy dữ liệu **trang số 1**

---

# 3️⃣ Các phương thức HTTP phổ biến

| Method | Chức năng |
|------|------|
| GET | Lấy dữ liệu |
| POST | Gửi dữ liệu mới |
| PUT | Cập nhật toàn bộ dữ liệu |
| PATCH | Cập nhật một phần dữ liệu |
| DELETE | Xóa dữ liệu |

---

💡 **Hiểu rõ HTTP Request giúp bạn làm việc hiệu quả hơn với API và backend.**

Bạn đã từng gặp vấn đề gì khi gửi **HTTP Request** chưa? Hãy chia sẻ trong phần bình luận nhé! ⬇️⬇️⬇️

---

#GoLang #Backend #API #HTTP #WebDevelopment