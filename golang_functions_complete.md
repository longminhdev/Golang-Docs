# Tất cả về Function trong Go (Golang)

---

## Phần 1: Các loại Function cơ bản

### 1. Regular Function (Hàm thông thường)

```go
func functionName(param1 type1, param2 type2) returnType {
    return value
}
```

```go
func add(a int, b int) int {
    return a + b
}

// Gộp param cùng kiểu
func add(a, b int) int {
    return a + b
}
```

---

### 2. Multiple Return Values (Trả về nhiều giá trị)

```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("chia cho 0")
    }
    return a / b, nil
}

result, err := divide(10, 2)
```

---

### 3. Named Return Values (Đặt tên cho giá trị trả về)

```go
func minMax(arr []int) (min, max int) {
    min, max = arr[0], arr[0]
    for _, v := range arr {
        if v < min { min = v }
        if v > max { max = v }
    }
    return // "naked return" - tự động trả về min, max
}
```

---

### 4. Variadic Function (Hàm nhận số lượng tham số tùy ý)

```go
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

sum(1, 2, 3)          // 6
sum(1, 2, 3, 4, 5)    // 15

// Truyền slice dùng ...
nums := []int{1, 2, 3}
sum(nums...)
```

---

### 5. Anonymous Function / Function Literal (Hàm ẩn danh)

```go
// Gán vào biến
square := func(x int) int {
    return x * x
}
fmt.Println(square(5)) // 25

// Gọi ngay lập tức (IIFE)
result := func(a, b int) int {
    return a + b
}(3, 4) // gọi luôn với args (3, 4)
```

---

### 6. Higher-Order Function (Hàm nhận/trả về hàm khác)

```go
// Nhận hàm làm tham số
func apply(nums []int, fn func(int) int) []int {
    result := make([]int, len(nums))
    for i, v := range nums {
        result[i] = fn(v)
    }
    return result
}

doubled := apply([]int{1, 2, 3}, func(x int) int {
    return x * 2
})
// [2, 4, 6]

// Trả về hàm
func multiplier(factor int) func(int) int {
    return func(x int) int {
        return x * factor
    }
}

triple := multiplier(3)
fmt.Println(triple(5)) // 15
```

---

### 7. Closure (Hàm bao đóng — "nhớ" biến bên ngoài)

```go
func counter() func() int {
    count := 0          // biến này được "bao" lại
    return func() int {
        count++         // truy cập được count dù ra ngoài scope
        return count
    }
}

c := counter()
fmt.Println(c()) // 1
fmt.Println(c()) // 2
fmt.Println(c()) // 3
```

> **Closure** "ghi nhớ" biến `count` — mỗi lần gọi `c()` đều cộng dồn.

---

### 8. Method (Hàm gắn vào struct)

```go
type Rectangle struct {
    Width, Height float64
}

// Value receiver — không thay đổi được gốc
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

// Pointer receiver — thay đổi được gốc
func (r *Rectangle) Scale(factor float64) {
    r.Width *= factor
    r.Height *= factor
}

rect := Rectangle{Width: 3, Height: 4}
fmt.Println(rect.Area()) // 12
rect.Scale(2)
fmt.Println(rect.Area()) // 48
```

---

### 9. Recursive Function (Hàm đệ quy)

```go
func factorial(n int) int {
    if n <= 1 {
        return 1
    }
    return n * factorial(n-1)
}

fmt.Println(factorial(5)) // 120
```

---

### 10. `init()` Function (Hàm khởi tạo đặc biệt)

```go
var config map[string]string

func init() {
    // Chạy tự động trước main(), không cần gọi
    config = map[string]string{
        "env": "production",
    }
}

func main() {
    fmt.Println(config["env"]) // production
}
```

> Một package có thể có **nhiều `init()`**, chạy theo thứ tự khai báo.

---

### Tổng kết Phần 1

| Loại | Đặc điểm chính |
|------|----------------|
| Regular | Hàm cơ bản |
| Multiple return | Trả về nhiều giá trị (phổ biến với `error`) |
| Named return | Đặt tên biến trả về, dùng `naked return` |
| Variadic | `...type` nhận n tham số |
| Anonymous | Không tên, gán vào biến hoặc gọi ngay |
| Higher-order | Nhận/trả về hàm khác |
| Closure | Hàm "bao" biến từ scope ngoài |
| Method | Hàm gắn vào type (value/pointer receiver) |
| Recursive | Tự gọi lại chính nó |
| `init()` | Tự chạy khi package được load |

---

## Phần 2: Function liên quan đến Pointer

### 1. Pass by Value vs Pass by Pointer

```go
// ❌ Pass by Value — hàm nhận BẢN SAO, không thay đổi được gốc
func doubleValue(x int) {
    x = x * 2  // chỉ thay đổi bản sao
}

// ✅ Pass by Pointer — hàm nhận ĐỊA CHỈ, thay đổi được gốc
func doublePointer(x *int) {
    *x = *x * 2  // dereference để thay đổi giá trị gốc
}

num := 10
doubleValue(num)
fmt.Println(num) // 10 — không đổi

doublePointer(&num)
fmt.Println(num) // 20 — đã đổi
```

---

### 2. Pointer Receiver vs Value Receiver (Method)

```go
type Account struct {
    Balance float64
}

// Value Receiver — nhận BẢN SAO của struct
func (a Account) GetBalance() float64 {
    return a.Balance
}

// Pointer Receiver — nhận CON TRỎ đến struct, thay đổi được gốc
func (a *Account) Deposit(amount float64) {
    a.Balance += amount  // thay đổi trực tiếp
}

func (a *Account) Withdraw(amount float64) error {
    if amount > a.Balance {
        return errors.New("số dư không đủ")
    }
    a.Balance -= amount
    return nil
}

acc := Account{Balance: 1000}
acc.Deposit(500)
fmt.Println(acc.GetBalance()) // 1500
```

> **Rule of thumb:**
> - Cần **thay đổi** struct → dùng Pointer Receiver `*T`
> - Struct **lớn** (nhiều field) → dùng Pointer Receiver để tránh copy
> - Chỉ **đọc** và struct **nhỏ** → Value Receiver ok

---

### 3. Function trả về Pointer

```go
// Trả về pointer đến giá trị mới tạo
func newUser(name string, age int) *User {
    return &User{       // & tạo pointer đến User
        Name: name,
        Age:  age,
    }
}

// Go tự động "escape to heap" — an toàn khi trả về pointer của local var
func newCounter(start int) *int {
    count := start
    return &count  // ✅ Go xử lý memory tự động, không bị dangling pointer
}

user := newUser("Alice", 25)
fmt.Println(user.Name)  // Alice

c := newCounter(10)
fmt.Println(*c)  // 10
```

> Khác C/C++ — Go có **garbage collector**, trả về pointer của local variable hoàn toàn an toàn.

---

### 4. Function Pointer (Hàm như một giá trị kiểu pointer)

```go
// Khai báo biến kiểu function
var operation func(int, int) int

add := func(a, b int) int { return a + b }
sub := func(a, b int) int { return a - b }

operation = add
fmt.Println(operation(3, 4))  // 7

operation = sub
fmt.Println(operation(3, 4))  // -1

// Dùng trong map — dispatch table
handlers := map[string]func(int, int) int{
    "add": func(a, b int) int { return a + b },
    "sub": func(a, b int) int { return a - b },
    "mul": func(a, b int) int { return a * b },
}

fmt.Println(handlers["mul"](3, 4))  // 12
```

---

### 5. Pointer đến Function (con trỏ trỏ tới hàm)

```go
func sayHello() {
    fmt.Println("Hello!")
}

// Lấy pointer của function
fn := sayHello         // fn là function value
ptr := &fn             // ptr là pointer đến function value

(*ptr)()               // gọi qua dereference → "Hello!"
fn()                   // gọi trực tiếp → "Hello!"

// Ứng dụng: thay đổi hàm được gọi qua pointer
func swapFn(ptr *func(int, int) int, newFn func(int, int) int) {
    *ptr = newFn  // thay đổi function mà ptr trỏ tới
}

current := func(a, b int) int { return a + b }
fmt.Println(current(2, 3))  // 5

swapFn(&current, func(a, b int) int { return a * b })
fmt.Println(current(2, 3))  // 6 — đã bị swap thành multiply
```

---

### 6. Pointer trong Closure

```go
// Closure chia sẻ cùng một pointer — cẩn thận bug này!
funcs := make([]func(), 3)
for i := 0; i < 3; i++ {
    i := i  // ✅ tạo biến mới mỗi iteration (shadow variable)
    funcs[i] = func() {
        fmt.Println(i)
    }
}
funcs[0]()  // 0
funcs[1]()  // 1
funcs[2]()  // 2

// ❌ Nếu không có "i := i" — tất cả closure dùng chung pointer đến i
for i := 0; i < 3; i++ {
    funcs[i] = func() {
        fmt.Println(i)  // tất cả in ra 3 (giá trị cuối của i)
    }
}
```

---

### 7. Method trên Pointer Type

```go
type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(item T) {
    s.items = append(s.items, item)
}

func (s *Stack[T]) Pop() (T, bool) {
    var zero T
    if len(s.items) == 0 {
        return zero, false
    }
    last := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return last, true
}

func (s *Stack[T]) Len() int {
    return len(s.items)
}

s := &Stack[int]{}   // khởi tạo qua pointer
s.Push(1)
s.Push(2)
s.Push(3)
val, _ := s.Pop()
fmt.Println(val)      // 3
fmt.Println(s.Len())  // 2
```

---

### Tổng kết Phần 2

| Loại | Cú pháp | Mục đích |
|------|---------|---------|
| Pass by pointer | `func f(x *int)` | Thay đổi biến gốc |
| Pointer receiver | `func (s *S) f()` | Thay đổi struct gốc / tránh copy lớn |
| Return pointer | `return &value` | Trả về object mới tạo trên heap |
| Function pointer | `var f func(int)int` | Lưu/truyền hàm như giá trị |
| Pointer to func | `ptr := &fn` | Swap/thay đổi hàm runtime |
| Closure + pointer | `count := 0; return func(){ count++ }` | Shared mutable state |

---

## Phần 3: Patterns nâng cao

### 1. `defer` + Function — thứ tự LIFO

```go
func main() {
    defer fmt.Println("1st defer")  // chạy sau cùng
    defer fmt.Println("2nd defer")  // chạy giữa
    defer fmt.Println("3rd defer")  // chạy trước
    fmt.Println("main body")
}
// Output:
// main body
// 3rd defer
// 2nd defer
// 1st defer
```

```go
// defer + closure — capture biến tại thời điểm chạy (không phải khai báo)
func deferLoop() {
    for i := 0; i < 3; i++ {
        defer fmt.Println(i)  // capture value ngay lúc defer được gọi
    }
}
// Output: 2, 1, 0

// Ứng dụng thực tế: cleanup resource
func readFile(path string) error {
    f, err := os.Open(path)
    if err != nil { return err }
    defer f.Close()  // ✅ luôn đóng file dù có panic hay không
    // ... xử lý file
}
```

---

### 2. `panic` + `recover` trong Function

```go
// recover() chỉ hoạt động BÊN TRONG defer
func safeDiv(a, b int) (result int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered from panic: %v", r)
        }
    }()

    if b == 0 {
        panic("division by zero!")
    }
    return a / b, nil
}

result, err := safeDiv(10, 0)
fmt.Println(result, err)  // 0, recovered from panic: division by zero!

result, err = safeDiv(10, 2)
fmt.Println(result, err)  // 5, <nil>
```

> **recover()** bắt panic giống try/catch — nhưng chỉ dùng cho lỗi **không thể đoán trước**, không phải thay thế error handling thông thường.

---

### 3. Named Return + defer — "thay đổi return value sau khi return"

```go
// Kỳ diệu: defer có thể THAY ĐỔI giá trị trả về!
func riskyOperation() (err error) {  // named return
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("caught: %v", r)  // ghi đè err trước khi return
        }
    }()

    panic("something went wrong")
}

err := riskyOperation()
fmt.Println(err)  // caught: something went wrong
```

```go
// Ví dụ khác: tự động wrap error
func queryDB() (err error) {
    defer func() {
        if err != nil {
            err = fmt.Errorf("queryDB failed: %w", err)  // wrap error
        }
    }()

    return errors.New("connection timeout")
}

fmt.Println(queryDB())  // queryDB failed: connection timeout
```

---

### 4. Function Type như Interface

```go
// Khai báo function type
type HandlerFunc func(w http.ResponseWriter, r *http.Request)

// Gắn METHOD lên function type
func (f HandlerFunc) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    f(w, r)
}

// Đây chính xác là cách net/http của Go hoạt động!
// Một function có thể implement interface chỉ bằng cách đúng signature
http.Handle("/", HandlerFunc(myHandler))
```

