Combines the result two or more fetch like operations into single result set.

### Fixed input arguments
None.

### Non fixed input arguments
The order of the input arguments is used to form the output.

### Pass-through arguments
The operation ignores the pass-through arguments.

### Result
The result has the columns of the first input set and rows - the union of all input sets.

### Comments
The operation is similar to the "union all" T-SQL statement. It is important to mention that each different row's columns should be produced by the same operation. You cannot mix the column's sources within a row. This operation does not de-duplicate the rows.

### Examples

This example outputs:

group1, 6

group2, 11

    s1: sequence
        <- '1'
        <- '2'
        <- '3'

    sum1: sum
        Value <- s1.Result
        Group <- 'group1'

    s2: sequence
        <- '5'
        <- '6'

    sum2: sum
        Value <- s2.Result
        Group <- 'group2'

    union
        col1    <- sum1.Group
        col2    <- sum1.Result
                <- sum2.Group
                <- sum2.Result

    trace
        <- union.col1
        <- union.col2
The following example combines the result from two triggers using union to allow action to be taken no matter if the item is created or deleted.

    t1: trigger
        Operation <- 'create'
        Entity <- 'Activity'
    
    t2: trigger
        Operation <- 'delete'
        Entity <- 'Activity'

    all: union
        EntityKey <- t1.EntityKey
            <- t2.EntityKey

    concat
        Template <- 'item with id {0} is created or deleted'
        0 <- all.EntityKey

    create
        Entity <- 'Contact'
        First name <- concat.Result