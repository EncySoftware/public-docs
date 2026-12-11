# <a id="CAMAPI_UIDialogs_DotnetHelper_UIDialogs"></a> Class UIDialogs

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Static factory to create instances of different objects

```csharp
public static class UIDialogs
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[UIDialogs](CAMAPI.UIDialogs.DotnetHelper.UIDialogs.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_UIDialogs_CreateEmbeddedWindow_System_Int64_"></a> CreateEmbeddedWindow\(long\)

Create the inspector of [ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md) as a child of the window
<code class="paramref">parentHandle</code> of the extension, with the Cancel and OK buttons; set
[Buttons](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md#CAMAPI_UIDialogs_ICAMAPI_UIDialogWindow_Buttons) before Show to change or hide them. Call it on the CAM main thread

```csharp
public static ComWrapper<ICAMAPI_UIDialogWindow> CreateEmbeddedWindow(long parentHandle)
```

#### Parameters

`parentHandle` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md)\>

### <a id="CAMAPI_UIDialogs_DotnetHelper_UIDialogs_CreateHelper"></a> CreateHelper\(\)

Instance of [ICAMAPI\_UIDialogsHelper](CAMAPI.UIDialogs.ICAMAPI_UIDialogsHelper.md)

```csharp
public static ComWrapper<ICAMAPI_UIDialogsHelper> CreateHelper()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICAMAPI\_UIDialogsHelper](CAMAPI.UIDialogs.ICAMAPI_UIDialogsHelper.md)\>

### <a id="CAMAPI_UIDialogs_DotnetHelper_UIDialogs_CreateSimplePropIterator"></a> CreateSimplePropIterator\(\)

Instance to be provided to [CamApiInspectorWindow](CAMAPI.UIDialogs.DotnetHelper.CamApiInspectorWindow.md)

```csharp
public static SimplePropIterator CreateSimplePropIterator()
```

#### Returns

 [SimplePropIterator](CAMAPI.UIDialogs.DotnetHelper.SimplePropIterator.md)

### <a id="CAMAPI_UIDialogs_DotnetHelper_UIDialogs_CreateWindow"></a> CreateWindow\(\)

Create instance of [ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md) with empty title

```csharp
public static ComWrapper<ICAMAPI_UIDialogWindow> CreateWindow()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICAMAPI\_UIDialogWindow](CAMAPI.UIDialogs.ICAMAPI_UIDialogWindow.md)\>

### <a id="CAMAPI_UIDialogs_DotnetHelper_UIDialogs_Notify_CAMAPI_Logger_TLogEventType_System_String_System_String_"></a> Notify\(TLogEventType, string, string\)

Create notification in right down corner of the main window

```csharp
public static void Notify(TLogEventType type, string title, string message)
```

#### Parameters

`type` [TLogEventType](CAMAPI.Logger.TLogEventType.md)

`title` [string](https://learn.microsoft.com/dotnet/api/system.string)

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

