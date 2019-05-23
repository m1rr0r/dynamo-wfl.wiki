## Run-time Execution Quota
Each execution of a workflow is limited in terms of resources: time, memory etc. The aspects that are limited are:

* The maximum time allowed to execute (default value 60 seconds).
* The maximum size of output an operation can return (default value 100 K).
* The maximum number of input combinations an operation can have (default value 1000).
* The ability to call itself in a loop in the default execution pipeline (default value is to prohibit such loops).

If the design of a workflow must break these limits (for example, it is designed to execute long-running SQL stored procedures), it must explicitly declare what should be the limits using limit operation by explicitly changing the above limitations. The workflow run-rime analyses the source of the workflow and if there is such operation defined, the values of its arguments replace the default values.

### Considerations

As the source code is statically analyzed (not executed), the values provided to **limit** operation will be taken into account only if they are constant values.

If a workflow has more than one limit operations defined in its source, it is undefined which one will take effect. Include only one such operation to avoid confusion. No error will be thrown.

The name of the limit operation is ignored. Its presence is checked by type.

When certain limit is reached, the workflow instance is interrupted and error trigger is raised with appropriate error message.

Workflows that are executed inline are also subject to the limitations.

Workflows that are executed as a result of error trigger are also subject to these limits. Extra care should be taken if such error handling workflow could itself raise such error in order to prevent infinite loop.

### Example use of the limit operation

    limit
        // the time is in seconds. valid values: decimal
        Time <- '10'
        // the size is in characters. valid values: integer
        OutputSize <- '50000'
        // valid values: integer
        InputCount <- '10'
        // valid values: yes, no
        AllowLoop <- 'yes'

### Time limit
The time limit is introduced to prevent long-running workflows to block the processing pipeline. Usually, such long-running instances are because of the number of items that are processed and will be constrained by the other limits, however if the code executes long, slow commands (possibly outside Dynamo, like email etc.) they will be constraint by this limit.

*Note:* In order to reduce the (already high) thread count, the time check is implemented at the workflow run-time level and not as a separate monitoring thread. This could be observed as longer running time despite the value of this limit, because the actual error could be raised after the time limit is reached.

### Output size limit
The output size limit is introduced to prevent execution of operations that return unpredictably large output. Example for such operation is fetch of the body of an activity item which could contain gigabytes of data.

The size of the output is calculated as characters, not as bytes and includes only the values returned as a result of a single input set. It is the sum of all rows, all columns that the operation will output as a result of single input set.

*Example 1:* If an operation returns the value '1234567890' as a result of a property, then the size of its output would be 10.

*Example 2:* With the default limit (100K), if we execute the operation fetch on Report dynamo entity and extract the Report Definition property, it is very likely that the limit will be exceeded on the first row directly, because the report definitions are usually significantly over 100KB each. If there are two reports, each with 60K report definition size, the limit will be reached again, because the result of each row is summed.

*Note:* The output of the report or fetchdocument operations will not be subject of this limit, because what it actually returned is a file name, not the content of the rendered report or file itself.

### Number of input combinations limit
This limit is introduced to prevent execution of operations that have enormous amount of input combinations. As the input is constructed as Cartesian join of the operations that feed input, it could happen that this product is quite large even if the individual operations' output is small.

*Example:* If we have a fetch operation, that returns (for example) 10 contacts, then it is combined with the result of another fetch that returns 100 investors, the limit will be reached, as this produces 10x100 = 1000 combinations.

### "No loop" limit
This limit is introduced to prevent self-executing logic that does not run in a dedicated pipeline. If a workflow employs exec operation that match any of the workflow's triggers, and this trigger/exec is not in a dedicated pipeline, then the limit will take into effect.

*Note:* Only the immediate caller/called is verified, not the whole chain, so this limit could be violated if a loop chain of more than two workflows is in place. For example: "A execute B, B execute C and C execute A" will not be caught by this limit.