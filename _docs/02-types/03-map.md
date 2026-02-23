# 맵 (Map)

## 개요

맵(map)은 키-값 쌍(key-value pair)을 저장하는 해시 테이블 기반 자료구조이다. 키 타입은 `==` 비교가 가능한 타입이어야 한다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:299-303` — `MapType`

## 문법 (EBNF)

```
MapType = "map" "[" KeyType "]" ElementType .
KeyType = Type .
```

## 상세 설명

### 맵 생성

```go
// 리터럴로 생성
m := map[string]int{
    "apple":  3,
    "banana": 5,
}

// make로 생성
m2 := make(map[string]int)        // 빈 맵
m3 := make(map[string]int, 100)   // 초기 용량 힌트
```

### 맵 조작

```go
// 추가/수정
m["cherry"] = 7

// 조회
v := m["apple"]        // 3
v, ok := m["grape"]    // v=0, ok=false (존재하지 않음)

// 삭제
delete(m, "banana")

// 길이
fmt.Println(len(m))
```

### 키 타입 제약

비교 가능한(comparable) 타입만 키로 사용할 수 있다:
- 사용 가능: `bool`, 숫자, `string`, 포인터, 채널, 인터페이스, 구조체(필드 모두 비교 가능), 배열(요소 비교 가능)
- 사용 불가: 슬라이스, 맵, 함수

### nil 맵 vs 빈 맵

```go
var m1 map[string]int    // nil 맵 (m1 == nil → true)
m2 := map[string]int{}   // 빈 맵 (m2 == nil → false)
m3 := make(map[string]int) // 빈 맵

// nil 맵: 읽기 가능, 쓰기 시 panic
fmt.Println(m1["key"])   // 0 (zero value, panic 아님)
// m1["key"] = 1         // panic: assignment to entry in nil map
```

### 순회

맵의 순회 순서는 보장되지 않는다:

```go
m := map[string]int{"a": 1, "b": 2, "c": 3}

for k, v := range m {
    fmt.Println(k, v)   // 순서 무작위
}

for k := range m {
    fmt.Println(k)       // 키만 순회
}
```

## 예시

```go
package main

import "fmt"

func main() {
    // 단어 빈도 카운터
    words := []string{"go", "is", "fun", "go", "is", "great", "go"}
    freq := make(map[string]int)

    for _, w := range words {
        freq[w]++
    }

    for word, count := range freq {
        fmt.Printf("%s: %d\n", word, count)
    }

    // 맵의 존재 확인 패턴
    if count, ok := freq["go"]; ok {
        fmt.Printf("'go' 출현 횟수: %d\n", count)
    }

    // 맵 삭제
    delete(freq, "is")
    fmt.Println("삭제 후:", freq)
}
```

---

## 실습 문제

### 문제 1 (작성형) ★☆☆

두 문자열 슬라이스의 교집합을 반환하는 함수를 작성하시오:

```go
func Intersection(a, b []string) []string {
    // 두 슬라이스에 모두 존재하는 요소 반환 (중복 없이)
}

// 예시:
// Intersection([]string{"a","b","c"}, []string{"b","c","d"}) → ["b","c"]
```

**힌트:** 한쪽 슬라이스를 맵으로 변환하면 O(n+m)에 풀 수 있다.

### 문제 2 (분석형) ★★☆

다음 코드의 출력을 예측하시오:

```go
m := map[string]int{"a": 1, "b": 2}
m2 := m
m2["c"] = 3
fmt.Println(len(m))
fmt.Println(m["c"])
```

**힌트:** 맵은 참조 타입이다. 대입 시 복사가 아닌 같은 해시 테이블을 공유한다.

### 문제 3 (분석형) ★★★

다음 코드에서 문제점을 찾고 수정하시오:

```go
var cache map[string][]byte

func Get(key string) []byte {
    if v, ok := cache[key]; ok {
        return v
    }
    data := fetchFromDB(key)
    cache[key] = data
    return data
}
```

**힌트:** `var`로 선언된 맵은 nil이다.
