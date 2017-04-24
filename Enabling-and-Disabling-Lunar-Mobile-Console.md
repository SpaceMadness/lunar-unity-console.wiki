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
Working with Android is a bit tricky since Unity does not generate any intermediate projects (or at least no one uses this option). Toggling between **enabled** and **disabled** state will modify your project's `Plugins` directory.  
- If **enabled**: the plugin source files would be imported into `Assets/Plugins/Android/LunarConsole` directory (you can safely add it into 'ignored' files in your version control system).  
<img width="498" src="https://cloud.githubusercontent.com/assets/786644/14593837/6ca7c29e-04e4-11e6-9413-14714cd5a21c.png">

- If **disabled**: the imported files will be automatically removed.  
<img width="498" src="https://cloud.githubusercontent.com/assets/786644/14593836/6c94f164-04e4-11e6-8000-c0ed3dd33c43.png">