# <a id="CAMAPI_DotnetHelper_CurveHelper"></a> Class CurveHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)

```csharp
public static class CurveHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CurveHelper](CAMAPI.DotnetHelper.CurveHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CurveHelper_Box_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve__"></a> Box\(ComWrapper<ICamApiCurve\>\)

Curve bounding box

```csharp
public static TST3DBox Box(this ComWrapper<ICamApiCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

#### Returns

 [TST3DBox](STTypes.TST3DBox.md)

### <a id="CAMAPI_DotnetHelper_CurveHelper_FindNearestPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve__STTypes_TST3DPoint_System_Double_System_Double_"></a> FindNearestPoint\(ComWrapper<ICamApiCurve\>, TST3DPoint, double, double\)

Find the parameter of the point on a curve nearest to a defined point on an interval (t1, t2)

```csharp
public static double FindNearestPoint(this ComWrapper<ICamApiCurve> curveCom, TST3DPoint p, double t1, double t2)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

`p` [TST3DPoint](STTypes.TST3DPoint.md)

`t1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`t2` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CurveHelper_FullLen_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve__"></a> FullLen\(ComWrapper<ICamApiCurve\>\)

Full length of the curve

```csharp
public static double FullLen(this ComWrapper<ICamApiCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CurveHelper_GetLen_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve__System_Double_System_Double_"></a> GetLen\(ComWrapper<ICamApiCurve\>, double, double\)

Returns the length between t1 and t2 along the curve

```csharp
public static double GetLen(this ComWrapper<ICamApiCurve> curveCom, double t1, double t2)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

`t1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`t2` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CurveHelper_GetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve__System_Double_"></a> GetPoint\(ComWrapper<ICamApiCurve\>, double\)

Get point by parameter

```csharp
public static TST3DPoint GetPoint(this ComWrapper<ICamApiCurve> curveCom, double t)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_CurveHelper_GetUnitTangent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve__System_Double_System_Boolean_"></a> GetUnitTangent\(ComWrapper<ICamApiCurve\>, double, bool\)

Get normalized tangent by parameter

```csharp
public static TST3DPoint GetUnitTangent(this ComWrapper<ICamApiCurve> curveCom, double t, bool isForward)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

`isForward` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_CurveHelper_Inverse_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve__"></a> Inverse\(ComWrapper<ICamApiCurve\>\)

Inverse curve

```csharp
public static void Inverse(this ComWrapper<ICamApiCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

### <a id="CAMAPI_DotnetHelper_CurveHelper_IsClosed_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve__"></a> IsClosed\(ComWrapper<ICamApiCurve\>\)

Curve closed flag

```csharp
public static bool IsClosed(this ComWrapper<ICamApiCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CurveHelper_KnotPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve__System_Int32_"></a> KnotPoint\(ComWrapper<ICamApiCurve\>, int\)

Get knot point by index [0..QntP]

```csharp
public static TST3DPoint KnotPoint(this ComWrapper<ICamApiCurve> curveCom, int i)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_CurveHelper_LenToParameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve__System_Double_"></a> LenToParameter\(ComWrapper<ICamApiCurve\>, double\)

Find the parameter of a point on a curve nearest to the defined point

```csharp
public static double LenToParameter(this ComWrapper<ICamApiCurve> curveCom, double len)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

`len` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CurveHelper_QntP_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve__"></a> QntP\(ComWrapper<ICamApiCurve\>\)

Number of curve knot points

```csharp
public static int QntP(this ComWrapper<ICamApiCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CurveHelper_SavePartToReceiver_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiAbstractCurveReceiver__System_Double_System_Double_System_Double_"></a> SavePartToReceiver\(ComWrapper<ICamApiCurve\>, ComWrapper<ICamApiAbstractCurveReceiver\>, double, double, double\)

Save part of the curve to Receiver

```csharp
public static void SavePartToReceiver(this ComWrapper<ICamApiCurve> curveCom, ComWrapper<ICamApiAbstractCurveReceiver> receiver, double t1, double t2, double tol)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

`receiver` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAbstractCurveReceiver](CAMAPI.CurveTypes.ICamApiAbstractCurveReceiver.md)\>

`t1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`t2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CurveHelper_TMax_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve__"></a> TMax\(ComWrapper<ICamApiCurve\>\)

Maximum curve parameter

```csharp
public static double TMax(this ComWrapper<ICamApiCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CurveHelper_TMin_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve__"></a> TMin\(ComWrapper<ICamApiCurve\>\)

Minimum curve parameter

```csharp
public static double TMin(this ComWrapper<ICamApiCurve> curveCom)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

