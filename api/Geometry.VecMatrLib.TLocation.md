# <a id="Geometry_VecMatrLib_TLocation"></a> Struct TLocation

Namespace: [Geometry.VecMatrLib](Geometry.VecMatrLib.md)  
Assembly: Geometry.VecMatrLib.dll  

```csharp
public readonly struct TLocation
```

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="Geometry_VecMatrLib_TLocation__ctor_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> TLocation\(double, double, double, double, double, double, double\)

```csharp
public TLocation(double X, double Y, double Z, double A, double B, double C, double D)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`A` [double](https://learn.microsoft.com/dotnet/api/system.double)

`B` [double](https://learn.microsoft.com/dotnet/api/system.double)

`C` [double](https://learn.microsoft.com/dotnet/api/system.double)

`D` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_TLocation__ctor_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_TRotation_"></a> TLocation\(T3DPoint, TRotation\)

```csharp
public TLocation(T3DPoint P, TRotation N)
```

#### Parameters

`P` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`N` [TRotation](Geometry.VecMatrLib.TRotation.md)

## Properties

### <a id="Geometry_VecMatrLib_TLocation_N"></a> N

```csharp
public TRotation N { get; init; }
```

#### Property Value

 [TRotation](Geometry.VecMatrLib.TRotation.md)

### <a id="Geometry_VecMatrLib_TLocation_P"></a> P

```csharp
public T3DPoint P { get; init; }
```

#### Property Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

## Methods

### <a id="Geometry_VecMatrLib_TLocation_Equals_Geometry_VecMatrLib_TLocation_"></a> Equals\(TLocation\)

```csharp
public bool Equals(TLocation m)
```

#### Parameters

`m` [TLocation](Geometry.VecMatrLib.TLocation.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_TLocation_Equals_Geometry_VecMatrLib_TLocation_Geometry_VecMatrLib_TLocation_"></a> Equals\(TLocation, TLocation\)

```csharp
public static bool Equals(TLocation m1, TLocation m2)
```

#### Parameters

`m1` [TLocation](Geometry.VecMatrLib.TLocation.md)

`m2` [TLocation](Geometry.VecMatrLib.TLocation.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_TLocation_Equals_Geometry_VecMatrLib_TLocation_Geometry_VecMatrLib_TLocation_System_Double_"></a> Equals\(TLocation, TLocation, double\)

```csharp
public static bool Equals(TLocation m1, TLocation m2, double tolerance)
```

#### Parameters

`m1` [TLocation](Geometry.VecMatrLib.TLocation.md)

`m2` [TLocation](Geometry.VecMatrLib.TLocation.md)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_TLocation_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

