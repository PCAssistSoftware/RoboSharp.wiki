What to do when a file cannot be copied, for example because it is locked. Found on every command as `command.RetryOptions`.

```csharp
using RoboSharp;

var command = new RoboCommand(@"C:\Source", @"\\server\share");
command.RetryOptions.RetryCount = 3;
command.RetryOptions.RetryWaitTime = 10;   // seconds
```

| Property | Switch | Default | Description |
| --- | --- | --- | --- |
| RetryCount | `/R:n` | 0 | Number of retries for each failed file |
| RetryWaitTime | `/W:n` | 30 | Seconds to wait between retries |
| SaveToRegistry | `/REG` | false | Save these two values as Robocopy's defaults on this PC |
| WaitForSharenames | `/TBD` | false | Wait for share names to be defined |

**RoboSharp's default differs from Robocopy's.** Robocopy retries one million times, which can leave a job stuck on a locked file for a very long time. RoboSharp does not retry unless you ask.

`SaveToRegistry` affects every Robocopy command run on the PC afterwards, not only yours.

`GetRetryWaitTime()` returns the wait as a `TimeSpan`. `Merge(options)` and `Clone()` combine with, or copy, another set of options.
