Most rules are in consistency with current conventions

### Constants & Variables

* Dynamic variables must start and end with "*"
* Constants must start and end with "+"
  * This is widely accepted in libraries, but it's not followed by Common Lisp (ex. pi)

### Functions

* Functions which returns T or NIL and has no side effects should end with "p" or "-p".
  * basically if it is one word it should end with "*word*p"
  * if it is one word and has several accents, it should end with "*word*-p"
  * if it consists of multiple words it should end with "*words*-p"
  * (What about `null` and `atom`?)
* Destructive functions should start with "n" (ex. `nappend`, `nreverse`)
  * (What about `sort`, `delete`, `mapcan`, `push` and `pop`?)
    * `push` and `pop` is a macro, so it doesn't apply
    * `sort` and `delete` should be renamed?
* +Higher order functions which takes a predicate function must end with "-if"+
  * it's not possible due to `(intersection list1 list2 :test pred)`
* If the function creates something and returns it, its name must start with "make-"
  * (What about `vector` and `list`?)
  * --guicho-- I don't think it is necessary... Actually there are other conventions (just as vector,list) and they are convenient
* If the function copies the argument and returns it, its name must start with "copy-"
  * --guicho-- deep copy or shallow copy?
* Type specific functions may start with the type name
  * so it's gonna be `list-append` etc.
  * --guicho-- what if it takes multiple arguments?
    * e.g. list/list-append list/vector-append vector/list-append vector/vector-append
* Functions which takes a place as an argument may end with "f" (ex. getf, setf)

### Control Structures

* `case`, `ccase` and `ecase`
  * Switching constructs are expected to return `nil` if no default clause was supplied.
  * If its variants signal an error or a continuous error as a default behavior, then they are named with "e" or "c" in their head.
* How to differentiate `do*` and `map*`?
* `Xsomething` where X = `def` | `define-`
  * if there are multiple words coming after X then X = `define-`
    * `define-method-combination`
  * when there is one word after X and it has several accents, X = `define-`
    * `define-InterFace` `define-ReadTable` `define-ConDition`
  * otherwise just `def` is preferable.
    * `defstruct` `defpattern`
