# <a id="CAMAPI_DotnetHelper_TwoPointsModelItemHelper"></a> Class TwoPointsModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiTwoPointsModelItem](CAMAPI.ModelFormerTypes.ICamApiTwoPointsModelItem.md) — the two points that span a box or a cylinder item.
Obtain it via [AsTwoPoints(ComWrapper\<ICamApiModelItem\>)](CAMAPI.DotnetHelper.TwoPointsModelItemHelper.md#CAMAPI_DotnetHelper_TwoPointsModelItemHelper_AsTwoPoints_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__) from an [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md).

```csharp
public static class TwoPointsModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TwoPointsModelItemHelper](CAMAPI.DotnetHelper.TwoPointsModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_TwoPointsModelItemHelper_AsTwoPoints_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> AsTwoPoints\(ComWrapper<ICamApiModelItem\>\)

QueryInterface on a generic [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md). Non-null only for a box or a cylinder item;
check <code>.IsNull</code>. Shares the source's RCW - do not use past the source wrapper's lifetime.

```csharp
public static ComWrapper<ICamApiTwoPointsModelItem> AsTwoPoints(this ComWrapper<ICamApiModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTwoPointsModelItem](CAMAPI.ModelFormerTypes.ICamApiTwoPointsModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_TwoPointsModelItemHelper_GetFirstPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTwoPointsModelItem__"></a> GetFirstPoint\(ComWrapper<ICamApiTwoPointsModelItem\>\)

First point in the coordinate system [GetLCS(ComWrapper\<ICamApiTwoPointsModelItem\>)](CAMAPI.DotnetHelper.TwoPointsModelItemHelper.md#CAMAPI_DotnetHelper_TwoPointsModelItemHelper_GetLCS_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTwoPointsModelItem__): the minimal corner of a box, its center when the box is set
from the center point; the point of the axis at the lower end of a cylinder

```csharp
public static TST3DPoint GetFirstPoint(this ComWrapper<ICamApiTwoPointsModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTwoPointsModelItem](CAMAPI.ModelFormerTypes.ICamApiTwoPointsModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_TwoPointsModelItemHelper_GetLCS_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTwoPointsModelItem__"></a> GetLCS\(ComWrapper<ICamApiTwoPointsModelItem\>\)

Coordinate system the points are in: the one of the item, the one of the model former when the item has none
of its own

```csharp
public static TST3DMatrix GetLCS(this ComWrapper<ICamApiTwoPointsModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTwoPointsModelItem](CAMAPI.ModelFormerTypes.ICamApiTwoPointsModelItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_TwoPointsModelItemHelper_GetSecondPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTwoPointsModelItem__"></a> GetSecondPoint\(ComWrapper<ICamApiTwoPointsModelItem\>\)

Second point in the coordinate system [GetLCS(ComWrapper\<ICamApiTwoPointsModelItem\>)](CAMAPI.DotnetHelper.TwoPointsModelItemHelper.md#CAMAPI_DotnetHelper_TwoPointsModelItemHelper_GetLCS_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTwoPointsModelItem__): the maximal corner of a box; the point of the side of
a cylinder at its upper end

```csharp
public static TST3DPoint GetSecondPoint(this ComWrapper<ICamApiTwoPointsModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTwoPointsModelItem](CAMAPI.ModelFormerTypes.ICamApiTwoPointsModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_TwoPointsModelItemHelper_SetFirstPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTwoPointsModelItem__STTypes_TST3DPoint_"></a> SetFirstPoint\(ComWrapper<ICamApiTwoPointsModelItem\>, TST3DPoint\)

Move the first point; the item changes its stocks or its dimensions

```csharp
public static void SetFirstPoint(this ComWrapper<ICamApiTwoPointsModelItem> itemCom, TST3DPoint value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTwoPointsModelItem](CAMAPI.ModelFormerTypes.ICamApiTwoPointsModelItem.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_TwoPointsModelItemHelper_SetSecondPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiTwoPointsModelItem__STTypes_TST3DPoint_"></a> SetSecondPoint\(ComWrapper<ICamApiTwoPointsModelItem\>, TST3DPoint\)

Move the second point; the item changes its stocks or its dimensions

```csharp
public static void SetSecondPoint(this ComWrapper<ICamApiTwoPointsModelItem> itemCom, TST3DPoint value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTwoPointsModelItem](CAMAPI.ModelFormerTypes.ICamApiTwoPointsModelItem.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

