# <a id="CAMIPC_DotnetHelper_FaceHelper"></a> Class FaceHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)

```csharp
public static class FaceHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FaceHelper](CAMIPC.DotnetHelper.FaceHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_FaceHelper_CreateEvaluator_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFace__"></a> CreateEvaluator\(ComWrapper<ICamIpcFace\>\)

Create an evaluator of this face: the nearest point of the face and the normal in it.
A null wrapper for a face whose geometry cannot be copied

```csharp
public static ComWrapper<ICamIpcFaceEvaluator> CreateEvaluator(this ComWrapper<ICamIpcFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFaceEvaluator](CAMIPC.SurfaceTypes.ICamIpcFaceEvaluator.md)\>

### <a id="CAMIPC_DotnetHelper_FaceHelper_FindNearestPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFaceEvaluator__STTypes_TST3DPoint_System_Double_"></a> FindNearestPoint\(ComWrapper<ICamIpcFaceEvaluator\>, TST3DPoint, double\)

Find the point of the face nearest to the given point. When the projection onto the
surface falls outside the bounds of the face, the nearest point of its boundary is taken

```csharp
public static (bool Found, TST2DPoint UV) FindNearestPoint(this ComWrapper<ICamIpcFaceEvaluator> evaluatorCom, TST3DPoint point, double tol)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFaceEvaluator](CAMIPC.SurfaceTypes.ICamIpcFaceEvaluator.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [Found](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,sttypes.tst2dpoint\-.found), [TST2DPoint](STTypes.TST2DPoint.md) [UV](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,sttypes.tst2dpoint\-.uv)\)

Whether a point was found, and its parameters on the surface of the face

### <a id="CAMIPC_DotnetHelper_FaceHelper_GetCone_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFace__STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__System_Double__"></a> GetCone\(ComWrapper<ICamIpcFace\>, out TST3DPoint, out TST3DPoint, out double, out double\)

If the face is conical, return its apex, axis, base radius and half-angle

```csharp
public static bool GetCone(this ComWrapper<ICamIpcFace> faceCom, out TST3DPoint center, out TST3DPoint axis, out double radius, out double halfAngle)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

`center` [TST3DPoint](STTypes.TST3DPoint.md)

`axis` [TST3DPoint](STTypes.TST3DPoint.md)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`halfAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FaceHelper_GetCylinder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFace__STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__"></a> GetCylinder\(ComWrapper<ICamIpcFace\>, out TST3DPoint, out TST3DPoint, out double\)

If the face is cylindrical, return its axis and radius

```csharp
public static bool GetCylinder(this ComWrapper<ICamIpcFace> faceCom, out TST3DPoint center, out TST3DPoint axis, out double radius)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

`center` [TST3DPoint](STTypes.TST3DPoint.md)

`axis` [TST3DPoint](STTypes.TST3DPoint.md)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FaceHelper_GetLoops_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFace__"></a> GetLoops\(ComWrapper<ICamIpcFace\>\)

List all loops of the face

```csharp
public static IEnumerable<ComWrapper<ICamIpcLoop>> GetLoops(this ComWrapper<ICamIpcFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLoop](CAMIPC.SurfaceTypes.ICamIpcLoop.md)\>\>

### <a id="CAMIPC_DotnetHelper_FaceHelper_GetMaxCurvatureRadius_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFace__System_Double_"></a> GetMaxCurvatureRadius\(ComWrapper<ICamIpcFace\>, double\)

Maximum radius of curvature of the iso-parametric curves sampled over the face.
Returns MaxFloat when no finite curved direction was found

```csharp
public static double GetMaxCurvatureRadius(this ComWrapper<ICamIpcFace> faceCom, double tol)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FaceHelper_GetMinCurvatureRadius_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFace__System_Double_"></a> GetMinCurvatureRadius\(ComWrapper<ICamIpcFace\>, double\)

Minimum radius of curvature over the face. Returns MaxFloat for a planar face

```csharp
public static double GetMinCurvatureRadius(this ComWrapper<ICamIpcFace> faceCom, double tol)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FaceHelper_GetNormalAt_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFaceEvaluator__STTypes_TST2DPoint_"></a> GetNormalAt\(ComWrapper<ICamIpcFaceEvaluator\>, TST2DPoint\)

Unit normal of the face at the parameters UV, taken with the orientation of the face

```csharp
public static TST3DPoint GetNormalAt(this ComWrapper<ICamIpcFaceEvaluator> evaluatorCom, TST2DPoint uv)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFaceEvaluator](CAMIPC.SurfaceTypes.ICamIpcFaceEvaluator.md)\>

`uv` [TST2DPoint](STTypes.TST2DPoint.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_FaceHelper_GetPlane_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFace__STTypes_TST3DPoint__STTypes_TST3DPoint__"></a> GetPlane\(ComWrapper<ICamIpcFace\>, out TST3DPoint, out TST3DPoint\)

If the face is planar, return the plane origin and unit normal

```csharp
public static bool GetPlane(this ComWrapper<ICamIpcFace> faceCom, out TST3DPoint origin, out TST3DPoint normal)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

`origin` [TST3DPoint](STTypes.TST3DPoint.md)

`normal` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FaceHelper_GetSphere_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFace__STTypes_TST3DPoint__System_Double__System_Boolean__"></a> GetSphere\(ComWrapper<ICamIpcFace\>, out TST3DPoint, out double, out bool\)

If the face is spherical, return its center and radius. isExact tells a sphere stored in the model
from one recognized from the shape of the surface

```csharp
public static bool GetSphere(this ComWrapper<ICamIpcFace> faceCom, out TST3DPoint center, out double radius, out bool isExact)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

`center` [TST3DPoint](STTypes.TST3DPoint.md)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`isExact` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FaceHelper_GetTorus_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFace__STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__System_Double__System_Boolean__"></a> GetTorus\(ComWrapper<ICamIpcFace\>, out TST3DPoint, out TST3DPoint, out double, out double, out bool\)

If the face is toroidal, return its center, unit axis, radius of the circle of tube centers and tube radius.
isExact tells a torus stored in the model from one recognized from the shape of the surface

```csharp
public static bool GetTorus(this ComWrapper<ICamIpcFace> faceCom, out TST3DPoint center, out TST3DPoint axis, out double majorRadius, out double minorRadius, out bool isExact)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

`center` [TST3DPoint](STTypes.TST3DPoint.md)

`axis` [TST3DPoint](STTypes.TST3DPoint.md)

`majorRadius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`minorRadius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`isExact` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FaceHelper_Surface_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFace__"></a> Surface\(ComWrapper<ICamIpcFace\>\)

Surface of the face

```csharp
public static ComWrapper<ICamIpcSurface> Surface(this ComWrapper<ICamIpcFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSurface](CAMIPC.SurfaceTypes.ICamIpcSurface.md)\>

### <a id="CAMIPC_DotnetHelper_FaceHelper_SurfaceKind_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFace__"></a> SurfaceKind\(ComWrapper<ICamIpcFace\>\)

Classified analytic kind of the underlying surface

```csharp
public static TCamIpcSurfaceKind SurfaceKind(this ComWrapper<ICamIpcFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

#### Returns

 [TCamIpcSurfaceKind](CAMIPC.SurfaceTypes.TCamIpcSurfaceKind.md)

