There are two classes with this name.

- In the **RoboSharp** package it is internal. It reads Robocopy's output and creates the [RoboCopyResults](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyResults). You cannot use it directly.
- In **RoboSharp.Extensions** (`RoboSharp.Extensions.Helpers.ResultsBuilder`) it is public, and creates the statistics, log lines and results for commands that do not run Robocopy. See [writing your own command](https://github.com/PCAssistSoftware/RoboSharp/wiki/Extensions#writing-your-own-command).

Both implement `IResultsBuilder`. `RoboCopyResults.FromResultsBuilder(builder)` turns any implementation into results.
