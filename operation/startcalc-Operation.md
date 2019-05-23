Allows the business logic calculation engine to start calculations and/or wait for a calculation to complete.

### Fixed input arguments
* **Immediate** - (optional). Allowed values true or false. Default value false. Should the calculations start immediately, without waiting "pending" interval or should wait the pending interval and then start.
* **OnlyIfPending** - (optional). Allowed values true or false. Default value false. Start the calculations only if there are currently pending (or running) calculations.
* **WaitToFinish** - (optional). Allowed values true or false. Default value false. If value of true is specified, then the operation blocks execution until the calculations have completed.
* **WaitToFinishAndIdle** - (optional). Allowed values true or false. Default value false. If value of true is specified, then the operation blocks execution until the calculations have completed AND there are no more pending calculations.
* **FailOnEngineDisabled** - (optional). Allowed values true or false. Default value false. If value of true is specified, and the calculation engine is not enabled, then the operation generates an error.
* **JustWait** - (optional). Allowed values true or false. Default value false. If value of true is specified, no "start calc" command (or its variants) is issued and only the "wait to finish" variants are in effect. This argument have sense only if OnlyIfPending is provided with value true.
* **ToolName** - (required). Default value calc. The name of the service tool to start/wait. This argument allows other tools, registered with the calcs controller to be manipulated.

### Errors
* "Calculation engine is not enabled for the tenant."

### Comments
If both the **WaitToFinish** and **WaitToFinishAndIdle** have value true, then the effect of WaitToFinishAndIdle will be considered.

If both the **WaitToFinish** and **WaitToFinishAndIdle** have value false, then the workflow is allowed to continue execution while the calculations are processed (asynchronously).

### Examples
Start the calculations immediately. The workflow resumes execution after the calculation have completed disregarding if there will be more calculations soon (pending).

    startcalc
        Immediate <- 'true'
        WaitToFinish <- 'true'

Start the calculations immediately if there are currently pending calculations. Resume execution after the calculation is complete and there are no more calculations expected any soon (pending).

    startcalc
        OnlyIfPending <- 'true'
        Immediate <- 'true'
        WaitToFinishAndIdle <- 'true'