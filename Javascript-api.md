Dwarf exposes a set of public javascript api through various objects. Most of those api are just wrappers of frida api which handle exceptions or prepare the results. There are indeed some useful api which could be used as shortcuts or as needed.

- [api](#api)
	- [findExport](#findExport)
        - [getAddressTs](#getAddressTs)

## Api
### findExport
```javascript
api.findExport(export, module)
```

> shortcut of frida api Module.findExportByName with the advantage to accept only 1 argument. if module is not set, default will be 'libc' on android and 'libSystem.b.dylib' for ios

### getAddressTs
```javascript
api.getAddressTs(ptr);
```

> Check the data pointed by a pointer

ptr: an integer or an hexadecimal numeric string "0x1000"

return an array with 2 values. 
First one representing the type of the data:
0: string
1: pointer
2: int
-1: error
Second one is the data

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
### api.javaBacktrace()

```
A shortcut for java backtrace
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

[check the usage here](https://github.com/iGio90/Dwarf/wiki/Using-the-data-panel) 
