# <a id="CAMAPI_Technologist_ICamApiOperationCatalog"></a> Interface ICamApiOperationCatalog

Namespace: [CAMAPI.Technologist](CAMAPI.Technologist.md)  
Assembly: CAMAPI.Technologist.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B1E6C4A0-2D7F-4A11-9C33-0A1B2C3D4E05")]
public interface ICamApiOperationCatalog
```

## Properties

### <a id="CAMAPI_Technologist_ICamApiOperationCatalog_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalog_IsActive"></a> IsActive

```csharp
bool IsActive { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalog_Name"></a> Name

```csharp
string Name { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_Technologist_ICamApiOperationCatalog_AddGroup_CAMAPI_Technologist_ICamApiOperationCatalogItem_System_Int32_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddGroup\(ICamApiOperationCatalogItem, int, string, out TResultStatus\)

```csharp
ICamApiOperationCatalogGroup AddGroup(ICamApiOperationCatalogItem Parent, int Index, string Caption, out TResultStatus ResultStatus)
```

#### Parameters

`Parent` [ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiOperationCatalogGroup](CAMAPI.Technologist.ICamApiOperationCatalogGroup.md)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalog_DeleteItem_CAMAPI_Technologist_ICamApiOperationCatalogItem_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteItem\(ICamApiOperationCatalogItem, out TResultStatus\)

```csharp
void DeleteItem(ICamApiOperationCatalogItem Item, out TResultStatus ResultStatus)
```

#### Parameters

`Item` [ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalog_FindOperation_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> FindOperation\(string, out TResultStatus\)

```csharp
ICamApiOperationCatalogOperation FindOperation(string TypeId, out TResultStatus ResultStatus)
```

#### Parameters

`TypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiOperationCatalogOperation](CAMAPI.Technologist.ICamApiOperationCatalogOperation.md)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalog_GetItems_CAMAPI_ResultStatus_TResultStatus__"></a> GetItems\(out TResultStatus\)

```csharp
ICamApiOperationCatalogItemIterator GetItems(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiOperationCatalogItemIterator](CAMAPI.Technologist.ICamApiOperationCatalogItemIterator.md)

### <a id="CAMAPI_Technologist_ICamApiOperationCatalog_MoveItem_CAMAPI_Technologist_ICamApiOperationCatalogItem_CAMAPI_Technologist_ICamApiOperationCatalogItem_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> MoveItem\(ICamApiOperationCatalogItem, ICamApiOperationCatalogItem, int, out TResultStatus\)

```csharp
void MoveItem(ICamApiOperationCatalogItem Item, ICamApiOperationCatalogItem NewParent, int Index, out TResultStatus ResultStatus)
```

#### Parameters

`Item` [ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)

`NewParent` [ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

