# 함수와 메서드 선언 (Function & Method Declaration)

## 개요

함수(function)는 Go 프로그램의 기본 실행 단위이며, 메서드(method)는 특정 타입에 연결된 함수이다. Go의 메서드는 리시버(receiver)를 통해 정의된다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:101-113` — `FuncDecl`

## 문법 (EBNF)

```
FuncDecl     = "func" FuncName [ TypeParameters ] Signature [ FuncBody ] .
FuncName     = identifier .
FuncBody     = Block .

MethodDecl   = "func" Receiver MethodName Signature [ FuncBody ] .
Receiver     = Parameters .
```

## 상세 설명

### 함수 선언

```go
// 기본 함수
func greet(name string) string {
    return "Hello, " + name
}

// 다중 매개변수 (같은 타입 축약)
func add(a, b int) int {
    return a + b
}

// 다중 반환값
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a / b, nil
}

// 이름 있는 반환값
func minMax(nums []int) (min, max int) {
    min, max = nums[0], nums[0]
    for _, n := range nums[1:] {
        if n < min {
            min = n
        }
        if n > max {
            max = n
        }
    }
    return  // naked return
}
```

### 가변 인수 함수 (Variadic)

```go
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

sum(1, 2, 3)           // 6
nums := []int{4, 5}
sum(nums...)           // 슬라이스 전개
```

### 메서드 선언

메서드는 리시버가 있는 함수이다:

```go
type Circle struct {
    Radius float64
}

// 값 리시버 (value receiver)
func (c Circle) Area() float64 {
    return math.Pi * c.Radius * c.Radius
}

// 포인터 리시버 (pointer receiver)
func (c *Circle) Scale(factor float64) {
    c.Radius *= factor
}
```

### 값 리시버 vs 포인터 리시버

| 구분 | 값 리시버 `(c Circle)` | 포인터 리시버 `(c *Circle)` |
|------|----------------------|---------------------------|
| 원본 수정 | 불가 (복사본) | 가능 |
| nil 호출 | 불가 | 가능 |
| 인터페이스 | 값, 포인터 모두 만족 | 포인터만 만족 |

가이드라인:
- 원본을 수정해야 하면 → 포인터 리시버
- 구조체가 크면 → 포인터 리시버 (복사 비용 절감)
- 일관성: 하나라도 포인터 리시버면 → 모두 포인터 리시버

### 메서드 셋 (Method Set)

```go
type T struct{}
func (t T) ValueMethod() {}
func (t *T) PointerMethod() {}

// T의 메서드 셋: {ValueMethod}
// *T의 메서드 셋: {ValueMethod, PointerMethod}
```

### 함수 값 (Function Value)

```go
// 함수를 변수에 대입
fn := add
fmt.Println(fn(3, 4))  // 7

// 메서드를 함수 값으로
c := Circle{Radius: 5}
areaFn := c.Area            // 바운드 메서드
fmt.Println(areaFn())       // 78.53...

// 메서드 표현식
areaExpr := Circle.Area     // 언바운드 메서드
fmt.Println(areaExpr(c))    // 78.53...
```

### defer와 함수

```go
func readFile(path string) ([]byte, error) {
    f, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    defer f.Close()  // 함수 반환 시 실행

    return io.ReadAll(f)
}
```

### init 함수

패키지 초기화 전용 특수 함수:

```go
func init() {
    // 매개변수 없음, 반환값 없음
    // 패키지 로드 시 자동 호출
    // 여러 개 정의 가능
}
```

## 예시

```go
package main

import (
    "fmt"
    "strings"
)

type Builder struct {
    parts []string
}

func NewBuilder() *Builder {
    return &Builder{}
}

func (b *Builder) Add(part string) *Builder {
    b.parts = append(b.parts, part)
    return b  // 메서드 체이닝
}

func (b *Builder) Build() string {
    return strings.Join(b.parts, " ")
}

func (b Builder) String() string {
    return fmt.Sprintf("Builder(%d parts)", len(b.parts))
}

// 에러 처리 패턴
func safeDivide(a, b int) (result int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("panic recovered: %v", r)
        }
    }()
    return a / b, nil
}

func main() {
    // 메서드 체이닝
    sentence := NewBuilder().
        Add("Go").
        Add("is").
        Add("awesome").
        Build()
    fmt.Println(sentence) // Go is awesome

    // 에러 처리
    result, err := safeDivide(10, 0)
    if err != nil {
        fmt.Println("에러:", err)
    } else {
        fmt.Println("결과:", result)
    }
}
```

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

가변 인수를 받아 최댓값을 반환하는 함수를 작성하시오:

```go
func Max(nums ...int) (int, error) {
    // 인수가 없으면 에러 반환
    // 최댓값 반환
}
```

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
type Counter struct {
    n int
}

func (c Counter) Increment() {
    c.n++
}

func (c *Counter) IncrementPtr() {
    c.n++
}

c := Counter{n: 0}
c.Increment()
c.Increment()
c.IncrementPtr()
fmt.Println(c.n)
```

**힌트:** 값 리시버는 복사본에서 동작하므로 원본이 변경되지 않는다.

### 문제 3 (작성형) ★★★

옵션 패턴(functional options pattern)을 구현하시오:

```go
type Server struct {
    host    string
    port    int
    timeout int
}

type Option func(*Server)

func WithHost(host string) Option { /* ... */ }
func WithPort(port int) Option { /* ... */ }
func WithTimeout(timeout int) Option { /* ... */ }

func NewServer(opts ...Option) *Server {
    // 기본값: host="localhost", port=8080, timeout=30
}

// 사용: NewServer(WithHost("0.0.0.0"), WithPort(9090))
```
