# Methan0l Documentation [v0.2 | Revision 11]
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
* [Lazy evaluation](#unevaluated-expressions)
* [Container types](#container-types)
  * [Lists](#lists)
  * [Sets](#sets)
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
%% calc
...
```

\
Expressions can be either **evaluated** or **executed**.  

**Evaluation** of an expression returns some kind of value, while **execution** doesn't return anything. **Execution** and **evaluation** are equivalent by default for all expressions, but may behave differently for some (for example: if identifier is used inside other expression (**evaluation**), its value is extracted from the nearest local scope, while if it's used by itself (**execution**) the value is extracted and then executed).  

Every parentless expression is **executed** by the interpreter while expressions that have parents get **evaluated** for the result to be used in the parent expression.  

## Data Types

**Primitives**:

* **Nil**
  * Typeid literal: `type nil`
  * Literals that evaluate to **Nil**: `nil`, `void`
* **Integer**
  * Typeid literal: `type int`
  * Supports hex (`0x123`) and binary (`0b0110101`) literal formats
* **Double**
  * Typeid literal: `type double`
* **Boolean**
  * Typeid literal: `type boolean`
* **String**
  * Typeid literal: `type string`
* **Char**  
  * Typeid literal: `type char`
  * Literal format: `'c'`, escape sequences are allowed too: `'\n'`, ...
* **Reference**
  * Typeid literal: `type reference`

**Data Structures**:

* **List**
  * Typeid literal: `type list`
* **Set**
  * Typeid literal: `type set`
* **Map**
  * Typeid literal: `type map`

**Callables**:

* **Unit**
  * Typeid literal: `type unit`
* **Function**
  * Typeid literal: `type func`

**Custom types**:

* **Object**
  * Type literal: `type object`

**Unevaluated expressions**:
* **Expression**
  * Typeid literal: `type expr`
  * Returned by `noeval: expr` operator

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

**Type-keeping assignment**  
`idfr := expr`  
Evaluates `expr` and converts it to the `idfr`'s type before assigning to it.

#### Input / Output

**Input** operator: `%> idfr` -- get a value from stdin, deduce its type and assign it to the specified identifier in the nearest local scope.  

**Input** can also be read as a String using `read_line()` function.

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
`&`, `|`, `^`, `>>`, `<<`  
\
Unary:  
`~`  

### Conditional (Ternary) Operator

`condition ? expr_then : expr_else`  

The condition is converted to Boolean and if true, the **Then** expression is evaluated and returned; otherwise -- the **Else** expression result is returned.  

### If-else statements

If-else operator in **Methan0l** uses the same syntax as ternary operator, but with `if` and `else` words used before the conditions and in between the **then** and **else** branches:

```
/* if-else */
if (condition) ? -> {
	expr1
	...
} else: -> {
	else_expr1
	...
}

/* if only */
if (condition) ? -> {
	expr1
	...
}

/* if-elseif-...-else */
if (condition1) ? -> {
	expr1
	...
} else: if (condition2) ? -> {
	elseif_expr1
	...
} else: -> {
	else_expr1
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

**Prefix:**
* `return: expr` -- return by **partial copy** (copies only the pointer for heap-stored types, "full" copy can then be made via the `=` operator).

**Postfix:**
* `expr!` -- return by **partial copy**. Can be used for short lambda expressions.  
* `expr!!` -- return by reference  

### Reserved Identifiers

* `nil` and `void` -- evaluate to empty **Value**  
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

result = unit() /* <-- unit's return will be captured, if exists */

```

### Pseudo-function invocation

**Units** can also be invoked with a single argument that's also **Unit** (**Init Block**). **Init block** will be executed before the **Unit** being invoked and the  resulting **Data Table** (which stores all identifiers local to the **Unit**) will be shared between them. This syntax can be used to "inject" identifiers into a **Unit** when calling it, for example:  

```
ratio = {
	if (b == 0) ? -> {"inf"!}
	return: (a / b) * 100.0
}

"a is " :: ratio({a = 9.125; b = 13}) :: "% of b" :: newl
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
		x.pow(2)!
	}
}

<% module.foo(5)	/* Prints 25 */
<% module.some_field	/* Prints contents of the field */
```  
\
Any Non-persistent Unit can also be converted to **Box Unit** using `unit.make_box()` function.

**Box** **Units** as well as **Non-persistent** ones can also be imported into the current scope:  

```
module.import()
```

This effectively executes all expressions of `module` in the current scope.

### Execution Syntax

Execution syntax can be used with any expression:  

**Literals** are converted to string and printed out:  

```
"Some string"
123
0.456
true
```
\
**String concatenation operator** (`::`) expressions are evaluated and printed out.

\
**Identifiers** are evaluated and then executed:  

```
some_number = (foo + bar) * c / 1.5
some_number	/* <-- Execution syntax, the result will be printed out */

unit = {%%("Hello!");}
unit	/* <-- Execution syntax, unit will be executed */
```

\
For the expressions not listed here **Execution Syntax** behavior is identical to **Evaluation**.  

### Functions

Definition:  

```
foo = func @(arg1, arg2, arg3 => def_value, ...) {
    expr1
    expr2
    ...
}
```  
\
Can be called using **invocation syntax**:  

```
result = foo(expr1, expr2, ...)

/* or */

result = foo(expr1, expr2, ...)
```

\
Functions can also be called by using **pseudo-method** syntax:  
```
value.func(arg1, arg2, ...)
```
\
The expression above is converted to `func(value, arg1, arg2, ...)` under the hood and can be applied even to literals, for example:  

```
42.sqrt()
"foo bar".find("bar")
```  
\
Explicit pseudo-method syntax:
```
expr<-func(arg1, arg2, ...)
```
This syntax skips all type deductions of `expr` and calls `func` as pseudo-method of `expr` immediately.

### Invocation operator

General definition of invocation is as follows:
```
expr$(expr1, expr2, ...)

/* or */

expr(expr1, expr2, ...)
```

The LHS expression `expr` can be:
* An identifier expression: `foo(a, b, c)`
* A reference: `(f = func @(x) {x + 1!})(123)`
* A subscript operator: `list[expr]()`
* Another invocation expression: `load("./test.mt0")()`
* An inline **Unit** or a **Function** definition:
  ```
  {(a + b) << a!}({a = 5; b = 10})
  func @(n) {-n!}(0.5)
  ```

### Unevaluated expressions

Can be created by using the following syntax:  

```
foo = noeval: expr
```
In this case `expr` won't be evaluated until the evaluation of `foo`. When `foo` gets evaluated or executed, a new temporary value containing `expr`'s evaluation result is created and used in place of `foo` while `foo`'s contents remain unevaluated.  

Example:  
```
x = noeval: y * 2
y = 2

/* Equivalent to x = 2 + 2 * 2 */
<% "Result: " :: (x += y)
```

### Container types
### Generic container operations

* Remove element: `container[~expr]`, where `expr` is element's index for **Lists** / the element itself for **Sets** / key for **Maps**.

* Get size: `size(container)`  or `container.size()`

* Clear: `container.clear()` or `container[~]` -- works for **Strings** as well.

* Test emptiness: `container.is_empty()` -- works for **Strings** as well.

* Iterate over a container functionally (allows element modification):

  ```
  container.for_each(funcexpr)
  ```

  Iterate using bracket-foreach syntax:
  ```
  container[do: funcexpr]
  ```

  Where `funcexpr` is:
    * A 1-arg function for **Lists** and **Sets**.
    * A 2-arg function for **Maps** (where 1st argument holds a copy of the current key and 2nd holds a **reference** to the current **Value**).  

### Lists

Definition:  
`list = $(expr, expr, expr, ...)`  

* Append a new element: `list[] = "New element"`  

* Access an element: `list[expr]`  

* Join as String: `list.join()`

\
Iterate over a list:  

```
do $(elem, list) -> {
    ...
}
```
\
Map into another list:
```
list.map(funcexpr)
```

Where `funcexpr` is a 1-arg function.

### Sets

Definition:  
`set = defset $(expr, expr, expr, ...)`  
or  
`set = list.convert(type set)`  

* Insert a new element: `set[->expr]`
* Test element's existence: `set[expr]`

Map into another set:
```
set.map(funcexpr)
```

### Maps

Definition:  
`map = @(key1 => val_expr1, key2 => val_expr2, ...)`  

Keys in map definition can be specified either with or without quotes: unquoted keys won't be evaluated as identifiers. If you want to use spaces / special characters in a key, you must declare it as a string literal.  

* Access existing / Add new element: `map["key"]`  
  When using `[]` operator, expressions inside it are evaluated, so string literals must be used to access string keys, even if defined without quotes.  

* Get key / value list: `map.list_of(keys)` / `map.list_of(values)`.  
  Here `keys` and `values` are reserved words, not identifiers.  

\
Iterate over a map:  

```
do $(key, map.list_of$(keys)) -> {
	val = map[key]
	...
}
```  

### Custom Types (Classes)

Definition:  
```
class: ClassName @(
	private => $(field1, field2, field3),
	
	construct => func @(arg1, arg2, arg3) {
		...
	},
	
	method_a => func @(arg1, arg2) {
		this.field1 = arg1
		this.field2 = arg2
	},
	
	static_method => func @(x) {
		%% "Static method arg: " :: x :: newl
	}
	...
)
```  
\
**Constructor** call syntax:  
```
obj = ClassName.new(arg1, arg2, arg3)
```  
\
**Methods** or **fields** of an object can be accessed by using "dot operator" ( . ):  
```
foo = obj.field
obj.some_method(arg1, arg2, ...)
```  
\
**Static Methods** can be called using the following syntax:  
```
x = ClassName@static_method(foo)
```  
\
**Class id** of an object can be checked by calling `class_id()` method as a static method or as a method of an object itself:  

```
obj = Class.new(a, b, c)
obj.class_id() == Class@class_id()
/*             ^^ Evaluates to true */
```
\
Objects can be **copied** using `objcopy: obj` operator.

---

# Inbuilt Library Functions

# LibIO
## Input / Output Operators & Functions

**Input** operator:  
`%> idfr`

**String input** function:  
`read_line()` -- read string from stdin and return it.  
Usage: `foo = read_line()`

**Output** operators:  
`<% expr`, `%% expr`

# LibData
## Data structure operators & functions

### Define a value of type

```
var = defval: typeid
```

Operator `defval` creates a new default-initialized Value of type `typeid`, where `typeid` is one of the [typeid literals](#data-types).  

This can then be used in combination with type-keeping assignment `:=` and type assert `*[expr1] typesafe: expr2` to ensure that initial type of `var` remains unchanged.

### Operators

* `delete: idfr` -- delete idfr & the value associated with it  

* `typeid: expr` -- get **typeid** of an evaluated expr.  
Can be compared to one of [typeid literals](#data-types).

  Example:  

  ```
  %% (typeid: "foo") == type string /* Prints "true" */
  ```

### Generic Functions

* `expr.convert(typeid)` -- returns a copy of evaluated expr converted to specified type, example:  

  ```
  bool = "true".convert(type boolean)
  str = 1337.convert(type string)
  dbl = "-1.234".convert(type double)
  ```  
  
### Variadic function arguments

* `get_args()` -- can be called from inside a function's body to get a list of all arguments passed to it.

### Command line arguments
* `get_launch_args()` -- Get command line args passed to the currently running Methan0l program.

### Range

Generate a **List** with Integer **Values** in range **[0; n - 1]**:

```
range(n)
```
\
Range **[start, n - 1]**:
```
range(start, n)
```
\
Set **{start, start + step, ..., n - 1}**:

```
range(start, n, step)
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

* `exec(str)` -- execute `str` as a system shell command. Returns a list of `$(stdout_str, return_value)`
* `get_os_name()`

**Get Methan0l version:**  
* `get_version_code()`
* `get_minor_version()`
* `get_release_version()`
* `get_major_version()`
* `get_version()` -- returns version string


# LibUnit
## Functions & operators related to Units

### Persistence

* `unit.make_box()` -- get a persistent copy of Unit (preserves Unit's data table after the execution)  

### Load modules

* `load(path_str_expr)` -- load a Methan0l source file as a Unit.  

Loaded Unit can then be immediately executed even without assigning it to an idfr: `load(path)()`  

It can also be imported immediately: `load(path).import()`

### Check if current Unit is the program's entry point

* `is_main_unit()` -- true if and only if unit currently being executed is at the bottom of the execution stack

### Execution control

* `exit()` -- stop program execution.  

* `die(msg)` -- throw an exception with message `msg`.

* `err(msg)` -- print `msg` to stderr.

* `pause(msecs)` -- pauses execution for at least `msecs` milliseconds.

* `selfinvoke(...)` -- can be used from inside a function's body to recursively call it.

* `unit.local(action)` -- execute `action` inside `unit`'s scope.  
If `unit` is **non-persistent**, it's executed first and `action` is executed after it. `unit`'s data table is then cleared as if after a regular execution.

### Benchmark

* `measure_time(expr)` -- returns time spent on evaluation of `expr` in milliseconds, discarding the result, if any.

### Reflection

#### Get a reference to identifier's value by name

* `unit.value("idfr_name")` -- performs lookup in `unit`'s scope.

* `value("idfr_name")` -- global scope lookup.

# LibMath
## Common math functions

### Trigonometry

* `rad(deg)` -- degrees to radians
* `deg(rad)` -- radians to degrees
* `sin(rad)`
* `cos(rad)`
* `tan(rad)`
* `acos(x)`
* `asin(x)`
* `atan(x)`
* `atan2(x, y)`

### Power functions

* `pow(x, n)`
* `sqrt(x)`

### Exponential and logarithmic functions

* `exp(x)`
* `log(x)`
* `log10(x)`
* `logn(base, x)`

### Rounding

* `ceil(x)`
* `floor(x)`

### Absolute value

* `abs(x)`


# LibString
## Common String functions

### Functions that don't modify String contents

* `str.substr(start, [length])`  -- returns a substring of the specified string, starting from the `start`'th character. If length is not specified, the remainder is used.

* `str.find(substr, [start_pos])` -- returns index of `substr` inside the specified string. If not found, `-1` is returned instead.

* `str.contains(substr)` -- returns `true` if specified string contains `substr` at least once.

* `str.split(delim_expr)` -- returns a **List** of tokens.

* `int_val.to_base(base)` -- returns a **String** representation of the provided **Integer** **Value** converted to base `base`.

* `str.repeat(times)`

### Functions that modify String contents
* `str.erase(start, [length])` -- erases a substring from the specified string, starting from the `start`'th character. If length is not specified, the remainder is used.

* `str.replace(from_str, to_str, [limit])` -- replace `limit` occurrences of `from_str` with `to_str`. If limit is not specified, all occurrences will be replaced.

* `str.insert(pos, substr)` -- insert `substr` after the `pos`'th character of the provided string.

---


# Inbuilt Classes

# File

### Constructor:

```
file = File.new(path_str)
```  

### Methods:

#### Read / Write operations

* `file.open()` -- open file for reading / writing

* `file.close()` -- close file

* `file.read_line()` -- read one line from file as **String**.
Sets `file.eof` field to **true** if the end of file has been reached.

* `file.write_line(expr)` -- evaluate expr, convert it to string and write to file

* `file.read_contents()` -- returns full contents of the managed file as a **String Value**.  
Doesn't require the `file` to be `open()`'d.

* `file.write_contents(str)` -- writes the whole string `str` to `file`, deleting previous contents, if any.  
Doesn't require the `file` to be `open()`'d.

#### Miscellaneous

* `file.set(path)` -- sets the path of the file managed by this object.

* `file.mkdirs()` -- creates all non-existing directories in the managed path **String**.

* `file.cd()` -- changes current working directory to the managed path.

* `file.equivalent(path)` -- returns `true` if managed file is equivalent to the specified file.

* `file.copy_to(path)` -- copies managed file to the specified directory.

* `file.extension()` -- returns the file's extension as **String**

* `file.size()` -- returns file size in bytes as **Integer**

* `file.absolute_path()` -- returns absolute path to the managed file as **String**

* `file.filename()` -- returns filename of the managed file as **String**

* `file.is_dir()` -- returns `true` if this file is a directory

* `file.exists()` -- returns `true` if this file exists

* `file.for_each(action)` -- iterates recursively through all files in directory `file`, calling `action(file_name)` for each one of them.

* `file.rename(new_name)`

* `file.remove()`

#### Static methods

* `File@cwd()` -- returns path to current working directory.

#### Accessible fields

* `file.eof` -- **Boolean** **Value**. Set only after calling read operations. **True** if the end of the managed file has been reached.


# Random

### Constructors:

```
rnd = Random.new()
rnd = Random.new(seed)
```  

If `seed` is not specified, a random one will be used (provided by `std::random_device`).

### Methods:

#### RNG Seeding

* `rnd.get_seed()` -- returns **Integer Value** of seed used by this rng.

* `rnd.reseed(new_seed)` -- re-seeds the rng with specified seed,

#### Random Integer

* `rnd.next_int()` -- returns next pseudo-random **Integer Value** in 64-bit range.

* `rnd.next_int(n)` -- returns next pseudo-random **Integer Value** in range **[0; n - 1]**.

* `rnd.next_int(a, b)` -- returns next pseudo-random **Integer Value** in range **[a; b]**.

#### Random Double

* `rnd.next_double()` -- returns next pseudo-random **Double Value** in range **[0; 1]**.

* `rnd.next_double(n)` -- returns next pseudo-random **Double Value** in range **[0; n - 1]**.

* `rnd.next_double(a, b)` -- returns next pseudo-random **Double Value** in range **[a; b - 1]**.

### Random Boolean

* `rnd.next_boolean()`	-- returns `true` with  **~50%** probability.

* `rnd.next_boolean(probability)`	-- returns `true` with  probability `probability` in range **[0; 1]**.
