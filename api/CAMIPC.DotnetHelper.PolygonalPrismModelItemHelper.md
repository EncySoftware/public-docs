# <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper"></a> Class PolygonalPrismModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)

```csharp
public static class PolygonalPrismModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PolygonalPrismModelItemHelper](CAMIPC.DotnetHelper.PolygonalPrismModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__"></a> GetAngle\(ComWrapper<ICamIpcPolygonalPrismModelItem\>\)

Rotation angle of the prism around its axis, in degrees; set it by SetAngle.

```csharp
public static double GetAngle(this ComWrapper<ICamIpcPolygonalPrismModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_GetAxis_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__"></a> GetAxis\(ComWrapper<ICamIpcPolygonalPrismModelItem\>\)

Axis the prism is extruded along

```csharp
public static TCylinderAxisType GetAxis(this ComWrapper<ICamIpcPolygonalPrismModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

#### Returns

 [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_GetCenter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__"></a> GetCenter\(ComWrapper<ICamIpcPolygonalPrismModelItem\>\)

Center point of the prism

```csharp
public static TST3DPoint GetCenter(this ComWrapper<ICamIpcPolygonalPrismModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_GetHMax_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__"></a> GetHMax\(ComWrapper<ICamIpcPolygonalPrismModelItem\>\)

Upper bound of the prism along its axis

```csharp
public static double GetHMax(this ComWrapper<ICamIpcPolygonalPrismModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_GetHMin_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__"></a> GetHMin\(ComWrapper<ICamIpcPolygonalPrismModelItem\>\)

Lower bound of the prism along its axis

```csharp
public static double GetHMin(this ComWrapper<ICamIpcPolygonalPrismModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_GetInscribedR_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__"></a> GetInscribedR\(ComWrapper<ICamIpcPolygonalPrismModelItem\>\)

Radius of the circle inscribed into the polygon cross-section

```csharp
public static double GetInscribedR(this ComWrapper<ICamIpcPolygonalPrismModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_GetSideFacetCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__"></a> GetSideFacetCount\(ComWrapper<ICamIpcPolygonalPrismModelItem\>\)

Number of side facets (min 3). Default 6 for hexagonal bar.

```csharp
public static int GetSideFacetCount(this ComWrapper<ICamIpcPolygonalPrismModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__"></a> GetStock\(ComWrapper<ICamIpcPolygonalPrismModelItem\>\)

Uniform stock offset added to the prism

```csharp
public static double GetStock(this ComWrapper<ICamIpcPolygonalPrismModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__System_Double_"></a> SetAngle\(ComWrapper<ICamIpcPolygonalPrismModelItem\>, double\)

Set the rotation angle of the prism around its axis, in degrees.

```csharp
public static void SetAngle(this ComWrapper<ICamIpcPolygonalPrismModelItem> com, double angle)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_SetAxis_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__CAMAPI_ModelFormerTypes_TCylinderAxisType_"></a> SetAxis\(ComWrapper<ICamIpcPolygonalPrismModelItem\>, TCylinderAxisType\)

Axis the prism is extruded along

```csharp
public static void SetAxis(this ComWrapper<ICamIpcPolygonalPrismModelItem> com, TCylinderAxisType axis)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_SetCenter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__STTypes_TST3DPoint_"></a> SetCenter\(ComWrapper<ICamIpcPolygonalPrismModelItem\>, TST3DPoint\)

Center point of the prism

```csharp
public static void SetCenter(this ComWrapper<ICamIpcPolygonalPrismModelItem> com, TST3DPoint center)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

`center` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_SetHMax_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__System_Double_"></a> SetHMax\(ComWrapper<ICamIpcPolygonalPrismModelItem\>, double\)

Upper bound of the prism along its axis

```csharp
public static void SetHMax(this ComWrapper<ICamIpcPolygonalPrismModelItem> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_SetHMin_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__System_Double_"></a> SetHMin\(ComWrapper<ICamIpcPolygonalPrismModelItem\>, double\)

Lower bound of the prism along its axis

```csharp
public static void SetHMin(this ComWrapper<ICamIpcPolygonalPrismModelItem> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_SetInscribedR_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__System_Double_"></a> SetInscribedR\(ComWrapper<ICamIpcPolygonalPrismModelItem\>, double\)

Radius of the circle inscribed into the polygon cross-section

```csharp
public static void SetInscribedR(this ComWrapper<ICamIpcPolygonalPrismModelItem> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_SetSideFacetCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__System_Int32_"></a> SetSideFacetCount\(ComWrapper<ICamIpcPolygonalPrismModelItem\>, int\)

Number of side facets (min 3). Default 6 for hexagonal bar.

```csharp
public static void SetSideFacetCount(this ComWrapper<ICamIpcPolygonalPrismModelItem> com, int value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_PolygonalPrismModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPolygonalPrismModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamIpcPolygonalPrismModelItem\>, double\)

Uniform stock offset added to the prism

```csharp
public static void SetStock(this ComWrapper<ICamIpcPolygonalPrismModelItem> com, double stock)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

`stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

