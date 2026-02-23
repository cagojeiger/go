# 주석 (Comments)

## 개요

Go는 두 종류의 주석을 지원한다. 주석은 컴파일 시 무시되지만, `//go:` 접두사를 가진 특수 디렉티브(directive)는 컴파일러에 의해 처리된다.

> 출처: `src/cmd/compile/internal/syntax/scanner.go` — 스캐너가 주석과 디렉티브를 처리

## 주석 종류

### 1. 줄 주석 (Line Comment)

`//`로 시작하여 줄 끝까지가 주석이 된다.

```go
// 이것은 줄 주석이다
x := 10 // 인라인 주석도 가능
```

### 2. 블록 주석 (Block Comment)

`/*`로 시작하여 `*/`로 끝난다. 여러 줄에 걸칠 수 있다.

```go
/* 이것은
   블록 주석이다 */

x := /* 표현식 중간에도 가능 */ 10

/*
 * 관례적으로 여러 줄 블록 주석은
 * 각 줄 앞에 *를 붙이기도 한다
 */
```

**주의:** 블록 주석은 중첩할 수 없다.

```go
/* 바깥 /* 안쪽 */ 여기서 에러 */
```

## 문서 주석 (Doc Comments)

선언 바로 앞에 오는 주석은 **문서 주석**으로 인식된다. `godoc` 도구가 이를 추출하여 문서를 생성한다.

```go
// Add는 두 정수를 더한 결과를 반환한다.
// 오버플로를 검사하지 않는다.
func Add(a, b int) int {
    return a + b
}

// User는 사용자 정보를 나타낸다.
type User struct {
    // Name은 사용자의 이름이다.
    Name string
    // Age는 사용자의 나이(세)이다.
    Age int
}
```

### 문서 주석 규칙

1. 선언 바로 위에 작성 (빈 줄 없이)
2. 첫 문장은 선언된 이름으로 시작
3. 완전한 문장으로 작성 (마침표로 끝남)

```go
// Good: 이름으로 시작하는 완전한 문장
// Sort는 슬라이스를 오름차순으로 정렬한다.
func Sort(s []int) { ... }

// Bad: 이름으로 시작하지 않음
// 이 함수는 슬라이스를 정렬한다.
func Sort(s []int) { ... }
```

## 컴파일러 디렉티브 (Compiler Directives)

`//go:` 접두사를 가진 주석은 컴파일러 디렉티브로 처리된다. `//`와 `go:` 사이에 공백이 없어야 한다.

> 출처: `src/cmd/compile/internal/syntax/parser.go:77-86`

### 주요 디렉티브

| 디렉티브 | 설명 |
|----------|------|
| `//go:build` | 빌드 제약 조건 |
| `//go:generate` | 코드 생성 명령 |
| `//go:noinline` | 함수 인라인 금지 |
| `//go:nosplit` | 스택 분할 검사 생략 |
| `//go:linkname` | 심볼 이름 연결 |
| `//go:embed` | 파일 임베딩 |

### 빌드 제약 조건 (Build Constraints)

```go
//go:build linux && amd64

package mypackage
```

이 파일은 Linux AMD64 환경에서만 컴파일된다.

### 코드 생성 (go generate)

```go
//go:generate stringer -type=Color

type Color int

const (
    Red Color = iota
    Green
    Blue
)
```

`go generate` 명령 실행 시 `stringer` 도구가 `Color`의 `String()` 메서드를 자동 생성한다.

### 파일 임베딩 (go embed)

```go
import _ "embed"

//go:embed hello.txt
var helloText string

//go:embed static/*
var staticFiles embed.FS
```

## 예시

```go
// Package calculator는 기본 산술 연산을 제공한다.
package calculator

// Op는 연산의 종류를 나타낸다.
type Op int

//go:generate stringer -type=Op
const (
    Add Op = iota // 덧셈
    Sub           // 뺄셈
    Mul           // 곱셈
    Div           // 나눗셈
)

/*
Calculate는 두 피연산자에 대해 지정된 연산을 수행한다.

op가 Div이고 b가 0이면 panic이 발생한다.
*/
func Calculate(op Op, a, b float64) float64 {
    switch op {
    case Add:
        return a + b
    case Sub:
        return a - b
    case Mul:
        return a * b
    case Div:
        if b == 0 {
            panic("division by zero") // 0으로 나누기 방지
        }
        return a / b
    default:
        panic("unknown operation")
    }
}
```

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

다음 함수에 적절한 문서 주석을 작성하시오 (Go 문서 주석 규칙을 따를 것):

```go
func Reverse(s string) string {
    runes := []rune(s)
    for i, j := 0, len(runes)-1; i < j; i, j = i+1, j-1 {
        runes[i], runes[j] = runes[j], runes[i]
    }
    return string(runes)
}
```

### 문제 2 (분석형) ★★☆

다음 중 컴파일러 디렉티브로 인식되는 것은? 그 이유는?

```go
a) //go:noinline
b) // go:noinline
c) //go: noinline
d) /*go:noinline*/
```

**힌트:** 디렉티브는 `//go:` 형식이어야 하며, `//`와 `go:` 사이에 공백이 없어야 한다.

### 문제 3 (작성형) ★★☆

다음 구조체와 메서드에 Go 문서 주석 규칙에 맞는 주석을 추가하시오:

```go
type Temperature struct {
    Celsius float64
}

func NewTemperature(c float64) Temperature {
    return Temperature{Celsius: c}
}

func (t Temperature) ToFahrenheit() float64 {
    return t.Celsius*9/5 + 32
}

func (t Temperature) String() string {
    return fmt.Sprintf("%.1f°C", t.Celsius)
}
```
