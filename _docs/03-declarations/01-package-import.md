# 패키지와 임포트 (Package & Import)

## 개요

Go 프로그램은 패키지(package) 단위로 구성된다. 모든 소스 파일은 반드시 `package` 선언으로 시작하며, 다른 패키지의 기능을 사용하려면 `import`로 가져온다.

> 출처: `src/cmd/compile/internal/syntax/nodes.go:37-45` — `File`, `src/cmd/compile/internal/syntax/nodes.go:58-64` — `ImportDecl`

## 문법 (EBNF)

```
SourceFile    = PackageClause ";" { ImportDecl ";" } { TopLevelDecl ";" } .
PackageClause = "package" PackageName .
PackageName   = identifier .

ImportDecl    = "import" ( ImportSpec | "(" { ImportSpec ";" } ")" ) .
ImportSpec    = [ "." | PackageName ] ImportPath .
ImportPath    = string_lit .
```

## 상세 설명

### 패키지 선언

```go
package main        // 실행 가능한 프로그램
package http        // 라이브러리 패키지
package http_test   // 외부 테스트 패키지
```

- `main` 패키지: `main()` 함수가 프로그램의 진입점
- 디렉토리 하나에 하나의 패키지 (테스트 제외)
- 패키지명은 디렉토리명과 일치하는 것이 관례

### import 형식

```go
// 단일 임포트
import "fmt"

// 그룹 임포트 (관례)
import (
    "fmt"
    "os"
    "strings"
)

// 표준 라이브러리 / 서드파티 / 내부 패키지를 빈 줄로 구분
import (
    "fmt"
    "net/http"

    "github.com/gin-gonic/gin"

    "myproject/internal/db"
)
```

### import 변형

```go
// 별칭 (alias)
import myfmt "fmt"
myfmt.Println("hello")

// 도트 임포트 — 패키지명 없이 접근 (권장하지 않음)
import . "fmt"
Println("hello")

// 빈 임포트 — 부작용(init 함수)만 사용
import _ "net/http/pprof"
import _ "image/png"  // png 디코더 등록
```

### init 함수

패키지 초기화 시 자동 호출된다. 여러 개 정의 가능:

```go
package mypackage

var config map[string]string

func init() {
    config = make(map[string]string)
    config["env"] = "development"
}

func init() {
    // 두 번째 init도 가능
    fmt.Println("패키지 초기화 완료")
}
```

초기화 순서: 임포트 의존 순서 → 패키지 수준 변수 → init() 함수들

### 내보내기 (Export) 규칙

대문자로 시작하는 식별자만 패키지 외부에서 접근 가능:

```go
package mylib

var PublicVar = "외부 접근 가능"     // exported
var privateVar = "내부만 접근 가능"   // unexported

func PublicFunc() {}   // exported
func privateFunc() {}  // unexported

type PublicType struct {
    PublicField  int    // exported
    privateField int    // unexported
}
```

### 내부 패키지 (internal)

`internal` 디렉토리 하위 패키지는 부모 디렉토리에서만 임포트 가능:

```
myproject/
├── cmd/
│   └── server/
│       └── main.go       // internal/db 임포트 가능
├── internal/
│   └── db/
│       └── db.go
└── pkg/
    └── api/
        └── api.go        // internal/db 임포트 불가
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
    // math/rand 패키지 사용 — 패키지명은 "rand"
    src := rand.NewSource(time.Now().UnixNano())
    r := rand.New(src)
    fmt.Println("랜덤 숫자:", r.Intn(100))

    // 중첩 패키지: "net/http"의 패키지명은 "http"
    // http.ListenAndServe(":8080", nil)
}
```

---

## 실습 문제

### 문제 1 (분석형) ★☆☆

다음 코드의 문제점을 찾으시오:

```go
package main

import (
    "fmt"
    "os"
)

func main() {
    fmt.Println("hello")
}
```

**힌트:** Go는 사용하지 않는 import를 허용하지 않는다.

### 문제 2 (분석형) ★★☆

다음 프로젝트 구조에서 `main.go`가 `helper.go`의 `add` 함수를 호출할 수 없는 이유는?

```
myproject/
├── main.go      // package main
└── utils/
    └── helper.go // package utils, func add(a, b int) int
```

**힌트:** 소문자로 시작하는 함수는 패키지 외부에서 접근할 수 없다.

### 문제 3 (작성형) ★★☆

아래 구조에서 `calculator` 패키지를 작성하고 `main.go`에서 사용하시오:

```
myproject/
├── go.mod
├── main.go         // package main
└── calculator/
    └── calc.go     // package calculator
```

요구사항:
- `Add(a, b int) int` — 덧셈
- `Subtract(a, b int) int` — 뺄셈
- `internal` 함수 `validate` — 외부 접근 불가
