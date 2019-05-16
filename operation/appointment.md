# appointment Operation
*(Experimental)*

Effect: Send calendar appointment. It appears as appointment in Outlook 2010 and 2007 or Gmail. It is defined by RFC 2445

Determinism: deterministic

## Fixed input arguments

* From - (optional) email of the sender. The default value is workflow@netagesolutions.com.
* To - (required) email of the receiver.
* CC - (optional) email to CC.
* BCC - (optional) email to BCC.
* Summary - (optional) summary of the appointment.
* Description - (optional) description of the appointment. Plain text.
* Location - (optional) location of the appointment.
* Start - (required) start date/time of the appointment.
* End - (required) end date/time of the appointment.
* AppointmentId - (optional) a GUID identifying the appointment. If none is specified, new unique value is generated.
* Method - (optional) the request method. Default value REQUIEST.

### Non fixed input arguments 
All other arguments are ignored.

### Pass-through arguments: The operation ignores the pass-through arguments.

## Result

* AppointmentId - the identifier of the appointment.

## Errors

* SMTP configuration errors.
* IO operations are temporary suspended - if the tenant is currently in "upgrade mode" state.

## Comments

Technically speaking this is an email, which structure corresponds to RFC 2445. This allows third-party email client software (like Outlook or Gmail) that implements the RFC to interpret and display the information in the email as appointment item. Outlook creates a calendar item and display reminder to the user. It was tested with Outlook 2007, Outlook 2010 and Gmail.

**Important note:** Not all input arguments are required, however the different email clients need some of them in order to display the appointment proper. For example, Outlook will not display an appointment if *Start* or *End* is not provided and are not with reasonable difference.

Currently adding attachments and sending the description as HTML are not supported.

## Examples

Example of sending an appointment:

    appointment
       To <- 'stoyan@netagesolutions.com'
       From <- 'stoyan@netagesolutions.com'
       Start <- '11/23/2011 17:00'
       End <- '11/23/2011 17:30'
       Summary <- 'Next steps meeting'
       Description <- 'Let we meet to appoint the next steps'`

Send appointment to the responsible of the task when new task is created.

    trigger
       operation <- 'create'
       entity <- 'task'

    task: fetch
        entity <- 'task'
        internal id <- trigger.entitykey

    responsible: fetch
        entity <- 'contact'
        internal id <- task.ref_responsible

    // Task ends 30 minutes after the due date
    end: dateadd
        Date <- task.Due date
        AddHours <- '0.5'

    appointment
        To <- responsible.email
        summary <- task.subject
        description <- task.body
        start <- task.Due date
        end <- end.Result
