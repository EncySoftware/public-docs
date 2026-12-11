# <a id="CAMAPI_DotnetHelper_CoordinateItemHelper"></a> Class CoordinateItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCoordinateItem](CAMAPI.ModelFormerTypes.ICamApiCoordinateItem.md)

```csharp
public static class CoordinateItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CoordinateItemHelper](CAMAPI.DotnetHelper.CoordinateItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CoordinateItemHelper_Axis_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCoordinateItem__"></a> Axis\(ComWrapper<ICamApiCoordinateItem\>\)

```csharp
public static TST5DPoint Axis(this ComWrapper<ICamApiCoordinateItem> coordinateItemCom)
```

#### Parameters

`coordinateItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateItem](CAMAPI.ModelFormerTypes.ICamApiCoordinateItem.md)\>

#### Returns

 [TST5DPoint](STTypes.TST5DPoint.md)

### <a id="CAMAPI_DotnetHelper_CoordinateItemHelper_Coordinate_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCoordinateItem__"></a> Coordinate\(ComWrapper<ICamApiCoordinateItem\>\)

```csharp
public static double Coordinate(this ComWrapper<ICamApiCoordinateItem> coordinateItemCom)
```

#### Parameters

`coordinateItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateItem](CAMAPI.ModelFormerTypes.ICamApiCoordinateItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CoordinateItemHelper_SetAxis_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCoordinateItem__STTypes_TST5DPoint_"></a> SetAxis\(ComWrapper<ICamApiCoordinateItem\>, TST5DPoint\)

```csharp
public static void SetAxis(this ComWrapper<ICamApiCoordinateItem> coordinateItemCom, TST5DPoint value)
```

#### Parameters

`coordinateItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateItem](CAMAPI.ModelFormerTypes.ICamApiCoordinateItem.md)\>

`value` [TST5DPoint](STTypes.TST5DPoint.md)

### <a id="CAMAPI_DotnetHelper_CoordinateItemHelper_SetCoordinate_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCoordinateItem__System_Double_"></a> SetCoordinate\(ComWrapper<ICamApiCoordinateItem\>, double\)

```csharp
public static void SetCoordinate(this ComWrapper<ICamApiCoordinateItem> coordinateItemCom, double value)
```

#### Parameters

`coordinateItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateItem](CAMAPI.ModelFormerTypes.ICamApiCoordinateItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

