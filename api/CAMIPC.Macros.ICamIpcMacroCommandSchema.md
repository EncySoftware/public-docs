# <a id="CAMIPC_Macros_ICamIpcMacroCommandSchema"></a> Interface ICamIpcMacroCommandSchema

Namespace: [CAMIPC.Macros](CAMIPC.Macros.md)  
Assembly: CAMIPC.Macros.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5B91A327-29EE-47D0-940D-40512133630A")]
public interface ICamIpcMacroCommandSchema
```

## Methods

### <a id="CAMIPC_Macros_ICamIpcMacroCommandSchema_GetClassItemCommand_CAMAPI_Macros_TMacroCommandType_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetClassItemCommand\(TMacroCommandType, string, ref TExecuteContext\)

```csharp
ICamIpcMacroCommandFieldList GetClassItemCommand(TMacroCommandType CommandType, string Discriminator, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CommandType` [TMacroCommandType](CAMAPI.Macros.TMacroCommandType.md)

`Discriminator` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMacroCommandFieldList](CAMIPC.Macros.ICamIpcMacroCommandFieldList.md)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandSchema_GetFlatCommand_CAMAPI_Macros_TMacroCommandType_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFlatCommand\(TMacroCommandType, ref TExecuteContext\)

```csharp
ICamIpcMacroCommandFieldList GetFlatCommand(TMacroCommandType CommandType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CommandType` [TMacroCommandType](CAMAPI.Macros.TMacroCommandType.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMacroCommandFieldList](CAMIPC.Macros.ICamIpcMacroCommandFieldList.md)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandSchema_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

