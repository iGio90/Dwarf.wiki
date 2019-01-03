Dwarf exposes a set of public javascript api through the object ``api``. Most of those api are just wrappers of frida api which handle exceptions or prepare the results. There are indeed some useful api which could be used as shortcuts or as needed.

---
### api.getAddressTs(ptr);

```
Check the data pointed by a pointer

ptr: an integer or an hexadecimal numeric string "0x1000"

return an array with 2 values. 
First one representing the type of the data:
0: string
1: pointer
2: int
-1: error
Second one is the data
```
---
### api.javaBacktrace()

```
A shortcut for java backtrace
```
---
### api.hookJava(what)

```
a shortcut to hook either a java constructor or method (all overloads)

what: class name or class name + method (android.app.Activity or android.app.Activity.onCreate)
```
---
### api.hookNative(ptr, logic)

```
a shortcut to frida api Interceptor.attach()
```
---
### api.hookOnLoad(moduleName)

```
hook a module before initialization. (works only on Android)

moduleName: the name of the module
```
---
### api.nativeBacktrace()

```
shortcut for native backtrace
```
---
### api.release()

```
resume the application execution
```
---
### api.restart()

```
restart the application without detaching the process. (works only on Android)
```
---
### api.setData(key, value)

```
[check the usage here](https://github.com/iGio90/Dwarf/wiki/Using-the-data-panel) 
```