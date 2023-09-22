Easy way to display in game popups (confirm, cancel, etc...)    
(Uses prefabs already available in game for popups)

## DVModUI.ShowPopupMessage
```csharp
ShowPopupMessage(string message, Action ifClosed = null)
```
**message** - message to display       
**ifClosed** - (Optional) Action to execute if button was pressed.


### Usage Examples 
```csharp
DVModUI.ShowPopupMessage("This is popup message");
```
**Result**    
![obraz](https://github.com/piotrulos/DVModAPI/assets/4009096/738e628c-c891-43cb-aa0c-97d9387e703a)

## DVModUI.ShowPopupMessage
```csharp
ShowYesNoMessage(string message, Action ifConfirm)
```
**message** - message to display       
**ifConfirm** - Action to execute if "confirm" button was pressed.


### Usage Examples 
```csharp
DVModUI.ShowYesNoMessage("This is \"Yes No\" message", DoSomethingIfConfirm);
```
**Result**    
![obraz](https://github.com/piotrulos/DVModAPI/assets/4009096/b88fdc2c-c93f-40c1-b6eb-41d178c1e366)
