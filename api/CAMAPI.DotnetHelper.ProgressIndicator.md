# <a id="CAMAPI_DotnetHelper_ProgressIndicator"></a> Class ProgressIndicator

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Managed controller for the native progress indicator in the status area of
the main application window. Obtain one via
[CreateProcessIndicator(ComWrapper\<ICamApiApplicationMainForm\>, string)](CAMAPI.DotnetHelper.ProgressIndicatorHelper.md#CAMAPI_DotnetHelper_ProgressIndicatorHelper_CreateProcessIndicator_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_), call
[Show()](CAMAPI.DotnetHelper.ProgressIndicator.md#CAMAPI_DotnetHelper_ProgressIndicator_Show) to occupy the indicator, push progress with
[SetPercent(int)](CAMAPI.DotnetHelper.ProgressIndicator.md#CAMAPI_DotnetHelper_ProgressIndicator_SetPercent_System_Int32_) / [SetCaption(string)](CAMAPI.DotnetHelper.ProgressIndicator.md#CAMAPI_DotnetHelper_ProgressIndicator_SetCaption_System_String_), then dispose it (which
hides the indicator and releases the underlying COM object).

```csharp
public sealed class ProgressIndicator : IDisposable
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ProgressIndicator](CAMAPI.DotnetHelper.ProgressIndicator.md)

#### Implements

[IDisposable](https://learn.microsoft.com/dotnet/api/system.idisposable)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Properties

### <a id="CAMAPI_DotnetHelper_ProgressIndicator_Caption"></a> Caption

Current status caption

```csharp
public string Caption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProgressIndicator_Percent"></a> Percent

Current completion percent (0..100)

```csharp
public int Percent { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_DotnetHelper_ProgressIndicator_Dispose"></a> Dispose\(\)

Hide the indicator and release the underlying COM object.

```csharp
public void Dispose()
```

### <a id="CAMAPI_DotnetHelper_ProgressIndicator_Hide"></a> Hide\(\)

Hide the indicator and release the status bar. Throws if the indicator is
not currently occupying the status bar.

```csharp
public void Hide()
```

### <a id="CAMAPI_DotnetHelper_ProgressIndicator_RegisterHandler_System_String_System_Action_CAMAPI_ApplicationMainForm_TProgressIndicatorEventType__System_Boolean_"></a> RegisterHandler\(string, Action<TProgressIndicatorEventType\>, bool\)

Register a handler invoked on progress indicator events
(Show/Hide/Break/Progress). By default the callback fires asynchronously on
a background thread (marshal to the UI thread before touching UI). Pass
async=false to receive it synchronously on the thread raising the event —
only safe when that handler does not call back into COM.

```csharp
public void RegisterHandler(string handlerIdent, Action<TProgressIndicatorEventType> onEvent, bool async = true)
```

#### Parameters

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`onEvent` [Action](https://learn.microsoft.com/dotnet/api/system.action\-1)<[TProgressIndicatorEventType](CAMAPI.ApplicationMainForm.TProgressIndicatorEventType.md)\>

`async` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ProgressIndicator_SetCaption_System_String_"></a> SetCaption\(string\)

Set the status caption shown next to the indicator. Throws if the
indicator is not currently occupying the status bar.

```csharp
public void SetCaption(string caption)
```

#### Parameters

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProgressIndicator_SetPercent_System_Int32_"></a> SetPercent\(int\)

Set completion percent (0..100). Throws if the indicator is not currently
occupying the status bar.

```csharp
public void SetPercent(int percent)
```

#### Parameters

`percent` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProgressIndicator_Show"></a> Show\(\)

Show the indicator and occupy the status bar. Throws if the status bar is
already used by another running process.

```csharp
public void Show()
```

### <a id="CAMAPI_DotnetHelper_ProgressIndicator_UnregisterHandler_System_String_"></a> UnregisterHandler\(string\)

Unregister a previously registered progress indicator event handler.

```csharp
public void UnregisterHandler(string handlerIdent)
```

#### Parameters

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

