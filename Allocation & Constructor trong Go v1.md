# Allocation & Constructor trong Go
![Allocation & Constructor trong Go](https://scontent.fsgn2-3.fna.fbcdn.net/v/t39.30808-6/515400034_24082673261372144_2018544461795545514_n.jpg?_nc_cat=107&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=jqQgLBllt8wQ7kNvwG5lEZK&_nc_oc=AdnseRp9sKfONKmei_N_Hsmt5X4J4wGPj_gbnF3Wkl_xSNmBEiT9za3HBy2wUJa5qqA&_nc_zt=23&_nc_ht=scontent.fsgn2-3.fna&_nc_gid=DpJVAiluCvuR6yXZ8z3qmw&_nc_ss=8&oh=00_AfwFxBcMHG6yaRzgVMnZimI-AEOsMWirCyLVUWjvfAqwiw&oe=69B08B93)


> Tiếp nối bài viết về Pointer: https://www.facebook.com/share/p/16D8cFB3WL/

---

## Garbage Collection & Cấp Phát Bộ Nhớ

Go có cơ chế thu gom rác (garbage collection). Để cấp phát bộ nhớ, Go cung cấp hai từ khóa: `new` và `make`.

| Từ khóa | Chức năng |
|--------|-----------|
| `new` | Chỉ cấp phát bộ nhớ, **không** khởi tạo |
| `make` | Vừa cấp phát vừa khởi tạo |

### Sự Khác Biệt

- `new(T)` → trả về `*T` trỏ đến một giá trị `T` với tất cả các trường được gán giá trị mặc định (**zeroed**)
- `make(T)` → trả về một giá trị `T` đã được khởi tạo
- `make` chỉ được sử dụng với **slice**, **map**, và **channel**

---

## Constructor & Composite Literal

### Cách thông thường (nhiều boilerplate)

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

### Cách tối ưu hơn với Composite Literal

```go
func NewFile(fd int, name string) *File {
    if fd < 0 {
        return nil
    }
    f := File{fd, name, nil, 0}
    return &f

    // return &File{fd, name, nil, 0}
    // return &File{fd: fd, name: name}
}
```

> **Lưu ý:** Nếu một composite literal không chứa bất kỳ trường nào, nó sẽ tạo ra một giá trị mặc định (`zero value`) của kiểu đó.  
> Ví dụ: `new(File)` tương đương với `&File{}`

### Composite Literal với Array, Slice, và Map

```go
ar := [...]string{Enone: "no error", Einval: "invalid argument"}
sl := []string{Enone: "no error", Einval: "invalid argument"}
ma := map[int]string{Enone: "no error", Einval: "invalid argument"}
```

---

## Định Nghĩa Kiểu Dữ Liệu Của Riêng Bạn

```go
package main

import "fmt"

type NameAge struct {
    name string // cả hai trường không được export
    age  int
}

func main() {
    a := new(NameAge)
    a.name = "Kien"
    a.age = 25
    fmt.Printf("%v\n", a) // &{Kien 25}
}
```

---

## Các Trường trong Struct

```go
struct {
    x, y int
    A *[]int
    F func()
}
```

---

## Định Nghĩa & Sử Dụng Phương Thức (Method)

### Hàm nhận kiểu làm tham số

```go
func doSomething1(n1 *NameAge, n2 int) { /* ... */ }
```

### Phương thức hoạt động trực tiếp trên kiểu

```go
func (n1 *NameAge) doSomething2(n2 int) { /* ... */ }
```

Gọi phương thức:

```go
var n *NameAge
n.doSomething2(2)
```

> **Lưu ý:** Nếu `x` là một giá trị có thể lấy địa chỉ (**addressable**) và tập phương thức của `&x` chứa `m`, thì `x.m()` là cách viết tắt của `(&x).m()`.

---

*Tags: #Golang #backend #interviewtips #laptrinh #developer*
