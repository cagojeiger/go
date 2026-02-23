# Go 전체 EBNF 문법 요약

## 개요

이 문서는 Go 언어의 전체 문법을 EBNF(Extended Backus-Naur Form)로 요약한다. Go 소스 리포지토리의 파서(`src/cmd/compile/internal/syntax/parser.go`)와 Go 명세서를 기반으로 정리하였다.

## EBNF 표기법

```
|   대안 (alternative)
()  그룹 (grouping)
[]  옵션 — 0 또는 1회 (optional)
{}  반복 — 0회 이상 (repetition)
.   규칙 끝 (end of rule)
```

---

## 1. 소스 파일 구조

```
SourceFile    = PackageClause ";" { ImportDecl ";" } { TopLevelDecl ";" } .
PackageClause = "package" PackageName .
PackageName   = identifier .
```

## 2. 임포트

```
ImportDecl  = "import" ( ImportSpec | "(" { ImportSpec ";" } ")" ) .
ImportSpec  = [ "." | PackageName ] ImportPath .
ImportPath  = string_lit .
```

## 3. 최상위 선언

```
TopLevelDecl = Declaration | FuncDecl | MethodDecl .
Declaration  = ConstDecl | TypeDecl | VarDecl .
```

## 4. 상수 선언

```
ConstDecl  = "const" ( ConstSpec | "(" { ConstSpec ";" } ")" ) .
ConstSpec  = IdentifierList [ [ Type ] "=" ExpressionList ] .
```

## 5. 타입 선언

```
TypeDecl   = "type" ( TypeSpec | "(" { TypeSpec ";" } ")" ) .
TypeSpec   = AliasDecl | TypeDef .
AliasDecl  = identifier "=" Type .
TypeDef    = identifier [ TypeParameters ] Type .
```

## 6. 변수 선언

```
VarDecl    = "var" ( VarSpec | "(" { VarSpec ";" } ")" ) .
VarSpec    = IdentifierList ( Type [ "=" ExpressionList ] | "=" ExpressionList ) .
ShortVarDecl = IdentifierList ":=" ExpressionList .
```

## 7. 함수/메서드 선언

```
FuncDecl   = "func" FuncName [ TypeParameters ] Signature [ FuncBody ] .
MethodDecl = "func" Receiver MethodName Signature [ FuncBody ] .
FuncName   = identifier .
MethodName = identifier .
FuncBody   = Block .
Receiver   = Parameters .
```

## 8. 타입 파라미터 (제네릭)

```
TypeParameters  = "[" TypeParamList [ "," ] "]" .
TypeParamList   = TypeParamDecl { "," TypeParamDecl } .
TypeParamDecl   = IdentifierList TypeConstraint .
TypeConstraint  = TypeElem .
TypeElem        = TypeTerm { "|" TypeTerm } .
TypeTerm        = Type | UnderlyingType .
UnderlyingType  = "~" Type .
```

## 9. 타입

```
Type      = TypeName [ TypeArgs ] | TypeLit | "(" Type ")" .
TypeName  = identifier | QualifiedIdent .
TypeArgs  = "[" TypeList [ "," ] "]" .
TypeLit   = ArrayType | StructType | PointerType | FuncType |
            InterfaceType | SliceType | MapType | ChannelType .
```

### 9.1 배열, 슬라이스

```
ArrayType   = "[" Expression "]" ElementType .
SliceType   = "[" "]" ElementType .
ElementType = Type .
```

### 9.2 구조체

```
StructType    = "struct" "{" { FieldDecl ";" } "}" .
FieldDecl     = (IdentifierList Type | EmbeddedField) [ Tag ] .
EmbeddedField = [ "*" ] TypeName [ TypeArgs ] .
Tag           = string_lit .
```

### 9.3 포인터

```
PointerType = "*" BaseType .
BaseType    = Type .
```

### 9.4 함수 타입

```
FuncType      = "func" Signature .
Signature     = Parameters [ Result ] .
Result        = Parameters | Type .
Parameters    = "(" [ ParameterList [ "," ] ] ")" .
ParameterList = ParameterDecl { "," ParameterDecl } .
ParameterDecl = [ IdentifierList ] [ "..." ] Type .
```

### 9.5 인터페이스

