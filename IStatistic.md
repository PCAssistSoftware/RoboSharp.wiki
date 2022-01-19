# IStatistic

#### Implemented Interfaces:
- INotifyPropertyChanged
- ICloneable

#### Properties:

| Property Name | Property Type | Description |
| ------------- |  ------------ | ----------- |
| Name | string | Custom Name for the object to refer to it by - Has no effect on functionality. |
| Type | Statistic.StatType | Defines the Type of Statistic object: Directories, Files or Bytes. |
| Total |  long | Total number of items robocopy has handled - for Bytes this is total size of all items |
| Copied |  long | Total number of robocopy has copied to the destination - for Bytes this is total size of all items copied |
| Skipped |  long | Total number of items robocopy has Skipped - for Bytes this is total size of all items Skipped |
| Mismatch |  long | Needs clarification from RoboCopy Docs |
| Failed |  long | Total that failed to copy or move - for Bytes this is total size of all items that failed |
| Extras |  long | Total Extra that exist in the Destination (but are missing from the Source) - for Bytes this is total size of all Extra items |

#### Events:

| Event Name | EventArgs Type | Description |
| ------------- |  ------------ | ----------- |
| PropertyChanged | StatChangedEventArg | Occurs when one or more property values changes. |
| OnTotalChanged | StatChangedEventArg | Occurs when the TOTAL property is updated. |
| OnCopiedChanged | StatChangedEventArg | Occurs when the COPIED property is updated. |
| OnSkippedChanged | StatChangedEventArg | Occurs when the SKIPPED property is updated. |
| OnMisMatchChanged | StatChangedEventArg | Occurs when the MISMATCH property is updated. |
| OnFailedChanged | StatChangedEventArg | Occurs when the FAILED property is updated. |
| OnExtrasChanged | StatChangedEventArg | Occurs when the EXTRAS property is updated. |


***


# StatChangedEventArg 

- Derived from PropertyChangedEventArgs

| Property Name | Property Type | Description |
| ------------- |  ------------ | ----------- |
| PropertyName |  string | Part of PropertyChangedEventArgs - Describes the property name that has been changed. <br/>If more than one item has been changed, this will be string.Empty ( "" ) |
| Sender |  IStatistic | IStatistic reference to the sender for easier consumption |
| StatType |  Statistic.StatType | StatType of the sender |
| OldValue |  long | Previous Value <br/>- If PropertyName == string.Empty, this will be the previous value of Total <br/>- If PropertyName = "Name" this will be 0.|
| NewValue |  long | New Value <br/>- If PropertyName == string.Empty, this will be the current value of Total <br/>- If PropertyName = "Name" this will be 0. |
| Difference|  long | Result of NewValue - OldValue |
