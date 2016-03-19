## About File Watcher Windows Service

File Watcher Windows Service is a simple windows service file watcher application that can be configured using [XML configuration](XML%20configuration.html) files. The configuration is entered directly to the [XML configuration](XML%20configuration.html) files. You can use [XML configuration](XML%20configuration.html) files from any other File Watcher Utilities application.  

## File Watcher Windows Service start parameters

The application reads start parameters at startup. The start parameters can be used to specify how the main application behaves. To configure how the file system is monitored see [XML configuration](XML%20configuration.html).  

### Start parameters usage

FileWatcherWindowsService.exe [-a] [-b:x]  

### Command line arguments

<table class="wiki_table">

<tbody>

<tr>

<td>(default value if '-a' is not specified)</td>

<td>Synchronous execution of all started processes.</td>

</tr>

<tr>

<td>-a</td>

<td>Asynchronous execution of all started processes.</td>

</tr>

<tr>

<td>-b:x</td>

<td>Total process batch size is x (1-99). '-a' Must be specified. Limits amount of simultaneous processes run by this application.</td>

</tr>

</tbody>

</table>

## Logging

See [Log file](Log%20file.html) for more details.  

## File Watcher Windows Service installation

InstallFileWatcherWindowsService.bat can be use to install File Watcher Windows Service using SC.EXE. The service must be in located in "C:\FileWatcherWindowsService" path. FileWatcherWindowsService.config is configured for this path.