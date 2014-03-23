GLISP is a dialect of LISP designed as an embedded extension language for Go.
It is implemented in pure Go as a bytecode interpreter. As a result, the
interpreter can be compiled or cross-compiled for any platform Go runs on.

# The Language

## Reader Syntax

### Atoms

GLISP has six types of Atoms: ints, floats, strings, chars, bools, and symbols.
The following are different kinds of literal syntax for these atoms.

```clojure
3 ; an int
-21 ; a negative int
0x41 ; int in hexadecimal
0o755 ; int in octal
0b1110 ; int in binary
4.1 ; a float
-2.3 ; a negative float
1.3e20 ; a float in scientific notation
#c ; the character 'c'
#\n ; the newline character
"asdfsd" ; a string
asdfsd ; a symbol
true ; the "true" boolean
false ; the "false" boolean
```

Note that semicolons are used for single-line comments. The syntax for symbols
is quite flexible. Any non-whitespace character other than `'` or `#` can be
used in a symbol.

### Lists

Lists are just cons-cell lists like in other LISP dialects and are delimited
by parentheses

```clojure
(a-function arg1 arg2
    (another-function arg1 arg2))
```

You can also just describe plain pairs (cons-cells in which the tail is not
necessarily a list) using the dotted syntax.

```clojure
(a . b)
```

### Arrays

Arrays correspond to Go slices and are delimited by square braces.

```clojure
[1 2 3 4]
```

### Quoting

The quote symbol `'` indicates that the following expression should be
interpreted literally. This is useful for declaring symbols and lists.

```clojure
'(1 2 3 4)
'a-symbol
```

## Functions

An anonymous function can be declared in GLISP like so

```clojure
(fn [a b] (+ a b))
```

A function can be declared with a name using `defn`.

```clojure
(defn add3 [a] (+ a 3))
```

Note that like in Clojure, the argument list is given in an array instead of
a list.

## Bindings

A binding can be added in the current scope using `def`. You can also create
a new scope and declare bindings in it using `let` or `let*`.

```clojure
(def a 3)

(let [a 3
      b 4]
    (* a b))
; returns 12

(let* [a 2
       b (+ a 1)]
    (+ a b))
; returns 5
```

The difference between `let` and `let*` is that `let` creates bindings all at
once, so you will not be able to access earlier bindings in later bindings.
The `let*` form creates bindings one by one, so each binding can access
bindings declared before it.

## Calling functions

Functions can be called in the regular way.

```clojure
(defn add3 [a] (+ a 3))
(add3 2) ; returns 5
```

They can also be called indirectly using apply.

```clojure
(apply + [1 2 3]) ; returns 6
(apply + '(1 2 3)) ; same as above
```

This works exactly the same with anonymous functions

```clojure
((fn [a b] a) 2 3) ; returns 2
(apply (fn [a b] a) [2 3]) ; same as above
```

## Conditionals

GLISP has only a single conditional statement, `cond`.
The syntax is as follows.

```clojure
(cond
    first-condition first-expression
    second-condition second-expression
    ...
    default-expression)
```

The `cond` statement will check the conditions in order. If the condition is
true, it will return the result of the corresponding expression. If not, it
will move on the next condition. If none of the conditions are true, it will
return the result of the default expression. The default expression is the
only required portion of this statement. The way to think of this is that the
first condition/expression pair is an `if` statement, the second is an
`else if` statement, and the default is the `else` statement.

GLISP also provides the short-circuit boolean operators `and` and `or`.
The `and` expression will return the first "falsy" sub-expression or, if all
sub-expressions are "truthy", the last sub-expression is returned. The `or`
expression is the opposite, returning the first "truthy" expression or the
last expression.

The boolean `false`, the null value (empty list), the integer 0, and the null
character are considered "falsy". All other values are considered "truthy".

## Sequencing

The `begin` statement is used to sequence expressions. It will run all
sub-expressions and return the result of the final expression. The top-level,
function bodies, and let-statement bodies have implicit `begin` statements.

## Builtin Functions

The following builtin functions are provided by the language runtime.

### Integer shift operations

 * `sll` (shift-left logical)
 * `sra` (shift-right arithmetic)
 * `srl` (shift-right logical)

