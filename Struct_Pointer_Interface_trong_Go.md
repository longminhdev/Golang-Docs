# 🏗️ Struct, Pointer & Interface trong Go
### Hướng dẫn dành riêng cho người chuyển từ PHP Laravel sang Go

---

> 💡 **Triết lý Go**: Thay vì dùng `class` như PHP, Go dùng `struct` + `method` + `interface`.  
> Trông khác nhưng khi hiểu rồi thì **mạnh hơn và rõ ràng hơn nhiều**.

---

## Phần 1 – Struct: "Class" của Go

### 1.1 Struct là gì?

Trong PHP bạn có `class` để nhóm dữ liệu lại:

```php
// PHP
class User {
    public string $name;
    public string $email;
    public int $age;
}
```

Trong Go, `struct` làm việc tương tự:

```go
// Go
type User struct {
    Name  string
    Email string
    Age   int
}
```

📌 **Điểm khác biệt quan trọng:**
- Go dùng `type ... struct {}` thay vì `class`
- Tên field **viết hoa** = public (có thể dùng từ package khác)
- Tên field **viết thường** = private (chỉ dùng trong package hiện tại)

---

### 1.2 Tạo và dùng Struct

```php
// PHP
$user = new User();
$user->name = "Nguyen Van A";
$user->email = "a@example.com";
```

```go
// Go - Cách 1: khai báo rồi gán từng field
var user User
user.Name = "Nguyen Van A"
user.Email = "a@example.com"

// Go - Cách 2: khởi tạo ngay (phổ biến hơn)
user := User{
    Name:  "Nguyen Van A",
    Email: "a@example.com",
    Age:   25,
}

// Go - Cách 3: dùng new() - trả về pointer
user := new(User)
user.Name = "Nguyen Van A"
```

---

### 1.3 Nested Struct (Struct lồng nhau)

Ví dụ thực tế: User có Address

```go
type Address struct {
    Street  string
    City    string
    Country string
}

type User struct {
    Name    string
    Email   string
    Age     int
    Address Address // nhúng struct Address vào User
}

// Sử dụng
user := User{
    Name:  "Nguyen Van A",
    Email: "a@example.com",
    Address: Address{
        Street:  "123 Nguyen Hue",
        City:    "Ho Chi Minh",
        Country: "Vietnam",
    },
}

fmt.Println(user.Address.City) // Ho Chi Minh
```

---

## Phần 2 – Method và Receiver: "$this" của Go

### 2.1 Method trong Go

Trong PHP, method nằm bên trong class và có `$this` tự động:

```php
// PHP
class User {
    public string $name;

    public function greet(): string {
        return "Xin chào, tôi là " . $this->name;
    }
}

$user = new User();
$user->name = "An";
echo $user->greet(); // Xin chào, tôi là An
```

Trong Go, method được viết **bên ngoài struct**, và `$this` được viết **tường minh ra ngoài**:

```go
// Go
type User struct {
    Name string
}

// (u User) chính là "$this" - gọi là RECEIVER
func (u User) Greet() string {
    return "Xin chào, tôi là " + u.Name
}

// Sử dụng
user := User{Name: "An"}
fmt.Println(user.Greet()) // Xin chào, tôi là An
```

📌 **Cấu trúc của một method trong Go:**

```
func  (u User)    Greet()   string
 |       |           |         |
func  receiver   tên method  return type

u    = tên bạn tự đặt, thường là 1-2 ký tự viết tắt của struct
User = method này thuộc về struct nào
```

---

### 2.2 Value Receiver vs Pointer Receiver

Đây là điểm **nhiều người hay nhầm nhất** khi mới học Go.

#### Value Receiver `(u User)` — nhận BẢN SAO

```go
type User struct {
    Name string
    Age  int
}

// Value receiver - chỉ ĐỌC, không thay đổi được dữ liệu gốc
func (u User) GetName() string {
    return u.Name
}

func (u User) Birthday() {
    u.Age++ // ❌ Chỉ thay đổi bản sao, User gốc KHÔNG đổi
}

user := User{Name: "An", Age: 25}
user.Birthday()
fmt.Println(user.Age) // vẫn là 25 - không thay đổi!
```

#### Pointer Receiver `(u *User)` — nhận ĐỊA CHỈ GỐC

```go
// Pointer receiver - có thể THAY ĐỔI dữ liệu gốc
func (u *User) Birthday() {
    u.Age++ // ✅ Thay đổi trực tiếp User gốc
}

user := User{Name: "An", Age: 25}
user.Birthday()
fmt.Println(user.Age) // 26 - đã thay đổi!
```

#### So sánh với PHP:

```php
// PHP - truyền value (copy)
function addOneYear($user) {
    $user->age++; // không ảnh hưởng bên ngoài
}

// PHP - truyền reference (địa chỉ gốc)
function addOneYear(&$user) {
    $user->age++; // thay đổi object gốc
}
```

