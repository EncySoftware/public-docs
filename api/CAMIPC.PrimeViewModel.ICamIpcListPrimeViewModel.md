# <a id="CAMIPC_PrimeViewModel_ICamIpcListPrimeViewModel"></a> Interface ICamIpcListPrimeViewModel

Namespace: [CAMIPC.PrimeViewModel](CAMIPC.PrimeViewModel.md)  
Assembly: CAMIPC.PrimeViewModel.dll  

```csharp
[Guid("9534436F-A7D5-4237-9805-EC66033B2185")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcListPrimeViewModel
```

## Properties

### <a id="CAMIPC_PrimeViewModel_ICamIpcListPrimeViewModel_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_PrimeViewModel_ICamIpcListPrimeViewModel_Add_CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_"></a> Add\(ICamIpcPrimeViewModel\)

```csharp
void Add(ICamIpcPrimeViewModel item)
```

#### Parameters

`item` [ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)

### <a id="CAMIPC_PrimeViewModel_ICamIpcListPrimeViewModel_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMIPC_PrimeViewModel_ICamIpcListPrimeViewModel_Get_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> Get\(int, ref TExecuteContext\)

```csharp
ICamIpcPrimeViewModel Get(int index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)

### <a id="CAMIPC_PrimeViewModel_ICamIpcListPrimeViewModel_GetByProcessId_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetByProcessId\(int, ref TExecuteContext\)

```csharp
ICamIpcPrimeViewModel GetByProcessId(int ProcessId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)

### <a id="CAMIPC_PrimeViewModel_ICamIpcListPrimeViewModel_RemoveAt_System_Int32_"></a> RemoveAt\(int\)

```csharp
void RemoveAt(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_PrimeViewModel_ICamIpcListPrimeViewModel_RemoveByProcessId_System_Int32_"></a> RemoveByProcessId\(int\)

```csharp
void RemoveByProcessId(int ProcessId)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

