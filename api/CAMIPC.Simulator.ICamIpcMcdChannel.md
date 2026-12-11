# <a id="CAMIPC_Simulator_ICamIpcMcdChannel"></a> Interface ICamIpcMcdChannel

Namespace: [CAMIPC.Simulator](CAMIPC.Simulator.md)  
Assembly: CAMIPC.Simulator.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("24C97126-CC61-4856-992E-035DF76E16B5")]
public interface ICamIpcMcdChannel
```

## Methods

### <a id="CAMIPC_Simulator_ICamIpcMcdChannel_GetCurrentMcdNode_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCurrentMcdNode\(ref TExecuteContext\)

```csharp
ICamIpcMcdNode GetCurrentMcdNode(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMcdNode](CAMIPC.TechOperation.ICamIpcMcdNode.md)

### <a id="CAMIPC_Simulator_ICamIpcMcdChannel_GetCurrentOperation_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCurrentOperation\(ref TExecuteContext\)

```csharp
ICamIpcTechOperation GetCurrentOperation(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)

### <a id="CAMIPC_Simulator_ICamIpcMcdChannel_GetIndex_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIndex\(ref TExecuteContext\)

```csharp
int GetIndex(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Simulator_ICamIpcMcdChannel_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Simulator_ICamIpcMcdChannel_GetMachineEvaluator_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMachineEvaluator\(ref TExecuteContext\)

```csharp
ICamIpcMachineEvaluator GetMachineEvaluator(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)

### <a id="CAMIPC_Simulator_ICamIpcMcdChannel_SetCurrentMcdNode_CAMIPC_TechOperation_ICamIpcMcdNode_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetCurrentMcdNode\(ICamIpcMcdNode, ref TExecuteContext\)

```csharp
void SetCurrentMcdNode(ICamIpcMcdNode Node, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Node` [ICamIpcMcdNode](CAMIPC.TechOperation.ICamIpcMcdNode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Simulator_ICamIpcMcdChannel_SetCurrentOperation_CAMIPC_TechOperation_ICamIpcTechOperation_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetCurrentOperation\(ICamIpcTechOperation, ref TExecuteContext\)

```csharp
void SetCurrentOperation(ICamIpcTechOperation Operation, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Operation` [ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

