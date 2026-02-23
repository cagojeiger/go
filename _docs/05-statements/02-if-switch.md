# if, switch, type switch

## 개요

Go의 조건문은 `if`와 `switch` 두 가지이다. 삼항 연산자(`?:`)는 없다. `switch`는 값 기반과 타입 기반(type switch) 두 형태가 있다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:405-427` — `IfStmt`, `SwitchStmt`, `TypeSwitchGuard`

## 문법 (EBNF)

```
IfStmt       = "if" [ SimpleStmt ";" ] Expression Block [ "else" ( IfStmt | Block ) ] .
SwitchStmt   = ExprSwitchStmt | TypeSwitchStmt .

ExprSwitchStmt = "switch" [ SimpleStmt ";" ] [ Expression ] "{" { ExprCaseClause } "}" .
ExprCaseClause = ( "case" ExpressionList | "default" ) ":" StatementList .

TypeSwitchStmt   = "switch" [ SimpleStmt ";" ] TypeSwitchGuard "{" { TypeCaseClause } "}" .
TypeSwitchGuard  = [ identifier ":=" ] PrimaryExpr "." "(" "type" ")" .
TypeCaseClause   = ( "case" TypeList | "default" ) ":" StatementList .
```

## 상세 설명

### if 문

```go
// 기본 형태 (괄호 불필요, 중괄호 필수)
if x > 0 {
    fmt.Println("양수")
}

// if-else
if x > 0 {
    fmt.Println("양수")
} else {
    fmt.Println("음수 또는 0")
}

// if-else if-else
if x > 0 {
    fmt.Println("양수")
} else if x < 0 {
    fmt.Println("음수")
} else {
    fmt.Println("0")
}
```

### if의 초기문

조건문 앞에 단순문을 둘 수 있다. 변수의 스코프가 if 블록으로 제한된다:

```go
if err := doSomething(); err != nil {
    fmt.Println("에러:", err)
    return
}
// err은 여기서 접근 불가

if v, ok := cache["key"]; ok {
    fmt.Println("캐시 히트:", v)
}
```

### switch 문 (Expression Switch)

```go
// 기본 형태
switch day {
case "Monday":
    fmt.Println("월요일")
case "Tuesday":
    fmt.Println("화요일")
default:
    fmt.Println("기타")
}

// 여러 값 매칭
switch day {
case "Saturday", "Sunday":
    fmt.Println("주말")
default:
    fmt.Println("평일")
}

// 태그 없는 switch (if-else 체인 대체)
switch {
case score >= 90:
    grade = "A"
case score >= 80:
    grade = "B"
case score >= 70:
    grade = "C"
default:
    grade = "F"
}

// 초기문
switch os := runtime.GOOS; os {
case "linux":
    fmt.Println("Linux")
case "darwin":
    fmt.Println("macOS")
default:
    fmt.Println(os)
}
```

### fallthrough

Go의 switch는 자동으로 break된다. 다음 case로 넘어가려면 `fallthrough`를 명시:

```go
switch n {
case 1:
    fmt.Println("one")
    fallthrough
case 2:
    fmt.Println("two or after one")
    fallthrough
case 3:
    fmt.Println("three or after two")
}
// n=1이면: one, two or after one, three or after two
```

`fallthrough`는 다음 case의 조건을 검사하지 않고 무조건 실행한다.

### type switch (타입 스위치)

인터페이스 값의 구체적 타입에 따라 분기:

```go
func describe(x interface{}) string {
    switch v := x.(type) {
    case int:
        return fmt.Sprintf("정수 %d의 두 배는 %d", v, v*2)
    case string:
        return fmt.Sprintf("문자열 길이: %d", len(v))
    case bool:
        return fmt.Sprintf("불린: %t", v)
    case nil:
        return "nil"
    default:
        return fmt.Sprintf("알 수 없는 타입: %T", v)
    }
}
```

여러 타입을 하나의 case에:

```go
switch x.(type) {
case int, int8, int16, int32, int64:
    fmt.Println("정수 계열")
case float32, float64:
    fmt.Println("실수 계열")
}
```

## 예시

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    // if 초기문: 에러 처리 패턴
    if t := time.Now(); t.Hour() < 12 {
        fmt.Println("오전입니다")
    } else if t.Hour() < 18 {
        fmt.Println("오후입니다")
    } else {
        fmt.Println("저녁입니다")
    }

    // switch: FizzBuzz
    for i := 1; i <= 20; i++ {
        switch {
        case i%15 == 0:
            fmt.Printf("%d: FizzBuzz\n", i)
        case i%3 == 0:
            fmt.Printf("%d: Fizz\n", i)
        case i%5 == 0:
            fmt.Printf("%d: Buzz\n", i)
        }
    }

    // type switch
    values := []interface{}{42, "hello", 3.14, true, nil}
    for _, v := range values {
        fmt.Println(classify(v))
    }
}

func classify(x interface{}) string {
    switch v := x.(type) {
    case int:
        return fmt.Sprintf("int(%d)", v)
    case string:
        return fmt.Sprintf("string(%q)", v)
    case float64:
        return fmt.Sprintf("float64(%.2f)", v)
    case bool:
        return fmt.Sprintf("bool(%t)", v)
    case nil:
        return "nil"
    default:
        return fmt.Sprintf("unknown(%T)", v)
    }
}
```

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

switch를 사용하여 월(month) 번호를 입력받아 해당 월의 일수를 반환하는 함수를 작성하시오 (윤년 무시):

```go
func DaysInMonth(month int) int {
    // switch 사용
}
```

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
x := 3
switch {
case x > 5:
    fmt.Println("A")
case x > 2:
    fmt.Println("B")
    fallthrough
case x > 10:
    fmt.Println("C")
default:
    fmt.Println("D")
}
```

**힌트:** `fallthrough`는 다음 case의 조건을 검사하지 않는다.

### 문제 3 (작성형) ★★★

type switch를 사용하여 다양한 타입의 값을 JSON 문자열로 변환하는 함수를 작성하시오:

```go
func ToJSON(v interface{}) string {
    // int → "42"
    // string → "\"hello\""
    // bool → "true"
    // []interface{} → "[elem1, elem2, ...]" (재귀)
    // nil → "null"
}
```
