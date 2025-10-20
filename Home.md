This wiki contains some pages covering general related aspects of Windows jumplists.

## What are jumplists

Jumplists were introduced in Windows 7 and are optional menus some programs have that appear via taskbar items when right-clicked and also in some Windows versions/start menu variants can appear in the start menu as fly-out menus.

The menus can contain recent items or custom task items. The running program sets these and Windows handles writing them to file. Windows stores jumplist menu content as binary files in two hidden locations:

```
C:\Users\<username>\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations
C:\Users\<username>\AppData\Roaming\Microsoft\Windows\Recent\CustomDestinations
```

> These directories can't be seen even when the hidden files/folders setting in Windows is enabled. They can only be accessed by entering them directly via `Run` or in the File Explorer addressbar.

The `AutomaticDestinations` directory contains jumplists with recent items while the `CustomDestinations` directory contains regular custom items like the kind that Jumplist Creator uses.

Inside those paths contain `automaticDestinations-ms` files for recent item jumplists, or `customDestinations-ms` files for the custom destination directory.

## Association with AppIds

Windows associates which jumplists are to be used for which program based on the program's AppId. This is an arbitrary string set by the program but if none is set Windows will fall back to using the program path in some form.

In the case of Jumplist Creator, since it doesn't set any explicit AppId Windows falls back to using the path of its EXE as its effective AppId, which is what allows multiple copies of Jumplist Creator to have their own jumplist menu.

It's possible for a program to set its AppId to match that of a different program, which will cause Windows to write to the same jumplist file(s) and also group windows of that original program onto the program declaring itself as having that same AppId.

Some tools have been made to alternatively modify Windows shortcut (LNK) files to have an AppId of another program's to achieve the same effect. This aspect is covered in this [other page](https://github.com/chocmake/JumplistCreator/wiki/Changing-the-AppId-of-a-Windows-shortcut) of this wiki, covering some use cases.

## Resetting a jumplist

You can clear/reset a given program's jumplist by determining which file is responsible for that program's jumplist. If the jumplist contains recent files the easiest way to identify the program's ID is sorting the `AutomaticDestinations` directory by date modified then opening some file in the program and checking which file in that directory gets modified and noting its filename.

For example, File Explorer's jumplist is stored as `f01b4d95cf55d32a.automaticDestinations-ms`, as it only contains recent items (and pinned *Quick Access* directories). Removing this file will result in the recent items being cleared along with resetting the *Quick Access* pinned items back to their defaults.

> The IDs used for these jumplist filenames aren't the AppIds per se mentioned previously but a hash-like value [based on](https://www.hexacorn.com/blog/2013/04/30/jumplists-file-names-and-appid-calculator/) the AppId.