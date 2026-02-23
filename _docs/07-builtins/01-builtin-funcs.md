# 빌트인 함수 (Built-in Functions)

## 개요

Go의 빌트인 함수는 `import` 없이 사용할 수 있는 미리 선언된(predeclared) 함수이다. 일반 함수와 달리 타입 파라미터를 특수하게 처리하는 등 컴파일러 수준의 지원을 받는다.

> 출처: `src/builtin/builtin.go` — 빌트인 함수/타입의 문서화 정의

## 함수 목록

| 함수 | 용도 | 대상 타입 |
|------|------|----------|
| `len` | 길이 | string, array, slice, map, channel |
| `cap` | 용량 | array, slice, channel |
| `make` | 생성 및 초기화 | slice, map, channel |
| `new` | 메모리 할당 | 모든 타입 |
| `append` | 요소 추가 | slice |
| `copy` | 요소 복사 | slice |
| `delete` | 키 삭제 | map |
| `clear` | 전체 초기화 | slice, map (Go 1.21+) |
| `close` | 채널 닫기 | channel |
| `complex` | 복소수 생성 | float32/64 |
| `real` | 실수부 | complex64/128 |
| `imag` | 허수부 | complex64/128 |
| `min` | 최솟값 | ordered (Go 1.21+) |
| `max` | 최댓값 | ordered (Go 1.21+) |
| `panic` | 패닉 발생 | any |
| `recover` | 패닉 복구 | - |
| `print` | 디버그 출력 | any |
| `println` | 디버그 출력 | any |

## 상세 설명

### len / cap

```go
// string
fmt.Println(len("hello"))     // 5 (바이트 수)
fmt.Println(len("한글"))       // 6 (UTF-8 바이트 수)

// slice
s := make([]int, 3, 10)
fmt.Println(len(s))  // 3
fmt.Println(cap(s))  // 10

// map
m := map[string]int{"a": 1, "b": 2}
fmt.Println(len(m))  // 2
// cap(m)            // 컴파일 에러: 맵에 cap 불가

// array
a := [5]int{1, 2, 3, 4, 5}
fmt.Println(len(a))  // 5
fmt.Println(cap(a))  // 5

// channel
ch := make(chan int, 5)
ch <- 1
ch <- 2
fmt.Println(len(ch)) // 2 (버퍼 내 요소 수)
fmt.Println(cap(ch)) // 5 (버퍼 크기)
```

### make

슬라이스, 맵, 채널을 초기화:

```go
// slice: make([]T, len, cap)
s := make([]int, 5)       // len=5, cap=5
s = make([]int, 3, 10)    // len=3, cap=10

// map: make(map[K]V, hint)
m := make(map[string]int)       // 빈 맵
m = make(map[string]int, 100)   // 초기 용량 힌트

// channel: make(chan T, buffer)
ch := make(chan int)       // 버퍼 없는 채널
ch = make(chan int, 10)    // 버퍼 크기 10
```

### new

타입의 제로값을 할당하고 포인터 반환:

```go
p := new(int)      // *int, 값은 0
*p = 42

type Point struct{ X, Y int }
pp := new(Point)   // *Point, X=0, Y=0

// new vs &T{}
p1 := new(Point)          // 제로값
p2 := &Point{X: 1, Y: 2} // 초기값 지정 가능
```

### append

슬라이스에 요소 추가:

```go
s := []int{1, 2, 3}
s = append(s, 4)           // [1 2 3 4]
s = append(s, 5, 6)        // [1 2 3 4 5 6]
s = append(s, []int{7, 8}...) // [1 2 3 4 5 6 7 8]

// 바이트 슬라이스 + 문자열
b := []byte("hello ")
b = append(b, "world"...)  // [104 101 108 108 111 32 119 111 114 108 100]
```

### copy

슬라이스 간 요소 복사:

```go
src := []int{1, 2, 3, 4, 5}
dst := make([]int, 3)
n := copy(dst, src)         // n=3, dst=[1 2 3]

// 문자열 → 바이트 슬라이스
b := make([]byte, 5)
copy(b, "hello")            // b=[104 101 108 108 111]
```

