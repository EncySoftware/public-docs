# <a id="Geometry_VecMatrLib_T3DBox"></a> Struct T3DBox

Namespace: [Geometry.VecMatrLib](Geometry.VecMatrLib.md)  
Assembly: Geometry.VecMatrLib.dll  

```csharp
public struct T3DBox
```

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="Geometry_VecMatrLib_T3DBox__ctor_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> T3DBox\(T3DPoint, T3DPoint\)

```csharp
public T3DBox(T3DPoint Min, T3DPoint Max)
```

#### Parameters

`Min` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Max` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DBox__ctor_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> T3DBox\(double, double, double, double, double, double\)

```csharp
public T3DBox(double X1, double Y1, double Z1, double X2, double Y2, double Z2)
```

#### Parameters

`X1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`X2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z2` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox__ctor_Geometry_VecMatrLib_T2DBox_System_Double_"></a> T3DBox\(T2DBox, double\)

```csharp
public T3DBox(T2DBox b, double z = 0)
```

#### Parameters

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox__ctor_Geometry_VecMatrLib_T2DBox_System_Double_System_Double_"></a> T3DBox\(T2DBox, double, double\)

```csharp
public T3DBox(T2DBox b, double zMin, double zMax)
```

#### Parameters

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`zMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`zMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

## Fields

### <a id="Geometry_VecMatrLib_T3DBox_DiagLen"></a> DiagLen

```csharp
public double DiagLen
```

#### Field Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_DiagLenIsCalcd"></a> DiagLenIsCalcd

```csharp
public bool DiagLenIsCalcd
```

#### Field Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_Empty"></a> Empty

```csharp
public bool Empty
```

#### Field Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Properties

### <a id="Geometry_VecMatrLib_T3DBox_Depth"></a> Depth

