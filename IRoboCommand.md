#### Implemented Interfaces:
- None

#### Implemented By:
- [RoboCommand](https://github.com/tjscience/RoboSharp/wiki/RoboCommand)
- [JobFile](https://github.com/tjscience/RoboSharp/wiki/JobFile)

#### Properties:

| Property Name | Property Type | Description |
| ------------- |  ------------ | ----------- |
| Name | string | Custom Name for the object to refer to it by - Has no effect on functionality. |

#### Events:

<table>
<thead><tr>
<td>Name</td>
<td>Event Object</td>
<td>Description</td>
</tr></thead>

<tbody>
<tr>
<td>OnFileProcessed</td>
<td>FileProcessedEventArgs</td>
<td>Occurs when a file, directory, or system message has been received from the process</td>
</tr>

<tr>
<td>OnCommandError</td>
<td>CommandErrorEventArgs</td>
<td>Occurs when an error occurs while generating the command that prevents the RoboCopy process from starting.</td>
</tr>

<tr>
<td>OnCommandCompleted</td>
<td>RoboCommandCompletedEventArgs</td>
<td>Occurs when the RoboCopy process has finished executing and results are available.</td>
</tr>

<tr>
<td>OnCopyProgressChanged</td>
<td>CopyProgressEventArgs </td>
<td>Occurs each time the current file's progress is updated</td>
</tr>

<tr>
<td>OnProgressEstimatorCreated</td>
<td>ProgressEstimatorCreatedEventArgs </td>
<td>Occurs when an [IProgressEstimator](https://github.com/tjscience/RoboSharp/wiki/IProgressEstimator) has become available for this copy operation.</td>
</tr>


<tr>
<td>TaskFaulted</td>
<td>UnhandledExceptionEventHandler </td>
<td> Occurs if the RoboCommand task is stopped due to an unhandled exception. Occurs instead of `OnCommandCompleted`</td>
</tr>



<tbody>
</table>