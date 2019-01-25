Dwarf exposes a set of public javascript api through various objects. Most of those api are just wrappers of frida api which handle exceptions or prepare the results. There are indeed some useful api which could be used as shortcuts or as needed.

- [api](#api)
	- [findExport](#findExport)
	- [getAddressTs](#getAddressTs)
	- [hookJava](#hookJava)
	- [hookNative](#hookNative)
	- [hookOnLoad](#hookOnLoad)
	- [javaBacktrace](#javaBacktrace)
	- [nativeBacktrace](#nativeBacktrace)

# Api
## findExport
```javascript
api.findExport('target_function', 'target_module.so')
```

> shortcut of frida api Module.findExportByName with the advantage to accept only 1 argument. if module is not set, default will be 'libc' on android and 'libSystem.b.dylib' for ios

## getAddressTs
```javascript
api.getAddressTs(0xdb884dc2);
```

> Check the data pointed by a pointer. ptr is an integer or an hexadecimal numeric string "0x1000".

> return an array with 2 values. 
First one representing the type of the data:
0: string,
1: pointer,
2: int,
-1: error.
Second one is the data

## hookJava
```javascript
api.hookJava('com.android.targetClass');
api.hookJava('com.android.targetClass.myMethod');
```

> a shortcut to hook either a java constructor or method (all overloads)

## hookNative
```javascript
// breakpoint on open
api.hookNative(api.findExport('open'));
```

> a shortcut to frida api Interceptor.attach() which pause the thread and let you debug through dwarf. Eventually, a logic (function()) can be added as second argument to perform additional stuffs and prevent the thread to be sleeped

## hookOnLoad
```javascript
// breakpoint on open
api.hookOnLoad('libtarget.so');
```

> hook a module before initialization. (works only on Android). Eventually, a logic (function()) can be added as second argument to perform additional stuffs and prevent the thread to be sleeped

## javaBacktrace
```javascript
api.javaBacktrace();
```

> A shortcut for java backtrace

## nativeBacktrace
```javascript
api.nativeBacktrace();
```

> A shortcut for native backtrace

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
