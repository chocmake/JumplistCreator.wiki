As touched on in the [overview page](https://github.com/chocmake/JumplistCreator/wiki) Windows associates which jumplists to use for which programs by their AppId. It also groups program windows together in a single taskbar item by checking the reported AppId.

This page covers how a Windows shortcut (LNK) file can be modified so it reports itself as a different AppId, to allow grouping windows of a specific program into that one taskbar item and also allowing it to inherit (or change) its jumplist menu.

> An AppId is [also known as](https://learn.microsoft.com/en-us/windows/configuration/store/find-aumid) an AppUserModelID (AUMID).

> [!TIP]
> This page is intended for advanced/power users.

## Example use cases

### Grouping PortableApps program windows into one taskbar item

Anyone familiar with [PortableApps](https://portableapps.com/)-released programs will know they contain a separate EXE launcher (eg: `MPC-HCPortable.exe` for their [MPC-HC Portable](https://portableapps.com/apps/music_video/mpc-hc-portable)). This is necessary to 'portablize' the underlying program contained in the `App` directory, by providing a wrapper for clean-up/redirection and prevent registry entries/files elsewhere being left behind.

When pinning this wrapper launcher to the taskbar since it doesn't share the AppId of the underlying program any time it's opened the actual program will appear as a secondary taskbar item, instead of having its Windows grouped into the launcher's taskbar item.

> PortableApps do offer an entirely separate program that does allow grouping related windows together in the same taskbar item but it requires always opening the program from it. Many users don't use this separate program and just use PortableApps programs directly from the regular executable.

This is where creating a Windows shortcut that reports itself as the desired AppId is useful: it allows all windows from that program to be instead grouped into the one taskbar item as expected.

### Adding custom jumplists to programs that lack them

Various programs either lack their own jumplists or only have recent items jumplists that offer limited functionality. In such cases it's variously possible to use the a modified Windows shortcut in addition to Jumplist Creator (with its ability to launch a different program on open) to effectively make a taskbar item that behaves like the original program's taskbar item but with a custom jumplist.

> Keep in mind if a program has an existing jumplist it varies how well this works. Some [tests below](#programs-tested-with-custom-appids--custom-jumplists) document my own experiences.

---

## Finding what AppId a program has

To get a full list of AppIds from installed programs you can open Powershell and run `Get-StartApps` ([official documentation](https://learn.microsoft.com/en-us/powershell/module/startlayout/get-startapps)). This will output a list like:

```
Name                                             AppID
----                                             -----
7-Zip File Manager                               {6D809377-6AF0-444B-8957-A3773F02200E}\7-Zip\7zFM.exe
7-Zip Help                                       {6D809377-6AF0-444B-8957-A3773F02200E}\7-Zip\7-zip.chm
Calculator                                       Microsoft.WindowsCalculator_8wekyb3d8bbwe!App
Camera                                           Microsoft.WindowsCamera_8wekyb3d8bbwe!App
...
```

The string in the right column is the program's AppId. As you can see from the 7-Zip example it doesn't have its own internal AppId so Windows has used its program path instead (the `{6D809377-6AF0-444B-8957-A3773F02200E}` is the GUID of `C:\Program Files`).

Not all programs will necessarily appear in this list though. If you have any non-installed/portable programs you'll need to find out what their AppId is. The best way to do this is to add a shortcut to its EXE in the Windows start menu and then re-run `Get-StartApps` and it'll report its AppId (most likely it'll report it as the full path to the EXE, which is a valid AppId).

---

## Using the Win7AppId tool

Win7AppId is a lightweight, open source command-line tool that takes a Windows shortcut LNK file and modifies it to contain an arbitrary AppId.

> [Source code](https://code.google.com/archive/p/win7appid/source/default/source) | [Download](https://code.google.com/archive/p/win7appid/downloads) (choose v1.1)

1. Download the `Win7AppId1.1.exe` above. Various mirrors exist of this program but the Google Code repo is the original.
2. In the directory you have the Win7AppId EXE within open CMD at the current location.
3. Type into the console window `Win7AppId1.1.exe` then press space, then drag your LNK file onto the console window to fill its path.
    - Then press space again and enter/paste in the AppId.
    - The console line should now look something like:
    ```
    Win7AppId1.1.exe "C:\My path\Some shortcut.lnk" <some AppId here>
    ```
4. Next press Enter to run and Win7AppId will modify the LNK and report what the prior AppId was and what the new AppId is.

That's it. Now you can drag that LNK into the taskbar to pin it and any windows of the program matching the AppId will be grouped into that new LNK's taskbar item.

---

## Examples

MPC-HC Portable with a modified Jumplist Creator shortcut:

https://github.com/user-attachments/assets/29b193b4-d9df-47c5-9863-f30e10c093a3

Here a shortcut to Jumplist Creator was made, then that LNK modified to have the AppId of the underlying `mpc-hc.exe` path. In Jumplist Creator it was then configured to launch `MPC-HCPortable.exe` when opened and also set up to pass files dropped onto it to MPC-HC Portable via the `DefaultLaunchActionDrop` [INI setting](https://github.com/chocmake/JumplistCreator/blob/main/docs/Customization.md#settings).

Effectively this makes the taskbar item behave like it was MPC-HC entirely. The only difference is now all the windows are grouped into a single taskbar item and there's also a custom jumplist.

---

## Programs tested with custom AppIds + custom jumplists

In my experience all the programs I've tested behave fine if just using an LNK modified with an a different AppId, since it's not affecting the jumplist but only how Windows groups together taskbar items. If you only want to group related windows together under a custom LNK then the following list isn't relevant.

The following list are specifically tests when *also* the LNK modified is a shortcut to Jumplist Creator in order to create a custom jumplist under the AppId of the different program. This table documents how it has behaved/any issues I've encountered.

> [!IMPORTANT]  
> Because any jumplists created from programs launched via an LNK will inherit the same `customDestination-ms` [jumplist file](https://github.com/chocmake/JumplistCreator/wiki) used by the original program it means that changes to the jumplist *replace* the original program's jumplist content. However you can restore a program's original jumplist typically by just [deleting](https://github.com/chocmake/JumplistCreator/wiki#resetting-a-jumplist) the associated `customDestinations-ms` file and letting the original program regenerate its original jumplist when opened.

> [!WARNING]  
> These just represent my own experiences. Any tests adding custom jumplists via a custom AppId LNK are at your own risk/responsibility.

| Program | Status |  Notes |
| - | - | - |
| File Explorer | Issues | When adding a custom jumplist it only works the first time then subsequently can't be updated. In Windows 11 the original recent files only jumplist can be reverted to by deleting its `f01b4d95cf55d32a.customDestinations-ms` file (keep in mind *Quick Access* shortcuts will be reset to defaults when doing so). |
| `HourglassPortable.exe` | Works | No problems |
| `MPC-HCPortable.exe` | Works | No problems. AppId is full path of `mpc-hc.exe` within the `App` directory. |
| `sublime_text.exe` | Issues | When adding a custom jumplist it only works the first time then subsequently can't be updated. In Windows 11 the original recent files only jumplist can be reverted to by deleting the `9c0b5be84aaf30a.customDestinations-ms` file (for Sublime Text 4 at least). |
| `VirtualBox.exe` | Works | No problems using with v7.x. Very useful for adding a custom jumplist to be able to quick launch a custom list of VMs and also include links to their shared folders directories. Jumplist Creator can also be set to open VirtualBox's GUI which will open under the same taskbar item. |
| `vivaldi.exe` | Issues | While custom jumplists work and can be updated when the browser is closed, upon launching the browser it will restore its original jumplist. Because of this there's no need to reset the `customDestinations-ms` file manually since the program does it by itself. |
