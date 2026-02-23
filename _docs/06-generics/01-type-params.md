# 타입 파라미터와 제네릭 (Type Parameters & Generics)

## 개요

Go 1.18에서 도입된 제네릭(generics)은 타입 파라미터(type parameter)를 통해 타입에 독립적인 함수와 타입을 작성할 수 있게 한다. 타입 제약(type constraint)으로 허용되는 타입을 제한한다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:82-83` — `TypeDecl.TParamList`, `src/cmd/compile/internal/syntax/nodes.go:109` — `FuncDecl.TParamList`

## 문법 (EBNF)

```
TypeParameters  = "[" TypeParamList [ "," ] "]" .
TypeParamList   = TypeParamDecl { "," TypeParamDecl } .
TypeParamDecl   = IdentifierList TypeConstraint .
TypeConstraint  = TypeElem .

TypeElem        = TypeTerm { "|" TypeTerm } .
TypeTerm        = Type | UnderlyingType .
UnderlyingType  = "~" Type .
```

## 상세 설명

### 제네릭 함수

```go
// T는 타입 파라미터, any는 제약 (아무 타입이나 허용)
func Print[T any](v T) {
    fmt.Println(v)
}

Print[int](42)       // 명시적 타입 인수
Print("hello")       // 타입 추론 (string)
Print(3.14)          // 타입 추론 (float64)
```

### 타입 제약 (Type Constraint)

타입 파라미터에 허용되는 연산을 정의:

```go
// 비교 가능한 타입만 허용
func Contains[T comparable](slice []T, target T) bool {
    for _, v := range slice {
        if v == target {
            return true
        }
    }
    return false
}

Contains([]int{1, 2, 3}, 2)          // true
Contains([]string{"a", "b"}, "c")    // false
```

### 인터페이스를 제약으로

```go
type Number interface {
    int | int8 | int16 | int32 | int64 |
    float32 | float64
}

func Sum[T Number](nums []T) T {
    var total T
    for _, n := range nums {
        total += n
    }
    return total
}

Sum([]int{1, 2, 3})          // 6
Sum([]float64{1.1, 2.2})     // 3.3
```

### ~ 연산자 (근사 타입)

`~T`는 기반 타입(underlying type)이 `T`인 모든 타입을 허용:

```go
type Celsius float64
type Fahrenheit float64

type Numeric interface {
    ~int | ~float64  // int 기반, float64 기반 모든 타입
}

func Double[T Numeric](v T) T {
    return v * 2
}

var c Celsius = 100
Double(c)    // OK: Celsius의 기반 타입은 float64
Double(42)   // OK: int
```

### cmp.Ordered

표준 라이브러리의 정렬 가능 타입 제약:

```go
import "cmp"

// cmp.Ordered = ~int | ~int8 | ... | ~float64 | ~string
func Max[T cmp.Ordered](a, b T) T {
    if a > b {
        return a
    }
    return b
}

Max(3, 5)          // 5
Max("abc", "xyz")  // "xyz"
```

### 제네릭 타입

```go
// 제네릭 스택
type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(v T) {
    s.items = append(s.items, v)
}

func (s *Stack[T]) Pop() (T, bool) {
    if len(s.items) == 0 {
        var zero T
        return zero, false
    }
    v := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return v, true
}

func (s *Stack[T]) Len() int {
    return len(s.items)
}

// 사용
intStack := &Stack[int]{}
intStack.Push(1)
intStack.Push(2)
v, _ := intStack.Pop()  // 2

strStack := &Stack[string]{}
strStack.Push("hello")
```

### 여러 타입 파라미터

```go
func Map[T any, U any](s []T, f func(T) U) []U {
    result := make([]U, len(s))
    for i, v := range s {
        result[i] = f(v)
    }
    return result
}

// int → string 변환
strs := Map([]int{1, 2, 3}, strconv.Itoa)
// ["1", "2", "3"]
```

### 타입 추론

대부분의 경우 타입 인수를 생략할 수 있다:

```go
// 명시적
result := Max[int](3, 5)

// 타입 추론 (권장)
result := Max(3, 5)

// 제네릭 타입은 추론 불가 — 명시 필요
s := Stack[int]{}
```

### 제약에 메서드 포함

```go
type Stringer interface {
    String() string
}

func Stringify[T Stringer](items []T) []string {
    result := make([]string, len(items))
    for i, item := range items {
        result[i] = item.String()
    }
    return result
}
```

## 예시

```go
package main

import (
    "cmp"
    "fmt"
    "slices"
)

// 제네릭 Pair
type Pair[T, U any] struct {
    First  T
    Second U
}

func NewPair[T, U any](first T, second U) Pair[T, U] {
    return Pair[T, U]{First: first, Second: second}
}

// 제네릭 Filter
func Filter[T any](s []T, predicate func(T) bool) []T {
    var result []T
    for _, v := range s {
        if predicate(v) {
            result = append(result, v)
        }
    }
    return result
}

// 제네릭 Reduce
func Reduce[T any, U any](s []T, init U, f func(U, T) U) U {
    result := init
    for _, v := range s {
        result = f(result, v)
    }
    return result
}

func main() {
    // Pair
    p := NewPair("age", 30)
    fmt.Printf("%s: %d\n", p.First, p.Second)

    // Filter
    nums := []int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
    evens := Filter(nums, func(n int) bool { return n%2 == 0 })
    fmt.Println("짝수:", evens)

    // Reduce
    sum := Reduce(nums, 0, func(acc, n int) int { return acc + n })
    fmt.Println("합계:", sum)

    // 표준 라이브러리의 제네릭 함수 (Go 1.21+)
    fmt.Println("최솟값:", slices.Min(nums))
    fmt.Println("최댓값:", slices.Max(nums))

    sorted := slices.Clone(nums)
    slices.SortFunc(sorted, func(a, b int) int {
        return cmp.Compare(b, a) // 내림차순
    })
    fmt.Println("내림차순:", sorted)
}
```

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

제네릭 `Contains` 함수를 구현하시오:

```go
func Contains[T comparable](slice []T, target T) bool {
    // slice에 target이 있으면 true
}
```

### 문제 2 (작성형) ★★☆

제네릭 `Map`과 `Filter`를 합성하여 사용하시오:

```go
// 1~20 중 짝수만 골라서 제곱한 결과를 출력
// 예상 결과: [4, 16, 36, 64, 100, 144, 196, 256, 324, 400]
```

### 문제 3 (작성형) ★★★

제네릭 `Set` 타입을 구현하시오:

```go
type Set[T comparable] struct {
    // 내부 저장소
}

func NewSet[T comparable]() *Set[T] { /* ... */ }
func (s *Set[T]) Add(v T) { /* ... */ }
func (s *Set[T]) Remove(v T) { /* ... */ }
func (s *Set[T]) Contains(v T) bool { /* ... */ }
func (s *Set[T]) Union(other *Set[T]) *Set[T] { /* ... */ }
func (s *Set[T]) Intersection(other *Set[T]) *Set[T] { /* ... */ }
```
