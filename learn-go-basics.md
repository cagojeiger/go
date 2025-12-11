# Go 언어 기초 학습 가이드

## 1. Go 언어란?

Go(또는 Golang)는 2009년 Google에서 개발한 정적 타입, 컴파일 언어입니다.

**핵심 특징:**
- **간결함**: 문법이 단순하고 배우기 쉬움
- **빠른 컴파일**: 대규모 프로젝트도 빠르게 컴파일
- **동시성(Concurrency)**: goroutine과 channel로 동시성 프로그래밍 지원
- **가비지 컬렉션**: 메모리 자동 관리
- **정적 타입**: 컴파일 시점에 타입 검사

---

## 2. 기본 타입 (Basic Types)

### 숫자 타입

```go
// 정수형 (Integers)
var a int     // 플랫폼에 따라 32bit 또는 64bit
var b int8    // -128 ~ 127
var c int16   // -32768 ~ 32767
var d int32   // -2147483648 ~ 2147483647
var e int64   // -9223372036854775808 ~ 9223372036854775807

// 부호 없는 정수형 (Unsigned Integers)
var f uint    // 플랫폼에 따라 32bit 또는 64bit
var g uint8   // 0 ~ 255 (byte와 동일)
var h uint16  // 0 ~ 65535
var i uint32  // 0 ~ 4294967295
var j uint64  // 0 ~ 18446744073709551615

// 실수형 (Floating Point)
var k float32  // IEEE 754 32비트 부동소수점
var l float64  // IEEE 754 64비트 부동소수점

// 복소수 (Complex Numbers)
var m complex64   // float32 실수부 + float32 허수부
var n complex128  // float64 실수부 + float64 허수부
```

### 기본 타입

```go
// 불리언 (Boolean)
var isTrue bool = true
var isFalse bool = false

// 문자열 (String) - UTF-8 인코딩, 불변(immutable)
var name string = "안녕하세요"

// 바이트 (Byte) - uint8의 별칭
var b byte = 'A'  // ASCII 65

// 룬 (Rune) - int32의 별칭, 유니코드 코드포인트 표현
var r rune = '한'  // 유니코드 코드포인트
```

### 특수 타입

```go
// any - interface{}의 별칭, 모든 타입을 담을 수 있음
var anything any = "문자열도 되고"
anything = 42  // 숫자도 됨

// nil - 포인터, 채널, 함수, 인터페이스, 맵, 슬라이스의 제로값
var ptr *int = nil
var ch chan int = nil
var m map[string]int = nil
var s []int = nil
```

---

## 3. 변수 선언 방법

```go
// 방법 1: var 키워드 + 타입
var x int = 10

// 방법 2: var 키워드 + 타입 추론
var y = 20  // int로 추론됨

// 방법 3: 짧은 선언 (:=) - 함수 내부에서만 사용 가능
z := 30

// 방법 4: 여러 변수 동시 선언
var a, b, c int = 1, 2, 3
d, e, f := 4, 5, 6

// 방법 5: 블록으로 선언
var (
    name   string = "Go"
    age    int    = 15
    active bool   = true
)

// 상수 선언
const Pi = 3.14159
const (
    StatusOK    = 200
    StatusError = 500
)

// iota - 상수 열거용 (0부터 시작해서 1씩 증가)
const (
    Sunday = iota  // 0
    Monday         // 1
    Tuesday        // 2
    Wednesday      // 3
    Thursday       // 4
    Friday         // 5
    Saturday       // 6
)
```

---

## 4. 복합 타입 (Composite Types)

### 배열 (Array) - 고정 크기

```go
// 배열 선언
var arr [5]int              // [0, 0, 0, 0, 0]
arr2 := [3]string{"a", "b", "c"}
arr3 := [...]int{1, 2, 3}   // 길이 자동 추론

// 배열 접근
arr[0] = 10
fmt.Println(arr[0])  // 10
fmt.Println(len(arr)) // 5
```

### 슬라이스 (Slice) - 동적 크기

```go
// 슬라이스 생성
var s []int                    // nil 슬라이스
s2 := []int{1, 2, 3}          // 리터럴로 생성
s3 := make([]int, 5)          // 길이 5, 용량 5
s4 := make([]int, 5, 10)      // 길이 5, 용량 10

// 슬라이스 연산
s = append(s, 1, 2, 3)        // 요소 추가
s = append(s, s2...)          // 다른 슬라이스 추가

// 슬라이싱
arr := []int{0, 1, 2, 3, 4, 5}
slice1 := arr[1:4]  // [1, 2, 3]
slice2 := arr[:3]   // [0, 1, 2]
slice3 := arr[3:]   // [3, 4, 5]

// 길이와 용량
fmt.Println(len(s))  // 길이
fmt.Println(cap(s))  // 용량
```

### 맵 (Map) - 키-값 쌍

