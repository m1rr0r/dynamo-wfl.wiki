Download the file of Dynamo document.

### Fixed input arguments

* **DocumentId** - (required) the internal id of the document to download.
* **FileName** - (optional) the name of the file. If not supplied, the downloaded file will be named with the value of the "Filename" field of the Document Dynamo item.

### Result
* **Result** - the full file name of the downloaded file.

### Errors
* "This workflow item requires logged in user." - if there is no logged in user.
* The Dynamo backend error in case of error occurred while the command is processed by the backend.

### Comments
The operation downloads the file of a Dynamo document and makes it available for other operations that take file as an input in order to be further processed. Example for such other operations are email and create which can re-upload the file as different document item.

*Note:* If you provide value in the FileName argument, it's extension will be automatically changed to the proper file extension that corresponds to the document type.

*Important note:* If you provide path (absolute or relative) along with a file name as a value in the FileName argument is invalid which currently will not be reported as error. The path information will be stripped.

### Example
Send Dynamo document as an attachment of an email.

    fetch
        Entity <- 'Document'
        Top <- '3'

    fetchdocument
        DocumentId <- fetch.Internal ID
        Name <= fetch.Title

    email
        To <- 'john@netage.bg'
        Subject <- fetchdocument.Name
        Body <- 'Please, find the document as attachment.'
        Attach <- fetchdocument.Result

Example: Send all documents, related to a contact as single email to the contact.

    main_entity: fetch
        entity <- 'contact'
        full name <- 'cc1'
        top <- '1'

    // get the related document items
    related_docs: fetchrelated
        entity <- 'document'
        parententity <- 'contact'
        parententitykey <- main_entity.internal id

    // download the documents as files
    file: fetchdocument
        documentid <- related_docs.internal id

    // combine the file names into a semicolon delimited string
    join: aggregate
        Formula <- 'if (args[0] != null) return string.Format("{0};{1}", args[0], args[1]); else return string.Format("{0}", args[1]);'
        <- file.result

    // send the email with the attachments
    email
        to <- main_entity.email
        subject <- 'attached documents'
        Attach <- join.result