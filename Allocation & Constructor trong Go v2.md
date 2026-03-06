# Allocation & Constructor trong Go v2

![Allocation & Constructor trong Go](https://scontent.fsgn2-7.fna.fbcdn.net/v/t39.30808-6/516105724_24082708191368651_7413161885559736265_n.jpg?_nc_cat=108&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=x4awjcTUCaQQ7kNvwHsdN3U&_nc_oc=Adlo37aOGew7BGOEo_lbhSeSPRFvoent6JoYjejl45QNxQtNeJ6teOaMTdm-Uv5-oTg&_nc_zt=23&_nc_ht=scontent.fsgn2-7.fna&_nc_gid=NiV8CRwYrimnstXvhvou9A&_nc_ss=8&oh=00_AfxEMkIM8O37Bt0T_w1xjZD1qIPS-7tRXC4s1hoxEaByHQ&oe=69B09677)
Go cũng có **garbage collection**.

---

## `new` và `make`

Để cấp phát bộ nhớ (allocation), Go có 2 thành phần chính: `new` và `make`.

| | `new` | `make` |
|---|---|---|
| **Chức năng** | Cấp phát bộ nhớ | Khởi tạo |
| **Trả về** | Con trỏ `*T` | Đối tượng kiểu `T` đã khởi tạo |
| **Giá trị** | Zero value | Initialized value |
| **Dùng cho** | Mọi kiểu | Chỉ slice, map, channel |

- `new(T)` → trả về con trỏ `*T` trỏ đến một đối tượng kiểu `T` với các giá trị mặc định (**zero value**)
- `make(T)` → trả về một đối tượng kiểu `T` đã được khởi tạo
- `make` chỉ được sử dụng cho **slices**, **maps** và **channels**

---

## Hàm Tạo (Constructors) & Composite Literals

### Cách thông thường — nhiều mã lặp lại (boilerplate)

```go
func NewFile(fd int, name string) *File {
    if fd < 0 {
        return nil
    }
    f := new(File)
    f.fd = fd
    f.name = name
    f.dirinfo = nil
    f.nepipe = 0
    return f
}
```

### Sử dụng Composite Literals — tối ưn hơn

```go
func NewFile(fd int, name string) *File {
    if fd < 0 {
        return nil
    }
    f := File{fd, name, nil, 0}
    return &f
    // Trả về địa chỉ của biến cục bộ.
    // Bộ nhớ liên quan đến biến này vẫn tồn tại sau khi hàm trả về.

    // return &File{fd, name, nil, 0}
    // return &File{fd: fd, name: name}
}
```

> **Lưu ý:**
> - Nếu một composite literal không chứa trường nào, nó sẽ tạo **zero value** cho kiểu dữ liệu đó.
> - `new(File)` và `&File{}` là **tương đương**.

### Composite Literals với Array, Slice và Map

```go
ar := [...]string{Enone: "no error", Einval: "invalid argument"}
sl := []string{Enone: "no error", Einval: "invalid argument"}
ma := map[int]string{Enone: "no error", Einval: "invalid argument"}
```

Nhãn trường (field labels) là các **chỉ số (indices)** hoặc **khóa của map**.

---

## Định Nghĩa Kiểu Dữ Liệu Của Riêng Bạn

```go
/* defining_own_type.go */
package main

import "fmt"

type NameAge struct {
    name string // cả hai trường không được xuất (non-exported)
    age  int
}

func main() {
    a := new(NameAge)
    a.name = "Emil"
    a.age = 25
    fmt.Printf("%v\n", a) // &{Emil 25}
}
```

---

*Tags: #Golang #backend #interviewtips #laptrinh #developer*
