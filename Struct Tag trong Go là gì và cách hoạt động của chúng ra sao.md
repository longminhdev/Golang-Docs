# Struct Tag trong Go là gì và cách hoạt động của chúng ra sao?

![Struct Tag Golang](https://scontent.fsgn2-7.fna.fbcdn.net/v/t39.30808-6/515250928_24083649481274522_2612062154735720287_n.jpg?stp=dst-jpg_s960x960_tt6&_nc_cat=100&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=F6mM7ZT3hKMQ7kNvwGcGUxF&_nc_oc=AdmlCREmiMJfx1_aU23cIrPcVJgjoGhBFymFs2mbsKTZ906LWmLhhvXPMiyDMSklNS0&_nc_zt=23&_nc_ht=scontent.fsgn2-7.fna&_nc_gid=gxZdKGX5yTeFvk_SolWTLg&_nc_ss=8&oh=00_AfyuA799W1NlRE8VPwuA7oDBq9IflMZceHA-rYPBWcmgaA&oe=69B0673A)

Trong Go, **tag (thẻ)** là một dạng **metadata** được gán vào các trường của `struct`.  
Chúng chủ yếu được sử dụng cho mục đích **encode, decode, validate** và nhiều quá trình xử lý khác.

---

# 1. Cú pháp của Struct Tag

Struct tag được định nghĩa dưới dạng **chuỗi ký tự trong dấu backtick (`)** ngay sau mỗi trường của struct:

```go
type User struct {
    Name  string `json:"name"`
    Age   int    `json:"age,omitempty"`
    Email string `json:"email" validate:"email"`
}
```

---

# 2. Cách hoạt động của Struct Tag

Struct tag cung cấp **thông tin bổ sung** mà ta có thể truy xuất tại **runtime** bằng cách sử dụng gói `reflect`.

### Cặp Key-Value

Định dạng chung:

```
key:"value"
```

Một field có thể có **nhiều tag** và được phân tách bằng **dấu cách**.

### Các trường hợp sử dụng phổ biến

- Encode/Decode JSON  
  ```
  json:"tên_trường"
  ```

- Xác thực dữ liệu  
  ```
  validate:"quy_tắc"
  ```

- Mapping CSDL (ORM)  
  ```
  gorm:"column:tên_cột"
  ```

- Bind dữ liệu từ form  
  ```
  form:"tên_trường"
  ```

---

# 3. Truy xuất Struct Tag tại runtime

Ta có thể lấy thông tin tag bằng gói `reflect`.

```go
package main

import (
	"fmt"
	"reflect"
)

type User struct {
	Name  string `json:"name" validate:"required"`
	Age   int    `json:"age" validate:"min=18"`
	Email string `json:"email" validate:"email"`
}

func main() {
	u := User{}
	t := reflect.TypeOf(u)

	for i := 0; i < t.NumField(); i++ {
		field := t.Field(i)
		fmt.Printf("Trường: %s, JSON Tag: %s, Validate Tag: %s\n",
			field.Name, field.Tag.Get("json"), field.Tag.Get("validate"))
	}
}
```

---

# 4. Một số ứng dụng phổ biến của Struct Tag

## a) Encode/Decode JSON

Package `encoding/json` sử dụng struct tag để **map dữ liệu JSON**.

```go
package main

import (
	"encoding/json"
	"fmt"
)

type User struct {
	Name  string `json:"name"`
	Age   int    `json:"age,omitempty"`
	Email string `json:"email"`
}

func main() {
	user := User{Name: "Alice", Age: 0, Email: "alice@example.com"}
	jsonData, _ := json.Marshal(user)
	fmt.Println(string(jsonData))
}
```

Output:

```
{"name":"Alice","email":"alice@example.com"}
```

### Một số option phổ biến

**omitempty**

Bỏ qua field nếu giá trị là:

- `0`
- `""`
- `nil`

**json:"-"**

Bỏ qua field khi encode JSON.

---

## b) Validate dữ liệu với go-playground/validator

Bạn có thể định nghĩa **quy tắc validate trực tiếp trong struct tag**.

```go
package main

import (
	"fmt"
	"github.com/go-playground/validator/v10"
)

type User struct {
	Name  string `validate:"required"`
	Age   int    `validate:"min=18"`
	Email string `validate:"required,email"`
}

func main() {
	user := User{Name: "", Age: 16, Email: "invalid-email"}
	v := validator.New()
	err := v.Struct(user)

	if err != nil {
		fmt.Println("Lỗi xác thực:", err)
	} else {
		fmt.Println("Dữ liệu hợp lệ")
	}
}
```

---

# 5. Kết luận

**Struct tag** trong Go là một tính năng rất mạnh mẽ, thường được sử dụng để:

- Encode/Decode JSON
- Validate dữ liệu
- Map cơ sở dữ liệu qua ORM
- Bind dữ liệu từ request/form

Các tag này có thể được **truy xuất tại runtime bằng package `reflect`** và được sử dụng rộng rãi trong các thư viện như:

- `encoding/json`
- `go-playground/validator`
- ORM như `gorm`

Nhờ đó, struct tag giúp code **linh hoạt, dễ mở rộng và dễ tích hợp với nhiều framework backend**.

---

#ebvn #Golang #backend #interviewtips #laptrinh #developer