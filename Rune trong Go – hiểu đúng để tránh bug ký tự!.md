# 🔤 Rune trong Go – hiểu đúng để tránh bug ký tự!

![ Rune trong Go – hiểu đúng để tránh bug ký tự! ](https://scontent.fsgn2-3.fna.fbcdn.net/v/t39.30808-6/557599786_24829088490063947_7066611456753936981_n.jpg?_nc_cat=107&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=u0Rl_4BJTAsQ7kNvwF36uP5&_nc_oc=AdmvLiaqFL67rzxKqJVtapkjp2L8ILKePzNj0IB2O6LmDovjBTrY8We-kARb_Uy1O2k&_nc_zt=23&_nc_ht=scontent.fsgn2-3.fna&_nc_gid=xP_yMN8IWE8aq-QOmi2tjw&_nc_ss=8&oh=00_AfzpizHoMxDGO2JHzVk9WyqKuzXvFJEy0X6zsimdBOWrig&oe=69B04110)

Khi mới học Go, nhiều bạn thấy **rune** và **byte** thì hơi hoang mang:  
“Ủa, string trong Go đâu cần quan tâm mấy cái này?”.  

Nhưng thực ra, hiểu **rune** rất quan trọng nếu bạn làm việc với **text đa ngôn ngữ**.

---

## 1️⃣ Rune là gì?

Trong Go, **string là tập hợp các byte (`[]byte`)**.

Nhưng một **ký tự (character)** có thể chiếm **nhiều byte** (đặc biệt là Unicode như tiếng Việt, emoji).

Vì vậy, Go cung cấp:

```go
rune
```

→ là **alias của `int32`** để đại diện cho **một Unicode code point**.

👉 Nói ngắn gọn:

- **byte** → 1 byte (0–255)  
- **rune** → 1 ký tự Unicode (code point)

---

## 2️⃣ Ví dụ: string và rune khác nhau thế nào?

```go
s := "Xin chào 👋"

// Duyệt theo byte
for i := 0; i < len(s); i++ {
    fmt.Printf("%c ", s[i])
}
// Output: X i n c h à o � � �

// Duyệt theo rune
for _, r := range s {
    fmt.Printf("%c ", r)
}
// Output: X i n c h à o 👋
```

👉 Thấy không?

- Duyệt theo **byte** → emoji bị **vỡ ký tự** (`�`)
- Duyệt theo **rune** → hiển thị **chuẩn Unicode**

---

## 3️⃣ Khi nào dùng rune?

Dùng **rune** khi:

- Làm việc với **Unicode text** (tiếng Việt, tiếng Nhật, emoji…)
- Cần **đếm số ký tự thực sự trong string**

Vì:

```go
len(s)
```

→ trả về **số byte**, không phải **số ký tự**.

Ví dụ:

```go
fmt.Println(len("Xin chào")) // 11 bytes
fmt.Println(utf8.RuneCountInString("Xin chào")) // 8 runes (ký tự)
```

---

## 4️⃣ Chuyển đổi giữa rune và string

```go
r := 'A' // rune (Unicode code point)

fmt.Println(r)        // 65 (giá trị int32)
fmt.Println(string(r)) // "A"
```

---

## ✅ Kết luận

- **string trong Go** = chuỗi **byte**
- **rune** = **ký tự Unicode**
- Khi cần thao tác trên **ký tự thực sự (not byte)** → dùng **rune**

👉 Hiểu rõ **rune** giúp bạn tránh **bug khi xử lý text**, đặc biệt khi làm việc với:

- **emoji**
- **tiếng Việt có dấu**
- **Unicode đa ngôn ngữ**