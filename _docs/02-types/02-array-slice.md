# 배열과 슬라이스 (Array & Slice)

## 개요

배열(array)은 고정 길이의 동일 타입 요소 시퀀스이고, 슬라이스(slice)는 가변 길이의 동적 배열이다. Go에서는 배열보다 슬라이스를 훨씬 많이 사용한다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:252-264` — `ArrayType`, `SliceType`

## 문법 (EBNF)

```
ArrayType  = "[" Expression "]" ElementType .
SliceType  = "[" "]" ElementType .
ElementType = Type .
```

## 배열 (Array)

배열은 길이가 타입의 일부이다. `[3]int`와 `[5]int`는 서로 다른 타입이다.

```go
// 선언
var a [5]int                    // [0 0 0 0 0]
b := [3]string{"a", "b", "c"}  // 초기화
c := [...]int{1, 2, 3, 4}      // 길이 자동 추론 → [4]int

// 접근
a[0] = 10
fmt.Println(a[0])  // 10
fmt.Println(len(a)) // 5
```

### 배열의 특징

- 길이가 타입의 일부: `[3]int ≠ [5]int`
- 값 타입: 대입 시 복사가 일어남
- 비교 가능: `==`, `!=` 사용 가능

```go
a := [3]int{1, 2, 3}
b := a          // 복사
b[0] = 99
fmt.Println(a)  // [1 2 3] (a는 변하지 않음)
fmt.Println(b)  // [99 2 3]
fmt.Println(a == b) // false
```

## 슬라이스 (Slice)

슬라이스는 배열의 연속 구간에 대한 참조이다. 내부적으로 포인터, 길이(length), 용량(capacity)으로 구성된다.

```go
// 선언
var s []int                     // nil 슬라이스
s = []int{1, 2, 3}             // 리터럴
s = make([]int, 5)             // len=5, cap=5
s = make([]int, 3, 10)         // len=3, cap=10
```

### 슬라이스 연산 (Slicing)

```
Slice = "[" [ lo ] ":" [ hi ] "]" .
Slice = "[" [ lo ] ":" hi ":" max "]" .   // full slice
```

```go
a := []int{0, 1, 2, 3, 4, 5}

s1 := a[1:4]    // [1 2 3]     (인덱스 1 이상 4 미만)
s2 := a[:3]     // [0 1 2]     (처음부터 3 미만)
s3 := a[2:]     // [2 3 4 5]   (2 이상 끝까지)
s4 := a[:]      // [0 1 2 3 4 5] (전체)

// Full slice expression (용량 제한)
s5 := a[1:3:4]  // [1 2], len=2, cap=3
```

### append와 copy

```go
// append: 요소 추가
s := []int{1, 2}
s = append(s, 3)         // [1 2 3]
s = append(s, 4, 5)      // [1 2 3 4 5]
s = append(s, []int{6, 7}...) // [1 2 3 4 5 6 7]

// copy: 요소 복사
src := []int{1, 2, 3}
dst := make([]int, len(src))
n := copy(dst, src)      // n=3, dst=[1 2 3]
```

### nil 슬라이스 vs 빈 슬라이스

```go
var s1 []int           // nil 슬라이스 (s1 == nil → true)
s2 := []int{}          // 빈 슬라이스 (s2 == nil → false)
s3 := make([]int, 0)   // 빈 슬라이스 (s3 == nil → false)

// 모두 len=0, 사용에는 차이 없음
fmt.Println(len(s1), len(s2), len(s3)) // 0 0 0
```

## 예시

```go
package main

import "fmt"

func main() {
    // 배열
    fmt.Println("=== 배열 ===")
    arr := [5]int{10, 20, 30, 40, 50}
    fmt.Println("배열:", arr)
    fmt.Println("길이:", len(arr))

    // 슬라이스 생성
    fmt.Println("\n=== 슬라이스 ===")
    nums := []int{1, 2, 3, 4, 5}
    fmt.Println("슬라이스:", nums)
    fmt.Println("길이:", len(nums), "용량:", cap(nums))

    // 슬라이싱
    fmt.Println("\n=== 슬라이싱 ===")
    sub := nums[1:4]
    fmt.Println("nums[1:4]:", sub) // [2 3 4]

    // 슬라이스는 참조 — 수정하면 원본도 변경
    sub[0] = 99
    fmt.Println("sub 수정 후 nums:", nums) // [1 99 3 4 5]

    // append
    fmt.Println("\n=== append ===")
    s := make([]int, 0, 3)
    fmt.Printf("len=%d cap=%d %v\n", len(s), cap(s), s)
    s = append(s, 1, 2, 3)
    fmt.Printf("len=%d cap=%d %v\n", len(s), cap(s), s)
    s = append(s, 4) // 용량 초과 → 새 배열 할당
    fmt.Printf("len=%d cap=%d %v\n", len(s), cap(s), s)

    // 2차원 슬라이스
    fmt.Println("\n=== 2차원 슬라이스 ===")
    matrix := [][]int{
        {1, 2, 3},
        {4, 5, 6},
    }
    fmt.Println(matrix)
}
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 코드의 출력을 예측하시오:

```go
a := [3]int{1, 2, 3}
b := a
b[0] = 100

s := []int{1, 2, 3}
t := s
t[0] = 100

fmt.Println(a, b)
fmt.Println(s, t)
```

**힌트:** 배열은 값 타입, 슬라이스는 참조 타입이다.

### 문제 2 (작성형) ★★☆

슬라이스에서 중복을 제거하는 함수를 작성하시오:

```go
func RemoveDuplicates(s []int) []int {
    // 순서를 유지하면서 중복 제거
}

// 예시:
// RemoveDuplicates([]int{1, 2, 2, 3, 1, 4}) → [1 2 3 4]
```

### 문제 3 (분석형) ★★★

다음 코드의 출력을 예측하고, 왜 그런 결과가 나오는지 설명하시오:

```go
s := []int{1, 2, 3, 4, 5}
a := s[1:3]
b := s[1:3:3]

a = append(a, 99)
fmt.Println("s:", s)
fmt.Println("a:", a)

b = append(b, 88)
fmt.Println("s:", s)
fmt.Println("b:", b)
```

**힌트:** full slice expression `s[1:3:3]`은 용량을 2로 제한한다.
