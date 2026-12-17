#### Description: 
 Read-Only interface for [RoboCopyCombinedExitStatus](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyCombinedExitStatus)

#### Implemented Interfaces:
- INotifyPropertyChanged
- ICloneable

#### Implemented By:
- [RoboCopyCombinedExitStatus](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyCombinedExitStatus)

#### Properties:

| Property Name | Property Type | Description |
| ------------- |  ------------ | ----------- |
| WasCancelled | bool | Returns AnyWasCancelled |
| AnyNoCopyNoError | bool | Atleast one RoboCopyExitStatus objects combined into this result resulted in no errors and no files/directories copied. |
| AnyWasCancelled | bool | Atleast one RoboCopyExitStatus objects combined into this result had been cancelled / exited prior to completion. |
| AllSuccessful | bool | All jobs that returned results completed without errors or warnings. Jobs that could not start are not included: see [RoboQueue](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboQueue#jobs-that-did-not-run). |
| AllSuccessful_WithWarnings | bool | No job was cancelled or had a serious error, but at least one reported something other than a clean copy: extra files, mismatches, **or files that failed to copy**. Check `ExitCode` to tell them apart. |

#### Events:
None