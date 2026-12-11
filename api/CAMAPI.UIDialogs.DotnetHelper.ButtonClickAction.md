# <a id="CAMAPI_UIDialogs_DotnetHelper_ButtonClickAction"></a> Class ButtonClickAction

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Wrapper over [IButtonClickAction](STCustomPropTypes.IButtonClickAction.md) to hide delegates

```csharp
public class ButtonClickAction : IButtonClickAction
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ButtonClickAction](CAMAPI.UIDialogs.DotnetHelper.ButtonClickAction.md)

#### Implements

[IButtonClickAction](STCustomPropTypes.IButtonClickAction.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_UIDialogs_DotnetHelper_ButtonClickAction__ctor_CAMAPI_UIDialogs_DotnetHelper_OnButtonClickAction_"></a> ButtonClickAction\(OnButtonClickAction\)

Wrapper over [IButtonClickAction](STCustomPropTypes.IButtonClickAction.md) to hide delegates

```csharp
public ButtonClickAction(OnButtonClickAction action)
```

#### Parameters

`action` [OnButtonClickAction](CAMAPI.UIDialogs.DotnetHelper.OnButtonClickAction.md)

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_ButtonClickAction_DoAction"></a> DoAction\(\)

Execute delegate to handle button click in dialog window

```csharp
public void DoAction()
```

