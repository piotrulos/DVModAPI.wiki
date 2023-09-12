This creates custom mod settings that uses in-game UI instead of UMM OnGUI. Because this settings uses vanilla UI elements it should be interactable in VR mode.

**For settings to be visible you need to have [Better Mod Menu UI](https://www.nexusmods.com/derailvalley/mods/422) installed**

## How to register mod settings
You need to first Setup ModSettings function, you can only create settings inside that function.

### Example
```csharp
static bool Load(UnityModManager.ModEntry m)
{          
    DVModAPI.Setup(m, FunctionType.ModSettings, MyModSettings);
    return true;
}
private static void MyModSettings()
{
    //Create your settings here
}
```
Any examples below that shows how to create settings are done inside `MyModSettings()` created using above example