# <a id="CAMAPI_Macros_ICamApiMacroBuilder"></a> Interface ICamApiMacroBuilder

Namespace: [CAMAPI.Macros](CAMAPI.Macros.md)  
Assembly: CAMAPI.Macros.dll  

```csharp
[Guid("127D8D80-4B21-4B18-A918-3EE40A1391C7")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMacroBuilder
```

## Methods

### <a id="CAMAPI_Macros_ICamApiMacroBuilder_CheckEnvironment_CAMAPI_Macros_ICamApiMacroBuilderLanguageSettings_CAMAPI_ResultStatus_TResultStatus__"></a> CheckEnvironment\(ICamApiMacroBuilderLanguageSettings, out TResultStatus\)

```csharp
void CheckEnvironment(ICamApiMacroBuilderLanguageSettings languageSettings, out TResultStatus ret)
```

#### Parameters

`languageSettings` [ICamApiMacroBuilderLanguageSettings](CAMAPI.Macros.ICamApiMacroBuilderLanguageSettings.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Macros_ICamApiMacroBuilder_CreateLanguageSettings_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CreateLanguageSettings\(string, out TResultStatus\)

```csharp
ICamApiMacroBuilderLanguageSettings CreateLanguageSettings(string LanguageId, out TResultStatus ret)
```

#### Parameters

`LanguageId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiMacroBuilderLanguageSettings](CAMAPI.Macros.ICamApiMacroBuilderLanguageSettings.md)

### <a id="CAMAPI_Macros_ICamApiMacroBuilder_CreateMacro_CAMAPI_Macros_ICamApiMacroBuilderSettings_CAMAPI_Macros_ICamApiMacroBuilderLanguageSettings_CAMAPI_ResultStatus_TResultStatus__"></a> CreateMacro\(ICamApiMacroBuilderSettings, ICamApiMacroBuilderLanguageSettings, out TResultStatus\)

```csharp
string CreateMacro(ICamApiMacroBuilderSettings mainSettings, ICamApiMacroBuilderLanguageSettings languageSettings, out TResultStatus ret)
```

#### Parameters

`mainSettings` [ICamApiMacroBuilderSettings](CAMAPI.Macros.ICamApiMacroBuilderSettings.md)

`languageSettings` [ICamApiMacroBuilderLanguageSettings](CAMAPI.Macros.ICamApiMacroBuilderLanguageSettings.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroBuilder_CreateMainSettings_CAMAPI_ResultStatus_TResultStatus__"></a> CreateMainSettings\(out TResultStatus\)

```csharp
ICamApiMacroBuilderSettings CreateMainSettings(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiMacroBuilderSettings](CAMAPI.Macros.ICamApiMacroBuilderSettings.md)

### <a id="CAMAPI_Macros_ICamApiMacroBuilder_Save_CAMAPI_ResultStatus_TResultStatus__"></a> Save\(out TResultStatus\)

```csharp
string Save(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroBuilder_SetupEnvironment_CAMAPI_Macros_ICamApiMacroBuilderLanguageSettings_CAMAPI_ResultStatus_TResultStatus__"></a> SetupEnvironment\(ICamApiMacroBuilderLanguageSettings, out TResultStatus\)

```csharp
void SetupEnvironment(ICamApiMacroBuilderLanguageSettings languageSettings, out TResultStatus ret)
```

#### Parameters

`languageSettings` [ICamApiMacroBuilderLanguageSettings](CAMAPI.Macros.ICamApiMacroBuilderLanguageSettings.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Macros_ICamApiMacroBuilder_Update_CAMAPI_Macros_ICamApiMacroInfo_CAMAPI_ResultStatus_TResultStatus__"></a> Update\(ICamApiMacroInfo, out TResultStatus\)

```csharp
void Update(ICamApiMacroInfo macro, out TResultStatus ret)
```

#### Parameters

`macro` [ICamApiMacroInfo](CAMAPI.Macros.ICamApiMacroInfo.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

