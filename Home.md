GLISP is a dialect of LISP designed as an embedded extension language for Go. It is implemented in pure Go as a bytecode interpreter.

## The Language

### Reader Syntax

#### Atoms

GLISP has six types of Atoms: ints, floats, strings, chars, bools, and symbols. The following are different kinds of literal syntax for these atoms.

```clojure
    3 ; an int
    -21 ; a negative int
    0x41 ; int in hexadecimal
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

Note that semicolons are used for single-line comments. The syntax for symbols is quite flexible. Any non-whitespace character other than `'` or `#` can be used in a symbol.

#### Lists

Lists are just cons-cell lists like in other LISP dialects and are delimited by parentheses

```clojure
    (a-function arg1 arg2
        (another-function arg1 arg2))
```

#### Arrays

Arrays correspond to Go slices and are delimited by square braces.

```clojure
    [1 2 3 4]
```