```go
// Tự làm ví dụ đơn giản hơn
type Transformer func(string) string

func (t Transformer) Apply(s string) string {
    return t(s)
}

upper := Transformer(strings.ToUpper)
fmt.Println(upper.Apply("hello"))  // HELLO
```

---

### 5. Middleware Pattern — Function wrapping Function

```go
type Middleware func(func()) func()

func withLogging(next func()) func() {
    return func() {
        fmt.Println("→ start")
        next()
        fmt.Println("← end")
    }
}

func withTiming(next func()) func() {
    return func() {
        start := time.Now()
        next()
        fmt.Printf("took: %v\n", time.Since(start))
    }
}

// Chain middleware
task := func() { fmt.Println("doing work...") }
wrapped := withLogging(withTiming(task))
wrapped()
// → start
// took: 1.2µs
// doing work...
// ← end
```

---

### 6. Functional Options Pattern

```go
type Server struct {
    host    string
    port    int
    timeout time.Duration
}

type Option func(*Server)  // mỗi option là một function

func WithHost(host string) Option {
    return func(s *Server) { s.host = host }
}
func WithPort(port int) Option {
    return func(s *Server) { s.port = port }
}
func WithTimeout(d time.Duration) Option {
    return func(s *Server) { s.timeout = d }
}

func NewServer(opts ...Option) *Server {
    s := &Server{host: "localhost", port: 8080, timeout: 30 * time.Second}
    for _, opt := range opts {
        opt(s)  // apply từng option
    }
    return s
}

// Sử dụng — rất clean, không cần truyền config struct
srv := NewServer(
    WithHost("0.0.0.0"),
    WithPort(9090),
    WithTimeout(60 * time.Second),
)
```

> Đây là pattern cực kỳ phổ biến trong các Go library như `grpc`, `zap`, `ent`.

---

### 7. Memoization với Closure

```go
func memoize(fn func(int) int) func(int) int {
    cache := map[int]int{}
    return func(n int) int {
        if val, ok := cache[n]; ok {
            fmt.Printf("cache hit: %d\n", n)
            return val
        }
        result := fn(n)
        cache[n] = result
        return result
    }
}

var fib func(int) int
fib = memoize(func(n int) int {
    if n <= 1 { return n }
    return fib(n-1) + fib(n-2)
})

fmt.Println(fib(10))  // 55
fmt.Println(fib(10))  // cache hit: 10 → 55
```

---

### 8. `go` keyword — Function as Goroutine

```go
func heavyWork(id int, wg *sync.WaitGroup) {
    defer wg.Done()
    time.Sleep(100 * time.Millisecond)
    fmt.Printf("worker %d done\n", id)
}

var wg sync.WaitGroup
for i := 0; i < 5; i++ {
    wg.Add(1)
    go heavyWork(i, &wg)  // mỗi function chạy concurrent
}
wg.Wait()  // chờ tất cả xong

// Anonymous goroutine
go func(msg string) {
    fmt.Println(msg)
}("hello from goroutine")
```

---

### Tổng kết Phần 3

| Pattern | Ứng dụng thực tế |
|---------|-----------------|
| `defer` cleanup | Đóng file, DB connection, mutex unlock |
| `panic` + `recover` | Bắt lỗi không thể đoán trước, build framework |
| Named return + defer | Tự động wrap/modify error |
| Function type + method | Implement interface bằng function (như `http.HandlerFunc`) |
| Middleware wrapping | HTTP middleware, logging, auth, timing |
| Functional Options | Cấu hình linh hoạt không cần config struct |
| Memoization | Cache kết quả tính toán nặng |
| Goroutine | Chạy function concurrent |

---

## Phần 4: Chủ đề chuyên sâu

### 1. `init()` execution order — thứ tự phức tạp hơn bạn nghĩ

```go
// package a/a.go
var A = compute()  // 1. package-level var chạy TRƯỚC init()

func compute() int {
    fmt.Println("computing A")
    return 42
}

func init() {
    fmt.Println("init A")  // 2. sau khi var được khởi tạo
}

// package main
import _ "a"  // import chỉ để chạy init() — blank import

var X = func() int {
    fmt.Println("computing X")
    return 1
}()

func init() { fmt.Println("init main 1") }
func init() { fmt.Println("init main 2") }  // nhiều init() trong 1 file!

// Output:
// computing A   ← dependency package trước
// init A
// computing X
// init main 1
// init main 2
```

---

### 2. Function call stack & Tail Call — Go KHÔNG optimize tail call

```go
// ❌ Đệ quy sâu sẽ STACK OVERFLOW trong Go
func infiniteRecursion(n int) int {
    return infiniteRecursion(n + 1)  // Go không tối ưu tail call!
}

// ✅ Dùng loop thay thế khi đệ quy sâu
func factorial(n int) int {
    result := 1
    for i := 2; i <= n; i++ {
        result *= i
    }
    return result
}

// ✅ Hoặc dùng trampoline pattern
type thunk func() (int, thunk)

func trampolineFactorial(n, acc int) (int, thunk) {
    if n <= 1 { return acc, nil }
    return 0, func() (int, thunk) {
        return trampolineFactorial(n-1, n*acc)
    }
}
```

---

### 3. Method Set Rules — khi nào gọi được method

```go
type Counter struct{ n int }

func (c *Counter) Inc()      { c.n++ }   // pointer receiver
func (c Counter) Value() int { return c.n }  // value receiver

c1 := Counter{}      // value
c2 := &Counter{}     // pointer

c1.Inc()    // ✅ Go tự động lấy address: (&c1).Inc()
c2.Inc()    // ✅ pointer gọi pointer receiver

c1.Value()  // ✅
c2.Value()  // ✅ Go tự động dereference: (*c2).Value()

// ❌ NHƯNG — interface thì khác!
type Incer interface{ Inc() }

var i Incer = c2   // ✅ *Counter implement Incer
// var i Incer = c1  // ❌ Counter (value) KHÔNG implement Incer
                     // vì Inc() có pointer receiver
```

> **Rule:** `*T` có tất cả method của `T`, nhưng `T` KHÔNG có method của `*T` — khi dùng với interface!

---

### 4. Function trong `select` + `channel` — concurrency pattern

```go
// Timeout pattern
func fetchWithTimeout(url string) (string, error) {
    ch := make(chan string, 1)

    go func() {
        // simulate fetch
        time.Sleep(200 * time.Millisecond)
        ch <- "response data"
    }()

    select {
    case result := <-ch:
        return result, nil
    case <-time.After(100 * time.Millisecond):
        return "", errors.New("timeout!")
    }
}

// Fan-out pattern — 1 input, nhiều workers
func fanOut(input <-chan int, workers int) []<-chan int {
    channels := make([]<-chan int, workers)
    for i := range channels {
        ch := make(chan int)
        channels[i] = ch
        go func(out chan<- int) {
            for v := range input {
                out <- v * v
            }
            close(out)
        }(ch)
    }
    return channels
}
```

---

### 5. Generics Function (Go 1.18+)

```go
// Thay vì viết riêng cho từng type
func Map[T, U any](slice []T, fn func(T) U) []U {
    result := make([]U, len(slice))
    for i, v := range slice {
        result[i] = fn(v)
    }
    return result
}

func Filter[T any](slice []T, fn func(T) bool) []T {
    var result []T
    for _, v := range slice {
        if fn(v) { result = append(result, v) }
    }
    return result
}

func Reduce[T, U any](slice []T, init U, fn func(U, T) U) U {
    acc := init
    for _, v := range slice {
        acc = fn(acc, v)
    }
    return acc
}

// Sử dụng
nums := []int{1, 2, 3, 4, 5}

doubled  := Map(nums, func(x int) int { return x * 2 })
evens    := Filter(nums, func(x int) bool { return x%2 == 0 })
total    := Reduce(nums, 0, func(acc, x int) int { return acc + x })

fmt.Println(doubled)  // [2 4 6 8 10]
fmt.Println(evens)    // [2 4]
fmt.Println(total)    // 15

// Constraint — giới hạn type
type Number interface {
    int | int64 | float64
}

func Sum[T Number](nums []T) T {
    var total T
    for _, n := range nums { total += n }
    return total
}

Sum([]int{1, 2, 3})        // 6
Sum([]float64{1.1, 2.2})   // 3.3
```

---

### 6. `reflect` — gọi Function động lúc runtime

```go
func add(a, b int) int { return a + b }

// Gọi function mà không biết trước tên/signature
fn := reflect.ValueOf(add)

args := []reflect.Value{
    reflect.ValueOf(3),
    reflect.ValueOf(4),
}

results := fn.Call(args)
fmt.Println(results[0].Int())  // 7

// Kiểm tra function signature
fnType := reflect.TypeOf(add)
fmt.Println(fnType.NumIn())   // 2 — số params
fmt.Println(fnType.NumOut())  // 1 — số return values
fmt.Println(fnType.In(0))     // int
fmt.Println(fnType.Out(0))    // int
```

---

### 7. Method Expression vs Method Value

```go
type Dog struct{ Name string }
func (d Dog) Bark() { fmt.Println(d.Name, "says: Woof!") }

d := Dog{Name: "Rex"}

// Method Value — bound to instance
bark := d.Bark     // "nhớ" instance d
bark()             // Rex says: Woof!

// Method Expression — unbound, truyền instance thủ công
barkFn := Dog.Bark          // chưa bound instance nào
barkFn(d)                   // Rex says: Woof!
barkFn(Dog{Name: "Buddy"})  // Buddy says: Woof!

// Ứng dụng: lưu method vào slice để gọi sau
actions := []func(){
    d.Bark,
    func() { fmt.Println("sit!") },
}
for _, action := range actions { action() }
```

---

### 8. `sync.Once` + Function — chạy đúng 1 lần dù concurrent

```go
type Singleton struct{ config string }

var (
    instance *Singleton
    once     sync.Once
)

func GetInstance() *Singleton {
    once.Do(func() {  // đảm bảo chỉ chạy 1 lần dù 1000 goroutine gọi cùng lúc
        fmt.Println("initializing...")
        instance = &Singleton{config: "production"}
    })
    return instance
}

// Test concurrent access
var wg sync.WaitGroup
for i := 0; i < 5; i++ {
    wg.Add(1)
    go func() {
        defer wg.Done()
        s := GetInstance()
        fmt.Println(s.config)
    }()
}
wg.Wait()
// "initializing..." chỉ in 1 lần!
```

---

### 9. `context` — cancel/timeout truyền qua Function

```go
func fetchUser(ctx context.Context, id int) (*User, error) {
    // Luôn check context trước khi làm việc nặng
    select {
    case <-ctx.Done():
        return nil, ctx.Err()
    default:
    }

    // Truyền ctx xuống tất cả các lời gọi con
    return queryDB(ctx, id)
}

// Caller kiểm soát lifecycle
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
defer cancel()  // luôn cancel để tránh leak

user, err := fetchUser(ctx, 42)
if errors.Is(err, context.DeadlineExceeded) {
    fmt.Println("quá chậm!")
}
```

---

### Tổng kết Phần 3 (Patterns nâng cao)

| Pattern | Ứng dụng thực tế |
|---------|-----------------|
| `defer` cleanup | Đóng file, DB connection, mutex unlock |
| `panic` + `recover` | Bắt lỗi không thể đoán trước, build framework |
| Named return + defer | Tự động wrap/modify error |
| Function type + method | Implement interface bằng function (như `http.HandlerFunc`) |
| Middleware wrapping | HTTP middleware, logging, auth, timing |
| Functional Options | Cấu hình linh hoạt không cần config struct |
| Memoization | Cache kết quả tính toán nặng |
| Goroutine | Chạy function concurrent |

---

## Phần 5: Internals & Compiler

### 1. Function Inlining — compiler tối ưu tự động

```go
// Hàm nhỏ, đơn giản → compiler "inline" — xóa function call overhead
func double(x int) int { return x * 2 }  // sẽ bị inline

func main() {
    y := double(5)
    // compiler biên dịch thành: y := 5 * 2  (không có function call!)
}

// Kiểm tra xem hàm có bị inline không
// go build -gcflags="-m" main.go
// Output: ./main.go:2:6: can inline double

// Ngăn inline — dùng khi benchmark để đo chính xác
//go:noinline
func double(x int) int { return x * 2 }

// Ép buộc inline
//go:inline  (Go 1.21+)
func hotPath(x int) int { return x * x }
```

---

### 2. Escape Analysis — biến nằm stack hay heap?

