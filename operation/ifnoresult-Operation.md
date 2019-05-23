Gives output only if the input is empty. If the input is not empty - does not give output.

### Fixed input arguments
None

### Non fixed input arguments
Could be any. The input itself is used to determine only if there is or there is no input.

### Pass-through arguments
The operation ignores the pass-through arguments.

### Result
None. The pass-through arguments usually are used as an output link.

### Errors
None.

### Comments
The operations is used to test if there is a result generated from another operation. It is useful in combination with *fetch*-like operations to take action if there are no rows returned by them.

### Examples
Outputs "John" if there is contact with name John. Otherwise outputs "There is no contact with name John".

    fetch
        Entity <- 'Contact'
        Full name <- 'John'

    // Will be executed only if there are rows returned by the fetch
    have_result: trace
        <- fetch.Full name

    ifnoresult
        <- fetch.Internal ID
        a <= 'There is no contact with name John'

    // Will be executed only if there are no rows returned by the fetch
    no_result: trace
        <- ifnoresult.a