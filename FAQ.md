Before reporting a problem, check that you are using the [latest version](https://www.nuget.org/packages/RoboSharp). It may already be fixed.

## Copying

### Only the files in the top folder are copied

Robocopy does not copy subfolders unless you tell it to. Set `CopyOptions.CopySubdirectories` (`/S`) or `CopyOptions.CopySubdirectoriesIncludingEmpty` (`/E`). This also applies to moves: `MoveFilesAndDirectories` on its own only moves the top folder's files.

### Does `Start()` wait for the copy to finish?

No. `Start()` returns a `Task` straight away. Use `await command.StartAsync()` to wait and get the results.

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Source", @"D:\Backup");
var results = await command.StartAsync();
// the copy has finished here, and any log file is closed
```

### How do I copy a single file?

Robocopy works on folders, so use the folder as the source and the file name as a filter:

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Source", @"D:\Backup");
command.CopyOptions.AddFileFilter("report.pdf");
await command.StartAsync();
```

To copy a list of files from different folders, or rename them on the way, see `BatchCommand` in [Extensions](https://github.com/PCAssistSoftware/RoboSharp/wiki/Extensions#batchcommand).

### Should I use multi-threading (`/MT`)?

Usually not. `CopyOptions.MultiThreadedCopiesCount` makes Robocopy change the format and order of its output, which RoboSharp reads to report progress. You will get far fewer progress updates, and reported statistics have been affected in the past. Leave it at 0 and run several jobs at once with [RoboQueue](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboQueue) instead.

### My job hangs, or retries forever

Check `RetryOptions`. RoboSharp's default is no retries, but a job file or a parsed command can set a high count. Also check `CopyOptions.RunHours`, `MonitorSourceChangesLimit` and `MonitorSourceTimeLimit`: with any of these, Robocopy is expected to keep running.

### Moving from the root of a drive reports "Access is denied"

With `MoveFilesAndDirectories` (`/MOVE`), Robocopy tries to delete the source folder after moving everything in it. If the source is the root of a drive, such as a FAT32 USB stick, it cannot be deleted and Robocopy reports an error, even though the files were moved. You can ignore that one error. Exclude the system folders as well, or Robocopy may try to move them:

```csharp
using System.IO;
using RoboSharp;

var command = new RoboCommand(@"E:\", @"E:\Backup");
command.CopyOptions.CopySubdirectoriesIncludingEmpty = true;
command.CopyOptions.MoveFilesAndDirectories = true;
command.SelectionOptions.ExcludedDirectories.AddRange(
    new[] { @"E:\Backup", "System Volume Information", "$RECYCLE.BIN" });

command.OnError += (sender, e) =>
{
    bool harmless = e.ErrorCode == 5
        && e.Error.Contains("Deleting Source Directory")   // English Windows
        && Path.GetPathRoot(e.ErrorPath) == e.ErrorPath;

    if (!harmless) Console.WriteLine($"{e.ErrorPath}: {e.ErrorDescription}");
};
```

## Permissions

### Some switches only work as administrator

Copying security information (`CopyAll`, `CopyFilesWithSecurity`, or `S`, `O` or `U` in `CopyFlags`) and backup mode (`EnableBackupMode`) need elevated rights. Robocopy runs with the same rights as your application, so your application has to be elevated:

- **Desktop apps:** set `requestedExecutionLevel` to `requireAdministrator` in `app.manifest`.
- **Services and web apps:** run under an account that has the necessary rights on both folders.

### Can I use different credentials?

Yes. All the start methods accept a domain, user name and password:

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Source", @"\\server\share");
string password = Environment.GetEnvironmentVariable("BACKUP_PASSWORD");
await command.StartAsync("DOMAIN", "backupuser", password);
```

This works on .NET Framework and on .NET 6 or later. Applications that end up using the .NET Standard build get a `PlatformNotSupportedException`.

## Events and results

### `StartAsync` returned null

The copy could not start. Handle `OnCommandError` to find out why; it is usually a missing source folder. See [Results and Errors](https://github.com/PCAssistSoftware/RoboSharp/wiki/Results-and-Errors).

### How do I show a progress bar for the whole job?

Run the job list-only first to get the totals. See [Progress Reporting](https://github.com/PCAssistSoftware/RoboSharp/wiki/Progress-Reporting#the-whole-job).

### `OnCopyProgressChanged` never fires

Check that you attached the handler before starting, and that `LoggingOptions.NoProgress` is off. Nothing is reported if there was nothing to copy.

### I get a cross-thread exception when I update a control

Events are raised on background threads. Use `Dispatcher.BeginInvoke` in WPF or `BeginInvoke` in WinForms. See [Progress Reporting](https://github.com/PCAssistSoftware/RoboSharp/wiki/Progress-Reporting#wpf-example).

### `TaskFaulted` is raised or `Start` throws a `Win32Exception`

Robocopy itself could not be started, usually because `Configuration.RoboCopyExe` points to the wrong place. Since 1.6.5 the real error is reported this way. Earlier versions left the command marked as running forever, and could crash the application later.

### `Successful` is true but some files were not copied

`Status.Successful` only becomes false for serious errors. Check `RoboCopyErrors` or the exit code as well: see [Results and Errors](https://github.com/PCAssistSoftware/RoboSharp/wiki/Results-and-Errors#do-not-rely-on-successful-alone).

### `LogLines` does not list my files

To save memory, only Robocopy's header and summary are kept. Set `command.Configuration.EnableFileLogging = true` before starting to keep every line.

## Stopping

### Robocopy keeps running after my application closes

Dispose the command when your application closes, for example in `FormClosing`. `Dispose` stops Robocopy as long as `StopIfDisposing` is `true`, which is the default. The exception is a job with `RunHours` set: that is left running, so call `Stop()` first.

### `await` never returns after I dispose a command

Fixed in 1.6.5: disposing a running command now stops Robocopy and finishes the task. `IsCancelled` is `true`, and `OnCommandCompleted` is not raised.

In earlier versions the task never completes. Call `Stop()`, await the task, and then dispose.

If your application is killed or crashes, no cleanup code runs and Robocopy carries on. To cover that case, put your process in a Windows [job object](https://learn.microsoft.com/windows/win32/procthread/job-objects) that ends its child processes.

### Can I reuse a command?

Yes, once it has finished. Starting it while it is running throws an `InvalidOperationException`, and starting it after `Dispose` throws an `ObjectDisposedException`.

## Platforms and languages

### Does it work on Linux or macOS?

`RoboCommand` does not, because it runs `robocopy.exe`. [RoboSharp.Extensions](https://github.com/PCAssistSoftware/RoboSharp/wiki/Extensions#robocommandportable) has `RoboCommandPortable`, which does the copying in .NET.

### Does it work with non-English Windows?

RoboSharp reads Robocopy's output, which is translated on some versions of Windows. English and German are built in. For other languages, set the matching words in [RoboSharpConfiguration](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboSharpConfiguration#other-languages).
