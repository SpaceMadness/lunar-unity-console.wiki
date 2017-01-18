## Table of Contents
- [Actions](#actions)
  - [Using actions API](#using-actions-api)
  - [Using LunarConsoleActions component](#using-lunarconsoleactions-component)
- [Variables](#variables)

## Actions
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

##

## Variables
_TBD_