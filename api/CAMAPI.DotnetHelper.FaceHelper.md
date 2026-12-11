# <a id="CAMAPI_DotnetHelper_FaceHelper"></a> Class FaceHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)

```csharp
public static class FaceHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FaceHelper](CAMAPI.DotnetHelper.FaceHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FaceHelper_CreateEvaluator_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__"></a> CreateEvaluator\(ComWrapper<ICamApiFace\>\)

Create an evaluator of this face: the nearest point of the face and the normal in it.
The evaluator holds its own copy of the face geometry, so each thread creates its own.
A null wrapper for a face whose geometry cannot be copied

```csharp
public static ComWrapper<ICamApiFaceEvaluator> CreateEvaluator(this ComWrapper<ICamApiFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceEvaluator](CAMAPI.SurfaceTypes.ICamApiFaceEvaluator.md)\>

### <a id="CAMAPI_DotnetHelper_FaceHelper_EnumerateLoops_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__"></a> EnumerateLoops\(ComWrapper<ICamApiFace\>\)

Lists all loops in a face using GetNext(), disposing each wrapper as we go along

```csharp
public static IEnumerable<ComWrapper<ICamApiLoop>> EnumerateLoops(this ComWrapper<ICamApiFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLoop](CAMAPI.SurfaceTypes.ICamApiLoop.md)\>\>

### <a id="CAMAPI_DotnetHelper_FaceHelper_GetCone_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__System_Double__"></a> GetCone\(ComWrapper<ICamApiFace\>, out TST3DPoint, out TST3DPoint, out double, out double\)

If the face is conical, return its apex, axis, base radius and half-angle

```csharp
public static bool GetCone(this ComWrapper<ICamApiFace> faceCom, out TST3DPoint center, out TST3DPoint axis, out double radius, out double halfAngle)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

`center` [TST3DPoint](STTypes.TST3DPoint.md)

`axis` [TST3DPoint](STTypes.TST3DPoint.md)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`halfAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FaceHelper_GetCylinder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__"></a> GetCylinder\(ComWrapper<ICamApiFace\>, out TST3DPoint, out TST3DPoint, out double\)

If the face is cylindrical, return its axis and radius

```csharp
public static bool GetCylinder(this ComWrapper<ICamApiFace> faceCom, out TST3DPoint center, out TST3DPoint axis, out double radius)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

`center` [TST3DPoint](STTypes.TST3DPoint.md)

`axis` [TST3DPoint](STTypes.TST3DPoint.md)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FaceHelper_GetFirstLoop_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__"></a> GetFirstLoop\(ComWrapper<ICamApiFace\>\)

Get first loop of the face. Next loops can be obtained via GetNext method of created [ICamApiLoop](CAMAPI.SurfaceTypes.ICamApiLoop.md) object

```csharp
public static ComWrapper<ICamApiLoop> GetFirstLoop(this ComWrapper<ICamApiFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLoop](CAMAPI.SurfaceTypes.ICamApiLoop.md)\>

### <a id="CAMAPI_DotnetHelper_FaceHelper_GetMaxCurvatureRadius_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__System_Double_"></a> GetMaxCurvatureRadius\(ComWrapper<ICamApiFace\>, double\)

Maximum radius of curvature of the iso-parametric curves sampled over the face.
Returns MaxFloat when no finite curved direction was found

```csharp
public static double GetMaxCurvatureRadius(this ComWrapper<ICamApiFace> faceCom, double tol)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FaceHelper_GetMesh_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__System_Double_"></a> GetMesh\(ComWrapper<ICamApiFace\>, double\)

```csharp
public static ComWrapper<ICamApiMesh> GetMesh(this ComWrapper<ICamApiFace> faceCom, double tol)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMesh](CAMAPI.MeshTypes.ICamApiMesh.md)\>

### <a id="CAMAPI_DotnetHelper_FaceHelper_GetMinCurvatureRadius_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__System_Double_"></a> GetMinCurvatureRadius\(ComWrapper<ICamApiFace\>, double\)

Minimum radius of curvature over the face. Returns MaxFloat for a planar face

```csharp
public static double GetMinCurvatureRadius(this ComWrapper<ICamApiFace> faceCom, double tol)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FaceHelper_GetNurbsForm_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__"></a> GetNurbsForm\(ComWrapper<ICamApiFace\>\)

