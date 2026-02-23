# 피연산자 (Operands)

## 개요

피연산자(operand)는 표현식의 기본 값이다. 리터럴, 식별자(변수/상수/함수명), 괄호 표현식 등이 피연산자에 해당한다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:149-188` — `Name`, `BasicLit`, `FuncLit`, `ParenExpr`

## 문법 (EBNF)

```
Operand    = Literal | OperandName [ TypeArgs ] | "(" Expression ")" .
Literal    = BasicLit | CompositeLit | FuncLit .
BasicLit   = int_lit | float_lit | imaginary_lit | rune_lit | string_lit .
OperandName = identifier | QualifiedIdent .
```

## 상세 설명

### 리터럴 (Literal)

값을 직접 표현하는 표기법:

```go
// 정수 리터럴
42          // 10진수
0b1010      // 2진수 (Go 1.13+)
0o52        // 8진수
0x2A        // 16진수
1_000_000   // 밑줄 구분자 (Go 1.13+)

// 실수 리터럴
3.14
.5
1.
1e10
1.5e-3

// 허수 리터럴
3.14i
1i

// 룬 리터럴
'a'
'\n'
'\u0041'    // 'A'
'\x41'      // 'A'

// 문자열 리터럴
"hello\nworld"      // 해석 문자열 (interpreted)
`hello\nworld`      // 원시 문자열 (raw) — \n이 그대로 출력
```

### 식별자 (Identifier)

변수명, 상수명, 함수명, 타입명 등:

```go
x           // 변수
math.Pi     // 한정 식별자 (qualified identifier)
fmt.Println // 한정 식별자
```

### 함수 리터럴 (Function Literal)

익명 함수(anonymous function)로도 불린다:

```go
// 함수 리터럴
add := func(a, b int) int {
    return a + b
}
fmt.Println(add(3, 4))  // 7

// 즉시 실행 (IIFE)
result := func(x int) int {
    return x * x
}(5)
fmt.Println(result)  // 25
```

### 괄호 표현식

연산 우선순위를 명시적으로 지정:

```go
a := (2 + 3) * 4    // 20
b := 2 + 3 * 4      // 14
```

### 제로값 리터럴 없음

Go에는 `null`이나 `undefined` 리터럴이 없다. `nil`은 미리 선언된 식별자(predeclared identifier)이다:

```go
var p *int = nil        // nil은 리터럴이 아닌 식별자
var s []int = nil
// nil = 42             // 컴파일 에러: 대입 불가 (상수가 아님에도 재대입 금지)
```

## 예시

```go
package main

import "fmt"

func main() {
    // 다양한 리터럴
    fmt.Println(0b1111_0000)  // 240 (2진수)
    fmt.Println(0o17)         // 15 (8진수)
    fmt.Println(0xFF)         // 255 (16진수)

    // 문자열 리터럴 비교
    interpreted := "탭:\t줄바꿈:\n끝"
    raw := `탭:\t줄바꿈:\n끝`
    fmt.Println(interpreted)
    fmt.Println(raw)

    // 함수 리터럴 활용
    ops := map[string]func(int, int) int{
        "+": func(a, b int) int { return a + b },
        "-": func(a, b int) int { return a - b },
        "*": func(a, b int) int { return a * b },
    }

    for op, fn := range ops {
        fmt.Printf("10 %s 3 = %d\n", op, fn(10, 3))
    }
}
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 리터럴들의 타입과 값을 맞추시오:

```go
42        // (a)
42.0      // (b)
0x2A      // (c)
'*'       // (d)
"42"      // (e)
`42`      // (f)
true      // (g)
```

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
s1 := "hello\nworld"
s2 := `hello\nworld`
fmt.Println(len(s1))
fmt.Println(len(s2))
```

**힌트:** 해석 문자열에서 `\n`은 1바이트(줄바꿈 문자), 원시 문자열에서 `\n`은 2바이트(`\`와 `n`).

### 문제 3 (작성형) ★★☆

즉시 실행 함수 리터럴(IIFE)을 사용하여 복잡한 초기화를 수행하시오:

```go
// config를 IIFE로 초기화
config := func() map[string]string {
    // 환경에 따라 다른 설정값 반환
}()
```
