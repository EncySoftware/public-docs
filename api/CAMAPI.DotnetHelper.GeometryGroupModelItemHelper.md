# <a id="CAMAPI_DotnetHelper_GeometryGroupModelItemHelper"></a> Class GeometryGroupModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiGeometryGroupModelItem](CAMAPI.ModelFormerTypes.ICamApiGeometryGroupModelItem.md) — an item made of geometry items, one per object of
the geometry model it takes. Obtain it via [AsGeometryGroup(ComWrapper\<ICamApiModelItem\>)](CAMAPI.DotnetHelper.GeometryGroupModelItemHelper.md#CAMAPI_DotnetHelper_GeometryGroupModelItemHelper_AsGeometryGroup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__) from an [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md).

```csharp
public static class GeometryGroupModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryGroupModelItemHelper](CAMAPI.DotnetHelper.GeometryGroupModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_GeometryGroupModelItemHelper_AsGeometryGroup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> AsGeometryGroup\(ComWrapper<ICamApiModelItem\>\)

QueryInterface on a generic [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md). Non-null only for an item made of geometry items
(a box around the geometry, faces, curves and others); check <code>.IsNull</code>. Shares the source's RCW - do not
use past the source wrapper's lifetime.

```csharp
public static ComWrapper<ICamApiGeometryGroupModelItem> AsGeometryGroup(this ComWrapper<ICamApiModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryGroupModelItem](CAMAPI.ModelFormerTypes.ICamApiGeometryGroupModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryGroupModelItemHelper_GetSubItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiGeometryGroupModelItem__System_Int32_"></a> GetSubItem\(ComWrapper<ICamApiGeometryGroupModelItem\>, int\)

Geometry item by zero-based index; query [ICamApiGeometryNodeBasedModelItem](CAMAPI.ModelFormerTypes.ICamApiGeometryNodeBasedModelItem.md) from it for the object
of the geometry model it takes. Throws on a wrong index.

```csharp
public static ComWrapper<ICamApiModelItem> GetSubItem(this ComWrapper<ICamApiGeometryGroupModelItem> groupCom, int index)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryGroupModelItem](CAMAPI.ModelFormerTypes.ICamApiGeometryGroupModelItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryGroupModelItemHelper_GetSubItemCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiGeometryGroupModelItem__"></a> GetSubItemCount\(ComWrapper<ICamApiGeometryGroupModelItem\>\)

Number of geometry items

```csharp
public static int GetSubItemCount(this ComWrapper<ICamApiGeometryGroupModelItem> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryGroupModelItem](CAMAPI.ModelFormerTypes.ICamApiGeometryGroupModelItem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_GeometryGroupModelItemHelper_GetSubItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiGeometryGroupModelItem__"></a> GetSubItems\(ComWrapper<ICamApiGeometryGroupModelItem\>\)

All geometry items, in order

```csharp
public static IEnumerable<ComWrapper<ICamApiModelItem>> GetSubItems(this ComWrapper<ICamApiGeometryGroupModelItem> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryGroupModelItem](CAMAPI.ModelFormerTypes.ICamApiGeometryGroupModelItem.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>\>

### <a id="CAMAPI_DotnetHelper_GeometryGroupModelItemHelper_RemoveSubItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiGeometryGroupModelItem__System_Int32_"></a> RemoveSubItem\(ComWrapper<ICamApiGeometryGroupModelItem\>, int\)

Remove the geometry item by zero-based index, the same as the Delete button under the list of the item
properties window; the item is calculated anew from the geometry left. Throws on a wrong index.

```csharp
public static void RemoveSubItem(this ComWrapper<ICamApiGeometryGroupModelItem> groupCom, int index)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryGroupModelItem](CAMAPI.ModelFormerTypes.ICamApiGeometryGroupModelItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

