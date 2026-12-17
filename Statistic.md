Counts for files, folders or bytes. Implements [IStatistic](https://github.com/PCAssistSoftware/RoboSharp/wiki/IStatistic), which describes the properties and events.

| Property | Meaning |
| --- | --- |
| Total | Everything Robocopy looked at |
| Copied | Copied, or would be copied in a list-only run |
| Skipped | Left alone, usually because it had not changed |
| Mismatch | A file in one place and a folder with the same name in the other |
| Failed | Could not be copied |
| Extras | In the destination but not in the source |

`NonZeroValue` is `true` if any of them is above zero.

## Display as text

```csharp
using RoboSharp;

using var command = new RoboCommand(@"C:\Source", @"D:\Backup");
var results = await command.StartAsync();
if (results is null) return;

Console.WriteLine(results.FilesStatistic);
// Total: 120, Copied: 5, Skipped: 115, Mismatch: 0, Failed: 0, Extras: 0

Console.WriteLine(results.FilesStatistic.ToString_Copied());
// Copied: 5
```

## Add up

```csharp
using RoboSharp.Results;

static Statistic Combine(RoboCopyResults first, RoboCopyResults second)
{
    var total = new Statistic(Statistic.StatType.Files);
    total.AddStatistic(first.FilesStatistic);
    total.AddStatistic(second.FilesStatistic);
    return total;
}
```

For whole sets of results, [RoboCopyResultsList](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyResultsList) is simpler.
