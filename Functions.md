A LENS script can define custom functions using the `fun` keyword. Here are a few examples:

    fun report ->
        println "{0}: everything is fine!" DateTime.Now

    fun reportError (msg:string) ->
        println "an error has been reported: {0}" msg

    fun add:int (x:int y:int) -> x + y

    fun distance:double (p1:Point p2:Point) ->
        let x = p1.X - p2.X
        let y = p1.Y - p2.Y
        Math::Sqrt (x ** 2 + y ** 2)

A function must have a name and a body. If the whole body is a single expression, it can be written in a line. Function overloading is supported: several functions can have one and the same name as long as they have a different set of arguments.

Each function has its own namespace:

    fun fx1 ->
        var a = 1
        print "fx1: a = {0}" a

    fun fx2 ->
        var a = "test"
        print "fx2: a = {0}" a

    var a = true
    fx1 ()                             // a = 1
    fx2 ()                             // a = test
    print "script body: a = {0}" a     // a = true

### Return value

The return value of a function is its last expression. Control statements like `if`, `while` and `for` also return a value when they are the last expression in the function body.

The type of the last expression must be compatible to the return type specified in the function declaration. If no return value is desired, a `unit` literal can be used:

    fun check (x:int y:int) ->
        if x < y then print "less!"
        () // unit literal means "no return"

### Ref arguments

If a function should modify several values from the calling site, they can be passed by reference using the `ref` keyword:

    fun replace (x:ref int y:ref int) ->
        let tmp = x
        x = y
        y = tmp

    var x = 1
    var y = 2
    replace (ref x) (ref y)
    print "x = {0}, y = {1}" x y  // x = 2, y = 1

Since there are no un-initialized variables in LENS, there is no `out` modifier. If you need to call a method that has an `out` argument, use the `ref`:

    var oneStr = "1"
    var oneNum : int
    int::TryParse oneStr (ref oneNum)
    print oneNum                       // 1

Please note that ref arguments cannot be closured.