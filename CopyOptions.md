Source, destination, and how files are copied or moved. Found on every command as `command.CopyOptions`.

```csharp
using RoboSharp;

var command = new RoboCommand();
command.CopyOptions.Source = @"C:\Source";
command.CopyOptions.Destination = @"D:\Backup";
command.CopyOptions.CopySubdirectoriesIncludingEmpty = true;
command.CopyOptions.AddFileFilter("*.docx", "*.xlsx");
```

## Source, destination and filter

| Property | Type | Description |
| --- | --- | --- |
| Source | string | Folder to copy from |
| Destination | string | Folder to copy to |
| FileFilter | IEnumerable&lt;string&gt; | File names to copy. Wildcards `*` and `?` are allowed. Everything is copied if this is not set |

## What to do

> **Warning:** `Purge` and `Mirror` delete files from the destination. `MoveFiles` and `MoveFilesAndDirectories` delete them from the source. Try these with `StartAsync_ListOnly()` first.

| Property | Switch | Description |
| --- | --- | --- |
| CopySubdirectories | `/S` | Copy subfolders, except empty ones |
| CopySubdirectoriesIncludingEmpty | `/E` | Copy subfolders, including empty ones |
| Depth | `/LEV:n` | Copy only the top n levels. 0 means no limit |
| Purge | `/PURGE` | Delete files and folders from the destination that are not in the source |
| Mirror | `/MIR` | Make the destination match the source. The same as `/E` plus `/PURGE` |
| MoveFiles | `/MOV` | Move files: delete them from the source after copying |
| MoveFilesAndDirectories | `/MOVE` | Move files and folders. Combine with one of the subfolder options to include subfolders |
| CreateDirectoryAndFileTree | `/CREATE` | Create the folders and zero-length files only |

## Copy mode

| Property | Switch | Description |
| --- | --- | --- |
| EnableRestartMode | `/Z` | Restartable: an interrupted file continues where it stopped. Slower |
| EnableBackupMode | `/B` | Backup mode, which can read files you do not have permission for. Needs administrator rights |
| EnableRestartModeWithBackupFallback | `/ZB` | Restartable mode, switching to backup mode if access is denied |
| UseUnbufferedIo | `/J` | Unbuffered I/O. Recommended for very large files |
| EnableEfsRawMode | `/EFSRAW` | Copy encrypted files without decrypting them |
| Compress | `/COMPRESS` | Ask for network compression. Ignored unless `CopyOptions.CanEnableCompression` is true, see below |
| MultiThreadedCopiesCount | `/MT:n` | Copy with n threads, 1 to 128. 0 is off. Limits progress reporting, see the [FAQ](https://github.com/PCAssistSoftware/RoboSharp/wiki/FAQ#should-i-use-multi-threading-mt) |
| InterPacketGap | `/IPG:n` | Wait n milliseconds between packets, to leave bandwidth free on slow lines |
| CopySymbolicLink | `/SL` | Copy symbolic links as links, not the files they point to |
| DoNotUseWindowsCopyOffload | `/NOOFFLOAD` | Do not use the Windows copy offload feature |
| TurnLongPathSupportOff | `/256` | Turn off support for paths longer than 256 characters |
| FatFiles | `/FAT` | Create destination files with 8.3 names |

## File information

| Property | Switch | Description |
| --- | --- | --- |
| CopyFlags | `/COPY:flags` | What to copy for each file. Default `DAT` |
| DirectoryCopyFlags | `/DCOPY:flags` | What to copy for each folder. Default `DA` |
| CopyFilesWithSecurity | `/SEC` | Also copy permissions. The same as `/COPY:DATS` |
| CopyAll | `/COPYALL` | Copy everything. The same as `/COPY:DATSOU` |
| RemoveFileInformation | `/NOCOPY` | Copy no file information. Useful with `Purge` |
| DoNotCopyDirectoryInfo | `/NODCOPY` | Copy no folder information |
| FixFileSecurityOnAllFiles | `/SECFIX` | Fix permissions on all files, even skipped ones |
| FixFileTimesOnAllFiles | `/TIMFIX` | Fix times on all files, even skipped ones |
| AddAttributes | `/A+:flags` | Attributes to add to copied files, such as `RA` |
| RemoveAttributes | `/A-:flags` | Attributes to remove from copied files |

Letters for `CopyFlags`: **D**ata, **A**ttributes, **T**imestamps, **S**ecurity (permissions), **O**wner, a**U**diting, and **X** to skip alternate data streams. Copying S, O or U needs [administrator rights](https://github.com/PCAssistSoftware/RoboSharp/wiki/FAQ#some-switches-only-work-as-administrator).

Letters for `DirectoryCopyFlags`: **D**ata, **A**ttributes, **T**imestamps, **E**xtended attributes, and **X** to skip alternate data streams.

Folder timestamps are not copied by default. To keep them, use `DirectoryCopyFlags = "DAT"`.

## Scheduling and monitoring

| Property | Switch | Description |
| --- | --- | --- |
| RunHours | `/RH:hhmm-hhmm` | Only start copies between these times, for example `2200-0600`. Text in the wrong format is ignored without an error |
| CheckPerFile | `/PF` | Check `RunHours` before every file instead of every pass |
| MonitorSourceChangesLimit | `/MON:n` | Keep running, and copy again after more than n changes |
| MonitorSourceTimeLimit | `/MOT:n` | Keep running, and copy again after n minutes if anything changed |

A job using the monitor options does not finish until you call `Stop()`. Robocopy also stays active outside `RunHours`, and disposing such a command does not stop it.

## Methods

| Method | Description |
| --- | --- |
| AddFileFilter(...) | Adds to `FileFilter` |
| ApplyActionFlags(flags) | Sets the main options from a `CopyActionFlags` value. Options not in the value are turned **off** |
| GetCopyActionFlags() | Gets the main options as a `CopyActionFlags` value |
| SetAddAttributes(...), SetRemoveAttributes(...) | Set attributes from a `FileAttributes` value |
| IsRunHoursStringValid(text) | Static. Checks a `RunHours` value before you use it |
| TestCompressionFlag() | Static. Finds out whether this PC's Robocopy supports `/COMPRESS` |
| Merge(options), Clone() | Combine with, or copy, another set of options |

### Network compression

Older versions of Robocopy reject `/COMPRESS`, so RoboSharp leaves it out until you confirm it works:

```csharp
using RoboSharp;

await CopyOptions.TestCompressionFlag();   // once, when your application starts

var command = new RoboCommand(@"C:\Source", @"\\server\share");
command.CopyOptions.Compress = true;       // only used if the test passed
```
