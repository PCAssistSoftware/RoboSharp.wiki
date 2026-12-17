This page takes you from an empty project to a working backup. The examples are in C#; see [VB snippets](https://github.com/PCAssistSoftware/RoboSharp/wiki/Code-Snippets-(VB)) for VB.NET.

## 1. Install the package

```
dotnet add package RoboSharp
```

In Visual Studio you can instead search for **RoboSharp** in *Manage NuGet Packages*.

The package targets .NET Framework 4.6.2 and 4.8, .NET Standard 2.0 and 2.1, .NET 8 and .NET 10. `RoboCommand` runs `robocopy.exe`, so your application has to run on Windows.

## 2. Copy a folder

```csharp
using RoboSharp;

using var command = new RoboCommand(@"C:\Source", @"D:\Backup");
command.CopyOptions.CopySubdirectoriesIncludingEmpty = true;

var results = await command.StartAsync();
```

Without `CopySubdirectories` or `CopySubdirectoriesIncludingEmpty`, Robocopy copies only the files directly inside the source folder. This is the most common surprise for new users.

You can also set the main options in the constructor:

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Source", @"D:\Backup",
    CopyActionFlags.CopySubdirectoriesIncludingEmpty,
    SelectionFlags.ExcludeOlder);
```

## 3. Check what happened

```csharp
using RoboSharp;

using var command = new RoboCommand(@"C:\Source", @"D:\Backup");
command.OnCommandError += (sender, e) => Console.WriteLine($"Could not start: {e.Error}");

var results = await command.StartAsync();
if (results is null) return;   // the copy never started

Console.WriteLine($"Copied:  {results.FilesStatistic.Copied}");
Console.WriteLine($"Skipped: {results.FilesStatistic.Skipped}");
Console.WriteLine($"Failed:  {results.FilesStatistic.Failed}");
```

`StartAsync` returns `null` if RoboSharp cannot start the copy, for example because the source folder does not exist. The reason is reported through `OnCommandError`, so always handle that event. [Results and Errors](https://github.com/PCAssistSoftware/RoboSharp/wiki/Results-and-Errors) explains this in full.

## 4. Try a dry run first

`StartAsync_ListOnly` reports what would be copied without changing anything. Use it before running a new job, and always before using `Mirror`, `Purge` or a move.

```csharp
using RoboSharp;

using var command = new RoboCommand(@"C:\Source", @"D:\Backup", CopyActionFlags.Mirror);

var preview = await command.StartAsync_ListOnly();
if (preview is null) return;

Console.WriteLine($"Would copy {preview.FilesStatistic.Copied} files ({preview.BytesStatistic.Copied:N0} bytes)");
Console.WriteLine($"Would delete {preview.FilesStatistic.Extras} files from the destination");
```

> **Warning:** `Mirror` makes the destination identical to the source, which means **deleting** anything in the destination that is not in the source. Check that you have the two paths the right way round.

## 5. Choose which files to copy

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Source", @"D:\Backup", CopyActionFlags.CopySubdirectories);

// Only these files
command.CopyOptions.AddFileFilter("*.docx", "*.xlsx");

// ...except these
command.SelectionOptions.ExcludedFiles.Add("~$*");
command.SelectionOptions.ExcludedDirectories.Add("Archive");

// ...and nothing over 100 MB
command.SelectionOptions.MaxFileSize = 100 * 1024 * 1024;
```

## 6. See the command line

`CommandOptions` contains the arguments RoboSharp will pass to Robocopy. If a job does not do what you expect, run the same arguments in a command prompt: if Robocopy does the same thing there, the cause is the options rather than RoboSharp.

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\My Files", @"D:\Backup", CopyActionFlags.Mirror);
Console.WriteLine("robocopy " + command.CommandOptions);
// robocopy "C:\My Files" D:\Backup /COPY:DAT /DCOPY:DA /MIR /R:0 /BYTES
```

Note the `/R:0`. Robocopy on its own retries a failed file a million times; RoboSharp defaults to no retries. See [RetryOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/RetryOptions).

## Next steps

- [Progress Reporting](https://github.com/PCAssistSoftware/RoboSharp/wiki/Progress-Reporting): add a progress bar
- [RoboQueue](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboQueue): copy several folders
- [Switch Reference](https://github.com/PCAssistSoftware/RoboSharp/wiki/Switch-Reference): find the property for a switch you already know
