# <a id="CAMIPC_DotnetHelper_MacroInfoHelper"></a> Class MacroInfoHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md) (IPC mirror of ICamApiMacroInfo, read side).

```csharp
public static class MacroInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MacroInfoHelper](CAMIPC.DotnetHelper.MacroInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__"></a> Caption\(ComWrapper<ICamIpcMacroInfo\>\)

```csharp
public static string Caption(this ComWrapper<ICamIpcMacroInfo> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_Description_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__"></a> Description\(ComWrapper<ICamIpcMacroInfo\>\)

```csharp
public static string Description(this ComWrapper<ICamIpcMacroInfo> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_ExecutablePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__"></a> ExecutablePath\(ComWrapper<ICamIpcMacroInfo\>\)

```csharp
public static string ExecutablePath(this ComWrapper<ICamIpcMacroInfo> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_ExecuteExtensionId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__"></a> ExecuteExtensionId\(ComWrapper<ICamIpcMacroInfo\>\)

```csharp
public static string ExecuteExtensionId(this ComWrapper<ICamIpcMacroInfo> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_GetStep_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__System_Int32_"></a> GetStep\(ComWrapper<ICamIpcMacroInfo\>, int\)

Get step info by index (0-based)

```csharp
public static ComWrapper<ICamIpcMacroStepInfo> GetStep(this ComWrapper<ICamIpcMacroInfo> com, int index)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroStepInfo](CAMIPC.Macros.ICamIpcMacroStepInfo.md)\>

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__"></a> Id\(ComWrapper<ICamIpcMacroInfo\>\)

```csharp
public static string Id(this ComWrapper<ICamIpcMacroInfo> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_LanguageId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__"></a> LanguageId\(ComWrapper<ICamIpcMacroInfo\>\)

```csharp
public static string LanguageId(this ComWrapper<ICamIpcMacroInfo> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_MacroPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__"></a> MacroPath\(ComWrapper<ICamIpcMacroInfo\>\)

```csharp
public static string MacroPath(this ComWrapper<ICamIpcMacroInfo> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__System_String_"></a> SetCaption\(ComWrapper<ICamIpcMacroInfo\>, string\)

```csharp
public static void SetCaption(this ComWrapper<ICamIpcMacroInfo> com, string v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

`v` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_SetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__System_String_"></a> SetDescription\(ComWrapper<ICamIpcMacroInfo\>, string\)

```csharp
public static void SetDescription(this ComWrapper<ICamIpcMacroInfo> com, string v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

`v` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_SetExecutablePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__System_String_"></a> SetExecutablePath\(ComWrapper<ICamIpcMacroInfo\>, string\)

```csharp
public static void SetExecutablePath(this ComWrapper<ICamIpcMacroInfo> com, string v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

`v` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_SetExecuteExtensionId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__System_String_"></a> SetExecuteExtensionId\(ComWrapper<ICamIpcMacroInfo\>, string\)

```csharp
public static void SetExecuteExtensionId(this ComWrapper<ICamIpcMacroInfo> com, string v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

`v` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_SetId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__System_String_"></a> SetId\(ComWrapper<ICamIpcMacroInfo\>, string\)

```csharp
public static void SetId(this ComWrapper<ICamIpcMacroInfo> com, string v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

`v` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_SetLanguageId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__System_String_"></a> SetLanguageId\(ComWrapper<ICamIpcMacroInfo\>, string\)

```csharp
public static void SetLanguageId(this ComWrapper<ICamIpcMacroInfo> com, string v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

`v` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_SetMacroPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__System_String_"></a> SetMacroPath\(ComWrapper<ICamIpcMacroInfo\>, string\)

```csharp
public static void SetMacroPath(this ComWrapper<ICamIpcMacroInfo> com, string v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

`v` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroInfoHelper_StepCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__"></a> StepCount\(ComWrapper<ICamIpcMacroInfo\>\)

Number of recorded steps in this macro

```csharp
public static int StepCount(this ComWrapper<ICamIpcMacroInfo> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

