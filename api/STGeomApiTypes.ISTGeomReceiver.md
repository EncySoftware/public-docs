# <a id="STGeomApiTypes_ISTGeomReceiver"></a> Interface ISTGeomReceiver

Namespace: [STGeomApiTypes](STGeomApiTypes.md)  
Assembly: STGeomApiTypes.dll  

```csharp
[Guid("29F37F13-3E46-490A-BD58-24A0E4D7063E")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ISTGeomReceiver
```

## Properties

### <a id="STGeomApiTypes_ISTGeomReceiver_Header"></a> Header

```csharp
ISGFFileHeader Header { get; }
```

#### Property Value

 [ISGFFileHeader](STGeomApiTypes.ISGFFileHeader.md)

## Methods

### <a id="STGeomApiTypes_ISTGeomReceiver_AddComboSolidEdge_System_String_System_String_System_String_System_String_System_String_System_String_"></a> AddComboSolidEdge\(string, string, string, string, string, string\)

```csharp
bool AddComboSolidEdge(string EdgeID, string CurveID, string StartVertexID, string EndVertexID, string LeftFaceID, string RightFaceID)
```

#### Parameters

`EdgeID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`CurveID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`StartVertexID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`EndVertexID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`LeftFaceID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`RightFaceID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_AddComboSolidEdge2_System_String_System_String_System_String_System_String_System_String_System_String_System_String_"></a> AddComboSolidEdge2\(string, string, string, string, string, string, string\)

```csharp
bool AddComboSolidEdge2(string EdgeID, string CurveID, string StartVertexID, string EndVertexID, string LeftFaceID, string RightFaceID, string DisplayName)
```

#### Parameters

`EdgeID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`CurveID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`StartVertexID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`EndVertexID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`LeftFaceID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`RightFaceID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DisplayName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_AddComboSolidFace_System_String_System_String_"></a> AddComboSolidFace\(string, string\)

```csharp
bool AddComboSolidFace(string FaceID, string FaceName)
```

#### Parameters

`FaceID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FaceName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_AddComboSolidFace2_System_String_System_String_"></a> AddComboSolidFace2\(string, string\)

```csharp
bool AddComboSolidFace2(string FaceID, string DisplayName)
```

#### Parameters

`FaceID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DisplayName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_AddComboSolidVertex_STTypes_TST3DPoint_System_String_"></a> AddComboSolidVertex\(TST3DPoint, string\)

```csharp
bool AddComboSolidVertex(TST3DPoint P, string VertexID)
```

#### Parameters

`P` [TST3DPoint](STTypes.TST3DPoint.md)

`VertexID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_AddComboSolidVertex2_STTypes_TST3DPoint_System_String_System_String_"></a> AddComboSolidVertex2\(TST3DPoint, string, string\)

```csharp
bool AddComboSolidVertex2(TST3DPoint P, string VertexID, string DisplayName)
```

#### Parameters

`P` [TST3DPoint](STTypes.TST3DPoint.md)

`VertexID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DisplayName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_AddEntity_System_String_System_String_"></a> AddEntity\(string, string\)

```csharp
bool AddEntity(string ID, string EntityName)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`EntityName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_AddEntity2_System_String_System_String_"></a> AddEntity2\(string, string\)

```csharp
bool AddEntity2(string ID, string DisplayName)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DisplayName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_AddFaceEdge2d_System_String_System_Boolean_System_String_System_String_"></a> AddFaceEdge2d\(string, bool, string, string\)

```csharp
bool AddFaceEdge2d(string CurveID, bool Orientation, string svID, string tvID)
```

#### Parameters

`CurveID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Orientation` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`svID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`tvID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_AddFaceEdge3d_System_String_System_Boolean_System_String_System_String_"></a> AddFaceEdge3d\(string, bool, string, string\)

```csharp
bool AddFaceEdge3d(string CurveID, bool Orientation, string svID, string tvID)
```

#### Parameters

`CurveID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Orientation` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`svID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`tvID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_AddIntersectionCurvePoint_STTypes_TST3DPoint_"></a> AddIntersectionCurvePoint\(TST3DPoint\)

```csharp
bool AddIntersectionCurvePoint(TST3DPoint Position)
```

#### Parameters

`Position` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_AddMeshTriangle_System_Int32_System_Int32_System_Int32_"></a> AddMeshTriangle\(int, int, int\)

```csharp
bool AddMeshTriangle(int v1, int v2, int v3)
```

#### Parameters

`v1` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`v2` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`v3` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_AddMeshVertex_System_Int32_STTypes_TST3DPoint_"></a> AddMeshVertex\(int, TST3DPoint\)

```csharp
bool AddMeshVertex(int Index, TST3DPoint P)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`P` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_AddPmiText_System_String_"></a> AddPmiText\(string\)

