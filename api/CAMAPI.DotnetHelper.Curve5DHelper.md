# <a id="CAMAPI_DotnetHelper_Curve5DHelper"></a> Class Curve5DHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)

```csharp
public static class Curve5DHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Curve5DHelper](CAMAPI.DotnetHelper.Curve5DHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_Box_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__"></a> Box\(ComWrapper<ICamApiCurve5D\>\)

Curve bounding box

```csharp
public static TST3DBox Box(this ComWrapper<ICamApiCurve5D> curve5DCom)
```

#### Parameters

`curve5DCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

#### Returns

 [TST3DBox](STTypes.TST3DBox.md)

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_FindNearestPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__STTypes_TST3DPoint_System_Double_System_Double_"></a> FindNearestPoint\(ComWrapper<ICamApiCurve5D\>, TST3DPoint, double, double\)

Find the parameter of the point on a curve nearest to a defined point on an interval (t1, t2)

```csharp
public static double FindNearestPoint(this ComWrapper<ICamApiCurve5D> curve5DCom, TST3DPoint p, double t1, double t2)
```

#### Parameters

`curve5DCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

`p` [TST3DPoint](STTypes.TST3DPoint.md)

`t1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`t2` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_FullLen_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__"></a> FullLen\(ComWrapper<ICamApiCurve5D\>\)

Full length of the curve

```csharp
public static double FullLen(this ComWrapper<ICamApiCurve5D> curve5DCom)
```

#### Parameters

`curve5DCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_GetLen_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__System_Double_System_Double_"></a> GetLen\(ComWrapper<ICamApiCurve5D\>, double, double\)

Returns the length between t1 and t2 along the curve

```csharp
public static double GetLen(this ComWrapper<ICamApiCurve5D> curve5DCom, double t1, double t2)
```

#### Parameters

`curve5DCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

`t1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`t2` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_GetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__System_Double_"></a> GetPoint\(ComWrapper<ICamApiCurve5D\>, double\)

Get point by parameter

```csharp
public static TST3DPoint GetPoint(this ComWrapper<ICamApiCurve5D> curve5DCom, double t)
```

#### Parameters

`curve5DCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_GetUnitTangent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__System_Double_System_Boolean_"></a> GetUnitTangent\(ComWrapper<ICamApiCurve5D\>, double, bool\)

Get normalized tangent by parameter

```csharp
public static TST3DPoint GetUnitTangent(this ComWrapper<ICamApiCurve5D> curve5DCom, double t, bool isForward)
```

#### Parameters

`curve5DCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

`isForward` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_Get_Point5D_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__System_Double_"></a> Get\_Point5D\(ComWrapper<ICamApiCurve5D\>, double\)

Get point by parameter

```csharp
public static TST5DPoint Get_Point5D(this ComWrapper<ICamApiCurve5D> curveCom, double t)
```

#### Parameters

`curveCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [TST5DPoint](STTypes.TST5DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_Inverse_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__"></a> Inverse\(ComWrapper<ICamApiCurve5D\>\)

Inverse curve

```csharp
public static void Inverse(this ComWrapper<ICamApiCurve5D> curve5DCom)
```

#### Parameters

`curve5DCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_IsClosed_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__"></a> IsClosed\(ComWrapper<ICamApiCurve5D\>\)

Curve closed flag

```csharp
public static bool IsClosed(this ComWrapper<ICamApiCurve5D> curve5DCom)
```

#### Parameters

`curve5DCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_KnotPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__System_Int32_"></a> KnotPoint\(ComWrapper<ICamApiCurve5D\>, int\)

Get knot point by index [0..QntP]

```csharp
public static TST3DPoint KnotPoint(this ComWrapper<ICamApiCurve5D> curve5DCom, int i)
```

#### Parameters

`curve5DCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_LenToParameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__System_Double_"></a> LenToParameter\(ComWrapper<ICamApiCurve5D\>, double\)

Find the parameter of a point on a curve nearest to the defined point

```csharp
public static double LenToParameter(this ComWrapper<ICamApiCurve5D> curve5DCom, double len)
```

#### Parameters

`curve5DCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

`len` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_QntP_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__"></a> QntP\(ComWrapper<ICamApiCurve5D\>\)

Number of curve knot points

```csharp
public static int QntP(this ComWrapper<ICamApiCurve5D> curve5DCom)
```

#### Parameters

`curve5DCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_SavePartToReceiver_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiAbstractCurveReceiver__System_Double_System_Double_System_Double_"></a> SavePartToReceiver\(ComWrapper<ICamApiCurve5D\>, ComWrapper<ICamApiAbstractCurveReceiver\>, double, double, double\)

Save part of the curve to Receiver

```csharp
public static void SavePartToReceiver(this ComWrapper<ICamApiCurve5D> curve5DCom, ComWrapper<ICamApiAbstractCurveReceiver> receiver, double t1, double t2, double tol)
```

#### Parameters

`curve5DCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

`receiver` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAbstractCurveReceiver](CAMAPI.CurveTypes.ICamApiAbstractCurveReceiver.md)\>

`t1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`t2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_TMax_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__"></a> TMax\(ComWrapper<ICamApiCurve5D\>\)

Maximum curve parameter

```csharp
public static double TMax(this ComWrapper<ICamApiCurve5D> curve5DCom)
```

#### Parameters

`curve5DCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Curve5DHelper_TMin_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CurveTypes_ICamApiCurve5D__"></a> TMin\(ComWrapper<ICamApiCurve5D\>\)

Minimum curve parameter

```csharp
public static double TMin(this ComWrapper<ICamApiCurve5D> curve5DCom)
```

#### Parameters

`curve5DCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

