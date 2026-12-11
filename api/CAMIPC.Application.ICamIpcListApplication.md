# <a id="CAMIPC_Application_ICamIpcListApplication"></a> Interface ICamIpcListApplication

Namespace: [CAMIPC.Application](CAMIPC.Application.md)  
Assembly: CAMIPC.Application.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("46BB17CB-38AB-465F-9745-E19AB66B1AB3")]
public interface ICamIpcListApplication
```

## Properties

### <a id="CAMIPC_Application_ICamIpcListApplication_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_Application_ICamIpcListApplication_Add_CAMIPC_Application_ICamIpcApplication_"></a> Add\(ICamIpcApplication\)

```csharp
void Add(ICamIpcApplication item)
```

#### Parameters

`item` [ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)

### <a id="CAMIPC_Application_ICamIpcListApplication_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMIPC_Application_ICamIpcListApplication_Get_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> Get\(int, ref TExecuteContext\)

```csharp
ICamIpcApplication Get(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)

### <a id="CAMIPC_Application_ICamIpcListApplication_GetByProcessId_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetByProcessId\(int, ref TExecuteContext\)

```csharp
ICamIpcApplication GetByProcessId(int ProcessId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)

### <a id="CAMIPC_Application_ICamIpcListApplication_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Application_ICamIpcListApplication_RemoveByProcessId_System_Int32_"></a> RemoveByProcessId\(int\)

```csharp
void RemoveByProcessId(int ProcessId)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

