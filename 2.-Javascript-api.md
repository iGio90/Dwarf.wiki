Dwarf exposes a set of public javascript api through various objects. Those, can be used on any of your script injected by Dwarf or in the javascript console (as well as all other frida apis).

- [api](#api)
	- [addWatcher](#addWatcher)
	- [deleteHook](#deleteHook)
	- [enumerateJavaClasses](#enumerateJavaClasses)
	- [enumerateJavaMethods](#enumerateJavaMethods)
	- [findExport](#findExport)
	- [getAddressTs](#getAddressTs)
	- [hookAllJavaMethods](#hookAllJavaMethods)
	- [hookJava](#hookJava)
	- [hookNative](#hookNative)
	- [hookOnLoad](#hookOnLoad)
	- [javaBacktrace](#javaBacktrace)
	- [isAddressWatched](#isAddressWatched)
	- [nativeBacktrace](#nativeBacktrace)
	- [release](#release)
	- [removeWatcher](#removeWatcher)
	- [restart](#restart)
	- [setData](#setData)
	- [startNativeTracer](#startNativeTracer)
	- [stopNativeTracer](#stopNativeTracer)
- [fs](#fs)
	- [allocateRw](#stopTracer)
	- [fclose | fgets | fileno | fopen | fputs | getline | pclose | popen](#fclose)
	- [readStringFromFile](#readStringFromFile)
	- [readStringFromFp](#readStringFromFp)
	- [writeStringToFile](#writeStringToFile)
- [kernel](#kernel)
	- [available](#available)
	- [ftrace](#ftrace)
		- [availableEvents](#)
		- [availableFunctions](#)
		- [enabled](#)
		- [events](#)
		- [filters](#)
		- [options](#)
		- [readTrace](#)
		- [readTraceAsync](#)
		- [setCurrentTracer](#)
		- [setEvents](#)
		- [setFilters](#)
		- [setOption](#)
		- [setPid](#)
		- [setTracing](#)
		- [tracers](#)
		- [traceOwnPid](#)
		- [tracing](#)
	- [enable](#enable)
	- [lookupSymbol](#lookupSymbol)
	- [root](#root)
- [Interceptor](#Interceptor)
	- [attach](#attach)
- [Thread](#Thread)
	- [new](#new)


# api
> api class is designed to expose mainly short hands wrappers of frida api and functions to exchange data with the ui (aka user input)

## addWatcher
```javascript
api.addWatcher(0xc4d8ff30);
```

> Add a memory watcher which will trigger dwarf ui and break the thread when a memory address got read or write

## deleteHook
```javascript
api.deleteHook(key);
```

> Javascript api to remove an hook by key. Could be a pointer if the hook is native, a module if it's OnLoad or a string pointer or a string java class method etc

## enumerateJavaClasses
```javascript
api.enumerateJavaClasses();
```

> Start enumeration of java classes async and send data to the ui

## enumerateJavaMethods
```javascript
api.enumerateJavaMethods();
```

> Start enumeration of java methods async and send data to the ui

## findExport
```javascript
api.findExport('target_function', 'target_module.so');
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

## hookAllJavaMethods
```javascript
api.hookAllJavaMethods('com.android.targetClass');
```

> hook all the java methods of the given class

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

## isAddressWatched
```javascript
api.isAddressWatched(0xd6c8fd9a);
```

> Return a boolean indicating if the address is currently watched

## nativeBacktrace
```javascript
api.nativeBacktrace();
```

## release
```javascript
api.release();
api.release(1274);
```

> Release a thread id and resume execution. (basically, unpause the thread after an hook is hit) Release all of them if no arg is specified

## removeWatcher
```javascript
api.removeWatcher(0xcfd4aab4);
```

> Remove memory watcher from the given pointer

## restart
```javascript
api.restart();
```

> Restart the application from main. This logic is only built for Android at the moment

## setData
```javascript
api.setData(key, value);
```

> An api suggested by a friend to send data straight to the UI. You can check an example usage [here](https://github.com/iGio90/Dwarf/wiki/Using-the-data-panel) 

## startNativeTracer
```javascript
api.startNativeTracer(4556);
```

> Start tracing the given thread id, return a boolean indicating if the tracer started. You can trace one thread at time

## stopNativeTracer
```javascript
api.stopNativeTracer();
```

> Stop tracing the previously traced thread id

# fs
> fs class exposes functions from wrapped libc api, such as popen etc, and allows file manipulation

## allocateRw
```javascript
var buf = fs.allocateRw(1024);
```

> allocate memory in the heap with read and write perm

##### fclose
##### fgets
##### fileno
##### fopen
##### fputs
##### getline
##### popen
##### pclose

```javascript
// real example from base library
// both accept path and perm as string in params
var f = fs.fopen(kernel.ftrace.PATH_TRACE, 'r');
var buf = fs.allocateRw(Process.pointerSize);
var len = fs.allocateRw(Process.pointerSize);
var read;
var lines = "";
while ((read = fs.getline(buf, len, f)) !== -1) {
    lines += Memory.readUtf8String(Memory.readPointer(buf));
}
fs.fclose(f);
```

## readStringFromFile
```javascript
var available_options = fs.readStringFromFile(this.PATH_OPTIONS).split('\n');
```

> read the whole content of a file path and return it's content as string

## readStringFromFp

> read the whole content of a file pointer (from fopen i.e) and return it's content as string

## writeStringToFile
```javascript
fs.writeStringToFile("/path/to/file", "content");
```

> write the content of arg1 in the path specified in arg0. Eventually, you can pass a third param boolean to append the content to an existing file

# kernel
> kernel class speaks with [dwarf kernel module](https://github.com/iGio90/Dwarf-LKM) to provide some useful stuffs from the kernel space

## available
```javascript
kernel.available();
```

> return a string indicating if the process can speak with dwarf kernel module

## enable
```javascript
kernel.enable();
```

> enable kernel features on dwarf UI if the module is loaded 

## lookupSymbol
```javascript
kernel.lookupSymbol('sys_call_table');
```

> return the pointer of the symbol specified in arg0

## root
```javascript
kernel.root();
```

> elevate the calling process to root

# Interceptor
> all functions and apis from frida Interceptor are available

## attach
```javascript
Interceptor.attach(targetPtr, function() {
    // execute logic here
    // dwarf will break the thread and output the content in the ui unless an integer < 0 is returned
    // the same can be applied to onLoads hooks

    api.setData('hit ' + n_hits, 'content');
    n_hits += 1;

    // don't break or sleep
    return -1;
});
```

# Thread
> all functions and apis from frida Thread are available

## new
```javascript
Thread.new(function() {
    // do stuffs
});
```

> spawn a new thread using posix C api pthread_create