# 1차 표현식 (Primary Expression)

## 개요

1차 표현식(primary expression)은 피연산자에 후위 연산자(셀렉터, 인덱스, 슬라이스, 타입 단언, 호출)를 결합한 것이다. 왼쪽에서 오른쪽으로 결합한다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:190-244` — `SelectorExpr`, `IndexExpr`, `SliceExpr`, `AssertExpr`, `CallExpr`

## 문법 (EBNF)

```
PrimaryExpr =
    Operand |
    Conversion |
    MethodExpr |
    PrimaryExpr Selector |
    PrimaryExpr Index |
    PrimaryExpr Slice |
    PrimaryExpr TypeAssertion |
    PrimaryExpr Arguments .

Selector       = "." identifier .
Index          = "[" Expression [ "," ] "]" .
Slice          = "[" [ Expression ] ":" [ Expression ] "]" |
                 "[" [ Expression ] ":" Expression ":" Expression "]" .
TypeAssertion  = "." "(" Type ")" .
Arguments      = "(" [ ( ExpressionList | Type [ "," ExpressionList ] ) [ "..." ] [ "," ] ] ")" .
```

## 상세 설명

### 셀렉터 (Selector) — `x.f`

구조체 필드 또는 메서드에 접근:

```go
type Person struct {
    Name string
    Age  int
}

p := Person{Name: "Alice", Age: 30}
fmt.Println(p.Name)  // 셀렉터로 필드 접근

// 포인터 자동 역참조
pp := &p
fmt.Println(pp.Name) // (*pp).Name과 동일

// 패키지 멤버 접근
fmt.Println("hello") // fmt 패키지의 Println
```

#### 승격된 필드/메서드

```go
type Inner struct {
    Value int
}
func (i Inner) Hello() string { return "hello" }

type Outer struct {
    Inner  // 임베딩
}

o := Outer{Inner: Inner{Value: 42}}
fmt.Println(o.Value)    // o.Inner.Value (승격)
fmt.Println(o.Hello())  // o.Inner.Hello() (승격)
```

### 인덱스 (Index) — `a[x]`

배열, 슬라이스, 문자열, 맵에서 요소 접근:

```go
// 배열/슬라이스
arr := [3]int{10, 20, 30}
fmt.Println(arr[1])  // 20

// 문자열 (바이트 단위)
s := "hello"
fmt.Println(s[0])    // 104 (byte, 'h')

// 맵
m := map[string]int{"a": 1}
v := m["a"]          // 1
v, ok := m["b"]      // 0, false
```

### 슬라이스 (Slice) — `a[lo:hi]`, `a[lo:hi:max]`

```go
s := []int{0, 1, 2, 3, 4}

s[1:3]    // [1 2]         — 인덱스 1 이상 3 미만
s[:3]     // [0 1 2]       — 처음부터
s[2:]     // [2 3 4]       — 끝까지
s[:]      // [0 1 2 3 4]   — 전체

// full slice expression
s[1:3:4]  // [1 2], cap=3  — 용량 제한
```

문자열도 슬라이싱 가능 (바이트 단위):

```go
s := "hello"
fmt.Println(s[1:4])  // "ell"
```

### 타입 단언 (Type Assertion) — `x.(T)`

인터페이스 값의 구체적 타입을 확인하고 추출:

```go
var x interface{} = "hello"

// 기본 형태 — 실패 시 panic
s := x.(string)
fmt.Println(s)       // hello

// 안전한 형태
s, ok := x.(string)  // "hello", true
n, ok := x.(int)     // 0, false
```

### 호출 (Call) — `f(args)`

```go
// 함수 호출
result := add(3, 4)

// 메서드 호출
p := Person{Name: "Alice"}
name := p.String()

// 가변 인수
fmt.Println("a", "b", "c")

// 슬라이스 전개
args := []interface{}{"a", "b"}
fmt.Println(args...)

// 타입 변환 (conversion)
n := int(3.14)       // 3
s := string(65)      // "A"
b := []byte("hello") // [104 101 108 108 111]
```

### 메서드 표현식 (Method Expression)

```go
type T struct{ name string }
func (t T) Hello() string { return "Hello, " + t.name }

// 메서드 표현식: T.Hello는 func(T) string
f := T.Hello
fmt.Println(f(T{name: "Go"}))  // Hello, Go
```

## 예시

```go
package main

import (
    "fmt"
    "strings"
)

type Text struct {
    content string
}

func (t Text) Upper() Text {
    return Text{strings.ToUpper(t.content)}
}

func (t Text) Trim() Text {
    return Text{strings.TrimSpace(t.content)}
}

func (t Text) String() string {
    return t.content
}

func main() {
    // 메서드 체이닝 (여러 셀렉터 + 호출)
    result := Text{"  hello world  "}.Trim().Upper()
    fmt.Println(result) // HELLO WORLD

    // 인덱스 + 슬라이스 조합
    matrix := [][]int{{1, 2}, {3, 4}, {5, 6}}
    fmt.Println(matrix[1][0])    // 3 (인덱스 중첩)
    fmt.Println(matrix[0:2])     // [[1 2] [3 4]] (슬라이스)

    // 타입 단언 활용
    values := []interface{}{42, "hello", 3.14, true}
    for _, v := range values {
        switch val := v.(type) {
        case int:
            fmt.Printf("int: %d\n", val)
        case string:
            fmt.Printf("string: %s\n", val)
        default:
            fmt.Printf("other: %v\n", val)
        }
    }
}
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 코드의 출력을 예측하시오:

```go
s := "Go언어"
fmt.Println(len(s))
fmt.Println(s[0])
fmt.Println(s[:2])
```

**힌트:** 문자열 인덱스와 슬라이싱은 바이트 단위이다. 한글 한 글자는 UTF-8로 3바이트.

### 문제 2 (분석형) ★★☆

다음 코드가 panic이 발생하는 줄을 찾으시오:

```go
var x interface{} = "hello"

a := x.(string)    // (1)
b, ok := x.(int)   // (2)
c := x.(int)        // (3)
_ = a
_ = b
_ = ok
_ = c
```

### 문제 3 (작성형) ★★★

`Builder` 패턴을 셀렉터 체이닝으로 구현하시오:

```go
type Query struct {
    table  string
    wheres []string
    limit  int
}

func From(table string) *Query { /* ... */ }
func (q *Query) Where(cond string) *Query { /* ... */ }
func (q *Query) Limit(n int) *Query { /* ... */ }
func (q *Query) Build() string { /* SQL 문자열 반환 */ }

// 사용: From("users").Where("age > 18").Where("active = true").Limit(10).Build()
// → "SELECT * FROM users WHERE age > 18 AND active = true LIMIT 10"
```
