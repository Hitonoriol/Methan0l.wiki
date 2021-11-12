# Methan0l Documentation [v0.1 | Revision 9]
## Contents

### Basic Syntax

* [Grammar](#grammar)
* [Data Types](#data-types)
* [Syntax](#syntax)
  * [Comments](#comments)
  * [Scopes](#scopes)
  * [Basic Operators](#operators)
  * [Conditional expressions](#conditional-ternary-operator)
  * [Loops](#loops)
  * [Return operator](#return-operator)
* [Reserved Identifiers](#reserved-identifiers)
* [Units](#units)
* [Execution Syntax](#execution-syntax)
* [Functions](#functions)
* [Lists](#lists)
* [Maps](#maps)
* [Classes](#custom-types-classes)


### Inbuilt Library Functions

* [LibIO](#libio)
* [LibData](#libdata)
* [LibUnit](#libunit)
* [LibMath](#libmath)
* [LibString](#libstring)


### Inbuilt Classes

* [File](#file)
* [Random](#random)

---
<br>

## Grammar

Every Methan0l program is a **Unit** - a block of expressions that can return a **Value**.  

Expressions can be either delimited by a semicolon or a newline (though semicolons are required to write multiple expressions on one line):  

```
foo = 999; bar = 0.0725
calc = foo * bar + (foo % 3) / bar
%%(calc)
...
```

\
Expressions can be either **evaluated** or **executed**.  

**Evaluation** of an expression returns some kind of value, while **execution** doesn't return anything. **Execution** and **evaluation** are equivalent by default for all expressions, but may behave differently for some (for example: if identifier is used inside other expression (**evaluation**), its value is extracted from the nearest local scope, while if it's used by itself (**execution**) the value is extracted and then executed).  

Every parentless expression is **executed** by the interpreter while expressions that have parents get **evaluated** for the result to be used in the parent expression.  

## Data Types

**Primitives**:

* Integer
* Double
* Boolean
* String
* Char  
Literal format: `'c'`, escape sequences are allowed too: `'\n'`, ...
* Reference

**Data Structures**:

* List
* Map

**Callables**:

* Unit
* Function

**Custom types**:

* Object

## Syntax

Aliases used in this section:  
`expr` -- any expression, for example `a && ((foo * 1.123) >= bar)`.  
`idfr` -- identifier, alphanumeric name (underscores can be a part of idfr too) associated with a **Value**.  

### Comments

There's only one type of comments supported:  
`/* Comment text */`.  

Once Lexer meets the `/*` token, everything  inside this block is ignored until the `*/` token is met.  

### Scopes

By default, **Units** can only access idfrs in their local scope (or up to the first **Regular Unit** for **Weak Units**).  
To access an idfr from the global scope, use **#** prefix before it:  
`foo = #global_idfr`  

### Operators

Operator exprs can be grouped using `(` `)`.  

#### Assignment

**Copy assignment**  
Any expression's evaluated result can be assigned to an identifier:     
`idfr = expr`  
This effectively creates a **full copy** of the `expr`'s Value. This means that for heap-stored types a new object containing the copy of the `expr`'s Value is created.  

**Move assignment**  
`src_idfr -> dest_idfr`  
Creates a temporary **partial copy** of `src_idfr`, removes it from the data table and assigns the **partial copy** to `dest_idfr`.  

#### Input / Output

**Input** operator: `%> idfr` -- get a value from stdin, deduce its type and assign it to the specified identifier in the nearest local scope.  

**Output** operators:
* `%% expr` -- convert `expr`'s Value to string and print it out to the stdout.
* `<% expr`  -- print with trailing newline.

#### Arithmetic

If at least one operand of the expr is Double, the result is also Double (except for the case of `%` -- if applied on a Double value, it's first converted to Integer, then the `%` is applied, then the result is converted to Double). Otherwise Integer arithmetic is performed.  

Binary:  
`+`, `-`, `*`, `/`, `%`, `^`, `+=`, `-=`, `*=`, `/=`  
\
Unary:  
`++`, `--`, `-`  

#### String

`::` -- inline concatenation operator, converts operands to string and creates a new String **Value** with the result of concatenation.  
Example: `result = "One " :: 2 :: " " :: 3.0`.  

#### Comparison

`==`, `!=`, `>`, `>=`, `<`, `<=`  

Equals operator `==` works for every type (including Units -- in their case expression lists are compared), while all others are implemented only for numeric types.  

#### Logical

Binary:  
`&&`, `||`, `^^`  
\
Unary:  
`!`  
  
#### Bitwise

Binary:  
`&`, `|`, `^`  
\
Unary:  
`~`  

### Conditional (Ternary) Operator

`(expr ? expr : expr)`  

The condition is converted to Boolean and if true, the **Then** expression is evaluated and returned; otherwise -- the **Else** expression result is returned.  
In **Methan0l** ternary operator is also used instead of conditional operators (by using **execution syntax**). The **else** branch is optional.  
Example:  

```
/* if-else */
(a == b | !c) ? -> {
	expr1
	expr2
	...
} : -> {
	else_expr1
	else_expr2
}

/* if only */
foo > bar ? -> {
	expr
	...
}

/* if-elseif-...-else */
!x ? -> {
	expr
	...
} : foo == "str" ? -> {
	elseif_expr
	...
} : -> {
	else_expr
	...
}

```  

\
Optional `if` and `else` words can also be used in conditional statements to improve readability:  

```
if (condition) ? -> {
	...
} else: -> {
	...
}
```

### Loops

#### For loop

```
do $(i = 0, i < 10, ++i) -> {
	...
}
```

#### While loop

```
do $(#i < 10) -> {
	...
	i++
}
```

#### Foreach loop

```
do $(as_elem, list) -> {
	...
}
```  

### Return Operator

Return operators stop the execution of a **Unit** and returns the result of the provided expr evaluation.  

**Postfix:**
* `expr!` -- return by **partial copy** (copies only the pointer for heap-stored types, "full" copy can then be made via the `=` operator)  
* `expr!!` -- return by reference  

**Prefix:**
* `return: expr` -- return by **partial copy**.

### Reserved Identifiers

* `nil` -- evaluates to empty **Value**  
* `newl` -- evaluates to the newline character  
* `true` and `false` -- evaluate to Boolean **Value**  

### Units

**Regular Unit** can be defined using the following syntax:  

```
unit = {
	expr
	expr
	...
}
```

Exprs between `{` and `}` will be added to the **Unit**'s expr list. If assigned to an idfr, it then can be called either as a **pure expr** (returned value will be discarded in this case):  

```
...

unit	/* <-- calls the unit defined above*/

```

or using the **invocation syntax**:  

```
...

result = unit$() /* <-- unit's return will be captured, if exists */

```

### Pseudo-function invocation

**Units** can also be invoked with a single argument that's also **Unit** (**Init Block**). **Init block** will be executed before the **Unit** being invoked and the  resulting **Data Table** (which stores all identifiers local to the **Unit**) will be shared between them. This syntax can be used to "inject" identifiers into a **Unit** when calling it, for example:  

```
ratio = {
	b == 0 ? -> {"inf"!}
	((a / b) * 100.0)!
}

"a is " :: ratio$({a = 9.125; b = 13}) :: "% of b" :: newl
```

### Weak Units

Return from a **Weak Unit** also causes all subsequent **Weak Units** stop their execution & carry the returned value up to the first **Regular Unit**. Typical use case for this is loop / conditional operator body.  
**Weak Units** can also access idfrs from the scopes above the current one up to the first **Regular Unit** without using the **#** prefix (for convenience in loops & conditional oprs).  
Definition:  

```
-> {
	expr1
	expr2
	...
}
```

### Box Units

**Box Unit** preserves its data table after the execution and is executed automatically on definition. Fields inside it can then be accessed by using '.' operator.  
Definition:  

```
module = box {
	some_field = "Blah blah blah"
	foo = func @(x) {
		x.pow$(2)!
	}
}

<% module.foo$(5)	/* Prints 25 */
<% module.some_field	/* Prints contents of the field */
```  

**Box** **Units** as well as **Non-persistent** ones can also be imported into the current scope:  

```
module.import$()
```

This effectively executes all expressions of `module` in the current scope.

### Execution Syntax

Execution syntax can be used with any expression:  

**Literals** are printed out:  

```
"Some string"
123
0.456
true
```

\
**Identifiers** are evaluated and then executed:  

```
some_number = (foo + bar) * c / 1.5
some_number	/* <-- Execution syntax, the result will be printed out */

unit = {%%("Hello!");}
unit	/* <-- Execution syntax, unit will be executed */
```

\
**Ternary Operators** are evaluated and the result is executed:  

```
a = 100; b = -1337
a > b ? -> {"a is greater than b";} : -> {"b is greater or equals a";}
/* ^^^ Execution syntax, one of the string literals will be executed after the evaluation */
```

\
For the expressions not listed here **Execution Syntax** behavior is identical to **Evaluation**.  

### Functions

Definition:  

```
foo = func @(arg1, arg2, arg3 => def_value, ...) {
    expr1
    expr2
    expr3
}
```  
\
Can be called using **invocation syntax**:  

```
result = foo$(expr1, expr2, ...)
```

\
Functions can also be called by using **pseudo-method** syntax:  
```
value.func$(arg1, arg2, ...)
```
\
The expression above is converted to `func$(value, arg1, arg2, ...)` under the hood and can be applied even to literals, for example:  

```
42.sqrt$()
"foo bar".find$("bar")
```  

### Lists

Definition:  
`list = $(expr, expr, expr, ...)`  

* Append a new element: `list[] = "New element"`  

* Access an element: `list[expr]`  

* Remove element: `list[~expr]`  

* Get size: `size$(list)`  or `list.size$()`

* Clear: `list.clear$()`

* Join as String: `list.join$()`

\
Iterate over a list:  

```
do $(elem, list) -> {
    ...
}
```
\
Iterate functionally:

```
list.for_each(action)
```

Where `action` is a 1-arg function.

### Maps

Definition:  
`map = @(key1 => val_expr1, key2 => val_expr2, ...)`  

Keys in map definition can be specified either with or without quotes: unquoted keys won't be evaluated as identifiers. If you want to use spaces / special characters in a key, you must declare it as a string literal.  

* Access existing / Add new element: `map["key"]`  
  When using `[]` operator, expressions inside it are evaluated and converted to string, so string literals must be used to access string keys, even if defined without quotes.  

* Remove element: `map[~"key"]`  

* Get size: `size$(map)` or map.size$()

* Get key / value list: `map.list_of$(keys)` / `map.list_of$(values)`.  
  Here `keys` and `values` are reserved words, not identifiers.  
  
* Clear: `map.clear$()`  

\
Iterate over a map:  

```
do $(key, map.list_of$(keys)) -> {
	val = map[key]
	...
}
```  
\
Iterate functionally:

```
map.for_each(action)
```

Where `action` is a 2-arg function (where 1st argument holds current key and 2nd holds current **Value**).  

### Custom Types (Classes)

Definition:  
```
class: ClassName = @(
	private => $(field1, field2, field3),
	
	construct => func @(arg1, arg2, arg3) {
		...
	},
	
	method_a => func @(arg1, arg2) {
		this.field1 = arg1
		this.field2 = arg2
	},
	
	static_method => func @(x) {
		%%("Static method arg: " :: x :: newl)
	}
	...
)
```  
\
**Constructor** call syntax:  
```
obj = ClassName.new$(arg1, arg2, arg3)
```  
\
**Methods** or **fields** of an object can be accessed by using "dot operator" ( . ):  
```
foo = obj.field
obj.some_method$(arg1, arg2, ...)
```  
\
**Static Methods** can be called using the following syntax:  
```
x = ClassName@static_method$(foo)
```  
\
**Class id** of an object can be checked by calling `class_id$()` method as a static method or as a method of an object itself:  

```
obj = Class.new$(a, b, c)
obj.class_id$() == Class@class_id$()
/*              ^^ Evaluates to true */
```

---

# Inbuilt Library Functions

# LibIO
## Input / Output Operators & Functions

**Input** operator:  
`%> idfr`

**String input** function:  
`read_line$()` -- read string from stdin and return it.  
Usage: `foo = read_line$()`

**Output** operators:  
`<% expr`, `%% expr`

# LibData
## Data structure operators & functions

### Operators

* `delete(idfr)` or `delete: idfr` -- delete idfr & the value associated with it  

* `typeid(expr)` or `typeid: expr` -- get **typeid** of an evaluated expr.  
Can be compared to one of type literals:  
`type int`, `type double`, `type boolean`, `type string`, `type unit`, `type list`, `type func`, `type map`, `type char`, `type object`, `type nil`.  

  Example:  

  ```
  %%(typeid: "foo" == type string) /* Prints "true" */
  ```

### Generic Functions

* `<Map | List | String>.size$()` -- get size of **string** / **list** / **map**  

* `<Map | List>.clear$()`

* `<Map | List>.for_each$(func)` -- Passes elements / key & value pairs to `action$()` one by one.  
`action$()` must be a 1-arg Function for **Lists** and 2-arg for **Maps**.

* `convert$(expr, typeid)` -- get a copy of evaluated expr converted to specified type, example:  

  ```
  bool = "true".convert$(type boolean)
  str = 1337.convert$(type string)
  dbl = "-1.234".convert$(type double)
  ```  
  
### Range

Generate a **List** with Integer **Values** in range **[0; n - 1]**:

```
range$(n)
```
\
Range **[start, n - 1]**:
```
range$(start, n)
```
\
Set **{start, start + step, ..., n - 1}**:

```
range$(start, n, step)
```  

### Reference operator

Get a reference to the **Value** associated with identifier:  
`**idfr`

Example:  

```
foo = 123
ref = **foo
/* Now <foo> and <ref> point at the same Value */

%%(++ref)	<-- Outputs 124
```

### System

* `get_os_name$()`

**Get Methan0l version:**  
* `get_version_code$()`
* `get_minor_version$()`
* `get_release_version$()`
* `get_major_version$()`
* `get_version$()` -- returns version string


# LibUnit
## Functions & operators related to Units

### Persistence

* `unit.make_box$()` -- get a persistent copy of Unit (preserves Unit's data table after the execution)  

### Load modules

* `load$(path_str_expr)` -- load a Methan0l source file as a Unit.  

Loaded Unit can then be immediately executed even without assigning it to an idfr: `load$(path)$()`  

It can also be imported immediately: `load$(path).import$()`

### Execution control

* `exit$()` -- stop program execution  

* `die$(msg)` -- throw an exception with message `msg`  

* `err$(msg)` -- print `msg` to stderr

* `pause$(msecs)` -- pauses execution for at least `msecs` milliseconds

* `unit.local$(action)` -- execute `action` inside `unit`'s scope.  
If `unit` is **non-persistent**, it's executed first and `action` is executed after it. `unit`'s data table is then cleared as if after a regular execution.

### Benchmark

* `measure_time$(expr)` -- returns time spent on evaluation of `expr` in milliseconds, discarding the result, if any.

### Reflection

#### Get identifier's value by name

* `unit.identifier$("idfr_name")` -- performs lookup in `unit`'s scope

* `identifier$("idfr_name")` -- global scope lookup

# LibMath
## Common math functions

### Trigonometry

* `rad$(deg)` -- degrees to radians
* `deg$(rad)` -- radians to degrees
* `sin$(rad)`
* `cos$(rad)`
* `tan$(rad)`
* `acos$(x)`
* `asin$(x)`
* `atan$(x)`
* `atan2$(x, y)`

### Power functions

* `pow$(x, n)`
* `sqrt(x)`

### Exponential and logarithmic functions

* `exp$(x)`
* `log$(x)`
* `log10$(x)`
* `logn$(base, x)`

### Rounding

* `ceil$(x)`
* `floor$(x)`

### Absolute value

* `abs$(x)`


# LibString
## Common String functions

### Functions that don't modify String contents

* `str.substr$(start, [length])`  -- returns a substring of the specified string, starting from the `start`'th character. If length is not specified, the remainder is used.

* `str.find$(substr, [start_pos])` -- returns index of `substr` inside the specified string. If not found, `-1` is returned instead.

* `str.contains$(substr)` -- returns `true` if specified string contains `substr` at least once.

* `str.split$(delim_expr)` -- returns a **List** of tokens.

* `int_val.to_base$(base)` -- returns a **String** representation of the provided **Integer** **Value** converted to base `base`.

* `str.repeat$(times)`

### Functions that modify String contents
* `str.erase$(start, [length])` -- erases a substring from the specified string, starting from the `start`'th character. If length is not specified, the remainder is used.

* `str.replace$(from_str, to_str, [limit])` -- replace `limit` occurrences of `from_str` with `to_str`. If limit is not specified, all occurrences will be replaced.

* `str.insert$(pos, substr)` -- insert `substr` after the `pos`'th character of the provided string.

---


# Inbuilt Classes

# File

### Constructor:

```
file = File.new$(path_str)
```  

### Methods:

#### Read / Write operations

* `file.open$()` -- open file for reading / writing

* `file.close$()` -- close file

* `file.read_line$()` -- read one line from file as **String**.
Sets `file.eof` field to **true** if the end of file has been reached.

* `file.write_line$(expr)` -- evaluate expr, convert it to string and write to file

* `file.read_contents$()` -- returns full contents of the managed file as a **String Value**.  
Doesn't require the `file` to be `open$()`'d.

* `file.write_contents$(str)` -- writes the whole string `str` to `file`, deleting previous contents, if any.  
Doesn't require the `file` to be `open$()`'d.

#### Miscellaneous

* `file.set$(path)` -- sets the path of the file managed by this object.

* `file.mkdirs$()` -- creates all non-existing directories in the managed path **String**.

* `file.cd$()` -- changes current working directory to the managed path.

* `file.equivalent$(path)` -- returns `true` if managed file is equivalent to the specified file.

* `file.copy_to$(path)` -- copies managed file to the specified directory.

* `file.extension$()` -- returns the file's extension as **String**

* `file.size$()` -- returns file size in bytes as **Integer**

* `file.absolute_path$()` -- returns absolute path to the managed file as **String**

* `file.is_dir$()` -- returns `true` if this file is a directory

* `file.exists$()` -- returns `true` if this file exists

* `file.for_each$(action)` -- iterates recursively through all files in directory `file`, calling `action$(file_name)` for each one of them.

* `file.rename$(new_name)`

* `file.remove$()`

#### Static methods

* `File@cwd$()` -- returns path to current working directory.

#### Accessible fields

* `file.eof` -- **Boolean** **Value**. Set only after calling read operations. **True** if the end of the managed file has been reached.


# Random

### Constructors:

```
rnd = Random.new$()
rnd = Random.new$(seed)
```  

If `seed` is not specified, a random one will be used (provided by `std::random_device`).

### Methods:

#### RNG Seeding

* `rnd.get_seed$()` -- returns **Integer Value** of seed used by this rng.

* `rnd.reseed$(new_seed)` -- re-seeds the rng with specified seed,

#### Random Integer

* `rnd.next_int$()` -- returns next pseudo-random **Integer Value** in 64-bit range.

* `rnd.next_int$(n)` -- returns next pseudo-random **Integer Value** in range **[0; n - 1]**.

* `rnd.next_int$(a, b)` -- returns next pseudo-random **Integer Value** in range **[a; b]**.

#### Random Double

* `rnd.next_double$()` -- returns next pseudo-random **Double Value** in range **[0; 1]**.

* `rnd.next_double$(n)` -- returns next pseudo-random **Double Value** in range **[0; n - 1]**.

* `rnd.next_double$(a, b)` -- returns next pseudo-random **Double Value** in range **[a; b - 1]**.

### Random Boolean

* `rnd.next_boolean$()`	-- returns `true` with  **~50%** probability.

* `rnd.next_boolean$(probability)`	-- returns `true` with  probability `probability` in range **[0; 1]**.
