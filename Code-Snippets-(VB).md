Short examples to copy and adapt. The same examples are available in [C#](https://github.com/PCAssistSoftware/RoboSharp/wiki/Code-Snippets-(C%23)).

Put these in an `Async` method. For event handlers use `Async Sub`; otherwise use `Async Function ... As Task`.

## Copy a folder

```vb
Imports RoboSharp

Using command As New RoboCommand("C:\Source", "D:\Backup", CopyActionFlags.CopySubdirectoriesIncludingEmpty)
    AddHandler command.OnCommandError, Sub(s, e) Console.WriteLine($"Could not start: {e.Error}")

    Dim results = Await command.StartAsync()
    If results IsNot Nothing Then
        Console.WriteLine($"{results.FilesStatistic.Copied} files copied, {results.FilesStatistic.Failed} failed")
    End If
End Using
```

## Mirror a folder, with a preview

```vb
Imports RoboSharp

Using command As New RoboCommand("C:\Source", "D:\Backup", CopyActionFlags.Mirror)
    Dim preview = Await command.StartAsync_ListOnly()
    If preview Is Nothing Then Return

    Console.WriteLine($"This will copy {preview.FilesStatistic.Copied} files and delete {preview.FilesStatistic.Extras}. Continue? (y/n)")
    If Console.ReadLine() = "y" Then Await command.StartAsync()
End Using
```

## Exclude files and folders

```vb
Imports RoboSharp

Dim command As New RoboCommand("C:\Projects", "D:\Backup", CopyActionFlags.CopySubdirectories)
command.SelectionOptions.ExcludedFiles.AddRange({"*.tmp", "my file.txt"})
command.SelectionOptions.ExcludedDirectories.AddRange({"bin", "obj"})
```

## Copy only certain files

```vb
Imports RoboSharp

Dim command As New RoboCommand("C:\Source", "D:\Backup", CopyActionFlags.CopySubdirectories)
command.CopyOptions.AddFileFilter("*.jpg", "*.png")
```

## Move files older than 30 days

```vb
Imports RoboSharp

Using command As New RoboCommand("C:\Logs", "D:\Archive", CopyActionFlags.MoveFiles Or CopyActionFlags.CopySubdirectories)
    command.SelectionOptions.MinFileAge = "30"
    Await command.StartAsync()
End Using
```

## Write a log file

```vb
Imports RoboSharp

Using command As New RoboCommand("C:\Source", "D:\Backup")
    command.LoggingOptions.LogPath = "C:\Logs\backup.log"
    command.LoggingOptions.VerboseOutput = True
    Await command.StartAsync()
End Using
```

## Show progress in a WinForms app

```vb
Imports System.Windows.Forms
Imports RoboSharp
Imports RoboSharp.Interfaces

Public Class CopyForm
    Inherits Form

    Private ReadOnly fileProgress As New ProgressBar()
    Private ReadOnly currentFile As New Label()

    Public Async Function CopyAsync(source As String, destination As String) As Task
        Using command As New RoboCommand(source, destination, CopyActionFlags.CopySubdirectories)
            AddHandler command.OnFileProcessed, AddressOf Command_OnFileProcessed
            AddHandler command.OnCopyProgressChanged, AddressOf Command_OnCopyProgressChanged
            Await command.StartAsync()
        End Using
    End Function

    Private Sub Command_OnFileProcessed(sender As IRoboCommand, e As FileProcessedEventArgs)
        If e.ProcessedFile.FileClassType <> FileClassType.File Then Return
        BeginInvoke(Sub() currentFile.Text = e.ProcessedFile.Name)
    End Sub

    Private Sub Command_OnCopyProgressChanged(sender As IRoboCommand, e As CopyProgressEventArgs)
        BeginInvoke(Sub() fileProgress.Value = CInt(e.CurrentFileProgress))
    End Sub
End Class
```

Events are raised on background threads, so `BeginInvoke` is needed before changing a control. In WPF use `Dispatcher.BeginInvoke`. For the progress of a whole job, see [Progress Reporting](https://github.com/PCAssistSoftware/RoboSharp/wiki/Progress-Reporting#the-whole-job).

## Run several jobs

```vb
Imports RoboSharp

Using queue As New RoboQueue("Backup", maxConcurrentJobs:=2)
    queue.AddCommand(New RoboCommand("C:\Documents", "D:\Backup\Documents", "Documents", CopyActionFlags.CopySubdirectories))
    queue.AddCommand(New RoboCommand("C:\Pictures", "D:\Backup\Pictures", "Pictures", CopyActionFlags.CopySubdirectories))

    Dim results = Await queue.StartAll()
    Console.WriteLine($"{results.FilesStatistic.Copied} files copied in {results.TimeSpan}")
End Using
```

## Add up results from separate jobs

```vb
Imports RoboSharp
Imports RoboSharp.Results

Dim history As New RoboCopyResultsList()

For Each folder In {"Documents", "Pictures"}
    Using command As New RoboCommand($"C:\{folder}", $"D:\Backup\{folder}")
        Dim results = Await command.StartAsync()
        If results IsNot Nothing Then history.Add(results)
    End Using
Next

Console.WriteLine($"Total files: {history.FilesStatistic.Total}")
Console.WriteLine($"Total bytes: {history.BytesStatistic.Total:N0}")
Console.WriteLine($"Average speed: {history.SpeedStatistic.MegaBytesPerMin:N0} MB/min")
```

## Save a job and load it again

```vb
Imports RoboSharp

Dim command As New RoboCommand("C:\Source", "D:\Backup", "Nightly", CopyActionFlags.Mirror)
Await command.SaveAsJobFile("C:\Jobs\Nightly.rcj", IncludeSource:=True, IncludeDestination:=True)

Using loaded = RoboCommand.LoadFromJobFile("C:\Jobs\Nightly.rcj")
    Await loaded.StartAsync()
End Using
```

## Run an existing Robocopy command

```vb
Imports RoboSharp

Dim command = RoboCommandParser.Parse("robocopy C:\Source D:\Backup *.pdf /E /XO /R:2 /W:5")
Await command.StartAsync()
```
