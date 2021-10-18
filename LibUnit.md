# LibUnit
## Functions & operators related to Units

### Persistence

* `persistent(unit_expr)` -- get a persistent copy of Unit (preserves Unit's data table after the execution)  

### Load modules

* `load$(path_str_expr)` -- load a Methan0l source file as a Unit  

### Execution control

* `exit()` -- stop program execution  
* `die$(msg)` -- throw an exception with message \<msg>
* `err$(msg)` -- print \<msg> to stderr