#### Quy tắc đơn giản để nhớ:

| Dùng khi nào | Receiver |
|---|---|
| Chỉ **đọc** dữ liệu (getter) | `(u User)` |
| **Thay đổi** dữ liệu trong struct | `(u *User)` |
| Struct **có kích thước lớn** (tránh copy) | `(u *User)` |
| Làm việc với **database, external service** | `(u *User)` |

---

### 2.3 Ví dụ thực tế: User Service

Đây là cách một service thực tế được viết trong Go:

```go
package main

import "fmt"

type User struct {
    ID    int
    Name  string
    Email string
    Age   int
}

// Getter - dùng value receiver (chỉ đọc)
func (u User) GetInfo() string {
    return fmt.Sprintf("ID: %d | Name: %s | Email: %s", u.ID, u.Name, u.Email)
}

func (u User) IsAdult() bool {
    return u.Age >= 18
}

// Setter - dùng pointer receiver (thay đổi dữ liệu)
func (u *User) UpdateEmail(newEmail string) {
    u.Email = newEmail
}

func (u *User) Birthday() {
    u.Age++
}

func main() {
    user := User{
        ID:    1,
        Name:  "Nguyen Van A",
        Email: "a@example.com",
        Age:   17,
    }

    fmt.Println(user.GetInfo())
    fmt.Println("Đã trưởng thành:", user.IsAdult()) // false

    user.Birthday()
    fmt.Println("Đã trưởng thành:", user.IsAdult()) // true

    user.UpdateEmail("new_email@example.com")
    fmt.Println(user.GetInfo())
}
```

---

## Phần 3 – Pointer: Nắm Rõ Để Không Bị Lạc

### 3.1 Pointer là gì?

Hãy tưởng tượng bộ nhớ máy tính như dãy nhà có số nhà:

```
Địa chỉ:  0x001   0x002   0x003
Giá trị:  "An"    25      ...
```

- **Value** = chính cái giá trị ("An", 25)
- **Pointer** = địa chỉ của ngôi nhà (0x001)

```go
name := "An"        // biến thường - lưu giá trị
ptr := &name        // pointer - lưu ĐỊA CHỈ của name

fmt.Println(name)   // An        - giá trị
fmt.Println(ptr)    // 0xc000...  - địa chỉ
fmt.Println(*ptr)   // An        - giá trị tại địa chỉ đó (dereference)
```

📌 **Hai ký hiệu quan trọng:**
- `&` = lấy địa chỉ của biến
- `*` = lấy giá trị tại địa chỉ đó

---

### 3.2 Pointer với Struct

```go
type Product struct {
    Name  string
    Price float64
    Stock int
}

// Không dùng pointer - nhận bản sao
func printProduct(p Product) {
    fmt.Printf("%s: %.2f\n", p.Name, p.Price)
}

// Dùng pointer - nhận địa chỉ gốc
func applyDiscount(p *Product, percent float64) {
    p.Price = p.Price * (1 - percent/100)
}

func main() {
    product := Product{
        Name:  "Laptop",
        Price: 20000000,
        Stock: 10,
    }

    printProduct(product)                // Laptop: 20000000.00
    applyDiscount(&product, 10)          // giảm 10%
    printProduct(product)                // Laptop: 18000000.00
}
```

---

### 3.3 Nil Pointer - Lỗi hay gặp nhất

```go
var user *User // pointer chưa trỏ đến đâu = nil

// ❌ LỖI: nil pointer dereference - chương trình crash!
fmt.Println(user.Name)

// ✅ ĐÚNG: luôn kiểm tra nil trước
if user != nil {
    fmt.Println(user.Name)
}
```

Trong thực tế backend, bạn hay gặp pattern này:

```go
func FindUser(id int) *User {
    // Tìm trong database...
    // Nếu không tìm thấy, trả về nil
    if id <= 0 {
        return nil
    }

    return &User{ID: id, Name: "An"}
}

user := FindUser(1)
if user == nil {
    fmt.Println("Không tìm thấy user")
    return
}
fmt.Println(user.Name)
```

---

## Phần 4 – Interface: "Contract" Thay Thế Cho Inheritance

### 4.1 Interface là gì?

Trong PHP Laravel, bạn dùng `interface` + `implements`:

```php
// PHP
interface Notifiable {
    public function sendNotification(string $message): void;
}

class User implements Notifiable {
    public function sendNotification(string $message): void {
        echo "Gửi email: " . $message;
    }
}
```

Trong Go, interface hoạt động **tự động** — không cần `implements`:

```go
// Go
type Notifiable interface {
    SendNotification(message string)
}

type User struct {
    Name  string
    Email string
}

// User TỰ ĐỘNG implement Notifiable
// vì nó có đủ method mà interface yêu cầu
func (u User) SendNotification(message string) {
    fmt.Printf("Gửi email đến %s: %s\n", u.Email, message)
}
```