```csharp
public double Depth { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_Height"></a> Height

```csharp
public double Height { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_Max"></a> Max

```csharp
public T3DPoint Max { readonly get; set; }
```

#### Property Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DBox_Min"></a> Min

```csharp
public T3DPoint Min { readonly get; set; }
```

#### Property Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DBox_Width"></a> Width

```csharp
public double Width { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="Geometry_VecMatrLib_T3DBox_AddBox_Geometry_VecMatrLib_T3DBox_"></a> AddBox\(T3DBox\)

```csharp
public T3DBox AddBox(T3DBox b)
```

#### Parameters

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_AddCoordBox_Geometry_VecMatrLib_T3DBox_System_Int32_System_Double_"></a> AddCoordBox\(T3DBox, int, double\)

```csharp
public void AddCoordBox(T3DBox box, int NCoord, double Value)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`NCoord` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_AddEnlargedBoxes_Geometry_VecMatrLib_T3DBox__Geometry_VecMatrLib_T3DBox_System_Double_"></a> AddEnlargedBoxes\(ref T3DBox, T3DBox, double\)

```csharp
public void AddEnlargedBoxes(ref T3DBox box, T3DBox b, double Stock)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`Stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_AddPoint_Geometry_VecMatrLib_T3DPoint_"></a> AddPoint\(T3DPoint\)

```csharp
public T3DBox AddPoint(T3DPoint p)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_AddPointBox_Geometry_VecMatrLib_T3DBox__Geometry_VecMatrLib_T3DPoint_"></a> AddPointBox\(ref T3DBox, T3DPoint\)

```csharp
public void AddPointBox(ref T3DBox box, T3DPoint point)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`point` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DBox_Box3d_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> Box3d\(T3DPoint, T3DPoint\)

```csharp
public T3DBox Box3d(T3DPoint p1, T3DPoint p2)
```

#### Parameters

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`p2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_Box3d_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> Box3d\(T3DPoint, double\)

```csharp
public T3DBox Box3d(T3DPoint p, double Enlarge = 0)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Enlarge` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_Box3d_Geometry_VecMatrLib_T2DBox_System_Double_"></a> Box3d\(T2DBox, double\)

```csharp
public T3DBox Box3d(T2DBox b, double Z = 0)
```

#### Parameters

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_Box3d_Geometry_VecMatrLib_T2DBox_System_Double_System_Double_"></a> Box3d\(T2DBox, double, double\)

```csharp
public T3DBox Box3d(T2DBox b, double zMin, double zMax)
```

#### Parameters

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`zMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`zMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_BoxInBoxes_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DBox_"></a> BoxInBoxes\(T3DBox, T3DBox\)

```csharp
public static int BoxInBoxes(T3DBox box, T3DBox b)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_T3DBox_BxM_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DMatrix_"></a> BxM\(T3DBox, T3DMatrix\)

```csharp
public T3DBox BxM(T3DBox bb, T3DMatrix M)
```

#### Parameters

`bb` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`M` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

#### Returns

 [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_CoordInsideBox_Geometry_VecMatrLib_T3DBox_System_Int32_System_Double_"></a> CoordInsideBox\(T3DBox, int, double\)

```csharp
public int CoordInsideBox(T3DBox box, int NCoord, double Value)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`NCoord` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_T3DBox_DiagLength_Geometry_VecMatrLib_T3DBox_"></a> DiagLength\(T3DBox\)

```csharp
public static double DiagLength(T3DBox b)
```

#### Parameters

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_Enlarge_System_Double_System_Double_System_Double_"></a> Enlarge\(double, double, double\)

```csharp
public void Enlarge(double sx, double sy, double sz)
```

#### Parameters

`sx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sy` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sz` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_Enlarge_System_Double_"></a> Enlarge\(double\)

```csharp
public void Enlarge(double s)
```

#### Parameters

`s` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_EnlargeBoxes_Geometry_VecMatrLib_T3DBox__System_Double_"></a> EnlargeBoxes\(ref T3DBox, double\)

```csharp
public void EnlargeBoxes(ref T3DBox box, double Stock)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`Stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object obj)
```

#### Parameters

`obj` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_Equals_Geometry_VecMatrLib_T3DBox_"></a> Equals\(T3DBox\)

```csharp
public bool Equals(T3DBox b)
```

#### Parameters

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_Equals_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DBox_"></a> Equals\(T3DBox, T3DBox\)

```csharp
public static bool Equals(T3DBox b1, T3DBox b2)
```

#### Parameters

`b1` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`b2` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_Equals_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DBox_System_Double_"></a> Equals\(T3DBox, T3DBox, double\)

```csharp
public static bool Equals(T3DBox b1, T3DBox b2, double tolerance)
```

#### Parameters

`b1` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`b2` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_ExtendBoxAlongAxis_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> ExtendBoxAlongAxis\(T3DBox, T3DPoint, double\)

```csharp
public void ExtendBoxAlongAxis(T3DBox b, T3DPoint n, double L)
```

#### Parameters

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`n` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`L` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_GetBoxVertex_System_Int32_"></a> GetBoxVertex\(int\)

```csharp
public T3DPoint GetBoxVertex(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DBox_GetBoxVertex_Geometry_VecMatrLib_T3DBox_System_Int32_"></a> GetBoxVertex\(T3DBox, int\)

```csharp
public static T3DPoint GetBoxVertex(T3DBox box, int index)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DBox_GetCylBox3d_System_Double_System_Double_System_Double_System_Int32_"></a> GetCylBox3d\(double, double, double, int\)

```csharp
public T3DBox GetCylBox3d(double HMin, double HMax, double R, int axis)
```

#### Parameters

`HMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

`axis` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_GetDiagLenBox_Geometry_VecMatrLib_T3DBox__"></a> GetDiagLenBox\(ref T3DBox\)

```csharp
public double GetDiagLenBox(ref T3DBox box)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_T3DBox_GetLocalBox_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DMatrix_"></a> GetLocalBox\(T3DBox, T3DMatrix\)

```csharp
public static T3DBox GetLocalBox(T3DBox b, T3DMatrix m)
```

#### Parameters

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`m` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

#### Returns

 [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_GetMaxNumberBox_Geometry_VecMatrLib_T3DBox_"></a> GetMaxNumberBox\(T3DBox\)

```csharp
public static double GetMaxNumberBox(T3DBox Box)
```

#### Parameters

`Box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_GetPc"></a> GetPc\(\)

```csharp
public T3DPoint GetPc()
```

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DBox_GetRayPointParam_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> GetRayPointParam\(T3DPoint, T3DPoint, T3DPoint\)

```csharp
public static double GetRayPointParam(T3DPoint p, T3DPoint rp, T3DPoint rt)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`rp` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`rt` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_GetRayTracePlanePoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_Geometry_VecMatrLib_T3DPoint__"></a> GetRayTracePlanePoint\(T3DPoint, T3DPoint, T3DPoint, double, out T3DPoint\)

```csharp
public bool GetRayTracePlanePoint(T3DPoint RayP, T3DPoint RayDir, T3DPoint N, double D, out T3DPoint ip)
```

#### Parameters

`RayP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`RayDir` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`N` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`D` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ip` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_GetTurnSolidBox_Geometry_VecMatrLib_T3DBox_"></a> GetTurnSolidBox\(T3DBox\)

```csharp
public T3DBox GetTurnSolidBox(T3DBox gb)
```

#### Parameters

`gb` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_InDiapArgument_System_Double_System_Double_System_Double_"></a> InDiapArgument\(double, double, double\)

```csharp
public static bool InDiapArgument(double arg, double argMin, double argMax)
```

#### Parameters

`arg` [double](https://learn.microsoft.com/dotnet/api/system.double)

`argMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`argMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_IsBoxInBox_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DBox_System_Double_"></a> IsBoxInBox\(T3DBox, T3DBox, double\)

```csharp
public static bool IsBoxInBox(T3DBox BigBox, T3DBox CheckBox, double Stock = 0)
```

#### Parameters

`BigBox` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`CheckBox` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`Stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_IsBoxIntersPlane_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> IsBoxIntersPlane\(T3DBox, T3DPoint, T3DPoint, double\)

```csharp
public bool IsBoxIntersPlane(T3DBox b, T3DPoint N, T3DPoint P0, double Tol = 0)
```

#### Parameters

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`N` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`P0` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_IsCutIntersBox_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> IsCutIntersBox\(T3DBox, T3DPoint, T3DPoint\)

```csharp
public static bool IsCutIntersBox(T3DBox box, T3DPoint p1, T3DPoint p2)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`p2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_IsEqD_System_Double_System_Double_System_Double_"></a> IsEqD\(double, double, double\)

```csharp
public static bool IsEqD(double a, double b, double tol = 0)
```

#### Parameters

`a` [double](https://learn.microsoft.com/dotnet/api/system.double)

`b` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_IsEqualBox_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DBox_"></a> IsEqualBox\(T3DBox, T3DBox\)

```csharp
public bool IsEqualBox(T3DBox box, T3DBox b)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_IsInnerPoint_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> IsInnerPoint\(T3DPoint, double\)

```csharp
public bool IsInnerPoint(T3DPoint p, double tol)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_IsIntersBox_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DBox_"></a> IsIntersBox\(T3DBox, T3DBox\)

```csharp
public bool IsIntersBox(T3DBox box, T3DBox b)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_IsLineExtIntersBox_Geometry_VecMatrLib_T3DBox_System_Double_System_Double_System_Double_System_Double_"></a> IsLineExtIntersBox\(T3DBox, double, double, double, double\)

```csharp
public static bool IsLineExtIntersBox(T3DBox box, double A, double B, double C, double zer)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`A` [double](https://learn.microsoft.com/dotnet/api/system.double)

`B` [double](https://learn.microsoft.com/dotnet/api/system.double)

`C` [double](https://learn.microsoft.com/dotnet/api/system.double)

`zer` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_IsLineInters3DBox_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> IsLineInters3DBox\(T3DBox, T3DPoint, T3DPoint, double\)

```csharp
public bool IsLineInters3DBox(T3DBox box, T3DPoint P, T3DPoint V, double Tol = 0)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`P` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`V` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_IsLineIntersBox_Geometry_VecMatrLib_T3DBox_System_Double_System_Double_System_Double_"></a> IsLineIntersBox\(T3DBox, double, double, double\)

```csharp
public static bool IsLineIntersBox(T3DBox box, double A, double B, double C)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`A` [double](https://learn.microsoft.com/dotnet/api/system.double)

`B` [double](https://learn.microsoft.com/dotnet/api/system.double)

`C` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_MakeScaledBox3d_Geometry_VecMatrLib_T3DBox_System_Double_"></a> MakeScaledBox3d\(T3DBox, double\)

```csharp
public static T3DBox MakeScaledBox3d(T3DBox b, double s)
```

#### Parameters

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`s` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_MaxNumber_Geometry_VecMatrLib_T3DPoint_"></a> MaxNumber\(T3DPoint\)

```csharp
public static double MaxNumber(T3DPoint p)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_PointBoxDist_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DBox_"></a> PointBoxDist\(T3DPoint, T3DBox\)

```csharp
public static double PointBoxDist(T3DPoint p, T3DBox b)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_PointInsideBox_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DPoint_"></a> PointInsideBox\(T3DBox, T3DPoint\)

```csharp
public int PointInsideBox(T3DBox box, T3DPoint pp)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`pp` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_T3DBox_PointRayDist_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> PointRayDist\(T3DPoint, T3DPoint, T3DPoint\)

```csharp
public double PointRayDist(T3DPoint p, T3DPoint rp, T3DPoint rn)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`rp` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`rn` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_Point_x_Matr_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DMatrix_"></a> Point\_x\_Matr\(T3DPoint, T3DMatrix\)

```csharp
public static T3DPoint Point_x_Matr(T3DPoint p, T3DMatrix m)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`m` [T3DMatrix](Geometry.VecMatrLib.T3DMatrix.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DBox_RayTraceBox_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_Geometry_VecMatrLib_T3DPoint__"></a> RayTraceBox\(T3DBox, T3DPoint, T3DPoint, double, out T3DPoint\)

```csharp
public bool RayTraceBox(T3DBox box, T3DPoint P, T3DPoint N, double Stock, out T3DPoint IntersectionP)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`P` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`N` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`IntersectionP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_ResetBoxes_Geometry_VecMatrLib_T3DBox_"></a> ResetBoxes\(T3DBox\)

```csharp
public void ResetBoxes(T3DBox b)
```

#### Parameters

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_ScaleBox_Geometry_VecMatrLib_T3DBox__System_Double_"></a> ScaleBox\(ref T3DBox, double\)

```csharp
public void ScaleBox(ref T3DBox b, double s)
```

#### Parameters

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`s` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DBox_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_T3DBox_TurnOutBoxes_Geometry_VecMatrLib_T3DBox__"></a> TurnOutBoxes\(ref T3DBox\)

```csharp
public void TurnOutBoxes(ref T3DBox b)
```

#### Parameters

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_UpRound_System_Double_System_Double_"></a> UpRound\(double, double\)

```csharp
public static int UpRound(double d, double tol = 0)
```

#### Parameters

`d` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_T3DBox_VecLenZ_Geometry_VecMatrLib_T3DPoint_"></a> VecLenZ\(T3DPoint\)

```csharp
public static double VecLenZ(T3DPoint p)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Operators

### <a id="Geometry_VecMatrLib_T3DBox_op_Addition_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DBox_"></a> operator \+\(T3DBox, T3DBox\)

```csharp
public static T3DBox operator +(T3DBox b1, T3DBox b2)
```

#### Parameters

`b1` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`b2` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_op_Equality_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DBox_"></a> operator ==\(T3DBox, T3DBox\)

```csharp
public static bool operator ==(T3DBox b1, T3DBox b2)
```

#### Parameters

`b1` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`b2` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DBox_op_Implicit_Geometry_VecMatrLib_T3DBox__STTypes_TST3DBox"></a> implicit operator TST3DBox\(T3DBox\)

```csharp
public static implicit operator TST3DBox(T3DBox b)
```

#### Parameters

`b` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [TST3DBox](STTypes.TST3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_op_Implicit_STTypes_TST3DBox__Geometry_VecMatrLib_T3DBox"></a> implicit operator T3DBox\(TST3DBox\)

```csharp
public static implicit operator T3DBox(TST3DBox p)
```

#### Parameters

`p` [TST3DBox](STTypes.TST3DBox.md)

#### Returns

 [T3DBox](Geometry.VecMatrLib.T3DBox.md)

### <a id="Geometry_VecMatrLib_T3DBox_op_Inequality_Geometry_VecMatrLib_T3DBox_Geometry_VecMatrLib_T3DBox_"></a> operator \!=\(T3DBox, T3DBox\)

```csharp
public static bool operator !=(T3DBox b1, T3DBox b2)
```

#### Parameters

`b1` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

`b2` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

