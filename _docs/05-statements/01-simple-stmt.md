# 단순문 (Simple Statement)

## 개요

단순문(simple statement)은 Go에서 가장 기본적인 실행 단위이다. 대입문, 짧은 변수 선언, 송신문, 증감문, 표현식문이 포함된다. 단순문은 `if`, `for`, `switch`의 초기문으로도 사용된다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:339-378` — `SimpleStmt`, `AssignStmt`, `SendStmt`, `ExprStmt`

## 문법 (EBNF)

```
SimpleStmt    = EmptyStmt | ExpressionStmt | SendStmt | IncDecStmt | Assignment | ShortVarDecl .
ExpressionStmt = Expression .
SendStmt      = Channel "<-" Expression .
IncDecStmt    = Expression ( "++" | "--" ) .
Assignment    = ExpressionList assign_op ExpressionList .
assign_op     = [ add_op | mul_op ] "=" .
ShortVarDecl  = IdentifierList ":=" ExpressionList .
```

## 상세 설명

### 대입문 (Assignment)

```go
x = 10           // 단순 대입
x, y = y, x      // 다중 대입 (swap)

// 복합 대입 연산자
x += 5    // x = x + 5
x -= 3    // x = x - 3
x *= 2    // x = x * 2
x /= 4    // x = x / 4
x %= 3    // x = x % 3
x <<= 1   // x = x << 1
x >>= 1   // x = x >> 1
x &= 0xFF // x = x & 0xFF
x |= 0x01 // x = x | 0x01
x ^= 0xFF // x = x ^ 0xFF
x &^= 0x0F // x = x &^ 0x0F
```

### 다중 대입

```go
// 함수 반환값 대입
val, err := strconv.Atoi("42")

// 맵 조회
v, ok := m["key"]

// 채널 수신
v, ok := <-ch

// 타입 단언
s, ok := x.(string)
```

### 짧은 변수 선언 (:=)

```go
x := 42            // 새 변수 선언 + 초기화
a, b := 1, "hello" // 다중

// 재선언 규칙: 좌변에 새 변수가 하나 이상 있어야 함
x, y := 10, 20     // x는 재대입, y는 새 선언
```

### 증감문 (IncDec Statement)

Go의 `++`, `--`는 **문(statement)** 이지 표현식이 아니다:

```go
x++     // x = x + 1
x--     // x = x - 1

// y := x++  // 컴파일 에러: ++는 표현식이 아님
// ++x       // 컴파일 에러: 전위 증감 없음
```

### 송신문 (Send Statement)

```go
ch := make(chan int, 1)
ch <- 42    // 채널에 값 송신
```

### 표현식문 (Expression Statement)

함수 호출이 가장 대표적:

```go
fmt.Println("hello")  // 표현식문
close(ch)             // 표현식문
```

### 초기문으로서의 단순문

`if`, `for`, `switch`에서 초기문(init statement)으로 사용:

```go
// if의 초기문
if err := doSomething(); err != nil {
    return err
}

// switch의 초기문
switch os := runtime.GOOS; os {
case "linux":
    fmt.Println("Linux")
default:
    fmt.Println(os)
}
```

## 예시

```go
package main

import (
    "fmt"
    "strconv"
)

func main() {
    // 다중 대입으로 swap
    a, b := 10, 20
    fmt.Printf("교환 전: a=%d, b=%d\n", a, b)
    a, b = b, a
    fmt.Printf("교환 후: a=%d, b=%d\n", a, b)

    // 복합 대입
    score := 0
    score += 10
    score *= 2
    fmt.Println("점수:", score) // 20

    // 에러 처리 패턴
    if n, err := strconv.Atoi("42"); err != nil {
        fmt.Println("에러:", err)
    } else {
        fmt.Println("숫자:", n)
    }

    // 증감문
    count := 0
    for count < 5 {
        fmt.Print(count, " ")
        count++
    }
    fmt.Println()
}
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 중 컴파일 에러가 발생하는 코드를 모두 고르시오:

```go
x := 10
y := x++     // (A)
++x           // (B)
x += 1        // (C)
x, y := 1, 2 // (D)
```

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
a, b, c := 1, 2, 3
a, b, c = b, c, a
fmt.Println(a, b, c)
```

**힌트:** 다중 대입은 먼저 우변을 모두 평가한 후 좌변에 대입한다.

### 문제 3 (작성형) ★★☆

피보나치 수열의 n번째 값을 다중 대입을 활용하여 구현하시오:

```go
func fibonacci(n int) int {
    // 다중 대입(a, b = b, a+b)을 활용
}

// fibonacci(10) → 55
```
