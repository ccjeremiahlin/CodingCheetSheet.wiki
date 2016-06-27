# Table of Contents
1. [Program Structure](#program-structure)
2. [Variables and Scope](#variables-and-scope)
3. [Control Flow](#control-flow)
4. [Basic Data Type](#basic-data-type)
5. [Function](#function)
6. [String Format](#string-format)
7. [Composite Data Type] (#composite-data-type)
8. [Object-oriented] (#object-oriented)
9. [Concurrency] (#concurrency)
10. [Exception] (#exception)

Language Included: Bourne Shell Script, Go, ...

++Bourne Shell Manual++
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
## Shell
###declare
```
z = 1 #error, will show "z: command not found"
```
```
z=1 #don't put space around '='
echo $z #you got 1
```
### Arithmatic
```
z=5
z=$+1
echo $z # you'll get 5+1
```
```
z=5
z=`expr $z+1`
echo $z # still the same 5+1
```
```
#you need spaces around + sign
z=5
z=`expr $z + 1`
echo $z #You got 6!
```

***
## Ruby
### Optional Initialization
```
  something ||= initial_val;
```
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
## Shell
```shell
  #!/bin/sh
  for i in 1 2 3 4 5
  do
    echo "Looping ... number $i"
  done
  for i in *
  do
    echo "filename: $i"
  done

  LIST="0 1 2 3 4"
  for i in $LIST
  do
    echo $i
  done

  while :  #must have space in between
  do
    echo "Please type something"
    read INPUT
    echo "you typed: $INPUT"
  done

  INPUTSTR=hello
  while [ "$INPUTSTR" != "bye" ]
  do
      echo "Please type something in (bye to quit)"
      read INTPUTSTR
      echo "You typed: $INPUT_STRING"
  done
```
```shell
#reading file line by line
  while read f
  do
    case $f in
      hello)      echo English  ;;
      howdy)      echo American ;;
      gday)       echo Australian ;;
      bonjour)    echo French  ;;
      "guten tag") echo German ;;
      *)           echo Unknown Language: $f
        ;;
    esac
  done < myfile
```
***
#Javascript
### Loop
Basic for loop
```
var str_accum = "";
for (var i = 0; i < 10; i++) {
  str+accum += i;
}
console.log(str_accum);
```
Loop through obj
````
var ary = [1, 2, 3];
ary.sth = 'sth';
console.log('loop through obj: in');
for (let i in ary) console.log(i); //including properties
for (let i of ary) console.log(i); //only iterable items
```
### if/while/do_while/switch are the same as in Java/C, trivial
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
    case t.Hour() < 19:
      fmt.Println("Good Dusk!")
      fallthrough;//explicitly falling through
    default
      fmt.Println("Good Evening.")
  }
```
***
# Basic Data Type
***
## JavaScript
### Literals
```
//integer literal
var int = 0;
int = 3;
int = 1000000;
console.log(int);
var hex = 0x100;
console.log(hex);

var bin = 0b110;
console.log(bin);

//array literal

var coffees = ["French Roast", "Colombian", "Kona"];
console.log(coffees)
```
### Const
```
const f=5;
console.log(f);//5
f=6;
consoel.log(f);//5
```
### Type conversion
```
var one = "1.1"
var two = "2.2"
var sum = parseFloat(one) + (+two);
console.log(sum); //~3.3
```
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
## Ruby
### Closure
```
def counter
  n = 0
  return Proc.new {n+=1}
end
a = counter
a.call # 1
a.call # 2
b = counter
b.call # 1
a.call # 3
```
### Proc
Object version of a block 
```
(1..3).each { |x| puts x*2 }
p = Proc.new { |x| pus x*2 }
(1..3).each(&p)
proc.call 2
```
#### Proc vs Block
1. Procs are objects, blocks are not.
2. At most one block can appear in an argument list; in contrast, you can pss multiple procs to methods.
```
def multiple_procs(proc1, proc2)
  proc1.call
  proc2.call
end
```
### Lambda
```
lam = lambda { |x| puts x*2 }
(1..3).each(&lam)
lam.call 3
```
#### Lambda vs Proc
1. Lambdas check the number of arguments, while procs do not
2. Lambdas and procs treat the 'return' keyword differently 
2.1 return inside of a lambda triggers the code right outside of the lambda code.
2.2 return inside of a proc triggers the code outside of the method where the proc is being executed. Use 'next' instead.
***
## Javascript
### Hoisted Declaration
Function declaration is hoisted.
```
function foo() {
  bar();
  function bar() {
  }
}
```
But assignment performed by them are not. (can't use var bar = function () {} in the above example)

### Arguments
```
function f() {return arguments}
var args = f('a','b','c');
console.log(args.length);//3
console.log(args[0]);//'a'
```
Argument is not an array. Use Array function to deal wth arguments:
```
function printArguments() {
  Array.prototype.forEach.call(arguments, function(item){
    console.log(item);
  });
}
```
#### optional parameters
function pair(x, y) {
  x=x||0; y=y||0;
  return [x, y];
}
#### default parameters
function multiple(a, b=1) {
  return a*b;
}
#### Rest parameter
function multiply2(mulplier, ...theArgs) {
  return theArgs.map(x => multiplier * x);
}
var arr = mulply2(2, 1, 2, 3);
### Closure
Multiple instances of the variable can stay alive at the same time.
```
  function wrapValue(n) {
    var localVar = n;
    return function() {return localVar;};
  }
  var wrap1 = wrapValue(1);
  var wrap2 = wrapValue(2);
  console.log(wrap1);//1
  console.log(wrap2);//2
```
Closure could be thought of that the function keyward as "freezing" the code in its body and wraping it into a package.
```
function multiplier(factor) {
  return function(number) {
    return number * factor;
  }
}
var twice = multiplier(2);
console.log(twice(5));//10
console.log(twice(6));//12
```
Call the outer function and specify arguments for both outer and inner function
```
function outside(x) {
  return function inside(y) {
    return x + y ;
  }
}
console.log(outside(5)(3));//8
```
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
### Function Values
#### Passing function as variables.
```
  func compute(fn func(float64, float64) float64) float65 {
    return fn(3, 4)
  }
  func main() {
    hypot := func(x, y float64) float64 {
      return math.Sqrt(x*x, y*y)
    }
  }
  fmt.Println(hypot(5, 12))
  fmt.Println(compute(hypot))
```
#### Function as closure
Implement a fibonacci function that returns a function (a closure) that returns successive fibonacci numbers.
*Tricky!!*
```
func fibonacci() func() int {
  fn, fn_1 := 1, 0
  return func() int {
    fn, fn_1 = fn+fn_1, fn
    return fn-fn_1
  }
}
```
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
***
## JavaScript
### Array (flexible size)
```javascript
  var fruits = ["Apple", "Banana"];
  console.log(fruits.length);
  //Add to the end of an array
  var newlength=fruits.push("Orange");
  //remove from the end of an array
  var last=fruits.pop();
  //remove from the front of an array
  var first=fruits.shift();
  //Add to the front of an Array
  newlength=fruits.unshift("Strawberry");
  //find the index of an item in the Array
  var pos = fruits.indexOf("Banana");
  //other methods:
  //concat, join, slice(start_index, upto_index)
  //splice(index, count_to_remove[, addElement1[, addElement2[, ...]]])
  //reverse, sort, sort(fn), lastIndexOf, filter, every, some,
  //reduce(callback[, initialValue]), reduceRight
```
### Iterable
function* declaration defins a generator function, which returns a Generator object.
Generators are functions which can be exited and later re-entered.
```
var myIterable = {};
myIterable[Symbol.iterator] = function* () {
  yield 1;
  yield 2;
  yield 3;
};
console.log([...myIterable]); // [1, 2, 3]
```
The above example implements the @@iterator method, meaning that the object must have a property with a Symbol.iterator key.
The iterator could be a generator as above, or it could be an object that implements 'next()', returning a map {value: obj, done: bool};

```
var someString = new String("hi");
someString[Symbol.iterator] = function() {
  return {
    next: function() {
      if (this._first) {
        this._first = false;
        return {value: "bye", done: false };
      } else {
        return {done: true};
      }
    },
    _first: true
  };
}
```
***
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
#### Pointers to Structs
Still access the field using '.'
```
  v := Vertext{1, 2}
  p := &v
  p.X = 1e9
  fmt.Println(v)
```
#### Struct Literals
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

### Maps
```
type Vertex {
  Lat, Long float64
}

var m map[string]Vertex //zero value of a map is nil, a nil map has no keys, nor can keys be added.
m = make(map[string]Vertex)
m["Bell Labs"] = Vertex{40, -74)}
```
#### Map Literal
```
var m = map[string]Vertex{
  "X": Vertex{1, 2},
  "Y": Vertex{3, 4},
}
//or
var n = map[string]Vertex{
  "X": {1, 3},
  "Y": {2, 4},
}
```

#### Mutating Maps
```
  m := make(map[string]int)
  m["Answer"] = 42
  m["Answer"] = 48
  delete(m, "Answer")

  v, ok := m["Answer"]
```
***
#Object-Oriented
***
## Go
Go does not have classes. However, you can define methods on types.
A method is a function with a special receiver argument.
### Go Methods
```
  func (v Vertex) Abs() float64{
    return math.Sqrt(v.X*v.X + v.Y*v.Y)
  }
  func main() {
    v := Vertex{3, 4}
    fmt.Println(v.Abs())
  }
```
You can declare a method on non-struct types, but you can only declare a method with a receiver whose type is defined in the same package as the method. You cannot declare a method with a receiver whose type is defined in another package (which includes the built-in types such as int). (Note: does it implies that we have to use type every time we are declaring a method for a built-in type?)
```
type Myfloat float64
func (f Myfloat) Abs() float64 {
  if f < 0 {
    return float64(-f)
  }
  return float64(f)
}
```
#### Pointer Receivers
Modify the value in/of the receivers
```
  func (v *Vertex) Scale(f float64) {
    v.X = v.X * f
    v.Y = v.Y * f
  }
  func main() {
    v := Vertex{3, 4}
    v.Scale(10)
    fmt.Println(v.Abs())
  }
```
Note that Go interprets the statement v.Scale(5) as (&v).Scale(5), since the Scale method has a pointer receiver.
Also, methods with value receivers take either a value or a pointer as the receiver when they are called:
```
  func (v Vertex) Abs() float64 {
    return math.Sqrt(v.X*v.X + v.Y*v.Y)
  }
  func main(){
    v := Vertex{3, 4}
    fmt.Println(v.Abs())
    p := Vertex(4, 3}
    fmt.Println(p.Abs()))
  }
```
### Interfaces (Polymorphism)
A type implements an interface by implementing its methods. There is no explicit declaration of intent, no "implements" keyword.
Implicit interfaces decouple the definition of an interface from its implementation.
```
  type I interface {
    M()
  }
  type T struct {
    S string
  }
  func (t T) M() {
    fmt.Println(t.S)
  }
  // This method means type T implements the interface I,
  // but we don't need to explicitly declare the it does so.
  func main() {
    var i I = T{"hello"}
    i.M()
  }
```
Interface Values
```
  type I interface {
    M()
  }
  type T struct {
    S string
  }
  func (t *T) M() {
    if t == nil {
      //nill handler
      //it's common to write methods that gracefully 
      //handle being called with a nil receiver
      return
    }
    fmt.Println(t.S)
  }

  type F float64

  func (f F) M() {
    fmt.Println(f)
  }

  func main() {
    var i I
    i = &T("Hello")
    describe(i)
    i.M()

    i = F(math.PI)
    describe(i)
    i.M()
  }
  func describe(i I) {
    fmt.Printf("(%v, %T)\n", i, i)
  }
```
#### Type Assertion
t := i.(T) // to make sure t is assigned the underlying T value of interface holder I.
t, ok := i.(T)  // ok will indicate whether it's ok or not.

#### Type Switch
A type switch is a construct that permits several type assertions in series.
```
  func do(i interface{}) {
    switch v := i.(type) {
      case int:
        //for int
      case string:
        //for string
      default:
        //default
    }
  }
  
```
***
# Concurrency
***
## Go

### Goroutines
```
go f(x, y, z)
```
The evaluation of f, x, y, and z happens in the current goroutin and the execution of f happens in the new one.

#### Channels

ch <- v   // send v to channel ch.
v := <-ch // receive from ch, and
          // assign value to v.

The data flow in the direction of the arrow.

ch := make(chan int) // to make a channel

```
  func sum(s []int, c chan int) {
    sum := 0
    for _, v := range s {
      sum += v
    }
    c <- sum // send sum to c
  }

  func main() {
    s := []int{7, 2, 8, -9, 4, 0}
    c := make(chan int)
    go sum(s[:len(s)/2], c)
    go sum(s[len(s)/2:], c)
    x, y ;= <-c, <-c //receive from c

    fmt.Println(x, y, x+y)
  }
```

#### Buffered Channel
Channels can be buffered. Provide the buffer length as the second argument to make to initialize a buffered channel:
Sends to a buffered channel block only when the buffer is full. Receives block when the buffer is empty.
```
  ch := make(chan int, 2)
```
Note, the following example will get into deadlock if overfilling the buffer without retrieving something from it.
```
  func main() {
    ch := make(chan int, 2)
    ch <- 1
    ch <- 2
    fmt.Println(<-ch)
    fmt.Println(<-ch)
  }
```
#### Range and Close

A sender can close a channel to indicate that no more values will be sent. Receivers can test whether a channel has been closed by assigning a second parameter to the receive expression: after

```
  v, ok := <-ch
```

ok is false if there are no more values to receive and the channel is closed.

The loop for i:= range c receives values from the channel repeatedly until it is closed.
Note: Only the sender should close a channel, never the receiver. Sending on a closed channel will cuase a panic.
Note2: Channels aren't like files: you don't usually ned to close them. Closing is only necessary when the receiver must be told there are no more values coming, such as to terminate a range loop.

```
  func fibonacci(n int, c chan int) {
    x, y := 0, 1
    for i := 0; i < n i++ {
      c <- x
      x, y = y, x + y
    }
    close(c)
  }

  func main() {
    c := make(chan int, 10)
    go fibonacci(cap(c), c)
    for i:= range c {
      fmt.Println(i)
    }
  }
```
#### Select
The 'select' statement lets a gorouting wait on multiple communication operations.
A 'select' blocks until on of its cases can run, then it executes that case. It chooses one at random if multiple are ready.
```
  func fibonacci(c, quit chan int) {
    x, y := 0, 1
    for {
      select {
        case c <- x: //writing to channel c
          x, y = y, x+y
        case <-quit: //reading from channel quit
          fmt.Println("quit")
          return
        default:
          //use a default case to try a send or receive without blocking
      }
    }
  }

  func main() {
    c := make(chan int)
    quit := make(chan int)
    go func() {
      for i := 0; i < 10; i++ {
        fmt.Println(<-c) //reading from channel c
      }
      quit <- 0 //writing to channel quit
    }
    fibonacci(c, quit)
  }
```
#### sync.Mutex
```
type SafeCounter struct {
  v map[string]int
  mux sync.Mutex
}

func (c *SafeCounter) Inc(key string) {
  c.mux.Lock()
  c.v[key]++
  c.mux.Unlock()
}

func (c *SafeCounter) Value(key string) int {
  c.mux.Lock()
  defer c.mux.Unlock()
  return c.v[key]
}

func main() {
  c := SafeCounter{v: make(map[string]int)}
  for i := 0; i < 1000; i++ {
    go c.Inc("somekey")
  }
  time.Sleep(time.Second)
  fmt.Println(c.Value("somekey"))
}
```
***
# Exception
***
## JavaScript
```
function throwException() {
  throw new Error('Problem!');
}
try {
  throwException()
} catch (e) {
  console.log(e);
  console.log(e.stack);
}
```
