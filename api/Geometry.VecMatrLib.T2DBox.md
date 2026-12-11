# <a id="Geometry_VecMatrLib_T2DBox"></a> Struct T2DBox

Namespace: [Geometry.VecMatrLib](Geometry.VecMatrLib.md)  
Assembly: Geometry.VecMatrLib.dll  

```csharp
public struct T2DBox
```

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="Geometry_VecMatrLib_T2DBox__ctor_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> T2DBox\(T2DPoint, T2DPoint\)

```csharp
public T2DBox(T2DPoint Min, T2DPoint Max)
```

#### Parameters

`Min` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`Max` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DBox__ctor_System_Double_System_Double_System_Double_System_Double_"></a> T2DBox\(double, double, double, double\)

```csharp
public T2DBox(double X1, double Y1, double X2, double Y2)
```

#### Parameters

`X1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`X2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y2` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox__ctor_Geometry_VecMatrLib_T2DPoint_System_Double_"></a> T2DBox\(T2DPoint, double\)

```csharp
public T2DBox(T2DPoint p, double r)
```

#### Parameters

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`r` [double](https://learn.microsoft.com/dotnet/api/system.double)

## Fields

### <a id="Geometry_VecMatrLib_T2DBox_DiagLen"></a> DiagLen

```csharp
public double DiagLen
```

#### Field Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_DiagLenIsCalcd"></a> DiagLenIsCalcd

```csharp
public bool DiagLenIsCalcd
```

#### Field Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_Empty"></a> Empty

```csharp
public bool Empty
```

#### Field Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Properties

### <a id="Geometry_VecMatrLib_T2DBox_Center"></a> Center

```csharp
public T2DPoint Center { get; }
```

#### Property Value

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DBox_Height"></a> Height

```csharp
public double Height { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_Max"></a> Max

```csharp
public T2DPoint Max { readonly get; set; }
```

#### Property Value

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DBox_Min"></a> Min

```csharp
public T2DPoint Min { readonly get; set; }
```

#### Property Value

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DBox_Width"></a> Width

```csharp
public double Width { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="Geometry_VecMatrLib_T2DBox_AddBox_Geometry_VecMatrLib_T2DBox_"></a> AddBox\(T2DBox\)

```csharp
public T2DBox AddBox(T2DBox b)
```

#### Parameters

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

#### Returns

 [T2DBox](Geometry.VecMatrLib.T2DBox.md)

### <a id="Geometry_VecMatrLib_T2DBox_AddCoordBox_Geometry_VecMatrLib_T2DBox_System_Int32_System_Double_"></a> AddCoordBox\(T2DBox, int, double\)

```csharp
public void AddCoordBox(T2DBox box, int NCoord, double Value)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`NCoord` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_AddEnlargedBoxes_Geometry_VecMatrLib_T2DBox__Geometry_VecMatrLib_T2DBox_System_Double_"></a> AddEnlargedBoxes\(ref T2DBox, T2DBox, double\)

```csharp
public void AddEnlargedBoxes(ref T2DBox box, T2DBox b, double Stock)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`Stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_AddPoint_Geometry_VecMatrLib_T2DPoint_"></a> AddPoint\(T2DPoint\)

```csharp
public T2DBox AddPoint(T2DPoint p)
```

#### Parameters

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [T2DBox](Geometry.VecMatrLib.T2DBox.md)

### <a id="Geometry_VecMatrLib_T2DBox_AddPointBox_Geometry_VecMatrLib_T2DBox__Geometry_VecMatrLib_T2DPoint_"></a> AddPointBox\(ref T2DBox, T2DPoint\)

```csharp
public void AddPointBox(ref T2DBox box, T2DPoint point)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`point` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DBox_AddPointBox_Geometry_VecMatrLib_T2DBox__Geometry_VecMatrLib_T2DPoint_System_Double_"></a> AddPointBox\(ref T2DBox, T2DPoint, double\)

```csharp
public void AddPointBox(ref T2DBox box, T2DPoint P, double Stock)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`P` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`Stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_AddPointBox_Geometry_VecMatrLib_T2DBox__Geometry_VecMatrLib_T3DPoint_"></a> AddPointBox\(ref T2DBox, T3DPoint\)

```csharp
public void AddPointBox(ref T2DBox box, T3DPoint P)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`P` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T2DBox_Box2d_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> Box2d\(T2DPoint, T2DPoint\)

```csharp
public T2DBox Box2d(T2DPoint p1, T2DPoint p2)
```

#### Parameters

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`p2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [T2DBox](Geometry.VecMatrLib.T2DBox.md)

### <a id="Geometry_VecMatrLib_T2DBox_Box2d_Geometry_VecMatrLib_T3DBox_"></a> Box2d\(T3DBox\)

```csharp
public T2DBox Box2d(T3DBox bb)
```

#### Parameters

`bb` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [T2DBox](Geometry.VecMatrLib.T2DBox.md)

### <a id="Geometry_VecMatrLib_T2DBox_Box2d_System_Double_System_Double_System_Double_System_Double_"></a> Box2d\(double, double, double, double\)

```csharp
public T2DBox Box2d(double Xmin, double Ymin, double Xmax, double Ymax)
```

#### Parameters

`Xmin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Ymin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Xmax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Ymax` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T2DBox](Geometry.VecMatrLib.T2DBox.md)

### <a id="Geometry_VecMatrLib_T2DBox_Box2d_Geometry_VecMatrLib_T2DPoint_System_Double_"></a> Box2d\(T2DPoint, double\)

```csharp
public T2DBox Box2d(T2DPoint p, double R)
```

#### Parameters

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T2DBox](Geometry.VecMatrLib.T2DBox.md)

### <a id="Geometry_VecMatrLib_T2DBox_CalcCutBox_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> CalcCutBox\(T2DPoint, T2DPoint\)

```csharp
public T2DBox CalcCutBox(T2DPoint p1, T2DPoint p2)
```

#### Parameters

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`p2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [T2DBox](Geometry.VecMatrLib.T2DBox.md)

### <a id="Geometry_VecMatrLib_T2DBox_CoordInsideBox_Geometry_VecMatrLib_T2DBox_System_Int32_System_Double_"></a> CoordInsideBox\(T2DBox, int, double\)

```csharp
public int CoordInsideBox(T2DBox box, int NCoord, double Value)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`NCoord` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_T2DBox_DiagLength_Geometry_VecMatrLib_T2DBox_"></a> DiagLength\(T2DBox\)

```csharp
public static double DiagLength(T2DBox b)
```

#### Parameters

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_EnlargeBoxes_Geometry_VecMatrLib_T2DBox__System_Double_"></a> EnlargeBoxes\(ref T2DBox, double\)

```csharp
public void EnlargeBoxes(ref T2DBox box, double Stock)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`Stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object obj)
```

#### Parameters

`obj` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_Equals_Geometry_VecMatrLib_T2DBox_"></a> Equals\(T2DBox\)

```csharp
public bool Equals(T2DBox b)
```

#### Parameters

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_Equals_Geometry_VecMatrLib_T2DBox_Geometry_VecMatrLib_T2DBox_"></a> Equals\(T2DBox, T2DBox\)

```csharp
public static bool Equals(T2DBox b1, T2DBox b2)
```

#### Parameters

`b1` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`b2` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_Equals_Geometry_VecMatrLib_T2DBox_Geometry_VecMatrLib_T2DBox_System_Double_"></a> Equals\(T2DBox, T2DBox, double\)

```csharp
public static bool Equals(T2DBox b1, T2DBox b2, double tolerance)
```

#### Parameters

`b1` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`b2` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_GetBoxVertex_System_Int32_"></a> GetBoxVertex\(int\)

```csharp
public T2DPoint GetBoxVertex(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DBox_GetBoxVertex_Geometry_VecMatrLib_T2DBox_System_Int32_"></a> GetBoxVertex\(T2DBox, int\)

```csharp
public static T2DPoint GetBoxVertex(T2DBox box, int index)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_T2DBox_GetDiagLenBox_Geometry_VecMatrLib_T2DBox_"></a> GetDiagLenBox\(T2DBox\)

```csharp
public double GetDiagLenBox(T2DBox box)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_T2DBox_GetMaxNumberBox_Geometry_VecMatrLib_T2DBox_"></a> GetMaxNumberBox\(T2DBox\)

```csharp
public static double GetMaxNumberBox(T2DBox Box)
```

#### Parameters

`Box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_GetRayPointParam_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> GetRayPointParam\(T2DPoint, T2DPoint, T2DPoint\)

```csharp
public static double GetRayPointParam(T2DPoint p, T2DPoint rp, T2DPoint rt)
```

#### Parameters

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`rp` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`rt` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_GetTurnBox_Geometry_VecMatrLib_T3DBox_"></a> GetTurnBox\(T3DBox\)

```csharp
public T2DBox GetTurnBox(T3DBox box)
```

#### Parameters

`box` [T3DBox](Geometry.VecMatrLib.T3DBox.md)

#### Returns

 [T2DBox](Geometry.VecMatrLib.T2DBox.md)

### <a id="Geometry_VecMatrLib_T2DBox_GetTurnBox_Geometry_VecMatrLib_T2DBox_"></a> GetTurnBox\(T2DBox\)

```csharp
public T2DBox GetTurnBox(T2DBox box)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

#### Returns

 [T2DBox](Geometry.VecMatrLib.T2DBox.md)

### <a id="Geometry_VecMatrLib_T2DBox_InDiapArgument_System_Double_System_Double_System_Double_"></a> InDiapArgument\(double, double, double\)

```csharp
public static bool InDiapArgument(double arg, double argMin, double argMax)
```

#### Parameters

`arg` [double](https://learn.microsoft.com/dotnet/api/system.double)

`argMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`argMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_IntersLines2d_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint__"></a> IntersLines2d\(T2DPoint, T2DPoint, T2DPoint, T2DPoint, out T2DPoint\)

```csharp
public bool IntersLines2d(T2DPoint p1, T2DPoint t1, T2DPoint p2, T2DPoint t2, out T2DPoint ip)
```

#### Parameters

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`t1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`p2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`t2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`ip` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_IsCutIntersBox_Geometry_VecMatrLib_T2DBox_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> IsCutIntersBox\(T2DBox, T2DPoint, T2DPoint\)

```csharp
public static bool IsCutIntersBox(T2DBox box, T2DPoint p1, T2DPoint p2)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`p1` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`p2` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_IsEqD_System_Double_System_Double_System_Double_"></a> IsEqD\(double, double, double\)

```csharp
public static bool IsEqD(double a, double b, double tol = 0)
```

#### Parameters

`a` [double](https://learn.microsoft.com/dotnet/api/system.double)

`b` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_IsEqualBox_Geometry_VecMatrLib_T2DBox_Geometry_VecMatrLib_T2DBox_"></a> IsEqualBox\(T2DBox, T2DBox\)

```csharp
public bool IsEqualBox(T2DBox box, T2DBox b)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_IsInnerPoint_Geometry_VecMatrLib_T2DPoint_System_Double_"></a> IsInnerPoint\(T2DPoint, double\)

```csharp
public bool IsInnerPoint(T2DPoint p, double tol)
```

#### Parameters

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_IsIntersBox_Geometry_VecMatrLib_T2DBox_Geometry_VecMatrLib_T2DBox_"></a> IsIntersBox\(T2DBox, T2DBox\)

```csharp
public bool IsIntersBox(T2DBox box, T2DBox b)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_IsLineExtIntersBox_Geometry_VecMatrLib_T2DBox_System_Double_System_Double_System_Double_System_Double_"></a> IsLineExtIntersBox\(T2DBox, double, double, double, double\)

```csharp
public static bool IsLineExtIntersBox(T2DBox box, double A, double B, double C, double zer)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`A` [double](https://learn.microsoft.com/dotnet/api/system.double)

`B` [double](https://learn.microsoft.com/dotnet/api/system.double)

`C` [double](https://learn.microsoft.com/dotnet/api/system.double)

`zer` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_IsLineIntersBox_Geometry_VecMatrLib_T2DBox_System_Double_System_Double_System_Double_"></a> IsLineIntersBox\(T2DBox, double, double, double\)

```csharp
public static bool IsLineIntersBox(T2DBox box, double A, double B, double C)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`A` [double](https://learn.microsoft.com/dotnet/api/system.double)

`B` [double](https://learn.microsoft.com/dotnet/api/system.double)

`C` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_IsPointInBox_Geometry_VecMatrLib_T2DBox_Geometry_VecMatrLib_T2DPoint_System_Double_"></a> IsPointInBox\(T2DBox, T2DPoint, double\)

```csharp
public bool IsPointInBox(T2DBox Box, T2DPoint p, double Tol = 0)
```

#### Parameters

`Box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_IsPointInBoxes2D_Geometry_VecMatrLib_T2DBox_Geometry_VecMatrLib_T2DPoint_System_Double_"></a> IsPointInBoxes2D\(T2DBox, T2DPoint, double\)

```csharp
public bool IsPointInBoxes2D(T2DBox box, T2DPoint p, double tol)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_IsZeroD_System_Double_System_Double_"></a> IsZeroD\(double, double\)

```csharp
public bool IsZeroD(double d, double tol = 0)
```

#### Parameters

`d` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_LineIntersBox2d_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DBox_System_Double__System_Double__System_Double_"></a> LineIntersBox2d\(T2DPoint, T2DPoint, T2DBox, out double, out double, double\)

```csharp
public bool LineIntersBox2d(T2DPoint p, T2DPoint t, T2DBox b, out double t1, out double t2, double Tol = 0)
```

#### Parameters

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`t` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`t1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`t2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_MaxNumber_Geometry_VecMatrLib_T2DPoint_"></a> MaxNumber\(T2DPoint\)

```csharp
public static double MaxNumber(T2DPoint p)
```

#### Parameters

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_MinLen"></a> MinLen\(\)

```csharp
public double MinLen()
```

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_PointInsideBox_Geometry_VecMatrLib_T2DBox_Geometry_VecMatrLib_T2DPoint_"></a> PointInsideBox\(T2DBox, T2DPoint\)

```csharp
public int PointInsideBox(T2DBox box, T2DPoint pp)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`pp` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_T2DBox_Point_Ray_Dist_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_"></a> Point\_Ray\_Dist\(T2DPoint, T2DPoint, T2DPoint\)

```csharp
public double Point_Ray_Dist(T2DPoint p, T2DPoint rp, T2DPoint rt)
```

#### Parameters

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`rp` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`rt` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_RayTraceBox_Geometry_VecMatrLib_T2DBox_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint_Geometry_VecMatrLib_T2DPoint__"></a> RayTraceBox\(T2DBox, T2DPoint, T2DPoint, out T2DPoint\)

```csharp
public bool RayTraceBox(T2DBox box, T2DPoint P, T2DPoint N, out T2DPoint IntersectionP)
```

#### Parameters

`box` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`P` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`N` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`IntersectionP` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_ResetBoxes_Geometry_VecMatrLib_T2DBox_"></a> ResetBoxes\(T2DBox\)

```csharp
public void ResetBoxes(T2DBox b)
```

#### Parameters

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

### <a id="Geometry_VecMatrLib_T2DBox_ScaleBox_Geometry_VecMatrLib_T2DBox__System_Double_"></a> ScaleBox\(ref T2DBox, double\)

```csharp
public void ScaleBox(ref T2DBox b, double s)
```

#### Parameters

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`s` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_ShiftBox_Geometry_VecMatrLib_T2DBox__System_Double_System_Double_"></a> ShiftBox\(ref T2DBox, double, double\)

```csharp
public void ShiftBox(ref T2DBox b, double dx, double dy)
```

#### Parameters

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`dx` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dy` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T2DBox_SignD_System_Double_System_Double_System_Int32_"></a> SignD\(double, double, int\)

```csharp
public int SignD(double d, double Tol = 0, int ZeroSign = 0)
```

#### Parameters

`d` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ZeroSign` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_T2DBox_TurnOutBoxes_Geometry_VecMatrLib_T2DBox__"></a> TurnOutBoxes\(ref T2DBox\)

```csharp
public void TurnOutBoxes(ref T2DBox b)
```

#### Parameters

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

### <a id="Geometry_VecMatrLib_T2DBox_VecLenZ_Geometry_VecMatrLib_T2DPoint_"></a> VecLenZ\(T2DPoint\)

```csharp
public static double VecLenZ(T2DPoint p)
```

#### Parameters

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Operators

### <a id="Geometry_VecMatrLib_T2DBox_op_Addition_Geometry_VecMatrLib_T2DBox_Geometry_VecMatrLib_T2DBox_"></a> operator \+\(T2DBox, T2DBox\)

```csharp
public static T2DBox operator +(T2DBox b1, T2DBox b2)
```

#### Parameters

`b1` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`b2` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

#### Returns

 [T2DBox](Geometry.VecMatrLib.T2DBox.md)

### <a id="Geometry_VecMatrLib_T2DBox_op_Equality_Geometry_VecMatrLib_T2DBox_Geometry_VecMatrLib_T2DBox_"></a> operator ==\(T2DBox, T2DBox\)

```csharp
public static bool operator ==(T2DBox b1, T2DBox b2)
```

#### Parameters

`b1` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`b2` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T2DBox_op_Implicit_Geometry_VecMatrLib_T2DBox__STTypes_TST2DBox"></a> implicit operator TST2DBox\(T2DBox\)

```csharp
public static implicit operator TST2DBox(T2DBox b)
```

#### Parameters

`b` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

#### Returns

 [TST2DBox](STTypes.TST2DBox.md)

### <a id="Geometry_VecMatrLib_T2DBox_op_Implicit_STTypes_TST2DBox__Geometry_VecMatrLib_T2DBox"></a> implicit operator T2DBox\(TST2DBox\)

```csharp
public static implicit operator T2DBox(TST2DBox p)
```

#### Parameters

`p` [TST2DBox](STTypes.TST2DBox.md)

#### Returns

 [T2DBox](Geometry.VecMatrLib.T2DBox.md)

### <a id="Geometry_VecMatrLib_T2DBox_op_Inequality_Geometry_VecMatrLib_T2DBox_Geometry_VecMatrLib_T2DBox_"></a> operator \!=\(T2DBox, T2DBox\)

```csharp
public static bool operator !=(T2DBox b1, T2DBox b2)
```

#### Parameters

`b1` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

`b2` [T2DBox](Geometry.VecMatrLib.T2DBox.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

