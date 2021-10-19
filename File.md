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


### Accessible fields:

* `file.eof` -- **Boolean** **Value**. Set only after calling read operations. **True** if the end of the managed file has been reached.