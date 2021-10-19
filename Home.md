# Methan0l Documentation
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


### Library Functions

* [LibIO](https://github.com/Hitonoriol/Methan0l/wiki/LibIO)
* [LibData](https://github.com/Hitonoriol/Methan0l/wiki/LibData)
* [LibUnit](https://github.com/Hitonoriol/Methan0l/wiki/LibUnit)
* [LibMath](https://github.com/Hitonoriol/Methan0l/wiki/LibMath)
* [LibString](https://github.com/Hitonoriol/Methan0l/wiki/LibString)

### Classes

* [File](https://github.com/Hitonoriol/Methan0l/wiki/File)
* [Random](https://github.com/Hitonoriol/Methan0l/wiki/Random)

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
`expr` -- any expression, for example `a & ((foo * 1.123) >= bar)`.  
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

Any expression's evaluated result can be assigned to an identifier:   
`idfr = <expr>`  

#### Input / Output

**Input** operator: `>>idfr` -- get a value from stdin, deduce its type and assign it to the specified identifier in the nearest local scope.  

**Output** operator: `%%expr` -- evaluate the expression, convert it to string and print it out to the stdout.  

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

`expr!`  

Stops the execution of a **Unit** and returns the result of the provided expr evaluation.  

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
		(x.pow$(2))!
	}
}

%% module.foo$(5)	/* Prints 25 */
some_field	/* Prints contents of the field */
```  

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
(a > b ? -> {"a is greater than b";} : -> {"b is greater or equals a";})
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

Append a new element: `list[] = "New element"`  
Access an element: `list[expr]`  
Remove element: `list[~expr]`  
Get size: `size(list)`  
Concat all elements to string: `<<list`  
\
Iterate over a list:  

```
do $(elem, list) -> {
    ...
}
```

### Maps

Definition:  
`map = @(key1 => val_expr1, key2 => val_expr2, ...)`  

Keys in map definition can be specified either with or without quotes: unquoted keys won't be evaluated as identifiers. If you want to use spaces / special characters in a key, you must declare it as a string literal.  

Access existing / Add new element: `map["key"]`  
When using `[]` operator, expressions inside it are evaluated and converted to string, so string literals must be used to access string keys, even if defined without quotes.  

Remove element: `map[~"key"]`  

Get size: `size(map)`

Get key / value list: `map.list_of$(keys)` / `map.list_of$(values)`.  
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