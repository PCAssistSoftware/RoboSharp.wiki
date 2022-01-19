#### Implemented Interfaces:
- None

#### Implemented By:
- [ProgressEstimator](https://github.com/tjscience/RoboSharp/wiki/ProgressEstimator)
- [RoboQueueProgressEstimator](https://github.com/tjscience/RoboSharp/wiki/RoboQueueProgressEstimator)

#### Properties:

| Property Name | Property Type | Description |
| ------------- |  ------------ | ----------- |
| DirectoriesStatistic | [IStatistic](https://github.com/tjscience/RoboSharp/wiki/IStatistic)| Estimate of current number of files processed while the job is still running. |
| FilesStatistic| [IStatistic](https://github.com/tjscience/RoboSharp/wiki/IStatistic)| Estimate of current number of files processed while the job is still running. |
| BytesStatistic| [IStatistic](https://github.com/tjscience/RoboSharp/wiki/IStatistic)| Estimate of current number of bytes processed while the job is still running. |

#### Events:
None

#### Methods:

* GetExitCode()
   * Parse this object's stats and return a [RoboCopyExitCodes](https://github.com/tjscience/RoboSharp/wiki/IStatistic) enum.