```csharp
public static ComWrapper<ICamApiFace> GetNurbsForm(this ComWrapper<ICamApiFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

### <a id="CAMAPI_DotnetHelper_FaceHelper_GetPlane_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__STTypes_TST3DPoint__STTypes_TST3DPoint__"></a> GetPlane\(ComWrapper<ICamApiFace\>, out TST3DPoint, out TST3DPoint\)

If the face is planar, return the plane origin and unit normal

```csharp
public static bool GetPlane(this ComWrapper<ICamApiFace> faceCom, out TST3DPoint origin, out TST3DPoint normal)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

`origin` [TST3DPoint](STTypes.TST3DPoint.md)

`normal` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FaceHelper_GetSphere_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__STTypes_TST3DPoint__System_Double__System_Boolean__"></a> GetSphere\(ComWrapper<ICamApiFace\>, out TST3DPoint, out double, out bool\)

If the face is spherical, return its center and radius. isExact tells a sphere stored in the model
from one recognized from the shape of the surface

```csharp
public static bool GetSphere(this ComWrapper<ICamApiFace> faceCom, out TST3DPoint center, out double radius, out bool isExact)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

`center` [TST3DPoint](STTypes.TST3DPoint.md)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`isExact` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FaceHelper_GetTorus_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__System_Double__System_Boolean__"></a> GetTorus\(ComWrapper<ICamApiFace\>, out TST3DPoint, out TST3DPoint, out double, out double, out bool\)

If the face is toroidal, return its center, unit axis, radius of the circle of tube centers and tube radius.
isExact tells a torus stored in the model from one recognized from the shape of the surface

```csharp
public static bool GetTorus(this ComWrapper<ICamApiFace> faceCom, out TST3DPoint center, out TST3DPoint axis, out double majorRadius, out double minorRadius, out bool isExact)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

`center` [TST3DPoint](STTypes.TST3DPoint.md)

`axis` [TST3DPoint](STTypes.TST3DPoint.md)

`majorRadius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`minorRadius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`isExact` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FaceHelper_IsCylindricalHole_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__System_Double_STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__System_Double__System_Double__"></a> IsCylindricalHole\(ComWrapper<ICamApiFace\>, double, out TST3DPoint, out TST3DPoint, out double, out double, out double\)

Check if face is cylindrical hole and return params of this hole

```csharp
public static bool IsCylindricalHole(this ComWrapper<ICamApiFace> faceCom, double tol, out TST3DPoint center, out TST3DPoint axis, out double radius, out double zMin, out double zMax)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

Face COM wrapper

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

Tolerance for checking

`center` [TST3DPoint](STTypes.TST3DPoint.md)

Center of the hole

`axis` [TST3DPoint](STTypes.TST3DPoint.md)

Direction of the hole axis

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

Radius of the hole

`zMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

Minimum Z coordinate of the hole

`zMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

Maximum Z coordinate of the hole

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

True if the face is a cylindrical hole, false otherwise

### <a id="CAMAPI_DotnetHelper_FaceHelper_Orientation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__"></a> Orientation\(ComWrapper<ICamApiFace\>\)

```csharp
public static bool Orientation(this ComWrapper<ICamApiFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FaceHelper_Surface_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__"></a> Surface\(ComWrapper<ICamApiFace\>\)

```csharp
public static ComWrapper<ICamApiSurface> Surface(this ComWrapper<ICamApiFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurface](CAMAPI.SurfaceTypes.ICamApiSurface.md)\>

### <a id="CAMAPI_DotnetHelper_FaceHelper_SurfaceKind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__"></a> SurfaceKind\(ComWrapper<ICamApiFace\>\)

Classified analytic kind of the underlying surface

```csharp
public static TCamApiSurfaceKind SurfaceKind(this ComWrapper<ICamApiFace> faceCom)
```

#### Parameters

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

#### Returns

 [TCamApiSurfaceKind](CAMAPI.SurfaceTypes.TCamApiSurfaceKind.md)

