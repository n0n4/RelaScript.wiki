# Expressions

The last expression of any block is returned:
```javascript
1
2
3
// returns 3
```

Anything after `//` on a line is ignored:
```javascript
15 // 20
// returns 15
```

Basic math operations work as expected:
```javascript
1 + 1 // 2
2 - 2 * 2 // -2
3 ^ 2 // 9
12 % 3 // 0
10 / 2 // 5
// returns 5
```

Numbers are treated as doubles by default:
```javascript
9/2
// returns 4.5
```

# Variables

Variables are prefixed with `v:`, defined with `:=`, and re-assigned with `=`:
```javascript
v:treats := 1
v:treats = 2
v:treats + 1
// returns 3
```

The `+=`, `-=`, `*=`, and `/=` operators are shorthand assignments:
```javascript
v:snacks := 10
v:snacks + 5 // doesn't change the variable!
v:snacks += 3 // does change the variable!
// returns 13
```

Variable assignment returns the result:
```javascript
v:apples := 10
// returns 10
```

Variable assignments can be made mid-expression:
```javascript
v:apples := 10
v:oranges := v:apples += 5
// returns 15 (note v:apples is 15 as well now!)
```

# Functions

Functions are prefixed with `f:`, defined with `:=`, and re-assigned with `=`.
Function arguments are prefixed with `a:`, and followed by a number which indicates their order.
```javascript
f:half := { a:0 / 2 }
f:half(10)
// returns 5
```

In the first line of a function, you may rename the args by listing new names for them. This is a special line which is optional. Even if you rename args, you may still refer to them as `a:0`, `a:1`, etc. If you rename args, you do not need to rename all of them.
```javascript
f:value := {
    a:quarters a:dimes
    a:quarters * 25 + a:dimes * 10
}
f:value(3, 4)
// returns 115
```

A block enclosed in `{}` is a separate scope-- variables or funcs defined within it don't exist outside of it:
```javascript
{ v:i := 100 }
{ v:i := 50 } // we can only redefine v:i because it does not exist outside of the first scope
// returns 50
```

A block enclosed in `()` is _not_ in a separate scope:
```javascript
( v:i := 100 )
( v:i += 10 )
// returns 110
```

Scopes and functions can affect variables in their parent scope:
```javascript
v:pies := 30
f:eat := { v:pies -= 1 }
f:eat()
v:pies
// returns 29 (note v:pies has changed!)
```

You can define functions inside functions:
```javascript
v:apples := 0
f:gatherapples := {
    f:pick := {
        v:apples += v:apples + 1
    }
    f:pick()
    f:pick()
    f:pick()
}
// note that f:pick() does not exist in this scope!
f:gatherapples()
// returns 7
```

You can redefine functions:
```javascript
f:three := { a:0 * 3 }
f:three(2) // 6
f:three = { a:0 + 3 }
f:three(2) // 5
// returns 5
```

# Conditionals, Ifs, and Whiles

Expressions with the `==`, `!=`, `>`, `>=`, `<`, `<=`, `&&, and `||` operators are conditional expressions. A conditional expression returns true or false:
```javascript
1 == 2
// returns false
```

An if statement performs a block only if it's condition is true: 
```javascript
v:cakes := 5
if (v:cakes > 10) { v:cakes -= 1 }
if (v:cakes < 10) { v:cakes += 1 }
v:cakes
// returns 6
```

An if statement returns the value of it's block if it is executed, and 0 if not:
```javascript
v:pears := 3
v:tarts := if (v:pears > 1) { 10 }
v:tarts += if (v:pears > 100) { 30 }
// returns 10
```

An else block is performed only if the if condition is false. An if else returns the result of whichever branch executes:
```javascript
if (1 == 2) { 10 } else { 300 }
// returns 300
```

An else can have its own condition:
```javascript
if (1 == 2) { 10 } else if (2 == 3) { 20 } else { 30 }
// returns 30
```

A while expression repeats its block until its condition is no longer true. It returns the last value of its block:
```javascript
v:plums := 5
v:guilt := 0
while (v:plums > 0) {
    v:plums -= 1
    v:guilt += 2
}
// returns 10
```

The conditions used in if and while expressions can be replaced with blocks:
```javascript
if { 
    v:apples := 5
    f:eat := {
        v:apples -= if (v:apples > 2) { 2 } else { 1 }
    }
    f:eat() > 2
} { 100 }
// returns 100
```

# Arrays

Any expression separated by commas becomes an array. [] can be used to access a value in an array:
```javascript
v:arr := (10, 20, 30)
v:arr[1]
// returns 20
```

Arrays can also be made by using f:array(count, default):
```javascript
v:arr := f:array(3, 9)
// returns (9, 9, 9)
```

Arrays may be changed by using [] in conjunction with an assignment operator:
```javascript
v:color := f:array(3, 0)
v:color[2] = 255
v:color
// returns (0, 0, 255)
```

A function may return an array:
```javascript
f:doubleandsquare := { a:0 * 2 , a:0 ^ 2 }
f:doubleandsquare(3)
// returns (6, 9)
```

Or:
```javascript
f:das := {
    v:result := f:array(2, 0)
    v:result[0] = a:0 * 2
    v:result[1] = a:0 ^ 2
    v:result
}
f:das(3)
// returns (6, 9)
```

If an array is passed into a function, and nothing else, each element of the array is treated as an argument:
```javascript
f:add := { a:0 + a:1 }
// all of these return 3:
f:add(1, 2) 
f:add((1, 2)) 
v:arr := (1, 2)
f:add(v:arr) 
```

If an array is passed into a function with other arguments, it is treated as an array:
```javascript
f:addandmult := { (a:0[0] + a:0[1]) * a:1 }
// all of these return 30:
f:addandmult((1,2), 10)
v:arr := (1,2)
f:addandmult(v:arr, 10)
```

To treat all of the arguments in a function as an array, use `a:all` (see Libraries section below for info on `import`):
```javascript
import basic:array l:array
f:addarray := {
    v:len := l:array.f:length(a:all)
    v:sum := 0
    v:i := 0
    while (v:i < v:len) {
        v:sum += a:all[v:i]
        v:i += 1
    }
    v:sum
}

