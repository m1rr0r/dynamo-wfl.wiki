The operation has no effect. Its arguments are filled by the execution host with information about the current user, dynamo URL, tenant name etc.

### Result

* **DynamoUrl** - the base URL of the dynamo where we are executing.
* **TenantName** - the tenant name.
* **CurrentWorkflowId** - the EntityKey of the current workflow logic item.
* **CurrentWorkflowName** - the identifier property of the current workflow logic item.
* **CurrentUserId** - the EntityKey of the current user.
* **CurrentContactId** - the EntityKey of contact associated with the user.
* **CurrentSecurityGroupId** - the EntityKey of the current user group.
* **CurrentUserLoginName** - the login name of the current user.

### Comments

These values are provided by the execution host. It could also dynamically add more values or some of the values could not be present (for example if there is not Workflow Logic item - its values will be null)

### Examples

Says hello the the current user:

    concat
        Template <- 'You are currently logged in as user {0} in tenant {1} in dynamo hosted at {2}'
        0 <- context.CurrentUserLoginName
        1 <- context.TenantName
        2 <- context.DynamoUrl

    trace
        a <- concat.Result

Another example: This one reads the current user security group and use this value to take different actions according to it:

    // Runs whenever new document is created
    trigger
        Operation <- 'create'
        Entity <- 'Document'

    // Fetch information for the current security group
    // of the user creating the new entity
    fetch
        Entity <- 'UserGroup'
        Internal ID <- context.CurrentSecurityGroupId

    // Make decision what the value of the lookup should be
    // according to the fetched information.
    select
        Value <- fetch.Name
        Administrators <- 'Approved for Portal'
        External <- 'Ready for review'

    // Set the value to the newly created item
    create
        Entity <- trigger.Entity
        KeyColumn <- 'Internal ID'
        Internal ID <- trigger.EntityKey
        Document status <- select.Result