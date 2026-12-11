# <a id="CAMIPC_UserTechOperation_ICamIpcUserTechOperationList"></a> Interface ICamIpcUserTechOperationList

Namespace: [CAMIPC.UserTechOperation](CAMIPC.UserTechOperation.md)  
Assembly: CAMIPC.UserTechOperation.dll  

```csharp
[Guid("9354DB0B-8E44-4F17-9200-73FBD1E5CCD5")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcUserTechOperationList
```

## Properties

### <a id="CAMIPC_UserTechOperation_ICamIpcUserTechOperationList_Item_System_String_"></a> Item\[string\]

```csharp
ICamIpcUserTechOperationInfo Item[string GUID] { get; }
```

#### Property Value

 [ICamIpcUserTechOperationInfo](CAMIPC.UserTechOperation.ICamIpcUserTechOperationInfo.md)

### <a id="CAMIPC_UserTechOperation_ICamIpcUserTechOperationList_ItemIds"></a> ItemIds

```csharp
IListString ItemIds { get; }
```

#### Property Value

 [IListString](CAMAPI.Generic.List.IListString.md)

## Methods

### <a id="CAMIPC_UserTechOperation_ICamIpcUserTechOperationList_AddFromFile_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddFromFile\(string, ref TExecuteContext\)

```csharp
ICamIpcUserTechOperationInfo AddFromFile(string FileName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcUserTechOperationInfo](CAMIPC.UserTechOperation.ICamIpcUserTechOperationInfo.md)

### <a id="CAMIPC_UserTechOperation_ICamIpcUserTechOperationList_AddFromOp_System_String_CAMIPC_TechOperation_ICamIpcTechOperation_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddFromOp\(string, ICamIpcTechOperation, ref TExecuteContext\)

```csharp
ICamIpcUserTechOperationInfo AddFromOp(string Caption, ICamIpcTechOperation Operation, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Operation` [ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcUserTechOperationInfo](CAMIPC.UserTechOperation.ICamIpcUserTechOperationInfo.md)

### <a id="CAMIPC_UserTechOperation_ICamIpcUserTechOperationList_CreateInstance"></a> CreateInstance\(\)

```csharp
ICamIpcUserTechOperationInfo CreateInstance()
```

#### Returns

 [ICamIpcUserTechOperationInfo](CAMIPC.UserTechOperation.ICamIpcUserTechOperationInfo.md)

### <a id="CAMIPC_UserTechOperation_ICamIpcUserTechOperationList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_UserTechOperation_ICamIpcUserTechOperationList_Remove_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> Remove\(string, ref TExecuteContext\)

```csharp
void Remove(string GUID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`GUID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

