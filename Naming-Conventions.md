## Naming convention (in my mind)
 
### Constants & Variables

* Dynamic variables must start and end with "*"
* Constants must start and end with "+"
  * This is widely accepted in libraries, but Common Lisp doesn't follow it. (ex. pi)

### Functions

* Functions which returns T or NIL and has no side effects should end with "p" or "-p"
  * (How about `null` and `atom`?)
* Destructive functions should start with "n" (ex. `nappend`, `nreverse`)
  * (How about `sort`, `delete`, `mapcan`, `push` and `pop`?)
* Higher order functions which takes a predicate function must end with "-if"
* If the function creates something and returns it, its name must start with "make-"
  * (How about `vector` and `list`?)
* If the function copies the argument and returns it, its name must start with "copy-"
* Type specific functions may start with the type name
* Functions which take a place as an argument may end with "f" (ex. getf, setf)

### Control Structures

* `case`, `ccase` and `ecase`
  * How can I describe ... it's obvious.
* How to differentiate `do*` and `map*`?
* "defsomething" vs "define-something"
