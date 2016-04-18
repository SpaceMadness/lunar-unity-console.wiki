## Table of Contents
- [Usage](#usage)
  - [Editor menu](#editor-menu)
  - [Command line](#command-line)
  - [Shell scripts](#shell-scripts)
- [Platform-Specific](#platform-specific)
  - [iOS]()
  - [Android]()

## Usage
You can enable/disable the plugin in Unity editor or from the command line.

###Editor menu
- To disable:  
  Window ▶ Lunar Mobile Console ▶ Disable
- To re-enable:  
  Window ▶ Lunar Mobile Console ▶ Enable
  
###Command line
- To disable:  
  ```<UNITY_BIN_PATH>  -quit -batchmode  -executeMethod LunarConsolePluginInternal.Installer.DisablePlugin```
- To enable:  
  ```<UNITY_BIN_PATH>  -quit -batchmode  -executeMethod LunarConsolePluginInternal.Installer.EnablePlugin```

```<UNITY_BIN_PATH>``` locations:
- Mac OS X: ```/Applications/Unity/Unity.app/Contents/MacOS/Unity```
- Windows: ```c:\Program Files\Unity\Editor\Unity.exe```
- Linux: _TBD_

###Shell scripts
// TBD



##Platform-Specific
##iOS
If enabled (left image) the plugin source files would be injected into the generated Xcode project on a post build step.  
If disabled (right image) the generated Xcode project would remain unchanged.  
<img width="260" src="https://cloud.githubusercontent.com/assets/786644/14593542/6a8e6354-04e0-11e6-9372-501ab7e106cf.png">
<img width="260" src="https://cloud.githubusercontent.com/assets/786644/14593541/6a8e44a0-04e0-11e6-9278-24422215fbe3.png">  

**Important:** make sure to "replace" your generated Xcode project whenever you switch the plugin from enabled to disabled (or back). Failing to do so may lead to an unexpected result!  

<img width="405" src="https://cloud.githubusercontent.com/assets/786644/14593655/049da558-04e2-11e6-8e03-d1fb3009a800.png">

##Android