# 리터럴 (Literals)

## 개요

리터럴(literal)은 소스 코드에 직접 표기한 값이다. Go에는 5종류의 기본 리터럴이 있다.

> 출처: `src/cmd/compile/internal/syntax/tokens.go:100-106` — `LitKind` 정의

## 리터럴 종류

| LitKind | 이름 | 설명 | 예시 |
|---------|------|------|------|
| `IntLit` | 정수 리터럴 | 정수값 | `42`, `0x1A`, `0o77`, `0b1010` |
| `FloatLit` | 실수 리터럴 | 부동소수점 값 | `3.14`, `1e10`, `.5` |
| `ImagLit` | 허수 리터럴 | 복소수의 허수부 | `2i`, `3.14i` |
| `RuneLit` | 룬 리터럴 | 단일 유니코드 문자 | `'a'`, `'가'`, `'\n'` |
| `StringLit` | 문자열 리터럴 | 문자열 | `"hello"`, `` `raw` `` |

## 상세 설명

### 1. 정수 리터럴 (Integer Literals)

정수 리터럴은 4가지 진법을 지원한다:

| 접두사 | 진법 | 예시 |
|--------|------|------|
| (없음) | 10진수 | `42`, `1_000_000` |
| `0x`, `0X` | 16진수 | `0xFF`, `0x1A_2B` |
| `0o`, `0O` | 8진수 | `0o77`, `0o755` |
| `0b`, `0B` | 2진수 | `0b1010`, `0b1111_0000` |

**밑줄 구분자:** 가독성을 위해 숫자 사이에 `_`를 넣을 수 있다 (의미 없음).

```go
million := 1_000_000       // 1000000
hex := 0xFF_FF             // 65535
binary := 0b1010_0101      // 165
octal := 0o777             // 511
```

### 2. 실수 리터럴 (Float Literals)

```go
pi := 3.14
small := .5          // 0.5
big := 1e10          // 10000000000
precise := 1.23e-4   // 0.000123
hex_float := 0x1.0p10 // 1024.0 (16진수 실수)
```

### 3. 허수 리터럴 (Imaginary Literals)

허수 리터럴은 정수나 실수 뒤에 `i`를 붙여 표현한다. `complex64` 또는 `complex128` 타입과 함께 사용한다.

```go
z1 := 2i             // 0+2i
z2 := 3.14i          // 0+3.14i
z3 := 1 + 2i         // complex128: 1+2i
z4 := complex(3, 4)  // complex128: 3+4i
```

### 4. 룬 리터럴 (Rune Literals)

룬(rune)은 유니코드 코드 포인트를 나타내는 `int32`의 별칭이다. 작은따옴표(`'`)로 감싼다.

```go
ch1 := 'a'      // 97
ch2 := '가'     // 44032
ch3 := '\n'     // 10 (줄바꿈)
ch4 := '\t'     // 9 (탭)
ch5 := '\u0041' // 65 ('A', 유니코드)
ch6 := '\x41'   // 65 ('A', 16진수)
ch7 := '\\'     // 92 (백슬래시)
```

**이스케이프 시퀀스:**

| 시퀀스 | 의미 |
|--------|------|
| `\a` | 경보음 (alert) |
| `\b` | 백스페이스 |
| `\f` | 폼 피드 |
| `\n` | 줄바꿈 |
| `\r` | 캐리지 리턴 |
| `\t` | 수평 탭 |
| `\v` | 수직 탭 |
| `\\` | 백슬래시 |
| `\'` | 작은따옴표 |

### 5. 문자열 리터럴 (String Literals)

Go에는 두 종류의 문자열 리터럴이 있다:

#### 해석된 문자열 (Interpreted String) — 큰따옴표

이스케이프 시퀀스가 해석된다.

```go
s1 := "Hello, World!"
s2 := "탭:\t줄바꿈:\n끝"
s3 := "따옴표: \"Go\""
```

#### 원시 문자열 (Raw String) — 백틱

이스케이프 시퀀스가 해석되지 않는다. 줄바꿈도 그대로 포함된다.

```go
s4 := `Hello,
World!`

s5 := `이스케이프 무시: \n \t \\`

s6 := `정규표현식: \d+\.\d+`
```

## 예시

```go
package main

import "fmt"

func main() {
    // 정수 리터럴
    dec := 42
    hex := 0xFF
    oct := 0o77
    bin := 0b1010
    fmt.Printf("dec=%d hex=%d oct=%d bin=%d\n", dec, hex, oct, bin)

    // 실수 리터럴
    pi := 3.14
    sci := 1.5e3
    fmt.Printf("pi=%.2f sci=%.1f\n", pi, sci)

    // 허수 리터럴
    z := 3 + 4i
    fmt.Printf("complex=%v abs=%.1f\n", z, real(z))

    // 룬 리터럴
    ch := '한'
    fmt.Printf("rune=%c code=%d\n", ch, ch)

    // 문자열 리터럴
    interpreted := "Hello\tWorld\n"
    raw := `Hello\tWorld\n`
    fmt.Print("interpreted: ", interpreted)
    fmt.Println("raw: ", raw)
}
```

**출력:**
```
dec=42 hex=255 oct=63 bin=10
pi=3.14 sci=1500.0
complex=(3+4i) abs=3.0
rune=한 code=54620
interpreted: Hello	World
raw:  Hello\tWorld\n
```

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

다음 값들을 Go 리터럴로 표현하시오:

1. 10진수 255를 16진수로
2. 10진수 8을 2진수로
3. 백만 (1,000,000)을 밑줄 구분자로 가독성 있게
4. 원주율 3.14159를 과학적 표기법으로
5. 문자 'A'의 유니코드 이스케이프

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
package main

import "fmt"

func main() {
    a := 0o10
    b := 0x10
    c := 0b10
    d := 10
    fmt.Println(a, b, c, d)
    fmt.Println(a + b + c + d)
}
```

### 문제 3 (분석형) ★★☆

다음 두 문자열의 차이를 설명하시오:

```go
s1 := "line1\nline2"
s2 := `line1\nline2`
```

`fmt.Println(s1)`과 `fmt.Println(s2)`의 출력은 각각 무엇인가?
