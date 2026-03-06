# 🛠️ Error Handling trong Go – Nghệ thuật xử lý lỗi “chuẩn Go”

![Error Handling trong Go](https://scontent.fsgn2-7.fna.fbcdn.net/v/t39.30808-6/539301252_24536681805971285_1378526478117933810_n.jpg?_nc_cat=108&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=zfwuB8a2DCQQ7kNvwEublCF&_nc_oc=Adk_Ypm69GB5lHkdqWkPezR13Vr3QbqXglvGZXF-KvvOCBOrdrObpraSslARkjTqq8M&_nc_zt=23&_nc_ht=scontent.fsgn2-7.fna&_nc_gid=M8Et8mmCZxCKU5Te63xhQg&_nc_ss=8&oh=00_AfwFZEWNP5aTCyxk0KQRPm5_lxjIq0Z2-8--OW-69DBWpg&oe=69B08295)

Trong Go, **error handling** là một trong những chủ đề khiến nhiều người mới thấy “lạ” khi chuyển từ các ngôn ngữ như **Java, Python hay Node.js**.

Go **không có exception** như Java hay **try-catch-finally** như Python, mà sử dụng **giá trị trả về để xử lý lỗi**.

Điều này nghe có vẻ bất tiện lúc đầu, nhưng chính nó lại giúp **code dễ đọc, dễ debug và khó bỏ sót lỗi**.

---

# 1. Error trong Go là một interface

Trong Go, **error chỉ là một interface** có duy nhất một method:

```go
Error() string
```

Bất kỳ giá trị nào implement method này đều có thể coi là **error**.

Ví dụ: Khi gọi một hàm đọc file, bạn sẽ thường thấy pattern như sau:

```go
f, err := os.Open("data.txt")
if err != nil {
    // Xử lý lỗi ở đây
}
```

❗ **Nguyên tắc vàng:**  
Luôn **check error ngay sau khi nhận được**, đừng bỏ qua.

---

# 2. Tạo error của riêng bạn

Go có sẵn:

- `errors.New`
- `fmt.Errorf`

để tạo thông báo lỗi tùy chỉnh.

• Dùng `errors.New("message")` khi **thông điệp lỗi cố định**

• Dùng `fmt.Errorf("format %s", value)` khi **cần thêm ngữ cảnh**

Việc thêm **ngữ cảnh** giúp trace lỗi dễ hơn, nhất là trong **hệ thống backend phức tạp**.

---

# 3. Wrapping error với “%w”

Từ **Go 1.13**, `fmt.Errorf` hỗ trợ `%w` để **wrap error**.

Điều này giúp bạn:

- giữ lại **thông tin lỗi gốc**
- bổ sung **ngữ cảnh mới**

Ví dụ:

```go
return fmt.Errorf("read config failed: %w", err)
```

Khi xử lý, bạn có thể dùng:

- `errors.Is`
- `errors.As`

để kiểm tra lỗi bên trong.

---

# 4. Khi nào nên panic

Go **không khuyến khích lạm dụng panic**.

Hãy nhớ:

**panic chỉ dùng cho lỗi không thể phục hồi**

Ví dụ:

- không tìm thấy cấu hình quan trọng
- hệ thống ở trạng thái không hợp lệ

Đa số trường hợp nên **trả về error thay vì panic**, để **caller tự quyết định cách xử lý**.

---

# 5. Tips để xử lý error gọn gàng hơn

✅ Đặt tên biến lỗi ngắn gọn: `err` là chuẩn trong Go  

✅ Thêm **ngữ cảnh khi trả lỗi**: giúp debug dễ hơn  

✅ Tránh **bỏ qua lỗi**:  

```go
_, _ = ...
```

có thể khiến bạn **đau đầu sau này**

✅ Dùng **helper functions** để gom logic xử lý lỗi → code gọn hơn  

✅ **Log lỗi đúng chỗ**: Không log một lỗi nhiều lần → dễ loãng log

---

# Kết luận

**Error handling trong Go** có thể hơi “thủ công” so với các ngôn ngữ khác,  
nhưng chính sự **tường minh** này giúp:

- code **an toàn hơn**
- **dễ bảo trì**
- **ít bug hơn**

---

💡 **Gợi ý**

Trong các dự án backend lớn, nên **chuẩn hóa error format trả về API** để frontend dễ xử lý.

Ví dụ: thiết kế một **struct error chung** với:

- `code`
- `message`
- `trace_id`