```go
// go build -gcflags="-m" để xem

func noEscape() int {
    x := 42        // x nằm trên STACK — nhanh hơn
    return x
}

func escapes() *int {
    x := 42
    return &x      // x "escape" lên HEAP vì được return pointer
}

func escapesToHeap() {
    s := make([]int, 0, 10)
    _ = append(s, 1)  // s có thể escape nếu grow beyond capacity

    // Interface boxing cũng gây escape!
    var i interface{} = 42  // 42 escape lên heap
    fmt.Println(i)
}

// Ứng dụng thực tế: tránh allocation không cần thiết trong hot path
// sync.Pool — tái sử dụng object để giảm GC pressure
var pool = sync.Pool{
    New: func() interface{} { return make([]byte, 1024) },
}

func process() {
    buf := pool.Get().([]byte)  // lấy từ pool thay vì alloc mới
    defer pool.Put(buf)         // trả lại pool sau khi dùng
    // ... dùng buf
}
```

---

### 3. Function Prologue & Stack Growth

```go
// Go dùng GROWABLE STACK — bắt đầu 2KB, tự grow khi cần
// Mỗi function call có "stack prologue" check xem stack có đủ không

// Goroutine stack nhỏ → có thể chạy hàng triệu goroutine
func main() {
    for i := 0; i < 1_000_000; i++ {
        go func() {
            time.Sleep(time.Second)
        }()
    }
    // ✅ Go xử lý được — mỗi goroutine chỉ dùng ~2KB stack ban đầu
}

// GOTCHA: Stack không shrink ngay → memory spike
func hugeStack() {
    var arr [1 << 20]byte  // 1MB trên stack!
    _ = arr
}
// Sau khi hugeStack() return, stack KHÔNG shrink ngay
// Dùng GOGC hoặc runtime.GC() để force collect
```

---

### 4. `//go:generate` — function generation

```go
// Tự sinh code bằng tool
//go:generate stringer -type=Direction

type Direction int
const (
    North Direction = iota
    South
    East
    West
)
// Chạy: go generate ./...
// Tự sinh ra file direction_string.go với method String() cho enum

// Mock generation
//go:generate mockgen -source=service.go -destination=mock_service.go

type UserService interface {
    GetUser(id int) (*User, error)
    CreateUser(u *User) error
}
// Tự sinh mock để test
```

---

### 5. `unsafe` — bypass type system hoàn toàn

```go
import "unsafe"

// Đọc memory trực tiếp — NGUY HIỂM nhưng đôi khi cần thiết
func byteSliceToString(b []byte) string {
    // Zero-copy conversion — không alloc memory mới!
    return *(*string)(unsafe.Pointer(&b))
}

// Inspect struct layout
type Point struct {
    X int32  // offset 0
    Y int32  // offset 4
}

p := Point{X: 1, Y: 2}
fmt.Println(unsafe.Sizeof(p))     // 8 bytes
fmt.Println(unsafe.Offsetof(p.Y)) // 4 bytes

// Thay đổi unexported field (dùng trong testing/hacking)
type secret struct{ value int }
s := secret{value: 42}
ptr := (*int)(unsafe.Pointer(&s))
*ptr = 100
fmt.Println(s.value)  // 100 — đã thay đổi!
```

> Dùng `unsafe` trong các thư viện như `encoding/json`, `reflect`, `sync` để tối ưu performance.

---

### 6. Assembly Function — viết thẳng bằng assembly

```go
// math_amd64.s  — Go assembly
TEXT ·AddASM(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX
    MOVQ b+8(FP), BX
    ADDQ BX, AX
    MOVQ AX, ret+16(FP)
    RET

// math.go — khai báo signature, không có body!
package math

func AddASM(a, b int64) int64  // body ở file .s

// Đây là cách các package như crypto, math/big hoạt động
// Dùng SIMD instructions để tăng tốc gấp 4-8x so với Go thuần
```

---

### 7. `cgo` — gọi C function từ Go

```go
/*
#include <stdio.h>
#include <stdlib.h>

int add(int a, int b) {
    return a + b;
}

void greet(const char* name) {
    printf("Hello, %s!\n", name);
}
*/
import "C"  // import đặc biệt — PHẢI ngay sau comment

import "unsafe"

func main() {
    // Gọi C function
    result := C.add(3, 4)
    fmt.Println(int(result))  // 7

    // Truyền Go string sang C
    name := C.CString("World")
    defer C.free(unsafe.Pointer(name))  // PHẢI free thủ công!
    C.greet(name)
}

// Build: go build (tự detect cgo)
// Cross-compile sẽ phức tạp hơn khi dùng cgo
```

---

### 8. Build Constraints — function chỉ compile trên OS nhất định

```go
//go:build linux || darwin
// +build linux darwin   ← cú pháp cũ (Go < 1.17)

package main

func getPID() int {
    return syscall.Getpid()  // chỉ có trên Unix
}

// File khác: pid_windows.go
//go:build windows

func getPID() int {
    return os.Getpid()  // Windows implementation
}

// Tên file cũng là constraint!
// os_linux.go     → chỉ compile trên Linux
// os_windows.go   → chỉ compile trên Windows
// os_test.go      → chỉ compile khi test
```

---

### 9. Benchmark & Profile Functions

```go
// *_test.go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {  // b.N tự điều chỉnh
        add(100, 200)
    }
}

// Chạy: go test -bench=. -benchmem -cpuprofile=cpu.prof

// Sub-benchmarks
func BenchmarkSort(b *testing.B) {
    sizes := []int{100, 1000, 10000}
    for _, size := range sizes {
        b.Run(fmt.Sprintf("size-%d", size), func(b *testing.B) {
            data := makeData(size)
            b.ResetTimer()  // không tính thời gian setup
            for i := 0; i < b.N; i++ {
                sort.Ints(data)
            }
        })
    }
}

// pprof — profiling function call
import _ "net/http/pprof"  // blank import để register handlers

func main() {
    go http.ListenAndServe(":6060", nil)
    // Truy cập: http://localhost:6060/debug/pprof/
    // go tool pprof http://localhost:6060/debug/pprof/heap
}
```

---

### 10. Function Table / vtable — cách interface hoạt động bên dưới

```go
// Interface trong Go thực ra là 2 pointers:
// 1. *itab  — trỏ tới type info + method table
// 2. *data  — trỏ tới actual data

// Minh họa bằng reflect
type Animal interface{ Sound() string }
type Dog struct{}
func (d Dog) Sound() string { return "Woof" }

var a Animal = Dog{}

// Bên trong memory:
// a = { itab: *{type: Dog, methods: [Sound]}, data: *Dog{} }

// Dynamic dispatch — gọi method qua vtable
// Có overhead nhỏ so với direct call
// Đây là lý do interface{} trong hot loop nên tránh

// Kiểm tra bằng unsafe
type iface struct {
    tab  unsafe.Pointer  // *itab
    data unsafe.Pointer  // *data
}

ptr := (*iface)(unsafe.Pointer(&a))
fmt.Printf("itab: %p, data: %p\n", ptr.tab, ptr.data)
```

---

### Tổng kết Phần 5 — mức độ cần biết

| Topic | Khi nào cần |
|-------|------------|
| Inlining + `//go:noinline` | Viết benchmark chính xác |
| Escape analysis | Optimize allocation, giảm GC |
| Stack growth | Debug memory spike |
| `//go:generate` | Codegen, mock, enum stringer |
| `unsafe` | Zero-copy, hack unexported field |
| Assembly (`.s`) | Crypto, math performance critical |
| `cgo` | Dùng C library từ Go |
| Build constraints | Cross-platform code |
| Benchmark + pprof | Performance tuning production |
| Interface vtable | Hiểu tại sao interface có overhead |

---

## Phần 6: Testing & Tooling

### 1. Table-Driven Tests — chuẩn Go testing

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"positive", 1, 2, 3},
        {"negative", -1, -2, -3},
        {"zero", 0, 0, 0},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := add(tt.a, tt.b)
            if got != tt.expected {
                t.Errorf("add(%d, %d) = %d, want %d", tt.a, tt.b, got, tt.expected)
            }
        })
    }
}
// go test -run TestAdd/negative  ← chạy sub-test cụ thể
```

---

### 2. Fuzz Testing (Go 1.18+) — tự sinh test case

```go
func FuzzReverse(f *testing.F) {
    // Seed corpus — các case ban đầu
    f.Add("hello")
    f.Add("world")

    f.Fuzz(func(t *testing.T, input string) {
        // Go tự sinh hàng nghìn input ngẫu nhiên để tìm bug
        reversed := reverse(input)
        doubleReversed := reverse(reversed)

        if input != doubleReversed {
            t.Errorf("double reverse of %q = %q", input, doubleReversed)
        }
    })
}
// go test -fuzz=FuzzReverse -fuzztime=30s
```

---

### 3. `testing.TB` — interface dùng chung cho Test + Benchmark + Fuzz

```go
// Viết helper dùng được cho cả 3 loại test
func setupDB(tb testing.TB) *sql.DB {
    tb.Helper()  // ← line number lỗi trỏ về caller, không phải helper
    db, err := sql.Open("sqlite3", ":memory:")
    if err != nil {
        tb.Fatalf("failed to open db: %v", err)
    }
    tb.Cleanup(func() {  // ← tự động cleanup sau test
        db.Close()
    })
    return db
}

func TestQuery(t *testing.T)      { db := setupDB(t); _ = db }
func BenchmarkQuery(b *testing.B) { db := setupDB(b); _ = db }
```

---

### 4. `t.Parallel()` — chạy test song song

```go
func TestUserService(t *testing.T) {
    tests := []struct{ name, input string }{
        {"alice", "alice@example.com"},
        {"bob", "bob@example.com"},
    }

    for _, tt := range tests {
        tt := tt  // capture! (quan trọng trước Go 1.22)
        t.Run(tt.name, func(t *testing.T) {
            t.Parallel()  // sub-test chạy song song với nhau
            result := validateEmail(tt.input)
            if !result {
                t.Errorf("expected valid email: %s", tt.input)
            }
        })
    }
}
// Giảm thời gian test suite từ 10s → 2s nếu test độc lập nhau
```

---

### 5. Monkey Patching — swap function lúc test

```go
// Inject dependency qua function variable
var timeNow = time.Now  // package-level var

func isExpired(expiry time.Time) bool {
    return timeNow().After(expiry)  // dùng var thay vì gọi trực tiếp
}

// Trong test — swap function
func TestIsExpired(t *testing.T) {
    timeNow = func() time.Time {
        return time.Date(2025, 1, 1, 0, 0, 0, 0, time.UTC)
    }
    defer func() { timeNow = time.Now }()  // restore sau test

    expiry := time.Date(2024, 1, 1, 0, 0, 0, 0, time.UTC)
    if !isExpired(expiry) {
        t.Error("should be expired")
    }
}
```

---

### 6. `runtime` package — inspect function tại runtime

```go
import "runtime"

func whoCalledMe() string {
    pc, file, line, ok := runtime.Caller(1)  // 1 = caller của hàm này
    if !ok { return "unknown" }

    fn := runtime.FuncForPC(pc)
    return fmt.Sprintf("%s\n  %s:%d", fn.Name(), file, line)
}

func logWithCaller(msg string) {
    fmt.Printf("[%s] %s\n", whoCalledMe(), msg)
}

// Stack trace
func printStackTrace() {
    buf := make([]byte, 4096)
    n := runtime.Stack(buf, false)  // false = chỉ goroutine hiện tại
    fmt.Printf("%s\n", buf[:n])
}
```

---

### 7. `runtime/trace` — visualize function execution

```go
import "runtime/trace"

func main() {
    f, _ := os.Create("trace.out")
    defer f.Close()

    trace.Start(f)
    defer trace.Stop()

    for i := 0; i < 10; i++ {
        go doWork(i)
    }
    time.Sleep(100 * time.Millisecond)
}
// Xem: go tool trace trace.out

// Custom task để trace function cụ thể
func processOrder(ctx context.Context, orderID int) {
    ctx, task := trace.NewTask(ctx, "processOrder")
    defer task.End()

    trace.Log(ctx, "orderID", fmt.Sprint(orderID))

    defer trace.StartRegion(ctx, "validate").End()
    validate(orderID)
}
```

---

### 8. Function signature as Documentation

```go
// ❌ Không rõ ràng
func process(data []byte, flag bool, n int) []byte

// ✅ Dùng type alias để tự document
type UserID int
type PageSize int
type IncludeDeleted bool

func getUsers(id UserID, limit PageSize, deleted IncludeDeleted) []User

// Gọi — tự giải thích mà không cần comment
users := getUsers(
    UserID(42),
    PageSize(10),
    IncludeDeleted(false),
)

// ✅ Option struct thay vì nhiều bool params
type QueryOptions struct {
    Limit          int
    Offset         int
    IncludeDeleted bool
    SortBy         string
}

func getUsers(id UserID, opts QueryOptions) []User
```

---

### 9. `errors.As` / `errors.Is` với function

```go
type NotFoundError struct {
    Resource string
    ID       int
}
func (e *NotFoundError) Error() string {
    return fmt.Sprintf("%s with id %d not found", e.Resource, e.ID)
}

