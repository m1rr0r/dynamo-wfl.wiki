Executes a workflow or fires trigger with specified pattern.

### Fixed input arguments
* **Name** - (optional) the name or ID of a workflow logic item.

### Non fixed input arguments
All other arguments are used as trigger template properties.

### Errors
* Error that dynamo url and credentials are not supplied.
Network errors during the connection with dynamo.
* Backend error if Name is supplied but there is no enabled workflow item with that name or ID.
* Workflow run-time errors if any during the execution of the workflow item.

### Comments
Although the operation does not define any fixed output arguments, it returns a single row of result upon success.

If the Name argument is null or empty string, then the effect is the same as firing a trigger with the same trigger pattern by the backend. This operation could be useful for first-time initialization of another workflow logic.

If the Name argument is specified, the workflow must be enabled in order to execute and it is executed inline regardless of the value of it's Base priority property.

*Important note:* This operation is the only way to cause a workflow to trigger another workflow as a workflow cannot start another workflow with a change caused by it.

### Examples
This workflow fires the trigger pattern for property change of the first name of all existing contacts:

    fetch
        Entity <- 'Contact'

    exec
        Operation     <- 'propertychange'
        Entity        <- 'Contact'
        Property      <- 'FirstName'
        PropertyLabel <- 'First name'
        EntityKey     <- fetch.Internal ID
        Value         <- fetch.First name
        ValueId       <- fetch.First name

The following example features two workflows. One calls the other providing some additional arguments:

The first workflow is triggered by creation of a contact. It calls the other workflow called "procedure" passing the ID of the newly created contact:

    trigger
        Operation <- 'create'
        Entity <- 'Contact'

    exec
        Name <- 'procedure'
        ContactID <- trigger.EntityKey

The second workflow called "procedure" makes use of the passed in argument via the trigger. Mind that it has to be Enabled in order to be able to execute:

    trigger
        Operation <- 'call'

    create
        Entity <- 'Activity'
        Subject <- trigger.ContactID