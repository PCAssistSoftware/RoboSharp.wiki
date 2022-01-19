#### Description:
Interface to provide Read-Only access to a [RoboCopyResultsList](https://github.com/tjscience/RoboSharp/wiki/RoboCopyResultsList).

#### Implemented Interfaces:
- IEnumerable<[RoboCopyResults](https://github.com/tjscience/RoboSharp/wiki/RoboCopyResults)>
- ICloneable

#### Implemented By:
- [RoboCopyResultsList](https://github.com/tjscience/RoboSharp/wiki/RoboCopyResultsList)

#### Properties:

| Property Name | Property Type | Description |
| ------------- |  ------------ | ----------- |
| DirectoriesStatistic | [IStatistic](https://github.com/tjscience/RoboSharp/wiki/IStatistic) | Sum of all DirectoryStatistics objects |
| FilesStatistic | [IStatistic](https://github.com/tjscience/RoboSharp/wiki/IStatistic) | Sum of all ByteStatistics objects |
| BytesStatistic | [IStatistic](https://github.com/tjscience/RoboSharp/wiki/IStatistic) | Sum of all FileStatistics objects |
| SpeedStatistic | [ISpeedStatistic](https://github.com/tjscience/RoboSharp/wiki/ISpeedStatistic) | Average of all SpeedStatistics objects. |
| Status | [IRoboCopyCombinedExitStatus](https://github.com/tjscience/RoboSharp/wiki/IRoboCopyCombinedExitStatus) | Sum of all RoboCopyExitStatus objects |
| Count | int | Number of items in the List |

#### Events:
None

#### Methods:
| Method Name | Return Type | Description |
| ------------- |  ------------ | ----------- |
| GetSpeedStatistics |  ISpeedStatistic[] | Get a snapshot of the FilesStatistic objects from this list.|
| GetStatuses|  RoboCopyExitStatus[] | Get a snapshot of the FilesStatistic objects from this list.|
| GetFilesStatistics|  IStatistic[] | Get a snapshot of the FilesStatistic objects from this list.|
| GetDirectoriesStatistics|  IStatistic[] | Get a snapshot of the DirectoriesStatistic objects from this list.|
| GetByteStatistics|  IStatistic[] | Get a snapshot of the ByteStatistics objects from this list.|