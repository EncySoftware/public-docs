# <a id="CAMIPC_NCMaker_ICamIpcMakeCncDotnetSettings"></a> Interface ICamIpcMakeCncDotnetSettings

Namespace: [CAMIPC.NCMaker](CAMIPC.NCMaker.md)  
Assembly: CAMIPC.NCMaker.dll  

```csharp
[Guid("82CF324D-0B79-4657-8B51-1D939951DEB3")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMakeCncDotnetSettings
```

## Methods

### <a id="CAMIPC_NCMaker_ICamIpcMakeCncDotnetSettings_GetSettingsFilePath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSettingsFilePath\(ref TExecuteContext\)

```csharp
string GetSettingsFilePath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_NCMaker_ICamIpcMakeCncDotnetSettings_SetSettingsFilePath_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetSettingsFilePath\(string, ref TExecuteContext\)

```csharp
void SetSettingsFilePath(string SettingsFilePath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`SettingsFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