```go
// 맵 생성
var m map[string]int                    // nil 맵
m2 := make(map[string]int)              // 빈 맵
m3 := map[string]int{"one": 1, "two": 2}

// 맵 연산
m2["key"] = 100                         // 추가/수정
value := m2["key"]                      // 조회
delete(m2, "key")                       // 삭제

// 키 존재 확인
value, exists := m3["one"]
if exists {
    fmt.Println("값:", value)
}
```

### 구조체 (Struct)

```go
// 구조체 정의
type Person struct {
    Name string
    Age  int
}

// 구조체 생성
p1 := Person{Name: "철수", Age: 25}
p2 := Person{"영희", 30}  // 순서대로
p3 := new(Person)         // 포인터로 생성

// 필드 접근
fmt.Println(p1.Name)
p1.Age = 26
```

---

## 5. 내장 함수 (Built-in Functions)

```go
// len() - 길이 반환
len("hello")     // 5 (바이트 수)
len([]int{1,2})  // 2
len(map[string]int{"a": 1})  // 1

// cap() - 용량 반환
cap([]int{1,2,3})  // 3

// append() - 슬라이스에 요소 추가
s := []int{1, 2}
s = append(s, 3, 4)  // [1, 2, 3, 4]

// copy() - 슬라이스 복사
dst := make([]int, len(src))
copy(dst, src)

// make() - 슬라이스, 맵, 채널 생성
slice := make([]int, 10)
m := make(map[string]int)
ch := make(chan int, 5)

// new() - 타입의 제로값에 대한 포인터 반환
ptr := new(int)  // *int

// delete() - 맵에서 키 삭제
delete(m, "key")

// close() - 채널 닫기
close(ch)

// panic() - 패닉 발생
panic("오류 발생!")

// recover() - 패닉 복구 (defer와 함께 사용)
defer func() {
    if r := recover(); r != nil {
        fmt.Println("복구됨:", r)
    }
}()

// min(), max() - 최소/최대값 (Go 1.21+)
min(1, 2, 3)  // 1
max(1, 2, 3)  // 3

// clear() - 슬라이스/맵 초기화 (Go 1.21+)
clear(s)  // 슬라이스 요소를 제로값으로
clear(m)  // 맵의 모든 키 삭제
```

---

## 6. 제어문

### 조건문 (if)

```go
// 기본 if
if x > 0 {
    fmt.Println("양수")
}

// if-else
if x > 0 {
    fmt.Println("양수")
} else {
    fmt.Println("음수 또는 0")
}

// if-else if-else
if x > 0 {
    fmt.Println("양수")
} else if x < 0 {
    fmt.Println("음수")
} else {
    fmt.Println("0")
}

// 초기화문 포함 (Go만의 특징)
if err := doSomething(); err != nil {
    fmt.Println("에러:", err)
}
```

### 반복문 (for) - Go의 유일한 반복문

```go
// 기본 for
for i := 0; i < 10; i++ {
    fmt.Println(i)
}

// while처럼 사용
for x < 100 {
    x *= 2
}

// 무한 루프
for {
    // break로 탈출
}

// range로 순회
for index, value := range slice {
    fmt.Println(index, value)
}

for key, value := range m {
    fmt.Println(key, value)
}

// 인덱스만 필요할 때
for i := range slice {
    fmt.Println(i)
}

// 값만 필요할 때
for _, value := range slice {
    fmt.Println(value)
}
```

### switch

```go
// 기본 switch
switch day {
case "월":
    fmt.Println("Monday")
case "화":
    fmt.Println("Tuesday")
default:
    fmt.Println("Other")
}

// 여러 값 매칭
switch day {
case "토", "일":
    fmt.Println("주말")
default:
    fmt.Println("평일")
}

// 조건식 switch (타입 없이)
switch {
case x < 0:
    fmt.Println("음수")
case x == 0:
    fmt.Println("0")
default:
    fmt.Println("양수")
}

// 타입 switch
switch v := i.(type) {
case int:
    fmt.Println("정수:", v)
case string:
    fmt.Println("문자열:", v)
default:
    fmt.Println("알 수 없는 타입")
}
```

---

## 7. 함수 (Functions)

```go
// 기본 함수
func add(a int, b int) int {
    return a + b
}

// 같은 타입 파라미터 축약
func add(a, b int) int {
    return a + b
}

// 다중 반환값 (Go의 특징!)
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("0으로 나눌 수 없음")
    }
    return a / b, nil
}

// 사용
result, err := divide(10, 2)
if err != nil {
    fmt.Println("에러:", err)
}

// 이름 있는 반환값
func rectangle(w, h int) (area, perimeter int) {
    area = w * h
    perimeter = 2 * (w + h)
    return  // 이름 있는 값들이 자동 반환
}

// 가변 인자 함수
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}
sum(1, 2, 3, 4, 5)  // 15

// 익명 함수 (람다)
add := func(a, b int) int {
    return a + b
}

// 클로저
func counter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}
c := counter()
c()  // 1
c()  // 2
c()  // 3
```

