Renders Dynamo report to a file.

### Fixed input arguments
* **ReportName** - (required) the name or the ID of the Dynamo report to be rendered.
* **Format** - (optional) the format of the output file. Default value "PDF". Could be also "WORD", "MHTML", "IMAGE" and all other formats supported by the reporting services configured.
* **ValuesDelimiter** - (optional) the string delimiter of the report arguments. Default value is null - all values are passed as single value.
* **ReportFileName** - (optional) the name of the output file. Must contain only valid symbols for a file name and the correct file extension according to the Format argument.

### Non fixed input arguments
The names of all other arguments (if provided) are used as parameters to the report.

### Pass-through arguments
The operation ignores the pass-through arguments.

### Result
* **Result** - full file path to the report generated.

### Errors
* "This workflow item requires logged in user." - if there is no logged in user.
* SOAP TimeoutException - if the report generation takes too long (max about 10 minutes).
* Other SOAP Exceptions - if the report generated is too large (more than about 1 MB).
* The Dynamo backend error in case of error occurred while the command is processed by the backend.
* File errors if the ReportFileName argument contains value with invalid file name characters, length etc.

### Comments
The operation uses the Dynamo Reporting feature to render the report. There are some limitations for the size of the file being generated and the time it takes to be generated.

*Important note 1:* Report that takes too long to execute or is too large in size will generate error during rendering.

*Important note 2:* If your values are unique identifiers (GUID), you need to pass them as a lower case string.

*Important note 3:* If the ReportFileName is used, make sure that you provide valid file name string in terms of the operating system (Windows) and is not too long. The file name also must include proper file name extension.

Since Dynamo 6.3, you can pass more than one values to a multi-value arguments of a report. Use ValuesDelimiter to designate a text sequence that will distinguish the values passed. If you pass empty string as value to the ValuesDelimiter argument, the values will be treated as single value.

### Examples
Renders the Contact Profile report as for John Smith as PDF and trace the file path generated:

    fetch
        Entity <- 'Contact'
        Full name <- 'John Smith'

    report
        ReportName <- 'Contact Profile'
        EntityId <- fetch.Internal ID

    trace
        ReportFileName <- report.Result
Renders the Contact Profile report for all contacts as word document and send them as an email:

    fetch
        Entity <- 'Contact'

    report
        ReportName <- 'Contact Profile'
        Format <- 'word'
        EntityId <- fetch.Internal ID

    email
        To <- 'john@netage.bg'
        Attach <- report.Result
The next example is triggered by a schedule named "Daily schedule". It renders a "Contact Profile" report for each contact named "john", creates an activity and attaches the rendered report to that activity as a document.

    trigger
        Operation <- 'schedule'
        Value <- 'Daily schedule'

    item: fetch
        Entity <- 'Contact'
        Full name <- 'john'

    report
        ReportName <- 'Contact Profile'
        EntityId <- item.Internal ID

    email
        To <- 'john@neatge.bg'
        Subject <- 'john's profile report'
        Attach <- report.Result
    
    activity: create
        Entity <- 'Activity'
        Subject <- 'john's report sent on daily schedule'

    document: create
        Entity <- 'Document'
        Title <- 'john profile report'
        Upload file <- report.Result

    rel: create
        Entity <- 'Document - Activity'
        The Document Parent <- document.ItemCreated
        The Activity Parent <- activity.ItemCreated

Here is an example how to pass more than one value to a multi-value report parameter.

    report
        ReportName <- 'Report name'
        ValuesDelimiter <- ';'
        ReportParameter1 <- '980fea7a-2f8d-416f-8712-e8a4cdc23844;1ace1e5a-788d-4594-91c5-d9ed9e9cc6a5'

Here is an example how to change the report file name in the attachment. Mind that there should be extra step to purify the file name from invalid file name characters that is not included in this example:

    // Fetch one contact
    contact: fetch
        Entity <- 'Contact'
        top <- '1'

    // Generate email subject
    subject: concat
        Template <- 'Contact Profile Report for {0}'
        0 <- contact.Full name

    // Generate file name
    filename: concat
        Template <- 'Contact Profile Report for {0}.PDF'
        0 <- contact.Full name

    // Render the report
    report
        ReportName <- 'Contact Profile'
        EntityId <- contact.Internal ID
        ReportFileName <- filename.Result

    // Email it
    e2: email
        To <- 'john@netagesolutions.com'
        from <- 'dynamo@netagesolutions.com'
        Subject <- subject.Result
        body <- 'Please, find the report attached.'
        Attach <- report.Result