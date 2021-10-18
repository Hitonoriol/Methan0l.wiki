# LibData
## Data structure operators & functions

### Operators

* `delete(idfr)` -- delete idfr & the value associated with it  

* `type(expr)` -- get **typeid** of an evaluated expr.  
Can be compared to one of type literals:  
`type int`, `type double`, `type boolean`, `type string`, `type unit`, `type list`, `type func`, `type map`, `type char`, `type nil`.  

  Example:  

  ```
  %%(type("foo") == type string) /* Prints "true" */
  ```

### Generic Functions

* `expr.size$()` -- get size of **string** / **list** / **map**  

* `convert$(expr, typeid)` -- get a copy of evaluated expr converted to specified type, example:  

  ```
  bool = convert$("true", type boolean)
  str = convert$(1337, type string)
  dbl = convert$("-1.234", type double)
  ```  
  
* `<Map | List>.for_each$(func)` -- Passes elements / key & value pairs to `action$()` one by one.  
`action$()` must be a 1-arg Function for **Lists** and 2-arg for **Maps**.
  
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
%%(++ref)	<-- Outputs 124
```