RoboSharp reports progress at three levels. Pick the one that matches what you want to show.

| You want to show | Use |
| --- | --- |
| Percentage of the **current file** | `OnCopyProgressChanged` |
| **Name** of the current file | `OnFileProcessed` |
| Progress of the **whole job** | A list-only run for the totals, then the progress estimator |

Events are raised on background threads. In WPF and WinForms you must switch to the UI thread before touching a control; both are shown below.

## Current file

```csharp
using RoboSharp;

using var command = new RoboCommand(@"C:\Source", @"D:\Backup", CopyActionFlags.CopySubdirectories);

command.OnFileProcessed += (sender, e) =>
{
    if (e.ProcessedFile.FileClassType == FileClassType.File)
        Console.WriteLine($"{e.ProcessedFile.FileClass}: {e.ProcessedFile.Name} ({e.ProcessedFile.Size:N0} bytes)");
};

command.OnCopyProgressChanged += (sender, e) =>
    Console.WriteLine($"  {e.CurrentFileProgress}%");

await command.StartAsync();
```

`OnFileProcessed` fires for files, folders **and** lines of Robocopy output such as the header. Check `FileClassType` to tell them apart:

| FileClassType | `Name` | `Size` |
| --- | --- | --- |
| `File` | File name, or the full path if `IncludeFullPathNames` is set | Size in bytes |
| `NewDir` | Folder path (used for new **and** existing folders) | Number of **files** in the folder, not bytes |
| `SystemMessage` | A line of Robocopy output | Not used |

Files that are skipped because they have not changed are only reported if `LoggingOptions.VerboseOutput` is on.

## The whole job

Robocopy does not know how much work there is until it has finished. The answer is to run the job twice: first list-only, which is much quicker, to get the totals, and then for real.

```csharp
using RoboSharp;

using var command = new RoboCommand(@"C:\Source", @"D:\Backup", CopyActionFlags.CopySubdirectories);

// 1. Find out how much there is to copy
var plan = await command.StartAsync_ListOnly();
if (plan is null) return;
long bytesToCopy = plan.BytesStatistic.Copied;

// 2. Watch the estimator while copying
command.OnProgressEstimatorCreated += (sender, created) =>
{
    created.ResultsEstimate.ValuesUpdated += (estimator, e) =>
    {
        if (bytesToCopy == 0) return;
        double percent = 100.0 * e.BytesStatistic.Copied / bytesToCopy;
        Console.WriteLine($"{percent:0}% - {e.FilesStatistic.Copied} files copied");
    };
};

await command.StartAsync();
```

Things to know:

- **Attach `OnProgressEstimatorCreated` before the real run, but after the list-only run.** A new estimator is created for every run, including list-only ones.
- **`ValuesUpdated` is limited to about one update every 150 ms**, so it is safe to update the UI each time.
- **The estimator counts a file when it has finished copying.** With a few very large files the overall bar moves in jumps, so show the current-file percentage next to it.
- **Compare like with like.** Files and folders are counted separately; do not add them together.
- **Divide as `double`.** `copied / total` with two `long` values is always 0 until the job finishes.

## WPF example

```csharp
using System.Windows;
using System.Windows.Controls;
using RoboSharp;

public class CopyWindow : Window
{
    private readonly ProgressBar fileProgress = new ProgressBar { Maximum = 100 };
    private readonly ProgressBar jobProgress = new ProgressBar { Maximum = 100 };
    private readonly TextBlock currentFile = new TextBlock();

    public async Task CopyAsync(string source, string destination)
    {
        using var command = new RoboCommand(source, destination, CopyActionFlags.CopySubdirectories);

        var plan = await command.StartAsync_ListOnly();
        if (plan is null) return;
        long bytesToCopy = plan.BytesStatistic.Copied;

        command.OnFileProcessed += (s, e) =>
        {
            if (e.ProcessedFile.FileClassType == FileClassType.File)
                Dispatcher.BeginInvoke(() => currentFile.Text = e.ProcessedFile.Name);
        };

        command.OnCopyProgressChanged += (s, e) =>
            Dispatcher.BeginInvoke(() => fileProgress.Value = e.CurrentFileProgress);

        command.OnProgressEstimatorCreated += (s, created) =>
            created.ResultsEstimate.ValuesUpdated += (estimator, e) =>
            {
                if (bytesToCopy == 0) return;
                double percent = 100.0 * e.BytesStatistic.Copied / bytesToCopy;
                Dispatcher.BeginInvoke(() => jobProgress.Value = percent);
            };

        await command.StartAsync();
    }
}
```

## WinForms

Use the form's `BeginInvoke` instead of the dispatcher. Everything else is the same.

```csharp
using System.Windows.Forms;
using RoboSharp;

public class CopyForm : Form
{
    private readonly ProgressBar fileProgress = new ProgressBar();

    public async Task CopyAsync(string source, string destination)
    {
        using var command = new RoboCommand(source, destination, CopyActionFlags.CopySubdirectories);

        command.OnCopyProgressChanged += (s, e) =>
            BeginInvoke((Action)(() => fileProgress.Value = (int)e.CurrentFileProgress));

        await command.StartAsync();
    }
}
```

## Options that affect progress

| Option | Effect |
| --- | --- |
| `LoggingOptions.NoProgress` | No percentages, so no useful `OnCopyProgressChanged` events |
| `LoggingOptions.NoFileList` | No file names and no percentages |
| `LoggingOptions.VerboseOutput` | Skipped files are reported too, which makes the estimator more accurate |
| `CopyOptions.MultiThreadedCopiesCount` | Robocopy changes its output and reports far fewer percentages. Leave it at 0 if you need progress; see the [FAQ](https://github.com/PCAssistSoftware/RoboSharp/wiki/FAQ#should-i-use-multi-threading-mt) |

The [IProgressEstimator](https://github.com/PCAssistSoftware/RoboSharp/wiki/IProgressEstimator) page has the full reference, and the sample app's [CommandProgressViewModel](https://github.com/PCAssistSoftware/RoboSharp/blob/dev/RoboSharp.BackupApp/ViewModels/CommandProgressViewModel.cs) is a complete WPF implementation.
