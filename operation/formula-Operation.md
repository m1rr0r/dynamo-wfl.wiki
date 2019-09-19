Calculates a function written in C#.

### Fixed input arguments:

* **Formula** - (required) the C# code of the formula. Must contain a return statement.

### Non fixed input arguments
All the non fixed arguments are passed to the C# formula like object[] args and are accessed by index.

### Result
* **Result** the result of the formula.

### Errors
* C# parse-time and compile-time errors.
* .Net Framework run-time errors like Devision by zero, Null reference exceptions, security exceptions etc.

### Comments
This operation compiles and executes a C# function. The function's body is the text of the formula input argument. That is why the "formula" needs to finish with "return" statement.

The code is executed as if placed in a C# function that returns an object and takes object[] as an agument:

```C#
    object Formula(object[] args) {
        // The text of the formula field goes here ...
    }
```

For example, the following workflow item:
```
    hello: formula
        Formula <- 'return string.Format("Hello {0}!", args[0]);'
        0 <- 'World'

```
Has the following C# code:
```C#
    object hello(object[] args) {
        return string.Format("Hello {0}!", args[0]);
    }
    // The functions is then called this way:
    hello(new object[] { "World" });
```

**Important note:** The code executes in very restricted environment. IO operations are not allowed and no trust is granted to the code.


### Examples

Writes "Hello World!".

```
    formula
        Formula <- 'return "Hello World!";'

    trace
        <- formula.Result
```

Returns the length of the contact names

    fetch
        Entity <- 'Contact'

    len: formula
        Formula <- 'return string.Format("{0}", args[0]).Length;'
        0 <- fetch.Full name

    trace
        <- len.0
        <- len.Result

Converts a date value into quarter string Q1, Q2, Q3 or Q4: The example updates an activity subject with the quarter in which it was created.

```
trigger
    operation <- 'create'
    entity <- 'activity'

data: fetch
    entity <- 'activity'
    EntityKey <- trigger.EntityKey

date_to_quarter: formula
    Formula <- 'DateTime d; if (DateTime.TryParse(string.Format("{0}", args[0]), out d)) { return string.Format("Q{0}", ((d.Month-1) / 3) + 1); } else { return ""; }'
    0 <- data.Date

update_quarter: create
    Entity <- 'activity'
    KeyColumn <- 'Internal ID'
    Internal ID <- trigger.EntityKey
    Subject <- date_to_quarter.Result

```

Converts a string value into it's numerical representation. If the text cannot be parsed successfully into valid number, the value 0 (zero) is returned:

```
trigger
    operation <- 'create'
    entity <- 'activity'

data: fetch
    entity <- 'activity'
    EntityKey <- trigger.EntityKey

text_to_number: formula
    Formula <- 'decimal d; if (decimal.TryParse(string.Format("{0}", args[0]), out d)) { return d; } else { return decimal.Zero; }'
    0 <- data.Subject

update_body: create
    Entity <- 'activity'
    KeyColumn <- 'Internal ID'
    Internal ID <- trigger.EntityKey
    Body <- text_to_number.Result

```