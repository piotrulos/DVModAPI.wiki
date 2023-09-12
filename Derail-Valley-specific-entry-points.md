DV specific Entry Points must be setup in your main Load function (UMM entry point)
It is done using `DVModAPI.Setup()` function        

# OnGameLoad
This entry point allows you to execute your code after loading screen finishes it work.

## Example code
```csharp
static bool Load(UnityModManager.ModEntry m) //Your main UMM function
{          
    //Setup your OnGameLoad (you can name MyOnGameLoad whatever you want)
    DVModAPI.Setup(m, FunctionType.OnGameLoad, MyOnGameLoad);
    return true;
}
private static void MyOnGameLoad()
{
    //Do something after Loading screen finishes
}
```

# OnMenuLoad
This function may sound redundant to UMM Load, but it's not, UMM Load is executed before Main Menu UI is fully loaded.   
**OnMenuLoad** solves that, it is loaded after Main Menu is fully loaded, also has flag that you can check if it was called when someone returned to main menu from Game. (so you don't have to load stuff twice that may be already loaded)

## Example code
```csharp
static bool Load(UnityModManager.ModEntry m)  //Your main UMM function
{          
    DVModAPI.Setup(m, FunctionType.OnMenuLoad, MyOnMenuLoad);
    return true;
}
private static void MyOnMenuLoad(bool returnedToMenu)
{
    //Do something when main menu is fully loaded
}
```

# OnSave
This function is executed when Game is about to save, so you can use it to synchronize something you want to save when actual game saves.

## Example code
```csharp
static bool Load(UnityModManager.ModEntry m)  //Your main UMM function
{          
    DVModAPI.Setup(m, FunctionType.OnSave, MyOnSave);
    return true;
}
private static void MyOnSave()
{
    //Do something when game saves
}
```