There are three different ways a job can go wrong, and each is reported differently.

| What happened | How you find out |
| --- | --- |
| The copy **could not start**: source folder missing, destination not writable | `OnCommandError` fires and the result is `null` |
| The copy ran but **some files failed**: locked, access denied | `OnError` fires for each error, and they are listed in `results.RoboCopyErrors` |
| The copy was **stopped** | `results.Status.WasCancelled` is `true` |

## A complete example

```csharp
using RoboSharp;
using RoboSharp.Results;

using var command = new RoboCommand(@"C:\Source", @"D:\Backup", CopyActionFlags.CopySubdirectories);

string startError = null;
command.OnCommandError += (sender, e) => startError = e.Error;
command.OnError += (sender, e) => Console.WriteLine($"{e.ErrorPath}: {e.ErrorDescription}");

RoboCopyResults results = await command.StartAsync();

if (results is null)
{
    Console.WriteLine($"The copy could not start: {startError}");
}
else if (results.Status.WasCancelled)
{
    Console.WriteLine("The copy was stopped before it finished.");
}
else if (results.Status.HasErrors || results.Status.ExitCode.HasFlag(RoboCopyExitCodes.SomeFilesOrDirectoriesCouldNotBeCopied))
{
    Console.WriteLine($"{results.FilesStatistic.Failed} files could not be copied.");
}
else
{
    Console.WriteLine("Everything was copied.");
}
```

## Do not rely on `Successful` alone

Robocopy's exit code is a combination of flags, and any value below 8 means no failures. `Status.Successful` is `true` for anything below **16**, so it is still `true` when some files failed to copy (exit code 8). Test for `SomeFilesOrDirectoriesCouldNotBeCopied` as above if every file matters.

| Exit code | `RoboCopyExitCodes` | `Successful` | `HasWarnings` | `HasErrors` |
| --- | --- | --- | --- | --- |
| 0 | `NoErrorNoCopy`: nothing needed copying | true | false | false |
| 1 | `FilesCopiedSuccessful` | true | false | false |
| 2 | `ExtraFilesOrDirectoriesDetected`: items in the destination that are not in the source | true | false | false |
| 4 | `MismatchedDirectoriesDetected` | true | true | false |
| 8 | `SomeFilesOrDirectoriesCouldNotBeCopied` | **true** | true | false |
| 16 | `SeriousErrorOccurred`: nothing was copied | false | true | true |
| -1 | `Cancelled`: stopped early (a RoboSharp value) | false | false | false |

Codes add up. 9 means files were copied (1) and some failed (8).

## Which event fires when

1. `OnCommandError`, if RoboSharp's checks on the source and destination fail. Nothing else happens after this: **`OnCommandCompleted` is not raised**.
2. `OnProgressEstimatorCreated`, once, just before Robocopy starts.
3. `OnFileProcessed`, `OnCopyProgressChanged` and `OnError`, while it runs.
4. `OnCommandCompleted`, at the end, including after `Stop()`.

`TaskFaulted` is raised instead of `OnCommandCompleted` if an unhandled exception stops the task.

## Retrying failed files

RoboSharp does not retry by default. For network copies or files that may briefly be locked, allow a few retries:

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Source", @"\\server\share\Backup");
command.RetryOptions.RetryCount = 3;
command.RetryOptions.RetryWaitTime = 5;   // seconds
```

## Queues

A job that cannot start has no results, so it is simply missing from a [RoboQueue](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboQueue)'s combined results, and the combined status can still look successful. Compare the counts:

```csharp
using RoboSharp;

using var queue = new RoboQueue();
queue.OnCommandError += (job, e) => Console.WriteLine($"{job.Name} could not start: {e.Error}");
// queue.AddCommand(...)

var results = await queue.StartAll();
if (results.Count < queue.ListCount)
    Console.WriteLine($"{queue.ListCount - results.Count} jobs did not run.");
```

See also: [RoboCopyResults](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyResults), [RoboCopyExitStatus](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyExitStatus).
