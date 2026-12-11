# <a id="CAMIPC_DotnetHelper_GeometryGroupModelItemHelper"></a> Class GeometryGroupModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcGeometryGroupModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeometryGroupModelItem.md) — an item made of geometry items, one per object of
the geometry model it takes. Obtain it via [AsGeometryGroup(ComWrapper\<ICamIpcModelItem\>)](CAMIPC.DotnetHelper.GeometryGroupModelItemHelper.md#CAMIPC_DotnetHelper_GeometryGroupModelItemHelper_AsGeometryGroup_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__) from an [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md).
Mirrors ICamApiGeometryGroupModelItem.

```csharp
public static class GeometryGroupModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryGroupModelItemHelper](CAMIPC.DotnetHelper.GeometryGroupModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_GeometryGroupModelItemHelper_AsGeometryGroup_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__"></a> AsGeometryGroup\(ComWrapper<ICamIpcModelItem\>\)

QueryInterface on a generic [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md). Non-null only for an item made of geometry items
(a box around the geometry, faces, curves and others); check <code>.IsNull</code>.

```csharp
public static ComWrapper<ICamIpcGeometryGroupModelItem> AsGeometryGroup(this ComWrapper<ICamIpcModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryGroupModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeometryGroupModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryGroupModelItemHelper_GetSubItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeometryGroupModelItem__System_Int32_"></a> GetSubItem\(ComWrapper<ICamIpcGeometryGroupModelItem\>, int\)

Geometry item by zero-based index; its Caption is the full name of the object of the geometry model it takes.
Throws on a wrong index.

```csharp
public static ComWrapper<ICamIpcModelItem> GetSubItem(this ComWrapper<ICamIpcGeometryGroupModelItem> groupCom, int index)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryGroupModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeometryGroupModelItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryGroupModelItemHelper_GetSubItemCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeometryGroupModelItem__"></a> GetSubItemCount\(ComWrapper<ICamIpcGeometryGroupModelItem\>\)

Number of geometry items

```csharp
public static int GetSubItemCount(this ComWrapper<ICamIpcGeometryGroupModelItem> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryGroupModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeometryGroupModelItem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_GeometryGroupModelItemHelper_RemoveSubItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcGeometryGroupModelItem__System_Int32_"></a> RemoveSubItem\(ComWrapper<ICamIpcGeometryGroupModelItem\>, int\)

Remove the geometry item by zero-based index, the same as the Delete button under the list of the item
properties window; the item is calculated anew from the geometry left. Throws on a wrong index.

```csharp
public static void RemoveSubItem(this ComWrapper<ICamIpcGeometryGroupModelItem> groupCom, int index)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryGroupModelItem](CAMIPC.ModelFormerTypes.ICamIpcGeometryGroupModelItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

