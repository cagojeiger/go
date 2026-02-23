# 변수 선언 (Variable Declaration)

## 개요

변수(variable)는 값을 저장하는 이름 있는 메모리 공간이다. Go는 `var` 키워드를 사용한 정식 선언과 `:=` 를 사용한 짧은 선언 두 가지 방법을 제공한다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:92-99` — `VarDecl`

## 문법 (EBNF)

```
VarDecl     = "var" ( VarSpec | "(" { VarSpec ";" } ")" ) .
VarSpec     = IdentifierList ( Type [ "=" ExpressionList ] | "=" ExpressionList ) .
ShortVarDecl = IdentifierList ":=" ExpressionList .
```

## 상세 설명

### var 선언

```go
// 타입 명시, 제로값 초기화
var x int           // 0
var s string        // ""
var p *int          // nil

// 타입 명시 + 초기값
var x int = 42
var name string = "Go"

// 타입 추론 (초기값으로부터)
var x = 42          // int
var pi = 3.14       // float64

// 그룹 선언
var (
    host   string = "localhost"
    port   int    = 8080
    debug  bool   = false
)
```

### 짧은 선언 (:=)

함수 내부에서만 사용 가능하다:

```go
x := 42            // var x int = 42 와 동일
name := "Go"       // var name string = "Go" 와 동일
a, b := 1, "hello" // 다중 선언
```

### 제로값 (Zero Value)

Go의 모든 변수는 선언 시 자동으로 제로값으로 초기화된다:

| 타입 | 제로값 |
|------|--------|
| `bool` | `false` |
| 숫자 (`int`, `float64` 등) | `0` |
| `string` | `""` |
| 포인터, 함수, 인터페이스, 슬라이스, 맵, 채널 | `nil` |
| 배열 | 요소별 제로값 |
| 구조체 | 필드별 제로값 |

```go
var i int          // 0
var f float64      // 0
var b bool         // false
var s string       // ""
var p *int         // nil
var sl []int       // nil
var m map[string]int // nil
```

### 다중 대입

```go
// 다중 선언
var a, b, c int

// 다중 대입
a, b = 1, 2

// 변수 교환 (swap)
a, b = b, a

// 함수의 다중 반환값
val, err := strconv.Atoi("42")
```

### := 의 재선언 규칙

`:=`의 좌변에 최소 하나의 새 변수가 있으면 나머지는 재대입된다:

```go
x := 1
x, y := 2, 3   // x는 재대입, y는 새 선언 — OK
// x := 4      // 컴파일 에러: 새 변수 없음
```

### 변수 스코프

```go
x := 1
{
    x := 2          // 새 변수 (외부 x를 가림, shadow)
    fmt.Println(x)  // 2
}
fmt.Println(x)      // 1

// if 조건의 초기문
if err := doSomething(); err != nil {
    fmt.Println(err) // err은 이 블록에서만 유효
}
// fmt.Println(err) // 컴파일 에러: undefined
```

### 패키지 수준 변수

```go
package main

var GlobalVar = "전역" // 패키지 수준 변수 (:= 사용 불가)

func main() {
    localVar := "지역" // 함수 수준 변수
    _ = localVar
}
```

## 예시

```go
package main

import "fmt"

func main() {
    // 다양한 선언 방식
    var a int = 10
    var b = 20
    c := 30

    fmt.Println(a, b, c) // 10 20 30

    // 제로값 활용
    var counts map[string]int
    fmt.Println(counts == nil) // true

    // make로 초기화 후 사용
    counts = make(map[string]int)
    counts["go"] = 1

    // 다중 반환값
    quotient, remainder := divmod(17, 5)
    fmt.Printf("17 / 5 = %d 나머지 %d\n", quotient, remainder)

    // blank identifier로 무시
    _, r := divmod(10, 3)
    fmt.Printf("10 %% 3의 나머지: %d\n", r)
}

func divmod(a, b int) (int, int) {
    return a / b, a % b
}
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 코드의 출력을 예측하시오:

```go
x := 1
if true {
    x := 2
    fmt.Println(x)
}
fmt.Println(x)
```

**힌트:** 내부 블록의 `:=`는 새 변수를 선언한다(shadowing).

### 문제 2 (분석형) ★★☆

다음 코드의 문제점을 찾으시오:

```go
func process() error {
    var err error

    result, err := step1()
    if err != nil {
        return err
    }

    if true {
        result, err := step2(result)
        if err != nil {
            return err
        }
        fmt.Println(result)
    }

    return err
}
```

**힌트:** `if` 블록 내의 `:=`는 외부 `err`을 가리는 새 변수를 만든다.

### 문제 3 (분석형) ★★★

다음 중 컴파일 가능한 코드를 모두 고르시오:

```go
// (A)
var x = 42
x := 43

// (B)
x := 42
x, y := 43, 44

// (C)
var x int
var x int

// (D)
x, y := 1, 2
y, z := 3, 4
```

**힌트:** `:=`은 좌변에 새 변수가 하나 이상 있으면 나머지를 재대입한다. `var`는 재선언 불가.
