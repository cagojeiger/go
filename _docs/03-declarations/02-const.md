# 상수 선언 (Constant Declaration)

## 개요

상수(constant)는 컴파일 시점에 결정되는 불변 값이다. Go의 상수는 **타입 없는 상수(untyped constant)** 개념이 있어 높은 정밀도와 유연한 타입 호환성을 제공한다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:69-76` — `ConstDecl`

## 문법 (EBNF)

```
ConstDecl      = "const" ( ConstSpec | "(" { ConstSpec ";" } ")" ) .
ConstSpec      = IdentifierList [ [ Type ] "=" ExpressionList ] .
```

## 상세 설명

### 기본 상수 선언

```go
const pi = 3.14159          // 타입 없는 상수
const e float64 = 2.71828   // 타입 있는 상수

const (
    StatusOK    = 200
    StatusNotFound = 404
)
```

### 타입 없는 상수 (Untyped Constant)

타입이 지정되지 않은 상수는 필요한 문맥에 따라 타입이 결정된다:

```go
const x = 42   // 타입 없는 정수 상수

var i int = x       // OK: int로 사용
var f float64 = x   // OK: float64로 사용
var b byte = x      // OK: byte로 사용
```

타입 있는 상수는 대입 시 타입이 일치해야 한다:

```go
const y int = 42
var f float64 = y   // 컴파일 에러: cannot use y (int) as float64
```

### 상수 표현식

상수는 컴파일 타임에 평가되는 표현식만 사용 가능:

```go
const (
    KB = 1024
    MB = KB * 1024
    GB = MB * 1024
    TB = GB * 1024
)

// 함수 호출은 불가 (len 등 일부 빌트인 제외)
// const x = math.Sqrt(4)  // 컴파일 에러
const s = len("hello")     // OK: 5
```

### iota

`iota`는 `const` 블록 내에서 0부터 시작하여 각 상수 정의마다 1씩 증가하는 카운터이다:

```go
const (
    Sunday    = iota  // 0
    Monday            // 1
    Tuesday           // 2
    Wednesday         // 3
    Thursday          // 4
    Friday            // 5
    Saturday          // 6
)
```

#### iota 활용 패턴

```go
// 비트 플래그
const (
    Read    = 1 << iota  // 1   (0b001)
    Write                // 2   (0b010)
    Execute              // 4   (0b100)
)

// 값 건너뛰기
const (
    _  = iota   // 0 건너뛰기
    A            // 1
    B            // 2
    _            // 3 건너뛰기
    D            // 4
)

// 바이트 단위
const (
    _  = iota
    KB = 1 << (10 * iota)  // 1 << 10 = 1024
    MB                      // 1 << 20
    GB                      // 1 << 30
    TB                      // 1 << 40
)

// 문자열 매핑 (String() 메서드와 함께)
type Color int
const (
    Red Color = iota
    Green
    Blue
)
func (c Color) String() string {
    return [...]string{"Red", "Green", "Blue"}[c]
}
```

### 여러 상수 한 줄에 선언

```go
const a, b, c = 1, 2.0, "three"
```

## 예시

```go
package main

import "fmt"

type Weekday int

const (
    Sunday Weekday = iota
    Monday
    Tuesday
    Wednesday
    Thursday
    Friday
    Saturday
)

func (d Weekday) String() string {
    names := [...]string{
        "일요일", "월요일", "화요일", "수요일",
        "목요일", "금요일", "토요일",
    }
    if d < Sunday || d > Saturday {
        return "알 수 없음"
    }
    return names[d]
}

func (d Weekday) IsWeekend() bool {
    return d == Sunday || d == Saturday
}

func main() {
    for d := Sunday; d <= Saturday; d++ {
        if d.IsWeekend() {
            fmt.Printf("%s: 주말\n", d)
        } else {
            fmt.Printf("%s: 평일\n", d)
        }
    }

    // 타입 없는 상수의 유연성
    const big = 1 << 100
    fmt.Println(float64(big))         // 1.2676506002282294e+30
    // fmt.Println(int64(big))        // 컴파일 에러: overflows int64
}
```

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

HTTP 상태 코드를 `iota`를 활용하여 정의하시오 (100, 200, 301, 400, 404, 500):

```go
type StatusCode int

const (
    // iota와 수식을 사용하여 정의
)
```

**힌트:** iota 값에 상수를 곱하거나 더하여 원하는 값을 만들 수 있다. 또는 그룹을 나눌 수도 있다.

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
const (
    a = iota
    b
    c = iota * 10
    d
)
fmt.Println(a, b, c, d)
```

**힌트:** `c = iota * 10`에서 iota는 2이다. `d`는 이전 표현식(`iota * 10`)을 반복하며 iota=3이다.

### 문제 3 (분석형) ★★★

다음 코드가 컴파일되는지 판단하고 이유를 설명하시오:

```go
const x = 1e1000  // 10^1000

fmt.Println(x)             // (1)
fmt.Println(x / x)         // (2)
fmt.Println(float64(x))    // (3)
```

**힌트:** 타입 없는 상수는 임의 정밀도로 계산된다. 하지만 구체적 타입으로 변환할 때 오버플로가 발생할 수 있다.
