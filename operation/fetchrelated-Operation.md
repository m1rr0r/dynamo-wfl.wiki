Searches Dynamo item's relations.

### Fixed input arguments

* **ParentEntity** - (required) the type of parent item.
* **ParentEntityKey** - (required) the key of the parent item.
* **Entity** - (required) the type of items to retrieve. If omitted, all the related entities are searched.
* **OrderBy** - (optional) sorts the result by this column.
* **Top** - (optional) the max number of rows to retrive.
* **AssertSchema** - (optional) default value 'false'. If 'true' is passed to this argument, an error would be thrown if one try to read a non-existent column. This argument was introduced in 6.3.

### Non fixed input arguments
The names of all other arguments (if provided) are used as names of properties of the item. Their values are used for exact match for the item searched. Mind that these cannot be properties of the relation - only of the child item.

### Pass-through arguments
The operation ignores the pass-through arguments.

### Result
* The names of the output arguments are used as column for output.
* **RowNumber** the number of the currently returned row.

### Errors
* "This workflow item requires logged in user." - if there is no logged in user.
* "Entity '{0}' is not defined in tenant '{1}'" - it there is no entity with the supplied name.
* "Property '{0}' in entity '{1}' is not defined in tenant '{2}'" - it there is no property in the entity with the supplied name. This error is thrown only if AssertSchema is 'true'.
* The Dynamo backend error in case of error occurred while the command is processed by the backend.

### Comments
The operation uses the Dynamo Advanced Search feature to find the related items. All input arguments are used as exact match combined with AND operator. The only difference is that multi-value properties are queried witch "contains all of" operator.

If you need to specify query arguments of the relations, you have to use search operation.

### Examples
Retrieves all internal contacts related to John Smith:

    fetch
        Entity <- 'Contact'
        Full name <- 'John Smith'

    fetchrelated
        ParentEntity <- fetch.Entity
        ParentEntityKey <- fetch.Internal ID
        Entity <- 'Contact'
        Contact type <- 'Internal'

    trace
        <- fetchrelated.Full name

Calculates the "Team members" field of all deals, it is the names of all internal contacts associated with the item. This example uses the advanced aggregate operation which allows the formula to be implemented in C#.

    //For each deal
    item: fetch
        Entity  <- 'Deal'
        OrderBy <- 'Name (ID)'

    //Fetch related internal contacts for the item
    related: fetchrelated
        ParentEntity    <- item.Entity
        ParentEntityKey <- item.Internal ID
        Entity          <- 'Contact'
        OrderBy         <- 'Name (ID)'
        Contact type    <- 'Internal'
        Item Name       <= item.Name (ID)

    //Concatenate the related contacts
    c: aggregate
        Formula <- 'if (args[0] != null) return string.Format("{0}; {1}", args[0], args[1]); else return string.Format("{0}", args[1]);'
        <- related.Full name
        Item Name <= related.Item Name

    // Just trace -- we could update the item also :)
    t: trace
        <- c.Item Name
        <- c.Result