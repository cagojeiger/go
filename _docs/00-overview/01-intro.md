# Go 언어 개요

## 개요

Go(또는 Golang)는 Google에서 개발한 정적 타입, 컴파일 언어이다. 간결한 문법, 강력한 동시성(concurrency) 지원, 빠른 컴파일 속도가 특징이다.

이 문서 시리즈는 **Go 메인 리포지토리의 소스코드**를 근거로 Go 언어의 문법을 체계적으로 정리한다.

## 소스 파일 구조 (Source File Structure)

Go의 소스 파일은 다음 구조를 따른다:

```
SourceFile = PackageClause ";" { ImportDecl ";" } { TopLevelDecl ";" } .
```

> 출처: `src/cmd/compile/internal/syntax/parser.go:397`

즉, 모든 Go 소스 파일은 반드시 다음 순서로 구성된다:

1. **패키지 선언** (Package clause) — 필수
2. **임포트 선언** (Import declarations) — 0개 이상
3. **최상위 선언** (Top-level declarations) — 0개 이상

### 예시

```go
package main                // 1. 패키지 선언

import (                    // 2. 임포트 선언
    "fmt"
    "math"
)

const pi = math.Pi          // 3. 최상위 선언 (상수)

type Circle struct {         // 3. 최상위 선언 (타입)
    Radius float64
}

var defaultCircle = Circle{} // 3. 최상위 선언 (변수)

func main() {                // 3. 최상위 선언 (함수)
    fmt.Println("Hello, Go!")
    fmt.Println("Pi:", pi)
}
```

## EBNF 표기법 (Notation)

Go 언어 스펙은 **Extended Backus-Naur Form (EBNF)** 의 변형을 사용하여 문법을 기술한다.

> 출처: `doc/go_spec.html:30-50`

```
Syntax      = { Production } .
Production  = production_name "=" [ Expression ] "." .
Expression  = Term { "|" Term } .
Term        = Factor { Factor } .
Factor      = production_name | token [ "…" token ] | Group | Option | Repetition .
Group       = "(" Expression ")" .
Option      = "[" Expression "]" .
Repetition  = "{" Expression "}" .
```

### 기호 의미

| 기호 | 의미 | 예시 |
|------|------|------|
| `=` | 정의 (definition) | `Production = ...` |
| `.` | 규칙 종료 (termination) | `...Expression .` |
| `\|` | 대안 (alternation) | `"a" \| "b"` |
| `()` | 그룹 (grouping) | `( "a" \| "b" ) "c"` |
| `[]` | 선택 (option, 0 또는 1) | `[ "," ]` |
| `{}` | 반복 (repetition, 0회 이상) | `{ "," identifier }` |

### EBNF 읽기 예시

```
IdentifierList = identifier { "," identifier } .
```

이 규칙은 "하나의 식별자 뒤에 0개 이상의 `,식별자`가 올 수 있다"는 의미이다.

- `x` → 유효
- `x, y` → 유효
- `x, y, z` → 유효
- (빈 목록) → 유효하지 않음 (최소 1개 필요)

## 자동 세미콜론 삽입 (Automatic Semicolons)

Go는 C 스타일의 세미콜론(`;`)을 구문 종료자로 사용하지만, 대부분의 세미콜론은 **자동으로 삽입**된다. 스캐너가 줄 끝에서 다음 토큰 중 하나를 만나면 세미콜론을 자동 삽입한다:

- 식별자 (identifier)
- 리터럴 (정수, 실수, 허수, 룬, 문자열)
- 키워드: `break`, `continue`, `fallthrough`, `return`
- 연산자/구분자: `++`, `--`, `)`, `]`, `}`

### 예시

```go
// 사용자가 작성하는 코드
fmt.Println("hello")
x++
return x

// 실제로 컴파일러가 보는 코드
fmt.Println("hello");
x++;
return x;
```

## 문서 시리즈 구성

| 번호 | 카테고리 | 내용 |
|------|----------|------|
| 00 | 개요 | Go 언어 개요, EBNF 표기법, 소스파일 구조 |
| 01 | 기초 | 키워드, 식별자, 리터럴, 연산자, 주석 |
| 02 | 타입 | 기본 타입, 배열, 슬라이스, 맵, 구조체, 포인터, 인터페이스, 채널 |
| 03 | 선언 | 패키지, 임포트, 상수, 변수, 타입, 함수 선언 |
| 04 | 표현식 | 피연산자, 기본 표현식, 복합 리터럴, 연산 |
| 05 | 구문 | 대입, 제어문, 분기, go/defer |
| 06 | 제네릭 | 타입 파라미터, 제약 |
| 07 | 빌트인 | 빌트인 함수 (make, len, append 등) |
| 08 | 요약 | 전체 EBNF 문법 요약 |

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

아래 조건을 만족하는 Go 소스 파일을 작성하시오:

- 패키지 이름: `main`
- `fmt` 패키지를 임포트
- 상수 `greeting`에 `"안녕하세요"` 저장
- `main` 함수에서 `greeting`을 출력

**기대 출력:**
```
안녕하세요
```

### 문제 2 (분석형) ★☆☆

다음 코드에서 컴파일 에러가 발생하는 이유를 설명하시오:

```go
package main

import "fmt"

func main() {
    fmt.Println("hello")
}
import "math"
```

**힌트:** Go 소스 파일의 구조 규칙 (`SourceFile = PackageClause ";" { ImportDecl ";" } { TopLevelDecl ";" }`)을 떠올려 보시오.

### 문제 3 (분석형) ★★☆

다음 코드에서 세미콜론이 자동 삽입되는 위치를 모두 표시하시오:

```go
package main

import "fmt"

func main() {
    x := 10
    if x > 5 {
        fmt.Println(x)
    }
}
```
