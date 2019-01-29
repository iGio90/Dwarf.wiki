## How it works

* In the home app window you can pick an app to spawn or a process to attach by double clicking an item in the list (eventually, you can spawn and attach dwarf straight to a proc by using ``python3 dwarf.py -p package``)
* An editor will appear which accept javascript code with both frida and dwarf api. This script will be executed right after injection
* On Android, the target application will break in android.app.Application.onCrate to allow more operations. iOS still need a solution.

During the debugging session you are free to add hooks on both java and native layers. In dwarf, hooks act more as breakpoints, sleeping the current thread and allowing arbitrary command execution in each of the threads. You can resume the execution of the app with the shortcut "ctrl+t" or in the top menu device->resume.

## Core features

* UI with modules, ranges, console, registers and java arguments, backtrace
* telescopic registers
* breakpoints and memory watchers for read and write access
* UI inputs are javascript evaluated with frida and dwarf api
* javascript console and script injection
* javascript api to interact with the ui
* ordered lists of imports, exports and symbols for each module
* symbols and bytes search with wildcards (core frida feature)
* memory and asm views with ability to write bytes, text and instructions (capstone + keystone)
* android can hook module initialization, iOS still need a solution
* ability to set condition and javascript logic for each breakpoint
* disasm and assembler by capstone/keystone engines
* JVM explorer
* java class and method tracing
* native functions tracing
* kernel space syscall tracing with ftrace (require dwarf LKM)
* and much more...