func getUser(id int) (*User, error) {
    if id <= 0 {
        return nil, &NotFoundError{Resource: "user", ID: id}
    }
    return &User{}, nil
}

// Phân biệt loại lỗi — không dùng string comparison!
_, err := getUser(-1)

var notFound *NotFoundError
if errors.As(err, &notFound) {
    fmt.Printf("not found: %s %d\n", notFound.Resource, notFound.ID)
}

// Sentinel errors
var ErrUnauthorized = errors.New("unauthorized")

func checkPermission(role string) error {
    if role != "admin" {
        return fmt.Errorf("role %q: %w", role, ErrUnauthorized)  // wrap
    }
    return nil
}

err = checkPermission("user")
if errors.Is(err, ErrUnauthorized) {  // unwrap tự động
    fmt.Println("access denied")
}
```

---

### 10. Method Chaining — Builder pattern

```go
type Query struct {
    table  string
    wheres []string
    limit  int
    err    error  // sticky error
}

func From(table string) *Query { return &Query{table: table} }

func (q *Query) Where(cond string) *Query {
    if q.err != nil { return q }
    q.wheres = append(q.wheres, cond)
    return q
}

func (q *Query) Limit(n int) *Query {
    if q.err != nil { return q }
    if n <= 0 { q.err = errors.New("limit must be positive"); return q }
    q.limit = n
    return q
}

func (q *Query) Build() (string, error) {
    if q.err != nil { return "", q.err }
    sql := fmt.Sprintf("SELECT * FROM %s", q.table)
    if len(q.wheres) > 0 {
        sql += " WHERE " + strings.Join(q.wheres, " AND ")
    }
    if q.limit > 0 {
        sql += fmt.Sprintf(" LIMIT %d", q.limit)
    }
    return sql, nil
}

// Sử dụng
sql, err := From("users").
    Where("age > 18").
    Where("active = true").
    Limit(10).
    Build()
// SELECT * FROM users WHERE age > 18 AND active = true LIMIT 10
```

---

### 11. `expvar` — expose metrics qua HTTP

```go
import "expvar"

var (
    requestCount  = expvar.NewInt("request_count")
    requestErrors = expvar.NewInt("request_errors")
    latency       = expvar.NewFloat("avg_latency_ms")
)

func handleRequest(w http.ResponseWriter, r *http.Request) {
    requestCount.Add(1)
    start := time.Now()
    defer func() {
        latency.Set(float64(time.Since(start).Milliseconds()))
    }()

    if err := process(r); err != nil {
        requestErrors.Add(1)
        http.Error(w, err.Error(), 500)
        return
    }
    fmt.Fprintln(w, "ok")
}
// GET /debug/vars → {"request_count": 42, "request_errors": 2, "avg_latency_ms": 1.5}
```

---

### 12. `plugin` package — load function từ `.so` lúc runtime

```go
// plugin/greeter.go — build thành .so
package main

func Greet(name string) string {
    return fmt.Sprintf("Hello, %s!", name)
}
// go build -buildmode=plugin -o greeter.so plugin/greeter.go

// main.go — load lúc runtime
p, err := plugin.Open("greeter.so")
if err != nil { log.Fatal(err) }

sym, err := p.Lookup("Greet")
if err != nil { log.Fatal(err) }

greetFn := sym.(func(string) string)
fmt.Println(greetFn("World"))  // Hello, World!
```

> Dùng trong: hot-reload plugins, extensible CLI tools, scripting engines.

---

### Tổng kết Phần 6

| Topic | Highlight |
|-------|-----------|
| Table-driven test | Chuẩn Go, mọi codebase đều dùng |
| Fuzz testing | Go 1.18+ built-in, tìm edge case tự động |
| `testing.TB` + `t.Cleanup` | Helper tái sử dụng không bị leak |
| `t.Parallel()` | Giảm CI time đáng kể |
| Monkey patching | Test code phụ thuộc time/external |
| `runtime.Caller` | Debug, logging với caller info |
| `runtime/trace` | Visualize goroutine timeline |
| Type alias as docs | Self-documenting function signature |
| `errors.As/Is` | Proper error type checking |
| Method chaining | Builder pattern thay operator overloading |
| `expvar` | Zero-cost metrics expose |
| `plugin` | Dynamic function loading lúc runtime |

---

## Phần 7: Concurrency Patterns & Distributed Systems

### 1. Go Memory Model — happens-before guarantee

```go
// NGUY HIỂM: data race không phải lúc nào cũng crash ngay!
var data int
var ready bool

// Goroutine 1
data = 42
ready = true  // compiler/CPU có thể REORDER 2 dòng này!

// Goroutine 2
for !ready {}  // ❌ có thể loop mãi mãi — CPU cache không sync
fmt.Println(data)  // ❌ có thể in ra 0 dù data = 42 đã chạy

// ✅ Dùng channel để establish happens-before
ch := make(chan struct{})

go func() {
    data = 42
    ch <- struct{}{}  // send HAPPENS-BEFORE receive
}()

<-ch
fmt.Println(data)  // ✅ guaranteed 42

// Detect data race
// go run -race main.go
// go test -race ./...
```

---

### 2. Lock-Free Programming với `sync/atomic`

```go
import "sync/atomic"

// ❌ Mutex version — lock overhead
type CounterMutex struct {
    mu  sync.Mutex
    val int64
}
func (c *CounterMutex) Inc() { c.mu.Lock(); c.val++; c.mu.Unlock() }

// ✅ Atomic version — no lock, faster
type CounterAtomic struct {
    val int64
}
func (c *CounterAtomic) Inc()        { atomic.AddInt64(&c.val, 1) }
func (c *CounterAtomic) Load() int64 { return atomic.LoadInt64(&c.val) }

// Compare-And-Swap — nền tảng của lock-free structures
func (c *CounterAtomic) CompareAndSwap(old, new int64) bool {
    return atomic.CompareAndSwapInt64(&c.val, old, new)
}

// atomic.Value — store/load bất kỳ type nào atomically
var config atomic.Value

config.Store(map[string]string{"env": "prod"})  // atomic replace

cfg := config.Load().(map[string]string)  // reader không cần lock!
fmt.Println(cfg["env"])
```

---

### 3. Channel Directions — type safety cho concurrency

```go
func producer(out chan<- int) {  // chỉ được SEND
    for i := 0; i < 5; i++ {
        out <- i
    }
    close(out)  // producer chịu trách nhiệm close
}

func consumer(in <-chan int) {  // chỉ được RECEIVE
    for v := range in {
        fmt.Println(v)
    }
    // in <- 1  // ❌ compile error!
}

func pipeline(in <-chan int, out chan<- int) {
    go func() {
        defer close(out)
        for v := range in {
            out <- v * 2
        }
    }()
}

ch := make(chan int)
go producer(ch)  // chan int tự convert sang chan<- int
consumer(ch)     // chan int tự convert sang <-chan int
```

---

### 4. Semaphore Pattern — giới hạn concurrent function calls

```go
type Semaphore chan struct{}

func NewSemaphore(n int) Semaphore {
    return make(Semaphore, n)
}

func (s Semaphore) Acquire() { s <- struct{}{} }
func (s Semaphore) Release() { <-s }

// Giới hạn chỉ 3 HTTP call cùng lúc
sem := NewSemaphore(3)

var wg sync.WaitGroup
for _, url := range urls {
    url := url
    wg.Add(1)
    go func() {
        defer wg.Done()
        sem.Acquire()
        defer sem.Release()
        fetch(url)  // tối đa 3 goroutine chạy đoạn này
    }()
}
wg.Wait()

// Go 1.21+: golang.org/x/sync/semaphore
sem := semaphore.NewWeighted(3)
sem.Acquire(ctx, 1)
defer sem.Release(1)
```

---

### 5. `errgroup` — quản lý nhiều goroutine + error

```go
import "golang.org/x/sync/errgroup"

func fetchAll(ctx context.Context, urls []string) ([]string, error) {
    g, ctx := errgroup.WithContext(ctx)
    results := make([]string, len(urls))

    for i, url := range urls {
        i, url := i, url
        g.Go(func() error {
            resp, err := fetch(ctx, url)
            if err != nil { return err }  // cancel tất cả goroutine khác!
            results[i] = resp
            return nil
        })
    }

    if err := g.Wait(); err != nil {
        return nil, err
    }
    return results, nil
}

// Giới hạn concurrency
g := new(errgroup.Group)
g.SetLimit(5)  // tối đa 5 goroutine cùng lúc (Go 1.20+)
```

---

### 6. Worker Pool Pattern

```go
type Job struct{ ID int }
type Result struct{ JobID int; Value int }

func workerPool(ctx context.Context, numWorkers int, jobs <-chan Job) <-chan Result {
    results := make(chan Result)

    var wg sync.WaitGroup
    for i := 0; i < numWorkers; i++ {
        wg.Add(1)
        go func(workerID int) {
            defer wg.Done()
            for {
                select {
                case job, ok := <-jobs:
                    if !ok { return }  // channel closed
                    results <- Result{JobID: job.ID, Value: process(job)}
                case <-ctx.Done():
                    return  // context cancelled
                }
            }
        }(i)
    }

    go func() {
        wg.Wait()
        close(results)
    }()

    return results
}
```

---

### 7. Circuit Breaker Pattern

```go
type State int
const (
    Closed   State = iota  // bình thường — cho request qua
    Open                   // đang lỗi — chặn request
    HalfOpen               // thử lại — cho 1 request qua
)

type CircuitBreaker struct {
    mu           sync.Mutex
    state        State
    failures     int
    threshold    int
    timeout      time.Duration
    lastFailTime time.Time
}

func (cb *CircuitBreaker) Call(fn func() error) error {
    cb.mu.Lock()

    switch cb.state {
    case Open:
        if time.Since(cb.lastFailTime) > cb.timeout {
            cb.state = HalfOpen
        } else {
            cb.mu.Unlock()
            return errors.New("circuit breaker open")
        }
    }
    cb.mu.Unlock()

    err := fn()

    cb.mu.Lock()
    defer cb.mu.Unlock()

    if err != nil {
        cb.failures++
        cb.lastFailTime = time.Now()
        if cb.failures >= cb.threshold {
            cb.state = Open
        }
        return err
    }

    cb.failures = 0
    cb.state = Closed
    return nil
}

// Sử dụng
cb := &CircuitBreaker{threshold: 5, timeout: 10 * time.Second}
err := cb.Call(func() error {
    return callExternalService()
})
```

---

### 8. Rate Limiter Pattern

```go
import "golang.org/x/time/rate"

limiter := rate.NewLimiter(rate.Every(time.Second), 10)
// 10 requests/giây, burst tối đa 10

func handleRequest(ctx context.Context) error {
    if err := limiter.Wait(ctx); err != nil {
        return err  // context cancelled
    }
    return process()
}

// Non-blocking check
if !limiter.Allow() {
    return errors.New("rate limit exceeded")
}

// Per-user rate limiting
type UserLimiter struct {
    mu       sync.Mutex
    limiters map[string]*rate.Limiter
}

func (ul *UserLimiter) Get(userID string) *rate.Limiter {
    ul.mu.Lock()
    defer ul.mu.Unlock()

    if l, ok := ul.limiters[userID]; ok {
        return l
    }
    l := rate.NewLimiter(rate.Every(time.Minute), 100)
    ul.limiters[userID] = l
    return l
}
```

---

### 9. Event-Driven / Pub-Sub với Function

```go
type EventBus struct {
    mu          sync.RWMutex
    subscribers map[string][]func(data interface{})
}

func NewEventBus() *EventBus {
    return &EventBus{subscribers: make(map[string][]func(interface{}))}
}

func (eb *EventBus) Subscribe(event string, fn func(interface{})) func() {
    eb.mu.Lock()
    defer eb.mu.Unlock()
    eb.subscribers[event] = append(eb.subscribers[event], fn)

    // Trả về unsubscribe function
    return func() {
        eb.mu.Lock()
        defer eb.mu.Unlock()
        subs := eb.subscribers[event]
        for i, f := range subs {
            if reflect.ValueOf(f).Pointer() == reflect.ValueOf(fn).Pointer() {
                eb.subscribers[event] = append(subs[:i], subs[i+1:]...)
                return
            }
        }
    }
}

func (eb *EventBus) Publish(event string, data interface{}) {
    eb.mu.RLock()
    subs := eb.subscribers[event]
    eb.mu.RUnlock()

    for _, fn := range subs {
        go fn(data)  // async
    }
}

// Sử dụng
bus := NewEventBus()

unsubscribe := bus.Subscribe("user.created", func(data interface{}) {
    user := data.(*User)
    sendWelcomeEmail(user)
})

