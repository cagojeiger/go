# 타입 선언 (Type Declaration)

## 개요

타입 선언(type declaration)은 기존 타입에 새 이름을 부여하여 의미를 명확히 하거나, 메서드를 정의할 수 있게 한다. Go 1.9부터 타입 별칭(type alias)도 지원한다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:79-87` — `TypeDecl`

## 문법 (EBNF)

```
TypeDecl   = "type" ( TypeSpec | "(" { TypeSpec ";" } ")" ) .
TypeSpec   = AliasDecl | TypeDef .
AliasDecl  = identifier "=" Type .
TypeDef    = identifier [ TypeParameters ] Type .
```

## 상세 설명

### 타입 정의 (Type Definition)

새로운 타입을 생성한다. 기반 타입과 다른 별개의 타입이 된다:

```go
type Celsius float64
type Fahrenheit float64

var c Celsius = 100.0
var f Fahrenheit = 212.0

// c = f              // 컴파일 에러: 타입이 다름
c = Celsius(f)        // 명시적 변환 필요
```

### 타입 별칭 (Type Alias)

기존 타입의 다른 이름일 뿐, 같은 타입이다:

```go
type MyInt = int      // 별칭: MyInt와 int는 완전히 같은 타입

var a int = 42
var b MyInt = a       // 변환 없이 대입 가능
```

표준 라이브러리의 대표적 별칭:

```go
type byte = uint8
type rune = int32
type any = interface{}
```

### 타입 정의 vs 타입 별칭

| 구분 | 타입 정의 (`type T U`) | 타입 별칭 (`type T = U`) |
|------|----------------------|------------------------|
| 새 타입 생성 | O | X (같은 타입) |
| 메서드 정의 | 가능 | 불가 (원본 패키지에서만) |
| 암묵적 변환 | 불가 | 가능 |
| 용도 | 도메인 타입, 메서드 추가 | 점진적 리팩터링, 호환성 |

### 타입 정의에 메서드 추가

```go
type StringSlice []string

func (ss StringSlice) Contains(target string) bool {
    for _, s := range ss {
        if s == target {
            return true
        }
    }
    return false
}

names := StringSlice{"Alice", "Bob", "Charlie"}
fmt.Println(names.Contains("Bob"))  // true
```

### 구조체 타입 정의

```go
type Point struct {
    X, Y float64
}

type User struct {
    ID    int
    Name  string
    Email string
}
```

### 인터페이스 타입 정의

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Stringer interface {
    String() string
}
```

### 그룹 선언

```go
type (
    NodeID   int64
    EdgeID   int64
    Weight   float64
)
```

### 재귀 타입

```go
type Tree struct {
    Value       int
    Left, Right *Tree   // 자기 자신을 참조
}

type LinkedList struct {
    Value int
    Next  *LinkedList
}
```

## 예시

```go
package main

import (
    "fmt"
    "strings"
)

// 도메인 타입 정의
type Email string

func (e Email) Domain() string {
    parts := strings.SplitN(string(e), "@", 2)
    if len(parts) == 2 {
        return parts[1]
    }
    return ""
}

func (e Email) IsValid() bool {
    return strings.Contains(string(e), "@")
}

// 함수 타입 정의
type Handler func(request string) string

func (h Handler) ServeAndLog(req string) string {
    fmt.Printf("[LOG] 요청: %s\n", req)
    resp := h(req)
    fmt.Printf("[LOG] 응답: %s\n", resp)
    return resp
}

func main() {
    email := Email("user@example.com")
    fmt.Println("도메인:", email.Domain())     // example.com
    fmt.Println("유효:", email.IsValid())      // true

    // 함수 타입에 메서드 사용
    greet := Handler(func(req string) string {
        return "Hello, " + req
    })
    greet.ServeAndLog("Go")
}
```

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

`Meter`와 `Feet` 타입을 정의하고 상호 변환 메서드를 구현하시오:

```go
type Meter float64
type Feet float64

// 1 meter = 3.28084 feet
func (m Meter) ToFeet() Feet { /* ... */ }
func (f Feet) ToMeter() Meter { /* ... */ }
```

### 문제 2 (분석형) ★★☆

다음 코드가 컴파일되는지 판단하시오:

```go
type MyInt int
type YourInt = int

var a int = 42
var b MyInt = a      // (1)
var c YourInt = a    // (2)
var d MyInt = YourInt(42) // (3)
```

**힌트:** 타입 정의(`MyInt`)는 새 타입이므로 명시적 변환이 필요하다. 타입 별칭(`YourInt`)은 원래 타입과 동일하다.

### 문제 3 (작성형) ★★★

`sort.Interface`를 구현하는 커스텀 정렬 타입을 작성하시오:

```go
type SortBy[T any] struct {
    Data []T
    Less func(a, b T) bool
}

// sort.Interface의 Len, Less, Swap 메서드 구현
// (참고: 제네릭 타입에는 직접 sort.Interface를 구현할 수 없으므로
//  구체적 타입을 사용하시오)
```
