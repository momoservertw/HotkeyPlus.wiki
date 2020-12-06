**Index:**
- [General](#General)
- [Hotkey](#Hotkey)
***
```
Config-Version: 1
Debugging: false
Check-Updates: true
```
* **Config-Version** - The configuration version.
* **Debugging** - To print the debug messages in console.
* **Check-Updates** - Check the plugin version and updates when server started.
***
# General
```
General:
  Settings:
    Features:
      Hook:
        Vault: true
        PlayerPoints: true
        PlaceHolderAPI: true
  Custom-Commands:
    Settings:
      Log:
        Default:
          New-File: true
          To-Zip: true
        Custom:
          New-File: false
          To-Zip: true
          Path: "plugin//CustomLogs"
          Name: "latest"
  Groups:
    reward: "message: &6&lReward&c✤ &f%cmd_arg1%"
    awards: "message: &d✧ &f%cmd_arg1% &d✧"
    cgl: "broadcast: &6Congratulate &e%player% &6use &f%cmd_arg1% &8- &6Get the %cmd_arg2% &7<&f%cmd_arg3%&7>"
    money: "console: money give %player% %cmd_arg1%"
```
* **Settings**
  * **Hook** - The supported plugins. Changed these options need to restart the server. More information: [Dependence](https://github.com/momoservertw/HotkeyPlus/wiki/Dependence)
* **Custom Commands** - Commands can be executed by following types. More information: [Custom Commands](https://github.com/momoservertw/HotkeyPlus/wiki/Custom-Commands)
***
# Hotkey
To add cool hotkeys in your server.  
More information: [Hotkey](https://github.com/momoservertw/BarrierPlus/wiki/Hotkey)  
***