# <a id="CAMIPC_TechOperation_ICamIpcMcdTree"></a> Interface ICamIpcMcdTree

Namespace: [CAMIPC.TechOperation](CAMIPC.TechOperation.md)  
Assembly: CAMIPC.TechOperation.dll  

```csharp
[Guid("FAC86731-8D7C-4D8A-AA91-4ABB57A6C8DD")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMcdTree
```

## Methods

### <a id="CAMIPC_TechOperation_ICamIpcMcdTree_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcMcdTree_GetNodes_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetNodes\(ref TExecuteContext\)

```csharp
ICamIpcMcdNodeIterator GetNodes(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMcdNodeIterator](CAMIPC.TechOperation.ICamIpcMcdNodeIterator.md)

