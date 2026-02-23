# 식별자 (Identifiers)

## 개요

식별자(identifier)는 변수, 타입, 함수, 패키지 등의 이름을 지정하는 데 사용된다. Go에서 식별자는 문자(letter) 또는 밑줄(`_`)로 시작하며, 그 뒤에 문자, 숫자, 밑줄이 올 수 있다.

> 출처: `src/go/token/token.go:331-341` — `IsIdentifier` 함수

## 문법

```
identifier = letter { letter | unicode_digit } .
letter     = unicode_letter | "_" .
```

- `unicode_letter`: 유니코드 문자 카테고리 "Letter"에 해당하는 모든 문자
- `unicode_digit`: 유니코드 문자 카테고리 "Digit"에 해당하는 모든 문자

## 상세 설명

### 유효한 식별자

```go
x
_x9
myVar
MyFunc
αβ         // 유니코드 문자도 사용 가능
한글변수   // 한글도 유니코드 문자이므로 가능
```

### 유효하지 않은 식별자

```go
9x         // 숫자로 시작 불가
my-var     // 하이픈 사용 불가
my var     // 공백 사용 불가
break      // 키워드는 식별자로 사용 불가
```

### 내보내기 (Exported Identifiers)

Go에서는 **대문자로 시작하는 식별자**가 외부 패키지에서 접근 가능(exported)하다. 소문자로 시작하면 패키지 내부에서만 사용 가능(unexported)하다.

> 출처: `src/go/token/token.go:316-319` — `IsExported` 함수

```go
// 대문자 시작 → 외부에서 접근 가능 (exported)
fmt.Println    // Println은 fmt 패키지에서 내보내진 함수
http.Server    // Server는 exported 타입

// 소문자 시작 → 패키지 내부 전용 (unexported)
myHelper       // 다른 패키지에서 접근 불가
internalCount  // 다른 패키지에서 접근 불가
```

### 빈 식별자 (Blank Identifier)

밑줄(`_`)은 특수한 **빈 식별자**이다. 값을 무시할 때 사용한다.

```go
// 반환값 무시
_, err := os.Open("file.txt")

// 임포트 부수효과만 사용
import _ "net/http/pprof"

// range에서 인덱스 무시
for _, v := range items {
    fmt.Println(v)
}
```

### 미리 선언된 식별자 (Predeclared Identifiers)

Go에는 키워드가 아니지만 미리 선언된 식별자들이 있다. 이들은 재정의할 수 있지만 권장하지 않는다.

> 출처: `src/builtin/builtin.go`

**타입:**
```
bool byte complex64 complex128 error float32 float64
int int8 int16 int32 int64 rune string
uint uint8 uint16 uint32 uint64 uintptr
any comparable
```

**상수:**
```
true false iota
```

**제로값:**
```
nil
```

**함수:**
```
append cap clear close complex copy delete imag len
make max min new panic print println real recover
```

## 예시

```go
package main

import "fmt"

// Exported: 대문자 시작 → 외부 패키지에서 접근 가능
type Person struct {
    Name string // exported 필드
    age  int    // unexported 필드 (소문자)
}

// Exported 함수
func NewPerson(name string, age int) Person {
    return Person{Name: name, age: age}
}

// unexported 함수
func formatAge(p Person) string {
    return fmt.Sprintf("%d살", p.age)
}

func main() {
    p := NewPerson("Alice", 30)
    fmt.Println(p.Name)      // OK: exported 필드
    fmt.Println(formatAge(p)) // OK: 같은 패키지 내
}
```

**출력:**
```
Alice
30살
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 중 유효한 Go 식별자를 모두 고르시오:

```
a) _
b) _123
c) 123abc
d) func
e) myFunc
f) my_func
g) my-func
h) 변수
i) π
```

### 문제 2 (분석형) ★★☆

다음 코드에서 컴파일 에러가 발생한다. 원인을 설명하시오:

```go
// file: mypackage/user.go
package mypackage

type user struct {
    name string
    age  int
}

func newUser(name string, age int) user {
    return user{name: name, age: age}
}
```

```go
// file: main.go
package main

import (
    "fmt"
    "mypackage"
)

func main() {
    u := mypackage.newUser("Alice", 30)
    fmt.Println(u.name)
}
```

**힌트:** `newUser`와 `name`은 소문자로 시작한다.

### 문제 3 (작성형) ★★☆

아래 구조체와 생성자 함수를 작성하시오:

- 구조체 `Rectangle`에 `Width`와 `Height` 필드 (float64, exported)
- 내부 전용 필드 `color` (string, unexported)
- Exported 생성자 함수 `NewRectangle(w, h float64, c string) Rectangle`
- Exported 메서드 `Area() float64`

```go
// 사용 예시 (다른 패키지에서)
r := shapes.NewRectangle(10, 5, "red")
fmt.Println(r.Width)    // 10
fmt.Println(r.Area())   // 50
fmt.Println(r.color)    // 컴파일 에러! unexported
```
