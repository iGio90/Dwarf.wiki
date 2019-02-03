Through the contexts list panel, you can right click on one of the hooked context and start an emulator powered by Unicorn Engine. The disassembling happens through capstone and some dwarf objects are exposed to allows control and short hands. 

### Advantages

Everything is built to be synced with the target process which run controlled by dwarf on top of Frida. By combining the power of all the tools, the emulator will switch automatically the arm mode for capstone, map memory region as needed by dumping memory straight from the target process and so on.

### Start or Step

You can either start by specifying an address to stop the emulation or step the code instruction by instruction

### Control it the way you need

To open a big door to any scenario, i thought that the best way would be to allow the insertion of custom callbacks through external py code.
Through the option button you can specify a "callbacks path" which would point to a file containing py code specifying one or both of those functions:

```python
def hook_code(emulator, instruction, address, size):
    pass


def hook_memory_access(emulator, access, address, size, value):
    pass
``` 

``emulator`` and ``instruction`` are custom dwarf objects. The first is meant to expose ``uc`` (the unicorn instance) and additional api as shortcuts. Emulator is an instance of ``lib/emulator.py`` so any method exposed there are available for usage.
``instruction`` is an instance of ``lib/instruction.py`` which basically wrap some properties from capstone csinsn and exposes some more through calculation (i.e the jump address if an instruction is jump or a thumb boolean) 