```
InterfaceType  = "interface" "{" { InterfaceElem ";" } "}" .
InterfaceElem  = MethodElem | TypeElem .
MethodElem     = MethodName Signature .
```

### 9.6 맵

```
MapType = "map" "[" KeyType "]" ElementType .
KeyType = Type .
```

### 9.7 채널

```
ChannelType = ( "chan" | "chan" "<-" | "<-" "chan" ) ElementType .
```

## 10. 표현식

```
Expression    = UnaryExpr | Expression binary_op Expression .
UnaryExpr     = PrimaryExpr | unary_op UnaryExpr .

binary_op  = "||" | "&&" | rel_op | add_op | mul_op .
rel_op     = "==" | "!=" | "<" | "<=" | ">" | ">=" .
add_op     = "+" | "-" | "|" | "^" .
mul_op     = "*" | "/" | "%" | "<<" | ">>" | "&" | "&^" .
unary_op   = "+" | "-" | "!" | "^" | "*" | "&" | "<-" .
```

### 10.1 피연산자

```
Operand    = Literal | OperandName [ TypeArgs ] | "(" Expression ")" .
Literal    = BasicLit | CompositeLit | FuncLit .
BasicLit   = int_lit | float_lit | imaginary_lit | rune_lit | string_lit .
OperandName = identifier | QualifiedIdent .
QualifiedIdent = PackageName "." identifier .
```

### 10.2 복합 리터럴

```
CompositeLit = LiteralType LiteralValue .
LiteralValue = "{" [ ElementList [ "," ] ] "}" .
ElementList  = KeyedElement { "," KeyedElement } .
KeyedElement = [ Key ":" ] Element .
Key          = FieldName | Expression | LiteralValue .
Element      = Expression | LiteralValue .
```

### 10.3 함수 리터럴

```
FuncLit = "func" Signature FuncBody .
```

### 10.4 1차 표현식

```
PrimaryExpr =
    Operand |
    Conversion |
    MethodExpr |
    PrimaryExpr Selector |
    PrimaryExpr Index |
    PrimaryExpr Slice |
    PrimaryExpr TypeAssertion |
    PrimaryExpr Arguments .

Selector       = "." identifier .
Index          = "[" Expression [ "," ] "]" .
Slice          = "[" [ Expression ] ":" [ Expression ] "]" |
                 "[" [ Expression ] ":" Expression ":" Expression "]" .
TypeAssertion  = "." "(" Type ")" .
Arguments      = "(" [ ( ExpressionList | Type [ "," ExpressionList ] ) [ "..." ] [ "," ] ] ")" .
```

### 10.5 변환

```
Conversion = Type "(" Expression [ "," ] ")" .
MethodExpr = ReceiverType "." MethodName .
```

## 11. 문 (Statements)

```
Statement =
    Declaration | LabeledStmt | SimpleStmt |
    GoStmt | ReturnStmt | BreakStmt | ContinueStmt | GotoStmt |
    FallthroughStmt | Block | IfStmt | SwitchStmt | SelectStmt | ForStmt |
    DeferStmt .

SimpleStmt = EmptyStmt | ExpressionStmt | SendStmt | IncDecStmt |
             Assignment | ShortVarDecl .

Block      = "{" StatementList "}" .
StatementList = { Statement ";" } .
```

### 11.1 단순문

```
EmptyStmt      = .
ExpressionStmt = Expression .
SendStmt       = Channel "<-" Expression .
Channel        = Expression .
IncDecStmt     = Expression ( "++" | "--" ) .
Assignment     = ExpressionList assign_op ExpressionList .
assign_op      = [ add_op | mul_op ] "=" .
```

### 11.2 제어문