### delete

맵에서 키 삭제:

```go
m := map[string]int{"a": 1, "b": 2, "c": 3}
delete(m, "b")
fmt.Println(m)  // map[a:1 c:3]

delete(m, "zzz") // 존재하지 않는 키 → no-op (에러 아님)
```

### clear (Go 1.21+)

슬라이스 또는 맵을 초기화:

```go
s := []int{1, 2, 3, 4, 5}
clear(s)
fmt.Println(s)     // [0 0 0 0 0] (길이 유지, 값만 제로화)

m := map[string]int{"a": 1, "b": 2}
clear(m)
fmt.Println(len(m)) // 0 (모든 엔트리 삭제)
```

### close

채널 닫기:

```go
ch := make(chan int, 3)
ch <- 1
ch <- 2
close(ch)

// 닫힌 채널에서 수신
v, ok := <-ch   // 1, true
v, ok = <-ch    // 2, true
v, ok = <-ch    // 0, false (비었음)

// close(ch)    // panic: close of closed channel
```

### min / max (Go 1.21+)

```go
fmt.Println(min(3, 1, 4, 1, 5))  // 1
fmt.Println(max(3, 1, 4, 1, 5))  // 5
fmt.Println(min("abc", "abd"))    // "abc"
```

### panic / recover

```go
func riskyFunc() {
    panic("치명적 오류!")
}

func safeCall() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("복구:", r)
        }
    }()
    riskyFunc()
}

safeCall()        // 복구: 치명적 오류!
fmt.Println("계속 실행")
```

### complex / real / imag

```go
c := complex(3, 4)     // (3+4i)
fmt.Println(real(c))   // 3
fmt.Println(imag(c))   // 4
```

## 예시

```go
package main

import "fmt"

func main() {
    // 동적 슬라이스 관리
    data := make([]int, 0, 10)
    for i := 1; i <= 15; i++ {
        data = append(data, i)
        fmt.Printf("len=%2d cap=%2d\n", len(data), cap(data))
    }

    // 슬라이스 복사로 독립 복사본 생성
    original := []int{1, 2, 3, 4, 5}
    backup := make([]int, len(original))
    copy(backup, original)
    original[0] = 999
    fmt.Println("원본:", original)  // [999 2 3 4 5]
    fmt.Println("백업:", backup)    // [1 2 3 4 5]

    // min/max
    scores := []int{85, 92, 78, 95, 88}
    fmt.Println("최고점:", max(scores[0], scores[1], scores[2], scores[3], scores[4]))
    fmt.Println("최저점:", min(scores[0], scores[1], scores[2], scores[3], scores[4]))

    // panic/recover 패턴
    result := safeDiv(10, 0)
    fmt.Println("결과:", result)
}

func safeDiv(a, b int) (result int) {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("에러 복구:", r)
            result = 0
        }
    }()
    return a / b
}
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 코드의 출력을 예측하시오:

```go
s := make([]int, 3, 5)
fmt.Println(len(s), cap(s))

s = append(s, 1, 2)
fmt.Println(len(s), cap(s))

s = append(s, 3)
fmt.Println(len(s), cap(s))
```

**힌트:** `append`가 용량을 초과하면 새 배열이 할당되고 용량이 대략 2배로 늘어난다.

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
a := []int{1, 2, 3}
b := a[:2]
b = append(b, 99)

fmt.Println(a)
fmt.Println(b)
```

**힌트:** `b`는 `a`와 같은 배열을 공유하며, `append` 시 cap이 충분하므로 원본 배열이 수정된다.

### 문제 3 (작성형) ★★★

`append`만 사용하여 슬라이스에서 i번째 요소를 삭제하는 함수를 구현하시오 (순서 유지/비유지 두 버전):

```go
// 순서 유지
func RemoveOrdered(s []int, i int) []int { /* ... */ }

// 순서 무관 (빠름)
func RemoveUnordered(s []int, i int) []int { /* ... */ }
```
