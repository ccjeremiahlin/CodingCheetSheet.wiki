# Table of Contents
1. [Program Structure](#program-structure)
2. [Variables and Scope](#variables-and-scope)
3. [Control Flow](#control-flow)
4. [Basic Data Type](#basic-data-type)
5. [Function](#function)
6. [String Fmt](#string-format)

++Reference: A Tour of Go++

***
# Program Structure
***
## Go
Use *package* to indicate the package that the current source file belongs to.
### Declare package
```go
package main
```
### Import package
Use *import* to declare usage of other package
```go
import "fmt"
import (
  "fmt"
  "log"
  "net/http"
)
```
### Export entities
In a package, exported identifiers start with an upper-case letter.
The source code that imports a package can refer to names exported in the package by using a qualified identifier.
```go
package tempconv
type Celsius float64
```
```go
import "tempconv"
func main() {
  var c = tempconv.Celsius
}
```
It's an error to import a package and then not refer to it. We can use the **golang.org/x/tools/cmd/goimports** tool, which automatically inserts and removes packages from the import declaration as necesary.
### Init a package
Use *init* function to make sure the package-level variables are initialized.
```
package popcount
var pc [256]byte
func init() {
  for i:= range pc {
    pc[i] = pc[i/2] + byte(i&1)
  }
}
```
***
# Variables and Scope
***
## Go
### Variable declaration
```go
var s string
fmt.Println(s)
var i, j, k int
var b, f, s = true, 2.3, "four"
```
Short variable declarations, which must declare at least one new variable.
```go
anim := gif.GIF{LoopCount: nframs}
freq := rand.Float64() * 3.0
t := 0.0
i, j := 0, 1
```
### Pointer
Syntax is very similar to C/C++, but amazingly, free is not required. Compiler and garbage collector will take care of it. Pointers to local variables in a function are allowed and the lifetime is determined by whether the variable is reachable.

No pointer arithmetic.
```
func incr(p *int) int {
  *p++
  return *p
}
v:=1
incr(&v) //v==2
fmt.Println(incr(&v)) //"3"
```

```
var global *int
func f() {
  var x int
  x = 1
  global = &x
}
f()
fmt.Println(*int)
```

The **new** function. 

```go
p := new(int)
fmt.Println(*p)
*p = 2
fmt.println(*p)
```

### Assignment
#### Tuple Assignment
```
func fib(n int) int {
  x, y := 0, 1
  for i := 0; i < n; i++ {
    x, y = y, x+y
  }
  return x
}
```
#### Blank identifier
```go
_, err = io.Copy(dst, src)
_, ok = x.(T) //check type but discard result
```
#### Implicit assignment
```
medals := []string{"gold", "silver", "bronze"}
```
is equilavent to
```
medals[0] = "gold"
medals[1] = "silver"
medals[2] = "bronze"
```
### Type Declarations
*type name underlying-type*
```
type Celsius float64
type Fahrenheit float64
```
***
# Control Flow
***
##Go
### Loop
The *for* loop is the only loop statement in Go, with different forms.
#### Init; Condition; Post
```
for i := 0; i < NFRAMES; i++ {
  //...
}
```
#### Condition
```
x := NUMBER
for x > 0 {
  --x
}
```
#### Infinite
```
for {
  //infinite loop
}
```
#### Iterates over a range of values from string or slice.
```
s, sep := "", ""
for _, arg := range osArgs[1:] {
  s += sep + arg
  sep = " "
}
fmt.Println(s)
```
"*_*" blank identifier, used whenever syntax requires a variable name but program logic does not.
### If
```
if x < 0 {
  return sqrt(-x) + "i"
}
```
#### If with a short statement
Variables declared by the statement are only in scope until the end of the if, and any of the else  blocks.
```
if v := math.Pow(x, n); v < lim {
  return v
} else {
  return sqrt(v)
}
```
### Switch
A case body breaks automatically, unless it ends with a fallthrough statement.
```
  switch os:= runtime.GOOS; os {
    case "darwin":
      fmt.Print("OS X.")
    case "linux"
      fmt.Println(Linux.)
    default:
      fmt.Printf("%s. ")
  }
```
#### Switch evaluation order
From top to bottom, stopping when a case succeeds.
switch i {
  case 0:
  case f():
}
doest not call f() if i==0
#### Switch with no condition
Switch without a condition is the same as 'switch true'
--> a clean way to write long if-then-else chains.
```
  t := time.Now()
  switch {
    case t.Hour() < 12:
      fmt.Println("Good Morning!")
    case t.Hour() < 17:
      fmt.Println("Good Afternoon!")
    default
      fmt.Println("Good Evening.")
  }
```
***
# Basic Data Type
***
## Go
### built-in type
bool

string

int int8 int16 int32 int64

uint uint8 uint16 uint32 uint64 uintptr

byte//alias for uint8

rune//alias for int32, which represents a Unicode code point

float32 float64

complex64 complex128

### Factored declaration into block

```
var (
  ToBe bool   = false
  MaxInt int64 = 1<<64 -1
  z   eomplex128 = cmplx.Sqrt(-5 + 12i)
)
```

### Default values

Note: Variables declared without an explicit are assigned the zero values.

### Type Conversions
```
IntMax int64 = 1<<64 - 1
Float f = float64(IntMax)
```

### Type inference
```
mi := 1<<64-1
var anothermi = mi
```

### Constants

Declared like variables, but with the const keyword.
Constants can be 'character', 'string', 'boolbean', or numberic values.
*Constants cannot be declared using the := syntax*
```
const Pi = 3.14
const World = "世界"
```
***
# Function
***
## Go
### Arguments and Multiple Return Values
Omit type declaration from all but the last.
Return any number of results.
```
func swap(x, y string) (string, string) {
  return y, x
}
```
### Named Return Values
Go's return values may be named. A *return* statement without arguments returns the named return values.
```
func split(sum int) (x, y int) {
  x = sum * 4 / 9
  y = sum - x
  return
}
func main() {
  fmt.Println(split(17))
}
```
### Defer
A defer statement defers the execution of a function until the surrounding function returns.
```
  func main() {
    defer fmt.Println("world")
    fmt.Println("hello")
  }
```
#### Stacking defers
Deferred function calls are pushed onto a stack, when a function returns, its deferred calls are executed in last-in-first-out order.
***
# String Format
***
## Go
  %T: type of the variable
  %v: value of the variable
```
  var (
    ToBe bool = false
    MaxInt int64 = 1<<64 -1
    z complex128 = cmplx.Sqrt(-5 + 12i)
  )
  const f = "%T(%v)\n"
  fmt.Printf(f, ToBe, ToBe)
  fmt.Printf(f, MaxInt, MaxInt)
  fmt.Printf(f, z, z)
```
***
# Composite Data Type
## Go
### Struct
```
type Vertext struct {
  X int
  Y int
}
func main() {
  fmt.Println(Vertex{1, 2})
  v := Vertext{3, 4}
  v.X = 5
  fmt.Println(v.X)
}
```
### Pointers to Structs
Still access the field using '.'
```
  v := Vertext{1, 2}
  p := &v
  p.X = 1e9
  fmt.Println(v)
```
### Struct Literals
```
  var (
    v1 = Vertex{1, 2}
    v2 = Vertex{X: 1}
    v3 = Vertex{}
    p = &Vertex{1, 2}
  )
```
### Arrays
[n]T is an array of n values of type T.
```
  var a [10]int
  primes := [6]int{2, 3, 6, 7, 11, 13}
```
### Slices
A slice does not store any data, it just describes a section of an underlying array. Changing the elements of a slice modifies the corresponding elements of its underlying array. Other slices that share the same underlying array will see those changes.
```
  primes := [6]int{2, 3, 5, 7, 11, 13}
  var s[]int = primes[1:4]
  fmt.Println(s)
```
#### Slicing slices
Slices could be sliced. Use len() and cap() to get length and capacity of slices.
```
package main

import "fmt"

func main() {
  a := [6]int{2, 3, 5, 7, 11, 13}
  s := a[:]
  s = s[1:4]
  fmt.Println(s) //[3 5 7]
  fmt.Printf("len=%d cap=%d %v\n" len(s), cap(s), s)

  s = s[:2]
  fmt.Println(s) //[3 5]

  s = s[1:]
  fmt.Println(s) //[5]
  fmt.Println(a) //[2 3 5 7 11 13]
}
```
#### Make slices
```
  a := make([]int, 5) //len(a) = cap(a) = 5
  b := make([]int, 0, 5) //len(b) = 0, cap(b)=5
  b = b[:cap(b)] // len(b) = 5, cap(b) = 5
  b = b[1:] // len(b) = 4, cap(b) = 5
```
#### Apend
```
  var s[]int
  s = append(s, 0)
  s = append(s, 1)
  s = append(s, 2, 3, 4)
```

### Range

The *range* form of the *for* loop iterates over a slice or map.
```
  var pow = []int{1, 2, 4, 8, 16, 32, 64, 128}
  func main() {
    for i, v := range pow { //replace i with _ to ignore the index
      fmt.Printf("2**%d = %d\n", i, v)
    }
  }
```
### Two-dimensional Slice
Useful for image processing, ...
```
  //alloc each row manually
  s = make([][]int, y)
  for i := range s {
    s[i] = make([]int, x)
  }
```
```
  //one allocation, sliced into lines
  s = make([][]int, y)
  p = make([]int, y*x)
  for i := s {
    s[i], p = p[:x], p[x:]
  }
```
