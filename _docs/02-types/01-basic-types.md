# 기본 타입 (Basic Types)

## 개요

Go는 정적 타입 언어로, 모든 값은 명확한 타입을 가진다. 기본 타입은 언어에 내장된(predeclared) 타입이다.

> 출처: `src/builtin/builtin.go:15-97`

## 기본 타입 목록

### 불리언 (Boolean)

| 타입 | 설명 | 제로값 |
|------|------|--------|
| `bool` | 참/거짓 | `false` |

```go
var b bool       // false
b = true
b = 1 > 0       // true
```

### 정수 (Integer)

| 타입 | 크기 | 범위 |
|------|------|------|
| `int8` | 8비트 | -128 ~ 127 |
| `int16` | 16비트 | -32,768 ~ 32,767 |
| `int32` | 32비트 | -2,147,483,648 ~ 2,147,483,647 |
| `int64` | 64비트 | -9.2×10¹⁸ ~ 9.2×10¹⁸ |
| `int` | 32 또는 64비트 | 플랫폼 의존 |

| 타입 | 크기 | 범위 |
|------|------|------|
| `uint8` | 8비트 | 0 ~ 255 |
| `uint16` | 16비트 | 0 ~ 65,535 |
| `uint32` | 32비트 | 0 ~ 4,294,967,295 |
| `uint64` | 64비트 | 0 ~ 1.8×10¹⁹ |
| `uint` | 32 또는 64비트 | 플랫폼 의존 |
| `uintptr` | 포인터 크기 | 포인터를 담을 수 있는 크기 |

### 타입 별칭 (Type Aliases)

| 별칭 | 원본 | 용도 |
|------|------|------|
| `byte` | `uint8` | 바이트 데이터 |
| `rune` | `int32` | 유니코드 코드 포인트 |

> 출처: `src/builtin/builtin.go:87-94`

### 실수 (Floating-Point)

| 타입 | 크기 | 정밀도 |
|------|------|--------|
| `float32` | 32비트 | 약 7자리 |
| `float64` | 64비트 | 약 15자리 |

### 복소수 (Complex)

| 타입 | 구성 |
|------|------|
| `complex64` | float32 실수부 + float32 허수부 |
| `complex128` | float64 실수부 + float64 허수부 |

### 문자열 (String)

| 타입 | 설명 |
|------|------|
| `string` | UTF-8 인코딩 바이트 시퀀스, 불변(immutable) |

### 특수 타입

| 타입 | 설명 |
|------|------|
| `any` | `interface{}`의 별칭 (Go 1.18+) |
| `comparable` | 비교 가능한 타입 제약 (제네릭용) |
| `error` | `Error() string` 메서드를 가진 인터페이스 |

## 제로값 (Zero Values)

모든 타입은 선언 시 자동으로 **제로값**으로 초기화된다:

| 타입 분류 | 제로값 |
|----------|--------|
| 불리언 | `false` |
| 정수 | `0` |
| 실수 | `0.0` |
| 복소수 | `0+0i` |
| 문자열 | `""` (빈 문자열) |
| 포인터, 슬라이스, 맵, 채널, 함수, 인터페이스 | `nil` |

## 타입 변환 (Type Conversion)

Go는 암시적 타입 변환을 허용하지 않는다. 반드시 명시적으로 변환해야 한다.

```go
// 문법: Type(expression)
var i int = 42
var f float64 = float64(i)   // int → float64
var u uint = uint(f)         // float64 → uint
```

## 예시

```go
package main

import (
    "fmt"
    "math"
    "unsafe"
)

func main() {
    // 불리언
    var isActive bool
    fmt.Println("bool 제로값:", isActive) // false

    // 정수
    var age int = 30
    var small int8 = 127
    fmt.Println("int:", age, "int8:", small)

    // byte와 rune
    var b byte = 'A'          // uint8
    var r rune = '가'          // int32
    fmt.Printf("byte: %c(%d) rune: %c(%d)\n", b, b, r, r)

    // 실수
    pi := 3.14159
    fmt.Printf("float64: %.5f\n", pi)

    // 복소수
    z := complex(3, 4)
    fmt.Printf("complex: %v, 절대값: %.1f\n", z, math.Sqrt(real(z)*real(z)+imag(z)*imag(z)))

    // 문자열
    var s string
    fmt.Printf("string 제로값: %q\n", s) // ""

    // 타입 크기
    fmt.Println("int 크기:", unsafe.Sizeof(age), "바이트")

    // 명시적 타입 변환
    x := 65
    ch := rune(x)
    fmt.Printf("int %d → rune %c\n", x, ch)

    // 주의: 암시적 변환 불가
    // var f32 float32 = pi  // 에러! float64 → float32 자동 변환 안됨
    var f32 float32 = float32(pi) // OK
    fmt.Println("float32:", f32)
}
```

**출력:**
```
bool 제로값: false
int: 30 int8: 127
byte: A(65) rune: 가(44032)
float64: 3.14159
complex: (3+4i), 절대값: 5.0
string 제로값: ""
int 크기: 8 바이트
int 65 → rune A
float32: 3.14159
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 코드의 출력을 예측하시오:

```go
package main

import "fmt"

func main() {
    var a int
    var b float64
    var c bool
    var d string
    fmt.Println(a, b, c, d)
}
```

### 문제 2 (분석형) ★★☆

다음 코드에서 컴파일 에러가 발생하는 줄을 모두 찾으시오:

```go
package main

func main() {
    var a int = 10
    var b float64 = 3.14
    var c int32 = 100

    d := a + b          // 줄 A
    e := a + c          // 줄 B
    f := a + int(b)     // 줄 C
    g := a + int(c)     // 줄 D
    _ = d; _ = e; _ = f; _ = g
}
```

**힌트:** Go에서 `int`와 `int32`는 크기가 같더라도 서로 다른 타입이다.

### 문제 3 (작성형) ★★☆

다음 함수를 완성하시오:

```go
// SafeAdd는 두 int8 값을 더하되, 오버플로가 발생하면
// (0, false)를 반환하고, 정상이면 (합, true)를 반환한다.
func SafeAdd(a, b int8) (int8, bool) {
    // 힌트: int8 범위는 -128 ~ 127
    // int16으로 변환하여 계산 후 범위 검사
}
```
