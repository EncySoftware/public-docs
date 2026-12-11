# <a id="CAMIPC_SurfaceTypes_ICamIpcFace"></a> Interface ICamIpcFace

Namespace: [CAMIPC.SurfaceTypes](CAMIPC.SurfaceTypes.md)  
Assembly: CAMIPC.SurfaceTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5F865ED2-955E-448C-8E1F-C6B916D9373C")]
public interface ICamIpcFace
```

## Properties

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_Orientation"></a> Orientation

```csharp
bool Orientation { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_Surface"></a> Surface

```csharp
ICamIpcSurface Surface { get; }
```

#### Property Value

 [ICamIpcSurface](CAMIPC.SurfaceTypes.ICamIpcSurface.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_SurfaceKind"></a> SurfaceKind

```csharp
TCamIpcSurfaceKind SurfaceKind { get; }
```

#### Property Value

 [TCamIpcSurfaceKind](CAMIPC.SurfaceTypes.TCamIpcSurfaceKind.md)

## Methods

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_CreateEvaluator"></a> CreateEvaluator\(\)

```csharp
ICamIpcFaceEvaluator CreateEvaluator()
```

#### Returns

 [ICamIpcFaceEvaluator](CAMIPC.SurfaceTypes.ICamIpcFaceEvaluator.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_GetCone_STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__System_Double__"></a> GetCone\(out TST3DPoint, out TST3DPoint, out double, out double\)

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

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_GetCylinder_STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__"></a> GetCylinder\(out TST3DPoint, out TST3DPoint, out double\)

```csharp
bool GetCylinder(out TST3DPoint Center, out TST3DPoint Axis, out double Radius)
```

#### Parameters

`Center` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis` [TST3DPoint](STTypes.TST3DPoint.md)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_GetFirstLoop"></a> GetFirstLoop\(\)

```csharp
ICamIpcLoop GetFirstLoop()
```

#### Returns

 [ICamIpcLoop](CAMIPC.SurfaceTypes.ICamIpcLoop.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_GetMaxCurvatureRadius_System_Double_"></a> GetMaxCurvatureRadius\(double\)

```csharp
double GetMaxCurvatureRadius(double Tol)
```

#### Parameters

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_GetMesh_System_Double_"></a> GetMesh\(double\)

```csharp
ICamIpcMesh GetMesh(double Tol)
```

#### Parameters

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ICamIpcMesh](CAMIPC.MeshTypes.ICamIpcMesh.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_GetMinCurvatureRadius_System_Double_"></a> GetMinCurvatureRadius\(double\)

```csharp
double GetMinCurvatureRadius(double Tol)
```

#### Parameters

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_GetNurbsForm"></a> GetNurbsForm\(\)

```csharp
ICamIpcFace GetNurbsForm()
```

#### Returns

 [ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_GetPlane_STTypes_TST3DPoint__STTypes_TST3DPoint__"></a> GetPlane\(out TST3DPoint, out TST3DPoint\)

```csharp
bool GetPlane(out TST3DPoint Origin, out TST3DPoint Normal)
```

#### Parameters

`Origin` [TST3DPoint](STTypes.TST3DPoint.md)

`Normal` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_GetSphere_STTypes_TST3DPoint__System_Double__System_Boolean__"></a> GetSphere\(out TST3DPoint, out double, out bool\)

```csharp
bool GetSphere(out TST3DPoint Center, out double Radius, out bool IsExact)
```

#### Parameters

`Center` [TST3DPoint](STTypes.TST3DPoint.md)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`IsExact` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_GetTorus_STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__System_Double__System_Boolean__"></a> GetTorus\(out TST3DPoint, out TST3DPoint, out double, out double, out bool\)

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

### <a id="CAMIPC_SurfaceTypes_ICamIpcFace_IsCylindricalHole_System_Double_STTypes_TST3DPoint__STTypes_TST3DPoint__System_Double__System_Double__System_Double__"></a> IsCylindricalHole\(double, out TST3DPoint, out TST3DPoint, out double, out double, out double\)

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

