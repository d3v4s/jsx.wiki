# Jogger

> Package [jogger](https://github.com/d3v4s/jogger/tree/master/jogger/src/jogger)  
> File [Jogger.java](https://github.com/d3v4s/jogger/tree/master/jogger/src/jogger/Jogger.java)

Jogger is the principal class to manage the logs.  
You can extend me and create your log class. Look
[JoggerDebug](https://github.com/d3v4s/jogger/wiki/Class-JoggerDebug) and
[JoggerError](https://github.com/d3v4s/jogger/wiki/Class-JoggerError), they are
two simple example.

## Constructs
* [Jogger(String... splitLogDir)](#joggerstring-splitlogdir)
* [Jogger(String logName, String... splitLogDir)](#joggerstring-logname-string-splitlogdir)
* [Jogger(String logName, Integer maxSizeBytes, String... splitLogDir)](#joggerstring-logname-integer-maxsizebytes-string-splitlogdir)

***

### `Jogger(String... splitLogDir)`

This construct set the path to work on, divided by directory.

**Parameters:**
* **splitLogDir**, split path to work on

> Example:
> ```java
> // this set the path 'my/path/to/work'
> Jogger j = new Jogger("my", "path", "to", "work");
> ```

### `Jogger(String logName, String... splitLogDir)`

This construct set the log name and the path.

**Parameters:**
* **logName**, name for log file
* **splitLogDir**, split path to work on

> Example:
> ```java
> // set only logName and use the default log path
> Jogger j = new Jogger("log_name");
> // otherwise
> Jogger j2 = new Jogger("log_name", "my", "path", "to", "log");
> ```

### `Jogger(String logName, Integer maxSizeBytes, String... splitLogDir)`

This construct set the log name, max size of log file and the path.

**Parameters:**
* **logName**, name for log file
* **maxSizeBytes**, maximum size of log file, in bytes
* **splitLogDir**, split path to work on

> Example:
> ```java
> // set only logName and max size, use the default log path
> Jogger j = new Jogger("log_name", 1024000);
> // otherwise
> Jogger j2 = new Jogger("log_name", 1024000, "my", "path", "to", "log");
> ```

***

## Methods

* [**Static**](#static)
  * [void writeLog(String write, String logName, String... splitLogDir)](#void-writelogstring-write-string-logname-string-splitlogdir)
  * [void writeLog(String write, String logName, Integer maxSizeBytes, String... splitLogDir)](#void-writelogstring-write-string-logname-integer-maxsizebytes-string-splitlogdir)
  * [String getLogDirPath(String... splitLogDir)](#string-getlogdirpathstring-splitlogdir)
  * [File getLogFile(String logName, String... splitLogDir)](#file-getlogfilestring-logname-string-splitlogdir)
  * [File getLogFile(String logName, Integer maxSizeBytes, String... splitLogDir)](#file-getlogfilestring-logname-integer-maxsizebytes-string-splitlogdir)
  * [File getLogFileIfExists(String logName, String... splitLogDir)](#file-getlogfileifexistsstring-logname-string-splitlogdir)
  * [File getLogFileIfExists(String logName, Integer maxSizeBytes, String... splitLogDir)](#file-getlogfileifexistsstring-logname-integer-maxsizebytes-string-splitlogdir)
  * [String getLogFilePath(String logName, String... splitLogDir)](#string-getlogfilepathstring-logname-string--splitlogdir)
  * [String getLogFilePath(String logName, Integer maxSizeBytes, String... splitLogDir)](#string-getlogfilepathstring-logname-integer-maxsizebytes-string-splitlogdir)
  * [String getLogFilePathIfExists(String logName, String... splitLogDir)](#string-getlogfilepathifexistsstring-logname-string-splitlogdir)
  * [String getLogFilePathIfExists(String logName, Integer maxSizeBytes, String... splitLogDir)](#file-getlogfileifexistsstring-logname-integer-maxsizebytes-string-splitlogdir-1)

***

* [**Get and Set**](#get-and-set)
  * [String getPrefixLogFile()](#string-getprefixlogfile)
  * [void setPrefixLogFile(String prefixLogFile)](#void-setprefixlogfilestring-prefixlogfile)
  * [String getLogName()](#string-getlogname)
  * [void setLogName(String logName)](#void-setlognamestring-logname)
  * [String getFileType()](#string-getfiletype)
  * [void setFileType(String fileType)](#void-setfiletypestring-filetype)
  * [int getMaxSizeBytes(](#int-getmaxsizebytes)
  * [void setMaxSizeBytes(int maxSizeBytes)](#void-setmaxsizebytesint-maxsizebytes)
  * [boolean isLock()](#boolean-islock)
  * [void setLock(boolean lock)](#void-setlockboolean-lock)
  * [String[] getSplitLogDir()](#string-getsplitlogdir)
  * [void setSplitLogDir(String... splitLogDir)](#void-setsplitlogdirstring-splitlogdir)

* [**Log**](#log)
  * [void writeLog(String write)](#void-writelogstring-write)
  * [String getLogFilePath()](#string-getlogfilepath)
  * [File getFile()](#file-getfile)
  * [File getFileIfExists()](#file-getfileifexists)

* [**Protected**](#protected)
  * [boolean tryLock()](#boolean-trylock)
  * [void tryUnlock()](#void-tryunlock)

***

### Static

#### `void writeLog(String write, String logName, String... splitLogDir)`
> `throws LockLogException`

This method write a log.

**Parameters:**
* **write**, string to be writed
* **logName**, name for log file
* **splitLogDir**, split path to work on

**Exceptions:**
* **LockLogException**, exception raised if _Jogger-Lock_ failed

> Example:
> ```java
> Jogger.writeLog("startng log", "myapp", "my", "dir");
> ```

#### `void writeLog(String write, String logName, Integer maxSizeBytes, String... splitLogDir)`
> `throws LockLogException`

This method write a log.

**Parameters:**
* **write**, string to be writed
* **logName**, name for log file
* **maxSizeBytes**, maximum size of log file, in bytes
* **splitLogDir**, split path to work on

**Exceptions:**
* **LockLogException**, exception raised if _Jogger-Lock_ failed

> Example:
> ```java
> Jogger.writeLog("startng log", "myapp", 1024000 "my", "dir");
> ```

#### `String getLogDirPath(String... splitLogDir)`

This method get the path of log directory, by directory list passed.

**Return:**  
Return the string of the path formatted for OS.  
The path start with the current working directory,
and append to it the folder 'log' with the directory list passed

**Parameters:**
* **splitLogDir**, split path

> Example:
> ```java
> String path = Jogger.getLogDirPath("my", "dir", "log");
> ```

#### `File getLogFile(String logName, String... splitLogDir)`
> `throws LockLogException`

This method get a log file.

**Return:**  
Return the log file to work on.

**Parameters:**
* **logName**, name of log file
* **splitLogDir**, split path to search the log file

**Exceptions:**
* **LockLogException**, exception raised if _Jogger-Lock_ failed

> Example:
> ```java
> File file = Jogger.getLogFile("myapp", "my", "dir", "log");
> ```

#### `File getLogFile(String logName, Integer maxSizeBytes, String... splitLogDir)`
> `throws LockLogException`

This method get a log file.

**Return:**  
Return the log file to work on.

**Parameters:**
* **logName**, name of log file
* **maxSizeBytes**, maximum size of log file, in bytes
* **splitLogDir**, split path to search the log file

**Exceptions:**
* **LockLogException**, exception raised if _Jogger-Lock_ failed

> Example:
> ```java
> File file = Jogger.getLogFile("myapp", 1024000, "my", "dir", "log");
> ```

#### `File getLogFileIfExists(String logName, String... splitLogDir)`
> `throws LockLogException`

This method get a log file if it exists.

**Return:**  
If exists return the log file to work on, null otherwise.

**Parameters:**
* **logName**, name of log file
* **splitLogDir**, split path to search the log file

**Exceptions:**
* **LockLogException**, exception raised if _Jogger-Lock_ failed

> Example:
> ```java
> File file = Jogger.getLogFileIfExists("myapp", "my", "dir", "log");
> ```

#### `File getLogFileIfExists(String logName, Integer maxSizeBytes, String... splitLogDir)`
> `throws LockLogException`

This method get a log file if it exists.

**Return:**  
If exists return the log file to work on, null otherwise.

**Parameters:**
* **logName**, name of log file
* **maxSizeBytes**, maximum size of log file, in bytes
* **splitLogDir**, split path to search the log file

**Exceptions:**
* **LockLogException**, exception raised if _Jogger-Lock_ failed

> Example:
> ```java
> File file = Jogger.getLogFileIfExists("myapp", 1024000, "my", "dir", "log");
> ```

#### `String getLogFilePath(String logName, String...  splitLogDir)`
> `throws LockLogException`

This method get the path of log file.

**Return:**  
Return the path of log file to work on.

**Parameters:**
* **logName**, name of log file
* **splitLogDir**, split path to search the log file

**Exceptions:**
* **LockLogException**, exception raised if _Jogger-Lock_ failed

> Example:
> ```java
> String path = Jogger.getLogFilePath("myapp", "my", "dir", "log");
> ```

#### `String getLogFilePath(String logName, Integer maxSizeBytes, String... splitLogDir)`
> `throws LockLogException`

This method get the path of log file.

**Return:**  
Return the path of log file to work on.


**Parameters:**
* **logName**, name of log file
* **maxSizeBytes**, maximum size of log file, in bytes
* **splitLogDir**, split path to search the log file

**Exceptions:**
* **LockLogException**, exception raised if _Jogger-Lock_ failed

> Example:
> ```java
> String path = Jogger.getLogFilePath("myapp", 1024000, "my", "dir", "log");
> ```

#### `String getLogFilePathIfExists(String logName, String... splitLogDir)`
> `throws LockLogException`

This method get the path of log file if it exists.

**Return:**  
If exists return the path of log file to work on, null otherwise.

**Parameters:**
* **logName**, name of log file
* **splitLogDir**, split path to search the log file

**Exceptions:**
* **LockLogException**, exception raised if _Jogger-Lock_ failed

> Example:
> ```java
> File file = Jogger.getLogFile("myapp", "my", "dir", "log");
> ```

#### `File getLogFileIfExists(String logName, Integer maxSizeBytes, String... splitLogDir)`
> `throws LockLogException`

This method get the path of log file if it exists.

**Return:**  
If exists return the path of log file to work on, null otherwise.

**Parameters:**
* **logName**, name of log file
* **maxSizeBytes**, maximum size of log file, in bytes
* **splitLogDir**, split path to search the log file

**Exceptions:**
* **LockLogException**, exception raised if _Jogger-Lock_ failed

> Example:
> ```java
> File file = Jogger.getLogFile("myapp", 1024000, "my", "dir", "log");
> ```

***

### Get and Set

#### `String getPrefixLogFile()`

This method get the prefix for log file name.
> Default *"log\_"*

**Return:**  
Return the prefix for log file name.

> Example:
> ```java
> Jogger jogger = new Jogger();
> String string = jogger.getPrefixLogFile();
> ```

#### `void setPrefixLogFile(String prefixLogFile)`

This method set the prefix for log file name.

**Parameters:**
* **prefixLogFile**, prefix for log file name

> Example:
> ```java
> Jogger jogger = new Jogger();
> jogger.setPrefixLogFile("mylog_");
> ```

#### `String getLogName()`

This method get the log name.
> Default _"jogger"_

**Return:**  
Return the log name.

> Example:
> ```java
> Jogger jogger = new Jogger();
> String string = jogger.getLogName();
> ```

#### `void setLogName(String logName)`

This method set the log name.

**Parameters:**
* **logName**, log name

> Example:
> ```java
> Jogger jogger = new Jogger();
> jogger.setLogName("myapp");
> ```

#### `String getFileType()`
> Default _".log"_

This method get the log file type.

**Return:**  
Return the log file type.

> Example:
> ```java
> Jogger jogger = new Jogger();
> String string = jogger.getFileType();
> ```

#### `void setFileType(String fileType)`

This method set the log file type.

**Parameters:**
* **fileType**, log file type

> Example:
> ```java
> Jogger jogger = new Jogger();
> jogger.setFileType(".log");
> ```

#### `int getMaxSizeBytes()`

This method get the maximum size for log file.
> Default _51200_

**Return:**  
Return the maximum size, in bytes, for log file.

> Example:
> ```java
> Jogger jogger = new Jogger();
> int maxSize = jogger.getMaxSizeBytes();
> ```

#### `void setMaxSizeBytes(int maxSizeBytes)`

This method set the maximum size for log file.

**Parameters:**
* **maxSizeBytes**, maximum size, in bytes, for log file

> Example:
> ```java
> Jogger jogger = new Jogger();
> jogger.setMaxSizeBytes(1024000);
> ```

#### `boolean isLock()`

This method check if the _Jogger-Lock_ is active.  
Read [Jogger-Lock](https://github.com/d3v4s/jogger/wiki/Jogger-Lock).
> Default _false_

**Return:**  
Return true if _Jogger-Lock_ is active, false otherwise.

> Example:
> ```java
> Jogger jogger = new Jogger();
> jogger.setLock(true);
> if (jogger.isLock()) {
>	//your code
> }
> ```

#### `void setLock(boolean lock)`

This method can enable or disable _Jogger-Lock_.
Read [Jogger-Lock](https://github.com/d3v4s/jogger/wiki/Jogger-Lock).

**Parameters:**
* **lock**, true for active it, false otherwise

> Example:
> ```java
> Jogger jogger = new Jogger();
> jogger.setLock(true);
> ```

#### `String[] getSplitLogDir()`

This method get the split path of log directory.
> Default _{"jogger"}_

**Return:**  
Return the split path of log directory.

> Example:
> ```java
> Jogger jogger = new Jogger();
> String[] splitPath = jogger.getSplitLogDir();
> ```

#### `void setSplitLogDir(String... splitLogDir)`

This method get the split path of log directory.

**Parameters:**
* **splitLogDir**, split path to log directory

> Example:
> ```java
> Jogger jogger = new Jogger();
> jogger.setSplitLogDir("my", "log", "dir");
> ```

***

### Log

#### `void writeLog(String write)`
> `throws LockLogException`

This method write the string passed, on the log.  
Implement _Jogger-Lock_. For more info [Jogger-Lock](https://github.com/d3v4s/jogger/wiki/Jogger-Lock).


**Parameters:**
* **write**, string to be writer on log file

**Exceptions:**
* **LockLogException**, exception raised if _Jogger-Lock_ failed

> Example:
> ```java
> Jogger jogger = new Jogger();
> jogger.writeLog("YEEEEEAAAAHH!!!");
> ```

#### `String getLogFilePath()`
> `throws LogFileException`

This method get the path of log file to work on.

**Return:**  
Return the string with the path of log file to work on.

**Exceptions:**
* **LogFileException**, exception raised if an error is return while working on the log file

> Example:
> ```java
> Jogger jogger = new Jogger();
> String logFilePath = jogger.getLogFilePath();
> ```

#### `File getFile()`
> `throws LogFileException`

This method get the log file to work on.

**Return:**  
Return the log file to work on.

**Exceptions:**
* **LogFileException**, exception raised if an error is return while working on the log file

> Example:
> ```java
> Jogger jogger = new Jogger();
> File logFile = jogger.getFile();
> ```

#### `File getFileIfExists()`
> `throws LogFileException`

This method get the log file to work on, only if it exists.

**Return:**  
If the log file exists return it, otherwise return null.

**Exceptions:**
* **LogFileException**, exception raised if an error is return while working on the log file

> Example:
> ```java
> Jogger jogger = new Jogger();
> File logFile = jogger.getFileIfExists();
> ```

***

### Protected

#### `boolean tryLock()`
> `throws LockLogException`

This method is used to implement _Jogger-Lock_.  
It check if _Jogger-Lock_ is enable,
then in this case try to lock the file using the class `java.util.concurrent.locks.ReentrantLock`.
For more info [Jogger-Lock](https://github.com/d3v4s/jogger/wiki/Jogger-Lock).

**Return:**  
Return true if _Jogger-Lock_ is disable or the lock is successful, false otherwise.

**Exceptions:**
* **LockLogException**, exception raised if the timeout for the lock expires

#### `void tryUnlock()`

This method is used to implement _Jogger-Lock_.  
It check if _Jogger-Lock_ is enable,
then in this case unlock the file using the class `java.util.concurrent.locks.ReentrantLock`.
For more info [Jogger-Lock](https://github.com/d3v4s/jogger/wiki/Jogger-Lock).

***
