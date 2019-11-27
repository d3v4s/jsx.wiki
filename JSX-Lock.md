# JSX-Lock

JSX-Lock is the implementation of `java.util.concurrent.locks.ReentrantLock` class,
on the JSX library.  
With this feature you can lock the log file automatically or implement your lock with
the override of methods `tryLock()` and `tryUnlock()` of [JSX](https://github.com/d3v4s/jsx/wiki/Class-JSX) class.

## Use it

To use this function, just activate the lock with the function `setLock(true)`
of the class [JSX](https://github.com/d3v4s/jsx/wiki/Class-JSX).
Automatically the write and read methods, check if the XML file is
locked, and if the file is free then lock it and start with the operation.

The method `tryLock()` throws the [JSXLockException](https://github.com/d3v4s/jsx/wiki/Exceptions#jsxlockexception),
if the timeout expire.

> Example:
> ```java
> JSX jsx = new JSX("path/to/file.xml");
> jsx.setLock(true);
> // now the writer and reader method use JSX-Lock
> jsx.addElement("new-element");
> ```