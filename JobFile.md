`JobFile` represents a Robocopy job file (`.RCJ`): a text file containing saved Robocopy options. It implements [IRoboCommand](https://github.com/PCAssistSoftware/RoboSharp/wiki/IRoboCommand), so a loaded job file can be started directly.

```csharp
using RoboSharp;

// Load
JobFile job = JobFile.ParseJobFile(@"C:\Jobs\Nightly.rcj");

// Change
job.CopyOptions.Destination = @"E:\Backup";

// Save. The source and destination are not saved unless you ask
await job.Save(@"C:\Jobs\NightlyToE.rcj", IncludeSource: true, IncludeDestination: true);
```

For a comparison with XML and command lines, see [Saving and Loading Jobs](https://github.com/PCAssistSoftware/RoboSharp/wiki/Saving-and-Loading-Jobs).

## Properties

| Property | Type | Description |
| --- | --- | --- |
| FilePath | string | Where `Save()` writes the file |
| Name | string | Name of the job, stored in the file as a comment |
| CopyOptions, SelectionOptions, RetryOptions, LoggingOptions | | The saved options |
| NoSourceDirectory, NoDestinationDirectory | bool | The file does not specify a source or destination |

Constants for file dialogs and searches: `JOBFILE_Extension` (`.RCJ`), `JOBFILE_SearchPattern` (`*.RCJ`) and `JOBFILE_DialogFilter`.

## Methods

| Method | Description |
| --- | --- |
| ParseJobFile(...) | Static. Reads a path, `FileInfo`, `StreamReader` or lines of text |
| TryParseJobFile(...) | Static. As above, but returns `false` instead of throwing |
| Save() | Saves to `FilePath`, including the source and destination |
| Save(path, IncludeSource, IncludeDestination) | Saves to a new path. Source and destination are left out by default |
| Clone() | Creates a copy |

The path must be a full path ending in `.RCJ`.
