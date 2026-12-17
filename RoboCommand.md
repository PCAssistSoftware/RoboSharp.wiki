`RoboCommand` is one Robocopy job: a source, a destination and the options to use. It implements [IRoboCommand](https://github.com/PCAssistSoftware/RoboSharp/wiki/IRoboCommand), `IDisposable` and `ICloneable`.

```csharp
using RoboSharp;

using var command = new RoboCommand(@"C:\Source", @"D:\Backup");
command.CopyOptions.CopySubdirectories = true;
var results = await command.StartAsync();
```

## Creating a command

```csharp
using RoboSharp;

// Empty, then set the properties
var a = new RoboCommand();
a.CopyOptions.Source = @"C:\Source";
a.CopyOptions.Destination = @"D:\Backup";

// Source and destination
var b = new RoboCommand(@"C:\Source", @"D:\Backup");

// With the main options
var c = new RoboCommand(@"C:\Source", @"D:\Backup", CopyActionFlags.Mirror, SelectionFlags.ExcludeOlder);

// With a name as well
var d = new RoboCommand(@"C:\Source", @"D:\Backup", "Nightly", CopyActionFlags.Mirror);

// Copy of another command, with a different destination
var e = new RoboCommand(b, NewDestination: @"E:\Backup");
```

> **Fixed in 1.6.4:** in versions 1.3.6 to 1.6.3, `new RoboCommand(source, destination, name)` assigned its arguments in the wrong order, so the destination was used as the source. Update to 1.6.4 or later before using it. If you worked around this by passing the name first, change the order to source, destination, name when you update.

To parse a Robocopy command line or load a job file, see [Saving and Loading Jobs](https://github.com/PCAssistSoftware/RoboSharp/wiki/Saving-and-Loading-Jobs). `RoboCommandFactory` creates commands that share default options.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| CopyOptions | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) | Source, destination and how to copy |
| SelectionOptions | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) | Which files and folders to include |
| RetryOptions | [RetryOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/RetryOptions) | Retries for failed files |
| LoggingOptions | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) | Robocopy output and log files |
| JobOptions | [JobOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/JobOptions) | Job file switches |
| Configuration | [RoboSharpConfiguration](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboSharpConfiguration) | Robocopy path, encoding and language settings |
| Name | string | Your own label for the job. Has no effect on the copy |
| CommandOptions | string | The arguments that will be passed to Robocopy |
| IsRunning | bool | The job is running |
| IsPaused | bool | The job is paused. `IsRunning` is also true |
| IsCancelled | bool | `Stop` was called. Reset at the next start |
| IsScheduled | bool | The running job has `CopyOptions.RunHours` set |
| StopIfDisposing | bool | Stop Robocopy when this object is disposed. Default `true` |
| IProgressEstimator | [IProgressEstimator](https://github.com/PCAssistSoftware/RoboSharp/wiki/IProgressEstimator) | Estimator for the current run. `null` before the first start |

## Methods

| Method | Description |
| --- | --- |
| StartAsync() | Runs the job and returns the [RoboCopyResults](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyResults) |
| StartAsync_ListOnly() | Dry run: reports what would happen and changes nothing |
| Start(), Start_ListOnly() | As above but returns a plain `Task`. Call `GetResults()` afterwards |
| GetResults() | Results of the last run, or `null` |
| Pause(), Resume() | Suspends and resumes the Robocopy process |
| Stop() | Ends the Robocopy process immediately. A file being copied may be left incomplete |
| SaveAsJobFile(path, ...) | Saves the options as an `.RCJ` file |
| LoadFromJobFile(path), TryLoadFromJobFile(path, out cmd) | Static. Creates a command from an `.RCJ` file |
| MergeJobFile(jobFile) | Adds a job file's options to this command |
| Clone(...) | Copies the command, optionally with a new source or destination. Before 1.6.5 the copy lost some settings, including `/XJD` and `/COMPRESS` |
| Dispose() | Releases the process, stopping it if `StopIfDisposing` is true. A scheduled job is left running. Since 1.6.5 this also finishes a running job's task |

The start methods accept an optional domain, user name and password.

When you clone, `Configuration` and `RetryOptions` are **shared** between both commands by default, so changing one changes the other. Pass `LinkConfiguration: false` and `LinkRetryOptions: false` for separate copies.

## Events

See [IRoboCommand](https://github.com/PCAssistSoftware/RoboSharp/wiki/IRoboCommand#events) for the list, and [Results and Errors](https://github.com/PCAssistSoftware/RoboSharp/wiki/Results-and-Errors#which-event-fires-when) for the order they fire in.

## Pause, resume and stop

```csharp
using RoboSharp;

using var command = new RoboCommand(@"C:\Source", @"D:\Backup");
var copy = command.StartAsync();   // do not await yet

// Later, for example from button click handlers:
await Task.Delay(1000);
command.Pause();
command.Resume();
command.Stop();

var results = await copy;          // results.Status.WasCancelled is true
```

Since 1.6.5 these are safe to call straight after starting. `Stop()` then prevents Robocopy from being launched, and `Pause()` does nothing until it is running. In earlier versions they could throw an `InvalidOperationException`, and the copy carried on.

To end a job early, call `Stop()` and then await the task. Since 1.6.5 you can also call `Dispose()`: the task finishes and `IsCancelled` is `true`, but `OnCommandCompleted` is not raised. With `StopIfDisposing = false`, Robocopy is left running and the task finishes without results.

> In versions before 1.6.5, the task of a job disposed while running never completes, so anything awaiting it waits forever. Call `Stop()` and await the task before disposing.

## Deriving from RoboCommand

`Start`, `StartAsync`, `Pause`, `Resume` and `Stop` are virtual. Every start method calls `Start`, so overriding that one affects them all.

```csharp
using RoboSharp;

public class LoggedCommand : RoboCommand
{
    public string AuditFile { get; set; } = "audit.log";

    public override Task Start(string domain = "", string username = "", string password = "")
    {
        File.AppendAllText(AuditFile, $"{DateTime.Now:u} robocopy {CommandOptions}{Environment.NewLine}");
        return base.Start(domain, username, password);
    }
}
```

To write a command that does not use Robocopy at all, see [Extensions](https://github.com/PCAssistSoftware/RoboSharp/wiki/Extensions#writing-your-own-command).
