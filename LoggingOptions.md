Controls what Robocopy writes out, and any log file. Found on every command as `command.LoggingOptions`.

RoboSharp gets its events and statistics by reading Robocopy's output. Options that hide information from the log also hide it from RoboSharp.

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Source", @"D:\Backup");
command.LoggingOptions.LogPath = @"C:\Logs\backup.log";
command.LoggingOptions.VerboseOutput = true;
await command.StartAsync();
```

## Dry run

| Property | Switch | Description |
| --- | --- | --- |
| ListOnly | `/L` | List what would be done without doing it. `StartAsync_ListOnly()` sets this for one run |

## Log file

| Property | Switch | Description |
| --- | --- | --- |
| LogPath | `/LOG:file` | Write a log file, replacing any existing one |
| AppendLogPath | `/LOG+:file` | Add to an existing log file |
| UnicodeLogPath | `/UNILOG:file` | Write a Unicode log file, replacing any existing one |
| AppendUnicodeLogPath | `/UNILOG+:file` | Add to an existing Unicode log file |
| OutputToRoboSharpAndLog | `/TEE` | Send output to RoboSharp as well as the log file. On by default; without it you get no events and no statistics |
| OutputAsUnicode | `/UNICODE` | Write output as Unicode |

Use a Unicode log if file names may contain characters outside your system's code page.

## More detail

| Property | Switch | Description |
| --- | --- | --- |
| VerboseOutput | `/V` | Include skipped files. Makes progress estimates more accurate |
| ReportExtraFiles | `/X` | Report all extra files, not just those that match the selection |
| IncludeFullPathNames | `/FP` | Show full paths for files |
| IncludeSourceTimeStamps | `/TS` | Show the source file's timestamp |
| ShowEstimatedTimeOfArrival | `/ETA` | Show the estimated finish time of each file |
| PrintSizesAsBytes | `/BYTES` | Show sizes in bytes. On by default; leave it on, because RoboSharp needs it to read sizes |

## Less detail

| Property | Switch | Description | Effect on RoboSharp |
| --- | --- | --- | --- |
| NoFileList | `/NFL` | Do not list files | No file events, per-file progress or live estimates |
| NoDirectoryList | `/NDL` | Do not list folders | Folder events stop working |
| NoProgress | `/NP` | Do not show percentages | No per-file progress |
| NoJobSummary | `/NJS` | Do not write the summary | Final statistics become estimates |
| NoFileSizes | `/NS` | Do not show sizes | None. Sizes are still reported, because `/BYTES` is on |
| NoFileClasses | `/NC` | Do not show the type of each file | Files are reported as folders |
| NoJobHeader | `/NJH` | Do not write the header | None |

## Methods

| Method | Description |
| --- | --- |
| ApplyLoggingFlags(flags) | Sets the yes/no options from a `LoggingFlags` value. Options not in the value are turned **off**, except `/TEE` and `/BYTES` |
| GetLoggingActionFlags() | Gets the options as a `LoggingFlags` value |
| IsLogFileSpecified() | Whether any of the four log paths is set |
| Merge(options), Clone() | Combine with, or copy, another set of options |

To read the log from your code instead of a file, see [RoboCopyResults.LogLines](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyResults).
