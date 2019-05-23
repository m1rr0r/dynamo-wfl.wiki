Has no side effect.

### Fixed input arguments 
None.

### Result
What you supply as input will be provided as output.

### Errors
None.

### Comments

This operation could be useful if you would like to split the data set of a single operation into two different data sets which are eventually multiplied later.

### Examples

Outputs (1, 1), (1, 2), (2, 1), (2, 2):

    s1: sequence
        <- '1'
        <- '2'

    s1_again: nop
        Result <- s1.Result

    trace
        <- s1.Result
        <- s1_again.Result