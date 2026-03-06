# Panic và Recover trong Go

Go không có cơ chế exception khi xảy ra error: bạn không thể `throw exception` giống như các ngôn ngữ khác. Thay vào đó, Go sử dụng cơ chế **panic** & **recover**.

---

## Panic

Là built-in function trong Go — dừng luồng điều khiển và bắt đầu quá trình panic.

Khi hàm `F` gọi `panic`:

1. Việc thực thi của `F` sẽ **dừng lại**
2. Các **defer func** trong `F` sẽ được thực hiện bình thường
3. `F` trả về cho hàm gọi nó — và hàm gọi đó cũng hoạt động như một lời gọi đến `panic`
4. Quá trình này tiếp tục **lan lên stack** cho đến khi tất cả các hàm trong goroutine hiện tại đều trả về
5. Lúc đó, **chương trình sẽ bị sập**

Panic có thể được khởi tạo bằng cách:
- Gọi trực tiếp hàm `panic()`
- Các lỗi thời gian chạy (**runtime errors**), ví dụ: truy cập mảng vượt chỉ số cho phép

---

## Recover

Là built-in function trong Go giúp **lấy lại quyền điều khiển** của một goroutine đang trong trạng thái panic.

- `recover` chỉ có ích khi được sử dụng **bên trong defer functions**
- Trong quá trình thực thi bình thường, `recover` trả về `nil` và không có tác dụng
- Nếu goroutine đang panic, gọi `recover` sẽ **bắt giữ giá trị** được truyền vào `panic` và tiếp tục thực thi bình thường

---

## Ví Dụ

```go
package main

import "fmt"

func main() {
    f()
    fmt.Println("Returned normally from f.")
}

func f() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("Recovered in f", r)
        }
    }()
    fmt.Println("Calling g.")
    g(0)
    fmt.Println("Returned normally from g.")
}

func g(i int) {
    if i > 3 {
        fmt.Println("Panicking!")
        panic(fmt.Sprintf("%v", i))
    }
    defer fmt.Println("Defer in g", i)
    fmt.Println("Printing in g", i)
    g(i + 1)
}
```

### Kết Quả

```
Calling g.
Printing in g 0
Printing in g 1
Printing in g 2
Printing in g 3
Panicking!
Defer in g 3
Defer in g 2
Defer in g 1
Defer in g 0
Recovered in f 4
Returned normally from f.
```

---

## Tham Khảo Thêm về Error Handling trong Go

- [Go Defer Simplified with Practical Visuals](https://medium.com/learn-go-programming/go-defer-simplified-7df73b4071d1) — Inanc Gumus
- [5 Gotchas of Defer in Go — Part I](https://medium.com/learn-go-programming/5-gotchas-of-defer-in-go-golang-part-i-f3b698c7e91) — Inanc Gumus
- [5 More Gotchas of Defer in Go — Part II](https://medium.com/learn-go-programming/5-more-gotchas-of-defer-in-go-golang-part-ii-d255c65b5987) — Inanc Gumus

---

*Tags: #Golang #backend #interviewtips #laptrinh #developer*
