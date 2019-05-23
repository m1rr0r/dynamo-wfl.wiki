Searches Dynamo item with specified property values.

### Fixed input arguments

* **Entity** - (required) the type of items to retrieve.
* **OrderBy** - (optional) sorts the result by this column.
* **Top** - (optional) the max number of rows to retrive.
* **ReturnRowOnNoResult** - (optional) indicate weather should return row with null values if no result is found.
* **AssertSchema** - (optional) default value 'false'. If 'true' is passed to this argument, an error would be thrown if one try to read a non-existent column. This argument was introduced in 6.3.

### Non fixed input arguments
The names of all other arguments (if provided) are used as names of properties of the item. Their values are used for exact match for the item searched.

### Pass-through arguments: 
The operation ignores the pass-through arguments.

### Result
The names of the output arguments are used as column for output.
RowNumber the number of the currently returned row.

### Errors

* "This workflow item requires logged in user." - if there is no logged in user.
* "Entity '{0}' is not defined in tenant '{1}'" - it there is no entity with the supplied name.
* "Property '{0}' in entity '{1}' is not defined in tenant '{2}'" - it there is no property in the entity with the supplied name. This error is thrown only if AssertSchema is 'true'.
The Dynamo backend error in case of error occurred while the command is processed by the backend.

### Comments
The operation uses the Dynamo Advanced Search feature to find the item. All input arguments are used as exact match combined with AND operator. The only difference is that multi-value properties are queried witch "contains all of" operator.

If you specify 'yes' value in the ReturnRowOnNoResult argument, the operation will always return a row, even no results are found. The row returned will have NULL values for all of its properties.

*Warning:* You can specify property names or labels as input arguments, however you can use only property labels as output arguments of the operation as all the properties are returned with their labels by the advanced search feature.

*Warning:* When fetching reference properties to non-identifier properties of other entities, this could result in unexpected results. The fetch operation first identifies the keys of the reference items in order to be included which in the current case will be identified by non-identifier properties.

### Examples

Retrieves all internal contacts and trace their names: Mind that if Contact type is a multi-value property, will retrieve contacts that contains 'Internal' within it.

    fetch
        Entity <- 'Contact'
        Contact type <- 'Internal'

    trace
        <- fetch.Full name

Retrieves all internal contacts with industry expertise bio-chemistry and computers:

    fetch
        Entity <- 'Contact'
        Industry expertise <- 'bio-chemistry; computers'

    trace
        <- fetch.Full name