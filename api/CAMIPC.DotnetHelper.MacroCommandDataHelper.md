# <a id="CAMIPC_DotnetHelper_MacroCommandDataHelper"></a> Class MacroCommandDataHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md) (read + write).
Setters work only on a bag created via <code>CommandsManager.CreateCommandData</code>.

```csharp
public static class MacroCommandDataHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MacroCommandDataHelper](CAMIPC.DotnetHelper.MacroCommandDataHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MacroCommandDataHelper_CommandType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandData__"></a> CommandType\(ComWrapper<ICamIpcMacroCommandData\>\)

```csharp
public static TMacroCommandType CommandType(this ComWrapper<ICamIpcMacroCommandData> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md)\>

#### Returns

 [TMacroCommandType](CAMAPI.Macros.TMacroCommandType.md)

### <a id="CAMIPC_DotnetHelper_MacroCommandDataHelper_GetBool_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandData__System_String_"></a> GetBool\(ComWrapper<ICamIpcMacroCommandData\>, string\)

```csharp
public static bool GetBool(this ComWrapper<ICamIpcMacroCommandData> com, string key)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MacroCommandDataHelper_GetFloat_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandData__System_String_"></a> GetFloat\(ComWrapper<ICamIpcMacroCommandData\>, string\)

```csharp
public static double GetFloat(this ComWrapper<ICamIpcMacroCommandData> com, string key)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_MacroCommandDataHelper_GetInt_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandData__System_String_"></a> GetInt\(ComWrapper<ICamIpcMacroCommandData\>, string\)

```csharp
public static int GetInt(this ComWrapper<ICamIpcMacroCommandData> com, string key)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MacroCommandDataHelper_GetStr_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandData__System_String_"></a> GetStr\(ComWrapper<ICamIpcMacroCommandData\>, string\)

```csharp
public static string GetStr(this ComWrapper<ICamIpcMacroCommandData> com, string key)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroCommandDataHelper_SetBool_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandData__System_String_System_Boolean_"></a> SetBool\(ComWrapper<ICamIpcMacroCommandData\>, string, bool\)

```csharp
public static void SetBool(this ComWrapper<ICamIpcMacroCommandData> com, string key, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MacroCommandDataHelper_SetFloat_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandData__System_String_System_Double_"></a> SetFloat\(ComWrapper<ICamIpcMacroCommandData\>, string, double\)

```csharp
public static void SetFloat(this ComWrapper<ICamIpcMacroCommandData> com, string key, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_MacroCommandDataHelper_SetInt_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandData__System_String_System_Int32_"></a> SetInt\(ComWrapper<ICamIpcMacroCommandData\>, string, int\)

```csharp
public static void SetInt(this ComWrapper<ICamIpcMacroCommandData> com, string key, int value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MacroCommandDataHelper_SetStr_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandData__System_String_System_String_"></a> SetStr\(ComWrapper<ICamIpcMacroCommandData\>, string, string\)

```csharp
public static void SetStr(this ComWrapper<ICamIpcMacroCommandData> com, string key, string value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

