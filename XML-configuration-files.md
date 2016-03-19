# XML configuration files

## About the XML configuration files

The application reads XML configuration files from the application root folder. The XML configuration file (fwatcher.xml) specifies how the file system is monitored and what actions are performed when there is a file system change. The XML configuration file provides many configuration options that can suit specific needs. You may configure as many file watchers (file system monitors) as is needed. Application starts a file watcher for each config table (configuration set) in the XML configuration file.  

### XML configuration files

<table class="wiki_table">

<tbody>

<tr>

<td>fwatcher.xml</td>

<td>This file contains the actual configuration information.</td>

</tr>

<tr>

<td>fwatcher.xsl</td>

<td>This file contains structure of the configuration.</td>

</tr>

</tbody>

</table>

### XML configuration file structure

### config table (the <config> tag)

<table class="wiki_table">

<tbody>

<tr>

<td>**Tag name**</td>

<td>**Description**</td>

</tr>

<tr>

<td>daemonName</td>

<td>Unique name of the file watcher.</td>

</tr>

<tr>

<td>startDaemon</td>

<td>**True | False** if to start file watcher.</td>

</tr>

<tr>

<td>displayFileSystemChange</td>

<td>**True | False** if to display file system change.</td>

</tr>

<tr>

<td>logFileSystemChange</td>

<td>**True | False** if to log file system change to log file.</td>

</tr>

<tr>

<td>logFileSystemSearchError</td>

<td>**True | False** if to log file system search error to log file.</td>

</tr>

<tr>

<td>displayFileSystemSearchError</td>

<td>**True | False** if to display file system search error.</td>

</tr>

<tr>

<td>logFileSystemSearchProgress</td>

<td>**True | False** if to log file system search process to log file.</td>

</tr>

<tr>

<td>displayFileSystemSearchProgress</td>

<td>**True | False** if to display file system search process.</td>

</tr>

<tr>

<td>path</td>

<td>Path of the directory to watch.</td>

</tr>

<tr>

<td>filter</td>

<td>File name filter string.</td>

</tr>

<tr>

<td>generateFileSystemEventsAtStartup</td>

<td>**True | False** if to generate file system events at startup.</td>

</tr>

<tr>

<td>generatedEventFileNameRegularExpressionFilter</td>

<td>Generated file system event file name regular expression filter.</td>

</tr>

<tr>

<td>changedRegularExpressionFilter</td>

<td>Changed event file name regular expression filter.</td>

</tr>

<tr>

<td>createdRegularExpressionFilter</td>

<td>Created file name regular expression filter.</td>

</tr>

<tr>

<td>deletedRegularExpressionFilter</td>

<td>Deleted event file name regular expression filter.</td>

</tr>

<tr>

<td>renamedRegularExpressionFilter</td>

<td>Renamed event file name regular expression filter.</td>

</tr>

<tr>

<td>includeSubdirectories</td>

<td>**True | False** if to monitor subdirectories.</td>

</tr>

<tr>

<td>internalBufferSize</td>

<td>File watcher internal buffer size. (The default buffer size is 8192).</td>

</tr>

<tr>

<td>subscribeToBufferErrorEvent</td>

<td>**True | False** if to subscribe to file watcher buffer error event.</td>

</tr>

<tr>

<td>subscribeToChangedEvent</td>

<td>**True | False** if to monitor file change.</td>

</tr>

<tr>

<td>subscribeToCreatedEvent</td>

<td>**True | False** if to monitor file creation.</td>

</tr>

<tr>

<td>subscribeToDeletedEvent</td>

<td>**True | False** if to monitor file deletion.</td>

</tr>

<tr>

<td>subscribeToRenamedEvent</td>

<td>**True | False** if to monitor file renaming.</td>

</tr>

<tr>

<td>notifyAttribute</td>

<td>**True | False** if to notify file of folder attribute change.</td>

</tr>

<tr>

<td>notifyCreationTime</td>

<td>**True | False** if to notify file or folder creation time change.</td>

</tr>

<tr>

<td>notifyDirectoryName</td>

<td>**True | False** if to notify directory name change.</td>

</tr>

<tr>

<td>notifyFileName</td>

<td>**True | False** if to notify file or folder name change.</td>

</tr>

<tr>

<td>notifyLastAccess</td>

<td>**True | False** if to notify file or folder last access change.</td>

</tr>

<tr>

<td>notifyLastWrite</td>

<td>**True | False** if to notify file or folder last write change.</td>

</tr>

<tr>

<td>notifySecurity</td>

<td>**True | False** if to notify security change.</td>

</tr>

<tr>

<td>notifySize</td>