---

## 8. 메서드 (Methods)

```go
type Rectangle struct {
    Width, Height int
}

// 값 리시버 메서드
func (r Rectangle) Area() int {
    return r.Width * r.Height
}

// 포인터 리시버 메서드 (값 수정 가능)
func (r *Rectangle) Scale(factor int) {
    r.Width *= factor
    r.Height *= factor
}

// 사용
rect := Rectangle{10, 5}
fmt.Println(rect.Area())  // 50
rect.Scale(2)
fmt.Println(rect.Area())  // 200
```

---

## 9. 인터페이스 (Interfaces)

```go
// 인터페이스 정의
type Shape interface {
    Area() float64
}

type Circle struct {
    Radius float64
}

func (c Circle) Area() float64 {
    return 3.14159 * c.Radius * c.Radius
}

type Rectangle struct {
    Width, Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

// 인터페이스 사용 - 암시적 구현!
func printArea(s Shape) {
    fmt.Println("면적:", s.Area())
}

printArea(Circle{5})        // 면적: 78.53975
printArea(Rectangle{4, 3})  // 면적: 12

// 빈 인터페이스 - 모든 타입 허용
var i interface{}
i = 42
i = "hello"
i = []int{1, 2, 3}

// 타입 단언 (Type Assertion)
value, ok := i.(string)
if ok {
    fmt.Println("문자열:", value)
}
```

---

## 10. 에러 처리 (Error Handling)

```go
// error 인터페이스
type error interface {
    Error() string
}

// 에러 반환
func openFile(name string) (*File, error) {
    if name == "" {
        return nil, errors.New("파일명이 비어있음")
    }
    // ...
    return file, nil
}

// 에러 처리 패턴
file, err := openFile("test.txt")
if err != nil {
    log.Fatal(err)  // 또는 return err
}

// fmt.Errorf로 포맷팅된 에러 생성
err := fmt.Errorf("파일 %s를 찾을 수 없음", filename)

// 에러 래핑 (Go 1.13+)
err := fmt.Errorf("파일 열기 실패: %w", originalErr)

// 래핑된 에러 확인
if errors.Is(err, os.ErrNotExist) {
    fmt.Println("파일이 존재하지 않음")
}

// 커스텀 에러 타입
type MyError struct {
    Code    int
    Message string
}

func (e *MyError) Error() string {
    return fmt.Sprintf("에러 %d: %s", e.Code, e.Message)
}
```

---

## 11. 동시성 (Concurrency)

### Goroutine - 경량 스레드

```go
// goroutine 시작
go func() {
    fmt.Println("병렬 실행!")
}()

// 함수를 goroutine으로 실행
go myFunction()

// 익명 함수와 파라미터
go func(msg string) {
    fmt.Println(msg)
}("안녕!")
```

### Channel - goroutine 간 통신

```go
// 채널 생성
ch := make(chan int)        // 버퍼 없는 채널
ch := make(chan int, 5)     // 버퍼 크기 5인 채널

// 채널로 값 보내기
ch <- 42

// 채널에서 값 받기
value := <-ch

// 채널 닫기
close(ch)

// 채널이 닫혔는지 확인
value, ok := <-ch
if !ok {
    fmt.Println("채널이 닫힘")
}

// range로 채널 순회 (닫힐 때까지)
for value := range ch {
    fmt.Println(value)
}
```

### Select - 여러 채널 대기

```go
select {
case msg1 := <-ch1:
    fmt.Println("ch1에서 받음:", msg1)
case msg2 := <-ch2:
    fmt.Println("ch2에서 받음:", msg2)
case ch3 <- "hello":
    fmt.Println("ch3으로 보냄")
case <-time.After(1 * time.Second):
    fmt.Println("타임아웃")
default:
    fmt.Println("대기 중인 채널 없음")
}
```

### 동기화 (sync 패키지)

```go
// WaitGroup - goroutine 완료 대기
var wg sync.WaitGroup

for i := 0; i < 5; i++ {
    wg.Add(1)
    go func(n int) {
        defer wg.Done()
        fmt.Println(n)
    }(i)
}
wg.Wait()  // 모든 goroutine 완료 대기

// Mutex - 상호 배제
var mu sync.Mutex
var count int

func increment() {
    mu.Lock()
    defer mu.Unlock()
    count++
}

// RWMutex - 읽기/쓰기 락
var rwmu sync.RWMutex

func read() {
    rwmu.RLock()
    defer rwmu.RUnlock()
    // 읽기 작업
}

func write() {
    rwmu.Lock()
    defer rwmu.Unlock()
    // 쓰기 작업
}
```

---

