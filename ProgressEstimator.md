## Purpose:
This object can be used to report live results of a robocopy operation to a user interface. Note that the final results may differ depending on the logging options used. (If skipped files are not written to the log, the estimator will be unaware of them and the estimator will have a different value than the final tally reported by robocopy).

## Typical Usage 

- Methods would be used for custom implementations, see [RoboMover](https://github.com/PCAssistSoftware/RoboSharp/blob/dev/RoboSharp.Extensions/RoboMover.cs)

- UI Usage would be used based on the IProgressEstimator interface, see [IProgressEstimator](https://github.com/PCAssistSoftware/RoboSharp/wiki/IProgressEstimator/)

## Implemented Interfaces:
- [IProgressEstimator](https://github.com/PCAssistSoftware/RoboSharp/wiki/IProgressEstimator)
- [IResults](https://github.com/PCAssistSoftware/RoboSharp/wiki/IResults)



## Properties:

<table>
<thead>
<tr>
<th>Property Name</th>
<th>Property Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>

<tr>
<td>Name</td>
<td>string </td>
<td>Custom Name for the object to refer to it by - Has no effect on functionality.</td>
</tr>

<tr>
<td>DirectoriesStatistic</td>
<td><a href="https://github.com/PCAssistSoftware/RoboSharp/wiki/IStatistic">IStatistic</a></td>
<td>Estimate of current number of directories processed while the job is still running.</td>
</tr>

<tr>
<td>FilesStatistic</td>
<td><a href="https://github.com/PCAssistSoftware/RoboSharp/wiki/IStatistic">IStatistic</a></td>
<td>Estimate of current number of files processed while the job is still running.</td>
</tr>

<tr>
<td>BytesStatistic</td>
<td><a href="https://github.com/PCAssistSoftware/RoboSharp/wiki/IStatistic">IStatistic</a></td>
<td>Estimate of current number of bytes processed while the job is still running.</td>
</tr>
</tbody>
</table>

## Events:

<table>
<thead><tr>
<td>Name</td>
<td>Event Object</td>
<td>Delegate</td>
<td>Description</td>
</tr></thead>
<tr>
<td>ValuesUpdated</td>
<td><a href="https://github.com/PCAssistSoftware/RoboSharp/blob/dev/RoboSharp/EventArgObjects/IProgressEstimatorUpdateEventArgs.cs#L14">IProgressEstimatorUpdateEventArgs</a></td>

<td><a href="https://github.com/PCAssistSoftware/RoboSharp/blob/dev/RoboSharp/Results/ProgressEstimator.cs#L133C30-L133C49">UIUpdateEventHandler</a></td>
<td>This event is fired when the values of the progress estimator are updated. Default implementations will only raise the event every 150ms in order to avoid overloading the UI.</td>
</tr>
</table>

## Methods:

The methods on this object are primarily for use with implementations of IRoboCopy so they can report their activity, not for consumers to use when interacting with a UI.

<table>
<thead><tr>
<td>Name</td>
<td>Description</td>
</tr></thead>

<tr>
<td class="mName">GetExitCode</td>
<td class="mDescrip">Calculate a 'RoboCopyExitCodes' enum based off the currently reported statistics</td>
</tr>

<tr>
<td class="mName">GetResults</td>
<td class="mDescrip">Transform the progress estimator into a 'RoboCopyResults' object. Calls FinalizeResults()</td>
</tr>

<tr>
<td class="mName">FinalizeResults</td>
<td class="mDescrip">Tabulate the final results, killing the worker task that is used for UI updating, and performs one last update to the UI via the ValuesUpdated event.</td>
</tr>

<tr>
<td class="mName">AddDir</td>
<td class="mDescrip">Adds a ProcessedFileInfo object that represents a directory to the statistics.</td>
</tr>


<tr>
<td class="mName">AddDirCopied</td>
<td class="mDescrip">Adds a ProcessedFileInfo object that represents a COPIED directory to the statistics.</td>
</tr>

<tr>
<td class="mName">AddDirSkipped</td>
<td class="mDescrip">Adds a ProcessedFileInfo object that represents a SKIPPED directory to the statistics.</td>
</tr>

<tr>
<td class="mName">ProcessPreviousFile</td>
<td class="mDescrip">Performs final processing of the previously added file if needed.</td>
</tr>

<tr>
<td class="mName">AddFile</td>
<td class="mDescrip">Adds a ProcessedFileInfo object that represents a file to the statistics.</td>
</tr>

<tr>
<td class="mName">SetCopyOpStarted</td>
<td class="mDescrip">Sets flag indicating that the last file added via AddFile has begun its copy operation. This flag is proccessed when a subsequent file is added to mark the previous one as skipped or completed.</td>
</tr>

<tr>
<td class="mName">AddFileCopied</td>
<td class="mDescrip">Adds a file to the statistics and marks it as COPIED</td>
</tr>

<tr>
<td class="mName">AddFileFailed</td>
<td class="mDescrip">Adds a file to the statistics and marks it as FAILED</td>
</tr>

<tr>
<td class="mName">AddFileSkipped</td>
<td class="mDescrip">Adds a file to the statistics and marks it as SKIPPED</td>
</tr>

<tr>
<td class="mName">AddFileMisMatch</td>
<td class="mDescrip">Adds a file to the statistics and marks it as MISMATCH</td>
</tr>

<tr>
<td class="mName">AddFileExtra</td>
<td class="mDescrip">Adds a file to the statistics and marks it as EXTRA</td>
</tr>

</table>
