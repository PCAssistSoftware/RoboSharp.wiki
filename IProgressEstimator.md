## Implemented By:
- [ProgressEstimator](https://github.com/tjscience/RoboSharp/wiki/ProgressEstimator)
- [RoboQueueProgressEstimator](https://github.com/tjscience/RoboSharp/wiki/RoboQueueProgressEstimator)

## Properties:

| Property Name | Property Type | Description |
| ------------- |  ------------ | ----------- |
| DirectoriesStatistic | [IStatistic](https://github.com/tjscience/RoboSharp/wiki/IStatistic)| Estimate of current number of files processed while the job is still running. |
| FilesStatistic| [IStatistic](https://github.com/tjscience/RoboSharp/wiki/IStatistic)| Estimate of current number of files processed while the job is still running. |
| BytesStatistic| [IStatistic](https://github.com/tjscience/RoboSharp/wiki/IStatistic)| Estimate of current number of bytes processed while the job is still running. |

## Events:


This event is fired when the values of the progress estimator are updated. Default implementations will only raise the event every 150ms in order to avoid overloading the UI.


<table>
<tr>
<td><b>Name</b></td>
<td>ValuesUpdated</td>
</tr>

<tr>
<td><b>Delegate</b></td>
<td><a href="https://github.com/tjscience/RoboSharp/blob/dev/RoboSharp/Results/ProgressEstimator.cs#L133C30-L133C49">UIUpdateEventHandler</a></td>
</tr>


<tr>
<td><b>Event Object</b></td>
<td><a href="https://github.com/tjscience/RoboSharp/blob/dev/RoboSharp/EventArgObjects/IProgressEstimatorUpdateEventArgs.cs#L14">IProgressEstimatorUpdateEventArgs</a></td>
</tr>
</table>

## Methods:

* GetExitCode()
   * Parse this object's stats and return a [RoboCopyExitCodes](https://github.com/tjscience/RoboSharp/wiki/IStatistic) enum.