bus.Subscribe("user.created", func(data interface{}) {
    user := data.(*User)
    createDefaultSettings(user)
})

bus.Publish("user.created", &User{Name: "Alice"})
defer unsubscribe()
```

---

### 10. `go:linkname` — access private function của package khác

```go
//go:build ignore

package main

import (
    _ "unsafe"  // PHẢI import unsafe
    _ "runtime"
)

//go:linkname nanotime runtime.nanotime
func nanotime() int64  // truy cập private function của runtime!

func main() {
    fmt.Println(nanotime())  // nanoseconds từ runtime internal
}

// Thực tế hay gặp trong:
// - time package dùng runtime.nanotime
// - sync package dùng runtime internal
// - testing framework
```

---

### 11. Functional Programming Patterns

```go
// Pipeline với generics (Go 1.18+)
func Pipeline[T any](input T, fns ...func(T) T) T {
    result := input
    for _, fn := range fns {
        result = fn(result)
    }
    return result
}

result := Pipeline(
    "  Hello, World!  ",
    strings.TrimSpace,
    strings.ToLower,
    func(s string) string { return strings.ReplaceAll(s, " ", "_") },
)
// "hello,_world!"

// Curry
func Curry[A, B, C any](fn func(A, B) C) func(A) func(B) C {
    return func(a A) func(B) C {
        return func(b B) C {
            return fn(a, b)
        }
    }
}

add := func(a, b int) int { return a + b }
add5 := Curry(add)(5)
fmt.Println(add5(3))   // 8
fmt.Println(add5(10))  // 15

// Either type — thay vì (T, error)
type Either[L, R any] struct {
    left  *L
    right *R
}

func Right[L, R any](val R) Either[L, R] { return Either[L, R]{right: &val} }
func Left[L, R any](val L) Either[L, R]  { return Either[L, R]{left: &val} }

func (e Either[L, R]) IsRight() bool { return e.right != nil }
```

---

### 12. Compile-time assertions với Function

```go
// Đảm bảo interface được implement tại COMPILE TIME
type Animal interface {
    Sound() string
    Move()
}

type Dog struct{}
func (d Dog) Sound() string { return "Woof" }
// func (d Dog) Move() {}  // ← quên implement

// Compile-time check — không tốn runtime cost
var _ Animal = Dog{}         // ❌ compile error nếu Dog chưa implement đủ
var _ Animal = (*Dog)(nil)   // check pointer type

// Dùng trong package để bắt lỗi sớm
var _ io.Reader  = (*MyReader)(nil)
var _ io.Writer  = (*MyWriter)(nil)
var _ fmt.Stringer = (*MyType)(nil)

// Kiểm tra constant tại compile time
const MaxSize = 1024
var _ [MaxSize - 1]struct{}  // compile error nếu MaxSize < 1
```

---

### Tổng kết Phần 7

| Pattern | Khi nào quan trọng |
|---------|-------------------|
| Memory Model + happens-before | Mọi concurrent code |
| `sync/atomic` + lock-free | High-throughput services |
| Channel directions | Large codebase, team projects |
| Semaphore pattern | Rate limit goroutines |
| `errgroup` | Parallel tasks với error handling |
| Worker Pool | Job queue, batch processing |
| Circuit Breaker | Microservices, external API calls |
| Rate Limiter | API server, protect downstream |
| Pub/Sub Event Bus | Decoupled architecture |
| `go:linkname` | Low-level library, stdlib internals |
| Functional patterns (Curry, Pipeline) | Data transformation pipelines |
| Compile-time assertions | Catch interface mismatch sớm |

---

## Phần 8: Advanced Function Mechanics — 100% Complete

### 1. Method Value vs Method Expression (chi tiết)

```go
type Greeter struct{ Name string }

func (g Greeter) Hello() string        { return "Hello, " + g.Name }
func (g *Greeter) SetName(n string)    { g.Name = n }

g := Greeter{Name: "Alice"}

// ── METHOD VALUE ──────────────────────────────────────
// Bound to một instance cụ thể — "nhớ" receiver
helloFn := g.Hello       // type: func() string
fmt.Println(helloFn())   // "Hello, Alice"

g.Name = "Bob"
fmt.Println(helloFn())   // "Hello, Alice" ← vẫn là Alice!
                          // vì g là value type, bị copy tại thời điểm bind

// Pointer receiver — bind con trỏ nên thấy thay đổi
setFn := g.SetName       // type: func(string)  — Go tự lấy &g
setFn("Charlie")
fmt.Println(g.Name)      // "Charlie" ✅

// ── METHOD EXPRESSION ─────────────────────────────────
// Unbound — phải truyền receiver thủ công như arg đầu tiên
helloExpr := Greeter.Hello          // type: func(Greeter) string
fmt.Println(helloExpr(g))           // "Charlie"
fmt.Println(helloExpr(Greeter{Name: "Dave"}))  // "Dave"

setExpr := (*Greeter).SetName       // type: func(*Greeter, string)
setExpr(&g, "Eve")
fmt.Println(g.Name)                 // "Eve"

// ── So sánh ───────────────────────────────────────────
// Method Value:      f := instance.Method  → gọi f(args)
// Method Expression: f := Type.Method      → gọi f(instance, args)
```

```go
// Ứng dụng thực tế: dispatch table với Method Expression
type Handler struct{}
func (h Handler) GET(w http.ResponseWriter, r *http.Request)  { /*...*/ }
func (h Handler) POST(w http.ResponseWriter, r *http.Request) { /*...*/ }

h := Handler{}
routes := map[string]func(http.ResponseWriter, *http.Request){
    "GET":  h.GET,   // Method Value — bound to h
    "POST": h.POST,
}
routes[r.Method](w, r)  // dispatch
```

---

### 2. Generic Function — đầy đủ các pattern

```go
// ── Cơ bản ────────────────────────────────────────────
func Map[T, U any](s []T, fn func(T) U) []U {
    out := make([]U, len(s))
    for i, v := range s { out[i] = fn(v) }
    return out
}

func Filter[T any](s []T, fn func(T) bool) []T {
    var out []T
    for _, v := range s { if fn(v) { out = append(out, v) } }
    return out
}

func Reduce[T, U any](s []T, init U, fn func(U, T) U) U {
    acc := init
    for _, v := range s { acc = fn(acc, v) }
    return acc
}

// ── Type Constraint ───────────────────────────────────
type Ordered interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
    ~float32 | ~float64 | ~string
}

func Min[T Ordered](a, b T) T {
    if a < b { return a }
    return b
}

func Contains[T comparable](s []T, val T) bool {
    for _, v := range s { if v == val { return true } }
    return false
}

// ── Tilde (~) — underlying type ───────────────────────
type Celsius float64  // underlying type là float64

func Abs[T ~float64](v T) T {
    if v < 0 { return -v }
    return v
}

Abs(Celsius(-10.5))  // ✅ works vì ~float64
Abs(-10.5)           // ✅ works

// ── Generic với multiple type params ──────────────────
func Zip[A, B any](as []A, bs []B) []struct{ A A; B B } {
    n := min(len(as), len(bs))
    out := make([]struct{ A A; B B }, n)
    for i := range out { out[i] = struct{ A A; B B }{as[i], bs[i]} }
    return out
}

pairs := Zip([]int{1, 2, 3}, []string{"a", "b", "c"})
// [{1 a} {2 b} {3 c}]

// ── Generic struct với method ─────────────────────────
type Result[T any] struct {
    Value T
    Err   error
}

func Ok[T any](v T) Result[T]      { return Result[T]{Value: v} }
func Err[T any](e error) Result[T] { return Result[T]{Err: e} }

func (r Result[T]) IsOk() bool     { return r.Err == nil }
func (r Result[T]) Unwrap() T {
    if r.Err != nil { panic(r.Err) }
    return r.Value
}

res := Ok(42)
fmt.Println(res.IsOk())    // true
fmt.Println(res.Unwrap())  // 42
```

---

### 3. Constructor Function Pattern (`NewType`)

```go
// ── Basic Constructor ──────────────────────────────────
type Logger struct {
    prefix  string
    level   int
    output  io.Writer
}

// Không thể tạo Logger "broken" từ bên ngoài
func NewLogger(prefix string) *Logger {
    return &Logger{
        prefix: prefix,
        level:  1,
        output: os.Stdout,  // default
    }
}

// ── Validation trong Constructor ──────────────────────
type Port int

func NewPort(n int) (Port, error) {
    if n < 1 || n > 65535 {
        return 0, fmt.Errorf("invalid port: %d", n)
    }
    return Port(n), nil
}

// ── Constructor + Functional Options (kết hợp) ────────
type DB struct {
    dsn         string
    maxConns    int
    timeout     time.Duration
    readOnly    bool
}

type DBOption func(*DB)

func WithMaxConns(n int) DBOption     { return func(d *DB) { d.maxConns = n } }
func WithTimeout(t time.Duration) DBOption { return func(d *DB) { d.timeout = t } }
func WithReadOnly() DBOption          { return func(d *DB) { d.readOnly = true } }

func NewDB(dsn string, opts ...DBOption) (*DB, error) {
    if dsn == "" {
        return nil, errors.New("dsn required")
    }
    db := &DB{dsn: dsn, maxConns: 10, timeout: 30 * time.Second}
    for _, opt := range opts { opt(db) }
    return db, nil
}

db, err := NewDB("postgres://localhost/mydb",
    WithMaxConns(50),
    WithTimeout(5*time.Second),
    WithReadOnly(),
)

// ── Interface Constructor — trả về interface ──────────
type Cache interface {
    Get(key string) ([]byte, bool)
    Set(key string, val []byte)
}

// Trả về interface thay vì concrete type → dễ mock/swap
func NewCache(maxSize int) Cache {
    if maxSize <= 0 {
        return &noopCache{}
    }
    return &lruCache{maxSize: maxSize}
}
```

---

### 4. IIFE với `defer` — pattern cực kỳ hữu ích

```go
// ── IIFE cơ bản ───────────────────────────────────────
result := func() int {
    return 42
}()  // gọi ngay lập tức

// ── IIFE + defer để cleanup trong loop ────────────────
// ❌ Vấn đề: defer trong loop không chạy mỗi iteration!
for _, file := range files {
    f, _ := os.Open(file)
    defer f.Close()  // ❌ chỉ chạy khi HÀM CHỨA return, không phải mỗi loop
}

// ✅ Giải pháp: wrap bằng IIFE
for _, file := range files {
    func() {
        f, err := os.Open(file)
        if err != nil { return }
        defer f.Close()  // ✅ chạy khi IIFE return — mỗi iteration
        process(f)
    }()
}

// ── IIFE + defer để đo thời gian ──────────────────────
func doWork() {
    defer func(start time.Time) {
        fmt.Printf("took: %v\n", time.Since(start))
    }(time.Now())  // time.Now() được evaluate NGAY LÚC defer gọi, không phải lúc chạy

    time.Sleep(100 * time.Millisecond)
}

// ── IIFE + defer để lock/unlock ngay trong block ──────
func (s *Service) updateConfig(key, val string) {
    func() {
        s.mu.Lock()
        defer s.mu.Unlock()
        s.config[key] = val
    }()
    // mu đã được unlock tại đây — không block phần còn lại
    s.notifyListeners(key)
}

// ── IIFE để init complex variable ─────────────────────
var routes = func() map[string]http.HandlerFunc {
    m := make(map[string]http.HandlerFunc)
    m["/health"] = healthHandler
    m["/api/users"] = usersHandler
    // ... setup phức tạp
    return m
}()

// ── IIFE + goroutine ──────────────────────────────────
for i := 0; i < 5; i++ {
    go func(n int) {  // IIFE nhận n để tránh closure bug
        fmt.Println(n)
    }(i)
}
```

---

### 5. Function Returning Multiple Functions

```go
// ── Getter/Setter pair ────────────────────────────────
func makeCounter(init int) (increment func(), decrement func(), get func() int) {
    count := init
    increment = func() { count++ }
    decrement = func() { count-- }
    get       = func() int { return count }
    return
}

inc, dec, get := makeCounter(0)
inc(); inc(); inc()
dec()
fmt.Println(get())  // 2

// ── Subscribe/Unsubscribe pair ─────────────────────────
func makeToggle() (on func(), off func(), isOn func() bool) {
    state := false
    on    = func() { state = true }
    off   = func() { state = false }
    isOn  = func() bool { return state }
    return
}

// ── Open/Close resource pair ──────────────────────────
func connectDB(dsn string) (query func(string) []Row, close func() error, err error) {
    db, err := sql.Open("postgres", dsn)
    if err != nil { return nil, nil, err }

    query = func(sql string) []Row {
        rows, _ := db.Query(sql)
        return scanRows(rows)
    }
    close = db.Close
    return
}

