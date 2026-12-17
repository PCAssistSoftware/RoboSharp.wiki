There are three ways to turn saved settings into a command.

| Format | Best for | Class |
| --- | --- | --- |
| Robocopy job file (`.RCJ`) | Sharing a job with `robocopy.exe` itself | `RoboCommand`, [JobFile](https://github.com/PCAssistSoftware/RoboSharp/wiki/JobFile) |
| XML | Saving a list of jobs in your own application | `RoboCommandXmlSerializer` |
| Command line | Reusing commands from scripts, or letting users type one | `RoboCommandParser` |

## Robocopy job files

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Source", @"D:\Backup", "Nightly", CopyActionFlags.CopySubdirectories);

// Save. Use a full path, and the file name must end with .RCJ
await command.SaveAsJobFile(@"C:\Jobs\Nightly.rcj", IncludeSource: true, IncludeDestination: true);

// Load
RoboCommand loaded = RoboCommand.LoadFromJobFile(@"C:\Jobs\Nightly.rcj");

// Load without throwing if the file is not valid
if (RoboCommand.TryLoadFromJobFile(@"C:\Jobs\Nightly.rcj", out RoboCommand job))
    await job.StartAsync();
```

- **The source and destination are left out unless you ask for them.** This lets you keep one set of options and apply it to different folders.
- If the path is not valid, `SaveAsJobFile` does not throw. It raises `OnCommandError`.
- Robocopy itself writes the file, so this only works on Windows. RoboSharp then adds the job's `Name` as a comment, which Robocopy ignores.

Run the same job without RoboSharp using `robocopy /JOB:C:\Jobs\Nightly.rcj`.

### Use a job file as a template

`MergeJobFile` adds the options from a job file to an existing command:

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Photos", @"D:\Backup\Photos");
command.MergeJobFile(JobFile.ParseJobFile(@"C:\Jobs\StandardOptions.rcj"));
await command.StartAsync();
```

Options switched on in either place stay on. Numbers take the larger value, and lists such as exclusions are combined.

## XML

`RoboCommandXmlSerializer` saves any number of commands in one file, including their source and destination.

```csharp
using RoboSharp;

using var queue = new RoboQueue();
queue.AddCommand(new RoboCommand(@"C:\Documents", @"D:\Backup\Documents", "Documents", CopyActionFlags.CopySubdirectories));
queue.AddCommand(new RoboCommand(@"C:\Pictures", @"D:\Backup\Pictures", "Pictures", CopyActionFlags.CopySubdirectories));

var serializer = new RoboCommandXmlSerializer();
serializer.Serialize(queue, @"C:\Jobs\Backup.xml");

using var restored = new RoboQueue(serializer.Deserialize(@"C:\Jobs\Backup.xml"), "Restored");
await restored.StartAll();
```

`JobFileSerializer` has the same methods but uses a folder of `.RCJ` files, one per command. It does **not** save the source or destination, so use XML if you need those.

## Parse a command line

```csharp
using RoboSharp;
using RoboSharp.Interfaces;

IRoboCommand command = RoboCommandParser.Parse(@"robocopy ""C:\Source"" ""D:\Backup"" *.pdf /E /XO /R:2 /W:5");

// Options only, with no source or destination
IRoboCommand options = RoboCommandParser.ParseOptions("/MIR /XJ");

// Without exceptions, for text typed by a user
if (RoboCommandParser.TryParse(@"robocopy C:\Source D:\Backup /E", out IRoboCommand parsed))
    await parsed.StartAsync();
```

Going the other way, `command.CommandOptions` gives you the arguments for any command.
