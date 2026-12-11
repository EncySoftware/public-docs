# <a id="CAMAPI_DotnetHelper_HotkeyOnExecute"></a> Class HotkeyOnExecute

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Adapter over [ICamApiHotkeyOnExecute](CAMAPI.ApplicationMainForm.ICamApiHotkeyOnExecute.md) that casts the raw application
pointer to [ICamApiApplication](CAMAPI.Application.ICamApiApplication.md) and hides the delegate.

```csharp
public sealed class HotkeyOnExecute : ICamApiHotkeyOnExecute
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[HotkeyOnExecute](CAMAPI.DotnetHelper.HotkeyOnExecute.md)

#### Implements

[ICamApiHotkeyOnExecute](CAMAPI.ApplicationMainForm.ICamApiHotkeyOnExecute.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_DotnetHelper_HotkeyOnExecute__ctor_CAMAPI_DotnetHelper_OnHotkeyExecute_"></a> HotkeyOnExecute\(OnHotkeyExecute\)

Adapter over [ICamApiHotkeyOnExecute](CAMAPI.ApplicationMainForm.ICamApiHotkeyOnExecute.md).

```csharp
public HotkeyOnExecute(OnHotkeyExecute onExecute)
```

#### Parameters

`onExecute` [OnHotkeyExecute](CAMAPI.DotnetHelper.OnHotkeyExecute.md)

## Methods

### <a id="CAMAPI_DotnetHelper_HotkeyOnExecute_Execute_System_Object_"></a> Execute\(object\)

Called by the host when the hotkey's shortcut is pressed.

```csharp
public void Execute(object application)
```

#### Parameters

`application` [object](https://learn.microsoft.com/dotnet/api/system.object)

