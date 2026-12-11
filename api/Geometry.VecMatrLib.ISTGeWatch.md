# <a id="Geometry_VecMatrLib_ISTGeWatch"></a> Interface ISTGeWatch

Namespace: [Geometry.VecMatrLib](Geometry.VecMatrLib.md)  
Assembly: Geometry.VecMatrLib.dll  

```csharp
public interface ISTGeWatch
```

## Methods

### <a id="Geometry_VecMatrLib_ISTGeWatch_AddTriangleVertex_System_Double_System_Double_System_Double_"></a> AddTriangleVertex\(double, double, double\)

```csharp
void AddTriangleVertex(double x, double y, double z)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_ISTGeWatch_Arc_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_String_"></a> Arc\(double, double, double, double, double, double, double, string\)

```csharp
void Arc(double x1, double y1, double x2, double y2, double xc, double yc, double r, string Name)
```

#### Parameters

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`xc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`yc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_ArcTo_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> ArcTo\(double, double, double, double, double\)

```csharp
void ArcTo(double x, double y, double xc, double yc, double r)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`xc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`yc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_ISTGeWatch_ArcTo3d_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> ArcTo3d\(T3DPoint, T3DPoint, T3DPoint, double\)

```csharp
void ArcTo3d(T3DPoint endP, T3DPoint centerP, T3DPoint planeNormal, double radius)
```

#### Parameters

`endP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`centerP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`planeNormal` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_ISTGeWatch_ArcTo3d_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> ArcTo3d\(T3DPoint, T3DPoint\)

```csharp
void ArcTo3d(T3DPoint middleP, T3DPoint endP)
```

#### Parameters

`middleP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`endP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_ISTGeWatch_Arrow_System_Double_System_Double_System_Double_System_Double_System_String_"></a> Arrow\(double, double, double, double, string\)

```csharp
void Arrow(double x, double y, double tx, double ty, string Name)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ty` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_Arrow3d_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_String_"></a> Arrow3d\(double, double, double, double, double, double, string\)

```csharp
void Arrow3d(double x, double y, double z, double tx, double ty, double tz, string Name)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ty` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tz` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_Arrow3d_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_String_"></a> Arrow3d\(T3DPoint, T3DPoint, string\)

```csharp
void Arrow3d(T3DPoint p, T3DPoint tn, string Name)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`tn` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_Box_System_Double_System_Double_System_Double_System_Double_System_String_"></a> Box\(double, double, double, double, string\)

```csharp
void Box(double xMin, double yMin, double xMax, double yMax, string Name)
```

#### Parameters

`xMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`yMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`xMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`yMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_Circle_System_Double_System_Double_System_Double_System_String_"></a> Circle\(double, double, double, string\)

```csharp
void Circle(double xc, double yc, double r, string Name)
```

#### Parameters

`xc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`yc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="Geometry_VecMatrLib_ISTGeWatch_ClearImmediate"></a> ClearImmediate\(\)

```csharp
void ClearImmediate()
```

### <a id="Geometry_VecMatrLib_ISTGeWatch_CloseObject"></a> CloseObject\(\)

```csharp
void CloseObject()
```

### <a id="Geometry_VecMatrLib_ISTGeWatch_CloseTriangles"></a> CloseTriangles\(\)

```csharp
void CloseTriangles()
```

### <a id="Geometry_VecMatrLib_ISTGeWatch_CoordSys_Geometry_VecMatrLib_T3DMatrix_System_String_"></a> CoordSys\(T3DMatrix, string\)

```csharp
void CoordSys(T3DMatrix cs, string Name)
```

#### Parameters

`cs` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_CoordSys_Geometry_VecMatrLib_T3DMatrix_System_Double_System_String_"></a> CoordSys\(T3DMatrix, double, string\)

```csharp
void CoordSys(T3DMatrix cs, double length, string Name)
```

#### Parameters

`cs` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

`length` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_Cube_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> Cube\(double, double, double, double, double, double\)

```csharp
void Cube(double xMin, double yMin, double zMin, double xMax, double yMax, double zMax)
```

#### Parameters

`xMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`yMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`zMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`xMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`yMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`zMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_ISTGeWatch_CutTo_System_Double_System_Double_"></a> CutTo\(double, double\)

```csharp
void CutTo(double x, double y)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_ISTGeWatch_CutTo3d_Geometry_VecMatrLib_T3DPoint_"></a> CutTo3d\(T3DPoint\)

```csharp
void CutTo3d(T3DPoint p)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_ISTGeWatch_CutTo3d_System_Double_System_Double_System_Double_"></a> CutTo3d\(double, double, double\)

