# <a id="CAMAPI_UserTechOperation_ICamApiUserTechOperationList"></a> Interface ICamApiUserTechOperationList

Namespace: [CAMAPI.UserTechOperation](CAMAPI.UserTechOperation.md)  
Assembly: CAMAPI.UserTechOperation.dll  

```csharp
[Guid("93339A6A-206D-4769-8B25-E7EE5446024F")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiUserTechOperationList
```

## Properties

### <a id="CAMAPI_UserTechOperation_ICamApiUserTechOperationList_Item_System_String_"></a> Item\[string\]

```csharp
ICamApiUserTechOperationInfo Item[string GUID] { get; }
```

#### Property Value

 [ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)

### <a id="CAMAPI_UserTechOperation_ICamApiUserTechOperationList_ItemIds"></a> ItemIds

```csharp
IListString ItemIds { get; }
```

#### Property Value

 [IListString](CAMAPI.Generic.List.IListString.md)

## Methods

### <a id="CAMAPI_UserTechOperation_ICamApiUserTechOperationList_AddFromFile_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddFromFile\(string, out TResultStatus\)

```csharp
ICamApiUserTechOperationInfo AddFromFile(string FileName, out TResultStatus ResultStatus)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)

### <a id="CAMAPI_UserTechOperation_ICamApiUserTechOperationList_AddFromOp_System_String_CAMAPI_TechOperation_ICamApiTechOperation_CAMAPI_ResultStatus_TResultStatus__"></a> AddFromOp\(string, ICamApiTechOperation, out TResultStatus\)

```csharp
ICamApiUserTechOperationInfo AddFromOp(string Caption, ICamApiTechOperation Operation, out TResultStatus ResultStatus)
```

#### Parameters

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Operation` [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)

### <a id="CAMAPI_UserTechOperation_ICamApiUserTechOperationList_CreateInstance"></a> CreateInstance\(\)

```csharp
ICamApiUserTechOperationInfo CreateInstance()
```

#### Returns

 [ICamApiUserTechOperationInfo](CAMAPI.UserTechOperation.ICamApiUserTechOperationInfo.md)

### <a id="CAMAPI_UserTechOperation_ICamApiUserTechOperationList_Remove_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> Remove\(string, out TResultStatus\)

```csharp
void Remove(string GUID, out TResultStatus ResultStatus)
```

#### Parameters

`GUID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

