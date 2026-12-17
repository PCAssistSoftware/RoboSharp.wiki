**RoboSharp.Extensions** is a separate package with commands that go beyond `robocopy.exe`, and the building blocks to write your own.

```
dotnet add package RoboSharp.Extensions
```

| Class | Use it to |
| --- | --- |
| `RoboMover` | Move files within a drive quickly, without copying them |
| `BatchCommand` | Copy a list of individual files, each to its own destination |
| `RoboCommandPortable` | Copy without `robocopy.exe`, including on other platforms |
| `AbstractIRoboCommand` | Write your own command |

They all implement [IRoboCommand](https://github.com/PCAssistSoftware/RoboSharp/wiki/IRoboCommand), so the events and results are the same as for [RoboCommand](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCommand), and they can be added to a [RoboQueue](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboQueue).

## RoboMover

Robocopy moves a file by copying it and then deleting the original, even when both folders are on the same drive. `RoboMover` uses a normal file move instead, which is close to instant.

```csharp
using RoboSharp;
using RoboSharp.Extensions;

var mover = new RoboMover(@"D:\Incoming", @"D:\Archive",
    CopyActionFlags.MoveFilesAndDirectories | CopyActionFlags.CopySubdirectoriesIncludingEmpty);

var results = await mover.StartAsync();
```

- It only takes over for moves where the source and destination have the same root. Anything else, including `Mirror`, runs as a normal `RoboCommand`.
- Set `RoboMoverOptions.QuickMove = true` to move whole folders at once when they do not exist in the destination, rather than file by file.
- To convert an existing command, use `new RoboMover(command)`.

## BatchCommand

Copies specific files, each with its own destination path, so files can come from different folders and be renamed.

```csharp
using RoboSharp.Extensions;

using var batch = new BatchCommand();
batch.AddCopier(@"C:\Reports\January.pdf", @"D:\Backup\2026-01.pdf");
batch.AddCopier(@"C:\Photos\Holiday.jpg", @"D:\Backup\Holiday.jpg");

var results = await batch.StartAsync();
```

`SelectionOptions` is ignored because you choose the files yourself. `JobOptions` is not supported.

## RoboCommandPortable

A managed version of Robocopy's behaviour. It does not start `robocopy.exe`, so it can be used on other platforms. It needs .NET 8 or later.

```csharp
using RoboSharp;
using RoboSharp.Extensions;
using RoboSharp.Interfaces;

IRoboCommandFactory factory = RoboCommandPortableFactory.GetStreamedCopierFactory();
IRoboCommand command = factory.GetRoboCommand("/data/source", "/data/backup", CopyActionFlags.CopySubdirectories);

var results = await command.StartAsync();
```

The copying itself is done by an `IFileCopier`. Two are included:

| Factory | Platform | How it copies |
| --- | --- | --- |
| `StreamedCopierFactory` | Any | .NET streams |
| `CopyFileExFactory` (in `RoboSharp.Extensions.Windows`) | Windows | The Windows `CopyFileEx` function |

Implement `IFileCopierFactory` to supply your own.

## Writing your own command

Derive from `AbstractIRoboCommand` in `RoboSharp.Extensions.Helpers`. It provides the properties, events and the `StartAsync` methods; you write `Start`, `Stop` and `Dispose`. These helpers do much of the remaining work:

| Helper | Purpose |
| --- | --- |
| `PairEvaluator` | Decides whether each file or folder should be copied, based on the command's options |
| `ResultsBuilder` | Collects statistics and builds the `RoboCopyResults` |
| `FilePair`, `DirectoryPair` | A source and destination that belong together |
| Extension methods in `RoboSharp.Extensions.Options` | Test a file against individual `CopyOptions` and `SelectionOptions` |

[RoboMover.cs](https://github.com/PCAssistSoftware/RoboSharp/blob/dev/RoboSharp.Extensions/RoboMover.cs) and [BatchCommand.cs](https://github.com/PCAssistSoftware/RoboSharp/blob/dev/RoboSharp.Extensions/BatchCommand.cs) are good examples to follow. `RoboSharp.Extensions.Mocks` contains mock commands and copiers for unit tests.
