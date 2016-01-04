GLISP is a dialect of LISP designed as an embedded extension language for Go.
It is implemented in pure Go as a bytecode interpreter. As a result, the
interpreter can be compiled or cross-compiled for any platform Go runs on.

 * [The Language](Language)
 * [The Go API](Go-API)

The glisp library REPL can easily be embedded as a library in your Go
application, creating an interactive command-line for your application.

### Differences from traditional LISP syntax

1. ^ replaces `

In macros, templates (syntax-quotes) are introduced by the
caret ^ instead of the backtick `. This allows
the use of the backtick ` to delimit verbatim, newline and
double quote containing strings, just as in Go.

So instead of this:
```clojure
(defmac require [sympath]
    `(source (sym2str (quote ~sympath))))
```

Write this instead:
```clojure
(defmac require [sympath]
    ^(source (sym2str (quote ~sympath))))
```

2. Raw string literals using a pair of `backticks`

Just as in Go, you may submit strings like this:

~~~
> (def a `hello
 readable
 "quotes"`)
> a
"hello\n readable\n\ "quotes\""
>
~~~
