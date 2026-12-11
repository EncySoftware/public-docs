# <a id="CAMIPC_TechOperation_ICamIpcMcdNodeIterator"></a> Interface ICamIpcMcdNodeIterator

Namespace: [CAMIPC.TechOperation](CAMIPC.TechOperation.md)  
Assembly: CAMIPC.TechOperation.dll  

```csharp
[Guid("186BD34D-001A-4108-A492-DE3952B883B9")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMcdNodeIterator
```

## Methods

### <a id="CAMIPC_TechOperation_ICamIpcMcdNodeIterator_Current_CAMIPC_ExecuteContext_TExecuteContext__"></a> Current\(ref TExecuteContext\)

```csharp
ICamIpcMcdNode Current(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMcdNode](CAMIPC.TechOperation.ICamIpcMcdNode.md)

### <a id="CAMIPC_TechOperation_ICamIpcMcdNodeIterator_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcMcdNodeIterator_MoveToChild_CAMIPC_ExecuteContext_TExecuteContext__"></a> MoveToChild\(ref TExecuteContext\)

```csharp
bool MoveToChild(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcMcdNodeIterator_MoveToParent_CAMIPC_ExecuteContext_TExecuteContext__"></a> MoveToParent\(ref TExecuteContext\)

```csharp
bool MoveToParent(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcMcdNodeIterator_MoveToSibling_CAMIPC_ExecuteContext_TExecuteContext__"></a> MoveToSibling\(ref TExecuteContext\)

```csharp
bool MoveToSibling(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_TechOperation_ICamIpcMcdNodeIterator_Reset_CAMIPC_ExecuteContext_TExecuteContext__"></a> Reset\(ref TExecuteContext\)

```csharp
void Reset(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

