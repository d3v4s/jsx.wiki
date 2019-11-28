# JSX

> Package [jsx](https://github.com/d3v4s/jsx/tree/master/jsx/src/jsx)  
> File [JSX.java](https://github.com/d3v4s/jsx/tree/master/jsx/src/jsx/JSX.java)

JSX is the principal class to manage the XML file.  

## Constructs
* [JSX()](#jsx-1)
* [JSX(String filePath)](#jsxstring-filepath)
* [JSX(Document document)](#jsxdocument-document)

***

### `JSX()`

This is a simple construct.

> Example:
> ```java
> JSX jsx = new JSX();
> ```

### `JSX(String filePath)`
> `throws JSXLockException`

This construct set the file path of XML document to be load.

**Parameters:**
* **filePath**, path to XML file

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> ```

### `JSX(Document document)`

This construct set the XML document to work on.

**Parameters:**
* **document**, XML document. Class `org.w3c.dom.Document`

> Example:
> ```java
> Document doc = JSX.createDocument("path/to/file.xml");
> JSX jsx = new JSX(doc);
> ```

***

## Methods

* [**Static**](#static)
  * [Document createDocument(String pathFile](#document-createdocumentstring-pathfile)
  * [Document createDocument(String pathFile, boolean validating, boolean namespaceAware, boolean featValidation, boolean featNamespaces, boolean featLoadDTDGramm, boolean featLoadExtDTD)](#document-createdocumentstring-pathfile-boolean-validating-boolean-namespaceaware-boolean-featvalidation-boolean-featnamespaces-boolean-featloaddtdgramm-boolean-featloadextdtd)
  * [int getGreatId(Set<String> idSet)](#int-getgreatidset-string-idset)
  * [void removeBlankLines(Document document)](#void-removeblanklinesdocument-document)

***

* [**Get and Set**](#get-and-set)
  * [String getFilePath()](#string-getfilepath)
  * [void setFilePath(String filePath)](#void-setfilepathstring-filepath)
  * [Document getDocument()](#document-getdocument)
  * [void setDocument(Document document)](#void-setdocumentdocument-document)
  * [boolean isLock()](#boolean-islock)
  * [void setLock(boolean lock)](#void-setlockboolean-lock)
  * [int getIndentAmount()](#int-getgreatid-set-string-idset)
  * [void setIndentAmount(int indentAmount) ](#void-setindentamountint-indentamount)
  * [boolean isAutoFlush()](#boolean-isautoflush)
  * [void setAutoFlush(boolean autoFlush)](#void-setautoflushboolean-autoflush)
  * [boolean isValidating()](#boolean-isvalidating)
  * [void setValidating(boolean validating)](#void-setvalidatingboolean-validating)
  * [boolean isNamespaceAware()](#boolean-isnamespaceaware)
  * [void setNamespaceAware(boolean namespaceAware)](#void-setnamespaceawareboolean-namespaceaware)
  * [boolean isFeatValidation()](#boolean-isfeatvalidation)
  * [void setFeatValidation(boolean featValidation)](#void-setfeatvalidationboolean-featvalidation)
  * [boolean isLock()](#boolean-islock)
  * [void setLock(boolean lock)](#void-setlockboolean-lock)
  * [boolean isFeatNamespaces()](#boolean-isfeatnamespaces)
  * [void setFeatNamespaces(boolean featNamespaces)](#void-setfeatnamespacesboolean-featnamespaces)
  * [boolean isFeatLoadDTDGramm()](#boolean-isfeatloaddtdgramm)
  * [void setFeatLoadDTDGramm(boolean featLoadDTDGramm)](#void-setfeatloaddtdgrammboolean-featloaddtdgramm)
  * [boolean isFeatLoadExtDTD()](#boolean-isfeatloaddtdgramm)
  * [void setFeatLoadExtDTD(boolean featLoadExtDTD)](#void-setfeatloadextdtdboolean-featloadextdtd)
  * [ReentrantLock getReentrantLock()](#reentrantlock-getreentrantlock)
  

* [**Writer**](#writer)

* [**Reader**](#reader)

***

### Static

#### `Document createDocument(String pathFile)`
> `throws XMLException`

This method write a log.

**Return:**  
Return an object `org.w3c.dom.Document` that rapresents the XML file.  

**Parameters:**
* **pathFile**, path to XML file

**Exceptions:**
* **XMLException**, exception thrown the document creation return a error.

> Example:
> ```java
> Document doc = JSX.createDocument("path/to/file.xml");
> ```

#### `Document createDocument(String pathFile, boolean validating, boolean namespaceAware, boolean featValidation, boolean featNamespaces, boolean featLoadDTDGramm, boolean featLoadExtDTD)`
> `throws XMLException`

This method write a log.

**Return:**  
Return an object `org.w3c.dom.Document` that rapresents the XML file.  

**Parameters:**
* **pathFile**, path to XML file
* **validating**, activate validating
* **namespaceAware**, activate namespace aware
* **featValidation**, activate feature validation
* **featNamespaces**, activate feature namespaces
* **featLoadDTDGramm**, activate feature load DTD gramm
* **featLoadExtDTD**, activate feature load ext DTD

**Exceptions:**
* **XMLException**, exception thrown the document creation return a error.

> Example:
> ```java
> Document doc = JSX.createDocument("path/to/file.xml", false, false, false, false, false, false);
> ```

#### `int getGreatId(Set<String> idSet)`
> `throws XMLException`

This method get the great Integer id.

**Return:**  
Return the great Integer id

**Parameters:**
* **idSet**, set of id

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> HashMap<String, Node> mapElement = jsx.getMapIdElement("my-element");
> Set<String> idSet = mapElement.keySet();
> int greatId = Jogger.getGreatId(idSet);
> ```

#### `void removeBlankLines(Document document)`
> `throws JSXException`

This method remove the blank lines on XML document.

**Parameters:**
* **document**, XML document. Class `org.w3c.dom.Document`

**Exceptions:**
* **JSXException**, exception thrown if the operation return a error.

> Example:
> ```java
> Document doc = JSX.createDocument("path/to/file.xml");
> JSX.removeBlankLines(doc);
> ```

***

### Get and Set

#### `String getFilePath()`

This method get the path of XML file.
> Default _null_

**Return:**  
Return the path of XML file.

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> String path = jsx.getFilePath();
> ```

#### `void setFilePath(String filePath)`

This method set the path of XML file.

**Parameters:**
* **filePath**, path of XML file

> Example:
> ```java
> JSX jsx = new JSX();
> jsx.setFilePath("path/to/file.xml");
> ```

#### `Document getDocument()`

This method get the XML document.
> Default _null_

**Return:**  
Return the XML document. Class `org.w3c.dom.Document`

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> String path = jsx.getFilePath();
> ```

#### `void setDocument(Document document)`

This method set the the XML document.  

**Parameters:**
* **document**, XML document. Class `org.w3c.dom.Document`

> Example:
> ```java
> JSX jsx = new JSX();
> Document doc = JSX.getDocument("path/to/file.xml");
> jsx.setDocument(doc);
> ```

#### `boolean isLock()`

This method check if the _JSX-Lock_ is active.
Read [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).
> Default _false_

**Return:**  
Return true if _JSX-Lock_ is active, false otherwise.

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> if (jsx.isLock()) {
>	//your code
> }
> ```

#### `void setLock(boolean lock)`

This method can enable or disable _JSX-Lock_.  
Read [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **lock**, true for active it, false otherwise

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.setLock(true);
> ```

#### `int getIndentAmount()`

This method get the number of sapces for the indent.
> Default _4_

**Return:**  
Return the number of sapces for the indent.

> Example:
> ```java
> JSX jogger = new JSX("path/to/file.xml");
> int indAmnt = jsx.getIndentAmount();
> ```

#### `void setIndentAmount(int indentAmount)`

This method set the number of sapces for the indent.

**Parameters:**
* **indentAmount**, number of sapces for the indent

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.setIndentAmount(8);
> ```

#### `boolean isAutoFlush()`

This method check if the _autoflush_ is active.
> Default _false_

**Return:**  
Return true if _autoflush_ is active, false otherwise.

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> if (jsx.isAutoFlush()) {
>	//your code
> }
> ```

#### `void setAutoFlush(boolean autoFlush)`

This method can enable or disable _autoflush_.

**Parameters:**
* **autoFlush**, true for active it, false otherwise

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.setAutoFlush(true);
> ```

#### `boolean isValidating()`

This method check if the validating is active.
For `javax.xml.parsers.DocumentBuilderFactory` object.
> Default _false_

**Return:**  
Return true if the validating is active, false otherwise.

> Example:
> ```java
> JSX jogger = new JSX("path/to/file.xml");
> if (jsx.isValidating()) {
>	//your code
> }
> ```

#### `void setValidating(boolean validating)`

This method can enable or disable the validation of XML file.  
It passed at `setValidating(validating)` method of `javax.xml.parsers.DocumentBuilderFactory` object.

**Parameters:**
* **validating**, true for active it, false otherwise

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.setValidating(true);
> ```

#### `boolean isNamespaceAware()`

This method check if the namespace aware is active.
For `javax.xml.parsers.DocumentBuilderFactory` object.
> Default _false_

**Return:**  
Return true if namespace aware is active, false otherwise.

> Example:
> ```java
> JSX jogger = new JSX("path/to/file.xml");
> if (jsx.isNamespaceAware()) {
>	//your code
> }
> ```

#### `void setNamespaceAware(boolean namespaceAware)`

This method can enable or disable the namespace aware.  
It passed at `setNamespaceAware(namespaceAware)` method of `javax.xml.parsers.DocumentBuilderFactory` object.

**Parameters:**
* **namespaceAware**, true for active it, false otherwise

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.setNamespaceAware(true);
> ```

#### `boolean isFeatValidation()`

This method check if the feature validation is active.
For `javax.xml.parsers.DocumentBuilderFactory` object.
> Default _false_

**Return:**  
Return true if the feature validation is active, false otherwise.

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> if (jsx.isFeatValidation()) {
>	//your code
> }
> ```

#### `void setFeatValidation(boolean featValidation)`

This method can enable or disable the feature validation.  
Feature _http://xml.org/sax/features/validation_ used for `javax.xml.parsers.DocumentBuilderFactory` object.

**Parameters:**
* **featValidation**, true for active it, false otherwise

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.setFeatValidation(true);
> ```

#### `boolean isFeatNamespaces()`

This method check if the feature namespaces is active.
> Default _false_

**Return:**  
Return true if feature namespaces is active, false otherwise.

> Example:
> ```java
> JSX jogger = new JSX("path/to/file.xml");
> if (jsx.isFeatNamespaces()) {
>	//your code
> }
> ```

#### `void setFeatNamespaces(boolean featNamespaces)`

This method can enable or disable the feature namespaces.  
Feature _http://xml.org/sax/features/namespaces_ used for `javax.xml.parsers.DocumentBuilderFactory` object.

**Parameters:**
* **featNamespaces**, true for active it, false otherwise

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.setFeatNamespaces(true);
> ```

#### `boolean isFeatLoadDTDGramm()`

This method check if the feature load DTD gramm is active.
> Default _false_

**Return:**  
Return true if the feature load DTD gramm is active, false otherwise.

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> if (jsx.isFeatLoadDTDGramm()) {
>	//your code
> }
> ```

#### `void setFeatLoadDTDGramm(boolean featLoadDTDGramm)`

This method can enable or disable the feature load DTD gramm.  
Feature _http://apache.org/xml/features/nonvalidating/load-dtd-grammar_ used for `javax.xml.parsers.DocumentBuilderFactory` object.

**Parameters:**
* **featLoadDTDGramm**, true for active it, false otherwise

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.setFeatLoadDTDGramm(true);
> ```

#### `boolean isFeatLoadExtDTD()`

This method check if the feature load ext DTD is active.
> Default _false_

**Return:**  
Return true if the feature load ext DTD is active, false otherwise.

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> if (jsx.isFeatLoadExtDTD()) {
>	//your code
> }
> ```

#### `void setFeatLoadExtDTD(boolean featLoadExtDTD)`

This method can enable or disable the feature load ext DTD.  
Feature _http://apache.org/xml/features/nonvalidating/load-external-dtd_ used for `javax.xml.parsers.DocumentBuilderFactory` object.

**Parameters:**
* **validating**, true for active it, false otherwise

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.setFeatLoadExtDTD(true);
> ```

#### `ReentrantLock getReentrantLock()`

This method get the reentrant lock used for XML file.

**Return:**  
Return the `java.util.concurrent.locks.ReentrantLock` object used for the lock.

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> if (jsx.getReentrantLock().tryLock()) {
>	// your code
> }
> ```

***

### Writer

#### `void writeLog(String write)`
> `throws LockLogException`

This method write the string passed, on the log.  
Implement _Jogger-Lock_. For more info [Jogger-Lock](https://github.com/d3v4s/jogger/wiki/Jogger-Lock).


**Parameters:**
* **write**, string to be writer on log file

**Exceptions:**
* **LockLogException**, exception thrown if _Jogger-Lock_ failed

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
* **LogFileException**, exception thrown if an error is return while working on the log file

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
* **LogFileException**, exception thrown if an error is return while working on the log file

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
* **LogFileException**, exception thrown if an error is return while working on the log file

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
* **LockLogException**, exception thrown if the timeout for the lock expires

#### `void tryUnlock()`

This method is used to implement _Jogger-Lock_.  
It check if _Jogger-Lock_ is enable,
then in this case unlock the file using the class `java.util.concurrent.locks.ReentrantLock`.
For more info [Jogger-Lock](https://github.com/d3v4s/jogger/wiki/Jogger-Lock).

***