```
IfStmt     = "if" [ SimpleStmt ";" ] Expression Block [ "else" ( IfStmt | Block ) ] .

SwitchStmt     = ExprSwitchStmt | TypeSwitchStmt .
ExprSwitchStmt = "switch" [ SimpleStmt ";" ] [ Expression ] "{" { ExprCaseClause } "}" .
ExprCaseClause = ( "case" ExpressionList | "default" ) ":" StatementList .
TypeSwitchStmt = "switch" [ SimpleStmt ";" ] TypeSwitchGuard "{" { TypeCaseClause } "}" .
TypeSwitchGuard = [ identifier ":=" ] PrimaryExpr "." "(" "type" ")" .
TypeCaseClause = ( "case" TypeList | "default" ) ":" StatementList .

ForStmt     = "for" [ Condition | ForClause | RangeClause ] Block .
Condition   = Expression .
ForClause   = [ InitStmt ] ";" [ Condition ] ";" [ PostStmt ] .
RangeClause = [ ExpressionList "=" | IdentifierList ":=" ] "range" Expression .

SelectStmt  = "select" "{" { CommClause } "}" .
CommClause  = CommCase ":" StatementList .
CommCase    = "case" ( SendStmt | RecvStmt ) | "default" .
RecvStmt    = [ ExpressionList "=" | IdentifierList ":=" ] RecvExpr .
RecvExpr    = Expression .
```

### 11.3 분기문

```
ReturnStmt      = "return" [ ExpressionList ] .
BreakStmt       = "break" [ Label ] .
ContinueStmt    = "continue" [ Label ] .
GotoStmt        = "goto" Label .
FallthroughStmt = "fallthrough" .
LabeledStmt     = Label ":" Statement .
Label           = identifier .
```

### 11.4 go / defer

```
GoStmt    = "go" Expression .
DeferStmt = "defer" Expression .
```

## 12. 식별자와 리터럴

```
identifier     = letter { letter | unicode_digit } .
letter         = unicode_letter | "_" .

int_lit        = decimal_lit | binary_lit | octal_lit | hex_lit .
decimal_lit    = "0" | ( "1" … "9" ) [ [ "_" ] decimal_digits ] .
binary_lit     = "0" ( "b" | "B" ) [ "_" ] binary_digits .
octal_lit      = "0" ( "o" | "O" ) [ "_" ] octal_digits .
hex_lit        = "0" ( "x" | "X" ) [ "_" ] hex_digits .

float_lit      = decimal_digits "." [ decimal_digits ] [ decimal_exponent ] |
                 decimal_digits decimal_exponent |
                 "." decimal_digits [ decimal_exponent ] |
                 "0" ( "x" | "X" ) hex_mantissa hex_exponent .

imaginary_lit  = (decimal_digits | int_lit | float_lit) "i" .
rune_lit       = "'" ( unicode_value | byte_value ) "'" .
string_lit     = raw_string_lit | interpreted_string_lit .
raw_string_lit = "`" { unicode_char | newline } "`" .
interpreted_string_lit = `"` { unicode_value | byte_value } `"` .
```

## 13. 키워드 (25개)

```
break    case     chan     const    continue
default  defer    else    fallthrough for
func     go       goto    if       import
interface map     package  range    return
select   struct   switch   type     var
```

## 14. 미리 선언된 식별자

### 타입

```
any  bool  byte  comparable
complex64  complex128
error
float32  float64
int  int8  int16  int32  int64
rune  string
uint  uint8  uint16  uint32  uint64  uintptr
```

### 상수

```
true  false  iota
```

### 제로값

```
nil
```

### 함수

```
append  cap    clear   close   complex
copy    delete  imag   len     make
max     min     new    panic   print
println real    recover
```

---

## 연산자 우선순위 (높은 순)

```
5    *  /  %  <<  >>  &  &^
4    +  -  |  ^
3    ==  !=  <  <=  >  >=
2    &&
1    ||
```

---

## 실습 문제

### 문제 1 (분석형) ★★☆

다음 코드에서 EBNF 규칙 상 어떤 문법 요소가 사용되었는지 분류하시오:

```go
if v, ok := m["key"]; ok {
    fmt.Println(v)
}
```

**요소:** IfStmt, SimpleStmt(ShortVarDecl), Index, Selector, Arguments

### 문제 2 (분석형) ★★★

다음 코드가 문법적으로 유효한지 EBNF를 기반으로 판단하시오:

```go
// (A)
go func() { fmt.Println("hello") }()

// (B)
defer fmt.Println("bye")

// (C)
go fmt.Println("hello")

// (D)
defer func() { recover() }
```

**힌트:** `go`와 `defer` 뒤에는 반드시 함수 호출(Expression의 결과가 CallExpr)이어야 한다. (D)는 함수 리터럴을 호출하지 않는다.
