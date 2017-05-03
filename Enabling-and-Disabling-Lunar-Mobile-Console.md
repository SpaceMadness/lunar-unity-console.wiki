## Table of Contents
- [Enabling/Disabling plugin](#enablingdisabling-plugin)
  - [From Editor menu](#from-editor-menu)
  - [From Command line](#from-command-line)
  - [From Shell scripts](#from-shell-scripts)
- [Platform-Specific](#platform-specific)
  - [iOS](#ios)
  - [Android](#android)

## Enabling/Disabling plugin
You can enable/disable the plugin in Unity editor or from the command line.

### From Editor menu
- To disable:  
  Window ▶ Lunar Mobile Console ▶ Disable
- To enable:  
  Window ▶ Lunar Mobile Console ▶ Enable

### From Command line
- To disable:  
  ```<UNITY_BIN_PATH>  -quit -batchmode  -executeMethod LunarConsolePluginInternal.Installer.DisablePlugin```
- To enable:  
  ```<UNITY_BIN_PATH>  -quit -batchmode  -executeMethod LunarConsolePluginInternal.Installer.EnablePlugin```

```<UNITY_BIN_PATH>``` locations:
- Mac OS X: ```/Applications/Unity/Unity.app/Contents/MacOS/Unity```
- Windows: ```c:\Program Files\Unity\Editor\Unity.exe```
- Linux: _TBD_

### From Shell scripts
// TBD: check `Assets/LunarConsole/Editor/Automation` directory

## Platform-Specific

## iOS
- If **enabled**: the plugin source files would be injected into the generated Xcode project on a post build step.  
<img width="260" src="https://cloud.githubusercontent.com/assets/786644/14593542/6a8e6354-04e0-11e6-9372-501ab7e106cf.png">

- If **disabled**: the generated Xcode project would remain unchanged.  
<img width="260" src="https://cloud.githubusercontent.com/assets/786644/14593541/6a8e44a0-04e0-11e6-9278-24422215fbe3.png">  

**Important:** make sure to "replace" your generated Xcode project whenever you switch the plugin from enabled to disabled (or back). Failing to do so may lead to an unexpected result!  

<img width="404" src="https://cloud.githubusercontent.com/assets/786644/18031143/985708a4-6c87-11e6-995a-69073b6eff6b.png">

## Android
Working with Android is a bit tricky since Unity does not generate any intermediate projects (or at least no one uses this option). Toggling between **enabled** and **disabled** state will modify the import settings of `Assets/LunarConsole/Editor/Android/lunar-console.aar` file.  
- If **enabled**: the AAR file would be included into the final APK.  
<img width="675" src="https://cloud.githubusercontent.com/assets/786644/25650931/0acb5216-2f95-11e7-822c-bb77574e4837.png">

- If **disabled**: the AAR file would be excluded from the final APK.  
<img width="675" src="https://cloud.githubusercontent.com/assets/786644/25650932/0ad2152e-2f95-11e7-98fb-b90009210a30.png">