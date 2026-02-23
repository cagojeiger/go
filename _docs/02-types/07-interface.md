# 인터페이스 (Interface)

## 개요

인터페이스(interface)는 메서드 시그니처의 집합으로, 타입이 구현해야 할 동작을 정의한다. Go의 인터페이스는 **암묵적 구현(implicit implementation)** 방식으로, `implements` 키워드 없이 메서드만 구현하면 인터페이스를 만족한다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:288-291` — `InterfaceType`

## 문법 (EBNF)

```
InterfaceType  = "interface" "{" { InterfaceElem ";" } "}" .
InterfaceElem  = MethodElem | TypeElem .
MethodElem     = MethodName Signature .
TypeElem       = TypeTerm { "|" TypeTerm } .
TypeTerm       = Type | UnderlyingType .
UnderlyingType = "~" Type .
```

## 상세 설명

### 인터페이스 정의

```go
type Stringer interface {
    String() string
}

type Reader interface {
    Read(p []byte) (n int, err error)
}
```

### 암묵적 구현

```go
type Dog struct {
    Name string
}

// Dog은 Stringer를 구현 — 선언 없이 메서드만 있으면 됨
func (d Dog) String() string {
    return "Dog: " + d.Name
}

var s Stringer = Dog{Name: "Rex"}  // OK
fmt.Println(s.String())             // Dog: Rex
```

### 빈 인터페이스 (any)

모든 타입은 빈 인터페이스를 만족한다:

```go
var x interface{}   // 또는 var x any
x = 42
x = "hello"
x = []int{1, 2, 3}
```

### 타입 단언 (Type Assertion)

```go
var x interface{} = "hello"

// 기본 형태 — 실패 시 panic
s := x.(string)
fmt.Println(s)  // hello

// 안전한 형태 — ok 패턴
n, ok := x.(int)
fmt.Println(n, ok)  // 0 false
```

### 타입 스위치 (Type Switch)

```go
func describe(x interface{}) string {
    switch v := x.(type) {
    case int:
        return fmt.Sprintf("정수: %d", v)
    case string:
        return fmt.Sprintf("문자열: %q", v)
    case bool:
        return fmt.Sprintf("불린: %t", v)
    default:
        return fmt.Sprintf("기타: %v", v)
    }
}
```

### 인터페이스 합성 (Embedding)

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

// 인터페이스 임베딩으로 합성
type ReadWriter interface {
    Reader
    Writer
}
```

### nil 인터페이스 vs nil 값을 가진 인터페이스

```go
var w io.Writer           // nil 인터페이스 (타입도 nil, 값도 nil)
fmt.Println(w == nil)     // true

var buf *bytes.Buffer     // nil 포인터
w = buf                   // 타입 정보는 있지만 값이 nil
fmt.Println(w == nil)     // false (주의!)
```

### 인터페이스 비교

인터페이스는 내부 타입이 비교 가능하면 `==`로 비교할 수 있다:

```go
var a, b interface{} = 42, 42
fmt.Println(a == b)  // true

var c, d interface{} = []int{1}, []int{1}
// fmt.Println(c == d)  // panic: 슬라이스는 비교 불가
_ = c
_ = d
```

## 예시

```go
package main

import (
    "fmt"
    "math"
)

// Shape 인터페이스
type Shape interface {
    Area() float64
    Perimeter() float64
}

type Circle struct {
    Radius float64
}

func (c Circle) Area() float64 {
    return math.Pi * c.Radius * c.Radius
}

func (c Circle) Perimeter() float64 {
    return 2 * math.Pi * c.Radius
}

type Rectangle struct {
    Width, Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func (r Rectangle) Perimeter() float64 {
    return 2 * (r.Width + r.Height)
}

func printShape(s Shape) {
    fmt.Printf("타입: %T\n", s)
    fmt.Printf("  넓이: %.2f\n", s.Area())
    fmt.Printf("  둘레: %.2f\n", s.Perimeter())
}

func main() {
    shapes := []Shape{
        Circle{Radius: 5},
        Rectangle{Width: 3, Height: 4},
    }
    for _, s := range shapes {
        printShape(s)
    }
}
```

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

`Sorter` 인터페이스를 구현하여 정수 슬라이스를 정렬할 수 있게 하시오:

```go
type Sorter interface {
    Len() int
    Less(i, j int) bool
    Swap(i, j int)
}

type IntSlice []int

// IntSlice가 Sorter를 만족하도록 메서드 구현
```

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
type MyError struct {
    Code    int
    Message string
}

func (e *MyError) Error() string {
    return fmt.Sprintf("[%d] %s", e.Code, e.Message)
}

func mayFail() error {
    var err *MyError = nil
    return err
}

err := mayFail()
fmt.Println(err == nil)
```

**힌트:** `*MyError(nil)`이 `error` 인터페이스로 변환되면 타입 정보가 남아있다.

### 문제 3 (작성형) ★★★

다음 `Cache` 인터페이스와 구현을 완성하시오:

```go
type Cache interface {
    Get(key string) (value interface{}, found bool)
    Set(key string, value interface{})
    Delete(key string)
}

type InMemoryCache struct {
    // 내부 저장소 정의
}

// InMemoryCache가 Cache를 만족하도록 구현
```
