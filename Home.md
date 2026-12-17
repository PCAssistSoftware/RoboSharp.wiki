![RoboSharp logo](https://raw.githubusercontent.com/PCAssistSoftware/RoboSharp/dev/robosharp.png)

# RoboSharp wiki

RoboSharp is a .NET wrapper for [Robocopy](https://learn.microsoft.com/windows-server/administration/windows-commands/robocopy), the file copier built into Windows. It exposes Robocopy's switches as properties, raises events while a copy runs, and gives you structured results at the end.

**New here? Start with [Getting Started](https://github.com/PCAssistSoftware/RoboSharp/wiki/Getting-Started).**

## Guides

| Page | What it covers |
| --- | --- |
| [Getting Started](https://github.com/PCAssistSoftware/RoboSharp/wiki/Getting-Started) | Install the package, run a copy, do a dry run |
| [Progress Reporting](https://github.com/PCAssistSoftware/RoboSharp/wiki/Progress-Reporting) | Progress for the current file and for the whole job, in WPF and WinForms |
| [Results and Errors](https://github.com/PCAssistSoftware/RoboSharp/wiki/Results-and-Errors) | Which event fires when, and how to tell whether everything was copied |
| [Saving and Loading Jobs](https://github.com/PCAssistSoftware/RoboSharp/wiki/Saving-and-Loading-Jobs) | Job files, XML, and parsing a Robocopy command line |
| [Switch Reference](https://github.com/PCAssistSoftware/RoboSharp/wiki/Switch-Reference) | Look up a Robocopy switch, find the RoboSharp property |
| [Extensions](https://github.com/PCAssistSoftware/RoboSharp/wiki/Extensions) | The RoboSharp.Extensions package |
| [FAQ](https://github.com/PCAssistSoftware/RoboSharp/wiki/FAQ) | Common questions and problems |
| Code snippets | [C#](https://github.com/PCAssistSoftware/RoboSharp/wiki/Code-Snippets-(C%23)) and [VB.NET](https://github.com/PCAssistSoftware/RoboSharp/wiki/Code-Snippets-(VB)) |

## Main classes

| Class | Purpose |
| --- | --- |
| [RoboCommand](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCommand) | A single copy, move or mirror job |
| [RoboQueue](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboQueue) | Runs several commands, in sequence or in parallel |
| [CopyOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/CopyOptions) | Source, destination, and how to copy |
| [SelectionOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/SelectionOptions) | Which files and folders to include or exclude |
| [RetryOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/RetryOptions) | What to do when a file cannot be copied |
| [LoggingOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/LoggingOptions) | Robocopy's output and log files |
| [JobOptions](https://github.com/PCAssistSoftware/RoboSharp/wiki/JobOptions) | Robocopy job file switches |
| [RoboCopyResults](https://github.com/PCAssistSoftware/RoboSharp/wiki/RoboCopyResults) | What happened, returned when the job finishes |

The sidebar lists every reference page.

## Sample applications

- [RoboSharp.BackupApp](https://github.com/PCAssistSoftware/RoboSharp/tree/dev/RoboSharp.BackupApp) is a WPF app that demonstrates most of the library.
- [Robosharp.ConsoleApp](https://github.com/PCAssistSoftware/RoboSharp/tree/dev/Robosharp.ConsoleApp) parses and runs a Robocopy command from the console.
