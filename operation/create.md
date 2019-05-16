# create Operation
Effect: Create or update an item in Dynamo.
Determinism: deterministic

## Fixed input arguments

* Entity - (required) the name of the item to be created.
* KeyColumn - (optional) the input argument to be used as key if it is going to update. Multiple columns should be separated with semicolon ( ; ).

## Non fixed input arguments

The names of all other arguments (if provided) are used as names of properties of the item. If {Exact} is appended to the property name it will be interpreted as instruction to overwrite the contents of a multi-select field instead of adding the values to any existing ones (the default).

### Pass-through arguments: The operation ignores the pass-through arguments.

## Result

* ItemCreated - the EntityKey of the item created.

## Errors

* "This workflow item requires logged in user." - if there is no logged in user.
* "Entity '{0}' is not defined." - it there is no entity with the supplied name.
* "Fields {0} are not defined in entity {1}" - if some of the columns to use as properties are not defined for the provided entity.
* "The specified file '{0}' is not allowed to be accessed." - if file upload or string file content is not located in the temp folder.
* The Dynamo backend error in case of error occurred while the command is processed by the backend.

## Comments

The operation uses the Dynamo Import feature to create and update items.

An creates/updates done by this operation will trigger all the business logic, security etc. implemented in the Dynamo backend except other workflow logic.

The operations are executed by the currently logged on user or by the Dynamo Administrative account in case of Run as administrator option.

**Important note:** Workflow logic cannot be triggered by another workflow.

## Examples

Create a contact with name John Smith:

    create
        Entity <- 'Contact'
        Full name <- 'John Smith'

Create a contact with name John Smith using both names as keys. If the contact exists, overwrite the contents of the multi-select Contact type field with the supplied values:

    create
        Entity <- 'Contact'
        KeyColumn <- 'First name;Last name'
        First name <- 'John'
        Last name <- 'Smith'
        Contact type {Exact} <-'Internal; Individual investor'

Create a contact and an activity and creates relation between them:

    c: create
        Entity <- 'Contact'
        Full name <- 'John Smith'

    a: create
        Entity <- 'Activity'
        Subject <- 'Hello, John Smith!'

    rel: create
        Entity <- 'Contact - Activity'
        The Contact Parent <- c.ItemCreated
        The Activity Parent <- a.ItemCreated