## Table of Contents
- [Actions](#actions)
  - [Using actions API](#using-actions-api)
  - [Using LunarConsoleActions component](#using-lunarconsoleactions-component)
- [Variables](#variables)

## Actions
'Actions' provide a quick and easy way to execute arbitrary methods from Lunar Mobile Console.  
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
    void Start()
    {
        LunarConsole.RegisterAction("Action-1", Action1);
        LunarConsole.RegisterAction("Action-2", Action2);
        LunarConsole.RegisterAction("Action-3", Action3);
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
<img width=540 src="https://cloud.githubusercontent.com/assets/786644/22051292/b403ab2c-dcf6-11e6-9f61-9e71363f0fba.png" />

### Using LunarConsoleActions component
- Select a ```GameObject``` from your scene and add ```Lunar Console Actions``` component to it:  
<img width=231 src="https://cloud.githubusercontent.com/assets/786644/22051500/7c500fd4-dcf8-11e6-86ea-cba749fba65e.png" />
- Use ```Add``` and ```Remove``` buttons to register and unregister actions:  
<img width=339 src="https://cloud.githubusercontent.com/assets/786644/22051739/2629078a-dcfa-11e6-971a-f990110dddeb.png" />
- Use ```Dont Destroy On Load``` checkbox to keep actions between scene loading

## Variables
_TBD_