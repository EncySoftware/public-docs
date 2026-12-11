# <a id="CAMIPC_TechOperation_ICamIpcMcdNode"></a> Interface ICamIpcMcdNode

Namespace: [CAMIPC.TechOperation](CAMIPC.TechOperation.md)  
Assembly: CAMIPC.TechOperation.dll  

```csharp
[Guid("585DE584-159E-4D47-B185-8C1A353A1BEA")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMcdNode
```

## Methods

### <a id="CAMIPC_TechOperation_ICamIpcMcdNode_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcMcdNode_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
string GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcMcdNode_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcMcdNode_GetIsError_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsError\(ref TExecuteContext\)

```csharp
bool GetIsError(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

