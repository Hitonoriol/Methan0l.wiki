# LibIO
## Input / Output Operators & Functions

**Input** operator:  
`>>idfr` -- get a value from stdin, deduce its type and assign it to the specified identifier in the nearest local scope.  

**String input** function:  
`read_line$()` -- read string from stdin and return it. Usage: `foo = read_line$()`.

**Output** operator:  
`%%expr` -- evaluate the expression, convert it to string and print it out to the stdout.  