Executes a SQL stored procedure in the tenant's database and returns the first result set as a result.

### Fixed input arguments

* **Name** - (required) the name of the SQL stored procedure.
* **TimeOutSeconds** - (optional) the time-out in seconds. Default value is 30.
* **Top** - (optional) the maximum number of rows to return. Default value is 100.

### Non fixed input arguments
All other arguments are used as parameters to the stored procedure.

### Result
The first result set is returned as a result.

### Errors
* "Tenant connection string is not provided by the workflow execution host." if the connection string is not provided to the execution engine.
* "Name argument is required for this operation." if name argument is not provided.
* SQL errors as result of the SQL execution

### Comments
The stored procedure will be executed with SQL account which has full access to the tenant's database, however with no access to any other databases on the SQL server (master, etc.)

In specific hosting environments the connection string will not be provided hence this operation will not be able to be used. When executed by the backend it will be available, but wf.exe or certain development environments for example will have no mean to provide it.

This operation is not executed against the remote host, when user in the context of a scope operation with changed dynamo backend. It is executed against the primary host.

*Important:* Although the operation features Top argument, actually all the rows returned by the stored procedure will be retrieved by the SQL server, so it is highly advisable to constraint the returned amount of data via T-SQL.

### Examples
This workflow executes a stored procedure for each Fund passing the Ref_ClassId as argument to it. Mind that because of the deterministic nature of the operation, no duplicate executes will occur:

    fund: fetch
        Entity <- 'Fund'

    execsp
        Name <- 'Liquidity_Recalculate_Class'
        TimeOutSeconds <- '1000'
        @classID <- fund.Ref_ClassID

This example executes the example stored procedure and consumes its result:

The stored procedure is:

    create proc runme(@firstname nvarchar(100))
    as
    begin
        select * from Contact where FirstName like @firstname
    end

The workflow is:

    execsp
        Name <- 'runme'
        @firstname <- 'pat%'

    concat
        Template <- '{0} {1}'
        0 <- execsp.FirstName
        1 <- execsp.LastName

    create
        Entity <- 'activity'
        Subject <- concat.Result