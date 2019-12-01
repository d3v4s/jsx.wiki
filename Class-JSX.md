# JSX

> Package [jsx](https://github.com/d3v4s/jsx/tree/master/jsx/src/jsx)  
> File [JSX.java](https://github.com/d3v4s/jsx/tree/master/jsx/src/jsx/JSX.java)

JSX is the principal class to manage the XML file.  

* [Constructs](#constructs)
  * [JSX()](#jsx-1)
  * [JSX(String filePath)](#jsxstring-filepath)
  * [JSX(Document document)](#jsxdocument-document)

* [Methods](#methods)

  * [**Static**](#static)
    * [Document createDocument(String pathFile](#document-createdocumentstring-pathfile)
    * [Document createDocument(String pathFile, boolean validating, boolean namespaceAware, boolean featValidation, boolean featNamespaces, boolean featLoadDTDGramm, boolean featLoadExtDTD)](#document-createdocumentstring-pathfile-boolean-validating-boolean-namespaceaware-boolean-featvalidation-boolean-featnamespaces-boolean-featloaddtdgramm-boolean-featloadextdtd)
    * [int getGreatId(Set&lt;String&gt; idSet)](#int-getgreatidsetstring-idset)
    * [void removeBlankLines(Document document)](#void-removeblanklinesdocument-document)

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
    * [void addElement(String nameElement)](#void-addelementstring-nameelement)
    * [void addElement(String nameElement, String textContent)](#void-addelementstring-nameelement-string-textcontent)
    * [void addElement(String nameElement, Map&lt;String, String&gt; attributesMap)](#void-addelementstring-nameelement-mapstring-string-attributesmap)
    * [void addElementWithId(String nameElement, String idElement)](#void-addelementwithidstring-nameelement-string-idelement)
    * [void addElementWithChild(String nameElement, String idElement, Map&lt;String, String&gt; mapChildNode)](#void-addelementwithchildstring-nameelement-string-idelement-mapstring-string-mapchildnode)
    * [void addElementWithChild(String nameElement, Map&lt;String, String&gt; attributesMap, Map&lt;String, String&gt; mapChildNode)](#void-addelementwithchildstring-nameelement-mapstring-string-attributesmap-mapstring-string-mapchildnode)
    * [void addElementWithChild(String nameElement, String idElement, Map&lt;String, String&gt; mapChildNode, Map&lt;String, String&gt; mapIdChild)](#void-addelementwithchildstring-nameelement-string-idelement-mapstring-string-mapchildnode-mapstring-string-mapidchild)
    * [void addElementWithChild(String nameElement, Map&lt;String, String&gt; attributesMap, Map&lt;String, String&gt; mapChildNode, Map&lt;String, Map&lt;String, String&gt;&gt; attributesMapChild)](#void-addelementwithchildstring-nameelement-mapstring-string-attributesmap-mapstring-string-mapchildnode-mapstring-mapstring-string-attributesmapchild)
    * [void appendElement(Node parentNode, String nameElement, String textContext)](#void-appendelementnode-parentnode-string-nameelement-string-textcontext)
    * [void appendElement(Node parentNode, String nameElement, String idElement, String textContext)](#void-appendelementnode-parentnode-string-nameelement-string-idelement-string-textcontext)
    * [void appendElement(Node parentNode, String nameElement, Map&lt;String, String&gt; attributesMap, String textContext)](#void-appendelementnode-parentnode-string-nameelement-mapstring-string-attributesmap-string-textcontext)
    * [void appendElementWithChild(Node parentNode, String nameElement, Map&lt;String, String&gt; mapChildNode)](#void-appendelementwithchildnode-parentnode-string-nameelement-mapstring-string-mapchildnode)
    * [void deleteNode(String nameElement, String id)](#void-deletenodestring-nameelement-string-id)
    * [void deleteNode(Node node)](#void-deletenodenode-node)
    * [void removeBlankLines()](#void-removeblanklines)

  * [**Reader**](#reader)
    * [List&lt;Node&gt; getNodeList(String nameElements)](#listnode-getnodeliststring-nameelements)
    * [Map&lt;String, Node&gt; getIdNodeMap(String nameElements)](#mapstring-node-getidnodemapstring-nameelements)
    * [Node getNodeById(String nameElement, String idElement)](#node-getnodebyidstring-nameelement-string-idelement)
    * [List&lt;Node&gt; getChildNodeList(Node parentNode)](#listnode-getchildnodelistnode-parentnode)
    * [List&lt;Node&gt; getChildNodeList(Node parentNode, String nameElements)](#listnode-getchildnodelistnode-parentnode-string-nameelements)
    * [Map&lt;String, Node&gt; getIdChildNodeMap(Node parentNode, String nameElement)](#mapstring-node-getidchildnodemapnode-parentnode-string-nameelement)

  * [**Lock**](#lock)
    * [boolean tryLock()](#boolean-trylock)
    * [void tryUnlock()](#void-tryunlock)

  * [**Others](#others)
    * [void flush()](#void-flush)
    * [void autoflush()](#void-autoflush)
    * [void loadDocument()](#void-loaddocument)

***

## Constructs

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
Feature `http://xml.org/sax/features/validation` used for `javax.xml.parsers.DocumentBuilderFactory` object.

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
Feature `http://xml.org/sax/features/namespaces` used for `javax.xml.parsers.DocumentBuilderFactory` object.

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
Feature `http://apache.org/xml/features/nonvalidating/load-dtd-grammar` used for `javax.xml.parsers.DocumentBuilderFactory` object.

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
Feature `http://apache.org/xml/features/nonvalidating/load-external-dtd` used for `javax.xml.parsers.DocumentBuilderFactory` object.

**Parameters:**
* **validating**, true for active it, false otherwise

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.setFeatLoadExtDTD(true);
> ```

#### `boolean isPrettyOutput()`

This method check if the _prettyOutput_ is active.
> Default _true_

**Return:**  
Return true if the _pretty output_ is active, false otherwise.

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> if (jsx.isPrettyOutput()) {
>	//your code
> }
> ```

#### `void setPrettyOutput(boolean prettyOutput)`

This method can enable or disable the _prettyOutput_.

**Parameters:**
* **prettyOutput**, true for active it, false otherwise

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.setPrettyOutput(false);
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

#### `void addElement(String nameElement)`
> `throws JSXLockException`

This method add a element on document.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **nameElement**, name of element to be added

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.addElement("new-element");
> ```

#### `void addElement(String nameElement, String textContent)`
> `throws JSXLockException`

This method add a element with text on document.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **nameElement**, name of element to be added
* **textContent**, text body of the the new element

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.addElement("jsx", "Awesome!!!");
> ```

#### `void addElement(String nameElement, Map<String, String> attributesMap)`
> `throws JSXLockException`

This method add a element with attributes on document.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **nameElement**, name of element to be added
* **attributesMap**, map of attributes

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> HashMap<String, String> attrMap = new HashMap<String, String>();
> attrMap.put("attribute", "value");
> jsx.addElement("new-element", attrMap);
> ```

#### `void addElementWithId(String nameElement, String idElement)`
> `throws JSXLockException`

This method add a element with the id attribute on document.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **nameElement**, name of element to be added
* **idElement**, id for element

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.addElementWithId("new-element", "jsx-element");
> ```

#### `void addElementWithChild(String nameElement, String idElement, Map<String, String> mapChildNode)`
> `throws JSXLockException`

This method add a element with the id attribute and child elements on document.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **nameElement**, name of element to be added
* **idElement**, id for element
* **mapChildNode**, map of child node for new element.
The key is the name of child element, the value is the text body

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> HashMap<String, String> childs = new HashMap<String, String>();
> childs.put("jsx", "cool");
> jsx.addElementWithChild("new-element", "jsx-element", childs);
> ```

#### `void addElementWithChild(String nameElement, Map<String, String> attributesMap, Map<String, String> mapChildNode)`
> `throws JSXLockException`

This method add a element with attributes and child elements on document.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **nameElement**, name of element to be added
* **attributesMap**, map of attributes
* **mapChildNode**, map of child node for new element.
The key is the name of child element, the value is the text body

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> HashMap<String, String> attrMap = new HashMap<String, String>();
> HashMap<String, String> childs = new HashMap<String, String>();
> attrMap.put("attr", "val");
> childs.put("jsx", "cool");
> jsx.addElementWithChild("new-element", attrMap, childs);
> ```

#### `void addElementWithChild(String nameElement, String idElement, Map<String, String> mapChildNode, Map<String, String> mapIdChild)`
> `throws JSXLockException`

This method add a element with the id attribute and child elements with id on document.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **nameElement**, name of element to be added
* **idElement**, id for element
* **mapChildNode**, map of child node for new element.
The key is name of child element, the value is the text body
* **mapIdChild**, map of id for child.
The key is the name of child element, the value is the id

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> HashMap<String, String> childs = new HashMap<String, String>();
> HashMap<String, String> idChilds = new HashMap<String, String>();
> childs.put("jsx", "cool");
> idChilds.put("jsx", "jsx-id");
> jsx.addElementWithChild("new-element", "jsx-element", childs, idChilds);
> ```

#### `void addElementWithChild(String nameElement, Map<String, String> attributesMap, Map<String, String> mapChildNode, Map<String, Map<String, String>> attributesMapChild)`
> `throws JSXLockException`

This method add a element and child elements, with attributes, on document.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **nameElement**, name of element to be added
* **attributesMap**, map of attributes
* **mapChildNode**, map of child node for new element.
The key is name of child element, the value is the text body
* **attributesMapChild**, bidimensional map for attributes of childs.
The key is name of child element, the value is the map with the attributes

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> HashMap<String, String> attrMap = new HashMap<String, String>();
> HashMap<String, String> childs = new HashMap<String, String>();
> HashMap<String, HashMap<String, String>> attrChildsMap = new HashMap<String, HashMap<String, String>>();
> HashMap<String, String> attr = new HashMap<String, String>();
> attrMap.put("attr-element", "val");
> childs.put("jsx", "cool");
> attr.put("attr-child", "val");
> attrChildsMap.put("jsx", attr);
> jsx.addElementWithChild("new-element", attrMap, childs, attrChildsMap);
> ```

#### `void appendElement(Node parentNode, String nameElement, String textContext)`
> `throws JSXLockException`

This method append new element on parent node.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **parentNode**, parent to node to be append the new element.
Class `org.w3c.dom.Node`
* **nameElement**, name of element to be added
* **textContent**, text body of the the new element

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> Node node = jsx.getElementById("element", "jsx");
> jsx.appendElement(node, "time", "420");
> ```

#### `void appendElement(Node parentNode, String nameElement, String idElement, String textContext)`
> `throws JSXLockException`

This method append new element on parent node.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **parentNode**, parent to node to be append the new element.
Class `org.w3c.dom.Node`
* **nameElement**, name of element to be added
* **idElement**, id for element
* **textContent**, text body of the the new element

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> Node node = jsx.getElementById("element", "jsx");
> jsx.appendElement(node, "time", "time-element", "420");
> ```

#### `void appendElement(Node parentNode, String nameElement, Map<String, String> attributesMap, String textContext)`
> `throws JSXLockException`

This method append new element on parent node.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **parentNode**, parent to node to be append the new element.
Class `org.w3c.dom.Node`
* **nameElement**, name of element to be added
* **attributesMap**, map of attributes
* **textContent**, text body of the the new element

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> HashMap<String, String> attrMap = new HashMap<String, String>();
> Node node = jsx.getElementById("element", "jsx");
> attrMap.put("need", "beer");
> jsx.appendElement(node, "new-element", attrMap, "YEEEEEAAAAAHHHH!!!");
> ```

#### `void appendElementWithChild(Node parentNode, String nameElement, Map<String, String> mapChildNode)`
> `throws JSXLockException`

This method append new element on parent node.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **parentNode**, parent to node to be append the new element.
Class `org.w3c.dom.Node`
* **nameElement**, name of element to be added
* **mapChildNode**, map of child node for new element.
The key is name of child element, the value is the text body

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> HashMap<String, String> childs = new HashMap<String, String>();
> Node node = jsx.getElementById("element", "jsx");
> childs.put("time", "hacking");
> jsx.appendElement(node, "new-element", childs);
> ```

#### `void deleteNode(String nameElement, String id)`
> `throws JSXLockException`

This method delete an element with name and id specified.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **nameElement**, name of element to be delete
* **id**, id of element to be delete

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.deleteNode("element", "id-element");
> ```

#### `void deleteNode(Node node)`
> `throws JSXLockException`

This method delete the node passed.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Parameters:**
* **node**, node to be delete. Class `org.w3c.dom.Node`

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> Node node = jsx.getElementById("element", "id-element");
> jsx.deleteNode(node);
> ```

#### `void removeBlankLines()`
> `throws JSXLockException`

This method remove the blankLines from XML document.
When the operation is finished, the _autoflush_ is performed.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.removeBlankLines();
> ```


***

### Reader

#### `List<Node> getNodeList(String nameElements)`
> `throws JSXLockException`

This method get a list of node elements.

**Return:**  
Return a list of node elements with the name specified.

**Parameters:**
* **nameElements**, name of elements to be get

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> ArrayList<Node> nodeList = jsx.getNodeList("cool");
> ```

#### `Map<String, Node> getIdNodeMap(String nameElements)`
> `throws JSXLockException`

This method get a map of node elements.

**Return:**  
Return a map of node elements with the name specified.
The map key is the id of element.

**Parameters:**
* **nameElements**, name of elements to be get

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> HashMap<String, Node> nodeMap = jsx.getIdNodeMap("cool");
> ```

#### `Node getNodeById(String nameElement, String idElement)`
> `throws JSXLockException`

This method get a node.

**Return:**  
Return a node with the name and id specified.

**Parameters:**
* **nameElements**, name of elements to be get
* **idElement**, id of element to be get

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> Node node = jsx.getNodeById("cool", "jsx");
> ```

#### `List<Node> getChildNodeList(Node parentNode)`
> `throws JSXLockException`

This method get a list of child nodes.

**Return:**  
Return a child node list of the node specified

**Parameters:**
* **parentNode**, parent node to be get the childs.
Class `org.w3c.dom.Node`

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> Node node = jsx.getNodeById("cool", "jsx");
> ArrayList<Node> nodeList = jsx.getChildNodeList(node);
> ```

#### `List<Node> getChildNodeList(Node parentNode, String nameElements)`
> `throws JSXLockException`

This method get a list of child nodes with the name specified.

**Return:**  
Return a child node list with the name specified,

**Parameters:**
* **parentNode**, parent node to be get the childs.
Class `org.w3c.dom.Node`
* **nameElements**, name of child elements to be get

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> Node node = jsx.getNodeById("cool", "jsx");
> ArrayList<Node> nodeList = jsx.getChildNodeList(node, "child");
> ```

#### `Node getChildNodeById(Node parentNode, String nameElements, String idElement)`
> `throws JSXLockException`

This method get a child node.

**Return:**  
Return a child node with the name and id specified.

**Parameters:**
* **parentNode**, parent node to be get the childs.
Class `org.w3c.dom.Node`
* **nameElements**, name of child elements to be get
* **idElement**, id of element to be get

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> Node node = jsx.getNodeById("cool", "jsx");
> Node childNode = jsx.getChildNodeById(node, "child", "id-child");
> ```

#### `Map<String, Node> getIdChildNodeMap(Node parentNode, String nameElement)`
> `throws JSXLockException`

This method get a map of child nodes.

**Return:**  
Return a map of child node elements with the name specified.
The map key is the id of element.

**Parameters:**
* **parentNode**, parent node to be get the childs.
Class `org.w3c.dom.Node`
* **nameElements**, name of child elements to be get

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> Node node = jsx.getNodeById("cool", "jsx");
> HashMap<String, Node> nodeMap = jsx.getIdNodeMap(node, "child");
> ```

***

### Lock

#### `boolean tryLock()`
> `throws JSXLockException`

This method is used to implement _JSX-Lock_.  
It check if _JSX-Lock_ is enable,
then in this case try to lock the document using the class `java.util.concurrent.locks.ReentrantLock`.
For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Return:**  
Return true if _JSX-Lock_ is disable or successfully locked, false otherwise.

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> if (jsx.tryLock()) {
>	//your code
>	jsx.tryUnlock();
> }
> ```

#### `void tryUnlock()`

This method is used to implement _JSX-Lock_.  
It check if _JSX-Lock_ is enable,
then in this case unlock the document using the class `java.util.concurrent.locks.ReentrantLock`.
For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> if (jsx.tryLock()) {
>	//your code
>	jsx.tryUnlock();
> }
> ```

***

### Others

#### `void flush()`
> `throws JSXLockException`

This method save the XML document on the _filePath_ setted, and reload it.
If _prettyOutput_ is active, then it remove blank lines and indent the XML code.
The indentation is performed only if the _indentAmount_ is greater than 0.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.flush();
> ```

#### `void autoflush()`
> `throws JSXLockException`

This method check if _autoflush_ is active, then
if it is enable call `flush()` method.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.autoflush();
> ```

#### `void loadDocument()`
> `throws JSXLockException`

This method load the XML document from _filePath_ setted.  
Implement _JSX-Lock_. For more info [JSX-Lock](https://github.com/d3v4s/jsx/wiki/JSX-Lock).

**Exceptions:**
* **JSXLockException**, exception thrown if _JSX-Lock_ failed

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.loadDocument();
> ```

***
