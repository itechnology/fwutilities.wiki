## About File Watcher Console

File Watcher Console is a simple command line file watcher application that can be configured using [XML configuration](XML%20configuration.html) files. The configuration is entered directly to the [XML configuration](XML%20configuration.html) files. You can use [XML configuration](XML%20configuration.html) files from any other File Watcher Utilities application.  

## File Watcher Console command line arguments

The application reads command line arguments from the command prompt at startup. The command line arguments can be used to specify how the main application behaves. To configure how the file system is monitored see [XML configuration](XML%20configuration.html).  

### Command line arguments usage

FileWatcherConsole.exe [-a] [-r] [-b:x] | [-e | -l | /?]  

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

<td>-r</td>

<td>Runs queued processes when application is stopping.</td>

</tr>

<tr>

<td>-b:x</td>

<td>Total process batch size is x (1-99). '-a' Must be specified. Limits amount of simultaneous processes run by this application.</td>

</tr>

<tr>

<td>-e</td>

<td>Write example XML configuration files.</td>

</tr>

<tr>

<td>-l</td>

<td>Displays license.</td>

</tr>

<tr>

<td>/?</td>

<td>Displays usage.</td>

</tr>

</tbody>

</table>

## File Watcher Console example XML configuration files

The application creates three different daemon configurations in the fwatcher.xml [XML configuration](XML%20configuration.html) file when the '-e write example configuration files' command line argument is specified. The example XML configuration sets the application to monitor the application root folder for '*.txt' file changes.  

### List of example daemons

<table class="wiki_table">

<tbody>

<tr>

<td>Default 'notepad.exe' Daemon (monitors: *.txt)</td>

<td>Starts 'notepad.exe' when file change is detected. Opens the changed '*.txt' file.</td>

</tr>

<tr>

<td>Default 'calc.exe' Daemon (monitors: *.txt)</td>

<td>Starts 'calc.exe' when file change is detected.</td>

</tr>

<tr>

<td>Default 'mspaint.exe' Daemon (monitors: *.txt)</td>

<td>Starts 'mspaint.exe' when file change is detected.</td>

</tr>

</tbody>

</table>

## Logging

See [Log file](Log%20file.html) for more details.  

## File Watcher Console installation

No installation is required to use this application.