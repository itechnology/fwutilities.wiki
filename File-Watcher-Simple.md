## About File Watcher Simple

File Watcher Simple is a simple file watcher application with a grahical user interface. It allows the user to create file watchers easily without manual editing of [XML configuration](XML%20configuration.html) files. You can use [XML configuration](XML%20configuration.html) files from any other File Watcher Utilities application.  

## File Watcher Simple options

### Application

<table class="wiki_table">

<tbody>

<tr>

<td>**Select this**</td>

<td>**To do this**</td>

</tr>

<tr>

<td>Synchronous execution of all started processes</td>

<td>To run only one process at once.</td>

</tr>

<tr>

<td>Run queued process when all file watchers are stopped</td>

<td>To run all processes that are queued after stopping the file watchers.</td>

</tr>

<tr>

<td>Process batch size x</td>

<td>To limit number of simultaneously running process to x.</td>

</tr>

<tr>

<td>Start all enabled file watchers at startup</td>

<td>To start all file watchers automatically when the File Watcher Simple application is launched.</td>

</tr>

</tbody>

</table>

### Advanced

<table class="wiki_table">

<tbody>

<tr>

<td>**Select this**</td>

<td>**To do this**</td>

</tr>

<tr>

<td>Amount of log messages to display x</td>

<td>To limit amount of log messages displayed in Log messages tab to x.</td>

</tr>

</tbody>

</table>

## File Watcher properties

### General

<table class="wiki_table">

<tbody>

<tr>

<td>**Select this**</td>

<td>**To do this**</td>

</tr>

<tr>

<td>File watcher daemon name</td>

<td>To give unique name to your file watcher.</td>

</tr>

<tr>

<td>Enable daemon</td>

<td>To enable daemon so that it can be started.</td>

</tr>

<tr>

<td>Path to the directory to watch</td>

<td>To specify the directory to monitor.</td>

</tr>

<tr>

<td>Monitor subdirectories</td>

<td>To specify if the file watcher should monitor subdirectories.</td>

</tr>

<tr>

<td>Generate file system events at startup for each found file</td>

<td>To generate artificial file change event for each file in the monitored directory.</td>

</tr>

</tbody>

</table>

### File system events

<table class="wiki_table">

<tbody>

<tr>

<td>**Select this**</td>

<td>**To do this**</td>

</tr>

<tr>

<td>File or folder changed</td>

<td>To monitor file or folder change.</td>

</tr>

<tr>

<td>File or folder created</td>

<td>To monitor file or folder creation.</td>

</tr>

<tr>

<td>File or folder deleted</td>

<td>To monitor file or folder deletion.</td>

</tr>

<tr>

<td>File or folder renamed</td>

<td>To monitor file or folder renaming.</td>

</tr>

<tr>

<td>Attribute (changed event)</td>

<td>To monitor file or folder attribute change.</td>

</tr>

<tr>

<td>Creation time (changed event)</td>

<td>To monitor file or folder creation time change.</td>

</tr>

<tr>

<td>Directory name (created, deleted and renamed event)</td>

<td>To monitor directory name change.</td>

</tr>

<tr>

<td>File name (created, deleted and renamed event)</td>

<td>To monitor file name change.</td>

</tr>

<tr>

<td>Last access (changed event)</td>

<td>To monitor file or folder last access change.</td>

</tr>

<tr>

<td>Last write (changed event)</td>

<td>To monitor file or folder last write change.</td>

</tr>

<tr>

<td>Security (changed event)</td>

<td>To monitor file or folder security change.</td>

</tr>

<tr>

<td>Size (changed event)</td>

<td>To monitor file or folder size change.</td>

</tr>

</tbody>

</table>

### Filters

<table class="wiki_table">

<tbody>

<tr>

<td>**Select this**</td>

<td>**To do this**</td>

</tr>

<tr>

<td>Main file name filter string</td>

<td>To globally filter file or folder changed, created, deleted and renamed events. This is a like expression and it is applied before any regular expression filters. The filter uses the file or folder name.</td>

</tr>

<tr>

<td>File or folder changed filter</td>

