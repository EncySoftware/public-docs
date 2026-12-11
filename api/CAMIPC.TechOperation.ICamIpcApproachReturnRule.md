# <a id="CAMIPC_TechOperation_ICamIpcApproachReturnRule"></a> Interface ICamIpcApproachReturnRule

Namespace: [CAMIPC.TechOperation](CAMIPC.TechOperation.md)  
Assembly: CAMIPC.TechOperation.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("2C0D8F61-7B3E-4A94-8F52-6D1E9B8C3A27")]
public interface ICamIpcApproachReturnRule
```

## Methods

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnRule_AddCommand_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddCommand\(int, ref TExecuteContext\)

```csharp
ICamIpcApproachReturnCommand AddCommand(int PositionType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`PositionType` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnRule_Clear_CAMIPC_ExecuteContext_TExecuteContext__"></a> Clear\(ref TExecuteContext\)

```csharp
void Clear(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnRule_DeleteCommand_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeleteCommand\(int, ref TExecuteContext\)

```csharp
void DeleteCommand(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnRule_GetCommand_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCommand\(int, ref TExecuteContext\)

```csharp
ICamIpcApproachReturnCommand GetCommand(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnRule_GetCommandCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCommandCount\(ref TExecuteContext\)

```csharp
int GetCommandCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_TechOperation_ICamIpcApproachReturnRule_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