```csharp
void CutTo3d(double x, double y, double z)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_ISTGeWatch_GetFlag_System_String_"></a> GetFlag\(string\)

```csharp
bool GetFlag(string name)
```

#### Parameters

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_ISTGeWatch_Line_System_Double_System_Double_System_Double_System_Double_System_String_"></a> Line\(double, double, double, double, string\)

```csharp
void Line(double x1, double y1, double x2, double y2, string Name)
```

#### Parameters

`x1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`x2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_LineColor_System_Int32_"></a> LineColor\(int\)

```csharp
void LineColor(int Value)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_ISTGeWatch_LineWidth_System_Int32_"></a> LineWidth\(int\)

```csharp
void LineWidth(int Value)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_ISTGeWatch_OpenObject_System_String_"></a> OpenObject\(string\)

```csharp
bool OpenObject(string Identifier)
```

#### Parameters

`Identifier` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_ISTGeWatch_OpenObject_System_String_System_Boolean_"></a> OpenObject\(string, bool\)

```csharp
bool OpenObject(string Identifier, bool ReWrite)
```

#### Parameters

`Identifier` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ReWrite` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_ISTGeWatch_Point_System_Double_System_Double_System_String_"></a> Point\(double, double, string\)

```csharp
void Point(double x, double y, string Name)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_Point3d_Geometry_VecMatrLib_T3DPoint_System_String_"></a> Point3d\(T3DPoint, string\)

```csharp
void Point3d(T3DPoint p, string Name)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_Point3d_System_Double_System_Double_System_Double_System_String_"></a> Point3d\(double, double, double, string\)

```csharp
void Point3d(double x, double y, double z, string Name)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_SetFormat_System_Int32_System_Int32_"></a> SetFormat\(int, int\)

```csharp
void SetFormat(int Attribute, int Value)
```

#### Parameters

`Attribute` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_ISTGeWatch_SetObjectLCS_Geometry_VecMatrLib_T3DMatrix_"></a> SetObjectLCS\(T3DMatrix\)

```csharp
void SetObjectLCS(T3DMatrix M)
```

#### Parameters

`M` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

### <a id="Geometry_VecMatrLib_ISTGeWatch_SetProperty_System_String_System_Double_"></a> SetProperty\(string, double\)

```csharp
void SetProperty(string Name, double Value)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_ISTGeWatch_SetVertexNormal_System_Double_System_Double_System_Double_"></a> SetVertexNormal\(double, double, double\)

```csharp
void SetVertexNormal(double x, double y, double z)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_ISTGeWatch_StartCurve_System_Double_System_Double_System_String_"></a> StartCurve\(double, double, string\)

```csharp
void StartCurve(double x, double y, string Name)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_StartCurve3d_Geometry_VecMatrLib_T3DPoint_"></a> StartCurve3d\(T3DPoint\)

```csharp
void StartCurve3d(T3DPoint p)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_ISTGeWatch_StartCurve3d_Geometry_VecMatrLib_T3DPoint_System_String_"></a> StartCurve3d\(T3DPoint, string\)

```csharp
void StartCurve3d(T3DPoint p, string Name)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_StartCurve3d_System_Double_System_Double_System_Double_System_String_"></a> StartCurve3d\(double, double, double, string\)

```csharp
void StartCurve3d(double x, double y, double z, string Name)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_ISTGeWatch_StartTriangles"></a> StartTriangles\(\)

```csharp
void StartTriangles()
```

### <a id="Geometry_VecMatrLib_ISTGeWatch_StopCurve_System_Boolean_"></a> StopCurve\(bool\)

```csharp
void StopCurve(bool IsClosed)
```

#### Parameters

`IsClosed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_ISTGeWatch_StopCurve3d_System_Boolean_"></a> StopCurve3d\(bool\)

```csharp
void StopCurve3d(bool IsClosed)
```

#### Parameters

`IsClosed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_ISTGeWatch_glBegin_System_Int32_"></a> glBegin\(int\)

```csharp
void glBegin(int pType)
```

#### Parameters

`pType` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_ISTGeWatch_glEnd"></a> glEnd\(\)

```csharp
void glEnd()
```

### <a id="Geometry_VecMatrLib_ISTGeWatch_glNormal_Geometry_VecMatrLib_T3DPoint_"></a> glNormal\(T3DPoint\)

```csharp
void glNormal(T3DPoint p)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_ISTGeWatch_glVertex_Geometry_VecMatrLib_T3DPoint_"></a> glVertex\(T3DPoint\)

```csharp
void glVertex(T3DPoint p)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

