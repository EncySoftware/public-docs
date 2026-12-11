# <a id="CAMIPC_Technologist_ICamIpcOperationCatalog"></a> Interface ICamIpcOperationCatalog

Namespace: [CAMIPC.Technologist](CAMIPC.Technologist.md)  
Assembly: CAMIPC.Technologist.dll  

```csharp
[Guid("A2F7D310-2C1B-4D3E-9A6F-2B7C8D9E0B13")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcOperationCatalog
```

## Properties

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalog_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalog_IsActive"></a> IsActive

```csharp
bool IsActive { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalog_Name"></a> Name

```csharp
string Name { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalog_AddGroup_CAMIPC_Technologist_ICamIpcOperationCatalogItem_System_Int32_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddGroup\(ICamIpcOperationCatalogItem, int, string, ref TExecuteContext\)

```csharp
ICamIpcOperationCatalogGroup AddGroup(ICamIpcOperationCatalogItem Parent, int Index, string Caption, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Parent` [ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcOperationCatalogGroup](CAMIPC.Technologist.ICamIpcOperationCatalogGroup.md)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalog_DeleteItem_CAMIPC_Technologist_ICamIpcOperationCatalogItem_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeleteItem\(ICamIpcOperationCatalogItem, ref TExecuteContext\)

```csharp
void DeleteItem(ICamIpcOperationCatalogItem Item, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Item` [ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalog_FindOperation_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> FindOperation\(string, ref TExecuteContext\)

```csharp
ICamIpcOperationCatalogOperation FindOperation(string TypeId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`TypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcOperationCatalogOperation](CAMIPC.Technologist.ICamIpcOperationCatalogOperation.md)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalog_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalog_GetItems_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetItems\(ref TExecuteContext\)

```csharp
ICamIpcOperationCatalogItemIterator GetItems(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcOperationCatalogItemIterator](CAMIPC.Technologist.ICamIpcOperationCatalogItemIterator.md)

### <a id="CAMIPC_Technologist_ICamIpcOperationCatalog_MoveItem_CAMIPC_Technologist_ICamIpcOperationCatalogItem_CAMIPC_Technologist_ICamIpcOperationCatalogItem_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> MoveItem\(ICamIpcOperationCatalogItem, ICamIpcOperationCatalogItem, int, ref TExecuteContext\)

```csharp
void MoveItem(ICamIpcOperationCatalogItem Item, ICamIpcOperationCatalogItem NewParent, int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Item` [ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)

`NewParent` [ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

