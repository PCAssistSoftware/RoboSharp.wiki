A list of [RoboCopyResults](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyResults) that keeps combined totals up to date. Use it to add up jobs you run yourself. A [RoboQueue](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboQueue) does the same for you.

```csharp
using RoboSharp;
using RoboSharp.Results;

var history = new RoboCopyResultsList();

foreach (string folder in new[] { "Documents", "Pictures" })
{
    using var command = new RoboCommand($@"C:\{folder}", $@"D:\Backup\{folder}");
    var results = await command.StartAsync();
    if (results != null) history.Add(results);
}

Console.WriteLine($"Files copied:  {history.FilesStatistic.Copied}");
Console.WriteLine($"Bytes copied:  {history.BytesStatistic.Copied:N0}");
Console.WriteLine($"Average speed: {history.SpeedStatistic.MegaBytesPerMin:N0} MB/min");
Console.WriteLine($"Any stopped:   {history.Status.AnyWasCancelled}");
```

It implements `IList<RoboCopyResults>`, so `Add`, `Remove`, `Clear` and the rest work as usual, and `INotifyCollectionChanged` for data binding. The combined properties and methods are described on the [IRoboCopyResultsList](https://github.com/PCAssistSoftware/RoboSharp/wiki/IRoboCopyResultsList) page.
