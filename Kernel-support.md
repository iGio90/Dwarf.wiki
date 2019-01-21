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
elevate to root the process calling this api. 
```


 