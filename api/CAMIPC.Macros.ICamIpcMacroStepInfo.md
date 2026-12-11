# <a id="CAMIPC_Macros_ICamIpcMacroStepInfo"></a> Interface ICamIpcMacroStepInfo

Namespace: [CAMIPC.Macros](CAMIPC.Macros.md)  
Assembly: CAMIPC.Macros.dll  

```csharp
[Guid("84FDE0D2-9548-4FB0-983A-41238DB6591E")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMacroStepInfo
```

## Methods

### <a id="CAMIPC_Macros_ICamIpcMacroStepInfo_GetDisplayText_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDisplayText\(ref TExecuteContext\)

```csharp
string GetDisplayText(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroStepInfo_GetGroupCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetGroupCaption\(ref TExecuteContext\)

```csharp
string GetGroupCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroStepInfo_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroStepInfo_GetParam_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetParam\(int, ref TExecuteContext\)

```csharp
ICamIpcMacroStepParam GetParam(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMacroStepParam](CAMIPC.Macros.ICamIpcMacroStepParam.md)

### <a id="CAMIPC_Macros_ICamIpcMacroStepInfo_GetParamCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetParamCount\(ref TExecuteContext\)

```csharp
int GetParamCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

