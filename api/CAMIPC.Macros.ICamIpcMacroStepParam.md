# <a id="CAMIPC_Macros_ICamIpcMacroStepParam"></a> Interface ICamIpcMacroStepParam

Namespace: [CAMIPC.Macros](CAMIPC.Macros.md)  
Assembly: CAMIPC.Macros.dll  

```csharp
[Guid("0E9D6818-FB57-41FA-9ECA-42C51071D707")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMacroStepParam
```

## Methods

### <a id="CAMIPC_Macros_ICamIpcMacroStepParam_GetDefaultValue_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDefaultValue\(ref TExecuteContext\)

```csharp
string GetDefaultValue(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroStepParam_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroStepParam_GetKey_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetKey\(ref TExecuteContext\)

```csharp
string GetKey(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroStepParam_GetLabelText_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLabelText\(ref TExecuteContext\)

```csharp
string GetLabelText(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroStepParam_GetParamType_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetParamType\(ref TExecuteContext\)

```csharp
int GetParamType(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Macros_ICamIpcMacroStepParam_GetRequired_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRequired\(ref TExecuteContext\)

```csharp
bool GetRequired(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Macros_ICamIpcMacroStepParam_GetValuesString_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetValuesString\(ref TExecuteContext\)

```csharp
string GetValuesString(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

