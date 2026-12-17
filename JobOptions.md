Switches for Robocopy job files. Found on every command as `command.JobOptions`.

Most applications do not need these. To save or load a job, use the methods in [Saving and Loading Jobs](https://github.com/PCAssistSoftware/RoboSharp/wiki/Saving-and-Loading-Jobs), which set them for you.

| Property | Switch | Description |
| --- | --- | --- |
| FilePath | `/SAVE:file` | Save the options to this job file when the command runs |
| LoadJobFilePath | `/JOB:file` | Have Robocopy read extra options from this job file |
| PreventCopyOperation | `/QUIT` | Check the options and exit without copying |

Options loaded with `LoadJobFilePath` are read by Robocopy itself, so you will not see them in the command's `CopyOptions` and other properties. To bring them into RoboSharp, use `command.MergeJobFile(JobFile.ParseJobFile(path))`.

If you set `FilePath` without `PreventCopyOperation`, the job file is saved **and** the copy runs.
