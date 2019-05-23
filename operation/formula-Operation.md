Calculates a function written in C#.

### Fixed input arguments:

* **Formula** - (required) the C# code of the formula. Must contain a return statement.

### Non fixed input arguments
All the non fixed arguments are passed to the C# formula like object[] args and are accessed by index.

### Result
* **Result** the result of the formula.

### Errors
* C# parse time and compile time errors.
* .Net Framework run-time errors like Devision by zero, Null reference exceptions, security exceptions etc.

### Comments
This operation compiles and executes the formula at run-time.

*Important note:* The code executes in very restricted environment. File operations are not allowed; network operations are not allowed; no trust is granted to the code.

### Examples

Writes "Hello World!".

    formula
        Formula <- 'return "Hello World!";'

    trace
        <- formula.Result

Returns the length of the contact names

    fetch
        Entity <- 'Contact'

    len: formula
        Formula <- 'return string.Format("{0}", args[0]).Length;'
        0 <- fetch.Full name

    trace
        <- len.0
        <- len.Result