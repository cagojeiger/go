# 함수 타입 (Function Type)

## 개요

Go에서 함수는 일급 시민(first-class citizen)이다. 함수를 변수에 대입하고, 인수로 전달하며, 반환값으로 사용할 수 있다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:293-297` — `FuncType`

## 문법 (EBNF)

```
FuncType      = "func" Signature .
Signature     = Parameters [ Result ] .
Result        = Parameters | Type .
Parameters    = "(" [ ParameterList [ "," ] ] ")" .
ParameterList = ParameterDecl { "," ParameterDecl } .
ParameterDecl = [ IdentifierList ] [ "..." ] Type .
```

## 상세 설명

### 함수 타입 선언

```go
// 함수 타입 정의
type MathFunc func(int, int) int

// 함수 타입 변수
var op MathFunc

op = func(a, b int) int { return a + b }
fmt.Println(op(3, 4))  // 7

op = func(a, b int) int { return a * b }
fmt.Println(op(3, 4))  // 12
```

### 함수를 인수로 전달

```go
func apply(f func(int, int) int, a, b int) int {
    return f(a, b)
}

result := apply(func(a, b int) int { return a + b }, 3, 4)
fmt.Println(result)  // 7
```

### 함수를 반환값으로

```go
func makeAdder(n int) func(int) int {
    return func(x int) int {
        return x + n
    }
}

add5 := makeAdder(5)
fmt.Println(add5(3))   // 8
fmt.Println(add5(10))  // 15
```

### 클로저 (Closure)

함수 리터럴은 외부 변수를 캡처한다:

```go
func counter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}

c := counter()
fmt.Println(c())  // 1
fmt.Println(c())  // 2
fmt.Println(c())  // 3
```

### 가변 인수 함수 (Variadic Function)

```go
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

fmt.Println(sum(1, 2, 3))       // 6
fmt.Println(sum([]int{4, 5}...)) // 9 (슬라이스 전개)
```

### 다중 반환값

```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a / b, nil
}
```

### 이름 있는 반환값 (Named Return)

```go
func minMax(nums []int) (min, max int) {
    min, max = nums[0], nums[0]
    for _, n := range nums[1:] {
        if n < min {
            min = n
        }
        if n > max {
            max = n
        }
    }
    return // naked return
}
```

### 함수 타입의 제로값

```go
var f func()
fmt.Println(f == nil)  // true
// f()                 // panic: nil function call
```

## 예시

```go
package main

import (
    "fmt"
    "sort"
)

func main() {
    // 고차 함수: filter
    nums := []int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}

    evens := filter(nums, func(n int) bool {
        return n%2 == 0
    })
    fmt.Println("짝수:", evens) // [2 4 6 8 10]

    // sort.Slice에 비교 함수 전달
    words := []string{"banana", "apple", "cherry"}
    sort.Slice(words, func(i, j int) bool {
        return words[i] < words[j]
    })
    fmt.Println("정렬:", words)

    // 클로저로 미들웨어 패턴
    hello := withLogging(func(name string) string {
        return "Hello, " + name
    })
    fmt.Println(hello("Go"))
}

func filter(nums []int, predicate func(int) bool) []int {
    var result []int
    for _, n := range nums {
        if predicate(n) {
            result = append(result, n)
        }
    }
    return result
}

func withLogging(f func(string) string) func(string) string {
    return func(s string) string {
        fmt.Printf("[LOG] 호출: %q\n", s)
        result := f(s)
        fmt.Printf("[LOG] 결과: %q\n", result)
        return result
    }
}
```

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

`map` 함수를 구현하시오:

```go
func Map(s []int, f func(int) int) []int {
    // 각 요소에 f를 적용한 새 슬라이스 반환
}

// 예시:
// Map([]int{1,2,3}, func(n int) int { return n * n })
// → [1, 4, 9]
```

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
funcs := make([]func(), 5)
for i := 0; i < 5; i++ {
    funcs[i] = func() {
        fmt.Print(i, " ")
    }
}
for _, f := range funcs {
    f()
}
```

**힌트:** Go 1.22부터 루프 변수의 스코프가 변경되었다. 1.22 이전에는 `5 5 5 5 5`, 이후에는 `0 1 2 3 4`가 출력된다.

### 문제 3 (작성형) ★★★

함수 합성(compose)을 구현하시오:

```go
func Compose(f, g func(int) int) func(int) int {
    // f(g(x))를 반환하는 함수 생성
}

// 예시:
// double := func(x int) int { return x * 2 }
// addOne := func(x int) int { return x + 1 }
// doubleAndAdd := Compose(addOne, double)
// doubleAndAdd(3)  → 7  (double(3)=6, addOne(6)=7)
```
