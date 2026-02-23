# 키워드 (Keywords)

## 개요

Go 언어에는 **25개의 예약 키워드**(reserved keyword)가 있다. 키워드는 식별자로 사용할 수 없다.

> 출처: `src/cmd/compile/internal/syntax/tokens.go:45-69`

## 키워드 목록

| 분류 | 키워드 |
|------|--------|
| 선언 (Declaration) | `const`, `func`, `import`, `package`, `type`, `var` |
| 복합 타입 (Composite Type) | `chan`, `interface`, `map`, `struct` |
| 제어 흐름 (Control Flow) | `if`, `else`, `for`, `switch`, `case`, `default`, `select` |
| 분기 (Branch) | `break`, `continue`, `fallthrough`, `goto`, `return` |
| 동시성 (Concurrency) | `go`, `defer` |
| 반복 보조 | `range` |

### 전체 25개 (알파벳순)

```
break     case      chan      const     continue
default   defer     else      fallthrough  for
func      go        goto      if        import
interface map       package   range     return
select    struct    switch    type      var
```

## 상세 설명

### 선언 키워드

| 키워드 | 역할 | 예시 |
|--------|------|------|
| `package` | 패키지 선언 | `package main` |
| `import` | 외부 패키지 가져오기 | `import "fmt"` |
| `const` | 상수 선언 | `const pi = 3.14` |
| `var` | 변수 선언 | `var x int` |
| `type` | 타입 선언 | `type Age int` |
| `func` | 함수 선언 | `func add(a, b int) int` |

### 복합 타입 키워드

| 키워드 | 역할 | 예시 |
|--------|------|------|
| `struct` | 구조체 정의 | `type Point struct { X, Y int }` |
| `interface` | 인터페이스 정의 | `type Reader interface { Read([]byte) }` |
| `map` | 맵 타입 | `map[string]int` |
| `chan` | 채널 타입 | `chan int` |

### 제어 흐름 키워드

| 키워드 | 역할 | 예시 |
|--------|------|------|
| `if` / `else` | 조건문 | `if x > 0 { } else { }` |
| `for` | 반복문 (유일한 루프) | `for i := 0; i < 10; i++ { }` |
| `switch` / `case` / `default` | 다중 분기 | `switch x { case 1: ... }` |
| `select` | 채널 다중 분기 | `select { case v := <-ch: ... }` |
| `range` | 컬렉션 순회 | `for k, v := range m { }` |

### 분기/동시성 키워드

| 키워드 | 역할 | 예시 |
|--------|------|------|
| `break` | 루프/switch 탈출 | `break` |
| `continue` | 다음 반복으로 건너뛰기 | `continue` |
| `goto` | 레이블로 점프 | `goto End` |
| `fallthrough` | switch에서 다음 case로 진행 | `fallthrough` |
| `return` | 함수 반환 | `return x + y` |
| `go` | 고루틴 실행 | `go doWork()` |
| `defer` | 함수 종료 시 실행 예약 | `defer file.Close()` |

## 예시

```go
package main

import "fmt"

// const: 상수 선언
const maxRetry = 3

// type + struct: 사용자 정의 타입
type User struct {
    Name string
    Age  int
}

// var: 변수 선언
var defaultUser = User{Name: "guest", Age: 0}

// func: 함수 선언
func greet(u User) string {
    // if/else: 조건문
    if u.Name == "guest" {
        return "Hello, stranger!"
    } else {
        return "Hello, " + u.Name + "!"
    }
}

func main() {
    users := []User{
        {Name: "Alice", Age: 30},
        {Name: "Bob", Age: 25},
        defaultUser,
    }

    // for + range: 반복문
    for _, u := range users {
        msg := greet(u)
        fmt.Println(msg)
    }

    // switch/case/default: 다중 분기
    switch len(users) {
    case 0:
        fmt.Println("No users")
    case 1:
        fmt.Println("One user")
    default:
        fmt.Printf("%d users\n", len(users))
    }
}
```

**출력:**
```
Hello, Alice!
Hello, Bob!
Hello, stranger!
3 users
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 코드에서 컴파일 에러가 발생한다. 원인을 찾으시오:

```go
package main

import "fmt"

func main() {
    var := 10
    fmt.Println(var)
}
```

**힌트:** `var`는 25개 키워드 중 하나이다.

### 문제 2 (작성형) ★★☆

다음 조건을 만족하는 프로그램을 작성하시오:

- `switch`문을 사용하여 정수 변수 `score`에 따라 등급을 출력
- 90 이상: "A", 80 이상: "B", 70 이상: "C", 나머지: "F"
- `fallthrough`는 사용하지 않음

**기대 출력 (score=85일 때):**
```
B
```

### 문제 3 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
package main

import "fmt"

func main() {
    switch 3 {
    case 1:
        fmt.Println("one")
    case 2:
        fmt.Println("two")
    case 3:
        fmt.Println("three")
        fallthrough
    case 4:
        fmt.Println("four")
    case 5:
        fmt.Println("five")
    }
}
```

**힌트:** `fallthrough`는 조건 검사 없이 다음 case 블록을 무조건 실행한다.
