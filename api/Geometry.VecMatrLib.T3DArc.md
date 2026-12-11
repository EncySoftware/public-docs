# <a id="Geometry_VecMatrLib_T3DArc"></a> Struct T3DArc

Namespace: [Geometry.VecMatrLib](Geometry.VecMatrLib.md)  
Assembly: Geometry.VecMatrLib.dll  

```csharp
public struct T3DArc
```

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="Geometry_VecMatrLib_T3DArc__ctor_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> T3DArc\(T3DPoint, T3DPoint, double, T3DPoint, T3DPoint\)

```csharp
public T3DArc(T3DPoint startP, T3DPoint endP, double radius, T3DPoint centerP, T3DPoint planeNormal)
```

#### Parameters

`startP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`endP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`planeNormal` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

## Fields

### <a id="Geometry_VecMatrLib_T3DArc_IsCircle"></a> IsCircle

```csharp
public bool IsCircle
```

#### Field Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DArc_Nc"></a> Nc

```csharp
public T3DPoint Nc
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DArc_P1"></a> P1

```csharp
public T3DPoint P1
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DArc_P2"></a> P2

```csharp
public T3DPoint P2
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DArc_Pc"></a> Pc

```csharp
public T3DPoint Pc
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DArc_Rc"></a> Rc

```csharp
public double Rc
```

#### Field Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="Geometry_VecMatrLib_T3DArc_Create_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> Create\(T3DPoint, T3DPoint, T3DPoint, double\)

```csharp
public static T3DArc Create(T3DPoint startP, T3DPoint middleP, T3DPoint endP, double tolerance)
```

#### Parameters

`startP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`middleP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`endP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DArc](Geometry.VecMatrLib.T3DArc.md)

### <a id="Geometry_VecMatrLib_T3DArc_CreateCircle_Geometry_VecMatrLib_T3DPoint_System_Double_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> CreateCircle\(T3DPoint, double, T3DPoint, T3DPoint\)

```csharp
public static T3DArc CreateCircle(T3DPoint startP, double radius, T3DPoint centerP, T3DPoint planeNormal)
```

#### Parameters

`startP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`centerP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`planeNormal` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DArc](Geometry.VecMatrLib.T3DArc.md)

### <a id="Geometry_VecMatrLib_T3DArc_GetInvertedArc"></a> GetInvertedArc\(\)

```csharp
public T3DArc GetInvertedArc()
```

#### Returns

 [T3DArc](Geometry.VecMatrLib.T3DArc.md)

### <a id="Geometry_VecMatrLib_T3DArc_GetLength"></a> GetLength\(\)

```csharp
public double GetLength()
```

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DArc_GetPoint_System_Double_"></a> GetPoint\(double\)

```csharp
public T3DPoint GetPoint(double t)
```

#### Parameters

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DArc_GetUnitTangent_System_Double_"></a> GetUnitTangent\(double\)

```csharp
public T3DPoint GetUnitTangent(double t)
```

#### Parameters

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DArc_GetUnitTangent_Geometry_VecMatrLib_T3DPoint_"></a> GetUnitTangent\(T3DPoint\)

```csharp
public T3DPoint GetUnitTangent(T3DPoint p)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

