# 🚀 Gin Framework trong Go
### Từ cơ bản đến Expert — Build REST API chuẩn Production

---

> 💡 **Gin là gì?** Gin là HTTP web framework nhanh nhất và phổ biến nhất trong Go. Nếu bạn từng dùng Laravel, hãy nghĩ Gin như phần routing + middleware + request/response của Laravel — gọn nhẹ, nhanh, và bạn tự kiểm soát phần còn lại.

---

## Mục lục

1. [Cài đặt và khởi tạo](#1-cài-đặt-và-khởi-tạo)
2. [Routing — Định nghĩa endpoints](#2-routing)
3. [Context — Trung tâm của Gin](#3-context)
4. [Request Binding và Validation](#4-request-binding-và-validation)
5. [Response — Trả kết quả về client](#5-response)
6. [Middleware](#6-middleware)
7. [Error Handling trong Gin](#7-error-handling-trong-gin)
8. [Tổ chức project chuẩn Production](#8-tổ-chức-project-chuẩn-production)
9. [Ví dụ hoàn chỉnh: User CRUD API](#9-ví-dụ-hoàn-chỉnh-user-crud-api)
10. [Nâng cao: Config, CORS, Graceful Shutdown](#10-nâng-cao)
11. [Cheat Sheet tổng kết](#11-cheat-sheet-tổng-kết)

---

## 1. Cài đặt và khởi tạo

### Cài đặt

```bash
# Khởi tạo Go module cho project
go mod init github.com/yourname/myapi

# Cài Gin
go get github.com/gin-gonic/gin
```

### Server đơn giản nhất

```go
package main

import "github.com/gin-gonic/gin"

func main() {
    // gin.Default() = gin.New() + Logger + Recovery middleware
    router := gin.Default()

    router.GET("/ping", func(c *gin.Context) {
        c.JSON(200, gin.H{
            "message": "pong",
        })
    })

    // Chạy ở port 8080
    router.Run(":8080")
}
```

```bash
# Chạy server
go run main.go

# Test
curl http://localhost:8080/ping
# → {"message":"pong"}
```

### `gin.Default()` vs `gin.New()`

```go
// gin.Default() — tự động thêm 2 middleware:
// - Logger: log mọi request ra console
// - Recovery: bắt panic, ngăn server crash
router := gin.Default()

// gin.New() — hoàn toàn trống, bạn tự thêm middleware
router := gin.New()
router.Use(gin.Logger())
router.Use(gin.Recovery())
// Hai cách trên tương đương nhau
```

### Chạy ở port khác hoặc đọc từ env

```go
func main() {
    router := gin.Default()

    // Đọc port từ env, mặc định là 8080
    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    router.Run(":" + port)
}
```

---

## 2. Routing

### HTTP Methods cơ bản

```go
router := gin.Default()

// Tương đương với Route::get/post/put/patch/delete trong Laravel
router.GET("/users", GetUsers)           // Lấy danh sách
router.GET("/users/:id", GetUser)        // Lấy một user
router.POST("/users", CreateUser)        // Tạo mới
router.PUT("/users/:id", UpdateUser)     // Cập nhật toàn bộ
router.PATCH("/users/:id", PatchUser)    // Cập nhật một phần
router.DELETE("/users/:id", DeleteUser)  // Xóa

// Đặt handler trực tiếp (inline) — chỉ dùng cho route đơn giản
router.GET("/health", func(c *gin.Context) {
    c.JSON(200, gin.H{"status": "ok"})
})
```

### URL Parameters

```go
// Path parameter: /users/123
router.GET("/users/:id", func(c *gin.Context) {
    id := c.Param("id") // trả về string "123"
    c.JSON(200, gin.H{"id": id})
})

// Wildcard parameter: /files/documents/report.pdf
router.GET("/files/*filepath", func(c *gin.Context) {
    filepath := c.Param("filepath") // "/documents/report.pdf"
    c.JSON(200, gin.H{"file": filepath})
})
```

### Query String Parameters

```go
// /users?page=2&limit=10&search=nguyen
router.GET("/users", func(c *gin.Context) {
    // Query() trả về "" nếu không có
    search := c.Query("search")

    // DefaultQuery() trả về giá trị mặc định nếu không có
    page  := c.DefaultQuery("page", "1")
    limit := c.DefaultQuery("limit", "20")

    c.JSON(200, gin.H{
        "page":   page,
        "limit":  limit,
        "search": search,
    })
})
```

### Route Groups — Giống `Route::prefix()` của Laravel

```go
router := gin.Default()

// Nhóm public routes — không cần xác thực
public := router.Group("/api/v1")
{
    public.POST("/login", authHandler.Login)
    public.POST("/register", authHandler.Register)
    public.GET("/products", productHandler.GetProducts)
}

// Nhóm protected routes — cần xác thực JWT
protected := router.Group("/api/v1")
protected.Use(AuthMiddleware()) // chỉ group này cần auth
{
    protected.GET("/profile", userHandler.GetProfile)
    protected.PUT("/profile", userHandler.UpdateProfile)
    protected.GET("/orders", orderHandler.GetMyOrders)
}

// Nhóm admin routes — cần quyền admin
admin := router.Group("/api/v1/admin")
admin.Use(AuthMiddleware())
admin.Use(AdminOnlyMiddleware())
{
    admin.GET("/users", adminHandler.GetAllUsers)
    admin.DELETE("/users/:id", adminHandler.DeleteUser)
}
```

### Router với cấu trúc tách biệt — chuẩn production

```go
// routes/routes.go
func SetupRoutes(router *gin.Engine, handlers *Handlers) {
    api := router.Group("/api/v1")

    setupAuthRoutes(api, handlers.Auth)
    setupUserRoutes(api, handlers.User)
    setupProductRoutes(api, handlers.Product)
}

func setupUserRoutes(rg *gin.RouterGroup, h *UserHandler) {
    users := rg.Group("/users")
    {
        users.GET("", h.GetUsers)
        users.GET("/:id", h.GetUser)
        users.POST("", h.CreateUser)
        users.PUT("/:id", h.UpdateUser)
        users.DELETE("/:id", h.DeleteUser)
    }
}
```

---

## 3. Context

`gin.Context` là trái tim của Gin — nó chứa toàn bộ thông tin request và các method để trả response. Giống như `$request` + `$response` trong Laravel nhưng gom lại làm một.

```go
func ExampleHandler(c *gin.Context) {
    // ===== Đọc từ REQUEST =====

    // URL params
    id := c.Param("id")

    // Query string
    page := c.Query("page")

    // Header
    token := c.GetHeader("Authorization")
    contentType := c.GetHeader("Content-Type")

    // Client IP
    ip := c.ClientIP()

    // HTTP Method
    method := c.Request.Method

    // Full URL path
    path := c.Request.URL.Path

    // ===== Lưu và đọc giá trị trong context (dùng giữa các middleware) =====
    c.Set("userID", 123)
    c.Set("role", "admin")

    userID, exists := c.Get("userID")
    if exists {
        fmt.Println(userID) // 123
    }

    // ===== Gửi RESPONSE =====
    c.JSON(200, gin.H{"id": id})
    c.String(200, "Hello %s", "World")
    c.Status(204)

    // ===== Điều khiển flow =====
    c.Next()  // chuyển sang middleware/handler tiếp theo
    c.Abort() // dừng lại, không chạy tiếp
}
```

---

## 4. Request Binding và Validation

Đây là tính năng mạnh nhất của Gin — tự động parse request body, query params và validate dữ liệu thông qua struct tags. Tương tự `$request->validate()` trong Laravel.

### Định nghĩa Request struct

```go
// Struct request với validation rules trong tags
type CreateUserRequest struct {
    Name     string `json:"name"     binding:"required,min=2,max=100"`
    Email    string `json:"email"    binding:"required,email"`
    Password string `json:"password" binding:"required,min=8"`
    Age      int    `json:"age"      binding:"required,gte=18,lte=100"`
    Phone    string `json:"phone"    binding:"omitempty,e164"` // không bắt buộc
}

type UpdateUserRequest struct {
    Name  string `json:"name"  binding:"omitempty,min=2,max=100"`
    Email string `json:"email" binding:"omitempty,email"`
}

type GetUsersRequest struct {
    Page   int    `form:"page"   binding:"omitempty,gte=1"`
    Limit  int    `form:"limit"  binding:"omitempty,gte=1,lte=100"`
    Search string `form:"search" binding:"omitempty,max=100"`
}
```

### Các validation tags phổ biến

| Tag | Ý nghĩa | Ví dụ |
|---|---|---|
| `required` | Bắt buộc phải có | `binding:"required"` |
| `omitempty` | Bỏ qua nếu trống | `binding:"omitempty,email"` |
| `min=N` | Độ dài tối thiểu (string) hoặc giá trị tối thiểu (number) | `binding:"min=2"` |
| `max=N` | Độ dài tối đa / giá trị tối đa | `binding:"max=100"` |
| `gte=N` | Giá trị >= N | `binding:"gte=0"` |
| `lte=N` | Giá trị <= N | `binding:"lte=100"` |
| `email` | Phải là email hợp lệ | `binding:"email"` |
| `url` | Phải là URL hợp lệ | `binding:"url"` |
| `oneof` | Một trong các giá trị | `binding:"oneof=admin user guest"` |
| `len=N` | Độ dài chính xác bằng N | `binding:"len=10"` |

### ShouldBindJSON vs BindJSON

```go
func CreateUser(c *gin.Context) {
    var req CreateUserRequest

    // ✅ Dùng ShouldBindJSON — bạn tự quyết định trả response lỗi
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(400, gin.H{
            "code":    "VALIDATION_ERROR",
            "message": err.Error(),
        })
        return
    }

    // ❌ Tránh BindJSON — nó tự trả 400 và bạn không kiểm soát được format
    // if err := c.BindJSON(&req); err != nil { return }

    // req đã được validate, dùng bình thường
    fmt.Println(req.Name, req.Email)
}
```

### Bind query string parameters

```go
func GetUsers(c *gin.Context) {
    var req GetUsersRequest

    // ShouldBindQuery cho query string
    if err := c.ShouldBindQuery(&req); err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }

    // Gán giá trị mặc định nếu không có
    if req.Page == 0 {
        req.Page = 1
    }
    if req.Limit == 0 {
        req.Limit = 20
    }

    users, err := userService.GetAll(req.Page, req.Limit, req.Search)
    if err != nil {
        c.JSON(500, gin.H{"error": err.Error()})
        return
    }

    c.JSON(200, users)
}
```

### Custom validation message — dễ đọc hơn cho client

```go
import (
    "github.com/go-playground/validator/v10"
)

// Hàm format validation error thành message dễ đọc
func FormatValidationError(err error) map[string]string {
    errors := make(map[string]string)

    var validationErrors validator.ValidationErrors
    if !errors.As(err, &validationErrors) {
        return map[string]string{"error": err.Error()}
    }

    for _, e := range validationErrors {
        field := strings.ToLower(e.Field())
        switch e.Tag() {
        case "required":
            errors[field] = field + " là bắt buộc"
        case "email":
            errors[field] = field + " phải là email hợp lệ"
        case "min":
            errors[field] = fmt.Sprintf("%s phải có ít nhất %s ký tự", field, e.Param())
        case "max":
            errors[field] = fmt.Sprintf("%s không được vượt quá %s ký tự", field, e.Param())
        case "gte":
            errors[field] = fmt.Sprintf("%s phải >= %s", field, e.Param())
        default:
            errors[field] = field + " không hợp lệ"
        }
    }

    return errors
}

// Dùng trong handler
func CreateUser(c *gin.Context) {
    var req CreateUserRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(400, gin.H{
            "code":   "VALIDATION_ERROR",
            "errors": FormatValidationError(err),
        })
        return
    }
    // ...
}

// Client nhận được:
// {
//   "code": "VALIDATION_ERROR",
//   "errors": {
//     "email": "email phải là email hợp lệ",
//     "password": "password phải có ít nhất 8 ký tự"
//   }
// }
```

---

## 5. Response

### Các cách trả response

```go
func ExampleResponses(c *gin.Context) {
    // JSON — phổ biến nhất trong REST API
    c.JSON(200, gin.H{"message": "thành công"})

    // JSON với struct — type-safe, nên dùng trong production
    c.JSON(200, UserResponse{ID: 1, Name: "An"})

    // Chỉ trả status code, không có body (dùng cho DELETE)
    c.Status(204)

    // String
    c.String(200, "Hello, %s!", "World")

    // Redirect
    c.Redirect(302, "https://example.com")

    // Trả file
    c.File("/path/to/file.pdf")

    // Stream JSON (cho response lớn)
    c.Stream(func(w io.Writer) bool {
        // write chunks
        return false
    })
}
```

### Response struct chuẩn — nhất quán toàn API

```go
// Định nghĩa response wrapper dùng cho toàn bộ API
type Response struct {
    Success bool        `json:"success"`
    Data    interface{} `json:"data,omitempty"`
    Error   *ErrorInfo  `json:"error,omitempty"`
    Meta    *Meta       `json:"meta,omitempty"` // cho pagination
}

type ErrorInfo struct {
    Code    string      `json:"code"`
    Message string      `json:"message"`
    Errors  interface{} `json:"errors,omitempty"` // validation errors
}

type Meta struct {
    Page       int `json:"page"`
    Limit      int `json:"limit"`
    Total      int `json:"total"`
    TotalPages int `json:"total_pages"`
}

// Helper functions
func OK(c *gin.Context, data interface{}) {
    c.JSON(http.StatusOK, Response{Success: true, Data: data})
}

func Created(c *gin.Context, data interface{}) {
    c.JSON(http.StatusCreated, Response{Success: true, Data: data})
}

func NoContent(c *gin.Context) {
    c.Status(http.StatusNoContent)
}

func BadRequest(c *gin.Context, code, message string) {
    c.JSON(http.StatusBadRequest, Response{
        Success: false,
        Error:   &ErrorInfo{Code: code, Message: message},
    })
}

func NotFound(c *gin.Context, message string) {
    c.JSON(http.StatusNotFound, Response{
        Success: false,
        Error:   &ErrorInfo{Code: "NOT_FOUND", Message: message},
    })
}

func InternalError(c *gin.Context) {
    c.JSON(http.StatusInternalServerError, Response{
        Success: false,
        Error:   &ErrorInfo{Code: "INTERNAL_ERROR", Message: "Đã xảy ra lỗi"},
    })
}

func Paginated(c *gin.Context, data interface{}, meta Meta) {
    c.JSON(http.StatusOK, Response{Success: true, Data: data, Meta: &meta})
}
```

### Sử dụng trong handler

```go
func (h *UserHandler) GetUsers(c *gin.Context) {
    users, total, err := h.service.GetAll(page, limit)
    if err != nil {
        InternalError(c)
        return
    }

    Paginated(c, users, Meta{
        Page:       page,
        Limit:      limit,
        Total:      total,
        TotalPages: (total + limit - 1) / limit,
    })
}

// Client nhận:
// {
//   "success": true,
//   "data": [...],
//   "meta": { "page": 1, "limit": 20, "total": 100, "total_pages": 5 }
// }
```

---

## 6. Middleware

Middleware trong Gin chạy trước và/hoặc sau handler. Sơ đồ xử lý:

```
Request → Middleware 1 → Middleware 2 → Handler → Middleware 2 (after) → Middleware 1 (after) → Response
```

### Cấu trúc middleware

```go
func MyMiddleware() gin.HandlerFunc {
    // Code khởi tạo chạy MỘT LẦN khi đăng ký middleware
    someResource := initSomething()

    return func(c *gin.Context) {
        // Code chạy TRƯỚC handler (với mọi request)
        start := time.Now()

        c.Next() // ← Gọi handler tiếp theo

        // Code chạy SAU handler
        duration := time.Since(start)
        log.Printf("Request took: %v", duration)
    }
}
```

### Middleware xác thực JWT — quan trọng nhất

```go
// middleware/auth.go
func AuthMiddleware(jwtService JWTService) gin.HandlerFunc {
    return func(c *gin.Context) {
        // 1. Lấy token từ header
        authHeader := c.GetHeader("Authorization")
        if authHeader == "" {
            c.JSON(401, gin.H{
                "code":    "UNAUTHORIZED",
                "message": "Thiếu Authorization header",
            })
            c.Abort() // Dừng, không chạy handler
            return
        }

        // 2. Kiểm tra format "Bearer <token>"
        parts := strings.SplitN(authHeader, " ", 2)
        if len(parts) != 2 || parts[0] != "Bearer" {
            c.JSON(401, gin.H{
                "code":    "UNAUTHORIZED",
                "message": "Format token không hợp lệ. Dùng: Bearer <token>",
            })
            c.Abort()
            return
        }

        // 3. Verify token
        claims, err := jwtService.Verify(parts[1])
        if err != nil {
            c.JSON(401, gin.H{
                "code":    "UNAUTHORIZED",
                "message": "Token không hợp lệ hoặc đã hết hạn",
            })
            c.Abort()
            return
        }

        // 4. Lưu thông tin vào context để handler dùng
        c.Set("userID", claims.UserID)
        c.Set("userEmail", claims.Email)
        c.Set("userRole", claims.Role)

        c.Next()
    }
}

// Trong handler — lấy thông tin user từ context
func GetProfile(c *gin.Context) {
    userID, _ := c.Get("userID")
    userRole, _ := c.Get("userRole")

    c.JSON(200, gin.H{
        "userID": userID,
        "role":   userRole,
    })
}
```

### Middleware kiểm tra quyền (Authorization)

```go
// middleware/rbac.go
func RequireRole(roles ...string) gin.HandlerFunc {
    return func(c *gin.Context) {
        userRole, exists := c.Get("userRole")
        if !exists {
            c.JSON(401, gin.H{"error": "Chưa xác thực"})
            c.Abort()
            return
        }

        role := fmt.Sprintf("%v", userRole)
        for _, r := range roles {
            if r == role {
                c.Next()
                return
            }
        }

        c.JSON(403, gin.H{
            "code":    "FORBIDDEN",
            "message": "Bạn không có quyền thực hiện thao tác này",
        })
        c.Abort()
    }
}

// Sử dụng
admin := router.Group("/api/v1/admin")
admin.Use(AuthMiddleware(jwtService))
admin.Use(RequireRole("admin", "superadmin"))
{
    admin.DELETE("/users/:id", adminHandler.DeleteUser)
    admin.GET("/stats", adminHandler.GetStats)
}
```

### Middleware CORS — cho phép frontend gọi API

```go
// middleware/cors.go
func CORSMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Header("Access-Control-Allow-Origin", "*")
        c.Header("Access-Control-Allow-Methods", "GET, POST, PUT, PATCH, DELETE, OPTIONS")
        c.Header("Access-Control-Allow-Headers", "Origin, Content-Type, Authorization")
        c.Header("Access-Control-Max-Age", "86400")

        // Xử lý preflight request
        if c.Request.Method == "OPTIONS" {
            c.AbortWithStatus(204)
            return
        }

        c.Next()
    }
}
```

### Middleware Request ID — trace log dễ dàng

```go
func RequestIDMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        // Lấy từ header nếu có (từ load balancer), nếu không thì tạo mới
        requestID := c.GetHeader("X-Request-ID")
        if requestID == "" {
            requestID = uuid.New().String()
        }

        // Gắn vào context và response header
        c.Set("request_id", requestID)
        c.Header("X-Request-ID", requestID)

        c.Next()
    }
}
```

### Middleware Rate Limiting — giới hạn số request

```go
// Đơn giản dùng thư viện: go get golang.org/x/time/rate
func RateLimitMiddleware(rps int) gin.HandlerFunc {
    limiter := rate.NewLimiter(rate.Limit(rps), rps*2)

    return func(c *gin.Context) {
        if !limiter.Allow() {
            c.JSON(429, gin.H{
                "code":    "RATE_LIMIT_EXCEEDED",
                "message": "Quá nhiều request, vui lòng thử lại sau",
            })
            c.Abort()
            return
        }
        c.Next()
    }
}
```

### Đăng ký middleware — thứ tự quan trọng

```go
func main() {
    router := gin.New() // Không dùng Default() để kiểm soát hoàn toàn

    // Global middleware — áp dụng cho TẤT CẢ route
    // Thứ tự đăng ký = thứ tự chạy
    router.Use(RequestIDMiddleware()) // Chạy đầu tiên
    router.Use(CORSMiddleware())
    router.Use(gin.Logger())
    router.Use(gin.Recovery())        // Bắt panic — nên đăng ký sớm
    router.Use(RateLimitMiddleware(100))

    // Route không cần auth
    public := router.Group("/api/v1")
    {
        public.POST("/auth/login", authHandler.Login)
        public.POST("/auth/register", authHandler.Register)
    }

    // Route cần auth
    private := router.Group("/api/v1")
    private.Use(AuthMiddleware(jwtService))
    {
        private.GET("/users/me", userHandler.GetMe)
        private.PUT("/users/me", userHandler.UpdateMe)
    }

    // Route cần auth + quyền admin
    adminGroup := router.Group("/api/v1/admin")
    adminGroup.Use(AuthMiddleware(jwtService))
    adminGroup.Use(RequireRole("admin"))
    {
        adminGroup.GET("/users", adminHandler.GetAllUsers)
    }

    router.Run(":8080")
}
```

---

## 7. Error Handling trong Gin

### Centralized error handler

```go
// Hàm xử lý error tập trung — dùng ở mọi handler
func HandleError(c *gin.Context, err error) {
    requestID, _ := c.Get("request_id")
    rid := fmt.Sprintf("%v", requestID)

    var appErr *AppError
    if errors.As(err, &appErr) {
        c.JSON(appErr.Status, gin.H{
            "success":    false,
            "code":       appErr.Code,
            "message":    appErr.Message,
            "request_id": rid,
        })
        return
    }

    // Lỗi không mong đợi — log nhưng không leak ra client
    log.Printf("[ERROR] request_id=%s err=%+v", rid, err)
    c.JSON(500, gin.H{
        "success":    false,
        "code":       "INTERNAL_ERROR",
        "message":    "Đã xảy ra lỗi, vui lòng thử lại",
        "request_id": rid,
    })
}
```

### Custom Recovery middleware

```go
// Bắt panic và trả về response có cấu trúc — thay vì 500 plain text
func CustomRecovery() gin.HandlerFunc {
    return gin.CustomRecovery(func(c *gin.Context, recovered interface{}) {
        requestID, _ := c.Get("request_id")
        log.Printf("[PANIC] request_id=%v recovered=%v\n%s",
            requestID, recovered, debug.Stack())

        c.JSON(500, gin.H{
            "success":    false,
            "code":       "INTERNAL_ERROR",
            "message":    "Đã xảy ra lỗi nghiêm trọng",
            "request_id": requestID,
        })
    })
}
```

### 404 và 405 handler

```go
// Custom 404 — route không tồn tại
router.NoRoute(func(c *gin.Context) {
    c.JSON(404, gin.H{
        "code":    "ROUTE_NOT_FOUND",
        "message": fmt.Sprintf("Route %s %s không tồn tại", c.Request.Method, c.Request.URL.Path),
    })
})

// Custom 405 — method không được phép
router.NoMethod(func(c *gin.Context) {
    c.JSON(405, gin.H{
        "code":    "METHOD_NOT_ALLOWED",
        "message": fmt.Sprintf("Method %s không được phép cho route này", c.Request.Method),
    })
})
```

---

## 8. Tổ chức project chuẩn Production

### Cấu trúc thư mục

```
myapi/
├── main.go                     # Entry point
├── go.mod
├── go.sum
│
├── config/
│   └── config.go               # Đọc config từ env
│
├── internal/                   # Code nội bộ, không expose ra ngoài
│   │
│   ├── handler/                # Giống Controller trong Laravel
│   │   ├── handler.go          # Struct Handlers chứa tất cả handler
│   │   ├── user_handler.go
│   │   ├── product_handler.go
│   │   └── auth_handler.go
│   │
│   ├── service/                # Business logic
│   │   ├── user_service.go
│   │   ├── product_service.go
│   │   └── auth_service.go
│   │
│   ├── repository/             # Database access
│   │   ├── user_repo.go
│   │   └── product_repo.go
│   │
│   ├── model/                  # Structs định nghĩa
│   │   ├── user.go
│   │   └── product.go
│   │
│   └── middleware/
│       ├── auth.go
│       ├── cors.go
│       ├── logger.go
│       └── rate_limit.go
│
├── pkg/                        # Utilities có thể tái sử dụng
│   ├── database/
│   │   └── postgres.go
│   ├── jwt/
│   │   └── jwt.go
│   └── response/
│       └── response.go
│
└── routes/
    └── routes.go               # Đăng ký tất cả routes
```

### config/config.go — đọc config từ env

```go
package config

import (
    "os"
    "strconv"
)

type Config struct {
    // Server
    Port string

    // Database
    DatabaseURL string

    // JWT
    JWTSecret     string
    JWTExpireHour int
}

func Load() *Config {
    return &Config{
        Port:          getEnv("PORT", "8080"),
        DatabaseURL:   getEnvRequired("DATABASE_URL"),
        JWTSecret:     getEnvRequired("JWT_SECRET"),
        JWTExpireHour: getEnvInt("JWT_EXPIRE_HOUR", 24),
    }
}

func getEnv(key, defaultValue string) string {
    if value := os.Getenv(key); value != "" {
        return value
    }
    return defaultValue
}

func getEnvRequired(key string) string {
    value := os.Getenv(key)
    if value == "" {
        panic("Required environment variable not set: " + key)
    }
    return value
}

func getEnvInt(key string, defaultValue int) int {
    value := os.Getenv(key)
    if value == "" {
        return defaultValue
    }
    intVal, err := strconv.Atoi(value)
    if err != nil {
        return defaultValue
    }
    return intVal
}
```

### main.go — wire tất cả dependency

```go
package main

import (
    "log"

    "github.com/gin-gonic/gin"
    "myapi/config"
    "myapi/internal/handler"
    "myapi/internal/middleware"
    "myapi/internal/repository"
    "myapi/internal/service"
    "myapi/pkg/database"
    "myapi/pkg/jwt"
    "myapi/routes"
)

func main() {
    // 1. Load config
    cfg := config.Load()

    // 2. Kết nối database
    db, err := database.Connect(cfg.DatabaseURL)
    if err != nil {
        log.Fatalf("Không kết nối được database: %v", err)
    }
    defer db.Close()

    // 3. Khởi tạo từng tầng — từ dưới lên trên
    // Repository
    userRepo    := repository.NewUserRepository(db)
    productRepo := repository.NewProductRepository(db)

    // Services
    jwtService     := jwt.NewService(cfg.JWTSecret, cfg.JWTExpireHour)
    authService    := service.NewAuthService(userRepo, jwtService)
    userService    := service.NewUserService(userRepo)
    productService := service.NewProductService(productRepo)

    // Handlers
    handlers := &handler.Handlers{
        Auth:    handler.NewAuthHandler(authService),
        User:    handler.NewUserHandler(userService),
        Product: handler.NewProductHandler(productService),
    }

    // 4. Setup router
    router := gin.New()
    router.Use(middleware.RequestID())
    router.Use(middleware.CORS())
    router.Use(gin.Logger())
    router.Use(middleware.CustomRecovery())

    // 5. Đăng ký routes
    routes.Setup(router, handlers, jwtService)

    // 6. Chạy server
    log.Printf("Server đang chạy tại :%s", cfg.Port)
    router.Run(":" + cfg.Port)
}
```

---

## 9. Ví dụ hoàn chỉnh: User CRUD API

### model/user.go

```go
package model

import "time"

// Database model
type User struct {
    ID        int       `json:"id"         db:"id"`
    Name      string    `json:"name"       db:"name"`
    Email     string    `json:"email"      db:"email"`
    Password  string    `json:"-"          db:"password"` // "-" = không trả về client
    Role      string    `json:"role"       db:"role"`
    CreatedAt time.Time `json:"created_at" db:"created_at"`
}

// Request DTOs
type CreateUserRequest struct {
    Name     string `json:"name"     binding:"required,min=2,max=100"`
    Email    string `json:"email"    binding:"required,email"`
    Password string `json:"password" binding:"required,min=8"`
}

type UpdateUserRequest struct {
    Name  string `json:"name"  binding:"omitempty,min=2,max=100"`
    Email string `json:"email" binding:"omitempty,email"`
}

type GetUsersQuery struct {
    Page   int    `form:"page"   binding:"omitempty,gte=1"`
    Limit  int    `form:"limit"  binding:"omitempty,gte=1,lte=100"`
    Search string `form:"search" binding:"omitempty"`
}

// Response DTO — chỉ trả field cần thiết
type UserResponse struct {
    ID        int       `json:"id"`
    Name      string    `json:"name"`
    Email     string    `json:"email"`
    Role      string    `json:"role"`
    CreatedAt time.Time `json:"created_at"`
}

func (u *User) ToResponse() UserResponse {
    return UserResponse{
        ID:        u.ID,
        Name:      u.Name,
        Email:     u.Email,
        Role:      u.Role,
        CreatedAt: u.CreatedAt,
    }
}
```

### repository/user_repo.go

```go
package repository

import (
    "database/sql"
    "fmt"
    "myapi/internal/model"
)

var ErrNotFound = errors.New("not found")

type UserRepository interface {
    FindAll(page, limit int, search string) ([]*model.User, int, error)
    FindByID(id int) (*model.User, error)
    FindByEmail(email string) (*model.User, error)
    Create(user *model.User) error
    Update(user *model.User) error
    Delete(id int) error
}

type userRepository struct {
    db *sql.DB
}

func NewUserRepository(db *sql.DB) UserRepository {
    return &userRepository{db: db}
}

func (r *userRepository) FindByID(id int) (*model.User, error) {
    var user model.User
    err := r.db.QueryRow(
        "SELECT id, name, email, role, created_at FROM users WHERE id=$1",
        id,
    ).Scan(&user.ID, &user.Name, &user.Email, &user.Role, &user.CreatedAt)

    if err == sql.ErrNoRows {
        return nil, ErrNotFound
    }
    if err != nil {
        return nil, fmt.Errorf("userRepo.FindByID: %w", err)
    }
    return &user, nil
}

func (r *userRepository) FindByEmail(email string) (*model.User, error) {
    var user model.User
    err := r.db.QueryRow(
        "SELECT id, name, email, password, role FROM users WHERE email=$1",
        email,
    ).Scan(&user.ID, &user.Name, &user.Email, &user.Password, &user.Role)

    if err == sql.ErrNoRows {
        return nil, ErrNotFound
    }
    if err != nil {
        return nil, fmt.Errorf("userRepo.FindByEmail: %w", err)
    }
    return &user, nil
}

func (r *userRepository) Create(user *model.User) error {
    err := r.db.QueryRow(
        "INSERT INTO users (name, email, password, role) VALUES ($1,$2,$3,$4) RETURNING id, created_at",
        user.Name, user.Email, user.Password, user.Role,
    ).Scan(&user.ID, &user.CreatedAt)

    if err != nil {
        return fmt.Errorf("userRepo.Create: %w", err)
    }
    return nil
}
```

### service/user_service.go

```go
package service

import (
    "errors"
    "fmt"
    "myapi/internal/model"
    "myapi/internal/repository"
    apperr "myapi/pkg/errors"

    "golang.org/x/crypto/bcrypt"
)

type UserService interface {
    GetUsers(page, limit int, search string) ([]*model.UserResponse, int, error)
    GetUser(id int) (*model.UserResponse, error)
    CreateUser(req model.CreateUserRequest) (*model.UserResponse, error)
    UpdateUser(id int, req model.UpdateUserRequest) (*model.UserResponse, error)
    DeleteUser(id int) error
}

type userService struct {
    repo repository.UserRepository
}

func NewUserService(repo repository.UserRepository) UserService {
    return &userService{repo: repo}
}

func (s *userService) GetUser(id int) (*model.UserResponse, error) {
    if id <= 0 {
        return nil, apperr.Validation("id", "phải lớn hơn 0")
    }

    user, err := s.repo.FindByID(id)
    if err != nil {
        if errors.Is(err, repository.ErrNotFound) {
            return nil, apperr.NotFound("User", id)
        }
        return nil, fmt.Errorf("userService.GetUser: %w", err)
    }

    resp := user.ToResponse()
    return &resp, nil
}

func (s *userService) CreateUser(req model.CreateUserRequest) (*model.UserResponse, error) {
    // Kiểm tra email đã tồn tại
    existing, err := s.repo.FindByEmail(req.Email)
    if err != nil && !errors.Is(err, repository.ErrNotFound) {
        return nil, fmt.Errorf("userService.CreateUser: %w", err)
    }
    if existing != nil {
        return nil, apperr.AlreadyExists("User", "email")
    }

    // Hash password
    hashed, err := bcrypt.GenerateFromPassword([]byte(req.Password), bcrypt.DefaultCost)
    if err != nil {
        return nil, fmt.Errorf("userService.CreateUser hash: %w", err)
    }

    user := &model.User{
        Name:     req.Name,
        Email:    req.Email,
        Password: string(hashed),
        Role:     "user",
    }

    if err := s.repo.Create(user); err != nil {
        return nil, fmt.Errorf("userService.CreateUser save: %w", err)
    }

    resp := user.ToResponse()
    return &resp, nil
}
```

### handler/user_handler.go

```go
package handler

import (
    "net/http"
    "strconv"

    "github.com/gin-gonic/gin"
    "myapi/internal/model"
    "myapi/internal/service"
    "myapi/pkg/response"
)

type UserHandler struct {
    service service.UserService
}

func NewUserHandler(svc service.UserService) *UserHandler {
    return &UserHandler{service: svc}
}

// GET /api/v1/users
func (h *UserHandler) GetUsers(c *gin.Context) {
    var query model.GetUsersQuery
    if err := c.ShouldBindQuery(&query); err != nil {
        response.BadRequest(c, "VALIDATION_ERROR", err.Error())
        return
    }

    if query.Page == 0 { query.Page = 1 }
    if query.Limit == 0 { query.Limit = 20 }

    users, total, err := h.service.GetUsers(query.Page, query.Limit, query.Search)
    if err != nil {
        response.HandleError(c, err)
        return
    }

    response.Paginated(c, users, response.Meta{
        Page:       query.Page,
        Limit:      query.Limit,
        Total:      total,
        TotalPages: (total + query.Limit - 1) / query.Limit,
    })
}

// GET /api/v1/users/:id
func (h *UserHandler) GetUser(c *gin.Context) {
    id, err := strconv.Atoi(c.Param("id"))
    if err != nil {
        response.BadRequest(c, "VALIDATION_ERROR", "id phải là số nguyên")
        return
    }

    user, err := h.service.GetUser(id)
    if err != nil {
        response.HandleError(c, err)
        return
    }

    response.OK(c, user)
}

// POST /api/v1/users
func (h *UserHandler) CreateUser(c *gin.Context) {
    var req model.CreateUserRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        response.BadRequest(c, "VALIDATION_ERROR", err.Error())
        return
    }

    user, err := h.service.CreateUser(req)
    if err != nil {
        response.HandleError(c, err)
        return
    }

    response.Created(c, user)
}

// PUT /api/v1/users/:id
func (h *UserHandler) UpdateUser(c *gin.Context) {
    id, err := strconv.Atoi(c.Param("id"))
    if err != nil {
        response.BadRequest(c, "VALIDATION_ERROR", "id phải là số nguyên")
        return
    }

    var req model.UpdateUserRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        response.BadRequest(c, "VALIDATION_ERROR", err.Error())
        return
    }

    user, err := h.service.UpdateUser(id, req)
    if err != nil {
        response.HandleError(c, err)
        return
    }

    response.OK(c, user)
}

// DELETE /api/v1/users/:id
func (h *UserHandler) DeleteUser(c *gin.Context) {
    id, err := strconv.Atoi(c.Param("id"))
    if err != nil {
        response.BadRequest(c, "VALIDATION_ERROR", "id phải là số nguyên")
        return
    }

    if err := h.service.DeleteUser(id); err != nil {
        response.HandleError(c, err)
        return
    }

    response.NoContent(c)
}
```

---

## 10. Nâng cao

### Graceful Shutdown — tắt server an toàn

```go
func main() {
    router := gin.Default()
    // setup routes...

    srv := &http.Server{
        Addr:    ":8080",
        Handler: router,
    }

    // Chạy server trong goroutine riêng
    go func() {
        if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            log.Fatalf("Server error: %v", err)
        }
    }()

    // Chờ tín hiệu tắt (Ctrl+C hoặc kill)
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    log.Println("Đang tắt server...")

    // Cho server 10 giây để xử lý hết request đang chạy
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()

    if err := srv.Shutdown(ctx); err != nil {
        log.Fatalf("Buộc phải tắt: %v", err)
    }

    log.Println("Server đã tắt")
}
```

### Timeout Middleware — giới hạn thời gian xử lý request

```go
func TimeoutMiddleware(timeout time.Duration) gin.HandlerFunc {
    return func(c *gin.Context) {
        ctx, cancel := context.WithTimeout(c.Request.Context(), timeout)
        defer cancel()

        c.Request = c.Request.WithContext(ctx)

        done := make(chan struct{})
        go func() {
            c.Next()
            close(done)
        }()

        select {
        case <-done:
            // Request xử lý xong trong thời gian cho phép
        case <-ctx.Done():
            c.JSON(408, gin.H{
                "code":    "REQUEST_TIMEOUT",
                "message": "Request xử lý quá lâu",
            })
            c.Abort()
        }
    }
}

// Dùng
router.Use(TimeoutMiddleware(30 * time.Second))
```

### Gin Modes — môi trường khác nhau

```go
func main() {
    // Tự động đọc từ GIN_MODE env variable
    // GIN_MODE=release → tắt debug log
    // GIN_MODE=test    → dùng khi chạy test
    // GIN_MODE=debug   → mặc định, hiện đủ thông tin

    // Hoặc set thủ công
    if os.Getenv("APP_ENV") == "production" {
        gin.SetMode(gin.ReleaseMode)
    }

    router := gin.Default()
    // ...
}
```

---

## 11. Cheat Sheet tổng kết

### So sánh Laravel vs Gin

| Tính năng | PHP Laravel | Go Gin |
|---|---|---|
| Tạo router | `new Router()` | `gin.Default()` |
| Route GET | `Route::get('/path', ...)` | `router.GET("/path", handler)` |
| Route group | `Route::prefix('/api')` | `router.Group("/api")` |
| Middleware | `Route::middleware(...)` | `router.Use(Middleware())` |
| URL param | `$request->route('id')` | `c.Param("id")` |
| Query string | `$request->query('page')` | `c.Query("page")` |
| Parse JSON body | `$request->validate([...])` | `c.ShouldBindJSON(&req)` |
| Trả JSON | `response()->json($data)` | `c.JSON(200, data)` |
| Dừng request | `return response()` | `c.Abort()` |
| Set context value | `$request->merge([...])` | `c.Set("key", value)` |
| Get context value | `$request->get('key')` | `c.Get("key")` |

### Các HTTP Status Code hay dùng

| Code | Ý nghĩa | Khi nào dùng |
|---|---|---|
| 200 OK | Thành công | GET, PUT, PATCH thành công |
| 201 Created | Đã tạo mới | POST tạo resource thành công |
| 204 No Content | Thành công không có data | DELETE thành công |
| 400 Bad Request | Dữ liệu không hợp lệ | Validation failed |
| 401 Unauthorized | Chưa xác thực | Thiếu hoặc sai token |
| 403 Forbidden | Không có quyền | Đúng token nhưng không đủ quyền |
| 404 Not Found | Không tìm thấy | Resource không tồn tại |
| 409 Conflict | Xung đột | Email đã tồn tại |
| 429 Too Many Requests | Rate limit | Gửi quá nhiều request |
| 500 Internal Error | Lỗi server | Bug, DB lỗi |

### Middleware quan trọng nhất

```go
router.Use(RequestIDMiddleware()) // Trace log
router.Use(CORSMiddleware())      // Allow frontend
router.Use(gin.Logger())          // Log request
router.Use(gin.Recovery())        // Bắt panic
router.Use(RateLimitMiddleware()) // Giới hạn request
router.Use(TimeoutMiddleware())   // Timeout request

// Route-level
group.Use(AuthMiddleware())       // Xác thực JWT
group.Use(RequireRole("admin"))   // Phân quyền
```

---

> 🎯 **Bước tiếp theo**: Nắm vững Gin rồi thì bước kế là học **kết nối database thực tế** với `sqlx` hoặc `GORM` — đó là lúc bạn có thể build được một backend API hoàn chỉnh từ A đến Z.
