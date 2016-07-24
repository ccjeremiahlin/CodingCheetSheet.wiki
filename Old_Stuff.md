Table of Content
1. [Function] (#function)
2. [Composite Data Type] (#composite-data-type)
3. [Class and Object] (#class-and-object)
4. [Exception] (#exception)
5. [Enumeration] (#enumeration)
6. [Preprocessing Directives] (#preprocessing-directives)

Reference: tutorialspoint

Only special bits are listed.

***
# Function
***
## Objective-C
In Objective-C, function is called as method.
### Defining a Method
- (return_type) method_name: (argumentType1)argumentName1
joiningArgument2: (argumentType2) argumentName2 ...
joiningArgumentN: (argumentTypeN) argumentNameN;

Example:
```Objective-C
/* Definition */
@interface SampleClass:NSObject
- (int) max:(int)num1 andNum2:(int)num2;
@end

@implementation SampleClass
- (int) max:(int) num1 andNum2:(int) num2
{
  int result;
  if (num1 > num2)
  {
    result = num1;
  }
  else
  {
    result = num2;
  }
  return result;
}
@end

int main()
{
    int a = 100;
    int b = 200;
    int ret;

    SampleClass *sampleClass = [[SampleClass alloc]init];

    ret = [sampleClass max:a andNum2:b];
    NSLog(@"Max value is :%d\n", ret)
    return 0;
}
```
### Block
Similar to closures or lambdas in other programming languages.

```Objective-C
/*Syntax*/
return type (^blockName)(argumentType); /*Declaration*/
return type (^blockName)(argumentType)=^{ /*Simple Implementation*/
};
blockName(); /*Invokation*/
```
Blocks take argument and return values.
```
double (^multiplyTwoValues)(double, double) = ^(double firstvalue, double secondValue) {
  return firstValue * secondValue;
};

double result = multiplyTwoValues(2, 4);
```

Blocks using type definitions.

```
#import <Foundation/Foundation.h>
typedef void (^CompletionBlock)();
@interface SampleClass:NSObject
- (void) performActionWithCompletion:(CompletionBlock)completionBlock;
@end

@implementation SampleClass
- (void) performActionWithCompletion:(CompletionBlock)completionBlock
{
  NSLog(@"Action Performed");
  completionBlock();
}
@end

int main()
{
  SampleClass *sampleClass = [[SampleClass alloc]init];
  [sampleClass performActionWithCompletion:^{
      NSLog(@"Completion is called to intimate action is performed.");
    }];
}
```
Outout of the above example
```
Action Performed
Completion is called to intimate action is performed.
```
***
# Composite Data Type
***
## Objective-C
### Array
The same as it is in C. Several ways of passing array.
1. Pointer
```
- (void) myFunction(int *) param
{
}
```
2. Formal parameters as a sized array.
```
- (void) myFunction(int [10]) param
{
}
```
3. Formal parameters as an unsized array as follows:
```
- (void) myFunction: (int []) param
{
}
```
The only way to return an array is by returning a pointer.
### String
NSString
Example:
```
#import <Foundation/Foundation.h>
int main()
{
  NSString *str1 = @"Hello";
  NSString *str2 = @"World";
  NSString *str3;
  int len;

  NSAutoreleasePool *pool = [NSAutoreleasePoll alloc] int];
  /* uppercase string */
  str3 = [str2 uppercaseString];
  NSLog(@"Uppercase String: %@\n", str3);

  /*concatenates str1 and str2
  str3 = [str1 stringByAppendingFormat:@"World"];

  len = [str3 length];
  NSLog("Length of str3: %d\n", len);

  /*Init with Format*/
  str3 = [[NSString alloc] initWithFormat:@"%@ %@", str1, str2];
  NSLog(@"Using initWithFormats: %@\n", str3);
  [pool drain];
  return 0;
}
```
***
#Class and Objects
***
# Objective-C
A class definition starts with the keyword @interface followed by the interface(class) name; and the class body, enclosed by a pair of curly braces.
Property provides an interface to access the instance variable of the class.
Example
```
#import <Foundation/Foundation.h>
@interface Box:NSObject
{
  double length; // Length of a box
  double breadth; // Breadth of a box
  double height; // Height of a box
}
@property(nonatomic, readwrite) double height; //Property
- (double) volume;
@end

@implementation Box
@synthesize height; //No need in new version
-(id) init
{
  self = [super init];
  length = 1.0;
  breadth = 1.0;
  return self;
}

-(double) volume
{
  return length*breadth*height;
}
@end

int main()
{
  NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
  Box *box1 = [[Box alloc]init]; //Create box1 object of type Box
  Box *box2 = [[Box alloc]init];

  double volume = 0.0;
  bx1.height = 5.0;
  box2.height = 10.0;

  volume = [box1 volume];
  NSLog(@"Volume of Box1: %f", volume);
  volume = [box2 volume];
  NSLog(@"VOlume of box2: %f", volume);
  [rool drain];
  return 0;
}
```
## Inheritance
Syntax
```
@interface derived-class: base-class
```
A derived class can access all the private members of its base class if it's defined in the interface class, but it cannot access private members that are defined in the implementation file.
In case the inherited class implements the method in base class, then the method in derived class is executed.

## Polymorphism.
Pointer of base class can refer to derived class, switching of methods of the same name between the base class and derived class is handled based on the method implementation of the two classes.
```
/* implementation and inherited interfaces declaration are omitted */
int main(int argc, const char * argv[])
{
  NSAutoreleasePoll * pool = [[NSAutoreleasePool alloc] init];
  Shape *square = [[Square alloc]initWithSide:10.0];
  [square calculateArea];
  [square printArea];
  Shape *rect = [[Rectangle alloc]initWithLength:10.0 and Breadth:5.0];
  [rect calculateArea];
  [rect printArea];
  [pool drain];
  return 0;
}
```

## Categories
Categories provide a way to add functionality to or extend an existing class.
Example: Adding copyright string method to NSString
```
#import <Foundataion/Foundataion.h>
@interface NSString(Myaddition)
+ (NSString *) getCopyRightString; //note the '+' sign
@end

@implementation NSString(Myaddtions)
+ (NSString *)getCopyRightString {
  return @"Copyright lalala";
}
@end

int main(int argc, const char * argv[])
{
  NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
  NSString *copyrightString = [NSString getCopyRightString];
  NSLog(@"Accessing Category: %@", copyrightString);
  [pool drain];
  return 0;
}
```

## Protocol & Delegate
Protocols define the methods expected to be used. Protocols are implemented in the classes conforming to the protocol.
We can specify them as a commna-separated list if the class need to adopt multiple protocols.
Example:
```
#import <Foundation/Foundation.h>

@protocol PrintProtocolDelegate

- (void)processCompleted;

@end

@interface PrintClass :NSObject
{
    id delegate;
}

- (void) printDetails;
- (void) setDelegate:(id)newDelegate;
@end

@implementation PrintClass

- (void)printDetails{
    NSLog(@"Printing Details");
    [delegate processCompleted];
}

- (void) setDelegate:(id)newDelegate{
    delegate = newDelegate;
}

@end


@interface SampleClass:NSObject<PrintProtocolDelegate>

- (void)startAction;

@end

@implementation SampleClass

- (void)startAction{
    PrintClass *printClass = [[PrintClass alloc]init];
    [printClass setDelegate:self];
    [printClass printDetails];
}

-(void)processCompleted{
    NSLog(@"Printing Process Completed");
}

@end


int main(int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    SampleClass *sampleClass = [[SampleClass alloc]init];
    [sampleClass startAction];
    [pool drain];
    return 0;
}
```
In the above example we have seen how the delgate methods are called and executed. Its starts with startAction, once the process is completed, the delegate method processCompleted is called to intimate the operation is completed.

In any iOS or Mac app, we will never have a program implemented without a delegate. So its important we understand the usage of delegates. Delegates objects should use unsafe_unretained property type to avoid memory leaks.
***
# Exception
***
## Objective-C
```
int main(){
  NSAutoreleasePool *pool = [[NSAutoreleasePool alloc]init];
  NSMutableArray *array = [[NSMutableArray alloc]init];
  @try
  {
    NSString *string = [array ojectAtIndex:10];
  }
  @catch(NSException *exception)
  {
    NSLog(@"%@ ", exception.name);
    NSLog(@"Reason: %@", exception.reason);
  }
  @finally
  {
    NSLog(@"@@finaly always executes");
  }
  [pool drain];
  return 0;
}
```

***
# Enumeration
***
## Objective-C
```
#import <Foundation/Foundation.h>

int main()
{
   NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
   NSArray *array = [[NSArray alloc]
   initWithObjects:@"string1", @"string2",@"string3",nil];
   for(NSString *aString in array)
   {
      NSLog(@"Value: %@",aString);
   }
   [pool drain];
   return 0;
}
```

***
# Preprocessing Directives
***
## Stringify
```
#define printDBL ( exp ) printf( #exp " = %f ", exp)
printDBL ( 4 * atan(1.0));
```
the above macro call will expand to 
```
printf( "4 * atan(1.0)" "= %f", 4 * atan(1.0));
```
## Token-pasting operator
```
#define TEXT_A "hello, world!"
#define msg(x) puts( TEXT_ ## X )
msg(A);
```
the above macro call will expand to 
```
puts(TEXT_A);
```
Note that token-pasting only works when the pasted tokens form a defined MACRO.
ex: The TEXT_A must exists.
