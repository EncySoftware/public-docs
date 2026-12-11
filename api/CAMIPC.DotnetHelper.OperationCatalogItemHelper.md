# <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper"></a> Class OperationCatalogItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)

```csharp
public static class OperationCatalogItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[OperationCatalogItemHelper](CAMIPC.DotnetHelper.OperationCatalogItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper_AsGroup_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItem__"></a> AsGroup\(ComWrapper<ICamIpcOperationCatalogItem\>\)

Cast to the group facet; a null wrapper if the item is an operation

```csharp
public static ComWrapper<ICamIpcOperationCatalogGroup> AsGroup(this ComWrapper<ICamIpcOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogGroup](CAMIPC.Technologist.ICamIpcOperationCatalogGroup.md)\>

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper_AsOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItem__"></a> AsOperation\(ComWrapper<ICamIpcOperationCatalogItem\>\)

Cast to the operation facet; a null wrapper if the item is a group

```csharp
public static ComWrapper<ICamIpcOperationCatalogOperation> AsOperation(this ComWrapper<ICamIpcOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogOperation](CAMIPC.Technologist.ICamIpcOperationCatalogOperation.md)\>

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItem__"></a> Caption\(ComWrapper<ICamIpcOperationCatalogItem\>\)

Localized caption

```csharp
public static string Caption(this ComWrapper<ICamIpcOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper_IconFile_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogGroup__"></a> IconFile\(ComWrapper<ICamIpcOperationCatalogGroup\>\)

Aliased path to the group icon file

```csharp
public static string IconFile(this ComWrapper<ICamIpcOperationCatalogGroup> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogGroup](CAMIPC.Technologist.ICamIpcOperationCatalogGroup.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItem__"></a> Id\(ComWrapper<ICamIpcOperationCatalogItem\>\)

Unique identifier of the item inside the catalog

```csharp
public static string Id(this ComWrapper<ICamIpcOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper_IsUserOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogOperation__"></a> IsUserOperation\(ComWrapper<ICamIpcOperationCatalogOperation\>\)

Whether the operation references a user operation rather than a plain type

```csharp
public static bool IsUserOperation(this ComWrapper<ICamIpcOperationCatalogOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogOperation](CAMIPC.Technologist.ICamIpcOperationCatalogOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper_Kind_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItem__"></a> Kind\(ComWrapper<ICamIpcOperationCatalogItem\>\)

Whether the item is a group or an operation

```csharp
public static TCamApiOperationCatalogItemKind Kind(this ComWrapper<ICamIpcOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>

#### Returns

 [TCamApiOperationCatalogItemKind](CAMAPI.Technologist.TCamApiOperationCatalogItemKind.md)

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper_Order_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItem__"></a> Order\(ComWrapper<ICamIpcOperationCatalogItem\>\)

Sort key within the parent

```csharp
public static double Order(this ComWrapper<ICamIpcOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper_Parent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItem__"></a> Parent\(ComWrapper<ICamIpcOperationCatalogItem\>\)

Parent item, or a null wrapper for a top-level item

```csharp
public static ComWrapper<ICamIpcOperationCatalogItem> Parent(this ComWrapper<ICamIpcOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItem__System_String_"></a> SetCaption\(ComWrapper<ICamIpcOperationCatalogItem\>, string\)

Set caption (meaningful for groups)

```csharp
public static void SetCaption(this ComWrapper<ICamIpcOperationCatalogItem> itemCom, string value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper_SetIconFile_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogGroup__System_String_"></a> SetIconFile\(ComWrapper<ICamIpcOperationCatalogGroup\>, string\)

Set the aliased path to the group icon file

```csharp
public static void SetIconFile(this ComWrapper<ICamIpcOperationCatalogGroup> groupCom, string value)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogGroup](CAMIPC.Technologist.ICamIpcOperationCatalogGroup.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItem__System_Boolean_"></a> SetVisible\(ComWrapper<ICamIpcOperationCatalogItem\>, bool\)

Set visibility in the "New operation" window

```csharp
public static void SetVisible(this ComWrapper<ICamIpcOperationCatalogItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper_TypeId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogOperation__"></a> TypeId\(ComWrapper<ICamIpcOperationCatalogOperation\>\)

Operation type id, or the user operation id when IsUserOperation is true

```csharp
public static string TypeId(this ComWrapper<ICamIpcOperationCatalogOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogOperation](CAMIPC.Technologist.ICamIpcOperationCatalogOperation.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemHelper_Visible_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItem__"></a> Visible\(ComWrapper<ICamIpcOperationCatalogItem\>\)

Visibility in the "New operation" window

```csharp
public static bool Visible(this ComWrapper<ICamIpcOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

