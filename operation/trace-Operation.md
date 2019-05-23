Writes it's input to a console.

### Fixed input arguments
None.

### Non fixed input arguments
All the input arguments are written to the console.

### Comments

The operation is useful when developing or diagnosing workflow logic. Trough-out the examples this operations is used as general consumer of the operations output. This makes sense since the workflow engine optimizes the operations and if an output argument is not consumed by other operation it most probably will never be generated. However the Dynamo backend add-on (D6S.Addon.Core.Workflow) does not define where the output of this operation should be displayed - it does not define console output so trace have no effect when used in workflows placed in Workflow Logic items. This could change in further version of the core workflow infrastructure and development tools.

### Examples

Writes "Hello world!" to the console:

    trace
        <- 'Hello world!'

Dumps the ID of a created item:

    c: create
        Entity <- 'Contact'
        Full name <- 'John Smith'

    trace
        <- c.ItemCreated