## 12. defer, panic, recover

### defer - 지연 실행

```go
func readFile() {
    file, err := os.Open("test.txt")
    if err != nil {
        return
    }
    defer file.Close()  // 함수 종료 시 실행

    // 파일 처리...
}

// defer는 LIFO(스택) 순서로 실행
func example() {
    defer fmt.Println("1")
    defer fmt.Println("2")
    defer fmt.Println("3")
}
// 출력: 3, 2, 1
```

### panic과 recover

```go
func mayPanic() {
    panic("문제 발생!")
}

func safeCall() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("패닉 복구:", r)
        }
    }()

    mayPanic()
    fmt.Println("이 줄은 실행되지 않음")
}
```

---

## 13. 패키지 (Packages)

```go
// 패키지 선언 (모든 Go 파일의 첫 줄)
package main

// 임포트
import "fmt"

// 여러 패키지 임포트
import (
    "fmt"
    "os"
    "strings"
)

// 별칭 사용
import (
    f "fmt"
    . "math"  // math의 모든 것을 현재 네임스페이스로
    _ "image/png"  // 부작용만 위한 임포트
)

// main 패키지와 main 함수 = 실행 파일의 진입점
package main

func main() {
    fmt.Println("Hello, World!")
}

// 대문자로 시작 = exported (public)
// 소문자로 시작 = unexported (private)
func PublicFunction() {}   // 외부에서 접근 가능
func privateFunction() {}  // 패키지 내부에서만 접근 가능
```

---

## 14. 모듈 시스템 (Go Modules)

```bash
# 새 모듈 초기화
go mod init myproject

# 의존성 다운로드
go mod download

# 의존성 정리
go mod tidy

# 의존성 추가
go get github.com/example/package
```

```go
// go.mod 파일 예시
module myproject

go 1.21

require (
    github.com/example/package v1.2.3
)
```

---

## 15. 테스트 (Testing)

```go
// math.go
package math

func Add(a, b int) int {
    return a + b
}

// math_test.go
package math

import "testing"

func TestAdd(t *testing.T) {
    result := Add(2, 3)
    if result != 5 {
        t.Errorf("Add(2, 3) = %d; want 5", result)
    }
}

// 테이블 기반 테스트
func TestAddTable(t *testing.T) {
    tests := []struct {
        a, b, want int
    }{
        {1, 2, 3},
        {0, 0, 0},
        {-1, 1, 0},
    }

    for _, tt := range tests {
        got := Add(tt.a, tt.b)
        if got != tt.want {
            t.Errorf("Add(%d, %d) = %d; want %d",
                tt.a, tt.b, got, tt.want)
        }
    }
}

// 벤치마크
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(1, 2)
    }
}
```

```bash
# 테스트 실행
go test
go test -v              # 상세 출력
go test -cover          # 커버리지
go test -bench=.        # 벤치마크
```

---

## 16. 자주 사용하는 표준 라이브러리

```go
// fmt - 포맷팅 입출력
fmt.Println("출력")
fmt.Printf("포맷: %d, %s\n", 42, "hello")
fmt.Sprintf("문자열로 반환: %d", 42)

// strings - 문자열 처리
strings.Contains("hello", "ell")  // true
strings.Split("a,b,c", ",")       // ["a", "b", "c"]
strings.Join([]string{"a", "b"}, "-")  // "a-b"
strings.ToUpper("hello")          // "HELLO"

// strconv - 문자열 변환
strconv.Atoi("42")           // 42, nil
strconv.Itoa(42)             // "42"
strconv.ParseFloat("3.14", 64)

// os - 운영체제 기능
os.Getenv("HOME")
os.Args  // 명령행 인자
os.Exit(1)

// io - 입출력
io.Copy(dst, src)
io.ReadAll(reader)

// time - 시간
time.Now()
time.Sleep(time.Second)
time.Since(start)

// encoding/json - JSON
json.Marshal(data)
json.Unmarshal(bytes, &data)

// net/http - HTTP
http.Get("https://example.com")
http.ListenAndServe(":8080", handler)
```

---

## 17. Hello World 예제

```go
package main

import "fmt"

func main() {
    fmt.Println("안녕하세요, Go 세계!")
}
```

```bash
# 실행
go run main.go

# 빌드
go build -o myapp main.go
./myapp
```

---

## 학습 리소스

1. **공식 문서**: https://go.dev/doc/
2. **A Tour of Go**: https://go.dev/tour/ (대화형 튜토리얼)
3. **Effective Go**: https://go.dev/doc/effective_go
4. **Go by Example**: https://gobyexample.com/
5. **이 저장소의 `src/` 디렉토리**: 표준 라이브러리 소스 코드

---

*이 가이드는 Go 언어의 핵심 개념을 담고 있습니다. 더 자세한 내용은 공식 문서를 참고하세요.*
