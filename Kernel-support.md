There are certain situations in which we want to trace the behavior of the target program in the kernel space. Dwarf support some basic api to interface with the kernel [by using an lkm](https://github.com/iGio90/Dwarf-LKM).

Those javascript api are available after the dwarf module has been loaded into the kernel.


---
### kernel.lookupSymbol(symbol)

```
lookup for a symbol in the system map and return it's address 
```
---
### kernel.root()

```
elevate to root the process calling this api
```

## ftrace

---
### kernel.ftrace.enabled()

```
check if ftrace is enabled (supported) 
```
---
### kernel.ftrace.isTracing()

```
check if ftrace is currently tracing
```
---
### kernel.ftrace.options()

```
return an object with option and status (enabled / disabled)
```
---
### kernel.ftrace.setCurrentTracer(tracer)

```
set the current tracer
```
---
### kernel.ftrace.setFilters(filters)

```
set ftrace filters
```
---
### kernel.ftrace.setOption(option, enabled)

```
set ftrace option
```
---
### kernel.ftrace.setPid(pid)

```
set current pid for trace and events
```
---
### kernel.ftrace.setTracing(tracing)

```
set the kernel flag which start and stop the tracer
```
### kernel.ftrace.tracers()

```
return the list of available tracers
```