queryFn, closeFn, err := connectDB("postgres://...")
if err != nil { log.Fatal(err) }
defer closeFn()

rows := queryFn("SELECT * FROM users")

// ── Encode/Decode pair ────────────────────────────────
func makeCodec(secret string) (encode func(string) string, decode func(string) string) {
    key := []byte(secret)
    encode = func(s string) string { return xorEncrypt([]byte(s), key) }
    decode = func(s string) string { return xorEncrypt([]byte(s), key) }  // xor là symmetric
    return
}

encode, decode := makeCodec("mysecret")
encrypted := encode("hello world")
fmt.Println(decode(encrypted))  // "hello world"

// ── Start/Stop service pair ───────────────────────────
func makeServer(addr string) (start func() error, stop func(context.Context) error) {
    srv := &http.Server{Addr: addr}
    start = func() error { return srv.ListenAndServe() }
    stop  = srv.Shutdown
    return
}

start, stop := makeServer(":8080")
go start()
defer stop(context.Background())
```

---

### 6. Closure Memory Model — chi tiết bên dưới

```go
// ── Closure capture by REFERENCE, không phải by VALUE ──
x := 10
fn := func() int { return x }
x = 20
fmt.Println(fn())  // 20 ← capture reference đến x, không phải value 10

// ── Vì sao? — closure giữ pointer đến biến gốc ─────────
// Bên dưới Go compiler làm:
// type closureEnv struct { x *int }
// fn = func(env *closureEnv) int { return *env.x }

// ── Bug kinh điển: loop closure ───────────────────────
results := make([]func() int, 3)

// ❌ Tất cả cùng trỏ đến 1 biến i
for i := 0; i < 3; i++ {
    results[i] = func() int { return i }
}
fmt.Println(results[0](), results[1](), results[2]())  // 3 3 3

// ✅ Fix 1: shadow variable
for i := 0; i < 3; i++ {
    i := i  // tạo biến MỚI mỗi iteration
    results[i] = func() int { return i }
}
fmt.Println(results[0](), results[1](), results[2]())  // 0 1 2

// ✅ Fix 2: truyền qua parameter
for i := 0; i < 3; i++ {
    results[i] = func(n int) func() int {
        return func() int { return n }
    }(i)
}

// ✅ Fix 3: Go 1.22+ — loop variable scoped per iteration tự động!
// (không cần "i := i" nữa trong Go 1.22+)

// ── Closure escape lên heap ────────────────────────────
func makeAdder(x int) func(int) int {
    // x PHẢI escape lên heap vì closure sống lâu hơn stack frame của makeAdder
    return func(y int) int { return x + y }
}
// go build -gcflags="-m" sẽ báo: "x escapes to heap"

// ── Closure và goroutine leak ──────────────────────────
func startWorker(ctx context.Context) {
    data := make([]byte, 1<<20)  // 1MB

    go func() {
        // ❌ Nếu goroutine không bao giờ exit → data leak 1MB mãi mãi
        for {
            select {
            case <-ctx.Done():
                return  // ✅ luôn có exit condition
            default:
                process(data)
            }
        }
    }()
}
```

---

### 7. Function Call Cost — chi phí thực sự

```go
// ── Direct call — rẻ nhất ─────────────────────────────
func add(a, b int) int { return a + b }
result := add(1, 2)  // ~1ns, có thể bị inline → 0ns overhead

// ── Interface call — dynamic dispatch ─────────────────
type Adder interface{ Add(int, int) int }
var a Adder = myAdder{}
result = a.Add(1, 2)  // ~2-3ns — phải lookup vtable

// ── Function variable call ────────────────────────────
fn := func(a, b int) int { return a + b }
result = fn(1, 2)  // ~2ns — indirect call qua pointer

// ── Closure call — thêm env lookup ───────────────────
x := 10
cl := func(a int) int { return a + x }
result = cl(1)  // ~2-3ns — dereference closure env

// ── Reflection call — đắt nhất ───────────────────────
fv := reflect.ValueOf(add)
fv.Call([]reflect.Value{reflect.ValueOf(1), reflect.ValueOf(2)})
// ~100-200ns — tránh trong hot path!

// ── Benchmark thực tế ─────────────────────────────────
// BenchmarkDirect    1000000000   0.3 ns/op
// BenchmarkInterface  500000000   2.1 ns/op
// BenchmarkClosure    500000000   2.3 ns/op
// BenchmarkReflect      5000000   210 ns/op
```

---

### 8. Inline Optimization — kiểm soát compiler

```go
// ── Compiler tự quyết định inline khi hàm đủ đơn giản ──
func double(x int) int { return x * 2 }  // ← sẽ bị inline

// Kiểm tra: go build -gcflags="-m=2" ./...
// Output: can inline double

// ── Điều kiện KHÔNG được inline ───────────────────────
// 1. Hàm có loop
func sumSlice(s []int) int {
    total := 0
    for _, v := range s { total += v }
    return total  // ❌ không inline vì có for loop
}

// 2. Hàm gọi recover()
func safe() (err error) {
    defer func() {
        if r := recover(); r != nil { err = fmt.Errorf("%v", r) }
    }()
    return  // ❌ không inline vì có recover
}

// 3. Hàm quá lớn (> ~80 AST nodes)

// ── Directives ─────────────────────────────────────────
//go:noinline  // ← ngăn inline — dùng khi benchmark
func expensiveButSmall(x int) int { return x * x }

// go:inline directive (Go 1.21+) — gợi ý compiler
//go:inline
func hotPath(x int) int { return x*x + x + 1 }

// ── Tại sao quan trọng? ────────────────────────────────
// Inline loại bỏ:
// 1. Function call overhead (push/pop stack frame)
// 2. Argument passing overhead
// 3. Return value overhead
// → Cho phép compiler tối ưu thêm (constant folding, dead code elimination)
```

---

### Tổng kết Phần 8

| Topic | Điểm quan trọng |
|-------|----------------|
| Method Value | Bound to instance — copy nếu value receiver |
| Method Expression | Unbound — nhận receiver như arg đầu tiên |
| Generic Function | `[T constraint]` — viết 1 lần, dùng mọi type |
| Tilde `~` constraint | Match cả custom type với cùng underlying type |
| `NewType` constructor | Enforce invariant, validation, default values |
| Interface constructor | Trả về interface → dễ mock, loose coupling |
| IIFE + defer in loop | Tránh defer leak trong loop |
| IIFE timing | `defer func(t time.Time){...}(time.Now())` |
| Multiple function return | Getter/Setter, Open/Close, Encode/Decode pairs |
| Closure capture | By reference — không phải by value! |
| Loop closure bug | `i := i` hoặc Go 1.22+ fix tự động |
| Closure goroutine leak | Luôn có exit condition khi closure dùng trong goroutine |
| Function call cost | Direct < Interface ≈ Closure << Reflect |
| Inline control | `//go:noinline` để benchmark, `//go:inline` để hint |

---

## Tổng kết toàn bộ

| Phần | Nội dung | Mức độ |
|------|----------|--------|
| **Phần 1** | Regular, Variadic, Closure, Method, Recursive, init() | Cơ bản — phải biết |
| **Phần 2** | Pass by pointer, Pointer receiver, Function pointer | Quan trọng — hay dùng |
| **Phần 3** | defer, panic/recover, Middleware, Functional Options, Goroutine | Nâng cao — production cần |
| **Phần 4** | Method Set Rules, Generics, reflect, context, sync.Once | Chuyên sâu — library/framework |
| **Phần 5** | Inlining, Escape analysis, unsafe, cgo, Assembly, pprof | Expert — performance critical |
| **Phần 6** | Table test, Fuzz, testing.TB, Monkey patch, runtime, expvar, plugin | Tooling & Testing |
| **Phần 7** | Memory Model, atomic, errgroup, Worker Pool, Circuit Breaker, Rate Limiter, Pub/Sub | Concurrency & Distributed |
| **Phần 8** | Method Value/Expression, Generic patterns, NewType, IIFE+defer, Multi-func return, Closure memory, Call cost, Inline | Advanced Mechanics — 100% complete |

---

## Full Learning Roadmap

```
┌─────────────────────────────────────────────────────┐
│                    GO FUNCTIONS                      │
│              100% Complete Reference                 │
├─────────────────────────────────────────────────────┤
│ BASICS          Regular, Variadic, Named Return      │
│                 Anonymous / IIFE, Closure            │
│                 Recursion, Method, init()            │
├─────────────────────────────────────────────────────┤
│ POINTERS        Pass by pointer, Pointer receiver    │
│                 Return pointer, Function pointer     │
│                 Pointer in closure                   │
├─────────────────────────────────────────────────────┤
│ PATTERNS        defer/panic/recover                  │
│                 Middleware, Functional Options       │
│                 Memoization, Goroutine               │
│                 Method chaining, Builder             │
│                 NewType Constructor                  │
├─────────────────────────────────────────────────────┤
│ ADVANCED        Generics + Tilde constraint          │
│                 reflect, context, sync.Once          │
│                 Method Value vs Expression           │
│                 Function type as interface           │
│                 Multiple function return             │
│                 IIFE + defer patterns                │
├─────────────────────────────────────────────────────┤
│ CONCURRENCY     Memory Model, happens-before         │
│                 atomic / lock-free                   │
│                 Channel direction, Semaphore         │
│                 errgroup, Worker Pool                │
│                 Circuit Breaker, Rate Limiter        │
│                 Pub/Sub, Event Bus                   │
├─────────────────────────────────────────────────────┤
│ INTERNALS       Closure memory model                 │
│                 Loop closure bug + fixes             │
│                 Escape analysis                      │
│                 Inline optimization                  │
│                 Function call cost                   │
│                 Stack growth, unsafe                 │
│                 cgo, Assembly, go:linkname           │
│                 runtime/trace, pprof                 │
├─────────────────────────────────────────────────────┤
│ FP PATTERNS     Pipeline, Curry, Either              │
│                 Compile-time assertions              │
│                 expvar, plugin (.so)                 │
└─────────────────────────────────────────────────────┘

Beginner
├── Regular / Variadic / Anonymous / IIFE
├── Multiple return / Named return
├── Closure / Recursion
└── init() / Method

Intermediate
├── Pointer receiver vs Value receiver
├── defer / panic / recover / IIFE+defer
├── Higher-order / Middleware
├── Functional Options / NewType Constructor
└── Goroutine / Channel patterns

Advanced
├── Generics + Tilde + Generic struct
├── Method Value vs Method Expression
├── Function returning multiple functions
├── Fuzz Testing / Table Testing
├── Method Set + Interface rules
├── context propagation
├── sync.Once / sync.Pool
├── reflect
└── Monkey patching

Expert
├── Closure memory model / goroutine leak
├── Loop closure bug (Go 1.22 fix)
├── Function call cost (Direct/Interface/Reflect)
├── Inline optimization (//go:noinline)
├── Memory Model / happens-before
├── Lock-free / atomic / CAS
├── Worker Pool / errgroup
├── Circuit Breaker / Rate Limiter
├── Escape analysis
├── unsafe / zero-copy
├── cgo / Assembly / go:linkname
├── runtime/trace / pprof
├── runtime.SetFinalizer
├── iter.Seq (Go 1.23+)
├── Trampoline pattern
└── plugin (.so)
```

---

## Phần 9: Phần còn thiếu — 100% Complete

### 1. `sync.Map` — concurrent map không cần mutex

```go
// Khi nào dùng sync.Map thay vì map + Mutex?
// ✅ Read-heavy workload
// ✅ Key được ghi 1 lần, đọc nhiều lần
// ✅ Nhiều goroutine đọc/ghi key KHÁC nhau
// ❌ Nếu toàn write → dùng mutex+map nhanh hơn

var m sync.Map

// Store
m.Store("user:1", &User{Name: "Alice"})
m.Store("user:2", &User{Name: "Bob"})

// Load
if val, ok := m.Load("user:1"); ok {
    user := val.(*User)
    fmt.Println(user.Name)  // Alice
}

// LoadOrStore — atomic get-or-create
actual, loaded := m.LoadOrStore("user:3", &User{Name: "Charlie"})
// loaded = false → "Charlie" được store
// loaded = true  → trả về value đã có, không store

// LoadAndDelete — atomic get-and-remove
if val, ok := m.LoadAndDelete("user:1"); ok {
    fmt.Println("deleted:", val.(*User).Name)
}

// Range — iterate (không đảm bảo thứ tự)
m.Range(func(key, value any) bool {
    fmt.Printf("%v: %v\n", key, value)
    return true  // return false để dừng
})

// Delete
m.Delete("user:2")

// Ứng dụng thực tế: cache connection pool theo host
var connPool sync.Map

func getConn(host string) net.Conn {
    if conn, ok := connPool.Load(host); ok {
        return conn.(net.Conn)
    }
    conn, _ := net.Dial("tcp", host)
    actual, _ := connPool.LoadOrStore(host, conn)
    return actual.(net.Conn)
}
```

