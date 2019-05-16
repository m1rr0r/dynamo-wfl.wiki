Welcome to the unofficial Dynamo Workflow Logic Extesnsion!

For official documentation: 
[click here](https://docs.netagesolutions.com/dynamo-workflow-logic/)!

# What is Dynamo Workflow Logic?
Dynamo Workflow Logic is a scripting language that allows business logic add-ons to be implemented by describing when the logic should start, what operations should be executed and how the information between the operations flows (in other words: what are the arguments of these operations).

A workflow logic description has the following parts:

* A definition when to execute: on what operation ("create", "delete", "propertychange"), on what entity, on what property and on what value to execute the logic
* A definition of one or more operations. (For example: create item, etc.)
* A definition of the links between the operations (or what are the arguments of these operations)

This workflow description is interpreted and executed. Depending on the scenario in which it is used the interpreter can be started by a Dynamo backend add-on responsible for firing the triggers or by the command line wf.exe tool.

### Example of a workflow

Here is an example of a workflow logic. It illustrates the main workflow logic parts: a trigger definition, operations that consume the data for the triggered event and passing data between the operations:

This workflow creates a task whenever new contact is created and relates it to the newly created contact:

    trigger
      Operation <- 'create'
      Entity <- 'Contact'

    task: create
      Entity <- 'Task'
      Subject <- 'Welcome to Dynamo!'

    relation: create
      Entity <- 'Task - Contact'
      The Contact Parent <- trigger.EntityKey
      The Task Parent <- task.ItemCreated`

The first line is the keyword "trigger" followed by two lines defining the arguments of the "trigger". The "Operation <- 'create'" line defines that the argument named "Operation" should have constant value "create". Constant values are surrounded with ' or ". The "Entity <- 'Contact'" line defines that the argument named "Entity" should have constant value "Contact". Note that they start with a space on the new line.

Then they are followed by a "task: create" line. It defines that this is operation named "create" and within the workflow it will be referred with the name "task". The following two lines define the input arguments of the "create" operation: The "Entity <- 'Task'" line defines that the argument named "Entity" should have constant value "Task". The "Subject <- 'Welcome to Dynamo!'" line defines that the argument named "Subject" will have constant value "Welcome to Dynamo!". This is a feature of the "create" operation - it takes the names of its input arguments and treats them like property names. Note that they start with a space on the new line.

Finally, one more operation is defined with the line "relation: create" line. It defines a "create" operation that will be referred with the name "relation" within the workflow. The following three lines define the input arguments of this "create" operation: The "Entity <- 'Task - Contact'" line defines that the argument named "Entity" will should have constant value "Task - Contact". The "The Contact Parent <- trigger.EntityKey" line defines that the argument named "The Contact Parent" will have value the output of the "trigger" named "EntityKey". Such links are defined with the . syntax. The "The Task Parent <- task.ItemCreated" line defines that the argument named "The Task Parent" will have as value the output of the operation named "task" with name "ItemCreated".

So, the "create" operation named "relation" will take the output of the trigger and the other create operation and use it to do its job.

Note that when defining operations, they are defined on a new line without leading blank spaces, and when defining operation links, they start on a new line following the operation for which they are created with leading blank spaces.

You may wonder where the names "ItemCreated" or "EntityKey" come from. Each operation defines its own input and output argument names. Some of the operations require explicit arguments order and some do not. For more information for the operation arguments see Workflow Logic Operations.