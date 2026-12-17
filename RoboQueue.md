`RoboQueue` runs a list of commands, one after another or several at a time, and combines their results.

```csharp
using RoboSharp;

using var queue = new RoboQueue("Nightly backup", maxConcurrentJobs: 2);

queue.AddCommand(new RoboCommand(@"C:\Documents", @"D:\Backup\Documents", "Documents", CopyActionFlags.Mirror));
queue.AddCommand(new RoboCommand(@"C:\Pictures", @"D:\Backup\Pictures", "Pictures", CopyActionFlags.Mirror));

queue.OnCommandError += (job, e) => Console.WriteLine($"{job.Name} could not start: {e.Error}");
queue.OnCommandCompleted += (job, e) => Console.WriteLine($"{job.Name}: {e.Results.FilesStatistic}");

var results = await queue.StartAll();

Console.WriteLine($"Jobs finished: {results.Count} of {queue.ListCount}");
Console.WriteLine($"Files copied:  {results.FilesStatistic.Copied}");
```

Things to know:

- **Give each job a `Name`** so you can tell them apart in events.
- **The list is locked while the queue runs.** Adding or removing a command throws `ListAccessDeniedException`.
- **A job that cannot start is missing from the results.** Handle `OnCommandError` and compare `results.Count` with `ListCount`.
- Any [IRoboCommand](https://github.com/PCAssistSoftware/RoboSharp/wiki/IRoboCommand) can be queued, including those in [Extensions](https://github.com/PCAssistSoftware/RoboSharp/wiki/Extensions).

## Dry run, then copy

```csharp
using RoboSharp;

using var queue = new RoboQueue();
// queue.AddCommand(...)

// List all jobs at the same time
queue.MaxConcurrentJobs = 0;
var plan = await queue.StartAll_ListOnly();
Console.WriteLine($"{plan.FilesStatistic.Copied} files to copy");

// Then copy one at a time
queue.MaxConcurrentJobs = 1;
var results = await queue.StartAll();
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| Name | string | Your own label for the queue |
| MaxConcurrentJobs | int | How many jobs may run at once. Default 1. Use 0 for no limit |
| Commands | ReadOnlyCollection&lt;IRoboCommand&gt; | The commands in the queue. Can be used for data binding |
| ListCount | int | Number of commands |
| IsRunning | bool | The queue is running or paused |
| IsPaused | bool | `PauseAll` was called |
| IsCopyOperationRunning, IsListOnlyRunning | bool | Which kind of run is in progress |
| CopyOperationCompleted, ListOnlyCompleted | bool | Whether each kind of run has finished |
| WasCancelled | bool | `StopAll` was called. Reset at the next start |
| AnyRunning, AnyPaused, AnyCancelled | bool | State of the individual commands |
| JobsStarted, JobsComplete, JobsCompletedSuccessfully, JobsCurrentlyRunning | int | Job counts for this run |
| RunResults, ListResults | IRoboQueueResults | Results of the last copy and the last list-only run |
| ProgressEstimator | [IProgressEstimator](https://github.com/PCAssistSoftware/RoboSharp/wiki/IProgressEstimator) | Combined progress of all jobs |

Most properties raise `PropertyChanged`. `AnyRunning`, `AnyPaused` and `AnyCancelled` do not.

## Methods

| Method | Description |
| --- | --- |
| StartAll() | Runs every command and returns the combined results |
| StartAll_ListOnly() | Dry run of every command |
| PauseAll(), ResumeAll(), StopAll() | Control the running jobs |
| AddCommand(...) | Adds one or more commands |
| RemoveCommand(...), ReplaceCommand(...), ClearCommandList() | Change the list |
| ForEach(action) | Does something to every command, such as setting an option |
| Find(...), FindAll(...), Contains(...), IndexOf(...) | Search the list |
| Dispose() | Disposes every command, which stops any that are running |

The start methods accept an optional domain, user name and password, which are used for every job.

## Events

`OnFileProcessed`, `OnCopyProgressChanged`, `OnError`, `OnCommandError` and `OnCommandCompleted` are passed on from each command. The sender is the command that raised it. See [IRoboCommand](https://github.com/PCAssistSoftware/RoboSharp/wiki/IRoboCommand#events).

The queue adds its own:

| Event | Raised when |
| --- | --- |
| OnCommandStarted | A command starts |
| OnProgressEstimatorCreated | A run starts and the combined estimator is available |
| RunCompleted | All jobs have finished |
| RunResultsUpdated, ListResultsUpdated | A job's results are added to the combined results |
| TaskFaulted | An unhandled exception occurred in the queue or a command |
| PropertyChanged, CollectionChanged | For data binding |

Attach handlers before calling `StartAll`. Handlers added once a job is running are not picked up by that job.

## Results

`StartAll` returns an `IRoboQueueResults`. It is a read-only list of each job's [RoboCopyResults](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyResults), with the combined statistics of an [IRoboCopyResultsList](https://github.com/PCAssistSoftware/RoboSharp/wiki/IRoboCopyResultsList) plus `StartTime`, `EndTime` and `TimeSpan`.
