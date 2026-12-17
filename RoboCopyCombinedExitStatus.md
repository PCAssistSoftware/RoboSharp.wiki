The exit statuses of several jobs combined. It extends [RoboCopyExitStatus](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyExitStatus) and implements [IRoboCopyCombinedExitStatus](https://github.com/PCAssistSoftware/RoboSharp/wiki/IRoboCopyCombinedExitStatus), which lists its properties.

You normally get one from [RoboCopyResultsList.Status](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyResultsList) or the results of a [RoboQueue](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboQueue), rather than creating it.

`ExitCode` contains every flag set by any of the jobs. If one job returned 1 and another returned 2, the combined code is 3.

| Method | Description |
| --- | --- |
| CombineStatus(status) | Adds one status, or a collection of them |
| CombineStatuses(statuses) | Static. Creates a combined status from a collection |
| Reset() | Clears the combined values |
| Clone() | Creates a copy |

A job that could not start has no status, so it does not affect the combined value. See [Results and Errors](https://github.com/PCAssistSoftware/RoboSharp/wiki/Results-and-Errors#queues).
