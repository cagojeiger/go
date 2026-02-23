# 복합 리터럴 (Composite Literal)

## 개요

복합 리터럴(composite literal)은 구조체, 배열, 슬라이스, 맵의 값을 한 번에 생성하는 표현식이다. `Type{요소들}` 형태로 작성한다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:163-175` — `CompositeLit`, `KeyValueExpr`

## 문법 (EBNF)

```
CompositeLit  = LiteralType LiteralValue .
LiteralType   = StructType | ArrayType | "[" "..." "]" ElementType |
                SliceType | MapType | TypeName [ TypeArgs ] .
LiteralValue  = "{" [ ElementList [ "," ] ] "}" .
ElementList   = KeyedElement { "," KeyedElement } .
KeyedElement  = [ Key ":" ] Element .
Key           = FieldName | Expression | LiteralValue .
Element       = Expression | LiteralValue .
```

## 상세 설명

### 구조체 리터럴

```go
type Point struct {
    X, Y int
}

// 필드명 지정 (권장)
p1 := Point{X: 10, Y: 20}

// 순서대로 (필드 변경에 취약)
p2 := Point{10, 20}

// 일부 필드만 (나머지는 제로값)
p3 := Point{X: 5}  // Y=0

// 포인터 생성
p4 := &Point{X: 1, Y: 2}  // *Point
```

### 배열 리터럴

```go
// 길이 명시
a1 := [3]int{1, 2, 3}

// 길이 자동 추론
a2 := [...]int{1, 2, 3, 4, 5}  // [5]int

// 인덱스 지정
a3 := [5]int{0: 10, 4: 50}     // [10 0 0 0 50]

// 인덱스로 길이 결정
a4 := [...]int{9: 1}  // [10]int, 나머지는 0
```

### 슬라이스 리터럴

```go
s1 := []int{1, 2, 3}
s2 := []string{"hello", "world"}
s3 := []bool{true, false, true}

// 인덱스 지정
s4 := []int{0: 10, 4: 50}  // [10 0 0 0 50], len=5
```

### 맵 리터럴

```go
m1 := map[string]int{
    "apple":  3,
    "banana": 5,
    "cherry": 7,   // 마지막 쉼표 필수 (여러 줄)
}

// 한 줄
m2 := map[string]int{"a": 1, "b": 2}

// 빈 맵
m3 := map[string]int{}
```

### 중첩 복합 리터럴

```go
// 중첩 시 타입 생략 가능
type Point struct{ X, Y int }

points := []Point{
    {1, 2},     // Point{1, 2}의 축약
    {3, 4},
    {5, 6},
}

// 맵의 값이 구조체
users := map[string]Point{
    "origin": {0, 0},
    "cursor": {10, 20},
}

// 2차원 슬라이스
matrix := [][]int{
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9},
}
```

### 포인터와 복합 리터럴

```go
// 구조체 포인터 (& 사용)
p := &Point{X: 1, Y: 2}  // new(Point)로 할당 후 초기화

// 슬라이스의 요소로 포인터
points := []*Point{
    {1, 2},
    {3, 4},
}
```

### 타입 변환과 복합 리터럴

```go
type Celsius float64
type Fahrenheit float64

temps := []Celsius{100, 0, 37.5}
// 타입 정의가 기반 타입과 구조가 같으면 리터럴 사용 가능
```

## 예시

```go
package main

import "fmt"

type Employee struct {
    Name     string
    Position string
    Skills   []string
    Contacts map[string]string
}

func main() {
    // 깊게 중첩된 복합 리터럴
    team := []Employee{
        {
            Name:     "Alice",
            Position: "Backend",
            Skills:   []string{"Go", "SQL", "Docker"},
            Contacts: map[string]string{
                "email": "alice@example.com",
                "slack": "@alice",
            },
        },
        {
            Name:     "Bob",
            Position: "Frontend",
            Skills:   []string{"React", "TypeScript"},
            Contacts: map[string]string{
                "email": "bob@example.com",
            },
        },
    }

    for _, e := range team {
        fmt.Printf("%s (%s): %v\n", e.Name, e.Position, e.Skills)
    }

    // 인덱스 지정 리터럴로 희소 배열
    sparse := [100]int{0: 1, 50: 2, 99: 3}
    fmt.Println(sparse[0], sparse[50], sparse[99])  // 1 2 3
}
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 중 컴파일되지 않는 코드를 고르시오:

```go
type Point struct{ X, Y int }

a := Point{1, 2}          // (A)
b := Point{X: 1}          // (B)
c := Point{1, Y: 2}       // (C)
d := &Point{X: 1, Y: 2}  // (D)
```

**힌트:** 필드명 지정과 순서 지정을 혼합할 수 없다.

### 문제 2 (작성형) ★★☆

복합 리터럴을 사용하여 다음 JSON 구조를 Go 타입으로 정의하고 값을 초기화하시오:

```json
{
    "name": "Go 프로그래밍",
    "chapters": [
        {"title": "기초", "pages": 30},
        {"title": "심화", "pages": 50}
    ],
    "metadata": {
        "author": "Alice",
        "year": 2024
    }
}
```

### 문제 3 (분석형) ★★★

다음 코드의 출력을 예측하시오:

```go
type T struct{ V int }

a := []T{{1}, {2}, {3}}
b := a[1:]
b[0].V = 99

fmt.Println(a[1].V)
```

**힌트:** 슬라이싱은 복사가 아닌 원본 배열을 공유한다.
