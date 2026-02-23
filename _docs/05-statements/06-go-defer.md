# go, defer

## 개요

`go` 문은 새 고루틴(goroutine)을 시작하고, `defer` 문은 함수 반환 시점까지 실행을 지연시킨다. 둘 다 Go의 동시성과 리소스 관리의 핵심 구문이다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:393-398` — `CallStmt` (Tok: Go 또는 Defer)

## 문법 (EBNF)

```
GoStmt    = "go" Expression .
DeferStmt = "defer" Expression .
```

`Expression`은 반드시 함수 또는 메서드 호출이어야 한다.

## 상세 설명

### go 문

새 고루틴에서 함수를 동시에 실행:

```go
go fmt.Println("별도 고루틴에서 실행")

go func() {
    fmt.Println("익명 함수 고루틴")
}()

go func(msg string) {
    fmt.Println(msg)
}("인수 전달")
```

고루틴의 특성:
- 매우 가벼움 (~수 KB 스택, 자동 확장)
- OS 스레드가 아닌 Go 런타임이 관리
- main 고루틴 종료 시 모든 고루틴 즉시 종료

### go 사용 시 주의사항

```go
// 동기화 없이 공유 변수 접근 → 경쟁 상태(race condition)
count := 0
for i := 0; i < 1000; i++ {
    go func() {
        count++  // 위험! 동기화 필요
    }()
}

// 해결: sync.Mutex 또는 sync/atomic 사용
var mu sync.Mutex
for i := 0; i < 1000; i++ {
    go func() {
        mu.Lock()
        count++
        mu.Unlock()
    }()
}
```

### defer 문

함수가 반환될 때 지연된 호출을 실행:

```go
func readFile(path string) ([]byte, error) {
    f, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    defer f.Close()  // 함수 반환 시 반드시 닫힘

    return io.ReadAll(f)
}
```

### defer 실행 순서 — LIFO (후입선출)

```go
defer fmt.Println("첫 번째")
defer fmt.Println("두 번째")
defer fmt.Println("세 번째")
// 출력: 세 번째, 두 번째, 첫 번째
```

### defer의 인수 평가 시점

defer에 전달되는 인수는 **defer 문이 실행되는 시점**에 평가된다:

```go
x := 10
defer fmt.Println("defer:", x)  // x=10으로 평가됨
x = 20
fmt.Println("현재:", x)
// 출력: 현재: 20, defer: 10
```

클로저를 사용하면 최종 값을 캡처:

```go
x := 10
defer func() {
    fmt.Println("defer:", x)  // 클로저: x의 최종 값 참조
}()
x = 20
// 출력: defer: 20
```

### defer와 이름 있는 반환값

```go
func doubleReturn(x int) (result int) {
    defer func() {
        result *= 2  // 반환값 수정 가능
    }()
    return x  // result = x → defer → result *= 2
}

fmt.Println(doubleReturn(5))  // 10
```

### defer와 panic/recover

```go
func safeDivide(a, b int) (result int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("패닉 복구: %v", r)
        }
    }()
    return a / b, nil  // b=0이면 panic
}

result, err := safeDivide(10, 0)
fmt.Println(result, err)  // 0 패닉 복구: runtime error: integer divide by zero
```

### 일반적인 defer 패턴

```go
// 뮤텍스
mu.Lock()
defer mu.Unlock()

// 파일
f, _ := os.Open("file.txt")
defer f.Close()

// HTTP 응답
resp, _ := http.Get("https://example.com")
defer resp.Body.Close()

// 타이밍
start := time.Now()
defer func() {
    fmt.Println("소요 시간:", time.Since(start))
}()
```

### 루프 안의 defer (주의)

```go
// 나쁜 예: 파일 핸들이 루프 끝까지 열려 있음
for _, path := range paths {
    f, _ := os.Open(path)
    defer f.Close()  // 함수 반환 시까지 닫히지 않음!
}

// 좋은 예: 별도 함수로 분리
for _, path := range paths {
    processFile(path)
}

func processFile(path string) {
    f, _ := os.Open(path)
    defer f.Close()  // 이 함수 반환 시 즉시 닫힘
}
```

## 예시

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

func main() {
    // 고루틴 + WaitGroup
    var wg sync.WaitGroup
    start := time.Now()

    for i := 1; i <= 5; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            time.Sleep(time.Duration(id*100) * time.Millisecond)
            fmt.Printf("워커 %d 완료\n", id)
        }(i)
    }

    wg.Wait()
    fmt.Printf("모두 완료 (%.1fs)\n", time.Since(start).Seconds())

    // defer 스택 순서
    fmt.Println("\n=== defer 순서 ===")
    for i := 0; i < 5; i++ {
        defer fmt.Printf("defer %d\n", i)
    }
    fmt.Println("main 함수 끝")
}
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 코드의 출력 순서를 예측하시오:

```go
fmt.Println("A")
defer fmt.Println("B")
defer fmt.Println("C")
fmt.Println("D")
```

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
func f() int {
    x := 0
    defer func() {
        x++
        fmt.Println("defer:", x)
    }()
    x = 10
    return x
}

result := f()
fmt.Println("result:", result)
```

**힌트:** 이름 없는 반환값이므로 defer에서 x를 수정해도 반환값에 영향을 미치지 않는다.

### 문제 3 (작성형) ★★★

`recover`를 사용하여 고루틴의 패닉을 안전하게 처리하는 래퍼 함수를 작성하시오:

```go
func SafeGo(f func()) {
    // 고루틴에서 f를 실행하되,
    // panic이 발생하면 로그만 남기고 프로그램이 종료되지 않게 함
}

// 사용:
// SafeGo(func() {
//     panic("oops")
// })
```