### Bitwise operations

 * `bit-and`
 * `bit-or`
 * `bit-xor`
 * `bit-not` (one's complement)

### Boolean operations

 * `not`

### Arithmetic

 * `+`
 * `-`
 * `*`
 * `/`
 * `mod` (modulo)

### Comparisons

 * `<`
 * `>`
 * `<=`
 * `>=`
 * `=`
 * `not=`

### Type Introspection

 * `zero?`
 * `null?`
 * `list?`
 * `array?`
 * `number?` (int, char, or float)
 * `int?`
 * `float?`
 * `char?`
 * `symbol?`

### Printing

 * `println`
 * `print`

### Array Functions

The `array` function can be used to construct an array. It is identical to
the square brace literal syntax.

The `make-array` function creates an array of a given length. By default, the
items in the array are intialized to null.

```clojure
(make-array 3) ; => [() () ()]
(make-array 3 0) ; => [0 0 0]
```

The `aget` function indexes into an array.

```clojure
(aget [0 1 2] 1) ; returns 1
```

The `aset!` function modifies the value in the array at the given index

```clojure
(def arr [0 1 2])
(aset! arr 1 3)
; arr should now be [0 3 2]
```

So yes, arrays are mutable in GLISP.

### List Functions

The `list`, `cons`, `first`, and `rest` functions operate the same as in
other LISP dialects. Note, however, that `first` and `rest` can also work on
arrays.

### String Functions

The `sget` function is similar to the `aget` function, except it operates on
characters of a string instead of elements of a list.

### Generic Container Operations

The `append` function can append an expression to the end of an array or
a character onto the end of a list.

```clojure
(append [0 1] 2) ; => [0 1 2]
(append "ab" #c) ; => "abc"
```

The `concat` function can concatenate two arrays, two strings, or two lists

```clojure
(concat [0 1] [2 3]) ; => [0 1 2 3]
(concat "ab" "cd") ; => "abcd"
(concat '(1 2) '(3 4)) ; => (1 2 3 4)
```

The `len` function returns the number of elements in an array or number of
characters in a string.

# The Go API

## Running GLISP in Go

An instance of the GLISP interpreter is represented by a `Glisp` struct.
You can create one using the `NewGlisp` function.

```go
env := glisp.NewGlisp()
```

To add code to the environment, you will need to call any of the three
load methods on the environment, which will compile GLISP code into VM
instructions and add the instructions to the environment. The methods are
named LoadString, LoadFile, and LoadStream. They will take as arguments a Go
string, a file pointer, or an `io.RuneReader`, respectively.
If there is a syntax error, an error will be returned by the load function.
You will probably want to print or otherwise display this error message, since
it will tell you which line the error occurred.

```go
err := env.LoadString("(+ 3 2)")
```

Once you have loaded in the code you want, you can run the code by calling
the `Run` method on the environment. This will run the code and return the
top of the stack at the end or an error.

```go
expr, err := env.Run()
```

## Recovering from Errors

If an error occurs, you must do some cleanup before more code can be loaded
and run. If you want to get a stack trace of what went wrong, call the
`GetStackTrace` method, and you will receive the stack trace as a string.

Unfortunately, line-level runtime error information is not available.
However, since most of the language uses functions, it should not be difficult
to trace down your bug by inspecting the functions in the stack trace.

To reset the environment to a sane state, just call the `Clear` method.
Once you have called `Clear`, you can proceed to load and run more code.

## GLISP Types

The different types of LISP values are represented by the `Sexp` interface.
Most of the subtypes correspond to regular Go values.

 * SexpInt - int
 * SexpFloat - float
 * SexpChar - rune
 * SexpBool - bool
 * SexpStr - string
 * SexpArray - slice

The three which are special are `SexpSymbol`, `SexpPair`, and `SexpFunction`.

A GLISP symbol contains a name and a number. Two symbols created with the same
name in the same environment are guaranteed to have the same number.
In Go, symbols must be created using the `MakeSymbol` method of the `Glisp` struct.

```go
sym1 := env.MakeSymbol("foo")
sym2 := env.MakeSymbol("foo")
sym1.Name() == sym2.Name() // should be true
sym1.Number() == sym2.Number() // should be true
```

Pairs are represented in Go by a struct containing a head and tail expression.
You can create a pair using the `Cons` function and access their head and tail
using the `Head` and `Tail` methods.

```go
pair := glisp.Cons(SexpInt(1), SexpInt(2))
pair.Head() == SexpInt(1)
pair.Tail() == SexpInt(2)
```

If you want a list, you can create one from a slice using the `MakeList`
function.

```go
list := glisp.MakeList([]Sexp{SexpInt(1), SexpInt(2), SexpInt(3)})
list.Head() // should be 1
list.Tail() // should be (2 3)
```

You can convert a list back into a slice using the ListToArray function.
This will return an error if the expression passed in is not really a list.

```go
arr, err := glisp.ListToArray(list)
```

The `SexpFunction` type is an opaque struct. The one thing you can do with
it in Go is apply it to some other expressions.

```go
expr, err := glisp.Apply(fun, []Sexp{SexpInt(1)})
// equivalent to (apply fun [1]) in lisp
```

The Apply function returns the result of the function or an error if something
went wrong.

One last type is the `SexpSentinel` type. You should only ever use the
`SexpNull` constant for this type. It represents the null value.

## Adding Go Functions

You can write functions in Go to be called by LISP code. Your function must
have a signature like the following.

```go
func Function(env *glisp.Glisp, name string, args []glisp.Sexp) (glisp.Sexp, error) {
    // ...
}
```

The first argument is the interpreter environment, the second argument is the
name by which the function was called, and the third argument is the arguments
passed into the function by the LISP code.

The function should return the result LISP expression and nil if everything
went alright. If something goes wrong, the function should return `SexpNull`
and an error object.

Once you've defined your function, you can add it into an environment using
the `AddFunction` method.

```go
env.AddFunction(Function)
```
