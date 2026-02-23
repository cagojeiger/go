# 채널 (Channel)

## 개요

채널(channel)은 고루틴(goroutine) 사이에서 값을 안전하게 전달하는 동기화 도구이다. Go의 동시성 모델 "공유 메모리로 통신하지 말고, 통신으로 메모리를 공유하라"의 핵심이다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:305-312` — `ChanType`, `ChanDir`

## 문법 (EBNF)

```
ChannelType = ( "chan" | "chan" "<-" | "<-" "chan" ) ElementType .
```

채널 방향:
- `chan T` — 양방향 (bidirectional)
- `chan<- T` — 송신 전용 (send-only)
- `<-chan T` — 수신 전용 (receive-only)

## 상세 설명

### 채널 생성

```go
// 버퍼 없는 채널 (unbuffered)
ch := make(chan int)

// 버퍼 있는 채널 (buffered)
ch2 := make(chan string, 10)  // 용량 10
```

### 송수신 연산

```go
ch := make(chan int, 1)

ch <- 42        // 송신 (send)
v := <-ch       // 수신 (receive)
fmt.Println(v)  // 42
```

### 버퍼 없는 채널

송신과 수신이 동시에 일어나야 한다 (동기적):

```go
ch := make(chan int)

go func() {
    ch <- 42    // 수신자가 올 때까지 블로킹
}()

v := <-ch       // 송신자가 보낼 때까지 블로킹
fmt.Println(v)  // 42
```

### 버퍼 있는 채널

버퍼가 가득 차기 전까지 송신이 블로킹되지 않는다:

```go
ch := make(chan int, 3)

ch <- 1  // 블로킹 안 됨
ch <- 2  // 블로킹 안 됨
ch <- 3  // 블로킹 안 됨
// ch <- 4  // 블로킹됨 — 버퍼 가득 참

fmt.Println(<-ch) // 1
fmt.Println(<-ch) // 2
```

### 채널 닫기

```go
ch := make(chan int, 3)
ch <- 1
ch <- 2
close(ch)

// 닫힌 채널에서 수신: 남은 값 → 제로값
fmt.Println(<-ch)  // 1
fmt.Println(<-ch)  // 2
fmt.Println(<-ch)  // 0 (제로값, 채널 비었음)

// ok 패턴으로 확인
v, ok := <-ch
fmt.Println(v, ok) // 0 false

// 닫힌 채널에 송신: panic
// ch <- 3  // panic: send on closed channel
```

### range로 채널 순회

```go
ch := make(chan int, 5)
go func() {
    for i := 0; i < 5; i++ {
        ch <- i
    }
    close(ch)  // range가 종료되려면 close 필요
}()

for v := range ch {
    fmt.Println(v)  // 0, 1, 2, 3, 4
}
```

### 방향 제한

함수 시그니처에서 채널 방향을 제한하여 안전성을 높인다:

```go
func producer(ch chan<- int) {  // 송신 전용
    for i := 0; i < 5; i++ {
        ch <- i
    }
    close(ch)
}

func consumer(ch <-chan int) {  // 수신 전용
    for v := range ch {
        fmt.Println(v)
    }
}

ch := make(chan int)
go producer(ch)
consumer(ch)
```

### nil 채널

nil 채널은 영구 블로킹된다:

```go
var ch chan int   // nil
// ch <- 1       // 영원히 블로킹
// <-ch          // 영원히 블로킹
```

이를 활용하여 select에서 특정 case를 비활성화할 수 있다.

## 예시

```go
package main

import (
    "fmt"
    "sync"
)

func main() {
    // 파이프라인 패턴
    nums := generate(1, 2, 3, 4, 5)
    squared := transform(nums, func(n int) int { return n * n })
    for v := range squared {
        fmt.Println(v) // 1, 4, 9, 16, 25
    }

    // fan-out / fan-in
    fmt.Println("\n=== Fan-out/Fan-in ===")
    jobs := make(chan int, 10)
    results := make(chan int, 10)

    // 3개 워커 실행
    var wg sync.WaitGroup
    for w := 0; w < 3; w++ {
        wg.Add(1)
        go worker(w, jobs, results, &wg)
    }

    // 작업 전송
    for j := 1; j <= 9; j++ {
        jobs <- j
    }
    close(jobs)

    // 결과 수집
    go func() {
        wg.Wait()
        close(results)
    }()

    for r := range results {
        fmt.Println("결과:", r)
    }
}

func generate(nums ...int) <-chan int {
    ch := make(chan int)
    go func() {
        for _, n := range nums {
            ch <- n
        }
        close(ch)
    }()
    return ch
}

func transform(in <-chan int, f func(int) int) <-chan int {
    out := make(chan int)
    go func() {
        for v := range in {
            out <- f(v)
        }
        close(out)
    }()
    return out
}

func worker(id int, jobs <-chan int, results chan<- int, wg *sync.WaitGroup) {
    defer wg.Done()
    for j := range jobs {
        results <- j * 2
    }
}
```

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

두 채널의 값을 하나의 채널로 합치는 `merge` 함수를 작성하시오:

```go
func merge(ch1, ch2 <-chan int) <-chan int {
    // ch1과 ch2의 모든 값을 하나의 채널로 합침
    // 두 채널이 모두 닫히면 결과 채널도 닫힘
}
```

**힌트:** `select`와 `sync.WaitGroup`을 활용한다.

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
ch := make(chan int, 2)
ch <- 1
ch <- 2

go func() {
    ch <- 3
}()

fmt.Println(<-ch)
fmt.Println(<-ch)
fmt.Println(<-ch)
```

**힌트:** 버퍼 크기가 2인 채널에 이미 2개가 들어있으므로, 세 번째 송신은 수신이 하나 완료될 때까지 기다린다.

### 문제 3 (분석형) ★★★

다음 코드가 데드락(deadlock)이 발생하는 이유를 설명하고 수정하시오:

```go
func main() {
    ch := make(chan int)
    ch <- 42
    fmt.Println(<-ch)
}
```

**힌트:** 버퍼 없는 채널은 송신과 수신이 동시에 준비되어야 한다.
