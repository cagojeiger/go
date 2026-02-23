# 구조체 (Struct)

## 개요

구조체(struct)는 이름이 있는 필드(field)들의 모음이다. Go에서 데이터를 그룹화하는 가장 기본적인 방법이며, 클래스 대신 사용한다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:272-277` — `StructType`

## 문법 (EBNF)

```
StructType    = "struct" "{" { FieldDecl ";" } "}" .
FieldDecl     = (IdentifierList Type | EmbeddedField) [ Tag ] .
EmbeddedField = [ "*" ] TypeName [ TypeArgs ] .
Tag           = string_lit .
```

## 상세 설명

### 구조체 선언

```go
type Person struct {
    Name string
    Age  int
}

// 익명 구조체
point := struct {
    X, Y int
}{10, 20}
```

### 구조체 초기화

```go
// 필드명 지정 (권장)
p1 := Person{Name: "Alice", Age: 30}

// 순서대로 (필드 순서 변경 시 깨짐)
p2 := Person{"Bob", 25}

// 제로값
var p3 Person   // Name="", Age=0

// new로 포인터 생성
p4 := new(Person)  // *Person, 제로값
```

### 필드 접근

```go
p := Person{Name: "Alice", Age: 30}
fmt.Println(p.Name)  // Alice
p.Age = 31

// 포인터를 통한 접근 (자동 역참조)
pp := &p
fmt.Println(pp.Name)   // Alice ((*pp).Name과 동일)
```

### 임베딩 (Embedding)

Go는 상속 대신 임베딩을 통해 코드를 재사용한다:

```go
type Animal struct {
    Name string
}

func (a Animal) Speak() string {
    return a.Name + " speaks"
}

type Dog struct {
    Animal       // 임베딩 (필드명 없이 타입만)
    Breed string
}

d := Dog{Animal: Animal{Name: "Rex"}, Breed: "Husky"}
fmt.Println(d.Name)    // Rex (Animal.Name에 직접 접근)
fmt.Println(d.Speak()) // Rex speaks (승격된 메서드)
```

### 구조체 태그 (Tag)

필드에 메타데이터를 부착할 수 있다. 리플렉션으로 읽는다:

```go
type User struct {
    ID       int    `json:"id" db:"user_id"`
    Name     string `json:"name"`
    Password string `json:"-"`           // JSON에서 제외
}
```

### 구조체 비교

모든 필드가 비교 가능하면 구조체도 `==`로 비교 가능하다:

```go
p1 := Person{Name: "Alice", Age: 30}
p2 := Person{Name: "Alice", Age: 30}
fmt.Println(p1 == p2)  // true
```

슬라이스/맵 필드가 있으면 비교 불가:

```go
type Data struct {
    Values []int  // 슬라이스 → 비교 불가
}
// var a, b Data
// a == b  // 컴파일 에러
```

## 예시

```go
package main

import "fmt"

type Rectangle struct {
    Width, Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func (r Rectangle) Perimeter() float64 {
    return 2 * (r.Width + r.Height)
}

// 임베딩 예시
type ColoredRect struct {
    Rectangle           // 임베딩
    Color     string
}

func main() {
    r := Rectangle{Width: 10, Height: 5}
    fmt.Printf("넓이: %.1f\n", r.Area())         // 50.0
    fmt.Printf("둘레: %.1f\n", r.Perimeter())     // 30.0

    cr := ColoredRect{
        Rectangle: Rectangle{Width: 3, Height: 4},
        Color:     "red",
    }
    fmt.Printf("색상: %s, 넓이: %.1f\n", cr.Color, cr.Area()) // 승격된 메서드
}
```

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

다음 구조체와 메서드를 완성하시오:

```go
type Stack struct {
    // 내부 저장소 정의
}

func (s *Stack) Push(val int) { /* ... */ }
func (s *Stack) Pop() (int, bool) { /* ... */ }
func (s *Stack) Len() int { /* ... */ }

// 사용 예:
// s := &Stack{}
// s.Push(1); s.Push(2); s.Push(3)
// v, _ := s.Pop()  // v=3
// fmt.Println(s.Len()) // 2
```

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
type Base struct {
    ID int
}
func (b Base) Describe() string {
    return fmt.Sprintf("Base#%d", b.ID)
}

type Derived struct {
    Base
    ID int  // Base.ID를 가림(shadow)
}

d := Derived{Base: Base{ID: 1}, ID: 2}
fmt.Println(d.ID)
fmt.Println(d.Base.ID)
fmt.Println(d.Describe())
```

**힌트:** 임베딩된 필드와 같은 이름의 필드가 있으면 외부 구조체 필드가 우선한다. 하지만 메서드의 리시버는 변하지 않는다.

### 문제 3 (작성형) ★★★

임베딩을 사용하여 `io.Reader`와 `io.Writer`를 모두 만족하는 `ReadWriter` 구조체를 작성하시오:

```go
type ReadWriter struct {
    // io.Reader와 io.Writer를 임베딩
}

// bytes.Buffer를 감싸서 사용할 수 있어야 함
```
