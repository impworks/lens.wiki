### Function composition

Several functions can be piped together, so that the return of one function is the argument to the next one. The `:>` operator is used to compose functions.

Consider the following code sample:

```csharp
let inc = x:int -> x + 1
let mult = x:int -> x * 2
let c1 = inc :> mult
let c2 = mult :> inc

print (c1 2) // 6
print (c2 2) // 5
```

The first function in line may have as many arguments as it is desired:

```csharp
let sum = (a:int b:int c:int) -> a + b + c
let tostr = (x:int -> x.ToString())

let composed = sum :> tostr // (int, int, int -> string)
```

Static methods are also supported:

```csharp
let invConcat = (a:string b:string) -> b + a
let invParse = incConcat :> int::Parse

invParse "37" "13" // 1337
```

### Partial application

Function composition requires latter functions to receive only a single parameter. You may, however, use lambdas to closure values:

```csharp
fun add:int (x:int y:int) -> x + y
let addTwo = int::TryParse<string> :> (x:int -> add 2 x)
addTwo "40" // 42
```