📌 **Triết lý của Go:** *"Nếu nó đi như vịt và kêu như vịt — thì nó là vịt"*  
Struct nào có đủ method của interface → tự động là "loại" đó, không cần khai báo.

---

### 4.2 Tại sao Interface lại quan trọng trong Backend?

Đây là ví dụ **thực tế nhất** — pattern Repository trong Go, rất giống Laravel:

```go
// Bước 1: Định nghĩa interface (giống contract trong Laravel)
type UserRepository interface {
    FindByID(id int) (*User, error)
    Save(user *User) error
    Delete(id int) error
}

// Bước 2: Implement cho MySQL
type MySQLUserRepository struct {
    // db connection...
}

func (r *MySQLUserRepository) FindByID(id int) (*User, error) {
    // query MySQL...
    return &User{ID: id, Name: "An"}, nil
}

func (r *MySQLUserRepository) Save(user *User) error {
    // insert/update MySQL...
    return nil
}

func (r *MySQLUserRepository) Delete(id int) error {
    // delete MySQL...
    return nil
}

// Bước 3: Service chỉ biết interface, không biết MySQL hay Postgres
type UserService struct {
    repo UserRepository // dùng interface, không dùng MySQLUserRepository
}

func NewUserService(repo UserRepository) *UserService {
    return &UserService{repo: repo}
}

func (s *UserService) GetUser(id int) (*User, error) {
    return s.repo.FindByID(id)
}
```

**Lợi ích:** Sau này muốn đổi MySQL sang Postgres, chỉ cần viết `PostgresUserRepository` implement đúng interface là xong — **không cần đổi Service**.

---

### 4.3 Interface cho Testing (Mock)

Đây là lý do lớn nhất tại sao Go developer yêu interface:

```go
// Mock repository cho testing - không cần database thật
type MockUserRepository struct {
    users map[int]*User
}

func (m *MockUserRepository) FindByID(id int) (*User, error) {
    user, ok := m.users[id]
    if !ok {
        return nil, fmt.Errorf("user %d not found", id)
    }
    return user, nil
}

func (m *MockUserRepository) Save(user *User) error {
    m.users[user.ID] = user
    return nil
}

func (m *MockUserRepository) Delete(id int) error {
    delete(m.users, id)
    return nil
}

// Test service mà không cần MySQL thật
func TestGetUser(t *testing.T) {
    mockRepo := &MockUserRepository{
        users: map[int]*User{
            1: {ID: 1, Name: "An", Email: "an@example.com"},
        },
    }

    service := NewUserService(mockRepo) // inject mock thay vì MySQL
    user, err := service.GetUser(1)

    if err != nil {
        t.Fatal("Expected no error")
    }
    if user.Name != "An" {
        t.Fatalf("Expected An, got %s", user.Name)
    }
}
```

---

### 4.4 Interface nhỏ — Triết lý của Go

Go khuyến khích interface **càng nhỏ càng tốt**:

```go
// ❌ Interface quá to - khó implement, khó mock
type UserManager interface {
    FindByID(id int) (*User, error)
    FindByEmail(email string) (*User, error)
    Save(user *User) error
    Delete(id int) error
    SendEmail(user *User, msg string) error
    GenerateReport() string
    // ... 20 methods nữa
}

// ✅ Interface nhỏ, tập trung một việc
type UserFinder interface {
    FindByID(id int) (*User, error)
}

type UserWriter interface {
    Save(user *User) error
    Delete(id int) error
}

// Ghép lại khi cần
type UserRepository interface {
    UserFinder
    UserWriter
}
```

---

## Phần 5 – Kết Hợp Tất Cả: Ví Dụ Thực Tế Backend

Đây là một mini service hoàn chỉnh kết hợp Struct + Pointer + Interface:

```go
package main

import (
    "errors"
    "fmt"
)

// ===== MODELS =====

type Product struct {
    ID    int
    Name  string
    Price float64
    Stock int
}

func (p *Product) ApplyDiscount(percent float64) {
    p.Price = p.Price * (1 - percent/100)
}

func (p Product) IsAvailable() bool {
    return p.Stock > 0
}

// ===== REPOSITORY INTERFACE =====

type ProductRepository interface {
    FindByID(id int) (*Product, error)
    Save(product *Product) error
    ListAll() ([]*Product, error)
}

// ===== IN-MEMORY IMPLEMENTATION (dùng cho dev/test) =====

type InMemoryProductRepository struct {
    products map[int]*Product
    nextID   int
}

func NewInMemoryProductRepository() *InMemoryProductRepository {
    return &InMemoryProductRepository{
        products: make(map[int]*Product),
        nextID:   1,
    }
}

func (r *InMemoryProductRepository) FindByID(id int) (*Product, error) {
    product, ok := r.products[id]
    if !ok {
        return nil, fmt.Errorf("product %d not found", id)
    }
    return product, nil
}

func (r *InMemoryProductRepository) Save(product *Product) error {
    if product.ID == 0 {
        product.ID = r.nextID
        r.nextID++
    }
    r.products[product.ID] = product
    return nil
}

func (r *InMemoryProductRepository) ListAll() ([]*Product, error) {
    list := make([]*Product, 0, len(r.products))
    for _, p := range r.products {
        list = append(list, p)
    }
    return list, nil
}

// ===== SERVICE =====

type ProductService struct {
    repo ProductRepository
}

func NewProductService(repo ProductRepository) *ProductService {
    return &ProductService{repo: repo}
}

func (s *ProductService) CreateProduct(name string, price float64, stock int) (*Product, error) {
    if name == "" {
        return nil, errors.New("tên sản phẩm không được trống")
    }
    if price <= 0 {
        return nil, errors.New("giá phải lớn hơn 0")
    }

    product := &Product{
        Name:  name,
        Price: price,
        Stock: stock,
    }

    err := s.repo.Save(product)
    if err != nil {
        return nil, fmt.Errorf("lưu sản phẩm thất bại: %w", err)
    }

    return product, nil
}

func (s *ProductService) ApplySaleDiscount(productID int, percent float64) error {
    product, err := s.repo.FindByID(productID)
    if err != nil {
        return fmt.Errorf("không tìm thấy sản phẩm: %w", err)
    }

    product.ApplyDiscount(percent)

    return s.repo.Save(product)
}

func (s *ProductService) GetAvailableProducts() ([]*Product, error) {
    all, err := s.repo.ListAll()
    if err != nil {
        return nil, err
    }

    available := make([]*Product, 0)
    for _, p := range all {
        if p.IsAvailable() {
            available = append(available, p)
        }
    }

    return available, nil
}

// ===== MAIN =====

func main() {
    // Khởi tạo repository và service
    repo := NewInMemoryProductRepository()
    service := NewProductService(repo)

    // Tạo sản phẩm
    laptop, err := service.CreateProduct("Laptop Dell", 25000000, 5)
    if err != nil {
        fmt.Println("Lỗi:", err)
        return
    }
    fmt.Printf("Đã tạo: %s - %.0f VND\n", laptop.Name, laptop.Price)

    phone, _ := service.CreateProduct("iPhone 15", 30000000, 0)
    fmt.Printf("Đã tạo: %s - %.0f VND\n", phone.Name, phone.Price)

    // Giảm giá laptop 15%
    err = service.ApplySaleDiscount(laptop.ID, 15)
    if err != nil {
        fmt.Println("Lỗi:", err)
        return
    }

    // Lấy danh sách sản phẩm còn hàng
    available, _ := service.GetAvailableProducts()
    fmt.Println("\nSản phẩm còn hàng:")
    for _, p := range available {
        fmt.Printf("  - %s: %.0f VND (stock: %d)\n", p.Name, p.Price, p.Stock)
    }
}

// Output:
// Đã tạo: Laptop Dell - 25000000 VND
// Đã tạo: iPhone 15 - 30000000 VND
//
// Sản phẩm còn hàng:
//   - Laptop Dell: 21250000 VND (stock: 5)
```

---

## Tóm Tắt Nhanh

### Struct
```go
type User struct {
    Name string  // public
    age  int     // private
}
```

### Method
```go
func (u User) GetName() string { ... }   // value receiver - chỉ đọc
func (u *User) SetName(s string) { ... } // pointer receiver - thay đổi
```

### Pointer
```go
user := User{Name: "An"}
ptr := &user    // lấy địa chỉ
fmt.Println(*ptr) // lấy giá trị từ địa chỉ
```

### Interface
```go
type Stringer interface {
    String() string
}
// Struct nào có method String() → tự động implement Stringer
```

---

## So Sánh PHP Laravel vs Go

| Concept | PHP Laravel | Go |
|---|---|---|
| Class | `class User {}` | `type User struct {}` |
| Method | `public function greet()` | `func (u User) Greet()` |
| `$this` | tự động | viết rõ là receiver `u` |
| Thay đổi object | mặc định | cần `*` (pointer receiver) |
| Interface | `implements` bắt buộc | tự động nếu đủ method |
| Constructor | `new User()` | `User{}` hoặc `NewUser()` |
| DI Container | Laravel tự lo | tự wire bằng tay |

---

> 🎯 **Lời khuyên**: Khi mới học, cứ nhớ đơn giản:
> - `struct` = `class` nhưng chỉ chứa data
> - `method` với receiver = function trong class
> - `*` khi cần thay đổi, không có `*` khi chỉ đọc
> - `interface` = contract, Go tự ghép không cần `implements`