```csharp
bool AddPmiText(string Text)
```

#### Parameters

`Text` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_AddViewEntity_System_String_System_String_"></a> AddViewEntity\(string, string\)

```csharp
bool AddViewEntity(string ViewID, string EntityPath)
```

#### Parameters

`ViewID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`EntityPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_ArcTo2d_STTypes_TST2DPoint_STTypes_TST2DPoint_System_Double_"></a> ArcTo2d\(TST2DPoint, TST2DPoint, double\)

```csharp
bool ArcTo2d(TST2DPoint pc, TST2DPoint P, double rad)
```

#### Parameters

`pc` [TST2DPoint](STTypes.TST2DPoint.md)

`P` [TST2DPoint](STTypes.TST2DPoint.md)

`rad` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_BeginObject_PMIThread_System_String_"></a> BeginObject\_PMIThread\(string\)

```csharp
IPMIGeomThread BeginObject_PMIThread(string CADID)
```

#### Parameters

`CADID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IPMIGeomThread](STGeomApiTypes.IPMIGeomThread.md)

### <a id="STGeomApiTypes_ISTGeomReceiver_BeginPmiEntity_System_String_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_STGeomApiTypes_TSTPmiType_"></a> BeginPmiEntity\(string, TST3DPoint, TST3DPoint, TST3DPoint, TSTPmiType\)

```csharp
bool BeginPmiEntity(string ID, TST3DPoint vT, TST3DPoint vZ, TST3DPoint vX, TSTPmiType PmiType)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`vT` [TST3DPoint](STTypes.TST3DPoint.md)

`vZ` [TST3DPoint](STTypes.TST3DPoint.md)

`vX` [TST3DPoint](STTypes.TST3DPoint.md)

