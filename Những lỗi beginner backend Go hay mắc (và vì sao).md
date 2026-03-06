# 😅 Những lỗi beginner backend Go hay mắc (và vì sao)

![Go Backend Beginner Mistakes](https://scontent.fsgn2-4.fna.fbcdn.net/v/t39.30808-6/622397171_25867181676254618_896388486914535185_n.jpg?_nc_cat=101&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=FM5jRybfOUIQ7kNvwEomH56&_nc_oc=AdkXXFiPnYoEleEysJDm_inkSb_7jdXK8JENH8RB8t6p6uH-XRVkoNNQhIea7zkTcmQ&_nc_zt=23&_nc_ht=scontent.fsgn2-4.fna&_nc_gid=fZwFqCOAk55QiVIMBb10ug&_nc_ss=8&oh=00_AfxqgZzdWFlZwwX_a-LetmaaCSgsG8dc2ubNx1gx-a00mw&oe=69B0486E)

Ai học **Go backend** cũng từng dính ít nhất vài lỗi dưới đây.  
Tin vui là: **đa phần các lỗi ở đây đều rất phổ biến và rất dễ sửa.**

---

# 1️⃣ Xử lý error cho có (hoặc bỏ luôn)

❌ Viết code nhưng:

- bỏ qua error  
- chỉ log rồi `continue`  
- `return nil` cho xong  

👉 **Hậu quả**

- bug **khó trace**
- hệ thống **chạy sai nhưng không biết**

📌 Go **không dùng exception** → `error` là **logic**, không phải thứ phụ.

---

# 2️⃣ Dùng panic cho logic bình thường

❌ `panic` khi:

- user nhập sai
- request không hợp lệ
- dữ liệu không tồn tại

👉 `panic` chỉ nên dùng cho **lỗi không thể recover**

📌 Backend production **panic nhiều = crash nhiều**

---

# 3️⃣ Nhét hết code vào `main()`

Beginner rất hay:

- viết server
- connect DB
- handler
- business logic

👉 tất cả trong `main()` 😵

**Hậu quả**

- code **khó đọc**
- **khó test**
- **khó mở rộng**

📌 `main` chỉ nên:

- wiring
- setup
- start server

---

# 4️⃣ Không hiểu pointer vs value

❌ Sửa struct nhưng **không thấy thay đổi**  
❌ **Copy data không cần thiết**  
❌ Method dùng **receiver sai loại**

👉 Đây là lỗi **rất phổ biến** của người mới Go.

📌 **Hiểu pointer là bước ngoặt khi học Go backend.**

---

# 5️⃣ Dùng goroutine cho mọi thứ

❌ “Chỗ nào cũng `go` cho nhanh”

**Hậu quả**

- race condition
- goroutine leak
- debug cực khó

📌 **Goroutine không miễn phí**

👉 Chỉ dùng khi **thật sự cần concurrency**

---

# 6️⃣ Quên context (hoặc không hiểu nó)

❌ Không truyền `context`  
❌ Không cancel `context`  
❌ Không set `timeout`

👉 **Hậu quả**

- request chết nhưng goroutine vẫn chạy
- leak tài nguyên
- backend load cao dần

📌 Backend Go **rất cần context**

---

# 7️⃣ Không hiểu cách map / slice hoạt động

❌ Modify slice trong loop sai  
❌ Expect map có **thứ tự**  
❌ Append slice mà **không hiểu capacity**

👉 Dẫn tới:

- bug logic
- data sai
- performance kém

---

# 8️⃣ Lạm dụng global variable

❌ DB global  
❌ config global  
❌ state global  

👉 Ban đầu thấy tiện, về sau:

- test **khó**
- **race condition**
- code **rối**

📌 Go khuyến khích:

- truyền dependency
- rõ ràng, **explicit**

---

# 9️⃣ Tin ORM quá mức

❌ Không biết SQL phía dưới  
❌ Không dùng index  
❌ **N+1 query**

👉 Backend **chậm nhưng không hiểu vì sao**

📌 Dùng ORM ≠ **không cần biết database**

---

# 🔟 Không viết test (hoặc viết cho có)

❌ Không test  
❌ Test không cover logic  
❌ Test phụ thuộc DB thật  

👉 Khi sửa code:

- **sợ**
- không dám **refactor**

📌 Test là **“phao cứu sinh” của backend**

---

# 🎯 Tóm tắt nhanh các lỗi phổ biến

Beginner backend Go hay:

- coi nhẹ `error`
- `panic` sai chỗ
- viết code **một chỗ**
- hiểu sai **pointer**
- dùng **goroutine bừa**
- bỏ qua **context**
- lạm dụng **global**
- không hiểu **database**
- thiếu **test**

---

# 🧠 Lời khuyên cho người mới

✔ Đọc **code Go nhiều**  
✔ Hiểu rõ **fundamentals**  
✔ Đừng vội **tối ưu**  
✔ Viết **ít nhưng chắc**  
✔ **Sai sớm – sửa sớm**

---

> **Go không khó,  
> khó là bỏ tư duy ngôn ngữ cũ.**