---

### 2. `sync.RWMutex` — read/write lock pattern

```go
type SafeStore struct {
    mu   sync.RWMutex
    data map[string]string
}

// Nhiều goroutine có thể Read cùng lúc
func (s *SafeStore) Get(key string) (string, bool) {
    s.mu.RLock()          // chỉ block khi có writer
    defer s.mu.RUnlock()
    v, ok := s.data[key]
    return v, ok
}

// Chỉ 1 goroutine Write — block tất cả reader và writer
func (s *SafeStore) Set(key, val string) {
    s.mu.Lock()
    defer s.mu.Unlock()
    s.data[key] = val
}

func (s *SafeStore) Delete(key string) {
    s.mu.Lock()
    defer s.mu.Unlock()
    delete(s.data, key)
}

// GetOrCreate — upgrade từ RLock lên Lock
func (s *SafeStore) GetOrCreate(key, defaultVal string) string {
    // 1. Thử đọc trước — rẻ hơn
    s.mu.RLock()
    if v, ok := s.data[key]; ok {
        s.mu.RUnlock()
        return v
    }
    s.mu.RUnlock()

    // 2. Không có → lock để write
    s.mu.Lock()
    defer s.mu.Unlock()
    // Double-check sau khi lock (ai đó có thể đã tạo)
    if v, ok := s.data[key]; ok {
        return v
    }
    s.data[key] = defaultVal
    return defaultVal
}

// So sánh performance
// sync.Mutex:   Read contention cao khi nhiều goroutine
// sync.RWMutex: Read không block lẫn nhau → tốt hơn cho read-heavy
```

---

### 3. Error wrapping chain với `%w`

```go
// ── Wrap error qua nhiều layer ────────────────────────
var ErrNotFound = errors.New("not found")
var ErrPermission = errors.New("permission denied")

// Layer 1: database
func (r *UserRepo) FindByID(id int) (*User, error) {
    row := r.db.QueryRow("SELECT * FROM users WHERE id = ?", id)
    if err := row.Scan(&u); err == sql.ErrNoRows {
        return nil, fmt.Errorf("user %d: %w", id, ErrNotFound)
    }
    return &u, nil
}

// Layer 2: service
func (s *UserService) GetProfile(id int) (*Profile, error) {
    user, err := s.repo.FindByID(id)
    if err != nil {
        return nil, fmt.Errorf("GetProfile: %w", err)  // wrap thêm context
    }
    return buildProfile(user), nil
}

// Layer 3: handler
func (h *Handler) profileHandler(w http.ResponseWriter, r *http.Request) {
    profile, err := h.svc.GetProfile(42)
    if err != nil {
        // Unwrap để check loại lỗi gốc
        if errors.Is(err, ErrNotFound) {
            http.Error(w, "not found", 404)
            return
        }
        http.Error(w, "internal error", 500)
        return
    }
    json.NewEncoder(w).Encode(profile)
}

// Error message: "GetProfile: user 42: not found"
// errors.Is(err, ErrNotFound) → true  ✅ dù đã wrap 2 lần

// ── Custom error với Unwrap() ─────────────────────────
type ValidationError struct {
    Field   string
    Message string
    Wrapped error
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation failed on %s: %s", e.Field, e.Message)
}

func (e *ValidationError) Unwrap() error { return e.Wrapped }  // chain

// ── errors.Join (Go 1.20+) — nhiều error cùng lúc ────
func validateUser(u *User) error {
    var errs []error
    if u.Name == "" { errs = append(errs, errors.New("name required")) }
    if u.Age < 0   { errs = append(errs, errors.New("age must be positive")) }
    if u.Email == "" { errs = append(errs, errors.New("email required")) }
    return errors.Join(errs...)  // nil nếu slice rỗng
}

err := validateUser(&User{Age: -1})
fmt.Println(err)
// name required
// age must be positive
// email required
```

---

### 4. `defer` + Transaction pattern

```go
// ── Pattern chuẩn: auto rollback/commit ───────────────
func (db *DB) withTx(ctx context.Context, fn func(*sql.Tx) error) (err error) {
    tx, err := db.BeginTx(ctx, nil)
    if err != nil { return err }

    defer func() {
        if p := recover(); p != nil {
            tx.Rollback()
            panic(p)  // re-panic sau khi rollback
        } else if err != nil {
            tx.Rollback()  // fn() trả về lỗi → rollback
        } else {
            err = tx.Commit()  // thành công → commit (có thể ghi đè err!)
        }
    }()

    err = fn(tx)  // named return err — defer đọc được
    return
}

// Sử dụng
err := db.withTx(ctx, func(tx *sql.Tx) error {
    if _, err := tx.Exec("INSERT INTO orders ..."); err != nil {
        return err  // trigger rollback
    }
    if _, err := tx.Exec("UPDATE inventory ..."); err != nil {
        return err  // trigger rollback
    }
    return nil  // trigger commit
})

// ── Pattern với multiple defers ───────────────────────
func processFile(path string) (err error) {
    f, err := os.Open(path)
    if err != nil { return }
    defer func() {
        if cerr := f.Close(); cerr != nil && err == nil {
            err = cerr  // chỉ override err nếu chưa có lỗi
        }
    }()

    lock := acquireLock(path)
    defer lock.Release()  // luôn release dù có lỗi

    // ... process
    return
}
```

---

### 5. Type Assertion & Type Switch

```go
// ── Type Assertion ────────────────────────────────────
var i interface{} = "hello"

// Unsafe — panic nếu sai type
s := i.(string)

// Safe — không panic
s, ok := i.(string)
if !ok {
    fmt.Println("not a string")
}

// ── Type Switch — idiomatic Go ────────────────────────
func describe(i interface{}) string {
    switch v := i.(type) {
    case int:
        return fmt.Sprintf("int: %d", v)
    case string:
        return fmt.Sprintf("string: %q (len=%d)", v, len(v))
    case bool:
        return fmt.Sprintf("bool: %v", v)
    case []int:
        return fmt.Sprintf("[]int len=%d", len(v))
    case nil:
        return "nil"
    default:
        return fmt.Sprintf("unknown type: %T", v)
    }
}

// ── Ứng dụng: JSON unmarshaling ───────────────────────
func parseJSON(data map[string]interface{}) {
    for key, val := range data {
        switch v := val.(type) {
        case float64:   // JSON number → float64
            fmt.Printf("%s = %f\n", key, v)
        case string:
            fmt.Printf("%s = %q\n", key, v)
        case bool:
            fmt.Printf("%s = %v\n", key, v)
        case map[string]interface{}:
            fmt.Printf("%s = nested object\n", key)
            parseJSON(v)  // recursive
        case []interface{}:
            fmt.Printf("%s = array[%d]\n", key, len(v))
        }
    }
}

// ── Type switch với interface ─────────────────────────
type Shape interface{ Area() float64 }
type Circle struct{ R float64 }
type Rect struct{ W, H float64 }

func (c Circle) Area() float64 { return math.Pi * c.R * c.R }
func (r Rect) Area() float64   { return r.W * r.H }

func printShape(s Shape) {
    switch v := s.(type) {
    case Circle:
        fmt.Printf("Circle radius=%.2f area=%.2f\n", v.R, v.Area())
    case Rect:
        fmt.Printf("Rect %gx%g area=%.2f\n", v.W, v.H, v.Area())
    }
}
```

---

### 6. Blank Identifier `_` patterns

```go
// ── Bỏ return value không cần ────────────────────────
_, err := fmt.Println("hi")  // bỏ n (số bytes written)
_, cancel := context.WithTimeout(ctx, 5*time.Second)
defer cancel()

// ── Import side-effect only ───────────────────────────
import _ "net/http/pprof"          // register /debug/pprof handlers
import _ "github.com/lib/pq"       // register postgres driver
import _ "github.com/mattn/go-sqlite3"  // register sqlite driver

// Driver tự đăng ký với database/sql trong init():
// func init() { sql.Register("postgres", &Driver{}) }

// ── Bỏ loop variable ─────────────────────────────────
for _, v := range slice { process(v) }   // bỏ index
for i := range slice { process(i) }      // bỏ value (Go 1.22+: for i := range n)
for range 5 { doWork() }                 // Go 1.22+: không cần variable

// ── Compile-time interface check ─────────────────────
var _ io.Reader   = (*MyReader)(nil)
var _ http.Handler = (*MyHandler)(nil)
var _ fmt.Stringer = MyType{}

// ── Bỏ field trong struct literal ────────────────────
type Config struct{ Host, Port, Token string }
cfg := Config{Host: "localhost", Port: "8080"}
_ = cfg.Token  // explicit "tôi biết Token trống"

// ── Trong test: đảm bảo không dùng result ────────────
func TestSideEffect(t *testing.T) {
    _ = createUser("alice")  // chỉ test side effect, không cần return value
}
```

---

### 7. `//go:generate` thực tế — wire, protoc, sqlc

```go
// ── Wire — Dependency Injection ───────────────────────
// wire.go
//go:generate wire

func InitializeApp() (*App, error) {
    wire.Build(
        NewDB,
        NewUserRepo,
        NewUserService,
        NewHTTPServer,
        NewApp,
    )
    return &App{}, nil
}
// go generate → tự sinh wire_gen.go với code DI đầy đủ

// ── protobuf / gRPC ───────────────────────────────────
// service.proto
//go:generate protoc --go_out=. --go-grpc_out=. service.proto

// Tự sinh:
// service.pb.go      — struct definitions
// service_grpc.pb.go — server/client interfaces

// ── sqlc — type-safe SQL ──────────────────────────────
// query.sql
//go:generate sqlc generate

// -- name: GetUser :one
// SELECT * FROM users WHERE id = $1;

// Tự sinh:
// func (q *Queries) GetUser(ctx context.Context, id int32) (User, error)
// Hoàn toàn type-safe, không cần manual scan!

// ── mockgen — generate mock ───────────────────────────
//go:generate mockgen -source=service.go -destination=mock/service_mock.go -package=mock

// Tự sinh:
type MockUserService struct { ctrl *gomock.Controller }
func (m *MockUserService) GetUser(id int) (*User, error) { ... }

// Trong test:
ctrl := gomock.NewController(t)
mock := mock.NewMockUserService(ctrl)
mock.EXPECT().GetUser(42).Return(&User{Name: "Alice"}, nil)

// ── stringer — enum to string ─────────────────────────
//go:generate stringer -type=Status

type Status int
const (
    Pending Status = iota
    Active
    Inactive
)
// Tự sinh: func (s Status) String() string { ... }
fmt.Println(Active)  // "Active" thay vì "1"
```

---

### 8. Recursive type + Visitor Function

```go
// ── Binary Tree với visitor ───────────────────────────
type TreeNode struct {
    Val   int
    Left  *TreeNode
    Right *TreeNode
}

// Truyền function vào recursive → flexible, không hard-code logic
func traverse(node *TreeNode, visit func(int)) {
    if node == nil { return }
    traverse(node.Left, visit)
    visit(node.Val)            // caller quyết định làm gì với val
    traverse(node.Right, visit)
}

// Dùng với nhiều mục đích khác nhau
root := &TreeNode{Val: 5,
    Left:  &TreeNode{Val: 3, Left: &TreeNode{Val: 1}, Right: &TreeNode{Val: 4}},
    Right: &TreeNode{Val: 8},
}

// In tất cả
traverse(root, func(v int) { fmt.Print(v, " ") })  // 1 3 4 5 8

// Tính tổng
sum := 0
traverse(root, func(v int) { sum += v })
fmt.Println(sum)  // 21

// Tìm kiếm
found := false
traverse(root, func(v int) { if v == 4 { found = true } })

// ── JSON-like recursive structure ─────────────────────
type Node struct {
    Type     string
    Value    interface{}
    Children []*Node
}

func walk(n *Node, fn func(*Node)) {
    fn(n)
    for _, child := range n.Children {
        walk(child, fn)  // recursive
    }
}

// ── Linked List với function ──────────────────────────
type ListNode struct {
    Val  int
    Next *ListNode
}

func mapList(head *ListNode, fn func(int) int) *ListNode {
    if head == nil { return nil }
    return &ListNode{
        Val:  fn(head.Val),
        Next: mapList(head.Next, fn),  // recursive map
    }
}
```

---

### 9. `runtime.SetFinalizer` — destructor pattern

