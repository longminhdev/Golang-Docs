# 📄 Cấu trúc một file Go cơ bản – nhìn một lần là hiểu

![Go File Structure](https://scontent.fsgn2-9.fna.fbcdn.net/v/t39.30808-6/618807047_25829968249975961_5106678897409835834_n.jpg?_nc_cat=106&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=Hd9uwqQrqskQ7kNvwFoOJ_M&_nc_oc=AdnQwJVWTHQSNvxU9uzqCZ8stCqBwVIqDaqX1phzJbJhPVIw24QGlw44i1JVFru9-ws&_nc_zt=23&_nc_ht=scontent.fsgn2-9.fna&_nc_gid=WSNuvPg1InJpfD_8dNsG1g&_nc_ss=8&oh=00_Afwupg2_yUF9hcn1gc7l17qfWeqDoQlOmcsheWq390tyIw&oe=69B032CE)

Đã lâu rồi mình chưa post bài cho **beginner**, đặc biệt là những bạn mới bước chân vào con đường học **Go** và chưa nắm rõ syntax.  
Vì vậy bắt đầu từ hôm nay mình sẽ dành ra vài bài trong tuần để **cover phần basic** cho những bạn còn bỡ ngỡ.

Khi mới học Go, rất nhiều người mở file `.go` lên và thấy… **hơi lạ** 😅  
Không giống **Java**, cũng không giống **Python**.

Vậy một **file Go cơ bản gồm những phần nào?**  
Và **mỗi phần có vai trò gì?**

---

# 1️⃣ Package – file Go luôn bắt đầu bằng `package`

Mỗi file Go **bắt buộc phải có `package` ở dòng đầu tiên**.

👉 `package` cho biết file này **thuộc nhóm code nào**.

- `package main` → file **chạy được**
- package khác → chỉ để **dùng lại (library)**

📌 Quy tắc quan trọng:

- **Một folder = một package**
- Các file trong **cùng folder phải cùng package**

---

# 2️⃣ Import – khai báo những thứ dùng từ bên ngoài

Nếu file cần dùng:

- thư viện chuẩn
- package khác trong project

→ phải khai báo trong phần `import`.

Go rất **nghiêm khắc**:

❌ import mà **không dùng** → lỗi compile  
❌ dùng mà **không import** → cũng lỗi

👉 Điều này giúp code:

- **gọn gàng**
- không thừa **dependency**

---

# 3️⃣ Khai báo biến, hằng số, type

Sau `package` và `import`, bạn có thể khai báo:

- biến (`var`)
- hằng số (`const`)
- `struct`
- `interface`
- `type alias`

📌 Go cho phép:

- khai báo **ở mức file**
- dùng cho **nhiều function**

---

# 4️⃣ Function – nơi logic được thực thi

Function là **trái tim của file Go**.

Có **2 loại**:

- function thường
- method *(gắn với struct)*

📌 Một file Go:

- có thể có **nhiều function**
- **không bắt buộc phải có `main`** *(trừ file chạy)*

---

# 5️⃣ `func main()` – điểm bắt đầu của chương trình

Chỉ có khi:

```
package main
```

`func main()` là:

- 👉 nơi **chương trình bắt đầu chạy**
- 👉 giống `main` trong **C / Java**

📌 Không có `main` → file **không chạy trực tiếp được**

---

# 6️⃣ Thứ tự chuẩn của một file Go

Một file Go **dễ đọc** thường theo thứ tự:

```
package

import

const / var

type (struct, interface)

function / method

main (nếu có)
```

👉 Không bắt buộc **100%**, nhưng **rất nên theo**

---

# 7️⃣ Go thích “đơn giản và rõ ràng”

Một vài **triết lý của Go** thể hiện ngay trong file code:

- không code thừa
- không import thừa
- không magic
- nhìn vào là hiểu file làm gì

📌 Go ưu tiên:

> **đọc code dễ hơn viết code thông minh**

---

# 8️⃣ Lỗi beginner rất hay gặp

❌ quên `package`  
❌ `import` nhưng **không dùng**  
❌ đặt sai **package name**  
❌ nhiều package trong **cùng folder**  
❌ viết hết logic vào `main`

👉 Đây là lỗi **rất bình thường khi mới học**

---

# 🧠 Tóm lại

Một **file Go cơ bản** gồm:

- `package` – file **thuộc về đâu**
- `import` – dùng **gì từ bên ngoài**
- khai báo – **chuẩn bị dữ liệu**
- `function / method` – **xử lý logic**
- `main` – **điểm bắt đầu** *(nếu chạy)*

Hiểu rõ **cấu trúc file Go**:

- → đọc code **nhanh hơn**
- → viết code **đúng chuẩn hơn**