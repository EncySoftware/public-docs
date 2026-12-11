# <a id="CAMAPI_DotnetHelper_CamApiMacroCommandDataHelper"></a> Class CamApiMacroCommandDataHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMacroCommandData](CAMAPI.Macros.ICamApiMacroCommandData.md)

```csharp
public static class CamApiMacroCommandDataHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CamApiMacroCommandDataHelper](CAMAPI.DotnetHelper.CamApiMacroCommandDataHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CamApiMacroCommandDataHelper_CommandType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Macros_ICamApiMacroCommandData__"></a> CommandType\(ComWrapper<ICamApiMacroCommandData\>\)

```csharp
public static TMacroCommandType CommandType(this ComWrapper<ICamApiMacroCommandData> dataCom)
```

#### Parameters

`dataCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMacroCommandData](CAMAPI.Macros.ICamApiMacroCommandData.md)\>

#### Returns

 [TMacroCommandType](CAMAPI.Macros.TMacroCommandType.md)

### <a id="CAMAPI_DotnetHelper_CamApiMacroCommandDataHelper_GetBool_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Macros_ICamApiMacroCommandData__System_String_"></a> GetBool\(ComWrapper<ICamApiMacroCommandData\>, string\)

```csharp
public static bool GetBool(this ComWrapper<ICamApiMacroCommandData> dataCom, string key)
```

#### Parameters

`dataCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMacroCommandData](CAMAPI.Macros.ICamApiMacroCommandData.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CamApiMacroCommandDataHelper_GetFloat_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Macros_ICamApiMacroCommandData__System_String_"></a> GetFloat\(ComWrapper<ICamApiMacroCommandData\>, string\)

```csharp
public static double GetFloat(this ComWrapper<ICamApiMacroCommandData> dataCom, string key)
```

#### Parameters

`dataCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMacroCommandData](CAMAPI.Macros.ICamApiMacroCommandData.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CamApiMacroCommandDataHelper_GetInt_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Macros_ICamApiMacroCommandData__System_String_"></a> GetInt\(ComWrapper<ICamApiMacroCommandData\>, string\)

```csharp
public static int GetInt(this ComWrapper<ICamApiMacroCommandData> dataCom, string key)
```

#### Parameters

`dataCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMacroCommandData](CAMAPI.Macros.ICamApiMacroCommandData.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CamApiMacroCommandDataHelper_GetStr_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Macros_ICamApiMacroCommandData__System_String_"></a> GetStr\(ComWrapper<ICamApiMacroCommandData\>, string\)

String value of the key; an empty string comes from COM as null and is returned as an empty string.

```csharp
public static string GetStr(this ComWrapper<ICamApiMacroCommandData> dataCom, string key)
```

#### Parameters

`dataCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMacroCommandData](CAMAPI.Macros.ICamApiMacroCommandData.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

