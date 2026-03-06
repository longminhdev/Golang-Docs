# 🧩 Slice trong Go – Hiểu đúng về underlying array, capacity, append và copy

![Go Logo](https://scontent.fsgn2-10.fna.fbcdn.net/v/t39.30808-6/559596607_24942768028695992_3762101150810247148_n.jpg?_nc_cat=109&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=u5jGpdx5BL8Q7kNvwFqdNWv&_nc_oc=AdknWvQzJu03PsPG19n2d3SDkmLY46bHF3b_r4ekNya9yS3s9f4_aOnkKXYDOt4Q2jM&_nc_zt=23&_nc_ht=scontent.fsgn2-10.fna&_nc_gid=OgPLwp1HaPaaXUz2gH-3NA&_nc_ss=8&oh=00_AfwQKC6BdohLNZ9nO0bSgdkqcEyRZUn7RZsd4Ly0OSwklQ&oe=69B043A6)

Nếu bạn từng thắc mắc:

- “Tại sao `append` vào slice lại làm thay đổi cả slice khác?”
- “Sao `length` và `capacity` khác nhau?”

👉 Thì đây chính là bài dành cho bạn!

---

# 🍰 1️⃣ Slice là gì?

Trong Go, **slice không phải là mảng (array)**.

Nó chỉ là một **“view” hoặc con trỏ** trỏ đến một phần của **underlying array** (mảng thật sự trong bộ nhớ).

Cấu trúc của slice có thể tưởng tượng như:

```go
Slice = {
    Pointer  -> underlying array
    Length   -> số phần tử hiện có
    Capacity -> tổng số phần tử có thể chứa (tính từ phần tử đầu tiên)
}
```

---

# 🔍 2️⃣ Ví dụ dễ hiểu

```go
nums := []int{1, 2, 3, 4, 5}
sub := nums[1:3] // [2, 3]

fmt.Println(len(sub)) // 2
fmt.Println(cap(sub)) // 4
```

Vì **underlying array vẫn còn phần `[3,4,5]`**, nên capacity vẫn lớn hơn.

👉 `sub` **chia sẻ cùng một underlying array** với `nums`.

Nếu bạn thay đổi `sub`, `nums` cũng thay đổi!

```go
sub[0] = 99
fmt.Println(nums) // [1, 99, 3, 4, 5]
```

---

# ⚙️ 3️⃣ Append – khi nào Go tạo array mới?

Khi bạn `append()` vào slice:

- Nếu **còn capacity** → dùng lại array cũ
- Nếu **hết capacity** → Go tạo **array mới lớn hơn**

Ví dụ:

```go
s := []int{1, 2, 3}
t := s[:2]

t = append(t, 10) // còn capacity
```

```go
fmt.Println(s) // [1, 2, 10]
fmt.Println(t) // [1, 2, 10]
```

👉 Vì **cùng underlying array**, nên `s` cũng bị ảnh hưởng.

---

## Khi append vượt capacity

```go
t = append(t, 20, 30, 40) // vượt capacity → tạo array mới
t[0] = 999
```

```go
fmt.Println(s) // [1, 2, 10]
fmt.Println(t) // [999, 2, 10, 20, 30, 40]
```

👉 Lúc này `t` **trỏ sang underlying array mới**, hoàn toàn tách biệt.

---

# 📦 4️⃣ Copy – sao chép slice an toàn

Nếu bạn muốn **copy nội dung mà không ảnh hưởng nhau**, hãy dùng `copy()`.

```go
a := []int{1, 2, 3}

b := make([]int, len(a))
copy(b, a)

b[0] = 99
```

```go
fmt.Println(a) // [1, 2, 3]
fmt.Println(b) // [99, 2, 3]
```

👉 `copy(dst, src)` sao chép dữ liệu từ `src` sang `dst` **mà không chia sẻ underlying array**.

---

# 💡 5️⃣ Tóm tắt nhanh

| Operation | Hành vi |
|---|---|
| `slice[a:b]` | Chia sẻ underlying array |
| `append` (chưa vượt capacity) | Dùng lại array cũ |
| `append` (vượt capacity) | Tạo array mới |
| `copy()` | Tạo slice độc lập |

---

# 🧠 6️⃣ Gợi ý nhỏ

✔ Dùng `make([]T, len, cap)` khi bạn muốn **kiểm soát capacity**

✔ Khi thao tác với **slice lớn** (đọc file, xử lý data lớn), việc hiểu `capacity` giúp:

- tránh **reallocation không cần thiết**
- tăng **hiệu năng đáng kể**

✔ Khi **pass slice vào hàm**, nhớ rằng hàm **có thể thay đổi underlying array của bạn**.

---

# ✅ Kết luận

Slice trong Go **rất mạnh nhưng cũng rất dễ gây bug** nếu không hiểu **underlying array**.

Hiểu rõ:

- `len`
- `cap`
- `append`
- `copy`

sẽ giúp bạn:

✔ Tránh bug khó hiểu  
✔ Giảm copy dữ liệu không cần thiết  
✔ Viết code Go **hiệu quả và an toàn hơn**