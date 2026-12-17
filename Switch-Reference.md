Know the Robocopy switch but not the RoboSharp property? Look it up here. Follow the link for what each option does.

You can also let RoboSharp translate a whole command line for you, with `RoboCommandParser.Parse`. See [Saving and Loading Jobs](https://github.com/PCAssistSoftware/RoboSharp/wiki/Saving-and-Loading-Jobs#parse-a-command-line).

| Switch | Property | Options class |
| --- | --- | --- |
| `source` | Source | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `destination` | Destination | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `file [file ...]` | FileFilter | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/256` | TurnLongPathSupportOff | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/A` | OnlyCopyArchiveFiles | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/A+:flags` | AddAttributes | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/A-:flags` | RemoveAttributes | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/B` | EnableBackupMode | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/BYTES` | PrintSizesAsBytes | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/COMPRESS` | Compress | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/COPY:flags` | CopyFlags | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/COPYALL` | CopyAll | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/CREATE` | CreateDirectoryAndFileTree | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/DCOPY:flags` | DirectoryCopyFlags | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/DST` | CompensateForDstDifference | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/E` | CopySubdirectoriesIncludingEmpty | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/EFSRAW` | EnableEfsRawMode | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/ETA` | ShowEstimatedTimeOfArrival | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/FAT` | FatFiles | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/FFT` | UseFatFileTimes | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/FP` | IncludeFullPathNames | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/IA:flags` | IncludeAttributes | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/IM` | IncludeModified | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/IPG:n` | InterPacketGap | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/IS` | IncludeSame | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/IT` | IncludeTweaked | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/J` | UseUnbufferedIo | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/JOB:file` | LoadJobFilePath | [JobOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/JobOptions) |
| `/L` | ListOnly | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/LEV:n` | Depth | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/LOG+:file` | AppendLogPath | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/LOG:file` | LogPath | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/M` | OnlyCopyArchiveFilesAndResetArchiveFlag | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/MAX:n` | MaxFileSize | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/MAXAGE:n` | MaxFileAge | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/MAXLAD:n` | MaxLastAccessDate | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/MIN:n` | MinFileSize | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/MINAGE:n` | MinFileAge | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/MINLAD:n` | MinLastAccessDate | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/MIR` | Mirror | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/MON:n` | MonitorSourceChangesLimit | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/MOT:n` | MonitorSourceTimeLimit | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/MOV` | MoveFiles | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/MOVE` | MoveFilesAndDirectories | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/MT:n` | MultiThreadedCopiesCount | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/NC` | NoFileClasses | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/NDL` | NoDirectoryList | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/NFL` | NoFileList | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/NJH` | NoJobHeader | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/NJS` | NoJobSummary | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/NOCOPY` | RemoveFileInformation | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/NODCOPY` | DoNotCopyDirectoryInfo | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/NOOFFLOAD` | DoNotUseWindowsCopyOffload | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/NP` | NoProgress | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/NS` | NoFileSizes | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/PF` | CheckPerFile | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/PURGE` | Purge | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/QUIT` | PreventCopyOperation | [JobOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/JobOptions) |
| `/R:n` | RetryCount | [RetryOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/RetryOptions) |
| `/REG` | SaveToRegistry | [RetryOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/RetryOptions) |
| `/RH:hhmm-hhmm` | RunHours | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/S` | CopySubdirectories | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/SAVE:file` | FilePath | [JobOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/JobOptions) |
| `/SEC` | CopyFilesWithSecurity | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/SECFIX` | FixFileSecurityOnAllFiles | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/SL` | CopySymbolicLink | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/TBD` | WaitForSharenames | [RetryOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/RetryOptions) |
| `/TEE` | OutputToRoboSharpAndLog | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/TIMFIX` | FixFileTimesOnAllFiles | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/TS` | IncludeSourceTimeStamps | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/UNICODE` | OutputAsUnicode | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/UNILOG+:file` | AppendUnicodeLogPath | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/UNILOG:file` | UnicodeLogPath | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/V` | VerboseOutput | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/W:n` | RetryWaitTime | [RetryOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/RetryOptions) |
| `/X` | ReportExtraFiles | [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) |
| `/XA:flags` | ExcludeAttributes | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/XC` | ExcludeChanged | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/XD` | ExcludedDirectories | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/XF` | ExcludedFiles | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/XJ` | ExcludeJunctionPoints | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/XJD` | ExcludeJunctionPointsForDirectories | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/XJF` | ExcludeJunctionPointsForFiles | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/XL` | ExcludeLonely | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/XN` | ExcludeNewer | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/XO` | ExcludeOlder | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/XX` | ExcludeExtra | [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) |
| `/Z` | EnableRestartMode | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |
| `/ZB` | EnableRestartModeWithBackupFallback | [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) |

## Added automatically

RoboSharp always passes some switches, even if you set nothing:

| Switch | Why |
| --- | --- |
| `/COPY:DAT /DCOPY:DA` | Robocopy's own defaults, stated explicitly |
| `/R:0` | RoboSharp does not retry by default. Robocopy would retry a million times |
| `/BYTES` | Lets RoboSharp read exact sizes |
| `/TEE` | Only with a log file, so that RoboSharp still receives the output |

Use `command.CommandOptions` to see the arguments for any command.
