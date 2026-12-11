# <a id="CAMAPI_DotnetHelper_GeometryNodeBasedModelItemHelper"></a> Class GeometryNodeBasedModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiGeometryNodeBasedModelItem](CAMAPI.ModelFormerTypes.ICamApiGeometryNodeBasedModelItem.md)

```csharp
public static class GeometryNodeBasedModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryNodeBasedModelItemHelper](CAMAPI.DotnetHelper.GeometryNodeBasedModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_GeometryNodeBasedModelItemHelper_GeometryEntity_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiGeometryNodeBasedModelItem__"></a> GeometryEntity\(ComWrapper<ICamApiGeometryNodeBasedModelItem\>\)

```csharp
public static ComWrapper<ICAMAPIGeometryEntity> GeometryEntity(this ComWrapper<ICamApiGeometryNodeBasedModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryNodeBasedModelItem](CAMAPI.ModelFormerTypes.ICamApiGeometryNodeBasedModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryEntity](CAMAPI.GeomModel.ICAMAPIGeometryEntity.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryNodeBasedModelItemHelper_GetGeometryNodeDisplayPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiGeometryNodeBasedModelItem__"></a> GetGeometryNodeDisplayPath\(ComWrapper<ICamApiGeometryNodeBasedModelItem\>\)

Path of the node in the geometry tree made of the names the tree shows, as the item properties window lists
the geometry of an item

```csharp
public static string GetGeometryNodeDisplayPath(this ComWrapper<ICamApiGeometryNodeBasedModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryNodeBasedModelItem](CAMAPI.ModelFormerTypes.ICamApiGeometryNodeBasedModelItem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

