Explains Robocopy's exit code. Available as [RoboCopyResults.Status](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyResults).

| Property | Type | Description |
| --- | --- | --- |
| ExitCode | RoboCopyExitCodes | The exit code as a set of flags |
| ExitCodeValue | int | The exit code as a number |
| Successful | bool | Not cancelled, and the code is below 16. **Still `true` when some files failed** |
| HasWarnings | bool | The code is 4 or more: mismatches, failed files or a serious error |
| HasErrors | bool | The code is 16 or more: a serious error. **`false` when only some files failed** |
| WasCancelled | bool | The job was stopped before it finished |

```csharp
using RoboSharp.Results;

static bool EverythingCopied(RoboCopyResults results) =>
    results != null
    && results.Status.Successful
    && !results.Status.ExitCode.HasFlag(RoboCopyExitCodes.SomeFilesOrDirectoriesCouldNotBeCopied);
```

[Results and Errors](https://github.com/PCAssistSoftware/RoboSharp/wiki/Results-and-Errors#do-not-rely-on-successful-alone) has a table of every exit code.

When several jobs are combined, the status is a [RoboCopyCombinedExitStatus](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyCombinedExitStatus).
