# <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindowOnClose"></a> Class CamApiInspectorWindowOnClose

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Class as storage for delegate to be called when dialog window is closed

```csharp
public class CamApiInspectorWindowOnClose : ICAMAPI_UIDialogWindowOnClose
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CamApiInspectorWindowOnClose](CAMAPI.UIDialogs.DotnetHelper.CamApiInspectorWindowOnClose.md)

#### Implements

[ICAMAPI\_UIDialogWindowOnClose](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindowOnClose.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindowOnClose__ctor"></a> CamApiInspectorWindowOnClose\(\)

```csharp
public CamApiInspectorWindowOnClose()
```

## Properties

### <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindowOnClose_OnCloseDelegate"></a> OnCloseDelegate

Delegate to be called when dialog window is closed

```csharp
public OnDialogWindowClose? OnCloseDelegate { get; set; }
```

#### Property Value

 [OnDialogWindowClose](CAMAPI.UIDialogs.DotnetHelper.OnDialogWindowClose.md)?

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindowOnClose_OnClose_CAMAPI_UIDialogs_TUIButtonType_"></a> OnClose\(TUIButtonType\)

Just call delegate

```csharp
public void OnClose(TUIButtonType button)
```

#### Parameters

`button` [TUIButtonType](CAMAPI.UIDialogs.TUIButtonType.md)

