# 분기문 (Branch Statement)

## 개요

분기문(branch statement)은 프로그램의 제어 흐름을 변경한다. Go는 `break`, `continue`, `goto`, `fallthrough` 네 가지 분기문을 제공한다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:381-391` — `BranchStmt`

## 문법 (EBNF)

```
BranchStmt = ( "break" | "continue" | "goto" | "fallthrough" ) [ Label ] .
Label      = identifier .
```

## 상세 설명

### break

`for`, `switch`, `select`를 즉시 종료한다:

```go
// for에서 break
for i := 0; i < 100; i++ {
    if i == 5 {
        break  // 루프 종료
    }
    fmt.Println(i)  // 0, 1, 2, 3, 4
}

// switch에서 break (보통 불필요 — 자동 break)
switch x {
case 1:
    if condition {
        break  // switch 종료
    }
    doSomething()
}
```

### 레이블과 break

중첩된 루프에서 외부 루프를 종료:

```go
outer:
    for i := 0; i < 5; i++ {
        for j := 0; j < 5; j++ {
            if i*5+j >= 10 {
                break outer  // 외부 루프 종료
            }
            fmt.Printf("(%d,%d) ", i, j)
        }
    }
```

### continue

`for` 루프의 현재 반복을 건너뛰고 다음 반복으로:

```go
// 홀수만 출력
for i := 0; i < 10; i++ {
    if i%2 == 0 {
        continue  // 짝수 건너뛰기
    }
    fmt.Println(i)  // 1, 3, 5, 7, 9
}
```

### 레이블과 continue

```go
outer:
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            if j == 1 {
                continue outer  // 외부 루프의 다음 반복으로
            }
            fmt.Printf("(%d,%d) ", i, j)
        }
    }
// 출력: (0,0) (1,0) (2,0)
```

### goto

지정된 레이블로 무조건 점프:

```go
    fmt.Println("시작")
    goto end
    fmt.Println("이것은 실행 안 됨")
end:
    fmt.Println("끝")
```

#### goto 제약

- 변수 선언을 건너뛸 수 없다:

```go
    goto skip
    x := 42     // 컴파일 에러: goto가 변수 선언을 건너뜀
skip:
    fmt.Println(x)
```

- 블록 안으로 점프할 수 없다 (블록 밖으로는 가능)

### fallthrough

`switch`의 다음 case로 무조건 진행 (조건 검사 없이):

```go
switch n := 3; {
case n > 0:
    fmt.Println("양수")
    fallthrough
case n > 100:
    fmt.Println("이 조건은 검사하지 않고 실행됨")
}
// 출력: 양수, 이 조건은 검사하지 않고 실행됨
```

`fallthrough`는 case 블록의 마지막 문장이어야 한다:

```go
case 1:
    fallthrough
    fmt.Println("x")  // 컴파일 에러: fallthrough 뒤에 문장 불가
```

## 예시

```go
package main

import "fmt"

func main() {
    // break + 레이블: 2차원 탐색
    matrix := [][]int{
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9},
    }
    target := 5
    found := false

search:
    for i, row := range matrix {
        for j, val := range row {
            if val == target {
                fmt.Printf("%d을(를) [%d][%d]에서 찾음\n", target, i, j)
                found = true
                break search
            }
        }
    }
    if !found {
        fmt.Println("찾지 못함")
    }

    // continue: 에러가 있는 항목 건너뛰기
    items := []string{"apple", "", "banana", "", "cherry"}
    fmt.Println("유효한 항목:")
    for _, item := range items {
        if item == "" {
            continue
        }
        fmt.Println(" -", item)
    }

    // goto: 에러 처리 (리소스 정리)
    if err := step1(); err != nil {
        goto cleanup
    }
    if err := step2(); err != nil {
        goto cleanup
    }
    fmt.Println("모든 단계 성공")
    return

cleanup:
    fmt.Println("리소스 정리 중...")
}

func step1() error { return nil }
func step2() error { return fmt.Errorf("step2 실패") }
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 코드의 출력을 예측하시오:

```go
for i := 0; i < 5; i++ {
    if i == 2 {
        continue
    }
    if i == 4 {
        break
    }
    fmt.Print(i, " ")
}
```

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
loop:
    for i := 0; i < 3; i++ {
        switch i {
        case 1:
            break loop
        default:
            fmt.Println(i)
        }
    }
    fmt.Println("done")
```

**힌트:** `break loop`은 switch가 아닌 for 루프를 종료한다.

### 문제 3 (분석형) ★★★

다음 코드의 출력을 예측하시오:

```go
switch x := 1; x {
case 1:
    fmt.Println("one")
    fallthrough
case 2:
    fmt.Println("two")
    fallthrough
case 3:
    fmt.Println("three")
}
```

**힌트:** `fallthrough`는 조건 검사 없이 다음 case의 본문을 실행한다.