<td>To filter file or folder changed type events. This is a regular expression. The filter uses the full path of the file or folder when it is filtering the values.</td>

</tr>

<tr>

<td>File or folder created filter</td>

<td>To filter file or folder created type events. This is a regular expression. The filter uses the full path of the file or folder when it is filtering the values.</td>

</tr>

<tr>

<td>File or folder deleted filter</td>

<td>To filter file or folder deleted type events. This is a regular expression. The filter uses the full path of the file or folder when it is filtering the values.</td>

</tr>

<tr>

<td>File or folder renamed filter</td>

<td>To filter file or folder renamed type events. This is a regular expression. The filter uses the full path of the file or folder when it is filtering the values.</td>

</tr>

<tr>

<td>System generated event filter</td>

<td>To filter system generated events. This is a regular expression. The filter uses the file name when it is filtering the values.</td>

</tr>

</tbody>

</table>

### Call service

<table class="wiki_table">

<tbody>

<tr>

<td>**Select this**</td>

<td>**To do this**</td>

</tr>

<tr>

<td>Call service whne file system change is detected</td>

<td>To call WCF service when file change is detected.</td>

</tr>

<tr>

<td>Stream file to service</td>

<td>To stream changed file to WCF service.</td>

</tr>

</tbody>

</table>

### Process

<table class="wiki_table">

<tbody>

<tr>

<td>**Select this**</td>

<td>**To do this**</td>

</tr>

<tr>

<td>Process executable</td>

<td>To specify process executable which is launched when a file changed detected.</td>

</tr>

<tr>

<td>Start process when file system change is detected</td>

<td>To enable process to be launched when a file change is detected.</td>

</tr>

<tr>

<td>Process verb</td>

<td>To specify a verb for the process.</td>

</tr>

<tr>

<td>Process working directory</td>

<td>To specify working directory for the process.</td>

</tr>

<tr>

<td>Process window style</td>

<td>Process window style to be used. This can be ignored by the process.</td>

</tr>

<tr>

<td>Process batch size x</td>

<td>To limit number of simultaneously running process launched by this file watcher to x.</td>

</tr>

</tbody>

</table>

### Process arguments

<table class="wiki_table">

<tbody>

<tr>

<td>**Select this**</td>

<td>**To do this**</td>

</tr>

<tr>

<td>Process arguments</td>

<td>To specify process arguments for the process.</td>

</tr>

<tr>

<td>Process arguments file name escape string</td>

<td>To specify an escape string for the file name that can be used in 'Process arguments' as a placeholder.</td>

</tr>

<tr>

<td>Use file name as argument</td>

<td>To replace string specified in 'Process arguments file name escape string' from 'Process arguments' with the file name.</td>

</tr>

<tr>

<td>Process arguments old file name escape string</td>

<td>To specify an escape string for the old file name that can be used in 'Process arguments' as a placeholder.</td>

</tr>

<tr>

<td>Use old file name as argument</td>

<td>To replace string specified in 'Process arguments file name escape string' from 'Process arguments' with the old file name.</td>

</tr>

<tr>

<td>Process arguments change type escape string</td>

<td>To specify an escape string for the change type that can be used in 'Process arguments' as a placeholder.</td>

</tr>

<tr>

<td>Use change type as argument</td>

<td>To replace string specified in 'Process arguments change type escape string' from 'Process arguments' with the change type.</td>

</tr>

</tbody>

</table>

### Process advanced

<table class="wiki_table">

<tbody>

<tr>

<td>**Select this**</td>

<td>**To do this**</td>

</tr>

<tr>

<td>Use shell execute method</td>

<td>To use shell execute method.</td>

</tr>

<tr>

<td>Create no window</td>

<td>To not to create a window. Ignored if 'Use shell execute method' is selected.</td>

</tr>

<tr>

<td>Process redirect standard output</td>

<td>To redirect process standard output to this application. Cannot be used if 'Use shell execute method' is not selected.</td>

</tr>

<tr>

<td>Process redirect standard error</td>

<td>To redirect process standard error to this application. Cannot be used if 'Use shell execute method' is not selected.</td>

</tr>

