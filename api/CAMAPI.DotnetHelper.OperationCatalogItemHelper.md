# <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper"></a> Class OperationCatalogItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md) and its facets
([ICamApiOperationCatalogGroup](CAMAPI.Technologist.ICamApiOperationCatalogGroup.md), [ICamApiOperationCatalogOperation](CAMAPI.Technologist.ICamApiOperationCatalogOperation.md))

```csharp
public static class OperationCatalogItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[OperationCatalogItemHelper](CAMAPI.DotnetHelper.OperationCatalogItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper_AsGroup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItem__"></a> AsGroup\(ComWrapper<ICamApiOperationCatalogItem\>\)

Cast to the group facet; a null wrapper if the item is an operation

```csharp
public static ComWrapper<ICamApiOperationCatalogGroup> AsGroup(this ComWrapper<ICamApiOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogGroup](CAMAPI.Technologist.ICamApiOperationCatalogGroup.md)\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper_AsOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItem__"></a> AsOperation\(ComWrapper<ICamApiOperationCatalogItem\>\)

Cast to the operation facet; a null wrapper if the item is a group

```csharp
public static ComWrapper<ICamApiOperationCatalogOperation> AsOperation(this ComWrapper<ICamApiOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogOperation](CAMAPI.Technologist.ICamApiOperationCatalogOperation.md)\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItem__"></a> Caption\(ComWrapper<ICamApiOperationCatalogItem\>\)

Localized caption

```csharp
public static string Caption(this ComWrapper<ICamApiOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper_IconFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogGroup__"></a> IconFile\(ComWrapper<ICamApiOperationCatalogGroup\>\)

Aliased path to the group icon file

```csharp
public static string IconFile(this ComWrapper<ICamApiOperationCatalogGroup> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogGroup](CAMAPI.Technologist.ICamApiOperationCatalogGroup.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItem__"></a> Id\(ComWrapper<ICamApiOperationCatalogItem\>\)

Unique identifier of the item inside the catalog

```csharp
public static string Id(this ComWrapper<ICamApiOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper_IsUserOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogOperation__"></a> IsUserOperation\(ComWrapper<ICamApiOperationCatalogOperation\>\)

Whether the entry references a user operation rather than a plain operation type

```csharp
public static bool IsUserOperation(this ComWrapper<ICamApiOperationCatalogOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogOperation](CAMAPI.Technologist.ICamApiOperationCatalogOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper_Kind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItem__"></a> Kind\(ComWrapper<ICamApiOperationCatalogItem\>\)

Whether the item is a group or an operation

```csharp
public static TCamApiOperationCatalogItemKind Kind(this ComWrapper<ICamApiOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>

#### Returns

 [TCamApiOperationCatalogItemKind](CAMAPI.Technologist.TCamApiOperationCatalogItemKind.md)

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper_Order_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItem__"></a> Order\(ComWrapper<ICamApiOperationCatalogItem\>\)

Sort key within the parent

```csharp
public static double Order(this ComWrapper<ICamApiOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper_Parent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItem__"></a> Parent\(ComWrapper<ICamApiOperationCatalogItem\>\)

Parent item, or a null wrapper for a top-level item

```csharp
public static ComWrapper<ICamApiOperationCatalogItem> Parent(this ComWrapper<ICamApiOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItem__System_String_"></a> SetCaption\(ComWrapper<ICamApiOperationCatalogItem\>, string\)

Set caption (meaningful for groups)

```csharp
public static void SetCaption(this ComWrapper<ICamApiOperationCatalogItem> itemCom, string value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper_SetIconFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogGroup__System_String_"></a> SetIconFile\(ComWrapper<ICamApiOperationCatalogGroup\>, string\)

Set the aliased path to the group icon file

```csharp
public static void SetIconFile(this ComWrapper<ICamApiOperationCatalogGroup> groupCom, string value)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogGroup](CAMAPI.Technologist.ICamApiOperationCatalogGroup.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItem__System_Boolean_"></a> SetVisible\(ComWrapper<ICamApiOperationCatalogItem\>, bool\)

Set visibility in the "New operation" window

```csharp
public static void SetVisible(this ComWrapper<ICamApiOperationCatalogItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper_TypeId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogOperation__"></a> TypeId\(ComWrapper<ICamApiOperationCatalogOperation\>\)

Id of the referenced operation type, or of the user operation when [IsUserOperation(ComWrapper\<ICamApiOperationCatalogOperation\>)](CAMAPI.DotnetHelper.OperationCatalogItemHelper.md#CAMAPI_DotnetHelper_OperationCatalogItemHelper_IsUserOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogOperation__) is true

```csharp
public static string TypeId(this ComWrapper<ICamApiOperationCatalogOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogOperation](CAMAPI.Technologist.ICamApiOperationCatalogOperation.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemHelper_Visible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItem__"></a> Visible\(ComWrapper<ICamApiOperationCatalogItem\>\)

Visibility in the "New operation" window

```csharp
public static bool Visible(this ComWrapper<ICamApiOperationCatalogItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

