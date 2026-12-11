# <a id="CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings"></a> Interface ICamIpcMacroBuilderLanguageSettings

Namespace: [CAMIPC.Macros](CAMIPC.Macros.md)  
Assembly: CAMIPC.Macros.dll  

```csharp
[Guid("280D8FFD-2D32-49AB-86DC-71EFC8DEA6E2")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMacroBuilderLanguageSettings
```

## Methods

### <a id="CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings_GetReferences_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetReferences\(ref TExecuteContext\)

```csharp
IListString GetReferences(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings_GetSDKVersion_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSDKVersion\(ref TExecuteContext\)

```csharp
string GetSDKVersion(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings_GetTargetFramework_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTargetFramework\(ref TExecuteContext\)

```csharp
string GetTargetFramework(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings_SetReferences_CAMAPI_Generic_List_IListString_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetReferences\(IListString, ref TExecuteContext\)

```csharp
void SetReferences(IListString Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [IListString](CAMAPI.Generic.List.IListString.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings_SetSDKVersion_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetSDKVersion\(string, ref TExecuteContext\)

```csharp
void SetSDKVersion(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroBuilderLanguageSettings_SetTargetFramework_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetTargetFramework\(string, ref TExecuteContext\)

```csharp
void SetTargetFramework(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

