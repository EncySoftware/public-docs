# <a id="CAMIPC_DotnetHelper_MacroBuilderHelper"></a> Class MacroBuilderHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMacroBuilder](CAMIPC.Macros.ICamIpcMacroBuilder.md).

```csharp
public static class MacroBuilderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MacroBuilderHelper](CAMIPC.DotnetHelper.MacroBuilderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MacroBuilderHelper_CheckEnvironment_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilder__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings__"></a> CheckEnvironment\(ComWrapper<ICamIpcMacroBuilder\>, ComWrapper<ICamIpcMacroBuilderLanguageSettings\>\)

```csharp
public static void CheckEnvironment(this ComWrapper<ICamIpcMacroBuilder> com, ComWrapper<ICamIpcMacroBuilderLanguageSettings> languageSettings)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilder](CAMIPC.Macros.ICamIpcMacroBuilder.md)\>

`languageSettings` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md)\>

### <a id="CAMIPC_DotnetHelper_MacroBuilderHelper_CreateLanguageSettings_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilder__System_String_"></a> CreateLanguageSettings\(ComWrapper<ICamIpcMacroBuilder\>, string\)

```csharp
public static ComWrapper<ICamIpcMacroBuilderLanguageSettings> CreateLanguageSettings(this ComWrapper<ICamIpcMacroBuilder> com, string languageId)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilder](CAMIPC.Macros.ICamIpcMacroBuilder.md)\>

`languageId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md)\>

### <a id="CAMIPC_DotnetHelper_MacroBuilderHelper_CreateMacro_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilder__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilderSettings__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings__"></a> CreateMacro\(ComWrapper<ICamIpcMacroBuilder\>, ComWrapper<ICamIpcMacroBuilderSettings\>, ComWrapper<ICamIpcMacroBuilderLanguageSettings\>\)

```csharp
public static string CreateMacro(this ComWrapper<ICamIpcMacroBuilder> com, ComWrapper<ICamIpcMacroBuilderSettings> mainSettings, ComWrapper<ICamIpcMacroBuilderLanguageSettings> languageSettings)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilder](CAMIPC.Macros.ICamIpcMacroBuilder.md)\>

`mainSettings` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilderSettings](CAMIPC.Macros.ICamIpcMacroBuilderSettings.md)\>

`languageSettings` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroBuilderHelper_CreateMainSettings_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilder__"></a> CreateMainSettings\(ComWrapper<ICamIpcMacroBuilder\>\)

```csharp
public static ComWrapper<ICamIpcMacroBuilderSettings> CreateMainSettings(this ComWrapper<ICamIpcMacroBuilder> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilder](CAMIPC.Macros.ICamIpcMacroBuilder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilderSettings](CAMIPC.Macros.ICamIpcMacroBuilderSettings.md)\>

### <a id="CAMIPC_DotnetHelper_MacroBuilderHelper_GetCommandsManager_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilder__"></a> GetCommandsManager\(ComWrapper<ICamIpcMacroBuilder\>\)

```csharp
public static ComWrapper<ICamIpcMacroCommandsManager> GetCommandsManager(this ComWrapper<ICamIpcMacroBuilder> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilder](CAMIPC.Macros.ICamIpcMacroBuilder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandsManager](CAMIPC.Macros.ICamIpcMacroCommandsManager.md)\>

### <a id="CAMIPC_DotnetHelper_MacroBuilderHelper_Save_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilder__"></a> Save\(ComWrapper<ICamIpcMacroBuilder\>\)

```csharp
public static string Save(this ComWrapper<ICamIpcMacroBuilder> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilder](CAMIPC.Macros.ICamIpcMacroBuilder.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroBuilderHelper_SetupEnvironment_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilder__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings__"></a> SetupEnvironment\(ComWrapper<ICamIpcMacroBuilder\>, ComWrapper<ICamIpcMacroBuilderLanguageSettings\>\)

```csharp
public static void SetupEnvironment(this ComWrapper<ICamIpcMacroBuilder> com, ComWrapper<ICamIpcMacroBuilderLanguageSettings> languageSettings)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilder](CAMIPC.Macros.ICamIpcMacroBuilder.md)\>

`languageSettings` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md)\>

### <a id="CAMIPC_DotnetHelper_MacroBuilderHelper_Update_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroBuilder__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroInfo__"></a> Update\(ComWrapper<ICamIpcMacroBuilder\>, ComWrapper<ICamIpcMacroInfo\>\)

```csharp
public static void Update(this ComWrapper<ICamIpcMacroBuilder> com, ComWrapper<ICamIpcMacroInfo> macro)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroBuilder](CAMIPC.Macros.ICamIpcMacroBuilder.md)\>

`macro` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)\>

