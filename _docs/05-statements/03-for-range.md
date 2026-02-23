# for, for-range

## 개요

Go의 유일한 반복문은 `for`이다. `while`이나 `do-while`이 없는 대신, `for`가 세 가지 형태를 모두 커버한다. `for-range`는 컬렉션을 순회하는 특수 형태이다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:413-419` — `ForStmt`, `src/cmd/compile/internal/syntax/nodes.go:437-442` — `RangeClause`

## 문법 (EBNF)

```
ForStmt      = "for" [ Condition | ForClause | RangeClause ] Block .
Condition    = Expression .
ForClause    = [ InitStmt ] ";" [ Condition ] ";" [ PostStmt ] .
RangeClause  = [ ExpressionList "=" | IdentifierList ":=" ] "range" Expression .
```

## 상세 설명

### 3부분 for (C 스타일)

```go
for i := 0; i < 10; i++ {
    fmt.Println(i)
}

// 여러 변수
for i, j := 0, 10; i < j; i, j = i+1, j-1 {
    fmt.Println(i, j)
}
```

### 조건만 있는 for (while 대체)

```go
n := 1
for n < 100 {
    n *= 2
}
fmt.Println(n) // 128
```

### 무한 루프

```go
for {
    // break, return 등으로 탈출
    break
}
```

### for-range

컬렉션(배열, 슬라이스, 맵, 문자열, 채널)을 순회:

```go
// 슬라이스
nums := []int{10, 20, 30}
for i, v := range nums {
    fmt.Printf("인덱스 %d: %d\n", i, v)
}

// 인덱스만
for i := range nums {
    fmt.Println(i)  // 0, 1, 2
}

// 값만 (_ 로 인덱스 무시)
for _, v := range nums {
    fmt.Println(v)  // 10, 20, 30
}

// 순회만 (변수 없이)
for range nums {
    fmt.Println("반복")
}
```

#### 맵 순회

```go
m := map[string]int{"a": 1, "b": 2, "c": 3}
for k, v := range m {
    fmt.Printf("%s: %d\n", k, v)  // 순서 보장 안 됨
}
```

#### 문자열 순회

문자열 range는 룬(rune) 단위로 순회한다:

```go
for i, r := range "Go언어" {
    fmt.Printf("바이트 %d: %c (U+%04X)\n", i, r, r)
}
// 바이트 0: G (U+0047)
// 바이트 1: o (U+006F)
// 바이트 2: 언 (U+C5B8)
// 바이트 5: 어 (U+C5B4)
```

#### 채널 순회

```go
ch := make(chan int)
go func() {
    ch <- 1
    ch <- 2
    ch <- 3
    close(ch)
}()

for v := range ch {
    fmt.Println(v)  // 1, 2, 3
}
```

#### 정수 range (Go 1.22+)

```go
for i := range 5 {
    fmt.Println(i)  // 0, 1, 2, 3, 4
}
```

### 루프 변수 스코프 (Go 1.22+)

Go 1.22부터 루프 변수는 매 반복마다 새로 생성된다:

```go
// Go 1.22+
var funcs []func()
for i := range 3 {
    funcs = append(funcs, func() { fmt.Println(i) })
}
for _, f := range funcs {
    f()  // 0, 1, 2 (각각 다른 i)
}

// Go 1.21 이전에는 모두 2를 출력했음
```

## 예시

```go
package main

import "fmt"

func main() {
    // 구구단
    for i := 2; i <= 9; i++ {
        fmt.Printf("=== %d단 ===\n", i)
        for j := 1; j <= 9; j++ {
            fmt.Printf("%d × %d = %d\n", i, j, i*j)
        }
    }

    // range로 행렬 합계
    matrix := [][]int{
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9},
    }
    total := 0
    for _, row := range matrix {
        for _, val := range row {
            total += val
        }
    }
    fmt.Println("행렬 합계:", total) // 45

    // 소수 판별 (레이블 + break)
    for n := 2; n <= 30; n++ {
        isPrime := true
        for d := 2; d*d <= n; d++ {
            if n%d == 0 {
                isPrime = false
                break
            }
        }
        if isPrime {
            fmt.Printf("%d ", n)
        }
    }
    fmt.Println()
}
```

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

for-range를 사용하여 문자열에서 각 문자(룬)의 빈도를 세는 함수를 작성하시오:

```go
func RuneFrequency(s string) map[rune]int {
    // for-range로 문자열을 순회하여 룬 빈도 카운트
}

// RuneFrequency("hello") → {'h':1, 'e':1, 'l':2, 'o':1}
```

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
s := []int{1, 2, 3, 4, 5}
for i, v := range s {
    if i == 2 {
        s = append(s, 99)
    }
    fmt.Print(v, " ")
}
fmt.Println()
fmt.Println(s)
```

**힌트:** range는 루프 시작 시 슬라이스의 길이를 캡처한다. 루프 중 append해도 순회 횟수는 변하지 않는다.

### 문제 3 (작성형) ★★★

이중 루프와 레이블을 사용하여 2차원 슬라이스에서 특정 값을 찾으면 즉시 좌표를 반환하는 함수를 작성하시오:

```go
func Find2D(matrix [][]int, target int) (row, col int, found bool) {
    // 레이블 + break를 사용하여 이중 루프 즉시 탈출
}
```
