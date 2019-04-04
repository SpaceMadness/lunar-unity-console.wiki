## Table of Contents
- [Before you start](#before-you-start)
- [Android](#android)
  - [java.lang.ClassNotFoundException: spacemadness.com.lunarconsole.console.ConsolePlugin](#javalangclassnotfoundexception-spacemadnesscomlunarconsoleconsoleconsoleplugin)
  - [Unable to merge android manifests](#unable-to-merge-android-manifests)
  - [Major version 52 is newer than 51, the highest major version supported by this compiler](#major-version-52-is-newer-than-51-the-highest-major-version-supported-by-this-compiler)
  - [Swipe gesture does not open the console on Android but works on iOS](#swipe-gesture-does-not-open-the-console-on-android-but-works-on-ios)
  - [Duplicate file drawable-hdpi-v4 and drawable-hdpi](#duplicate-file-drawable-hdpi-v4-and-drawable-hdpi)
  - [FileNotFoundException: Could not load file or assembly 'GooglePlayServices' or one of its dependencies. The system cannot find the file specified](#filenotfoundexception-could-not-load-file-or-assembly-googleplayservices-or-one-of-its-dependencies-the-system-cannot-find-the-file-specified)
- [iOS](#ios)
  - [\[Xcode\] 'Duplicate interface declaration for class' or 'Property has a previous declaration'](#xcode-duplicate-interface-declaration-for-class-or-property-has-a-previous-declaration)
  - [\[Xcode\] 'Interface Builder could not open the document because it does not exist'](#xcode-interface-builder-could-not-open-the-document-because-it-does-not-exist)
- [Unity Editor](#unity-editor)
  - [Unity Editor hangs or crashes after I add Lunar Mobile Console](#unity-editor-hangs-or-crashes-after-i-add-lunar-mobile-console)
- [Unity Cloud Build](#unity-cloud-build)
  - [\[Unity\] error CS2001: Source File \`Assets/LunarConsole/\*\*/*.cs\` could not be found](#unity-error-cs2001-source-file-assetslunarconsolecs-could-not-be-found)
- [Misc](#misc)
  - [Swipe gesture does not open the console](#swipe-gesture-does-not-open-the-console)
  - [I'm using swipe down with two fingers already in my game](#im-using-swipe-down-with-two-fingers-already-in-my-game)
- [Something is terribly wrong and I don't know what to do](#something-is-terribly-wrong-and-i-dont-know-what-to-do)

## Before you start
Please, follow these "prep" steps before requesting a technical support:
- Re-install the plugin:
  - Remove ```Assets/LunarConsole``` and ```Assets/Plugins/Android/LunarConsole``` folder from the project.
  - Import the latest plugin version from the Asset Store: [https://www.assetstore.unity3d.com/en/#!/content/43800](https://www.assetstore.unity3d.com/en/#!/content/43800)
  - Make a "clean" build.
- Create a new Unity project and check if the plugin works on your device.
- **Android only**: remove your custom AndroidManifest.xml file and check if it resolves the issue.

Add the following info when reporting an issue:
- Scripting Backend (Mono/IL2CPP/.NET)
- iOS/Android version
- Device model
- Unity version
- Host OS version
- The list of the 3rd party plugins you use in the project
- **iOS only**: Xcode version

## Android
### java.lang.ClassNotFoundException: spacemadness.com.lunarconsole.console.ConsolePlugin
Re-install the plugin.

### Unable to merge android manifests
Search for all `AndroidManifest.xml` files in your Assets folder. Open these files and you need to have the same number for `minSdkVersion` and the same number for `targetSdkVersion` for all files.

### Major version 52 is newer than 51, the highest major version supported by this compiler
- Download and install Oracle JDK 8: [http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- Select the new JDK location in Unity Preferences: [https://docs.unity3d.com/Manual/Preferences.html](https://docs.unity3d.com/Manual/Preferences.html)

### Swipe gesture does not open the console on Android but works on iOS
Disable and re-enable the plugin (in order to update `Plugins/Android/LunarConsole` directory). For more info see the following guide:
- [Enabling and Disabling Lunar Mobile Console](https://github.com/SpaceMadness/lunar-unity-console/wiki/Enabling-and-Disabling-Lunar-Mobile-Console)

### Duplicate file drawable-hdpi-v4 and drawable-hdpi
This issue may occur if you're updating from v0.4.x to v0.5.0+. Fix: remove ```Assets/LunarConsole``` and ```Assets/Plugins/Android/LunarConsole``` folders and import the plugin again.

### FileNotFoundException: Could not load file or assembly 'GooglePlayServices' or one of its dependencies. The system cannot find the file specified
This error message occurs when using [Google Play Games plugin for Unity](https://github.com/playgameservices/play-games-plugin-for-unity). It's a known Google Play Games bug and does not affect Lunar Mobile Console or any other plugins.
- [Github issue ticket](https://github.com/playgameservices/play-games-plugin-for-unity/issues/1087)
- [Forum discussion](http://forum.unity3d.com/threads/lunar-mobile-console-high-performance-unity-ios-android-logger-built-with-native-platform-ui.347650/page-2#post-2601017)

## iOS
### \[Xcode\] 'Duplicate interface declaration for class' or 'Property has a previous declaration'
Remove the generated Xcode project and build iOS target again (or simply replace the project on export):    
<img width="404" src="https://cloud.githubusercontent.com/assets/786644/18031143/985708a4-6c87-11e6-995a-69073b6eff6b.png">
### \[Xcode\] 'Interface Builder could not open the document because it does not exist'
Most likely to happen when you export Xcode project on one machine and move it to another machine for building (export on Windows and build on Mac).  
**Solution**: add `LUNAR_CONSOLE_EXPORT_IOS_FILES` define to your project. For more information see [Platform custom #defines](https://docs.unity3d.com/Manual/PlatformDependentCompilation.html)

## Unity Editor

### Unity Editor hangs or crashes after I add Lunar Mobile Console
Remove Unity temp files and re-open the project:  
- If you're using `git` run the following command from the project's root (**make sure to commit all your changes before doing that**):  
  ```git clean -x -f -d```
- If you're not using `git` remove the following files:
  ```
  /Library
  /Temp
  /Obj
  /Build
  /Builds/
  
  /.vs
  
  ExportedObj/
  .consulo/
  *.csproj
  *.unityproj
  *.sln
  *.suo
  *.tmp
  *.user
  *.userprefs
  *.pidb
  *.booproj
  *.svd
  *.pdb
  ```

## Unity Cloud Build
### \[Unity\] error CS2001: Source File \`Assets/LunarConsole/\*\*/*.cs\` could not be found
There're might be some "leftover" files from the previous plugin versions. Performing `Clean Build All` usually fixes that.  
![Clean Build All](https://cloud.githubusercontent.com/assets/786644/22991770/48255ada-f372-11e6-961b-eb3f49244a16.png)  

## Misc

### Swipe gesture does not open the console
- Make sure that the plugin is properly installed and initialized.
- Check the application output to see any exception (using [Android LogCat](http://developer.android.com/tools/debugging/debugging-log.html) or [Xcode Device Console](https://developer.apple.com/library/ios/qa/qa1747/_index.html)).
- **Android only**: make sure you use `UnityPlayerActivity` instead of `UnityPlayerNativeActivity`. See [forum discussion](http://forum.unity3d.com/threads/lunar-mobile-console-high-performance-unity-ios-android-logger-built-with-native-platform-ui.347650/page-2#post-2396950) for more details.

### I'm using swipe down with two fingers already in my game
Disable touch gesture in the plugin script settings and use API calls to open/close the console. See [Usage](https://github.com/SpaceMadness/lunar-unity-console#usage) for details.

## Something is terribly wrong and I don't know what to do
Please, post your question on the official forum [thread](http://forum.unity3d.com/threads/lunar-mobile-console-high-performance-unity-ios-android-logger-built-with-native-platform-ui.347650/), open a [ticket](https://github.com/SpaceMadness/lunar-unity-console/issues) or send e-mail to [lunar.plugin@gmail.com](mailto:lunar.plugin@gmail.com). Most inquiries are resolved in a couple of hours!