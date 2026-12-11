# <a id="Geometry_VecMatrLib_T3DPoint"></a> Struct T3DPoint

Namespace: [Geometry.VecMatrLib](Geometry.VecMatrLib.md)  
Assembly: Geometry.VecMatrLib.dll  

```csharp
public readonly struct T3DPoint
```

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="Geometry_VecMatrLib_T3DPoint__ctor_System_Int32_System_Int32_System_Int32_System_Double_System_Double_System_Double_"></a> T3DPoint\(int, int, int, double, double, double\)

```csharp
public T3DPoint(int i1, int i2, int i3, double c1, double c2, double c3)
```

#### Parameters

`i1` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`i2` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`i3` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`c1` [double](https://learn.microsoft.com/dotnet/api/system.double)

`c2` [double](https://learn.microsoft.com/dotnet/api/system.double)

`c3` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DPoint__ctor_System_Double_System_Double_System_Double_"></a> T3DPoint\(double, double, double\)

```csharp
public T3DPoint(double X, double Y, double Z)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

## Fields

### <a id="Geometry_VecMatrLib_T3DPoint_Unit"></a> Unit

```csharp
public static T3DPoint Unit
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_UnitX"></a> UnitX

```csharp
public static T3DPoint UnitX
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_UnitY"></a> UnitY

```csharp
public static T3DPoint UnitY
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_UnitZ"></a> UnitZ

```csharp
public static T3DPoint UnitZ
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_Zero"></a> Zero

```csharp
public static T3DPoint Zero
```

#### Field Value

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

## Properties

### <a id="Geometry_VecMatrLib_T3DPoint_Length"></a> Length

```csharp
public double Length { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DPoint_LengthSquared"></a> LengthSquared

```csharp
public double LengthSquared { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DPoint_X"></a> X

```csharp
public double X { get; init; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DPoint_Y"></a> Y

```csharp
public double Y { get; init; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DPoint_Z"></a> Z

```csharp
public double Z { get; init; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DPoint_Item_System_Int32_"></a> this\[int\]

```csharp
public double this[int index] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="Geometry_VecMatrLib_T3DPoint_Distance_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> Distance\(T3DPoint, T3DPoint\)

```csharp
public static double Distance(T3DPoint p1, T3DPoint p2)
```

#### Parameters

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`p2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DPoint_DistanceSquared_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> DistanceSquared\(T3DPoint, T3DPoint\)

```csharp
public static double DistanceSquared(T3DPoint p1, T3DPoint p2)
```

#### Parameters

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`p2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DPoint_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object obj)
```

#### Parameters

`obj` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DPoint_Equals_Geometry_VecMatrLib_T3DPoint_"></a> Equals\(T3DPoint\)

```csharp
public bool Equals(T3DPoint p)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DPoint_Equals_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> Equals\(T3DPoint, T3DPoint\)

```csharp
public static bool Equals(T3DPoint p1, T3DPoint p2)
```

#### Parameters

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`p2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DPoint_Equals_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> Equals\(T3DPoint, T3DPoint, double\)

```csharp
public static bool Equals(T3DPoint p1, T3DPoint p2, double tolerance)
```

#### Parameters

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`p2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DPoint_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_T3DPoint_GetLength_Geometry_VecMatrLib_T3DPoint_"></a> GetLength\(T3DPoint\)

```csharp
public static double GetLength(T3DPoint v)
```

#### Parameters

`v` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DPoint_GetStdProjectionPlane_Geometry_VecMatrLib_T3DPoint_System_Int32__System_Int32__"></a> GetStdProjectionPlane\(T3DPoint, out int, out int\)

```csharp
public static int GetStdProjectionPlane(T3DPoint n, out int xi, out int yi)
```

#### Parameters

`n` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`xi` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`yi` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Geometry_VecMatrLib_T3DPoint_Lerp_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> Lerp\(T3DPoint, T3DPoint, double\)

```csharp
public static T3DPoint Lerp(T3DPoint p1, T3DPoint p2, double t)
```

#### Parameters

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`p2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_LerpNormal_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> LerpNormal\(T3DPoint, T3DPoint, double\)

```csharp
public static T3DPoint LerpNormal(T3DPoint n1, T3DPoint n2, double t)
```

#### Parameters

`n1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`n2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_Norm_Geometry_VecMatrLib_T3DPoint_"></a> Norm\(T3DPoint\)

```csharp
public static T3DPoint Norm(T3DPoint v)
```

#### Parameters

`v` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_Norm"></a> Norm\(\)

```csharp
public T3DPoint Norm()
```

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_Refine_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> Refine\(T3DPoint, double\)

```csharp
public static T3DPoint Refine(T3DPoint p, double tolerance)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_SLerpNormal_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> SLerpNormal\(T3DPoint, T3DPoint, double\)

```csharp
public static T3DPoint SLerpNormal(T3DPoint n1, T3DPoint n2, double t)
```

#### Parameters

`n1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`n2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`t` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Geometry_VecMatrLib_T3DPoint_TryNorm_Geometry_VecMatrLib_T3DPoint__"></a> TryNorm\(ref T3DPoint\)

```csharp
public static bool TryNorm(ref T3DPoint v)
```

#### Parameters

`v` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DPoint_TryNorm_Geometry_VecMatrLib_T3DPoint__System_Double_"></a> TryNorm\(ref T3DPoint, double\)

```csharp
public static bool TryNorm(ref T3DPoint v, double zero)
```

#### Parameters

`v` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`zero` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DPoint_VmV_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> VmV\(T3DPoint, T3DPoint\)

```csharp
public static double VmV(T3DPoint v1, T3DPoint v2)
```

#### Parameters

`v1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`v2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="Geometry_VecMatrLib_T3DPoint_VxV_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> VxV\(T3DPoint, T3DPoint\)

```csharp
public static T3DPoint VxV(T3DPoint v1, T3DPoint v2)
```

#### Parameters

`v1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`v2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

## Operators

### <a id="Geometry_VecMatrLib_T3DPoint_op_Addition_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> operator \+\(T3DPoint, T3DPoint\)

```csharp
public static T3DPoint operator +(T3DPoint p1, T3DPoint p2)
```

#### Parameters

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`p2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_op_Division_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> operator /\(T3DPoint, double\)

```csharp
public static T3DPoint operator /(T3DPoint p1, double k)
```

#### Parameters

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`k` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_op_Equality_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> operator ==\(T3DPoint, T3DPoint\)

```csharp
public static bool operator ==(T3DPoint p1, T3DPoint p2)
```

#### Parameters

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`p2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DPoint_op_Implicit_System_ValueTuple_System_Double_System_Double_System_Double___Geometry_VecMatrLib_T3DPoint"></a> implicit operator T3DPoint\(\(double X, double Y, double Z\)\)

```csharp
public static implicit operator T3DPoint((double X, double Y, double Z) p)
```

#### Parameters

`p` \([double](https://learn.microsoft.com/dotnet/api/system.double) [X](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.x), [double](https://learn.microsoft.com/dotnet/api/system.double) [Y](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.y), [double](https://learn.microsoft.com/dotnet/api/system.double) [Z](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.z)\)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_op_Implicit_Geometry_VecMatrLib_T3DPoint__STTypes_TST3DPoint"></a> implicit operator TST3DPoint\(T3DPoint\)

```csharp
public static implicit operator TST3DPoint(T3DPoint p)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_op_Implicit_STTypes_TST3DPoint__Geometry_VecMatrLib_T3DPoint"></a> implicit operator T3DPoint\(TST3DPoint\)

```csharp
public static implicit operator T3DPoint(TST3DPoint p)
```

#### Parameters

`p` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_op_Inequality_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> operator \!=\(T3DPoint, T3DPoint\)

```csharp
public static bool operator !=(T3DPoint p1, T3DPoint p2)
```

#### Parameters

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`p2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_T3DPoint_op_Multiply_System_Double_Geometry_VecMatrLib_T3DPoint_"></a> operator \*\(double, T3DPoint\)

```csharp
public static T3DPoint operator *(double k, T3DPoint p2)
```

#### Parameters

`k` [double](https://learn.microsoft.com/dotnet/api/system.double)

`p2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_op_Multiply_Geometry_VecMatrLib_T3DPoint_System_Double_"></a> operator \*\(T3DPoint, double\)

```csharp
public static T3DPoint operator *(T3DPoint p1, double k)
```

#### Parameters

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`k` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_op_Subtraction_Geometry_VecMatrLib_T3DPoint_Geometry_VecMatrLib_T3DPoint_"></a> operator \-\(T3DPoint, T3DPoint\)

```csharp
public static T3DPoint operator -(T3DPoint p1, T3DPoint p2)
```

#### Parameters

`p1` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

`p2` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

### <a id="Geometry_VecMatrLib_T3DPoint_op_UnaryNegation_Geometry_VecMatrLib_T3DPoint_"></a> operator \-\(T3DPoint\)

```csharp
public static T3DPoint operator -(T3DPoint p)
```

#### Parameters

`p` [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

#### Returns

 [T3DPoint](Geometry.VecMatrLib.T3DPoint.md)

