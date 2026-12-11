# <a id="CAMIPC_DotnetHelper_MacroBuilderLanguageSettingsHelper"></a> Class MacroBuilderLanguageSettingsHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md) (.NET-specific props).
For non-.NET settings the getters return empty and the setters are no-ops (server-side QI).

```csharp
public static class MacroBuilderLanguageSettingsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MacroBuilderLanguageSettingsHelper](CAMIPC.DotnetHelper.MacroBuilderLanguageSettingsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MacroBuilderLanguageSettingsHelper_References_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings__"></a> References\(ComWrapper<ICamIpcMacroBuilderLanguageSettings\>\)

```csharp
public static IListString References(this ComWrapper<ICamIpcMacroBuilderLanguageSettings> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md)\>

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_DotnetHelper_MacroBuilderLanguageSettingsHelper_SDKVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings__"></a> SDKVersion\(ComWrapper<ICamIpcMacroBuilderLanguageSettings\>\)

```csharp
public static string SDKVersion(this ComWrapper<ICamIpcMacroBuilderLanguageSettings> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroBuilderLanguageSettingsHelper_SetReferences_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings__CAMAPI_Generic_List_IListString_"></a> SetReferences\(ComWrapper<ICamIpcMacroBuilderLanguageSettings\>, IListString\)

```csharp
public static void SetReferences(this ComWrapper<ICamIpcMacroBuilderLanguageSettings> com, IListString v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md)\>

`v` [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_DotnetHelper_MacroBuilderLanguageSettingsHelper_SetSDKVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings__System_String_"></a> SetSDKVersion\(ComWrapper<ICamIpcMacroBuilderLanguageSettings\>, string\)

```csharp
public static void SetSDKVersion(this ComWrapper<ICamIpcMacroBuilderLanguageSettings> com, string v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md)\>

`v` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroBuilderLanguageSettingsHelper_SetTargetFramework_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings__System_String_"></a> SetTargetFramework\(ComWrapper<ICamIpcMacroBuilderLanguageSettings\>, string\)

```csharp
public static void SetTargetFramework(this ComWrapper<ICamIpcMacroBuilderLanguageSettings> com, string v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md)\>

`v` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroBuilderLanguageSettingsHelper_TargetFramework_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings__"></a> TargetFramework\(ComWrapper<ICamIpcMacroBuilderLanguageSettings\>\)

```csharp
public static string TargetFramework(this ComWrapper<ICamIpcMacroBuilderLanguageSettings> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

