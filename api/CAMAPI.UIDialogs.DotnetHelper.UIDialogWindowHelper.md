# <a id="CAMAPI_UIDialogs_DotnetHelper_UIDialogWindowHelper"></a> Class UIDialogWindowHelper

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Helper functions for [ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md)

```csharp
public static class UIDialogWindowHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[UIDialogWindowHelper](CAMAPI.UIDialogs.DotnetHelper.UIDialogWindowHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_UIDialogWindowHelper_GetPropIterator_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow__"></a> GetPropIterator\(ComWrapper<ICAMAPI\_UIDialogWindow\>\)

Get [IST\_CustomPropIterator](STCustomPropTypes.IST_CustomPropIterator.md) from dialog window

```csharp
public static ComWrapper<IST_CustomPropIterator> GetPropIterator(this ComWrapper<ICAMAPI_UIDialogWindow> dialogWindow)
```

#### Parameters

`dialogWindow` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IST\_CustomPropIterator](STCustomPropTypes.IST_CustomPropIterator.md)\>

### <a id="CAMAPI_UIDialogs_DotnetHelper_UIDialogWindowHelper_GetPropIteratorGetter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow__"></a> GetPropIteratorGetter\(ComWrapper<ICAMAPI\_UIDialogWindow\>\)

Get [IPropIteratorGetter](CAMAPI.UIDialogs.IPropIteratorGetter.md) from dialog window

```csharp
public static ComWrapper<IPropIteratorGetter> GetPropIteratorGetter(this ComWrapper<ICAMAPI_UIDialogWindow> dialogWindow)
```

#### Parameters

`dialogWindow` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IPropIteratorGetter](CAMAPI.UIDialogs.IPropIteratorGetter.md)\>

### <a id="CAMAPI_UIDialogs_DotnetHelper_UIDialogWindowHelper_Refresh_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow__"></a> Refresh\(ComWrapper<ICAMAPI\_UIDialogWindow\>\)

Show the current values of the properties without recreating the window, after the extension changed them
itself. Call it on the CAM main thread

```csharp
public static void Refresh(this ComWrapper<ICAMAPI_UIDialogWindow> dialogWindow)
```

#### Parameters

`dialogWindow` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md)\>

### <a id="CAMAPI_UIDialogs_DotnetHelper_UIDialogWindowHelper_SetPropIterator_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow__CAMAPI_DotnetHelper_ComWrapper_STCustomPropTypes_IST_CustomPropIterator__"></a> SetPropIterator\(ComWrapper<ICAMAPI\_UIDialogWindow\>, ComWrapper<IST\_CustomPropIterator\>\)

Set [IST\_CustomPropIterator](STCustomPropTypes.IST_CustomPropIterator.md) to dialog window

```csharp
public static void SetPropIterator(this ComWrapper<ICAMAPI_UIDialogWindow> dialogWindow, ComWrapper<IST_CustomPropIterator> propIterator)
```

#### Parameters

`dialogWindow` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md)\>

`propIterator` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IST\_CustomPropIterator](STCustomPropTypes.IST_CustomPropIterator.md)\>

### <a id="CAMAPI_UIDialogs_DotnetHelper_UIDialogWindowHelper_SetPropIteratorGetter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UIDialogs_IPropIteratorGetter__"></a> SetPropIteratorGetter\(ComWrapper<ICAMAPI\_UIDialogWindow\>, ComWrapper<IPropIteratorGetter\>\)

Set [IPropIteratorGetter](CAMAPI.UIDialogs.IPropIteratorGetter.md) to dialog window

```csharp
public static void SetPropIteratorGetter(this ComWrapper<ICAMAPI_UIDialogWindow> dialogWindow, ComWrapper<IPropIteratorGetter> propIteratorGetter)
```

#### Parameters

`dialogWindow` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md)\>

`propIteratorGetter` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IPropIteratorGetter](CAMAPI.UIDialogs.IPropIteratorGetter.md)\>

### <a id="CAMAPI_UIDialogs_DotnetHelper_UIDialogWindowHelper_Show_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow__"></a> Show\(ComWrapper<ICAMAPI\_UIDialogWindow\>\)

Show dialog window in non-modal mode

```csharp
public static void Show(this ComWrapper<ICAMAPI_UIDialogWindow> dialogWindow)
```

#### Parameters

`dialogWindow` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md)\>

### <a id="CAMAPI_UIDialogs_DotnetHelper_UIDialogWindowHelper_ShowModal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow__"></a> ShowModal\(ComWrapper<ICAMAPI\_UIDialogWindow\>\)

Show dialog window in modal mode

```csharp
public static TUIButtonType ShowModal(this ComWrapper<ICAMAPI_UIDialogWindow> dialogWindow)
```

#### Parameters

`dialogWindow` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md)\>

#### Returns

 [TUIButtonType](CAMAPI.UIDialogs.TUIButtonType.md)

