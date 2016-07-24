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
11. [File IO] (#file-io)

Language Included: Bourne Shell Script, Go, Javascript, Ruby

# Reference:
- Bourne Shell Manual
- A Tour of Go
- Ruby Tutorial

***
# Program Structure
***
## Swift
Semicolons are required if you want to write multiple seperate statements on a single lin;
let cat = "cat"; print(cat)
***
## Ruby
include: mixes in specified module methods as instance methods in the target class.
extend: mixes in specified module methods as class methods in the target class.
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
## Swift
### Constans and Variables
```
let maximumNumberOfLoginAttemtps = 10
var currentLoginAttempt = 0
```
#### Declare multiple constants or multiple variables
```
var x = 0.0, y=0.0, z=0.0
```
#### Type Annotation
```
var welcomeMessage: String
welcomeMessage = "Hello"
var red, green, blue: Double
```
### String interpolation
print("The current value of welcomeMessage is \(welcomeMessage)")
### Tuple Assignment
let (x, y) = (1, 2)
### Nil Coalescing Operator
```
a ?? b
```
Equivalent to 
```
a != nil ? a! : b
```
Usage example
```
  let defaultColorName = "red"
  var userDefinedColorName: String?
  var colorNameToUse = userDefinedColorName ?? defaultColorName
```
***
## Shell
### declare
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
## JavaScript
### Basic value type operators.
```
var yesorno = false;
var number = 1234567890;
var str = 'lalala';

//arithmatic on NaN still gets a NaN
var nan = NaN-1;
console.log(nan);
console.log();

//same thing with infinity
var ifi = Infinity-1;
console.log(ifi);
console.log();

//compare NaN to Nan, Infinity to Infinity
console.log('NaN==Nan? ' + (nan==nan).toString()); //false
console.log('Infinity==Infinity? ' + (ifi==ifi-1).toString()); //false
console.log();

//compare null==undefined, and 0/false/""
console.log('null==undefined? ' + (null==undefined).toString());//true
console.log('null==0? ' + (null==0).toString());//false
console.log('null==fale? ' + (null==false).toString());//false
console.log('but !null is ' + (!null).toString()); //true
console.log('and !undefined is also ' + (!undefined).toString()); //true
console.log();

//compare false, "", 0,  to each other, using  ==
console.log('false==0? ' + (false==0).toString()); //true
console.log('""==false? ' + (""==false).toString()); //true
console.log('0==""? ' + (0=="").toString()); //true
console.log();
//compare false, "", 0,  to each other, using  ===
console.log('false===0? ' + (false===0).toString()); //true
console.log('""===false? ' + (""===false).toString()); //true
console.log('0===""? ' + (0==="").toString()); //true
console.log();

//each object has unique identity
var obj1 = {}
var obj2 = {}
console.log('obj1===obj2? ' + (obj1===obj2).toString());//false
console.log('obj1===obj1? ' + (obj1===obj1).toString());//true

var prim1 = 123;
var prim2 = 123;

console.log('prim1===prim2? ' + (prim1===prim2).toString());//true
console.log('3 === 3? ' + (3===3).toString()); //true
console.log('abc===abc? ' + ('abc'==='abc').toString()); //true
```
***
## Ruby
### Scope
```
$global_name = "ruby" # global variable
$$class_var = "class" # class/module variable
var_name = "local" # local variable
```
### Optional Initialization
```
  something ||= initial_val;
```
***
## Go
### Scope
global variable is visible package-wise.
local variable is visible function-wise.
Capitalized name is regarded as exported name. ex: fmt.Println()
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
## Swift
### for-in loop
```
  for index in 1...5 {
    print("\(index) times 5 is \(index * 5)")
  }
```
If index or counter value is not required in the block
```
  var base = 3
  var power = 10
  var answer = 1
  for _ in 1...power {
    answer *= base
  }
  print("\(base) to the power of \(power) is \(answer)")
  //"3" to the power of 10 is 59409
```
Iterate over array
```
 var names = ["Alice", "Bob", "Charlie"]
 for name in names {
 }
```
Iterate over array with index
```
  for (index, name) in names.enumerate() {
  }
```
Iterate over dictionary
```
  let numberOfLegs = ["spider":8, "ant":6, "cat":4]
  for (name, legCount) in numberOfLegs {
  }
```
### While Loop
Basic while loop
```
  while v < limit {
    v += 1
  }
```
Repeat while (do-while in C/C++)
```
  repeat {
    v += 1
  } while v < limit
```
### If
```
  temperatureInFahrenheit = 90
  if temperatureInFahrenheit <= 32 {
  } else if temperatureInFahrenheit >= 86 {
  } else {
  }
```
### Switch
In contrast with "switch" statements in C and Objective-C, "switch" statements in Swift do not fall through the bottom of each case and into the next one by default.
Instead, the entire switch statement finishes its execution as soon as the first matching switch case is completed.
The body of each case must contain at least one executable statement.
```
  let someCharacter: Character = "e"
  switch someCharacter {
  case "a", "e", "i", "o", "u":
    print("\(someCharacter) is a vowel")
  case "b", "c", "d", "f", "g", "h", "j", "k", "l", "m",
       "n", "p", "q", "r", "s", "t", "v", "w", "x", "y", "z":
    print("\(someCharacter) is a consonant")
  default:
    print("\(someCharacter) is not a vowel or a consonant")
  }
```
#### Interval Matching
```
  switch approximateCount {
  case 0:
    
  case 1..<5:
  case 5..<12:
  case 12..<100:
  case 100..<1000:
  default:
  }
```
#### Tuple Matching
```
  switch somePoint {
  case (0, 0)://early match exits the switch statement
    print("origin")
  case (_, 0):
    print("x-axis")
  case (0, _):
    print("y-axis")
  case (-2...2, -2...2):
    print("inside the box")
  default:
    print("outside of the box")
  }
```
#### Tuple Matching and Value Bindings
```
  let anotherPoint = (2, 0)
  switch anotherPoint {
  case (let x, 0):
    print("on the x-axis with an x value of \(x)")
  case (0, let y):
    print("on the y-axis with a y value of \(y)")
  case let (x, y):
    print("somewhere else at (\(x), \(y))
  }
```
#### where
```
  let yetAnotherPoint = (1, -1)
  switch yetAnotherPoint {
  case let (x, y) where x==y:
    print("(\(x), \(y)) is on the line x==y")
  case let (x, y) where x==-y:
    print("(\(x), \(y)) is on the line x==-y")
  case let (x, y):
    print("arbitrary point")
  }
```
### Control Transfer Statements
1. continue
2. break
3. fallthrough
4. return
5. throw
#### Labeled Statements
```
  label_name: while condition {
    statements
  }
```
### guard and early exit
```
  guard let name = person["name"] else {
    return
  }
```
### Checking API availability
```
  if #available(iOS 9, OSX 10.10, *) {
  } else {
  }
```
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
## JavaScript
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
## Ruby
### Read File
```
#!ruby
ARGF.each { |line| print line if line =~ /Ruby|\d\d:\d\d:\d\d|Space\sSpace/ }
```
### Loop
```
x=10
while x>=0 do
  puts x
  x-=1
end

x = 0
until x>10 do
  puts x
  x+=1
end

puts x-=1 while x > 0   # loop condition is tested first
puts x+=1 until x >= 10 # loop condition is tested first

x = 10
begin           # the begin-end body is executed first
  puts x        # before the condition is tested.
  x -= 1
end until x==0

array = [1, 2, 3, 4, 5]
for element in array
  print element, " "
end
puts

hash = {:a=>1, :b=>2, :c=>3}
for k,v in hash
  puts "#{k} => #{v}"
end

0.step(Math::PI, 0.1) {|x| puts Math.sin(x) }
Status API Training Shop Blog About

```
###  Altering Control
```
#
# altering control flow
# return, break, next, redo, retry, throw, catch
#

# return (in a block)
# return always causes the *enclosing method* to return, regardless of how deeply nested within blocks it is.

def find(array, target)
  array.each_with_index do |element, index|
    return index if (element == target)
  end
  nil
end
puts find([1,2,3,4], 3)


# 
# break
# when used in a block, break transfers control out of the block, out of the iterator that invoked the block.
#
[1,2,3,4].each do |a|
  break if a==3
  print a, " "
end
puts "here"

#
# next
# using in block or loop,same meaning as continue in c/java
# special usage in block with return value
#

squareroots = [1, 2, -1, 3].collect do |x|
  next 0 if x<0
  Math.sqrt(x)
end
puts squareroots.to_s


#
# redo
# transfer control back to the top of the loop or block so that the iteration can start over.
# use case example: to recover from input errors when prompting a user for input.
puts "Please enter the first word you think of"
words = %w(apple banana cherry) # shorthand for ["apple", "banana", "cherry"]
response = words.collect do |word|
  # Control returns here when redo is executed
   print word + "> " # Prompt the user
   response = gets.chop # Get a response
   if response.size == 0 # If user entered nothing
    word.upcase! # Emphasize the prompt with uppercase
    redo # And skip to the top of the block
   end
   response # Return the response
end

#
# retry
# deprecated.
#
#
```
### Switch Case
#### Case as If-Else
```
name = case
        when x==1 then "one"
        when x==2 then "two"
        when x==3 then "three"
        else "many"
       end
puts name
```
Condition inside case expression
```
x, y = 2, 1
puts case
      when x==2 || y==1 then "x is two or y is one"
end
```
#### case for range
```
  tax = case income
        when 0..7550
            income * 0.1
        when 7550..30650
            755 + (income-7550) * 0.15
        end
  puts tax
```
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
## Swift
### Basic Type
Int, Int32, Int64, Int8, Int16
UInt, UInt32, UInt64
Double, Float //Double: 64bit, Float: 32bit
#### Default Values
Int8.max, Int8.min, UInt8.max, UInt8.min, ...
### Numeric Literals
```
let decimalInteger = 17
let binaryInteger = 0b10001
let octalInteger = 0o21
let hexadecimalInteger = 0x11
```
#### Floating point literals
Floating-point literals can be decimal or hexadecimal.
1.25e2 means 1.25 x 10^2 or 125.0
1.25e-1 means 1.25 x 10^(-2) or 0.0125
0xFp2 means 15 x 2^2, or 60.
0xFp-2 means 15 x 2^(-2) or 3.75
#### Extra formatting in literals
```
let paddedDouble = 000123.456
let oneMillion = 1_000_000
let justOverOneMillion = 1_000_000.000_000_1
```
### Type conversion
```
let twoThousand: UInt16 = 2_000
let one: UInt8 = 1
let twoThousandAndOne = twoThousand + UInt16(one)

### Type Aliases
```
typealias AudioSample = UInt16
var maxAmplitudeFound = AudioSample.min //0
```

### Boolean Literals
```
let orangeAreOrange = true
let turnipsAreDelicious = false
```
Note that swift's type safety prevents non-Boolean values from being substituted for Bool.
The following example reports a compile-time error:
```
let i = 1
if i {
  // this example will not compile, and will report an error
}
```
### Tuples
Tuples group multiple values into a single compound value. The values within a tuple can be of any type and do not have to be of the same type as each other.
```
let http404Error = (404, "Not Found")
let (statusCode, statusMessage) = http404Error // decompose a tuple's contents into separate constants or variables.

//or
let (justTheStatusCode, _) = http404Error

//or
print("The Status code is \(http404Error.0)")
print("The status message is \(http404Error.1)")
```
Given tuple elements names.
```
let http200Status = (statusCoe: 200, description: "OK")
print("The status code is \(http200Status.statusCode)")
print("The status messages is \(http200Status.description)")
```
### Optional
If the initializer fails, it returns an optional value, which might contain some real value or it might contain no value at all (nil).
```
  var serverResponseCode: Int? = 404
  serverResponseCode = nil
  var surveyAnswer: String?
  // surveyAnswer is automatically set to nil
```
If statements and Forced unwrapping
```
if convertedNumber != nil {
  print("Converted number has an integer value of \(convertedNumber!).")
}
```
Optional Binding
```
if let firstNumber = Int("4"), secondNumber = Int("42") where firstNumber < secondNumber {
  print("\(firstNumber) < \(secondNumber)")
}
```
#### Explicitly unwrapping optional
```
  let possibleString: String? = "An optional String"
  let forcedString: String = possibleString!
```
#### Implicitly unwrapping optional
```
  let assumedString: String! = "An implicitly unwrapped optional string"
  let implicitString: String = assumedString // no need for an exclamation mark
```
We can still treat an implicitly unwrapped optional like a normal optional, to check if it contains a value; or use optional binding (if let statement)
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
### Operators
Right shift with zero fill
```
0b11111>>>1
-3>>>0
```
New and delete
```
var objectName = new Date();
delete objectName;
```
typeof
```
var n = 1;
console.log(typeof n);
```
in
```
var trees = ["redwood", "bay", "cedar"];
console.log(0 in trees);
console.log(4 in trees);
```
instance of 
```
var theDay = new Date();
if (theDay instance of Date) {
}
```
Spread operator
```
var parts = ['shoulder', 'knees'];
var lyrics ['head', ...parts, 'and', 'toes'];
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
## Swift
### Functions without Parameters
```
  func sayHello() -> String {
    return "Hello!"
  }
```
### Functions with multiple Parameters
```
  func sayHello(personName: String, alreadyGreeted: Bool) -> String {
  }
```
### Function without Return Values
```
  func sayGoodBye(personName  : String) {
    print("Goodbye, \(personName)!")
  }
```
***
## Ruby
### Block
```
def two; yield 1, 2;end
two {|x| p x} # 1
two {|*x| p x} #[1, 2]
two {|x, | p x } # 1

def five; yield 1, 2, 3, 4, 5; end
five {|head, *body, tail| p head, body, tail}

def hashiter; yield :a=>1, :b=>2; end
hashiter {|hash| p hash[:a]}

printer = lambda {|&b| puts b.call}
printer.call {"hi"}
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
### Method
#### Passing method inside the same class
(&method(:the_target_method_name))
#### Passing some class's method or instance method
(&class_name.method(:the_target_method_name))
### Proc vs Block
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
## JavaScript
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
```
#
# 5. reverse variable-length, expanding arrays in method call
#
def five(a, b, c, d, e)
  puts "I was passed #{a} #{b} #{c} #{d} #{e}"
end

five(1, 2, 3, 4, 5)
five(1, 2, 3, *['a', 'b'])
five(*(10..14).to_a)

#
# 6. More Proc Object
#

print "(t)imes or (p)lus: "
times = gets
print "number :"
number = gets.to_i

if times =~ /^t/
  calc = proc { |n| n*number }
else
  calc = proc { |n| n+number }
end
puts ((1..10).collect(&calc).join(', '))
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
IIFE (immediately invoked function expression)
```
(function(param){
  var tmp = ...;//not a global variable, nor do param/args
}(args));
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
## Ruby
```
printf "Hello %s, Nice to meet you! A number: %d\n", "Jeremy", 100
```
***
# Composite Data Type
***
## Swift
### Closed Range
(a...b) defines a range that runs from a to b
```
  for index in 1...5 {
    print("\(index) times 5 is \(index * 5)")
  }
```
### Half-Open Range
(a..<b)
```
  let names = ["Anna", "Alex", "Brian", "Jack"]
  let count = names.count
  for i in 0..<count {
    print("Person \(i + 1) is called \(names[i])")
  }
```
```
  var welcom = "hello"
  let range = welcome.endIndex.advancedBy(-6)..<welcom.endIndex
  welcome.removeRange(range)
```
### String
Initialization
```
  var emptyString = ""
  var anotherEmptyString = String()
```
Is Empty
```
  if emptyString.{
    print("nothing here")
  }
```
Mutability
```
  var varStr = "Horse"
  varStr += " and carriage"
```

Swift's String is a value type.
### Character
Accessing individual character in a String
```
  for character in "dog!".characters {
    print(character)
  }
```
Creating an array of characters.
```
  let catCharacters: [Character] = ["C", "a", "t", "!"]
  let catString = String(catCharacters)
```
### Array
Creating an Empty Array
```
  var someInts = [Int]()
  print("someInts is of type [Int] with \(someInts.count) items.")
  //adding an element
  someInts.append(3)
  //if the context already provides type information, such as a function argument or an already typed variable or constan, you can create an emtpy array with an empty array literal.
  someInts = []
```
Creating an array with a default value
```
  var threeDoubles = [Double](count: 3, repeatedValue: 0.0)
```
Creating an array by adding two array together
```
  var sixDoubles = threeDoubles + anotherThreeDoubles
```
Array Literals [value1, value2, value3]
```
var shoppingList: [String] = ["Eggs", "Milk"]
//or, Thanks to type inference
var shopplingL``
  var letters = Set<Character>()
  print("letters is of type Set<Character> with \(letters.count) items.")
  var letters = Set<Character>()
  print("letters is of type Set<Character> with \(letters.count) items.")ists = ["Eggs", "Milk"]
```
#### Subscript syntax
Use subscript syntax to change a range of values at once.
```
  shoppingList[4...6] = ["Bananas", "Apples"]
```
Note, you can't use subscript syntax to append a new item to the end of an array.
#### Iterating over an Array
Interate over the entire set of values in an array
```
  for item in shoppingList {
    print(item)
  }
```
Use enumerate() method to iterate over the array with index.
```
  for (index, value) in shoppingList.enumerate() {
    print("Item \(index + 1): \(value)")
  }
```
### Set
```
  var letters = Set<Character>()
  print("letters is of type Set<Character> with \(letters.count) items.")
  letters.insert("a")
  letters = [] //still Set<Character> but empty
  if letters.contains("a") {
    print("contains 'a'")
  }
  for cha in letters {
    print("\(cha)")
  }
  for cha in letters.sort() {
    print("\(cha)")
  }
```
#### Creating a set with Array Literal
```
  var favoriteGenres: Set<String> = ["Rock", "Classical", "Hip Hop"]
  var favoriteGenres2: Set = ["Rock", "Classical", "Hip Hop"] //<String> could be omitted since the type could be inferred from the literals
```
#### Set operations
```
oddDigits.union(evenDigits).sort()
oddDigits.intersect(evenDigits).sort()
oddDigits.subtract(singleDigitPrimeNumbers).sort()
oddDigits.exclusiveOr(singleDigitPrimeNumbers).sort()
houseAnimals.isSubsetOf(farmAnimals)
farmAnimals.isSupersetOf(houseAnimals)
farmAnimals.isDisjointWith(cityAnimals)
```
### Dictionary
```
  var namesOfIntegers = [Int: String]()
  namesOfIntegers[16] = "sixteen"
  namesOfInteger = [:] //empty
```
#### Dictionary Literal
```
  var airports: [String: String] = ["YYZ": "Toranto Pearson", "DUB": "Dublin"]
  var airports_short = ["YYZ": "Toranto Pearson", "DUB": "Dublin"]
```
#### Update Value method
```
  if let oldValue = airports.updateValue("Dublin Airport", forKey: "DUB") {
      print("The old value for DUB is \(oldValue)")
  }
  airports["APL"] = nil //this will remove both key-value pair
  //or
  if let removedValue = airports.removeValueForKey("DUB") {
      print("DUB is updated from \(removedValue)")
  } else {
      print("DUB not found")
  }
```
#### Iterating over a Dictionary
```
  for (airportCode, airportName) in airports {
    print("\(airportCode): \(airportName)")
  }

  for airportCode in airports.keys {
    //
  }
  for airportName in airports.values {
    //
  }
```
#### Obtain hash keys/values
```
  let airportCodes = [String](airports.keys)
  let airportNames = [String](airports.values)
```
***
## Ruby
```
# 
# 1. Arrays
#
a = [3.14, "pie", 99] 
puts "array length: " + a.length.to_s
puts "index 0: " + a[0].to_s
puts "a[3].nil? : " + a[3].nil?.to_s

# 
# 1.1 Accessing array index
#
puts "index -1: " + a[-1].to_s
puts "index -99: " + a[-99].to_s
puts "a[0, 3]: " + a[0, 3].to_s
puts "a[2, 0]: " + a[2, 0].to_s
puts "a[0...2]: " + a[0...2].to_s
puts "a[0..2]: " + a[0..2].to_s

b = [1, 2, 3, 4, 5]
puts "b: " + b.to_s
b[2, 2] = 'cat'
puts "after b[2, 2] = 'cat' : " + b.to_s
b[2, 0] = 'dog'
puts "after b[2, 0] = 'dog' : " + b.to_s


#
# 1.2 array operator
#

a = [1,2,3] + [4, 5]
puts "[1,2,3] + [4,5]"
printf a.to_s + "\n"

b = [2,3,4]
c = a-b
puts "[1,2,3,4,5] - [2,3,4]"
printf c.to_s + "\n"

a=[]
a << 1 << 2 << 3 << [4,5,6]
printf a.to_s + "\n"

a=[0] * 8 
printf a.to_s + "\n"

a = [1,1,2,2,3,3,4]
b = [5,5,4,4,3,3,2]
puts (a | b).to_s + " duplicated removed \n"
puts (b | a).to_s + " duplicated removed \n"
puts (a & b).to_s + " duplicated removed \n"
puts (b & a).to_s + " duplicated removed \n"

#
# 2 Hashes
#

h = { 'dog'=> 'canine', 'cat' => 'feline', 'donkey' => 'asinine'}
puts "h.to_s " + h.to_s
puts "h.length " + h.length.to_s
puts h['dog']
puts h['dog'].kind_of?(Integer)

#
# 3. Range
#
printf (1..10).to_a.to_s # inclusive range
printf (1...10).to_a.to_s # excludes the specified high value.
```
### Regular Expression & String
```
#!/usr/bin/ruby
line = 'Python is awesome'
puts line

if line =~ /Python .*/
  puts 'match python'
end

line2 = line.sub(/Python/, "Ruby")
puts "----" + line + " " + line2 + "----"
line3 = line+" "+line2
line4 = line3.gsub(/Python|Ruby/, "C++")
puts "----" + line4 + "----"

a = Regexp.new('^\s*[a-z]') #/^\s*[a-z]/
b = /^\s*[a-z]/             #/^\s*[a-z]/
c = %r{^\s*[a-z]}           #/^\s*[a-z]/

def showRE(a,re)
  if a =~ re
    "#{$`}<<#{$&}>>#{$'}"
  else
    "no match"
  end
end
showRE('very interesting', /t/) # very in<<t>>eresting
showRE('Fats Waller', /ll/) # Fats Wa<<ll>>er

#
# Anchors: ^, $, \A, \Z, \b (boundary), \B (not boundary)
#

#
# Character Classes []
# []] # matching ] 
# [-] # matching -
# [^a-z] # negate a-z, matches any character that isn't a lowercase alphabtic.
#
# \d (digit), \D (non-digit), \s (white space), \S (nonwhitespace), \w (word character), \W (nonword character)
#

#
# Repetition
# *, +, ?, {m,n} {m,}

puts "12:50am" =~ /(\d\d):(\d\d)(..)/  # 0
puts "Hour is #$1, minute #$2" # "Hour is 12, minute 50"
puts "12:50am" =~ /((\d\d):(\d\d))(..)/  # 0
puts "Time is #$1" # "Time is 12:50"
puts "Hour is #$2, minute #$3" # "Hour is 12, minute 50"
puts "AM/PM is #$4"  # "AM/PM is am"
#The ability to use part of the current match later in that match allows you to look for various forms of repetition.
# match duplicated letter
showRE('He said "Hello"', /(\w)\1/) # He said "He<<ll>>o"
# match duplicated substrings
showRE('Mississippi', /(\w+)\1/)  # M<<ississ>>ippi
showRE('He said "Hello"', /(["']).*?\1/)  # He said <<"Hello">>
showRE("He said 'Hello'", /(["']).*?\1/)  # He said <<'Hello'>>

a = "the quick brown fox"
a.sub(/^./) { $&.upcase } # "The quick brown fox"
a.gsub(/[aeiou]/) { $&.upcase } # "thE qUIck brOwn fOx"

re = /(\d+):(\d+)/     # match a time hh:mm
md = re.match("Time: 12:34am")
md.type » MatchData
md[0]         # == $& » "12:34"
md[1]         # == $1 » "12"
md[2]         # == $2 » "34"
md.pre_match  # == $` » "Time: "
md.post_match # == $' » "am"
```
### String
```
#!/usr/bin/ruby
a1 = %w( last first second)
a1.each { |s| puts s }
a2 = %w| 1 2 3|
a2.each { |s| print s }
puts
puts "pi is about %.4f" % Math::PI
puts "%s: %f" % ["pi", Math::PI]

#
# %q begins a string literal that follows single-quoted string rules.
# %Q follows double-quoted string rules.
# The first character following q or Q is the delimiter character, and
# the string literal continues until a matching (unescaped) delimiter
# is found.
# If the opening delimiter is (, [, {, or <, then the matching
# delimiter is ), }, or >.
#
puts %q(Don't worry about escaping ' characters!)
puts %Q|"How are you?", he said|
puts %Q-This string literal ends with a newline \n-

#
# Here Document << <<-
# Omitted.


#
# Backtick command execution
# return the output of the command as a "string"
#
a = `ls`

#
# String.new 
#

b = String.new
puts b


#
# String operations
#  
#  +  creates a new string for the lefthand and righthand operands;
#  <<  alters the lefthand operand rather then creating and returning
#  a new object

planet = "Earth"
puts "Hello" + " " + planet
planet_number = 1005
puts "Hello planet #" + planet_number.to_s
puts "Hello planet ##{planet_number}"

greeting = "Hello"
greeting << " " << "World"
puts greeting

#
# indexing string with string 
#

s = "hello"
while(s["l"])
  s["l"] = "L"
end
puts s

#
# indexing a string using a regular expression
#
s = "google"
vowel = /[aeiou]/
while(s[vowel])
  s[vowel] = '*'
end

puts s
```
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
#### Regular Expression
str.replace and parenthesized substring matches
```
var re = /(\w+)\s)\w+)/;
var str = "John Smith";
var newstr = str.replace(re, "$2", "$1");
```
Advanced searching with flags: g, i, m, y
```
var re = new RegExp("\\w+\\s", "g");
var str = "fee fi fo fum";
var myArray = str.match(re);
console.log(myArray);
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
## JavaScript
### Object
Basic object declaration and property manipulation.
```
var jane = {
  name: 'Jane',
  describe: function() {
    'use strict';
    return 'Person named '+this.name;
  };
};
console.log(jane.name);
jane.newPropety = 'abc';
console.log(jane.newProperty);//'abc'
delete jane.newProperty;
```
#### Scope of 'this'
Nested function inside a method cannot access this. Workaround is required.
Workaround 1. Explicitly define a different var inside the function, then nested on can access it.
```
var jane = {
  name: 'Jane',
  friends: ['john', 'mark'],
  logHiToFriends: function() {
    'use strict';
    var that = this;
    this.friends.forEach(function (friend){
      //nested function here cannot see 'this'
      console.log(that.name + ' says hi to '+friend);
     });
  };
};
```
Workaround 2. Passing 'this' as parameter
```
var jonae = {
  name: 'Joane',
  friends: ['john', 'mark'],
  logHiToFriends: function() {
    'use strict';
    this.friends.forEach(function(friend){
        console.log(this.name + ' says hi to '+friend);
      }, this);
  }
};
```
#### Constructor
```
function Point(x, y) {
  this.x = x;
  this.y = y;
}
//create instance method
Point.prototype.dist = function () {
  return Math.sqrt(this.x*this.x + this.y*this.y);
}
//initialize an instance
var p = new Point(3, 5);
console.log(p.dist());
console.log(p instanceof Point);
```
#### Getter and setter
```
var o = {
  a: 7,
  get b() {return this.a+1;},
  set c(x) {this.a = x/2;}
};
o.c = 10;
console.log(o.b);//6

var O = {a: 0};
Object.defineProperties(O,
  {
      "b": { get: function() {return this.a+1;}},
      "c": { set: function(x) {this.a=x/2;}}
  }
);
O.c = 10;
console.log(O.b);//6
```
#### Inheritance
1. without parameter
```
function Employee() {
  this.name = "";
  this.dept = "general";
}
function Manater() {
  Employee.call(this);
  this.reports = [];
}
Manager.prototype = Object.create(Employee.prototype);
```
2. with parameters
```
function Emp_p(name, dept) {
  this.name = name || "";
  this.dept = dept || "general";
}
function WorkBee_p(name, depot, projs) {
  Emp_p.call(this, name, depot);
  this.projects = projs || []
}
WorkBee_p.prototype = new Employee;
var worker = new WorkBee_p("W", "Worker", [1, 2]);
```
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
## Ruby
### Class Basic
```
class Song
  @@plays=0
  # 
  # 1. Initialization
  # 1.1 Default Argument
  #
  attr_reader :duration, :name
  def initialize(name, artist, duration=60)
    @name       = name
    @artist     = artist
    @duration   = duration
    @plays=0
  end
  #
  # Override
  #
  def to_s
    @name + " " + @artist + " " + "#{@duration}"
  end
  #
  # Class Variables
  #
  def play
    @plays+=1
    @@plays+=1
    "This song: #@plays plays. Total #@@plays plays."
  end
end

#
# 2. Calling function with multiple arguments, use parenthese
#

hello = Song.new("Hello", "Adele", 4)
puts hello.to_s

#
# 3. Inheritance
#

class KaraokeSong < Song
  def initialize(name, artist, duration, lyrics)
    super(name, artist, duration)
    @lyrics = lyrics
  end 
  def to_s
    super + " #{@lyrics}"
  end
end

ks = KaraokeSong.new("Hello", "Adele", 4, "Hello, how are you?\n")
puts ks.to_s

#
# 4. Object and Attributes
#

class Single < Song
  # => reader attribute
  # attr_reader :name, :artist, :year
  # attr_writer :name, :artist, :year
  attr_accessor :name, :artist, :year, :duration
  def initialize(name, artist, year)
    super(name, artist)
    @year = year
  end
  #
  # Virtual Attributes
  #
  def durationInMinutes
    @duration/60.0
  end
  def durationInMinutes=(value)
    @duration = (value*60).to_i
  end
end

asingle = Single.new("Hello", "Adele", 2015)
asingle.durationInMinutes = 1
puts "Duration of " + asingle.to_s + " is #{asingle.duration} seconds = #{asingle.durationInMinutes} minutes"

puts hello.play
puts ks.play
puts asingle.play

#
# 5. Class Method
#
class SongList
  MaxTime = 5*60  # 5 minutes
  def SongList.isTooLong(aSong)
    return "Is song #{aSong.name} too long? " + (aSong.duration > MaxTime).to_s
  end
end

song1 = Song.new("Bycilops", "Fleck", 260)
puts SongList.isTooLong(song1)
song2 = Song.new("The Calling", "Santana", 468)
puts SongList.isTooLong(song2)

#
# 6. Object Methods
#

o = "some string"
puts o.class.to_s
puts o.instance_of? String
puts o.is_a? Object
puts Object === o

#
# 7. Equality
#     .equal?  is used to test whether two values refer to exactly the same object.

a = "Ruby"
b = c = "Ruby"
puts a.equal?(b)
puts b.equal?(c)

#
# 7.1 == operator
#
# Most classes redefine "==" operator for testing the value equality.

#
# 8. Object Order
#
# classes define an ordering by implementing the <=> operator.
# which returns -1, 0, 1
#
# Comparable mixin module defining: <, <=, ==, >=, >, and between?()

#
# 9. Conversion
#
# 9.1 String, Array, Hash, Regexp, and IO all defines a class method named try_convert
#
# ex: Array.try_convert(o) returns o.to_ary if o defines that method; otherwise it returns nil.
#

#
# 10. Copying object
# clone and dup return a shallow copy of the object on which they are invoked.
# unless the object being copied defines an initialize_copy() method.
# classes can redefine clone and dup to produce any kind of copy desired.
#
# 10.1 Marshal

def deepcopy(o)
  Marshal.load(Marshal.dump(o))
end

#
# 11. Frozen objects
#

s = "ice"
s.freeze
puts s.frozen?

#
# 12. Tainting Object
# Marking unsafe objects
#
s = "untrusted"
s.taint
puts s.tainted?
s.upcase.tainted?
s[3,4].tainted?

#
# Access Control
#

class MyClass
  def method1
  end
  def method2
  end
  def method3
  end
  def method4
  end

  def initialized
  end

  public :method1, :method4
  private :method2
  protected :method3
  private_class_method :new  #hide :new
end
```
### Type Switch
```
puts case x
  when String then "string"
  when Numeric then "number"
  when TruClass, FalseClass then "boolean"
  else "other"
end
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
## Ruby
### Concurrent Iterator
```
module Enumerable
  def conmap (&block)
    threads = []
    self.each do |item|
      threads << Thread.new {block.call(item)}
    end
    threads.map {|t| t.value}
  end
  # one liner
  def concurrently
    map {|item| Thread.new {yield item}}.each {|t| t.join}
  end
end
```
### Conject (Concurrent Inject)
```
module Enumerable
  def conject(initial, mapper, injector)
    q = Queue.new
    count = 0
    each do |ite|
      Thread.new do
        q.enq(mapper[item])
      end
      count += 1
    end
    t = Thread.new do
      x = initial
      while count > 0
        x = injector[x, q.deq]
        count -= 1
      end
    end
    t.value
  end

a = [-2, -1, 0, 1, 2]
mapper = lambda {|x| x*x}
reducer = lambda {|total, x| total+=x}
puts a.conject(0, mapper, reducer)
```

### Condition Variable
```
require 'monitor.rb'

buf = []
buf.extend(MonitorMixin)
empty_cond = buf.new_cond

# consumer
Thread.start do
  loop do
    buf.synchronize do
      empty_cond.wait_while { buf.empty? }
      print buf.shift
    end
  end
end

# producer
while line = ARGF.gets
  buf.synchronize do
    buf.push(line)
    empty_cond.signal
  end
end
```
### Lock
```
class BankAccount
  def init(name, checking, savings)
    @name, @checking, @savings = name, checking, savings
    @lock = Mutex.new
  end

  def transfer_from_savings(x)
    @lock.synchronize {
      @savings -= x
      @checking += x
    }
  end

  def report
    @lock.synchronize {
      "#@name\nChecking: #@checking\nSavings: #@savings"
    }
  end
end
```
### Multithread Server
```
#!/usr/bin/ruby
require 'socket'

def handle_client(c)
  while true
    input = c.gets.chop
    break if !input
    break if input=="quit"
    c.puts(input.reverse)
    c.flush
  end
  c.close
end

server = TCPServer.open(5000)

while true
  client = server.accept
  Thread.start(client) do |c|
    handle_client(c)
  end
end
Status API Training Shop Blog About

```
***
# Exception
***
## Swift
A function indicates that it can throw an error by including the 'throws' keyword
```
 func canThrowAnError() throws {
  // this function may or may not throw an error
 }
```
Swift automatically propagates errors out of their current scope until they are handled by a catch clause.
```
do {
  try canThrowAnError()
} catch {
}
```
### Assertion
```
  let age = -3
  assert(age >= 0, "A person's age cannot be less than zero")
```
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
## Ruby
### Catch
```
catch :missing_something do
  throw :missing_something
end
```
### Rescue
```
def method_name(x)
# The body of the method goes here.
# Usually, the method body runs to completion without exceptions # and returns to its caller normally.
rescue
# Exception-handling code goes here.
# If an exception is raised within the body of the method, or if # one of the methods it calls raises an exception, then control # jumps to this block.
puts $!, $@
# $! the last exception object raised. 
# $@ the stack trace of the last exception, equivalent to $!.backtrace
else
# If no exceptions occur in the body of the method # then the code in this clause is executed.
ensure
# The code in this clause is executed no matter what happens in the
# body of the method. It is run if the method runs to completion, if
# it throws an exception, or if it executes a return statement.
end
```

***
# HTML Parser
***
## Ruby
### NokoGiri 
```
require 'open-uri'
require 'nokogiri'
require 'iconv'

to, from = 'utf-8', 'big5'
ic = Iconv.new(to, from)
doc = Nokogiri::HTML(ic.iconv(open("some big5 encoging page")), nil, "Big5")
doc.search("td").map do |cell|
  puts cell.text
end
```
***
# File IO
***
## Ruby
Ruby way of reading standard input or files specified by the arguments
```
ARGF.each do |line|
  puts line
end
```
The above script works by cat something > ruby thescripts or ruby thescript file1 file2 file3
***

