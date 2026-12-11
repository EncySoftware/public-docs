# <a id="Geometry_VecMatrLib_T5DPoint"></a> Struct T5DPoint

Namespace: [Geometry.VecMatrLib](Geometry.VecMatrLib.md)  
Assembly: Geometry.VecMatrLib.dll  

```csharp
public readonly struct T5DPoint
```

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="Geometry_VecMatrLib_T5DPoint__ctor_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> T5DPoint\(T3DPoint, T3DPoint\)

```csharp
public T5DPoint(T3DPoint P, T3DPoint N)
```

#### Parameters

`P` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`N` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T5DPoint__ctor_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> T5DPoint\(double, double, double, double, double, double\)

```csharp
public T5DPoint(double X, double Y, double Z, double NX, double NY, double NZ)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`NX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`NY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`NZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

## Properties

### <a id="Geometry_VecMatrLib_T5DPoint_N"></a> N

```csharp
public T3DPoint N { get; init; }
```

#### Property Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T5DPoint_P"></a> P

```csharp
public T3DPoint P { get; init; }
```

#### Property Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

## Methods

### <a id="Geometry_VecMatrLib_T5DPoint_Equals_Geometry_VecMatrLib_T5DPoint_"></a> Equals\(T5DPoint\)

```csharp
public bool Equals(T5DPoint p)
```

#### Parameters

`p` [T5DPoint](Geometry.VecMatrLib.T5DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T5DPoint_Equals_Geometry_VecMatrLib_T5DPoint_Geometry_VecMatrLib_T5DPoint_"></a> Equals\(T5DPoint, T5DPoint\)

```csharp
public static bool Equals(T5DPoint p1, T5DPoint p2)
```

#### Parameters

`p1` [T5DPoint](Geometry.VecMatrLib.T5DPoint.md)

`p2` [T5DPoint](Geometry.VecMatrLib.T5DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T5DPoint_Equals_Geometry_VecMatrLib_T5DPoint_Geometry_VecMatrLib_T5DPoint_System_Double_"></a> Equals\(T5DPoint, T5DPoint, double\)

```csharp
public static bool Equals(T5DPoint p1, T5DPoint p2, double tolerance)
```

#### Parameters

`p1` [T5DPoint](Geometry.VecMatrLib.T5DPoint.md)

`p2` [T5DPoint](Geometry.VecMatrLib.T5DPoint.md)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Operators

### <a id="Geometry_VecMatrLib_T5DPoint_op_Implicit_Geometry_VecMatrLib_T5DPoint__STTypes_TST5DPoint"></a> implicit operator TST5DPoint\(T5DPoint\)

```csharp
public static implicit operator TST5DPoint(T5DPoint value)
```

#### Parameters

`value` [T5DPoint](Geometry.VecMatrLib.T5DPoint.md)

#### Returns

 [TST5DPoint](STTypes.TST5DPoint.md)

### <a id="Geometry_VecMatrLib_T5DPoint_op_Implicit_STTypes_TST5DPoint__Geometry_VecMatrLib_T5DPoint"></a> implicit operator T5DPoint\(TST5DPoint\)

```csharp
public static implicit operator T5DPoint(TST5DPoint value)
```

#### Parameters

`value` [TST5DPoint](STTypes.TST5DPoint.md)

#### Returns

 [T5DPoint](Geometry.VecMatrLib.T5DPoint.md)

