# <a id="CAMIPC_DotnetHelper_ProgressIndicatorHelper"></a> Class ProgressIndicatorHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcProgressIndicator](CAMIPC.ApplicationMainForm.ICamIpcProgressIndicator.md) — drives the
native status-bar progress indicator of a running CAM instance over IPC.

```csharp
public static class ProgressIndicatorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ProgressIndicatorHelper](CAMIPC.DotnetHelper.ProgressIndicatorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ProgressIndicatorHelper_CreateProcessIndicator_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__System_String_"></a> CreateProcessIndicator\(ComWrapper<ICamIpcApplicationMainForm\>, string\)

Create a controller for the native progress indicator. Call
[Show(ComWrapper\<ICamIpcProgressIndicator\>)](CAMIPC.DotnetHelper.ProgressIndicatorHelper.md#CAMIPC_DotnetHelper_ProgressIndicatorHelper_Show_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator__) on the result to occupy the status bar, then push
progress via SetPercent/SetCaption.

```csharp
public static ComWrapper<ICamIpcProgressIndicator> CreateProcessIndicator(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom, string caption)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProgressIndicator](CAMIPC.ApplicationMainForm.ICamIpcProgressIndicator.md)\>

### <a id="CAMIPC_DotnetHelper_ProgressIndicatorHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator__"></a> GetCaption\(ComWrapper<ICamIpcProgressIndicator\>\)

Current status caption.

```csharp
public static string GetCaption(this ComWrapper<ICamIpcProgressIndicator> indicatorCom)
```

#### Parameters

`indicatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProgressIndicator](CAMIPC.ApplicationMainForm.ICamIpcProgressIndicator.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProgressIndicatorHelper_GetPercent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator__"></a> GetPercent\(ComWrapper<ICamIpcProgressIndicator\>\)

Current completion percent (0..100).

```csharp
public static int GetPercent(this ComWrapper<ICamIpcProgressIndicator> indicatorCom)
```

#### Parameters

`indicatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProgressIndicator](CAMIPC.ApplicationMainForm.ICamIpcProgressIndicator.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProgressIndicatorHelper_Hide_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator__"></a> Hide\(ComWrapper<ICamIpcProgressIndicator\>\)

Hide the indicator and release the status bar. Throws if the indicator is
not currently occupying the status bar.

```csharp
public static void Hide(this ComWrapper<ICamIpcProgressIndicator> indicatorCom)
```

#### Parameters

`indicatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProgressIndicator](CAMIPC.ApplicationMainForm.ICamIpcProgressIndicator.md)\>

### <a id="CAMIPC_DotnetHelper_ProgressIndicatorHelper_RegisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator__System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_"></a> RegisterHandler\(ComWrapper<ICamIpcProgressIndicator\>, string, ICamIpcEventHandler, ICamIpcEventListener\)

Register a handler for progress indicator events (Show/Hide/Break/Progress).

```csharp
public static void RegisterHandler(this ComWrapper<ICamIpcProgressIndicator> indicatorCom, string handlerIdent, ICamIpcEventHandler handler, ICamIpcEventListener listener)
```

#### Parameters

`indicatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProgressIndicator](CAMIPC.ApplicationMainForm.ICamIpcProgressIndicator.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

### <a id="CAMIPC_DotnetHelper_ProgressIndicatorHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator__System_String_"></a> SetCaption\(ComWrapper<ICamIpcProgressIndicator\>, string\)

Set the status caption shown next to the indicator. Throws if the
indicator is not currently occupying the status bar.

```csharp
public static void SetCaption(this ComWrapper<ICamIpcProgressIndicator> indicatorCom, string caption)
```

#### Parameters

`indicatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProgressIndicator](CAMIPC.ApplicationMainForm.ICamIpcProgressIndicator.md)\>

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProgressIndicatorHelper_SetPercent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator__System_Int32_"></a> SetPercent\(ComWrapper<ICamIpcProgressIndicator\>, int\)

Set completion percent (0..100). Throws if the indicator is not currently
occupying the status bar.

```csharp
public static void SetPercent(this ComWrapper<ICamIpcProgressIndicator> indicatorCom, int percent)
```

#### Parameters

`indicatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProgressIndicator](CAMIPC.ApplicationMainForm.ICamIpcProgressIndicator.md)\>

`percent` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProgressIndicatorHelper_Show_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator__"></a> Show\(ComWrapper<ICamIpcProgressIndicator\>\)

Show the indicator and occupy the status bar. Throws if the status bar is
already used by another running process.

```csharp
public static void Show(this ComWrapper<ICamIpcProgressIndicator> indicatorCom)
```

#### Parameters

`indicatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProgressIndicator](CAMIPC.ApplicationMainForm.ICamIpcProgressIndicator.md)\>

### <a id="CAMIPC_DotnetHelper_ProgressIndicatorHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator__System_String_"></a> UnregisterHandler\(ComWrapper<ICamIpcProgressIndicator\>, string\)

Unregister a previously registered progress indicator event handler.

```csharp
public static void UnregisterHandler(this ComWrapper<ICamIpcProgressIndicator> indicatorCom, string handlerIdent)
```

#### Parameters

`indicatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProgressIndicator](CAMIPC.ApplicationMainForm.ICamIpcProgressIndicator.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