<td>**True | False** if to notify file or folder size change.</td>

</tr>

<tr>

<td>startProcess</td>

<td>**True | False** if to start process when file watcher detects file system change.</td>

</tr>

<tr>

<td>logProcessStart</td>

<td>**True | False** if to log process start.</td>

</tr>

<tr>

<td>logProcessEnd</td>

<td>**True | False** if to log process end.</td>

</tr>

<tr>

<td>processFileName</td>

<td>Name of the process executable (or document). Cannot be empty.</td>

</tr>

<tr>

<td>processArguments</td>

<td>Process arguments.</td>

</tr>

<tr>

<td>processUseFileNameAsArgument</td>

<td>**True | False** if to use changed file as argument.</td>

</tr>

<tr>

<td>processArgumentsFileNameEscapeString</td>

<td>Arguments escape string for the file name.</td>

</tr>

<tr>

<td>processUseOldFileNameAsArgument</td>

<td>**True | False** if to use old file name as argument.</td>

</tr>

<tr>

<td>processArgumentsOldFileNameEscapeString</td>

<td>Arguments escape string for the old file name.</td>

</tr>

<tr>

<td>processUseChangeTypeAsArgument</td>

<td>**True | False** if to use the file system change type as argument.</td>

</tr>

<tr>

<td>processArgumentsChangeTypeEscapeString</td>

<td>Arguments escape string for the file system change type.</td>

</tr>

<tr>

<td>processVerb</td>

<td>Process verb.</td>

</tr>

<tr>

<td>processWorkingDirectory</td>

<td>Process working directory.</td>

</tr>

<tr>

<td>processUseShellExecute</td>

<td>**True | False** if to use shell execute method.</td>

</tr>

<tr>

<td>processCreateNoWindow</td>

<td>**True | False** if to create no window. Ignored if processUseShellExecute is **True**.</td>

</tr>

<tr>

<td>processWindowStyle</td>

<td>Process window style: normal | minimized | maximized | hidden. Set processShellExecute to **True**.</td>

</tr>

<tr>

<td>processSynchronizedExecution</td>

<td>**True | False** if to execute this process synchronized. Blocks other processes until the process is done.</td>

</tr>

<tr>

<td>processMaxWaitTime</td>

<td>Amount of time in milliseconds to wait for the synchronized process to exit. -1 to wait infinite.</td>

</tr>

<tr>

<td>processRedirectStandardError</td>

<td>**True | False** if to redirect process standard error to this application. Cannot be used if processUseShellExecute is **True**.</td>

</tr>

<tr>

<td>processRedirectStandardOutput</td>

<td>**True | False** if to redirect process standard output to this application. Cannot be used if processUseShellExecute is **True**.</td>

</tr>

<tr>

<td>processLoadUserProfile</td>

<td>**True | False** if to load user profile to execute process.</td>

</tr>

<tr>

<td>processDomain</td>

<td>Process user profile domain. Saved as plain text.</td>

</tr>

<tr>

<td>processUserName</td>

<td>Process user profile user name. Saved as plain text. Must be empty if processUseShellExecute is **True**.</td>

</tr>

<tr>

<td>processPassword</td>

<td>Process user profile password. Saved as plain text. Must be empty if processUseShellExecute is **True**.</td>

</tr>

<tr>

<td>processBatchSize</td>

<td>Process batch size (limits amount of simultaneous processes run by this file watcher). Zero value for no limit.</td>

</tr>

<tr>

<td>processFileMustExist</td>

<td>**True | False** to not to run the process if file does not exist.</td>

</tr>

<tr>

<td>processDelay</td>

<td>Process delay in milliseconds.</td>

</tr>

<tr>

<td>processLockFile</td>

<td>**True | False** to test for file lock.</td>

</tr>

<tr>

<td>processLockFileLastWriteDelay</td>

<td>The file last write time must occur specified amount of milliseconds before. The process will be requeued if the last write time condition is not met. This counts as a retry. Otherwise the file is tested for a file lock.</td>

</tr>

<tr>

<td>processLockFileRetries</td>

<td>File lock test retries. Zero for infinite.</td>

</tr>

<tr>

<td>processLockFileRetriesQueueLimit</td>

<td>Preserves the specified amount of processes even if the file lock retries count is met.</td>

</tr>

<tr>

<td>callService</td>

<td>**True | False** if to call a service when the file watcher detects a file system change.</td>

</tr>

<tr>

<td>tryRenameFile</td>

<td>**True | False** if to rename file before processing it.</td>

</tr>

<tr>

<td>tryRenameFileRetries</td>

<td>Rename retries.</td>

</tr>

</tbody>

</table>