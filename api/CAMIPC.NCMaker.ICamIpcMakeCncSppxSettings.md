# <a id="CAMIPC_NCMaker_ICamIpcMakeCncSppxSettings"></a> Interface ICamIpcMakeCncSppxSettings

Namespace: [CAMIPC.NCMaker](CAMIPC.NCMaker.md)  
Assembly: CAMIPC.NCMaker.dll  

```csharp
[Guid("ACEB72E3-F0A3-4DDB-A9C6-1BEC6B8FBE73")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMakeCncSppxSettings
```

## Methods

### <a id="CAMIPC_NCMaker_ICamIpcMakeCncSppxSettings_GetNcFileName_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetNcFileName\(ref TExecuteContext\)

```csharp
string GetNcFileName(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_NCMaker_ICamIpcMakeCncSppxSettings_GetOutputFolder_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetOutputFolder\(ref TExecuteContext\)

```csharp
string GetOutputFolder(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_NCMaker_ICamIpcMakeCncSppxSettings_SetNcFileName_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetNcFileName\(string, ref TExecuteContext\)

```csharp
void SetNcFileName(string NcFileName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`NcFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_NCMaker_ICamIpcMakeCncSppxSettings_SetOutputFolder_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetOutputFolder\(string, ref TExecuteContext\)

```csharp
void SetOutputFolder(string OutputFolder, ref TExecuteContext ExecuteContext)
```

#### Parameters

`OutputFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

