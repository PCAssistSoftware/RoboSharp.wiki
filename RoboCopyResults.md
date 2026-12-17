What happened when a job ran. Returned by `StartAsync()` and `GetResults()`, and passed to `OnCommandCompleted`. Implements [IResults](https://github.com/PCAssistSoftware/RoboSharp/wiki/IResults).

It is `null` if the job could not start. See [Results and Errors](https://github.com/PCAssistSoftware/RoboSharp/wiki/Results-and-Errors).

```csharp
using RoboSharp;

using var command = new RoboCommand(@"C:\Source", @"D:\Backup");
var results = await command.StartAsync();

if (results != null)
{
    Console.WriteLine($"Files:   {results.FilesStatistic.Copied} of {results.FilesStatistic.Total}");
    Console.WriteLine($"Bytes:   {results.BytesStatistic.Copied:N0}");
    Console.WriteLine($"Speed:   {results.SpeedStatistic?.MegaBytesPerMin:N0} MB/min");
    Console.WriteLine($"Time:    {results.TimeSpan}");
    Console.WriteLine($"Status:  {results.Status.ExitCode}");

    foreach (var error in results.RoboCopyErrors)
        Console.WriteLine($"{error.ErrorPath}: {error.ErrorDescription}");
}
```

| Property | Type | Description |
| --- | --- | --- |
| Source, Destination | string | The folders used |
| CommandOptions | string | The arguments passed to Robocopy |
| JobName | string | The command's `Name` |
| Status | [RoboCopyExitStatus](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyExitStatus) | Exit code, and whether the job succeeded |
| FilesStatistic | [Statistic](https://github.com/PCAssistSoftware/RoboSharp/wiki/Statistic) | File counts |
| DirectoriesStatistic | [Statistic](https://github.com/PCAssistSoftware/RoboSharp/wiki/Statistic) | Folder counts |
| BytesStatistic | [Statistic](https://github.com/PCAssistSoftware/RoboSharp/wiki/Statistic) | Sizes in bytes |
| SpeedStatistic | [SpeedStatistic](https://github.com/PCAssistSoftware/RoboSharp/wiki/SpeedStatistic) | Average speed. May be null or zero if nothing was copied |
| RoboCopyErrors | ErrorEventArgs[] | Every error Robocopy reported |
| LogLines | string[] | Robocopy's output. Only the header and summary unless `Configuration.EnableFileLogging` is on |
| StartTime, EndTime, TimeSpan | | When the job ran and how long it took |

If the job was stopped, or `LoggingOptions.NoJobSummary` is on, there is no summary to read and the statistics are estimates.

To combine the results of several jobs, use [RoboCopyResultsList](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyResultsList) or run them in a [RoboQueue](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboQueue).
