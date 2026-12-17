Which files and folders are included in a job. Found on every command as `command.SelectionOptions`.

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Projects", @"D:\Backup", CopyActionFlags.CopySubdirectories);
command.SelectionOptions.ExcludedDirectories.AddRange(new[] { "bin", "obj", ".git" });
command.SelectionOptions.ExcludedFiles.Add("*.tmp");
command.SelectionOptions.ExcludeOlder = true;
command.SelectionOptions.MaxFileAge = "30";   // days
```

To choose files by name, use [CopyOptions.FileFilter](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions#source-destination-and-filter).

## By name

| Property | Switch | Description |
| --- | --- | --- |
| ExcludedFiles | `/XF` | List of file names, paths or wildcards to leave out |
| ExcludedDirectories | `/XD` | List of folder names, paths or wildcards to leave out |

Names with spaces are quoted for you. The older string properties `ExcludeFiles` and `ExcludeDirectories` still work but are obsolete.

## By comparison with the destination

By default Robocopy copies files that are new or different, and skips those that are the same.

| Property | Switch | Description |
| --- | --- | --- |
| ExcludeOlder | `/XO` | Skip files that are older than the copy in the destination |
| ExcludeNewer | `/XN` | Skip files that are newer than the copy in the destination |
| ExcludeChanged | `/XC` | Skip files with the same date but a different size |
| ExcludeLonely | `/XL` | Skip files that are not in the destination yet, so only existing files are updated |
| ExcludeExtra | `/XX` | Ignore items that are only in the destination. With `Purge` or `Mirror`, this prevents them being deleted |
| IncludeSame | `/IS` | Copy files even if they are the same |
| IncludeTweaked | `/IT` | Copy files with the same date and size but different attributes |
| IncludeModified | `/IM` | Copy files with a different change time |

`ExcludeOlder`, `ExcludeNewer` and `ExcludeChanged` together mean "never overwrite a file that differs".

## By attribute

| Property | Switch | Description |
| --- | --- | --- |
| OnlyCopyArchiveFiles | `/A` | Copy only files with the Archive attribute |
| OnlyCopyArchiveFilesAndResetArchiveFlag | `/M` | As above, then clear the attribute on the source file |
| IncludeAttributes | `/IA:flags` | Copy only files with any of these attributes |
| ExcludeAttributes | `/XA:flags` | Skip files with any of these attributes |

Letters: **R**ead-only, **A**rchive, **S**ystem, **H**idden, **C**ompressed, **N**ot content indexed, **E**ncrypted, **T**emporary, **O**ffline. Other letters throw an `ArgumentException`. You can use a `FileAttributes` value instead, with `SetIncludedAttributes` and `SetExcludedAttributes`.

## By size and date

| Property | Switch | Description |
| --- | --- | --- |
| MaxFileSize | `/MAX:n` | Skip files larger than n bytes. 0 is off |
| MinFileSize | `/MIN:n` | Skip files smaller than n bytes. 0 is off |
| MaxFileAge | `/MAXAGE:n` | Skip files older than n |
| MinFileAge | `/MINAGE:n` | Skip files newer than n |
| MaxLastAccessDate | `/MAXLAD:n` | Skip files not used since n |
| MinLastAccessDate | `/MINLAD:n` | Skip files used since n |

The last four are strings. A value below 1900 is a number of days; otherwise it is a date written `YYYYMMDD`.

## Junctions and file times

| Property | Switch | Description |
| --- | --- | --- |
| ExcludeJunctionPoints | `/XJ` | Skip junction points and symbolic links |
| ExcludeJunctionPointsForDirectories | `/XJD` | Skip them for folders only |
| ExcludeJunctionPointsForFiles | `/XJF` | Skip them for files only |
| UseFatFileTimes | `/FFT` | Allow a two-second difference in file times. Use this when copying to FAT drives or a NAS |
| CompensateForDstDifference | `/DST` | Allow a one-hour difference caused by daylight saving time |

Consider `ExcludeJunctionPoints` when backing up a user profile, where junctions can otherwise lead Robocopy round in circles.

## Methods

| Method | Description |
| --- | --- |
| AddFileExclusion(...), AddDirectoryExclusion(...) | Add to the exclusion lists |
| ApplySelectionFlags(flags) | Sets the yes/no options from a `SelectionFlags` value. Options not in the value are turned **off** |
| SetIncludedAttributes(...), SetExcludedAttributes(...) | Set attributes from a `FileAttributes` value |
| Merge(options), Clone() | Combine with, or copy, another set of options |
