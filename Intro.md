# Expressions

The last expression of any block is returned:
```
1
2
3
// returns 3
```

Anything after `//` on a line is ignored:
```
15 // 20
// returns 15
```

Basic math operations work as expected:
```
1 + 1 // 2
2 - 2 * 2 // -2
3 ^ 2 // 9
12 % 3 // 0
10 / 2 // 5
// returns 5
```

Numbers are treated as doubles by default:
```
9/2
// returns 4.5
```

# Variables

Variables are prefixed with `v:`, defined with `:=`, and re-assigned with `=`:
```
v:treats := 1
v:treats = 2
v:treats + 1
// returns 3
```

The `+=`, `-=`, `*=`, and `/=` operators are shorthand assignments:
```
v:snacks := 10
v:snacks + 5 // doesn't change the variable!
v:snacks += 3 // does change the variable!
// returns 13
```

Variable assignment returns the result:
```
v:apples := 10
// returns 10
```

Variable assignments can be made mid-expression:
```
v:apples := 10
v:oranges := v:apples += 5
// returns 15 (note v:apples is 15 as well now!)
```

# Functions

Functions are prefixed with `f:`, defined with `:=`, and re-assigned with `=`.
Function arguments are prefixed with `a:`, and followed by a number which indicates their order.
```
f:half := { a:0 / 2 }
f:half(10)
// returns 5
```

In the first line of a function, you may rename the args by listing new names for them. This is a special line which is optional. Even if you rename args, you may still refer to them as `a:0`, `a:1`, etc. If you rename args, you do not need to rename all of them.
```
f:value := {
    a:quarters a:dimes
    a:quarters * 25 + a:dimes * 10
}
f:value(3, 4)
// returns 115
```

A block enclosed in `{}` is a separate scope-- variables or funcs defined within it don't exist outside of it:
```
{ v:i := 100 }
{ v:i := 50 } // we can only redefine v:i because it does not exist outside of the first scope
// returns 50
```

A block enclosed in `()` is _not_ in a separate scope:
```
( v:i := 100 )
( v:i += 10 )
// returns 110
```

Scopes and functions can affect variables in their parent scope:
```
v:pies := 30
f:eat := { v:pies -= 1 }
f:eat()
v:pies
// returns 29 (note v:pies has changed!)
```

You can define functions inside functions:
```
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
```
f:three := { a:0 * 3 }
f:three(2) // 6
f:three = { a:0 + 3 }
f:three(2) // 5
// returns 5
```

# Conditionals, Ifs, and Whiles

Expressions with the `==`, `!=`, `>`, `>=`, `<`, `<=`, `&&, and `||` operators are conditional expressions. A conditional expression returns true or false:
```
1 == 2
// returns false
```

An if statement performs a block only if it's condition is true: 
```
v:cakes := 5
if (v:cakes > 10) { v:cakes -= 1 }
if (v:cakes < 10) { v:cakes += 1 }
v:cakes
// returns 6
```

An if statement returns the value of it's block if it is executed, and 0 if not:
```
v:pears := 3
v:tarts := if (v:pears > 1) { 10 }
v:tarts += if (v:pears > 100) { 30 }
// returns 10
```

An else block is performed only if the if condition is false. An if else returns the result of whichever branch executes:
```
if (1 == 2) { 10 } else { 300 }
// returns 300
```

An else can have its own condition:
```
if (1 == 2) { 10 } else if (2 == 3) { 20 } else { 30 }
// returns 30
```

A while expression repeats its block until its condition is no longer true. It returns the last value of its block:
```
v:plums := 5
v:guilt := 0
while (v:plums > 0) {
    v:plums -= 1
    v:guilt += 2
}
// returns 10
```

The conditions used in if and while expressions can be replaced with blocks:
```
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
```
v:arr := (10, 20, 30)
v:arr[1]
// returns 20
```

Arrays can also be made by using f:array(count, default):
```
v:arr := f:array(3, 9)
// returns (9, 9, 9)
```

Arrays may be changed by using [] in conjunction with an assignment operator:
```
v:color := f:array(3, 0)
v:color[2] = 255
v:color
// returns (0, 0, 255)
```

A function may return an array:
```
f:doubleandsquare := { a:0 * 2 , a:0 ^ 2 }
f:doubleandsquare(3)
// returns (6, 9)
```

Or:
```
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
```
f:add := { a:0 + a:1 }
// all of these return 3:
f:add(1, 2) 
f:add((1, 2)) 
v:arr := (1, 2)
f:add(v:arr) 
```

If an array is passed into a function with other arguments, it is treated as an array:
```
f:addandmult := { (a:0[0] + a:0[1]) * a:1 }
// all of these return 30:
f:addandmult((1,2), 10)
v:arr := (1,2)
f:addandmult(v:arr, 10)
```

To treat all of the arguments in a function as an array, use `a:all`:
```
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
```
v:grid := ((0, 0, 1), (0, 0, 0), (0, 0, 0))
v:grid[0][2] 
// returns 1
```

Define a multidimensional array with f:array((x,y,z,...)) or f:array((x,y,z,...), default):
```
v:grid := f:array((3,3), 0)
v:grid[2][1] = 1
v:grid
// returns ((0,0,0), (0,0,0), (0,1,0))
```