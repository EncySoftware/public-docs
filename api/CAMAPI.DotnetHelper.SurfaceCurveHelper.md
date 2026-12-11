# <a id="CAMAPI_DotnetHelper_SurfaceCurveHelper"></a> Class SurfaceCurveHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiSurfaceCurve](CAMAPI.CurveTypes.ICamApiSurfaceCurve.md)

```csharp
public static class SurfaceCurveHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SurfaceCurveHelper](CAMAPI.DotnetHelper.SurfaceCurveHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_SurfaceCurveHelper_EndNormal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiSurfaceCurve__"></a> EndNormal\(ComWrapper<ICamApiSurfaceCurve\>\)

Normal at the end point of the curve

```csharp
public static TST3DPoint EndNormal(this ComWrapper<ICamApiSurfaceCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceCurve](CAMAPI.CurveTypes.ICamApiSurfaceCurve.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SurfaceCurveHelper_EndPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiSurfaceCurve__"></a> EndPoint\(ComWrapper<ICamApiSurfaceCurve\>\)

End point of the curve

```csharp
public static TST3DPoint EndPoint(this ComWrapper<ICamApiSurfaceCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceCurve](CAMAPI.CurveTypes.ICamApiSurfaceCurve.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SurfaceCurveHelper_EndTangent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiSurfaceCurve__"></a> EndTangent\(ComWrapper<ICamApiSurfaceCurve\>\)

Tangent at the end point of the curve

```csharp
public static TST3DPoint EndTangent(this ComWrapper<ICamApiSurfaceCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceCurve](CAMAPI.CurveTypes.ICamApiSurfaceCurve.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SurfaceCurveHelper_SaveToReceiver_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiSurfaceCurve__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiAbstractCurveReceiver__System_Double_System_Double_System_Double_"></a> SaveToReceiver\(ComWrapper<ICamApiSurfaceCurve\>, ComWrapper<ICamApiAbstractCurveReceiver\>, double, double, double\)

Read the curve, executing methods of the receiver at each point

```csharp
public static void SaveToReceiver(this ComWrapper<ICamApiSurfaceCurve> curveCom, ComWrapper<ICamApiAbstractCurveReceiver> receiver, double tMin, double tMax, double tolerance)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceCurve](CAMAPI.CurveTypes.ICamApiSurfaceCurve.md)\>

Surface curve

`receiver` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAbstractCurveReceiver](CAMAPI.CurveTypes.ICamApiAbstractCurveReceiver.md)\>

Receiver to accept curve points

`tMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

Start parameter

`tMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

End parameter

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

Tolerance for point spacing

### <a id="CAMAPI_DotnetHelper_SurfaceCurveHelper_StartNormal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiSurfaceCurve__"></a> StartNormal\(ComWrapper<ICamApiSurfaceCurve\>\)

Normal at the start point of the curve

```csharp
public static TST3DPoint StartNormal(this ComWrapper<ICamApiSurfaceCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceCurve](CAMAPI.CurveTypes.ICamApiSurfaceCurve.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SurfaceCurveHelper_StartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiSurfaceCurve__"></a> StartPoint\(ComWrapper<ICamApiSurfaceCurve\>\)

Start point of the curve

```csharp
public static TST3DPoint StartPoint(this ComWrapper<ICamApiSurfaceCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceCurve](CAMAPI.CurveTypes.ICamApiSurfaceCurve.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SurfaceCurveHelper_StartTangent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiSurfaceCurve__"></a> StartTangent\(ComWrapper<ICamApiSurfaceCurve\>\)

Tangent at the start point of the curve

```csharp
public static TST3DPoint StartTangent(this ComWrapper<ICamApiSurfaceCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceCurve](CAMAPI.CurveTypes.ICamApiSurfaceCurve.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SurfaceCurveHelper_TMax_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiSurfaceCurve__"></a> TMax\(ComWrapper<ICamApiSurfaceCurve\>\)

End parameter on the curve

```csharp
public static double TMax(this ComWrapper<ICamApiSurfaceCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceCurve](CAMAPI.CurveTypes.ICamApiSurfaceCurve.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SurfaceCurveHelper_TMin_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiSurfaceCurve__"></a> TMin\(ComWrapper<ICamApiSurfaceCurve\>\)

Start parameter on the curve

```csharp
public static double TMin(this ComWrapper<ICamApiSurfaceCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceCurve](CAMAPI.CurveTypes.ICamApiSurfaceCurve.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