`PmiType` [TSTPmiType](STGeomApiTypes.TSTPmiType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_BeginPmiText_STTypes_TST3DPoint_System_Double_System_Double_System_Double_System_Int32_STGeomApiTypes_TSTPmiTextType_"></a> BeginPmiText\(TST3DPoint, double, double, double, int, TSTPmiTextType\)

```csharp
bool BeginPmiText(TST3DPoint vT, double Angle, double Height, double Length, int NumberLines, TSTPmiTextType TextType)
```

#### Parameters

`vT` [TST3DPoint](STTypes.TST3DPoint.md)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Height` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

`NumberLines` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`TextType` [TSTPmiTextType](STGeomApiTypes.TSTPmiTextType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_BezierTo2d_STTypes_TST2DPoint_STTypes_TST2DPoint_STTypes_TST2DPoint_"></a> BezierTo2d\(TST2DPoint, TST2DPoint, TST2DPoint\)

```csharp
bool BezierTo2d(TST2DPoint p1, TST2DPoint p2, TST2DPoint p3)
```

#### Parameters

`p1` [TST2DPoint](STTypes.TST2DPoint.md)

`p2` [TST2DPoint](STTypes.TST2DPoint.md)

`p3` [TST2DPoint](STTypes.TST2DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CloseBlock"></a> CloseBlock\(\)

```csharp
bool CloseBlock()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CloseComboModel"></a> CloseComboModel\(\)

```csharp
bool CloseComboModel()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CloseComboSolid"></a> CloseComboSolid\(\)

```csharp
bool CloseComboSolid()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CloseCurve2d_System_Boolean_"></a> CloseCurve2d\(bool\)

```csharp
bool CloseCurve2d(bool Close)
```

#### Parameters

`Close` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CloseCurve3d_System_Boolean_"></a> CloseCurve3d\(bool\)

```csharp
bool CloseCurve3d(bool IsClosed)
```

#### Parameters

`IsClosed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CloseFace"></a> CloseFace\(\)

```csharp
bool CloseFace()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CloseFaceLoop"></a> CloseFaceLoop\(\)

```csharp
bool CloseFaceLoop()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CloseGroupEntity"></a> CloseGroupEntity\(\)

```csharp
bool CloseGroupEntity()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CloseIntersectionCurve"></a> CloseIntersectionCurve\(\)

```csharp
bool CloseIntersectionCurve()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CloseMesh"></a> CloseMesh\(\)

```csharp
bool CloseMesh()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CloseModel"></a> CloseModel\(\)

```csharp
bool CloseModel()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CloseNurbsCurve"></a> CloseNurbsCurve\(\)

```csharp
bool CloseNurbsCurve()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CloseNurbsSurface"></a> CloseNurbsSurface\(\)

```csharp
bool CloseNurbsSurface()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CloseNurbsSurfaceB_System_Double_System_Double_System_Double_System_Double_"></a> CloseNurbsSurfaceB\(double, double, double, double\)

```csharp
bool CloseNurbsSurfaceB(double UMin, double UMax, double VMin, double VMax)
```

#### Parameters

`UMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`UMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`VMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`VMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateArc_System_String_System_Double_System_Double_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> CreateArc\(string, double, double, TST3DPoint, TST3DPoint, TST3DPoint\)

```csharp
bool CreateArc(string ID, double Radius, double Angle, TST3DPoint vT, TST3DPoint vZ, TST3DPoint vX)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`vT` [TST3DPoint](STTypes.TST3DPoint.md)

`vZ` [TST3DPoint](STTypes.TST3DPoint.md)

`vX` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateBlendBound_System_String_System_String_System_Int32_"></a> CreateBlendBound\(string, string, int\)

```csharp
bool CreateBlendBound(string ID, string Blend, int Boundary)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Blend` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Boundary` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateBlendedSurface_System_String_System_String_System_String_System_String_System_Double_System_Double_STGeomApiTypes_TSTBlendedType_STTypes_TST3DPoint_STGeomApiTypes_TSTLimitType_STTypes_TST3DPoint_STGeomApiTypes_TSTLimitType_"></a> CreateBlendedSurface\(string, string, string, string, double, double, TSTBlendedType, TST3DPoint, TSTLimitType, TST3DPoint, TSTLimitType\)

```csharp
bool CreateBlendedSurface(string ID, string FirstSurfID, string SecondSurfID, string Spine, double Range1, double Range2, TSTBlendedType BlendedType, TST3DPoint p1, TSTLimitType L1, TST3DPoint p2, TSTLimitType L2)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FirstSurfID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SecondSurfID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Spine` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Range1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Range2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`BlendedType` [TSTBlendedType](STGeomApiTypes.TSTBlendedType.md)

`p1` [TST3DPoint](STTypes.TST3DPoint.md)

`L1` [TSTLimitType](STGeomApiTypes.TSTLimitType.md)

`p2` [TST3DPoint](STTypes.TST3DPoint.md)

`L2` [TSTLimitType](STGeomApiTypes.TSTLimitType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateCircle_System_String_System_Double_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> CreateCircle\(string, double, TST3DPoint, TST3DPoint, TST3DPoint\)

```csharp
bool CreateCircle(string ID, double Radius, TST3DPoint vT, TST3DPoint vZ, TST3DPoint vX)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`vT` [TST3DPoint](STTypes.TST3DPoint.md)

`vZ` [TST3DPoint](STTypes.TST3DPoint.md)

`vX` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateConeP_System_String_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> CreateConeP\(string, TST3DPoint, TST3DPoint, TST3DPoint, double, double, double, double, double, double\)

```csharp
bool CreateConeP(string ID, TST3DPoint Location, TST3DPoint Axis, TST3DPoint RefAxis, double Radius, double SemiAngle, double Hmin, double Hmax, double Amin, double Amax)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Location` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis` [TST3DPoint](STTypes.TST3DPoint.md)

`RefAxis` [TST3DPoint](STTypes.TST3DPoint.md)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SemiAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Hmin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Hmax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Amin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Amax` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateConicalSpiral_System_String_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_System_Double_System_Double_System_Double_System_Boolean_"></a> CreateConicalSpiral\(string, TST3DPoint, TST3DPoint, TST3DPoint, double, double, double, double, bool\)

```csharp
bool CreateConicalSpiral(string ID, TST3DPoint Location, TST3DPoint Axis, TST3DPoint RefAxis, double StartRadius, double TermRadius, double Step, double Distance, bool CCW)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Location` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis` [TST3DPoint](STTypes.TST3DPoint.md)

`RefAxis` [TST3DPoint](STTypes.TST3DPoint.md)

`StartRadius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`TermRadius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Step` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Distance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CCW` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateCoordinateSystem_System_String_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> CreateCoordinateSystem\(string, TST3DPoint, TST3DPoint, TST3DPoint\)

```csharp
bool CreateCoordinateSystem(string CSID, TST3DPoint vT, TST3DPoint vZ, TST3DPoint vX)
```

#### Parameters

`CSID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`vT` [TST3DPoint](STTypes.TST3DPoint.md)

`vZ` [TST3DPoint](STTypes.TST3DPoint.md)

`vX` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateCurveOnSurface_System_String_System_String_System_String_"></a> CreateCurveOnSurface\(string, string, string\)

```csharp
bool CreateCurveOnSurface(string ID, string CurveID, string SurfaceID)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`CurveID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SurfaceID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateCylinderP_System_String_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> CreateCylinderP\(string, TST3DPoint, TST3DPoint, TST3DPoint, double, double, double, double, double\)

```csharp
bool CreateCylinderP(string ID, TST3DPoint Location, TST3DPoint Axis, TST3DPoint RefAxis, double Radius, double Hmin, double Hmax, double Amin, double Amax)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Location` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis` [TST3DPoint](STTypes.TST3DPoint.md)

`RefAxis` [TST3DPoint](STTypes.TST3DPoint.md)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Hmin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Hmax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Amin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Amax` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateEllipse_System_String_System_Double_System_Double_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> CreateEllipse\(string, double, double, TST3DPoint, TST3DPoint, TST3DPoint\)

```csharp
bool CreateEllipse(string ID, double MajRad, double MinRad, TST3DPoint vT, TST3DPoint vZ, TST3DPoint vX)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`MajRad` [double](https://learn.microsoft.com/dotnet/api/system.double)

`MinRad` [double](https://learn.microsoft.com/dotnet/api/system.double)

`vT` [TST3DPoint](STTypes.TST3DPoint.md)

`vZ` [TST3DPoint](STTypes.TST3DPoint.md)

`vX` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateEllipseArc_System_String_System_Double_System_Double_System_Double_System_Double_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> CreateEllipseArc\(string, double, double, double, double, TST3DPoint, TST3DPoint, TST3DPoint\)

```csharp
bool CreateEllipseArc(string ID, double MajRad, double MinRad, double SAng, double TAng, TST3DPoint vT, TST3DPoint vZ, TST3DPoint vX)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`MajRad` [double](https://learn.microsoft.com/dotnet/api/system.double)

`MinRad` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SAng` [double](https://learn.microsoft.com/dotnet/api/system.double)

`TAng` [double](https://learn.microsoft.com/dotnet/api/system.double)

`vT` [TST3DPoint](STTypes.TST3DPoint.md)

`vZ` [TST3DPoint](STTypes.TST3DPoint.md)

`vX` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateInversedCurve_System_String_System_String_"></a> CreateInversedCurve\(string, string\)

```csharp
bool CreateInversedCurve(string ID, string SourceCurveID)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SourceCurveID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateLineSeg_System_String_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> CreateLineSeg\(string, TST3DPoint, TST3DPoint\)

```csharp
bool CreateLineSeg(string ID, TST3DPoint sp, TST3DPoint tp)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`sp` [TST3DPoint](STTypes.TST3DPoint.md)

`tp` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateOffsetSurf_System_String_System_String_System_Double_"></a> CreateOffsetSurf\(string, string, double\)

```csharp
bool CreateOffsetSurf(string ID, string Surf, double Offset)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Surf` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Offset` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreatePlaneP_System_String_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_System_Double_System_Double_System_Double_"></a> CreatePlaneP\(string, TST3DPoint, TST3DPoint, TST3DPoint, double, double, double, double\)

```csharp
bool CreatePlaneP(string ID, TST3DPoint Location, TST3DPoint Axis, TST3DPoint RefAxis, double xMin, double yMin, double xMax, double yMax)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Location` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis` [TST3DPoint](STTypes.TST3DPoint.md)

`RefAxis` [TST3DPoint](STTypes.TST3DPoint.md)

`xMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`yMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`xMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`yMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreatePoint_System_String_STTypes_TST3DPoint_"></a> CreatePoint\(string, TST3DPoint\)

```csharp
bool CreatePoint(string ID, TST3DPoint P)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`P` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateRevSurface120_System_String_STTypes_TST3DPoint_STTypes_TST3DPoint_System_String_System_Double_System_Double_"></a> CreateRevSurface120\(string, TST3DPoint, TST3DPoint, string, double, double\)

```csharp
bool CreateRevSurface120(string ID, TST3DPoint Location, TST3DPoint Axis, string GeneratrixID, double sa, double ta)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Location` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis` [TST3DPoint](STTypes.TST3DPoint.md)

`GeneratrixID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`sa` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ta` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateSolidEdge_System_String_System_String_System_String_System_String_"></a> CreateSolidEdge\(string, string, string, string\)

```csharp
bool CreateSolidEdge(string ID, string SourceCurveID, string svID, string tvID)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SourceCurveID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`svID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`tvID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateSolidVertex_System_String_STTypes_TST3DPoint_"></a> CreateSolidVertex\(string, TST3DPoint\)

```csharp
bool CreateSolidVertex(string ID, TST3DPoint P)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`P` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateSphereP_System_String_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_"></a> CreateSphereP\(string, TST3DPoint, TST3DPoint, TST3DPoint, double\)

```csharp
bool CreateSphereP(string ID, TST3DPoint Location, TST3DPoint Axis, TST3DPoint RefAxis, double Radius)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Location` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis` [TST3DPoint](STTypes.TST3DPoint.md)

`RefAxis` [TST3DPoint](STTypes.TST3DPoint.md)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateTabSurface122_System_String_System_String_STTypes_TST3DPoint_"></a> CreateTabSurface122\(string, string, TST3DPoint\)

```csharp
bool CreateTabSurface122(string ID, string GeneratrixID, TST3DPoint ExtrusionVector)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`GeneratrixID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExtrusionVector` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateTorusP_System_String_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_System_Double_"></a> CreateTorusP\(string, TST3DPoint, TST3DPoint, TST3DPoint, double, double\)

```csharp
bool CreateTorusP(string ID, TST3DPoint Location, TST3DPoint Axis, TST3DPoint RefAxis, double MajRad, double MinRad)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Location` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis` [TST3DPoint](STTypes.TST3DPoint.md)

`RefAxis` [TST3DPoint](STTypes.TST3DPoint.md)

`MajRad` [double](https://learn.microsoft.com/dotnet/api/system.double)

`MinRad` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateTransposedUVSurface_System_String_System_String_"></a> CreateTransposedUVSurface\(string, string\)

```csharp
bool CreateTransposedUVSurface(string ID, string SourceSurface)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SourceSurface` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateTrimmedCurve_System_String_System_String_System_Double_System_Double_"></a> CreateTrimmedCurve\(string, string, double, double\)

```csharp
bool CreateTrimmedCurve(string ID, string SourceCurveID, double t1, double t2)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SourceCurveID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`t1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`t2` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateTrimmedCurve2_System_String_System_String_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> CreateTrimmedCurve2\(string, string, TST3DPoint, TST3DPoint\)

```csharp
bool CreateTrimmedCurve2(string ID, string SourceCurveID, TST3DPoint p1, TST3DPoint p2)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SourceCurveID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`p1` [TST3DPoint](STTypes.TST3DPoint.md)

`p2` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CreateView_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_System_String_"></a> CreateView\(TST3DPoint, TST3DPoint, TST3DPoint, double, string\)

```csharp
bool CreateView(TST3DPoint vT, TST3DPoint vZ, TST3DPoint vX, double Scale, string ID)
```

#### Parameters

`vT` [TST3DPoint](STTypes.TST3DPoint.md)

`vZ` [TST3DPoint](STTypes.TST3DPoint.md)

`vX` [TST3DPoint](STTypes.TST3DPoint.md)

`Scale` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CutTo2d_STTypes_TST2DPoint_"></a> CutTo2d\(TST2DPoint\)

```csharp
bool CutTo2d(TST2DPoint P)
```

#### Parameters

`P` [TST2DPoint](STTypes.TST2DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_CutTo3d_STTypes_TST3DPoint_"></a> CutTo3d\(TST3DPoint\)

```csharp
bool CutTo3d(TST3DPoint P)
```

#### Parameters

`P` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_EndObject_System_Object_"></a> EndObject\(object\)

```csharp
bool EndObject(object obj)
```

#### Parameters

`obj` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_EndPmiEntity"></a> EndPmiEntity\(\)

```csharp
bool EndPmiEntity()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_EndPmiText"></a> EndPmiText\(\)

```csharp
bool EndPmiText()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_InsertBlock_System_String_System_String_"></a> InsertBlock\(string, string\)

```csharp
bool InsertBlock(string BlockID, string NewBlockName)
```

#### Parameters

`BlockID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`NewBlockName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_InsertBlock2_System_String_System_String_System_String_"></a> InsertBlock2\(string, string, string\)

```csharp
bool InsertBlock2(string BlockID, string ID, string DisplayName)
```

#### Parameters

`BlockID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DisplayName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_LoadFile_System_String_"></a> LoadFile\(string\)

```csharp
bool LoadFile(string GeomFile)
```

#### Parameters

`GeomFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_LoadFileWithScale_System_String_System_Boolean_"></a> LoadFileWithScale\(string, bool\)

```csharp
bool LoadFileWithScale(string GeomFile, bool ADeleteFile)
```

#### Parameters

`GeomFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ADeleteFile` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_PmiAddArrow_STTypes_TST3DPoint_System_Double_STGeomApiTypes_TSTPmiArrowType_"></a> PmiAddArrow\(TST3DPoint, double, TSTPmiArrowType\)

```csharp
bool PmiAddArrow(TST3DPoint vT, double Angle, TSTPmiArrowType ArrowType)
```

#### Parameters

`vT` [TST3DPoint](STTypes.TST3DPoint.md)

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ArrowType` [TSTPmiArrowType](STGeomApiTypes.TSTPmiArrowType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_PmiAddCurve_System_String_STGeomApiTypes_TSTPmiCurveType_"></a> PmiAddCurve\(string, TSTPmiCurveType\)

```csharp
bool PmiAddCurve(string CurveID, TSTPmiCurveType CurveType)
```

#### Parameters

`CurveID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`CurveType` [TSTPmiCurveType](STGeomApiTypes.TSTPmiCurveType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_PmiAddMesh_System_String_"></a> PmiAddMesh\(string\)

```csharp
bool PmiAddMesh(string ID)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetArcToler_System_Double_"></a> SetArcToler\(double\)

```csharp
bool SetArcToler(double Value)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetCurrentColor_System_Int32_"></a> SetCurrentColor\(int\)

```csharp
bool SetCurrentColor(int Value)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetCurrentLineType_STGeomApiTypes_TSTLineType_"></a> SetCurrentLineType\(TSTLineType\)

```csharp
bool SetCurrentLineType(TSTLineType Value)
```

#### Parameters

`Value` [TSTLineType](STGeomApiTypes.TSTLineType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetCurrentLineWidth_System_Int32_"></a> SetCurrentLineWidth\(int\)

```csharp
bool SetCurrentLineWidth(int Value)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetCurrentTransform_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> SetCurrentTransform\(TST3DPoint, TST3DPoint, TST3DPoint\)

```csharp
bool SetCurrentTransform(TST3DPoint vT, TST3DPoint vZ, TST3DPoint vX)
```

#### Parameters

`vT` [TST3DPoint](STTypes.TST3DPoint.md)

`vZ` [TST3DPoint](STTypes.TST3DPoint.md)

`vX` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetCurrentTransform2_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> SetCurrentTransform2\(TST3DPoint, TST3DPoint, TST3DPoint, TST3DPoint\)

```csharp
bool SetCurrentTransform2(TST3DPoint vT, TST3DPoint vX, TST3DPoint vY, TST3DPoint vZ)
```

#### Parameters

`vT` [TST3DPoint](STTypes.TST3DPoint.md)

`vX` [TST3DPoint](STTypes.TST3DPoint.md)

`vY` [TST3DPoint](STTypes.TST3DPoint.md)

`vZ` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetCurveDomain_System_String_System_Double_System_Double_System_Double_System_Double_"></a> SetCurveDomain\(string, double, double, double, double\)

```csharp
bool SetCurveDomain(string ID, double SrcTmin, double SrcTmax, double PrxTmin, double PrxTmax)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SrcTmin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SrcTmax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`PrxTmin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`PrxTmax` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetCurveParametrization_System_String_System_Double_System_Double_"></a> SetCurveParametrization\(string, double, double\)

```csharp
bool SetCurveParametrization(string CurveID, double TMin, double TMax)
```

#### Parameters

`CurveID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`TMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetGroupEntityIsSolid_System_Boolean_"></a> SetGroupEntityIsSolid\(bool\)

```csharp
bool SetGroupEntityIsSolid(bool Value)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetIgnoreOutOfRange_System_Boolean_"></a> SetIgnoreOutOfRange\(bool\)

```csharp
bool SetIgnoreOutOfRange(bool Value)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetImportOption_STGeomApiTypes_TSTImportOption_System_Boolean_"></a> SetImportOption\(TSTImportOption, bool\)

```csharp
bool SetImportOption(TSTImportOption OptionType, bool OptionValue)
```

#### Parameters

`OptionType` [TSTImportOption](STGeomApiTypes.TSTImportOption.md)

`OptionValue` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetModelUnits_STTypes_TST_LinearMeasure_System_Double_"></a> SetModelUnits\(TST\_LinearMeasure, double\)

```csharp
bool SetModelUnits(TST_LinearMeasure Units, double MultScale)
```

#### Parameters

`Units` [TST\_LinearMeasure](STTypes.TST_LinearMeasure.md)

`MultScale` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetNurbsCurveControlPoint_System_Int32_STTypes_TST3DPoint_"></a> SetNurbsCurveControlPoint\(int, TST3DPoint\)

```csharp
bool SetNurbsCurveControlPoint(int Index, TST3DPoint P)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`P` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetNurbsCurveKnot_System_Int32_System_Double_"></a> SetNurbsCurveKnot\(int, double\)

```csharp
bool SetNurbsCurveKnot(int Index, double knot)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`knot` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetNurbsCurveWeight_System_Int32_System_Double_"></a> SetNurbsCurveWeight\(int, double\)

```csharp
bool SetNurbsCurveWeight(int Index, double w)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`w` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetNurbsSurfaceControlPoint_System_Int32_System_Int32_STTypes_TST3DPoint_"></a> SetNurbsSurfaceControlPoint\(int, int, TST3DPoint\)

```csharp
bool SetNurbsSurfaceControlPoint(int i, int j, TST3DPoint P)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`j` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`P` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetNurbsSurfaceUKnot_System_Int32_System_Double_"></a> SetNurbsSurfaceUKnot\(int, double\)

```csharp
bool SetNurbsSurfaceUKnot(int i, double Value)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetNurbsSurfaceVKnot_System_Int32_System_Double_"></a> SetNurbsSurfaceVKnot\(int, double\)

```csharp
bool SetNurbsSurfaceVKnot(int i, double Value)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetNurbsSurfaceWeight_System_Int32_System_Int32_System_Double_"></a> SetNurbsSurfaceWeight\(int, int, double\)

```csharp
bool SetNurbsSurfaceWeight(int i, int j, double Value)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`j` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetPmiAssociativity_System_Int32_System_String_"></a> SetPmiAssociativity\(int, string\)

```csharp
bool SetPmiAssociativity(int i, string ObjId)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ObjId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetPmiPreferenceD_System_String_System_Double_"></a> SetPmiPreferenceD\(string, double\)

```csharp
bool SetPmiPreferenceD(string Path, double Value)
```

#### Parameters

`Path` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetPmiPreferenceI_System_String_System_Int32_"></a> SetPmiPreferenceI\(string, int\)

```csharp
bool SetPmiPreferenceI(string Path, int Value)
```

#### Parameters

`Path` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_SetSurfaceUVDomain_System_String_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Boolean_"></a> SetSurfaceUVDomain\(string, double, double, double, double, double, double, double, double, bool\)

```csharp
bool SetSurfaceUVDomain(string ID, double SrcUmin, double SrcUmax, double SrcVmin, double SrcVmax, double PrxUmin, double PrxUmax, double PrxVmin, double PrxVmax, bool TransposeUV)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SrcUmin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SrcUmax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SrcVmin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`SrcVmax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`PrxUmin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`PrxUmax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`PrxVmin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`PrxVmax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`TransposeUV` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_StartBlock_System_String_"></a> StartBlock\(string\)

```csharp
bool StartBlock(string BlockName)
```

#### Parameters

`BlockName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_StartComboModel_System_String_"></a> StartComboModel\(string\)

```csharp
bool StartComboModel(string GeomFile)
```

#### Parameters

`GeomFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_StartComboSolid_System_String_"></a> StartComboSolid\(string\)

```csharp
bool StartComboSolid(string ID)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_StartCurve2d_System_String_STTypes_TST2DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> StartCurve2d\(string, TST2DPoint, TST3DPoint, TST3DPoint, TST3DPoint\)

```csharp
bool StartCurve2d(string ID, TST2DPoint P, TST3DPoint vT, TST3DPoint vZ, TST3DPoint vX)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`P` [TST2DPoint](STTypes.TST2DPoint.md)

`vT` [TST3DPoint](STTypes.TST3DPoint.md)

`vZ` [TST3DPoint](STTypes.TST3DPoint.md)

`vX` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_StartCurve3d_System_String_STTypes_TST3DPoint_"></a> StartCurve3d\(string, TST3DPoint\)

```csharp
bool StartCurve3d(string ID, TST3DPoint P)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`P` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_StartFace_System_String_System_String_System_Boolean_"></a> StartFace\(string, string, bool\)

```csharp
bool StartFace(string ID, string SurfaceID, bool NormalOrientation)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SurfaceID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`NormalOrientation` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_StartFaceLoop"></a> StartFaceLoop\(\)

```csharp
bool StartFaceLoop()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_StartGroupEntity_System_String_"></a> StartGroupEntity\(string\)

```csharp
bool StartGroupEntity(string EntityName)
```

#### Parameters

`EntityName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_StartGroupEntity2_System_String_System_String_"></a> StartGroupEntity2\(string, string\)

```csharp
bool StartGroupEntity2(string ID, string DisplayName)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DisplayName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_StartIntersectionCurve_System_String_System_String_System_String_STGeomApiTypes_TSTLimitType_STGeomApiTypes_TSTLimitType_System_Double_System_Double_"></a> StartIntersectionCurve\(string, string, string, TSTLimitType, TSTLimitType, double, double\)

```csharp
bool StartIntersectionCurve(string ID, string FirstSurfID, string SecondSurfID, TSTLimitType L1, TSTLimitType L2, double BaseParam, double BaseScale)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FirstSurfID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SecondSurfID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`L1` [TSTLimitType](STGeomApiTypes.TSTLimitType.md)

`L2` [TSTLimitType](STGeomApiTypes.TSTLimitType.md)

`BaseParam` [double](https://learn.microsoft.com/dotnet/api/system.double)

`BaseScale` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_StartMesh_System_String_"></a> StartMesh\(string\)

```csharp
bool StartMesh(string ID)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_StartModel"></a> StartModel\(\)

```csharp
bool StartModel()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_StartNurbsCurve_System_String_System_Int32_System_Boolean_System_Boolean_System_Boolean_System_Int32_System_Int32_"></a> StartNurbsCurve\(string, int, bool, bool, bool, int, int\)

```csharp
bool StartNurbsCurve(string ID, int Degree, bool IsPeriodic, bool IsRational, bool IsClosed, int KnotCount, int CPCount)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Degree` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`IsPeriodic` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`IsRational` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`IsClosed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`KnotCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`CPCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomReceiver_StartNurbsSurface_System_String_System_Int32_System_Int32_System_Int32_System_Int32_System_Boolean_System_Boolean_System_Boolean_System_Boolean_System_Boolean_"></a> StartNurbsSurface\(string, int, int, int, int, bool, bool, bool, bool, bool\)

```csharp
bool StartNurbsSurface(string ID, int K1, int K2, int UDegree, int VDegree, bool UClosed, bool VClosed, bool UPeriodic, bool VPeriodic, bool Rational)
```

#### Parameters

`ID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`K1` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`K2` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`UDegree` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`VDegree` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`UClosed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`VClosed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`UPeriodic` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`VPeriodic` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Rational` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