```go
// ── Cơ bản ────────────────────────────────────────────
type FileHandle struct {
    fd   int
    path string
}

func OpenFile(path string) *FileHandle {
    fd := syscall.Open(path)
    fh := &FileHandle{fd: fd, path: path}

    // Chạy khi GC collect fh — safety net
    runtime.SetFinalizer(fh, func(f *FileHandle) {
        fmt.Printf("GC closing fd %d (%s)\n", f.fd, f.path)
        syscall.Close(f.fd)
    })
    return fh
}

// Caller nên gọi Close() chủ động
func (fh *FileHandle) Close() error {
    runtime.SetFinalizer(fh, nil)  // xóa finalizer khi close thủ công
    return syscall.Close(fh.fd)
}

// ── Lưu ý quan trọng ─────────────────────────────────
// ❌ Không đảm bảo KHAI thời điểm chạy — có thể không bao giờ chạy
// ❌ Không chạy khi program exit — dùng defer hoặc signal handler
// ❌ Làm chậm GC — object tồn tại thêm ít nhất 1 GC cycle
// ✅ Chỉ dùng như safety net, không phải primary cleanup
// ✅ Tốt cho: C resources, file descriptors, network connections

// ── Xóa finalizer ────────────────────────────────────
runtime.SetFinalizer(obj, nil)  // remove finalizer
```

---

### 10. `iter.Seq` (Go 1.23+) — range over function

```go
import "iter"

// ── iter.Seq — yield từng giá trị ────────────────────
func Fibonacci() iter.Seq[int] {
    return func(yield func(int) bool) {
        a, b := 0, 1
        for {
            if !yield(a) { return }  // yield trả về false → dừng
            a, b = b, a+b
        }
    }
}

for n := range Fibonacci() {
    if n > 100 { break }
    fmt.Print(n, " ")  // 0 1 1 2 3 5 8 13 21 34 55 89
}

// ── iter.Seq2 — yield key-value pair ─────────────────
func Enumerate[T any](s []T) iter.Seq2[int, T] {
    return func(yield func(int, T) bool) {
        for i, v := range s {
            if !yield(i, v) { return }
        }
    }
}

for i, v := range Enumerate([]string{"a", "b", "c"}) {
    fmt.Printf("%d: %s\n", i, v)
}

// ── Lazy pipeline với iter ────────────────────────────
func Filter[T any](seq iter.Seq[T], fn func(T) bool) iter.Seq[T] {
    return func(yield func(T) bool) {
        for v := range seq {
            if fn(v) {
                if !yield(v) { return }
            }
        }
    }
}

func Take[T any](seq iter.Seq[T], n int) iter.Seq[T] {
    return func(yield func(T) bool) {
        count := 0
        for v := range seq {
            if count >= n { return }
            if !yield(v) { return }
            count++
        }
    }
}

// Lấy 5 số Fibonacci chẵn đầu tiên — lazy, không tính trước
evens := Filter(Fibonacci(), func(n int) bool { return n%2 == 0 })
first5 := Take(evens, 5)

for n := range first5 {
    fmt.Print(n, " ")  // 0 2 8 34 144
}
```

---

### 11. Trampoline Pattern — thay thế tail recursion

```go
// ── Vấn đề: Go không optimize tail call ───────────────
// Đệ quy sâu → stack overflow
func factRecursive(n, acc int) int {
    if n <= 1 { return acc }
    return factRecursive(n-1, n*acc)  // Go KHÔNG tối ưu dòng này
}
// factRecursive(100000, 1) → goroutine stack overflow!

// ── Giải pháp: Trampoline ────────────────────────────
// Thay vì gọi đệ quy trực tiếp → trả về "công việc tiếp theo"

type Bounce[T any] struct {
    done  bool
    value T
    next  func() Bounce[T]
}

func Done[T any](v T) Bounce[T]               { return Bounce[T]{done: true, value: v} }
func Next[T any](f func() Bounce[T]) Bounce[T] { return Bounce[T]{next: f} }

func Trampoline[T any](b Bounce[T]) T {
    for !b.done {
        b = b.next()  // iterative — không tốn stack!
    }
    return b.value
}

// Factorial với trampoline
func factTrampoline(n, acc int) Bounce[int] {
    if n <= 1 { return Done[int](acc) }
    return Next(func() Bounce[int] {
        return factTrampoline(n-1, n*acc)
    })
}

result := Trampoline(factTrampoline(100000, 1))
// ✅ Không stack overflow — chạy iterative bên dưới

// ── Phiên bản đơn giản hơn với interface ─────────────
type Thunk func() (int, Thunk)

func runTrampoline(fn Thunk) int {
    var result int
    for fn != nil {
        result, fn = fn()
    }
    return result
}
```

---

### 12. `//go:embed` — nhúng file vào binary

```go
import "embed"

// ── Nhúng single file ─────────────────────────────────
//go:embed config/default.json
var defaultConfig []byte

//go:embed VERSION
var version string  // tự trim newline

// ── Nhúng nhiều file với embed.FS ────────────────────
//go:embed templates
var templateFS embed.FS

//go:embed static/*.css static/*.js
var staticFS embed.FS

//go:embed migrations/*.sql
var migrationsFS embed.FS

// ── Đọc file từ embed.FS ─────────────────────────────
func loadTemplate(name string) (string, error) {
    data, err := templateFS.ReadFile("templates/" + name)
    if err != nil { return "", err }
    return string(data), nil
}

// List files
entries, _ := staticFS.ReadDir("static")
for _, e := range entries {
    fmt.Println(e.Name())
}

// ── Dùng với http.FileServer ──────────────────────────
//go:embed frontend/dist
var frontendFS embed.FS

func main() {
    sub, _ := fs.Sub(frontendFS, "frontend/dist")
    http.Handle("/", http.FileServer(http.FS(sub)))
    http.ListenAndServe(":8080", nil)
}
// Binary tự chứa toàn bộ frontend — deploy 1 file duy nhất!

// ── Dùng với html/template ────────────────────────────
//go:embed templates/*.html
var tmplFS embed.FS

var templates = template.Must(
    template.New("").ParseFS(tmplFS, "templates/*.html"),
)

// ── Lưu ý ────────────────────────────────────────────
// ✅ embed.FS là read-only
// ✅ Hoạt động cả lúc test (go test)
// ❌ Không embed file ngoài module root
// ❌ Không embed symlink
// ❌ Pattern không match → compile error
```

---

### Tổng kết Phần 9

| Topic | Mức độ | Khi nào dùng |
|-------|--------|-------------|
| `sync.Map` | 🔴 Hay dùng | Read-heavy concurrent map |
| `sync.RWMutex` | 🔴 Hay dùng | Phân biệt read/write lock |
| Error wrapping `%w` | 🔴 Production must | Multi-layer error context |
| `errors.Join` | 🔴 Go 1.20+ | Validation nhiều lỗi cùng lúc |
| `defer` + transaction | 🔴 Database code | Auto rollback/commit |
| Type assertion/switch | 🟡 Idiomatic Go | Dynamic type handling |
| Blank `_` patterns | 🟡 Hay gặp | Side-effect import, compile check |
| `go:generate` thực tế | 🟡 Real projects | wire, protoc, sqlc, mockgen |
| Recursive + visitor | 🟡 Algorithm/tree | Tree traversal, AST walking |
| `runtime.SetFinalizer` | 🟢 Safety net | C resource cleanup |
| `iter.Seq` Go 1.23+ | 🟢 Mới | Lazy sequence, pipeline |
| Trampoline pattern | 🟢 Niche | Deep recursion thay thế |
| `//go:embed` | 🟡 Deployment | Nhúng file vào binary |

---

## Tổng kết toàn bộ — FINAL

| Phần | Nội dung | Mức độ |
|------|----------|--------|
| **Phần 1** | Regular, Variadic, Closure, Method, Recursive, init() | Cơ bản |
| **Phần 2** | Pass by pointer, Pointer receiver, Function pointer | Quan trọng |
| **Phần 3** | defer, panic/recover, Middleware, Functional Options, Goroutine | Nâng cao |
| **Phần 4** | Method Set Rules, reflect, context, sync.Once | Chuyên sâu |
| **Phần 5** | Inlining, Escape analysis, unsafe, cgo, Assembly, pprof | Expert |
| **Phần 6** | Table test, Fuzz, testing.TB, Monkey patch, runtime, expvar, plugin | Tooling |
| **Phần 7** | Memory Model, atomic, errgroup, Worker Pool, Circuit Breaker, Rate Limiter | Concurrency |
| **Phần 8** | Method Value/Expression, Generic patterns, NewType, IIFE+defer, Closure memory | Advanced Mechanics |
| **Phần 9** | sync.Map, RWMutex, Error chain, Transaction, Type switch, embed, iter.Seq | Missing pieces |

---

## Full Learning Roadmap — FINAL

```
┌──────────────────────────────────────────────────────────┐
│               GO FUNCTIONS — 100% Complete               │
├──────────────────────────────────────────────────────────┤
│ BASICS       Regular, Variadic, Named Return             │
│              Anonymous / IIFE, Closure, Recursion        │
│              Method, init()                              │
├──────────────────────────────────────────────────────────┤
│ POINTERS     Pass by pointer, Pointer receiver           │
│              Return pointer, Function pointer            │
│              Pointer in closure                          │
├──────────────────────────────────────────────────────────┤
│ PATTERNS     defer/panic/recover, IIFE+defer             │
│              Middleware, Functional Options              │
│              NewType Constructor, Method chaining        │
│              Memoization, Goroutine                      │
├──────────────────────────────────────────────────────────┤
│ ADVANCED     Generics + Tilde + Generic struct           │
│              Method Value vs Expression                  │
│              Function type as interface                  │
│              Multiple function return                    │
│              reflect, context, sync.Once                 │
│              Type assertion / Type switch                │
├──────────────────────────────────────────────────────────┤
│ CONCURRENCY  Memory Model, happens-before                │
│              atomic / lock-free / CAS                    │
│              sync.Map / sync.RWMutex                     │
│              Channel direction, Semaphore                │
│              errgroup, Worker Pool                       │
│              Circuit Breaker, Rate Limiter               │
│              Pub/Sub, Event Bus                          │
├──────────────────────────────────────────────────────────┤
│ ERROR        Error wrapping %w / errors.Join             │
│              errors.Is / errors.As                       │
│              Custom error + Unwrap chain                 │
│              defer + transaction pattern                 │
├──────────────────────────────────────────────────────────┤
│ INTERNALS    Closure memory model / goroutine leak       │
│              Loop closure bug + Go 1.22 fix              │
│              Escape analysis                             │
│              Inline optimization                         │
│              Function call cost                          │
│              Stack growth, unsafe                        │
│              cgo, Assembly, go:linkname                  │
│              runtime/trace, pprof                        │
│              runtime.SetFinalizer                        │
├──────────────────────────────────────────────────────────┤
│ TOOLING      Table/Fuzz test, testing.TB, t.Parallel     │
│              Monkey patching, Benchmark+pprof            │
│              go:generate (wire/protoc/sqlc/mockgen)      │
│              go:embed, go:build constraints              │
│              expvar, plugin (.so)                        │
├──────────────────────────────────────────────────────────┤
│ FP & MODERN  Pipeline, Curry, Either                     │
│              iter.Seq / iter.Seq2 (Go 1.23+)            │
│              Trampoline pattern                          │
│              Recursive + Visitor                         │
│              Compile-time assertions                     │
│              Blank _ patterns                            │
└──────────────────────────────────────────────────────────┘

Beginner
├── Regular / Variadic / Anonymous / IIFE
├── Multiple return / Named return
├── Closure / Recursion
├── init() / Method
└── Blank _ identifier

Intermediate
├── Pointer receiver vs Value receiver
├── defer / panic / recover / IIFE+defer
├── defer + transaction pattern
├── Higher-order / Middleware
├── Functional Options / NewType Constructor
├── Goroutine / Channel patterns
├── Error wrapping %w / errors.Join
└── Type assertion / Type switch

Advanced
├── Generics + Tilde constraint + Generic struct
├── Method Value vs Method Expression
├── Function returning multiple functions
├── Fuzz Testing / Table Testing
├── Method Set + Interface rules
├── context propagation
├── sync.Once / sync.Pool / sync.Map / sync.RWMutex
├── reflect + runtime.Caller
├── Monkey patching
├── go:generate (wire, sqlc, mockgen, protoc)
└── go:embed

Expert
├── Closure memory model / goroutine leak
├── Loop closure bug (Go 1.22 auto-fix)
├── Function call cost (Direct < Interface ≈ Closure << Reflect)
├── Inline optimization (//go:noinline, //go:inline)
├── Memory Model / happens-before
├── Lock-free / atomic / CAS
├── Worker Pool / errgroup
├── Circuit Breaker / Rate Limiter
├── Escape analysis (go build -gcflags="-m")
├── unsafe / zero-copy
├── cgo / Assembly / go:linkname
├── runtime/trace / pprof
├── runtime.SetFinalizer
├── iter.Seq / iter.Seq2 (Go 1.23+)
├── Trampoline pattern
└── plugin (.so)
```
