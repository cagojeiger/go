# select

## 개요

`select` 문은 여러 채널 연산 중 준비된 것을 선택하여 실행하는 동시성 제어 구문이다. 채널 전용 switch라고 볼 수 있다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:429-433` — `SelectStmt`, `src/cmd/compile/internal/syntax/nodes.go:451-456` — `CommClause`

## 문법 (EBNF)

```
SelectStmt = "select" "{" { CommClause } "}" .
CommClause = CommCase ":" StatementList .
CommCase   = "case" ( SendStmt | RecvStmt ) | "default" .
RecvStmt   = [ ExpressionList "=" | IdentifierList ":=" ] RecvExpr .
RecvExpr   = Expression .
```

## 상세 설명

### 기본 사용법

```go
select {
case v := <-ch1:
    fmt.Println("ch1에서 수신:", v)
case v := <-ch2:
    fmt.Println("ch2에서 수신:", v)
case ch3 <- 42:
    fmt.Println("ch3에 송신 완료")
default:
    fmt.Println("어떤 채널도 준비되지 않음")
}
```

### 동작 규칙

1. 모든 case의 채널 표현식을 평가
2. 준비된(ready) case가 있으면 그 중 하나를 **무작위** 선택하여 실행
3. 준비된 case가 없으면:
   - `default`가 있으면 `default` 실행
   - `default`가 없으면 준비될 때까지 블로킹

### 타임아웃 패턴

```go
select {
case result := <-ch:
    fmt.Println("결과:", result)
case <-time.After(3 * time.Second):
    fmt.Println("타임아웃!")
}
```

### 비차단 (Non-blocking) 채널 연산

```go
// 비차단 수신
select {
case v := <-ch:
    fmt.Println("수신:", v)
default:
    fmt.Println("데이터 없음")
}

// 비차단 송신
select {
case ch <- value:
    fmt.Println("송신 완료")
default:
    fmt.Println("버퍼 가득 참, 스킵")
}
```

### Done 채널 패턴

고루틴 종료 신호:

```go
func worker(done <-chan struct{}, jobs <-chan int) {
    for {
        select {
        case <-done:
            fmt.Println("종료 신호 수신")
            return
        case job := <-jobs:
            fmt.Println("작업 처리:", job)
        }
    }
}

done := make(chan struct{})
// ...
close(done)  // 모든 워커에 종료 신호
```

### nil 채널로 case 비활성화

nil 채널에 대한 연산은 영구 블로킹되므로, select에서 특정 case를 비활성화할 수 있다:

```go
var ch1, ch2 chan int = make(chan int), make(chan int)

// ch1이 닫히면 nil로 설정하여 더 이상 선택되지 않게 함
for ch1 != nil || ch2 != nil {
    select {
    case v, ok := <-ch1:
        if !ok {
            ch1 = nil
            continue
        }
        fmt.Println("ch1:", v)
    case v, ok := <-ch2:
        if !ok {
            ch2 = nil
            continue
        }
        fmt.Println("ch2:", v)
    }
}
```

### 빈 select

영구 블로킹:

```go
select {} // 영원히 블로킹 (main이 종료되지 않게 할 때)
```

## 예시

```go
package main

import (
    "fmt"
    "math/rand"
    "time"
)

func main() {
    ch1 := make(chan string)
    ch2 := make(chan string)

    // 두 "서비스"에 동시 요청
    go func() {
        time.Sleep(time.Duration(rand.Intn(300)) * time.Millisecond)
        ch1 <- "서비스 A 응답"
    }()
    go func() {
        time.Sleep(time.Duration(rand.Intn(300)) * time.Millisecond)
        ch2 <- "서비스 B 응답"
    }()

    // 먼저 도착하는 응답 사용
    select {
    case resp := <-ch1:
        fmt.Println("A 먼저:", resp)
    case resp := <-ch2:
        fmt.Println("B 먼저:", resp)
    case <-time.After(500 * time.Millisecond):
        fmt.Println("타임아웃")
    }

    // 틱커와 타이머 조합
    ticker := time.NewTicker(200 * time.Millisecond)
    timer := time.NewTimer(1 * time.Second)
    defer ticker.Stop()
    defer timer.Stop()

    for {
        select {
        case t := <-ticker.C:
            fmt.Println("틱:", t.Format("15:04:05.000"))
        case <-timer.C:
            fmt.Println("타이머 만료, 종료")
            return
        }
    }
}
```

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

타임아웃이 있는 채널 수신 함수를 작성하시오:

```go
func ReceiveWithTimeout(ch <-chan int, timeout time.Duration) (int, error) {
    // timeout 내에 값을 수신하면 반환
    // 초과하면 에러 반환
}
```

### 문제 2 (분석형) ★★☆

다음 코드의 동작을 설명하시오:

```go
ch := make(chan int, 1)
ch <- 1

select {
case ch <- 2:
    fmt.Println("송신")
case v := <-ch:
    fmt.Println("수신:", v)
}
```

**힌트:** 버퍼 크기 1인 채널에 이미 1이 들어 있다. 송신(ch <- 2)은 블로킹, 수신(<-ch)은 준비 완료.

### 문제 3 (작성형) ★★★

여러 채널을 합치는 fan-in 함수를 `select`로 구현하시오:

```go
func FanIn(channels ...<-chan int) <-chan int {
    // 모든 입력 채널의 값을 하나의 출력 채널로 합침
    // 모든 입력 채널이 닫히면 출력 채널도 닫힘
}
```

**힌트:** 각 채널에 대해 고루틴을 실행하고, `sync.WaitGroup`으로 종료를 감지한다.
