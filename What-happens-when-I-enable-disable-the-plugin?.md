#Enabling/Disabling Lunar Mobile Console

## Table of Contents
- [How to enable/disable](#how-to-enabledisable)
  - [Editor menu](#editor-menu)
  - [Command line](#command-line)

## How to enable/disable
You can enable/disable the plugin in Unity editor or from the command line.

###Editor menu:
- To disable:  
  Window ▶ Lunar Mobile Console ▶ Disable
- To re-enable:  
  Window ▶ Lunar Mobile Console ▶ Enable
  
###Command line:
- To disable:  
  ```<UNITY_BIN_PATH>  -quit -batchmode  -executeMethod LunarConsolePluginInternal.Installer.DisablePlugin```
- To enable:  
  ```<UNITY_BIN_PATH>  -quit -batchmode  -executeMethod LunarConsolePluginInternal.Installer.EnablePlugin```

```<UNITY_BIN_PATH>``` locations:
- Mac OS X: ```/Applications/Unity/Unity.app/Contents/MacOS/Unity```
- Windows: ```c:\Program Files\Unity\Editor\Unity.exe```
- Linux: _TBD_

When disabled, the plugin files and resources would NOT appear in the generated native application.