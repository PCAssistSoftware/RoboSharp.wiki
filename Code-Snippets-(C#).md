Short examples to copy and adapt. The same examples are available in [VB.NET](https://github.com/PCAssistSoftware/RoboSharp/wiki/Code-Snippets-(VB)).

## Copy a folder

```csharp
using RoboSharp;

using var command = new RoboCommand(@"C:\Source", @"D:\Backup", CopyActionFlags.CopySubdirectoriesIncludingEmpty);
command.OnCommandError += (s, e) => Console.WriteLine($"Could not start: {e.Error}");

var results = await command.StartAsync();
if (results != null)
    Console.WriteLine($"{results.FilesStatistic.Copied} files copied, {results.FilesStatistic.Failed} failed");
```

## Mirror a folder, with a preview

```csharp
using RoboSharp;

using var command = new RoboCommand(@"C:\Source", @"D:\Backup", CopyActionFlags.Mirror);

var preview = await command.StartAsync_ListOnly();
if (preview is null) return;

Console.WriteLine($"This will copy {preview.FilesStatistic.Copied} files and delete {preview.FilesStatistic.Extras}. Continue? (y/n)");
if (Console.ReadLine() == "y")
    await command.StartAsync();
```

## Exclude files and folders

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Projects", @"D:\Backup", CopyActionFlags.CopySubdirectories);
command.SelectionOptions.ExcludedFiles.AddRange(new[] { "*.tmp", "my file.txt" });
command.SelectionOptions.ExcludedDirectories.AddRange(new[] { "bin", "obj" });
```

## Copy only certain files

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Source", @"D:\Backup", CopyActionFlags.CopySubdirectories);
command.CopyOptions.AddFileFilter("*.jpg", "*.png");
```

## Move files older than 30 days

```csharp
using RoboSharp;

using var command = new RoboCommand(@"C:\Logs", @"D:\Archive",
    CopyActionFlags.MoveFiles | CopyActionFlags.CopySubdirectories);
command.SelectionOptions.MinFileAge = "30";
await command.StartAsync();
```

## Write a log file

```csharp
using RoboSharp;

using var command = new RoboCommand(@"C:\Source", @"D:\Backup");
command.LoggingOptions.LogPath = @"C:\Logs\backup.log";
command.LoggingOptions.VerboseOutput = true;
await command.StartAsync();
```

## Show files as they are copied

```csharp
using RoboSharp;

using var command = new RoboCommand(@"C:\Source", @"D:\Backup");
command.OnFileProcessed += (s, e) =>
{
    if (e.ProcessedFile.FileClassType == FileClassType.File)
        Console.WriteLine($"{e.ProcessedFile.FileClass}: {e.ProcessedFile.Name}");
};
command.OnCopyProgressChanged += (s, e) => Console.WriteLine($"{e.CurrentFileProgress}%");
await command.StartAsync();
```

For progress bars in WPF and WinForms, see [Progress Reporting](https://github.com/PCAssistSoftware/RoboSharp/wiki/Progress-Reporting).

## Run several jobs

```csharp
using RoboSharp;

using var queue = new RoboQueue("Backup", maxConcurrentJobs: 2);
queue.AddCommand(new RoboCommand(@"C:\Documents", @"D:\Backup\Documents", "Documents", CopyActionFlags.CopySubdirectories));
queue.AddCommand(new RoboCommand(@"C:\Pictures", @"D:\Backup\Pictures", "Pictures", CopyActionFlags.CopySubdirectories));

var results = await queue.StartAll();
Console.WriteLine($"{results.FilesStatistic.Copied} files copied in {results.TimeSpan}");
```

## Add up results from separate jobs

```csharp
using RoboSharp;
using RoboSharp.Results;

var history = new RoboCopyResultsList();

using var first = new RoboCommand(@"C:\Documents", @"D:\Backup\Documents");
using var second = new RoboCommand(@"C:\Pictures", @"D:\Backup\Pictures");

foreach (var command in new[] { first, second })
{
    var results = await command.StartAsync();
    if (results != null) history.Add(results);
}

Console.WriteLine($"Total files: {history.FilesStatistic.Total}");
Console.WriteLine($"Total bytes: {history.BytesStatistic.Total:N0}");
Console.WriteLine($"Average speed: {history.SpeedStatistic.MegaBytesPerMin:N0} MB/min");
```

## Save a job and load it again

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Source", @"D:\Backup", "Nightly", CopyActionFlags.Mirror);
await command.SaveAsJobFile(@"C:\Jobs\Nightly.rcj", IncludeSource: true, IncludeDestination: true);

using var loaded = RoboCommand.LoadFromJobFile(@"C:\Jobs\Nightly.rcj");
await loaded.StartAsync();
```

## Run an existing Robocopy command

```csharp
using RoboSharp;

var command = RoboCommandParser.Parse(@"robocopy C:\Source D:\Backup *.pdf /E /XO /R:2 /W:5");
await command.StartAsync();
```
