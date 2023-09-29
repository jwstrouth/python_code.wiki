Tkinter

Under Fedora 38/37 install tkinter

sudo dnf install python3-tkinter

tkinter - Wrapper functions for Tcl/Tk

[Tkinter Docs](https://docs.python.org/3.11/library/tkinter.html)

Tkinter provides classes which allow the display, positioning and control of widgets. Toplevel widgets are Tk and Toplevel. Other widgets are Frame, Label, Entry, Text, Canvas, Button, Radiobutton, Checkbutton, Scale, Listbox, Scrollbar, OptionMenu, Spinbox LabelFrame and PanedWindow.


To test

```
## run python
[jamesstrouth@fedora ~]$ python
Python 3.11.5 (main, Aug 28 2023, 00:00:00) [GCC 13.2.1 20230728 (Red Hat 13.2.1-1)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
[jamesstrouth@fedora ~]$ python
Python 3.11.5 (main, Aug 28 2023, 00:00:00) [GCC 13.2.1 20230728 (Red Hat 13.2.1-1)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
>>> from tkinter import Tk
>>> root = Tk()
```
This will bring up tkinter GUI application.

![Screenshot from 2023-09-29 10-43-54](https://github.com/jwstrouth/python_code/assets/31066967/67fac235-0be7-4183-95cd-7e8bdfce6e67)


