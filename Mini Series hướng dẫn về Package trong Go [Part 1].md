# Mini Series hướng dẫn về Package trong Go [Part 1]

![Package Golang](https://scontent.fsgn2-7.fna.fbcdn.net/v/t39.30808-6/514687254_24082756054697198_5409659795560895085_n.jpg?_nc_cat=100&ccb=1-7&_nc_sid=e06c5d&_nc_ohc=FWF299yrptcQ7kNvwGDvJ6V&_nc_oc=Adkm-KcQCFWI03hwVYTRDEDdPtjP5YRYMn-_4J0AgCCzXBbiexTFlQj6QrsFpLPugKk&_nc_zt=23&_nc_ht=scontent.fsgn2-7.fna&_nc_gid=cVdPB9nTToJlXniJyFw5zg&_nc_ss=8&oh=00_AfwmiuxeyhcTgUE_CsWKZ4DXxqtNuj2ZgAU7PXDvo-RkCQ&oe=69B098EF)

# Package là gì?

Một **package** là tập hợp các **hàm (functions)** và **dữ liệu (data)** có liên quan với nhau.

---

# Quy ước đặt tên package

- Tên package thường sử dụng **các ký tự viết thường**.
- **Tên file không nhất thiết phải trùng với tên package**.

Ví dụ:

```go
package mathops

func Even(i int) bool { // bắt đầu bằng chữ cái viết hoa -> được xuất ra ngoài
    return i%2 == 0
}

func odd(i int) bool { // bắt đầu bằng chữ cái viết thường -> chỉ dùng trong package
    return i%2 == 1
}
```

Trong Go:

- **Tên bắt đầu bằng chữ cái viết hoa → exported (public)**  
- **Tên bắt đầu bằng chữ cái viết thường → chỉ dùng trong package (private)**

---

# Xây dựng package

### Tạo thư mục

```bash
mkdir $GOPATH/src/even
```

### Copy file source

```bash
cp even.go $GOPATH/src/even
```

### Build package

```bash
go build
```

### Cài đặt package

```bash
go install
```

Sau đó bạn có thể sử dụng package này trong chương trình của mình:

```go
import "even"
```

---

# Các định danh (Identifiers)

### Quy ước trong Go

- Sử dụng **CamelCase**
- Không dùng dấu gạch dưới `_` trong tên nhiều từ

Ví dụ:

```
calculateTotalPrice
UserService
HttpClient
```

---

# Ghi đè tên package mặc định

Bạn có thể đặt **alias** cho package khi import:

```go
import bar "bytes"
```

Khi đó bạn có thể sử dụng:

```go
bar.NewBuffer()
```

---

# Quy ước đặt tên package

Tên package thường là **tên thư mục chứa mã nguồn**.

Ví dụ:

```
src/compress/gzip
```

Import:

```go
import "compress/gzip"
```

Tên package:

```
gzip
```

---

# Tránh lặp lại (Stuttering)

Không nên lặp lại tên package trong tên hàm.

Ví dụ trong package:

```
container/ring
```

❌ Không nên:

```go
func NewRing()
```

✅ Nên:

```go
func New()
```

Khi sử dụng:

```go
ring.New()
```

Code sẽ **ngắn gọn và rõ ràng hơn**.

---

Phần tiếp theo sẽ nói về:

- Documenting Package
- Package Scope
- init() function
- Thứ tự khởi tạo package

#golang #backend #developer #programming