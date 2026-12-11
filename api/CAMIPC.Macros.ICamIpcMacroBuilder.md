# <a id="CAMIPC_Macros_ICamIpcMacroBuilder"></a> Interface ICamIpcMacroBuilder

Namespace: [CAMIPC.Macros](CAMIPC.Macros.md)  
Assembly: CAMIPC.Macros.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("7476797E-12C1-4DAF-A434-3594D82BC5FD")]
public interface ICamIpcMacroBuilder
```

## Methods

### <a id="CAMIPC_Macros_ICamIpcMacroBuilder_CheckEnvironment_CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings_CAMIPC_ExecuteContext_TExecuteContext__"></a> CheckEnvironment\(ICamIpcMacroBuilderLanguageSettings, ref TExecuteContext\)

```csharp
void CheckEnvironment(ICamIpcMacroBuilderLanguageSettings languageSettings, ref TExecuteContext ExecuteContext)
```

#### Parameters

`languageSettings` [ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroBuilder_CreateLanguageSettings_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateLanguageSettings\(string, ref TExecuteContext\)

```csharp
ICamIpcMacroBuilderLanguageSettings CreateLanguageSettings(string LanguageId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LanguageId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md)

### <a id="CAMIPC_Macros_ICamIpcMacroBuilder_CreateMacro_CAMIPC_Macros_ICamIpcMacroBuilderSettings_CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateMacro\(ICamIpcMacroBuilderSettings, ICamIpcMacroBuilderLanguageSettings, ref TExecuteContext\)

```csharp
string CreateMacro(ICamIpcMacroBuilderSettings mainSettings, ICamIpcMacroBuilderLanguageSettings languageSettings, ref TExecuteContext ExecuteContext)
```

#### Parameters

`mainSettings` [ICamIpcMacroBuilderSettings](CAMIPC.Macros.ICamIpcMacroBuilderSettings.md)

`languageSettings` [ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroBuilder_CreateMainSettings_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateMainSettings\(ref TExecuteContext\)

```csharp
ICamIpcMacroBuilderSettings CreateMainSettings(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMacroBuilderSettings](CAMIPC.Macros.ICamIpcMacroBuilderSettings.md)

### <a id="CAMIPC_Macros_ICamIpcMacroBuilder_GetCommandsManager_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCommandsManager\(ref TExecuteContext\)

```csharp
ICamIpcMacroCommandsManager GetCommandsManager(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMacroCommandsManager](CAMIPC.Macros.ICamIpcMacroCommandsManager.md)

### <a id="CAMIPC_Macros_ICamIpcMacroBuilder_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroBuilder_Save_CAMIPC_ExecuteContext_TExecuteContext__"></a> Save\(ref TExecuteContext\)

```csharp
string Save(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroBuilder_SetupEnvironment_CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetupEnvironment\(ICamIpcMacroBuilderLanguageSettings, ref TExecuteContext\)

```csharp
void SetupEnvironment(ICamIpcMacroBuilderLanguageSettings languageSettings, ref TExecuteContext ExecuteContext)
```

#### Parameters

`languageSettings` [ICamIpcMacroBuilderLanguageSettings](CAMIPC.Macros.ICamIpcMacroBuilderLanguageSettings.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroBuilder_Update_CAMIPC_Macros_ICamIpcMacroInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> Update\(ICamIpcMacroInfo, ref TExecuteContext\)

```csharp
void Update(ICamIpcMacroInfo macro, ref TExecuteContext ExecuteContext)
```

#### Parameters

`macro` [ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

