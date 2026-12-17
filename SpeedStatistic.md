The average speed of a copy, as reported by Robocopy. Implements [ISpeedStatistic](https://github.com/PCAssistSoftware/RoboSharp/wiki/ISpeedStatistic).

| Member | Type | Description |
| --- | --- | --- |
| BytesPerSec | decimal | Bytes per second |
| MegaBytesPerMin | decimal | Megabytes per minute |
| GetBytesPerSecond() | string | For example `1048576 Bytes/sec` |
| GetMegaBytesPerMin() | string | For example `60 MegaBytes/min` |

Robocopy does not report a speed if nothing was copied or the job was stopped. The value may then be zero or `null`, so use `results.SpeedStatistic?.BytesPerSec`.

To average several jobs, see [AverageSpeedStatistic](https://github.com/PCAssistSoftware/RoboSharp/wiki/AverageSpeedStatistic).
