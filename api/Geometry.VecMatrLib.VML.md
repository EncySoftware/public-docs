# <a id="Geometry_VecMatrLib_VML"></a> Class VML

Namespace: [Geometry.VecMatrLib](Geometry.VecMatrLib.md)  
Assembly: Geometry.VecMatrLib.dll  

```csharp
public static class VML
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[VML](Geometry.VecMatrLib.VML.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Properties

### <a id="Geometry_VecMatrLib_VML_GeWatch"></a> GeWatch

```csharp
public static ISTGeWatchClient GeWatch { get; set; }
```

#### Property Value

 [ISTGeWatchClient](Geometry.VecMatrLib.ISTGeWatchClient.md)

## Methods

### <a id="Geometry_VecMatrLib_VML_CalcArcLength_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_System_Boolean_"></a> CalcArcLength\(T3DPoint, T3DPoint, T3DPoint, T3DPoint, double, bool\)

```csharp
public static double CalcArcLength(T3DPoint P1, T3DPoint P2, T3DPoint Pc, T3DPoint Nc, double Rc, bool IsCircle)
```

#### Parameters

`P1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`P2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Pc` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Nc` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`Rc` [double](https://learn.microsoft.com/dotnet/api/system.double)

`IsCircle` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_VML_CalcUnitVecsAngle_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> CalcUnitVecsAngle\(T3DPoint, T3DPoint\)

```csharp
public static double CalcUnitVecsAngle(T3DPoint v1, T3DPoint v2)
```

#### Parameters

`v1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`v2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_VML_CalcVecsAngle_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> CalcVecsAngle\(T3DPoint, T3DPoint\)

```csharp
public static double CalcVecsAngle(T3DPoint v1, T3DPoint v2)
```

#### Parameters

`v1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`v2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_VML_CalcVectorAngles_Geometry_VecMatrLib_T3DPoint_System_Int32_System_Int32_System_Double__System_Double__"></a> CalcVectorAngles\(T3DPoint, int, int, out double, out double\)

```csharp
public static bool CalcVectorAngles(T3DPoint vZ, int axis1, int axis2, out double ang1, out double ang2)
```

#### Parameters

`vZ` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`axis1` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`axis2` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ang1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ang2` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_VML_IsGeWatchAssigned_Geometry_VecMatrLib_ISTGeWatchClient__"></a> IsGeWatchAssigned\(out ISTGeWatchClient\)

```csharp
public static bool IsGeWatchAssigned(out ISTGeWatchClient gw)
```

#### Parameters

`gw` [ISTGeWatchClient](Geometry.VecMatrLib.ISTGeWatchClient.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_VML_PointLineDist_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> PointLineDist\(T3DPoint, T3DPoint, T3DPoint\)

```csharp
public static double PointLineDist(T3DPoint point, T3DPoint lineStartPoint, T3DPoint lineEndPoint)
```

#### Parameters

`point` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`lineStartPoint` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`lineEndPoint` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_VML_PointPlaneDist_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> PointPlaneDist\(T3DPoint, T3DPoint, T3DPoint\)

```csharp
public static double PointPlaneDist(T3DPoint point, T3DPoint planePoint, T3DPoint planeNormal)
```

#### Parameters

`point` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`planePoint` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`planeNormal` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_VML_PointRayDist_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> PointRayDist\(T3DPoint, T3DPoint, T3DPoint\)

```csharp
public static double PointRayDist(T3DPoint point, T3DPoint rayStartPoint, T3DPoint rayDirectionVec)
```

#### Parameters

`point` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`rayStartPoint` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`rayDirectionVec` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_VML_ProjectPointPlane_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> ProjectPointPlane\(T3DPoint, T3DPoint, T3DPoint\)

```csharp
public static T3DPoint ProjectPointPlane(T3DPoint point, T3DPoint planePoint, T3DPoint planeNormal)
```

#### Parameters

`point` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`planePoint` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`planeNormal` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_VML_ProjectVectorOnPlane_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> ProjectVectorOnPlane\(T3DPoint, T3DPoint\)

```csharp
public static T3DPoint ProjectVectorOnPlane(T3DPoint vector, T3DPoint planeNormal)
```

#### Parameters

`vector` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`planeNormal` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_VML_p2d_System_Double_System_Double_"></a> p2d\(double, double\)

```csharp
public static T2DPoint p2d(double X, double Y)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

### <a id="Geometry_VecMatrLib_VML_p3d_System_Double_System_Double_System_Double_"></a> p3d\(double, double, double\)

```csharp
public static T3DPoint p3d(double X, double Y, double Z)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_VML_p3d_Geometry_VecMatrLib_T2DPoint_System_Double_"></a> p3d\(T2DPoint, double\)

```csharp
public static T3DPoint p3d(T2DPoint p, double Z)
```

#### Parameters

`p` [T2DPoint](Geometry.VecMatrLib.T2DPoint.md)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

