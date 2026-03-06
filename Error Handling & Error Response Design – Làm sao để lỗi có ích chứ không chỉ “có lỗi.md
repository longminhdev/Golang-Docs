# ❗ Error Handling & Error Response Design – Làm sao để lỗi có ích chứ không chỉ “có lỗi”?

![Error Handling Design](https://scontent.fsgn2-9.fna.fbcdn.net/v/t39.30808-6/619311198_25809814055324714_6560351267376351713_n.jpg?_nc_cat=106&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=0G1GdE7RKiEQ7kNvwHP-sSk&_nc_oc=AdnQLEmsIgSmTlg39g0EtazRe5MYl7kjRrYABhDjPAwhYJsGPGSv5oRBPRertMkZ9Mk&_nc_zt=23&_nc_ht=scontent.fsgn2-9.fna&_nc_gid=SACKPC62lDyBdb3cUCAWPg&_nc_ss=8&oh=00_AfylJzQp7DaqnUXjPbXiTjXeAa68JXrxQ0F-V1FR8QZAwg&oe=69B027D3)

Trong hầu hết hệ thống **backend**, error handling thường bị xem nhẹ:

- trả **500 Internal Server Error** cho mọi thứ  
- message mơ hồ: `"Something went wrong"`  
- client **không biết nên retry hay dừng**  
- log thì **thiếu context để debug**

Trong khi đó, thiết kế error tốt giúp:

✔ dev **debug nhanh hơn**  
✔ client **biết cách xử lý** (retry, fix input, report user)  
✔ hệ thống **ổn định & observable hơn**

---

# 🧠 1. Phân loại lỗi – bước đầu tiên quan trọng nhất

Một cách phổ biến và hiệu quả là **chia error theo nguồn gốc**.

## 🔹 Client Errors (4xx)

- Input không hợp lệ  
- Thiếu field bắt buộc  
- Sai format, vượt giới hạn  

➡ **Client có thể sửa được**

Ví dụ:

```
400 Bad Request
401 Unauthorized
403 Forbidden
404 Not Found
422 Unprocessable Entity
```

---

## 🔹 Server Errors (5xx)

- Bug trong code  
- DB timeout  
- Dependency unavailable  

➡ **Client không sửa được**, chỉ có thể **retry hoặc báo lỗi**

Ví dụ:

```
500 Internal Server Error
502 Bad Gateway
503 Service Unavailable
```

---

## 🔹 Business / Domain Errors

- Không đủ số dư  
- Hết hàng  
- Trạng thái không hợp lệ  

➡ Không hẳn là lỗi hệ thống, mà là **quy tắc nghiệp vụ**

Ví dụ:

```
INSUFFICIENT_BALANCE
OUT_OF_STOCK
BOOKING_ALREADY_CONFIRMED
```

---

# 📦 2. Thiết kế error response – đừng chỉ trả mỗi message

Một **error response tốt** nên có cấu trúc ổn định.

### ✅ Format phổ biến

```json
{
  "error": {
    "code": "OUT_OF_STOCK",
    "message": "This room is no longer available",
    "details": {
      "room_id": "R123",
      "available": 0
    },
    "request_id": "req-8f23a9"
  }
}
```

### Vì sao format này tốt?

- **code** → client xử lý logic (`if/else`)
- **message** → hiển thị cho user (hoặc map i18n)
- **details** → debug / logging
- **request_id** → trace log nhanh trong production

👉 **Đừng để client parse message string để xử lý logic**

---

# 🔁 3. Retry được hay không? – hãy nói rõ

Một error nên thể hiện rõ **có retry được không**.

### Retryable

- timeout  
- network error  
- `503` từ downstream  

### Non-retryable

- validation error  
- business rule violation  

Ví dụ mở rộng response:

```json
{
  "error": {
    "code": "PAYMENT_PROVIDER_TIMEOUT",
    "message": "Temporary payment service issue",
    "retryable": true
  }
}
```

➡ Client / worker / queue biết nên **retry hay fail fast**

---

# 🔍 4. Đừng leak internal details ra ngoài

❌ **Tránh**

```json
{
  "error": "NullPointerException at BookingService.java:42"
}
```

Vì:

- lộ thông tin hệ thống  
- không thân thiện với user  
- không ổn định cho client  

---

✅ **Thay vào đó**

- log error chi tiết ở server  
- trả message thân thiện + `request_id` cho client  

---

# 🧩 5. Mapping error từ tầng thấp lên API

Một lỗi đi từ dưới lên thường qua nhiều lớp:

```
DB error
Repository error
Service / domain error
API response
```

👉 Nên **map error theo tầng**

Ví dụ:

```
DB      - sql.ErrNoRows
Domain  - ErrOrderNotFound
API     - 404 ORDER_NOT_FOUND
```

➡ Không để **error DB “chảy thẳng” ra API**

---

# 🧰 6. Error ≠ Exception

**Error (expected)**

- hết hàng  
- sai input  

➡ xử lý bình thường

**Exception (unexpected)**

- panic  
- nil pointer  

➡ alert & fix

Trong code:

```
expected error   → return & handle
unexpected error → log + alert (Sentry, PagerDuty…)
```

---

# 📊 7. Error cũng là dữ liệu (Observability)

Một hệ production tốt sẽ:

✔ đếm error theo **code**  
✔ theo dõi **error rate theo endpoint**  
✔ alert khi **business error tăng bất thường**  
✔ trace error theo **request_id**

Ví dụ:

- spike `OUT_OF_STOCK` → inventory issue  
- spike `PAYMENT_TIMEOUT` → provider đang gặp vấn đề  

---

# 🎯 Tổng kết

Một thiết kế error tốt:

✔ có **error code ổn định**  
✔ phân biệt rõ **client / server / business error**  
✔ thể hiện **retryable hay không**  
✔ **không leak internal detail**  
✔ hỗ trợ **logging, tracing & monitoring**

---

> **Error không phải chỉ để báo “đã sai” – mà để chỉ ra nên làm gì tiếp theo.**