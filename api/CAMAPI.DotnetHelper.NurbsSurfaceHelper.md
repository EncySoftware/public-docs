# <a id="CAMAPI_DotnetHelper_NurbsSurfaceHelper"></a> Class NurbsSurfaceHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiNurbsSurface](CAMAPI.SurfaceTypes.ICamApiNurbsSurface.md), a read-only NURBS definition. The direction is 0 for U and
1 for V; knots and control points are indexed from 0

```csharp
public static class NurbsSurfaceHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NurbsSurfaceHelper](CAMAPI.DotnetHelper.NurbsSurfaceHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_NurbsSurfaceHelper_CPCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiNurbsSurface__System_Int32_"></a> CPCount\(ComWrapper<ICamApiNurbsSurface\>, int\)

Number of control points in the direction

```csharp
public static int CPCount(this ComWrapper<ICamApiNurbsSurface> nurbsCom, int direction)
```

#### Parameters

`nurbsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNurbsSurface](CAMAPI.SurfaceTypes.ICamApiNurbsSurface.md)\>

`direction` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_NurbsSurfaceHelper_ControlPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiNurbsSurface__System_Int32_System_Int32_"></a> ControlPoint\(ComWrapper<ICamApiNurbsSurface\>, int, int\)

Control point by its indices along U and V, in model coordinates

```csharp
public static TST3DPoint ControlPoint(this ComWrapper<ICamApiNurbsSurface> nurbsCom, int uIndex, int vIndex)
```

#### Parameters

`nurbsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNurbsSurface](CAMAPI.SurfaceTypes.ICamApiNurbsSurface.md)\>

`uIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`vIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_NurbsSurfaceHelper_ControlWeight_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiNurbsSurface__System_Int32_System_Int32_"></a> ControlWeight\(ComWrapper<ICamApiNurbsSurface\>, int, int\)

Weight of the control point by its indices along U and V; 1 for a plain B-spline

```csharp
public static double ControlWeight(this ComWrapper<ICamApiNurbsSurface> nurbsCom, int uIndex, int vIndex)
```

#### Parameters

`nurbsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNurbsSurface](CAMAPI.SurfaceTypes.ICamApiNurbsSurface.md)\>

`uIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`vIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_NurbsSurfaceHelper_Degree_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiNurbsSurface__System_Int32_"></a> Degree\(ComWrapper<ICamApiNurbsSurface\>, int\)

Polynomial degree in the direction

```csharp
public static int Degree(this ComWrapper<ICamApiNurbsSurface> nurbsCom, int direction)
```

#### Parameters

`nurbsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNurbsSurface](CAMAPI.SurfaceTypes.ICamApiNurbsSurface.md)\>

`direction` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_NurbsSurfaceHelper_IsClosed_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiNurbsSurface__System_Int32_"></a> IsClosed\(ComWrapper<ICamApiNurbsSurface\>, int\)

Whether the surface is closed in the direction

```csharp
public static bool IsClosed(this ComWrapper<ICamApiNurbsSurface> nurbsCom, int direction)
```

#### Parameters

`nurbsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNurbsSurface](CAMAPI.SurfaceTypes.ICamApiNurbsSurface.md)\>

`direction` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_NurbsSurfaceHelper_IsRational_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiNurbsSurface__"></a> IsRational\(ComWrapper<ICamApiNurbsSurface\>\)

Whether the control points have weights (NURBS), not a plain B-spline

```csharp
public static bool IsRational(this ComWrapper<ICamApiNurbsSurface> nurbsCom)
```

#### Parameters

`nurbsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNurbsSurface](CAMAPI.SurfaceTypes.ICamApiNurbsSurface.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_NurbsSurfaceHelper_Knot_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiNurbsSurface__System_Int32_System_Int32_"></a> Knot\(ComWrapper<ICamApiNurbsSurface\>, int, int\)

Knot of the direction by its index from 0 to KnotCount - 1

```csharp
public static double Knot(this ComWrapper<ICamApiNurbsSurface> nurbsCom, int direction, int index)
```

#### Parameters

`nurbsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNurbsSurface](CAMAPI.SurfaceTypes.ICamApiNurbsSurface.md)\>

`direction` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_NurbsSurfaceHelper_KnotCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiNurbsSurface__System_Int32_"></a> KnotCount\(ComWrapper<ICamApiNurbsSurface\>, int\)

Number of knots in the direction

```csharp
public static int KnotCount(this ComWrapper<ICamApiNurbsSurface> nurbsCom, int direction)
```

#### Parameters

`nurbsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNurbsSurface](CAMAPI.SurfaceTypes.ICamApiNurbsSurface.md)\>

`direction` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