<tr>

<td>Synchronized execution of process</td>

<td>To execute this process synchronized. Blocks other processes until the process is done.</td>

</tr>

<tr>

<td>Synchronized process maximum wait time in milliseconds x</td>

<td>To specify amount of time in milliseconds to wait for the synchronized process to exit. -1 to wait infinite.</td>

</tr>

<tr>

<td>Load user profile</td>

<td>To use the specified user profile to execute the process.</td>

</tr>

<tr>

<td>Domain</td>

<td>To specify the domain.</td>

</tr>

<tr>

<td>User name</td>

<td>To specify the user. Must be empty if 'Use shell execute method' is selected.</td>

</tr>

<tr>

<td>Password</td>

<td>To specify the password. Saved as plain text. Must be empty if 'Use shell execute method' is selected.</td>

</tr>

</tbody>

</table>

### File processing

<table class="wiki_table">

<tbody>

<tr>

<td>**Select this**</td>

<td>**To do this**</td>

</tr>

<tr>

<td>Do not run the process or call the service if the file does not exist.</td>

<td>To not to call service or execute process if the changed file no longer exists.</td>

</tr>

<tr>

<td>Process or service delay in milliseconds x</td>

<td>To delay execution or service call by x milliseconds.</td>

</tr>

<tr>

<td>Test for file lock</td>

<td>To try open the changed file before handing it to process or service.</td>

</tr>

<tr>

<td>Retries (zero value for infinite) x</td>

<td>To specifity how many times the file is tried to be opened.</td>

</tr>

<tr>

<td>Preserve processes (even if retries count is reached) x</td>

<td>To preserve x processes even if the file lock retries count is met. The specified value is compared to the global process queue size shared among all file watchers. If the value is not greater than the global queue size the process is re-enqueued. Otherwise the process is removed from the queue.</td>

</tr>

<tr>

<td>The file last write time must occur milliseconds before x</td>

<td>To specify that the file last write time must occur x milliseconds before. The process will be requeued if the last write time condition is not met. This counts as a retry. Otherwise the file is tested for a file lock.</td>

</tr>

</tbody>

</table>

### File renaming

<table class="wiki_table">

<tbody>

<tr>

<td>**Select this**</td>

<td>**To do this**</td>

</tr>

<tr>

<td>Rename file before processing it</td>

<td>To try to rename file before processing it.</td>

</tr>

<tr>

<td>Rename retries x</td>

<td>To specify how many times the file is tried to be renamed.</td>

</tr>

</tbody>

</table>

### Logging and messages

<table class="wiki_table">

<tbody>

<tr>

<td>**Select this**</td>

<td>**To do this**</td>

</tr>

<tr>

<td>Log file system change</td>

<td>To log file system change.</td>

</tr>

<tr>

<td>Log process start</td>

<td>To log proces start.</td>

</tr>

<tr>

<td>Log process end</td>

<td>To log process end.</td>

</tr>

<tr>

<td>Log file system search error</td>

<td>To log errors when file watcher is searching files.</td>

</tr>

<tr>

<td>Log file system search progress</td>

<td>To log progress when file watcher is searching files.</td>

</tr>

<tr>

<td>Display file system change message</td>

<td>To display message when file system changes (File Watcher Console only).</td>

</tr>

<tr>

<td>Display file system search error message</td>

<td>To display error messages when file system is searching files (File Watcher Console only).</td>

</tr>

<tr>

<td>Display file system search progress message</td>

<td>To display progress messages when file system is searching files (File Watcher Console only).</td>

</tr>

</tbody>

</table>

### Advanced

<table class="wiki_table">

<tbody>

<tr>

<td>**Select this**</td>

<td>**To do this**</td>

</tr>

<tr>

<td>File watcher internal buffer size x</td>

<td>To set file watcher internal buffer size to x.</td>

</tr>

<tr>

<td>Display and log error messages on buffer overflow</td>

<td>To display and log error messages on buffer overflow.</td>

</tr>

</tbody>

</table>

## Logging

See [Log file](Log%20file.html) for more details.  

## File Watcher Simple installation

No installation is required to use this application.