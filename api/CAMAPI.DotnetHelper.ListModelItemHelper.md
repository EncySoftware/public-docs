# <a id="CAMAPI_DotnetHelper_ListModelItemHelper"></a> Class ListModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)

```csharp
public static class ListModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ListModelItemHelper](CAMAPI.DotnetHelper.ListModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ListModelItemHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiListModelItem__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> Add\(ComWrapper<ICamApiListModelItem\>, ComWrapper<ICamApiModelItem\>\)

```csharp
public static void Add(this ComWrapper<ICamApiListModelItem> listCom, ComWrapper<ICamApiModelItem> item)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ListModelItemHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiListModelItem__"></a> Clear\(ComWrapper<ICamApiListModelItem\>\)

```csharp
public static void Clear(this ComWrapper<ICamApiListModelItem> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ListModelItemHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiListModelItem__"></a> Count\(ComWrapper<ICamApiListModelItem\>\)

```csharp
public static int Count(this ComWrapper<ICamApiListModelItem> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ListModelItemHelper_GetItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiListModelItem__System_Int32_"></a> GetItem\(ComWrapper<ICamApiListModelItem\>, int\)

```csharp
public static ComWrapper<ICamApiModelItem> GetItem(this ComWrapper<ICamApiListModelItem> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ListModelItemHelper_RemoveAt_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiListModelItem__System_Int32_"></a> RemoveAt\(ComWrapper<ICamApiListModelItem\>, int\)

```csharp
public static void RemoveAt(this ComWrapper<ICamApiListModelItem> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

