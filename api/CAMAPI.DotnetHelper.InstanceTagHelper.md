# <a id="CAMAPI_DotnetHelper_InstanceTagHelper"></a> Class InstanceTagHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiInstanceTag](CAMAPI.ApplicationMainForm.ICamApiInstanceTag.md)

```csharp
public static class InstanceTagHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[InstanceTagHelper](CAMAPI.DotnetHelper.InstanceTagHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_InstanceTagHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInstanceTag__"></a> Clear\(ComWrapper<ICamApiInstanceTag\>\)

Clear the text and owner set through the API and return to AutoColor

```csharp
public static void Clear(this ComWrapper<ICamApiInstanceTag> tagCom)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstanceTag](CAMAPI.ApplicationMainForm.ICamApiInstanceTag.md)\>

### <a id="CAMAPI_DotnetHelper_InstanceTagHelper_GetAutoColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInstanceTag__"></a> GetAutoColor\(ComWrapper<ICamApiInstanceTag\>\)

Whether the badge takes its color automatically

```csharp
public static bool GetAutoColor(this ComWrapper<ICamApiInstanceTag> tagCom)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstanceTag](CAMAPI.ApplicationMainForm.ICamApiInstanceTag.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_InstanceTagHelper_GetColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInstanceTag__"></a> GetColor\(ComWrapper<ICamApiInstanceTag\>\)

Background color of the badge as a 32-bit $00BBGGRR value (Delphi TColor)

```csharp
public static int GetColor(this ComWrapper<ICamApiInstanceTag> tagCom)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstanceTag](CAMAPI.ApplicationMainForm.ICamApiInstanceTag.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_InstanceTagHelper_GetOwnerProcessId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInstanceTag__"></a> GetOwnerProcessId\(ComWrapper<ICamApiInstanceTag\>\)

Process the tag belongs to; 0 when the tag has no owner

```csharp
public static int GetOwnerProcessId(this ComWrapper<ICamApiInstanceTag> tagCom)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstanceTag](CAMAPI.ApplicationMainForm.ICamApiInstanceTag.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_InstanceTagHelper_GetText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInstanceTag__"></a> GetText\(ComWrapper<ICamApiInstanceTag\>\)

Text of the badge set through the API; empty when none is set

```csharp
public static string GetText(this ComWrapper<ICamApiInstanceTag> tagCom)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstanceTag](CAMAPI.ApplicationMainForm.ICamApiInstanceTag.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_InstanceTagHelper_SetAutoColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInstanceTag__System_Boolean_"></a> SetAutoColor\(ComWrapper<ICamApiInstanceTag\>, bool\)

Set whether the badge takes its color automatically

```csharp
public static void SetAutoColor(this ComWrapper<ICamApiInstanceTag> tagCom, bool autoColor)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstanceTag](CAMAPI.ApplicationMainForm.ICamApiInstanceTag.md)\>

`autoColor` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_InstanceTagHelper_SetColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInstanceTag__System_Int32_"></a> SetColor\(ComWrapper<ICamApiInstanceTag\>, int\)

Set background color of the badge as a 32-bit $00BBGGRR value (Delphi TColor); resets AutoColor

```csharp
public static void SetColor(this ComWrapper<ICamApiInstanceTag> tagCom, int color)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstanceTag](CAMAPI.ApplicationMainForm.ICamApiInstanceTag.md)\>

`color` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_InstanceTagHelper_SetOwnerProcessId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInstanceTag__System_Int32_"></a> SetOwnerProcessId\(ComWrapper<ICamApiInstanceTag\>, int\)

Bind the tag to a process: once that process exits, the tag is cleared; 0 unbinds.
Throws when the process is not running or cannot be watched; the previous owner then stays.

```csharp
public static void SetOwnerProcessId(this ComWrapper<ICamApiInstanceTag> tagCom, int processId)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstanceTag](CAMAPI.ApplicationMainForm.ICamApiInstanceTag.md)\>

`processId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_InstanceTagHelper_SetText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInstanceTag__System_String_"></a> SetText\(ComWrapper<ICamApiInstanceTag\>, string\)

Set text of the badge; empty returns the badge to the session tag

```csharp
public static void SetText(this ComWrapper<ICamApiInstanceTag> tagCom, string text)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstanceTag](CAMAPI.ApplicationMainForm.ICamApiInstanceTag.md)\>

`text` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_InstanceTagHelper_TrySetOwnerProcessId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInstanceTag__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetOwnerProcessId\(ComWrapper<ICamApiInstanceTag\>, int, out TResultStatus\)

Bind the tag to a process; false with the reason in <code class="paramref">status</code> when binding fails

```csharp
public static bool TrySetOwnerProcessId(this ComWrapper<ICamApiInstanceTag> tagCom, int processId, out TResultStatus status)
```

#### Parameters

`tagCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstanceTag](CAMAPI.ApplicationMainForm.ICamApiInstanceTag.md)\>

`processId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

