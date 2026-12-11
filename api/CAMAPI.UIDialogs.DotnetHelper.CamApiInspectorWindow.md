# <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindow"></a> Class CamApiInspectorWindow

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Wrapper over [ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md) to hide delegates
and make it easier to use

```csharp
public class CamApiInspectorWindow : IDisposable
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CamApiInspectorWindow](CAMAPI.UIDialogs.DotnetHelper.CamApiInspectorWindow.md)

#### Implements

[IDisposable](https://learn.microsoft.com/dotnet/api/system.idisposable)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindow__ctor"></a> CamApiInspectorWindow\(\)

Create instance, when we have access to extension manager. He already
knows how to create instances of [ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md)

```csharp
public CamApiInspectorWindow()
```

## Properties

### <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindow_Caption"></a> Caption

Title of the window

```csharp
public string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindow_Dispose"></a> Dispose\(\)

Release COM objects

```csharp
public void Dispose()
```

### <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindow_Refresh"></a> Refresh\(\)

Show the current values of the properties after the extension changed them itself

```csharp
public void Refresh()
```

### <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindow_SetButtons_System_UInt16_"></a> SetButtons\(ushort\)

Set buttons to inspector. Use [TUIButtonType](CAMAPI.UIDialogs.TUIButtonType.md), cast to ushort, to set buttons

```csharp
public void SetButtons(ushort buttons)
```

#### Parameters

`buttons` [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

### <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindow_SetPropIterator_STCustomPropTypes_IST_CustomPropIterator_"></a> SetPropIterator\(IST\_CustomPropIterator\)

Set iterator to inspector

```csharp
public void SetPropIterator(IST_CustomPropIterator iterator)
```

#### Parameters

`iterator` [IST\_CustomPropIterator](STCustomPropTypes.IST_CustomPropIterator.md)

### <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindow_SetPropIterator_CAMAPI_UIDialogs_DotnetHelper_SimplePropIterator_"></a> SetPropIterator\(SimplePropIterator\)

Set iterator to inspector. Use [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md) to create wrapperIterator

```csharp
public void SetPropIterator(SimplePropIterator wrapperIterator)
```

#### Parameters

`wrapperIterator` [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

### <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindow_SetPropIteratorGetter_CAMAPI_UIDialogs_IPropIteratorGetter_"></a> SetPropIteratorGetter\(IPropIteratorGetter\)

Set iterator to inspector

```csharp
public void SetPropIteratorGetter(IPropIteratorGetter propIteratorGetter)
```

#### Parameters

`propIteratorGetter` [IPropIteratorGetter](CAMAPI.UIDialogs.IPropIteratorGetter.md)

### <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindow_Show_CAMAPI_UIDialogs_DotnetHelper_OnDialogWindowClose_"></a> Show\(OnDialogWindowClose\)

Show inspector window

```csharp
public void Show(OnDialogWindowClose onClose)
```

#### Parameters

`onClose` [OnDialogWindowClose](CAMAPI.UIDialogs.DotnetHelper.OnDialogWindowClose.md)

### <a id="CAMAPI_UIDialogs_DotnetHelper_CamApiInspectorWindow_Show"></a> Show\(\)

Show inspector window

```csharp
public TUIButtonType Show()
```

#### Returns

 [TUIButtonType](CAMAPI.UIDialogs.TUIButtonType.md)

Button, user has chosen

