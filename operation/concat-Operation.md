Fills in a given test template with values.

### Fixed input arguments

* **Template** - (required) the text template. The place holders are designated with {N} patter where N is an integer number staring with 0 (zero).

### Non fixed input arguments
The values of the arguments with names 0 (zero), 1 etc. are used to fill in the template.

### Result
 * **Result** - the filled in template.

### Errors
Template format exceptions or index exception if the are places unfilled with arguments.
### Examples

Places the name of all contacts in the "Hello " template:

    fetch
        Entity <- 'Contact'

    greetings: concat
        Template <- 'Hello, {0}'
        0 <- fetch.Full name

    trace
        <- greetings.Result