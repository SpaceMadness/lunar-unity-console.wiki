## Table of Contents
- [Actions](#actions)
  - [Using actions API](#using-actions-api)
  - [Using LunarConsoleAction component](#using-lunarconsoleaction-component)
- [Variables](#variables)
  - [Defining Variables](#defining-variables)
  - [Using Variables](#using-variables)
  - [Listening For Variable Changes](#listening-for-variable-changes)

## Actions
'Actions' provide a quick and easy way to execute arbitrary methods with Lunar Mobile Console.  
[![quick actions](https://cloud.githubusercontent.com/assets/786644/22051862/10918e3c-dcfb-11e6-8e32-e6c14d991d37.png)](https://youtu.be/ewK_SYtvxEA)

### Using actions API
You can register/unregister actions using the following API calls:
- ```LunarConsole.RegisterAction(name, callback)``` - registers action with name and callback
- ```LunarConsole.UnregisterAction(callback)``` - unregisters action with specified callback
- ```LunarConsole.UnregisterAction(name)``` - unregisters action with specified name
- ```LunarConsole.UnregisterAllActions(target)``` - unregisters ALL actions with specified target
  
**Example:**
```
using UnityEngine;
using LunarConsolePlugin;

public class TestActions : MonoBehaviour
{
![Screenshot_20230706-172844](https://github.com/SpaceMadness/lunar-unity-console/assets/138212752/d1bea10e-dcd2-4f5a-b771-09a4f3cb2d4f)

    void Start()
    {
        LunarConsole.RegisterAction("My Action 1", Action1);
        LunarConsole.RegisterAction("My Action 2", Action2);
        LunarConsole.RegisterAction("My Action 3", Action3);
    }

    void OnDestroy()
    {
        LunarConsole.UnregisterAllActions(this); // don't forget to unregister!
    }

    void Action1()
    {
        ...
    }

    void Action2()
    {
        ...
    }

    void Action3()
    {
        ...
    }
}
```
<img width=320 src="https://cloud.githubusercontent.com/assets/786644/22536723/d2c78a10-e8b8-11e6-8219-c34619300486.PNG"/>

### Using LunarConsoleAction component

- Select a `GameObject` from your scene and add `Lunar Console Action` component to it:  
  <img width=231 src="https://user-images.githubusercontent.com/786644/29490449-7bf61654-84f1-11e7-9703-40c24d739c35.png" />  
- Use `+` and `-` buttons to add and remove delegates:  
  <img width=385 src="https://user-images.githubusercontent.com/786644/29490467-2d81b54a-84f2-11e7-8c70-086d232d7eb9.png" />  
  The following delegate signatures are supported:  
  - `public void DoSomething()`  
  - `public void DoSomething(bool value)`  
  - `public void DoSomething(int value)`  
  - `public void DoSomething(float value)`  
  - `public void DoSomething(string value)`  
  - `public void DoSomething(UnityEngine.Object value)`  
  - `public bool MyProperty { get; set; }`  
  - `public int MyProperty { get; set; }`  
  - `public float MyProperty { get; set; }`  
  - `public string MyProperty { get; set; }`  
  - `public UnityEngine.Object MyProperty { get; set; }`  

## Variables

Config variable (cvar) represents a value you can change from the console window while running your game on a mobile device.  

[![variables](https://cloud.githubusercontent.com/assets/786644/22536497/0511b01a-e8b7-11e6-8486-53a601de6484.png)](https://youtu.be/j1XdmPtzNFo)

### Defining variables
  
It's recommended to keep all your config variables in a single file: `Scripts/Variables.cs`
```
using LunarConsolePlugin;

public enum MyEnum
{
    One,
    Two,
    Three
}

[CVarContainer]
public static class Variables
{
    public static readonly CVar myBool = new CVar("My boolean value", true);
    public static readonly CVar myFloat = new CVar("My float value", 3.14f);
    public static readonly CVar myInt = new CVar("My integer value", 10);
    public static readonly CVar myString = new CVar("My string value", "Test");
    public static readonly CEnumVar<MyEnum> myEnum = new CEnumVar<MyEnum>("My enum value", MyEnum.Two);
}
```
Result:  
<img src="https://user-images.githubusercontent.com/786644/89699011-518b7280-d8f2-11ea-8079-d84863536a74.png" width=320/>

**IMPORTANT:** Don't forget to add `CVarContainer` attribute to the class.

### Using Variables
You can use the value of a variable with an implicit casts:
```
// implicit cast to bool
if (Variables.myBool)
{
    ...
}

// implicit cast to int
int intValue = 10 * Variables.myInt;

// implicit cast to float
float intValue = 2 * Variables.myFloat;

// implicit cast to string
string value = "My value: " + Variables.myString;
```

### Listening For Variable Changes
You can register delegates and get notified whenever the value is changed:
```
myVar.AddDelegate((value) => {
	Debug.Log("New value is " + value);
});
```
Don't forget to remove the delegate to avoid memory leaks (would be changed to weak references in the future)
```
myVar.RemoveDelegates(target);
```