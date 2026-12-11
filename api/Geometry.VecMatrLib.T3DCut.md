# <a id="Geometry_VecMatrLib_T3DCut"></a> Struct T3DCut

Namespace: [Geometry.VecMatrLib](Geometry.VecMatrLib.md)  
Assembly: Geometry.VecMatrLib.dll  

```csharp
public struct T3DCut
```

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="Geometry_VecMatrLib_T3DCut__ctor_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> T3DCut\(T3DPoint, T3DPoint\)

```csharp
public T3DCut(T3DPoint startP, T3DPoint endP)
```

#### Parameters

`startP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`endP` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

## Fields

### <a id="Geometry_VecMatrLib_T3DCut_P1"></a> P1

```csharp
public T3DPoint P1
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DCut_P2"></a> P2

```csharp
public T3DPoint P2
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

## Properties

### <a id="Geometry_VecMatrLib_T3DCut_Length"></a> Length

```csharp
public double Length { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DCut_Tangent"></a> Tangent

```csharp
public T3DPoint Tangent { get; }
```

#### Property Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

## Methods

### <a id="Geometry_VecMatrLib_T3DCut_GetLength_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> GetLength\(T3DPoint, T3DPoint\)

```csharp
public static double GetLength(T3DPoint p1, T3DPoint p2)
```

#### Parameters

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`p2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DCut_GetPoint_System_Double_"></a> GetPoint\(double\)

```csharp
public T3DPoint GetPoint(double t)
```

#### Parameters

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DCut_GetPoint_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> GetPoint\(T3DPoint, T3DPoint, double\)

```csharp
public static T3DPoint GetPoint(T3DPoint p1, T3DPoint p2, double t)
```

#### Parameters

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`p2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DCut_GetUnitTangent"></a> GetUnitTangent\(\)

```csharp
public T3DPoint GetUnitTangent()
```

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

