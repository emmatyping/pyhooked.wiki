Hooked is a pure Python module that allows programs to set hotkeys. For example, you could set Control and W to close out of a pane for your GUI, or add Control+V pasting in Command Prompt. It is very customizable too. Read the readme to get started. Also the `hooked.py` file has an example within it. 

Hooked tries to be implementation agnostic. It has full support for CPython and IronPython. However, PyPy, because of [bug 1194](https://mail.python.org/pipermail/pypy-issue/2012-June/002796.html), doesn't sys.exit() from a ctypes call. This may mean that the program would be impossible to quit out of. Therefore, PyPy will not be supported until the issue is fixed. When it is, PyPy should be fully supported. Jython _should_ be supported in the next few weeks (from 4/22/15).

This wiki has two parts:

####[Making and Removing Hotkeys](https://github.com/IronManMark20/hooked/wiki/Making-and-Removing-Hotkeys)

####[Key Reference and Types](https://github.com/IronManMark20/hooked/wiki/Key-Reference-and-Types)