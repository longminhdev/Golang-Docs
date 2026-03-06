# 🛡️ Error Handling trong Go
### Từ cơ bản đến Expert — Dành cho PHP Laravel developer chuyển sang Go

---

> 💡 **Triết lý Go**: Không có `try/catch`, không có Exception. Lỗi chỉ là một **giá trị bình thường** được trả về từ hàm — bạn phải xử lý nó một cách tường minh.

---

## Mục lục

1. [Tại sao Go không dùng Exception?](#1-tại-sao-go-không-dùng-exception)
2. [Multiple Return Values — Nền tảng của Error Handling](#2-multiple-return-values)
3. [Ba cách tạo Error](#3-ba-cách-tạo-error)
4. [errors.Is() và errors.As()](#4-errorsis-và-errorsas)
5. [Error Wrapping — Thêm ngữ cảnh cho lỗi](#5-error-wrapping)
6. [Custom Error Type — Lỗi có cấu trúc](#6-custom-error-type)
7. [Panic và Recover](#7-panic-và-recover)
8. [Pattern thực tế trong REST API](#8-pattern-thực-tế-trong-rest-api)
9. [Checklist tổng kết](#9-checklist-tổng-kết)

---

## 1. Tại sao Go không dùng Exception?

Trong **PHP Laravel**, khi có lỗi bạn thường làm:

```php
// PHP — Exception có thể bị quên xử lý
function findUser($id): User
{
    return User::findOrFail($id); // throw ModelNotFoundException nếu không có
}

try {
    $user = findUser(999);
    echo $user->name;
} catch (ModelNotFoundException $e) {
    return response()->json(['error' => 'Not found'], 404);
}
// Nếu quên try/catch → Laravel bắt và trả 500
// Nhưng bạn không biết hàm nào có thể throw
```

Vấn đề với exception:
- **Ẩn**: không nhìn vào signature hàm mà biết nó có thể lỗi không
- **Dễ quên**: quên `try/catch` → crash bất ngờ
- **Framework dependency**: phụ thuộc vào Laravel để bắt lỗi

**Go giải quyết bằng cách trả lỗi như một giá trị bình thường:**

```go
// Go — Lỗi tường minh ngay trong signature hàm
func FindUser(id int) (*User, error) {
    // Ai gọi hàm này ĐỀU biết nó có thể lỗi
    // và BẮT BUỘC phải xử lý
}

user, err := FindUser(999)
if err != nil {
    return nil, err // phải xử lý, không thể quên
}
fmt.Println(user.Name)
```

| | PHP Laravel | Go |
|---|---|---|
| Cơ chế | Exception + try/catch | Return value |
| Có thể quên xử lý? | ✅ Có thể quên | ❌ Compiler cảnh báo |
| Nhìn signature biết có lỗi không? | ❌ Không | ✅ Có |
| Phụ thuộc framework? | ✅ Có | ❌ Không |

---

## 2. Multiple Return Values

Đây là tính năng cốt lõi cho phép Go trả về cả kết quả lẫn lỗi cùng lúc.

### Cấu trúc chuẩn

```go
// Quy ước: error luôn là giá trị CUỐI CÙNG
func TênHàm(params...) (KiểuGiáTrị, error) {
    if có_lỗi {
        return zero_value, errors.New("mô tả lỗi")
    }
    return giá_trị, nil // nil = không có lỗi
}
```

### Ví dụ thực tế

```go
package main

import (
    "errors"
    "fmt"
)

func Chia(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("không thể chia cho 0")
    }
    return a / b, nil
}

func GetFullName(firstName, lastName string) (string, error) {
    if firstName == "" {
        return "", errors.New("firstName không được trống")
    }
    if lastName == "" {
        return "", errors.New("lastName không được trống")
    }
    return firstName + " " + lastName, nil
}

func main() {
    // Nhận 2 giá trị — LUÔN check err trước
    result, err := Chia(10, 2)
    if err != nil {
        fmt.Println("Lỗi:", err)
        return
    }
    fmt.Println("Kết quả:", result) // 5

    // Trường hợp lỗi
    _, err = Chia(10, 0)
    if err != nil {
        fmt.Println("Lỗi:", err) // không thể chia cho 0
    }
}
```

### Blank identifier `_` — bỏ qua giá trị

```go
// Chỉ quan tâm đến error, không cần giá trị trả về
_, err := SaveUser(user)
if err != nil {
    return err
}

// ❌ NGUY HIỂM — bỏ qua hoàn toàn error
user, _ := GetUser(id) // đừng bao giờ làm thế này trong production!
```

> ⚠️ **Cảnh báo**: Dùng `_` để bỏ qua error là một trong những lỗi nguy hiểm nhất trong Go. Chỉ làm vậy khi bạn 100% chắc chắn hàm đó không bao giờ lỗi.

### Named return values — trả về có tên

```go
// Đặt tên cho giá trị trả về — hữu ích khi hàm phức tạp
func ParseUser(data []byte) (user *User, err error) {
    // có thể dùng return trống — tự trả về user và err
    if len(data) == 0 {
        err = errors.New("data trống")
        return // tương đương: return nil, err
    }

    user = &User{}
    // parse...
    return // tương đương: return user, nil
}
```

---

## 3. Ba cách tạo Error

### Cách 1: `errors.New()` — Lỗi đơn giản, thông điệp cố định

```go
import "errors"

// ✅ Best practice: khai báo error như package-level variable
// Giúp so sánh chính xác bằng errors.Is() sau này
var (
    ErrNotFound      = errors.New("không tìm thấy")
    ErrInvalidInput  = errors.New("dữ liệu đầu vào không hợp lệ")
    ErrUnauthorized  = errors.New("không có quyền truy cập")
    ErrAlreadyExists = errors.New("đã tồn tại")
)

func GetProduct(id int) (*Product, error) {
    if id <= 0 {
        return nil, ErrInvalidInput
    }
    product, found := db[id]
    if !found {
        return nil, ErrNotFound
    }
    return product, nil
}

// Sử dụng
product, err := GetProduct(-1)
if err != nil {
    if errors.Is(err, ErrNotFound) {
        fmt.Println("Product không tồn tại")
    } else if errors.Is(err, ErrInvalidInput) {
        fmt.Println("ID không hợp lệ")
    }
}
```

### Cách 2: `fmt.Errorf()` — Lỗi có ngữ cảnh động

```go
import "fmt"

func GetOrder(userID, orderID int) (*Order, error) {
    user, err := GetUser(userID)
    if err != nil {
        // Thêm context: biết lỗi xảy ra ở đâu, với tham số nào
        return nil, fmt.Errorf("GetOrder: lấy user(id=%d) thất bại: %w", userID, err)
    }

    order, err := findOrder(orderID)
    if err != nil {
        return nil, fmt.Errorf("GetOrder: lấy order(id=%d) thất bại: %w", orderID, err)
    }

    return order, nil
}

// Khi in ra lỗi, bạn sẽ thấy toàn bộ chuỗi context:
// GetOrder: lấy user(id=1) thất bại: không tìm thấy
```

> 📌 **Dấu `%w` vs `%v`**:
> - `%w` = **wrap** error → có thể dùng `errors.Is()` / `errors.As()` để unwrap
> - `%v` = **format** thành string → mất đi lỗi gốc, không unwrap được

```go
// Minh họa sự khác biệt
err := ErrNotFound

wrappedW := fmt.Errorf("context: %w", err)
wrappedV := fmt.Errorf("context: %v", err)

fmt.Println(errors.Is(wrappedW, ErrNotFound)) // true  ✅
fmt.Println(errors.Is(wrappedV, ErrNotFound)) // false ❌
```

### Cách 3: Custom Struct Error — Lỗi có cấu trúc cho Production

```go
// Định nghĩa custom error với đầy đủ thông tin
type AppError struct {
    Code    string // mã lỗi cho client: "USER_NOT_FOUND"
    Message string // thông điệp thân thiện cho user
    Status  int    // HTTP status code: 404, 400, 500...
    Err     error  // lỗi gốc để debug (không trả về client)
}

// Implement interface error — BẮT BUỘC phải có method này
func (e *AppError) Error() string {
    return fmt.Sprintf("[%s] %s", e.Code, e.Message)
}

// Implement Unwrap — để dùng với errors.Is() / errors.As()
func (e *AppError) Unwrap() error {
    return e.Err
}

// ========= Các helper function tạo lỗi nhanh =========

func NewNotFoundError(resource string, id int) *AppError {
    return &AppError{
        Code:    "NOT_FOUND",
        Message: fmt.Sprintf("%s với id=%d không tồn tại", resource, id),
        Status:  404,
    }
}

func NewValidationError(field, reason string) *AppError {
    return &AppError{
        Code:    "VALIDATION_ERROR",
        Message: fmt.Sprintf("Field '%s': %s", field, reason),
        Status:  400,
    }
}

func NewUnauthorizedError(reason string) *AppError {
    return &AppError{
        Code:    "UNAUTHORIZED",
        Message: reason,
        Status:  401,
    }
}

func NewInternalError(err error) *AppError {
    return &AppError{
        Code:    "INTERNAL_ERROR",
        Message: "Đã xảy ra lỗi, vui lòng thử lại",
        Status:  500,
        Err:     err, // giữ lại lỗi gốc để log, KHÔNG trả về client
    }
}

// ========= Sử dụng =========

func GetUser(id int) (*User, error) {
    if id <= 0 {
        return nil, NewValidationError("id", "phải lớn hơn 0")
    }

    user, err := db.FindUser(id)
    if err == sql.ErrNoRows {
        return nil, NewNotFoundError("User", id)
    }
    if err != nil {
        return nil, NewInternalError(err)
    }

    return user, nil
}
```

---

## 4. errors.Is() và errors.As()

### `errors.Is()` — So sánh error xuyên qua các lớp wrap

```go
var ErrNotFound = errors.New("not found")

// Lỗi đã bị wrap 2 lớp
err := fmt.Errorf("service: %w", fmt.Errorf("repo: %w", ErrNotFound))

// ✅ errors.Is xuyên qua TẤT CẢ các lớp wrap
fmt.Println(errors.Is(err, ErrNotFound)) // true

// ❌ So sánh trực tiếp KHÔNG hoạt động với wrapped error
fmt.Println(err == ErrNotFound) // false
```

**Khi nào dùng `errors.Is()`?**

```go
user, err := GetUser(id)
if err != nil {
    switch {
    case errors.Is(err, ErrNotFound):
        c.JSON(404, gin.H{"error": "User không tồn tại"})
    case errors.Is(err, ErrUnauthorized):
        c.JSON(401, gin.H{"error": "Không có quyền"})
    default:
        c.JSON(500, gin.H{"error": "Lỗi server"})
    }
    return
}
```

### `errors.As()` — Lấy ra custom error type để dùng các field

```go
user, err := GetUser(id)
if err != nil {
    var appErr *AppError

    // errors.As tìm kiếm AppError trong toàn bộ chuỗi wrap
    // và gán vào biến appErr nếu tìm thấy
    if errors.As(err, &appErr) {
        // Giờ có thể dùng các field của AppError
        c.JSON(appErr.Status, gin.H{
            "code":    appErr.Code,
            "message": appErr.Message,
        })
        return
    }

    // Không phải AppError → lỗi không mong đợi
    c.JSON(500, gin.H{"error": "Lỗi server"})
    return
}
```

### Bảng so sánh

| Hàm | Dùng khi nào | Ví dụ |
|---|---|---|
| `errors.Is(err, target)` | So sánh error với một giá trị cụ thể | `errors.Is(err, ErrNotFound)` |
| `errors.As(err, &target)` | Lấy ra custom error để dùng field của nó | `errors.As(err, &appErr)` |
| `err != nil` | Kiểm tra đơn giản có lỗi không | `if err != nil { ... }` |
| `err == target` | ❌ Tránh dùng, không hoạt động với wrapped error | Không nên dùng |

---

## 5. Error Wrapping

Trong hệ thống backend nhiều tầng, lỗi đi qua: `Repository → Service → Handler`. Mỗi tầng nên **thêm ngữ cảnh** vào lỗi.

### Nguyên tắc wrap error

```
Repository  → trả lỗi thô (từ DB, network...)
Service     → wrap thêm business context
Handler     → xử lý, quyết định HTTP status
```

### Ví dụ đầy đủ

```go
// ===== Repository =====
func (r *UserRepo) FindByID(id int) (*User, error) {
    var user User
    err := r.db.QueryRow("SELECT * FROM users WHERE id=$1", id).Scan(&user)

    if err == sql.ErrNoRows {
        // Đổi DB error thành domain error
        return nil, ErrNotFound
    }
    if err != nil {
        // Wrap với context
        return nil, fmt.Errorf("UserRepo.FindByID(id=%d): %w", id, err)
    }
    return &user, nil
}

// ===== Service =====
func (s *UserService) GetUser(id int) (*User, error) {
    if id <= 0 {
        return nil, NewValidationError("id", "phải lớn hơn 0")
    }

    user, err := s.repo.FindByID(id)
    if err != nil {
        // Wrap thêm service context
        return nil, fmt.Errorf("UserService.GetUser: %w", err)
    }
    return user, nil
}

// ===== Handler =====
func (h *UserHandler) GetUser(c *gin.Context) {
    id, _ := strconv.Atoi(c.Param("id"))

    user, err := h.service.GetUser(id)
    if err != nil {
        // Xử lý lỗi ở tầng cao nhất
        var appErr *AppError
        if errors.As(err, &appErr) {
            c.JSON(appErr.Status, gin.H{
                "code":    appErr.Code,
                "message": appErr.Message,
            })
            return
        }

        if errors.Is(err, ErrNotFound) {
            c.JSON(404, gin.H{"error": "User không tồn tại"})
            return
        }

        // Log lỗi không mong đợi — chỉ log ở đây, không log ở tầng dưới
        log.Printf("GetUser error: %v", err)
        c.JSON(500, gin.H{"error": "Lỗi server"})
        return
    }

    c.JSON(200, user)
}
```

> 📌 **Quy tắc vàng**: Chỉ **log error ở tầng cao nhất** (thường là Handler). Nếu log ở mọi tầng → log bị trùng lặp, khó đọc.

---

## 6. Custom Error Type

### Pattern hoàn chỉnh cho một dự án thực tế

```go
// errors/app_error.go
package errors

import (
    "errors"
    "fmt"
    "net/http"
)

// ===== Error codes =====
const (
    CodeNotFound      = "NOT_FOUND"
    CodeValidation    = "VALIDATION_ERROR"
    CodeUnauthorized  = "UNAUTHORIZED"
    CodeForbidden     = "FORBIDDEN"
    CodeAlreadyExists = "ALREADY_EXISTS"
    CodeInternal      = "INTERNAL_ERROR"
)

// ===== Sentinel errors =====
var (
    ErrNotFound      = errors.New("not found")
    ErrUnauthorized  = errors.New("unauthorized")
    ErrForbidden     = errors.New("forbidden")
    ErrAlreadyExists = errors.New("already exists")
)

// ===== AppError struct =====
type AppError struct {
    Code    string
    Message string
    Status  int
    Err     error
}

func (e *AppError) Error() string {
    if e.Err != nil {
        return fmt.Sprintf("[%s] %s: %v", e.Code, e.Message, e.Err)
    }
    return fmt.Sprintf("[%s] %s", e.Code, e.Message)
}

func (e *AppError) Unwrap() error {
    return e.Err
}

// ===== Constructor functions =====
func NotFound(resource string, id any) *AppError {
    return &AppError{
        Code:    CodeNotFound,
        Message: fmt.Sprintf("%s với id=%v không tồn tại", resource, id),
        Status:  http.StatusNotFound,
        Err:     ErrNotFound,
    }
}

func Validation(field, reason string) *AppError {
    return &AppError{
        Code:    CodeValidation,
        Message: fmt.Sprintf("'%s': %s", field, reason),
        Status:  http.StatusBadRequest,
    }
}

func Unauthorized(reason string) *AppError {
    return &AppError{
        Code:    CodeUnauthorized,
        Message: reason,
        Status:  http.StatusUnauthorized,
        Err:     ErrUnauthorized,
    }
}

func Forbidden(reason string) *AppError {
    return &AppError{
        Code:    CodeForbidden,
        Message: reason,
        Status:  http.StatusForbidden,
        Err:     ErrForbidden,
    }
}

func AlreadyExists(resource, field string) *AppError {
    return &AppError{
        Code:    CodeAlreadyExists,
        Message: fmt.Sprintf("%s với %s này đã tồn tại", resource, field),
        Status:  http.StatusConflict,
        Err:     ErrAlreadyExists,
    }
}

func Internal(err error) *AppError {
    return &AppError{
        Code:    CodeInternal,
        Message: "Đã xảy ra lỗi, vui lòng thử lại sau",
        Status:  http.StatusInternalServerError,
        Err:     err,
    }
}

// ===== Helper để dùng trong Handler =====
func IsNotFound(err error) bool {
    return errors.Is(err, ErrNotFound)
}

func IsUnauthorized(err error) bool {
    return errors.Is(err, ErrUnauthorized)
}

func GetAppError(err error) (*AppError, bool) {
    var appErr *AppError
    return appErr, errors.As(err, &appErr)
}
```

---

## 7. Panic và Recover

### Khi nào dùng `panic`

```go
// ✅ ĐÚNG: Panic khi thiếu config bắt buộc lúc startup
func main() {
    dbURL := os.Getenv("DATABASE_URL")
    if dbURL == "" {
        panic("DATABASE_URL không được thiết lập")
    }

    jwtSecret := os.Getenv("JWT_SECRET")
    if jwtSecret == "" {
        panic("JWT_SECRET không được thiết lập")
    }

    // chạy app...
}

// ✅ ĐÚNG: Panic khi phát hiện bug lập trình (không bao giờ nên xảy ra)
func divide(a, b int) int {
    if b == 0 {
        panic("BUG: chia cho 0 không được phép — đây là lỗi lập trình")
    }
    return a / b
}

// ❌ SAI: Dùng panic cho lỗi thông thường
func GetUser(id int) *User {
    user, err := db.Find(id)
    if err != nil {
        panic(err) // KHÔNG ĐƯỢC! Trả về error thay vì panic
    }
    return user
}
```

### `recover` — bắt panic trong middleware

```go
// Middleware bắt panic, ngăn server crash
// Gin đã có sẵn gin.Recovery() — đây là cách tự viết để hiểu cơ chế
func RecoveryMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        defer func() {
            if r := recover(); r != nil {
                // Log đầy đủ để debug
                log.Printf("PANIC recovered: %v\n%s", r, debug.Stack())

                // Trả về 500 cho client — không leak detail
                c.JSON(http.StatusInternalServerError, gin.H{
                    "code":    "INTERNAL_ERROR",
                    "message": "Đã xảy ra lỗi nghiêm trọng",
                })
                c.Abort()
            }
        }()

        c.Next()
    }
}
```

### Tóm tắt `panic` vs `error`

| | `error` | `panic` |
|---|---|---|
| Dùng cho | Lỗi có thể xảy ra bình thường | Lỗi không thể phục hồi |
| Ví dụ | User not found, validation fail | Config thiếu, bug lập trình |
| Xử lý | `if err != nil` | `recover()` trong defer |
| Trong request handler | ✅ Luôn dùng | ❌ Tuyệt đối tránh |

---

## 8. Pattern thực tế trong REST API

### Thiết kế error response chuẩn

```go
// Mọi error response đều có format này — client luôn biết cách xử lý
type ErrorResponse struct {
    Code      string `json:"code"`               // "USER_NOT_FOUND"
    Message   string `json:"message"`             // "User với id=1 không tồn tại"
    RequestID string `json:"request_id,omitempty"` // để trace log
}

// Hàm trung tâm xử lý error — dùng trong mọi handler
func HandleError(c *gin.Context, err error) {
    requestID, _ := c.Get("request_id")

    var appErr *AppError
    if errors.As(err, &appErr) {
        // Lỗi có cấu trúc — trả về đúng format
        c.JSON(appErr.Status, ErrorResponse{
            Code:      appErr.Code,
            Message:   appErr.Message,
            RequestID: fmt.Sprintf("%v", requestID),
        })
        return
    }

    // Lỗi không mong đợi — log chi tiết, trả về thông điệp chung
    log.Printf("[ERROR] request_id=%v err=%v", requestID, err)
    c.JSON(http.StatusInternalServerError, ErrorResponse{
        Code:      "INTERNAL_ERROR",
        Message:   "Đã xảy ra lỗi, vui lòng thử lại",
        RequestID: fmt.Sprintf("%v", requestID),
    })
}
```

### Handler hoàn chỉnh sử dụng tất cả pattern

```go
// handler/user_handler.go
type UserHandler struct {
    service UserService
}

// GET /users/:id
func (h *UserHandler) GetUser(c *gin.Context) {
    idStr := c.Param("id")
    id, err := strconv.Atoi(idStr)
    if err != nil {
        HandleError(c, NewValidationError("id", "phải là số nguyên"))
        return
    }

    user, err := h.service.GetUser(id)
    if err != nil {
        HandleError(c, err)
        return
    }

    c.JSON(http.StatusOK, user)
}

// POST /users
func (h *UserHandler) CreateUser(c *gin.Context) {
    var req CreateUserRequest

    if err := c.ShouldBindJSON(&req); err != nil {
        HandleError(c, NewValidationError("body", err.Error()))
        return
    }

    user, err := h.service.CreateUser(req)
    if err != nil {
        HandleError(c, err)
        return
    }

    c.JSON(http.StatusCreated, user)
}

// DELETE /users/:id
func (h *UserHandler) DeleteUser(c *gin.Context) {
    id, err := strconv.Atoi(c.Param("id"))
    if err != nil {
        HandleError(c, NewValidationError("id", "phải là số nguyên"))
        return
    }

    if err := h.service.DeleteUser(id); err != nil {
        HandleError(c, err)
        return
    }

    c.Status(http.StatusNoContent)
}
```

### Service với error handling đầy đủ

```go
// service/user_service.go
type UserService interface {
    GetUser(id int) (*User, error)
    CreateUser(req CreateUserRequest) (*User, error)
    DeleteUser(id int) error
}

type userService struct {
    repo UserRepository
}

func (s *userService) GetUser(id int) (*User, error) {
    if id <= 0 {
        return nil, NewValidationError("id", "phải lớn hơn 0")
    }

    user, err := s.repo.FindByID(id)
    if err != nil {
        return nil, fmt.Errorf("userService.GetUser: %w", err)
    }

    return user, nil
}

func (s *userService) CreateUser(req CreateUserRequest) (*User, error) {
    // Kiểm tra email đã tồn tại chưa
    existing, err := s.repo.FindByEmail(req.Email)
    if err != nil && !errors.Is(err, ErrNotFound) {
        return nil, fmt.Errorf("userService.CreateUser check email: %w", err)
    }
    if existing != nil {
        return nil, NewAlreadyExistsError("User", "email")
    }

    // Hash password
    hashedPwd, err := bcrypt.GenerateFromPassword([]byte(req.Password), bcrypt.DefaultCost)
    if err != nil {
        return nil, fmt.Errorf("userService.CreateUser hash password: %w", err)
    }

    user := &User{
        Name:     req.Name,
        Email:    req.Email,
        Password: string(hashedPwd),
    }

    if err := s.repo.Create(user); err != nil {
        return nil, fmt.Errorf("userService.CreateUser save: %w", err)
    }

    return user, nil
}
```

---

## 9. Checklist tổng kết

### ✅ Luôn làm

```
✅ Luôn check error ngay sau khi nhận được
✅ Dùng fmt.Errorf("context: %w", err) khi wrap error
✅ Khai báo sentinel error như package-level variable
✅ Dùng errors.Is() để so sánh, không dùng ==
✅ Dùng errors.As() để lấy custom error type
✅ Chỉ log error ở tầng cao nhất (Handler)
✅ Trả về error response có cấu trúc nhất quán cho client
✅ Không leak internal error detail ra client
```

### ❌ Không bao giờ làm

```
❌ Bỏ qua error bằng _  →  user, _ := GetUser(id)
❌ Dùng panic trong request handler
❌ Log cùng một error ở nhiều tầng
❌ So sánh wrapped error bằng ==
❌ Trả nguyên stack trace hoặc DB error về client
❌ Dùng fmt.Errorf với %v thay vì %w khi muốn wrap
```

### Pattern tổng hợp

```
Database/External Error
        ↓
  Repository (map thành domain error: ErrNotFound...)
        ↓
  Service (wrap thêm business context: fmt.Errorf)
        ↓
  Handler (xử lý, quyết định HTTP status, log nếu cần)
        ↓
  Client nhận error response có cấu trúc rõ ràng
```

---

> 🎯 **Triết lý cuối cùng**: Error không chỉ để báo *"đã sai"* — mà để chỉ ra chính xác **SAI Ở ĐÂU**, **TẠI SAO**, và **NÊN LÀM GÌ TIẾP THEO**.
