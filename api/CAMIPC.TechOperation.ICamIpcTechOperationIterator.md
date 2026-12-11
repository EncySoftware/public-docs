# <a id="CAMIPC_TechOperation_ICamIpcTechOperationIterator"></a> Interface ICamIpcTechOperationIterator

Namespace: [CAMIPC.TechOperation](CAMIPC.TechOperation.md)  
Assembly: CAMIPC.TechOperation.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("7EC79665-D6F1-41A8-8C52-52986E6117CE")]
public interface ICamIpcTechOperationIterator
```

## Methods

### <a id="CAMIPC_TechOperation_ICamIpcTechOperationIterator_Current_CAMIPC_ExecuteContext_TExecuteContext__"></a> Current\(ref TExecuteContext\)

```csharp
ICamIpcTechOperation Current(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperationIterator_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperationIterator_MoveToChild_CAMIPC_ExecuteContext_TExecuteContext__"></a> MoveToChild\(ref TExecuteContext\)

```csharp
bool MoveToChild(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperationIterator_MoveToParent_CAMIPC_ExecuteContext_TExecuteContext__"></a> MoveToParent\(ref TExecuteContext\)

```csharp
bool MoveToParent(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperationIterator_MoveToSibling_CAMIPC_ExecuteContext_TExecuteContext__"></a> MoveToSibling\(ref TExecuteContext\)

```csharp
bool MoveToSibling(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperationIterator_Reset_CAMIPC_ExecuteContext_TExecuteContext__"></a> Reset\(ref TExecuteContext\)

```csharp
void Reset(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperationIterator_SetNCProgramOperationsFilter_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetNCProgramOperationsFilter\(bool, ref TExecuteContext\)

```csharp
void SetNCProgramOperationsFilter(bool Enabled, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

