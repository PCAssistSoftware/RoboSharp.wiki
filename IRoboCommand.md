The interface shared by everything that can run as a job. Use it when you want to accept any kind of command.

**Implemented by:** [RoboCommand](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCommand), [JobFile](https://github.com/PCAssistSoftware/RoboSharp/wiki/JobFile), and `RoboMover`, `BatchCommand` and `RoboCommandPortable` in [RoboSharp.Extensions](https://github.com/PCAssistSoftware/RoboSharp/wiki/Extensions).

## Properties

| Property | Type | Description |
| --- | --- | --- |
| Name | string | Label for the job. Has no effect on the copy |
| CopyOptions | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) | Source, destination and how to copy |
| SelectionOptions | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) | Which files and folders to include |
| RetryOptions | [RetryOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/RetryOptions) | Retries for failed files |
| LoggingOptions | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) | Robocopy output and log files |
| JobOptions | [JobOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/JobOptions) | Job file switches |
| Configuration | [RoboSharpConfiguration](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboSharpConfiguration) | Robocopy path, encoding and language settings |
| CommandOptions | string | The options as Robocopy arguments |
| IsRunning, IsPaused, IsCancelled, IsScheduled | bool | Current state |
| StopIfDisposing | bool | Whether disposing stops the job |
| IProgressEstimator | [IProgressEstimator](https://github.com/PCAssistSoftware/RoboSharp/wiki/IProgressEstimator) | Estimator for the current run |

## Events

| Event | Event data | Raised when |
| --- | --- | --- |
| OnFileProcessed | FileProcessedEventArgs | A file, a folder or a line of Robocopy output is reported |
| OnCopyProgressChanged | CopyProgressEventArgs | The current file's percentage changes |
| OnError | ErrorEventArgs | Robocopy reports an error, such as a locked file |
| OnCommandError | CommandErrorEventArgs | The job could not start |
| OnCommandCompleted | RoboCommandCompletedEventArgs | The job has finished and results are available |
| OnProgressEstimatorCreated | ProgressEstimatorCreatedEventArgs | A run is about to start and its [IProgressEstimator](https://github.com/PCAssistSoftware/RoboSharp/wiki/IProgressEstimator) is ready |
| TaskFaulted | UnhandledExceptionEventArgs | An unhandled exception stopped the job. Replaces `OnCommandCompleted` |

The sender of each event is the `IRoboCommand`, except `TaskFaulted`, where it is an `object`.

### Event data

| Class | Members |
| --- | --- |
| FileProcessedEventArgs | `ProcessedFile`, with `Name`, `Size`, `FileClass` and `FileClassType` |
| CopyProgressEventArgs | `CurrentFileProgress` (0 to 100), `CurrentFile`, `CurrentDirectory` (may be null) |
| ErrorEventArgs | `Error`, `ErrorCode`, `ErrorDescription`, `ErrorPath`, `DateTime` |
| CommandErrorEventArgs | `Error`, `Exception` (may be null) |
| RoboCommandCompletedEventArgs | `Results`, `StartTime`, `EndTime`, `TimeSpan` |
| ProgressEstimatorCreatedEventArgs | `ResultsEstimate` |

## Methods

| Method | Description |
| --- | --- |
| StartAsync(), StartAsync_ListOnly() | Run, or dry run, and return the results |
| Start(), Start_ListOnly() | Run, or dry run, and return a `Task` |
| GetResults() | Results of the last run |
| Pause(), Resume(), Stop() | Control a running job |
| Dispose() | Release resources |

`IRoboCommand` does not itself derive from `IDisposable`, so call `Dispose()` directly rather than in a `using` statement.
