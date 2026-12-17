Combines the progress of every job in a [RoboQueue](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboQueue). Implements [IProgressEstimator](https://github.com/PCAssistSoftware/RoboSharp/wiki/IProgressEstimator), which describes its properties and events.

The queue creates one for each run. Get it from the `OnProgressEstimatorCreated` event:

```csharp
using RoboSharp;

using var queue = new RoboQueue();
// queue.AddCommand(...)

queue.OnProgressEstimatorCreated += (sender, created) =>
    created.ResultsEstimate.ValuesUpdated += (estimator, e) =>
        Console.WriteLine($"{e.FilesStatistic.Copied} files copied so far");

await queue.StartAll();
```

For a percentage, run `StartAll_ListOnly()` first and compare with its totals, as shown in [Progress Reporting](https://github.com/PCAssistSoftware/RoboSharp/wiki/Progress-Reporting#the-whole-job).
