# Control Structures in Go

![ Control Structures in Go ](https://scontent.fsgn2-9.fna.fbcdn.net/v/t39.30808-6/515279301_24083293667976770_3242780464563980311_n.jpg?_nc_cat=103&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=-dp9NP9n-LEQ7kNvwG6KYK6&_nc_oc=Adlwf2IMAcYqqtiS-bttrrZzdvwwmB9tU1E1Bx_Q50efSUZsGmXqCgPwxjthvIzgtDA&_nc_zt=23&_nc_ht=scontent.fsgn2-9.fna&_nc_gid=njDZtr9XF6rfr1tgoXw4NA&_nc_ss=8&oh=00_AfzS5Zxnd1X1kWbInhr8E5LyxHJjiXNfcmcofI-9Nh7y_A&oe=69B0456B)

Hôm nay mình sẽ quay lại với bài viết dành cho beginner trong Go. Tuy nhiên, có thể các bạn sẽ chưa biết tới **goto** trong Go nên các bạn ở level advance hơn cũng hãy chú ý bài viết này nha.

Trong Go, chúng ta có các **cấu trúc điều khiển** như các **câu lệnh điều kiện** (`if`, `switch`), **vòng lặp** (`for`) và các **lệnh nhảy** (`break`, `continue`, `goto`). Bài viết này sẽ giúp bạn hiểu rõ hơn về các cấu trúc đó.

---

# 1. Câu Lệnh Điều Kiện: if và switch

## 1.1. Câu Lệnh if

Câu lệnh **if** cho phép bạn thực hiện một khối lệnh nào đó khi điều kiện cho trước là đúng. Go còn hỗ trợ **khai báo biến ngay trong phần điều kiện của if**, giúp code gọn gàng và hạn chế phạm vi của biến.

Ví dụ:

```go
package main

import "fmt"

func main() {
    x := 10
    if x > 5 {
        fmt.Println("x lớn hơn 5")
    }
}
```

Trong ví dụ trên, nếu `x > 5` là đúng, chương trình sẽ in ra thông báo tương ứng.

---

## 1.2. Câu Lệnh if-else và else if

Bạn có thể mở rộng `if` bằng cách sử dụng **else** và **else if** để xử lý nhiều trường hợp khác nhau.

Ví dụ:

```go
package main

import "fmt"

func main() {
    x := 3
    if x > 5 {
        fmt.Println("x lớn hơn 5")
    } else if x == 5 {
        fmt.Println("x bằng 5")
    } else {
        fmt.Println("x nhỏ hơn 5")
    }
}
```

---

## 1.3. Câu Lệnh switch

Câu lệnh **switch** trong Go rất linh hoạt và có thể thay thế cho nhiều câu lệnh `if-else if` lồng nhau.

Ngoài ra, cú pháp của **switch trong Go không cần `break` ở cuối mỗi case** (trừ khi bạn muốn dùng `fallthrough`).

Ví dụ:

```go
package main

import "fmt"

func main() {
    day := "Thứ 2"

    switch day {
    case "Thứ 2", "Thứ 3", "Thứ 4", "Thứ 5", "Thứ 6":
        fmt.Println("Ngày làm việc")
    case "Thứ 7", "Chủ Nhật":
        fmt.Println("Cuối tuần")
    default:
        fmt.Println("Không xác định")
    }
}
```

Ở ví dụ trên, nếu `day` là **"Thứ 2" đến "Thứ 6"**, chương trình sẽ in ra **"Ngày làm việc"**. Nếu không, nó sẽ kiểm tra các trường hợp khác và cuối cùng là **default** nếu không có case nào khớp.

---

# 2. Vòng Lặp for

Trong Go, **vòng lặp `for` là cấu trúc lặp duy nhất**, nhưng nó lại rất linh hoạt.

Bạn có thể sử dụng `for` theo:

- kiểu vòng lặp truyền thống
- vòng lặp với điều kiện
- vòng lặp dựa trên `range`

---

## 2.1. Vòng Lặp Truyền Thống

Tương tự như các ngôn ngữ khác, bạn có thể **khởi tạo biến, kiểm tra điều kiện và tăng/giảm biến đếm** trong một vòng lặp `for`.

Ví dụ:

```go
package main

import "fmt"

func main() {
    for i := 0; i < 5; i++ {
        fmt.Println("Giá trị của i:", i)
    }
}
```

---

## 2.2. Vòng Lặp Với Điều Kiện

Bạn cũng có thể viết vòng lặp `for` **chỉ với điều kiện**, tương tự như `while` trong một số ngôn ngữ khác.

Ví dụ:

```go
package main

import "fmt"

func main() {
    i := 0
    for i < 5 {
        fmt.Println("Giá trị của i:", i)
        i++
    }
}
```

---

## 2.3. Vòng Lặp for với range

Khi làm việc với **array, slice, map hoặc string**, bạn có thể sử dụng `range` để lặp qua từng phần tử.

Ví dụ:

```go
package main

import "fmt"

func main() {
    fruits := []string{"Táo", "Chuối", "Cam"}

    for index, fruit := range fruits {
        fmt.Printf("Vị trí %d: %s\n", index, fruit)
    }
}
```

Ở ví dụ trên, `range` trả về **chỉ số và giá trị của từng phần tử** trong slice.

---

# 3. Các Lệnh Nhảy: break, continue và goto

## 3.1. break

Lệnh **break** dùng để **thoát khỏi vòng lặp hoặc switch** khi điều kiện nhất định được đáp ứng.

Ví dụ:

```go
package main

import "fmt"

func main() {
    for i := 0; i < 10; i++ {
        if i == 5 {
            break
        }
        fmt.Println("i =", i)
    }
}
```

Trong trường hợp này, khi `i = 5`, vòng lặp sẽ **kết thúc**.

---

## 3.2. continue

Lệnh **continue** cho phép **bỏ qua phần còn lại của vòng lặp hiện tại** và chuyển sang **lần lặp tiếp theo**.

Ví dụ:

```go
package main

import "fmt"

func main() {
    for i := 0; i < 10; i++ {
        if i%2 == 0 {
            continue
        }
        fmt.Println("i =", i)
    }
}
```

Ở ví dụ trên, **chỉ các số lẻ mới được in ra**.

---

## 3.3. goto

Mặc dù việc sử dụng **goto** thường **không được khuyến khích**, vì có thể làm giảm tính rõ ràng của code, nhưng nó vẫn hữu ích trong một số trường hợp đặc biệt.

Ví dụ:

```go
package main

import "fmt"

func gotofunc(i int) int {
   if i == 0 {
      goto here
   }

   // Ở đây sẽ là code xử lý một thứ gì đó và bạn muốn skip đoạn code này nếu i==0
   // ...
   i += 1

here:
   // Goto sẽ nhảy hẳn vào đây để xử lý bước cuối, nếu ko qua goto thì code cũng chạy qua đoạn này
   // ...
   return i
}

func main() {
   fmt.Println(gotofunc(10)) // Kết quả: 11
   fmt.Println(gotofunc(0))  // Kết quả: 0
}
```

Ở đây, **goto chuyển hướng điều khiển đến nhãn `here`**.

---

# Kết Luận

Các **cấu trúc điều khiển trong Go** được thiết kế **đơn giản nhưng mạnh mẽ**, giúp developer dễ dàng kiểm soát luồng chương trình.

Từ:

- **câu lệnh điều kiện** (`if`, `switch`)
- **vòng lặp linh hoạt** (`for`)
- **các lệnh nhảy** (`break`, `continue`, `goto`)

mỗi cấu trúc đều có vai trò riêng trong việc xây dựng **logic cho chương trình**.

Việc nắm vững các cấu trúc này không chỉ giúp bạn **viết code hiệu quả** mà còn **tăng khả năng đọc hiểu và bảo trì dự án**.

Hãy thực hành và khám phá thêm nhiều tình huống sử dụng khác nhau để trở nên **thành thạo với ngôn ngữ Go!**