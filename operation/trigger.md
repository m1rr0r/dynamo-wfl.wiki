# trigger Operation
Effect: The trigger operation has no effect. It is used by the external system (D6S.Addon.Core.Workflow) to determine if the workflow logic have to execute.

Determinism: deterministic

## Fixed input arguments

* Operation - (optional) the operation to match. If it is not supplied - match all operations.
* Entity - (optional) the entity label to match. If it is not supplied - match all entities.
* EntityName - (optional) the entity name to match. If it is not supplied - match all entities.
* Property - (optional) the property name to match. If it is not supplied - match all properties.
* PropertyLabel - (optional) the property label to match. If it is not supplied - match all properties.
* Value - (optional) the textual value to match. If it is not supplied - match all values.
* ValueId - (optional) the value as ID to match. If it is not supplied - match all values.
* Sub-key 0 - (optional) in case of relational entity key, this is the single entity entity key that stands on the first place.
* Sub-key 1 - (optional) in case of relational entity key, this is the single entity entity key that stands on the second place.
* Sub-key 2 - (optional) in case of triple relational entity key, this is the single entity entity key that stands on the last place. Usually this is the Roles entity key in our default tenant configurations.
* PipelineName - (optional) the name of the workflow pipeline that should carry on execution.
* PipelineKey - (optional) the unique key within the workflow pipeline. This argument have meaning only if the designated workflow pipeline is of type unique.
* ExecutionOrder - (optional) the relative execution order, regarding the rest of the workflows in the workflow pipeline. This argument have meaning only if the designated workflow pipeline is of type unique.

### Non fixed input arguments: None.

### Pass-through arguments: The operation ignores the pass-through arguments.

## Result
At run-time the values of the arguments are substituted with the actual values fired by the trigger. It also adds the following arguments:

* **EntityKey** the entity key of the item.
* **The XXX Parent** in case of relational entity, these arguments are the values of the parent entities in the relation.

## Errors
None.

## Comments

If no arguments are supplied, the trigger will match any trigger fired. At run-time the values of the arguments will be substituted with the actual values fired by the trigger.

You can use the **Sub-key 0**, **Sub-key 1** and **Sub-key 2** arguments to designate a logic that will be executed only when certain entity is affected.

## Examples

When new contact is created, send email to stoyan@netage.bg with the name of the contact:

    trigger
       Operation <- 'create'
       Entity <- 'Contact'

    fetch
        Entity <- 'Contact'
        Internal ID <- trigger.EntityKey

    subject: concat
        Template <- 'The contact {0} was created in Dynamo.'
        0 <- fetch.Full name

    email
        To <- 'stoyan@netage.bg'
        Subject <- subject.Result

Upon any event, create new activity with information about the trigger fired. This could be useful when trying to identify on what event to hook your workflow logic:

    t1: trigger

    subject: concat
        Template <- 'op: {0}, entity: {1}, entity name:{2}, ek: {3}, property: {4}, property label: {5}, value: {6}, value id: {7}'
        0 <- t1.Operation
        1 <- t1.Entity
        2 <- t1.EntityName
        3 <- t1.EntityKey
        4 <- t1.Property
        5 <- t1.PropertyLabel
        6 <- t1.Value
        7 <- t1.ValueId

    c1: create
        Entity <- 'Activity'
        Subject <- subject.Result
        Body <- subject.Result

This is variant of the above trigger. It is focused on the entity keys logging:

    t1: trigger

    subject: concat
        Template <- 'op: {0}, entity: {1}, ek: {2}, Sub-key 0: {3}, Sub-key 1: {4}, Sub-key 2: {5}'
        0 <- t1.Operation
        1 <- t1.Entity
        2 <- t1.EntityKey
        3 <- t1.Sub-key 0
        4 <- t1.Sub-key 1
        5 <- t1.Sub-key 2

    c1: create
        Entity <- 'Activity'
        Subject <- subject.Result

As propertychange is fired for the entity that defines the property, the following template shows the proper way to identify the parent entity of the reference chain. This example uses the fictitious entity named "Company Address" that exposes "Business address" properties from it's "ContactInfo" reference.

    trigger
        Operation <- 'propertychange'
        Entity <- 'Address'

    // verify that the street change is for entity Company Address

    // First fetch the ContactInfo that contains the business address
    contact_info: fetch
        Entity <- 'ContactInfo'
        Ref_BusinessAddress <- trigger.EntityKey

    // Then fetch the Company Address entity that have this contact info
    company_address: fetch
        Entity <- 'Company Address'
        Ref_ContactInfo <- contact_info.Internal ID

    subject: concat
        Template <- 'The business address property "{0}" of Contact Address with name "{1}" has changed to "{2}"'
        0 <- trigger.PropertyLabel
        1 <- company_address.Name (ID)
        2 <- trigger.Value
    
    create
        Entity <- 'Activity'
        Subject <- subject.Result

    //end of code

Example use of **ExecutionOrder** argument. This example requires additional pipeline to be declared of type unique.

### Workfow A:

    trigger
        operation <- 'create'
        entity <- 'contact'
        PipelineName <- 'Liquidity Analysis Workflow Pipeline'
        ExecutionOrder <- '1'

    concat
        Template <- '{{0}} - workflow A'
        0 <- trigger.EntityKey

    execsp
        name <- 'log_in_sql'
        @data <- concat.Result

### Workfow B:

    trigger
        operation <- 'create'
        entity <- 'contact'
        PipelineName <- 'Liquidity Analysis Workflow Pipeline'
        ExecutionOrder <- '2'

    concat
        Template <- '{{0}} - workflow B'
        0 <- trigger.EntityKey

    execsp
        name <- 'log_in_sql'
        @data <- concat.Result

### Explanation

These two workflows are "hooked" to the same trigger (creation of a contact item). They differ only by the values in the ExecutionOrder argument and the actual text value that they send to fictions stored procedure. Because they are hooked to the same trigger, they will be queued for execution at the same time. However, because they declare different values in the ExecutionOrder argument, they will always be executed on order: First the workflow A and workflow B after that.