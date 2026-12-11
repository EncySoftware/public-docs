# <a id="CAMIPC_DotnetHelper_InstanceTagHelper"></a> Class InstanceTagHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcInstanceTag](CAMIPC.ApplicationMainForm.ICamIpcInstanceTag.md)

```csharp
public static class InstanceTagHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[InstanceTagHelper](CAMIPC.DotnetHelper.InstanceTagHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_InstanceTagHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInstanceTag__"></a> Clear\(ComWrapper<ICamIpcInstanceTag\>\)

Clear the text and owner set through the API and return to AutoColor

```csharp
public static void Clear(this ComWrapper<ICamIpcInstanceTag> tagCom)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInstanceTag](CAMIPC.ApplicationMainForm.ICamIpcInstanceTag.md)\>

### <a id="CAMIPC_DotnetHelper_InstanceTagHelper_GetAutoColor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInstanceTag__"></a> GetAutoColor\(ComWrapper<ICamIpcInstanceTag\>\)

Whether the badge takes its color automatically

```csharp
public static bool GetAutoColor(this ComWrapper<ICamIpcInstanceTag> tagCom)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInstanceTag](CAMIPC.ApplicationMainForm.ICamIpcInstanceTag.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_InstanceTagHelper_GetColor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInstanceTag__"></a> GetColor\(ComWrapper<ICamIpcInstanceTag\>\)

Background color of the badge as a 32-bit $00BBGGRR value (Delphi TColor)

```csharp
public static int GetColor(this ComWrapper<ICamIpcInstanceTag> tagCom)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInstanceTag](CAMIPC.ApplicationMainForm.ICamIpcInstanceTag.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_InstanceTagHelper_GetOwnerProcessId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInstanceTag__"></a> GetOwnerProcessId\(ComWrapper<ICamIpcInstanceTag\>\)

Process the tag belongs to; 0 when the tag has no owner

```csharp
public static int GetOwnerProcessId(this ComWrapper<ICamIpcInstanceTag> tagCom)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInstanceTag](CAMIPC.ApplicationMainForm.ICamIpcInstanceTag.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_InstanceTagHelper_GetText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInstanceTag__"></a> GetText\(ComWrapper<ICamIpcInstanceTag\>\)

Text of the badge set through the API; empty when none is set

```csharp
public static string GetText(this ComWrapper<ICamIpcInstanceTag> tagCom)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInstanceTag](CAMIPC.ApplicationMainForm.ICamIpcInstanceTag.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_InstanceTagHelper_SetAutoColor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInstanceTag__System_Boolean_"></a> SetAutoColor\(ComWrapper<ICamIpcInstanceTag\>, bool\)

Set whether the badge takes its color automatically

```csharp
public static void SetAutoColor(this ComWrapper<ICamIpcInstanceTag> tagCom, bool autoColor)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInstanceTag](CAMIPC.ApplicationMainForm.ICamIpcInstanceTag.md)\>

`autoColor` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_InstanceTagHelper_SetColor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInstanceTag__System_Int32_"></a> SetColor\(ComWrapper<ICamIpcInstanceTag\>, int\)

Set background color of the badge as a 32-bit $00BBGGRR value (Delphi TColor); resets AutoColor

```csharp
public static void SetColor(this ComWrapper<ICamIpcInstanceTag> tagCom, int color)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInstanceTag](CAMIPC.ApplicationMainForm.ICamIpcInstanceTag.md)\>

`color` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_InstanceTagHelper_SetOwnerProcessId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInstanceTag__System_Int32_"></a> SetOwnerProcessId\(ComWrapper<ICamIpcInstanceTag\>, int\)

Bind the tag to a process that lives as long as its work: once it exits, the tag is cleared; 0 unbinds.
Throws when the process is not running or cannot be watched; the previous owner then stays.

```csharp
public static void SetOwnerProcessId(this ComWrapper<ICamIpcInstanceTag> tagCom, int processId)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInstanceTag](CAMIPC.ApplicationMainForm.ICamIpcInstanceTag.md)\>

`processId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_InstanceTagHelper_SetText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInstanceTag__System_String_"></a> SetText\(ComWrapper<ICamIpcInstanceTag\>, string\)

Set text of the badge; empty returns the badge to the session tag

```csharp
public static void SetText(this ComWrapper<ICamIpcInstanceTag> tagCom, string text)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInstanceTag](CAMIPC.ApplicationMainForm.ICamIpcInstanceTag.md)\>

`text` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_InstanceTagHelper_TrySetOwnerProcessId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInstanceTag__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetOwnerProcessId\(ComWrapper<ICamIpcInstanceTag\>, int, out TResultStatus\)

Bind the tag to a process; false with the reason in <code class="paramref">status</code> when binding fails

```csharp
public static bool TrySetOwnerProcessId(this ComWrapper<ICamIpcInstanceTag> tagCom, int processId, out TResultStatus status)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInstanceTag](CAMIPC.ApplicationMainForm.ICamIpcInstanceTag.md)\>

`processId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

