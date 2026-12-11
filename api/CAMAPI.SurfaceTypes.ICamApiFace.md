# <a id="CAMAPI_SurfaceTypes_ICamApiFace"></a> Interface ICamApiFace

Namespace: [CAMAPI.SurfaceTypes](CAMAPI.SurfaceTypes.md)  
Assembly: CAMAPI.SurfaceTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("ED076677-5067-48D6-BEAC-5334B366564E")]
public interface ICamApiFace
```

## Properties

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_Orientation"></a> Orientation

```csharp
bool Orientation { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_Surface"></a> Surface

```csharp
ICamApiSurface Surface { get; }
```

#### Property Value

 [ICamApiSurface](CAMAPI.SurfaceTypes.ICamApiSurface.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_SurfaceKind"></a> SurfaceKind

```csharp
TCamApiSurfaceKind SurfaceKind { get; }
```

#### Property Value

 [TCamApiSurfaceKind](CAMAPI.SurfaceTypes.TCamApiSurfaceKind.md)

## Methods

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_CreateEvaluator"></a> CreateEvaluator\(\)

```csharp
ICamApiFaceEvaluator CreateEvaluator()
```

#### Returns

 [ICamApiFaceEvaluator](CAMAPI.SurfaceTypes.ICamApiFaceEvaluator.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_GetCone_STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__System_Double__"></a> GetCone\(out TST3DPoint, out TST3DPoint, out double, out double\)

```csharp
bool GetCone(out TST3DPoint Center, out TST3DPoint Axis, out double Radius, out double HalfAngle)
```

#### Parameters

`Center` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis` [TST3DPoint](STTypes.TST3DPoint.md)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HalfAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_GetCylinder_STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__"></a> GetCylinder\(out TST3DPoint, out TST3DPoint, out double\)

```csharp
bool GetCylinder(out TST3DPoint Center, out TST3DPoint Axis, out double Radius)
```

#### Parameters

`Center` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis` [TST3DPoint](STTypes.TST3DPoint.md)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_GetFirstLoop"></a> GetFirstLoop\(\)

```csharp
ICamApiLoop GetFirstLoop()
```

#### Returns

 [ICamApiLoop](CAMAPI.SurfaceTypes.ICamApiLoop.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_GetMaxCurvatureRadius_System_Double_"></a> GetMaxCurvatureRadius\(double\)

```csharp
double GetMaxCurvatureRadius(double Tol)
```

#### Parameters

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_GetMesh_System_Double_"></a> GetMesh\(double\)

```csharp
ICamApiMesh GetMesh(double Tol)
```

#### Parameters

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ICamApiMesh](CAMAPI.MeshTypes.ICamApiMesh.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_GetMinCurvatureRadius_System_Double_"></a> GetMinCurvatureRadius\(double\)

```csharp
double GetMinCurvatureRadius(double Tol)
```

#### Parameters

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_GetNurbsForm"></a> GetNurbsForm\(\)

```csharp
ICamApiFace GetNurbsForm()
```

#### Returns

 [ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_GetPlane_STTypes_TST3DPoint__STTypes_TST3DPoint__"></a> GetPlane\(out TST3DPoint, out TST3DPoint\)

```csharp
bool GetPlane(out TST3DPoint Origin, out TST3DPoint Normal)
```

#### Parameters

`Origin` [TST3DPoint](STTypes.TST3DPoint.md)

`Normal` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_GetSphere_STTypes_TST3DPoint__System_Double__System_Boolean__"></a> GetSphere\(out TST3DPoint, out double, out bool\)

```csharp
bool GetSphere(out TST3DPoint Center, out double Radius, out bool IsExact)
```

#### Parameters

`Center` [TST3DPoint](STTypes.TST3DPoint.md)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`IsExact` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_GetTorus_STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__System_Double__System_Boolean__"></a> GetTorus\(out TST3DPoint, out TST3DPoint, out double, out double, out bool\)

```csharp
bool GetTorus(out TST3DPoint Center, out TST3DPoint Axis, out double MajorRadius, out double MinorRadius, out bool IsExact)
```

#### Parameters

`Center` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis` [TST3DPoint](STTypes.TST3DPoint.md)

`MajorRadius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`MinorRadius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`IsExact` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_SurfaceTypes_ICamApiFace_IsCylindricalHole_System_Double_STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__System_Double__System_Double__"></a> IsCylindricalHole\(double, out TST3DPoint, out TST3DPoint, out double, out double, out double\)

```csharp
bool IsCylindricalHole(double Tol, out TST3DPoint Center, out TST3DPoint Axis, out double Radius, out double ZMin, out double ZMax)
```

#### Parameters

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Center` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis` [TST3DPoint](STTypes.TST3DPoint.md)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ZMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ZMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

