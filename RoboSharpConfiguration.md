Settings for how RoboSharp runs Robocopy and reads its output. Found on every command as `command.Configuration`. The defaults suit most applications.

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Source", @"D:\Backup");
command.Configuration.EnableFileLogging = true;
```

| Property | Type | Description |
| --- | --- | --- |
| RoboCopyExe | string | Path to Robocopy. Default `Robocopy.exe`, found by Windows |
| EnableFileLogging | bool | Keep every line of output in [RoboCopyResults.LogLines](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyResults). Default `false`, which keeps only the header and summary to save memory |
| StandardOutputEncoding, StandardErrorEncoding | Encoding | Encoding used to read Robocopy's output. Defaults to the system's OEM code page |
| ErrorToken | string | The word Robocopy uses for an error, such as `ERROR` |
| ErrorTokenRegex | Regex | Pattern used to find errors. Built from `ErrorToken` |
| LogParsing_... | string | The words Robocopy uses for each type of file and folder |

## Other languages

Robocopy's output is translated on some versions of Windows. RoboSharp includes the words for **English** and **German**, chosen from the current UI culture. English is used for everything else.

If errors are not detected, or files are reported with the wrong type, run Robocopy in a command prompt, see which words it prints, and set them:

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Source", @"D:\Backup");
command.Configuration.ErrorToken = "ERREUR";
command.Configuration.LogParsing_NewFile = "Nouveau fichier";
```

The words above only show the format; check them against your own Robocopy output.

| Property | English text | Meaning |
| --- | --- | --- |
| LogParsing_NewFile | `New File` | Only in the source |
| LogParsing_NewerFile | `Newer` | Source is newer than the destination |
| LogParsing_OlderFile | `Older` | Source is older than the destination |
| LogParsing_SameFile | `same` | Identical |
| LogParsing_ExtraFile | `*EXTRA File` | Only in the destination |
| LogParsing_MismatchFile | `*Mismatch` | A file in one place and a folder in the other |
| LogParsing_FailedFile | `*Failed` | Could not be copied |
| LogParsing_NewDir | `New Dir` | Folder only in the source |
| LogParsing_ExtraDir | `*EXTRA Dir` | Folder only in the destination |

Further properties cover files left out by each [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) filter. If you get a new language working, please share it in an [issue](https://github.com/PCAssistSoftware/RoboSharp/issues) so it can be built in.
