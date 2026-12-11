# <a id="CAMIPC_DotnetHelper_TwoPointsModelItemHelper"></a> Class TwoPointsModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcTwoPointsModelItem](CAMIPC.ModelFormerTypes.ICamIpcTwoPointsModelItem.md) — the two points that span a box or a cylinder item.
Obtain it via [AsTwoPoints(ComWrapper\<ICamIpcModelItem\>)](CAMIPC.DotnetHelper.TwoPointsModelItemHelper.md#CAMIPC_DotnetHelper_TwoPointsModelItemHelper_AsTwoPoints_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__) from an [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md). Mirrors ICamApiTwoPointsModelItem.

```csharp
public static class TwoPointsModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TwoPointsModelItemHelper](CAMIPC.DotnetHelper.TwoPointsModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_TwoPointsModelItemHelper_AsTwoPoints_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__"></a> AsTwoPoints\(ComWrapper<ICamIpcModelItem\>\)

QueryInterface on a generic [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md). Non-null only for a box or a cylinder item;
check <code>.IsNull</code>.

```csharp
public static ComWrapper<ICamIpcTwoPointsModelItem> AsTwoPoints(this ComWrapper<ICamIpcModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTwoPointsModelItem](CAMIPC.ModelFormerTypes.ICamIpcTwoPointsModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_TwoPointsModelItemHelper_GetFirstPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTwoPointsModelItem__"></a> GetFirstPoint\(ComWrapper<ICamIpcTwoPointsModelItem\>\)

First point in the coordinate system [GetLCS(ComWrapper\<ICamIpcTwoPointsModelItem\>)](CAMIPC.DotnetHelper.TwoPointsModelItemHelper.md#CAMIPC_DotnetHelper_TwoPointsModelItemHelper_GetLCS_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTwoPointsModelItem__): the minimal corner of a box, its center when the box is set
from the center point; the point of the axis at the lower end of a cylinder

```csharp
public static TST3DPoint GetFirstPoint(this ComWrapper<ICamIpcTwoPointsModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTwoPointsModelItem](CAMIPC.ModelFormerTypes.ICamIpcTwoPointsModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_TwoPointsModelItemHelper_GetLCS_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTwoPointsModelItem__"></a> GetLCS\(ComWrapper<ICamIpcTwoPointsModelItem\>\)

Coordinate system the points are in: the one of the item, the one of the model former when the item has none
of its own

```csharp
public static TST3DMatrix GetLCS(this ComWrapper<ICamIpcTwoPointsModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTwoPointsModelItem](CAMIPC.ModelFormerTypes.ICamIpcTwoPointsModelItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_TwoPointsModelItemHelper_GetSecondPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTwoPointsModelItem__"></a> GetSecondPoint\(ComWrapper<ICamIpcTwoPointsModelItem\>\)

Second point in the coordinate system [GetLCS(ComWrapper\<ICamIpcTwoPointsModelItem\>)](CAMIPC.DotnetHelper.TwoPointsModelItemHelper.md#CAMIPC_DotnetHelper_TwoPointsModelItemHelper_GetLCS_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTwoPointsModelItem__): the maximal corner of a box; the point of the side of
a cylinder at its upper end

```csharp
public static TST3DPoint GetSecondPoint(this ComWrapper<ICamIpcTwoPointsModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTwoPointsModelItem](CAMIPC.ModelFormerTypes.ICamIpcTwoPointsModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_TwoPointsModelItemHelper_SetFirstPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTwoPointsModelItem__STTypes_TST3DPoint_"></a> SetFirstPoint\(ComWrapper<ICamIpcTwoPointsModelItem\>, TST3DPoint\)

Move the first point; the item changes its stocks or its dimensions

```csharp
public static void SetFirstPoint(this ComWrapper<ICamIpcTwoPointsModelItem> itemCom, TST3DPoint value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTwoPointsModelItem](CAMIPC.ModelFormerTypes.ICamIpcTwoPointsModelItem.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_TwoPointsModelItemHelper_SetSecondPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcTwoPointsModelItem__STTypes_TST3DPoint_"></a> SetSecondPoint\(ComWrapper<ICamIpcTwoPointsModelItem\>, TST3DPoint\)

Move the second point; the item changes its stocks or its dimensions

```csharp
public static void SetSecondPoint(this ComWrapper<ICamIpcTwoPointsModelItem> itemCom, TST3DPoint value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTwoPointsModelItem](CAMIPC.ModelFormerTypes.ICamIpcTwoPointsModelItem.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

