# 연산 (Operations)

## 개요

Go의 연산(operation)은 단항 연산(unary operation)과 이항 연산(binary operation)으로 나뉜다. 연산자의 우선순위와 결합 규칙이 명확하게 정의되어 있다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:232-236` — `Operation`, `src/go/token/token.go:257-280` — 연산자 우선순위

## 문법 (EBNF)

```
Expression    = UnaryExpr | Expression binary_op Expression .
UnaryExpr     = PrimaryExpr | unary_op UnaryExpr .

binary_op     = "||" | "&&" | rel_op | add_op | mul_op .
rel_op        = "==" | "!=" | "<" | "<=" | ">" | ">=" .
add_op        = "+" | "-" | "|" | "^" .
mul_op        = "*" | "/" | "%" | "<<" | ">>" | "&" | "&^" .

unary_op      = "+" | "-" | "!" | "^" | "*" | "&" | "<-" .
```

## 상세 설명

### 연산자 우선순위 (높은 순)

| 우선순위 | 연산자 | 설명 |
|---------|--------|------|
| 5 | `*  /  %  <<  >>  &  &^` | 곱셈류 |
| 4 | `+  -  \|  ^` | 덧셈류 |
| 3 | `==  !=  <  <=  >  >=` | 비교 |
| 2 | `&&` | 논리 AND |
| 1 | `\|\|` | 논리 OR |

같은 우선순위는 왼쪽에서 오른쪽으로 결합:

```go
a + b + c  // (a + b) + c
a * b + c  // (a * b) + c
a || b && c // a || (b && c)  — &&가 ||보다 높음
```

### 산술 연산

```go
// 정수 산술
fmt.Println(10 + 3)   // 13
fmt.Println(10 - 3)   // 7
fmt.Println(10 * 3)   // 30
fmt.Println(10 / 3)   // 3 (정수 나눗셈, 소수 버림)
fmt.Println(10 % 3)   // 1 (나머지)

// 실수 산술
fmt.Println(10.0 / 3.0)  // 3.3333...

// 단항 연산자
x := 5
fmt.Println(+x)  // 5
fmt.Println(-x)  // -5
```

### 비트 연산

```go
a := 0b1100  // 12
b := 0b1010  // 10

fmt.Printf("%04b\n", a & b)   // 1000 (AND)
fmt.Printf("%04b\n", a | b)   // 1110 (OR)
fmt.Printf("%04b\n", a ^ b)   // 0110 (XOR)
fmt.Printf("%04b\n", a &^ b)  // 0100 (AND NOT, 비트 클리어)

// 시프트
fmt.Println(1 << 3)   // 8   (왼쪽 시프트)
fmt.Println(16 >> 2)  // 4   (오른쪽 시프트)

// 비트 NOT (단항 ^)
var x uint8 = 0b1100
fmt.Printf("%08b\n", ^x)  // 11110011
```

### 비교 연산

```go
fmt.Println(1 == 1)   // true
fmt.Println(1 != 2)   // true
fmt.Println(1 < 2)    // true
fmt.Println(2 <= 2)   // true
fmt.Println(3 > 2)    // true
fmt.Println(2 >= 2)   // true

// 문자열 비교 (사전식)
fmt.Println("abc" < "abd")  // true
fmt.Println("abc" == "abc") // true

// 구조체 비교
type Point struct{ X, Y int }
fmt.Println(Point{1, 2} == Point{1, 2})  // true
```

비교 불가능한 타입: 슬라이스, 맵, 함수 (== nil만 가능)

### 논리 연산

```go
fmt.Println(true && false)  // false
fmt.Println(true || false)  // true
fmt.Println(!true)          // false

// 단축 평가 (short-circuit evaluation)
// && : 왼쪽이 false면 오른쪽 평가 안 함
// || : 왼쪽이 true면 오른쪽 평가 안 함
```

### 주소 연산

```go
x := 42
p := &x    // 주소 연산 (address-of)
v := *p    // 역참조 (dereference)
```

### 채널 수신 연산

```go
ch := make(chan int, 1)
ch <- 42
v := <-ch  // 수신 연산 (receive)
```

### 문자열 연결

```go
s := "hello" + " " + "world"
fmt.Println(s)  // hello world

// 대량 연결은 strings.Builder 권장
```

### 타입 변환 (Conversion)

엄밀히는 연산이 아니지만, 표현식의 중요한 부분이다:

```go
var i int = 42
var f float64 = float64(i)
var u uint = uint(f)

// 문자열 ↔ 바이트 슬라이스
b := []byte("hello")
s := string(b)

// 정수 → 문자열 (유니코드 코드포인트)
ch := string(65)    // "A"
ch2 := string(0xD55C) // "한"
```

## 예시

```go
package main

import "fmt"

func main() {
    // 비트 연산: 권한 플래그
    const (
        Read    = 1 << 0  // 001
        Write   = 1 << 1  // 010
        Execute = 1 << 2  // 100
    )

    perm := Read | Write  // 011
    fmt.Printf("권한: %03b\n", perm)

    // 권한 확인
    fmt.Println("읽기 가능:", perm&Read != 0)     // true
    fmt.Println("실행 가능:", perm&Execute != 0)   // false

    // 권한 추가/제거
    perm |= Execute   // 추가
    perm &^= Write    // 제거 (AND NOT)
    fmt.Printf("변경 후: %03b\n", perm)  // 101

    // 비교 연산 활용
    type Version struct {
        Major, Minor, Patch int
    }
    v1 := Version{1, 2, 3}
    v2 := Version{1, 2, 3}
    fmt.Println("같은 버전:", v1 == v2)  // true

    // 오버플로 주의
    var x uint8 = 255
    x++
    fmt.Println("uint8 오버플로:", x)  // 0
}
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 표현식의 결과를 예측하시오:

```go
fmt.Println(2 + 3*4)
fmt.Println((2 + 3) * 4)
fmt.Println(7 / 2)
fmt.Println(7.0 / 2)
fmt.Println(7 % 3)
```

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
x := 0b1010
y := 0b1100
fmt.Println(x & y)
fmt.Println(x | y)
fmt.Println(x ^ y)
fmt.Println(x &^ y)
```

**힌트:** 결과를 10진수로 계산한다. `&^`는 AND NOT (비트 클리어)이다.

### 문제 3 (작성형) ★★★

비트 연산만 사용하여 두 정수를 교환(swap)하는 함수를 작성하시오:

```go
func bitwiseSwap(a, b *int) {
    // 임시 변수 없이, XOR만 사용하여 교환
}
```

**힌트:** `a ^= b; b ^= a; a ^= b`