f:addarray(1, 2, 3, 4)
// returns 10
```

Arrays can contain other arrays:
```javascript
v:grid := ((0, 0, 1), (0, 0, 0), (0, 0, 0))
v:grid[0][2] 
// returns 1
```

Define a multidimensional array with f:array((x,y,z,...)) or f:array((x,y,z,...), default):
```javascript
v:grid := f:array((3,3), 0)
v:grid[2][1] = 1
v:grid
// returns ((0,0,0), (0,0,0), (0,1,0))
```

# Strings

Strings may be written with single or double quotes:
```javascript
v:special := "lobster ravioli"
v:dessert := 'burnt sage ice cream'
// returns burnt sage ice cream
```

Strings may be combined with the + operator:
```javascript
v:groceries := 'cherries' + ' nectarines'
v:groceries += ' grapes'
v:errand := 'go get ' + v:groceries
// returns go get cherries nectarines grapes
```

You can combine non-strings with strings:
```javascript
v:pies := "we have " + 3
// returns we have 3
```

Strings can be cast to numerical values with `c:d` and `c:i`:
```javascript
c:d("13.5") + 5
// returns 18.5
```

# Libraries

Libraries provide additional functions. The string library, basic:string, provides many methods for manipulating strings. Import a library with `import [libname] [local name]`:
```javascript
import basic:string l:str
l:str.f:length("boathouse")
// returns 9
```

Arrays may also contain strings:
```javascript
import basic:string l:str
v:groceries := ('cherries', 'nectarines', 'grapes')
l:str.f:commaand(v:groceries)
// returns cherries, nectarines, and grapes
```

The `basic:math` library provides many useful numerical methods:
```javascript
import basic:math l:math
l:math.f:max(100,30,0)
// returns 100
```

Importing a library as `anon` makes all of its methods available locally:
```javascript
import basic:math anon
f:sqrt(9)
// returns 3
```

Library documentation ([link](https://github.com/n0n4/RelaScript/wiki/Libraries/)) provides a full list of basic libraries and their methods. You can define new libraries in c# or in relascript itself ([link](https://github.com/n0n4/RelaScript/wiki/CustomLibraries/)).

# Defns and Objects

An object is a scope that can be stored in a variable. A defn is a blueprint for an object: each object created from the same defn has the same functions and variables. When an object is created, it's `f:init` function is called automatically:
```javascript
defn d:point {
    v:x := 0
    v:y := 0
    f:init := {
        a:x a:y
        v:x = a:x
        v:y = a:y
    }
    f:array := { v:x, v:y }
}

v:point1 := object anon d:point (5, 10)
v:point1.f:array()
// returns (5, 10)
```

If an object is anon, it has no object name. An object with a name has a special variable reserved for it:
```javascript
object o:point1 d:point (7, 12)
o:point1.v:y
// returns 12
```

Objects can use functions and variables from higher scopes:
```javascript
v:energy := 0
f:waste := { v:energy -= 2 }
defn d:turbine {
    f:spin := { 
        v:energy += 5 
        f:waste()
    }
}
v:t1 := object anon d:turbine ()
v:t1.f:spin()
v:t1.f:spin()
// returns 6
```