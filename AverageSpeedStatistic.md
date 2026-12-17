The average of several [SpeedStatistic](https://github.com/PCAssistSoftware/RoboSharp/wiki/SpeedStatistic) objects. [RoboCopyResultsList](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyResultsList) and [RoboQueue](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboQueue) create it for you and expose it as `SpeedStatistic`.

```csharp
using RoboSharp.Results;

static AverageSpeedStatistic AverageSpeed(RoboCopyResults first, RoboCopyResults second)
{
    var average = new AverageSpeedStatistic();
    average.Average(first.SpeedStatistic);
    average.Average(second.SpeedStatistic);
    return average;
}
```

It has the same properties as `SpeedStatistic`, plus `Reset()` to start again.
