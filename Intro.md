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

Functions are prefixed with `f:`, defined with `:=`, and re-assigned with `=`.
Function arguments are prefixed with `a:`, and followed by a number which indicates their order.
```
f:half := { a:0 / 2 }
f:half(10)
// returns 5
```

In the first line of a function, you may rename the args by listing new names for them:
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