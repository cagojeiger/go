# 포인터 (Pointer)

## 개요

포인터(pointer)는 변수의 메모리 주소를 저장하는 타입이다. Go의 포인터는 C와 달리 포인터 산술(pointer arithmetic)을 지원하지 않아 안전하다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go` — 포인터는 `*` 연산자(`Operation` 노드)로 표현

## 문법 (EBNF)

```
PointerType = "*" BaseType .
BaseType    = Type .
```

## 상세 설명

### 포인터 기본

```go
var x int = 42
var p *int = &x    // x의 주소를 p에 저장

fmt.Println(p)     // 0xc000014098 (메모리 주소)
fmt.Println(*p)    // 42 (역참조, dereference)

*p = 100           // 포인터를 통해 값 변경
fmt.Println(x)     // 100
```

### 포인터의 제로값

```go
var p *int         // nil
fmt.Println(p)     // <nil>
// fmt.Println(*p) // panic: nil pointer dereference
```

### new 함수

`new(T)`는 `T` 타입의 제로값을 할당하고 그 포인터를 반환한다:

```go
p := new(int)      // *int, 값은 0
*p = 42
fmt.Println(*p)    // 42
```

### 포인터와 함수

Go는 값에 의한 전달(pass by value)이므로, 함수에서 원본을 수정하려면 포인터를 사용한다:

```go
func double(x int) {
    x *= 2   // 복사본만 변경, 원본 불변
}

func doublePtr(x *int) {
    *x *= 2  // 원본 변경
}

n := 10
double(n)
fmt.Println(n)      // 10 (변화 없음)

doublePtr(&n)
fmt.Println(n)      // 20
```

### 포인터 리시버 vs 값 리시버

```go
type Counter struct {
    n int
}

// 값 리시버: 복사본에서 동작
func (c Counter) Value() int {
    return c.n
}

// 포인터 리시버: 원본 수정
func (c *Counter) Increment() {
    c.n++
}

c := Counter{}
c.Increment()       // (&c).Increment() 자동 변환
fmt.Println(c.Value()) // 1
```

### 구조체 포인터와 자동 역참조

```go
type Point struct {
    X, Y int
}

p := &Point{1, 2}
fmt.Println(p.X)    // (*p).X와 동일 — 자동 역참조
p.X = 10
```

### 포인터 비교

```go
a, b := 42, 42
p1, p2 := &a, &a
p3 := &b

fmt.Println(p1 == p2)  // true  (같은 변수)
fmt.Println(p1 == p3)  // false (다른 변수)

var p4 *int
fmt.Println(p4 == nil) // true
```

## 예시

```go
package main

import "fmt"

// 연결 리스트 — 포인터 활용의 대표적 사례
type Node struct {
    Value int
    Next  *Node
}

func (n *Node) Append(val int) {
    curr := n
    for curr.Next != nil {
        curr = curr.Next
    }
    curr.Next = &Node{Value: val}
}

func (n *Node) Print() {
    for curr := n; curr != nil; curr = curr.Next {
        fmt.Printf("%d ", curr.Value)
    }
    fmt.Println()
}

func main() {
    head := &Node{Value: 1}
    head.Append(2)
    head.Append(3)
    head.Print() // 1 2 3

    // 포인터로 swap
    a, b := 10, 20
    swap(&a, &b)
    fmt.Println(a, b) // 20 10
}

func swap(a, b *int) {
    *a, *b = *b, *a
}
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 코드의 출력을 예측하시오:

```go
type Data struct {
    Value int
}

func modify(d Data) {
    d.Value = 999
}

func modifyPtr(d *Data) {
    d.Value = 999
}

d := Data{Value: 1}
modify(d)
fmt.Println(d.Value)

modifyPtr(&d)
fmt.Println(d.Value)
```

### 문제 2 (분석형) ★★☆

다음 코드에서 버그를 찾고 수정하시오:

```go
func createPointers() []*int {
    var result []*int
    for i := 0; i < 5; i++ {
        result = append(result, &i)
    }
    return result
}

ptrs := createPointers()
for _, p := range ptrs {
    fmt.Println(*p)
}
```

**힌트:** 루프 변수 `i`의 주소는 매 반복마다 같다. Go 1.22 이전과 이후에 동작이 다르다.

### 문제 3 (작성형) ★★☆

포인터 리시버를 사용하여 이진 트리의 삽입 메서드를 구현하시오:

```go
type TreeNode struct {
    Value       int
    Left, Right *TreeNode
}

func (t *TreeNode) Insert(val int) {
    // 이진 탐색 트리에 값 삽입
}
```
